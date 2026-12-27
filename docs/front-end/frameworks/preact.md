# Preact Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about Preact: 50 easy, 50 moderate and 50 advanced. It covers hooks, Signals, preact/compat, routing, server rendering and testing. The answers target Preact 11 (11.3.0 is the latest stable release on the official GitHub releases page), with `@preact/signals` for signal examples.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Preact?](#1-what-is-preact)
- [2: How is Preact different from React?](#2-how-is-preact-different-from-react)
- [3: How do you install Preact in a new project?](#3-how-do-you-install-preact-in-a-new-project)
- [4: How do you render a Preact app into the page?](#4-how-do-you-render-a-preact-app-into-the-page)
- [5: What is JSX and does Preact need a build step for it?](#5-what-is-jsx-and-does-preact-need-a-build-step-for-it)
- [6: What does the h function do?](#6-what-does-the-h-function-do)
- [7: What is Fragment used for?](#7-what-is-fragment-used-for)
- [8: What is a function component?](#8-what-is-a-function-component)
- [9: What is a class component in Preact?](#9-what-is-a-class-component-in-preact)
- [10: How do you pass data to a component?](#10-how-do-you-pass-data-to-a-component)
- [11: What are children in Preact?](#11-what-are-children-in-preact)
- [12: Does Preact use class or className for CSS classes?](#12-does-preact-use-class-or-classname-for-css-classes)
- [13: How do you handle events in Preact?](#13-how-do-you-handle-events-in-preact)
- [14: What is the difference between onInput and onChange in Preact?](#14-what-is-the-difference-between-oninput-and-onchange-in-preact)
- [15: What does useState do?](#15-what-does-usestate-do)
- [16: Where do the hooks come from in Preact?](#16-where-do-the-hooks-come-from-in-preact)
- [17: What does useEffect do?](#17-what-does-useeffect-do)
- [18: What is the difference between useEffect and useLayoutEffect?](#18-what-is-the-difference-between-useeffect-and-uselayouteffect)
- [19: What does useRef return?](#19-what-does-useref-return)
- [20: What is the difference between useMemo and useCallback?](#20-what-is-the-difference-between-usememo-and-usecallback)
- [21: What does the key prop do in a list?](#21-what-does-the-key-prop-do-in-a-list)
- [22: How do you render a list of items?](#22-how-do-you-render-a-list-of-items)
- [23: How do you render something only when a condition is true?](#23-how-do-you-render-something-only-when-a-condition-is-true)
- [24: What is the purpose of preact/compat?](#24-what-is-the-purpose-of-preactcompat)
- [25: How do you alias React to preact/compat in Vite?](#25-how-do-you-alias-react-to-preactcompat-in-vite)
- [26: What is the purpose of the Portal or createPortal in Preact?](#26-what-is-the-purpose-of-the-portal-or-createportal-in-preact)
- [27: What does useState return when you call the setter with a function?](#27-what-does-usestate-return-when-you-call-the-setter-with-a-function)
- [28: What is useReducer used for?](#28-what-is-usereducer-used-for)
- [29: What is useContext and how is it used?](#29-what-is-usecontext-and-how-is-it-used)
- [30: What does createContext return?](#30-what-does-createcontext-return)
- [31: What is memo in Preact?](#31-what-is-memo-in-preact)
- [32: What is forwardRef used for?](#32-what-is-forwardref-used-for)
- [33: What is the children prop and how is it different from slots?](#33-what-is-the-children-prop-and-how-is-it-different-from-slots)
- [34: How do you spread props onto an element?](#34-how-do-you-spread-props-onto-an-element)
- [35: How do you set inline styles in Preact?](#35-how-do-you-set-inline-styles-in-preact)
- [36: What is the difference between a controlled and an uncontrolled input?](#36-what-is-the-difference-between-a-controlled-and-an-uncontrolled-input)
- [37: What is the dangerouslySetInnerHTML prop?](#37-what-is-the-dangerouslysetinnerhtml-prop)
- [38: What is a key warning, and why does Preact not use the index as a key?](#38-what-is-a-key-warning-and-why-does-preact-not-use-the-index-as-a-key)
- [39: How does Preact handle conditional rendering with null?](#39-how-does-preact-handle-conditional-rendering-with-null)
- [40: What is the purpose of the useId hook?](#40-what-is-the-purpose-of-the-useid-hook)
- [41: What is the difference between for and htmlFor in Preact?](#41-what-is-the-difference-between-for-and-htmlfor-in-preact)
- [42: How do you run code only once when a component mounts?](#42-how-do-you-run-code-only-once-when-a-component-mounts)
- [43: How do you clean up a timer or subscription?](#43-how-do-you-clean-up-a-timer-or-subscription)
- [44: What does the dependency array in useEffect do?](#44-what-does-the-dependency-array-in-useeffect-do)
- [45: What is the difference between useCallback and a plain function inside a component?](#45-what-is-the-difference-between-usecallback-and-a-plain-function-inside-a-component)
- [46: What does useImperativeHandle do?](#46-what-does-useimperativehandle-do)
- [47: How do you fetch data in a Preact component?](#47-how-do-you-fetch-data-in-a-preact-component)
- [48: What is the Preact devtools extension used for?](#48-what-is-the-preact-devtools-extension-used-for)
- [49: How do you install the Preact Signals package?](#49-how-do-you-install-the-preact-signals-package)
- [50: What is a signal in Preact Signals?](#50-what-is-a-signal-in-preact-signals)

### Moderate Questions (51-100)

- [51: How do you create a signal inside a component?](#51-how-do-you-create-a-signal-inside-a-component)
- [52: What is useComputed and when do you use it?](#52-what-is-usecomputed-and-when-do-you-use-it)
- [53: What does useSignalEffect do?](#53-what-does-usesignaleffect-do)
- [54: What is the difference between reading count.value and passing count into JSX?](#54-what-is-the-difference-between-reading-countvalue-and-passing-count-into-jsx)
- [55: What does peek do on a signal?](#55-what-does-peek-do-on-a-signal)
- [56: What do effect and computed do outside components?](#56-what-do-effect-and-computed-do-outside-components)
- [57: What does batch do in Preact Signals?](#57-what-does-batch-do-in-preact-signals)
- [58: What does untracked do?](#58-what-does-untracked-do)
- [59: How do you use Show and For from the signals utilities?](#59-how-do-you-use-show-and-for-from-the-signals-utilities)
- [60: Can you pass a signal as a prop to a child component?](#60-can-you-pass-a-signal-as-a-prop-to-a-child-component)
- [61: Can signals replace Context?](#61-can-signals-replace-context)
- [62: What is the main difference between a signal and useState?](#62-what-is-the-main-difference-between-a-signal-and-usestate)
- [63: What is a common mistake with signals in Preact?](#63-what-is-a-common-mistake-with-signals-in-preact)
- [64: How do you update an array stored in a signal?](#64-how-do-you-update-an-array-stored-in-a-signal)
- [65: How do you create a custom hook?](#65-how-do-you-create-a-custom-hook)
- [66: What are the rules of hooks?](#66-what-are-the-rules-of-hooks)
- [67: What is the difference between useMemo and memo?](#67-what-is-the-difference-between-usememo-and-memo)
- [68: When is useLayoutEffect a better choice than useEffect?](#68-when-is-uselayouteffect-a-better-choice-than-useeffect)
- [69: What does useDebugValue do?](#69-what-does-usedebugvalue-do)
- [70: How does useErrorBoundary work?](#70-how-does-useerrorboundary-work)
- [71: How do you build an error boundary with a class component?](#71-how-do-you-build-an-error-boundary-with-a-class-component)
- [72: How do you lazy load a component?](#72-how-do-you-lazy-load-a-component)
- [73: Does lazy need a default export?](#73-does-lazy-need-a-default-export)
- [74: What is Suspense used for in Preact?](#74-what-is-suspense-used-for-in-preact)
- [75: What is preact-iso?](#75-what-is-preact-iso)
- [76: How do you define routes with preact-iso?](#76-how-do-you-define-routes-with-preact-iso)
- [77: How do you read URL parameters in preact-iso?](#77-how-do-you-read-url-parameters-in-preact-iso)
- [78: How do you navigate programmatically with preact-iso?](#78-how-do-you-navigate-programmatically-with-preact-iso)
- [79: How do you render Preact on the server?](#79-how-do-you-render-preact-on-the-server)
- [80: What does hydrate do?](#80-what-does-hydrate-do)
- [81: How do you test Preact components?](#81-how-do-you-test-preact-components)
- [82: What is preact/test-utils used for?](#82-what-is-preacttest-utils-used-for)
- [83: How do you use Vite with Preact?](#83-how-do-you-use-vite-with-preact)
- [84: How do you configure JSX for Preact without Vite?](#84-how-do-you-configure-jsx-for-preact-without-vite)
- [85: What is the difference between preact and preact/compat imports?](#85-what-is-the-difference-between-preact-and-preactcompat-imports)
- [86: What is a common library problem when moving from React to Preact?](#86-what-is-a-common-library-problem-when-moving-from-react-to-preact)
- [87: How do you use a React library with Preact?](#87-how-do-you-use-a-react-library-with-preact)
- [88: How do you handle form submission in Preact?](#88-how-do-you-handle-form-submission-in-preact)
- [89: How do you cancel a fetch when a component unmounts?](#89-how-do-you-cancel-a-fetch-when-a-component-unmounts)
- [90: How do you keep state in the lowest component that needs it?](#90-how-do-you-keep-state-in-the-lowest-component-that-needs-it)
- [91: How does Preact batch state updates?](#91-how-does-preact-batch-state-updates)
- [92: How do you read a value from a ref after render?](#92-how-do-you-read-a-value-from-a-ref-after-render)
- [93: What is the difference between a ref and state?](#93-what-is-the-difference-between-a-ref-and-state)
- [94: How do you use a ref callback?](#94-how-do-you-use-a-ref-callback)
- [95: What is the purpose of the key prop when a component should reset?](#95-what-is-the-purpose-of-the-key-prop-when-a-component-should-reset)
- [96: How do you pass a DOM event to a custom component?](#96-how-do-you-pass-a-dom-event-to-a-custom-component)
- [97: How do you attach a non-passive scroll listener?](#97-how-do-you-attach-a-non-passive-scroll-listener)
- [98: What is a Preact class component lifecycle method for mounting?](#98-what-is-a-preact-class-component-lifecycle-method-for-mounting)
- [99: What does shouldComponentUpdate do?](#99-what-does-shouldcomponentupdate-do)
- [100: How do you handle async errors in an effect?](#100-how-do-you-handle-async-errors-in-an-effect)

### Advanced Questions (101-150)

- [101: How does Preact turn JSX into a virtual DOM tree?](#101-how-does-preact-turn-jsx-into-a-virtual-dom-tree)
- [102: What is diffing in Preact?](#102-what-is-diffing-in-preact)
- [103: Why does the key matter for the diff algorithm?](#103-why-does-the-key-matter-for-the-diff-algorithm)
- [104: How does Preact store hook state?](#104-how-does-preact-store-hook-state)
- [105: What is the options object in Preact?](#105-what-is-the-options-object-in-preact)
- [106: What does debounceRendering control?](#106-what-does-debouncerendering-control)
- [107: How does a state update trigger a render?](#107-how-does-a-state-update-trigger-a-render)
- [108: How do signals track dependencies?](#108-how-do-signals-track-dependencies)
- [109: What does it mean that computed values are lazy?](#109-what-does-it-mean-that-computed-values-are-lazy)
- [110: How do signals avoid glitches?](#110-how-do-signals-avoid-glitches)
- [111: Why do effects in signals run synchronously by default?](#111-why-do-effects-in-signals-run-synchronously-by-default)
- [112: How does useSignal differ internally from a module-level signal?](#112-how-does-usesignal-differ-internally-from-a-module-level-signal)
- [113: What does Preact do when a component throws during render?](#113-what-does-preact-do-when-a-component-throws-during-render)
- [114: What is the difference between componentDidCatch and getDerivedStateFromError?](#114-what-is-the-difference-between-componentdidcatch-and-getderivedstatefromerror)
- [115: How does Suspense work with lazy components?](#115-how-does-suspense-work-with-lazy-components)
- [116: What changed about refs after a suspended subtree reappears in Preact 11?](#116-what-changed-about-refs-after-a-suspended-subtree-reappears-in-preact-11)
- [117: What changed about custom event names in Preact 11?](#117-what-changed-about-custom-event-names-in-preact-11)
- [118: What changed about DOM nesting validation in Preact 11?](#118-what-changed-about-dom-nesting-validation-in-preact-11)
- [119: What changed about top-level Fragments in Preact 11?](#119-what-changed-about-top-level-fragments-in-preact-11)
- [120: What is a security risk with dangerouslySetInnerHTML and how do you reduce it?](#120-what-is-a-security-risk-with-dangerouslysetinnerhtml-and-how-do-you-reduce-it)
- [121: Why should you not put user input into a href attribute without checking?](#121-why-should-you-not-put-user-input-into-a-href-attribute-without-checking)
- [122: How do you avoid leaking data through Preact SSR?](#122-how-do-you-avoid-leaking-data-through-preact-ssr)
- [123: How does hydration fail, and what does Preact do?](#123-how-does-hydration-fail-and-what-does-preact-do)
- [124: How do you avoid browser-only APIs during SSR?](#124-how-do-you-avoid-browser-only-apis-during-ssr)
- [125: How do you handle memory leaks in Preact components?](#125-how-do-you-handle-memory-leaks-in-preact-components)
- [126: What is stale closure and how do you avoid it in effects?](#126-what-is-stale-closure-and-how-do-you-avoid-it-in-effects)
- [127: How do you profile a slow Preact render?](#127-how-do-you-profile-a-slow-preact-render)
- [128: When can memo make things slower?](#128-when-can-memo-make-things-slower)
- [129: How do you keep the bundle small?](#129-how-do-you-keep-the-bundle-small)
- [130: Why is the Preact core so small?](#130-why-is-the-preact-core-so-small)
- [131: How does preact/compat change the cost of a project?](#131-how-does-preactcompat-change-the-cost-of-a-project)
- [132: What is a synthetic event and does Preact have one?](#132-what-is-a-synthetic-event-and-does-preact-have-one)
- [133: How does onChange behave for checkboxes in Preact?](#133-how-does-onchange-behave-for-checkboxes-in-preact)
- [134: How do you migrate a React 18 app to Preact?](#134-how-do-you-migrate-a-react-18-app-to-preact)
- [135: Does Preact support concurrent rendering?](#135-does-preact-support-concurrent-rendering)
- [136: How do you structure a large Preact app?](#136-how-do-you-structure-a-large-preact-app)
- [137: How do you handle global state in Preact?](#137-how-do-you-handle-global-state-in-preact)
- [138: How do you prevent Context from re-rendering every consumer?](#138-how-do-you-prevent-context-from-re-rendering-every-consumer)
- [139: How do you test async components?](#139-how-do-you-test-async-components)
- [140: How do you test a custom hook?](#140-how-do-you-test-a-custom-hook)
- [141: What are the trade-offs between signals and useState?](#141-what-are-the-trade-offs-between-signals-and-usestate)
- [142: How do you avoid an unbounded effect loop with signals?](#142-how-do-you-avoid-an-unbounded-effect-loop-with-signals)
- [143: How do you debug stale UI with signals?](#143-how-do-you-debug-stale-ui-with-signals)
- [144: What is the difference between signal and computed in terms of writes?](#144-what-is-the-difference-between-signal-and-computed-in-terms-of-writes)
- [145: How do you use signals with a form?](#145-how-do-you-use-signals-with-a-form)
- [146: What is the risk of signals in long-lived modules?](#146-what-is-the-risk-of-signals-in-long-lived-modules)
- [147: How does Preact handle server rendering of signals?](#147-how-does-preact-handle-server-rendering-of-signals)
- [148: What are the most common performance pitfalls in Preact apps?](#148-what-are-the-most-common-performance-pitfalls-in-preact-apps)
- [149: How would you design a Preact app for a page with frequent live updates?](#149-how-would-you-design-a-preact-app-for-a-page-with-frequent-live-updates)
- [150: What would you check first when a Preact app is slow after an upgrade?](#150-what-would-you-check-first-when-a-preact-app-is-slow-after-an-upgrade)

---

# Easy Questions (1-50)

## 1: What is Preact?

Preact is a small JavaScript library for building user interfaces with components. It has the same basic model as React: you write components, they return a virtual DOM tree, and Preact updates the real DOM when state changes. The core library is only a few kilobytes after gzip, which is why it is often picked for apps where page weight matters.

## 2: How is Preact different from React?

Preact keeps the React API shape (components, JSX, hooks), but the core is much smaller and simpler. Some internals differ, such as how events are attached and how the diffing works. Preact does not include every React feature. For React packages that expect the React API, you alias them to `preact/compat`, which fills in the missing pieces.

## 3: How do you install Preact in a new project?

The quickest way is the official starter command, which asks you to pick a template:

```bash
npm init preact my-app
cd my-app
npm install
npm run dev
```

To add Preact to an existing project, install it as a normal dependency with `npm install preact`.

## 4: How do you render a Preact app into the page?

Use the `render` function from the `preact` package. It takes a virtual node and a DOM container.

```jsx
import { render } from "preact";

function App() {
  return <h1>Hello from Preact</h1>;
}

render(<App />, document.getElementById("app"));
```

## 5: What is JSX and does Preact need a build step for it?

JSX is a syntax that looks like HTML inside JavaScript. Browsers cannot read it directly, so a build tool such as Vite, esbuild or Babel turns it into function calls. Preact provides a Vite plugin (`@preact/preset-vite`) that sets this up for you.

## 6: What does the h function do?

`h` creates a virtual DOM node. It takes a tag or component, the props, and the children. JSX compiles to calls like this, so you rarely call `h` yourself.

```js
import { h } from "preact";

const node = h("p", { class: "note" }, "Saved");
```

## 7: What is Fragment used for?

`Fragment` lets a component return several sibling nodes without adding an extra wrapper element to the DOM. The short form is `<>...</>`.

```jsx
import { Fragment } from "preact";

function Row() {
  return (
    <Fragment>
      <td>Name</td>
      <td>Age</td>
    </Fragment>
  );
}
```

## 8: What is a function component?

A function component is a plain function that takes a props object and returns JSX. It is the normal way to write components in Preact today.

```jsx
function Greeting({ name }) {
  return <p>Hello, {name}</p>;
}
```

## 9: What is a class component in Preact?

A class component extends `Component` from `preact`. It has a `render` method and can keep state on `this.state`. Class components still work, but most new code uses function components with hooks.

```jsx
import { Component } from "preact";

class Counter extends Component {
  state = { count: 0 };

  render() {
    return (
      <button onClick={() => this.setState({ count: this.state.count + 1 })}>
        {this.state.count}
      </button>
    );
  }
}
```

## 10: How do you pass data to a component?

You pass data through props, written as attributes in JSX. The component receives them as one object.

```jsx
function Badge(props) {
  return <span class={props.color}>{props.label}</span>;
}

<Badge color="green" label="Active" />;
```

## 11: What are children in Preact?

Children are the content placed between a component's opening and closing tags. The component reads them from `props.children`.

```jsx
function Card({ children }) {
  return <div class="card">{children}</div>;
}

<Card>
  <p>Some text</p>
</Card>;
```

## 12: Does Preact use class or className for CSS classes?

Preact accepts `class`, which matches HTML. The `className` prop also works when your code imports from `preact/compat`, because compat maps it. Using `class` is the simplest choice in a plain Preact project.

## 13: How do you handle events in Preact?

Event props start with `on` and use camelCase names, such as `onClick` or `onInput`. The handler gets the native event object.

```jsx
function Input() {
  return <input onInput={(event) => console.log(event.currentTarget.value)} />;
}
```

## 14: What is the difference between onInput and onChange in Preact?

In Preact, `onChange` on a text input fires on every keystroke, like React does. The native `change` event only fires when the field loses focus. Most code uses `onInput` for text fields so the intent is clear.

## 15: What does useState do?

`useState` adds local state to a function component. It returns the current value and a setter. Calling the setter schedules a re-render.

```jsx
import { useState } from "preact/hooks";

function Counter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

## 16: Where do the hooks come from in Preact?

Hooks such as `useState`, `useEffect` and `useRef` are imported from `preact/hooks`, not from `preact`. This is a common mistake for developers coming from React, where they come from `react`.

## 17: What does useEffect do?

`useEffect` runs a side effect after the component renders. You can return a cleanup function that runs before the next effect or when the component unmounts. The second argument is the dependency list.

```jsx
import { useEffect, useState } from "preact/hooks";

function Title() {
  const [title, setTitle] = useState("");

  useEffect(() => {
    document.title = title;
  }, [title]);

  return <input onInput={(e) => setTitle(e.currentTarget.value)} />;
}
```

## 18: What is the difference between useEffect and useLayoutEffect?

`useEffect` runs after the browser paints. `useLayoutEffect` runs after the DOM has updated but before the browser paints. Use `useLayoutEffect` when you need to measure or change the DOM before the user sees the result.

## 19: What does useRef return?

`useRef` returns an object with a `current` property. The value persists across renders, and changing `current` does not trigger a re-render. It is often used to reach a DOM element.

```jsx
import { useEffect, useRef } from "preact/hooks";

function AutoFocus() {
  const inputRef = useRef(null);

  useEffect(() => {
    inputRef.current.focus();
  }, []);

  return <input ref={inputRef} />;
}
```

## 20: What is the difference between useMemo and useCallback?

`useMemo` caches the result of a calculation. `useCallback` caches a function itself. Both only recompute when their dependencies change. `useCallback(fn, deps)` is the same as `useMemo(() => fn, deps)`.

## 21: What does the key prop do in a list?

The `key` prop gives each item in a list a stable identity. Preact uses keys to match old and new nodes, so it can reuse DOM elements and keep their state when the list changes. Keys should be unique among siblings and should not be array indexes when items can move.

```jsx
function UserList({ users }) {
  return (
    <ul>
      {users.map((user) => (
        <li key={user.id}>{user.name}</li>
      ))}
    </ul>
  );
}
```

## 22: How do you render a list of items?

Use `Array.prototype.map` to turn the data into an array of nodes. Preact renders arrays of nodes directly, so the result of `map` can be placed inside JSX.

## 23: How do you render something only when a condition is true?

Use a logical AND or a ternary expression in JSX. Preact skips `false`, `null` and `undefined` values, so they render nothing.

```jsx
function Notice({ show }) {
  return <div>{show && <p>Saved</p>}</div>;
}
```

## 24: What is the purpose of preact/compat?

`preact/compat` is a layer that makes many React libraries work with Preact. It provides names such as `createElement`, `forwardRef`, `memo`, `lazy` and `Suspense`. You enable it by aliasing the `react` and `react-dom` imports to `preact/compat` in your build tool.

## 25: How do you alias React to preact/compat in Vite?

Add an alias in `vite.config.js`. The `@preact/preset-vite` plugin does this for you, but a manual setup looks like this:

```js
import { defineConfig } from "vite";

export default defineConfig({
  resolve: {
    alias: {
      react: "preact/compat",
      "react-dom": "preact/compat",
    },
  },
});
```

## 26: What is the purpose of the Portal or createPortal in Preact?

`createPortal` renders children into a different DOM node than the one where the component sits. It is useful for modals and tooltips that must appear above other content. It comes from `preact/compat`.

```jsx
import { createPortal } from "preact/compat";

function Modal({ children }) {
  return createPortal(<div class="modal">{children}</div>, document.body);
}
```

## 27: What does useState return when you call the setter with a function?

The setter accepts a function that receives the previous state and returns the next state. This is the safe way to update state based on its old value, especially when several updates happen in a row.

```jsx
setCount((prev) => prev + 1);
```

## 28: What is useReducer used for?

`useReducer` manages state through a reducer function, similar to Redux. It takes a reducer, an initial state and returns the state plus a dispatch function. It suits state with several related fields or complex transitions.

```jsx
import { useReducer } from "preact/hooks";

function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };
    default:
      return state;
  }
}

function Counter() {
  const [state, dispatch] = useReducer(reducer, { count: 0 });
  return (
    <button onClick={() => dispatch({ type: "increment" })}>
      {state.count}
    </button>
  );
}
```

## 29: What is useContext and how is it used?

`useContext` reads the nearest value from a context. The provider is a component created by `createContext`. Components below the provider get the value without receiving it through props.

```jsx
import { createContext } from "preact";
import { useContext } from "preact/hooks";

const ThemeContext = createContext("light");

function Button() {
  const theme = useContext(ThemeContext);
  return <button class={theme}>Save</button>;
}

<ThemeContext.Provider value="dark">
  <Button />
</ThemeContext.Provider>;
```

## 30: What does createContext return?

`createContext(defaultValue)` returns an object with a `Provider` and a `Consumer`. The default value is used when a component has no provider above it.

## 31: What is memo in Preact?

`memo` wraps a function component so it skips re-rendering when its props are shallowly equal to the previous props. It comes from `preact/compat`. It is a performance tool, so use it only when a render is actually slow or the parent re-renders often.

```jsx
import { memo } from "preact/compat";

const Row = memo(function Row({ label }) {
  return <li>{label}</li>;
});
```

## 32: What is forwardRef used for?

`forwardRef` passes a `ref` from the parent through a function component to a DOM element or another ref target inside it. Function components do not receive `ref` as a normal prop, so this is needed to expose inner elements. It comes from `preact/compat`.

```jsx
import { forwardRef } from "preact/compat";

const Input = forwardRef(function Input(props, ref) {
  return <input ref={ref} {...props} />;
});
```

## 33: What is the children prop and how is it different from slots?

Preact does not have named slots. Children are passed as `props.children`. To simulate named slots, pass elements as normal props, such as `header={<h1>Title</h1>}`, and render them where needed.

## 34: How do you spread props onto an element?

Use the spread syntax in JSX. The object's keys become attributes or props on the element. Put explicit props after the spread if you want them to win.

```jsx
function Link(props) {
  return <a {...props} class="link" />;
}
```

## 35: How do you set inline styles in Preact?

Pass an object to the `style` prop. Keys are camelCase, and values are strings or numbers. Numbers for length properties are converted to pixels.

```jsx
<div style={{ backgroundColor: "teal", marginTop: 8 }} />
```

## 36: What is the difference between a controlled and an uncontrolled input?

A controlled input takes its value from state and updates it on each `onInput`. An uncontrolled input keeps its value in the DOM, and you read it with a ref when needed.

```jsx
function Controlled() {
  const [text, setText] = useState("");
  return <input value={text} onInput={(e) => setText(e.currentTarget.value)} />;
}
```

## 37: What is the dangerouslySetInnerHTML prop?

It sets the inner HTML of an element from a string. It skips Preact's escaping, so it can open the door to cross-site scripting if the string comes from users. Sanitize the input first.

```jsx
<div dangerouslySetInnerHTML={{ __html: "<em>Safe text</em>" }} />
```

## 38: What is a key warning, and why does Preact not use the index as a key?

Using the array index as a key works for static lists, but when items are added, removed or reordered, the wrong DOM nodes keep their state. Use a stable id from the data instead.

## 39: How does Preact handle conditional rendering with null?

Returning `null` from a component renders nothing. Preact also skips `null`, `undefined` and booleans placed in JSX, so they do not create any DOM node.

## 40: What is the purpose of the useId hook?

`useId` creates an id that is unique for each component instance and stable between server and client render. It is useful for linking labels and inputs with `htmlFor` and `id`. It comes from `preact/hooks`.

```jsx
import { useId } from "preact/hooks";

function Field() {
  const id = useId();
  return (
    <>
      <label for={id}>Name</label>
      <input id={id} />
    </>
  );
}
```

## 41: What is the difference between for and htmlFor in Preact?

Preact uses the HTML attribute names directly, so you write `for` on a label. With `preact/compat`, `htmlFor` is also accepted because compat maps it to `for`.

## 42: How do you run code only once when a component mounts?

Use `useEffect` with an empty dependency array. It runs after the first render and does not run again on later renders.

```jsx
useEffect(() => {
  console.log("mounted");
}, []);
```

## 43: How do you clean up a timer or subscription?

Return a function from the effect. Preact calls it before the effect runs again and when the component unmounts.

```jsx
useEffect(() => {
  const id = setInterval(() => console.log("tick"), 1000);
  return () => clearInterval(id);
}, []);
```

## 44: What does the dependency array in useEffect do?

It lists the values the effect uses. The effect runs again only when one of these values changes, compared with `Object.is`. An empty array means the effect runs once. Leaving the array out means it runs after every render.

## 45: What is the difference between useCallback and a plain function inside a component?

A plain function is created again on every render, so its identity changes. `useCallback` keeps the same function until its dependencies change. This matters when you pass the function to a memoized child.

## 46: What does useImperativeHandle do?

It customizes the value that a parent gets through a ref when it is used with `forwardRef`. It lets you expose a small set of methods instead of the whole DOM node. Use it sparingly.

```jsx
import { forwardRef, useImperativeHandle, useRef } from "preact/compat";

const Search = forwardRef(function Search(props, ref) {
  const inputRef = useRef(null);
  useImperativeHandle(ref, () => ({
    focus: () => inputRef.current.focus(),
  }));
  return <input ref={inputRef} />;
});
```

## 47: How do you fetch data in a Preact component?

Start the request inside `useEffect`, store the result with `useState`, and handle loading and error states. Clean up or ignore stale responses if the inputs can change.

```jsx
function Users() {
  const [users, setUsers] = useState([]);

  useEffect(() => {
    fetch("/api/users")
      .then((res) => res.json())
      .then(setUsers);
  }, []);

  return (
    <ul>
      {users.map((u) => (
        <li key={u.id}>{u.name}</li>
      ))}
    </ul>
  );
}
```

## 48: What is the Preact devtools extension used for?

It is a browser extension that shows the component tree, props, hooks state and signals in the page. It helps debug rendering problems.

## 49: How do you install the Preact Signals package?

Install `@preact/signals`. It works with Preact, and it also provides the core `signal`, `computed` and `effect` functions.

```bash
npm install @preact/signals
```

## 50: What is a signal in Preact Signals?

A signal is a box that holds a value. You read it with `.value`, and you write to it with `.value =`. Components and effects that read the value update automatically when it changes.

```jsx
import { signal } from "@preact/signals";

const count = signal(0);
count.value++;
```

# Moderate Questions (51-100)

## 51: How do you create a signal inside a component?

Use `useSignal` from `@preact/signals`. It creates the signal once for the component instance, so the value survives re-renders.

```jsx
import { useSignal } from "@preact/signals";

function Counter() {
  const count = useSignal(0);
  return <button onClick={() => count.value++}>{count}</button>;
}
```

## 52: What is useComputed and when do you use it?

`useComputed` takes a function that reads other signals and returns a derived value. It recalculates only when the signals it reads change, and it is cached between reads. Use it for values derived from state, not for copies of state.

```jsx
import { useSignal, useComputed } from "@preact/signals";

function Price() {
  const qty = useSignal(2);
  const total = useComputed(() => qty.value * 10);
  return <p>Total: {total}</p>;
}
```

## 53: What does useSignalEffect do?

`useSignalEffect` runs a function when the signals it reads change. It runs as a side effect, and it can return a cleanup function. It is the signal version of `useEffect` without a dependency array.

## 54: What is the difference between reading count.value and passing count into JSX?

Reading `count.value` in the component body subscribes the whole component, so it re-renders when the value changes. Passing `count` itself as a text child lets Preact update only that DOM text node, and the component does not re-render.

## 55: What does peek do on a signal?

`peek()` reads the current value without subscribing to it. Use it inside an effect or computed when you need a value but do not want changes to it to trigger a run.

## 56: What do effect and computed do outside components?

`signal`, `computed` and `effect` from `@preact/signals-core` work anywhere in your code, not only in components. `effect(fn)` runs `fn` now and again on each change, and it returns a function that stops the effect.

```js
import { signal, computed, effect } from "@preact/signals";

const first = signal("Ada");
const last = signal("Lovelace");
const full = computed(() => `${first.value} ${last.value}`);

const dispose = effect(() => console.log(full.value));
dispose();
```

## 57: What does batch do in Preact Signals?

`batch(fn)` groups several signal writes so effects and components see only the final state once. It avoids extra runs when you update many signals together.

## 58: What does untracked do?

`untracked(fn)` runs a function without subscribing to the signals it reads. It is useful inside an effect or computed when one read should not cause a re-run.

## 59: How do you use Show and For from the signals utilities?

`@preact/signals/utils` provides `Show` and `For` components. `Show` takes a `when` value and renders children or a `fallback`. `For` renders a list from an `each` value. These components keep updates targeted to the changed signal.

## 60: Can you pass a signal as a prop to a child component?

Yes. Pass the signal object itself. The child reads `.value` and subscribes on its own, so the parent does not need to re-render when the value changes.

## 61: Can signals replace Context?

Signals can share state across a tree when you export a module-level signal, but that state is global, not scoped to a subtree. For values that differ per subtree, such as a theme for one section of the page, Context is still the better fit.

## 62: What is the main difference between a signal and useState?

`useState` stores a value in a component and re-renders that component when it changes. A signal is a standalone object that can be read anywhere, and only the code that reads `.value` reacts to it. Signals reduce re-renders, but they add a new mental model.

## 63: What is a common mistake with signals in Preact?

Developers often write `count.value` in a parent and pass the result down, which makes the parent re-render. Passing the signal or using it in JSX text avoids that. Another mistake is mutating an object held in a signal without assigning a new value, so no update happens.

## 64: How do you update an array stored in a signal?

Assign a new array. Mutating with `push` does not notify subscribers because the signal's value object is the same.

```js
const items = signal([]);
items.value = [...items.value, "new item"];
```

## 65: How do you create a custom hook?

A custom hook is a function whose name starts with `use` and that calls other hooks. It lets you share stateful logic between components.

```jsx
import { useEffect, useState } from "preact/hooks";

function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth);
  useEffect(() => {
    const onResize = () => setWidth(window.innerWidth);
    window.addEventListener("resize", onResize);
    return () => window.removeEventListener("resize", onResize);
  }, []);
  return width;
}
```

## 66: What are the rules of hooks?

Call hooks only at the top level of a component or custom hook. Do not call them inside loops, conditions or nested functions. Preact relies on the call order to match hook state to each render.

## 67: What is the difference between useMemo and memo?

`useMemo` caches a value inside one component. `memo` wraps a whole component so it skips renders when props stay the same. They solve different problems.

## 68: When is useLayoutEffect a better choice than useEffect?

Use `useLayoutEffect` when you must read layout, such as an element size, and change the DOM before the browser paints. Otherwise the user may see a flicker.

## 69: What does useDebugValue do?

`useDebugValue` shows a label for a custom hook in devtools. It has no effect on the app's behavior.

## 70: How does useErrorBoundary work?

`useErrorBoundary` from `preact/hooks` lets a component catch errors from its children. It returns an array with the error and a function that clears it. The component can then render a fallback for the error.

```jsx
import { useErrorBoundary } from "preact/hooks";

function Boundary({ children }) {
  const [error, resetError] = useErrorBoundary();
  if (error) {
    return <button onClick={resetError}>Try again</button>;
  }
  return children;
}
```

## 71: How do you build an error boundary with a class component?

Define `componentDidCatch(error)` on a class component. Preact calls it when a child throws. Set a state flag inside it to show a fallback UI.

```jsx
class ErrorBoundary extends Component {
  state = { failed: false };

  componentDidCatch() {
    this.setState({ failed: true });
  }

  render() {
    return this.state.failed ? (
      <p>Something went wrong</p>
    ) : (
      this.props.children
    );
  }
}
```

## 72: How do you lazy load a component?

Use `lazy` from `preact/compat` with a dynamic `import()`. Wrap the lazy component in `Suspense` to show a fallback while the code loads.

```jsx
import { lazy, Suspense } from "preact/compat";

const Chart = lazy(() => import("./Chart.jsx"));

function Page() {
  return (
    <Suspense fallback={<p>Loading...</p>}>
      <Chart />
    </Suspense>
  );
}
```

## 73: Does lazy need a default export?

Yes. The dynamic import must resolve to a module with a default export that is a component.

## 74: What is Suspense used for in Preact?

`Suspense` shows a fallback while a child that is still loading is not ready. In Preact it works with `lazy` components and, through compat, with other suspending children.

## 75: What is preact-iso?

`preact-iso` is a small companion library with a router, lazy loading helpers and a prerender helper. The official docs recommend it for simple client routing without a large framework.

## 76: How do you define routes with preact-iso?

Use the `Router` and `Route` components from `preact-iso/router`. Each `Route` has a `path` and a `component`.

```jsx
import { Router, Route } from "preact-iso/router";

function App() {
  return (
    <Router>
      <Home path="/" />
      <About path="/about" />
    </Router>
  );
}
```

## 77: How do you read URL parameters in preact-iso?

The router passes matched values as props to the route's component. For a path such as `/users/:id`, the component gets an `id` prop.

## 78: How do you navigate programmatically with preact-iso?

Import `route` from `preact-iso/router` and call it with a path, such as `route('/about')`.

## 79: How do you render Preact on the server?

Use `preact-render-to-string`. It turns a Preact tree into an HTML string. Hydrate the same markup on the client with `hydrate` from `preact`.

```jsx
import { renderToString } from "preact-render-to-string";

const html = renderToString(<App />);
```

## 80: What does hydrate do?

`hydrate(vnode, container)` attaches Preact to HTML that already exists in the container. It reuses the DOM nodes instead of rebuilding them, so the markup must match what the component renders.

## 81: How do you test Preact components?

Use `@testing-library/preact` with a test runner such as Vitest or Jest. Render the component, query it like a user would, and assert on the result.

```jsx
import { render, screen } from "@testing-library/preact";
import { expect, test } from "vitest";

test("shows a greeting", () => {
  render(<p>Hello</p>);
  expect(screen.getByText("Hello")).toBeTruthy();
});
```

## 82: What is preact/test-utils used for?

It provides `act`, which flushes pending updates and effects so tests can check the result. Testing Library usually handles this for you.

## 83: How do you use Vite with Preact?

Install `@preact/preset-vite` and add it to `vite.config.js`. The preset sets up JSX and the React to Preact alias when needed.

```js
import { defineConfig } from "vite";
import preact from "@preact/preset-vite";

export default defineConfig({
  plugins: [preact()],
});
```

## 84: How do you configure JSX for Preact without Vite?

Set the JSX runtime in your build tool to `preact`. For esbuild, use `jsx: 'automatic'` with `jsxImportSource: 'preact'`. This lets you write JSX without importing `h` in each file.

## 85: What is the difference between preact and preact/compat imports?

`preact` is the core API. `preact/compat` adds React-compatible names, such as `memo`, `forwardRef`, `lazy`, `Suspense` and `createPortal`. Use `preact` in new code and compat when a library needs React names.

## 86: What is a common library problem when moving from React to Preact?

Some libraries import internals from `react-dom` or use React features Preact does not support. Alias `react` and `react-dom` to `preact/compat`, then test the library's main features.

## 87: How do you use a React library with Preact?

Alias `react` and `react-dom` to `preact/compat` in your build tool, as shown earlier. Most UI libraries then run without code changes, but check each library's release notes.

## 88: How do you handle form submission in Preact?

Use `onSubmit` on the form, call `event.preventDefault()`, and read the values from state or the form data.

```jsx
function SignUp() {
  const onSubmit = (event) => {
    event.preventDefault();
    const data = new FormData(event.currentTarget);
    console.log(data.get("email"));
  };

  return (
    <form onSubmit={onSubmit}>
      <input name="email" />
      <button>Send</button>
    </form>
  );
}
```

## 89: How do you cancel a fetch when a component unmounts?

Create an `AbortController`, pass its `signal` to `fetch`, and call `abort()` in the effect cleanup.

```jsx
useEffect(() => {
  const controller = new AbortController();
  fetch("/api/items", { signal: controller.signal });
  return () => controller.abort();
}, []);
```

## 90: How do you keep state in the lowest component that needs it?

Move state down to the smallest component that reads it. This limits how much re-renders when the state changes and keeps the code simpler. Lift state up only when two siblings need the same value.

## 91: How does Preact batch state updates?

Preact queues re-renders and runs them asynchronously in batches. Several state updates in one event handler cause one render. You rarely need to batch by hand.

## 92: How do you read a value from a ref after render?

Read `ref.current` inside an effect or an event handler. Reading it during render can give you `null` or an old value, because the DOM may not exist yet.

## 93: What is the difference between a ref and state?

A ref holds a value that persists between renders and does not trigger a re-render when it changes. State triggers a re-render when it changes. Use refs for DOM nodes, timers and values that should not drive the UI.

## 94: How do you use a ref callback?

Pass a function to `ref`. Preact calls it with the element when it mounts and with `null` when it unmounts.

```jsx
<div ref={(el) => console.log("mounted node", el)} />
```

## 95: What is the purpose of the key prop when a component should reset?

Changing the `key` of a component makes Preact unmount the old instance and mount a new one. This resets its state, which is useful for a form that should start fresh for another item.

## 96: How do you pass a DOM event to a custom component?

Pass a function prop, such as `onSelect`, and call it from the child with the data you need. Native events do not bubble from a custom component's props unless the child passes them down to a DOM element.

## 97: How do you attach a non-passive scroll listener?

Use `addEventListener` inside an effect and pass `{ passive: false }` if you need to call `preventDefault`. Remove the listener in the cleanup.

## 98: What is a Preact class component lifecycle method for mounting?

`componentDidMount` runs after the first render. The hook equivalent is `useEffect` with an empty dependency array.

## 99: What does shouldComponentUpdate do?

It runs before a class component re-renders and returns `true` or `false`. Returning `false` skips the render. `PureComponent` from `preact/compat` does a shallow comparison for you.

## 100: How do you handle async errors in an effect?

Errors thrown in promises or async callbacks are not caught by error boundaries. Catch them inside the async function and store the error in state.

```jsx
useEffect(() => {
  fetch("/api/data")
    .then((res) => res.json())
    .then(setData)
    .catch(setError);
}, []);
```

# Advanced Questions (101-150)

## 101: How does Preact turn JSX into a virtual DOM tree?

JSX compiles to calls to `h` or to the JSX runtime's `jsx` function. Each call creates a plain object called a vnode with a type, props, key and children. Preact keeps the previous vnode tree and compares it with the new one during diffing, then applies only the changes to the real DOM.

## 102: What is diffing in Preact?

Diffing compares the old and new vnode trees. For each node, Preact checks the type and key. If they match, it reuses the DOM node and updates changed props and children. If they do not match, it removes the old node and creates a new one. This is what keeps re-renders cheap.

## 103: Why does the key matter for the diff algorithm?

Without keys, Preact matches children by position. With keys, it matches them by identity, so it can move a node instead of recreating it. Stable keys reduce DOM work and keep component state attached to the correct item.

## 104: How does Preact store hook state?

Each component instance keeps an internal list of hook entries. `useState`, `useRef` and the other hooks read and write their slot by call order. This is why hooks must be called in the same order on every render.

## 105: What is the options object in Preact?

`options` is an internal object that Preact uses to expose hooks into its renderer. Libraries such as the signals package and the devtools use it to run code during rendering, diffing and unmounting. It is an advanced extension point, so application code rarely touches it.

## 106: What does debounceRendering control?

It is a function on `options` that schedules re-renders. By default, Preact uses a microtask-like scheduler. Overriding it changes when batched updates run, for example to group them into a timer. Change it only with a clear reason.

## 107: How does a state update trigger a render?

Calling a state setter marks the component as dirty and adds it to a render queue. Preact processes the queue asynchronously. Each dirty component renders once, even when several setters were called in one event.

## 108: How do signals track dependencies?

When a `computed` or `effect` runs, the signal library records every signal read during that run. Each signal keeps a list of subscribers. When a signal changes, it notifies the subscribers, and they check whether they really need to run.

## 109: What does it mean that computed values are lazy?

A `computed` does not run when its dependencies change. It marks itself as stale. The function only runs again when something reads `.value`. This avoids work for values that nobody uses.

## 110: How do signals avoid glitches?

A glitch is when a derived value is computed from a mix of old and new inputs. The signal library tracks versions and recomputes derived values in a consistent order, so a computed or effect sees a consistent set of values.

## 111: Why do effects in signals run synchronously by default?

An `effect` runs as soon as a dependency changes, unless you wrap writes in `batch`. This keeps the effect in step with the signal, while batching groups several writes into a single run.

## 112: How does useSignal differ internally from a module-level signal?

`useSignal` creates the signal once per component instance and stores it in the hook slot. A module-level signal is created once for the whole module and shared by every component that imports it.

## 113: What does Preact do when a component throws during render?

Preact looks for the nearest error boundary. If one exists, it unmounts the subtree below it and calls the boundary's error handler. If none exists, the error is thrown out of the render, and the app may stop rendering.

## 114: What is the difference between componentDidCatch and getDerivedStateFromError?

`componentDidCatch` runs after the error and is useful for side effects such as logging. `getDerivedStateFromError` is a static method that returns new state during render, so the fallback shows on the same render pass. Use the static method when you only need to switch to a fallback UI.

## 115: How does Suspense work with lazy components?

When a lazy component is rendered before its module loads, it throws a promise. The nearest Suspense boundary catches it, shows its fallback, and renders the child again after the promise resolves.

## 116: What changed about refs after a suspended subtree reappears in Preact 11?

According to the Preact 11.0.0 release notes, refs are re-attached when a suspended subtree is revealed again. Code that relied on refs being missing during suspense may need a check.

## 117: What changed about custom event names in Preact 11?

The Preact 11.0.0 release notes say camelCase custom event names keep their casing. Check listeners whose names depend on the old lowercasing behavior.

## 118: What changed about DOM nesting validation in Preact 11?

The Preact 11.0.0 release notes say the nesting validation stops at portal boundaries. Elements rendered through a portal are checked against their new container, not the place where the JSX sits.

## 119: What changed about top-level Fragments in Preact 11?

The release notes say `cloneNode` is removed for top-level Fragments, which is a performance change. Code should not depend on the Fragment being cloned.

## 120: What is a security risk with dangerouslySetInnerHTML and how do you reduce it?

It injects raw HTML, so any script from user input can run. Reduce the risk by sanitizing the HTML with a library such as DOMPurify before passing it in, and by avoiding it when plain text or JSX works.

## 121: Why should you not put user input into a href attribute without checking?

A value like `javascript:` in an href can run script when clicked. Check that the URL starts with `https:` or a known relative path before rendering it.

## 122: How do you avoid leaking data through Preact SSR?

Do not serialize secrets into the initial HTML. Pass only the data the client needs, and escape values in the string you send. preact-render-to-string escapes text content for you, but raw HTML props bypass this.

## 123: How does hydration fail, and what does Preact do?

Hydration fails when the server HTML and the client render differ, for example because of time, random ids or browser-only values. The result is a mismatch that can leave the page in an inconsistent state. Keep the first client render identical to the server output and update browser-only values in an effect.

## 124: How do you avoid browser-only APIs during SSR?

Check for `window` or `document` inside an effect, not in the render body. Effects do not run on the server, so this keeps the render safe to run on both sides.

## 125: How do you handle memory leaks in Preact components?

Clean up everything an effect starts, such as timers, event listeners, subscriptions and in-flight requests. Use `AbortController` for fetches. Forgotten cleanup is the most common cause of leaks.

## 126: What is stale closure and how do you avoid it in effects?

A stale closure is a callback that captures old values from an earlier render. Add every value the effect reads to its dependency list, or read the latest value from a ref.

## 127: How do you profile a slow Preact render?

Use the browser performance panel or the Preact devtools. Find components that re-render too often, then add `memo`, move state lower, or split the tree. Measure after each change, because `memo` has a cost too.

## 128: When can memo make things slower?

When props change on almost every render, the shallow comparison runs for nothing. `memo` also adds a check per render. Use it only where profiling shows a real gain.

## 129: How do you keep the bundle small?

Import only what you use, such as `preact/hooks` and `preact/compat` only where needed. Split routes with `lazy`. Avoid large UI libraries for small tasks. Check the output with a bundle analyzer.

## 130: Why is the Preact core so small?

The core focuses on the virtual DOM, diffing, hooks and the render queue. Large features, such as full React compatibility, live in separate modules, which are imported only when used.

## 131: How does preact/compat change the cost of a project?

Compat adds code for React names and behaviors. Importing it everywhere increases the bundle. Alias it only for the packages that need it, or keep it in one place.

## 132: What is a synthetic event and does Preact have one?

React uses a synthetic event system that wraps native events. Preact attaches listeners directly to DOM nodes and passes the native event object. Code that reads React specific event fields may need changes when using compat.

## 133: How does onChange behave for checkboxes in Preact?

For checkboxes, `onChange` fires when the checked state changes. Read `event.currentTarget.checked` in the handler and store that value in state.

## 134: How do you migrate a React 18 app to Preact?

Alias `react` and `react-dom` to `preact/compat`, switch the JSX import source if needed, then test each dependency. Replace React-only internals and check features like concurrent rendering, which Preact does not support in the same way.

## 135: Does Preact support concurrent rendering?

No. Preact does not implement React's concurrent rendering or time slicing. Its rendering is simpler and synchronous within each batch, which is part of why it is smaller.

## 136: How do you structure a large Preact app?

Group code by feature, keep state close to where it is used, put shared state in signals or context, and keep API calls in small modules. Lazy load each route. Write tests at the component and user flow level.

## 137: How do you handle global state in Preact?

Use module-level signals for simple shared state. For larger apps, a store with explicit actions or a library such as Zustand works with Preact through compat or its own bindings. Avoid putting everything in one context value, because every consumer re-renders when that value changes.

## 138: How do you prevent Context from re-rendering every consumer?

Split the context into smaller contexts, or memoize the provider value with `useMemo` so the object only changes when its contents change.

```jsx
const value = useMemo(() => ({ user, setUser }), [user]);
```

## 139: How do you test async components?

Mock the network layer, render the component, and wait for the expected text with an async query such as `findByText` from Testing Library. Make sure pending promises finish before the test ends.

## 140: How do you test a custom hook?

Render it inside a small test component, then assert on the values it returns. Testing Library's `renderHook` works with Preact when the package provides it.

## 141: What are the trade-offs between signals and useState?

Signals give fine-grained updates and can be shared outside components, but they add an extra API to learn and can make data flow harder to trace. `useState` is simpler to reason about for local state and works well with the rest of the hooks ecosystem.

## 142: How do you avoid an unbounded effect loop with signals?

Do not write to a signal inside an effect that reads the same signal without a guard. Compare the new value with the old value first, or move the write out of the effect.

## 143: How do you debug stale UI with signals?

Check that the component reads `.value` where it should, and that no code copies the value into a plain variable outside the render. Use `peek` only where you intend to skip subscriptions.

## 144: What is the difference between signal and computed in terms of writes?

A `signal` can be written to, using `.value =`. A `computed` is read-only. Writing to a computed throws an error.

## 145: How do you use signals with a form?

Keep each field in a signal, use `.value` in the input's `onInput`, and use a `computed` to derive validity. This keeps validation close to the data without a separate form library.

## 146: What is the risk of signals in long-lived modules?

Module-level signals keep their value for the life of the app. In tests or SSR, that value can leak between requests or tests. Create signals inside a factory or reset them between runs.

## 147: How does Preact handle server rendering of signals?

On the server, `preact-render-to-string` reads the signal values during render. Make sure that module-level signals do not hold per-user data, because one server process serves many users.

## 148: What are the most common performance pitfalls in Preact apps?

Creating new objects or functions on each render and passing them to memoized children, rendering long lists without keys, storing derived data in state, and running expensive work inside render instead of in `useMemo` or a computed.

## 149: How would you design a Preact app for a page with frequent live updates?

Keep the update source in signals so only the text nodes that show the value change. Use `For` for lists and keys based on ids. Batch updates that come in bursts. Measure with the devtools before adding more optimizations.

## 150: What would you check first when a Preact app is slow after an upgrade?

Check the bundle size and whether compat is now loaded in more places. Confirm that memoized props are stable, the lazy routes still split, and the Preact 11 release notes do not change any behavior your app depends on, such as event names or refs in suspense.
