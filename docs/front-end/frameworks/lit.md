# Lit Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about Lit: 50 easy, 50 moderate and 50 advanced. The answers target Lit 3.x (the `lit` package, latest stable 3.3.x) and the official `@lit/*` packages. Where a feature is still in Lit Labs, such as server-side rendering and signals, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Lit?](#1-what-is-lit)
- [2: What is the difference between Lit and a web component?](#2-what-is-the-difference-between-lit-and-a-web-component)
- [3: How do you install Lit?](#3-how-do-you-install-lit)
- [4: What does a minimal Lit component look like?](#4-what-does-a-minimal-lit-component-look-like)
- [5: What is LitElement?](#5-what-is-litelement)
- [6: What does the render method do?](#6-what-does-the-render-method-do)
- [7: What is the html tag function?](#7-what-is-the-html-tag-function)
- [8: How do you add data to a Lit template?](#8-how-do-you-add-data-to-a-lit-template)
- [9: What are the different binding types in Lit templates?](#9-what-are-the-different-binding-types-in-lit-templates)
- [10: What is a property binding and how does it differ from an attribute binding?](#10-what-is-a-property-binding-and-how-does-it-differ-from-an-attribute-binding)
- [11: How do you listen to events in a Lit template?](#11-how-do-you-listen-to-events-in-a-lit-template)
- [12: What is a reactive property?](#12-what-is-a-reactive-property)
- [13: How do you declare a reactive property with decorators?](#13-how-do-you-declare-a-reactive-property-with-decorators)
- [14: How do you declare a reactive property without decorators?](#14-how-do-you-declare-a-reactive-property-without-decorators)
- [15: What is the state decorator?](#15-what-is-the-state-decorator)
- [16: What is the difference between @property and @state?](#16-what-is-the-difference-between-property-and-state)
- [17: How does a Lit property map to an HTML attribute?](#17-how-does-a-lit-property-map-to-an-html-attribute)
- [18: What is the reflect option?](#18-what-is-the-reflect-option)
- [19: What does the type option do on a property?](#19-what-does-the-type-option-do-on-a-property)
- [20: What is the shadow DOM in a Lit component?](#20-what-is-the-shadow-dom-in-a-lit-component)
- [21: How do you style a Lit component?](#21-how-do-you-style-a-lit-component)
- [22: What does the :host selector do in Lit styles?](#22-what-does-the-host-selector-do-in-lit-styles)
- [23: What is the css tag?](#23-what-is-the-css-tag)
- [24: How do you render a list of items in Lit?](#24-how-do-you-render-a-list-of-items-in-lit)
- [25: What is the repeat directive?](#25-what-is-the-repeat-directive)
- [26: How do you render something conditionally in Lit?](#26-how-do-you-render-something-conditionally-in-lit)
- [27: What is the nothing value in Lit?](#27-what-is-the-nothing-value-in-lit)
- [28: What is the difference between html and svg template tags?](#28-what-is-the-difference-between-html-and-svg-template-tags)
- [29: What is the unsafeHTML directive?](#29-what-is-the-unsafehtml-directive)
- [30: How do you add a class or style dynamically?](#30-how-do-you-add-a-class-or-style-dynamically)
- [31: What is the lifecycle of a Lit component?](#31-what-is-the-lifecycle-of-a-lit-component)
- [32: What is the willUpdate method?](#32-what-is-the-willupdate-method)
- [33: What is the firstUpdated method?](#33-what-is-the-firstupdated-method)
- [34: What is the updated method?](#34-what-is-the-updated-method)
- [35: What is changedProperties?](#35-what-is-changedproperties)
- [36: What is the updateComplete promise?](#36-what-is-the-updatecomplete-promise)
- [37: How do you trigger a re-render manually?](#37-how-do-you-trigger-a-re-render-manually)
- [38: Do Lit properties update when you change an object's inner value?](#38-do-lit-properties-update-when-you-change-an-objects-inner-value)
- [39: What is the custom element name rule?](#39-what-is-the-custom-element-name-rule)
- [40: How do you register a Lit component?](#40-how-do-you-register-a-lit-component)
- [41: How do you use a Lit component in plain HTML?](#41-how-do-you-use-a-lit-component-in-plain-html)
- [42: How do you pass data to a Lit component from a parent?](#42-how-do-you-pass-data-to-a-lit-component-from-a-parent)
- [43: How does a child tell its parent that something happened?](#43-how-does-a-child-tell-its-parent-that-something-happened)
- [44: What is slot in a Lit component?](#44-what-is-slot-in-a-lit-component)
- [45: How do you use a named slot?](#45-how-do-you-use-a-named-slot)
- [46: What is light DOM in a Lit component?](#46-what-is-light-dom-in-a-lit-component)
- [47: How do you style slotted content?](#47-how-do-you-style-slotted-content)
- [48: What is the ::part pseudo-element?](#48-what-is-the-part-pseudo-element)
- [49: Can a Lit component use the light DOM instead of shadow DOM?](#49-can-a-lit-component-use-the-light-dom-instead-of-shadow-dom)
- [50: What are the main Lit packages I should know about?](#50-what-are-the-main-lit-packages-i-should-know-about)

### Moderate Questions (51-100)

- [51: How do you handle an event with a method that needs this?](#51-how-do-you-handle-an-event-with-a-method-that-needs-this)
- [52: How do you pass options to an event listener in a Lit template?](#52-how-do-you-pass-options-to-an-event-listener-in-a-lit-template)
- [53: How do you read a value from an input in Lit?](#53-how-do-you-read-a-value-from-an-input-in-lit)
- [54: What does the query decorator do?](#54-what-does-the-query-decorator-do)
- [55: What does the queryAssignedElements decorator do?](#55-what-does-the-queryassignedelements-decorator-do)
- [56: How do you wait for a child component to render?](#56-how-do-you-wait-for-a-child-component-to-render)
- [57: What is the @lit/context package?](#57-what-is-the-litcontext-package)
- [58: How do you create and provide a context in Lit?](#58-how-do-you-create-and-provide-a-context-in-lit)
- [59: How do you consume a context in a child component?](#59-how-do-you-consume-a-context-in-a-child-component)
- [60: Why does a context consumer need a context key?](#60-why-does-a-context-consumer-need-a-context-key)
- [61: What is a reactive controller in Lit?](#61-what-is-a-reactive-controller-in-lit)
- [62: What methods does a reactive controller have?](#62-what-methods-does-a-reactive-controller-have)
- [63: How do you write a simple reactive controller?](#63-how-do-you-write-a-simple-reactive-controller)
- [64: Why should a controller clean up in hostDisconnected?](#64-why-should-a-controller-clean-up-in-hostdisconnected)
- [65: What is hostUpdate and when does it run?](#65-what-is-hostupdate-and-when-does-it-run)
- [66: What is the @lit/task package?](#66-what-is-the-littask-package)
- [67: How do you load data with the Task controller?](#67-how-do-you-load-data-with-the-task-controller)
- [68: Why does the Task pass an AbortSignal?](#68-why-does-the-task-pass-an-abortsignal)
- [69: What does the args function do in Task?](#69-what-does-the-args-function-do-in-task)
- [70: What are the status values of a Task?](#70-what-are-the-status-values-of-a-task)
- [71: How do you render a Task result?](#71-how-do-you-render-a-task-result)
- [72: How do you run a Task manually?](#72-how-do-you-run-a-task-manually)
- [73: How do you share state between components in Lit besides context?](#73-how-do-you-share-state-between-components-in-lit-besides-context)
- [74: How do you use a Lit component inside React, Vue or Angular?](#74-how-do-you-use-a-lit-component-inside-react-vue-or-angular)
- [75: How do you tell a Lit component that the framework passes a complex object?](#75-how-do-you-tell-a-lit-component-that-the-framework-passes-a-complex-object)
- [76: How do you use a Lit component with TypeScript types for its events?](#76-how-do-you-use-a-lit-component-with-typescript-types-for-its-events)
- [77: What TypeScript settings does a Lit project usually need?](#77-what-typescript-settings-does-a-lit-project-usually-need)
- [78: What is the lit-analyzer tool?](#78-what-is-the-lit-analyzer-tool)
- [79: How do you test a Lit component?](#79-how-do-you-test-a-lit-component)
- [80: Why do Lit tests await updateComplete?](#80-why-do-lit-tests-await-updatecomplete)
- [81: How do you check the shadow DOM in a test?](#81-how-do-you-check-the-shadow-dom-in-a-test)
- [82: What does the shadowRootOptions static field do?](#82-what-does-the-shadowrootoptions-static-field-do)
- [83: How do you make a Lit component accessible?](#83-how-do-you-make-a-lit-component-accessible)
- [84: What does delegatesFocus do?](#84-what-does-delegatesfocus-do)
- [85: How do you handle form participation in Lit?](#85-how-do-you-handle-form-participation-in-lit)
- [86: How do you run code only once when the component connects?](#86-how-do-you-run-code-only-once-when-the-component-connects)
- [87: What happens if you forget to call super.connectedCallback?](#87-what-happens-if-you-forget-to-call-superconnectedcallback)
- [88: How do you debounce a property update in Lit?](#88-how-do-you-debounce-a-property-update-in-lit)
- [89: How do you use a third-party library inside a Lit component?](#89-how-do-you-use-a-third-party-library-inside-a-lit-component)
- [90: What is the renderRoot property?](#90-what-is-the-renderroot-property)
- [91: What is the cache directive?](#91-what-is-the-cache-directive)
- [92: What is the guard directive?](#92-what-is-the-guard-directive)
- [93: What is the ifDefined directive?](#93-what-is-the-ifdefined-directive)
- [94: What is the keyed directive?](#94-what-is-the-keyed-directive)
- [95: What is the until directive?](#95-what-is-the-until-directive)
- [96: How do you pass a function that calls a method on the parent component?](#96-how-do-you-pass-a-function-that-calls-a-method-on-the-parent-component)
- [97: How do you avoid unnecessary re-renders in a large list?](#97-how-do-you-avoid-unnecessary-re-renders-in-a-large-list)
- [98: What is the difference between requestUpdate and a property set?](#98-what-is-the-difference-between-requestupdate-and-a-property-set)
- [99: What is the hasChanged option?](#99-what-is-the-haschanged-option)
- [100: How do you make a Lit component work with server-side rendering?](#100-how-do-you-make-a-lit-component-work-with-server-side-rendering)

### Advanced Questions (101-150)

- [101: How does Lit render a template so quickly?](#101-how-does-lit-render-a-template-so-quickly)
- [102: What are parts in Lit?](#102-what-are-parts-in-lit)
- [103: Why does Lit compare a template by its strings instead of the whole result?](#103-why-does-lit-compare-a-template-by-its-strings-instead-of-the-whole-result)
- [104: What is the ReactiveElement base class?](#104-what-is-the-reactiveelement-base-class)
- [105: How does Lit turn decorated properties into accessors?](#105-how-does-lit-turn-decorated-properties-into-accessors)
- [106: What is the purpose of noAccessor?](#106-what-is-the-purpose-of-noaccessor)
- [107: What is the cost of many reactive properties?](#107-what-is-the-cost-of-many-reactive-properties)
- [108: How does Lit batch multiple property changes?](#108-how-does-lit-batch-multiple-property-changes)
- [109: What is shouldUpdate and why would you override it?](#109-what-is-shouldupdate-and-why-would-you-override-it)
- [110: What is the difference between update and render?](#110-what-is-the-difference-between-update-and-render)
- [111: How do you write a custom directive?](#111-how-do-you-write-a-custom-directive)
- [112: Why does a directive check the part type in its constructor?](#112-why-does-a-directive-check-the-part-type-in-its-constructor)
- [113: How do you render a dynamic tag name in a template?](#113-how-do-you-render-a-dynamic-tag-name-in-a-template)
- [114: How do the lit/static-html.js helpers differ from normal html?](#114-how-do-the-litstatic-htmljs-helpers-differ-from-normal-html)
- [115: How do you share styles across many components?](#115-how-do-you-share-styles-across-many-components)
- [116: How do CSS custom properties help theming?](#116-how-do-css-custom-properties-help-theming)
- [117: What is the difference between ::part and CSS variables for theming?](#117-what-is-the-difference-between-part-and-css-variables-for-theming)
- [118: How does Lit handle hydration after server-side rendering?](#118-how-does-lit-handle-hydration-after-server-side-rendering)
- [119: What is declarative shadow DOM?](#119-what-is-declarative-shadow-dom)
- [120: What is the status of Lit SSR?](#120-what-is-the-status-of-lit-ssr)
- [121: What does Lit SSR do with lifecycle callbacks?](#121-what-does-lit-ssr-do-with-lifecycle-callbacks)
- [122: How do signals fit with Lit?](#122-how-do-signals-fit-with-lit)
- [123: How do you use signals with Lit today?](#123-how-do-you-use-signals-with-lit-today)
- [124: How do you avoid memory leaks in a Lit app?](#124-how-do-you-avoid-memory-leaks-in-a-lit-app)
- [125: How does a Task avoid race conditions?](#125-how-does-a-task-avoid-race-conditions)
- [126: How would you choose between Lit and a full framework for a design system?](#126-how-would-you-choose-between-lit-and-a-full-framework-for-a-design-system)
- [127: How do you version a shared Lit component library?](#127-how-do-you-version-a-shared-lit-component-library)
- [128: What happens when two copies of Lit load on one page?](#128-what-happens-when-two-copies-of-lit-load-on-one-page)
- [129: How do you prevent a tag name collision between teams?](#129-how-do-you-prevent-a-tag-name-collision-between-teams)
- [130: How do Lit components work in a micro frontend setup?](#130-how-do-lit-components-work-in-a-micro-frontend-setup)
- [131: How does Lit handle property values set before the element is upgraded?](#131-how-does-lit-handle-property-values-set-before-the-element-is-upgraded)
- [132: How do you pass a large dataset to a Lit component efficiently?](#132-how-do-you-pass-a-large-dataset-to-a-lit-component-efficiently)
- [133: How would you design a virtualized list in Lit?](#133-how-would-you-design-a-virtualized-list-in-lit)
- [134: What are the performance costs of shadow DOM?](#134-what-are-the-performance-costs-of-shadow-dom)
- [135: How does Lit clean up event listeners it attaches in templates?](#135-how-does-lit-clean-up-event-listeners-it-attaches-in-templates)
- [136: How do you handle errors thrown inside render?](#136-how-do-you-handle-errors-thrown-inside-render)
- [137: How do you show an error boundary in Lit?](#137-how-do-you-show-an-error-boundary-in-lit)
- [138: What is the role of the adoptedStyleSheets API in Lit?](#138-what-is-the-role-of-the-adoptedstylesheets-api-in-lit)
- [139: How does Lit handle browser support and polyfills?](#139-how-does-lit-handle-browser-support-and-polyfills)
- [140: How would you test that a Lit component meets accessibility rules?](#140-how-would-you-test-that-a-lit-component-meets-accessibility-rules)
- [141: How do you structure a large Lit app?](#141-how-do-you-structure-a-large-lit-app)
- [142: How do you handle global state in a Lit app?](#142-how-do-you-handle-global-state-in-a-lit-app)
- [143: How do you upgrade a Lit 2 project to Lit 3?](#143-how-do-you-upgrade-a-lit-2-project-to-lit-3)
- [144: What changed when Lit moved from lit-element to lit?](#144-what-changed-when-lit-moved-from-lit-element-to-lit)
- [145: How do you debug a Lit component that does not update?](#145-how-do-you-debug-a-lit-component-that-does-not-update)
- [146: How do you debug a template binding that shows the wrong value?](#146-how-do-you-debug-a-template-binding-that-shows-the-wrong-value)
- [147: How do you think about the trade-off between Task and a plain fetch in connectedCallback?](#147-how-do-you-think-about-the-trade-off-between-task-and-a-plain-fetch-in-connectedcallback)
- [148: How do you make a Lit component work across different hosts with the same global styles?](#148-how-do-you-make-a-lit-component-work-across-different-hosts-with-the-same-global-styles)
- [149: What are the biggest mistakes teams make with Lit?](#149-what-are-the-biggest-mistakes-teams-make-with-lit)
- [150: How would you explain to a team when to pick Lit?](#150-how-would-you-explain-to-a-team-when-to-pick-lit)

---

# Easy Questions (1-50)

## 1: What is Lit?

Lit is a small library for building fast web components. It sits on top of the browser's built-in Custom Elements, Shadow DOM and HTML template features. Lit adds a base class with reactive properties, a tagged template function called `html` for rendering, and a few helpers. It does not replace the browser platform, so a Lit component is a normal custom element that works in any framework or in plain HTML.

## 2: What is the difference between Lit and a web component?

A web component is a browser standard. It is a custom element, usually with Shadow DOM and an HTML template. Lit is a library that makes writing those components easier. A Lit component is still a web component, so the browser treats it the same as any other custom element.

## 3: How do you install Lit?

Install it from npm with `npm install lit`. The package exports the core API, such as `LitElement`, `html`, `css` and `svg`. Decorators are imported from `lit/decorators.js`, and directives are imported from paths like `lit/directives/repeat.js`.

## 4: What does a minimal Lit component look like?

```ts
import { LitElement, html, css } from "lit";
import { customElement } from "lit/decorators.js";

@customElement("hello-world")
export class HelloWorld extends LitElement {
  static styles = css`
    p {
      color: teal;
    }
  `;

  render() {
    return html`<p>Hello from Lit</p>`;
  }
}
```

Once this module is loaded, `<hello-world></hello-world>` works in any HTML page.

## 5: What is LitElement?

`LitElement` is the base class for Lit components. It extends `HTMLElement`, so it is a real custom element. It adds reactive properties, a rendering lifecycle, scoped styles and the `render()` method.

## 6: What does the render method do?

`render()` returns a template, usually made with the `html` tag. Lit calls it when the component first renders and again whenever a reactive property changes. Lit then updates only the parts of the DOM that changed, so you do not rebuild the whole tree yourself.

## 7: What is the html tag function?

`html` is a tagged template literal. It turns a template string into a `TemplateResult` that Lit can render efficiently. Lit parses the template once, caches it, and then only updates the expressions (the `${...}` parts) on later renders.

## 8: How do you add data to a Lit template?

Put a JavaScript expression inside `${}`. The value can be a string, number, another template, an array, or a directive.

```ts
render() {
  const name = 'Ada';
  return html`<h1>Hello, ${name}</h1>`;
}
```

## 9: What are the different binding types in Lit templates?

Lit uses a prefix to tell the binding type apart:

- No prefix: text or attribute content, for example `title="${this.title}"`.
- `.` prefix: a property binding, for example `.value=${this.value}`.
- `?` prefix: a boolean attribute binding, for example `?disabled=${this.disabled}`.
- `@` prefix: an event listener, for example `@click=${this.handleClick}`.

## 10: What is a property binding and how does it differ from an attribute binding?

An attribute binding sets an HTML attribute, and the value is always a string. A property binding sets a JavaScript property on the element, so you can pass objects, arrays and numbers. For example, `.items=${list}` passes the array itself, while `items="${list}"` would turn it into a string.

## 11: How do you listen to events in a Lit template?

Use the `@` prefix with the event name and a handler function.

```ts
render() {
  return html`<button @click=${this.handleClick}>Save</button>`;
}
```

Lit calls the handler with the event object and binds `this` to the component.

## 12: What is a reactive property?

A reactive property is a field that triggers a new render when its value changes. In Lit you declare it with `@property()` (a decorator) or with the `static properties` object. Setting the property schedules an update, and Lit renders the component again in a microtask.

## 13: How do you declare a reactive property with decorators?

Use the `@property()` decorator from `lit/decorators.js`.

```ts
import { LitElement, html } from "lit";
import { customElement, property } from "lit/decorators.js";

@customElement("user-badge")
export class UserBadge extends LitElement {
  @property() name = "Guest";

  render() {
    return html`<span>${this.name}</span>`;
  }
}
```

## 14: How do you declare a reactive property without decorators?

Use the static `properties` object. This works in plain JavaScript and does not need a build step for decorators.

```js
import { LitElement, html } from "lit";

class UserBadge extends LitElement {
  static properties = {
    name: { type: String },
  };

  constructor() {
    super();
    this.name = "Guest";
  }

  render() {
    return html`<span>${this.name}</span>`;
  }
}
customElements.define("user-badge", UserBadge);
```

## 15: What is the state decorator?

`@state()` marks a reactive property that is private to the component. Changing it triggers a re-render, like `@property()`, but it is not exposed as an HTML attribute. Use it for internal UI state such as whether a menu is open.

## 16: What is the difference between @property and @state?

`@property()` is part of the component's public API. Its value can come from an attribute, and it is usually set by the parent. `@state()` is internal. It is not tied to an attribute and the parent should not set it directly. Both cause a re-render when they change.

## 17: How does a Lit property map to an HTML attribute?

By default, Lit maps a property to an attribute with the lowercase property name. For example, `@property() userName` is read from `username`. You can set the name with `@property({ attribute: 'user-name' })`. Attributes are converted to the property type declared in the `type` option, such as `Number` or `Boolean`.

## 18: What is the reflect option?

`reflect: true` writes the property value back to the matching HTML attribute when the property changes. This helps CSS selectors such as `:host([disabled])` and makes the state visible in the DOM.

```ts
@property({ type: Boolean, reflect: true }) disabled = false;
```

## 19: What does the type option do on a property?

The `type` option tells Lit how to convert an attribute string into a value and back. Common values are `String`, `Number`, `Boolean`, `Object` and `Array`. For example, `type: Boolean` treats the attribute as true when it is present.

## 20: What is the shadow DOM in a Lit component?

By default, a LitElement renders into its own shadow root. The shadow root keeps its DOM and styles separate from the rest of the page. Outside CSS does not leak in, and the component's CSS does not leak out.

## 21: How do you style a Lit component?

Set the static `styles` property to a `css` template. The styles apply only inside the component's shadow root.

```ts
static styles = css`
  :host {
    display: block;
    padding: 8px;
  }
`;
```

## 22: What does the :host selector do in Lit styles?

`:host` targets the custom element itself from inside its shadow styles. It is the usual place to set `display` and layout. `:host([attr])` styles the element only when it has that attribute.

## 23: What is the css tag?

`css` is a tagged template for writing component styles. Lit turns the string into a `CSSResult`. It supports interpolation of other `css` results, so you can share style fragments between components.

## 24: How do you render a list of items in Lit?

Use `map` from `lit/directives/map.js`, or a plain JavaScript `.map()` call that returns an array of templates.

```ts
render() {
  return html`<ul>
    ${this.items.map((item) => html`<li>${item}</li>`)}
  </ul>`;
}
```

## 25: What is the repeat directive?

`repeat` renders a list with keys, so Lit can move existing DOM nodes instead of recreating them when the list changes. Use it when the list can be reordered or filtered and the items keep stable ids.

```ts
import { repeat } from 'lit/directives/repeat.js';

render() {
  return html`${repeat(this.todos, (t) => t.id, (t) => html`<li>${t.title}</li>`)}`;
}
```

## 26: How do you render something conditionally in Lit?

Use a JavaScript conditional inside the template, for example a ternary that returns a template or the `nothing` value. The `nothing` sentinel renders nothing and removes the old content. You can also use the `when` directive from `lit/directives/when.js`.

## 27: What is the nothing value in Lit?

`nothing` is a sentinel that tells Lit to render no content for that part of the template. Lit clears the previous value. It is better than `undefined` or `null` in some cases, because it keeps the part clean and correct.

## 28: What is the difference between html and svg template tags?

The `html` tag creates HTML templates. The `svg` tag creates templates in the SVG namespace, so elements such as `<circle>` and `<path>` are created as SVG elements. Use `svg` when the template contains SVG markup.

## 29: What is the unsafeHTML directive?

`unsafeHTML` renders a string as raw HTML. Lit does not escape it, so it can open the component to cross-site scripting (XSS) if the string comes from users. Use it only with trusted content, and sanitize user input first.

## 30: How do you add a class or style dynamically?

Use the `classMap` and `styleMap` directives.

```ts
import { classMap } from 'lit/directives/class-map.js';
import { styleMap } from 'lit/directives/style-map.js';

render() {
  return html`<div
    class=${classMap({ active: this.active, large: this.size > 10 })}
    style=${styleMap({ color: this.color })}
  ></div>`;
}
```

## 31: What is the lifecycle of a Lit component?

When the element is connected, Lit schedules a first update. It then calls `willUpdate`, `update` and `render`, and writes the DOM. After the DOM is updated, it calls `firstUpdated` (on the first render only) and `updated`. Disconnecting the element calls `disconnectedCallback`. Each later property change repeats the update cycle.

## 32: What is the willUpdate method?

`willUpdate(changedProperties)` runs before `render()` on every update. Use it to compute derived values from properties. Setting a reactive property inside `willUpdate` does not trigger another update.

## 33: What is the firstUpdated method?

`firstUpdated(changedProperties)` runs once, after the first render. The shadow DOM exists at this point, so you can query elements. A common use is focusing an input or starting a third-party library on an element.

## 34: What is the updated method?

`updated(changedProperties)` runs after every render, once the DOM has been updated. Use it when you need to react to a DOM change. Setting a reactive property in `updated` causes one more update, so do this with care.

## 35: What is changedProperties?

It is a `Map` of the property names that changed in the current update, with their old values. Lifecycle methods receive it, so you can check which properties changed.

```ts
updated(changed: Map<string, unknown>) {
  if (changed.has('userId')) {
    this.loadUser();
  }
}
```

## 36: What is the updateComplete promise?

`this.updateComplete` resolves after the component finishes its pending update. Tests use it to wait for a render. It resolves to `true` when no further update was requested.

```ts
el.name = "Grace";
await el.updateComplete;
```

## 37: How do you trigger a re-render manually?

Call `this.requestUpdate()`. It schedules an update even when no reactive property changed, for example after you mutate an object or array in place.

## 38: Do Lit properties update when you change an object's inner value?

No, not by default. Lit compares values with `===`, so changing a field inside the same object or array does not trigger a render. Replace the object or array with a new one, or call `requestUpdate()` after the change.

## 39: What is the custom element name rule?

A custom element name must contain a hyphen, such as `my-button`. This rule is part of the Custom Elements standard. Names like `button` or `card` are not valid for custom elements.

## 40: How do you register a Lit component?

With the `@customElement('tag-name')` decorator on the class, or by calling `customElements.define('tag-name', MyClass)`. Both do the same thing, and a tag name can only be defined once per page.

## 41: How do you use a Lit component in plain HTML?

Load the module that defines the element, then use its tag. Set properties in JavaScript, and attributes in HTML.

```html
<script type="module" src="./user-badge.js"></script>
<user-badge name="Ada"></user-badge>
```

## 42: How do you pass data to a Lit component from a parent?

Use attributes for simple strings and numbers, and set properties in JavaScript for objects, arrays and functions. For example, `el.items = data` sets a property, and `<el items="...">` sets only a string.

## 43: How does a child tell its parent that something happened?

The child dispatches a `CustomEvent`. Use `bubbles: true` and `composed: true` so the event leaves the shadow root and reaches the page.

```ts
this.dispatchEvent(
  new CustomEvent("item-selected", {
    detail: { id: this.id },
    bubbles: true,
    composed: true,
  }),
);
```

## 44: What is slot in a Lit component?

A `<slot>` element in the template marks where light DOM children from the parent are shown. A default slot takes all unnamed children. A named slot, such as `<slot name="title">`, takes children that have `slot="title"`.

## 45: How do you use a named slot?

Put `<slot name="header"></slot>` in the component's `render()`. The parent then writes `<div slot="header">Title</div>` as a child of the component.

## 46: What is light DOM in a Lit component?

Light DOM is the normal DOM tree that the parent writes as children of the element. Slotted content lives in light DOM, but it is styled by the page, not by the component's shadow styles.

## 47: How do you style slotted content?

Use the `::slotted()` pseudo-element in the component's styles. It works only on direct children that are slotted.

```ts
static styles = css`
  ::slotted(p) {
    margin: 0;
  }
`;
```

## 48: What is the ::part pseudo-element?

`::part(name)` lets the page style a specific element inside a component's shadow DOM. The component marks the element with `part="name"` in its template, and the outside page writes `my-el::part(name) { ... }`.

## 49: Can a Lit component use the light DOM instead of shadow DOM?

Yes. Override `createRenderRoot()` to return `this` instead of a new shadow root. The component then renders into light DOM, and the page's global styles apply to it. Shadow DOM is the default and the safer choice for reusable components.

## 50: What are the main Lit packages I should know about?

- `lit`: the core package with `LitElement`, `html`, `css` and directives.
- `@lit/context`: passing data down a tree of components without prop drilling.
- `@lit/task`: managing async data loading with status and rendering helpers.
- `@lit-labs/ssr`: server-side rendering (experimental, part of Lit Labs).
- `@lit-labs/signals`: integration with signals (experimental, part of Lit Labs).
- `@lit/localize`: translating UI strings.

# Moderate Questions (51-100)

## 51: How do you handle an event with a method that needs this?

Lit binds the template's `this` to the component, so `@click=${this.handleClick}` works with class methods. If a method is passed as a callback somewhere else, define it as an arrow function class field or bind it in the constructor, so `this` stays correct.

## 52: How do you pass options to an event listener in a Lit template?

Pass an object with a `handleEvent` method, or use the `@eventOptions` decorator from `lit/decorators.js` on the method. For example, `@eventOptions({ passive: true })` makes the listener passive, which helps scrolling performance.

## 53: How do you read a value from an input in Lit?

Read it from the event in the handler, or query the input with `@query()`. Use the `live` directive when the input should always show the current property value, even if the user has changed the field in the DOM.

```ts
import { live } from 'lit/directives/live.js';

render() {
  return html`<input
    .value=${live(this.query)}
    @input=${(e: Event) => (this.query = (e.target as HTMLInputElement).value)}
  />`;
}
```

## 54: What does the query decorator do?

`@query('selector')` defines a getter that runs `querySelector` on the shadow root and returns the element. `@queryAll('selector')` returns all matches as a `NodeList`. Both are lazy, so the lookup runs each time you access the property.

## 55: What does the queryAssignedElements decorator do?

It returns the elements assigned to a slot, so the component can read what the parent passed in. This is useful when a component needs to inspect or wrap its slotted children.

## 56: How do you wait for a child component to render?

Await its `updateComplete` property. For example, `await this.shadowRoot.querySelector('child-card').updateComplete` waits until that child has finished its update.

## 57: What is the @lit/context package?

`@lit/context` lets a parent component provide a value, and any descendant component can read it without passing props through each level. It works with DOM events, so it also works across shadow roots. It is the official replacement for the older `@lit-labs/context` package.

## 58: How do you create and provide a context in Lit?

Create a context key with `createContext`, then wrap the provider component with `@provide`.

```ts
import { createContext, provide } from "@lit/context";
import { LitElement, html } from "lit";
import { customElement, property } from "lit/decorators.js";

export const themeContext = createContext<string>("theme");

@customElement("app-root")
export class AppRoot extends LitElement {
  @provide({ context: themeContext })
  @property()
  theme = "light";

  render() {
    return html`<slot></slot>`;
  }
}
```

## 59: How do you consume a context in a child component?

Use `@consume` with the same context key. Set `subscribe: true` if the child should update when the provided value changes.

```ts
import { consume } from "@lit/context";
import { themeContext } from "./theme-context.js";

@customElement("theme-label")
export class ThemeLabel extends LitElement {
  @consume({ context: themeContext, subscribe: true })
  @state()
  theme?: string;

  render() {
    return html`<span>Theme: ${this.theme}</span>`;
  }
}
```

## 60: Why does a context consumer need a context key?

The key identifies which provider to find. Providers and consumers match on the key, so using the same `createContext` object in both places is the usual way. A string or symbol can also be used, but a typed object gives TypeScript the value type.

## 61: What is a reactive controller in Lit?

A reactive controller is an object that hooks into a component's lifecycle. It can add its own state, event listeners or timers, and it can ask the host to update. Controllers are the main way to share behavior between components, and they are the building block behind `@lit/task` and `@lit/context`.

## 62: What methods does a reactive controller have?

A controller implements optional methods the host calls: `hostConnected()`, `hostDisconnected()`, `hostUpdate()` and `hostUpdated()`. The host registers the controller with `this.addController(controller)`, usually in the constructor.

## 63: How do you write a simple reactive controller?

This example tracks the window width and updates the host when it changes.

```ts
import type { ReactiveController, ReactiveControllerHost } from "lit";

export class WindowWidth implements ReactiveController {
  width = window.innerWidth;
  private host: ReactiveControllerHost;

  private onResize = () => {
    this.width = window.innerWidth;
    this.host.requestUpdate();
  };

  constructor(host: ReactiveControllerHost) {
    this.host = host;
    host.addController(this);
  }

  hostConnected() {
    window.addEventListener("resize", this.onResize);
  }

  hostDisconnected() {
    window.removeEventListener("resize", this.onResize);
  }
}
```

## 64: Why should a controller clean up in hostDisconnected?

When the element is removed from the page, the listener should stop. If the controller keeps a listener after disconnect, it leaks memory and runs code on an element that no longer exists. Adding it in `hostConnected` and removing it in `hostDisconnected` keeps the two paired.

## 65: What is hostUpdate and when does it run?

`hostUpdate()` runs before the host renders, during its update cycle. Use it to prepare values that the template needs. `hostUpdated()` runs after the DOM is updated, which is the right place for DOM measurements.

## 66: What is the @lit/task package?

`@lit/task` provides a `Task` reactive controller for async work, such as loading data. It tracks the status (initial, pending, complete or error), runs the task when its arguments change, and cancels older runs through an `AbortSignal`. It is the official successor to `@lit-labs/task`.

## 67: How do you load data with the Task controller?

Create a `Task` in a class field. The `task` function receives the arguments and an `AbortSignal`. The `args` function returns the values that trigger a new run when they change.

```ts
import { Task } from "@lit/task";

@customElement("user-card")
export class UserCard extends LitElement {
  @property() userId = "1";

  private _user = new Task(this, {
    task: async ([id], { signal }) => {
      const res = await fetch(`/api/users/${id}`, { signal });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      return res.json();
    },
    args: () => [this.userId],
  });

  render() {
    return this._user.render({
      pending: () => html`<p>Loading...</p>`,
      complete: (user) => html`<h2>${user.name}</h2>`,
      error: (e) => html`<p>${String(e)}</p>`,
    });
  }
}
```

## 68: Why does the Task pass an AbortSignal?

When arguments change while a request is still running, the Task aborts the old run through the signal. Passing the signal to `fetch` stops the old request, so a slow older response cannot overwrite a newer result.

## 69: What does the args function do in Task?

`args` returns an array of values. The Task compares them with the previous run, and when they change it runs the task again. Without `args`, the task does not re-run when a value changes, so use it only for work that does not depend on component state.

## 70: What are the status values of a Task?

`TaskStatus` has four values: `INITIAL` (not run yet), `PENDING` (running), `COMPLETE` (finished with a value) and `ERROR` (finished with an error). You can read `task.status` to check the state directly.

## 71: How do you render a Task result?

Call `task.render({ initial, pending, complete, error })`. Each key is a function that returns a template. Lit picks the function that matches the current status, so the template handles loading and errors without extra `if` statements.

## 72: How do you run a Task manually?

Set `autoRun: false` in the options, then call `task.run()` when you need it, for example from a button click. This is useful for form submissions that should not run on every argument change.

## 73: How do you share state between components in Lit besides context?

Use properties and events for parent to child and child to parent. For shared app state, use a small store class that implements a reactive controller, or use a library. The host registers the store and calls `requestUpdate()` when the state changes.

## 74: How do you use a Lit component inside React, Vue or Angular?

Lit components are custom elements, so any framework can use them. React 19 supports custom elements, and passes properties to them directly. In older React, set properties through a ref. Vue and Angular can use the custom element tag, and Angular needs `CUSTOM_ELEMENTS_SCHEMA` or `schemas` for unknown tags.

## 75: How do you tell a Lit component that the framework passes a complex object?

Set it as a property, not an attribute. Attributes can hold only strings. With frameworks, use the property binding syntax the framework provides, or set `el.items = data` through a ref.

## 76: How do you use a Lit component with TypeScript types for its events?

Declare the event in the element's type. Lit does not infer custom event types from `dispatchEvent`, so add a `HTMLElementEventMap` entry in a global declaration so that `addEventListener` is typed.

```ts
declare global {
  interface HTMLElementEventMap {
    "item-selected": CustomEvent<{ id: string }>;
  }
}
```

## 77: What TypeScript settings does a Lit project usually need?

Use `experimentalDecorators: true` if you use the legacy decorators (`@property`, `@state`, `@customElement`), and set `useDefineForClassFields: false`. Without `useDefineForClassFields: false`, class fields can shadow the reactive property accessors that Lit creates.

## 78: What is the lit-analyzer tool?

`lit-analyzer` is a CLI and editor plugin that checks Lit templates. It reports wrong property and attribute bindings, unknown events and invalid element names, and it can use the type declarations of your components.

## 79: How do you test a Lit component?

Use a browser-based test runner, such as `@web/test-runner`, with `@open-wc/testing` helpers. Create the element with the `fixture` helper and an `html` template for the tag, change its properties, await `updateComplete`, and check the shadow DOM.

## 80: Why do Lit tests await updateComplete?

Lit updates asynchronously in a microtask. A test that reads the DOM right after setting a property sees the old DOM. Awaiting `updateComplete` waits for the render, so the assertions read the new output.

## 81: How do you check the shadow DOM in a test?

Use `el.shadowRoot!.querySelector('button')` and check its text or attributes. The `open` mode is needed for this, which is the default. Closed shadow roots are not reachable from outside, so Lit uses `open` by default.

## 82: What does the shadowRootOptions static field do?

It passes options to `attachShadow()`. The default is `{ mode: 'open' }`. Setting `mode: 'closed'` hides the shadow root from outside code, but it makes testing and third-party tools harder, so it is rarely a good choice.

## 83: How do you make a Lit component accessible?

Use real HTML elements inside the template, such as `<button>` and `<input>`, and keep their native keyboard behavior. Set ARIA attributes when the element has no native role. Forward focus with `delegatesFocus: true` in `shadowRootOptions` when the component wraps a focusable element.

## 84: What does delegatesFocus do?

When `delegatesFocus` is true, clicking or tabbing to the host forwards focus to the first focusable element in its shadow root. This makes a wrapper component behave like the control it contains.

## 85: How do you handle form participation in Lit?

Use `static formAssociated = true` and the `ElementInternals` API (`this.attachInternals()`). This lets the component take part in a native form, set its value with `setFormValue`, and report validity. Without it, the form does not see the component's value.

## 86: How do you run code only once when the component connects?

Put it in `connectedCallback()`, and call `super.connectedCallback()` first. Use `hostConnected()` in a controller if you need the same hook there. Remove any listeners or timers in `disconnectedCallback()`.

## 87: What happens if you forget to call super.connectedCallback?

LitElement's connection logic does not run, so the first update may not be scheduled. Always call `super.connectedCallback()` as the first line when you override it.

## 88: How do you debounce a property update in Lit?

Store the timer id in a private field. Clear it and set a new `setTimeout` each time the property changes, then set the reactive property inside the callback. Clear the timer in `disconnectedCallback` to avoid updates after the element is removed.

## 89: How do you use a third-party library inside a Lit component?

Create the library instance in `firstUpdated()` after the DOM exists, using `this.renderRoot.querySelector()` to get the element. Destroy it in `disconnectedCallback()`. Use `updated()` to pass new values into the library when properties change.

## 90: What is the renderRoot property?

`renderRoot` is the node the component renders into. It is the shadow root by default. If you override `createRenderRoot()` to return `this`, `renderRoot` is the element itself.

## 91: What is the cache directive?

`cache` keeps the DOM for an inactive template in memory, so switching back is fast. Use it for tabs or views that are expensive to recreate. It is in `lit/directives/cache.js`.

## 92: What is the guard directive?

`guard` skips re-rendering a template when its inputs have not changed. It takes a value and a function, and it only calls the function again when the value changes. It helps with expensive template parts.

## 93: What is the ifDefined directive?

`ifDefined(value)` removes an attribute when the value is `undefined`, and sets it otherwise. Without it, an `undefined` value would render the text "undefined" in the attribute.

## 94: What is the keyed directive?

`keyed(key, template)` recreates the DOM of the template whenever the key changes. It is useful when a whole subtree should reset, for example a form that should clear when the selected item changes.

## 95: What is the until directive?

`until` renders a placeholder value first, then replaces it with a value or promise result when it resolves. It is simple for loading states, but `@lit/task` is usually the better fit for data fetching.

## 96: How do you pass a function that calls a method on the parent component?

Dispatch a custom event from the child, and let the parent listen to it. Passing functions as properties also works, but events keep the child decoupled and match how native elements work.

## 97: How do you avoid unnecessary re-renders in a large list?

Use `repeat` with stable keys so Lit moves DOM nodes instead of recreating them. Keep items as plain objects with ids. Avoid creating new arrays of objects in `render()` when the data has not changed, and use `guard` or `willUpdate` to compute derived data only when inputs change.

## 98: What is the difference between requestUpdate and a property set?

Setting a reactive property runs the property's `hasChanged` check and schedules an update only when the value differs. `requestUpdate()` always schedules an update, without the check. Use it when you change data in place.

## 99: What is the hasChanged option?

`hasChanged(newVal, oldVal)` decides whether a value counts as changed. The default uses `notEqual`, which compares with `!==`. You can override it for values such as objects where you want a deep or custom comparison.

## 100: How do you make a Lit component work with server-side rendering?

Avoid touching `window`, `document` or `HTMLElement` APIs in code that runs during render or constructor. Move browser-only code into `connectedCallback()` or `firstUpdated()`, which the server does not run. Use `@lit-labs/ssr` to render the component to a string on the server, and load the same module in the browser to hydrate it.

# Advanced Questions (101-150)

## 101: How does Lit render a template so quickly?

Each `html` call returns a `TemplateResult` with a static list of strings and the dynamic values. Lit creates the real `<template>` element once per template literal and caches it. On later renders it clones the cached template and updates only the values. The dynamic values are tracked as "parts", so Lit never re-parses the markup.

## 102: What are parts in Lit?

A part is a place in a rendered template where a value goes. Lit has several part types: `ChildPart` (text or nested content between nodes), `AttributePart` (an attribute value), `PropertyPart` (a `.prop` binding), `BooleanAttributePart` (a `?attr` binding), `EventPart` (an `@event` binding) and `ElementPart` (an element directive). Directives receive a part and control what happens to it.

## 103: Why does Lit compare a template by its strings instead of the whole result?

Lit checks whether the new template has the same static strings as the old one. If the strings match, it reuses the existing DOM and only updates values. If the strings differ, it renders a new template. This is why conditional templates should be separate `html` calls rather than a single template with changing markup.

## 104: What is the ReactiveElement base class?

`ReactiveElement` is the base class in the `@lit/reactive-element` package. `LitElement` extends it and adds the rendering step with `lit-html`. `ReactiveElement` handles properties, attributes, the update cycle and reactive controllers. You can use it alone when you want a custom renderer, for example with another templating system.

## 105: How does Lit turn decorated properties into accessors?

When you declare `@property()`, Lit calls `createProperty` during class setup. It defines a getter and setter on the prototype that call `requestUpdate()` when the value changes. It also records the attribute name so `observedAttributes` includes it. The field's own initial value is set through the accessor, so the reactive behavior runs from the first assignment.

## 106: What is the purpose of noAccessor?

`noAccessor: true` tells Lit to skip creating the accessor. The property is still listed as an observed attribute, but you must call `requestUpdate()` yourself when it changes. Use it when you need a custom getter or setter that Lit should not replace.

## 107: What is the cost of many reactive properties?

Each property change schedules one update, and Lit batches them into one update per microtask. Many properties are not expensive by themselves. The cost comes from attribute parsing on connect, from expensive `render()` calls, and from updating many properties in a row when one batched change would do. Group related state into one object when it always changes together.

## 108: How does Lit batch multiple property changes?

Setting a reactive property calls `requestUpdate()`, which enqueues the element once. The update runs in a microtask, so all synchronous changes made before the microtask ends produce one render. The `changedProperties` map collects every change in that batch.

## 109: What is shouldUpdate and why would you override it?

`shouldUpdate(changedProperties)` returns a boolean. If it returns false, Lit skips `update()` and `render()` for that cycle. Use it to skip renders for changes that do not affect the view, such as a property used only for logging. Remember that lifecycle methods such as `updated` will not run for skipped updates.

## 110: What is the difference between update and render?

`update()` is the method that does the rendering work. It calls `render()`, then writes the template into the render root, and it marks the work as done. You can override `update()` to change how or when the DOM is written, but you must call `super.update(changed)` or the component will not render.

## 111: How do you write a custom directive?

Extend the `Directive` class from `lit/directive.js`, implement `render()` for the value it returns, and export a function that creates it with the `directive()` helper. Directives can keep state across renders and can change the DOM directly in `update()` through the part.

```ts
import { Directive, directive, PartInfo, PartType } from "lit/directive.js";

class Uppercase extends Directive {
  constructor(partInfo: PartInfo) {
    super(partInfo);
    if (partInfo.type !== PartType.CHILD) {
      throw new Error("uppercase only works in text positions");
    }
  }
  render(value: string) {
    return value.toUpperCase();
  }
}

export const uppercase = directive(Uppercase);
```

## 112: Why does a directive check the part type in its constructor?

Each directive is meant for one kind of binding, such as text, attribute or property. The part type tells the directive where it is used. Checking it early gives a clear error, instead of a confusing bug when the directive writes to the wrong kind of part.

## 113: How do you render a dynamic tag name in a template?

Use `unsafeStatic` with `html` from `lit/static-html.js`. It inserts a static string into the template before the template is cached, so the tag is fixed for each template. Never pass user input into `unsafeStatic`, because it lets the caller choose markup.

## 114: How do the lit/static-html.js helpers differ from normal html?

`html` from `lit/static-html.js` accepts `static` values, which are inserted as strings when the template is built. Each distinct tag name creates a different cached template. Normal `html` values are dynamic and cannot change tag names or attribute names.

## 115: How do you share styles across many components?

Create a `CSSResult` with `css` and import it into each component's `static styles` array. Lit can use constructable stylesheets (`adoptedStyleSheets`) in the browser, so the same stylesheet object is shared across shadow roots and is parsed once.

```ts
static styles = [baseStyles, css`:host { display: block; }`];
```

## 116: How do CSS custom properties help theming?

Custom properties (variables) cross the shadow boundary. A component can read `var(--brand-color, #0a7)` in its styles, and the page sets `--brand-color` on a parent element. This gives themeable components without exposing internal selectors. Use `::part()` for deeper customization of specific elements.

## 117: What is the difference between ::part and CSS variables for theming?

CSS variables expose values, such as colors and spacing, and they inherit into the shadow DOM. `::part()` exposes an element, so the page can change its layout or other styles. Use variables for design tokens and parts for structural customization. Parts are a larger public API, so name them carefully.

## 118: How does Lit handle hydration after server-side rendering?

The server outputs HTML with declarative shadow DOM (`<template shadowrootmode="open">`) so the markup is visible before JavaScript runs. In the browser, `@lit-labs/ssr-client` (the `hydrate` function) walks the existing DOM and attaches the template parts to it, instead of creating new nodes. A mismatch between server and client templates causes an error or a re-render, so both must render the same template.

## 119: What is declarative shadow DOM?

It is an HTML feature that lets a page build a shadow root from markup, using a `<template shadowrootmode="open">` element. Browsers that support it attach the shadow root during parsing, so server-rendered Lit components show their shadow DOM without JavaScript. Older browsers need a small polyfill.

## 120: What is the status of Lit SSR?

The SSR packages, such as `@lit-labs/ssr`, are part of Lit Labs. They are experimental, so their APIs can change while they are in Labs. Check the docs for the current status before using them in production, and pin the versions in your project.

## 121: What does Lit SSR do with lifecycle callbacks?

On the server, most of the DOM lifecycle is not run. `connectedCallback` and other DOM hooks are skipped by default, which is why browser-only code must sit behind checks. Some features, such as context, may need an extra server-side setting, so read the SSR docs before you rely on them.

## 122: How do signals fit with Lit?

Signals are a way to track state that updates only the code that reads it. Lit has an experimental integration in `@lit-labs/signals`, which provides a `SignalWatcher` mixin. A component that extends the mixin re-renders when a signal it read during render changes. It is a labs package, so the API may change.

## 123: How do you use signals with Lit today?

Create signal state with a signal library that follows the TC39 Signals proposal, such as `signal-polyfill`. Extend `SignalWatcher(LitElement)` so the component tracks signals read in `render()`. Keep signal writes in event handlers or other code, not in `render()`, so rendering stays free of side effects.

## 124: How do you avoid memory leaks in a Lit app?

Remove listeners in `disconnectedCallback()` or in `hostDisconnected()`. Clear timers and observers there too. Do not store references to elements in global objects without removing them on disconnect. Keep long-lived subscriptions in controllers, so they are paired with connect and disconnect.

## 125: How does a Task avoid race conditions?

Each run gets an `AbortSignal`. When args change, the Task aborts the previous run and ignores any result that comes back late. The status moves to pending for the new run, so the render always reflects the latest arguments. Passing the signal to `fetch` also cancels the network request.

## 126: How would you choose between Lit and a full framework for a design system?

Lit fits a design system well. Its components are standard custom elements, so any framework can use them and they can be shipped separately. The trade-off is that you own more of the app structure yourself, such as routing and global state. A full framework gives you those parts but ties the UI to that framework. Pick Lit when the components must work across several frameworks or in plain pages.

## 127: How do you version a shared Lit component library?

Publish each package with semantic versioning. Changing a property name, an event name or a slot name is a breaking change, because it breaks the public API that other apps use. Add new properties with defaults, and deprecate old names for a release before you remove them. Pin the `lit` version across packages so only one copy loads on the page.

## 128: What happens when two copies of Lit load on one page?

Each copy has its own reactive base class, and the browser allows only one definition per tag name. The second `customElements.define` call throws. Use a single copy of `lit` and the same major version across all components, and mark the shared package as a peer dependency when you build a library.

## 129: How do you prevent a tag name collision between teams?

Use a prefix for each team or product, such as `acme-button`. Register the elements in a single module per package and document the prefix. Because a tag name can be defined only once per page, a clash causes a runtime error, so naming rules matter in micro frontends.

## 130: How do Lit components work in a micro frontend setup?

Each micro frontend can ship its own Lit components as custom elements. The shell page loads the module and uses the tag, and the components do not need to know about the other apps. The risk is duplicate definitions and version mismatches, so share a registry and lazy load the modules that are needed.

## 131: How does Lit handle property values set before the element is upgraded?

If a parent sets a property before the custom element is defined, the browser keeps the value on the element as an own property. When the class is defined, Lit runs an upgrade step that reads and removes those own properties so the accessor picks them up. Without this step, the value would hide the accessor.

## 132: How do you pass a large dataset to a Lit component efficiently?

Set it as a property, not an attribute. Use `repeat` or a virtual list for large lists so the DOM holds only the visible rows. Keep the data outside the component's reactive state when it does not need rendering, and use `Task` or a worker to build derived data.

## 133: How would you design a virtualized list in Lit?

Track the scroll position and the container height with a reactive controller or a `ResizeObserver`. Compute the visible range in `willUpdate()`, render only those items with `repeat` or `map`, and add spacer elements above and below to keep the scroll height correct. Recalculate the range on scroll, but throttle the updates with `requestAnimationFrame`.

## 134: What are the performance costs of shadow DOM?

Each shadow root adds a document fragment and style scope. Styles are scoped, which is efficient in most cases. The costs show up with many small components, because each needs its own root and style lookup, and with CSS that depends on global selectors. Measure the page before you change the rendering mode.

## 135: How does Lit clean up event listeners it attaches in templates?

Lit adds listeners with `addEventListener` when it creates the `EventPart`, then removes them when the template is replaced or the element disconnects. Changing the listener function updates the part without a new listener on each render, so you do not need to manage those listeners manually.

## 136: How do you handle errors thrown inside render?

Lit does not catch errors in `render()`. An exception stops the update, and the component keeps its old DOM. Put risky code in a `Task`, and show the error state in the task's `error` renderer. For unexpected render errors, add a higher-level error boundary component that listens for errors and shows a fallback.

## 137: How do you show an error boundary in Lit?

Wrap the risky child in a component that catches errors from its own work, such as the `Task` error state or `try/catch` around parsing. In React there is a built-in error boundary. In Lit you build the pattern yourself, usually with an `error` event dispatched from the child and a fallback in the parent.

## 138: What is the role of the adoptedStyleSheets API in Lit?

Lit uses `adoptedStyleSheets` when the browser supports constructable stylesheets. The stylesheet is created once and shared, so many shadow roots reuse the same parsed CSS. This lowers memory use and startup cost when many components share a base style.

## 139: How does Lit handle browser support and polyfills?

Lit 3 targets modern browsers that support custom elements, shadow DOM and template features. Older browsers, such as Internet Explorer, are not supported. For older browsers you need polyfills, such as `@webcomponents/webcomponentsjs` (the Web Components polyfills), and the polyfills must load before any Lit code.

## 140: How would you test that a Lit component meets accessibility rules?

Run an automated checker, such as `axe-core`, against the rendered element in a browser test. The check should read the shadow DOM too, so the test covers the component's internal controls. Add manual checks for keyboard focus order and screen reader labels, because automated tools miss many issues.

## 141: How do you structure a large Lit app?

Organize by feature. Keep each component in its own file, put shared controllers and context keys in a `shared` folder, and keep data loading in `Task` or controllers rather than in components. Use routing from a router library, and treat top-level pages as thin containers that compose smaller components.

## 142: How do you handle global state in a Lit app?

Use `@lit/context` to share state down the tree when the state belongs to one part of the app. For app-wide state, create a store that is a reactive controller or a simple observable, and let components subscribe with `addController`. Keep writes in one place, such as actions, so the data flow is easy to trace.

## 143: How do you upgrade a Lit 2 project to Lit 3?

Update the `lit` package and any `@lit/*` packages to the Lit 3 versions. Lit 3 keeps the same core API, but it drops support for some old browsers and changes some internal APIs. Check the upgrade guide for breaking changes, and run the test suite in a real browser after the upgrade.

## 144: What changed when Lit moved from lit-element to lit?

The `lit-element` and `lit-html` packages were merged into the `lit` package. The `LitElement` class, `html` and `css` are now all imported from `lit`. Older code that imports from `lit-element` or `lit-html` still works in many cases, but new code should use `lit`.

## 145: How do you debug a Lit component that does not update?

Check that the property is declared reactive and that the code sets it on the element, not on a copy. Check that an in-place change to an object calls `requestUpdate()`. Inspect `changedProperties` in `updated()`, and confirm that `shouldUpdate()` is not returning false. Use the browser devtools to see the shadow DOM and attributes.

## 146: How do you debug a template binding that shows the wrong value?

Check the binding prefix first. A missing dot on a property binding sends a string to an attribute, and a missing question mark on a boolean attribute sends the string `"false"`, which is truthy. `lit-analyzer` catches many of these in the editor.

## 147: How do you think about the trade-off between Task and a plain fetch in connectedCallback?

A plain `fetch` in `connectedCallback` runs once, does not cancel when arguments change, and needs manual state for loading and errors. `Task` gives status values, reruns on argument changes, cancels stale runs and renders by status. For anything beyond a single one-time load, `Task` is the simpler and safer choice.

## 148: How do you make a Lit component work across different hosts with the same global styles?

Keep component styles in the shadow root, and expose only CSS variables and parts for theming. Avoid `createRenderRoot()` returning `this`, because the page's global styles then apply to the component's markup. Test the component inside a host page with a heavy global stylesheet to find leaks.

## 149: What are the biggest mistakes teams make with Lit?

Common mistakes include mutating objects without calling `requestUpdate()`, using attributes for complex data, setting reactive properties inside `render()`, forgetting to clean up listeners and timers, and mixing Lit and another templating system in one component. Another common one is building custom state management when context or a small store would be enough.

## 150: How would you explain to a team when to pick Lit?

Pick Lit when you need web components that work in any framework or in plain HTML, such as a design system, a widget that ships to many sites, or a shell for micro frontends. Pick a full framework when you want the framework to handle routing, data and the whole app. Lit is small, uses browser standards and gives you control, but you choose and build more of the surrounding pieces yourself.
