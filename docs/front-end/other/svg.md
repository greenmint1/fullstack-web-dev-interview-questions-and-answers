# SVG Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about SVG for web developers: 50 easy, 50 moderate and 50 advanced. The answers describe SVG as it works in modern browsers, using the SVG 2 spec that is in the Candidate Recommendation stage at the W3C, and the SVG 1.1 features that browsers still support in the same way. Code examples are in HTML, CSS and JavaScript.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is SVG?](#1-what-is-svg)
- [2: What is the difference between SVG and PNG or JPEG?](#2-what-is-the-difference-between-svg-and-png-or-jpeg)
- [3: What does a basic SVG file look like?](#3-what-does-a-basic-svg-file-look-like)
- [4: What is the viewBox attribute?](#4-what-is-the-viewbox-attribute)
- [5: What do width and height do on an SVG element?](#5-what-do-width-and-height-do-on-an-svg-element)
- [6: What does preserveAspectRatio do?](#6-what-does-preserveaspectratio-do)
- [7: What are the basic SVG shape elements?](#7-what-are-the-basic-svg-shape-elements)
- [8: How do you draw a rectangle with rounded corners?](#8-how-do-you-draw-a-rectangle-with-rounded-corners)
- [9: What is the path element?](#9-what-is-the-path-element)
- [10: What is a simple path command example?](#10-what-is-a-simple-path-command-example)
- [11: What do the fill and stroke attributes do?](#11-what-do-the-fill-and-stroke-attributes-do)
- [12: How do you draw a text element in SVG?](#12-how-do-you-draw-a-text-element-in-svg)
- [13: What is the g element used for?](#13-what-is-the-g-element-used-for)
- [14: What does the transform attribute do?](#14-what-does-the-transform-attribute-do)
- [15: How do you embed SVG in an HTML page?](#15-how-do-you-embed-svg-in-an-html-page)
- [16: What is the difference between an inline SVG and an SVG loaded with img?](#16-what-is-the-difference-between-an-inline-svg-and-an-svg-loaded-with-img)
- [17: What is the difference between fill and fill-opacity?](#17-what-is-the-difference-between-fill-and-fill-opacity)
- [18: How do you set a gradient in SVG?](#18-how-do-you-set-a-gradient-in-svg)
- [19: What is the defs element?](#19-what-is-the-defs-element)
- [20: What are the common ways to style SVG with CSS?](#20-what-are-the-common-ways-to-style-svg-with-css)
- [21: Can you use a class on SVG elements?](#21-can-you-use-a-class-on-svg-elements)
- [22: What is the xlink:href attribute, and what replaced it?](#22-what-is-the-xlinkhref-attribute-and-what-replaced-it)
- [23: What is the use element?](#23-what-is-the-use-element)
- [24: What is a stroke-linecap?](#24-what-is-a-stroke-linecap)
- [25: What is stroke-dasharray?](#25-what-is-stroke-dasharray)
- [26: How do you make an SVG responsive?](#26-how-do-you-make-an-svg-responsive)
- [27: What is the title element in SVG?](#27-what-is-the-title-element-in-svg)
- [28: What is the desc element?](#28-what-is-the-desc-element)
- [29: How do you give an inline SVG an accessible name?](#29-how-do-you-give-an-inline-svg-an-accessible-name)
- [30: When should an SVG be marked as decorative?](#30-when-should-an-svg-be-marked-as-decorative)
- [31: What does focusable="false" do on SVG?](#31-what-does-focusablefalse-do-on-svg)
- [32: What is the difference between a points attribute and a path?](#32-what-is-the-difference-between-a-points-attribute-and-a-path)
- [33: What does the viewBox do to stroke width?](#33-what-does-the-viewbox-do-to-stroke-width)
- [34: What is the image element in SVG?](#34-what-is-the-image-element-in-svg)
- [35: What is the foreignObject element?](#35-what-is-the-foreignobject-element)
- [36: How do you hide an SVG element without removing it?](#36-how-do-you-hide-an-svg-element-without-removing-it)
- [37: What does the fill-rule attribute do?](#37-what-does-the-fill-rule-attribute-do)
- [38: What is the id attribute used for in SVG?](#38-what-is-the-id-attribute-used-for-in-svg)
- [39: What is the difference between an SVG icon sprite and separate files?](#39-what-is-the-difference-between-an-svg-icon-sprite-and-separate-files)
- [40: What is the symbol element?](#40-what-is-the-symbol-element)
- [41: What does the opacity attribute do on a group?](#41-what-does-the-opacity-attribute-do-on-a-group)
- [42: How do you change the cursor over an SVG shape?](#42-how-do-you-change-the-cursor-over-an-svg-shape)
- [43: What is the difference between a CSS color and an SVG presentation attribute?](#43-what-is-the-difference-between-a-css-color-and-an-svg-presentation-attribute)
- [44: How do you add a shadow to an SVG shape?](#44-how-do-you-add-a-shadow-to-an-svg-shape)
- [45: What is a clipPath?](#45-what-is-a-clippath)
- [46: What is a mask in SVG?](#46-what-is-a-mask-in-svg)
- [47: What is the difference between an SVG pattern and a gradient?](#47-what-is-the-difference-between-an-svg-pattern-and-a-gradient)
- [48: How do you add a title tooltip to a shape?](#48-how-do-you-add-a-title-tooltip-to-a-shape)
- [49: What is the difference between x and y and the transform attribute?](#49-what-is-the-difference-between-x-and-y-and-the-transform-attribute)
- [50: Where can you find a good free source of SVG icons?](#50-where-can-you-find-a-good-free-source-of-svg-icons)

### Moderate Questions (51-100)

- [51: How do you animate an SVG with CSS?](#51-how-do-you-animate-an-svg-with-css)
- [52: Why does an SVG element rotate around the wrong point?](#52-why-does-an-svg-element-rotate-around-the-wrong-point)
- [53: What is the SMIL animation syntax, and is it still used?](#53-what-is-the-smil-animation-syntax-and-is-it-still-used)
- [54: How do you animate an SVG with the Web Animations API?](#54-how-do-you-animate-an-svg-with-the-web-animations-api)
- [55: How does the stroke-dashoffset drawing animation work?](#55-how-does-the-stroke-dashoffset-drawing-animation-work)
- [56: How do you use JavaScript to change an SVG element?](#56-how-do-you-use-javascript-to-change-an-svg-element)
- [57: Why must you use setAttribute and not the property names for SVG?](#57-why-must-you-use-setattribute-and-not-the-property-names-for-svg)
- [58: How do you create an SVG element with JavaScript?](#58-how-do-you-create-an-svg-element-with-javascript)
- [59: What is getBBox and when do you use it?](#59-what-is-getbbox-and-when-do-you-use-it)
- [60: What is getBoundingClientRect on SVG?](#60-what-is-getboundingclientrect-on-svg)
- [61: How do you convert mouse coordinates into SVG coordinates?](#61-how-do-you-convert-mouse-coordinates-into-svg-coordinates)
- [62: What does pointer-events do in SVG?](#62-what-does-pointer-events-do-in-svg)
- [63: How do you make a larger click area for a thin line?](#63-how-do-you-make-a-larger-click-area-for-a-thin-line)
- [64: How do you attach an event listener to an SVG element?](#64-how-do-you-attach-an-event-listener-to-an-svg-element)
- [65: How do you use data attributes in SVG?](#65-how-do-you-use-data-attributes-in-svg)
- [66: How do you build a chart from SVG with JavaScript?](#66-how-do-you-build-a-chart-from-svg-with-javascript)
- [67: What is the difference between display none and visibility hidden for SVG?](#67-what-is-the-difference-between-display-none-and-visibility-hidden-for-svg)
- [68: How do you make an SVG path draw on scroll?](#68-how-do-you-make-an-svg-path-draw-on-scroll)
- [69: What is preserveAspectRatio on an image inside SVG?](#69-what-is-preserveaspectratio-on-an-image-inside-svg)
- [70: How do you load an external SVG and insert it inline with fetch?](#70-how-do-you-load-an-external-svg-and-insert-it-inline-with-fetch)
- [71: What does the <use> element do with external files?](#71-what-does-the-use-element-do-with-external-files)
- [72: What is the difference between a symbol and a g element inside defs?](#72-what-is-the-difference-between-a-symbol-and-a-g-element-inside-defs)
- [73: How do you make an SVG icon accessible when it is a button?](#73-how-do-you-make-an-svg-icon-accessible-when-it-is-a-button)
- [74: What is currentColor and why is it useful for icons?](#74-what-is-currentcolor-and-why-is-it-useful-for-icons)
- [75: How do you handle SVG in a dark mode theme?](#75-how-do-you-handle-svg-in-a-dark-mode-theme)
- [76: How do you optimize an SVG file before using it on a site?](#76-how-do-you-optimize-an-svg-file-before-using-it-on-a-site)
- [77: How do you make an SVG file smaller by hand?](#77-how-do-you-make-an-svg-file-smaller-by-hand)
- [78: What is the cost of many SVG elements on a page?](#78-what-is-the-cost-of-many-svg-elements-on-a-page)
- [79: How does the browser cache an SVG loaded through img?](#79-how-does-the-browser-cache-an-svg-loaded-through-img)
- [80: What MIME type should an SVG file be served with?](#80-what-mime-type-should-an-svg-file-be-served-with)
- [81: Why does an SVG show a black or blank image when loaded through CSS background?](#81-why-does-an-svg-show-a-black-or-blank-image-when-loaded-through-css-background)
- [82: How do you use an SVG as a CSS mask?](#82-how-do-you-use-an-svg-as-a-css-mask)
- [83: What is the difference between SVG filters and CSS filters?](#83-what-is-the-difference-between-svg-filters-and-css-filters)
- [84: How do you set the display of an SVG text with a web font?](#84-how-do-you-set-the-display-of-an-svg-text-with-a-web-font)
- [85: Why is text in SVG hard to translate or make accessible?](#85-why-is-text-in-svg-hard-to-translate-or-make-accessible)
- [86: What is the difference between SVG and Canvas for a web app?](#86-what-is-the-difference-between-svg-and-canvas-for-a-web-app)
- [87: How do you draw a dotted or dashed border around an SVG rectangle?](#87-how-do-you-draw-a-dotted-or-dashed-border-around-an-svg-rectangle)
- [88: What is the difference between a path with absolute and relative commands?](#88-what-is-the-difference-between-a-path-with-absolute-and-relative-commands)
- [89: How do you draw an arc in SVG?](#89-how-do-you-draw-an-arc-in-svg)
- [90: How do you convert a shape to a path so it can be animated?](#90-how-do-you-convert-a-shape-to-a-path-so-it-can-be-animated)
- [91: How do you animate the d attribute of a path?](#91-how-do-you-animate-the-d-attribute-of-a-path)
- [92: What is the viewBox origin and why would it not start at 0 0?](#92-what-is-the-viewbox-origin-and-why-would-it-not-start-at-0-0)
- [93: How do you center an SVG in a flex container?](#93-how-do-you-center-an-svg-in-a-flex-container)
- [94: How do you change the stacking order of SVG elements?](#94-how-do-you-change-the-stacking-order-of-svg-elements)
- [95: What does the paint-order property do?](#95-what-does-the-paint-order-property-do)
- [96: What are SVG markers?](#96-what-are-svg-markers)
- [97: How do you make a dash animation loop smoothly?](#97-how-do-you-make-a-dash-animation-loop-smoothly)
- [98: How do you convert SVG text to paths?](#98-how-do-you-convert-svg-text-to-paths)
- [99: What is the difference between the transform attribute and the CSS transform property?](#99-what-is-the-difference-between-the-transform-attribute-and-the-css-transform-property)
- [100: How do you debug an SVG that does not show on the page?](#100-how-do-you-debug-an-svg-that-does-not-show-on-the-page)

### Advanced Questions (101-150)

- [101: Why is SVG a security risk when users can upload it?](#101-why-is-svg-a-security-risk-when-users-can-upload-it)
- [102: How do you safely handle user-uploaded SVG files?](#102-how-do-you-safely-handle-user-uploaded-svg-files)
- [103: How do you sanitize SVG in the browser?](#103-how-do-you-sanitize-svg-in-the-browser)
- [104: Why is loading an SVG with img safer than inline SVG?](#104-why-is-loading-an-svg-with-img-safer-than-inline-svg)
- [105: What does an SVG-based XSS payload look like?](#105-what-does-an-svg-based-xss-payload-look-like)
- [106: How does a Content Security Policy affect inline SVG?](#106-how-does-a-content-security-policy-affect-inline-svg)
- [107: What is the external resource risk in SVG?](#107-what-is-the-external-resource-risk-in-svg)
- [108: How does SVG behave in a Node.js backend when you need to render it?](#108-how-does-svg-behave-in-a-nodejs-backend-when-you-need-to-render-it)
- [109: What is the SVG 2 status and what does it change for developers?](#109-what-is-the-svg-2-status-and-what-does-it-change-for-developers)
- [110: How does the browser render SVG and what does the render pipeline look like?](#110-how-does-the-browser-render-svg-and-what-does-the-render-pipeline-look-like)
- [111: How do you avoid layout thrashing when updating many SVG elements?](#111-how-do-you-avoid-layout-thrashing-when-updating-many-svg-elements)
- [112: Why are SVG filters slow on large elements?](#112-why-are-svg-filters-slow-on-large-elements)
- [113: What is the cost of animating an SVG attribute with JavaScript?](#113-what-is-the-cost-of-animating-an-svg-attribute-with-javascript)
- [114: How do you make an SVG chart accessible for screen readers?](#114-how-do-you-make-an-svg-chart-accessible-for-screen-readers)
- [115: How do you make interactive SVG elements keyboard accessible?](#115-how-do-you-make-interactive-svg-elements-keyboard-accessible)
- [116: How does the prefers-reduced-motion media query apply to SVG animations?](#116-how-does-the-prefers-reduced-motion-media-query-apply-to-svg-animations)
- [117: How do you build an animated icon that works without JavaScript?](#117-how-do-you-build-an-animated-icon-that-works-without-javascript)
- [118: What is the difference between SVG symbols with use and inlining the whole SVG each time?](#118-what-is-the-difference-between-svg-symbols-with-use-and-inlining-the-whole-svg-each-time)
- [119: How do you keep an icon sprite from breaking when used across many pages?](#119-how-do-you-keep-an-icon-sprite-from-breaking-when-used-across-many-pages)
- [120: How do you handle IDs when you copy inline SVG into several places on one page?](#120-how-do-you-handle-ids-when-you-copy-inline-svg-into-several-places-on-one-page)
- [121: What is the problem with gradients inside a hidden SVG in some browsers?](#121-what-is-the-problem-with-gradients-inside-a-hidden-svg-in-some-browsers)
- [122: How do you build a responsive data visualization in SVG?](#122-how-do-you-build-a-responsive-data-visualization-in-svg)
- [123: What are the pros and cons of SVG for maps?](#123-what-are-the-pros-and-cons-of-svg-for-maps)
- [124: How do you handle very large SVG files like a large map?](#124-how-do-you-handle-very-large-svg-files-like-a-large-map)
- [125: What is the difference between SVG and Canvas for hit testing?](#125-what-is-the-difference-between-svg-and-canvas-for-hit-testing)
- [126: How do you design an SVG component library for a large app?](#126-how-do-you-design-an-svg-component-library-for-a-large-app)
- [127: How do you generate React or Vue components from SVG files at build time?](#127-how-do-you-generate-react-or-vue-components-from-svg-files-at-build-time)
- [128: What is the role of the preserveAspectRatio attribute in responsive art direction?](#128-what-is-the-role-of-the-preserveaspectratio-attribute-in-responsive-art-direction)
- [129: What is the difference between SVG and HTML for layout?](#129-what-is-the-difference-between-svg-and-html-for-layout)
- [130: How do you export an inline SVG as a downloadable file?](#130-how-do-you-export-an-inline-svg-as-a-downloadable-file)
- [131: Why does an exported SVG lose its CSS styling?](#131-why-does-an-exported-svg-lose-its-css-styling)
- [132: How do you convert an SVG to PNG in the browser?](#132-how-do-you-convert-an-svg-to-png-in-the-browser)
- [133: What is a tainted canvas and does it affect SVG to PNG?](#133-what-is-a-tainted-canvas-and-does-it-affect-svg-to-png)
- [134: How do you render SVG text with a custom font when converting to PNG?](#134-how-do-you-render-svg-text-with-a-custom-font-when-converting-to-png)
- [135: How do you handle SVG with a viewBox and no width or height?](#135-how-do-you-handle-svg-with-a-viewbox-and-no-width-or-height)
- [136: What is a layout shift risk when loading SVG images?](#136-what-is-a-layout-shift-risk-when-loading-svg-images)
- [137: How do you use SVG favicons?](#137-how-do-you-use-svg-favicons)
- [138: How does a CSS media query inside an SVG work?](#138-how-does-a-css-media-query-inside-an-svg-work)
- [139: What happens with SVG and the device pixel ratio?](#139-what-happens-with-svg-and-the-device-pixel-ratio)
- [140: What is the difference between SVG and a CSS background image for icons?](#140-what-is-the-difference-between-svg-and-a-css-background-image-for-icons)
- [141: How do you lazy load SVG images?](#141-how-do-you-lazy-load-svg-images)
- [142: How do you reduce the cost of SVG filters in an animation?](#142-how-do-you-reduce-the-cost-of-svg-filters-in-an-animation)
- [143: What is the effect of will-change on SVG elements?](#143-what-is-the-effect-of-will-change-on-svg-elements)
- [144: How do you test SVG rendering across browsers?](#144-how-do-you-test-svg-rendering-across-browsers)
- [145: How do you test SVG output from a chart library in a unit test?](#145-how-do-you-test-svg-output-from-a-chart-library-in-a-unit-test)
- [146: How do you make an SVG work with server-side rendering in React?](#146-how-do-you-make-an-svg-work-with-server-side-rendering-in-react)
- [147: What is a hydration mismatch with SVG and how do you avoid it?](#147-what-is-a-hydration-mismatch-with-svg-and-how-do-you-avoid-it)
- [148: How do you handle the cost of SVG in a long list, such as a table of icons?](#148-how-do-you-handle-the-cost-of-svg-in-a-long-list-such-as-a-table-of-icons)
- [149: How do you design a secure pipeline for SVG uploads in a Node.js app?](#149-how-do-you-design-a-secure-pipeline-for-svg-uploads-in-a-nodejs-app)
- [150: How would you decide between SVG, Canvas, WebGL and a raster image for a new feature?](#150-how-would-you-decide-between-svg-canvas-webgl-and-a-raster-image-for-a-new-feature)

---

# Easy Questions (1-50)

## 1: What is SVG?

SVG stands for Scalable Vector Graphics. It is an XML-based format for drawing shapes, lines, text and images. Because it stores shapes as math instead of pixels, it looks sharp at any size.

## 2: What is the difference between SVG and PNG or JPEG?

SVG is a vector format. It stores instructions such as "draw a circle at this point with this radius". PNG and JPEG are raster formats that store a grid of pixels. SVG scales without blur, is usually small for simple graphics, and can be styled with CSS. Raster formats are better for photos.

## 3: What does a basic SVG file look like?

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="120" height="120" viewBox="0 0 120 120">
  <circle cx="60" cy="60" r="50" fill="teal" />
</svg>
```

The `xmlns` attribute is needed when the SVG is saved as a standalone `.svg` file. Inside HTML it is optional.

## 4: What is the viewBox attribute?

The `viewBox` sets the coordinate system of the SVG. It takes four numbers: min-x, min-y, width and height. For example, `viewBox="0 0 100 100"` means you can draw from 0 to 100 on both axes, no matter what the rendered size is.

## 5: What do width and height do on an SVG element?

They set the size of the element on the page. If you leave them out, the SVG takes the size of its container in many cases, and the `viewBox` controls how the drawing fits inside. Setting only the `viewBox` and letting CSS set the size is a common approach for responsive icons.

## 6: What does preserveAspectRatio do?

It controls how the drawing fits when the `viewBox` and the element have different proportions. The default is `xMidYMid meet`, which keeps the shape proportional and centers it. `none` stretches the drawing to fill the box, which often distorts it.

## 7: What are the basic SVG shape elements?

The basic shapes are `<rect>`, `<circle>`, `<ellipse>`, `<line>`, `<polyline>`, `<polygon>` and `<path>`. The `<path>` element can draw any shape, so it is the most flexible one.

## 8: How do you draw a rectangle with rounded corners?

Use `<rect>` with `rx` and `ry`:

```xml
<svg viewBox="0 0 200 100" width="200" height="100">
  <rect x="10" y="10" width="180" height="80" rx="12" ry="12" fill="#f4b400" />
</svg>
```

If you set only `rx`, the browser uses the same value for `ry`.

## 9: What is the path element?

`<path>` draws a shape from a string of commands in its `d` attribute. Commands like `M` (move to), `L` (line to), `C` (cubic curve) and `Z` (close the shape) tell the browser where to draw. It is the element that tools like Figma and Illustrator export most often.

## 10: What is a simple path command example?

```xml
<path d="M 10 80 L 50 10 L 90 80 Z" fill="none" stroke="black" />
```

This draws a triangle. `M` moves the pen to (10, 80), the two `L` commands draw lines to the other points, and `Z` closes the shape back to the start.

## 11: What do the fill and stroke attributes do?

`fill` sets the color inside a shape and `stroke` sets the color of its outline. `stroke-width` sets how thick the outline is. Setting `fill="none"` makes a shape with only an outline.

## 12: How do you draw a text element in SVG?

Use the `<text>` element with `x` and `y` for the starting position:

```xml
<svg viewBox="0 0 200 60">
  <text x="10" y="40" font-size="24" font-family="sans-serif">Hello</text>
</svg>
```

Text inside SVG does not wrap automatically. You need to split lines yourself with `<tspan>` elements.

## 13: What is the g element used for?

`<g>` groups elements together. You can apply a `transform`, a class, a fill or other attributes to the whole group, and each child inherits the styles that the group sets. It does not draw anything by itself.

## 14: What does the transform attribute do?

`transform` moves, rotates, scales or skews an element. Common functions are `translate()`, `rotate()`, `scale()` and `skewX()`:

```xml
<rect x="0" y="0" width="40" height="40" transform="translate(50 20) rotate(45)" />
```

The transforms run from right to left in the order they are written.

## 15: How do you embed SVG in an HTML page?

You can write the `<svg>` tag directly in HTML, use an `<img>` tag that points to a `.svg` file, or load it with CSS as a background image. Each method has different trade-offs for styling and scripting, which come up later in this file.

```html
<img src="/icons/logo.svg" alt="Company logo" width="120" height="40" />
```

## 16: What is the difference between an inline SVG and an SVG loaded with img?

An inline SVG is part of the HTML document, so CSS and JavaScript can reach its elements and it can use the page's styles. An SVG in an `<img>` tag is a separate document. It runs in a sandbox, so outside styles and scripts cannot change it, and it is usually cached like any image.

## 17: What is the difference between fill and fill-opacity?

`fill` sets the color and `fill-opacity` sets how see-through that color is, from 0 to 1. The `opacity` property affects the whole element, including its stroke. Use `fill-opacity` when you only want the fill to be transparent.

## 18: How do you set a gradient in SVG?

Define a `<linearGradient>` or `<radialGradient>` inside `<defs>`, give it an `id`, and then refer to it with `url(#id)`:

```xml
<svg viewBox="0 0 200 100">
  <defs>
    <linearGradient id="sky" x1="0" y1="0" x2="0" y2="1">
      <stop offset="0%" stop-color="#7ec8e3" />
      <stop offset="100%" stop-color="#1b4f72" />
    </linearGradient>
  </defs>
  <rect width="200" height="100" fill="url(#sky)" />
</svg>
```

## 19: What is the defs element?

`<defs>` holds reusable things such as gradients, patterns, filters, clip paths and symbols. The browser does not draw the content of `<defs>` directly. It only draws it when another element refers to it by `id`.

## 20: What are the common ways to style SVG with CSS?

Inline SVG accepts most CSS properties, such as `fill`, `stroke` and `transform`, plus class and id selectors. SVG has its own presentation attributes, and CSS overrides them:

```css
.icon {
  fill: #222;
  transition: fill 0.2s ease;
}
.icon:hover {
  fill: #0a84ff;
}
```

## 21: Can you use a class on SVG elements?

Yes. Add a `class` attribute to any SVG element and write CSS for it, the same as in HTML. This is the usual way to theme icons, for example changing colors in dark mode.

## 22: What is the xlink:href attribute, and what replaced it?

`xlink:href` was the old way to link to other resources in SVG, such as an image or a `<use>` target. SVG 2 uses the plain `href` attribute, and all current browsers support it. Use `href` in new code. Some older tools still output `xlink:href`.

## 23: What is the use element?

`<use>` copies an element defined elsewhere in the document and places it at a new position. It works like a reference, so you can reuse one shape many times without writing it again:

```xml
<svg viewBox="0 0 200 50">
  <defs>
    <circle id="dot" r="10" fill="crimson" />
  </defs>
  <use href="#dot" x="20" y="20" />
  <use href="#dot" x="60" y="20" />
</svg>
```

## 24: What is a stroke-linecap?

`stroke-linecap` sets the shape of the end of an open line. The values are `butt` (the default, flat end), `round` and `square`. For example, `stroke-linecap="round"` is common for line icons.

## 25: What is stroke-dasharray?

It creates a dashed line. You give it a list of lengths for dashes and gaps, such as `stroke-dasharray="8 4"`. It is also used for the drawing animation trick that is covered later.

## 26: How do you make an SVG responsive?

Set the `viewBox` and remove fixed `width` and `height`, or set `width: 100%` and `height: auto` in CSS:

```css
svg.responsive {
  width: 100%;
  height: auto;
  display: block;
}
```

The drawing scales with its container while keeping its proportions.

## 27: What is the title element in SVG?

`<title>` gives the SVG an accessible name. Put it as the first child of the `<svg>`. Browsers show it as a tooltip when the mouse hovers over the image, and screen readers can read it.

## 28: What is the desc element?

`<desc>` gives a longer text description of the image for screen readers. It is less common than `<title>`. Use it when the image needs more explanation than a short label.

## 29: How do you give an inline SVG an accessible name?

Add `role="img"` and `aria-labelledby` pointing to the `<title>` id, or set `aria-label` directly:

```html
<svg role="img" aria-labelledby="chart-title">
  <title id="chart-title">Sales grew 20 percent in 2026</title>
  <rect x="10" y="10" width="40" height="80" />
</svg>
```

## 30: When should an SVG be marked as decorative?

If the image only adds visual decoration and the page already says the same thing in text, hide it from screen readers with `aria-hidden="true"` or `focusable="false"` for IE-era compatibility. Do not add a title in that case.

## 31: What does focusable="false" do on SVG?

It stops older versions of Internet Explorer from putting focus on an SVG element. Modern browsers do not focus SVG by default, so you rarely need it today. It is harmless to keep for older clients.

## 32: What is the difference between a points attribute and a path?

`points` is used by `<polyline>` and `<polygon>` and takes a list of x and y pairs. `<path>` uses the `d` attribute and supports curves and arcs. Use `points` for simple straight-edged shapes and `d` for anything more complex.

## 33: What does the viewBox do to stroke width?

Stroke width is scaled with the rest of the drawing. If the `viewBox` is 0 0 24 24 and the element renders at 48px, a `stroke-width` of 2 becomes 4px on screen. Use `vector-effect="non-scaling-stroke"` if you want the stroke to keep its size.

## 34: What is the image element in SVG?

`<image>` places a bitmap or another SVG inside the drawing. It takes `href`, `x`, `y`, `width` and `height`:

```xml
<image href="/photos/team.jpg" x="0" y="0" width="200" height="120" preserveAspectRatio="xMidYMid slice" />
```

## 35: What is the foreignObject element?

`<foreignObject>` holds HTML inside an SVG. It lets you use normal HTML elements such as a `<div>` or a form field inside a drawing. Some browsers and renderers handle it differently, so test it in each target browser.

## 36: How do you hide an SVG element without removing it?

Use CSS `display: none` to remove it from layout and rendering, or `visibility: hidden` to keep its space. `opacity: 0` keeps it clickable. Pick the one that matches what you need.

## 37: What does the fill-rule attribute do?

`fill-rule` decides which areas count as inside a shape when a path crosses itself. `nonzero` is the default. `evenodd` makes overlapping areas empty, which is useful for drawing shapes with holes.

## 38: What is the id attribute used for in SVG?

`id` gives an element a name. You use it to refer to the element from CSS, JavaScript, `<use>`, gradients and clip paths. IDs must be unique in the whole HTML page when you use inline SVG.

## 39: What is the difference between an SVG icon sprite and separate files?

A sprite puts many icons into one SVG file, usually using `<symbol>` elements, and each icon is referenced with `<use>`. This means one network request for all icons. Separate files need one request each, but they are easier to cache one by one.

## 40: What is the symbol element?

`<symbol>` defines a reusable graphic that is not drawn until another element uses it. It has its own `viewBox`, so it fits well in icon sprites. Use `<use href="#icon-name" />` to draw it.

## 41: What does the opacity attribute do on a group?

Setting `opacity` on a `<g>` fades the whole group as one unit. Overlapping children do not show darker where they overlap, which is the effect you usually want.

## 42: How do you change the cursor over an SVG shape?

Use the CSS `cursor` property on the element, the same as for HTML elements:

```css
.clickable-dot {
  cursor: pointer;
}
```

## 43: What is the difference between a CSS color and an SVG presentation attribute?

Presentation attributes like `fill="red"` are default values. CSS rules override them. This means a style sheet can change the color even when the SVG has a `fill` attribute. Using CSS for styling is the more flexible approach.

## 44: How do you add a shadow to an SVG shape?

Use a `<filter>` with `feDropShadow`. This filter primitive is part of the SVG 2 filter effects and is supported in current browsers:

```xml
<svg viewBox="0 0 120 120">
  <defs>
    <filter id="shadow">
      <feDropShadow dx="2" dy="4" stdDeviation="3" flood-opacity="0.4" />
    </filter>
  </defs>
  <circle cx="60" cy="60" r="40" fill="#e67e22" filter="url(#shadow)" />
</svg>
```

## 45: What is a clipPath?

`<clipPath>` hides parts of an element outside a shape. You define the shape inside `<clipPath>`, give it an `id`, and then use `clip-path="url(#id)"` on the element to clip:

```xml
<clipPath id="round">
  <circle cx="50" cy="50" r="40" />
</clipPath>
<image href="/photo.jpg" width="100" height="100" clip-path="url(#round)" />
```

## 46: What is a mask in SVG?

A `<mask>` uses the brightness of its content to decide how see-through the masked element is. White areas show, black areas hide and gray areas are partly see-through. A clipPath has hard edges, while a mask can have soft edges.

## 47: What is the difference between an SVG pattern and a gradient?

A `<pattern>` repeats a small drawing across a shape, such as dots or stripes. A gradient blends colors smoothly from one point to another. Both are set as the `fill` of a shape with `url(#id)`.

## 48: How do you add a title tooltip to a shape?

Put a `<title>` element inside the shape. Browsers show its text when the user hovers over the shape:

```xml
<circle cx="30" cy="30" r="20" fill="green">
  <title>Completed tasks: 12</title>
</circle>
```

## 49: What is the difference between x and y and the transform attribute?

`x` and `y` set the position of some elements, such as `<rect>`, `<text>`, `<image>` and `<use>`. They do not work on every element. `transform` moves any element, including groups and circles, and it can also rotate and scale. Use `x` and `y` for simple placement and `transform` for everything else.

## 50: Where can you find a good free source of SVG icons?

Icon libraries such as Lucide, Heroicons, Font Awesome (free tier) and Tabler Icons publish SVG files under open licenses. Always check the license before using an icon in a product. Many of these libraries use `viewBox="0 0 24 24"` with a stroke-based style, which makes them easy to style with CSS.

# Moderate Questions (51-100)

## 51: How do you animate an SVG with CSS?

Set a CSS `transition` on a property such as `fill`, `transform` or `opacity`, and change the value on hover or with a class. For keyframe animations, use `@keyframes` with the same properties:

```css
.spinner {
  animation: spin 1s linear infinite;
  transform-origin: 50% 50%;
  transform-box: fill-box;
}
@keyframes spin {
  to {
    transform: rotate(360deg);
  }
}
```

`transform-box: fill-box` makes the origin relative to the shape, so it spins around its own center.

## 52: Why does an SVG element rotate around the wrong point?

By default, CSS transforms on SVG elements use the top-left of the SVG viewport as the origin. Set `transform-box: fill-box` and `transform-origin: center` on the element so it rotates around its own center.

## 53: What is the SMIL animation syntax, and is it still used?

SMIL uses elements such as `<animate>`, `<animateTransform>` and `<set>` inside the SVG. Browsers still support it, but the spec has deprecated it. Most teams now use CSS animations, the Web Animations API or a library:

```xml
<circle cx="20" cy="20" r="10">
  <animate attributeName="r" from="10" to="30" dur="1s" repeatCount="indefinite" />
</circle>
```

## 54: How do you animate an SVG with the Web Animations API?

Call `element.animate()` from JavaScript. It takes a list of keyframes and a timing object, and it works on any SVG element:

```js
const dot = document.querySelector("#dot");
dot.animate(
  [{ transform: "translateX(0)" }, { transform: "translateX(100px)" }],
  { duration: 800, easing: "ease-in-out", fill: "forwards" },
);
```

## 55: How does the stroke-dashoffset drawing animation work?

Set `stroke-dasharray` to the total length of the path, and set `stroke-dashoffset` to the same value to hide it. Animate the offset to 0 and the line appears to draw itself:

```css
.draw path {
  stroke-dasharray: 300;
  stroke-dashoffset: 300;
  animation: draw 2s ease forwards;
}
@keyframes draw {
  to {
    stroke-dashoffset: 0;
  }
}
```

You can get the length with `path.getTotalLength()` in JavaScript.

## 56: How do you use JavaScript to change an SVG element?

Select the element with the normal DOM methods and change its attributes or style. SVG elements in inline SVG are part of the page, so `querySelector` works on them:

```js
const circle = document.querySelector("circle.status");
circle.setAttribute("fill", "#2ecc71");
circle.style.opacity = "0.8";
circle.classList.add("active");
```

## 57: Why must you use setAttribute and not the property names for SVG?

SVG attributes such as `cx` and `viewBox` are not always exposed as simple JavaScript properties. Some are read-only `SVGAnimatedLength` or `SVGAnimatedRect` objects, so their `.baseVal` or `.animVal` must be used. `setAttribute` works for all attributes and is the safest choice.

## 58: How do you create an SVG element with JavaScript?

Use `document.createElementNS` with the SVG namespace. Creating it with `createElement` makes an HTML element, which does not render as SVG:

```js
const SVG_NS = "http://www.w3.org/2000/svg";
const rect = document.createElementNS(SVG_NS, "rect");
rect.setAttribute("width", "50");
rect.setAttribute("height", "20");
document.querySelector("svg").appendChild(rect);
```

## 59: What is getBBox and when do you use it?

`getBBox()` returns the bounding box of an SVG element in its own coordinate system, with `x`, `y`, `width` and `height`. It is useful for centering a label or drawing a box around a shape. It ignores stroke width and transforms on the element itself.

## 60: What is getBoundingClientRect on SVG?

It returns the position of the element on the screen, in pixels, after all transforms and scaling. Use it for tooltips and hit areas that must line up with what the user sees. It includes the effect of CSS transforms.

## 61: How do you convert mouse coordinates into SVG coordinates?

Use `SVGSVGElement.createSVGPoint()` with the screen position, then transform it by the inverse of the element's screen CTM:

```js
function toSvgPoint(svg, event) {
  const pt = svg.createSVGPoint();
  pt.x = event.clientX;
  pt.y = event.clientY;
  return pt.matrixTransform(svg.getScreenCTM().inverse());
}
```

This is needed when the SVG is scaled or its `viewBox` is not 1:1 with pixels.

## 62: What does pointer-events do in SVG?

`pointer-events` decides whether an element receives mouse and touch events. The default is `visiblePainted`, so an element with `fill="none"` does not get clicks inside it. Use `pointer-events: all` or `stroke` to make a thin line easier to click.

## 63: How do you make a larger click area for a thin line?

Draw a second, wider line on top of the thin one with `stroke="transparent"` and a large `stroke-width`. Give it the event listeners and keep the visible line unchanged. Set `pointer-events="stroke"` if you want only the stroke to respond.

## 64: How do you attach an event listener to an SVG element?

Use `addEventListener` the same way as with HTML. Event delegation on the `<svg>` root works well for many shapes:

```js
const svg = document.querySelector("svg");
svg.addEventListener("click", (event) => {
  const target = event.target.closest("[data-id]");
  if (target) console.log("Clicked", target.dataset.id);
});
```

## 65: How do you use data attributes in SVG?

Add `data-*` attributes to elements and read them in JavaScript with `element.dataset`. This works in inline SVG and is a common way to link a shape to a record in your app.

## 66: How do you build a chart from SVG with JavaScript?

Compute each bar's height and position from the data, then create `<rect>` elements with `createElementNS`. Set the `viewBox` so the chart scales with its container. For large data sets, consider `<canvas>` because thousands of SVG nodes slow down the page.

## 67: What is the difference between display none and visibility hidden for SVG?

`display: none` removes the element from rendering and layout. `visibility: hidden` hides it but keeps it in the layout, and it still takes space. A hidden element with `visibility: hidden` does not get pointer events.

## 68: How do you make an SVG path draw on scroll?

Use the Scroll-driven Animations API with `animation-timeline: view()` or a scroll timeline. Link the `stroke-dashoffset` animation to the scroll position. Check browser support before using it in production, and add a fallback for browsers that do not support scroll timelines.

## 69: What is preserveAspectRatio on an image inside SVG?

It works the same way as on the root SVG. `xMidYMid slice` crops the image to fill the box, while `meet` shows the whole image with empty space around it. Use `slice` for backgrounds and `meet` for logos.

## 70: How do you load an external SVG and insert it inline with fetch?

Fetch the text, parse it with `DOMParser`, and append the `<svg>` element to the page. Check the source first, because inline SVG runs in the page context:

```js
async function loadIcon(url, container) {
  const text = await (await fetch(url)).text();
  const doc = new DOMParser().parseFromString(text, "image/svg+xml");
  const svg = doc.documentElement;
  container.replaceChildren(document.importNode(svg, true));
}
```

## 71: What does the <use> element do with external files?

`<use href="icons.svg#home" />` can point to an element in another file. This works across origins only if the server sends the right CORS headers in many browsers. Same-origin sprite files are the safe choice for most projects.

## 72: What is the difference between a symbol and a g element inside defs?

Both stay hidden until something references them with `<use>`. A `<symbol>` creates its own viewport and can have its own `viewBox`, so it scales like a small SVG. A `<g>` inside `<defs>` has no viewport, so its size and position come from the element that uses it. Use `<symbol>` for icons.

## 73: How do you make an SVG icon accessible when it is a button?

Put the icon inside a `<button>`, give the button an `aria-label`, and mark the SVG as decorative:

```html
<button type="button" aria-label="Close dialog">
  <svg aria-hidden="true" focusable="false" viewBox="0 0 24 24">
    <path d="M6 6l12 12M18 6L6 18" stroke="currentColor" stroke-width="2" />
  </svg>
</button>
```

The button has the name, so the icon does not need one.

## 74: What is currentColor and why is it useful for icons?

`currentColor` means the text color of the element. If you set `fill="currentColor"` or `stroke="currentColor"` in an icon, it takes the text color of its parent. This lets one icon follow the color of a button or a link without extra CSS.

## 75: How do you handle SVG in a dark mode theme?

Use CSS variables for the colors and set them in `prefers-color-scheme` or in a theme class:

```css
:root {
  --icon: #222;
}
@media (prefers-color-scheme: dark) {
  :root {
    --icon: #f5f5f5;
  }
}
.icon path {
  fill: var(--icon);
}
```

This works for inline SVG. An SVG in an `<img>` tag cannot read the page's CSS variables.

## 76: How do you optimize an SVG file before using it on a site?

Run it through SVGO, a Node.js tool that removes editor metadata, empty groups and unused IDs, and rounds numbers. Keep the `viewBox` and any `id` values you rely on:

```js
// svgo.config.mjs
export default {
  plugins: [
    { name: "preset-default", params: { overrides: { removeViewBox: false } } },
    "removeDimensions",
  ],
};
```

Run it with `npx svgo input.svg -o output.svg --config svgo.config.mjs`. Check that animations and IDs still work after optimizing.

## 77: How do you make an SVG file smaller by hand?

Round coordinates to fewer decimal places, remove editor-specific attributes such as `inkscape:*` and `sodipodi:*`, merge paths that share a style, and remove hidden layers. Use relative path commands like `l` and `c` when they give shorter strings.

## 78: What is the cost of many SVG elements on a page?

Each SVG element is part of the DOM. Thousands of nodes make layout, style recalculation and event handling slower. Simplify paths, merge shapes into one `<path>`, and use `<canvas>` or WebGL for very large data sets.

## 79: How does the browser cache an SVG loaded through img?

The SVG is fetched like any image and cached using normal HTTP cache rules. Use `Cache-Control` headers with a versioned file name to refresh it when it changes. Inline SVG is part of the HTML, so it is cached with the page instead.

## 80: What MIME type should an SVG file be served with?

Serve it as `image/svg+xml`. Browsers will not run it as an image or as an external `<use>` target with another type. Most servers set this correctly for `.svg` files, but check it when you configure a custom server or a CDN.

## 81: Why does an SVG show a black or blank image when loaded through CSS background?

Usually the SVG has no `viewBox` or width and height, or it uses a color that matches the background. Check the file in a browser by itself first. Set `background-size` on the element when the SVG needs a specific size.

## 82: How do you use an SVG as a CSS mask?

Use `mask-image` with the SVG file. The shape of the SVG becomes the visible area and the element's `background-color` fills it. This is a common way to make an icon that follows the theme color:

```css
.logo-mask {
  width: 48px;
  height: 48px;
  background-color: #0a84ff;
  -webkit-mask: url(/icons/logo.svg) no-repeat center / contain;
  mask: url(/icons/logo.svg) no-repeat center / contain;
}
```

## 83: What is the difference between SVG filters and CSS filters?

CSS filters such as `blur()` and `drop-shadow()` are short functions you apply with the `filter` property. SVG filters are built from `<filter>` and primitives like `feGaussianBlur` and `feColorMatrix`. SVG filters are more flexible, but they cost more to render.

## 84: How do you set the display of an SVG text with a web font?

Load the web font with `@font-face` in the page's CSS. Inline SVG uses the page's fonts, so `font-family` works as it does in HTML. An SVG loaded through `<img>` cannot use page fonts, so embed the font or convert the text to paths.

## 85: Why is text in SVG hard to translate or make accessible?

Text inside an SVG is not part of the normal document flow, so it does not wrap or reflow with the page. Screen readers may read it poorly if there is no `<title>`. For translations, keep the text in HTML when you can, and use `aria-label` on the SVG.

## 86: What is the difference between SVG and Canvas for a web app?

SVG keeps each shape in the DOM, so it is easy to style, select and make accessible. Canvas draws pixels and does not keep a scene graph, so it is faster for many moving objects. Use SVG for diagrams and charts with fewer than a few thousand nodes, and Canvas for games and dense data.

## 87: How do you draw a dotted or dashed border around an SVG rectangle?

Use `stroke-dasharray` on a `<rect>` with `fill="none"`. Set `stroke-linecap` to `round` for rounded dots:

```xml
<rect x="2" y="2" width="96" height="46" fill="none" stroke="#333" stroke-width="2"
      stroke-dasharray="1 6" stroke-linecap="round" />
```

## 88: What is the difference between a path with absolute and relative commands?

Uppercase commands such as `L` use absolute coordinates. Lowercase commands such as `l` use coordinates relative to the last point. Both draw the same shape, but relative commands make it easier to move a shape by changing one starting point.

## 89: How do you draw an arc in SVG?

Use the `A` command in a path with the radius, rotation, two flags and the end point: `A rx ry x-axis-rotation large-arc-flag sweep-flag x y`:

```xml
<path d="M 10 80 A 40 40 0 0 1 90 80" fill="none" stroke="black" />
```

The flags pick which of the possible arcs to draw, which is the part most people find confusing.

## 90: How do you convert a shape to a path so it can be animated?

Use a tool like Inkscape or Figma to convert shapes to paths, or use the SVG path of an icon directly. Paths can be morphed by animating the `d` attribute only when the two paths have the same number of commands in the same order.

## 91: How do you animate the d attribute of a path?

Use CSS `d: path()` in modern browsers, or the Web Animations API. The start and end paths need the same structure for smooth morphing:

```css
.blob {
  transition: d 0.6s ease;
}
.blob:hover {
  d: path("M10 10 L90 10 L90 90 L10 90 Z");
}
```

Browser support for the CSS `d` property has been growing, so check current support tables before you rely on it.

## 92: What is the viewBox origin and why would it not start at 0 0?

The `viewBox` can start at any x and y. For example, `viewBox="-10 -10 120 120"` adds a margin around a shape. Setting a negative origin is useful when a shape is cut off at the edge of the drawing.

## 93: How do you center an SVG in a flex container?

Give the parent `display: flex`, `align-items: center` and `justify-content: center`. Set the `<svg>` size with CSS, and the `viewBox` keeps the drawing proportional:

```css
.wrapper {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 200px;
}
.wrapper svg {
  width: 80px;
  height: auto;
}
```

## 94: How do you change the stacking order of SVG elements?

SVG has no `z-index`. Elements are drawn in the order they appear in the markup, so a later element sits on top. To move an element to the top in JavaScript, use `parent.appendChild(element)` to move it to the end.

## 95: What does the paint-order property do?

`paint-order` decides whether the fill, the stroke or the markers are drawn first. Setting `paint-order: stroke` puts the stroke under the fill, which is useful for text that needs an outline without making the letters look thinner:

```css
text.label {
  paint-order: stroke;
  stroke: white;
  stroke-width: 4px;
}
```

## 96: What are SVG markers?

Markers are small shapes placed at the start, middle and end of a path or line, such as arrowheads. You define them in a `<marker>` element and apply them with `marker-end="url(#arrow)"`. They are common in flow diagrams.

## 97: How do you make a dash animation loop smoothly?

Use a `stroke-dashoffset` that moves by exactly one full dash pattern length, and set `animation-timing-function: linear` with `infinite`. If the offset moves by a length that does not match the pattern, the animation jumps at the end of each cycle.

## 98: How do you convert SVG text to paths?

Use a design tool like Figma or Inkscape, or a command-line tool such as `svgo` with its `convertPathData` plugin on outlined text. This makes the text look the same everywhere, but the text can no longer be selected or read by screen readers.

## 99: What is the difference between the transform attribute and the CSS transform property?

The attribute uses the SVG syntax, such as `rotate(45 50 50)` with a center point. The CSS property uses the CSS syntax, such as `rotate(45deg)`, and it uses `transform-origin` and `transform-box` to set the center. CSS transforms can be animated with transitions and keyframes, while attributes cannot be animated with CSS.

## 100: How do you debug an SVG that does not show on the page?

Check that the `viewBox` and size are set, that the element has `fill` or `stroke`, and that it is not hidden by CSS or `opacity`. Open the element in browser DevTools and look at the computed size and position. Check the console for parse errors if the file is loaded through `<img>`.

# Advanced Questions (101-150)

## 101: Why is SVG a security risk when users can upload it?

An SVG is XML and can contain `<script>` elements, event attributes such as `onload`, and links to other resources. If the server serves an uploaded SVG from your own domain, the script runs with access to that site's cookies and storage. This is a common stored XSS path.

## 102: How do you safely handle user-uploaded SVG files?

Sanitize them on the server with a maintained library, serve them from a separate domain or with `Content-Disposition: attachment`, and set `Content-Security-Policy: default-src 'none'; style-src 'unsafe-inline'` on the response. Prefer converting them to raster images when you only need to display them.

## 103: How do you sanitize SVG in the browser?

Use DOMPurify with its SVG profile. It removes scripts, event handler attributes and dangerous URLs:

```js
import DOMPurify from "dompurify";

const clean = DOMPurify.sanitize(userSvgString, {
  USE_PROFILES: { svg: true, svgFilters: true },
});
container.innerHTML = clean;
```

Sanitizing in the browser is a second layer of defense. Keep server-side checks too.

## 104: Why is loading an SVG with img safer than inline SVG?

An SVG in an `<img>` tag does not run scripts and cannot load external resources, so it is safer for user content. Inline SVG is part of the page and runs in the page's security context, so it needs sanitizing.

## 105: What does an SVG-based XSS payload look like?

A typical payload is `<svg onload="alert(1)">` or `<svg><script>alert(1)</script></svg>` placed into HTML using `innerHTML`. Scripts inserted with `innerHTML` do not run, but event handler attributes do. This is why you should never insert untrusted SVG with `innerHTML` without sanitizing it.

## 106: How does a Content Security Policy affect inline SVG?

A strict CSP that blocks inline scripts also blocks event handler attributes such as `onclick` inside SVG. Inline SVG styles can still be blocked if you forbid inline `style` attributes. Use nonces or hashes if you need scripts, and move styles into external files.

## 107: What is the external resource risk in SVG?

An SVG can reference images, fonts and `<use>` targets on other servers. A tracker or a remote image can run when the SVG renders, which leaks the viewer's IP address and may expose data in query strings. Block external references in files you accept from users.

## 108: How does SVG behave in a Node.js backend when you need to render it?

Use a library such as `sharp` to convert SVG to PNG or WebP on the server. It uses libvips and handles many SVG features, but it does not run scripts. Check that the library version is up to date, since image parsers have had past bugs.

```js
import sharp from "sharp";

await sharp(Buffer.from(svgText)).resize(512, 512).png().toFile("logo-512.png");
```

## 109: What is the SVG 2 status and what does it change for developers?

SVG 2 is a W3C specification that builds on SVG 1.1. It adds CSS-based styling, the `href` attribute, `<foreignObject>` and filter effects such as `feDropShadow`. The W3C published a 2026 Candidate Recommendation snapshot. It had not moved to full Recommendation as of this writing, but browsers already support most of its changes.

## 110: How does the browser render SVG and what does the render pipeline look like?

The browser parses the XML into a DOM tree, applies CSS to each element, computes layout for the SVG viewport, and paints each shape into the page's layers. Filters, masks and clips add extra passes. Animating `transform` and `opacity` avoids repaint and layout, so these are cheap to animate.

## 111: How do you avoid layout thrashing when updating many SVG elements?

Read all measurements first, such as `getBBox()` and `getBoundingClientRect()`, and then write all changes in one batch. Mixing reads and writes forces the browser to recalculate layout many times. Use `requestAnimationFrame` to group updates into one frame.

## 112: Why are SVG filters slow on large elements?

A filter is applied to the whole element and often to an area larger than the visible shape, such as a blur that spreads past its edges. The browser must render, filter and composite the result every frame when the element moves. Apply filters to small elements or to static content, and avoid animating filter parameters.

## 113: What is the cost of animating an SVG attribute with JavaScript?

Changing attributes like `cx` or `d` each frame triggers recalculation of the SVG and often a repaint. Animating CSS `transform` on the element is usually cheaper. For paths, prefer the `d` property in CSS or the Web Animations API, and keep the number of changed elements small.

## 114: How do you make an SVG chart accessible for screen readers?

Give the `<svg>` a `role="img"` and a `<title>`, and add a `<desc>` that summarizes the trend. Also provide the same data in a `<table>` or a text list, because a picture alone does not give the full values. Make each data point a focusable element only when users need to inspect it.

## 115: How do you make interactive SVG elements keyboard accessible?

Use real HTML controls such as `<button>` or `<a>` around the shape, or add `tabindex="0"`, a `role` such as `button`, and a `keydown` handler that handles Enter and Space. Show a visible focus ring with CSS, since SVG shapes do not get the browser's default outline in every case.

```js
circle.setAttribute("tabindex", "0");
circle.setAttribute("role", "button");
circle.addEventListener("keydown", (e) => {
  if (e.key === "Enter" || e.key === " ") {
    e.preventDefault();
    selectItem(circle.dataset.id);
  }
});
```

## 116: How does the prefers-reduced-motion media query apply to SVG animations?

Wrap CSS animations in `@media (prefers-reduced-motion: no-preference)` so the motion only runs for users who want it. For SMIL and JavaScript animations, check `window.matchMedia('(prefers-reduced-motion: reduce)')` and skip or shorten the animation.

## 117: How do you build an animated icon that works without JavaScript?

Use CSS transitions and keyframes on classes that the markup sets, such as a `:hover` or `:focus-visible` state, and keep the states in the SVG's own CSS. The icon then animates without any script. Add a fallback for browsers that do not support the property you use.

## 118: What is the difference between SVG symbols with use and inlining the whole SVG each time?

With `<use>`, the browser parses the symbol once and each instance references it. This saves memory and speeds up page load for many repeated icons. Inlining copies the full markup each time, which is simpler for styling each copy separately but costs more DOM nodes.

## 119: How do you keep an icon sprite from breaking when used across many pages?

Give each symbol a stable, prefixed ID such as `icon-search`, avoid generic names like `icon1`, and version the sprite file in its URL. Also keep the same `viewBox` for each symbol so sizing is consistent. Test the sprite in each target browser because external `<use>` support varies.

## 120: How do you handle IDs when you copy inline SVG into several places on one page?

Duplicate IDs break gradients, clip paths and `<use>` references, because `url(#id)` picks the first match. Give each copy unique IDs, for example by adding a suffix from a counter, and update every reference to match. Some component libraries do this automatically.

## 121: What is the problem with gradients inside a hidden SVG in some browsers?

A gradient or pattern inside an element with `display: none` is not rendered until the element is shown, and some browsers did not update references correctly. Keep definitions inside an always-visible SVG, such as a sprite placed with `width="0" height="0"` and `position: absolute`.

## 122: How do you build a responsive data visualization in SVG?

Set a `viewBox` that matches your data's logical size and let CSS handle the width. Use JavaScript to compute scales and positions from the data, and re-render on resize with a `ResizeObserver`. Keep font size and stroke width in mind, because they scale with the `viewBox`.

```js
const ro = new ResizeObserver(() => {
  drawChart(container.querySelector("svg"));
});
ro.observe(container);
```

## 123: What are the pros and cons of SVG for maps?

SVG is good for maps with many interactive regions because each region is a styled, clickable path. Large maps with detailed coastlines create heavy DOM trees, so simplify the geometry, group regions, or switch to Canvas or WebGL for dense maps.

## 124: How do you handle very large SVG files like a large map?

Simplify geometry with a tool like `mapshaper`, split the file into tiles or layers, and load only the parts the user sees. Use `svgo` to reduce size, and gzip or Brotli the file on the server, since SVG is plain text and compresses well.

## 125: What is the difference between SVG and Canvas for hit testing?

SVG uses the DOM, so the browser handles hit testing and gives you an event on the exact element. Canvas has no per-shape events, so you must compute which shape is under the pointer yourself, for example with a color map or a spatial index.

## 126: How do you design an SVG component library for a large app?

Use one icon component that accepts `name`, `size` and an optional label. It should render a sprite `<use>` reference or an inline path, default to `aria-hidden`, and pass `currentColor` through. Keep SVG sources in version control, run SVGO in the build, and generate the components from the source files.

## 127: How do you generate React or Vue components from SVG files at build time?

Use an SVGR plugin in your bundler, such as `@svgr/webpack` or `vite-plugin-svgr`. It converts SVG markup to components so props like `className` and `onClick` reach the root element. Keep the `viewBox` and remove fixed sizes so components can be sized with CSS.

## 128: What is the role of the preserveAspectRatio attribute in responsive art direction?

You can use `preserveAspectRatio` with different `viewBox` values at different breakpoints to crop or zoom the same SVG for mobile and desktop. Changing the `viewBox` in JavaScript on resize gives full control, but the simpler approach is a separate SVG file for each layout.

## 129: What is the difference between SVG and HTML for layout?

SVG has its own coordinate system and does not use CSS box layout for its children. Text does not wrap, and you position each piece with `x` and `y`. HTML with CSS grid or flexbox is better for text-heavy layouts, while SVG is better for drawings and graphs.

## 130: How do you export an inline SVG as a downloadable file?

Serialize the element with `XMLSerializer`, add the `xmlns` attribute if it is missing, and create a `Blob` with the `image/svg+xml` type:

```js
function downloadSvg(svg, name = "chart.svg") {
  const clone = svg.cloneNode(true);
  clone.setAttribute("xmlns", "http://www.w3.org/2000/svg");
  const source = new XMLSerializer().serializeToString(clone);
  const url = URL.createObjectURL(
    new Blob([source], { type: "image/svg+xml" }),
  );
  const a = document.createElement("a");
  a.href = url;
  a.download = name;
  a.click();
  URL.revokeObjectURL(url);
}
```

Inline CSS from the page is not in the exported file, so copy the needed styles into the SVG as attributes or a `<style>` element.

## 131: Why does an exported SVG lose its CSS styling?

Styles in the page's stylesheet do not travel with the SVG markup. When the file opens on its own, only its own `<style>` element and presentation attributes apply. Inline the required rules into the SVG before exporting, or use attributes for the key colors.

## 132: How do you convert an SVG to PNG in the browser?

Draw the SVG onto a `<canvas>` using an `Image` object, then call `toBlob()`. Set the canvas size explicitly, because the SVG's intrinsic size may be missing:

```js
const img = new Image();
img.onload = () => {
  const canvas = document.createElement("canvas");
  canvas.width = 512;
  canvas.height = 512;
  canvas.getContext("2d").drawImage(img, 0, 0, 512, 512);
  canvas.toBlob((blob) => console.log(blob.size));
};
img.src = URL.createObjectURL(new Blob([svgText], { type: "image/svg+xml" }));
```

## 133: What is a tainted canvas and does it affect SVG to PNG?

A canvas becomes tainted when you draw an image from another origin that lacks CORS headers, and then `toBlob()` or `toDataURL()` throws a security error. An SVG created from a `Blob` URL on the same page does not taint the canvas, but an SVG with external images can.

## 134: How do you render SVG text with a custom font when converting to PNG?

The image drawn to canvas cannot load page fonts, so the text falls back to the default font. Embed the font as a base64 `@font-face` inside the SVG's `<style>` element, or convert the text to paths before exporting.

## 135: How do you handle SVG with a viewBox and no width or height?

Browsers choose a default size, often 300 by 150 pixels for an `<img>` tag, when the file has no width or height. Set explicit sizes in CSS or the `img` attributes so the layout does not shift when the file loads.

## 136: What is a layout shift risk when loading SVG images?

If the image has no reserved space, the page moves when the SVG loads, which hurts CLS in Core Web Vitals. Set `width` and `height` on the `<img>` tag, or give the container an `aspect-ratio` in CSS, so the browser reserves space before the file arrives.

```css
.logo {
  aspect-ratio: 3 / 1;
  width: 240px;
  height: auto;
}
```

## 137: How do you use SVG favicons?

Add a `<link rel="icon" type="image/svg+xml" href="/favicon.svg">` tag. Current Chromium and Firefox use SVG favicons, and they can follow the system color scheme with CSS `prefers-color-scheme` inside the SVG. Keep a PNG or ICO fallback for older clients and some Apple devices.

## 138: How does a CSS media query inside an SVG work?

An SVG loaded with `<img>` or as a background image still runs its own `<style>` element, including `@media` rules. The media query uses the viewer's system color scheme, not the host page's theme. This lets one SVG adapt to light and dark mode by itself.

## 139: What happens with SVG and the device pixel ratio?

Vector shapes render crisply at any pixel density, so SVG avoids the need for 2x and 3x image files. Very thin strokes can look faint at low density, so check them on real devices. Raster images inside an SVG still need high-resolution sources.

## 140: What is the difference between SVG and a CSS background image for icons?

A CSS background image is simple, but you cannot change its colors with CSS, and it is a separate request. An inline or sprite SVG lets CSS and JavaScript change fills, strokes and animations. Choose the background image for decorative, static images and the inline or sprite form for interactive icons.

## 141: How do you lazy load SVG images?

Use `loading="lazy"` on an `<img>` that points to an SVG, the same as for raster images. For inline SVG, render it only when it nears the viewport using an `IntersectionObserver`:

```js
const io = new IntersectionObserver((entries) => {
  for (const entry of entries) {
    if (entry.isIntersecting) {
      entry.target.src = entry.target.dataset.src;
      io.unobserve(entry.target);
    }
  }
});
document.querySelectorAll("img[data-src]").forEach((img) => io.observe(img));
```

## 142: How do you reduce the cost of SVG filters in an animation?

Render the filtered element once to a static image, or apply `will-change: transform` so the browser can composite the moving layer. Avoid filters on elements that change every frame. Blur with a small `stdDeviation` costs less than a large one.

## 143: What is the effect of will-change on SVG elements?

`will-change: transform` asks the browser to put the element in its own compositing layer, so moving it does not repaint the whole SVG. Use it for elements that animate often, and remove it when the animation ends, because each layer uses memory.

## 144: How do you test SVG rendering across browsers?

Use visual regression tools such as Playwright screenshot comparisons, and test on Chromium, Firefox and WebKit. Check the `<img>`, inline and background forms separately, since they behave differently. Pay attention to filters, masks, `foreignObject` and CSS `d` support, which vary across browsers.

## 145: How do you test SVG output from a chart library in a unit test?

Render the component in a DOM test environment such as jsdom or happy-dom, then query the elements with `querySelectorAll('rect')` and check their attributes. jsdom does not do layout, so `getBBox()` returns nothing useful. Test positions by calculating them from the data, or use a browser test for visual checks.

## 146: How do you make an SVG work with server-side rendering in React?

Render the inline SVG in the server markup like any other JSX. Avoid code that reads `getBBox()` or `window` during the first render, because those do not exist on the server. Move measurements into an effect, which only runs in the browser.

## 147: What is a hydration mismatch with SVG and how do you avoid it?

A hydration mismatch happens when the server output differs from the first client render, such as random IDs for gradients or a timestamp in a path. Generate stable IDs with the framework's ID helper, such as `useId` in React, and keep values that change at render time out of the markup.

## 148: How do you handle the cost of SVG in a long list, such as a table of icons?

Use sprite references with `<use>` so each row adds one small node instead of a full path. Virtualize the list so only the visible rows are in the DOM. Avoid putting many filtered or masked icons in one list, because the browser must paint each one.

## 149: How do you design a secure pipeline for SVG uploads in a Node.js app?

Accept the file with a size limit, parse and sanitize it with a library such as DOMPurify running in jsdom or an SVG sanitizer, and reject files with `<script>`, event attributes or external references. Store the file in object storage with a `Content-Type` of `image/svg+xml` and serve it from a separate domain. Convert it to PNG on the server for thumbnails.

```js
import { JSDOM } from "jsdom";
import createDOMPurify from "dompurify";

const window = new JSDOM("").window;
const DOMPurify = createDOMPurify(window);
const safe = DOMPurify.sanitize(uploadedText, {
  USE_PROFILES: { svg: true, svgFilters: true },
});
```

## 150: How would you decide between SVG, Canvas, WebGL and a raster image for a new feature?

Start from what the user needs. Use SVG for a small to medium set of interactive shapes, icons and charts that need styling and accessibility. Use Canvas or WebGL for thousands of moving objects, such as games or dense plots. Use raster images for photos and for images where the pixels are the content. Measure the DOM size and frame rate on a real device before you commit to one.
