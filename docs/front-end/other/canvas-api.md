# Canvas API Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about the HTML Canvas API: 50 easy, 50 moderate and 50 advanced. The answers describe the current browser behavior (the 2D context, OffscreenCanvas and Web Workers) and use JavaScript for all code examples.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the Canvas API?](#1-what-is-the-canvas-api)
- [2: How do you add a canvas to a page?](#2-how-do-you-add-a-canvas-to-a-page)
- [3: How do you get a drawing context from a canvas?](#3-how-do-you-get-a-drawing-context-from-a-canvas)
- [4: What does getContext('2d') return?](#4-what-does-getcontext2d-return)
- [5: What is the difference between the canvas element and the context?](#5-what-is-the-difference-between-the-canvas-element-and-the-context)
- [6: What is a canvas pixel size compared to its CSS size?](#6-what-is-a-canvas-pixel-size-compared-to-its-css-size)
- [7: How do you draw a filled rectangle?](#7-how-do-you-draw-a-filled-rectangle)
- [8: How do you draw only the outline of a rectangle?](#8-how-do-you-draw-only-the-outline-of-a-rectangle)
- [9: How do you erase part of a canvas?](#9-how-do-you-erase-part-of-a-canvas)
- [10: What are fillStyle and strokeStyle?](#10-what-are-fillstyle-and-strokestyle)
- [11: How do you draw a line?](#11-how-do-you-draw-a-line)
- [12: What does beginPath() do?](#12-what-does-beginpath-do)
- [13: What is the difference between fill() and stroke()?](#13-what-is-the-difference-between-fill-and-stroke)
- [14: How do you draw a circle or an arc?](#14-how-do-you-draw-a-circle-or-an-arc)
- [15: How do you draw a rounded rectangle?](#15-how-do-you-draw-a-rounded-rectangle)
- [16: What is the coordinate system of a canvas?](#16-what-is-the-coordinate-system-of-a-canvas)
- [17: How do you draw text on a canvas?](#17-how-do-you-draw-text-on-a-canvas)
- [18: How do you measure text on a canvas?](#18-how-do-you-measure-text-on-a-canvas)
- [19: How do you draw an image on a canvas?](#19-how-do-you-draw-an-image-on-a-canvas)
- [20: What does drawImage() accept as the first argument?](#20-what-does-drawimage-accept-as-the-first-argument)
- [21: How do you scale an image while you draw it?](#21-how-do-you-scale-an-image-while-you-draw-it)
- [22: What does save() and restore() do?](#22-what-does-save-and-restore-do)
- [23: What does the translate() method do?](#23-what-does-the-translate-method-do)
- [24: What does rotate() take as an argument?](#24-what-does-rotate-take-as-an-argument)
- [25: What does scale() do?](#25-what-does-scale-do)
- [26: How do you draw a gradient?](#26-how-do-you-draw-a-gradient)
- [27: What is a pattern in the Canvas API?](#27-what-is-a-pattern-in-the-canvas-api)
- [28: How do you draw a polygon?](#28-how-do-you-draw-a-polygon)
- [29: What does closePath() do?](#29-what-does-closepath-do)
- [30: How do you set the line width and line cap?](#30-how-do-you-set-the-line-width-and-line-cap)
- [31: What is globalAlpha?](#31-what-is-globalalpha)
- [32: What is globalCompositeOperation?](#32-what-is-globalcompositeoperation)
- [33: How do you add a shadow to a drawing?](#33-how-do-you-add-a-shadow-to-a-drawing)
- [34: What does a Path2D object do?](#34-what-does-a-path2d-object-do)
- [35: How do you clip drawing to a region?](#35-how-do-you-clip-drawing-to-a-region)
- [36: What is the difference between a canvas and an SVG graphic?](#36-what-is-the-difference-between-a-canvas-and-an-svg-graphic)
- [37: Does canvas remember the shapes you drew?](#37-does-canvas-remember-the-shapes-you-drew)
- [38: How do you export the canvas as an image?](#38-how-do-you-export-the-canvas-as-an-image)
- [39: Why is toBlob() often better than toDataURL()?](#39-why-is-toblob-often-better-than-todataurl)
- [40: How do you read a single pixel from the canvas?](#40-how-do-you-read-a-single-pixel-from-the-canvas)
- [41: What is ImageData?](#41-what-is-imagedata)
- [42: What is the format of the pixel data array?](#42-what-is-the-format-of-the-pixel-data-array)
- [43: How do you draw a line with a dash pattern?](#43-how-do-you-draw-a-line-with-a-dash-pattern)
- [44: What does the canvas element fallback content do?](#44-what-does-the-canvas-element-fallback-content-do)
- [45: How do you make text fit in a given width?](#45-how-do-you-make-text-fit-in-a-given-width)
- [46: What is the default textBaseline value?](#46-what-is-the-default-textbaseline-value)
- [47: How do you draw an image in grayscale?](#47-how-do-you-draw-an-image-in-grayscale)
- [48: What does getContext() return if the type is not supported?](#48-what-does-getcontext-return-if-the-type-is-not-supported)
- [49: How do you know the mouse position on a canvas?](#49-how-do-you-know-the-mouse-position-on-a-canvas)
- [50: What is a simple way to make a canvas responsive to its container?](#50-what-is-a-simple-way-to-make-a-canvas-responsive-to-its-container)

### Moderate Questions (51-100)

- [51: Why does a canvas look blurry on a high-DPI screen?](#51-why-does-a-canvas-look-blurry-on-a-high-dpi-screen)
- [52: How do you make a canvas sharp on high-DPI screens?](#52-how-do-you-make-a-canvas-sharp-on-high-dpi-screens)
- [53: Why does setting canvas.width clear the canvas?](#53-why-does-setting-canvaswidth-clear-the-canvas)
- [54: What is requestAnimationFrame used for on a canvas?](#54-what-is-requestanimationframe-used-for-on-a-canvas)
- [55: Why use requestAnimationFrame instead of setInterval for animation?](#55-why-use-requestanimationframe-instead-of-setinterval-for-animation)
- [56: How do you make an animation frame-rate independent?](#56-how-do-you-make-an-animation-frame-rate-independent)
- [57: How do you stop a requestAnimationFrame loop?](#57-how-do-you-stop-a-requestanimationframe-loop)
- [58: What is the difference between immediate mode and retained mode drawing?](#58-what-is-the-difference-between-immediate-mode-and-retained-mode-drawing)
- [59: How do you draw a sprite sheet?](#59-how-do-you-draw-a-sprite-sheet)
- [60: What is image smoothing and how do you turn it off?](#60-what-is-image-smoothing-and-how-do-you-turn-it-off)
- [61: How do you draw text with a web font?](#61-how-do-you-draw-text-with-a-web-font)
- [62: How do you wrap long text on a canvas?](#62-how-do-you-wrap-long-text-on-a-canvas)
- [63: What is the difference between fillText and strokeText?](#63-what-is-the-difference-between-filltext-and-stroketext)
- [64: How do you draw a dashed or dotted circle?](#64-how-do-you-draw-a-dashed-or-dotted-circle)
- [65: What does the globalCompositeOperation value 'destination-out' do?](#65-what-does-the-globalcompositeoperation-value-destination-out-do)
- [66: How do you clear a canvas to a background color instead of transparent?](#66-how-do-you-clear-a-canvas-to-a-background-color-instead-of-transparent)
- [67: Can you copy a Path2D object?](#67-can-you-copy-a-path2d-object)
- [68: How do you use the transform matrix directly?](#68-how-do-you-use-the-transform-matrix-directly)
- [69: What does the getTransform() method return?](#69-what-does-the-gettransform-method-return)
- [70: Why do transforms affect hit testing?](#70-why-do-transforms-affect-hit-testing)
- [71: How do you make a clicked shape respond to the mouse?](#71-how-do-you-make-a-clicked-shape-respond-to-the-mouse)
- [72: What does isPointInPath() do?](#72-what-does-ispointinpath-do)
- [73: What does isPointInStroke() do?](#73-what-does-ispointinstroke-do)
- [74: What is the difference between drawing one big path and many small paths?](#74-what-is-the-difference-between-drawing-one-big-path-and-many-small-paths)
- [75: How do you draw many objects quickly?](#75-how-do-you-draw-many-objects-quickly)
- [76: What is a back buffer or offscreen canvas for static parts of a scene?](#76-what-is-a-back-buffer-or-offscreen-canvas-for-static-parts-of-a-scene)
- [77: What does the willReadFrequently option do?](#77-what-does-the-willreadfrequently-option-do)
- [78: What is the cost of calling getImageData() in a loop?](#78-what-is-the-cost-of-calling-getimagedata-in-a-loop)
- [79: What does putImageData() do?](#79-what-does-putimagedata-do)
- [80: How do you write a simple invert filter?](#80-how-do-you-write-a-simple-invert-filter)
- [81: Why should you not use a regular Array for pixel data?](#81-why-should-you-not-use-a-regular-array-for-pixel-data)
- [82: What is a tainted canvas?](#82-what-is-a-tainted-canvas)
- [83: How do you avoid a tainted canvas with an image from another server?](#83-how-do-you-avoid-a-tainted-canvas-with-an-image-from-another-server)
- [84: What does the crossOrigin attribute set to 'use-credentials' mean?](#84-what-does-the-crossorigin-attribute-set-to-use-credentials-mean)
- [85: What happens when you draw a video frame onto a canvas?](#85-what-happens-when-you-draw-a-video-frame-onto-a-canvas)
- [86: How do you draw an image in the browser without loading it twice?](#86-how-do-you-draw-an-image-in-the-browser-without-loading-it-twice)
- [87: What does createImageBitmap() do?](#87-what-does-createimagebitmap-do)
- [88: How do you release memory for an ImageBitmap?](#88-how-do-you-release-memory-for-an-imagebitmap)
- [89: What does getContextAttributes() show?](#89-what-does-getcontextattributes-show)
- [90: What does the alpha: false option do?](#90-what-does-the-alpha-false-option-do)
- [91: How do you draw a bar chart on a canvas?](#91-how-do-you-draw-a-bar-chart-on-a-canvas)
- [92: How do you draw a line chart?](#92-how-do-you-draw-a-line-chart)
- [93: How do you draw a pie chart?](#93-how-do-you-draw-a-pie-chart)
- [94: What is a good way to organize canvas drawing code?](#94-what-is-a-good-way-to-organize-canvas-drawing-code)
- [95: How do you draw a grid on the canvas?](#95-how-do-you-draw-a-grid-on-the-canvas)
- [96: How do you handle canvas touch events?](#96-how-do-you-handle-canvas-touch-events)
- [97: What does the touch-action CSS property do for a canvas game?](#97-what-does-the-touch-action-css-property-do-for-a-canvas-game)
- [98: How do you draw a text label that follows the mouse?](#98-how-do-you-draw-a-text-label-that-follows-the-mouse)
- [99: How do you handle keyboard input for a canvas game?](#99-how-do-you-handle-keyboard-input-for-a-canvas-game)
- [100: How do you test a canvas drawing?](#100-how-do-you-test-a-canvas-drawing)

### Advanced Questions (101-150)

- [101: What is an OffscreenCanvas?](#101-what-is-an-offscreencanvas)
- [102: Why would you use OffscreenCanvas?](#102-why-would-you-use-offscreencanvas)
- [103: How do you move a canvas drawing to a Web Worker?](#103-how-do-you-move-a-canvas-drawing-to-a-web-worker)
- [104: What happens if you call transferControlToOffscreen() twice on the same canvas?](#104-what-happens-if-you-call-transfercontroltooffscreen-twice-on-the-same-canvas)
- [105: What does the list in postMessage's second argument do for OffscreenCanvas?](#105-what-does-the-list-in-postmessages-second-argument-do-for-offscreencanvas)
- [106: How do you know when an OffscreenCanvas is shown on the page?](#106-how-do-you-know-when-an-offscreencanvas-is-shown-on-the-page)
- [107: How do you draw on an OffscreenCanvas in the main thread and show it later?](#107-how-do-you-draw-on-an-offscreencanvas-in-the-main-thread-and-show-it-later)
- [108: What is convertToBlob() on OffscreenCanvas?](#108-what-is-converttoblob-on-offscreencanvas)
- [109: Can a Web Worker use the DOM or the regular canvas element?](#109-can-a-web-worker-use-the-dom-or-the-regular-canvas-element)
- [110: How do you draw an image inside a worker?](#110-how-do-you-draw-an-image-inside-a-worker)
- [111: What is the difference between a canvas with a 2d context and a WebGL canvas in a worker?](#111-what-is-the-difference-between-a-canvas-with-a-2d-context-and-a-webgl-canvas-in-a-worker)
- [112: How do you keep the rendering loop running in a worker?](#112-how-do-you-keep-the-rendering-loop-running-in-a-worker)
- [113: How do you send input events from the main thread to a worker canvas?](#113-how-do-you-send-input-events-from-the-main-thread-to-a-worker-canvas)
- [114: What is a good message format for sending canvas updates to a worker?](#114-what-is-a-good-message-format-for-sending-canvas-updates-to-a-worker)
- [115: How do you resize a canvas that was transferred to a worker?](#115-how-do-you-resize-a-canvas-that-was-transferred-to-a-worker)
- [116: What is the difference between createImageBitmap and drawImage?](#116-what-is-the-difference-between-createimagebitmap-and-drawimage)
- [117: What is ImageBitmapRenderingContext?](#117-what-is-imagebitmaprenderingcontext)
- [118: How do you pass a canvas frame from a worker to the page without copying?](#118-how-do-you-pass-a-canvas-frame-from-a-worker-to-the-page-without-copying)
- [119: How do you know if OffscreenCanvas is supported?](#119-how-do-you-know-if-offscreencanvas-is-supported)
- [120: How do you fall back when OffscreenCanvas is not supported?](#120-how-do-you-fall-back-when-offscreencanvas-is-not-supported)
- [121: What does an ImageBitmap's close() method do?](#121-what-does-an-imagebitmaps-close-method-do)
- [122: How can you move a large amount of pixel data to a worker?](#122-how-can-you-move-a-large-amount-of-pixel-data-to-a-worker)
- [123: What does structured clone mean for canvas data sent to workers?](#123-what-does-structured-clone-mean-for-canvas-data-sent-to-workers)
- [124: How do you animate a canvas in a worker and report the frame rate?](#124-how-do-you-animate-a-canvas-in-a-worker-and-report-the-frame-rate)
- [125: What is the performance impact of drawing a huge canvas?](#125-what-is-the-performance-impact-of-drawing-a-huge-canvas)
- [126: How do you avoid drawing things outside the visible area?](#126-how-do-you-avoid-drawing-things-outside-the-visible-area)
- [127: What is a dirty rectangle?](#127-what-is-a-dirty-rectangle)
- [128: How do you find out what is slow in a canvas app?](#128-how-do-you-find-out-what-is-slow-in-a-canvas-app)
- [129: Why can switching between canvas state a lot be slow?](#129-why-can-switching-between-canvas-state-a-lot-be-slow)
- [130: What causes a canvas to stop being hardware accelerated?](#130-what-causes-a-canvas-to-stop-being-hardware-accelerated)
- [131: What is the difference between a canvas and a WebGL canvas for performance?](#131-what-is-the-difference-between-a-canvas-and-a-webgl-canvas-for-performance)
- [132: How do you handle canvas resizing without a blurry result?](#132-how-do-you-handle-canvas-resizing-without-a-blurry-result)
- [133: What is the ResizeObserver used for with a canvas?](#133-what-is-the-resizeobserver-used-for-with-a-canvas)
- [134: How do you draw accessible content inside a canvas?](#134-how-do-you-draw-accessible-content-inside-a-canvas)
- [135: What should go in the fallback content of a canvas?](#135-what-should-go-in-the-fallback-content-of-a-canvas)
- [136: How do you make a canvas chart accessible for screen reader users?](#136-how-do-you-make-a-canvas-chart-accessible-for-screen-reader-users)
- [137: How do you make keyboard controls work for a canvas game?](#137-how-do-you-make-keyboard-controls-work-for-a-canvas-game)
- [138: What is the 'desynchronized' context option?](#138-what-is-the-desynchronized-context-option)
- [139: What does the colorSpace context option do?](#139-what-does-the-colorspace-context-option-do)
- [140: How do you save and load a canvas state in a game?](#140-how-do-you-save-and-load-a-canvas-state-in-a-game)
- [141: How do you make a canvas drawing look good when printed?](#141-how-do-you-make-a-canvas-drawing-look-good-when-printed)
- [142: How do you protect user images drawn to a canvas from being read by other sites?](#142-how-do-you-protect-user-images-drawn-to-a-canvas-from-being-read-by-other-sites)
- [143: What is the risk of letting users draw on a canvas and send it to a server?](#143-what-is-the-risk-of-letting-users-draw-on-a-canvas-and-send-it-to-a-server)
- [144: How do you prevent memory leaks in a canvas app?](#144-how-do-you-prevent-memory-leaks-in-a-canvas-app)
- [145: What is a common cause of a blank canvas after drawing?](#145-what-is-a-common-cause-of-a-blank-canvas-after-drawing)
- [146: How do you debug a canvas drawing that looks wrong?](#146-how-do-you-debug-a-canvas-drawing-that-looks-wrong)
- [147: What does the image-rendering CSS property do for a canvas?](#147-what-does-the-image-rendering-css-property-do-for-a-canvas)
- [148: How do you check that canvas code runs the same in all browsers?](#148-how-do-you-check-that-canvas-code-runs-the-same-in-all-browsers)
- [149: How do you write a simple game loop with a fixed update step?](#149-how-do-you-write-a-simple-game-loop-with-a-fixed-update-step)
- [150: What is the best way to start learning canvas for a real project?](#150-what-is-the-best-way-to-start-learning-canvas-for-a-real-project)

---

# Easy Questions (1-50)

## 1: What is the Canvas API?

The Canvas API lets you draw graphics, images and text with JavaScript onto a `<canvas>` element on a web page. You get a drawing surface with a fixed size in pixels, and you draw on it with function calls. Games, charts, image editors and data visualizations often use it.

## 2: How do you add a canvas to a page?

Add a `<canvas>` element with a width and height. Give it an id so your script can find it.

```html
<canvas id="board" width="400" height="300"></canvas>
```

Without width and height attributes, the canvas is 300 by 150 pixels by default.

## 3: How do you get a drawing context from a canvas?

Call `getContext()` on the canvas element. Pass `'2d'` to get the 2D drawing API.

```js
const canvas = document.getElementById("board");
const ctx = canvas.getContext("2d");
```

## 4: What does getContext('2d') return?

It returns a `CanvasRenderingContext2D` object. You call its methods, such as `fillRect()` and `lineTo()`, to draw. Each canvas can hand out one context of a given type. Calling `getContext('2d')` again returns the same object.

## 5: What is the difference between the canvas element and the context?

The canvas element holds the pixels and its size. The context holds the drawing state (colors, line width, transforms) and the drawing methods. You draw through the context, but the result shows up on the element.

## 6: What is a canvas pixel size compared to its CSS size?

The `width` and `height` attributes set the pixel size of the drawing surface. CSS `width` and `height` set how big the element looks on screen. If the two differ, the browser stretches the bitmap. A canvas with `width="400"` and a CSS width of `800px` looks blurry because each pixel is drawn twice as large.

## 7: How do you draw a filled rectangle?

Use `fillRect(x, y, width, height)`. The fill color comes from `fillStyle`.

```js
ctx.fillStyle = "teal";
ctx.fillRect(10, 10, 100, 50);
```

## 8: How do you draw only the outline of a rectangle?

Use `strokeRect(x, y, width, height)`. The line color comes from `strokeStyle` and the thickness from `lineWidth`.

```js
ctx.strokeStyle = "black";
ctx.lineWidth = 2;
ctx.strokeRect(10, 10, 100, 50);
```

## 9: How do you erase part of a canvas?

Use `clearRect(x, y, width, height)`. It makes the pixels in that area transparent. To clear the whole canvas, pass 0, 0 and the canvas width and height. A common shortcut is `ctx.clearRect(0, 0, canvas.width, canvas.height)`.

## 10: What are fillStyle and strokeStyle?

They are properties on the context that set the color, gradient or pattern used by fill and stroke operations. You can set them to CSS color strings like `'red'` or `'#3366ff'`, or to a `CanvasGradient` or `CanvasPattern` object.

## 11: How do you draw a line?

Start a path with `beginPath()`, move to a point with `moveTo()`, add a line with `lineTo()`, and then call `stroke()`.

```js
ctx.beginPath();
ctx.moveTo(10, 10);
ctx.lineTo(200, 120);
ctx.stroke();
```

## 12: What does beginPath() do?

It starts a new path and throws away the previous one. If you skip it, a new `stroke()` call can redraw old segments too, and you get stray lines. Start each shape with `beginPath()`.

## 13: What is the difference between fill() and stroke()?

`fill()` fills the area enclosed by the current path. `stroke()` draws the outline of the path. A closed shape can use either or both. Open paths only make sense with `stroke()`, although `fill()` closes them for you.

## 14: How do you draw a circle or an arc?

Use `arc(x, y, radius, startAngle, endAngle, counterclockwise)`. Angles are in radians, so a full circle goes from `0` to `2 * Math.PI`.

```js
ctx.beginPath();
ctx.arc(150, 100, 40, 0, Math.PI * 2);
ctx.fillStyle = "orange";
ctx.fill();
```

## 15: How do you draw a rounded rectangle?

Use `roundRect(x, y, width, height, radii)`. It is part of the 2D context and is supported in current browsers. Build the path first, then call `fill()` or `stroke()`.

```js
ctx.beginPath();
ctx.roundRect(20, 20, 160, 80, 12);
ctx.fill();
```

## 16: What is the coordinate system of a canvas?

The origin (0, 0) is the top left corner. The x axis grows to the right and the y axis grows down. Units are pixels unless you change the transform.

## 17: How do you draw text on a canvas?

Use `fillText(text, x, y)` to draw filled text, or `strokeText(text, x, y)` for an outline. Set the font with `font`, and the alignment with `textAlign` and `textBaseline`.

```js
ctx.font = "24px sans-serif";
ctx.textAlign = "left";
ctx.textBaseline = "top";
ctx.fillText("Score: 10", 10, 10);
```

## 18: How do you measure text on a canvas?

Call `measureText(text)`. It returns a `TextMetrics` object with a `width` property. Use it to size or center text before you draw it.

```js
const metrics = ctx.measureText("Hello");
console.log(metrics.width);
```

## 19: How do you draw an image on a canvas?

Create an `Image` object (or get an existing `<img>` element, a video or another canvas), wait until it loads, and call `drawImage()`.

```js
const img = new Image();
img.src = "/photo.jpg";
img.onload = () => {
  ctx.drawImage(img, 0, 0);
};
```

## 20: What does drawImage() accept as the first argument?

It accepts an `HTMLImageElement`, an `HTMLVideoElement`, an `HTMLCanvasElement`, an `ImageBitmap`, an `OffscreenCanvas` or an `SVGImageElement`. The source must be loaded and ready, or the draw call does nothing useful.

## 21: How do you scale an image while you draw it?

Pass width and height after the x and y position. `ctx.drawImage(img, 0, 0, 200, 100)` draws the image stretched or shrunk to 200 by 100 pixels.

## 22: What does save() and restore() do?

`save()` pushes the current drawing state onto a stack. The state includes styles, line width, transform, clipping region and a few other settings. `restore()` pops the last saved state back. Use them to change styles inside a block of code and then go back to the old ones.

```js
ctx.save();
ctx.fillStyle = "red";
ctx.fillRect(0, 0, 50, 50);
ctx.restore();
// fillStyle is back to what it was before save()
```

## 23: What does the translate() method do?

It moves the origin of the canvas by the given x and y values. After `ctx.translate(100, 50)`, drawing at (0, 0) appears at (100, 50) on the canvas. It is a common way to draw relative to a center point.

## 24: What does rotate() take as an argument?

It takes an angle in radians. The rotation turns around the current origin. Call `translate()` first if you want the shape to rotate around its own center.

## 25: What does scale() do?

It multiplies the coordinate system by the x and y factors. `ctx.scale(2, 2)` makes everything you draw twice as big. Coordinates still refer to the same numbers, but they map to bigger areas.

## 26: How do you draw a gradient?

Create a gradient object with `createLinearGradient()` or `createRadialGradient()`, add color stops with `addColorStop()`, and assign it to `fillStyle` or `strokeStyle`.

```js
const gradient = ctx.createLinearGradient(0, 0, 200, 0);
gradient.addColorStop(0, "blue");
gradient.addColorStop(1, "white");
ctx.fillStyle = gradient;
ctx.fillRect(0, 0, 200, 100);
```

## 27: What is a pattern in the Canvas API?

A pattern is a `CanvasPattern` made with `createPattern(image, repetition)`. It repeats an image, canvas or video as a fill or stroke style. The repetition value can be `'repeat'`, `'repeat-x'`, `'repeat-y'` or `'no-repeat'`.

## 28: How do you draw a polygon?

Use `beginPath()`, then `moveTo()` to the first point, `lineTo()` to each other point, and `closePath()` to join the last point back to the first. Then call `fill()` or `stroke()`.

## 29: What does closePath() do?

It draws a straight line from the current point back to the start of the current subpath and closes the shape. `fill()` closes open subpaths automatically, but `stroke()` does not, so call `closePath()` when you want a closed outline.

## 30: How do you set the line width and line cap?

Set `lineWidth` to a number for the thickness. Set `lineCap` to `'butt'`, `'round'` or `'square'` to control how line ends look. Set `lineJoin` to `'miter'`, `'round'` or `'bevel'` to control how corners look.

## 31: What is globalAlpha?

It is a number from 0 to 1 that sets the opacity for everything you draw next. A value of 0.5 makes new drawings half transparent. It is part of the drawing state, so `save()` and `restore()` can change it.

## 32: What is globalCompositeOperation?

It controls how new shapes combine with the pixels already on the canvas. The default is `'source-over'`, which draws the new shape on top. Other values like `'multiply'`, `'destination-out'` and `'lighter'` produce different effects, such as erasing or blending colors.

## 33: How do you add a shadow to a drawing?

Set `shadowColor`, `shadowBlur`, `shadowOffsetX` and `shadowOffsetY` on the context before you draw. Set `shadowColor` to a color with alpha, or the shadow stays invisible. Shadows apply to fills, strokes, text and images.

## 34: What does a Path2D object do?

`Path2D` stores a path so you can reuse it. You build the path once and then pass it to `fill()`, `stroke()` or `clip()`. You can also create one from an SVG path string.

```js
const star = new Path2D("M10 10 L90 10 L50 90 Z");
ctx.fill(star);
```

## 35: How do you clip drawing to a region?

Build a path, then call `clip()`. Anything you draw after that only shows up inside the clipping region. Use `save()` and `restore()` around the clip so the clip is removed later.

```js
ctx.save();
ctx.beginPath();
ctx.arc(100, 100, 50, 0, Math.PI * 2);
ctx.clip();
ctx.fillRect(0, 0, 200, 200); // only the circle is filled
ctx.restore();
```

## 36: What is the difference between a canvas and an SVG graphic?

Canvas is a bitmap. You draw pixels and the browser forgets the shapes after drawing, so you need to redraw the whole scene each frame. SVG is a set of DOM elements that stay in the page and can be styled and queried. Canvas handles large numbers of moving objects better, and SVG is simpler for scalable graphics that need event handling per shape.

## 37: Does canvas remember the shapes you drew?

No. Once a shape is painted, the canvas keeps only the pixels. If you want to move or remove an object, you have to keep your own list of objects and draw the whole scene again.

## 38: How do you export the canvas as an image?

Call `toDataURL()` to get a base64 data URL, or `toBlob()` to get a `Blob` you can upload or save. You can pass a MIME type such as `'image/png'` or `'image/jpeg'`.

```js
canvas.toBlob((blob) => {
  const url = URL.createObjectURL(blob);
  console.log(url);
}, "image/png");
```

## 39: Why is toBlob() often better than toDataURL()?

`toBlob()` is asynchronous and gives you a binary `Blob`, so the main thread is not held up by a large string. `toDataURL()` runs synchronously and creates a big base64 string, which is slower and uses more memory for large canvases.

## 40: How do you read a single pixel from the canvas?

Use `getImageData(x, y, width, height)`. It returns an `ImageData` object. Its `data` property is a `Uint8ClampedArray` with four values per pixel: red, green, blue and alpha.

```js
const pixel = ctx.getImageData(10, 10, 1, 1).data;
console.log(pixel[0], pixel[1], pixel[2], pixel[3]);
```

## 41: What is ImageData?

`ImageData` holds the width, height and raw pixel data of a rectangle on the canvas. You can read it with `getImageData()`, change the bytes in `data`, and write it back with `putImageData()`.

## 42: What is the format of the pixel data array?

The array is a flat list of RGBA values, one byte each, in row order from the top left. A pixel at column x and row y in an image that is `width` pixels wide starts at index `(y * width + x) * 4`.

## 43: How do you draw a line with a dash pattern?

Set `setLineDash([dash, gap])` with an array of lengths. The pattern repeats along the line. Use `setLineDash([])` to go back to solid lines.

```js
ctx.setLineDash([10, 5]);
ctx.strokeRect(10, 10, 150, 80);
ctx.setLineDash([]);
```

## 44: What does the canvas element fallback content do?

Browsers that do not support canvas show the content between `<canvas>` and `</canvas>`. Put a short text description or a fallback image there. Modern browsers that support canvas ignore it.

```html
<canvas id="chart" width="400" height="200">
  Sales for the last six months, from 120 to 340.
</canvas>
```

## 45: How do you make text fit in a given width?

Measure the text with `measureText()`. If the width is too big, reduce the font size or cut the text, then draw again. Keep the logic in a small helper so you can reuse it.

## 46: What is the default textBaseline value?

The default is `'alphabetic'`. The text sits on a line that is the bottom of most letters, not counting descenders like g or p. Use `'top'` or `'middle'` if you want the coordinates to refer to other parts of the text.

## 47: How do you draw an image in grayscale?

Use the `filter` property on the context before you draw. Setting `ctx.filter = 'grayscale(100%)'` changes the next drawing operations. Check browser support before you rely on it, because Safari has been slow to add this property. For wider support, draw the image and then change its pixels with `getImageData()`.

```js
ctx.filter = "grayscale(100%)";
ctx.drawImage(img, 0, 0);
ctx.filter = "none";
```

## 48: What does getContext() return if the type is not supported?

It returns `null`. You should check the return value before you call any drawing method, especially on old browsers or in environments without canvas.

```js
const ctx = canvas.getContext("2d");
if (!ctx) {
  throw new Error("2D canvas is not supported here");
}
```

## 49: How do you know the mouse position on a canvas?

Listen for `mousemove` or `pointermove` on the canvas. The event gives `clientX` and `clientY` in page coordinates. Subtract the canvas position from `getBoundingClientRect()`, and scale by the ratio of the canvas width to its CSS width.

```js
canvas.addEventListener("pointermove", (event) => {
  const rect = canvas.getBoundingClientRect();
  const x = (event.clientX - rect.left) * (canvas.width / rect.width);
  const y = (event.clientY - rect.top) * (canvas.height / rect.height);
  console.log(x, y);
});
```

## 50: What is a simple way to make a canvas responsive to its container?

Keep the CSS width at 100 percent and set `canvas.width` and `canvas.height` from the element's size in JavaScript. Redraw when the window resizes. Changing the width or height attribute clears the canvas, so draw again after you resize it.

# Moderate Questions (51-100)

## 51: Why does a canvas look blurry on a high-DPI screen?

A high-DPI (retina) screen has more physical pixels than CSS pixels. If the canvas has the same pixel size as its CSS size, the browser stretches each canvas pixel over several device pixels, and lines and text look soft. The fix is to make the canvas bitmap bigger and scale the drawing context to match.

## 52: How do you make a canvas sharp on high-DPI screens?

Multiply the canvas `width` and `height` by `window.devicePixelRatio`, set the CSS size to the original values, and call `ctx.scale(ratio, ratio)` once.

```js
const ratio = window.devicePixelRatio || 1;
const cssWidth = 400;
const cssHeight = 300;

canvas.width = cssWidth * ratio;
canvas.height = cssHeight * ratio;
canvas.style.width = `${cssWidth}px`;
canvas.style.height = `${cssHeight}px`;

const ctx = canvas.getContext("2d");
ctx.scale(ratio, ratio);
```

## 53: Why does setting canvas.width clear the canvas?

Setting `width` or `height` resets the bitmap and also resets the context state, so the canvas becomes empty and the styles go back to their defaults. Set the size first, and then draw.

## 54: What is requestAnimationFrame used for on a canvas?

It runs a callback right before the browser paints the next frame. Use it to animate: clear the canvas, update positions, draw the scene, then ask for the next frame. The browser pauses it in hidden tabs and matches it to the display refresh rate.

```js
function frame(timestamp) {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  // update and draw here
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```

## 55: Why use requestAnimationFrame instead of setInterval for animation?

`requestAnimationFrame` syncs with the screen refresh, so you do not draw frames the screen will never show. It stops when the tab is hidden, which saves battery. `setInterval` runs on a fixed timer and can cause dropped or uneven frames.

## 56: How do you make an animation frame-rate independent?

Use the timestamp that `requestAnimationFrame` passes to its callback, or measure the time since the last frame. Multiply speeds by the elapsed time so an object moves the same distance per second on a 60 Hz screen and a 120 Hz screen.

```js
let last = 0;
function frame(now) {
  const dt = (now - last) / 1000; // seconds
  last = now;
  x += speed * dt;
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```

## 57: How do you stop a requestAnimationFrame loop?

Save the id that `requestAnimationFrame()` returns, and pass it to `cancelAnimationFrame()`.

```js
const id = requestAnimationFrame(frame);
// later
cancelAnimationFrame(id);
```

## 58: What is the difference between immediate mode and retained mode drawing?

The Canvas API is immediate mode. Each drawing call paints pixels right away and then the API forgets the shape. Retained mode APIs, such as SVG or a scene graph, keep objects that you can change and redraw later. With canvas, your code has to hold the state of each object and redraw it.

## 59: How do you draw a sprite sheet?

Load the sheet image once, then call the nine-argument form of `drawImage()`. It takes the source rectangle (sx, sy, sWidth, sHeight) and the destination rectangle (dx, dy, dWidth, dHeight). Pick a different source rectangle each frame to show the next animation frame.

```js
ctx.drawImage(sheet, frameX, 0, 64, 64, x, y, 64, 64);
```

## 60: What is image smoothing and how do you turn it off?

When an image is scaled, the browser smooths pixels with interpolation. For pixel art, that makes things look blurry. Set `ctx.imageSmoothingEnabled = false` to get sharp, nearest-neighbor scaling. Use `imageSmoothingQuality` to pick `'low'`, `'medium'` or `'high'` when smoothing is on.

## 61: How do you draw text with a web font?

Load the font first, usually with the CSS Font Loading API. Call `document.fonts.load('24px MyFont')` and wait for it, then draw. If you draw before the font loads, the browser uses a fallback font.

```js
await document.fonts.load('24px "MyFont"');
ctx.font = '24px "MyFont"';
ctx.fillText("Hello", 10, 40);
```

## 62: How do you wrap long text on a canvas?

The canvas does not wrap text for you. Split the string into words, measure each word and the line so far with `measureText()`, and start a new line when the width goes over the limit. Move the y position down by the line height for each new line.

## 63: What is the difference between fillText and strokeText?

`fillText()` fills the letter shapes with `fillStyle`. `strokeText()` draws only the outline with `strokeStyle` and `lineWidth`. You can call both on the same text to get an outlined, filled label.

## 64: How do you draw a dashed or dotted circle?

Use `setLineDash()` with a small dash and gap, then call `arc()` and `stroke()`. Reset the dash with `setLineDash([])` afterwards so later shapes are solid.

## 65: What does the globalCompositeOperation value 'destination-out' do?

It keeps the existing pixels only where the new shape does not cover them. The new shape acts like an eraser. A rectangle drawn with `'destination-out'` removes the pixels under it, which is a clean way to cut holes in a drawing.

## 66: How do you clear a canvas to a background color instead of transparent?

Fill the whole canvas with the color. `clearRect()` makes pixels transparent, so use `fillRect()` with the background color.

```js
ctx.fillStyle = "#ffffff";
ctx.fillRect(0, 0, canvas.width, canvas.height);
```

## 67: Can you copy a Path2D object?

You can copy a path into a new `Path2D` by passing another `Path2D` to the constructor. This is useful when you want to build a shape once and then reuse it with a different transform for each draw call.

## 68: How do you use the transform matrix directly?

Call `setTransform(a, b, c, d, e, f)` to replace the current matrix, or `transform(a, b, c, d, e, f)` to multiply it. `resetTransform()` puts the matrix back to the identity. The values are the usual 2D affine values: a and d scale, b and c skew and rotate, e and f move.

## 69: What does the getTransform() method return?

It returns a `DOMMatrix` object with the current transform. You can read its values, such as `a`, `d`, `e` and `f`, to find out how the canvas is scaled or moved at that point in your code.

## 70: Why do transforms affect hit testing?

Hit testing with `isPointInPath()` compares points in the coordinate system of the current transform at the time you call it. If you draw a shape after a transform, the stored path is in the transformed space. Keep that in mind when you check whether the mouse is over the shape.

## 71: How do you make a clicked shape respond to the mouse?

Keep a list of shapes with their paths or bounding boxes. On click, convert the mouse position to canvas coordinates, then test each shape with `ctx.isPointInPath(path, x, y)` or with a simple box check. Redraw after you change the selected state.

## 72: What does isPointInPath() do?

It returns `true` if the given point is inside the current path, or inside a `Path2D` you pass in. Use the fill rule argument, `'nonzero'` or `'evenodd'`, when the path crosses itself. Points on the outline are not counted as inside.

## 73: What does isPointInStroke() do?

It checks whether a point is on the stroke of a path, taking `lineWidth` into account. Use it for hit testing thin lines, such as a click on a line in a chart.

## 74: What is the difference between drawing one big path and many small paths?

Each call to `fill()` or `stroke()` has overhead. Batching many segments into one path and calling `stroke()` once is usually faster than calling `stroke()` for each segment. Start the path with `beginPath()` and set styles before each batch, not for every segment.

## 75: How do you draw many objects quickly?

Batch operations that share the same style, avoid changing state inside a tight loop, and keep work per frame small. Use offscreen canvases to pre-draw static parts of the scene, and draw them once per frame with `drawImage()`.

## 76: What is a back buffer or offscreen canvas for static parts of a scene?

It is a second canvas that you draw to in memory. You render the static background or sprites there once, and each frame you copy the result onto the visible canvas with `drawImage()`. This saves repeated work when the static parts do not change.

```js
const buffer = document.createElement("canvas");
buffer.width = canvas.width;
buffer.height = canvas.height;
const bufferCtx = buffer.getContext("2d");
drawBackground(bufferCtx);

function frame() {
  ctx.drawImage(buffer, 0, 0);
  // draw moving objects on top
  requestAnimationFrame(frame);
}
```

## 77: What does the willReadFrequently option do?

It is a context attribute you pass to `getContext()`. It tells the browser that you will call `getImageData()` often, so it keeps the canvas in CPU memory instead of GPU memory. Reading pixels from GPU-backed canvases is slow, so set it when your code reads pixels often.

```js
const ctx = canvas.getContext("2d", { willReadFrequently: true });
```

## 78: What is the cost of calling getImageData() in a loop?

Each call can force the browser to sync the GPU and copy the pixels to the CPU, which is slow. Read the pixels once, change them in a plain array, and write them back with `putImageData()` when you are done.

## 79: What does putImageData() do?

It writes an `ImageData` object back to the canvas at a given position. It replaces the pixels directly and ignores the current transform, compositing and shadows. That makes it fast, but you cannot use it to draw with blend modes.

## 80: How do you write a simple invert filter?

Read the pixels with `getImageData()`, loop through the array, change each red, green and blue value to 255 minus its value, leave alpha alone, then call `putImageData()`.

```js
const image = ctx.getImageData(0, 0, canvas.width, canvas.height);
const data = image.data;
for (let i = 0; i < data.length; i += 4) {
  data[i] = 255 - data[i];
  data[i + 1] = 255 - data[i + 1];
  data[i + 2] = 255 - data[i + 2];
}
ctx.putImageData(image, 0, 0);
```

## 81: Why should you not use a regular Array for pixel data?

A `Uint8ClampedArray` stores each value in one byte and clamps results to 0-255, so you never get out-of-range values. A normal array uses much more memory and needs extra code to clamp values.

## 82: What is a tainted canvas?

A canvas becomes tainted when you draw an image from another origin that does not send CORS headers allowing your page to read it. A tainted canvas can still display the image, but `getImageData()`, `toDataURL()` and `toBlob()` throw a `SecurityError`. The browser does this to stop scripts from reading private pixels.

## 83: How do you avoid a tainted canvas with an image from another server?

Set `img.crossOrigin = 'anonymous'` before you set `img.src`, and make sure the image server sends an `Access-Control-Allow-Origin` header that matches your page or `*`.

```js
const img = new Image();
img.crossOrigin = "anonymous";
img.src = "https://images.example.com/photo.jpg";
img.onload = () => ctx.drawImage(img, 0, 0);
```

## 84: What does the crossOrigin attribute set to 'use-credentials' mean?

It sends cookies and other credentials with the image request, and the server must reply with `Access-Control-Allow-Credentials: true` and a specific origin, not `*`. Use it only when the image needs a logged-in user to load.

## 85: What happens when you draw a video frame onto a canvas?

You can call `drawImage()` with a `<video>` element to copy the current frame. Draw inside a `requestAnimationFrame` loop, or use `requestVideoFrameCallback()` for frame-accurate timing. A video from another origin without CORS will also taint the canvas.

## 86: How do you draw an image in the browser without loading it twice?

Create the `Image` once, store it, and reuse it. Use `ImageBitmap`, created with `createImageBitmap()`, to decode the image ahead of time. Drawing an `ImageBitmap` is fast because the browser has already decoded it.

## 87: What does createImageBitmap() do?

It asynchronously decodes an image, blob or canvas into an `ImageBitmap`. The result can be drawn with `drawImage()` and can be sent to a worker. Use it when you need to prepare images before your animation starts.

```js
const response = await fetch("/sprite.png");
const blob = await response.blob();
const bitmap = await createImageBitmap(blob);
ctx.drawImage(bitmap, 0, 0);
```

## 88: How do you release memory for an ImageBitmap?

Call `bitmap.close()` when you no longer need it. The browser can then free the decoded pixels right away instead of waiting for garbage collection.

## 89: What does getContextAttributes() show?

It returns the attributes the context was created with, such as `alpha`, `desynchronized`, `colorSpace` and `willReadFrequently`. It helps you confirm which options the browser accepted.

## 90: What does the alpha: false option do?

It tells the browser the canvas is opaque, so it does not have to keep the alpha channel. This can make drawing faster. Pass it to `getContext('2d', { alpha: false })` only when you fill the background yourself, because the canvas starts black.

## 91: How do you draw a bar chart on a canvas?

Compute each bar's height from the data and the canvas height, then draw each bar with `fillRect()`. Draw axes with `beginPath()`, `moveTo()`, `lineTo()` and `stroke()`, and add labels with `fillText()`. Keep the scale values in one helper so the math is in one place.

## 92: How do you draw a line chart?

Map each data point to an x and y position on the canvas. Start a path at the first point with `moveTo()`, then add a `lineTo()` for each following point, and call `stroke()`. Draw the points as small circles with `arc()` if you want markers.

## 93: How do you draw a pie chart?

For each slice, start at the center with `moveTo()`, draw an arc with `arc()` from the previous angle to the new angle, close the path, and fill it with a different color. The angle of a slice is its value divided by the total, times `2 * Math.PI`.

## 94: What is a good way to organize canvas drawing code?

Keep a single state object for the data and the view, a function that updates the state, and a function that draws the state. Keep drawing functions free of side effects where you can, and call `save()` and `restore()` inside each small draw function so styles do not leak.

## 95: How do you draw a grid on the canvas?

Use a loop that moves from the top to the bottom with fixed steps, and draw each horizontal line with `moveTo()` and `lineTo()`. Do the same for vertical lines. Call `stroke()` once after the loop, with `lineWidth` set to 1 for thin lines.

For sharp 1-pixel lines, offset the coordinates by 0.5. A line at x = 10 with `lineWidth = 1` straddles two pixels and looks blurry.

## 96: How do you handle canvas touch events?

Canvas gets no special touch events. Use pointer events (`pointerdown`, `pointermove`, `pointerup`) so mouse, touch and pen work the same way. Set `touch-action: none` in CSS if you need to stop the page from scrolling while the user drags on the canvas.

## 97: What does the touch-action CSS property do for a canvas game?

It controls which gestures the browser handles itself, such as panning or pinch zoom. Set `touch-action: none` on the canvas to get all pointer moves in your code. Without it, the browser may cancel pointer events once it starts scrolling.

## 98: How do you draw a text label that follows the mouse?

Keep the last mouse position from a pointer event. In your render loop, draw the text at that position with `fillText()`. Use `measureText()` to add a background box behind the text that matches its width.

## 99: How do you handle keyboard input for a canvas game?

Canvas does not get focus unless you make it focusable. Add `tabindex="0"` to the canvas element, then listen for `keydown` and `keyup` on the canvas or on `window`. Keep the pressed keys in a set and read it in the animation loop.

## 100: How do you test a canvas drawing?

Compare the pixels, not the code. Use `getImageData()` to check specific pixels after a draw, or compare `toDataURL()` output with a saved image. For visual changes, use a headless browser test with screenshots, such as Playwright, and set a tolerance for small anti-aliasing differences.

# Advanced Questions (101-150)

## 101: What is an OffscreenCanvas?

`OffscreenCanvas` is a canvas that is not tied to the DOM. You can create it in the main thread or in a Web Worker, draw on it, and use the result without the page showing it. Its 2D context has most of the same drawing methods as the regular canvas.

```js
const offscreen = new OffscreenCanvas(256, 256);
const ctx = offscreen.getContext("2d");
ctx.fillRect(0, 0, 100, 100);
```

## 102: Why would you use OffscreenCanvas?

It lets you draw in a Web Worker, so heavy rendering does not block the main thread and the UI stays responsive. You can also create canvases that never appear on the page, such as for image processing or export.

## 103: How do you move a canvas drawing to a Web Worker?

Call `canvas.transferControlToOffscreen()` on a `<canvas>` element in the main thread. It returns an `OffscreenCanvas`. Send that object to a worker with `postMessage()` and list it in the transfer array. After the transfer, the main thread can no longer draw on the element directly.

```js
// main.js
const canvas = document.querySelector("canvas");
const offscreen = canvas.transferControlToOffscreen();
const worker = new Worker("render-worker.js");
worker.postMessage({ canvas: offscreen }, [offscreen]);
```

```js
// render-worker.js
self.onmessage = (event) => {
  const canvas = event.data.canvas;
  const ctx = canvas.getContext("2d");
  ctx.fillStyle = "purple";
  ctx.fillRect(0, 0, canvas.width, canvas.height);
};
```

## 104: What happens if you call transferControlToOffscreen() twice on the same canvas?

It throws an `InvalidStateError`. Once a canvas has been transferred, its control belongs to the offscreen canvas, and the element can't be transferred again. Check if you already transferred it before you call the method.

## 105: What does the list in postMessage's second argument do for OffscreenCanvas?

It is the transfer list. Passing the `OffscreenCanvas` in that list moves ownership to the worker instead of copying it. Without the transfer list, the message fails because the canvas cannot be cloned.

## 106: How do you know when an OffscreenCanvas is shown on the page?

You can't read that from the worker. The worker draws, and the browser composites the canvas into the page. If you need to know the size or sync with layout, send resize messages from the main thread to the worker and let the worker update its own canvas size.

## 107: How do you draw on an OffscreenCanvas in the main thread and show it later?

Create it with `new OffscreenCanvas(width, height)`, draw on it with `getContext('2d')`, and call `transferToImageBitmap()` to get an `ImageBitmap`. Draw that bitmap onto a visible canvas with `drawImage()`.

## 108: What is convertToBlob() on OffscreenCanvas?

It returns a promise that resolves to a `Blob`. You can pass a `type` and `quality` option, such as `{ type: 'image/png' }`. It is the OffscreenCanvas version of `toBlob()` and works in workers, where `toBlob()` is not available on the regular canvas.

```js
const blob = await offscreen.convertToBlob({ type: "image/png" });
```

## 109: Can a Web Worker use the DOM or the regular canvas element?

No. Workers do not have `document` or `window`, so they can't read the DOM or call `getContext()` on a `<canvas>` element. They can use `OffscreenCanvas` and `ImageBitmap`, which is how the rendering work gets into the worker.

## 110: How do you draw an image inside a worker?

Load the image in the worker with `fetch()`, then call `createImageBitmap(blob)` to decode it. Draw the result with `drawImage()` on an `OffscreenCanvas`. The worker does not need the DOM for any of these steps.

## 111: What is the difference between a canvas with a 2d context and a WebGL canvas in a worker?

Both use `OffscreenCanvas` in the same way. You get a context with `getContext('2d')` or `getContext('webgl2')`. The 2D context is simpler for shapes and text, and WebGL is better for large amounts of 3D or GPU work.

## 112: How do you keep the rendering loop running in a worker?

Try `requestAnimationFrame()` inside the worker first, and test it in the browsers you target, since worker support has differed between browsers. If it isn't available, have the main thread send a tick message on each of its own animation frames, or use a `setTimeout` loop with a fixed delay.

## 113: How do you send input events from the main thread to a worker canvas?

The main thread gets the pointer events. Read the data you need, such as `offsetX`, `offsetY`, the button and the key, and send it with `postMessage()`. The worker keeps the state and updates the drawing. Do not send the whole event object, because it can't be cloned.

## 114: What is a good message format for sending canvas updates to a worker?

Send small plain objects with a `type` field and only the data the worker needs, such as `{ type: 'pointer', x, y }`. Avoid sending large arrays on every frame. For big data, use transferable objects like `ArrayBuffer` in the transfer list.

## 115: How do you resize a canvas that was transferred to a worker?

Set `canvas.width` and `canvas.height` inside the worker, since that is the only place with control now. Send the new size from the main thread with `postMessage()`, and set the CSS size in the main thread so the layout stays right.

## 116: What is the difference between createImageBitmap and drawImage?

`drawImage()` draws a source right away on the current thread and may decode it while drawing. `createImageBitmap()` decodes asynchronously and returns an object you can reuse and send to workers. Use `createImageBitmap()` to prepare assets in advance.

## 117: What is ImageBitmapRenderingContext?

It is a context on a `<canvas>` element that displays an `ImageBitmap` with `transferFromImageBitmap()`. It can show bitmaps without copying pixels, which is useful for sending rendered frames from a worker to the page. It is simpler than `transferControlToOffscreen()` when you only need to show finished frames.

```js
const ctx = canvas.getContext("bitmaprenderer");
ctx.transferFromImageBitmap(bitmap);
```

## 118: How do you pass a canvas frame from a worker to the page without copying?

In the worker, call `offscreen.transferToImageBitmap()`, then post the bitmap to the main thread in the transfer list. The main thread draws it with `ImageBitmapRenderingContext.transferFromImageBitmap()` or `drawImage()`. The transfer moves the bitmap without a pixel copy.

## 119: How do you know if OffscreenCanvas is supported?

Check for the global. `typeof OffscreenCanvas !== 'undefined'` tells you if the constructor exists. Check `HTMLCanvasElement.prototype.transferControlToOffscreen` for the element method. Support for each method can still vary by browser version, so test the calls you need in the browsers you target.

## 120: How do you fall back when OffscreenCanvas is not supported?

Keep the drawing logic in a function that takes a context. Run it in the worker with an `OffscreenCanvas` when possible, or run it on the main thread with a regular canvas when the worker path is not available.

## 121: What does an ImageBitmap's close() method do?

It frees the memory held by the bitmap right away. Once closed, the bitmap can't be drawn again. Call it after you copy the bitmap to the screen, when you won't need it anymore.

## 122: How can you move a large amount of pixel data to a worker?

Create a `Uint8ClampedArray` or `ArrayBuffer` on the main thread and send it with the buffer in the transfer list. The buffer moves without copying, but the sender loses access to it. Use `ImageData` if you need the width and height along with the bytes.

## 123: What does structured clone mean for canvas data sent to workers?

`postMessage()` copies most JavaScript values with the structured clone algorithm. Plain objects, arrays, `Blob`, `ImageData` and `ImageBitmap` can be cloned or transferred. Functions, DOM nodes and class instances with methods can't. Keep messages to plain data.

## 124: How do you animate a canvas in a worker and report the frame rate?

Inside the worker, measure the time between `requestAnimationFrame` callbacks and keep a rolling average. Send the average to the main thread with `postMessage()` once per second, rather than every frame, so the messages don't slow the animation.

## 125: What is the performance impact of drawing a huge canvas?

A large canvas uses a lot of memory: width times height times 4 bytes, so 4096 by 4096 is about 64 MB for one layer. Filling and compositing large areas costs GPU time, and some devices have limits on canvas size. Keep canvases only as big as you need.

## 126: How do you avoid drawing things outside the visible area?

Keep the world size separate from the view size. Check each object's bounds against the visible rectangle before you draw it. This is called culling, and it saves a lot of work when the scene is large.

## 127: What is a dirty rectangle?

A dirty rectangle is the area of the canvas that changed since the last frame. You clear and redraw only that area instead of the whole canvas. It helps when most of the scene does not move, but it adds complexity, so measure first.

## 128: How do you find out what is slow in a canvas app?

Open the browser DevTools Performance panel and record a few seconds of animation. Look for long tasks in the main thread and time spent in drawing calls. Use `performance.now()` around your draw functions for quick measurements.

## 129: Why can switching between canvas state a lot be slow?

Each change to a state property, such as `fillStyle` or `font`, can cost a little work. Group draws by style, so you set each style once and draw many shapes before you change it again.

## 130: What causes a canvas to stop being hardware accelerated?

Some operations force the browser to move the canvas from the GPU to the CPU, such as calling `getImageData()` without `willReadFrequently`, or using some blend modes and filters. Once it falls back, drawing can get slower. Avoid these calls inside frame loops.

## 131: What is the difference between a canvas and a WebGL canvas for performance?

WebGL sends geometry and shaders to the GPU, so it is much faster for large numbers of sprites or 3D meshes. A 2D canvas is simpler and fast enough for moderate scenes. Choose WebGL when you need more than a few thousand moving objects.

## 132: How do you handle canvas resizing without a blurry result?

Use the high-DPI method from earlier: set the bitmap size to CSS size times device pixel ratio. Listen to `resize` and also watch the device pixel ratio with `matchMedia`, since moving a window between monitors can change it.

## 133: What is the ResizeObserver used for with a canvas?

It tells you when the element's box changes size, even if the change comes from CSS or a layout change and not from the window resizing. Use it to update the bitmap size and redraw the scene when the canvas container changes.

## 134: How do you draw accessible content inside a canvas?

The canvas is a single bitmap, so screen readers can't see what is drawn on it. Give it a short `aria-label` or `role="img"` when it shows an image, and add a description in a nearby text element or in the fallback content. For interactive canvases, provide the same controls and data in regular HTML elements.

## 135: What should go in the fallback content of a canvas?

Put a short text summary of the important information, such as the key values of a chart or the main action of a game. Keep it useful for people using screen readers, search engines and browsers without canvas support.

## 136: How do you make a canvas chart accessible for screen reader users?

Provide a data table or list with the same values near the chart. Link the chart and the table with `aria-describedby`, or use the `<details>` element to show the table. Mention the trend or main result in plain text so users don't have to read the bars.

## 137: How do you make keyboard controls work for a canvas game?

Make the canvas focusable with `tabindex="0"`, and handle `keydown` and `keyup`. Show the controls in visible text. Add a focus outline with CSS, because the browser's outline may be removed by your own styles.

## 138: What is the 'desynchronized' context option?

It is a hint that lets the browser show your drawing with less latency, for example in drawing apps or games with low-latency input. The browser may show partial frames, so it suits fast input more than smooth animation. Test on the target devices before you use it.

## 139: What does the colorSpace context option do?

It sets the color space of the canvas, such as `'srgb'` or `'display-p3'`. Use `'display-p3'` only when your colors come from a wide gamut source and the screen supports it, because the browser converts colors when it draws.

```js
const ctx = canvas.getContext("2d", { colorSpace: "display-p3" });
```

## 140: How do you save and load a canvas state in a game?

Don't save the canvas pixels in most cases. Save the game data, such as positions and scores, as plain JSON. Redraw the scene from that data when the game loads. Save a bitmap only for effects that are costly to redraw.

## 141: How do you make a canvas drawing look good when printed?

Render at a higher resolution, export with `toBlob()` at a sensible size, or use CSS `@media print` to show a generated image in place of the canvas. Check the output on paper, because screen colors don't always match printed colors.

## 142: How do you protect user images drawn to a canvas from being read by other sites?

You don't need to, because the browser blocks it with the tainted canvas rule. If your app must process images from users, host them on your own origin or allow the image server with CORS, so you can read the pixels safely.

## 143: What is the risk of letting users draw on a canvas and send it to a server?

Users can send big images or data that fill disk space, so check the size on the server. Also validate the data type and limit the request size. Treat the canvas data as untrusted input, especially if you show it to other users.

## 144: How do you prevent memory leaks in a canvas app?

Remove event listeners you added to the canvas and window when the view is destroyed. Cancel animation frames with `cancelAnimationFrame()`. Close `ImageBitmap` objects you no longer need, and drop references to old offscreen canvases so they can be freed.

## 145: What is a common cause of a blank canvas after drawing?

A common cause is drawing before the image has loaded, so `drawImage()` gets an image with no data. Another is a size of 0, because the canvas element has no width or height. A third is a state change from a previous draw, such as `globalAlpha = 0`, that stays in effect.

## 146: How do you debug a canvas drawing that looks wrong?

Check the context state first: `fillStyle`, `globalAlpha`, `globalCompositeOperation`, the transform and the clip. Draw a simple red rectangle at a known position to confirm the coordinates. Use `getTransform()` and `getImageData()` to check pixels at a point.

## 147: What does the image-rendering CSS property do for a canvas?

It controls how the browser scales the canvas bitmap when CSS stretches it. A small canvas shown at a large CSS size looks blurry by default. Set `image-rendering: pixelated` on the element to keep the pixels sharp. This is a display setting only and does not change what you draw.

```css
canvas.pixel-art {
  image-rendering: pixelated;
}
```

## 148: How do you check that canvas code runs the same in all browsers?

Use the features that are Baseline in current browsers, and test in Chrome, Firefox and Safari. Some APIs, such as `filter` or some `OffscreenCanvas` methods, have had different support history, so check the current support table for the methods you use.

## 149: How do you write a simple game loop with a fixed update step?

Keep an accumulator that adds the elapsed time each frame. While the accumulator is larger than the step size, run an update and subtract the step. Then draw once. This keeps the physics steady even when the frame rate changes.

```js
const STEP = 1 / 60;
let accumulator = 0;
let last = performance.now();

function frame(now) {
  accumulator += (now - last) / 1000;
  last = now;
  while (accumulator >= STEP) {
    update(STEP);
    accumulator -= STEP;
  }
  draw();
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```

## 150: What is the best way to start learning canvas for a real project?

Start with a small goal, such as a chart or a simple game. Learn the coordinate system, paths, transforms and the animation loop first. Then add high-DPI support, events and state handling. Read the MDN Canvas API docs as a reference, and build one feature at a time with a test page you can check visually.
