# Modern CSS Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about modern CSS: 50 easy, 50 moderate and 50 advanced. The answers target current evergreen browsers as of late 2026. Where a feature is newer or still missing in some browsers, the answer says so, and the code shows a fallback. Check webstatus.dev before you ship a newer feature to users on older browsers.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is modern CSS?](#1-what-is-modern-css)
- [2: What is the difference between a media query and a container query?](#2-what-is-the-difference-between-a-media-query-and-a-container-query)
- [3: How do you make an element a container for container queries?](#3-how-do-you-make-an-element-a-container-for-container-queries)
- [4: How do you write a basic container query?](#4-how-do-you-write-a-basic-container-query)
- [5: What is CSS nesting?](#5-what-is-css-nesting)
- [6: What does the ampersand mean in a nested rule?](#6-what-does-the-ampersand-mean-in-a-nested-rule)
- [7: What are cascade layers?](#7-what-are-cascade-layers)
- [8: How do you set the order of cascade layers?](#8-how-do-you-set-the-order-of-cascade-layers)
- [9: What does the has() selector do?](#9-what-does-the-has-selector-do)
- [10: What is a logical property?](#10-what-is-a-logical-property)
- [11: Why use logical properties instead of physical ones?](#11-why-use-logical-properties-instead-of-physical-ones)
- [12: What are CSS custom properties?](#12-what-are-css-custom-properties)
- [13: How do custom properties differ from Sass variables?](#13-how-do-custom-properties-differ-from-sass-variables)
- [14: What does clamp() do?](#14-what-does-clamp-do)
- [15: What does the aspect-ratio property do?](#15-what-does-the-aspect-ratio-property-do)
- [16: What is the difference between the is() and where() selectors?](#16-what-is-the-difference-between-the-is-and-where-selectors)
- [17: What does the focus-visible pseudo-class match?](#17-what-does-the-focus-visible-pseudo-class-match)
- [18: What is color-mix()?](#18-what-is-color-mix)
- [19: What is the light-dark() function?](#19-what-is-the-light-dark-function)
- [20: What does text-wrap: balance do?](#20-what-does-text-wrap-balance-do)
- [21: What are the dvh, svh and lvh units?](#21-what-are-the-dvh-svh-and-lvh-units)
- [22: What is subgrid?](#22-what-is-subgrid)
- [23: What does the inset property do?](#23-what-does-the-inset-property-do)
- [24: What does the accent-color property do?](#24-what-does-the-accent-color-property-do)
- [25: What is scroll snapping?](#25-what-is-scroll-snapping)
- [26: What is a container query length unit?](#26-what-is-a-container-query-length-unit)
- [27: Why would you use cqi instead of vw inside a component?](#27-why-would-you-use-cqi-instead-of-vw-inside-a-component)
- [28: How can has() style a heading that is followed by a paragraph?](#28-how-can-has-style-a-heading-that-is-followed-by-a-paragraph)
- [29: How do you style a form field group when one of its inputs is invalid?](#29-how-do-you-style-a-form-field-group-when-one-of-its-inputs-is-invalid)
- [30: Why do cascade layers help when you use a third-party CSS library?](#30-why-do-cascade-layers-help-when-you-use-a-third-party-css-library)
- [31: What happens to a style that is not inside any layer?](#31-what-happens-to-a-style-that-is-not-inside-any-layer)
- [32: Can you add more styles to a layer after you declare it?](#32-can-you-add-more-styles-to-a-layer-after-you-declare-it)
- [33: What does the @scope rule do at a basic level?](#33-what-does-the-scope-rule-do-at-a-basic-level)
- [34: What does content-visibility do?](#34-what-does-content-visibility-do)
- [35: What does scroll-behavior do?](#35-what-does-scroll-behavior-do)
- [36: What is overscroll-behavior?](#36-what-is-overscroll-behavior)
- [37: What does the gap property do in flexbox and grid?](#37-what-does-the-gap-property-do-in-flexbox-and-grid)
- [38: What is the difference between em and rem?](#38-what-is-the-difference-between-em-and-rem)
- [39: What does the prefers-reduced-motion media query check?](#39-what-does-the-prefers-reduced-motion-media-query-check)
- [40: What does the @supports rule check?](#40-what-does-the-supports-rule-check)
- [41: What is the oklch color format?](#41-what-is-the-oklch-color-format)
- [42: What is the difference between a hex color and an oklch color?](#42-what-is-the-difference-between-a-hex-color-and-an-oklch-color)
- [43: What does the min() function do?](#43-what-does-the-min-function-do)
- [44: What does flex: 1 mean?](#44-what-does-flex-1-mean)
- [45: What is the difference between position: sticky and position: fixed?](#45-what-is-the-difference-between-position-sticky-and-position-fixed)
- [46: What does object-fit do?](#46-what-does-object-fit-do)
- [47: What does the :target selector match?](#47-what-does-the-target-selector-match)
- [48: What is the difference between display: none and visibility: hidden?](#48-what-is-the-difference-between-display-none-and-visibility-hidden)
- [49: What does the print media query do?](#49-what-does-the-print-media-query-do)
- [50: What does the all property do?](#50-what-does-the-all-property-do)

### Moderate Questions (51-100)

- [51: How do container style queries work?](#51-how-do-container-style-queries-work)
- [52: How do you query a specific container when containers are nested?](#52-how-do-you-query-a-specific-container-when-containers-are-nested)
- [53: Why can a container query not style its own container?](#53-why-can-a-container-query-not-style-its-own-container)
- [54: What is the difference between container-type size and inline-size?](#54-what-is-the-difference-between-container-type-size-and-inline-size)
- [55: What does the container shorthand do?](#55-what-does-the-container-shorthand-do)
- [56: How do you use has() for a checkbox toggle without JavaScript?](#56-how-do-you-use-has-for-a-checkbox-toggle-without-javascript)
- [57: How do you use has() to change a grid based on how many children it has?](#57-how-do-you-use-has-to-change-a-grid-based-on-how-many-children-it-has)
- [58: What is the performance concern with the has() selector?](#58-what-is-the-performance-concern-with-the-has-selector)
- [59: How do you use has() to style a list item that contains a link to the current page?](#59-how-do-you-use-has-to-style-a-list-item-that-contains-a-link-to-the-current-page)
- [60: Why does the order of cascade layers matter for a reset?](#60-why-does-the-order-of-cascade-layers-matter-for-a-reset)
- [61: How do you load a stylesheet into a layer with @import?](#61-how-do-you-load-a-stylesheet-into-a-layer-with-import)
- [62: What is an anonymous layer?](#62-what-is-an-anonymous-layer)
- [63: How does specificity work inside a layer?](#63-how-does-specificity-work-inside-a-layer)
- [64: How does !important work with cascade layers?](#64-how-does-important-work-with-cascade-layers)
- [65: How does @scope differ from BEM class naming?](#65-how-does-scope-differ-from-bem-class-naming)
- [66: What does the to keyword do in @scope?](#66-what-does-the-to-keyword-do-in-scope)
- [67: How do you start a same-document view transition?](#67-how-do-you-start-a-same-document-view-transition)
- [68: What is the view-transition-name property used for?](#68-what-is-the-view-transition-name-property-used-for)
- [69: How do you turn off view transition animations for users who prefer reduced motion?](#69-how-do-you-turn-off-view-transition-animations-for-users-who-prefer-reduced-motion)
- [70: What are view transition types?](#70-what-are-view-transition-types)
- [71: How does a scroll-driven animation tie to scroll position?](#71-how-does-a-scroll-driven-animation-tie-to-scroll-position)
- [72: What is the difference between scroll() and view() in animation-timeline?](#72-what-is-the-difference-between-scroll-and-view-in-animation-timeline)
- [73: What does animation-range do?](#73-what-does-animation-range-do)
- [74: What does the @property rule do?](#74-what-does-the-property-rule-do)
- [75: What is the syntax descriptor in @property?](#75-what-is-the-syntax-descriptor-in-property)
- [76: How does anchor positioning connect two elements?](#76-how-does-anchor-positioning-connect-two-elements)
- [77: What are position-try-fallbacks for?](#77-what-are-position-try-fallbacks-for)
- [78: What is the color-mix() function's color space argument for?](#78-what-is-the-color-mix-functions-color-space-argument-for)
- [79: What is relative color syntax?](#79-what-is-relative-color-syntax)
- [80: How do light-dark() and color-scheme work together?](#80-how-do-light-dark-and-color-scheme-work-together)
- [81: What does the logical shorthand inset-block do?](#81-what-does-the-logical-shorthand-inset-block-do)
- [82: How do you use logical properties to handle a border on one side only?](#82-how-do-you-use-logical-properties-to-handle-a-border-on-one-side-only)
- [83: What is the difference between nesting and the child combinator?](#83-what-is-the-difference-between-nesting-and-the-child-combinator)
- [84: How do you nest a media query inside a rule?](#84-how-do-you-nest-a-media-query-inside-a-rule)
- [85: What are the advantages of container queries over media queries for a design system?](#85-what-are-the-advantages-of-container-queries-over-media-queries-for-a-design-system)
- [86: How does a named container differ from the nearest container?](#86-how-does-a-named-container-differ-from-the-nearest-container)
- [87: What does the transition-behavior property do?](#87-what-does-the-transition-behavior-property-do)
- [88: What is the @starting-style rule?](#88-what-is-the-starting-style-rule)
- [89: How do you use :has() to style a form based on the value of an input?](#89-how-do-you-use-has-to-style-a-form-based-on-the-value-of-an-input)
- [90: How is the focus-within pseudo-class different from the has() selector?](#90-how-is-the-focus-within-pseudo-class-different-from-the-has-selector)
- [91: What is the range syntax in media queries?](#91-what-is-the-range-syntax-in-media-queries)
- [92: How does the prefers-contrast media query work?](#92-how-does-the-prefers-contrast-media-query-work)
- [93: How does scrollbar-gutter prevent layout shift?](#93-how-does-scrollbar-gutter-prevent-layout-shift)
- [94: What does text-wrap: pretty do?](#94-what-does-text-wrap-pretty-do)
- [95: How does aspect-ratio work with object-fit for responsive images?](#95-how-does-aspect-ratio-work-with-object-fit-for-responsive-images)
- [96: What is the difference between content-visibility: hidden and display: none?](#96-what-is-the-difference-between-content-visibility-hidden-and-display-none)
- [97: What does the isolation property do?](#97-what-does-the-isolation-property-do)
- [98: What does mix-blend-mode do?](#98-what-does-mix-blend-mode-do)
- [99: How do you clip an element to a custom shape?](#99-how-do-you-clip-an-element-to-a-custom-shape)
- [100: How do you use the has() selector to style a parent with an empty child?](#100-how-do-you-use-the-has-selector-to-style-a-parent-with-an-empty-child)

### Advanced Questions (101-150)

- [101: In what order does the browser choose between competing declarations?](#101-in-what-order-does-the-browser-choose-between-competing-declarations)
- [102: How does the specificity of has() work?](#102-how-does-the-specificity-of-has-work)
- [103: What do the size containment rules mean for container-type?](#103-what-do-the-size-containment-rules-mean-for-container-type)
- [104: How do cq units behave with nested containers?](#104-how-do-cq-units-behave-with-nested-containers)
- [105: What happens to cq units when there is no container?](#105-what-happens-to-cq-units-when-there-is-no-container)
- [106: Why can has() make style updates expensive?](#106-why-can-has-make-style-updates-expensive)
- [107: How does the proximity of a scope root affect the cascade?](#107-how-does-the-proximity-of-a-scope-root-affect-the-cascade)
- [108: What does the :scope pseudo-class refer to in a scoped rule?](#108-what-does-the-scope-pseudo-class-refer-to-in-a-scoped-rule)
- [109: How do cross-document view transitions work?](#109-how-do-cross-document-view-transitions-work)
- [110: How does view-transition-class help when many elements share one animation?](#110-how-does-view-transition-class-help-when-many-elements-share-one-animation)
- [111: What is the common pitfall with view-transition-name?](#111-what-is-the-common-pitfall-with-view-transition-name)
- [112: Why are scroll-driven animations often smoother than scroll event listeners?](#112-why-are-scroll-driven-animations-often-smoother-than-scroll-event-listeners)
- [113: What does timeline-scope do?](#113-what-does-timeline-scope-do)
- [114: How do you name a view timeline and use it from another element?](#114-how-do-you-name-a-view-timeline-and-use-it-from-another-element)
- [115: What is interpolate-size and what problem does it solve?](#115-what-is-interpolate-size-and-what-problem-does-it-solve)
- [116: How does anchor-scope change the way anchors are found?](#116-how-does-anchor-scope-change-the-way-anchors-are-found)
- [117: What is position-area and how does it differ from anchor() in inset properties?](#117-what-is-position-area-and-how-does-it-differ-from-anchor-in-inset-properties)
- [118: What trigonometric functions does CSS support?](#118-what-trigonometric-functions-does-css-support)
- [119: How do round() and mod() help with layout values?](#119-how-do-round-and-mod-help-with-layout-values)
- [120: Why does the color interpolation space matter in gradients?](#120-why-does-the-color-interpolation-space-matter-in-gradients)
- [121: How do you use wide-gamut colors and still support older screens?](#121-how-do-you-use-wide-gamut-colors-and-still-support-older-screens)
- [122: How does an @import rule without a layer interact with layers?](#122-how-does-an-import-rule-without-a-layer-interact-with-layers)
- [123: How do you move a large stylesheet into layers without breaking the cascade?](#123-how-do-you-move-a-large-stylesheet-into-layers-without-breaking-the-cascade)
- [124: What does the color-mix() function do when one color has an alpha value?](#124-what-does-the-color-mix-function-do-when-one-color-has-an-alpha-value)
- [125: How do scoped styles and cascade layers fit together in a large design system?](#125-how-do-scoped-styles-and-cascade-layers-fit-together-in-a-large-design-system)
- [126: How do you animate a dialog in and out with CSS only?](#126-how-do-you-animate-a-dialog-in-and-out-with-css-only)
- [127: How do you feature detect a CSS feature before you use it?](#127-how-do-you-feature-detect-a-css-feature-before-you-use-it)
- [128: What is a scroll-state container query?](#128-what-is-a-scroll-state-container-query)
- [129: How does @scope differ from shadow DOM?](#129-how-does-scope-differ-from-shadow-dom)
- [130: Why does @property with inherits: false matter for a custom property?](#130-why-does-property-with-inherits-false-matter-for-a-custom-property)
- [131: How do you build a tooltip with anchor positioning and popover?](#131-how-do-you-build-a-tooltip-with-anchor-positioning-and-popover)
- [132: What does position-try-order do?](#132-what-does-position-try-order-do)
- [133: Why are transform and opacity cheaper to animate than box-shadow or filter?](#133-why-are-transform-and-opacity-cheaper-to-animate-than-box-shadow-or-filter)
- [134: When should you avoid the will-change property?](#134-when-should-you-avoid-the-will-change-property)
- [135: What does contain: paint do, and what is the risk?](#135-what-does-contain-paint-do-and-what-is-the-risk)
- [136: How does contain-intrinsic-size help with content-visibility?](#136-how-does-contain-intrinsic-size-help-with-content-visibility)
- [137: What does text-box-trim do?](#137-what-does-text-box-trim-do)
- [138: What does field-sizing: content do?](#138-what-does-field-sizing-content-do)
- [139: How do the gap and alignment settings of a parent grid affect a subgrid child?](#139-how-do-the-gap-and-alignment-settings-of-a-parent-grid-affect-a-subgrid-child)
- [140: What is the status of CSS masonry layout?](#140-what-is-the-status-of-css-masonry-layout)
- [141: How do cascade layers work with CSS-in-JS libraries?](#141-how-do-cascade-layers-work-with-css-in-js-libraries)
- [142: How do you see which layer a rule belongs to in DevTools?](#142-how-do-you-see-which-layer-a-rule-belongs-to-in-devtools)
- [143: How do you test that a stylesheet works in more than one browser engine?](#143-how-do-you-test-that-a-stylesheet-works-in-more-than-one-browser-engine)
- [144: How do you read an attribute value in a pseudo-element?](#144-how-do-you-read-an-attribute-value-in-a-pseudo-element)
- [145: How does the nth-child selector with the of keyword work?](#145-how-does-the-nth-child-selector-with-the-of-keyword-work)
- [146: What does the modal pseudo-class match?](#146-what-does-the-modal-pseudo-class-match)
- [147: Scenario: a design system card must change layout based on where it sits. How would you build it?](#147-scenario-a-design-system-card-must-change-layout-based-on-where-it-sits-how-would-you-build-it)
- [148: Scenario: a site header should shrink as the user scrolls, without JavaScript. How would you do it?](#148-scenario-a-site-header-should-shrink-as-the-user-scrolls-without-javascript-how-would-you-do-it)
- [149: Scenario: you need to show form validation messages. Should you use has() or JavaScript?](#149-scenario-you-need-to-show-form-validation-messages-should-you-use-has-or-javascript)
- [150: Scenario: a third-party widget overrides your styles even with a layer. How do you find and fix the cause?](#150-scenario-a-third-party-widget-overrides-your-styles-even-with-a-layer-how-do-you-find-and-fix-the-cause)

---

# Easy Questions (1-50)

## 1: What is modern CSS?

Modern CSS is a loose name for the features added to CSS in the last several years, such as nesting, cascade layers, container queries, the has() selector, logical properties and new color functions. There is no CSS4 release. The CSS specs are split into modules, and each module moves forward on its own schedule. Most of the features in this file work in all current evergreen browsers.

## 2: What is the difference between a media query and a container query?

A media query checks the viewport or the device, such as the window width or the prefers-color-scheme setting. A container query checks the size of an ancestor element that has been marked as a container. Use container queries for components that should change based on the space they sit in, so the same card can work in a sidebar and in a main column.

## 3: How do you make an element a container for container queries?

Set the container-type property on the parent. Use inline-size when you want to query the width. The container-name property is optional, but it lets a query point at one specific container.

```css
.card-wrapper {
  container-type: inline-size;
  container-name: card;
}
```

## 4: How do you write a basic container query?

Use the @container rule. Put the styles for the child inside it. The query checks the nearest matching container.

```css
.card {
  display: grid;
}

@container card (min-width: 30rem) {
  .card {
    grid-template-columns: 200px 1fr;
  }
}
```

## 5: What is CSS nesting?

CSS nesting lets you write a rule inside another rule, so related selectors stay together. Nested rules are scoped to their parent. Browsers have supported nesting natively since 2023, so you no longer need a preprocessor just for this.

```css
.card {
  padding: 1rem;

  & h2 {
    margin-block: 0 0.5rem;
  }

  &:hover {
    box-shadow: 0 4px 12px rgb(0 0 0 / 0.15);
  }
}
```

## 6: What does the ampersand mean in a nested rule?

The ampersand stands for the parent selector. In the example above, `& h2` becomes `.card h2`. You can put the ampersand at the start or end of a selector, or in the middle, to build compound selectors such as `.dark &`. If a nested selector has no ampersand, the browser adds the parent in front of it as a descendant selector.

## 7: What are cascade layers?

Cascade layers, written with the @layer rule, group styles into named buckets. For normal declarations, a layer that is declared later wins over a layer declared earlier, no matter how specific the selectors are. Styles that are not inside any layer win over all layered styles.

## 8: How do you set the order of cascade layers?

List the layer names in one @layer statement at the top of the file. The order of the names sets the priority. You can add more styles to a layer later, and the order does not change.

```css
@layer reset, base, components, utilities;

@layer base {
  a {
    color: #0056b3;
  }
}
```

## 9: What does the has() selector do?

The :has() pseudo-class matches an element when it contains a matching descendant, or when a matching element follows it as a sibling. It is often called the parent selector, but it can also look at later siblings. It has been in all major browsers since late 2023.

```css
/* Card that contains an image */
.card:has(img) {
  padding-top: 0;
}
```

## 10: What is a logical property?

A logical property describes a side of a box based on the text flow, not on the physical screen. The start and end depend on the writing mode and the text direction. For example, margin-inline-start is the left margin in left-to-right text and the right margin in right-to-left text.

## 11: Why use logical properties instead of physical ones?

Logical properties make a layout work in right-to-left languages and in vertical writing modes without extra overrides. The same CSS works for Arabic, Hebrew and Japanese vertical text. Replace margin-left with margin-inline-start, width with inline-size, and top with inset-block-start.

## 12: What are CSS custom properties?

Custom properties, also called CSS variables, start with two dashes and hold any value. They follow the cascade and inherit like other properties. You read them with var(), and you can change them on any element, including with JavaScript at run time.

```css
:root {
  --brand: #0056b3;
}

.button {
  background: var(--brand);
}
```

## 13: How do custom properties differ from Sass variables?

Sass variables are replaced at compile time, so they do not exist in the browser. Custom properties are real values in the browser. They can change for one element, respond to media queries, and be read or set with JavaScript. Use custom properties for theming and Sass variables for values that never change.

## 14: What does clamp() do?

The clamp() function takes a minimum, a preferred value and a maximum. It returns the preferred value, but never less than the minimum or more than the maximum. It is useful for fluid type and spacing.

```css
h1 {
  font-size: clamp(1.75rem, 4vw + 1rem, 3rem);
}
```

## 15: What does the aspect-ratio property do?

The aspect-ratio property sets the ratio of width to height for a box, so you do not need a padding hack. You can combine it with width, and the height follows from the ratio.

```css
.video-frame {
  width: 100%;
  aspect-ratio: 16 / 9;
}
```

## 16: What is the difference between the is() and where() selectors?

Both take a list of selectors and match any of them. The is() selector takes the specificity of its most specific argument. The where() selector always has zero specificity. Use where() when you want an easy-to-override default style.

```css
:where(h1, h2, h3) {
  line-height: 1.2;
}
```

## 17: What does the focus-visible pseudo-class match?

The :focus-visible selector matches an element that has focus when the browser decides the focus should be shown. Usually this means keyboard focus, not focus after a mouse click. Use it to show a clear focus ring for keyboard users without showing it on every click.

```css
button:focus-visible {
  outline: 3px solid #0056b3;
  outline-offset: 2px;
}
```

## 18: What is color-mix()?

The color-mix() function mixes two colors in a color space you pick. It returns a new color. Use it to make tints and shades from one brand color, without choosing extra colors by hand.

```css
.button {
  background: color-mix(in oklch, #0056b3 80%, white);
}
```

## 19: What is the light-dark() function?

The light-dark() function picks one of two colors depending on the color scheme in use. You must set color-scheme on the element first. It saves you from writing a separate prefers-color-scheme block for every color.

```css
:root {
  color-scheme: light dark;
  color: light-dark(#1a1a1a, #f2f2f2);
  background: light-dark(#ffffff, #121212);
}
```

## 20: What does text-wrap: balance do?

The text-wrap property with the balance value makes the lines of a heading about the same length. It only works best on short blocks of text, such as titles. The browser limits this to a small number of lines, so it does not slow down long paragraphs.

## 21: What are the dvh, svh and lvh units?

These are viewport height units. The svh unit is the small viewport height, which includes the browser UI when it is open. The lvh unit is the large viewport height, which assumes the browser UI is hidden. The dvh unit is the dynamic height, which changes as the browser UI opens and closes. Use dvh for full-screen layouts on mobile.

```css
.hero {
  min-height: 100dvh;
}
```

## 22: What is subgrid?

Subgrid lets a nested grid use the track sizes of its parent grid. This makes it possible to line up items across cards that have their own grid. Set the grid-template-columns value to subgrid on the child.

```css
.cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
}

.card {
  display: grid;
  grid-column: span 1;
  grid-template-rows: subgrid;
  grid-row: span 3;
}
```

## 23: What does the inset property do?

The inset property is a shorthand for top, right, bottom and left. The inset-block and inset-inline properties are the logical versions. Use inset: 0 to stretch a positioned element over its container.

```css
.overlay {
  position: absolute;
  inset: 0;
}
```

## 24: What does the accent-color property do?

The accent-color property sets the color of form controls such as checkboxes, radio buttons and range inputs. The browser uses it to build the control's default colors. It is a simple way to match native controls to your brand without restyling each one.

```css
:root {
  accent-color: #0056b3;
}
```

## 25: What is scroll snapping?

Scroll snapping makes the scroll position stop at set points when the user scrolls. You set scroll-snap-type on the scrolling container and scroll-snap-align on the children. It works well for carousels and paged layouts.

```css
.carousel {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;
}

.carousel > * {
  flex: 0 0 80%;
  scroll-snap-align: start;
}
```

## 26: What is a container query length unit?

Container query length units are relative to the size of the nearest container. The cqw unit is 1 percent of the container width, and cqh is 1 percent of the container height. The cqi and cqb units are the inline and block versions. They are handy for font sizes that scale with the card, not the window.

```css
.card-wrapper {
  container-type: inline-size;
}

.card h2 {
  font-size: clamp(1rem, 6cqi, 2rem);
}
```

## 27: Why would you use cqi instead of vw inside a component?

The vw unit always uses the window width, so a card in a narrow sidebar gets the same font size as a card in a wide main column. The cqi unit uses the width of the nearest container. The component then sizes itself to the space it has, and it does not need to know the page layout.

## 28: How can has() style a heading that is followed by a paragraph?

The :has() selector can take a relative selector that starts with a combinator. The selector h2:has(+ p) matches an h2 only when the next sibling is a p element. This is a clean way to add spacing only when body text follows the heading.

```css
h2:has(+ p) {
  margin-bottom: 0.25rem;
}
```

## 29: How do you style a form field group when one of its inputs is invalid?

Use :has() on the group. The :invalid pseudo-class matches an input that fails validation. You can then style the whole group, such as the label, when any input inside it is invalid. This works without JavaScript.

```css
.field:has(input:invalid) {
  border-color: #b00020;
}
```

## 30: Why do cascade layers help when you use a third-party CSS library?

A library such as a UI kit or a reset can be loaded inside its own layer. Your own styles go in a later layer, so they win over the library without any high-specificity selectors or !important. This makes overrides predictable and easy to read.

```css
@layer vendor, app;

@import url("ui-kit.css") layer(vendor);

@layer app {
  .button {
    border-radius: 999px;
  }
}
```

## 31: What happens to a style that is not inside any layer?

An unlayered style wins over every layered style for normal declarations. That is true even when the layered selector is more specific. This surprises many people, so keep all your styles in layers if you use them, or none at all, in one project.

## 32: Can you add more styles to a layer after you declare it?

Yes. You can open the same layer name again with another @layer block. All the blocks with the same name add to one layer. The order is still set by the first declaration of each name, so you do not change the priority by adding more rules.

## 33: What does the @scope rule do at a basic level?

The @scope rule limits selectors to a part of the document. You give a root selector, and the styles apply only inside that root. This avoids class name clashes between components that look alike.

```css
@scope (.card) {
  h2 {
    margin-block: 0;
  }
}
```

## 34: What does content-visibility do?

The content-visibility property lets the browser skip layout and paint for an element that is off screen. Set it to auto on long lists or sections. The browser still knows the size of the skipped content if you set contain-intrinsic-size. This can speed up the first render of long pages.

```css
.article-section {
  content-visibility: auto;
  contain-intrinsic-size: auto 600px;
}
```

## 35: What does scroll-behavior do?

The scroll-behavior property controls whether scrolling is smooth or instant when the code changes the scroll position. Setting it to smooth on the root element animates anchor links and scrollTo() calls. Many people turn it off for users who prefer reduced motion.

```css
html {
  scroll-behavior: smooth;
}

@media (prefers-reduced-motion: reduce) {
  html {
    scroll-behavior: auto;
  }
}
```

## 36: What is overscroll-behavior?

The overscroll-behavior property controls what happens when a user scrolls past the end of a scroll container. The default lets the scroll chain up to the page. Setting it to contain stops the scroll from passing to the parent. This is useful for modals and side menus.

```css
.menu {
  overflow-y: auto;
  overscroll-behavior: contain;
}
```

## 37: What does the gap property do in flexbox and grid?

The gap property adds space between items. It works in grid and, in current browsers, in flexbox too. You no longer need margins on every item, and you do not need to remove the margin on the last item.

```css
.toolbar {
  display: flex;
  gap: 0.5rem;
}
```

## 38: What is the difference between em and rem?

The em unit is relative to the font size of the current element. The rem unit is relative to the font size of the root element. Use rem for spacing and type that should stay consistent across the page. Use em when a value should scale with the text around it, such as the padding on a button.

## 39: What does the prefers-reduced-motion media query check?

It checks whether the user has asked the operating system to reduce motion. You use it to turn off or shorten animations and transitions. It is good practice to build with motion first and then reduce it for those users.

```css
.panel {
  transition: transform 300ms ease;
}

@media (prefers-reduced-motion: reduce) {
  .panel {
    transition: none;
  }
}
```

## 40: What does the @supports rule check?

The @supports rule checks whether the browser understands a CSS declaration or a selector. You can wrap newer CSS in @supports so older browsers skip it. This is a common way to add progressive enhancement.

```css
@supports (display: grid) {
  .layout {
    display: grid;
  }
}

@supports selector(:has(a)) {
  .nav:has(a[aria-current]) {
    font-weight: 700;
  }
}
```

## 41: What is the oklch color format?

The oklch() function describes a color with lightness, chroma and hue, in the OKLCH color space. Its lightness scale matches how people see brightness better than HSL does. Two colors with the same lightness value look about equally bright, even when the hue changes. That makes it a good choice for palettes.

```css
:root {
  --brand: oklch(55% 0.2 260);
}
```

## 42: What is the difference between a hex color and an oklch color?

A hex color such as #0056b3 is a shorthand for a color in the sRGB space. An oklch color uses a wider color space and describes the color by its parts. You can change one part, such as the lightness, without changing the hue. Both formats work in every current browser, so pick the one that is easier to adjust.

## 43: What does the min() function do?

The min() function takes a list of values and returns the smallest one. It is useful for a width that should not get bigger than a limit. The max() function does the opposite, and it returns the largest value.

```css
.container {
  width: min(90%, 72rem);
}
```

## 44: What does flex: 1 mean?

The flex shorthand sets flex-grow, flex-shrink and flex-basis. The value 1 sets flex-grow to 1 and flex-basis to 0. Items with flex: 1 share the free space equally in a flex row or column.

## 45: What is the difference between position: sticky and position: fixed?

A fixed element is removed from normal flow and stays at a set spot in the viewport, even when the page scrolls. A sticky element stays in normal flow until it reaches a set offset from the edge of its scroll container, then it sticks there. Sticky headers inside a page section usually need sticky, not fixed.

```css
.section-title {
  position: sticky;
  top: 0;
}
```

## 46: What does object-fit do?

The object-fit property sets how an image or video fills its box. The cover value fills the box and crops the extra. The contain value fits the whole image inside the box. Use it with width and height on img and video elements.

```css
.thumb {
  width: 100%;
  height: 12rem;
  object-fit: cover;
}
```

## 47: What does the :target selector match?

The :target pseudo-class matches the element whose id matches the fragment in the URL. For example, a link to #faq makes the element with id faq match :target. You can use it to show or highlight a section without JavaScript.

```css
#faq:target {
  outline: 2px solid #0056b3;
}
```

## 48: What is the difference between display: none and visibility: hidden?

The display: none value removes the element from layout, so it takes no space. The visibility: hidden value hides the element but keeps its space in the layout. Elements with visibility: hidden are also removed from the accessibility tree, so screen readers skip them.

## 49: What does the print media query do?

The print media query applies styles when the page is printed or saved as a PDF. Use it to hide navigation, remove background colors and show link URLs. Keep print styles short, because most of the page can be reused as it is.

```css
@media print {
  nav,
  .ads {
    display: none;
  }
}
```

## 50: What does the all property do?

The all property sets one value on nearly every CSS property at once. Its keywords are initial, inherit, unset and revert. The revert keyword rolls the styles back to the browser or user defaults. It is useful for resetting a component, but it can also remove styles you want to keep, so use it with care.

```css
.widget {
  all: revert;
}
```

# Moderate Questions (51-100)

## 51: How do container style queries work?

A container style query uses @container style() to check the computed value of a custom property on the container. It does not check the size. It is useful for theming a component from a parent that sets a variable. Style queries on custom properties are supported in most current browsers, but check the support tables before you rely on them for a large project.

```css
.panel {
  --variant: compact;
}

@container style(--variant: compact) {
  .item {
    padding: 0.25rem;
  }
}
```

## 52: How do you query a specific container when containers are nested?

Give each container a name with container-name. Then write the name after @container. Without a name, the query uses the nearest ancestor that is a size container. A named query skips closer containers that do not match, so the styles go to the right layout.

```css
.sidebar {
  container: sidebar / inline-size;
}

.main {
  container: main / inline-size;
}

@container sidebar (min-width: 18rem) {
  .nav-link {
    display: flex;
  }
}
```

## 53: Why can a container query not style its own container?

A container query only changes the descendants of the container. If the query could change the container's own size, the size would depend on the query, which depends on the size. That loop is not allowed. Put the styles on a child element, or wrap the container in another element.

## 54: What is the difference between container-type size and inline-size?

The inline-size value lets you query the width. The browser still lets the element size itself from its content in the block direction, so it does not create a size loop. The size value lets you query both width and height, but the element must have a fixed or outside-set height. Without that height, the element can collapse to zero and cause a layout problem. Use inline-size in most cases.

## 55: What does the container shorthand do?

The container shorthand sets container-name and container-type in one line. The name goes first, then a slash, then the type. Writing it this way keeps the name and the type together in one declaration.

```css
.card-wrapper {
  container: card / inline-size;
}
```

## 56: How do you use has() for a checkbox toggle without JavaScript?

Put the checkbox and the content in the same parent. Use :has() to check whether the checkbox is checked, then style the parent or the content. This pattern builds a simple accordion or menu with CSS alone. It works best when the checkbox is a real input, so keyboard users can reach it.

```html
<label class="toggle">
  <input type="checkbox" class="toggle__input" />
  Show details
</label>
<div class="details">Details text here.</div>
```

```css
.toggle:has(input:checked) + .details {
  display: block;
}

.details {
  display: none;
}
```

## 57: How do you use has() to change a grid based on how many children it has?

Use :has() with a :nth-child() selector to check whether the parent has a child at a certain position. For example, a grid that has four or more items can switch to a denser layout. This gives a count-based layout without JavaScript.

```css
.grid {
  display: grid;
  grid-template-columns: 1fr;
  gap: 1rem;
}

.grid:has(> :nth-child(4)) {
  grid-template-columns: repeat(2, 1fr);
}
```

## 58: What is the performance concern with the has() selector?

The browser must check the descendants or siblings of each matched element when it applies a :has() selector. A broad selector such as :has(*) can make style recalculation slower on large pages. Keep the selector narrow, and put the class on the element you want to match, such as :has(> .badge), instead of matching any child.

## 59: How do you use has() to style a list item that contains a link to the current page?

Use :has() to find the list item that wraps an element with aria-current. The aria-current attribute is the standard way to mark the current page in a navigation. The selector does not need a class on every item.

```css
.nav li:has(a[aria-current="page"]) {
  font-weight: 700;
  border-bottom: 2px solid currentColor;
}
```

## 60: Why does the order of cascade layers matter for a reset?

A reset should load first, so the base and component styles can override it. If the reset is in a later layer, it wins over your styles, and your styles stop working. Declare the reset layer first in your @layer list, then put base styles and component styles after it.

```css
@layer reset, base, components;

@layer reset {
  * {
    margin: 0;
  }
}
```

## 61: How do you load a stylesheet into a layer with @import?

Add the layer() function to the @import rule. The browser puts all the rules in that file into the named layer. The import must come before any other rule in the file, or the browser ignores it.

```css
@layer reset, vendor, app;

@import url("normalize.css") layer(reset);
@import url("ui-kit.css") layer(vendor);
```

## 62: What is an anonymous layer?

An anonymous layer is a @layer block with no name. The rules in it are still in a layer, so they lose to any named layer that comes later. Browsers do not let you refer to it by name later. Use it for a quick block of rules that do not need a name, but keep in mind that a second anonymous block creates a new layer.

```css
@layer {
  .legacy-button {
    padding: 0.5rem 1rem;
  }
}
```

## 63: How does specificity work inside a layer?

Specificity still matters inside one layer. Layers only decide the order between groups of rules. Inside the same layer, the usual specificity rules and source order apply. Layers are checked first, and only then does the browser compare specificity.

## 64: How does !important work with cascade layers?

For !important declarations, the order flips. A layer declared earlier wins over a layer declared later. Unlayered !important styles still beat layered ones. Because of this flip, you should use !important very rarely in a layered setup, and only for a real override such as a user preference.

## 65: How does @scope differ from BEM class naming?

BEM keeps class names unique by convention, so the styles for a block can still leak into a child block that uses the same class. The @scope rule limits selectors to the scope root in the browser. You can still use BEM names, but @scope stops the rules from matching outside the component.

## 66: What does the to keyword do in @scope?

The to keyword sets a scope limit. Styles apply inside the root, but they stop at the limit element. This is useful when a component has a nested component with the same markup, because the outer styles stop at the inner component.

```css
@scope (.card) to (.card-footer) {
  p {
    color: #444;
  }
}
```

## 67: How do you start a same-document view transition?

Call document.startViewTransition() and pass a function that changes the DOM. The browser takes a snapshot of the old page, runs your function, then takes a snapshot of the new page. It animates between the two snapshots with a set of pseudo-elements. If the browser does not support the API, the update still runs, but without the animation.

## 68: What is the view-transition-name property used for?

The view-transition-name property gives an element its own transition, so the browser can animate it from its old place to its new place. Each name must be unique on the page at one time. A common use is a product card that moves into a detail view.

```css
.product-image {
  view-transition-name: product-hero;
}

::view-transition-old(product-hero),
::view-transition-new(product-hero) {
  animation-duration: 400ms;
}
```

## 69: How do you turn off view transition animations for users who prefer reduced motion?

Use the prefers-reduced-motion media query on the pseudo-elements. You can shorten the animation or remove it. Some teams keep a fade and remove the movement, because a fade is less likely to cause discomfort.

```css
@media (prefers-reduced-motion: reduce) {
  ::view-transition-group(*),
  ::view-transition-old(*),
  ::view-transition-new(*) {
    animation: none;
  }
}
```

## 70: What are view transition types?

A view transition type is a label you pass when you start the transition. The label is added to the document root while the transition runs. You can then write CSS that is only active for that type, such as a slide in one direction and a fade in the other. This lets one API handle forward and back navigation with different motion.

```css
html:active-view-transition-type(slide-forward) {
  &::view-transition-old(root) {
    animation-name: slide-out-left;
  }
}
```

## 71: How does a scroll-driven animation tie to scroll position?

The animation-timeline property replaces the normal time base with a scroll timeline. The animation then plays as the user scrolls. The scroll() function uses a scroll container, and the view() function uses an element's position in the scrollport. The animation does not need JavaScript.

```css
.progress {
  transform-origin: left;
  animation: grow-x linear both;
  animation-timeline: scroll(root block);
}

@keyframes grow-x {
  from {
    transform: scaleX(0);
  }
  to {
    transform: scaleX(1);
  }
}
```

## 72: What is the difference between scroll() and view() in animation-timeline?

The scroll() timeline follows how far a scroll container has moved, from start to end. The view() timeline follows one element as it moves through the scrollport. Use view() for reveal effects, where an element fades in when it enters the viewport.

## 73: What does animation-range do?

The animation-range property sets the part of the scroll or view timeline that the animation uses. For view timelines, the ranges are named phases such as entry, cover and exit. You can use a percentage to set the start and end of the range. This lets an element finish a fade before it reaches the top of the page.

```css
.reveal {
  animation: fade-in linear both;
  animation-timeline: view();
  animation-range: entry 0% cover 40%;
}

@keyframes fade-in {
  from {
    opacity: 0;
    translate: 0 2rem;
  }
  to {
    opacity: 1;
    translate: 0 0;
  }
}
```

## 74: What does the @property rule do?

The @property rule registers a custom property. It tells the browser the type of the value, whether the value inherits, and its initial value. A registered property can be animated and transitioned. An unregistered custom property is only a string, so the browser cannot animate it smoothly.

```css
@property --angle {
  syntax: "<angle>";
  inherits: false;
  initial-value: 0deg;
}

.swatch {
  background: conic-gradient(from var(--angle), #0056b3, #ffb400);
  transition: --angle 600ms ease;
}

.swatch:hover {
  --angle: 180deg;
}
```

## 75: What is the syntax descriptor in @property?

The syntax descriptor sets the type of the property. Examples are <length>, <color>, <number> and <angle>. The browser checks each value against the type. If the value does not match, the browser ignores it and uses the inherited or initial value. The syntax is what makes the value animatable.

## 76: How does anchor positioning connect two elements?

An element gets an anchor name with anchor-name. Another element uses position-anchor to point at it. The positioned element can then use the anchor() function in its inset properties to place itself next to the anchor. The anchor name starts with two dashes, like a custom property.

```css
.trigger {
  anchor-name: --menu;
}

.menu {
  position: absolute;
  position-anchor: --menu;
  top: anchor(bottom);
  left: anchor(left);
}
```

## 77: What are position-try-fallbacks for?

The position-try-fallbacks property gives the browser other places to put a positioned element if the first choice does not fit in the viewport. The flip-block keyword flips the element to the other side of the anchor. You can list more than one fallback. This is useful for tooltips and menus that open near the edge of the screen.

```css
.menu {
  position: absolute;
  position-anchor: --menu;
  position-try-fallbacks: flip-block, flip-inline;
}
```

## 78: What is the color-mix() function's color space argument for?

The first part of color-mix() names the color space used for the blend, such as oklch, srgb or lab. The blend can look different in each space. Using oklch often gives an even range of lightness, so a tint looks smooth from light to dark. The space is required in the syntax.

## 79: What is relative color syntax?

Relative color syntax starts from an existing color with the from keyword. You can read its channels by name, such as l, c and h for oklch, and change them with calc(). This lets you build a hover state or a lighter tint from the brand color without new hex values.

```css
:root {
  --brand: oklch(55% 0.2 260);
  --brand-light: oklch(from var(--brand) calc(l + 0.2) c h);
}
```

## 80: How do light-dark() and color-scheme work together?

The light-dark() function needs the color-scheme property on the element to know the active scheme. If the scheme is light, the function returns the first color. If it is dark, it returns the second. Set color-scheme on the root element, and the form controls also follow the same scheme.

## 81: What does the logical shorthand inset-block do?

The inset-block property sets the start and end offsets on the block axis, which is top and bottom in horizontal writing. In a vertical writing mode, it maps to left and right. It is the logical version of the top and bottom offsets.

```css
.toast {
  position: fixed;
  inset-block-end: 1rem;
  inset-inline-end: 1rem;
}
```

## 82: How do you use logical properties to handle a border on one side only?

Use border-inline-start for the left border in left-to-right text and the right border in right-to-left text. This keeps the accent line on the start edge of a quote or a list item for any language.

```css
blockquote {
  border-inline-start: 4px solid #0056b3;
  padding-inline-start: 1rem;
}
```

## 83: What is the difference between nesting and the child combinator?

Nesting copies the parent selector into the rule. The ampersand or the implied descendant selector decides the match. A child combinator written with a leading greater-than sign, like > p, matches only direct children. Nesting with no ampersand matches descendants, not only children, so a leading combinator is often needed.

```css
.list {
  & > li {
    margin-block: 0.25rem;
  }
}
```

## 84: How do you nest a media query inside a rule?

You can nest an @media rule inside a style rule. The nested media query applies only to that rule. This keeps responsive changes next to the base styles. Put the nested rule inside the parent, not as a separate block outside it.

```css
.card {
  padding: 1rem;

  @media (min-width: 40rem) {
    padding: 2rem;
  }
}
```

## 85: What are the advantages of container queries over media queries for a design system?

A design system component can respond to where it is placed, not only to the page width. A card in a sidebar and the same card in a main column both adapt correctly. Media queries would need extra variants or context classes to do the same. Container queries keep each component self contained.

## 86: How does a named container differ from the nearest container?

Without a name, a @container rule uses the nearest ancestor that is a size container. A named rule skips other containers until it finds one with the same name. This lets a deep component respond to the outer layout, even when a closer container also exists.

## 87: What does the transition-behavior property do?

The transition-behavior property with the allow-discrete value lets transitions run on properties that switch between discrete values, such as display. It is often paired with @starting-style. Without it, a display change jumps with no animation.

```css
.dialog {
  transition:
    opacity 300ms,
    display 300ms;
  transition-behavior: allow-discrete;
}
```

## 88: What is the @starting-style rule?

The @starting-style rule sets the style an element has before its first style change, so a transition can run from that style when the element appears. It is used for elements that enter the page, such as a dialog or a popover. Without it, the browser does not animate the first frame.

```css
.toast {
  opacity: 1;

  @starting-style {
    opacity: 0;
  }
}
```

## 89: How do you use :has() to style a form based on the value of an input?

The :placeholder-shown pseudo-class matches an input that is empty and is showing its placeholder. Once the user types, the match stops. Inside :has(), you can use it to style a parent field group or a label, which gives a floating label effect without JavaScript.

```css
.field:has(input:placeholder-shown) label {
  opacity: 0.6;
}
```

## 90: How is the focus-within pseudo-class different from the has() selector?

The :focus-within pseudo-class matches an element when it or any of its descendants has focus. It only checks focus. The :has() selector can check any state or child, such as a checked input, an image or an invalid field. Use :focus-within for focus styles on a group, and :has() for other checks.

```css
.search:focus-within {
  box-shadow: 0 0 0 3px #9ecbff;
}
```

## 91: What is the range syntax in media queries?

Media queries accept comparison operators, such as width >= 40rem. This is shorter than the older min-width and max-width form, and it reads like normal math. You can also combine two bounds in one query.

```css
@media (40rem <= width < 60rem) {
  .layout {
    grid-template-columns: 1fr 2fr;
  }
}
```

## 92: How does the prefers-contrast media query work?

The prefers-contrast query checks whether the user has asked for more or less contrast in the operating system. The values are more, less and custom. Use it to raise border widths and text contrast for people who need it. Do not assume the user wants a high contrast theme, so test with the setting turned on.

```css
@media (prefers-contrast: more) {
  .button {
    border: 2px solid currentColor;
  }
}
```

## 93: How does scrollbar-gutter prevent layout shift?

The scrollbar-gutter property reserves space for the scrollbar before the content overflows. Without it, the page content moves sideways when a long page starts to scroll. The stable-gutter value keeps the space visible even when there is no scroll. The both-edges value also reserves space on the start side.

```css
html {
  scrollbar-gutter: stable;
}
```

## 94: What does text-wrap: pretty do?

The text-wrap: pretty value tells the browser to avoid a single word on the last line of a paragraph. It is a small typographic fix that makes text blocks look finished. It costs more to run than the default, so use it on paragraphs rather than on large blocks of text.

```css
p {
  text-wrap: pretty;
}
```

## 95: How does aspect-ratio work with object-fit for responsive images?

Set the aspect-ratio on the wrapper or the image. Use object-fit: cover so the image fills the box and the crop stays in the middle. The box keeps its shape at every width, and the layout does not jump while the image loads.

```css
.media {
  aspect-ratio: 4 / 3;
  overflow: hidden;
}

.media img {
  width: 100%;
  height: 100%;
  object-fit: cover;
}
```

## 96: What is the difference between content-visibility: hidden and display: none?

The display: none value removes the element from layout and from the accessibility tree. The content-visibility: hidden value keeps the element's box and its size, and it skips rendering the content. The content is still in the DOM, and the browser can show it again quickly. Use content-visibility for a section that is only hidden for a moment.

## 97: What does the isolation property do?

The isolation: isolate value creates a new stacking context. The children stack inside it and do not mix with elements outside. It is a clean way to stop a z-index on a child from competing with the page. It is also used with mix-blend-mode to keep the blend inside a component.

```css
.card {
  isolation: isolate;
}
```

## 98: What does mix-blend-mode do?

The mix-blend-mode property blends an element with the content behind it. Modes such as multiply and screen change how the colors combine. It is used for image overlays and for design effects. Use it with care, because blending can make text hard to read.

```css
.overlay {
  background: #0056b3;
  mix-blend-mode: multiply;
}
```

## 99: How do you clip an element to a custom shape?

The clip-path property hides the parts of an element that fall outside a shape. You can use a basic shape such as circle() or polygon(). The element still takes its normal space in the layout, so only its painted area changes.

```css
.avatar {
  clip-path: circle(50%);
}

.tag {
  clip-path: polygon(0 0, 90% 0, 100% 50%, 90% 100%, 0 100%);
}
```

## 100: How do you use the has() selector to style a parent with an empty child?

Use :has() with the :empty pseudo-class. The :empty selector matches an element with no children and no text. A parent with an empty child can then hide a border or a gap. This removes a layout workaround that would otherwise need a class on the parent.

```css
.list-item:has(> .badge:empty) {
  display: none;
}
```

# Advanced Questions (101-150)

## 101: In what order does the browser choose between competing declarations?

The browser sorts declarations by origin and importance first. Then it compares cascade layers, and then specificity, and then source order. For normal declarations, the author origin wins over the user agent. For !important, the order flips, so user agent and user important styles win over author ones. Unlayered author styles sit after all named layers in normal rules, which is why they beat layered styles.

## 102: How does the specificity of has() work?

The :has() pseudo-class takes the specificity of its most specific argument. So .card:has(#hero) has the specificity of an id selector plus a class selector. This can surprise you, because a broad has() with an id inside it may beat a more specific-looking rule elsewhere. Wrap a has() argument in :where() when you want it to have zero specificity.

## 103: What do the size containment rules mean for container-type?

Setting container-type on an element applies containment to it on the queried axis. Size containment means the element's size does not depend on its contents along that axis. The browser can then skip some work when children change. The price is that the element needs a size from its parent or from its own styles, or it may collapse.

## 104: How do cq units behave with nested containers?

A cq unit always uses the nearest ancestor that is a container with the right axis. If you use cqi in a deeply nested component, it uses the inner container, not the outer one. To use an outer container, give the inner element a name and point the unit at it in a named query. Keep this in mind when a design token depends on a unit that changes between levels.

```css
.outer {
  container: outer / inline-size;
}

.inner {
  container: inner / inline-size;
}

.label {
  /* Uses the width of .inner, the nearest container */
  font-size: clamp(1rem, 5cqi, 1.5rem);
}
```

## 105: What happens to cq units when there is no container?

If no ancestor is a suitable container, the cq units fall back to the small viewport units. For example, 1cqi is treated as 1svi. That fallback keeps the page from breaking, but the value is not the one you meant. Add a fallback declaration with a plain length or a viewport unit when the component may be used outside a container.

## 106: Why can has() make style updates expensive?

Browsers need to know when the result of a :has() selector changes. When a descendant changes, the browser checks the ancestors that might now match or stop matching. A selector with many checks on a large tree can cost more work on each change. Profile in the browser's performance panel when you use has() on a large list, and narrow the selector if the recalculation time grows.

## 107: How does the proximity of a scope root affect the cascade?

Scoped rules have a tie-breaker that is applied before specificity. For two scoped rules that both match an element, the rule whose scope root is closer to the element wins. This means an inner component's rules win over the outer component's rules for their own elements. Specificity is only used when the scope roots are at the same distance.

## 108: What does the :scope pseudo-class refer to in a scoped rule?

The :scope pseudo-class matches the scope root. Inside @scope (.card), a rule such as :scope > h2 selects the direct h2 child of the card. Outside a scope rule, :scope matches the root of the stylesheet's context, which is the document root for a page stylesheet.

## 109: How do cross-document view transitions work?

Both pages opt in with the @view-transition rule set to navigation: auto. The rule must be in the CSS of both the old and the new page, and both pages must be same-origin. When the user navigates, the browser captures the old page, then renders the new page and animates between the two. Elements with the same view-transition-name are matched across the two pages.

```css
@view-transition {
  navigation: auto;
}
```

## 110: How does view-transition-class help when many elements share one animation?

The view-transition-class property gives many elements the same class name for their transition group. You can then write one selector that targets all of them, such as ::view-transition-group(.card). Each element still needs a unique view-transition-name, but the class lets you change the timing for the whole set in one rule.

```css
.card {
  view-transition-class: card;
}

::view-transition-group(.card) {
  animation-duration: 300ms;
}
```

## 111: What is the common pitfall with view-transition-name?

Each view-transition-name must be unique among the elements that are rendered at the same time. If two elements share the same name, the browser does not run a correct transition for them, and the animation can look wrong or be skipped. This happens in lists that repeat a component with a fixed name. Generate the name from the item id, or give only one element in a list the name at a time.

## 112: Why are scroll-driven animations often smoother than scroll event listeners?

A scroll-driven animation is handled by the browser's animation system. For transform and opacity, the browser can run the animation on the compositor thread. A JavaScript scroll listener runs on the main thread, where it competes with layout, script and paint. The CSS version does not wait for a script to run on each frame, so it is less likely to drop frames.

## 113: What does timeline-scope do?

By default, a scroll or view timeline name is only visible to its own element and the descendants of that element. The timeline-scope property makes a named timeline visible to elements outside that subtree. You set it on an ancestor, and then the scroller and the animated element can be siblings. This is how a scroll progress bar can sit outside the scroller it tracks.

```css
.gallery-section {
  timeline-scope: --gallery;
}

.gallery-scroller {
  overflow-x: auto;
  scroll-timeline-name: --gallery;
}

.gallery-marker {
  animation: fade-in linear both;
  animation-timeline: --gallery;
}
```

## 114: How do you name a view timeline and use it from another element?

Set view-timeline-name on the element that moves through the scrollport. Then use animation-timeline with that name on the element that animates. The view-timeline-axis property sets the axis, and block is the default for vertical scrolling. The animation-range property controls the part of the view that the animation covers.

```css
.item {
  view-timeline-name: --item;
  view-timeline-axis: block;
}

.item-badge {
  animation: rise linear both;
  animation-timeline: --item;
  animation-range: entry 0% entry 100%;
}
```

## 115: What is interpolate-size and what problem does it solve?

Before this feature, an animation or transition could not go from a fixed height to auto. The interpolate-size property lets the browser animate between a length and a keyword such as auto or fit-content. Set it to allow-keywords on the root, then set the height on the element. Support is recent, so check it before you use it without a fallback.

```css
:root {
  interpolate-size: allow-keywords;
}

.accordion {
  height: 0;
  overflow: hidden;
  transition: height 300ms ease;
}

.accordion[open] {
  height: auto;
}
```

## 116: How does anchor-scope change the way anchors are found?

Normally an anchor name only works for positioned elements in the same tree and in a suitable relation to the anchor. The anchor-scope property makes an anchor name visible to elements in another part of the tree, such as the content of a shadow root. Without this, a popover in a different component cannot find the anchor. Use it with care, because it widens what the anchor name can match.

## 117: What is position-area and how does it differ from anchor() in inset properties?

The position-area property places an element relative to its anchor using a grid of nine areas, such as top center or bottom span-all. It is shorter than writing several anchor() values. The anchor() function gives you exact offsets, so you can line up edges or add gaps. Use position-area for common placements and anchor() for exact alignment.

```css
.tooltip {
  position: absolute;
  position-anchor: --tip;
  position-area: top center;
}
```

## 118: What trigonometric functions does CSS support?

CSS now has trigonometric math functions. The sin(), cos() and tan() functions take an angle and return a number. The asin(), acos(), atan() and atan2() functions go the other way. You can use them in calc() and in custom properties, so you can build shapes and transforms without a preprocessor.

```css
.badge {
  width: calc(sin(45deg) * 100px);
}
```

## 119: How do round() and mod() help with layout values?

The round() function snaps a value to a multiple of an interval. It has a strategy argument, such as up, down, nearest or to-zero. The mod() function returns the remainder, which is useful for repeating patterns. Both work on values of the same type, such as two lengths.

```css
.tile {
  width: round(down, 100vw, 40px);
}
```

## 120: Why does the color interpolation space matter in gradients?

A gradient blends colors in a color space. The default space is often sRGB, which can make a blend between two saturated colors look muddy in the middle. Use the in keyword to choose a space such as oklch or oklab. The longer hue keyword changes how a hue blend travels around the color wheel.

```css
.hero {
  background: linear-gradient(in oklch longer hue, #0056b3, #ffb400);
}
```

## 121: How do you use wide-gamut colors and still support older screens?

Declare a plain sRGB color first, then a color() value for a wider space such as display-p3. Browsers that do not understand the second value use the first one. Wide-gamut colors look more vivid on modern displays, so they are good for accent colors and not for every text color.

```css
.badge {
  color: #0080ff;
  color: color(display-p3 0 0.5 1);
}
```

## 122: How does an @import rule without a layer interact with layers?

An imported file with no layer() goes into the unlayered part of the cascade. Unlayered styles win over every named layer for normal declarations. This is a common cause of bugs when a team adds an import to a project that uses layers. Put every import inside a layer, or keep a clear rule about which styles are unlayered.

```css
@layer reset, base;

@import url("legacy.css");
```

## 123: How do you move a large stylesheet into layers without breaking the cascade?

Start by wrapping each existing file in one layer, with the reset layer first and the app layer last. Then check the specificity conflicts, especially rules that depend on !important or on very specific selectors. Unlayered leftovers in the stylesheet will win over the new layers, so move them in too. Compare the computed styles on key pages before and after the change.

## 124: What does the color-mix() function do when one color has an alpha value?

The color-mix() function mixes the colors with their alpha values, so a half transparent color blends with less weight. The result is a new color with an alpha channel. This gives a predictable way to make a translucent tint from a brand color. Check the output in a dark background, because the blend depends on what is behind it.

## 125: How do scoped styles and cascade layers fit together in a large design system?

Layers set the broad priority order, such as reset, tokens, base and components. Scoped rules keep a component's styles inside its own subtree. A component can live in one layer and use @scope for its internals, so the layer order decides conflicts between components and the scope limits leaks. Mixing both makes the rules easy to reason about, as long as each team agrees on the layer names.

## 126: How do you animate a dialog in and out with CSS only?

Use @starting-style for the entry state, and transition-behavior: allow-discrete so the display and overlay values can change over time. Set the closed state in the base rule and the open state on the [open] attribute. The exit animation runs when the dialog closes, because display is part of the transition.

```css
dialog {
  opacity: 0;
  transform: translateY(1rem);
  transition:
    opacity 250ms,
    transform 250ms,
    display 250ms allow-discrete;
  transition-behavior: allow-discrete;
}

dialog[open] {
  opacity: 1;
  transform: none;

  @starting-style {
    opacity: 0;
    transform: translateY(1rem);
  }
}
```

## 127: How do you feature detect a CSS feature before you use it?

Use @supports with a property and value, or with the selector() function for a selector. Put the new styles inside the block, and the older browsers skip them. This is safer than checking the user agent. Keep a working default outside the block, so the page still reads well in every browser.

## 128: What is a scroll-state container query?

A scroll-state container query styles children based on the state of a scroll container, such as whether a sticky item is stuck or whether a snap item is snapped. It uses the same container rules as size queries, with a state name. It is newer than the size and style queries, so check the current support before you rely on it.

## 129: How does @scope differ from shadow DOM?

Shadow DOM is a hard boundary. Styles from the page do not reach inside a shadow root, unless a custom property or a ::part is exposed. The @scope rule is a soft limit in the normal document tree, so the rules still apply to the light DOM. Use shadow DOM when you need isolation from the page, and use @scope when you want to keep styles inside a section of normal markup.

## 130: Why does @property with inherits: false matter for a custom property?

With inherits set to true, child elements receive the registered value from their parent, so a change high in the tree can reach many elements. With inherits set to false, each element starts from the initial value unless it sets its own. For animated values, false avoids every child running the same animation because it inherited the value.

## 131: How do you build a tooltip with anchor positioning and popover?

Use the popover attribute to get top-layer rendering and light dismiss. Give the trigger an anchor name and the popover a position-anchor. Then set position-area or the anchor() offsets, and add position-try-fallbacks for edge cases. This removes the need for a positioning library in simple cases.

```html
<button popovertarget="tip" class="trigger">Info</button>
<div id="tip" popover class="tip">More details here.</div>
```

```css
.trigger {
  anchor-name: --tip-anchor;
}

.tip {
  position-anchor: --tip-anchor;
  position-area: top center;
  position-try-fallbacks: flip-block;
  margin: 0;
}
```

## 132: What does position-try-order do?

The position-try-order property changes the order in which the browser tries the fallback positions. The default follows the order in position-try-fallbacks. Other values let the browser pick the fallback that is largest or that fits most space. Use it when the default order picks a poor place for the tooltip.

## 133: Why are transform and opacity cheaper to animate than box-shadow or filter?

Transform and opacity can often run on the compositor, so the browser does not need to redo layout or paint each frame. Animating box-shadow, width or filter often forces paint or layout work on the main thread. For a hover effect, move the shadow to a pseudo-element and animate its opacity. This keeps the frame rate high on low-power devices.

```css
.card {
  position: relative;
}

.card::after {
  content: "";
  position: absolute;
  inset: 0;
  box-shadow: 0 12px 24px rgb(0 0 0 / 0.2);
  opacity: 0;
  transition: opacity 200ms ease;
  pointer-events: none;
}

.card:hover::after {
  opacity: 1;
}
```

## 134: When should you avoid the will-change property?

The will-change property tells the browser to prepare a layer in advance. It uses memory, and it can make the page slower when it is set on too many elements. Add it only to an element that animates right away, and remove it after the animation. Setting it on the whole page is a common mistake.

## 135: What does contain: paint do, and what is the risk?

The contain: paint value clips the element's content to its box and creates a stacking context. It can make the browser skip work for off-screen children. The risk is that content outside the box is clipped, including shadows and focus rings. Test focus outlines and dropdowns after you add it.

## 136: How does contain-intrinsic-size help with content-visibility?

When content-visibility: auto skips rendering, the element has no real size, so the scrollbar can jump as the user scrolls. The contain-intrinsic-size property gives the skipped element a placeholder size. Use a size close to the real size, so the scroll position stays steady. The auto keyword remembers the last real size once the element has been rendered.

## 137: What does text-box-trim do?

The text-box-trim property removes the extra space above the first line and below the last line of a text block. Line-height adds half-leading to the top and bottom, which can push a heading away from the edge of a card. Trimming the edges makes spacing more exact. Support is newer, so use it as an enhancement and keep a normal margin as a fallback.

## 138: What does field-sizing: content do?

The field-sizing property with the content value lets a textarea or an input grow to fit its text. Without it, the field keeps its set size and shows a scrollbar. This removes the common auto-resize script for simple cases. Support is newer, so keep a rows attribute on the textarea as a fallback.

```css
textarea {
  field-sizing: content;
  min-height: 3lh;
}
```

## 139: How do the gap and alignment settings of a parent grid affect a subgrid child?

A subgrid child inherits the row or column gap of its parent grid by default. It can set its own gap, but the tracks still come from the parent. Alignment on the child works within the tracks it spans. If the child needs a different gap, set it on the child explicitly, and check that the tracks still line up.

## 140: What is the status of CSS masonry layout?

CSS masonry layout, where columns pack items of different heights, is still limited in most browsers. Some browsers have it behind a flag or in a test state. For production, use a grid with row spans, or a columns layout. Check the current support on webstatus.dev before you rely on it.

## 141: How do cascade layers work with CSS-in-JS libraries?

A CSS-in-JS library injects styles at run time, and those styles are often unlayered. Unlayered styles beat your named layers, so your global layers can lose. You can wrap the library's output in a layer if the library allows it, or move your global styles to unlayered rules. Decide the policy early, because mixing the two models causes hard-to-find bugs.

## 142: How do you see which layer a rule belongs to in DevTools?

Modern browser DevTools show the layer name next to each rule in the Styles pane. You can use this to see which layer wins for an element. Look at the rules that are crossed out, because the winning one is shown with its layer. Checking the layer is faster than adding more specificity to fix a conflict.

## 143: How do you test that a stylesheet works in more than one browser engine?

Run the same page tests in Chromium, Firefox and WebKit with a tool such as Playwright. Use screenshots for layout checks, and assert the computed values for key rules. Where a feature is missing in one engine, check that the fallback looks correct. A test that only runs in one browser can miss a gap that users of another browser see.

## 144: How do you read an attribute value in a pseudo-element?

The attr() function returns the value of an attribute as text. It is often used with ::before or ::after to show a label from a data attribute. In the CSS that is widely supported today, attr() returns text, so you use it in the content property. Keep the attribute short, because long text can be hard to read in a tooltip.

```html
<span class="badge" data-label="New">Item</span>
```

```css
.badge::after {
  content: attr(data-label);
  font-size: 0.75rem;
}
```

## 145: How does the nth-child selector with the of keyword work?

The of keyword lets nth-child count only the children that match a selector. For example, li:nth-child(2 of .selected) matches the second item that has the selected class, not the second item in the list. This is useful for highlighting one of a filtered set of items.

```css
.list li:nth-child(2 of .selected) {
  font-weight: 700;
}
```

## 146: What does the modal pseudo-class match?

The :modal pseudo-class matches a dialog that is open in modal mode, which means it was opened with showModal(). A modal dialog sits in the top layer and blocks the page behind it. You can style the backdrop and the modal state with CSS. A dialog opened with the open attribute alone is not modal.

```css
dialog:modal {
  max-width: 32rem;
  border-radius: 12px;
}

dialog::backdrop {
  background: rgb(0 0 0 / 0.5);
}
```

## 147: Scenario: a design system card must change layout based on where it sits. How would you build it?

Make the card's wrapper a named size container, so each slot in the page becomes its own container. Put the layout changes in @container queries on the card's inner elements. Use cq units for type and spacing inside the card, so the sizes follow the slot. Keep the card's markup the same in every slot, and avoid any media queries for layout inside the card.

## 148: Scenario: a site header should shrink as the user scrolls, without JavaScript. How would you do it?

Use a scroll-driven animation with a scroll timeline on the root. The animation changes the header's height or padding from the start to a set scroll distance. Set the animation range so it finishes early, and keep the header position sticky. For users who prefer reduced motion, turn the animation off.

```css
.site-header {
  position: sticky;
  top: 0;
  animation: shrink linear both;
  animation-timeline: scroll(root);
  animation-range: 0px 120px;
}

@keyframes shrink {
  to {
    padding-block: 0.25rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  .site-header {
    animation: none;
  }
}
```

## 149: Scenario: you need to show form validation messages. Should you use has() or JavaScript?

Use :has() for simple states that the browser can already tell from the markup, such as :invalid or :user-invalid, and style the group around the field. Use JavaScript for messages that need text, timing or server checks. CSS alone cannot write the message text, so pair the styles with an error element that the script fills in. Keep the message text in the markup, so screen readers can read it.

## 150: Scenario: a third-party widget overrides your styles even with a layer. How do you find and fix the cause?

First, check whether the widget's styles are unlayered, because unlayered rules beat every named layer. Use DevTools to see the layer and origin of the winning rule. If the widget injects inline styles or uses !important, you need to override it in an unlayered rule at the end of the file, or ask the vendor to put the styles in a layer. Keep the override narrow, and write down the fix so other developers understand it.
