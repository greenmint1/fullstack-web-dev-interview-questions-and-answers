# View Transitions API Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about the View Transitions API: 50 easy, 50 moderate and 50 advanced. The answers cover same-document transitions with `document.startViewTransition()` and cross-document transitions with the `@view-transition` rule, based on the behavior in Chrome and Edge. Where Safari or Firefox differ, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the View Transitions API?](#1-what-is-the-view-transitions-api)
- [2: What does document.startViewTransition() do?](#2-what-does-documentstartviewtransition-do)
- [3: What is the difference between same-document and cross-document view transitions?](#3-what-is-the-difference-between-same-document-and-cross-document-view-transitions)
- [4: What is the ViewTransition object?](#4-what-is-the-viewtransition-object)
- [5: What does the updateCallbackDone promise mean?](#5-what-does-the-updatecallbackdone-promise-mean)
- [6: What does the ready promise mean?](#6-what-does-the-ready-promise-mean)
- [7: What does the finished promise mean?](#7-what-does-the-finished-promise-mean)
- [8: What does skipTransition() do?](#8-what-does-skiptransition-do)
- [9: How do you check whether the browser supports the View Transitions API?](#9-how-do-you-check-whether-the-browser-supports-the-view-transitions-api)
- [10: Which browsers support same-document view transitions?](#10-which-browsers-support-same-document-view-transitions)
- [11: Which browsers support cross-document view transitions?](#11-which-browsers-support-cross-document-view-transitions)
- [12: What is the view-transition-name property?](#12-what-is-the-view-transition-name-property)
- [13: What is the default view-transition-name value?](#13-what-is-the-default-view-transition-name-value)
- [14: What makes view-transition-name values unique?](#14-what-makes-view-transition-name-values-unique)
- [15: Why does a duplicate view-transition-name break the transition?](#15-why-does-a-duplicate-view-transition-name-break-the-transition)
- [16: What is the root pseudo-element?](#16-what-is-the-root-pseudo-element)
- [17: What is the ::view-transition pseudo-element?](#17-what-is-the-view-transition-pseudo-element)
- [18: What is ::view-transition-group()?](#18-what-is-view-transition-group)
- [19: What is ::view-transition-image-pair()?](#19-what-is-view-transition-image-pair)
- [20: What are ::view-transition-old() and ::view-transition-new()?](#20-what-are-view-transition-old-and-view-transition-new)
- [21: What does the wildcard selector do in view transition pseudo-elements?](#21-what-does-the-wildcard-selector-do-in-view-transition-pseudo-elements)
- [22: How do you disable the default root crossfade?](#22-how-do-you-disable-the-default-root-crossfade)
- [23: How do you make an element animate with a custom CSS animation?](#23-how-do-you-make-an-element-animate-with-a-custom-css-animation)
- [24: What is the default animation for a named element?](#24-what-is-the-default-animation-for-a-named-element)
- [25: Can you use transitions on elements that are not named?](#25-can-you-use-transitions-on-elements-that-are-not-named)
- [26: What does startViewTransition() need to run successfully?](#26-what-does-startviewtransition-need-to-run-successfully)
- [27: Does the callback run if the transition is skipped?](#27-does-the-callback-run-if-the-transition-is-skipped)
- [28: Can you pass an object to startViewTransition()?](#28-can-you-pass-an-object-to-startviewtransition)
- [29: What are view transition types?](#29-what-are-view-transition-types)
- [30: How do you select a transition type in CSS?](#30-how-do-you-select-a-transition-type-in-css)
- [31: Why does the type selector go on the html element?](#31-why-does-the-type-selector-go-on-the-html-element)
- [32: What does the document.activeViewTransition property return?](#32-what-does-the-documentactiveviewtransition-property-return)
- [33: What is the :active-view-transition pseudo-class?](#33-what-is-the-active-view-transition-pseudo-class)
- [34: How do you add a type to a transition?](#34-how-do-you-add-a-type-to-a-transition)
- [35: What is the difference between view-transition-name and view-transition-class?](#35-what-is-the-difference-between-view-transition-name-and-view-transition-class)
- [36: How do you select a view transition class in CSS?](#36-how-do-you-select-a-view-transition-class-in-css)
- [37: Can an element have both a view-transition-name and a view-transition-class?](#37-can-an-element-have-both-a-view-transition-name-and-a-view-transition-class)
- [38: What is the view-transition-name value match-element?](#38-what-is-the-view-transition-name-value-match-element)
- [39: How do you animate an element that moves between two places on the page?](#39-how-do-you-animate-an-element-that-moves-between-two-places-on-the-page)
- [40: What happens when you change the view-transition-name of an element during a transition?](#40-what-happens-when-you-change-the-view-transition-name-of-an-element-during-a-transition)
- [41: Can you use view transitions with React state changes?](#41-can-you-use-view-transitions-with-react-state-changes)
- [42: Why do you need flushSync with React?](#42-why-do-you-need-flushsync-with-react)
- [43: Can view transitions animate images?](#43-can-view-transitions-animate-images)
- [44: Do view transitions work with video elements?](#44-do-view-transitions-work-with-video-elements)
- [45: What is the cost of using a lot of view-transition-name values?](#45-what-is-the-cost-of-using-a-lot-of-view-transition-name-values)
- [46: Can you run JavaScript animations at the same time as a view transition?](#46-can-you-run-javascript-animations-at-the-same-time-as-a-view-transition)
- [47: Can you use a view transition with a click handler?](#47-can-you-use-a-view-transition-with-a-click-handler)
- [48: Does a view transition block user input?](#48-does-a-view-transition-block-user-input)
- [49: Where do view transition styles usually go?](#49-where-do-view-transition-styles-usually-go)
- [50: What is a simple example of a same-document view transition?](#50-what-is-a-simple-example-of-a-same-document-view-transition)

### Moderate Questions (51-100)

- [51: How do you turn on cross-document view transitions?](#51-how-do-you-turn-on-cross-document-view-transitions)
- [52: What is the default value of navigation in @view-transition?](#52-what-is-the-default-value-of-navigation-in-view-transition)
- [53: Do both pages need the @view-transition rule?](#53-do-both-pages-need-the-view-transition-rule)
- [54: What is the pageswap event?](#54-what-is-the-pageswap-event)
- [55: What is the pagereveal event?](#55-what-is-the-pagereveal-event)
- [56: Where do you listen for pageswap and pagereveal?](#56-where-do-you-listen-for-pageswap-and-pagereveal)
- [57: Why would you use pagereveal instead of a script on the new page?](#57-why-would-you-use-pagereveal-instead-of-a-script-on-the-new-page)
- [58: What is the activation property of pageswap and pagereveal?](#58-what-is-the-activation-property-of-pageswap-and-pagereveal)
- [59: How do you make a cross-document transition wait for the new page content?](#59-how-do-you-make-a-cross-document-transition-wait-for-the-new-page-content)
- [60: How do you use view-transition-name across two pages?](#60-how-do-you-use-view-transition-name-across-two-pages)
- [61: Why do the names have to match across pages?](#61-why-do-the-names-have-to-match-across-pages)
- [62: Why can a cross-document transition look wrong on the first load?](#62-why-can-a-cross-document-transition-look-wrong-on-the-first-load)
- [63: Does a cross-document transition work across different origins?](#63-does-a-cross-document-transition-work-across-different-origins)
- [64: How do you stop a cross-document transition for one link?](#64-how-do-you-stop-a-cross-document-transition-for-one-link)
- [65: How does the Speculation Rules API relate to view transitions?](#65-how-does-the-speculation-rules-api-relate-to-view-transitions)
- [66: How does a view transition interact with the browser back button?](#66-how-does-a-view-transition-interact-with-the-browser-back-button)
- [67: What is a good way to use transition types for direction?](#67-what-is-a-good-way-to-use-transition-types-for-direction)
- [68: Can you change the view-transition-name of an element after a click?](#68-can-you-change-the-view-transition-name-of-an-element-after-a-click)
- [69: What is a common way to animate a card into a detail view?](#69-what-is-a-common-way-to-animate-a-card-into-a-detail-view)
- [70: Why should you remove a view-transition-name after the transition?](#70-why-should-you-remove-a-view-transition-name-after-the-transition)
- [71: How do view transitions work with scrolling?](#71-how-do-view-transitions-work-with-scrolling)
- [72: What is the problem with position fixed elements?](#72-what-is-the-problem-with-position-fixed-elements)
- [73: Why does a view transition sometimes show a blank page?](#73-why-does-a-view-transition-sometimes-show-a-blank-page)
- [74: How do you keep the old page visible while new data loads?](#74-how-do-you-keep-the-old-page-visible-while-new-data-loads)
- [75: Does the browser wait for an async update callback?](#75-does-the-browser-wait-for-an-async-update-callback)
- [76: How do you handle an error in the update callback?](#76-how-do-you-handle-an-error-in-the-update-callback)
- [77: What happens when two transitions start at once?](#77-what-happens-when-two-transitions-start-at-once)
- [78: How do you queue transitions in an app?](#78-how-do-you-queue-transitions-in-an-app)
- [79: How do you disable view transitions for users who prefer reduced motion?](#79-how-do-you-disable-view-transitions-for-users-who-prefer-reduced-motion)
- [80: Why is a 0.01 millisecond duration used instead of none?](#80-why-is-a-001-millisecond-duration-used-instead-of-none)
- [81: What is an accessibility risk of view transitions?](#81-what-is-an-accessibility-risk-of-view-transitions)
- [82: Does a view transition change keyboard focus?](#82-does-a-view-transition-change-keyboard-focus)
- [83: How do screen readers handle view transitions?](#83-how-do-screen-readers-handle-view-transitions)
- [84: What should you do with aria-live during a transition?](#84-what-should-you-do-with-aria-live-during-a-transition)
- [85: How do view transitions affect page performance?](#85-how-do-view-transitions-affect-page-performance)
- [86: Why can a view transition cause a layout shift?](#86-why-can-a-view-transition-cause-a-layout-shift)
- [87: How do you measure a view transition in the browser?](#87-how-do-you-measure-a-view-transition-in-the-browser)
- [88: What is a good way to debug a broken transition?](#88-what-is-a-good-way-to-debug-a-broken-transition)
- [89: Why does a transition fail when an element has display none?](#89-why-does-a-transition-fail-when-an-element-has-display-none)
- [90: Can you use view transitions inside an iframe?](#90-can-you-use-view-transitions-inside-an-iframe)
- [91: How do you use view transitions with a router library?](#91-how-do-you-use-view-transitions-with-a-router-library)
- [92: How does Astro support view transitions?](#92-how-does-astro-support-view-transitions)
- [93: How does Hotwire Turbo use view transitions?](#93-how-does-hotwire-turbo-use-view-transitions)
- [94: How do you use view transitions in SvelteKit?](#94-how-do-you-use-view-transitions-in-sveltekit)
- [95: How do you use view transitions with Angular?](#95-how-do-you-use-view-transitions-with-angular)
- [96: How do you use view transitions with Nuxt?](#96-how-do-you-use-view-transitions-with-nuxt)
- [97: How do you use view transitions with Vue?](#97-how-do-you-use-view-transitions-with-vue)
- [98: What does the React ViewTransition component do?](#98-what-does-the-react-viewtransition-component-do)
- [99: Why should you avoid running view transitions for every small update?](#99-why-should-you-avoid-running-view-transitions-for-every-small-update)
- [100: What is a good rule for choosing what to animate?](#100-what-is-a-good-rule-for-choosing-what-to-animate)

### Advanced Questions (101-150)

- [101: What does the browser do step by step in a same-document transition?](#101-what-does-the-browser-do-step-by-step-in-a-same-document-transition)
- [102: Why does the browser freeze the page while it captures the old state?](#102-why-does-the-browser-freeze-the-page-while-it-captures-the-old-state)
- [103: What is the pseudo-element tree?](#103-what-is-the-pseudo-element-tree)
- [104: Why is the view transition pseudo-element tree not in the DOM?](#104-why-is-the-view-transition-pseudo-element-tree-not-in-the-dom)
- [105: How does the browser handle named elements that are nested inside other named elements?](#105-how-does-the-browser-handle-named-elements-that-are-nested-inside-other-named-elements)
- [106: What does the view-transition-name property do to stacking and rendering?](#106-what-does-the-view-transition-name-property-do-to-stacking-and-rendering)
- [107: Does a named element keep its transform and opacity in the snapshot?](#107-does-a-named-element-keep-its-transform-and-opacity-in-the-snapshot)
- [108: What is the effect of display contents on a named element?](#108-what-is-the-effect-of-display-contents-on-a-named-element)
- [109: How does overflow affect a named element?](#109-how-does-overflow-affect-a-named-element)
- [110: What happens when a named element is inside a scrolling container?](#110-what-happens-when-a-named-element-is-inside-a-scrolling-container)
- [111: What is the role of the ViewTransition ready promise in performance tuning?](#111-what-is-the-role-of-the-viewtransition-ready-promise-in-performance-tuning)
- [112: How do you animate the old and new snapshot with different easing?](#112-how-do-you-animate-the-old-and-new-snapshot-with-different-easing)
- [113: What is the advantage of using view-transition-class with match-element?](#113-what-is-the-advantage-of-using-view-transition-class-with-match-element)
- [114: How do you keep a list reorder animation stable when items are keyed?](#114-how-do-you-keep-a-list-reorder-animation-stable-when-items-are-keyed)
- [115: What is the risk of giving names to many elements at once?](#115-what-is-the-risk-of-giving-names-to-many-elements-at-once)
- [116: How do view transitions interact with bfcache for cross-document navigation?](#116-how-do-view-transitions-interact-with-bfcache-for-cross-document-navigation)
- [117: How do you handle a page that is not yet in the DOM when pagereveal fires?](#117-how-do-you-handle-a-page-that-is-not-yet-in-the-dom-when-pagereveal-fires)
- [118: What is a risk of changing view-transition-name in pageswap on the old page?](#118-what-is-a-risk-of-changing-view-transition-name-in-pageswap-on-the-old-page)
- [119: How does a view transition handle hidden content in a closed dialog?](#119-how-does-a-view-transition-handle-hidden-content-in-a-closed-dialog)
- [120: How do you design a fallback for browsers without view transitions?](#120-how-do-you-design-a-fallback-for-browsers-without-view-transitions)
- [121: How do you test view transitions with Playwright?](#121-how-do-you-test-view-transitions-with-playwright)
- [122: How do you test the final state of a view transition in a unit test?](#122-how-do-you-test-the-final-state-of-a-view-transition-in-a-unit-test)
- [123: Can you take a screenshot of a view transition mid-animation?](#123-can-you-take-a-screenshot-of-a-view-transition-mid-animation)
- [124: How do you pause a view transition animation for debugging?](#124-how-do-you-pause-a-view-transition-animation-for-debugging)
- [125: What is the memory cost of a cross-document transition?](#125-what-is-the-memory-cost-of-a-cross-document-transition)
- [126: How does a view transition affect the first paint of the new page?](#126-how-does-a-view-transition-affect-the-first-paint-of-the-new-page)
- [127: How do you handle fonts in a cross-document transition?](#127-how-do-you-handle-fonts-in-a-cross-document-transition)
- [128: How do you run a transition only when the page is in view?](#128-how-do-you-run-a-transition-only-when-the-page-is-in-view)
- [129: How do view transitions work with service workers?](#129-how-do-view-transitions-work-with-service-workers)
- [130: What happens if the new page returns an error?](#130-what-happens-if-the-new-page-returns-an-error)
- [131: How do you combine view transitions with the Speculation Rules API for prerendering?](#131-how-do-you-combine-view-transitions-with-the-speculation-rules-api-for-prerendering)
- [132: What is the risk of animating a canvas element?](#132-what-is-the-risk-of-animating-a-canvas-element)
- [133: How do you animate a shared element between a grid and a full page?](#133-how-do-you-animate-a-shared-element-between-a-grid-and-a-full-page)
- [134: How do you handle a transition when the target element is rendered lazily?](#134-how-do-you-handle-a-transition-when-the-target-element-is-rendered-lazily)
- [135: How do view transitions interact with a sticky header?](#135-how-do-view-transitions-interact-with-a-sticky-header)
- [136: What are the security limits of view transitions?](#136-what-are-the-security-limits-of-view-transitions)
- [137: Does a view transition change how content is announced to users with assistive technology?](#137-does-a-view-transition-change-how-content-is-announced-to-users-with-assistive-technology)
- [138: What is a good way to support keyboard users during transitions?](#138-what-is-a-good-way-to-support-keyboard-users-during-transitions)
- [139: How do you avoid a race condition between two transitions in a SPA?](#139-how-do-you-avoid-a-race-condition-between-two-transitions-in-a-spa)
- [140: Why does the update callback run synchronously in some cases?](#140-why-does-the-update-callback-run-synchronously-in-some-cases)
- [141: How do you choose between the object form and the function form of startViewTransition()?](#141-how-do-you-choose-between-the-object-form-and-the-function-form-of-startviewtransition)
- [142: What is the design trade-off of using many transition types?](#142-what-is-the-design-trade-off-of-using-many-transition-types)
- [143: How do you handle a transition when the user navigates away mid-animation?](#143-how-do-you-handle-a-transition-when-the-user-navigates-away-mid-animation)
- [144: How do you handle promise rejections from a transition?](#144-how-do-you-handle-promise-rejections-from-a-transition)
- [145: Why would a transition not show any animation even when it runs?](#145-why-would-a-transition-not-show-any-animation-even-when-it-runs)
- [146: How would you design the transitions for a product gallery with a modal?](#146-how-would-you-design-the-transitions-for-a-product-gallery-with-a-modal)
- [147: How would you add view transitions to a multi-page site with a shared header?](#147-how-would-you-add-view-transitions-to-a-multi-page-site-with-a-shared-header)
- [148: How would you ship view transitions to a large production app safely?](#148-how-would-you-ship-view-transitions-to-a-large-production-app-safely)
- [149: How do you explain the difference between view transitions and CSS transitions to an interviewer?](#149-how-do-you-explain-the-difference-between-view-transitions-and-css-transitions-to-an-interviewer)
- [150: What is a common mistake when starting with view transitions?](#150-what-is-a-common-mistake-when-starting-with-view-transitions)

---

# Easy Questions (1-50)

## 1: What is the View Transitions API?

It is a browser API that animates the change from one visual state of a page to another. The browser takes a snapshot of the old state, runs your code that updates the DOM, takes a snapshot of the new state, and then animates between the two. You get smooth transitions without writing the animation logic yourself.

## 2: What does document.startViewTransition() do?

It starts a view transition in the current document. You pass it a callback that changes the DOM, and the browser runs that callback after it captures the old state. It returns a `ViewTransition` object that gives you promises for each stage of the transition.

```js
document.startViewTransition(() => {
  document.querySelector("#panel").classList.toggle("open");
});
```

## 3: What is the difference between same-document and cross-document view transitions?

A same-document transition happens inside one page, usually when JavaScript changes the DOM. A cross-document transition happens when the browser moves from one page to another page on the same origin, for example through a normal link click. Same-document transitions need JavaScript. Cross-document transitions are turned on with CSS.

## 4: What is the ViewTransition object?

It is the object returned by `document.startViewTransition()`. It has three promises, `updateCallbackDone`, `ready` and `finished`, and a method called `skipTransition()`. It also has a `types` set in current browsers, which you can use to pick different animations.

## 5: What does the updateCallbackDone promise mean?

It resolves when the callback you passed to `startViewTransition()` has finished running and the DOM has been updated. The browser waits for this promise before it takes the snapshot of the new state. If the callback throws an error, the promise rejects.

## 6: What does the ready promise mean?

It resolves when the browser has built the transition's pseudo-element tree and the animation is about to start. You can use it to run extra animations next to the view transition. If the transition is skipped or fails, the promise rejects.

## 7: What does the finished promise mean?

It resolves after the transition animation has ended and the pseudo-elements have been removed. Use it to run code after the transition is done, such as resetting state or sending an analytics event.

## 8: What does skipTransition() do?

It skips the animation part of the transition. The callback still runs, so the DOM still changes, but the browser shows the new state right away with no animation. It is useful when the user has asked for less motion or when the transition is not needed.

## 9: How do you check whether the browser supports the View Transitions API?

Check whether `document.startViewTransition` exists. If it does not, run the DOM update directly.

```js
function updateDom(update) {
  if (!document.startViewTransition) {
    update();
    return;
  }
  document.startViewTransition(update);
}
```

## 10: Which browsers support same-document view transitions?

Chrome and Edge have supported them since version 111. Safari added support in version 18. Firefox added same-document support in version 144. All major browsers now support this part of the API.

## 11: Which browsers support cross-document view transitions?

Chrome and Edge have supported them since version 126. Safari added support in version 18.2. As far as I could confirm, Firefox does not support cross-document view transitions yet, so you need a fallback for Firefox users. Check MDN or caniuse before you rely on this in a project, because support changes over time.

## 12: What is the view-transition-name property?

It is a CSS property that gives an element a name. The browser treats each named element as a separate piece that can be animated on its own. Without a name, the element is part of the root snapshot, which is the whole page.

```css
.product-card img {
  view-transition-name: product-image;
}
```

## 13: What is the default view-transition-name value?

The default value is `none`. An element with this value is not captured separately and does not get its own animation. Only the page as a whole is animated.

## 14: What makes view-transition-name values unique?

Each name must be unique among the elements that are rendered at the same time. If two visible elements use the same name, the transition fails. The browser skips the animation and reports an error in the console.

## 15: Why does a duplicate view-transition-name break the transition?

The browser uses the name to match old and new elements. If two elements have the same name, it cannot tell which old element goes with which new element. For this reason, list items and repeated components need a unique name for each item, for example by adding an id to the name.

## 16: What is the root pseudo-element?

The root is the whole page. Its pseudo-elements are `::view-transition-old(root)` and `::view-transition-new(root)`. By default, the old page fades out and the new page fades in on top of it. You can change this by styling these two pseudo-elements.

```css
::view-transition-old(root),
::view-transition-new(root) {
  animation-duration: 0.4s;
}
```

## 17: What is the ::view-transition pseudo-element?

It is the top-level pseudo-element. It covers the whole viewport and holds all the other transition pseudo-elements. You can use it to set styles that apply to the whole transition, such as a background color while the animation runs.

## 18: What is ::view-transition-group()?

It is a pseudo-element for each named element. It wraps the old and new snapshots and handles their size and position. The browser animates the group from the old box to the new box. You select a group with the name of the element, for example `::view-transition-group(product-image)`.

## 19: What is ::view-transition-image-pair()?

It sits inside a group and contains the old and new snapshots. It is the layer that blends the two images while the animation runs. By default it uses `mix-blend-mode: plus-lighter` so the two images look right during the crossfade.

## 20: What are ::view-transition-old() and ::view-transition-new()?

They are the snapshots of the old and new states of a named element. `::view-transition-old(name)` shows the element before the change, and `::view-transition-new(name)` shows it after the change. Their default animations are a fade out and a fade in.

## 21: What does the wildcard selector do in view transition pseudo-elements?

The `*` selector matches every named element. For example, `::view-transition-group(*)` targets all the groups on the page. Use it when you want the same animation for every named element.

```css
::view-transition-group(*) {
  animation-duration: 0.3s;
}
```

## 22: How do you disable the default root crossfade?

Set the animation on the root pseudo-elements to `none`. The page will switch to the new state with no fade.

```css
::view-transition-old(root),
::view-transition-new(root) {
  animation: none;
}
```

## 23: How do you make an element animate with a custom CSS animation?

Define a `@keyframes` rule and set it as the animation on the pseudo-element. The element can then move, scale or change its shape during the transition.

```css
@keyframes slide-in {
  from {
    transform: translateX(100%);
  }
  to {
    transform: translateX(0);
  }
}

::view-transition-new(sidebar) {
  animation: slide-in 0.3s ease-out;
}
```

## 24: What is the default animation for a named element?

For a named element, the group animates from the old size and position to the new size and position. The old snapshot fades out and the new snapshot fades in. The default timing is around 0.25 seconds, and you can change it with CSS.

## 25: Can you use transitions on elements that are not named?

Not as separate animations. Elements without a name become part of the root snapshot. You can only animate a single element on its own if you give it a `view-transition-name`.

## 26: What does startViewTransition() need to run successfully?

It needs the page to be visible and the callback to be a function. Some browsers also skip the transition when the page is hidden, for example in a background tab. Your code should still update the DOM, because the callback runs in both cases.

## 27: Does the callback run if the transition is skipped?

Yes. The browser always runs the callback, even if the transition is skipped or fails. This is why the DOM update should be in the callback and not after the call.

## 28: Can you pass an object to startViewTransition()?

Yes. You can pass an object with an `update` function and a `types` array. The browser then runs `update` as the callback and sets the transition types. This is the way to choose different animations for different navigations.

```js
document.startViewTransition({
  update: () => renderPage(),
  types: ["slide"],
});
```

## 29: What are view transition types?

Types are names you give to a transition, for example `slide` or `fade`. You use them in CSS to choose a different animation for each kind of change. Types were added so the same page can animate in different ways depending on the action.

## 30: How do you select a transition type in CSS?

Use the `:active-view-transition-type()` pseudo-class on the root element. It matches only while a transition with that type is running.

```css
html:active-view-transition-type(slide)::view-transition-old(root) {
  animation: slide-out 0.3s;
}
```

## 31: Why does the type selector go on the html element?

While a transition runs, the browser marks the root `html` element with the active types. The `:active-view-transition-type()` pseudo-class matches that element, so the rule applies only while that type is active. Pseudo-elements such as `::view-transition-old(root)` are then attached to the same rule.

## 32: What does the document.activeViewTransition property return?

It returns the active `ViewTransition` object while a transition is running, and `null` when no transition is running. You can use it to check whether a transition is busy before starting another one.

## 33: What is the :active-view-transition pseudo-class?

It matches the root element while a view transition is running. You can use it to hide parts of the page, disable buttons or change styles during the animation.

```css
:root:active-view-transition {
  overflow: hidden;
}
```

## 34: How do you add a type to a transition?

Use the `types` set on the `ViewTransition` object. Call `add()` on it inside your code before the transition starts or during the update.

```js
const transition = document.startViewTransition(() => updateView());
transition.types.add("zoom");
```

## 35: What is the difference between view-transition-name and view-transition-class?

`view-transition-name` gives an element one unique name. `view-transition-class` puts an element into a group of names, so you can style many elements in one rule. Classes are useful for lists and repeated components, because each element still needs its own unique name.

## 36: How do you select a view transition class in CSS?

Use the class name inside the parentheses of a group pseudo-element. For example, `::view-transition-group(.card)` targets every element that has the `card` class.

```css
.card {
  view-transition-class: card;
}

::view-transition-group(.card) {
  animation-duration: 0.4s;
}
```

## 37: Can an element have both a view-transition-name and a view-transition-class?

Yes. The two properties do different jobs. The name makes the element unique, and the class lets you select it with a shared rule.

## 38: What is the view-transition-name value match-element?

It is a special value that tells the browser to create a unique name for each element that has the same `view-transition-class`. This saves you from writing a unique name for each item in a list. Support for this value is newer than the basic API, so check the current browser support before you use it.

## 39: How do you animate an element that moves between two places on the page?

Give the element a `view-transition-name` before and after the move. The name must be the same on both states. The browser animates the group from the old position to the new position.

## 40: What happens when you change the view-transition-name of an element during a transition?

The browser treats the old and new names as two different elements. The old element fades out and the new element fades in, so there is no movement animation between them. Keep the name the same on both sides to get a movement animation.

## 41: Can you use view transitions with React state changes?

Yes. Wrap the state update in a call to `document.startViewTransition()`. In React 18 and later, you can use `flushSync` so the DOM is updated before the snapshot is taken. React 19 has an experimental `<ViewTransition>` component for this job.

```js
document.startViewTransition(() => {
  flushSync(() => setTheme("dark"));
});
```

## 42: Why do you need flushSync with React?

React updates the DOM in a batch, so the change may not happen right away. `flushSync` forces React to apply the update before the callback returns. This makes sure the browser takes the new snapshot after the change is complete.

## 43: Can view transitions animate images?

Yes. Images are captured as part of the snapshot, so they animate like other elements. Named images can move, resize and crossfade when their names match between two states.

## 44: Do view transitions work with video elements?

Not in the way you might expect. The snapshot is a still image, so the video does not keep playing during the transition. Make sure the video is in the right state before the transition starts, or use a poster image.

## 45: What is the cost of using a lot of view-transition-name values?

Each named element creates its own snapshot and pseudo-element group. Many named elements can slow the transition, especially on low-end devices. Name only the elements that need a visible animation.

## 46: Can you run JavaScript animations at the same time as a view transition?

Yes. Use the `ready` promise to start your own animation when the transition's pseudo-elements are ready. Do not start a JavaScript animation before `ready` resolves, because the pseudo-elements are not yet created.

```js
const transition = document.startViewTransition(() => updateView());
transition.ready.then(() => {
  document.documentElement.animate(
    [{ clipPath: "circle(0 at 0 0)" }, { clipPath: "circle(150% at 0 0)" }],
    {
      duration: 500,
      easing: "ease-in",
      pseudoElement: "::view-transition-new(root)",
    },
  );
});
```

## 47: Can you use a view transition with a click handler?

Yes. Start the transition from the click handler and do your DOM change inside the callback. The browser captures the old state at the moment of the call, so the user gets a visual response right after the click.

## 48: Does a view transition block user input?

During the animation, the page is covered by the transition snapshots, so clicks on the old content do not reach the page. Some interactions can still happen on the new content after the update is done. Design your UI so that users cannot cause a second transition in the middle of the first one.

## 49: Where do view transition styles usually go?

They go in a normal stylesheet, or in a `<style>` block in the page head. The pseudo-element selectors are regular CSS, so they follow the same loading and cascade rules as other styles.

## 50: What is a simple example of a same-document view transition?

This example changes the text of a heading and animates the change. The heading has a `view-transition-name`, so it gets its own group. The default root crossfade still runs for the rest of the page.

```html
<h1 id="title">Home</h1>
<script>
  const title = document.querySelector("#title");
  title.style.viewTransitionName = "page-title";

  function showAbout() {
    document.startViewTransition(() => {
      title.textContent = "About";
    });
  }
</script>
```

# Moderate Questions (51-100)

## 51: How do you turn on cross-document view transitions?

Add the `@view-transition` rule with `navigation: auto` to the CSS of both the old page and the new page. Both pages must be on the same origin. Without this rule, a normal link click loads the new page with no transition.

```css
@view-transition {
  navigation: auto;
}
```

## 52: What is the default value of navigation in @view-transition?

The default value is `none`, which means no transition runs for page navigations. You must set it to `auto` to turn on cross-document transitions. You can also use `none` to turn them off again on one page.

## 53: Do both pages need the @view-transition rule?

Yes. The browser checks the rule on the page you leave and on the page you go to. If only one of the two pages has it, the transition does not run. A common setup is to put the rule in a shared stylesheet that both pages load.

## 54: What is the pageswap event?

It fires on the old page just before the browser swaps to the new page. The event has a `viewTransition` property when a cross-document transition is running. You can use it to set transition types, or to change which elements are named before the snapshot is taken.

## 55: What is the pagereveal event?

It fires on the new page just before the first paint of that page. Like `pageswap`, it has a `viewTransition` property when a transition is running. Use it to add types or to change names on the new page.

```js
window.addEventListener("pagereveal", (event) => {
  if (!event.viewTransition) return;
  event.viewTransition.types.add("slide-forward");
});
```

## 56: Where do you listen for pageswap and pagereveal?

Add the listeners on the `window` object. `pageswap` goes on the page you are leaving, and `pagereveal` goes on the page you are arriving at. Both events are needed to set up a custom transition that uses types.

## 57: Why would you use pagereveal instead of a script on the new page?

The `pagereveal` event fires before the first paint of the new page. A normal script runs after the page has already started to load, which can be too late to set up the transition. Using `pagereveal` lets you control the animation without a flash of the wrong content.

## 58: What is the activation property of pageswap and pagereveal?

In Chrome, the event has an `activation` property with information about the navigation, such as the entry and the type of navigation. You can use it to decide which transition types to set. Check the current docs before you rely on the exact fields, because this part of the API has changed.

## 59: How do you make a cross-document transition wait for the new page content?

Use `pagereveal` and wait for the element you need to exist before you finish. If the content is loaded from an API, you can keep the old page visible until the new content is ready. For many apps, a simpler approach is to load the content first and then navigate.

## 60: How do you use view-transition-name across two pages?

Give the same element the same `view-transition-name` on both pages. The browser matches the old element and the new element by name, so a thumbnail on a list page can grow into a hero image on a detail page.

```css
/* list.html and detail.html */
.thumb {
  view-transition-name: article-image;
}
```

## 61: Why do the names have to match across pages?

The browser uses the name to pair the old element with the new element. If the names differ, the old element fades out and the new one fades in, with no shared movement. Keep the names the same and unique on each page.

## 62: Why can a cross-document transition look wrong on the first load?

Fonts, images and stylesheets may not be ready when the new page is revealed. The browser can then show the page before its layout is settled. Preload critical assets and keep the CSS for the transition in the head of the page.

## 63: Does a cross-document transition work across different origins?

No. Both pages must share the same origin. This includes the scheme, host and port. Navigations to a different origin always load without a view transition.

## 64: How do you stop a cross-document transition for one link?

The opt-out is set per page, not per link. Leave the rule out or set `navigation: none` on a page to turn transitions off for it. There is no CSS property that disables the transition for a single link, so a link-level opt-out needs a workaround in your code.

## 65: How does the Speculation Rules API relate to view transitions?

Speculation Rules can prerender the next page, so it is ready when the user clicks. This makes cross-document transitions look smoother because the new page is already loaded. The two APIs work well together, but prerendering costs memory and bandwidth.

## 66: How does a view transition interact with the browser back button?

Cross-document transitions can run on back navigation too. The browser knows the direction, so you can use types or the `pagereveal` event to animate back and forward in different ways. Test back and forward navigation separately, because they can use cached pages.

## 67: What is a good way to use transition types for direction?

Set one type when the user moves forward and another when they move back. Then write CSS that slides left for forward and right for back. This matches how native apps behave, and users find it easier to follow.

## 68: Can you change the view-transition-name of an element after a click?

Yes, as long as the new name is unique among the elements that are visible in the new state. Changing names is a common way to animate an element from a list into a detail view in a single page app. Set the name right before the transition starts.

## 69: What is a common way to animate a card into a detail view?

Set the same `view-transition-name` on the card in the list and on the header in the detail view. When the DOM changes, the browser animates the card into the header. Remove the name from the card after the transition ends so there are no duplicates later.

```js
card.style.viewTransitionName = "hero";
document.startViewTransition(() => {
  renderDetail();
  detailHeader.style.viewTransitionName = "hero";
});
```

## 70: Why should you remove a view-transition-name after the transition?

Names stay on the elements until you remove them. A name that stays on a hidden element can cause a duplicate name later, which makes the next transition fail. Clear the name in the `finished` promise.

## 71: How do view transitions work with scrolling?

The browser takes the snapshot of the visible part of the page. Scroll position is part of the state, so scrolling during a transition can cause a jump. Some apps store the scroll position before the transition and restore it after.

## 72: What is the problem with position fixed elements?

Fixed elements are part of the root snapshot, so they are shown in the old and new state during the crossfade. A fixed header may look like it is moving. Name the header if you want it to animate on its own, or hide it while the transition runs.

## 73: Why does a view transition sometimes show a blank page?

The browser shows a blank or empty area when the update callback takes too long. The old snapshot is taken first, and the new snapshot is taken after the callback finishes. If the new content is slow to load, the animation may wait on a blank state.

## 74: How do you keep the old page visible while new data loads?

Fetch the data before you start the transition, then update the DOM inside the callback. Another option is to return a promise from the callback, because the browser waits for `updateCallbackDone` before it takes the new snapshot.

```js
document.startViewTransition(async () => {
  const data = await fetchPage("/about");
  renderPage(data);
});
```

## 75: Does the browser wait for an async update callback?

Yes. If your callback returns a promise, the browser waits for it to resolve before it captures the new state. If the promise rejects, the transition is skipped and the `updateCallbackDone` promise rejects.

## 76: How do you handle an error in the update callback?

Catch the error inside the callback and show a fallback, or handle the rejected `updateCallbackDone` promise. Do not let the error escape silently, because the transition may be skipped with no visible message.

```js
const transition = document.startViewTransition(async () => {
  await loadContent();
});
transition.updateCallbackDone.catch((error) => {
  console.error("Update failed", error);
});
```

## 77: What happens when two transitions start at once?

The browser skips the first transition and starts the second one. This can cause a flash or a broken animation. Your code should check `document.activeViewTransition` and skip or queue a new transition while one is running.

## 78: How do you queue transitions in an app?

Keep a simple promise chain or a flag. When a transition is running, wait for `finished` before you start the next one. This avoids the browser skipping transitions when the user clicks quickly.

## 79: How do you disable view transitions for users who prefer reduced motion?

Use the `prefers-reduced-motion` media query in your CSS to remove or shorten the animations. You can also check the media query in JavaScript and skip `startViewTransition()` when reduced motion is on.

```css
@media (prefers-reduced-motion: reduce) {
  ::view-transition-group(*),
  ::view-transition-old(*),
  ::view-transition-new(*) {
    animation-duration: 0.01ms;
  }
}
```

## 80: Why is a 0.01 millisecond duration used instead of none?

A very short duration makes the change look instant, while the animation and its promises still run in the normal way. This is useful when your code waits for the transition to finish. If your code does not wait on the animation, `animation: none` is the simpler choice.

## 81: What is an accessibility risk of view transitions?

Large movements, zooming and fast slides can cause discomfort or motion sickness for some people. Keep most transitions short and subtle, and stop large movements when the user asks for reduced motion. Always test with the operating system motion setting turned on.

## 82: Does a view transition change keyboard focus?

No. The focus stays on the element that had it before the transition. If the focused element is removed in the update, focus is lost. Move focus to a sensible place, such as a page heading, after the new content is in place.

## 83: How do screen readers handle view transitions?

Screen readers read the DOM, not the snapshots. The DOM is updated in the callback, so assistive technology sees the new content once the change is made. Announce route changes with a live region or focus management, because the animation itself is silent.

## 84: What should you do with aria-live during a transition?

Keep the live region outside the part of the page that changes, so the announcement is not lost. A status message after the update is enough for most apps. Do not announce the same content twice, once for the transition and once for the update.

## 85: How do view transitions affect page performance?

The browser makes snapshots, which uses GPU memory and CPU time. Large pages and many named elements increase the cost. Measure the frame rate on a real device and keep the number of named elements low.

## 86: Why can a view transition cause a layout shift?

A transition moves and resizes content while it runs, so it can change how the page looks to users during that time. Measure your Core Web Vitals, such as Cumulative Layout Shift, before and after you add transitions to a page. Compare field data over time, not just a single test run.

## 87: How do you measure a view transition in the browser?

Use the Animations panel in Chrome DevTools, which shows the pseudo-element animations. You can also log the `finished` promise and time the difference between `start` and `finished`. The Performance panel also shows the transition work during the frame.

## 88: What is a good way to debug a broken transition?

Check that the names are unique and that every named element exists in the new state. Use the console to look for errors about duplicate names. Pause the animation in DevTools and inspect the pseudo-elements to see which group is wrong.

## 89: Why does a transition fail when an element has display none?

A hidden element has no box, so the browser cannot take a snapshot of it. If you give such an element a name, the group has nothing to show. Make sure the named element is visible in the state where the transition runs.

## 90: Can you use view transitions inside an iframe?

Yes, but the iframe document must run its own transition. A transition in the parent page does not animate the content of a cross-origin iframe. Plan for each document separately.

## 91: How do you use view transitions with a router library?

Wrap the router's navigation in `document.startViewTransition()`. The callback should trigger the route change and wait until the new view is in the DOM. The exact code depends on the router, so read its docs for a supported integration.

## 92: How does Astro support view transitions?

Astro provides a `<ClientRouter />` component, which was called `<ViewTransitions />` before Astro 5. When you add it to the layout, Astro handles client-side navigation and runs view transitions between pages. You can name elements with the `transition:name` directive.

```astro
<head>
  <ClientRouter />
</head>
<img src={post.cover} transition:name={`cover-${post.slug}`} />
```

## 93: How does Hotwire Turbo use view transitions?

Turbo can turn on view transitions with a `<meta name="view-transition" content="same-origin">` tag in the head. This tells Turbo to use the browser's cross-document transition for page visits on the same origin. Check the Turbo docs for the exact version that supports it.

## 94: How do you use view transitions in SvelteKit?

Use the `onNavigate` function from `$app/navigation`. Return a promise that resolves when the navigation is done, and wrap the navigation in `document.startViewTransition()`. This keeps SvelteKit's routing and the browser transition in sync.

```js
import { onNavigate } from "$app/navigation";

onNavigate((navigation) => {
  if (!document.startViewTransition) return;
  return new Promise((resolve) => {
    document.startViewTransition(async () => {
      resolve();
      await navigation.complete;
    });
  });
});
```

## 95: How do you use view transitions with Angular?

Angular's router has a `withViewTransitions()` feature that you add to `provideRouter()`. It wraps route changes in `document.startViewTransition()` when the browser supports it. Check the Angular docs for the current status of this feature, because it has been marked experimental in some releases.

```js
import { provideRouter, withViewTransitions } from "@angular/router";

export const appConfig = {
  providers: [provideRouter(routes, withViewTransitions())],
};
```

## 96: How do you use view transitions with Nuxt?

Nuxt has an experimental setting for view transitions that you turn on in the config file. Once it is enabled, page changes use the browser transition when the browser supports it. Check the Nuxt docs for the exact option name in your version.

## 97: How do you use view transitions with Vue?

Vue's `<Transition>` component animates elements with CSS classes, which is a different system. For a page-level transition, you can wrap your router's navigation in `document.startViewTransition()`. Vue has no built-in view transition support, so the wrapping code is your own.

## 98: What does the React ViewTransition component do?

It is an experimental component from React that wraps part of the UI. When a React transition runs, React calls `document.startViewTransition()` for you. Props such as `enter`, `exit`, `update` and `share` let you set CSS classes for each kind of change. Check the React docs for the current release status.

## 99: Why should you avoid running view transitions for every small update?

Each transition costs work and can look busy. Users see a page flicker when a transition runs for a small change, such as a counter or a form error. Use transitions for changes that move the user from one view to another.

## 100: What is a good rule for choosing what to animate?

Animate elements that help the user keep track of where things went. A card that opens into a page, or a list item that moves to a new position, is a good choice. Do not animate the whole page for every small change, because it slows down the interface.

# Advanced Questions (101-150)

## 101: What does the browser do step by step in a same-document transition?

First it waits for the rendering to be idle, then it captures the old state as images for each named element and the root. It runs the update callback and waits for its promise. Then it captures the new state, builds the pseudo-element tree, and starts the animations. When the animations end, it removes the pseudo-elements and resolves `finished`.

## 102: Why does the browser freeze the page while it captures the old state?

The snapshot has to show one consistent picture of the page. If scripts or rendering changed the page during capture, the old image would be wrong. The browser stops rendering for a short time, and your input is not drawn during that window.

## 103: What is the pseudo-element tree?

It is a set of elements the browser adds to the top layer of the page. It has the `::view-transition` root, the groups for each name, the image pairs, and the old and new snapshots. The tree is not part of your DOM, so normal selectors such as `querySelector` do not find it.

## 104: Why is the view transition pseudo-element tree not in the DOM?

The browser builds it only for the transition, and the tree exists only while the animation runs. Keeping it outside the DOM means it does not affect your selectors, event listeners or accessibility tree. You style it through CSS pseudo-elements instead.

## 105: How does the browser handle named elements that are nested inside other named elements?

The browser flattens them. Each named element gets its own group at the top of the pseudo-element tree, so a child with a name is not drawn inside the group of its parent. This is why nested named elements do not inherit the animation of their parent.

## 106: What does the view-transition-name property do to stacking and rendering?

While the animation runs, the browser draws the transition pseudo-elements above the normal page content. The z-index values in your page do not decide the order of those animation layers. Use the pseudo-element styles to control how they overlap.

## 107: Does a named element keep its transform and opacity in the snapshot?

The snapshot captures the element as it looks at the moment of capture, including its transforms and visual effects. The group then animates from the old box to the new box. Because the snapshot is an image, live updates to the element during the animation do not show.

## 108: What is the effect of display contents on a named element?

An element with `display: contents` has no box of its own, so it cannot be captured as a group. Naming it does not create a group. Use a wrapper with a real box if you need to animate it.

## 109: How does overflow affect a named element?

A named element is captured as a box, and content outside that box may be clipped in the snapshot. If the element has overflow that you want to animate, check the snapshot in DevTools. Some layouts need a wrapper with a fixed size to make the animation look right.

## 110: What happens when a named element is inside a scrolling container?

The browser captures the visible part of the element when the transition starts. If the container scrolls during the animation, the snapshot does not update. For smooth results, avoid scrolling during the transition or keep the named element outside the scroll container.

## 111: What is the role of the ViewTransition ready promise in performance tuning?

It lets you start a second animation at the exact moment the pseudo-elements exist. This is useful for a custom effect that uses WebGL or the Web Animations API. You avoid timing guesses because the promise is resolved by the browser when the tree is ready.

## 112: How do you animate the old and new snapshot with different easing?

Set the `animation-timing-function` on the old and new pseudo-elements separately. The old snapshot can use an ease-in curve and the new snapshot can use an ease-out curve. This gives a sense of direction without moving the group.

```css
::view-transition-old(hero) {
  animation-timing-function: ease-in;
}

::view-transition-new(hero) {
  animation-timing-function: ease-out;
}
```

## 113: What is the advantage of using view-transition-class with match-element?

A list of many items can each get a unique name automatically, without you writing IDs into the markup. The class decides which elements are included, and the browser makes the names unique. This keeps the CSS small even when the list is long.

## 114: How do you keep a list reorder animation stable when items are keyed?

Give each item a unique name based on its stable key, such as a database id. When the list is reordered, the same key appears in both states, so the browser moves the matching item. Using the array index as the key causes the wrong items to animate.

```js
for (const item of items) {
  item.element.style.viewTransitionName = `item-${item.id}`;
}
```

## 115: What is the risk of giving names to many elements at once?

The browser has to make a snapshot and group for every named element. Hundreds of names can make the transition slow, and the memory used by the snapshots grows with the number of elements and their size. Name only the parts that need a visible animation, and use `view-transition-class` for groups of similar items.

## 116: How do view transitions interact with bfcache for cross-document navigation?

A page restored from the back-forward cache is already in memory, so its DOM can differ from a fresh load of the same URL. Test back navigation both with a fresh load and with a restored page. Check that named elements are still unique after the restore.

## 117: How do you handle a page that is not yet in the DOM when pagereveal fires?

Wait for the element to appear, with a short timeout or a MutationObserver, before you set the name. If you set the name too late, the browser has already taken the new snapshot without it. Keep the wait short, so the user does not see a long blank page.

## 118: What is a risk of changing view-transition-name in pageswap on the old page?

The old page is still visible when `pageswap` fires, so changing its names is possible but takes effect only for that transition. If the new page uses the same name and the old page still has the name, the browser may see duplicates during the handoff. Remove or rename names on the old page to avoid this.

## 119: How does a view transition handle hidden content in a closed dialog?

A closed `<dialog>` is not rendered, so it has no box to snapshot. To animate a dialog, open it inside the update callback and set its name there. The browser then sees the element in the new state and can animate it.

## 120: How do you design a fallback for browsers without view transitions?

Feature-detect the API and call the DOM update directly when it is missing. Keep the same state changes on both paths, so the app works the same way in every browser. The fallback can skip the animation and show the change right away.

## 121: How do you test view transitions with Playwright?

Use the browser's reduced motion setting and wait for the transition to end. You can wait for `document.activeViewTransition` to become `null`, or wait for the `finished` promise in your own code. Test the final DOM state, because the snapshot images are hard to compare in tests.

```js
await page.emulateMedia({ reducedMotion: "reduce" });
await page.click("#open");
await page.waitForFunction(() => document.activeViewTransition === null);
```

## 122: How do you test the final state of a view transition in a unit test?

Stub `document.startViewTransition` so it runs the callback right away and returns a fake object. This lets you check the DOM changes without a real animation. Keep one end-to-end test with a real browser for the animation itself.

## 123: Can you take a screenshot of a view transition mid-animation?

Yes, with Playwright or a similar tool you can pause the animation and capture the frame. Pausing with the Web Animations API on the pseudo-element is more reliable than waiting for a fixed time. Visual tests should use a fixed frame so they do not flake.

## 124: How do you pause a view transition animation for debugging?

Use `document.getAnimations()` to find the animations on the transition pseudo-elements, then call `pause()` on them. You can also set `currentTime` to see the frame you want. Chrome DevTools also has an Animations panel for the same job.

## 125: What is the memory cost of a cross-document transition?

The browser keeps the old page snapshot and the new page state during the navigation. Large pages and many images increase the cost. Keep the number of named elements small, and avoid big images inside named groups.

## 126: How does a view transition affect the first paint of the new page?

The browser holds back the first paint until the new page is ready for the transition. This can add a short delay if the page is slow to load. Keep the critical CSS small and load the fonts early to avoid long waits.

## 127: How do you handle fonts in a cross-document transition?

If the new page uses a web font that is not loaded yet, the first frame can show a fallback font. Preload the font in the head of the page and use `font-display` to control the swap. Test with a cold cache, because a warm cache can hide the problem.

## 128: How do you run a transition only when the page is in view?

Check `document.visibilityState` before you start the transition. Background tabs may skip animations, so starting one there wastes work. The DOM update still runs, so the page state stays correct.

## 129: How do view transitions work with service workers?

A service worker can respond to a navigation with a cached page, and the cross-document transition still runs when the rule is set on both pages. The transition uses the page the service worker returns. Make sure the cached page includes the same `@view-transition` rule as the live page.

## 130: What happens if the new page returns an error?

The browser shows the error page, and the transition may run to that page. Some error pages do not include the view transition rule, so no animation runs. Check the error page in your test suite.

## 131: How do you combine view transitions with the Speculation Rules API for prerendering?

Prerendered pages are loaded in the background, so the new page can be revealed fast. The transition still needs the rule on both pages. Prerendering costs memory and bandwidth, so use rules only for links the user is likely to click.

## 132: What is the risk of animating a canvas element?

A canvas is captured as an image, so its content is frozen during the transition. Redraw the canvas after the transition ends or in the `ready` promise. Plan the animation so the canvas does not need to change during the snapshot.

## 133: How do you animate a shared element between a grid and a full page?

Name the grid image and the full-page image with the same name, and keep the names unique on each page. Set the name in the update callback so the matching is right at the time of capture. Use types to pick a different animation for opening and closing.

## 134: How do you handle a transition when the target element is rendered lazily?

Make sure the target is in the DOM before the update callback returns, which may mean waiting for the data. If it renders later, the browser has no matching element and falls back to the root crossfade. Render the placeholder with the same name first, and fill in the content later.

## 135: How do view transitions interact with a sticky header?

A sticky header stays in place during scrolling, so it may be included in the root snapshot. If you do not want it to fade, give it a name and keep its name the same on both states. You can also hide the header during the transition.

## 136: What are the security limits of view transitions?

A view transition does not give your JavaScript access to the pixels it shows, so it does not leak cross-origin content to your scripts. The transition is only a visual effect, though. Do not rely on it to hide sensitive content, and keep the normal security rules for your own pages.

## 137: Does a view transition change how content is announced to users with assistive technology?

No. The accessibility tree is built from the DOM, not from the pseudo-element tree. The animation is a visual effect, so screen reader users hear the same content as before. Focus and live region updates still need your code.

## 138: What is a good way to support keyboard users during transitions?

Keep the focus on an element that still exists after the update, or move it to a stable target such as the main heading. Avoid making the user wait for the animation before they can tab. A short transition with immediate focus works well for keyboard users.

## 139: How do you avoid a race condition between two transitions in a SPA?

Track the current navigation with an id or a token. In each callback, check whether the id is still current before you update the DOM. This stops an old navigation from overwriting a newer one when the user clicks quickly.

```js
let current = 0;

async function navigate(url) {
  const id = ++current;
  const data = await fetchPage(url);
  if (id !== current) return;
  document.startViewTransition(() => renderPage(data));
}
```

## 140: Why does the update callback run synchronously in some cases?

The browser calls the callback as soon as it has captured the old state. If the callback has no async work, the DOM update happens in the same task. Using `flushSync` in React and similar tools makes sure the DOM is complete before the callback returns.

## 141: How do you choose between the object form and the function form of startViewTransition()?

Use the function form when you only need to update the DOM. Use the object form when you need types or other options. The object form makes the intent clear and keeps the animation choice next to the update.

## 142: What is the design trade-off of using many transition types?

Types let you change the animation for each kind of navigation, but each type adds CSS rules and testing work. Too many types make the animations hard to keep consistent. Start with two or three types, such as forward and back, and add more only when there is a real need.

## 143: How do you handle a transition when the user navigates away mid-animation?

The browser can start a new transition, which skips the current one. Your code should keep the navigation logic separate from the animation, so the new route still renders. Check that the `finished` and `ready` promises are handled so no errors are left unhandled.

## 144: How do you handle promise rejections from a transition?

Attach handlers to `updateCallbackDone`, `ready` and `finished`, or at least to the ones you use. A skipped transition rejects these promises, and unhandled rejections show up as console errors. Catch them and log only the useful information.

```js
const transition = document.startViewTransition(() => update());
transition.ready.catch(() => {});
transition.finished.catch(() => {});
```

## 145: Why would a transition not show any animation even when it runs?

The most common reasons are that no element has a name, the rule for CSS animations is overridden, or the browser skipped the transition. Check that the pseudo-elements exist in DevTools while the transition runs. Also check for `animation: none` rules left from an earlier test.

## 146: How would you design the transitions for a product gallery with a modal?

Give the thumbnail and the modal image the same name, and set the name in the update callback. Use a type such as `open-modal` for the open animation and `close-modal` for the close. Keep the modal focusable and restore focus to the thumbnail when it closes.

## 147: How would you add view transitions to a multi-page site with a shared header?

Add the `@view-transition` rule to the shared stylesheet, and name the header with a fixed name. The header then stays in place without flashing during navigation. Each page keeps its own names for the main content so the transition is clean.

## 148: How would you ship view transitions to a large production app safely?

Start with a single route, and feature-detect the API. Add reduced motion support, keep names unique, and measure the frame time on real devices. Roll it out with a feature flag so you can turn it off if you see problems.

## 149: How do you explain the difference between view transitions and CSS transitions to an interviewer?

CSS transitions animate changes to one property on one element when its style changes. View transitions take a snapshot of the whole page or named parts, change the DOM, and then animate between the two snapshots. Use CSS transitions for small state changes, and view transitions for changes that move or replace large parts of the UI.

## 150: What is a common mistake when starting with view transitions?

A common mistake is to name too many elements, or to reuse the same name on two visible elements. Another is to forget reduced motion support, or to trigger a transition for every small update. Start with a few named elements on a single route, test the results, and expand from there.
