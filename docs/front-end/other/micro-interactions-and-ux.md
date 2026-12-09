# Micro-interactions and UX Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions on micro-interactions and UX for front-end developers: 50 easy, 50 moderate and 50 advanced. The answers cover feedback states, loading UI, optimistic updates, motion, reduced motion, focus and toasts. Code examples use modern CSS, HTML, JavaScript and React 19.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a micro-interaction?](#1-what-is-a-micro-interaction)
- [2: Why do micro-interactions matter for user experience?](#2-why-do-micro-interactions-matter-for-user-experience)
- [3: What states should an interactive element have?](#3-what-states-should-an-interactive-element-have)
- [4: What is the difference between the hover and focus pseudo-classes?](#4-what-is-the-difference-between-the-hover-and-focus-pseudo-classes)
- [5: What is focus-visible and why should you use it?](#5-what-is-focus-visible-and-why-should-you-use-it)
- [6: When does the active state apply?](#6-when-does-the-active-state-apply)
- [7: What is the difference between disabled and aria-disabled?](#7-what-is-the-difference-between-disabled-and-aria-disabled)
- [8: Why show a loading state?](#8-why-show-a-loading-state)
- [9: When is a spinner a poor choice?](#9-when-is-a-spinner-a-poor-choice)
- [10: What is a skeleton screen?](#10-what-is-a-skeleton-screen)
- [11: Why should a spinner wait before it appears?](#11-why-should-a-spinner-wait-before-it-appears)
- [12: What is an empty state?](#12-what-is-an-empty-state)
- [13: What makes a good error message?](#13-what-makes-a-good-error-message)
- [14: What is a success state and why does it matter?](#14-what-is-a-success-state-and-why-does-it-matter)
- [15: What is a toast notification?](#15-what-is-a-toast-notification)
- [16: How long should a toast stay on screen?](#16-how-long-should-a-toast-stay-on-screen)
- [17: What does the CSS transition property do?](#17-what-does-the-css-transition-property-do)
- [18: Which CSS properties are cheap to animate?](#18-which-css-properties-are-cheap-to-animate)
- [19: Why should you avoid animating width and height?](#19-why-should-you-avoid-animating-width-and-height)
- [20: What is an easing function?](#20-what-is-an-easing-function)
- [21: What is a good duration for a small UI transition?](#21-what-is-a-good-duration-for-a-small-ui-transition)
- [22: What is prefers-reduced-motion?](#22-what-is-prefers-reduced-motion)
- [23: How do you write CSS that respects reduced motion?](#23-how-do-you-write-css-that-respects-reduced-motion)
- [24: What does the hover media query do?](#24-what-does-the-hover-media-query-do)
- [25: What is a good minimum touch target size?](#25-what-is-a-good-minimum-touch-target-size)
- [26: What is the difference between a CSS transition and a CSS animation?](#26-what-is-the-difference-between-a-css-transition-and-a-css-animation)
- [27: What should a clickable element look like?](#27-what-should-a-clickable-element-look-like)
- [28: Why should you not remove the focus outline?](#28-why-should-you-not-remove-the-focus-outline)
- [29: What does pointer-events none do?](#29-what-does-pointer-events-none-do)
- [30: What is aria-live?](#30-what-is-aria-live)
- [31: What is the difference between a status role and an alert role?](#31-what-is-the-difference-between-a-status-role-and-an-alert-role)
- [32: What is optimistic UI?](#32-what-is-optimistic-ui)
- [33: What is perceived performance?](#33-what-is-perceived-performance)
- [34: How do skeleton screens help with layout shift?](#34-how-do-skeleton-screens-help-with-layout-shift)
- [35: What is the difference between determinate and indeterminate progress?](#35-what-is-the-difference-between-determinate-and-indeterminate-progress)
- [36: Why should feedback appear close to the point of action?](#36-why-should-feedback-appear-close-to-the-point-of-action)
- [37: When should a tooltip appear?](#37-when-should-a-tooltip-appear)
- [38: What is the difference between a modal and a popover?](#38-what-is-the-difference-between-a-modal-and-a-popover)
- [39: What is inline validation?](#39-what-is-inline-validation)
- [40: What is the user-invalid pseudo-class?](#40-what-is-the-user-invalid-pseudo-class)
- [41: How do you show a loading state on a button?](#41-how-do-you-show-a-loading-state-on-a-button)
- [42: What is the aria-busy attribute?](#42-what-is-the-aria-busy-attribute)
- [43: What is haptic feedback on the web?](#43-what-is-haptic-feedback-on-the-web)
- [44: Why is undo often better than a confirmation dialog?](#44-why-is-undo-often-better-than-a-confirmation-dialog)
- [45: What is the difference between a toast and an inline message?](#45-what-is-the-difference-between-a-toast-and-an-inline-message)
- [46: What is a step indicator in a multi-step flow?](#46-what-is-a-step-indicator-in-a-multi-step-flow)
- [47: What is the difference between a visual state and a semantic state?](#47-what-is-the-difference-between-a-visual-state-and-a-semantic-state)
- [48: Why avoid a full-screen splash screen on every page?](#48-why-avoid-a-full-screen-splash-screen-on-every-page)
- [49: Why do hover menus need a small delay?](#49-why-do-hover-menus-need-a-small-delay)
- [50: What is microcopy and why does it matter for micro-interactions?](#50-what-is-microcopy-and-why-does-it-matter-for-micro-interactions)

### Moderate Questions (51-100)

- [51: What is the CSS starting-style rule?](#51-what-is-the-css-starting-style-rule)
- [52: How do you animate an element leaving the DOM?](#52-how-do-you-animate-an-element-leaving-the-dom)
- [53: How does the View Transitions API work?](#53-how-does-the-view-transitions-api-work)
- [54: How do you check reduced motion in JavaScript?](#54-how-do-you-check-reduced-motion-in-javascript)
- [55: How do you control a running Web Animations API animation?](#55-how-do-you-control-a-running-web-animations-api-animation)
- [56: What is the FLIP technique?](#56-what-is-the-flip-technique)
- [57: How do you build an optimistic update with TanStack Query?](#57-how-do-you-build-an-optimistic-update-with-tanstack-query)
- [58: How does the useOptimistic hook work in React 19?](#58-how-does-the-useoptimistic-hook-work-in-react-19)
- [59: What does isPending from useTransition give you?](#59-what-does-ispending-from-usetransition-give-you)
- [60: How does useFormStatus help with submit buttons?](#60-how-does-useformstatus-help-with-submit-buttons)
- [61: How does useActionState work?](#61-how-does-useactionstate-work)
- [62: How do you show a skeleton while a component suspends?](#62-how-do-you-show-a-skeleton-while-a-component-suspends)
- [63: What does keepPreviousData do in TanStack Query?](#63-what-does-keeppreviousdata-do-in-tanstack-query)
- [64: How do you handle race conditions in a search with feedback?](#64-how-do-you-handle-race-conditions-in-a-search-with-feedback)
- [65: What is the difference between debounce and throttle for UI feedback?](#65-what-is-the-difference-between-debounce-and-throttle-for-ui-feedback)
- [66: How do you build a toast region with a queue?](#66-how-do-you-build-a-toast-region-with-a-queue)
- [67: How do you pause a toast timer on hover and focus?](#67-how-do-you-pause-a-toast-timer-on-hover-and-focus)
- [68: How do you show a toast for an async action with Sonner?](#68-how-do-you-show-a-toast-for-an-async-action-with-sonner)
- [69: How does a native dialog manage focus?](#69-how-does-a-native-dialog-manage-focus)
- [70: How do you return focus after a modal closes?](#70-how-do-you-return-focus-after-a-modal-closes)
- [71: How do you animate a dialog opening and closing?](#71-how-do-you-animate-a-dialog-opening-and-closing)
- [72: How does the popover attribute work?](#72-how-does-the-popover-attribute-work)
- [73: How do scroll-driven animations work?](#73-how-do-scroll-driven-animations-work)
- [74: What is the CSS linear easing function?](#74-what-is-the-css-linear-easing-function)
- [75: How do motion libraries handle reduced motion?](#75-how-do-motion-libraries-handle-reduced-motion)
- [76: How do you build a shimmer skeleton that respects reduced motion?](#76-how-do-you-build-a-shimmer-skeleton-that-respects-reduced-motion)
- [77: How do you show upload progress?](#77-how-do-you-show-upload-progress)
- [78: How do you measure Core Web Vitals in production?](#78-how-do-you-measure-core-web-vitals-in-production)
- [79: How do you show progress for a long server job?](#79-how-do-you-show-progress-for-a-long-server-job)
- [80: How do you show stale data while it refreshes?](#80-how-do-you-show-stale-data-while-it-refreshes)
- [81: How do you guard a button against double clicks?](#81-how-do-you-guard-a-button-against-double-clicks)
- [82: What is the focus-within pseudo-class?](#82-what-is-the-focus-within-pseudo-class)
- [83: What is the has selector and how do you use it for feedback?](#83-what-is-the-has-selector-and-how-do-you-use-it-for-feedback)
- [84: How do you wait for a CSS transition to finish in JavaScript?](#84-how-do-you-wait-for-a-css-transition-to-finish-in-javascript)
- [85: How do you build a count-up number animation?](#85-how-do-you-build-a-count-up-number-animation)
- [86: How do you reveal elements on scroll with IntersectionObserver?](#86-how-do-you-reveal-elements-on-scroll-with-intersectionobserver)
- [87: How do you keep a toast from causing layout shift?](#87-how-do-you-keep-a-toast-from-causing-layout-shift)
- [88: How do you build an accessible toggle?](#88-how-do-you-build-an-accessible-toggle)
- [89: How do you show server validation errors after submit?](#89-how-do-you-show-server-validation-errors-after-submit)
- [90: How do you use aria-describedby for hints and errors?](#90-how-do-you-use-aria-describedby-for-hints-and-errors)
- [91: How do you announce dynamic messages in React?](#91-how-do-you-announce-dynamic-messages-in-react)
- [92: How do you show copy-to-clipboard feedback?](#92-how-do-you-show-copy-to-clipboard-feedback)
- [93: What does the inert attribute do?](#93-what-does-the-inert-attribute-do)
- [94: How do you animate list reordering in the motion library?](#94-how-do-you-animate-list-reordering-in-the-motion-library)
- [95: How do you scroll to an element with reduced motion in mind?](#95-how-do-you-scroll-to-an-element-with-reduced-motion-in-mind)
- [96: How do you handle a slow request that may hang?](#96-how-do-you-handle-a-slow-request-that-may-hang)
- [97: What does content-visibility auto do?](#97-what-does-content-visibility-auto-do)
- [98: What is fetchpriority and how does it help?](#98-what-is-fetchpriority-and-how-does-it-help)
- [99: How do you keep image placeholders from shifting the layout?](#99-how-do-you-keep-image-placeholders-from-shifting-the-layout)
- [100: How do you test reduced motion in Playwright?](#100-how-do-you-test-reduced-motion-in-playwright)

### Advanced Questions (101-150)

- [101: How would you design feedback states for a multi-step checkout?](#101-how-would-you-design-feedback-states-for-a-multi-step-checkout)
- [102: What causes jank in long lists and how do you reduce it?](#102-what-causes-jank-in-long-lists-and-how-do-you-reduce-it)
- [103: How do you find the cause of dropped frames?](#103-how-do-you-find-the-cause-of-dropped-frames)
- [104: How does the compositor thread help animations?](#104-how-does-the-compositor-thread-help-animations)
- [105: What does will-change do and what are the risks?](#105-what-does-will-change-do-and-what-are-the-risks)
- [106: Why do scroll listeners cause jank and how do you fix them?](#106-why-do-scroll-listeners-cause-jank-and-how-do-you-fix-them)
- [107: How do you roll back optimistic updates when several requests are in flight?](#107-how-do-you-roll-back-optimistic-updates-when-several-requests-are-in-flight)
- [108: Why do idempotency keys matter for retried optimistic actions?](#108-why-do-idempotency-keys-matter-for-retried-optimistic-actions)
- [109: When should you keep the old UI instead of showing a spinner?](#109-when-should-you-keep-the-old-ui-instead-of-showing-a-spinner)
- [110: How does Interaction to Next Paint relate to feedback?](#110-how-does-interaction-to-next-paint-relate-to-feedback)
- [111: What response times should an interface aim for?](#111-what-response-times-should-an-interface-aim-for)
- [112: How do you measure the delay between an input and its visual feedback?](#112-how-do-you-measure-the-delay-between-an-input-and-its-visual-feedback)
- [113: Why should a requestAnimationFrame loop use time instead of frame counts?](#113-why-should-a-requestanimationframe-loop-use-time-instead-of-frame-counts)
- [114: How do you handle large time steps in a physics or easing loop?](#114-how-do-you-handle-large-time-steps-in-a-physics-or-easing-loop)
- [115: How do you design a toast queue with priorities?](#115-how-do-you-design-a-toast-queue-with-priorities)
- [116: How do you make animations interruptible?](#116-how-do-you-make-animations-interruptible)
- [117: When are spring animations better than easing curves?](#117-when-are-spring-animations-better-than-easing-curves)
- [118: How do you build reduced motion into a design token system?](#118-how-do-you-build-reduced-motion-into-a-design-token-system)
- [119: Does reduced motion mean removing all feedback?](#119-does-reduced-motion-mean-removing-all-feedback)
- [120: How do you keep focus correct when an animated item is deleted?](#120-how-do-you-keep-focus-correct-when-an-animated-item-is-deleted)
- [121: How do View Transitions interact with focus and assistive technology?](#121-how-do-view-transitions-interact-with-focus-and-assistive-technology)
- [122: How do you avoid transitions running on page load?](#122-how-do-you-avoid-transitions-running-on-page-load)
- [123: How do you animate height from zero to auto?](#123-how-do-you-animate-height-from-zero-to-auto)
- [124: How do you show offline feedback?](#124-how-do-you-show-offline-feedback)
- [125: How do you handle writes made while offline?](#125-how-do-you-handle-writes-made-while-offline)
- [126: How do you measure whether micro-interactions help?](#126-how-do-you-measure-whether-micro-interactions-help)
- [127: How do you detect rage clicks?](#127-how-do-you-detect-rage-clicks)
- [128: How do loading states work with server rendering and streaming?](#128-how-do-loading-states-work-with-server-rendering-and-streaming)
- [129: How do you avoid hydration mismatches in animated components?](#129-how-do-you-avoid-hydration-mismatches-in-animated-components)
- [130: How does the placement of Suspense boundaries affect perceived performance?](#130-how-does-the-placement-of-suspense-boundaries-affect-perceived-performance)
- [131: How does loading.js work in the Next.js App Router?](#131-how-does-loadingjs-work-in-the-nextjs-app-router)
- [132: How do prefers-contrast and forced-colors affect focus styles?](#132-how-do-prefers-contrast-and-forced-colors-affect-focus-styles)
- [133: Why should errors not depend on color alone?](#133-why-should-errors-not-depend-on-color-alone)
- [134: How do you keep micro-interactions working in progressive enhancement?](#134-how-do-you-keep-micro-interactions-working-in-progressive-enhancement)
- [135: How do you give keyboard users an alternative to drag and drop?](#135-how-do-you-give-keyboard-users-an-alternative-to-drag-and-drop)
- [136: Where should focus go after a single-page app route change?](#136-where-should-focus-go-after-a-single-page-app-route-change)
- [137: What should you do when async content replaces the focused element?](#137-what-should-you-do-when-async-content-replaces-the-focused-element)
- [138: Can you use network hints to reduce motion or heavy effects?](#138-can-you-use-network-hints-to-reduce-motion-or-heavy-effects)
- [139: What are the trade-offs of Lottie animations?](#139-what-are-the-trade-offs-of-lottie-animations)
- [140: How do you keep micro-interactions consistent across a large team?](#140-how-do-you-keep-micro-interactions-consistent-across-a-large-team)
- [141: How do you test timing-sensitive feedback?](#141-how-do-you-test-timing-sensitive-feedback)
- [142: When should progress come from the server, and when from the client?](#142-when-should-progress-come-from-the-server-and-when-from-the-client)
- [143: How do you show partial failures in a batch action?](#143-how-do-you-show-partial-failures-in-a-batch-action)
- [144: What does the motion layout animation cost?](#144-what-does-the-motion-layout-animation-cost)
- [145: How do you choose between CSS, the Web Animations API and an animation library?](#145-how-do-you-choose-between-css-the-web-animations-api-and-an-animation-library)
- [146: A dashboard feels slow even though the API is fast. How do you investigate?](#146-a-dashboard-feels-slow-even-though-the-api-is-fast-how-do-you-investigate)
- [147: Users on low-end Android report stutter when scrolling a page with a blurred sticky header. What do you do?](#147-users-on-low-end-android-report-stutter-when-scrolling-a-page-with-a-blurred-sticky-header-what-do-you-do)
- [148: A form submit takes three seconds on a poor network. How do you design the feedback?](#148-a-form-submit-takes-three-seconds-on-a-poor-network-how-do-you-design-the-feedback)
- [149: Legal says loading indicators must not hide content from screen reader users. How do you structure them?](#149-legal-says-loading-indicators-must-not-hide-content-from-screen-reader-users-how-do-you-structure-them)
- [150: What should you check when reviewing micro-interactions in a pull request?](#150-what-should-you-check-when-reviewing-micro-interactions-in-a-pull-request)

---

# Easy Questions (1-50)

## 1: What is a micro-interaction?

A micro-interaction is a small, single-purpose moment in a product. Examples are a button that changes color on hover, a like icon that pulses when tapped, or a form field that shows a checkmark when the input is valid. Each one gives feedback, shows the state of the system, or guides the user to the next step.

## 2: Why do micro-interactions matter for user experience?

They show people that the app received their input. A tap that gives no visible response often makes users tap again, which can cause duplicate actions. Clear feedback reduces doubt and errors, and it makes an interface feel responsive even when the work behind it takes time.

## 3: What states should an interactive element have?

Most buttons and links need a default, hover, focus, active (pressed) and disabled state. Buttons that trigger async work also need a loading state. Some controls need selected, invalid or error states too. Each state should look different enough that the user can tell what the element is doing without reading a label.

## 4: What is the difference between the hover and focus pseudo-classes?

The hover state applies while a pointer is over the element. The focus state applies when the element has keyboard or programmatic focus. Keyboard users never hover, so a style that only exists in the hover state is invisible to them. Style both.

## 5: What is focus-visible and why should you use it?

The focus-visible pseudo-class matches when the browser decides a focus ring should be shown. That is usually after keyboard navigation, not after a mouse click. You get a clear ring for keyboard users without a ring appearing every time someone clicks a button.

```css
button:focus-visible {
  outline: 3px solid #2563eb;
  outline-offset: 2px;
}
```

## 6: When does the active state apply?

The active state applies while an element is being pressed, from pointer down until pointer up. For buttons, it also applies between key down and key up on Space or Enter. It gives instant feedback that the press registered. Keep it subtle, such as a slight scale-down or a darker background, so it does not feel laggy.

## 7: What is the difference between disabled and aria-disabled?

The disabled attribute removes an element from the tab order and blocks clicks. The aria-disabled="true" attribute only tells assistive technology that the control is unavailable. The element stays focusable, so your code must block the action itself. Use aria-disabled when users should still reach the control and read why it is unavailable.

## 8: Why show a loading state?

Without one, the user cannot tell whether a request started, is stuck, or failed. A loading state confirms that work is in progress and helps prevent repeated clicks. Pair it with a control that ignores extra clicks while the request runs.

## 9: When is a spinner a poor choice?

A spinner says that something is happening, but it gives no sense of how long the wait will be. For waits longer than a few seconds, a progress bar or a skeleton screen usually works better. Spinners fit short, unknown waits, such as a button that submits a small form.

## 10: What is a skeleton screen?

A skeleton screen shows gray placeholder shapes in the layout of the content that is still loading. It sets expectations about the page structure and makes the wait feel shorter. It also prevents the page from jumping when the real content arrives, as long as the placeholders take up about the same space.

## 11: Why should a spinner wait before it appears?

If a request finishes in 100 ms, a spinner that flashes for a moment looks like a glitch. Many teams delay the spinner by about 200 to 300 ms. The spinner shows only when the wait is long enough to need it.

```js
function showSpinnerLater(show, delay = 250) {
  const timer = setTimeout(() => show(true), delay);
  return () => {
    clearTimeout(timer);
    show(false);
  };
}
```

## 12: What is an empty state?

An empty state is what a user sees when a list, table or page has no data yet. A good empty state explains why it is empty and what to do next, such as a button that creates the first item. A blank area with no text makes people think something is broken.

## 13: What makes a good error message?

A good error message says what went wrong in plain words and what the user can do about it. "Password must be at least 8 characters" is more useful than "Invalid input". Show the message near the field or action that failed, and do not blame the user.

## 14: What is a success state and why does it matter?

A success state confirms that an action worked. After saving a form, a short message, a checkmark on the button or an updated list item tells the user that the change is real. Without it, people often click save again or wonder whether their change was lost.

## 15: What is a toast notification?

A toast is a small, temporary message, usually placed in a corner or at the top of the screen, that reports the result of an action. A message such as "Message sent" is a typical example. Toasts do not block the page. They suit low-stakes results, while errors that need action should stay on screen until the user handles them.

## 16: How long should a toast stay on screen?

A common range is 4 to 8 seconds for a short message, with more time for longer text. Pause the timer while the user hovers over or focuses the toast. Never auto-dismiss a toast that holds an action the user must take. People who read slowly or use assistive technology need enough time to read it.

## 17: What does the CSS transition property do?

The transition property animates a change between two values of a property, such as background-color or transform. You set the property, duration and timing function, for example `transition: background-color 200ms ease-out;`. A transition does not start on its own. A state change, such as a class being added or a hover starting, has to trigger it.

## 18: Which CSS properties are cheap to animate?

The transform and opacity properties are the safest choices. Browsers can often run them on the compositor thread, so the main thread stays free for other work. Properties that affect layout, such as width, height, top, left and margin, force the browser to recalculate layout on every frame, which can cause jank.

## 19: Why should you avoid animating width and height?

Changing width or height forces layout work for the element and often for its neighbors. On low-end phones this makes animations stutter. Use transform: scale() instead, or animate the content inside a box with a fixed size.

## 20: What is an easing function?

An easing function controls how the speed of an animation changes over time. The linear value moves at a constant speed. The ease-out value starts fast and slows down, which suits elements entering the screen. The ease-in value starts slow and speeds up, which suits elements leaving the screen. The ease-in-out value does both. Custom curves use cubic-bezier().

## 21: What is a good duration for a small UI transition?

Most small transitions, such as a hover color change or a menu opening, feel right between 100 and 300 ms. Larger movements, such as a full-screen panel, can take a bit longer. Animations that run past about half a second start to feel slow in everyday use.

## 22: What is prefers-reduced-motion?

It is a media feature that reflects the user's operating system setting for reducing motion. People with vestibular disorders or motion sensitivity can feel dizzy or sick from large movements. Respect the setting by removing or reducing non-essential animation.

## 23: How do you write CSS that respects reduced motion?

Keep the motion by default, then remove or shorten it inside a reduced-motion query. Keep changes that do not move anything, such as a color or opacity fade, where you can.

```css
.card {
  transition: transform 300ms ease-out;
}

@media (prefers-reduced-motion: reduce) {
  .card {
    transition: none;
  }
}
```

## 24: What does the hover media query do?

The `@media (hover: hover)` query matches devices whose primary input can hover, such as a mouse or trackpad. Touch screens usually cannot hover. Wrap hover-only styles in this query so they do not stay stuck after a tap on a phone.

```css
@media (hover: hover) {
  .btn:hover {
    background: #1d4ed8;
  }
}
```

## 25: What is a good minimum touch target size?

WCAG 2.2 success criterion 2.5.8 (Target Size, Minimum) asks for at least 24 by 24 CSS pixels, with some exceptions. Apple's Human Interface Guidelines suggest 44 by 44 points, and Material Design suggests 48 by 48 dp. For primary controls on mobile, aim for the larger size, and leave space between small targets.

## 26: What is the difference between a CSS transition and a CSS animation?

A transition runs once between two states when a property changes. An animation uses @keyframes, can run on its own, can repeat and can pass through several steps. Use transitions for hover and state changes, and animations for loading indicators and multi-step effects.

## 27: What should a clickable element look like?

It should look clickable before the user touches it, through a clear shape, text, an icon or an underline. It should show a response on hover, focus and press, and it should show a visible focus ring for keyboard users. The cursor: pointer style is a small extra cue on desktop. It does not replace the other signals.

## 28: Why should you not remove the focus outline?

Without a visible focus indicator, keyboard users cannot see where they are on the page. Writing `outline: none` with nothing to replace it fails WCAG 2.4.7 (Focus Visible). If the browser default looks wrong to you, replace it with a custom ring using focus-visible.

## 29: What does pointer-events none do?

It makes an element ignore mouse and touch input, so clicks pass through to whatever is behind it. It suits decorative overlays and elements that should not respond during an animation. It does not stop keyboard focus, so do not use it alone to disable a control.

## 30: What is aria-live?

The aria-live attribute marks a region so that screen readers announce changes inside it without moving focus. The polite value waits until the user pauses before announcing. The assertive value interrupts right away. Use polite for most status updates.

## 31: What is the difference between a status role and an alert role?

The status role is a polite live region, which suits updates such as "3 items saved". The alert role is assertive and interrupts the user, so reserve it for urgent errors. Put the live region in the DOM before its text changes. Screen readers often skip content that appears together with its container.

## 32: What is optimistic UI?

Optimistic UI updates the screen as if an action has already worked, then sends the request in the background. If the server agrees, nothing changes. If the request fails, the app rolls back the change and shows an error. It makes actions feel instant. It works best for actions that rarely fail, such as liking a post.

## 33: What is perceived performance?

Perceived performance is how fast an app feels to the user, which can differ from the measured load time. Techniques that improve it include showing content early, skeleton screens, optimistic updates and keeping the interface responsive while work runs in the background.

## 34: How do skeleton screens help with layout shift?

Layout shift happens when content jumps because elements appear or change size after the page loads. It hurts the Cumulative Layout Shift score and makes users lose their place. A skeleton that reserves the same space as the real content keeps the page stable when the data arrives.

## 35: What is the difference between determinate and indeterminate progress?

A determinate indicator shows a known amount of progress, such as 40 percent for an upload. An indeterminate indicator shows that work is happening without showing how much is left. Use determinate progress whenever you can measure the work.

```html
<progress value="40" max="100">40%</progress> <progress></progress>
```

The first element is determinate. The second has no value attribute, so it is indeterminate.

## 36: Why should feedback appear close to the point of action?

People look at the place where they clicked or where their focus is. A message placed at the top of the page or in a corner can go unnoticed. Show button state, field errors and inline results next to the control that changed.

## 37: When should a tooltip appear?

Tooltips help when an icon or short label needs more explanation. Show them on hover and on keyboard focus, after a short delay, and let users dismiss them with Escape. Do not put essential information only in a tooltip, because touch users and some screen reader users may never reach it.

## 38: What is the difference between a modal and a popover?

A modal blocks interaction with the rest of the page until the user closes it, so it needs focus management. A popover is a small layer, such as a menu or a short info panel, that does not have to block the page. The HTML dialog element and the popover attribute both give you built-in behavior for these patterns.

## 39: What is inline validation?

Inline validation checks a field and shows a message next to it, either as the user types, when the field loses focus, or on submit. It helps people fix mistakes early. Showing an error while the user is still typing their first character feels like nagging, so validate on blur or after the first submit as a good default.

## 40: What is the user-invalid pseudo-class?

The user-invalid pseudo-class matches a form control that is invalid after the user has interacted with it. The plain invalid pseudo-class matches as soon as the page loads when a required field is empty, which shows red errors too early. Use user-invalid to style errors once the user has had a chance to fill the field.

```css
input:user-invalid {
  border-color: #dc2626;
}
```

## 41: How do you show a loading state on a button?

Replace the label or add a spinner inside the button. Keep the button width stable so the layout does not jump, and ignore extra clicks while the request runs. Keep the text readable, such as "Saving...", so the state is clear without the spinner. Screen reader users then hear the same change.

## 42: What is the aria-busy attribute?

The aria-busy="true" attribute tells assistive technology that an element is being updated and its content may not be final. Screen readers can wait before they announce changes inside it. Set it on a region such as a results list while it loads, then set it back to false when the update ends.

## 43: What is haptic feedback on the web?

Haptic feedback is a short vibration that confirms a tap. The Vibration API, through navigator.vibrate(), can trigger it on some Android browsers. iOS Safari does not support it, so never rely on it for important feedback. Keep it subtle and optional.

```js
if ("vibrate" in navigator) {
  navigator.vibrate(10);
}
```

## 44: Why is undo often better than a confirmation dialog?

Confirmation dialogs interrupt people, and many users click "OK" without reading them. An undo option shown in a toast lets people recover quickly and keeps the flow fast. Save confirmation dialogs for actions that cannot be undone, such as permanent deletion, or that cost money.

## 45: What is the difference between a toast and an inline message?

A toast is temporary and sits apart from the content. An inline message stays next to the form field or section it describes until the problem is fixed. Use inline messages for errors the user must fix, and use toasts for results that need no action.

## 46: What is a step indicator in a multi-step flow?

A step indicator shows where the user is in a process, such as "Step 2 of 4" for a checkout. It sets expectations about how long the flow is and lets people go back to earlier steps. Mark the current step with aria-current="step" so screen readers can announce it.

## 47: What is the difference between a visual state and a semantic state?

A visual state is how an element looks, such as a red border or a check icon. A semantic state is what assistive technology reads from the element, set with attributes such as aria-invalid, aria-checked, aria-pressed or aria-expanded. A good component sets both, because a color change alone does not reach screen reader users.

## 48: Why avoid a full-screen splash screen on every page?

A splash screen hides the content and adds time before the user can act. Showing one on every navigation feels slow. Show the page shell right away, use skeletons for the parts that are still loading, and reserve splash screens for the first launch of an app when they are really needed.

## 49: Why do hover menus need a small delay?

A short delay before a hover menu or tooltip opens prevents flicker when the pointer crosses the screen. Typical delays fall around 100 to 300 ms. Hiding the menu after a short delay also lets users move the pointer diagonally toward a submenu without losing it.

## 50: What is microcopy and why does it matter for micro-interactions?

Microcopy is the short text in buttons, labels, hints, error messages and status updates. Clear text such as "Try again" or "Saved to drafts" explains what happened and what to do next. Vague text like "Submit" or "Error" adds confusion, even when the animation around it is good.

# Moderate Questions (51-100)

## 51: What is the CSS starting-style rule?

The `@starting-style` rule sets the styles an element has before its first style change, so a transition can run when the element enters the page. Without it, a newly inserted element jumps straight to its final style and nothing animates. It is supported in current Chromium, Safari and Firefox builds, but check MDN for the version you need.

```css
.toast {
  opacity: 1;
  transform: translateY(0);
  transition:
    opacity 200ms ease-out,
    transform 200ms ease-out;
}

@starting-style {
  .toast {
    opacity: 0;
    transform: translateY(8px);
  }
}
```

## 52: How do you animate an element leaving the DOM?

Run an exit animation with the Web Animations API, wait for its finished promise, then remove the element. The `finished` promise rejects if the animation is cancelled, so catch that case. Skip the animation when the user prefers reduced motion.

```js
async function removeWithFade(el) {
  const reduce = matchMedia("(prefers-reduced-motion: reduce)").matches;
  try {
    if (!reduce) {
      await el.animate([{ opacity: 1 }, { opacity: 0 }], {
        duration: 200,
        easing: "ease-in",
        fill: "forwards",
      }).finished;
    }
  } catch {
    // The animation was cancelled, so remove the element anyway.
  }
  el.remove();
}
```

## 53: How does the View Transitions API work?

The View Transitions API takes a snapshot of the page, runs your DOM update, takes a snapshot of the new state and cross-fades between them. You call `document.startViewTransition()` with a callback that makes the change. The browser animates the default cross-fade, and you can style the parts with `::view-transition-old()` and `::view-transition-new()`.

```js
function swapView(update) {
  const reduce = matchMedia("(prefers-reduced-motion: reduce)").matches;
  if (!document.startViewTransition || reduce) {
    update();
    return;
  }
  document.startViewTransition(() => update());
}
```

## 54: How do you check reduced motion in JavaScript?

Use `window.matchMedia('(prefers-reduced-motion: reduce)')`. Read the `matches` property before you start an animation, and listen to the `change` event so the code reacts when the user changes the setting while the page is open.

```js
const reduceMotion = window.matchMedia("(prefers-reduced-motion: reduce)");

function animateIn(el) {
  if (reduceMotion.matches) return;
  el.animate([{ opacity: 0 }, { opacity: 1 }], { duration: 200 });
}

reduceMotion.addEventListener("change", () => {
  console.log("Reduced motion is now", reduceMotion.matches);
});
```

## 55: How do you control a running Web Animations API animation?

An `Animation` object has methods such as `pause()`, `play()`, `reverse()`, `finish()` and `cancel()`. Call `commitStyles()` before you cancel an animation if you want to keep its final look. The `element.getAnimations()` method returns every running animation on an element, which helps you stop old animations before you start new ones.

```js
el.getAnimations().forEach((anim) => anim.cancel());
```

## 56: What is the FLIP technique?

FLIP stands for First, Last, Invert and Play. You record where an element is, change the DOM so it moves, then apply a transform that puts it back where it started. Then you animate that transform to zero. It lets you animate a move or reorder with transforms only, which avoids layout work during the animation.

```js
const first = el.getBoundingClientRect();
moveElementInDom(el); // your DOM change
const last = el.getBoundingClientRect();

const dx = first.left - last.left;
const dy = first.top - last.top;

el.animate(
  [{ transform: `translate(${dx}px, ${dy}px)` }, { transform: "none" }],
  { duration: 250, easing: "ease-out" },
);
```

## 57: How do you build an optimistic update with TanStack Query?

Use `onMutate` to cancel in-flight queries, save the previous data and write the new value into the cache. Use `onError` to roll back to the saved value. Use `onSettled` to refetch so the cache matches the server.

```js
const queryClient = useQueryClient();

const mutation = useMutation({
  mutationFn: updateTodo,
  onMutate: async (updated) => {
    await queryClient.cancelQueries({ queryKey: ["todos"] });
    const previous = queryClient.getQueryData(["todos"]);
    queryClient.setQueryData(["todos"], (old) =>
      old.map((t) => (t.id === updated.id ? { ...t, ...updated } : t)),
    );
    return { previous };
  },
  onError: (error, updated, context) => {
    queryClient.setQueryData(["todos"], context.previous);
  },
  onSettled: () => {
    queryClient.invalidateQueries({ queryKey: ["todos"] });
  },
});
```

## 58: How does the useOptimistic hook work in React 19?

The `useOptimistic` hook returns a value that shows an optimistic change while an action is pending. You pass it the real state and an update function. When the action finishes, React shows the real state again, so you must update the real state in your code or the old value returns.

```jsx
import { useOptimistic, useState } from "react";

function LikeButton({ initialLikes, saveLike }) {
  const [likes, setLikes] = useState(initialLikes);
  const [optimisticLikes, addOptimisticLike] = useOptimistic(
    likes,
    (current, delta) => current + delta,
  );

  async function like() {
    addOptimisticLike(1);
    const updated = await saveLike();
    setLikes(updated);
  }

  return (
    <form action={like}>
      <button>{optimisticLikes} likes</button>
    </form>
  );
}
```

## 59: What does isPending from useTransition give you?

`useTransition` returns `isPending`, which is true while a state update wrapped in `startTransition` is still rendering. The old UI stays on screen during that time, so you can dim it or show a small indicator instead of replacing everything with a fallback. It suits tab switches and filters, where the old content is still useful.

```jsx
const [isPending, startTransition] = useTransition();

function selectTab(tab) {
  startTransition(() => setTab(tab));
}

return (
  <section style={{ opacity: isPending ? 0.6 : 1 }}>
    {/* tab content */}
  </section>
);
```

## 60: How does useFormStatus help with submit buttons?

`useFormStatus` from `react-dom` gives a child component the pending state of its parent form. The component must render inside a `<form>` element. This lets a reusable submit button show a pending label without you passing a prop through the tree.

```jsx
import { useFormStatus } from "react-dom";

function SubmitButton() {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? "Saving..." : "Save"}
    </button>
  );
}
```

## 61: How does useActionState work?

`useActionState(action, initialState)` returns the latest state, a form action to pass to `<form action>`, and an `isPending` flag. The action receives the previous state and the form data. It is useful for showing server validation errors next to a form without extra state management.

```jsx
import { useActionState } from "react";

async function saveProfile(prevState, formData) {
  const name = formData.get("name");
  if (!name) return { error: "Name is required" };
  await api.saveName(name);
  return { error: null };
}

function ProfileForm() {
  const [state, formAction, isPending] = useActionState(saveProfile, {
    error: null,
  });

  return (
    <form action={formAction}>
      <input name="name" aria-invalid={!!state.error} />
      {state.error && <p role="alert">{state.error}</p>}
      <button disabled={isPending}>Save</button>
    </form>
  );
}
```

## 62: How do you show a skeleton while a component suspends?

Wrap the component that loads data in a `Suspense` boundary and pass a skeleton as the `fallback`. Place boundaries around the regions that can load on their own, so the rest of the page appears first. A single boundary around the whole page delays everything until the slowest request ends.

```jsx
<Suspense fallback={<ProductSkeleton />}>
  <ProductDetails id={id} />
</Suspense>
```

## 63: What does keepPreviousData do in TanStack Query?

When you pass `placeholderData: keepPreviousData` to `useQuery`, the query keeps showing the previous result while the next one loads. This avoids a flash of empty content when the user moves to another page of results. The `isPlaceholderData` flag tells you when the shown data is the old result.

```js
import { keepPreviousData, useQuery } from "@tanstack/react-query";

const { data, isPlaceholderData } = useQuery({
  queryKey: ["orders", page],
  queryFn: () => fetchOrders(page),
  placeholderData: keepPreviousData,
});
```

## 64: How do you handle race conditions in a search with feedback?

When the user types quickly, earlier requests can finish after later ones and overwrite the newer results. Cancel the previous request with an AbortController before you send the next one. Ignore the `AbortError` in your catch block, since it is expected.

```js
let controller;

async function search(term) {
  controller?.abort();
  controller = new AbortController();

  const res = await fetch(`/api/search?q=${encodeURIComponent(term)}`, {
    signal: controller.signal,
  });
  return res.json();
}
```

## 65: What is the difference between debounce and throttle for UI feedback?

Debounce waits until the input stops changing for a set time, then runs once. Throttle runs at most once per time window while the input keeps changing. Search boxes usually debounce the request by about 200 to 300 ms. Scroll-based effects often use throttle. Show "Searching..." right away, though, so the user knows the input was received even while the request waits.

## 66: How do you build a toast region with a queue?

Keep one live region in the DOM from the start, with role="status" and aria-live="polite". Add each toast as a child element and remove it after its timeout. Cap the number of visible toasts and drop duplicates so a busy action does not flood the screen.

```html
<div class="toast-region" role="status" aria-live="polite"></div>
```

```js
const region = document.querySelector(".toast-region");
const MAX_VISIBLE = 3;

function showToast(message, duration = 5000) {
  if (region.children.length >= MAX_VISIBLE) region.firstElementChild.remove();

  const item = document.createElement("div");
  item.className = "toast";
  item.textContent = message;
  region.append(item);

  setTimeout(() => item.remove(), duration);
}
```

## 67: How do you pause a toast timer on hover and focus?

Store the time left when the user interacts, and clear the timer. Start a new timer with the remaining time when the pointer leaves or focus leaves the toast. Track `focusin` and `focusout` as well as the pointer events so keyboard users get the same pause.

```js
let remaining = 5000;
let startedAt;
let timer;

function resume() {
  startedAt = Date.now();
  timer = setTimeout(dismiss, remaining);
}

function pause() {
  clearTimeout(timer);
  remaining -= Date.now() - startedAt;
}

toastEl.addEventListener("pointerenter", pause);
toastEl.addEventListener("pointerleave", resume);
toastEl.addEventListener("focusin", pause);
toastEl.addEventListener("focusout", resume);
resume();
```

## 68: How do you show a toast for an async action with Sonner?

Sonner is a popular toast library for React. Mount its `Toaster` once in the app. Then call `toast.promise()` with the promise and text for each state. The library shows the loading message and then switches to the success or error message when the promise settles.

```jsx
import { toast } from "sonner";

toast.promise(saveDraft(), {
  loading: "Saving draft...",
  success: "Draft saved",
  error: "Could not save the draft",
});
```

## 69: How does a native dialog manage focus?

When you call `dialog.showModal()`, the browser makes the rest of the page inert, moves focus into the dialog, traps focus inside it and closes it on the Escape key. You do not need a custom focus trap for this. Make sure the dialog has a focusable element or a heading that receives focus first.

```js
const dialog = document.querySelector("#confirm-dialog");
dialog.showModal();
```

## 70: How do you return focus after a modal closes?

Save the element that opened the dialog, then focus it again when the dialog closes. The `close` event fires whether the user pressed Escape, clicked a close button or your code called `dialog.close()`, so use that event rather than a click handler.

```js
const opener = document.activeElement;
dialog.showModal();

dialog.addEventListener("close", () => {
  opener.focus();
});
```

## 71: How do you animate a dialog opening and closing?

Set the closed styles on the dialog, then set the open styles when the `[open]` attribute is present. Use `@starting-style` for the first frame of the opening animation. Include `display` and `overlay` in the transition list with `allow-discrete` so the closing animation finishes before the dialog is hidden.

```css
dialog {
  opacity: 0;
  transform: translateY(8px);
  transition:
    opacity 200ms ease-out,
    transform 200ms ease-out,
    display 200ms allow-discrete,
    overlay 200ms allow-discrete;
  transition-behavior: allow-discrete;
}

dialog[open] {
  opacity: 1;
  transform: none;
}

@starting-style {
  dialog[open] {
    opacity: 0;
    transform: translateY(8px);
  }
}
```

## 72: How does the popover attribute work?

The `popover` attribute turns an element into a popover that the browser shows in the top layer, so you do not need z-index tricks. A button with `popovertarget` opens and closes it without JavaScript. With `popover="auto"`, a click outside the popover or the Escape key closes it.

```html
<button popovertarget="menu">Menu</button>
<div id="menu" popover>
  <a href="/profile">Profile</a>
  <a href="/settings">Settings</a>
</div>
```

## 73: How do scroll-driven animations work?

The `animation-timeline` property links an animation to scroll progress instead of time. `view()` follows an element as it moves through the scroll container, which suits fade-in on reveal. `scroll()` follows the scroll position of the container, which suits a reading progress bar. Check current browser support on MDN before you rely on it, and provide a static fallback.

```css
@supports (animation-timeline: view()) {
  .card {
    animation: fade-in linear both;
    animation-timeline: view();
    animation-range: entry 0% cover 30%;
  }
}

@keyframes fade-in {
  from {
    opacity: 0;
    transform: translateY(24px);
  }
  to {
    opacity: 1;
    transform: none;
  }
}
```

## 74: What is the CSS linear easing function?

The `linear()` function lets you define an easing curve with several points, so you can build a bounce or spring-like curve in pure CSS. Each point is an output value and an optional position along the duration. Browsers have supported it since 2023, so check the current support table before you use it without a fallback.

```css
.drop {
  transition: transform 500ms linear(0, 0.6 25%, 0.9 50%, 1.03 75%, 1);
}
```

## 75: How do motion libraries handle reduced motion?

The `motion` library for React has a `MotionConfig` component. Setting `reducedMotion="user"` makes it follow the system setting. When the setting is on, transform and layout animations are turned off, while opacity animations keep running. You can also check the `useReducedMotion` hook for custom logic.

```jsx
import { MotionConfig } from "motion/react";

export function App({ children }) {
  return <MotionConfig reducedMotion="user">{children}</MotionConfig>;
}
```

## 76: How do you build a shimmer skeleton that respects reduced motion?

Animate the shimmer only when the user has not asked for reduced motion. Without the animation, the skeleton still shows the right shapes as a flat gray block. This keeps the layout signal and drops the moving effect.

```css
.skeleton {
  border-radius: 4px;
  height: 1em;
  background: #e5e7eb;
}

@media (prefers-reduced-motion: no-preference) {
  .skeleton {
    background: linear-gradient(90deg, #e5e7eb 25%, #f3f4f6 50%, #e5e7eb 75%);
    background-size: 200% 100%;
    animation: shimmer 1.4s infinite;
  }
}

@keyframes shimmer {
  from {
    background-position: 200% 0;
  }
  to {
    background-position: -200% 0;
  }
}
```

## 77: How do you show upload progress?

The `fetch()` API does not expose upload progress events in browsers. Use `XMLHttpRequest` and listen to `xhr.upload.onprogress`. Check `lengthComputable` before you calculate a percentage, because some requests cannot report a total size.

```js
const xhr = new XMLHttpRequest();

xhr.upload.onprogress = (event) => {
  if (event.lengthComputable) {
    const percent = Math.round((event.loaded / event.total) * 100);
    progressBar.value = percent;
  }
};

xhr.open("POST", "/api/upload");
xhr.send(formData);
```

## 78: How do you measure Core Web Vitals in production?

Use the `web-vitals` package. It exports functions such as `onINP`, `onLCP` and `onCLS`, which call your handler with each metric value. Send the values to your analytics endpoint, and compare them by page and device class, since averages can hide slow cases.

```js
import { onCLS, onINP, onLCP } from "web-vitals";

function report(metric) {
  navigator.sendBeacon(
    "/analytics",
    JSON.stringify({
      name: metric.name,
      value: metric.value,
    }),
  );
}

onINP(report);
onLCP(report);
onCLS(report);
```

## 79: How do you show progress for a long server job?

Pick a push method when you can. Server-sent events or a WebSocket let the server send each step as it finishes. If you must poll, use an increasing delay between checks rather than a request every second. Show the current step and let the user leave the page, then show the result when they return.

## 80: How do you show stale data while it refreshes?

Keep the cached data on screen and show a small "Updating..." indicator near the heading, instead of replacing the content with a spinner. In TanStack Query, `isPending` is true only when there is no data yet, while `isFetching` is true whenever a request is running. Use `isFetching` for the small indicator.

```jsx
const { data, isPending, isFetching } = useQuery({
  queryKey: ["inbox"],
  queryFn: fetchInbox,
});

if (isPending) return <InboxSkeleton />;

return (
  <section>
    <h2>Inbox {isFetching && <small>Updating...</small>}</h2>
    <InboxList items={data} />
  </section>
);
```

## 81: How do you guard a button against double clicks?

Disable the button while the request runs, and also keep an in-flight flag in a ref. The disabled state can lag one render behind a fast double click, so the ref check stops the second call right away.

```jsx
const inFlight = useRef(false);

async function onSave() {
  if (inFlight.current) return;
  inFlight.current = true;
  try {
    await save();
  } finally {
    inFlight.current = false;
  }
}
```

## 82: What is the focus-within pseudo-class?

The `:focus-within` pseudo-class matches an element when it or any element inside it has focus. Use it to highlight a card or a field group when a child input is focused. It works well for composite controls where the focus ring is on the inner input but the outline should cover the whole group.

```css
.field:focus-within {
  border-color: #2563eb;
}
```

## 83: What is the has selector and how do you use it for feedback?

The `:has()` selector matches an element based on its descendants. For example, `form:has(:user-invalid)` matches a form that contains an invalid field the user has touched. Use it to show a summary message or change a heading without extra JavaScript. Browser support is now broad, but check it for the browsers you target.

```css
form:has(:user-invalid) .error-summary {
  display: block;
}

.error-summary {
  display: none;
}
```

## 84: How do you wait for a CSS transition to finish in JavaScript?

Listen to the `transitionend` event on the element. The event fires once for each property that transitions, so check `event.propertyName`. Listen to `transitioncancel` too, because a transition can stop early without firing `transitionend`. For a more direct approach, call `element.getAnimations()` and await the `finished` promise.

```js
el.addEventListener("transitionend", (event) => {
  if (event.propertyName === "opacity") {
    el.remove();
  }
});
```

## 85: How do you build a count-up number animation?

Use `requestAnimationFrame` and calculate the value from elapsed time, not from frame count. With reduced motion turned on, set the final value at once. This keeps the number accurate on fast and slow displays.

```js
function countUp(el, target, duration = 800) {
  if (matchMedia("(prefers-reduced-motion: reduce)").matches) {
    el.textContent = target;
    return;
  }

  const start = performance.now();

  function frame(now) {
    const t = Math.min((now - start) / duration, 1);
    el.textContent = Math.round(target * t);
    if (t < 1) requestAnimationFrame(frame);
  }

  requestAnimationFrame(frame);
}
```

## 86: How do you reveal elements on scroll with IntersectionObserver?

Observe each element and add a class when it enters the viewport. Unobserve it after the first reveal so the work stops. Only hide the content when JavaScript is running, by adding a class to the root element, so the page stays readable if the script fails.

```js
document.documentElement.classList.add("js");

const observer = new IntersectionObserver(
  (entries) => {
    for (const entry of entries) {
      if (entry.isIntersecting) {
        entry.target.classList.add("visible");
        observer.unobserve(entry.target);
      }
    }
  },
  { threshold: 0.2 },
);

document.querySelectorAll(".reveal").forEach((el) => observer.observe(el));
```

## 87: How do you keep a toast from causing layout shift?

Position the toast container with `position: fixed` so it sits on top of the page. Do not insert it into the normal document flow, because a toast that pushes content down causes layout shift and moves whatever the user was reading or clicking.

```css
.toast-region {
  position: fixed;
  inset-block-end: 16px;
  inset-inline-end: 16px;
  display: grid;
  gap: 8px;
  z-index: 1000;
}
```

## 88: How do you build an accessible toggle?

Use a real checkbox with `role="switch"` when you can. The native input keeps keyboard handling, the checked state and form submission. Style the visual track and thumb with CSS, and keep a visible label. Build a custom element with `role="switch"` and `aria-checked` only if a native input cannot do the job.

```html
<label class="switch">
  <input type="checkbox" role="switch" name="notifications" />
  Email notifications
</label>
```

## 89: How do you show server validation errors after submit?

Mark each invalid field with `aria-invalid="true"` and link its error message with `aria-describedby`. Move focus to the first invalid field, or to an error summary at the top of the form. Screen reader users then hear the problem and its location.

```jsx
<input
  id="email"
  aria-invalid={Boolean(errors.email)}
  aria-describedby={errors.email ? "email-error" : undefined}
/>;
{
  errors.email && <p id="email-error">{errors.email}</p>;
}
```

## 90: How do you use aria-describedby for hints and errors?

The `aria-describedby` attribute points to one or more element IDs whose text is read after the field's label. Use it for hint text such as "Use 8 or more characters" and for error text. List several IDs separated by spaces to join a hint and an error.

```html
<label for="password">Password</label>
<input
  id="password"
  type="password"
  aria-describedby="pw-hint pw-error"
  aria-invalid="true"
/>
<p id="pw-hint">Use 8 or more characters.</p>
<p id="pw-error">Password is too short.</p>
```

## 91: How do you announce dynamic messages in React?

The live region must exist in the DOM before the message changes, so render it on mount and update its text later. If the region appears together with the message, many screen readers skip the announcement. A visually hidden class keeps the region out of the layout.

```jsx
function Announcer({ message }) {
  return (
    <div role="status" aria-live="polite" className="sr-only">
      {message}
    </div>
  );
}
```

## 92: How do you show copy-to-clipboard feedback?

Call `navigator.clipboard.writeText()` inside a user action such as a click. Change the button label to "Copied" and set it back after a short time. Announce the result in a live region too, since a button label change alone may not be read out.

```js
async function copy(text, button, announcer) {
  try {
    await navigator.clipboard.writeText(text);
    button.textContent = "Copied";
    announcer.textContent = "Copied to clipboard";
  } catch {
    button.textContent = "Copy failed";
  }
  setTimeout(() => (button.textContent = "Copy"), 2000);
}
```

## 93: What does the inert attribute do?

The `inert` attribute makes an element and its descendants unavailable. They cannot receive focus or clicks, and assistive technology skips them. Set it on the page content behind an overlay that does not use a native dialog.

```js
document.querySelector("main").inert = true;
```

## 94: How do you animate list reordering in the motion library?

Add the `layout` prop to each item. The library measures the position of each element before and after the change, then animates the difference with transforms. Give every item a stable key, or the library cannot tell which element moved.

```jsx
import { motion } from "motion/react";

{
  items.map((item) => (
    <motion.li key={item.id} layout>
      {item.name}
    </motion.li>
  ));
}
```

## 95: How do you scroll to an element with reduced motion in mind?

Use `scrollIntoView()` with `behavior: 'smooth'` only when the user has not asked for reduced motion. The `block: 'nearest'` option avoids a big jump when the element is already close to the viewport.

```js
const reduce = matchMedia("(prefers-reduced-motion: reduce)").matches;
el.scrollIntoView({ behavior: reduce ? "auto" : "smooth", block: "nearest" });
```

## 96: How do you handle a slow request that may hang?

Show a "Still working..." message after a few seconds, then offer a retry after a longer wait. Keep the form values on screen so the user does not lose their input. Cancel the timers when the request ends, and use an AbortController with a timeout if the request itself must stop.

```js
const controller = new AbortController();
const timeout = setTimeout(() => controller.abort(), 20000);

try {
  await fetch("/api/submit", {
    method: "POST",
    body,
    signal: controller.signal,
  });
} finally {
  clearTimeout(timeout);
}
```

## 97: What does content-visibility auto do?

The `content-visibility: auto` value lets the browser skip rendering work for sections that are off screen. Set `contain-intrinsic-size` to a rough height so the scrollbar stays stable while those sections are skipped. It speeds up the first render of long pages.

```css
.section {
  content-visibility: auto;
  contain-intrinsic-size: auto 500px;
}
```

## 98: What is fetchpriority and how does it help?

The `fetchpriority` attribute tells the browser how important a resource is. Mark the main above-the-fold image as `high` so it loads before less important images. Do not add `loading="lazy"` to that image, since that delays it.

```html
<img
  src="/hero.jpg"
  alt="Product photo"
  width="1200"
  height="630"
  fetchpriority="high"
/>
```

## 99: How do you keep image placeholders from shifting the layout?

Use the `aspect-ratio` property on the image box, or set the width and height attributes on the image. The browser reserves the space before the image loads, so nothing below it jumps when the image appears.

```css
.thumb {
  width: 100%;
  aspect-ratio: 16 / 9;
  background: #e5e7eb;
  object-fit: cover;
}
```

## 100: How do you test reduced motion in Playwright?

Use `page.emulateMedia()` with `reducedMotion` set to `'reduce'` before you load the page. Then check that the element has no transition or that the final state appears without waiting for the animation.

```js
import { test, expect } from "@playwright/test";

test("menu opens without animation when reduced motion is on", async ({
  page,
}) => {
  await page.emulateMedia({ reducedMotion: "reduce" });
  await page.goto("/");
  await page.getByRole("button", { name: "Menu" }).click();
  await expect(page.getByRole("navigation")).toBeVisible();
});
```

# Advanced Questions (101-150)

## 101: How would you design feedback states for a multi-step checkout?

Define a state for each step: idle, validating, submitting, success and failed. Show feedback within about 100 ms of each action, such as a pending state on the button. When a step fails, keep the user's input and show the error next to the field that caused it. Disable the submit control after the first click and protect the payment call with an idempotency key, so a retry cannot charge the card twice.

## 102: What causes jank in long lists and how do you reduce it?

Jank usually comes from too much work per frame. Long lists can trigger layout for every visible row when one row changes size or when many rows animate at once. Reduce the rendered rows with virtualization, animate only the rows the user can see, limit staggered delays to a small number of items, and use `content-visibility` for sections that are off screen.

## 103: How do you find the cause of dropped frames?

Record a session in the Performance panel of Chrome DevTools and look for long tasks, which are blocks of JavaScript longer than 50 ms. Check the frame bars for long layout or paint steps. The Rendering panel can show paint flashing and layout shift regions. In production, the Long Animation Frames API reports frames that took more than 50 ms, along with the scripts involved.

## 104: How does the compositor thread help animations?

The browser splits work between the main thread, which runs JavaScript, style and layout, and the compositor thread, which moves layers that are already painted. Transform and opacity animations on their own layers can run on the compositor, so they keep moving even when JavaScript on the main thread is busy. Animations of paint-heavy properties, such as box-shadow, still run on the main thread.

## 105: What does will-change do and what are the risks?

The `will-change` property tells the browser that a property is about to change, so it can prepare a layer ahead of time. Overusing it costs memory, because every promoted layer takes space. Add it just before an animation starts, and remove it when the animation ends. Do not put it on many elements or in a stylesheet for every element.

```js
el.style.willChange = "transform";
el.addEventListener(
  "transitionend",
  () => {
    el.style.willChange = "auto";
  },
  { once: true },
);
```

## 106: Why do scroll listeners cause jank and how do you fix them?

A scroll listener runs many times per second. If it reads layout and then writes styles, it can force layout on every event. Use `requestAnimationFrame` to batch the work into one update per frame, and mark the listener passive so scrolling stays smooth. Where you can, move the effect to CSS scroll-driven animations, which run without JavaScript.

```js
let scheduled = false;

window.addEventListener(
  "scroll",
  () => {
    if (scheduled) return;
    scheduled = true;
    requestAnimationFrame(() => {
      header.classList.toggle("compact", window.scrollY > 80);
      scheduled = false;
    });
  },
  { passive: true },
);
```

## 107: How do you roll back optimistic updates when several requests are in flight?

Give each pending operation an ID and keep them in order for each record. When a response arrives, apply it only if it is newer than the version on screen, and drop stale responses. When one request fails, roll back only that change, then reapply the other pending changes on top of the server state. A single saved snapshot breaks when two edits overlap, because a rollback can erase a newer change.

## 108: Why do idempotency keys matter for retried optimistic actions?

A retry after a timeout can run the same action twice, so the server must recognize it. The client creates one key per user action with `crypto.randomUUID()`, then sends the same key on every retry. The server stores the result for that key and returns it instead of running the action again. This matters most for payments, orders and any action that creates a record.

```js
const key = crypto.randomUUID();

await fetch("/api/orders", {
  method: "POST",
  headers: { "Idempotency-Key": key, "Content-Type": "application/json" },
  body: JSON.stringify(order),
});
```

## 109: When should you keep the old UI instead of showing a spinner?

Keep the old UI when it is still accurate, such as the previous page of results while a filter loads. Show a spinner or skeleton when there is no valid content to keep, such as the first load of a detail page. The `startTransition` function helps with the first case in React, because it keeps the current UI visible while new content renders. Using a fallback where the old content would do makes the interface flash.

## 110: How does Interaction to Next Paint relate to feedback?

INP measures the time from a user input until the browser paints the next frame that shows the result. A button that changes its look in the next frame feels responsive even if the full work takes longer. A long synchronous handler delays that paint, so update the visual state first, then defer heavy work. The "good" INP threshold is 200 ms or less at the 75th percentile.

## 111: What response times should an interface aim for?

Common guidance comes from Jakob Nielsen's response time limits. A response within about 100 ms feels instant. Around 1 second keeps the user's train of thought, and beyond about 10 seconds people lose focus, so show a progress indicator. The RAIL model from Google uses similar targets and asks for each frame of an animation to finish within about 16 ms.

## 112: How do you measure the delay between an input and its visual feedback?

Use the Event Timing API. A `PerformanceObserver` with `type: 'event'` reports the start time, the processing start time and the duration of each input event. The gap between `startTime` and `processingStart` shows input delay, and the gap to the end of the event shows how long the handler and rendering took.

```js
const observer = new PerformanceObserver((list) => {
  for (const entry of list.getEntries()) {
    const inputDelay = entry.processingStart - entry.startTime;
    console.log(entry.name, { inputDelay, duration: entry.duration });
  }
});

observer.observe({ type: "event", buffered: true, durationThreshold: 16 });
```

## 113: Why should a requestAnimationFrame loop use time instead of frame counts?

Frame rates vary. A 120 Hz display runs twice as many frames per second as a 60 Hz display, so an animation that moves 2 pixels per frame finishes twice as fast on the faster screen. Calculate progress from the elapsed time in the timestamp argument. Cancel the loop with `cancelAnimationFrame()` when the component unmounts.

```js
let frameId;
const start = performance.now();

function tick(now) {
  const progress = Math.min((now - start) / 500, 1);
  el.style.transform = `translateX(${progress * 200}px)`;
  if (progress < 1) frameId = requestAnimationFrame(tick);
}

frameId = requestAnimationFrame(tick);

// On unmount:
cancelAnimationFrame(frameId);
```

## 114: How do you handle large time steps in a physics or easing loop?

When a tab was hidden or the main thread was blocked, the next frame can arrive long after the last one. A large time step can make values jump or explode in a spring simulation. Clamp the delta time to a sensible maximum, such as 50 ms, and split long steps into smaller fixed steps when the physics needs stable results.

```js
let last = performance.now();

function step(now) {
  const dt = Math.min(now - last, 50) / 1000;
  last = now;
  position += velocity * dt;
  requestAnimationFrame(step);
}

requestAnimationFrame(step);
```

## 115: How do you design a toast queue with priorities?

Store each message with a priority, a key and an expiry time. Show high-priority messages first and let them interrupt lower ones. Merge duplicates by key, so the same error does not appear five times. Pause the timers when the tab is hidden, and keep errors that need action on screen until the user dismisses them.

## 116: How do you make animations interruptible?

If a user changes direction while an animation runs, start the new animation from the current value and velocity, not from the start or end of the old one. With the Web Animations API, reading the computed style gives you the current value. Spring animations handle this well because they keep velocity. Easing curves usually cause a visible jump unless you retarget them.

## 117: When are spring animations better than easing curves?

A spring is a physics model with stiffness and damping. It keeps its velocity when the target changes, so the motion looks natural when the user interrupts it, such as dragging a drawer. An easing curve has a fixed duration and shape. Springs suit gestures and direct manipulation, while easing curves suit simple fades and fixed transitions.

```jsx
import { motion } from "motion/react";

<motion.div
  animate={{ x: open ? 0 : -240 }}
  transition={{ type: "spring", stiffness: 300, damping: 30 }}
/>;
```

## 118: How do you build reduced motion into a design token system?

Define duration and distance tokens at the root, then reduce the movement tokens inside the reduced-motion query. Keep opacity fades at a short duration, because they help users track changes without moving the layout. Set the movement tokens to a small value rather than zero, since some code listens for `transitionend` and a zero-length transition may not fire it.

```css
:root {
  --motion-duration: 200ms;
  --motion-distance: 12px;
}

@media (prefers-reduced-motion: reduce) {
  :root {
    --motion-duration: 100ms;
    --motion-distance: 0px;
  }
}
```

## 119: Does reduced motion mean removing all feedback?

No. Reduced motion removes movement such as slides, zooms and parallax. A color change, a text message, a fade or an icon swap still gives feedback without motion. A button that does nothing visible when pressed fails users with or without reduced motion turned on.

## 120: How do you keep focus correct when an animated item is deleted?

Move focus before the element is removed, to the next item, the previous item or the list container with `tabindex="-1"`. If focus stays on the removed node, it falls back to the body and the user loses their place. Announce the deletion in a live region so screen reader users hear the result.

```js
function deleteItem(item) {
  const next = item.nextElementSibling ?? item.previousElementSibling ?? list;
  next.focus?.();
  animateOut(item).then(() => item.remove());
}
```

## 121: How do View Transitions interact with focus and assistive technology?

The view transition pseudo-elements are visual only, so screen readers still read the real DOM. The update callback changes the DOM, which can move or remove the focused element. Make sure focus lands on a valid element after the update, and keep focus and labels stable during the animation. Give important elements unique `view-transition-name` values so the browser matches them correctly.

## 122: How do you avoid transitions running on page load?

Transitions run when a style changes after the element has a computed style. On first render, a class that changes a value can animate from the default state, which looks like a flash. Add a class such as `ready` after two animation frames, and scope the transitions to that class. This is a common pattern for menus and theme switches.

```js
requestAnimationFrame(() => {
  requestAnimationFrame(() => {
    document.documentElement.classList.add("ready");
  });
});
```

```css
.menu {
  transform: translateX(-100%);
}

.ready .menu {
  transition: transform 250ms ease-out;
}
```

## 123: How do you animate height from zero to auto?

Animating `height` to `auto` does not work in older browsers. A common CSS approach animates `grid-template-rows` between `0fr` and `1fr`. The inner element needs `overflow: hidden` and a minimum height of zero. Newer browsers also support `interpolate-size: allow-keywords` on the root, which lets `height` animate to `auto` directly.

```css
.collapse {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 300ms ease-out;
}

.collapse.open {
  grid-template-rows: 1fr;
}

.collapse > div {
  overflow: hidden;
  min-height: 0;
}
```

## 124: How do you show offline feedback?

The `navigator.onLine` value can say true when the device is connected to a network with no internet access, so it is only a hint. Listen to the `online` and `offline` events to update the UI, and treat a failed request as the real signal. Show a clear banner or status for offline, and disable actions that need the server, with a reason next to each one.

## 125: How do you handle writes made while offline?

Store each pending write in IndexedDB with a status such as pending, syncing, synced or failed. Show that status on the item so the user knows the change is saved on the device. Replay the queue when the connection returns, and handle conflicts when the server data changed in the meantime. The Background Sync API can trigger a retry, but it is only available in Chromium-based browsers, so do not depend on it alone.

## 126: How do you measure whether micro-interactions help?

Pick metrics tied to user goals. Track the time to first visible feedback, the rate of repeated clicks on the same control, the error and retry rate, and the completion rate for the task. Run A/B tests with a feature flag so you can compare the old and new behavior on the same traffic. Read performance data by device class, because a change that helps a fast laptop can hurt a low-end phone.

## 127: How do you detect rage clicks?

A rage click is several clicks on the same element in a short time, which usually means the user expects a response that never came. Track clicks by target element, and count repeated clicks within a short window such as 1 second. Send the event to analytics with the element name and the page, then fix the cause, since rage clicks often point to a slow or broken control.

## 128: How do loading states work with server rendering and streaming?

With streaming, the server sends the page shell first, then sends each Suspense boundary's content as it becomes ready. The fallback in the HTML shows until its content arrives. Make the fallback match the final layout so the page does not jump. Put the boundaries around independent regions, so one slow query does not block the whole page.

## 129: How do you avoid hydration mismatches in animated components?

Hydration fails when the server HTML differs from the first client render. A component that reads `window.matchMedia` during render can produce different markup on the server and the client. Prefer CSS media queries, which the server does not need to evaluate. If you must read the setting in JavaScript, read it after mount in an effect, or use `useSyncExternalStore` with a server snapshot.

## 130: How does the placement of Suspense boundaries affect perceived performance?

Small boundaries let each part of the page appear as soon as its data is ready, which feels faster. Large boundaries show one fallback until everything is ready. Nested boundaries can cause a cascade of fallbacks that appear one after another, so keep the number of levels low. Avoid waterfalls by starting requests early, so each boundary does not wait for the one above it.

## 131: How does loading.js work in the Next.js App Router?

A `loading.js` file inside a route segment acts as the Suspense fallback for that segment. While the page's data loads, Next.js shows the file's UI. Build it as a skeleton that matches the page layout. It is useful for navigations between routes, where the old page would otherwise stay on screen with no sign of progress.

## 132: How do prefers-contrast and forced-colors affect focus styles?

The `prefers-contrast: more` query lets you increase borders and text contrast for users who ask for it. The `forced-colors: active` query matches Windows High Contrast mode, where the browser replaces most colors and removes many box shadows and background images. Use `outline` for focus rings, because it stays visible in forced-colors mode, and test the page with that mode turned on.

## 133: Why should errors not depend on color alone?

WCAG 1.4.1 (Use of Color) says that color cannot be the only way to show information. Users with color blindness may not see a red border as an error. Pair the color with an icon, a text message and an `aria-invalid` attribute, so the error is clear in any display mode.

## 134: How do you keep micro-interactions working in progressive enhancement?

A form should submit with a normal POST request when JavaScript is not available. Add JavaScript on top: intercept the submit, show a pending state, and send the request with `fetch`. Keep the fallback working, and do not hide the submit button until the script is ready. The page then works for every user, and the enhanced version adds feedback for those with JavaScript.

## 135: How do you give keyboard users an alternative to drag and drop?

Drag and drop depends on a pointer, so it fails for keyboard and switch users. Provide move up and move down buttons for each item, and make them reachable with the keyboard. After each move, update a live region with the new position, such as "Item 3 of 5". Do not rely on the old `aria-grabbed` and `aria-dropeffect` attributes, since they were removed from the ARIA specification.

## 136: Where should focus go after a single-page app route change?

After a route change, focus does not move on its own, so keyboard users stay where they were, often on a link that no longer exists. Move focus to the main heading of the new page, or to the `main` element with `tabindex="-1"`. Also update the document title so screen readers announce the new page.

```js
router.afterEach(() => {
  const heading = document.querySelector("main h1");
  heading?.setAttribute("tabindex", "-1");
  heading?.focus();
});
```

## 137: What should you do when async content replaces the focused element?

If the focused element is removed, focus returns to the body. Keep a reference to the container or a stable element, and focus the replacement after it renders. In React, focus the new element in an effect that runs after the update.

## 138: Can you use network hints to reduce motion or heavy effects?

The `navigator.connection.saveData` property tells you whether the user asked to save data. The Network Information API is only available in Chromium-based browsers, so use it as an optional hint. Skip heavy effects such as video backgrounds or large animations when it is true, and keep the core feedback working for everyone.

```js
const saveData = navigator.connection?.saveData === true;
if (saveData) {
  disableHeroVideo();
}
```

## 139: What are the trade-offs of Lottie animations?

Lottie plays animations exported from After Effects as JSON or dotLottie files. It makes complex motion easy for designers to hand over, but the files can be large, and the runtime adds JavaScript work on the main thread. Use it for rich, one-off animations such as onboarding. For simple state changes, CSS is cheaper. Pause the animation or show the final frame when reduced motion is on.

## 140: How do you keep micro-interactions consistent across a large team?

Put durations, easing curves, colors and focus styles into shared design tokens. Build the common patterns, such as buttons, toasts and skeletons, as shared components with tested states. Document when to use each motion pattern and the reduced-motion rule. Review the components in a visual test tool, so a change in one place does not break another.

## 141: How do you test timing-sensitive feedback?

Use web-first assertions with a timeout, such as `expect(locator).toBeVisible()`, instead of fixed sleeps. To check slow devices, slow down the CPU in Chrome with the Chrome DevTools Protocol method `Emulation.setCPUThrottlingRate`. Measure the time to feedback with `performance.now()` in the test, but set generous limits, since test machines vary.

## 142: When should progress come from the server, and when from the client?

The server is the source of truth for long jobs, such as a report or a file conversion, so it should report each step. The client can show optimistic progress for quick actions, such as toggling a setting, and correct it if the server disagrees. Make it clear to the user which values are final and which are estimates.

## 143: How do you show partial failures in a batch action?

Track each item separately with a status such as pending, done or failed. Show the state of each row, and let the user retry only the failed items. A single summary toast, such as "18 of 20 saved", tells the user the overall result, but the list should show which items need attention.

## 144: What does the motion layout animation cost?

The `layout` prop measures elements before and after a change, then animates the difference with transforms, which is similar to FLIP. Each measurement reads layout, so the cost grows with the number of animated elements. Limit layout animations to lists of modest size, turn them off for reduced motion and profile the page after you add them.

## 145: How do you choose between CSS, the Web Animations API and an animation library?

Use CSS transitions for simple state changes, such as hover and focus, because they need no JavaScript. Use the Web Animations API when JavaScript needs to control timing, such as exit animations or sequences that wait for each other. Use a library when you need gestures, springs, shared layout animations or a consistent API across a team. Mixing them is fine, as long as each animation has one owner.

## 146: A dashboard feels slow even though the API is fast. How do you investigate?

Start with a profile. Use the React Profiler to find components that re-render on every change, and the Performance panel to find long tasks. Check for layout reads and writes in loops, which force layout many times. Move the state closer to the components that use it, memoize expensive children and mark non-urgent updates with `startTransition` or `useDeferredValue`. Then confirm the fix with the same profile.

## 147: Users on low-end Android report stutter when scrolling a page with a blurred sticky header. What do you do?

The `backdrop-filter` blur is expensive, because the browser must blur everything behind the header on every frame. Replace it with a solid or slightly transparent background, or reduce the blur radius. You can also disable the blur for devices with less memory using a media query or a check on `navigator.deviceMemory`, which is only available in Chromium-based browsers.

## 148: A form submit takes three seconds on a poor network. How do you design the feedback?

Show the pending state at once, such as a disabled button with "Saving..." text. After a few seconds, add a note that the request is still working. Set a timeout around 15 seconds, then offer a retry while keeping the form values. Send an idempotency key with each attempt, so a retry cannot create a second record.

## 149: Legal says loading indicators must not hide content from screen reader users. How do you structure them?

Keep the real content in the DOM while it loads, and do not remove it to show a spinner. Mark the region that is updating with `aria-busy="true"` and set it back to false when the update ends. Give the spinner an `aria-hidden="true"` attribute and put a visually hidden text such as "Loading orders" in a live region. Screen reader users then hear that loading has started and finished.

## 150: What should you check when reviewing micro-interactions in a pull request?

Check that each interactive element has default, hover, focus-visible, active, disabled and loading states where they apply. Confirm that motion respects reduced motion, that focus is kept or moved on purpose, and that color is not the only signal. Check the timing: feedback should appear quickly, toasts should pause and dismiss at sensible times, and skeletons should match the final layout. Look at touch target sizes, live regions and any new animation's cost in the performance panel.
