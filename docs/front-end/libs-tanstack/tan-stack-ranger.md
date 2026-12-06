# TanStack Ranger Interview Questions and Answers

_Last updated: December 6, 2026_

TanStack Ranger is a headless library for range and multi-range sliders. This file has 120 questions: 40 easy, 40 moderate and 40 advanced. The answers target `@tanstack/react-ranger` 0.0.5 and `@tanstack/ranger` 0.0.4 as published on npm, and the `main` branch of the TanStack/ranger repository. The library is young, so check the official docs at tanstack.com/ranger before you rely on an API in a new release.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Ranger?](#1-what-is-tanstack-ranger)
- [2: Which packages does the TanStack Ranger repository contain?](#2-which-packages-does-the-tanstack-ranger-repository-contain)
- [3: How do you install the React adapter?](#3-how-do-you-install-the-react-adapter)
- [4: What does "headless" mean for Ranger?](#4-what-does-headless-mean-for-ranger)
- [5: What does the useRanger hook return?](#5-what-does-the-useranger-hook-return)
- [6: Which options does useRanger need?](#6-which-options-does-useranger-need)
- [7: What is the difference between stepSize and steps?](#7-what-is-the-difference-between-stepsize-and-steps)
- [8: What does getRangerElement do?](#8-what-does-getrangerelement-do)
- [9: How do you represent a single-handle slider and a multi-handle slider?](#9-how-do-you-represent-a-single-handle-slider-and-a-multi-handle-slider)
- [10: How do you render the handles?](#10-how-do-you-render-the-handles)
- [11: What does the isActive flag mean?](#11-what-does-the-isactive-flag-mean)
- [12: What is activeHandleIndex?](#12-what-is-activehandleindex)
- [13: What does getPercentageForValue do?](#13-what-does-getpercentageforvalue-do)
- [14: What does getSteps return?](#14-what-does-getsteps-return)
- [15: What does getTicks return?](#15-what-does-getticks-return)
- [16: What is the tickSize option?](#16-what-is-the-ticksize-option)
- [17: What is the difference between ticks and tickSize?](#17-what-is-the-difference-between-ticks-and-ticksize)
- [18: How does a handle respond to the keyboard?](#18-how-does-a-handle-respond-to-the-keyboard)
- [19: What is the difference between onChange and onDrag?](#19-what-is-the-difference-between-onchange-and-ondrag)
- [20: Why do many examples read sortedValues in onChange?](#20-why-do-many-examples-read-sortedvalues-in-onchange)
- [21: What do min and max mean?](#21-what-do-min-and-max-mean)
- [22: How do you make a Ranger slider accessible?](#22-how-do-you-make-a-ranger-slider-accessible)
- [23: What is the default interpolator?](#23-what-is-the-default-interpolator)
- [24: What does the generic type parameter in useRanger<HTMLDivElement> do?](#24-what-does-the-generic-type-parameter-in-userangerhtmldivelement-do)
- [25: Does Ranger style the slider for you?](#25-does-ranger-style-the-slider-for-you)
- [26: What license does TanStack Ranger use?](#26-what-license-does-tanstack-ranger-use)
- [27: Can you use TanStack Ranger without React?](#27-can-you-use-tanstack-ranger-without-react)
- [28: What is the Ranger class?](#28-what-is-the-ranger-class)
- [29: What does a basic single-handle slider need?](#29-what-does-a-basic-single-handle-slider-need)
- [30: What does the core constructor require that the React hook does not?](#30-what-does-the-core-constructor-require-that-the-react-hook-does-not)
- [31: What does values contain after a user drags a handle?](#31-what-does-values-contain-after-a-user-drags-a-handle)
- [32: How do you read the value of one handle?](#32-how-do-you-read-the-value-of-one-handle)
- [33: What is a segment in Ranger?](#33-what-is-a-segment-in-ranger)
- [34: Which element should hold the getRangerElement ref?](#34-which-element-should-hold-the-getrangerelement-ref)
- [35: What is a multi-range slider?](#35-what-is-a-multi-range-slider)
- [36: What happens if getRangerElement returns null?](#36-what-happens-if-getrangerelement-returns-null)
- [37: How do you change the slider's min or max at runtime?](#37-how-do-you-change-the-sliders-min-or-max-at-runtime)
- [38: What does sortedValues contain before any interaction?](#38-what-does-sortedvalues-contain-before-any-interaction)
- [39: How do you get a value from a pointer position?](#39-how-do-you-get-a-value-from-a-pointer-position)
- [40: What is the React peer dependency range?](#40-what-is-the-react-peer-dependency-range)

### Moderate Questions (41-80)

- [41: How do you build a two-handle price range filter?](#41-how-do-you-build-a-two-handle-price-range-filter)
- [42: How do you color the part between two handles?](#42-how-do-you-color-the-part-between-two-handles)
- [43: How do you build a three-handle slider?](#43-how-do-you-build-a-three-handle-slider)
- [44: How do you use custom steps instead of a fixed step size?](#44-how-do-you-use-custom-steps-instead-of-a-fixed-step-size)
- [45: How do you show tick labels for custom steps?](#45-how-do-you-show-tick-labels-for-custom-steps)
- [46: How do you use a logarithmic scale?](#46-how-do-you-use-a-logarithmic-scale)
- [47: What must you keep in mind with a logarithmic interpolator?](#47-what-must-you-keep-in-mind-with-a-logarithmic-interpolator)
- [48: How do you update the slider from a parent component's state?](#48-how-do-you-update-the-slider-from-a-parent-components-state)
- [49: When should you use onDrag instead of onChange?](#49-when-should-you-use-ondrag-instead-of-onchange)
- [50: What is a good way to handle expensive work on slider changes?](#50-what-is-a-good-way-to-handle-expensive-work-on-slider-changes)
- [51: How do touch devices work with Ranger?](#51-how-do-touch-devices-work-with-ranger)
- [52: How does the keyboard work with multiple handles?](#52-how-does-the-keyboard-work-with-multiple-handles)
- [53: How do you add Home, End, or Page keys?](#53-how-do-you-add-home-end-or-page-keys)
- [54: What happens when a user drags one handle past another?](#54-what-happens-when-a-user-drags-one-handle-past-another)
- [55: How do you keep handles inside a set range?](#55-how-do-you-keep-handles-inside-a-set-range)
- [56: How do you show the current value above a handle?](#56-how-do-you-show-the-current-value-above-a-handle)
- [57: How do you raise the active handle above the others?](#57-how-do-you-raise-the-active-handle-above-the-others)
- [58: What do the ARIA attributes on a handle do?](#58-what-do-the-aria-attributes-on-a-handle-do)
- [59: How do you read min and max inside your render code?](#59-how-do-you-read-min-and-max-inside-your-render-code)
- [60: How does a change to min or max take effect?](#60-how-does-a-change-to-min-or-max-take-effect)
- [61: What does useRanger do on each render?](#61-what-does-useranger-do-on-each-render)
- [62: Why does the first render's options matter?](#62-why-does-the-first-renders-options-matter)
- [63: How do you use the core package directly in plain JavaScript?](#63-how-do-you-use-the-core-package-directly-in-plain-javascript)
- [64: What does rerender do in the core package?](#64-what-does-rerender-do-in-the-core-package)
- [65: How do you test keyboard support in a unit test?](#65-how-do-you-test-keyboard-support-in-a-unit-test)
- [66: How do you test the handle values without a browser?](#66-how-do-you-test-the-handle-values-without-a-browser)
- [67: How do you use Ranger with a form?](#67-how-do-you-use-ranger-with-a-form)
- [68: Can you use Ranger for dates?](#68-can-you-use-ranger-for-dates)
- [69: How do you choose stepSize?](#69-how-do-you-choose-stepsize)
- [70: How do step values and ticks relate?](#70-how-do-step-values-and-ticks-relate)
- [71: What happens if your values are not on a step?](#71-what-happens-if-your-values-are-not-on-a-step)
- [72: How do you use Ranger with server-side rendering?](#72-how-do-you-use-ranger-with-server-side-rendering)
- [73: How do you avoid a common bug where the slider snaps back?](#73-how-do-you-avoid-a-common-bug-where-the-slider-snaps-back)
- [74: What is a common mistake with getRangerElement?](#74-what-is-a-common-mistake-with-getrangerelement)
- [75: How do you handle a track with margins or padding?](#75-how-do-you-handle-a-track-with-margins-or-padding)
- [76: When would you pick Ranger over a native input type range?](#76-when-would-you-pick-ranger-over-a-native-input-type-range)
- [77: How do you style the active handle differently?](#77-how-do-you-style-the-active-handle-differently)
- [78: How do you mark the segment that is selected?](#78-how-do-you-mark-the-segment-that-is-selected)
- [79: How do you show a readable value for screen readers?](#79-how-do-you-show-a-readable-value-for-screen-readers)
- [80: What should you check when a Ranger slider does not respond?](#80-what-should-you-check-when-a-ranger-slider-does-not-respond)

### Advanced Questions (81-120)

- [81: How does useRanger keep one instance across renders?](#81-how-does-useranger-keep-one-instance-across-renders)
- [82: Why does the hook run an effect after every render?](#82-why-does-the-hook-run-an-effect-after-every-render)
- [83: How does useRanger trigger a re-render when the slider state changes?](#83-how-does-useranger-trigger-a-re-render-when-the-slider-state-changes)
- [84: Why does the hook wrap onChange?](#84-why-does-the-hook-wrap-onchange)
- [85: How does Ranger turn a pointer position into a value?](#85-how-does-ranger-turn-a-pointer-position-into-a-value)
- [86: What does a custom interpolator need to provide?](#86-what-does-a-custom-interpolator-need-to-provide)
- [87: How does a logarithmic interpolator compute a position?](#87-how-does-a-logarithmic-interpolator-compute-a-position)
- [88: How does handleDrag build the new values?](#88-how-does-handledrag-build-the-new-values)
- [89: What is tempValues for?](#89-what-is-tempvalues-for)
- [90: What is the trade-off between onDrag and onChange?](#90-what-is-the-trade-off-between-ondrag-and-onchange)
- [91: Why does handlePress add document-level listeners?](#91-why-does-handlepress-add-document-level-listeners)
- [92: What happens in handleRelease?](#92-what-happens-in-handlerelease)
- [93: What affects the cost of a render with many ticks?](#93-what-affects-the-cost-of-a-render-with-many-ticks)
- [94: How do you make sure the state stays in sync with the instance?](#94-how-do-you-make-sure-the-state-stays-in-sync-with-the-instance)
- [95: How does the library handle undefined options?](#95-how-does-the-library-handle-undefined-options)
- [96: Why do the onChange and onDrag callbacks not go stale?](#96-why-do-the-onchange-and-ondrag-callbacks-not-go-stale)
- [97: What accessibility gaps does Ranger leave for you?](#97-what-accessibility-gaps-does-ranger-leave-for-you)
- [98: How should you handle right-to-left layouts?](#98-how-should-you-handle-right-to-left-layouts)
- [99: How do you design a price filter with a budget scale?](#99-how-do-you-design-a-price-filter-with-a-budget-scale)
- [100: How do you build a date range slider with Ranger?](#100-how-do-you-build-a-date-range-slider-with-ranger)
- [101: How would you port Ranger to another framework such as Vue?](#101-how-would-you-port-ranger-to-another-framework-such-as-vue)
- [102: Is it safe to pin a version of Ranger in production?](#102-is-it-safe-to-pin-a-version-of-ranger-in-production)
- [103: How does Ranger compare with libraries that ship their own components?](#103-how-does-ranger-compare-with-libraries-that-ship-their-own-components)
- [104: How do you test a Ranger slider well?](#104-how-do-you-test-a-ranger-slider-well)
- [105: How do you debug an unexpected handle position?](#105-how-do-you-debug-an-unexpected-handle-position)
- [106: How do you keep tick labels from overlapping the handles?](#106-how-do-you-keep-tick-labels-from-overlapping-the-handles)
- [107: What is controlled use in Ranger, and why do the examples use it?](#107-what-is-controlled-use-in-ranger-and-why-do-the-examples-use-it)
- [108: Why do the examples keep handles and ticks in the same element?](#108-why-do-the-examples-keep-handles-and-ticks-in-the-same-element)
- [109: How do the handle positions get calculated for a percentage-based layout?](#109-how-do-the-handle-positions-get-calculated-for-a-percentage-based-layout)
- [110: What should you do when the track width changes at runtime?](#110-what-should-you-do-when-the-track-width-changes-at-runtime)
- [111: Why must the library use getBoundingClientRect rather than a fixed width?](#111-why-must-the-library-use-getboundingclientrect-rather-than-a-fixed-width)
- [112: How do you prevent text selection while dragging?](#112-how-do-you-prevent-text-selection-while-dragging)
- [113: What trade-off comes with a small stepSize on a large range?](#113-what-trade-off-comes-with-a-small-stepsize-on-a-large-range)
- [114: How do you support both mouse and touch on one handle?](#114-how-do-you-support-both-mouse-and-touch-on-one-handle)
- [115: How do you build a slider where some values cannot be chosen?](#115-how-do-you-build-a-slider-where-some-values-cannot-be-chosen)
- [116: What should you check before you use min equal to max?](#116-what-should-you-check-before-you-use-min-equal-to-max)
- [117: How is the TanStack Ranger repository organized?](#117-how-is-the-tanstack-ranger-repository-organized)
- [118: Why does the React package depend on the core package?](#118-why-does-the-react-package-depend-on-the-core-package)
- [119: How does the React hook connect React state to the core class?](#119-how-does-the-react-hook-connect-react-state-to-the-core-class)
- [120: Does TanStack Ranger support other frameworks yet?](#120-does-tanstack-ranger-support-other-frameworks-yet)

---

# Easy Questions (1-40)

## 1: What is TanStack Ranger?

TanStack Ranger is a headless utility for building range sliders and multi-range sliders. It handles the math for handles, steps, ticks, segments, dragging and keyboard input. It does not render any UI, so you write the markup and styles yourself.

## 2: Which packages does the TanStack Ranger repository contain?

The repository has two packages. `@tanstack/ranger` is the framework-free core, with the `Ranger` class and its types. `@tanstack/react-ranger` is the React adapter, which exports the `useRanger` hook and re-exports everything from the core package.

## 3: How do you install the React adapter?

Run `npm install @tanstack/react-ranger`. The core package comes in as a dependency, so you normally do not install `@tanstack/ranger` yourself. The npm metadata lists React 16.8 to 18 as the peer dependency range, so check the current docs if you use a newer React version.

## 4: What does "headless" mean for Ranger?

Headless means the library gives you logic and data but no visual elements. You get handle positions, segment positions, tick positions and event handlers. You decide which HTML elements to use, how they look, and how they are labeled for screen readers.

## 5: What does the useRanger hook return?

`useRanger` returns a `Ranger` instance. The instance is the same object across renders. You call its methods, such as `handles()` and `getTicks()`, during render, and you read properties such as `sortedValues` and `activeHandleIndex` from it.

```tsx
import { useRanger, Ranger } from "@tanstack/react-ranger";

const instance = useRanger<HTMLDivElement>({
  getRangerElement: () => trackRef.current,
  values: [20],
  min: 0,
  max: 100,
  stepSize: 1,
});
```

## 6: Which options does useRanger need?

Four options are always required in the React hook: `getRangerElement`, `values`, `min` and `max`. You also pass exactly one of `stepSize` or `steps`. The `getRangerElement` option returns the track element, and `values` is an array of numbers, one per handle.

## 7: What is the difference between stepSize and steps?

`stepSize` is a number that sets the distance between selectable values, such as `5` for 0, 5, 10, and so on. `steps` is an array of exact values you allow, such as `[0, 20000, 100000]`. You pass one or the other, not both, because the option type is a union.

## 8: What does getRangerElement do?

It returns the track element, the element that the handles sit on. Ranger reads its size and position with `getBoundingClientRect` when a user drags a handle, so it can turn a pointer position into a value. You usually pass a ref, like `getRangerElement: () => rangerRef.current`.

## 9: How do you represent a single-handle slider and a multi-handle slider?

Both use the `values` array. A single-handle slider has one number, such as `[30]`. A two-handle range has two numbers, such as `[10, 80]`. Each number becomes one handle, and the gaps between handles become segments.

## 10: How do you render the handles?

Call `instance.handles()` and map over the result. Each item has a `value`, an `isActive` flag, and three handlers: `onKeyDownHandler`, `onMouseDownHandler` and `onTouchStart`. You attach those handlers to the element you render for each handle.

```tsx
{
  rangerInstance
    .handles()
    .map(
      (
        { value, isActive, onKeyDownHandler, onMouseDownHandler, onTouchStart },
        i,
      ) => (
        <button
          key={i}
          role="slider"
          onKeyDown={onKeyDownHandler}
          onMouseDown={onMouseDownHandler}
          onTouchStart={onTouchStart}
          aria-valuenow={value}
          style={{ zIndex: isActive ? 1 : 0 }}
        />
      ),
    );
}
```

## 11: What does the isActive flag mean?

`isActive` is `true` for the handle the user is pressing, dragging, or has just moved. You can use it to raise that handle above the others with `zIndex`, as the examples do. Only one handle is active at a time.

## 12: What is activeHandleIndex?

`activeHandleIndex` is a property on the instance. It holds the zero-based index of the handle being dragged. The React docs type it as `null | number`, and the core class declares `number | undefined`. Use it for display, such as showing which handle is active.

## 13: What does getPercentageForValue do?

It takes a value and returns how far along the track that value sits, as a percentage from 0 to 100. You use it to position a handle with CSS. Put the result in a `left` style with a percent sign after it, as the examples do. The calculation uses the current interpolator.

## 14: What does getSteps return?

`getSteps()` returns the segments between handles. Each segment is an object with a `left` percentage and a `width` percentage. You use it to draw the colored part of the track between two handles.

## 15: What does getTicks return?

`getTicks()` returns an array of tick marks. Each tick has a `value`, a `key` for React lists, and a `percentage` for its position on the track. You render the ticks with your own markup, as the custom-steps example does.

## 16: What is the tickSize option?

`tickSize` sets the spacing between generated ticks. Its default is `10`. The ticks start at `min` and go up to `max` in steps of `tickSize`, unless you pass your own `ticks` array.

## 17: What is the difference between ticks and tickSize?

`tickSize` is a number that makes Ranger generate evenly spaced ticks. `ticks` is an array of values you choose, such as `[0, 100000, 250000, 500000]`. If you pass `ticks`, Ranger uses it and ignores `tickSize` for the tick list.

## 18: How does a handle respond to the keyboard?

Each handle's `onKeyDownHandler` reads the Left Arrow and Right Arrow keys. Pressing one moves the handle by one step through the internal `getNextStep` logic, then fires `onChange`. Other keys are ignored, so you add Home, End or Page keys yourself if you need them.

## 19: What is the difference between onChange and onDrag?

`onChange` runs once when a change is finished, such as after a keyboard step or when a drag is released. `onDrag` runs during a drag, on each pointer move. Both receive the `Ranger` instance as their argument.

## 20: Why do many examples read sortedValues in onChange?

The values in your array are not always in order, for example after a handle is dragged past its neighbor. `sortedValues` is the same list sorted from low to high. Saving `instance.sortedValues` into state keeps your data in order.

## 21: What do min and max mean?

`min` and `max` are the lowest and highest numbers on the slider. Every value in `values` lives between them, and the track maps this range to 0 to 100 percent. Both are required numbers.

## 22: How do you make a Ranger slider accessible?

The library does not add ARIA roles for you. In the examples, each handle element gets `role="slider"`, `aria-valuemin` from `rangerInstance.options.min`, `aria-valuemax` from `rangerInstance.options.max`, and `aria-valuenow` from the handle value. Keyboard support comes from the handler, so you must attach `onKeyDownHandler`.

## 23: What is the default interpolator?

The default is a linear interpolator. It maps values to track positions in a straight line, so equal distances in value look equal on screen. You only change it when you want a different scale, such as a logarithmic one.

## 24: What does the generic type parameter in useRanger<HTMLDivElement> do?

It tells TypeScript which element type the track is. The `getRangerElement` option must return that type, and the `Ranger` instance uses the same type. For a div track, write `useRanger<HTMLDivElement>`.

## 25: Does Ranger style the slider for you?

No. Ranger is headless, so the examples use inline styles for the track and handles. You can use CSS classes, CSS modules or any styling library, as long as the track is positioned so that its size can be measured.

## 26: What license does TanStack Ranger use?

TanStack Ranger uses the MIT license. The license applies to both the core package and the React adapter.

## 27: Can you use TanStack Ranger without React?

Yes. The core package `@tanstack/ranger` has no React code. You create a `Ranger` instance with `new Ranger(options)` and supply your own `rerender` function that redraws your UI.

## 28: What is the Ranger class?

`Ranger` is the main class in the core package. Its constructor takes a `RangerConfig` object. It owns the state of the slider and exposes methods such as `handles()`, `getSteps()`, `getTicks()` and `getPercentageForValue()`.

## 29: What does a basic single-handle slider need?

It needs a track element, a `values` array with one number, `min`, `max`, and a `stepSize`. You then render handles from `handles()` and handle `onChange` to save the new value. The React basic example uses three handles, with `values` set to `[10, 15, 50]`.

## 30: What does the core constructor require that the React hook does not?

The core `RangerConfig` requires a `rerender` function. The core class calls it whenever the state changes, so your code can redraw. The React hook supplies `rerender` for you, so you do not pass it to `useRanger`.

## 31: What does values contain after a user drags a handle?

It is the array you passed in, updated only when you update your own state. Ranger does not keep your React state for you. The usual pattern is to copy `instance.sortedValues` into state inside `onChange`.

## 32: How do you read the value of one handle?

Read it from the handle object. For example, `rangerInstance.handles()[0].value` gives the value of the first handle. Inside the map callback you get `value` directly.

## 33: What is a segment in Ranger?

A segment is the part of the track between two neighboring handles, or between `min` and the first handle, or between the last handle and `max`. `getSteps()` returns one object per segment, with `left` and `width` percentages.

## 34: Which element should hold the getRangerElement ref?

Use the element that spans the full width of the slider track. Ranger measures this element to convert pointer positions into values. If you measure a smaller wrapper, the handles will land in the wrong place.

## 35: What is a multi-range slider?

A multi-range slider has more than one handle, for example a low and a high value for a price filter. In Ranger, you give more numbers in `values`. The segments and handles then update from those numbers.

## 36: What happens if getRangerElement returns null?

The hook cannot measure the track, so pointer dragging does not work. A ref is null until React mounts the element. That is why the option is a function, as in `() => rangerRef.current`, so the value is read when it is needed.

## 37: How do you change the slider's min or max at runtime?

Pass the new value in your options on the next render. The React hook calls `setOptions` on every render, so the instance picks up the new `min` and `max`. You do not need to create a new instance.

## 38: What does sortedValues contain before any interaction?

It contains the values from your `values` array, sorted from lowest to highest. It is a property on the instance, so it is available after the hook runs. Use it when you need values in order.

## 39: How do you get a value from a pointer position?

You do not call this yourself in normal use. Ranger uses `getValueForClientX` internally, which takes the pointer's `clientX` and the track measurements. This is why a correct `getRangerElement` matters.

## 40: What is the React peer dependency range?

The npm metadata for `@tanstack/react-ranger` 0.0.5 lists React `^16.8.0 || ^17.0.0 || ^18.0.0` as the peer range. Check that range against the React version in your project before you install.

---

# Moderate Questions (41-80)

## 41: How do you build a two-handle price range filter?

Keep the two numbers in state, pass them as `values`, and save the sorted result in `onChange`. Render a handle for each value and a segment between them.

```tsx
import React from "react";
import { useRanger, Ranger } from "@tanstack/react-ranger";

function PriceRange() {
  const trackRef = React.useRef<HTMLDivElement>(null);
  const [range, setRange] = React.useState<ReadonlyArray<number>>([200, 800]);

  const instance = useRanger<HTMLDivElement>({
    getRangerElement: () => trackRef.current,
    values: range,
    min: 0,
    max: 1000,
    stepSize: 10,
    onChange: (inst: Ranger<HTMLDivElement>) => setRange(inst.sortedValues),
  });

  return (
    <div
      ref={trackRef}
      style={{ position: "relative", height: 4, background: "#ddd" }}
    >
      {instance
        .handles()
        .map(
          (
            { value, onKeyDownHandler, onMouseDownHandler, onTouchStart },
            i,
          ) => (
            <button
              key={i}
              role="slider"
              onKeyDown={onKeyDownHandler}
              onMouseDown={onMouseDownHandler}
              onTouchStart={onTouchStart}
              aria-valuemin={instance.options.min}
              aria-valuemax={instance.options.max}
              aria-valuenow={value}
              style={{
                position: "absolute",
                top: "50%",
                left: `${instance.getPercentageForValue(value)}%`,
                transform: "translate(-50%, -50%)",
              }}
            />
          ),
        )}
    </div>
  );
}
```

## 42: How do you color the part between two handles?

Call `getSteps()` and render one element per segment. Each segment has a `left` and a `width` percentage, so you place a colored bar with those values.

```tsx
{
  instance.getSteps().map(({ left, width }, i) => (
    <div
      key={i}
      style={{
        position: "absolute",
        top: 0,
        height: "100%",
        left: `${left}%`,
        width: `${width}%`,
        background: i === 1 ? "tomato" : "#ccc",
      }}
    />
  ));
}
```

## 43: How do you build a three-handle slider?

Pass three numbers in `values`. Ranger creates one handle for each number and one segment between each pair of neighbors. The rest of the code is the same as a two-handle slider.

## 44: How do you use custom steps instead of a fixed step size?

Pass a `steps` array instead of `stepSize`. The values you drag to will be only those numbers. The custom-steps example uses `steps: [0, 20000, 100000, 250000, 500000]` with `min: 1000` and `max: 500000`.

## 45: How do you show tick labels for custom steps?

Pass a `ticks` array with the values you want to label. Then loop over `getTicks()` and place each label at its `percentage`.

```tsx
{
  instance.getTicks().map(({ value, key, percentage }) => (
    <span
      key={key}
      style={{
        position: "absolute",
        top: 8,
        left: `${percentage}%`,
        transform: "translateX(-50%)",
      }}
    >
      {value}
    </span>
  ));
}
```

## 46: How do you use a logarithmic scale?

Pass an `interpolator` object with two functions: `getPercentageForValue(val, min, max)` and `getValueForClientX(clientX, trackDims, min, max)`. The logarithmic example does this with `Math.log10` math. It is useful for prices or sizes that span several orders of magnitude.

## 47: What must you keep in mind with a logarithmic interpolator?

The logarithm of zero is undefined, and the example throws an error when the range crosses zero. Use a range that stays above zero, or the same sign on both ends. Keep the interpolator logic in one place, since both functions must agree.

## 48: How do you update the slider from a parent component's state?

Keep the values in state in the parent and pass them to `values`. In `onChange`, save `instance.sortedValues` back into that state. This is the pattern the basic examples use.

## 49: When should you use onDrag instead of onChange?

Use `onDrag` when the UI must update while the user drags, such as a live label or a preview of the result. The update-on-drag example sets state in `onDrag`. Keep work light inside it, since it runs on every pointer move.

## 50: What is a good way to handle expensive work on slider changes?

Run `onChange` for expensive work, such as a server request, because it runs when the user lets go. If you must react during drags, use `onDrag` for light UI updates only. Debounce any network call that you make from `onDrag`.

## 51: How do touch devices work with Ranger?

Each handle has an `onTouchStart` handler, which you must attach. Ranger reads `changedTouches` during a touch drag, so a touch works the same way as a mouse drag. Forgetting `onTouchStart` is a common reason touch input does nothing.

## 52: How does the keyboard work with multiple handles?

Each handle has its own `onKeyDownHandler`, so the arrow keys move the focused handle only. Each key press moves that handle by one step and fires `onChange`. Handles keep their own index, so the right one moves.

## 53: How do you add Home, End, or Page keys?

Ranger only reads the left and right arrow keys. Add your own `onKeyDown` handler to the handle element, which runs next to the Ranger handler. Work out the new value in your code, then save it in state, since your state controls the values.

## 54: What happens when a user drags one handle past another?

The handles can cross, and Ranger keeps a sorted list in `sortedValues`. Your `values` may be out of order after the drag, so always read `sortedValues` when you need the real order. The segments then follow the sorted values.

## 55: How do you keep handles inside a set range?

Ranger does not know your business rules. For a rule such as "the low value must stay at least 100 below the high value", apply that rule in your own code before you save the state.

## 56: How do you show the current value above a handle?

Render a label next to each handle, using the `value` from `handles()`. Place it with `getPercentageForValue(value)`, the same way you place the handle. This keeps the label and the handle in sync during a drag.

## 57: How do you raise the active handle above the others?

Set `zIndex` from the `isActive` flag. The active handle goes on top, so it is not hidden when two handles overlap. The examples use `zIndex: isActive ? '1' : '0'`.

## 58: What do the ARIA attributes on a handle do?

`role="slider"` tells assistive tech that the element is a slider. `aria-valuemin` and `aria-valuemax` give the range, and `aria-valuenow` gives the current value. Set all three so screen readers announce the right number.

## 59: How do you read min and max inside your render code?

Use `instance.options.min` and `instance.options.max`. The instance stores the options it was given, so you do not need to repeat the numbers in your markup.

## 60: How does a change to min or max take effect?

The React hook calls `setOptions` on every render with the latest options. When you change `min` or `max` in state, the next render applies the new value. You do not have to create a new `Ranger` instance.

## 61: What does useRanger do on each render?

The hook builds the options object from your current arguments, adds an internal `rerender` function, and passes it to `setOptions`. Then it runs an effect that calls the instance's `_willUpdate` method. The instance stays the same across renders.

## 62: Why does the first render's options matter?

The `Ranger` instance is created on the first render with those options. Later renders update the same instance through `setOptions`. So a change to `min` on a later render is applied, while the first render only decides the starting point.

## 63: How do you use the core package directly in plain JavaScript?

Create a `Ranger` instance with `new Ranger(options)`. Include a `rerender` function, which redraws your UI, and handle `onChange` to save values. The example below sketches the setup.

```js
import { Ranger } from "@tanstack/ranger";

const track = document.querySelector("#track");
const state = { values: [20, 60] };

const ranger = new Ranger({
  getRangerElement: () => track,
  values: state.values,
  min: 0,
  max: 100,
  stepSize: 1,
  rerender: () => render(),
  onChange: (instance) => {
    state.values = instance.sortedValues;
  },
});

function render() {
  // Redraw handles from ranger.handles() and segments from ranger.getSteps().
}
```

## 64: What does rerender do in the core package?

It is a function you pass to the constructor. The core class calls it when the slider state changes, such as during a drag. Your code uses it to redraw the handles, since the core package has no UI of its own.

## 65: How do you test keyboard support in a unit test?

Fire a `keyDown` event on the slider element with the arrow key code. Ranger reads the key codes 37 for Left Arrow and 39 for Right Arrow. Then check that `onChange` ran with the new value.

## 66: How do you test the handle values without a browser?

Test the core `Ranger` class in plain Node or a unit test runner. Pass a stub `getRangerElement` and a `rerender` mock. Check `sortedValues`, `getSteps()` and `getTicks()` after you call the handler methods.

## 67: How do you use Ranger with a form?

The slider does not write to a form field. Save the values in state and render hidden inputs with a `name` attribute, one for each value. Then the form submits the numbers with the rest of the data.

## 68: Can you use Ranger for dates?

Ranger takes plain numbers. For dates, use timestamps in milliseconds as the values, with `min` and `max` as timestamps and a `stepSize` such as one day in milliseconds. Format the labels yourself when you show them.

## 69: How do you choose stepSize?

A smaller step gives finer control, but it means more values to pick from and more updates while dragging. A larger step gives coarse values that are easier to read. Pick the step that matches what users need to set, such as whole dollars or five-cent steps.

## 70: How do step values and ticks relate?

When you pass `steps` and no `ticks`, `getTicks()` uses the step values as the tick list. When you pass both, `ticks` controls the labels and `steps` controls the values users can pick. This is what the custom-steps example shows.

## 71: What happens if your values are not on a step?

Ranger rounds dragged values to the nearest step. Keyboard moves use the next step in the direction you press. Start with initial values that already sit on a step, so the first render matches what users can select.

## 72: How do you use Ranger with server-side rendering?

Render the track and handles on the client, since the slider needs the track's size to convert pointer positions. The React hook uses a layout effect in the browser and a regular effect where no window is available. Keep the initial markup simple, and mount the interactive slider after the page loads.

## 73: How do you avoid a common bug where the slider snaps back?

This happens when `onChange` does not save the new values, so the next render passes the old ones. Always call your state setter with `instance.sortedValues` or the new values. Log the values in `onChange` while you debug.

## 74: What is a common mistake with getRangerElement?

A common mistake is to return a wrapper that does not match the visible track. The pointer positions then map to the wrong values. Return the same element that you position the handles against, and give it a real width.

## 75: How do you handle a track with margins or padding?

Ranger measures the element you return from `getRangerElement`. Margin on that element moves the visible track, so the two can disagree. The custom-steps example adds a horizontal margin to the track element itself, which keeps the handles and ticks aligned because they share one element.

## 76: When would you pick Ranger over a native input type range?

A native `input type="range"` gives you one handle and built-in browser behavior. Ranger suits sliders with two or more handles, custom steps, or non-linear scales. It also lets you control markup and styling fully, at the cost of more code to get right.

## 77: How do you style the active handle differently?

Read `isActive` for each handle and set a class or an inline style. You can change the color, the shadow or the size. The example only changes `zIndex`, so you have free rein for other styles.

## 78: How do you mark the segment that is selected?

Use `getSteps()` and pick the segments that sit between your chosen handles. For a two-handle range, the middle segment is the selected range, so color that one. Use the index of the segment to decide.

## 79: How do you show a readable value for screen readers?

Set `aria-valuetext` on the handle in addition to `aria-valuenow`. The text can carry units, such as "$200", which a number alone does not make clear. This is a plain ARIA attribute, so it works with any handle element.

## 80: What should you check when a Ranger slider does not respond?

Check that `getRangerElement` returns a real element, and that the handle elements receive `onMouseDownHandler`, `onTouchStart` and `onKeyDownHandler`. Check that `onChange` saves the new values. Missing handlers and a wrong track element cause most failures.

---

# Advanced Questions (81-120)

## 81: How does useRanger keep one instance across renders?

The hook creates the `Ranger` instance once, with a lazy `useState` initializer. Every later render reuses that object. The hook then calls `setOptions` with the latest options, so the instance always sees current values.

## 82: Why does the hook run an effect after every render?

The effect has no dependency array, so it runs after each render. It calls the instance's `_willUpdate` method after React commits the markup. In the browser the hook uses `useLayoutEffect`, and it falls back to `useEffect` where no window exists.

## 83: How does useRanger trigger a re-render when the slider state changes?

It uses a `useReducer` whose reducer returns a new empty object. The dispatch function is passed to the core class as `rerender`. Calling it forces React to render again, so the handles and segments are read from the instance with fresh values.

## 84: Why does the hook wrap onChange?

The hook passes its own `onChange` to the core class. That wrapper calls `rerender()` first, then calls your `onChange`. This ensures the UI updates after every change, even if your handler does not set state.

## 85: How does Ranger turn a pointer position into a value?

It reads the track's bounding box with `getBoundingClientRect`, then calls the interpolator's `getValueForClientX` with the pointer's `clientX`, the track's `left` and `width`, and `min` and `max`. The default linear interpolator maps the offset in a straight line. The result is then rounded to the nearest step.

## 86: What does a custom interpolator need to provide?

It needs two methods. `getPercentageForValue(val, min, max)` returns a number from 0 to 100 for a value. `getValueForClientX(clientX, trackDims, min, max)` returns a value for a pointer position, where `trackDims` has `left` and `width`. Both must use the same scale, or the handle and the pointer will disagree.

## 87: How does a logarithmic interpolator compute a position?

It takes the difference of the base-10 logs of `min` and `max` and scales the log of the value into the 0 to 100 range. For a negative range, it flips the percentage with `100 - percent`. It throws an error when `min` and `max` have different signs, because a log scale cannot pass through zero.

## 88: How does handleDrag build the new values?

It takes the pointer position, converts it to a value, and rounds it to the nearest step. It then builds a new list where the active handle's index holds the new value, and sorts that list. The result is what `sortedValues` reports during the drag.

## 89: What is tempValues for?

`tempValues` holds the in-progress values during a drag when you do not pass `onDrag`. The handles render from `tempValues` while the pointer moves, and your `values` stay unchanged until release. When the drag ends, Ranger clears `tempValues`.

## 90: What is the trade-off between onDrag and onChange?

With `onDrag`, your state updates on every move, so the UI always matches the pointer. That costs more renders and more work. With `onChange`, you update once at release, which is cheaper, but the UI only reflects the drag through Ranger's internal state.

## 91: Why does handlePress add document-level listeners?

A drag often leaves the track. The document listeners for mouse or touch move and for release keep the drag going outside the element. The release listener removes them when the drag ends.

## 92: What happens in handleRelease?

It removes the document listeners, sorts the final values, calls `onChange` and then `onDrag` if each is defined, clears `activeHandleIndex` and `tempValues`, and rerenders. This is why `onChange` sees the final, sorted values when a drag ends.

## 93: What affects the cost of a render with many ticks?

`getTicks()` builds one tick for each `tickSize` step from `min` to `max`, unless you pass `ticks`. A very large range with a small `tickSize` creates many tick elements. Pass a `ticks` array, or raise `tickSize`, to keep the DOM small.

## 94: How do you make sure the state stays in sync with the instance?

Treat the state as the source of truth and feed it back through `values` on each render. The instance copies your options through `setOptions`, so changes flow from state to the instance. Save the result from `onChange` or `onDrag` back into state, and avoid keeping a second copy of the values.

## 95: How does the library handle undefined options?

The `setOptions` method removes every option whose value is `undefined` before it applies defaults. So an option you pass as `undefined` does not override a default. For example, an undefined `tickSize` still gets the default of 10.

## 96: Why do the onChange and onDrag callbacks not go stale?

The hook calls `setOptions` on each render with the current callbacks. The instance always uses the latest function you passed, so you do not need to memoize them for correctness. Memoizing can still help you avoid extra work in your own code.

## 97: What accessibility gaps does Ranger leave for you?

It handles only the left and right arrow keys, and it adds no labels. You must add a visible or hidden label, add ARIA values, and handle Home, End and Page keys if your design needs them. Test with a screen reader, since the library cannot check the markup for you.

## 98: How should you handle right-to-left layouts?

Ranger gives you percentages from the left edge, so the positions follow a left-to-right layout. In an RTL layout, you decide how to map those percentages to the visual direction. Test the slider in both directions before you ship it.

## 99: How do you design a price filter with a budget scale?

Pick the scale first. For a budget that ranges from 0 to 500 with most users below 100, use a `steps` array that gives more room to small values, or the logarithmic interpolator. Then render ticks from `ticks` so the labels show the real values, not the percentages.

## 100: How do you build a date range slider with Ranger?

Convert the dates to timestamps in milliseconds, then use those numbers as `min`, `max` and `values`. Set `stepSize` to one day in milliseconds, or to a multiple of it. Convert the values back to dates when you save or display them.

## 101: How would you port Ranger to another framework such as Vue?

The core package has no framework code, so you wrap the `Ranger` class in a composable or component. Create the instance once, pass a `rerender` that updates your reactive state, and read `handles()` and `getSteps()` in the template. The React adapter is a good reference for the wiring.

## 102: Is it safe to pin a version of Ranger in production?

The packages are at 0.0.x, so the API may change between releases. Pin an exact version in `package.json`, read the changelog before you upgrade, and run your slider tests after each change. Treat any upgrade as a possible breaking change.

## 103: How does Ranger compare with libraries that ship their own components?

Libraries such as rc-slider ship finished components with their own markup and styles. Ranger leaves markup and styling to you, so you get full control and more code to write. Pick Ranger when the design is custom, and a component library when you want the look out of the box.

## 104: How do you test a Ranger slider well?

Split the tests in two. Test the core logic with the `Ranger` class in a plain unit test, checking `sortedValues`, `getSteps()` and `getTicks()`. Then test the React markup with a component test that fires mouse, touch and keyboard events on the handles.

## 105: How do you debug an unexpected handle position?

Log `instance.options`, `instance.sortedValues`, and the result of `getPercentageForValue` for each value. Check the element measured by `getRangerElement`, since its size and margins decide the positions. Wrong positions often trace back to the track element rather than the math.

## 106: How do you keep tick labels from overlapping the handles?

Put the handles on the track and place the tick labels in a row below it, using a `top` offset. The custom-steps example uses `top: '5px'` for its labels. Keep the label row separate from the handle elements so the two never compete for the same space.

## 107: What is controlled use in Ranger, and why do the examples use it?

In the controlled pattern, your state holds the values and `onChange` or `onDrag` writes them back. The instance only holds the values you pass in, so the state has to live in your code. The examples use this pattern because it keeps the slider in sync with the rest of the app.

## 108: Why do the examples keep handles and ticks in the same element?

Positions for handles and ticks are percentages of the track. If they sit in one relative element, the percentages line up with the same width. Putting them in different wrappers with different margins makes the labels drift from the handles.

## 109: How do the handle positions get calculated for a percentage-based layout?

`getPercentageForValue` returns the position from 0 to 100. You apply it as a `left` percent on an absolutely positioned handle. The handle then moves with the track width, so it stays in the right place when the window resizes.

## 110: What should you do when the track width changes at runtime?

The percentages stay correct, because the handles use percent positions. The pointer math reads the track size at drag time, so it adapts too. Check the layout after a resize anyway, since a change to the track's own positioning can shift the element that Ranger measures.

## 111: Why must the library use getBoundingClientRect rather than a fixed width?

A fixed width breaks when the slider is responsive. The pointer's `clientX` is measured from the viewport, so the track's position must come from the same viewport-based measurement. `getBoundingClientRect` gives the current size and viewport position of the element, which keeps the pointer math right.

## 112: How do you prevent text selection while dragging?

Set `userSelect: 'none'` on the track, as the examples do. Without it, a drag can select text on the page. If you remove the browser's focus outline from a handle, add a visible focus style of your own.

## 113: What trade-off comes with a small stepSize on a large range?

A small step on a large range gives many possible values. Each drag then calls more renders and more `onDrag` work, and the keyboard needs many presses to cross the range. Pick a step that matches the precision the user needs, and use a larger step for big ranges.

## 114: How do you support both mouse and touch on one handle?

Attach both `onMouseDownHandler` and `onTouchStart` from `handles()` to the same element. Each handler responds to its own event type. A handle that has only one of them will work with only that input type.

## 115: How do you build a slider where some values cannot be chosen?

Use the `steps` option, which only allows the values in that array. Users can then pick only those numbers, with the keyboard and the pointer. Add `ticks` if you want the labels to match the choices.

## 116: What should you check before you use min equal to max?

A range with equal `min` and `max` has no width, so the percentage math has no scale to work with. Guard against that case in your code and show a fixed or disabled control instead. Also check that the interpolator handles the range you pass.

## 117: How is the TanStack Ranger repository organized?

The repository has a `packages` folder with two packages: `ranger`, the core, and `react-ranger`, the React adapter. It also has an `examples` folder with React examples, including basic, custom-steps, custom-styles, logarithmic-interpolator and update-on-drag. Read the examples to see the current API in use.

## 118: Why does the React package depend on the core package?

The React adapter wraps the core `Ranger` class in a hook. It needs the core logic for the math, the handles and the events. npm installs the core package as a dependency, so the two versions move together.

## 119: How does the React hook connect React state to the core class?

The hook passes a `rerender` function that dispatches to a reducer, so React re-renders when the core class needs an update. It passes your callbacks through the options on each render. This keeps the core class independent of React, while the hook supplies the React-specific pieces.

## 120: Does TanStack Ranger support other frameworks yet?

The package description mentions several frameworks, but the repository as of December 2026 contains only the core package and the React adapter. Use the core `Ranger` class directly if you need another framework now. Check the TanStack Ranger docs and the repository before you plan around any other adapter.
