# Framer Motion Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers: 50 easy, 50 moderate and 50 advanced. The answers target Motion for React, the successor to Framer Motion, using the `motion` npm package (version 14.x) and imports from `motion/react`. The library was renamed from Framer Motion to Motion, so questions about the old `framer-motion` package are marked as legacy where they still matter.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Framer Motion and what is it used for in React?](#1-what-is-framer-motion-and-what-is-it-used-for-in-react)
- [2: Has Framer Motion been renamed, and what does that mean for new projects?](#2-has-framer-motion-been-renamed-and-what-does-that-mean-for-new-projects)
- [3: How do you install Motion in a React project?](#3-how-do-you-install-motion-in-a-react-project)
- [4: How do you import the motion component?](#4-how-do-you-import-the-motion-component)
- [5: What did the legacy framer-motion import look like?](#5-what-did-the-legacy-framer-motion-import-look-like)
- [6: What does the motion prefix in motion.div mean?](#6-what-does-the-motion-prefix-in-motiondiv-mean)
- [7: What do the initial and animate props do?](#7-what-do-the-initial-and-animate-props-do)
- [8: What does the exit prop do?](#8-what-does-the-exit-prop-do)
- [9: What is the transition prop used for?](#9-what-is-the-transition-prop-used-for)
- [10: What is the difference between a tween and a spring transition?](#10-what-is-the-difference-between-a-tween-and-a-spring-transition)
- [11: How does Motion pick a default transition type?](#11-how-does-motion-pick-a-default-transition-type)
- [12: How do you set a delay before an animation starts?](#12-how-do-you-set-a-delay-before-an-animation-starts)
- [13: How do you animate an element when the mouse hovers over it?](#13-how-do-you-animate-an-element-when-the-mouse-hovers-over-it)
- [14: How do you animate an element while it is pressed?](#14-how-do-you-animate-an-element-while-it-is-pressed)
- [15: What does whileInView do?](#15-what-does-whileinview-do)
- [16: What does AnimatePresence do?](#16-what-does-animatepresence-do)
- [17: What must be true for an exit animation to run?](#17-what-must-be-true-for-an-exit-animation-to-run)
- [18: How do you animate list items when they are removed?](#18-how-do-you-animate-list-items-when-they-are-removed)
- [19: What are variants in Motion?](#19-what-are-variants-in-motion)
- [20: How do you use variants on an element?](#20-how-do-you-use-variants-on-an-element)
- [21: What does the drag prop do?](#21-what-does-the-drag-prop-do)
- [22: How do you keep a dragged element inside a fixed area?](#22-how-do-you-keep-a-dragged-element-inside-a-fixed-area)
- [23: What is the layout prop?](#23-what-is-the-layout-prop)
- [24: What is layoutId used for?](#24-what-is-layoutid-used-for)
- [25: What is a motion value?](#25-what-is-a-motion-value)
- [26: How do you create a motion value and read it?](#26-how-do-you-create-a-motion-value-and-read-it)
- [27: How do you change a motion value?](#27-how-do-you-change-a-motion-value)
- [28: How do you connect a motion value to an element?](#28-how-do-you-connect-a-motion-value-to-an-element)
- [29: What does useTransform do?](#29-what-does-usetransform-do)
- [30: What does useSpring do?](#30-what-does-usespring-do)
- [31: What is useScroll?](#31-what-is-usescroll)
- [32: What is useInView?](#32-what-is-useinview)
- [33: What is useAnimate?](#33-what-is-useanimate)
- [34: What does the animate function from useAnimate take?](#34-what-does-the-animate-function-from-useanimate-take)
- [35: What is LazyMotion and why use it?](#35-what-is-lazymotion-and-why-use-it)
- [36: What is the m component?](#36-what-is-the-m-component)
- [37: What is MotionConfig?](#37-what-is-motionconfig)
- [38: What does reducedMotion do?](#38-what-does-reducedmotion-do)
- [39: What is useReducedMotion?](#39-what-is-usereducedmotion)
- [40: What is Reorder in Motion?](#40-what-is-reorder-in-motion)
- [41: Can you animate width and height with Motion?](#41-can-you-animate-width-and-height-with-motion)
- [42: Can you animate height from 0 to auto?](#42-can-you-animate-height-from-0-to-auto)
- [43: Which CSS properties are the cheapest to animate?](#43-which-css-properties-are-the-cheapest-to-animate)
- [44: How do you animate an SVG path so it looks like it is being drawn?](#44-how-do-you-animate-an-svg-path-so-it-looks-like-it-is-being-drawn)
- [45: How do you prevent an animation from running on first render?](#45-how-do-you-prevent-an-animation-from-running-on-first-render)
- [46: How do you animate a custom React component?](#46-how-do-you-animate-a-custom-react-component)
- [47: What is the onAnimationComplete callback?](#47-what-is-the-onanimationcomplete-callback)
- [48: How do you animate through several keyframes?](#48-how-do-you-animate-through-several-keyframes)
- [49: How do you repeat an animation?](#49-how-do-you-repeat-an-animation)
- [50: How do you use Motion outside of React?](#50-how-do-you-use-motion-outside-of-react)

### Moderate Questions (51-100)

- [51: How does staggerChildren work?](#51-how-does-staggerchildren-work)
- [52: What does delayChildren do?](#52-what-does-delaychildren-do)
- [53: How do you pass data into variants?](#53-how-do-you-pass-data-into-variants)
- [54: How do you run a sequence of animations with useAnimate?](#54-how-do-you-run-a-sequence-of-animations-with-useanimate)
- [55: How do you build a scroll progress bar?](#55-how-do-you-build-a-scroll-progress-bar)
- [56: How do you run an animation once when an element enters the viewport?](#56-how-do-you-run-an-animation-once-when-an-element-enters-the-viewport)
- [57: How do you combine useInView and useAnimate?](#57-how-do-you-combine-useinview-and-useanimate)
- [58: How do you react to a motion value change?](#58-how-do-you-react-to-a-motion-value-change)
- [59: How do you build a CSS string from motion values?](#59-how-do-you-build-a-css-string-from-motion-values)
- [60: How do you animate a number on screen without re-rendering React?](#60-how-do-you-animate-a-number-on-screen-without-re-rendering-react)
- [61: How do you cross-fade between two components?](#61-how-do-you-cross-fade-between-two-components)
- [62: What does mode="popLayout" do in AnimatePresence?](#62-what-does-modepoplayout-do-in-animatepresence)
- [63: How do you animate a shared layout between two elements?](#63-how-do-you-animate-a-shared-layout-between-two-elements)
- [64: What is LayoutGroup for?](#64-what-is-layoutgroup-for)
- [65: How do you animate a list that is filtered?](#65-how-do-you-animate-a-list-that-is-filtered)
- [66: How do you snap a dragged element back to its starting position?](#66-how-do-you-snap-a-dragged-element-back-to-its-starting-position)
- [67: How do you start a drag from a handle and not from the whole element?](#67-how-do-you-start-a-drag-from-a-handle-and-not-from-the-whole-element)
- [68: How do you read information during and after a drag?](#68-how-do-you-read-information-during-and-after-a-drag)
- [69: What does dragElastic do?](#69-what-does-dragelastic-do)
- [70: What is the inertia transition used for?](#70-what-is-the-inertia-transition-used-for)
- [71: How do spring parameters change the feel of an animation?](#71-how-do-spring-parameters-change-the-feel-of-an-animation)
- [72: How do you set different transitions for different properties?](#72-how-do-you-set-different-transitions-for-different-properties)
- [73: How do you set custom easing?](#73-how-do-you-set-custom-easing)
- [74: How do you control the timing of each keyframe?](#74-how-do-you-control-the-timing-of-each-keyframe)
- [75: Why do you see a flash on the first render in a server-rendered app?](#75-why-do-you-see-a-flash-on-the-first-render-in-a-server-rendered-app)
- [76: How do you test a component that uses Motion with Vitest or Jest?](#76-how-do-you-test-a-component-that-uses-motion-with-vitest-or-jest)
- [77: How do you test an exit animation?](#77-how-do-you-test-an-exit-animation)
- [78: How do you use Motion in Next.js App Router?](#78-how-do-you-use-motion-in-nextjs-app-router)
- [79: How do you animate page transitions in Next.js?](#79-how-do-you-animate-page-transitions-in-nextjs)
- [80: How do you animate an element that appears from a conditional render?](#80-how-do-you-animate-an-element-that-appears-from-a-conditional-render)
- [81: What does a direct child of AnimatePresence mean?](#81-what-does-a-direct-child-of-animatepresence-mean)
- [82: How do you animate color changes?](#82-how-do-you-animate-color-changes)
- [83: How do you move an element that follows the mouse with a delay?](#83-how-do-you-move-an-element-that-follows-the-mouse-with-a-delay)
- [84: How do you add a parallax effect to an image?](#84-how-do-you-add-a-parallax-effect-to-an-image)
- [85: What does the useAnimationFrame hook do?](#85-what-does-the-useanimationframe-hook-do)
- [86: What does useVelocity do?](#86-what-does-usevelocity-do)
- [87: How do you animate the sequence of an element list by index?](#87-how-do-you-animate-the-sequence-of-an-element-list-by-index)
- [88: How do you handle a modal that fades in and out?](#88-how-do-you-handle-a-modal-that-fades-in-and-out)
- [89: What does onExitComplete do?](#89-what-does-onexitcomplete-do)
- [90: How do you use whileFocus?](#90-how-do-you-use-whilefocus)
- [91: How do you use viewport options for a custom scroll container?](#91-how-do-you-use-viewport-options-for-a-custom-scroll-container)
- [92: What is onViewportEnter?](#92-what-is-onviewportenter)
- [93: How do you apply the same variants to many components?](#93-how-do-you-apply-the-same-variants-to-many-components)
- [94: What happens if the animate prop changes while an animation is running?](#94-what-happens-if-the-animate-prop-changes-while-an-animation-is-running)
- [95: How do you run an animation when a value changes?](#95-how-do-you-run-an-animation-when-a-value-changes)
- [96: How do you stop an animation from useAnimate?](#96-how-do-you-stop-an-animation-from-useanimate)
- [97: What does the onPan event do?](#97-what-does-the-onpan-event-do)
- [98: Can you use Motion components with the layout prop and CSS transitions at the same time?](#98-can-you-use-motion-components-with-the-layout-prop-and-css-transitions-at-the-same-time)
- [99: Why might an animation not run when the element is re-keyed?](#99-why-might-an-animation-not-run-when-the-element-is-re-keyed)
- [100: How do you animate an element to a new position when the window resizes?](#100-how-do-you-animate-an-element-to-a-new-position-when-the-window-resizes)

### Advanced Questions (101-150)

- [101: How does layout animation work under the hood?](#101-how-does-layout-animation-work-under-the-hood)
- [102: Why can layout animations distort text or rounded corners?](#102-why-can-layout-animations-distort-text-or-rounded-corners)
- [103: What is layout="position"?](#103-what-is-layoutposition)
- [104: What are layoutScroll and layoutRoot for?](#104-what-are-layoutscroll-and-layoutroot-for)
- [105: How does AnimatePresence keep exiting children in the DOM?](#105-how-does-animatepresence-keep-exiting-children-in-the-dom)
- [106: What happens if a child in AnimatePresence has no key?](#106-what-happens-if-a-child-in-animatepresence-has-no-key)
- [107: What are the trade-offs of mode="popLayout"?](#107-what-are-the-trade-offs-of-modepoplayout)
- [108: Why are motion values better than React state for animation?](#108-why-are-motion-values-better-than-react-state-for-animation)
- [109: How does useScroll compute progress?](#109-how-does-usescroll-compute-progress)
- [110: What does the offset array in useScroll mean?](#110-what-does-the-offset-array-in-usescroll-mean)
- [111: How does useInView work internally?](#111-how-does-useinview-work-internally)
- [112: Why might useInView not work inside an iframe?](#112-why-might-useinview-not-work-inside-an-iframe)
- [113: How do you design a drag-to-dismiss gesture with a velocity threshold?](#113-how-do-you-design-a-drag-to-dismiss-gesture-with-a-velocity-threshold)
- [114: How does reducedMotion="user" affect the animations in your app?](#114-how-does-reducedmotionuser-affect-the-animations-in-your-app)
- [115: What is the difference between LazyMotion strict mode and normal LazyMotion?](#115-what-is-the-difference-between-lazymotion-strict-mode-and-normal-lazymotion)
- [116: What features do domAnimation and domMax include?](#116-what-features-do-domanimation-and-dommax-include)
- [117: How do you measure whether Motion affects performance in your app?](#117-how-do-you-measure-whether-motion-affects-performance-in-your-app)
- [118: Why is transform better than top and left for movement?](#118-why-is-transform-better-than-top-and-left-for-movement)
- [119: When should you use will-change with Motion?](#119-when-should-you-use-will-change-with-motion)
- [120: How does Motion handle an interrupted spring?](#120-how-does-motion-handle-an-interrupted-spring)
- [121: How does inertia calculate where a drag stops?](#121-how-does-inertia-calculate-where-a-drag-stops)
- [122: How do you animate a shared element between two routes?](#122-how-do-you-animate-a-shared-element-between-two-routes)
- [123: How does Motion handle server-side rendering?](#123-how-does-motion-handle-server-side-rendering)
- [124: How does MotionConfig pass its options down the tree?](#124-how-does-motionconfig-pass-its-options-down-the-tree)
- [125: How do useAnimate cleanup and scope work together?](#125-how-do-useanimate-cleanup-and-scope-work-together)
- [126: How would you design an animated modal with a focus trap and exit animation?](#126-how-would-you-design-an-animated-modal-with-a-focus-trap-and-exit-animation)
- [127: When would you choose Reorder over a dedicated drag and drop library?](#127-when-would-you-choose-reorder-over-a-dedicated-drag-and-drop-library)
- [128: How would you build page transitions in Next.js App Router?](#128-how-would-you-build-page-transitions-in-nextjs-app-router)
- [129: How do you animate a counter from 0 to a large number efficiently?](#129-how-do-you-animate-a-counter-from-0-to-a-large-number-efficiently)
- [130: How do you build a parallax hero section?](#130-how-do-you-build-a-parallax-hero-section)
- [131: How do you animate a long list without slowing the page?](#131-how-do-you-animate-a-long-list-without-slowing-the-page)
- [132: Why should you memoize motion values created with useTransform?](#132-why-should-you-memoize-motion-values-created-with-usetransform)
- [133: How do you type variants in TypeScript?](#133-how-do-you-type-variants-in-typescript)
- [134: How do you type a motion component with a forwarded ref?](#134-how-do-you-type-a-motion-component-with-a-forwarded-ref)
- [135: How do you animate with a motion value typed in TypeScript?](#135-how-do-you-animate-with-a-motion-value-typed-in-typescript)
- [136: How does the animate prop check values in TypeScript?](#136-how-does-the-animate-prop-check-values-in-typescript)
- [137: What is the migration impact from framer-motion to motion?](#137-what-is-the-migration-impact-from-framer-motion-to-motion)
- [138: How do you migrate a large codebase safely?](#138-how-do-you-migrate-a-large-codebase-safely)
- [139: How do you animate a drag that should snap to a grid?](#139-how-do-you-animate-a-drag-that-should-snap-to-a-grid)
- [140: What is a pitfall with exit animations and conditional rendering inside a parent?](#140-what-is-a-pitfall-with-exit-animations-and-conditional-rendering-inside-a-parent)
- [141: How do you debug an animation that does not run?](#141-how-do-you-debug-an-animation-that-does-not-run)
- [142: What is the conflict between CSS transform classes and motion x and y?](#142-what-is-the-conflict-between-css-transform-classes-and-motion-x-and-y)
- [143: What is the difference between the animate function and the animate prop?](#143-what-is-the-difference-between-the-animate-function-and-the-animate-prop)
- [144: How do you design a carousel that slides in the right direction?](#144-how-do-you-design-a-carousel-that-slides-in-the-right-direction)
- [145: How do you animate a component that is inside a scrolling container that changes size?](#145-how-do-you-animate-a-component-that-is-inside-a-scrolling-container-that-changes-size)
- [146: How do you choose between CSS transitions and Motion?](#146-how-do-you-choose-between-css-transitions-and-motion)
- [147: How do you choose between spring and tween for a UI component?](#147-how-do-you-choose-between-spring-and-tween-for-a-ui-component)
- [148: How do you tune the bounce of a spring with visualDuration?](#148-how-do-you-tune-the-bounce-of-a-spring-with-visualduration)
- [149: How do you keep the bundle small when using Motion in a large app?](#149-how-do-you-keep-the-bundle-small-when-using-motion-in-a-large-app)
- [150: How would you explain Motion to a new team member in one minute?](#150-how-would-you-explain-motion-to-a-new-team-member-in-one-minute)

---

# Easy Questions (1-50)

## 1: What is Framer Motion and what is it used for in React?

Framer Motion is an animation library for React. You describe what an element should look like and how it should move, and the library handles the frames. It covers simple fade and slide effects, gestures like hover, tap and drag, layout animations when elements change position, exit animations when elements leave the page, and scroll-linked animations.

## 2: Has Framer Motion been renamed, and what does that mean for new projects?

Yes. The library is now called Motion. The npm package is `motion`, and React code imports from `motion/react`. The old `framer-motion` package still exists as a legacy name, and many tutorials and existing codebases still use it. For a new project, install `motion` and import from `motion/react`.

## 3: How do you install Motion in a React project?

Install the package with npm, pnpm or yarn:

```bash
npm install motion
```

If the project was already using the old package, remove it first with `npm uninstall framer-motion` so that two copies do not end up in the bundle.

## 4: How do you import the motion component?

Import it from `motion/react`:

```jsx
import { motion } from "motion/react";

export default function Box() {
  return <motion.div animate={{ opacity: 1 }} />;
}
```

## 5: What did the legacy framer-motion import look like?

Older code imports the same names from `framer-motion`, for example `import { motion } from "framer-motion"`. The component names and props are the same, so the main change is the import path. Code that imports from `framer-motion` still works with the legacy package, but new code should use `motion/react`.

## 6: What does the motion prefix in motion.div mean?

`motion.div` is a normal `div` element with animation props added. The same pattern works for other HTML tags, such as `motion.span`, `motion.button` and `motion.ul`. The component accepts all the usual props of that element plus animation props like `initial`, `animate` and `exit`.

## 7: What do the initial and animate props do?

`initial` sets the starting values of the element. `animate` sets the values the element moves to. When the component mounts, Motion moves the element from the `initial` values to the `animate` values.

```jsx
<motion.div initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} />
```

## 8: What does the exit prop do?

`exit` sets the values the element animates to when it is removed from the page. It only runs when the element is inside an `AnimatePresence` component, because React removes unmounted elements right away otherwise.

## 9: What is the transition prop used for?

`transition` controls how an animation runs. You can set `duration`, `delay`, `ease`, `type` and other options. It can apply to the whole element or to a single property.

```jsx
<motion.div
  animate={{ x: 100 }}
  transition={{ duration: 0.5, ease: "easeInOut" }}
/>
```

## 10: What is the difference between a tween and a spring transition?

A tween runs for a fixed duration and follows an easing curve. A spring runs based on physics, using `stiffness`, `damping` and `mass`, so it can overshoot and settle naturally. Springs feel more natural for movement, while tweens give exact timing.

## 11: How does Motion pick a default transition type?

When you do not set a `type`, Motion uses a spring for physical properties such as `x`, `y`, `scale` and `rotate`, and a tween for other values such as `opacity` and colors. You can override this per element or per property.

## 12: How do you set a delay before an animation starts?

Add `delay` to the `transition` prop. The value is in seconds.

```jsx
<motion.div animate={{ opacity: 1 }} transition={{ delay: 0.5 }} />
```

## 13: How do you animate an element when the mouse hovers over it?

Use the `whileHover` prop. Its value is the target state while the pointer is over the element. When the pointer leaves, Motion goes back to the `animate` values.

```jsx
<motion.button whileHover={{ scale: 1.05 }}>Save</motion.button>
```

## 14: How do you animate an element while it is pressed?

Use `whileTap`. It applies its values while the pointer is held down on the element and returns to normal on release.

```jsx
<motion.button whileTap={{ scale: 0.95 }}>Save</motion.button>
```

## 15: What does whileInView do?

`whileInView` applies a target state while the element is inside the viewport. It is a common way to animate content as the user scrolls down the page. The `viewport` prop controls the details, such as `once` to run the animation only one time and `amount` to set how much of the element must be visible.

```jsx
<motion.section
  initial={{ opacity: 0 }}
  whileInView={{ opacity: 1 }}
  viewport={{ once: true, amount: 0.3 }}
/>
```

## 16: What does AnimatePresence do?

`AnimatePresence` lets child elements run their `exit` animation before they are removed from the DOM. Without it, removed elements disappear immediately. Place it around the elements that can be added or removed.

## 17: What must be true for an exit animation to run?

The element must be a direct child of `AnimatePresence` (or a motion component inside it), it must be removed from the React tree while `AnimatePresence` stays mounted, and it must have an `exit` prop. The element also needs a stable `key`, so Motion can track it.

## 18: How do you animate list items when they are removed?

Wrap the list with `AnimatePresence`, give each item a unique `key`, and set `initial`, `animate` and `exit` on each item.

```jsx
<AnimatePresence>
  {items.map((item) => (
    <motion.li
      key={item.id}
      initial={{ opacity: 0 }}
      animate={{ opacity: 1 }}
      exit={{ opacity: 0 }}
    >
      {item.name}
    </motion.li>
  ))}
</AnimatePresence>
```

## 19: What are variants in Motion?

Variants are named animation states, defined as an object. Each key is a name, such as `hidden` or `visible`, and each value is a set of styles and transition options. Using variants keeps animation logic out of the JSX and lets parent and child elements share the same state names.

```jsx
const boxVariants = {
  hidden: { opacity: 0, y: 20 },
  visible: { opacity: 1, y: 0 },
};
```

## 20: How do you use variants on an element?

Pass the variants object to the `variants` prop, then set `initial` and `animate` to variant names instead of style objects.

```jsx
<motion.div variants={boxVariants} initial="hidden" animate="visible" />
```

## 21: What does the drag prop do?

`drag` makes an element draggable with the pointer or touch. Set `drag` to `true` to allow movement on both axes, or to `"x"` or `"y"` to limit movement to one axis.

```jsx
<motion.div drag="x" />
```

## 22: How do you keep a dragged element inside a fixed area?

Use `dragConstraints`. You can pass an object with `top`, `right`, `bottom` and `left` values in pixels, or a ref to a parent element whose bounds should act as the limit.

```jsx
<motion.div
  drag
  dragConstraints={{ left: -100, right: 100, top: 0, bottom: 0 }}
/>
```

## 23: What is the layout prop?

The `layout` prop tells Motion to animate the element when its layout changes, for example when its position or size changes because of a sibling being added or removed, or because of a flex or grid change. Motion measures the element before and after the change and animates the difference, so you do not write the start and end values yourself.

## 24: What is layoutId used for?

`layoutId` links two elements that share the same id, even if they are in different parts of the tree. When one element disappears and another with the same `layoutId` appears, Motion animates between them. This is useful for a moving active tab indicator or an image that expands into a detail view.

## 25: What is a motion value?

A motion value is an object that holds a value that changes over time, such as a position or an opacity. Motion updates the DOM directly when the value changes, so the component does not re-render on every frame. You create one with `useMotionValue`.

## 26: How do you create a motion value and read it?

Call `useMotionValue` with the starting value. Read the current value with `.get()`.

```jsx
import { useMotionValue } from "motion/react";

const x = useMotionValue(0);
console.log(x.get());
```

## 27: How do you change a motion value?

Call `.set()` to jump to a new value with no animation. To animate to a value, use the `animate` function instead.

```jsx
x.set(50);
```

## 28: How do you connect a motion value to an element?

Pass it to the `style` prop of a motion component. Motion updates the element's style when the value changes.

```jsx
const x = useMotionValue(0)
<motion.div style={{ x }} drag="x" />
```

## 29: What does useTransform do?

`useTransform` creates a new motion value that follows another one. You give it an input range and an output range, and Motion maps the values between them. You can also pass a function for custom mapping.

```jsx
const x = useMotionValue(0);
const opacity = useTransform(x, [-100, 0, 100], [0, 1, 0]);
```

## 30: What does useSpring do?

`useSpring` creates a motion value that moves toward a source value with spring physics. It is useful for smoothing values that change quickly, such as a mouse position.

```jsx
const x = useMotionValue(0);
const smoothX = useSpring(x, { stiffness: 300, damping: 30 });
```

## 31: What is useScroll?

`useScroll` returns motion values that track scroll position. The values include `scrollX`, `scrollY`, `scrollXProgress` and `scrollYProgress`. The progress values go from 0 to 1 over the scroll range, which makes them easy to use for progress bars and parallax effects.

```jsx
import { motion, useScroll } from "motion/react";

export default function ProgressBar() {
  const { scrollYProgress } = useScroll();
  return <motion.div style={{ scaleX: scrollYProgress }} />;
}
```

## 32: What is useInView?

`useInView` returns `true` when an element is inside the viewport and `false` when it is not. It works with any element that has a ref, not only motion components. You pass the ref and an optional options object.

```jsx
import { useRef } from "react";
import { useInView } from "motion/react";

const ref = useRef(null);
const isInView = useInView(ref, { once: true });
```

## 33: What is useAnimate?

`useAnimate` returns a scope ref and an `animate` function. The scope ref limits selectors to the elements inside that component, so you can animate child elements by class name or tag name. Animations started this way are cleaned up when the component unmounts.

```jsx
import { useEffect } from "react";
import { useAnimate } from "motion/react";

export default function Card() {
  const [scope, animate] = useAnimate();

  useEffect(() => {
    animate(".title", { opacity: 1 }, { duration: 0.4 });
  }, []);

  return (
    <div ref={scope}>
      <h2 className="title" style={{ opacity: 0 }}>
        Hello
      </h2>
    </div>
  );
}
```

## 34: What does the animate function from useAnimate take?

It takes a target and a set of values, then an optional transition. The target can be a CSS selector string such as `".item"`, a DOM element, or a list of elements. The values are an object like `{ x: 100 }`, the same shape as the `animate` prop on a motion component.

## 35: What is LazyMotion and why use it?

`LazyMotion` loads only the animation features you pass in its `features` prop, which lowers the bundle size. Pair it with the `m` component instead of `motion` to get the reduced bundle.

```jsx
import { LazyMotion, domAnimation, m } from "motion/react";

export default function App() {
  return (
    <LazyMotion features={domAnimation}>
      <m.div animate={{ opacity: 1 }} />
    </LazyMotion>
  );
}
```

## 36: What is the m component?

`m` is a lighter version of `motion` that works with `LazyMotion`. It accepts the same props. The difference is that it does not include the full feature set until the features are loaded by `LazyMotion`.

## 37: What is MotionConfig?

`MotionConfig` sets default options for all motion components inside it. You can use it to set a default `transition`, or set `reducedMotion` for the whole subtree. Components inside can still override the values with their own props.

```jsx
import { MotionConfig } from "motion/react";

<MotionConfig transition={{ duration: 0.3 }}>
  <App />
</MotionConfig>;
```

## 38: What does reducedMotion do?

`reducedMotion` tells Motion how to handle the user's motion preference from the operating system. With `"user"`, Motion turns off movement-based animations, such as transforms, when the user has asked for reduced motion. Opacity and color changes usually still run. This helps people who get dizzy or distracted by movement.

## 39: What is useReducedMotion?

`useReducedMotion` is a hook that returns `true` when the user has asked for reduced motion in their operating settings. You can use it to pick a simpler animation or no animation in your own code.

```jsx
import { useReducedMotion } from "motion/react";

const shouldReduce = useReducedMotion();
```

## 40: What is Reorder in Motion?

`Reorder` gives you a list that the user can reorder by dragging. `Reorder.Group` holds the list, and `Reorder.Item` wraps each item. The group calls `onReorder` with the new order, and you update the state with that array.

```jsx
import { useState } from "react";
import { Reorder } from "motion/react";

export default function List() {
  const [items, setItems] = useState(["Apples", "Bread", "Milk"]);

  return (
    <Reorder.Group axis="y" values={items} onReorder={setItems}>
      {items.map((item) => (
        <Reorder.Item key={item} value={item}>
          {item}
        </Reorder.Item>
      ))}
    </Reorder.Group>
  );
}
```

## 41: Can you animate width and height with Motion?

Yes. Set `width` or `height` in `animate` like any other style value. Motion animates the change in the same way as CSS values. For performance, prefer transforms such as `scale` and `x` when they can do the job.

## 42: Can you animate height from 0 to auto?

Yes. Motion can animate to the `"auto"` keyword for height, which plain CSS transitions cannot do.

```jsx
<motion.div initial={{ height: 0 }} animate={{ height: "auto" }} />
```

## 43: Which CSS properties are the cheapest to animate?

`transform` (set through `x`, `y`, `scale` and `rotate`) and `opacity` are the cheapest, because browsers can run them on the GPU without recalculating the layout. Animating `width`, `height`, `top` or `left` often triggers layout work on every frame, which costs more.

## 44: How do you animate an SVG path so it looks like it is being drawn?

Use `pathLength`. Set it to `0` in `initial` and to `1` in `animate`. It works on `motion.path` and other SVG shape elements.

```jsx
<motion.path
  d="M 0 0 L 100 100"
  stroke="black"
  initial={{ pathLength: 0 }}
  animate={{ pathLength: 1 }}
/>
```

## 45: How do you prevent an animation from running on first render?

Set `initial={false}`. Motion then starts at the `animate` values and skips the first animation. This is useful when the element should show its final state on page load but animate on later changes.

## 46: How do you animate a custom React component?

Wrap the component with `motion()`, for example `const MotionButton = motion(Button)`. The custom component must accept a `ref` and pass the `style` and `className` props to a DOM element. Motion handles the animation props and sends the computed styles down.

## 47: What is the onAnimationComplete callback?

It is a prop that runs when an animation finishes. Use it when you need to start the next step after an animation ends, such as removing a loading state.

```jsx
<motion.div
  animate={{ opacity: 1 }}
  onAnimationComplete={() => console.log("done")}
/>
```

## 48: How do you animate through several keyframes?

Pass an array of values to a property. Motion moves through the values in order.

```jsx
<motion.div animate={{ x: [0, 100, 0] }} transition={{ duration: 1 }} />
```

## 49: How do you repeat an animation?

Set `repeat` in the transition. Use `Infinity` for a loop that never stops. Set `repeatType` to `"loop"`, `"reverse"` or `"mirror"` to choose how each cycle plays.

```jsx
<motion.div
  animate={{ rotate: 360 }}
  transition={{ duration: 2, repeat: Infinity, ease: "linear" }}
/>
```

## 50: How do you use Motion outside of React?

Import the `animate` function from `motion` (not `motion/react`). It works on DOM elements, CSS selectors and motion values, and it returns playback controls with methods such as `play`, `pause` and `stop`.

```js
import { animate } from "motion";

const controls = animate(".box", { x: 200 }, { duration: 0.5 });
controls.pause();
```

# Moderate Questions (51-100)

## 51: How does staggerChildren work?

`staggerChildren` is a transition option set on a parent variant. It delays each child's animation by a fixed amount, so the children animate one after another. The parent must use variants, and the children must use variant names that match the parent's state.

```jsx
const list = {
  visible: { transition: { staggerChildren: 0.1 } },
  hidden: {},
}
const item = {
  visible: { opacity: 1, y: 0 },
  hidden: { opacity: 0, y: 20 },
}

<motion.ul variants={list} initial="hidden" animate="visible">
  <motion.li variants={item}>One</motion.li>
  <motion.li variants={item}>Two</motion.li>
</motion.ul>
```

## 52: What does delayChildren do?

`delayChildren` adds a delay before the first child starts. It is set in the parent's transition, next to `staggerChildren`. Use it when the parent should finish its own animation before the children start.

## 53: How do you pass data into variants?

Use the `custom` prop. Make a variant a function that takes that value and returns the styles. This is useful for direction-aware animations and for values that differ between items.

```jsx
const slide = {
  enter: (direction) => ({ x: direction > 0 ? 300 : -300, opacity: 0 }),
  center: { x: 0, opacity: 1 },
  exit: (direction) => ({ x: direction < 0 ? 300 : -300, opacity: 0 }),
}

<motion.div
  custom={direction}
  variants={slide}
  initial="enter"
  animate="center"
  exit="exit"
/>
```

## 54: How do you run a sequence of animations with useAnimate?

Use the `animate` function with an array of steps. Each step is a tuple of a target and a set of values, and Motion runs them in order. Each step can have its own transition.

```jsx
const [scope, animate] = useAnimate();

async function run() {
  await animate(".box", { x: 100 }, { duration: 0.4 });
  await animate(".box", { opacity: 0 }, { duration: 0.2 });
}
```

## 55: How do you build a scroll progress bar?

Read `scrollYProgress` from `useScroll` and bind it to `scaleX` in the `style` prop. The bar fills as the page scrolls.

```jsx
const { scrollYProgress } = useScroll()

<motion.div className="progress" style={{ scaleX: scrollYProgress }} />
```

## 56: How do you run an animation once when an element enters the viewport?

Use `whileInView` with `viewport={{ once: true }}`. With `useInView`, pass the `once` option. Either way, the animation stops being tracked after the first time it runs.

## 57: How do you combine useInView and useAnimate?

Call `useInView` on a ref and run the animation in an effect when the value turns `true`. The `useAnimate` scope holds the elements to animate.

```jsx
const [scope, animate] = useAnimate();
const isInView = useInView(scope, { once: true });

useEffect(() => {
  if (isInView) animate(".item", { opacity: 1 });
}, [isInView]);
```

## 58: How do you react to a motion value change?

Use `useMotionValueEvent` with the motion value, the event name `"change"`, and a callback. The callback gets the new value. This is the right tool for side effects, such as updating a label or saving a position.

```jsx
import { useMotionValueEvent, useMotionValue } from "motion/react";

const x = useMotionValue(0);
useMotionValueEvent(x, "change", (latest) => {
  console.log("x is now", latest);
});
```

## 59: How do you build a CSS string from motion values?

Use `useMotionTemplate` with a template literal. The result is a motion value that updates when any of the values inside it change.

```jsx
import { useMotionTemplate, useMotionValue } from "motion/react";

const x = useMotionValue(0);
const transform = useMotionTemplate`translateX(${x}px)`;
```

## 60: How do you animate a number on screen without re-rendering React?

Use a motion value and the `animate` function, passing an `onUpdate` callback to write the number into the DOM. For text, you can also pass a motion value to a motion component and use `useTransform` to round it.

```js
import { animate } from "motion";

animate(0, 1000, {
  duration: 2,
  onUpdate: (value) => {
    el.textContent = Math.round(value);
  },
});
```

## 61: How do you cross-fade between two components?

Wrap them in `AnimatePresence` with `mode="wait"`. The exiting component finishes its `exit` animation before the next one starts.

```jsx
<AnimatePresence mode="wait">
  <motion.div
    key={page}
    initial={{ opacity: 0 }}
    animate={{ opacity: 1 }}
    exit={{ opacity: 0 }}
  >
    {page}
  </motion.div>
</AnimatePresence>
```

## 62: What does mode="popLayout" do in AnimatePresence?

With `mode="popLayout"`, an exiting element is taken out of the layout right away, so the elements around it move at once while it fades out. It is useful for lists where the remaining items should not wait for the exit animation. The exiting element needs a position that is not static, such as `position: absolute` set by Motion, so it can leave the flow.

## 63: How do you animate a shared layout between two elements?

Give both elements the same `layoutId`. When the first one unmounts and the second one mounts, Motion animates from the old position and size to the new one. This is common for an active tab indicator.

```jsx
{
  tabs.map((tab) => (
    <button key={tab} onClick={() => setActive(tab)}>
      {tab}
      {active === tab && (
        <motion.div layoutId="underline" className="underline" />
      )}
    </button>
  ));
}
```

## 64: What is LayoutGroup for?

`LayoutGroup` lets you group layout animations under an id. It is useful when `layoutId` values could clash across different parts of the page, or when a group of elements should share layout state. Wrap the section that needs the separate scope.

## 65: How do you animate a list that is filtered?

Give each item a stable `key` and a `layout` prop. When an item is filtered out, wrap the list in `AnimatePresence` and set `exit` on each item. The remaining items move to their new positions with layout animation.

## 66: How do you snap a dragged element back to its starting position?

Set `dragSnapToOrigin` to `true`. When the user releases the element, Motion animates it back to where it started.

```jsx
<motion.div drag dragSnapToOrigin />
```

## 67: How do you start a drag from a handle and not from the whole element?

Set `dragListener={false}` on the element and pass a `dragControls` object from `useDragControls`. Start the drag from `onPointerDown` on the handle by calling `controls.start(event)`.

```jsx
const controls = useDragControls()

<motion.div drag="y" dragListener={false} dragControls={controls}>
  <div onPointerDown={(e) => controls.start(e)}>Handle</div>
</motion.div>
```

## 68: How do you read information during and after a drag?

Use the `onDrag` and `onDragEnd` callbacks. They receive an event and an `info` object with `point`, `delta`, `offset` and `velocity`. Use `offset` and `velocity` to decide what the user meant, for example whether to dismiss a card.

```jsx
<motion.div
  drag="x"
  onDragEnd={(event, info) => {
    if (info.offset.x > 150) dismiss();
  }}
/>
```

## 69: What does dragElastic do?

`dragElastic` sets how far an element can be pulled past its drag constraints. The value goes from `0` (no movement past the edge) to `1` (free movement). The default gives a small stretch with a spring back.

## 70: What is the inertia transition used for?

`inertia` is the transition type Motion uses to keep an element moving after a drag is released. It uses the release velocity to decide how far the element travels before it stops. You can change `power`, `timeConstant` and `bounceStiffness` to tune the feel.

## 71: How do spring parameters change the feel of an animation?

`stiffness` makes the spring snappier when it is higher. `damping` slows the overshoot when it is higher. `mass` makes the element feel heavier. You can also use `bounce` (from 0 to 1) and `visualDuration` as a simpler way to set the feel.

```jsx
<motion.div
  animate={{ x: 200 }}
  transition={{ type: "spring", bounce: 0.25 }}
/>
```

## 72: How do you set different transitions for different properties?

Put a transition object under each property name in the `transition` prop. Properties without their own transition use the shared settings.

```jsx
<motion.div
  animate={{ x: 100, opacity: 1 }}
  transition={{
    x: { type: "spring", stiffness: 200 },
    opacity: { duration: 0.2 },
  }}
/>
```

## 73: How do you set custom easing?

Pass a string such as `"easeInOut"`, or a four-number cubic bezier array. The array gives two control points, so `[0.22, 1, 0.36, 1]` is a common easing for smooth entrances.

## 74: How do you control the timing of each keyframe?

Use the `times` array in the transition. Each value goes from `0` to `1` and sets when that keyframe is reached in the whole animation. The `ease` option can also be an array with one easing per segment.

```jsx
<motion.div
  animate={{ x: [0, 100, 0] }}
  transition={{ times: [0, 0.2, 1], duration: 1 }}
/>
```

## 75: Why do you see a flash on the first render in a server-rendered app?

The server sends the HTML with the `initial` styles, and the client then runs the animation. If the `initial` values do not match what the page should show, you see a jump. Set `initial` to the state the element should have in the HTML, or use `initial={false}` when the final state should show right away.

## 76: How do you test a component that uses Motion with Vitest or Jest?

Motion runs in jsdom, but jsdom does not compute layout or run real animation timing, so tests can be slow or flaky. Set a zero-duration transition on the test render with `MotionConfig`, and wait for the final state with `waitFor`. If the component uses `useInView`, mock `IntersectionObserver` because jsdom does not provide it.

```jsx
render(
  <MotionConfig transition={{ duration: 0 }}>
    <Card />
  </MotionConfig>,
);
```

## 77: How do you test an exit animation?

Render the component inside `AnimatePresence`, remove the child, and wait for it to leave the DOM with `waitForElementToBeRemoved` or `waitFor`. With a zero-duration `MotionConfig`, the exit finishes almost at once.

## 78: How do you use Motion in Next.js App Router?

Motion components and hooks need client-side state and browser APIs, so the file that uses them must start with `"use client"`. A server component can import a client component that wraps the motion code.

```jsx
"use client";

import { motion } from "motion/react";

export default function FadeIn({ children }) {
  return (
    <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }}>
      {children}
    </motion.div>
  );
}
```

## 79: How do you animate page transitions in Next.js?

Use `AnimatePresence` and set a `key` to the pathname. This works in the Pages Router and in simple App Router setups, but the App Router keeps the old page mounted during navigation, so exit animations need extra work. Many teams use a `template.js` file in the App Router, because it creates a new instance on each navigation and lets the enter animation run again.

## 80: How do you animate an element that appears from a conditional render?

Use `AnimatePresence` around the conditional and put the motion element inside it with a stable key. Without the wrapper, the element mounts and unmounts without any animation.

## 81: What does a direct child of AnimatePresence mean?

`AnimatePresence` needs to see the children that come and go. A motion element must be rendered by `AnimatePresence` itself or be a direct child of a component that `AnimatePresence` renders. If you wrap the motion element in extra components that hide it, exit animations can fail to run.

## 82: How do you animate color changes?

Pass the color as a string in `animate`, such as `backgroundColor: "#ff0000"`. Motion interpolates between the start and end colors. Hex, RGB and HSL strings all work.

## 83: How do you move an element that follows the mouse with a delay?

Create motion values for the mouse position, then pass them through `useSpring`. The spring gives the smooth lag. Update the raw values in a `pointermove` listener.

```jsx
const mouseX = useMotionValue(0)
const smoothX = useSpring(mouseX, { stiffness: 150, damping: 20 })

<div onPointerMove={(e) => mouseX.set(e.clientX)}>
  <motion.div style={{ x: smoothX }} />
</div>
```

## 84: How do you add a parallax effect to an image?

Use `useScroll` with a `target` ref, then map `scrollYProgress` to a `y` value with `useTransform`. The image moves at a different speed from the page.

```jsx
const ref = useRef(null)
const { scrollYProgress } = useScroll({ target: ref, offset: ["start end", "end start"] })
const y = useTransform(scrollYProgress, [0, 1], [-80, 80])

<div ref={ref}>
  <motion.img src="/hero.jpg" style={{ y }} alt="" />
</div>
```

## 85: What does the useAnimationFrame hook do?

`useAnimationFrame` runs a callback once per animation frame, with the time and the time since the last frame. Use it for animations that need a custom loop, such as a canvas or a value that depends on time. Use the callback only for work that needs to run every frame.

## 86: What does useVelocity do?

`useVelocity` takes a motion value and returns a new motion value that holds its speed. It is useful for effects that depend on how fast the user is moving, such as a skew effect while scrolling.

## 87: How do you animate the sequence of an element list by index?

Pass the index to a variant function with `custom`, and multiply it by a fixed delay in the transition. This gives a stagger that you control in JavaScript instead of with `staggerChildren`.

```jsx
const item = {
  hidden: { opacity: 0 },
  show: (i) => ({ opacity: 1, transition: { delay: i * 0.1 } }),
};

{
  items.map((text, i) => (
    <motion.li
      key={text}
      custom={i}
      variants={item}
      initial="hidden"
      animate="show"
    >
      {text}
    </motion.li>
  ));
}
```

## 88: How do you handle a modal that fades in and out?

Put the modal inside `AnimatePresence` and render it only when it is open. Set `initial`, `animate` and `exit` on a backdrop and on the dialog. Use `onExitComplete` on `AnimatePresence` if you need to run code after the modal has closed.

## 89: What does onExitComplete do?

`onExitComplete` is a prop on `AnimatePresence`. It runs after all exiting children finish their `exit` animations. Use it for clean-up work that must wait until the element is gone, such as releasing a scroll lock.

## 90: How do you use whileFocus?

`whileFocus` applies a target state while the element has focus. It works the same way as `whileHover`, and it helps keyboard users see which control is active.

```jsx
<motion.input whileFocus={{ scale: 1.02 }} />
```

## 91: How do you use viewport options for a custom scroll container?

Set the `root` in `viewport` to a ref of the scrolling element. The `margin` option then grows or shrinks the area that counts as visible. Without `root`, the browser viewport is used.

```jsx
const containerRef = useRef(null)

<motion.div whileInView={{ opacity: 1 }} viewport={{ root: containerRef }} />
```

## 92: What is onViewportEnter?

`onViewportEnter` is a callback that runs when an element enters the viewport. It pairs with `onViewportLeave`. Use it to start work, such as loading data, when the user reaches a section.

## 93: How do you apply the same variants to many components?

Define the variants object once, outside the component, and import it wherever you need it. Each component then sets the same `initial` and `animate` names. This keeps the timing consistent across the app.

## 94: What happens if the animate prop changes while an animation is running?

Motion starts a new animation from the current value and current velocity. Springs keep their momentum, so the change looks smooth. You do not need to stop the old animation yourself.

## 95: How do you run an animation when a value changes?

Pass the state value into the `animate` prop. When the state changes, Motion animates to the new target. This is the simplest way to tie animation to props or state.

```jsx
<motion.div animate={{ opacity: isOpen ? 1 : 0 }} />
```

## 96: How do you stop an animation from useAnimate?

The `animate` function returns playback controls. Call `.stop()` on the controls to end the animation. You can also call `.pause()` and `.play()`.

```js
const controls = animate(".box", { x: 200 }, { duration: 2 });
controls.stop();
```

## 97: What does the onPan event do?

`onPan` runs during a pan gesture, which is a drag that does not move the element. It gives an `info` object with the `point`, `delta` and `offset`. Use `onPanStart` and `onPanEnd` for the start and end of the gesture.

## 98: Can you use Motion components with the layout prop and CSS transitions at the same time?

It can cause conflicts. Both CSS and Motion try to change the same element, which can lead to jumps. Remove the CSS `transition` for properties that Motion controls, or move the CSS transition onto a child element.

## 99: Why might an animation not run when the element is re-keyed?

Changing the `key` of an element makes React unmount the old element and mount a new one. Motion sees a new element, so the `initial` values run again. If you want to keep the same element and only update the content, keep the same key.

## 100: How do you animate an element to a new position when the window resizes?

Use the `layout` prop. When the window changes size and the element moves because of flex or grid layout, Motion animates it to its new place without extra code.

# Advanced Questions (101-150)

## 101: How does layout animation work under the hood?

Motion uses the FLIP technique: First, Last, Invert, Play. It measures the element's box before the change and after the change. It then applies a transform that puts the element back at the old position and size, and animates that transform to identity. The user sees a smooth move even though the DOM changed in one step.

## 102: Why can layout animations distort text or rounded corners?

Layout animations use scale to match the old and new sizes, so children can be stretched for a few frames. Border radius and text look wrong when scaled unevenly. Motion corrects many of these cases for its own children, but you can fix the rest by adding `layout` to the children as well or by animating only the position.

## 103: What is layout="position"?

With `layout="position"`, Motion animates only the element's position and does not scale it. The element moves smoothly, but its size changes at once. Use it when the element's size should not stretch, such as a card with text.

## 104: What are layoutScroll and layoutRoot for?

Layout animations measure positions relative to the page. If the element is inside a scrolling container, Motion needs to know that container so it can measure correctly. `layoutScroll` marks an element that scrolls, and `layoutRoot` marks an element that Motion should measure from as its own root. Without them, animations can measure the wrong position and jump after scrolling.

## 105: How does AnimatePresence keep exiting children in the DOM?

When a child with a key is removed, `AnimatePresence` keeps a copy of its last rendered output in the tree. It then runs the child's `exit` animation and removes the copy when the animation ends. The copy is what the user sees during the exit.

## 106: What happens if a child in AnimatePresence has no key?

Motion cannot tell children apart, so it cannot match the exiting element with its previous position. Exit animations may not run, or the wrong element may animate. Always give each direct child a unique and stable `key`.

## 107: What are the trade-offs of mode="popLayout"?

`popLayout` removes the exiting element from the layout while it animates out. This lets siblings move at once and avoids a gap in lists. The cost is that the exiting element is positioned with absolute positioning, so the container needs a size and a position that works with that, and the exiting element can overlap its neighbors while it fades.

## 108: Why are motion values better than React state for animation?

State updates trigger a React render, and that work runs on every frame during an animation. Motion values update the DOM directly, so React does not render on each frame. This keeps the animation smooth when many elements or long lists move together.

## 109: How does useScroll compute progress?

Progress is based on the scroll position of the container, which is the window by default, and the position of the `target` element. The `offset` option sets the start and end points. For example, `["start end", "end start"]` means progress goes from 0 when the top of the target meets the bottom of the viewport to 1 when the bottom of the target meets the top of the viewport.

## 110: What does the offset array in useScroll mean?

Each string in the array has two parts: the edge of the target and the edge of the container, separated by a space. The first part is the target edge that is matched, and the second is the container edge. Values such as `"start"`, `"center"`, `"end"` and pixel or percent offsets are allowed. The two entries mark the start and end of the progress range.

## 111: How does useInView work internally?

It uses the browser's `IntersectionObserver` API. The observer reports when the element crosses the viewport edge, and Motion updates the boolean. The `margin` option is passed as the observer's root margin, and `amount` controls the visibility threshold.

## 112: Why might useInView not work inside an iframe?

The `margin` option does not apply to cross-origin iframes. To make the detection work, pass a `root` element that is inside the iframe, so the observer has a root to measure against.

## 113: How do you design a drag-to-dismiss gesture with a velocity threshold?

Use `onDragEnd` and check both the `offset` and the `velocity` from `info`. Dismiss when the offset passes a distance or when the velocity is fast in the same direction. Otherwise animate the element back to its start.

```jsx
<motion.div
  drag="x"
  onDragEnd={(event, info) => {
    const far = Math.abs(info.offset.x) > 120;
    const fast = Math.abs(info.velocity.x) > 500;
    if (far || fast) dismiss();
  }}
/>
```

## 114: How does reducedMotion="user" affect the animations in your app?

When the user has turned on reduced motion, Motion skips movement-based animations such as `x`, `y`, `scale` and `rotate`, so those changes happen at once. Opacity and color animations still run. Check that the page still makes sense with the movement removed.

## 115: What is the difference between LazyMotion strict mode and normal LazyMotion?

With `strict`, Motion reports an error when a `motion` component is used inside `LazyMotion` instead of `m`. This stops developers from adding the full bundle by mistake. Without `strict`, both components work, and the full feature set may load anyway.

## 116: What features do domAnimation and domMax include?

`domAnimation` covers animations, exit animations, variants and gestures such as hover, tap and focus. `domMax` adds the features that need more code, such as drag and layout animations. Choose the smallest set that the app uses.

## 117: How do you measure whether Motion affects performance in your app?

Open the browser's performance panel and record an interaction. Check for long frames, layout work and paint work during the animation. Compare the same interaction with and without Motion, and watch for layout thrashing caused by animating `width`, `height`, `top` or `left` instead of transforms.

## 118: Why is transform better than top and left for movement?

Transforms run on the compositor thread in many browsers. Changing `top` or `left` makes the browser recalculate the layout, and that work can happen on every frame. Motion's `x` and `y` props use transforms, so they keep movement smooth.

## 119: When should you use will-change with Motion?

Adding `will-change` to many elements costs memory in the browser. Use it only on a few elements that animate constantly, such as a large moving panel, and remove it when the animation ends.

## 120: How does Motion handle an interrupted spring?

When a new target arrives during a spring, the spring starts from the current position and current velocity. This makes the motion look continuous, even when the user changes the target quickly. Tweens behave differently, so they can jump or restart when interrupted.

## 121: How does inertia calculate where a drag stops?

Motion takes the velocity at release and computes a distance using the transition's `power` and `timeConstant`. If `min` or `max` bounds are set, or the element has drag constraints, the inertia stops at those edges. If `bounceStiffness` and `bounceDamping` are set, the element bounces back at the edge.

## 122: How do you animate a shared element between two routes?

Give both elements the same `layoutId`. The two routes need to be rendered at the same time for Motion to measure both, so use `AnimatePresence` in a layout that stays mounted during navigation. Route changes that unmount the old page too early break the shared animation.

## 123: How does Motion handle server-side rendering?

Motion components render on the server using their `initial` values. The client then takes over and runs animations. Avoid `initial` values that depend on `window` or on values only known in the browser, because they cause hydration mismatches.

## 124: How does MotionConfig pass its options down the tree?

`MotionConfig` uses React context. Each motion component reads the nearest `MotionConfig` above it. Props on the motion component override the config, and config from a closer `MotionConfig` overrides a farther one.

## 125: How do useAnimate cleanup and scope work together?

The scope ref lets selectors run only inside that element. When the component unmounts, Motion stops animations that the `animate` function from that hook started. You do not need to store and cancel each animation yourself, but you can still call the returned controls if you need to stop one early.

## 126: How would you design an animated modal with a focus trap and exit animation?

Render the modal inside `AnimatePresence` only when it is open, and animate a backdrop and a dialog with `initial`, `animate` and `exit`. Move focus into the dialog when it opens and return it to the trigger when it closes, using a focus trap library or your own handler. Respect `useReducedMotion` for the movement. The focus logic must not depend on the exit animation finishing, because the element can still be in the DOM while it fades out.

## 127: When would you choose Reorder over a dedicated drag and drop library?

`Reorder` works well for a single list where items move along one axis. It handles the reordering and the layout animation for you. For drag between several containers, nested sortable lists, or complex keyboard support, a dedicated library such as dnd-kit gives more control. Pick the simpler tool first, and move to the bigger library when the requirements need it.

## 128: How would you build page transitions in Next.js App Router?

Use a `template.js` file so the page is remounted on each navigation, then put `motion.div` with `initial` and `animate` inside it for the enter effect. Exit animations are harder, because the App Router swaps the old page out at once. You can add an exit animation by keeping the old page mounted with a custom router wrapper, but that adds complexity, so keep the design simple if the exit is not required.

## 129: How do you animate a counter from 0 to a large number efficiently?

Use the vanilla `animate` function from `motion` with an `onUpdate` callback, and write the rounded value into the DOM. This avoids a React render on each frame. For a number that is shown in several places, store the motion value in a ref and use `useTransform` to format the number for each place.

## 130: How do you build a parallax hero section?

Track the hero's scroll progress with `useScroll` and `target`, then map the progress to `y` for the background and to `opacity` for the text with `useTransform`. Keep the number of motion values small, and use `will-change` only on the elements that move.

## 131: How do you animate a long list without slowing the page?

Animate only the items that are visible, use `whileInView` with `viewport={{ once: true }}` so the animation runs once, and keep the stagger short. For very long lists, use list virtualization so the number of mounted items stays small. Avoid creating a `useTransform` for every item on each render, and memoize the item component.

## 132: Why should you memoize motion values created with useTransform?

Each `useTransform` call creates a new motion value. In a list, creating them on each render adds work on every render. Create them inside a child component that is memoized, or move them to a parent that owns the list.

## 133: How do you type variants in TypeScript?

Import the `Variants` type from `motion/react` and annotate the object. This checks the names and the value shapes at compile time.

```tsx
import type { Variants } from "motion/react";

const fadeUp: Variants = {
  hidden: { opacity: 0, y: 20 },
  visible: { opacity: 1, y: 0, transition: { duration: 0.4 } },
};
```

## 134: How do you type a motion component with a forwarded ref?

Use the `HTMLMotionProps` type from `motion/react` for the element, and `forwardRef` for the ref. The element type is the first generic, such as `"div"`.

```tsx
import { forwardRef } from "react";
import { HTMLMotionProps, motion } from "motion/react";

type CardProps = HTMLMotionProps<"div"> & { title: string };

const Card = forwardRef<HTMLDivElement, CardProps>(
  ({ title, ...rest }, ref) => (
    <motion.div ref={ref} {...rest}>
      {title}
    </motion.div>
  ),
);
```

## 135: How do you animate with a motion value typed in TypeScript?

Use the `MotionValue` type for a value passed as a prop. For example, `MotionValue<number>` describes a value that holds a number. This keeps the `style` prop and any `useTransform` calls typed.

## 136: How does the animate prop check values in TypeScript?

Motion types the `animate` object from the element's CSS properties and its transform properties, so most typos are caught by the compiler. Values can be numbers, strings or arrays for keyframes.

## 137: What is the migration impact from framer-motion to motion?

For most projects, the change is the package name and the import path. Remove `framer-motion`, install `motion`, and replace the import source with `motion/react`. Check the upgrade notes for any version changes that come with the move, and run the test suite afterward, since some behavior, such as the `AnimatePresence` `inert` attribute in recent versions, can affect tests.

## 138: How do you migrate a large codebase safely?

Make the package change in one commit and replace the imports with a search and replace. Run the type checker, unit tests and a visual check of the animated screens. Look for old imports from `framer-motion/three` or other subpaths and move them to the new package name.

## 139: How do you animate a drag that should snap to a grid?

Set `dragMomentum={false}` to stop the inertia, then use `onDragEnd` to round the final position to the nearest grid point and animate to it with `animate`. This gives full control over where the element stops.

## 140: What is a pitfall with exit animations and conditional rendering inside a parent?

If the parent that holds `AnimatePresence` also unmounts, the exit animation never runs. Keep the `AnimatePresence` in a parent that stays mounted, and put the conditional inside it.

## 141: How do you debug an animation that does not run?

Check that the element has changed the value in `animate`, that `initial` and `animate` are not the same, and that the key is stable. Confirm that exit animations sit inside `AnimatePresence`. Look for CSS classes that set `transform` or `opacity` at the same time, because a stylesheet can override the inline style Motion writes.

## 142: What is the conflict between CSS transform classes and motion x and y?

Motion writes its transform values inline in the `style` attribute. A CSS class with `transform` can be overridden or can override Motion's values, depending on the specificity. Avoid setting `transform` in classes on the same element, or use the `transformTemplate` prop to combine your transform with Motion's.

## 143: What is the difference between the animate function and the animate prop?

The `animate` prop is declarative. You describe the target state in JSX, and Motion runs the change when the target changes. The `animate` function is imperative. You call it from code, pass a target and a set of values, and get controls back. Use the prop for state-driven UI and the function for events, sequences and one-off effects.

## 144: How do you design a carousel that slides in the right direction?

Store the direction in state, pass it with `custom` to the variant functions, and wrap the slide in `AnimatePresence` with `mode="wait"` or a similar mode. The enter variant uses the direction for its starting `x`, and the exit variant uses the opposite direction.

## 145: How do you animate a component that is inside a scrolling container that changes size?

Use `layoutScroll` on the scroll container so Motion measures the right positions. If the content above the element changes height, the layout animation can jump, so keep the container's layout stable so the measured positions stay correct.

## 146: How do you choose between CSS transitions and Motion?

For a simple hover color change or a single property that changes between two states, CSS transitions are smaller and simpler. Use Motion when you need gestures, layout animations, exit animations, springs, scroll-linked values or sequences. Mixing both is fine, but keep each property controlled by one system.

## 147: How do you choose between spring and tween for a UI component?

Use springs for movement that should react to the user, such as drags, follow effects and changes that can be interrupted. Use tweens for fixed timing, such as a fade of a known length or a loading indicator, where the duration must be exact.

## 148: How do you tune the bounce of a spring with visualDuration?

Set `visualDuration` to the time in seconds that the spring should take to look finished. Set `bounce` between 0 and 1 to control the overshoot. Motion works out `stiffness` and `damping` from these two values, which is easier to tune than the raw physics settings.

```jsx
<motion.div
  animate={{ x: 200 }}
  transition={{ type: "spring", visualDuration: 0.5, bounce: 0.3 }}
/>
```

## 149: How do you keep the bundle small when using Motion in a large app?

Import only the names you use from `motion/react`, use `LazyMotion` with `domAnimation` in most cases, and use `m` in the places where the full `motion` component is not needed. Avoid importing the whole package in utility files. Measure the bundle with a build analyzer after each change.

## 150: How would you explain Motion to a new team member in one minute?

Motion is the React animation library formerly called Framer Motion. It has a component for each HTML element, a set of hooks for motion values and scroll, and a gesture and layout system on top. Start with `motion.div` and `animate`, add `AnimatePresence` for exits, use variants for named states, and reach for motion values and hooks when you need data-driven or scroll-linked effects. Keep the animations on transforms and opacity, and respect reduced motion.
