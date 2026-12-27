# Alpine.js Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers for Alpine.js: 50 easy, 50 moderate and 50 advanced. The answers target Alpine.js v3, and the examples use v3.17.6, the latest release at the time of writing. Most examples are plain HTML with a script tag, plus JavaScript for the code that goes inside Alpine.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Alpine.js?](#1-what-is-alpinejs)
- [2: How do you add Alpine.js to a page without a build step?](#2-how-do-you-add-alpinejs-to-a-page-without-a-build-step)
- [3: What does x-data do?](#3-what-does-x-data-do)
- [4: How is x-data different from a Vue or React component?](#4-how-is-x-data-different-from-a-vue-or-react-component)
- [5: What is x-show and how does it differ from x-if?](#5-what-is-x-show-and-how-does-it-differ-from-x-if)
- [6: What does x-text do?](#6-what-does-x-text-do)
- [7: What does x-html do and what is the risk?](#7-what-does-x-html-do-and-what-is-the-risk)
- [8: How do you bind an attribute with x-bind?](#8-how-do-you-bind-an-attribute-with-x-bind)
- [9: What is the shorthand for x-bind and x-on?](#9-what-is-the-shorthand-for-x-bind-and-x-on)
- [10: How do you listen to events with x-on?](#10-how-do-you-listen-to-events-with-x-on)
- [11: What are event modifiers such as prevent and stop?](#11-what-are-event-modifiers-such-as-prevent-and-stop)
- [12: What does .outside do with x-on?](#12-what-does-outside-do-with-x-on)
- [13: How does x-model work?](#13-how-does-x-model-work)
- [14: What are the x-model modifiers .lazy and .number?](#14-what-are-the-x-model-modifiers-lazy-and-number)
- [15: How do you loop over items with x-for?](#15-how-do-you-loop-over-items-with-x-for)
- [16: Why must x-for use a template element?](#16-why-must-x-for-use-a-template-element)
- [17: Why and how should you use a key with x-for?](#17-why-and-how-should-you-use-a-key-with-x-for)
- [18: How does x-if work and why does it need a template?](#18-how-does-x-if-work-and-why-does-it-need-a-template)
- [19: What does x-init do?](#19-what-does-x-init-do)
- [20: What does x-effect do?](#20-what-does-x-effect-do)
- [21: What does x-ref do and how do you use $refs?](#21-what-does-x-ref-do-and-how-do-you-use-refs)
- [22: What is the $el magic property?](#22-what-is-the-el-magic-property)
- [23: What does $dispatch do?](#23-what-does-dispatch-do)
- [24: What is x-cloak for?](#24-what-is-x-cloak-for)
- [25: What does x-ignore do?](#25-what-does-x-ignore-do)
- [26: How do you bind a class conditionally in Alpine.js?](#26-how-do-you-bind-a-class-conditionally-in-alpinejs)
- [27: How do you bind a style attribute?](#27-how-do-you-bind-a-style-attribute)
- [28: How do you toggle a boolean attribute such as disabled?](#28-how-do-you-toggle-a-boolean-attribute-such-as-disabled)
- [29: What is x-transition and how do you use it?](#29-what-is-x-transition-and-how-do-you-use-it)
- [30: How do you run code when a value changes with $watch?](#30-how-do-you-run-code-when-a-value-changes-with-watch)
- [31: What does $nextTick do?](#31-what-does-nexttick-do)
- [32: What is the difference between x-show and x-if for performance?](#32-what-is-the-difference-between-x-show-and-x-if-for-performance)
- [33: How do you reuse component logic with Alpine.data?](#33-how-do-you-reuse-component-logic-with-alpinedata)
- [34: What is a global store and how do you create one?](#34-what-is-a-global-store-and-how-do-you-create-one)
- [35: How do you access a store from markup?](#35-how-do-you-access-a-store-from-markup)
- [36: What does x-id do?](#36-what-does-x-id-do)
- [37: How do you call Alpine.start or delay initialization?](#37-how-do-you-call-alpinestart-or-delay-initialization)
- [38: What is the alpine:init event used for?](#38-what-is-the-alpineinit-event-used-for)
- [39: What does $root refer to?](#39-what-does-root-refer-to)
- [40: What does $data return?](#40-what-does-data-return)
- [41: How do you use the event object inside x-on?](#41-how-do-you-use-the-event-object-inside-x-on)
- [42: What is the difference between @click and x-on:click?](#42-what-is-the-difference-between-click-and-x-onclick)
- [43: How do you handle keyboard events like Enter?](#43-how-do-you-handle-keyboard-events-like-enter)
- [44: What does the .window modifier do?](#44-what-does-the-window-modifier-do)
- [45: What is the .once modifier?](#45-what-is-the-once-modifier)
- [46: What are .debounce and .throttle modifiers?](#46-what-are-debounce-and-throttle-modifiers)
- [47: How do you combine an x-data object with methods?](#47-how-do-you-combine-an-x-data-object-with-methods)
- [48: What happens if you refer to a property missing from x-data?](#48-what-happens-if-you-refer-to-a-property-missing-from-x-data)
- [49: How do you nest x-data scopes and what can child scopes access?](#49-how-do-you-nest-x-data-scopes-and-what-can-child-scopes-access)
- [50: Why do teams often use Alpine.js with server rendered HTML?](#50-why-do-teams-often-use-alpinejs-with-server-rendered-html)

### Moderate Questions (51-100)

- [51: How do you persist state across page loads with $persist?](#51-how-do-you-persist-state-across-page-loads-with-persist)
- [52: How do you use x-intersect?](#52-how-do-you-use-x-intersect)
- [53: How do you mask an input with x-mask?](#53-how-do-you-mask-an-input-with-x-mask)
- [54: How do you trap focus in a modal with x-trap?](#54-how-do-you-trap-focus-in-a-modal-with-x-trap)
- [55: How does x-collapse work?](#55-how-does-x-collapse-work)
- [56: How do you sort a list by drag and drop with x-sort?](#56-how-do-you-sort-a-list-by-drag-and-drop-with-x-sort)
- [57: How do you use x-anchor?](#57-how-do-you-use-x-anchor)
- [58: How does x-resize work?](#58-how-does-x-resize-work)
- [59: How do you use Alpine.morph?](#59-how-do-you-use-alpinemorph)
- [60: How do you build a custom directive with Alpine.directive?](#60-how-do-you-build-a-custom-directive-with-alpinedirective)
- [61: What is Alpine.magic and when do you write one?](#61-what-is-alpinemagic-and-when-do-you-write-one)
- [62: What does Alpine.bind do?](#62-what-does-alpinebind-do)
- [63: How do you teleport markup with x-teleport?](#63-how-do-you-teleport-markup-with-x-teleport)
- [64: How does x-modelable let you build custom input components?](#64-how-does-x-modelable-let-you-build-custom-input-components)
- [65: How do you fetch data from an API inside Alpine.js?](#65-how-do-you-fetch-data-from-an-api-inside-alpinejs)
- [66: How do you use $watch with a nested property?](#66-how-do-you-use-watch-with-a-nested-property)
- [67: How do you handle a form submit without reloading the page?](#67-how-do-you-handle-a-form-submit-without-reloading-the-page)
- [68: How do you share state between two components on a page?](#68-how-do-you-share-state-between-two-components-on-a-page)
- [69: How does x-transition handle enter and leave classes?](#69-how-does-x-transition-handle-enter-and-leave-classes)
- [70: How do you use transition modifiers like duration and opacity?](#70-how-do-you-use-transition-modifiers-like-duration-and-opacity)
- [71: How do you use x-bind with object syntax for multiple attributes?](#71-how-do-you-use-x-bind-with-object-syntax-for-multiple-attributes)
- [72: How do you pass server data into x-data safely?](#72-how-do-you-pass-server-data-into-x-data-safely)
- [73: How do you use x-for with an index?](#73-how-do-you-use-x-for-with-an-index)
- [74: How do you use nested x-for loops?](#74-how-do-you-use-nested-x-for-loops)
- [75: How do you build a dropdown with keyboard navigation?](#75-how-do-you-build-a-dropdown-with-keyboard-navigation)
- [76: How do you make labels and inputs accessible with x-id?](#76-how-do-you-make-labels-and-inputs-accessible-with-x-id)
- [77: How do you test Alpine.js components?](#77-how-do-you-test-alpinejs-components)
- [78: How do you use Alpine.js with a site that has a strict content security policy?](#78-how-do-you-use-alpinejs-with-a-site-that-has-a-strict-content-security-policy)
- [79: How do you use Alpine.js with Vite or npm instead of a CDN script?](#79-how-do-you-use-alpinejs-with-vite-or-npm-instead-of-a-cdn-script)
- [80: How do you use Alpine.js with Livewire?](#80-how-do-you-use-alpinejs-with-livewire)
- [81: How do you use Alpine.js with htmx?](#81-how-do-you-use-alpinejs-with-htmx)
- [82: How do you structure server rendered templates that use Alpine?](#82-how-do-you-structure-server-rendered-templates-that-use-alpine)
- [83: How do you show a loading state for an async action?](#83-how-do-you-show-a-loading-state-for-an-async-action)
- [84: How do you debounce a search input?](#84-how-do-you-debounce-a-search-input)
- [85: How does Alpine handle elements added to the DOM after the page loads?](#85-how-does-alpine-handle-elements-added-to-the-dom-after-the-page-loads)
- [86: What happens to Alpine state when an element with x-data is removed from the DOM?](#86-what-happens-to-alpine-state-when-an-element-with-x-data-is-removed-from-the-dom)
- [87: How do you use $dispatch to talk between siblings?](#87-how-do-you-use-dispatch-to-talk-between-siblings)
- [88: How do you use await inside x-init?](#88-how-do-you-use-await-inside-x-init)
- [89: How do you listen for a keyboard shortcut across the whole page?](#89-how-do-you-listen-for-a-keyboard-shortcut-across-the-whole-page)
- [90: How do you animate a dropdown that opens and closes?](#90-how-do-you-animate-a-dropdown-that-opens-and-closes)
- [91: How do you debounce an update to a global store?](#91-how-do-you-debounce-an-update-to-a-global-store)
- [92: How does one component update a store used by another?](#92-how-does-one-component-update-a-store-used-by-another)
- [93: How do you scope a store's methods and state?](#93-how-do-you-scope-a-stores-methods-and-state)
- [94: How do you use x-ref inside a loop?](#94-how-do-you-use-x-ref-inside-a-loop)
- [95: How do you reset a form with Alpine.js?](#95-how-do-you-reset-a-form-with-alpinejs)
- [96: How do you handle checkboxes that feed an array with x-model?](#96-how-do-you-handle-checkboxes-that-feed-an-array-with-x-model)
- [97: How do you use a select element with x-model?](#97-how-do-you-use-a-select-element-with-x-model)
- [98: How do you handle a failed fetch in Alpine?](#98-how-do-you-handle-a-failed-fetch-in-alpine)
- [99: How do you keep state in localStorage without the Persist plugin?](#99-how-do-you-keep-state-in-localstorage-without-the-persist-plugin)
- [100: What are common mistakes beginners make with Alpine.js?](#100-what-are-common-mistakes-beginners-make-with-alpinejs)

### Advanced Questions (101-150)

- [101: How does Alpine's reactivity system work?](#101-how-does-alpines-reactivity-system-work)
- [102: How are effects and dependencies tracked?](#102-how-are-effects-and-dependencies-tracked)
- [103: How does initialization order work for nested x-data scopes?](#103-how-does-initialization-order-work-for-nested-x-data-scopes)
- [104: How does Alpine react to DOM changes it did not cause?](#104-how-does-alpine-react-to-dom-changes-it-did-not-cause)
- [105: What is the role of the MutationObserver in Alpine?](#105-what-is-the-role-of-the-mutationobserver-in-alpine)
- [106: How does Alpine decide which directive runs first?](#106-how-does-alpine-decide-which-directive-runs-first)
- [107: How does x-for update the DOM when the list changes?](#107-how-does-x-for-update-the-dom-when-the-list-changes)
- [108: How does x-effect differ from $watch in dependency tracking?](#108-how-does-x-effect-differ-from-watch-in-dependency-tracking)
- [109: How would you write a custom directive that cleans up after itself?](#109-how-would-you-write-a-custom-directive-that-cleans-up-after-itself)
- [110: How do you avoid memory leaks with event listeners in custom code?](#110-how-do-you-avoid-memory-leaks-with-event-listeners-in-custom-code)
- [111: What does the CSP build change in behavior?](#111-what-does-the-csp-build-change-in-behavior)
- [112: How would you structure a large Alpine.js app?](#112-how-would-you-structure-a-large-alpinejs-app)
- [113: How do you handle security when rendering untrusted content?](#113-how-do-you-handle-security-when-rendering-untrusted-content)
- [114: How do you find performance problems in an Alpine.js page?](#114-how-do-you-find-performance-problems-in-an-alpinejs-page)
- [115: How do you use Alpine.js with Web Components?](#115-how-do-you-use-alpinejs-with-web-components)
- [116: How do you avoid a flash of unstyled or raw markup before Alpine starts?](#116-how-do-you-avoid-a-flash-of-unstyled-or-raw-markup-before-alpine-starts)
- [117: How does Alpine behave with Turbo or other page navigation libraries?](#117-how-does-alpine-behave-with-turbo-or-other-page-navigation-libraries)
- [118: How do you keep a large set of components maintainable?](#118-how-do-you-keep-a-large-set-of-components-maintainable)
- [119: How do you design a multi step form in Alpine.js?](#119-how-do-you-design-a-multi-step-form-in-alpinejs)
- [120: How do you handle race conditions with async requests?](#120-how-do-you-handle-race-conditions-with-async-requests)
- [121: How do you cancel a stale fetch with AbortController?](#121-how-do-you-cancel-a-stale-fetch-with-abortcontroller)
- [122: How do you implement optimistic UI updates?](#122-how-do-you-implement-optimistic-ui-updates)
- [123: How do you combine x-teleport with focus trapping?](#123-how-do-you-combine-x-teleport-with-focus-trapping)
- [124: How do you make an Alpine.js dropdown accessible?](#124-how-do-you-make-an-alpinejs-dropdown-accessible)
- [125: How does Alpine work inside shadow DOM?](#125-how-does-alpine-work-inside-shadow-dom)
- [126: What are the trade-offs of Alpine.js compared with React for a content site?](#126-what-are-the-trade-offs-of-alpinejs-compared-with-react-for-a-content-site)
- [127: What are the trade-offs of Alpine.js compared with Vue?](#127-what-are-the-trade-offs-of-alpinejs-compared-with-vue)
- [128: When would you pick Alpine.js over htmx?](#128-when-would-you-pick-alpinejs-over-htmx)
- [129: What should you check when you migrate from Alpine.js v2 to v3?](#129-what-should-you-check-when-you-migrate-from-alpinejs-v2-to-v3)
- [130: Why did Alpine v3 drop support for Internet Explorer 11?](#130-why-did-alpine-v3-drop-support-for-internet-explorer-11)
- [131: How do you write end to end tests for Alpine.js components?](#131-how-do-you-write-end-to-end-tests-for-alpinejs-components)
- [132: How does x-trap work with the inert attribute?](#132-how-does-x-trap-work-with-the-inert-attribute)
- [133: How do you make the Escape key close a modal?](#133-how-do-you-make-the-escape-key-close-a-modal)
- [134: How do you build a command palette with Alpine?](#134-how-do-you-build-a-command-palette-with-alpine)
- [135: How do you build infinite scroll with x-intersect?](#135-how-do-you-build-infinite-scroll-with-x-intersect)
- [136: How do you build a sortable and filterable table in Alpine?](#136-how-do-you-build-a-sortable-and-filterable-table-in-alpine)
- [137: How do you handle dates and time zones in an Alpine UI?](#137-how-do-you-handle-dates-and-time-zones-in-an-alpine-ui)
- [138: How do you handle translated strings in Alpine templates?](#138-how-do-you-handle-translated-strings-in-alpine-templates)
- [139: How does Alpine work with a service worker or offline caching?](#139-how-does-alpine-work-with-a-service-worker-or-offline-caching)
- [140: How do you debug an expression that fails in production?](#140-how-do-you-debug-an-expression-that-fails-in-production)
- [141: How do you manage long lived stores and listeners?](#141-how-do-you-manage-long-lived-stores-and-listeners)
- [142: What can go wrong when server HTML and Alpine state disagree?](#142-what-can-go-wrong-when-server-html-and-alpine-state-disagree)
- [143: How do you keep Alpine templates safe from injected expressions?](#143-how-do-you-keep-alpine-templates-safe-from-injected-expressions)
- [144: How do you set up Alpine with a strict CSP?](#144-how-do-you-set-up-alpine-with-a-strict-csp)
- [145: How do you measure the cost of Alpine.js on a page?](#145-how-do-you-measure-the-cost-of-alpinejs-on-a-page)
- [146: How do you write a reusable Alpine.js plugin?](#146-how-do-you-write-a-reusable-alpinejs-plugin)
- [147: Why does the order of registration and directives matter?](#147-why-does-the-order-of-registration-and-directives-matter)
- [148: A page with a list of 5,000 items feels slow. What do you check?](#148-a-page-with-a-list-of-5000-items-feels-slow-what-do-you-check)
- [149: How would you build a modal with a focus trap, scroll lock and Escape key?](#149-how-would-you-build-a-modal-with-a-focus-trap-scroll-lock-and-escape-key)
- [150: A team wants to bring Alpine.js into a large legacy app. How do you roll it out?](#150-a-team-wants-to-bring-alpinejs-into-a-large-legacy-app-how-do-you-roll-it-out)

---

# Easy Questions (1-50)

## 1: What is Alpine.js?

Alpine.js is a small JavaScript framework for adding interactivity to HTML. You write the behavior right in the markup with attributes that start with `x-`, or with the `@` and `:` shorthands. It fits well with server rendered pages, because it adds state and behavior to HTML that already exists and does not need a build step or a client side router.

## 2: How do you add Alpine.js to a page without a build step?

Add a script tag with the `defer` attribute. Alpine starts itself once the page has loaded.

```html
<script
  defer
  src="https://cdn.jsdelivr.net/npm/alpinejs@3.x.x/dist/cdn.min.js"
></script>
```

Pin the exact version in production instead of a range, so an upgrade never lands by surprise.

## 3: What does x-data do?

`x-data` marks the start of an Alpine component. It takes an expression that returns an object. The keys of that object become reactive state, and functions on it become methods, that the markup inside the element can use.

```html
<div x-data="{ open: false }">
  <button @click="open = !open">Toggle</button>
  <p x-show="open">Hello</p>
</div>
```

## 4: How is x-data different from a Vue or React component?

Vue and React components are written in JavaScript files and compiled, and the template is separate from the logic. With Alpine, the state lives in an attribute on the HTML element. There is no virtual DOM and no compile step. Alpine is closer to a light layer over the DOM, so it works best for small to medium pieces of UI, not full single page apps.

## 5: What is x-show and how does it differ from x-if?

`x-show` toggles the CSS `display` property of an element. The element always stays in the DOM. `x-if` adds or removes the element from the DOM, and it must be used on a `<template>` tag. Use `x-show` for things that toggle often, and `x-if` when the content is expensive or should not exist at all until needed.

```html
<div x-data="{ show: false }">
  <div x-show="show">Shown with display</div>
  <template x-if="show">
    <div>Added to the DOM</div>
  </template>
</div>
```

## 6: What does x-text do?

`x-text` sets the text content of an element to the result of an expression. It escapes the value, so it is safe to use with user input.

```html
<div x-data="{ name: 'Sam' }">
  <span x-text="'Hello, ' + name"></span>
</div>
```

## 7: What does x-html do and what is the risk?

`x-html` sets the inner HTML of an element from an expression. It does not escape anything. If the value comes from a user or an untrusted API, an attacker can inject scripts, which is a cross site scripting (XSS) risk. Only use `x-html` with content you trust, or sanitize it first.

## 8: How do you bind an attribute with x-bind?

Use `x-bind:attribute` with an expression. The attribute gets the value of the expression, and it updates when the state changes.

```html
<div x-data="{ url: 'https://example.com' }">
  <a x-bind:href="url">Visit</a>
</div>
```

## 9: What is the shorthand for x-bind and x-on?

`:` is the shorthand for `x-bind:`, so `:href` means `x-bind:href`. `@` is the shorthand for `x-on:`, so `@click` means `x-on:click`. The shorthands are used everywhere in real projects, and both forms work the same way.

## 10: How do you listen to events with x-on?

Use `x-on:event` or `@event` and give it an expression or a method call. The `$event` variable holds the native event object.

```html
<div x-data="{ count: 0 }">
  <button @click="count++">Clicked <span x-text="count"></span> times</button>
</div>
```

## 11: What are event modifiers such as prevent and stop?

Modifiers come after the event name, separated by dots. `.prevent` calls `event.preventDefault()`, and `.stop` calls `event.stopPropagation()`. Other modifiers include `.self`, `.once`, `.window`, `.document` and `.outside`.

```html
<form @submit.prevent="save()">
  <button type="submit">Save</button>
</form>
```

## 12: What does .outside do with x-on?

`.outside` runs the handler when a click happens outside the element. It is the usual way to close a dropdown or a popup when the user clicks elsewhere. In Alpine v2 the same idea was called `.away`, and v3 renamed it to `.outside`.

```html
<div x-data="{ open: false }" @click.outside="open = false">
  <button @click="open = !open">Menu</button>
  <div x-show="open">Menu items</div>
</div>
```

## 13: How does x-model work?

`x-model` creates two way binding between a form field and a piece of state. When the user types, the state updates, and when the state changes, the field updates.

```html
<div x-data="{ email: '' }">
  <input type="email" x-model="email" />
  <p x-text="email"></p>
</div>
```

## 14: What are the x-model modifiers .lazy and .number?

`.lazy` syncs the value on the `change` event instead of on every `input` event. `.number` casts the value to a number. Without `.number`, the value is always a string, even for `type="number"` inputs.

```html
<input type="number" x-model.number="quantity" />
<input type="text" x-model.lazy="title" />
```

## 15: How do you loop over items with x-for?

Put `x-for` on a `<template>` tag. The syntax is `item in items`, or `(item, index) in items` when you need the index.

```html
<ul x-data="{ fruits: ['Apple', 'Pear', 'Plum'] }">
  <template x-for="(fruit, index) in fruits" :key="index">
    <li x-text="fruit"></li>
  </template>
</ul>
```

## 16: Why must x-for use a template element?

`x-for` repeats a block of markup for each item, and it needs a single template to copy. The `<template>` element is not rendered on the page, so only the copies show up in the DOM. Alpine requires one root element inside the template, so wrap the content in one element if needed.

## 17: Why and how should you use a key with x-for?

The `key` tells Alpine which DOM node belongs to which item. When the list changes, Alpine can move or reuse existing nodes instead of rebuilding them all. Use a stable unique value such as an id, not the array index, when items can be added, removed or reordered.

```html
<template x-for="todo in todos" :key="todo.id">
  <li x-text="todo.title"></li>
</template>
```

## 18: How does x-if work and why does it need a template?

`x-if` adds the template's content to the DOM when the expression is true, and removes it when the expression is false. The content must be wrapped in a `<template>` element, because Alpine has to keep the template in the DOM so it can create the content again later.

```html
<div x-data="{ loggedIn: false }">
  <template x-if="loggedIn">
    <p>Welcome back</p>
  </template>
</div>
```

## 19: What does x-init do?

`x-init` runs an expression once, when Alpine initializes the element. It is used for setup work such as fetching data or starting a timer.

```html
<div
  x-data="{ items: [] }"
  x-init="items = await (await fetch('/api/items')).json()"
>
  <template x-for="item in items" :key="item.id">
    <p x-text="item.name"></p>
  </template>
</div>
```

## 20: What does x-effect do?

`x-effect` runs an expression straight away and again every time a reactive value it reads changes. Alpine tracks the dependencies for you, so you do not list them.

```html
<div x-data="{ count: 0 }" x-effect="console.log('count is', count)">
  <button @click="count++">Add</button>
</div>
```

## 21: What does x-ref do and how do you use $refs?

`x-ref` gives an element a name. Inside the component, `$refs.name` returns that element, so you can read it or call its methods.

```html
<div x-data>
  <input x-ref="search" type="text" />
  <button @click="$refs.search.focus()">Focus search</button>
</div>
```

## 22: What is the $el magic property?

`$el` refers to the element that the current `x-data` scope is attached to. It is handy when a method needs to read or change its own element, for example to read a `data-*` attribute.

## 23: What does $dispatch do?

`$dispatch` sends a custom DOM event from the current element. The event bubbles up the DOM, so any ancestor can listen to it with `@event-name.window` or with an `x-on` on a parent. The second argument becomes the event's `detail`.

```html
<div x-data @notify.window="alert($event.detail.message)">
  <button @click="$dispatch('notify', { message: 'Saved' })">Save</button>
</div>
```

## 24: What is x-cloak for?

`x-cloak` hides an element until Alpine has initialized it. Alpine removes the attribute during init, so the raw template markup does not flash on the page before Alpine takes over. Add this CSS rule to make it work:

```html
<style>
  [x-cloak] {
    display: none !important;
  }
</style>
```

## 25: What does x-ignore do?

`x-ignore` tells Alpine to skip an element and everything inside it. Alpine will not evaluate any directives in that subtree. Use it when a part of the page contains text that looks like Alpine syntax, or when another library manages that area.

## 26: How do you bind a class conditionally in Alpine.js?

Use `:class` with an object. Each key is a class name and each value is a condition. You can also pass a string or an array.

```html
<div
  x-data="{ active: true, error: false }"
  :class="{ 'is-active': active, 'has-error': error }"
>
  Status
</div>
```

## 27: How do you bind a style attribute?

Use `:style` with an object of CSS properties, or with a string.

```html
<div x-data="{ color: 'teal' }" :style="{ color: color, fontWeight: 'bold' }">
  Styled text
</div>
```

## 28: How do you toggle a boolean attribute such as disabled?

Bind the attribute to a boolean. When the value is `false` or `null`, Alpine removes the attribute. When it is `true`, the attribute is added.

```html
<div x-data="{ busy: true }">
  <button :disabled="busy">Submit</button>
</div>
```

## 29: What is x-transition and how do you use it?

`x-transition` adds enter and leave transitions to elements that are shown or hidden with `x-show` or `x-if`. You can use it on its own for a default fade and scale, or set the classes yourself with `x-transition:enter`, `x-transition:enter-start`, `x-transition:enter-end`, `x-transition:leave`, `x-transition:leave-start` and `x-transition:leave-end`.

```html
<div x-data="{ open: false }">
  <button @click="open = !open">Toggle</button>
  <div x-show="open" x-transition>Panel</div>
</div>
```

## 30: How do you run code when a value changes with $watch?

Call `$watch` with the property name and a callback. The callback gets the new value and the old value. Alpine calls it when the value changes.

```html
<div
  x-data="{ query: '' }"
  x-init="$watch('query', value => console.log('Search:', value))"
>
  <input x-model="query" />
</div>
```

## 31: What does $nextTick do?

`$nextTick` runs a callback after Alpine has updated the DOM for the current changes. Use it when you need to read or focus an element that depends on a state change that has not rendered yet. It also returns a promise.

```html
<div x-data="{ editing: false }">
  <button @click="editing = true; $nextTick(() => $refs.field.focus())">
    Edit
  </button>
  <input x-ref="field" x-show="editing" />
</div>
```

## 32: What is the difference between x-show and x-if for performance?

`x-show` is cheap to toggle, because it only changes a CSS property, but the hidden content still exists and any bindings inside it still run. `x-if` costs more on each toggle, because it creates and destroys DOM nodes, but hidden content costs nothing. Pick `x-show` for frequent toggles and `x-if` for heavy content that is rarely needed.

## 33: How do you reuse component logic with Alpine.data?

`Alpine.data` registers a named component. The name can then be used in `x-data`. Register it inside an `alpine:init` listener so it is ready before Alpine starts.

```html
<script>
  document.addEventListener("alpine:init", () => {
    Alpine.data("counter", () => ({
      count: 0,
      increment() {
        this.count++;
      },
    }));
  });
</script>

<div x-data="counter">
  <button @click="increment()" x-text="count"></button>
</div>
```

## 34: What is a global store and how do you create one?

A store is shared state that any component on the page can read and write. Create it with `Alpine.store` inside an `alpine:init` listener.

```html
<script>
  document.addEventListener("alpine:init", () => {
    Alpine.store("cart", {
      items: 0,
      add() {
        this.items++;
      },
    });
  });
</script>
```

## 35: How do you access a store from markup?

Use `$store.name`. The store's properties and methods are available as if they were part of the component.

```html
<button @click="$store.cart.add()">
  Cart (<span x-text="$store.cart.items"></span>)
</button>
```

## 36: What does x-id do?

`x-id` creates scoped ids for elements inside a component, so you can wire up labels and inputs without clashing with ids elsewhere on the page. Inside the component, `$id('name')` returns a unique id that you can use in `for` and `id` attributes.

```html
<div x-data x-id="['email']">
  <label :for="$id('email')">Email</label>
  <input :id="$id('email')" type="email" />
</div>
```

## 37: How do you call Alpine.start or delay initialization?

By default Alpine starts itself after the page loads. If you need to load data or other code first, set `window.deferLoadingAlpine` before the Alpine script runs. Alpine passes you a `start` function, and you call it when you are ready.

```html
<script>
  window.deferLoadingAlpine = (start) => {
    loadSettings().then(() => start());
  };
</script>
<script
  defer
  src="https://cdn.jsdelivr.net/npm/alpinejs@3.x.x/dist/cdn.min.js"
></script>
```

## 38: What is the alpine:init event used for?

Alpine dispatches an `alpine:init` event on the document before it starts. Listeners for this event are the right place to register components with `Alpine.data`, stores with `Alpine.store`, custom directives and plugins. Registering them later can cause errors, because components may already be initialized.

## 39: What does $root refer to?

`$root` is the element that carries the `x-data` attribute for the current component. It is useful inside nested markup when you need to reach the component's top element, for example to query child elements with `querySelector`.

## 40: What does $data return?

`$data` returns the reactive data object of the current component, which is the object created by `x-data`. You rarely need it, but it is useful when you want to pass the whole state to a helper function.

## 41: How do you use the event object inside x-on?

The native event is available as `$event` inside any `x-on` expression. Use it to read the key pressed, the target, or the custom `detail` of an event sent with `$dispatch`.

```html
<input @keydown="console.log($event.key)" />
```

## 42: What is the difference between @click and x-on:click?

Nothing in behavior. `@click` is the shorthand for `x-on:click`. Most codebases use the shorthand because it is shorter, but both are valid and both support the same modifiers.

## 43: How do you handle keyboard events like Enter?

Add a key modifier after the event name. Alpine supports modifiers such as `.enter`, `.escape`, `.space`, `.arrow-up` and `.arrow-down`.

```html
<input @keydown.enter="submit()" @keydown.escape="clear()" />
```

## 44: What does the .window modifier do?

`.window` attaches the listener to the global `window` object instead of the element. It is useful for keyboard shortcuts or for listening to events that bubble up to the window, such as custom events from other parts of the page.

```html
<div x-data="{ open: false }" @keydown.window.escape="open = false">
  <div x-show="open">Modal</div>
</div>
```

## 45: What is the .once modifier?

`.once` runs the handler only the first time the event fires. After that, the listener is removed. It is handy for one time actions, such as a tracking call on the first click.

```html
<button @click.once="trackFirstClick()">Start</button>
```

## 46: What are .debounce and .throttle modifiers?

`.debounce` waits until the events stop for a set time before it runs the handler, and `.throttle` runs the handler at most once in a set time. Both take a time such as `.debounce.300ms`. Debounce suits search boxes, and throttle suits scroll or resize handlers.

```html
<input @input.debounce.300ms="search($event.target.value)" />
```

## 47: How do you combine an x-data object with methods?

Put the methods on the same object as the state. Inside a method you can read other state with `this`, and in the markup you call methods by name.

```html
<div
  x-data="{
  count: 0,
  increment() { this.count++; },
  reset() { this.count = 0; }
}"
>
  <button @click="increment()">+</button>
  <button @click="reset()">Reset</button>
  <span x-text="count"></span>
</div>
```

## 48: What happens if you refer to a property missing from x-data?

Alpine evaluates expressions in the component's scope. If a name is not in `x-data`, Alpine looks at parent scopes and then at the global scope. If the name is still not found, the expression throws a `ReferenceError` in the browser console, and the directive does not work. Check the console first when a directive seems to do nothing.

## 49: How do you nest x-data scopes and what can child scopes access?

A child element with its own `x-data` gets its own state. The child can read the parent's state, because Alpine looks up the scope chain. Keep state in the smallest scope that needs it, and avoid shadowing names from parents, which makes code hard to read.

```html
<div x-data="{ theme: 'dark' }">
  <div x-data="{ open: false }">
    <span x-text="theme"></span>
    <button @click="open = !open">Toggle</button>
  </div>
</div>
```

## 50: Why do teams often use Alpine.js with server rendered HTML?

Server rendered pages are fast to load and good for SEO, but they need some interactivity, such as menus, tabs, and forms with live validation. Alpine adds that behavior with small attributes and no client side routing or build pipeline, so the server keeps the main rendering work. Plain HTML still shows up if the script fails to load.

# Moderate Questions (51-100)

## 51: How do you persist state across page loads with $persist?

Install the Persist plugin (`@alpinejs/persist`) and load it before Alpine. Wrap the default value with `$persist` and give it a key with `.as()`. The value is stored in `localStorage` by default, and you can change it with `.using(sessionStorage)`.

```html
<div x-data="{ open: $persist(false).as('sidebar-open') }">
  <button @click="open = !open">Sidebar</button>
</div>
```

## 52: How do you use x-intersect?

The Intersect plugin (`@alpinejs/intersect`) runs an expression when the element enters the viewport. Add `.once` so it runs only one time. It is a simple way to lazy load images or to start an animation when a section scrolls into view.

```html
<section x-data="{ loaded: false }" x-intersect.once="loaded = true">
  <p x-show="loaded">This section came into view.</p>
</section>
```

## 53: How do you mask an input with x-mask?

The Mask plugin (`@alpinejs/mask`) formats input as the user types. Each `9` in the pattern stands for a digit, and `a` stands for a letter. `x-mask:dynamic` lets you pick a pattern from the typed value, which is useful for card numbers.

```html
<input x-mask="999-999-9999" placeholder="555-555-5555" />
```

## 54: How do you trap focus in a modal with x-trap?

The Focus plugin (`@alpinejs/focus`) provides `x-trap`. Bind it to the open state, and while it is true, Tab and Shift+Tab stay inside the element. Add `.noscroll` to stop the page from scrolling, or `.inert` to make the rest of the page inert.

```html
<div x-data="{ open: true }">
  <div x-show="open" x-trap="open">
    <input type="text" placeholder="First field" />
    <button @click="open = false">Close</button>
  </div>
</div>
```

## 55: How does x-collapse work?

The Collapse plugin (`@alpinejs/collapse`) animates the height of an element when `x-show` changes it. The content slides open and closed instead of appearing at once. Use it on the element that also has `x-show`.

```html
<div x-data="{ open: false }">
  <button @click="open = !open">Details</button>
  <div x-show="open" x-collapse>Animated content</div>
</div>
```

## 56: How do you sort a list by drag and drop with x-sort?

The Sort plugin (`@alpinejs/sort`) adds drag and drop sorting to a list. Put `x-sort` on the list container and `x-sort:item` on each item. The plugin calls your handler with the item's key and its new position, so you can save the order on the server.

## 57: How do you use x-anchor?

The Anchor plugin (`@alpinejs/anchor`) positions a floating element next to a reference element, like a dropdown next to its button. It handles flipping and staying inside the viewport. Put `x-anchor` on the floating element and give it the reference element.

```html
<div x-data="{ open: false }">
  <button x-ref="button" @click="open = !open">Options</button>
  <div x-show="open" x-anchor.bottom-start="$refs.button">Menu</div>
</div>
```

## 58: How does x-resize work?

The Resize plugin (`@alpinejs/resize`) runs an expression when the size of an element changes. It is used for layout logic that CSS cannot express, such as switching a chart between two layouts. Check the plugin docs for the exact arguments, because they have changed between releases.

## 59: How do you use Alpine.morph?

The Morph plugin (`@alpinejs/morph`) provides `Alpine.morph`, which updates a DOM tree to match new HTML while keeping existing nodes and their Alpine state where possible. It is useful when a server sends fresh HTML fragments and you want to avoid losing focus or state. Call it with the element and the new markup.

## 60: How do you build a custom directive with Alpine.directive?

Call `Alpine.directive` with a name and a callback. The callback receives the element, an object with `value`, `modifiers` and `expression`, and utilities such as `evaluate` and `cleanup`. Register the directive inside an `alpine:init` listener.

```html
<script>
  document.addEventListener("alpine:init", () => {
    Alpine.directive("uppercase", (el) => {
      el.style.textTransform = "uppercase";
    });
  });
</script>

<p x-uppercase>hello</p>
```

## 61: What is Alpine.magic and when do you write one?

`Alpine.magic` adds a new `$name` property that every component can use. Write one when the same helper, such as a date formatter or a currency formatter, is needed in many templates. Register it inside `alpine:init`.

```html
<script>
  document.addEventListener("alpine:init", () => {
    Alpine.magic("money", () => (value) => `$${value.toFixed(2)}`);
  });
</script>

<span x-text="$money(19.5)"></span>
```

## 62: What does Alpine.bind do?

`Alpine.bind` creates a reusable object of attributes, event listeners and directives. You use it with `x-bind="name"`. This keeps repeated attribute sets, such as the attributes for a button, in one place.

```html
<script>
  document.addEventListener("alpine:init", () => {
    Alpine.bind("CloseButton", () => ({
      type: "button",
      "@click"() {
        this.open = false;
      },
    }));
  });
</script>

<div x-data="{ open: true }">
  <button x-bind="CloseButton">Close</button>
</div>
```

## 63: How do you teleport markup with x-teleport?

`x-teleport` moves the content of a `<template>` to another place in the DOM, such as the end of the body. It is used for modals and tooltips that must not be clipped by a parent with `overflow: hidden`. The template's state still belongs to the component that declared it.

```html
<div x-data="{ open: false }">
  <button @click="open = true">Open</button>
  <template x-teleport="body">
    <div x-show="open" class="modal">Modal content</div>
  </template>
</div>
```

## 64: How does x-modelable let you build custom input components?

`x-modelable` names the state property that an outer `x-model` should bind to. A component can declare `x-modelable="value"`, and a parent can then use `x-model` on the component's element. This lets you build a custom input that works with `x-model` just like a native field.

## 65: How do you fetch data from an API inside Alpine.js?

Call `fetch` in a method and store the result in state. Set a loading flag and handle errors, so the UI can show a spinner or a message.

```html
<div
  x-data="{
  users: [],
  loading: true,
  error: null,
  async load() {
    try {
      const res = await fetch('/api/users');
      if (!res.ok) throw new Error('Request failed');
      this.users = await res.json();
    } catch (e) {
      this.error = e.message;
    } finally {
      this.loading = false;
    }
  }
}"
  x-init="load()"
>
  <p x-show="loading">Loading...</p>
  <p x-show="error" x-text="error"></p>
</div>
```

## 66: How do you use $watch with a nested property?

Pass a dotted path as the first argument. Alpine watches that property and calls the callback when it changes.

```html
<div
  x-data="{ user: { name: 'Ann' } }"
  x-init="$watch('user.name', v => console.log(v))"
>
  <input x-model="user.name" />
</div>
```

## 67: How do you handle a form submit without reloading the page?

Use `@submit.prevent` on the form. The modifier stops the browser's default submit, and your method sends the data with `fetch`.

```html
<form
  x-data="{ name: '' }"
  @submit.prevent="await fetch('/api/save', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ name })
})"
>
  <input x-model="name" />
  <button>Save</button>
</form>
```

## 68: How do you share state between two components on a page?

Use a store, or dispatch and listen for custom events. A store is best when many components read the same data. Events work for one way messages, such as "an item was added", where the sender does not need to know who listens.

## 69: How does x-transition handle enter and leave classes?

Alpine applies the enter classes during the show transition and the leave classes during the hide transition. Each phase has a start class and an end class. Alpine adds the start class, then moves to the end class, and removes the classes when the transition ends. Setting these classes gives you full control with your own CSS.

```html
<div
  x-show="open"
  x-transition:enter="transition ease-out duration-200"
  x-transition:enter-start="opacity-0 scale-95"
  x-transition:enter-end="opacity-100 scale-100"
>
  Panel
</div>
```

## 70: How do you use transition modifiers like duration and opacity?

Modifiers on `x-transition` set the timing and the effects without any classes. `.duration.300ms` sets the length, `.opacity` fades, `.scale` scales, and `.origin.top` sets where the scale starts.

```html
<div x-show="open" x-transition.opacity.duration.300ms>Fading panel</div>
```

## 71: How do you use x-bind with object syntax for multiple attributes?

Pass an object to `x-bind` with no attribute name. Each key becomes an attribute, and each value is its value. Use this for a set of attributes that come from one source.

```html
<div
  x-data="{ attrs: { id: 'panel', role: 'dialog', 'aria-modal': 'true' } }"
  x-bind="attrs"
>
  Dialog
</div>
```

## 72: How do you pass server data into x-data safely?

Render the data as JSON inside a `<script>` tag, or as a JSON string in a `data-` attribute, and parse it in `x-data`. Escape the output with your template engine so the value cannot break out of the script. Never build the expression text from raw user input.

```html
<script>
  window.initialUser = { name: "Ann", role: "admin" };
</script>
<div x-data="{ user: window.initialUser }">
  <span x-text="user.name"></span>
</div>
```

## 73: How do you use x-for with an index?

Use the two name form `(item, index) in items`. The index starts at zero.

```html
<template x-for="(task, index) in tasks" :key="task.id">
  <li x-text="(index + 1) + '. ' + task.title"></li>
</template>
```

## 74: How do you use nested x-for loops?

Put one `<template x-for>` inside another. The inner loop can read the outer item, and each loop needs its own key.

```html
<template x-for="group in groups" :key="group.id">
  <div>
    <h2 x-text="group.name"></h2>
    <template x-for="item in group.items" :key="item.id">
      <p x-text="item.label"></p>
    </template>
  </div>
</template>
```

## 75: How do you build a dropdown with keyboard navigation?

Keep the open state and the highlighted index in `x-data`. Use `@keydown.arrow-down` and `@keydown.arrow-up` to change the index, `@keydown.enter` to choose the item, and `@keydown.escape` to close. Bind `:class` to highlight the active item, and use `$refs` to scroll it into view.

## 76: How do you make labels and inputs accessible with x-id?

Use `x-id` to create ids that stay unique. Link each label to its input with `for` and `id`, and use `aria-describedby` for hints or errors. Screen readers then announce the label when the input gets focus.

```html
<div x-data x-id="['name', 'hint']">
  <label :for="$id('name')">Name</label>
  <input :id="$id('name')" :aria-describedby="$id('hint')" />
  <p :id="$id('hint')">Use your full name.</p>
</div>
```

## 77: How do you test Alpine.js components?

Test them in a real browser with Playwright or Cypress. Load the page, click the controls, and check the DOM. This covers Alpine's directives and the real timing of transitions. For logic that lives in `Alpine.data` functions, you can also unit test the plain functions with Vitest or Jest, because they are ordinary JavaScript objects.

## 78: How do you use Alpine.js with a site that has a strict content security policy?

Use the CSP build, `@alpinejs/csp`. The standard build evaluates expressions with `new Function`, which a CSP that forbids `unsafe-eval` blocks. The CSP build parses expressions without `eval`, but it supports fewer expression forms, so move complex logic into `Alpine.data` components and keep the markup simple.

## 79: How do you use Alpine.js with Vite or npm instead of a CDN script?

Install the package with `npm install alpinejs`, import it, expose it on `window` if other scripts need it, and call `Alpine.start()`.

```javascript
import Alpine from "alpinejs";

window.Alpine = Alpine;
Alpine.start();
```

Import plugins the same way and register them with `Alpine.plugin` before starting.

## 80: How do you use Alpine.js with Livewire?

Livewire ships its own copy of Alpine, so you do not need a second script tag. Use Alpine for local UI state, such as toggles and dropdowns, and let Livewire handle server state. Use `$wire` inside Alpine expressions to call Livewire methods or read properties when the server state is needed.

## 81: How do you use Alpine.js with htmx?

htmx replaces parts of the page with new HTML from the server. Alpine watches the DOM with a MutationObserver, so it initializes new elements that contain directives as they arrive. Keep the server fragment valid, and be careful with `x-data` on the swapped element, because that resets its state.

## 82: How do you structure server rendered templates that use Alpine?

Keep the HTML that the server renders plain and readable, and add Alpine attributes only where there is behavior. Move longer logic into `Alpine.data` components in a separate JavaScript file, and reference them by name in the template. This keeps templates short and lets you test the logic without rendering a page.

## 83: How do you show a loading state for an async action?

Set a `loading` flag before the request, clear it in a `finally` block, and bind it to the button and to a spinner. Disabling the button during the request prevents double submits.

```html
<div
  x-data="{ loading: false, async save() {
  this.loading = true;
  try { await fetch('/api/save', { method: 'POST' }); }
  finally { this.loading = false; }
} }"
>
  <button :disabled="loading" @click="save()">
    <span x-show="!loading">Save</span>
    <span x-show="loading">Saving...</span>
  </button>
</div>
```

## 84: How do you debounce a search input?

Use the `.debounce` modifier on `x-on:input`, or on `x-model` with `x-model.debounce`. The modifier delays the update until the typing stops for the given time.

```html
<input x-model.debounce.400ms="query" @input="search()" />
```

## 85: How does Alpine handle elements added to the DOM after the page loads?

Alpine uses a MutationObserver. When new elements with Alpine attributes are added, Alpine initializes them automatically. This is why server swaps and client side inserts usually work without any extra code.

## 86: What happens to Alpine state when an element with x-data is removed from the DOM?

Alpine cleans up the effects, watchers and listeners that belong to that component when its element is removed. You should still clean up anything your own code created outside Alpine, such as timers, subscriptions or listeners on `window`. Use the `cleanup` helper inside a custom directive for this.

## 87: How do you use $dispatch to talk between siblings?

A sibling cannot see another sibling's state, but both can share a common ancestor. The sender calls `$dispatch` and the event bubbles up. The ancestor or the window listens for it, and the receiver updates its own state. Use `.window` when the sender and receiver have no common parent.

```html
<div x-data="{ count: 0 }" @cart-add.window="count++">
  <span x-text="count"></span>
</div>
<button @click="$dispatch('cart-add')">Add</button>
```

## 88: How do you use await inside x-init?

Alpine supports `await` in expressions that run inside `x-init` and `x-on`. Write the code as an async method and call it from `x-init` so the logic stays in one place and the markup stays short.

```html
<div
  x-data="{ items: [], async init() { this.items = await (await fetch('/api/items')).json(); } }"
  x-init="init()"
>
  <template x-for="item in items" :key="item.id">
    <p x-text="item.name"></p>
  </template>
</div>
```

## 89: How do you listen for a keyboard shortcut across the whole page?

Add `.window` to the key listener. This listens on the window, so the shortcut works no matter which element has focus.

```html
<div x-data="{ open: false }" @keydown.window.ctrl.k.prevent="open = true">
  <div x-show="open">Command palette</div>
</div>
```

## 90: How do you animate a dropdown that opens and closes?

Use `x-show` with `x-transition` for the enter and leave animation, and `x-collapse` if the content should slide. Close the menu with `@click.outside` and with the Escape key, so it closes in every common way a user expects.

## 91: How do you debounce an update to a global store?

Wrap the update in a method on the store, and use a timer inside the store. This keeps the timing logic in one place, and every component that calls the method gets the same behavior.

```html
<script>
  document.addEventListener("alpine:init", () => {
    Alpine.store("search", {
      query: "",
      timer: null,
      setQuery(value) {
        clearTimeout(this.timer);
        this.timer = setTimeout(() => {
          this.query = value;
        }, 300);
      },
    });
  });
</script>
```

## 92: How does one component update a store used by another?

Both components read and write the same object with `$store.name`. When one component changes a property, the other one updates, because Alpine tracks the store as reactive state. Use a method on the store for changes that need validation or several steps, so the logic is not copied into each component.

## 93: How do you scope a store's methods and state?

Give each store a clear name and keep its state and methods together in one object. Avoid storing the same data in two stores. If a value only matters to one component, keep it in that component's `x-data` instead.

## 94: How do you use x-ref inside a loop?

`x-ref` on an element in a loop gives every copy the same name, and `$refs` then points to the last one. To work with one copy, pass the element directly with `$el` or use the index to look up the right element.

```html
<template x-for="item in items" :key="item.id">
  <button @click="$el.focus()" x-text="item.name"></button>
</template>
```

## 95: How do you reset a form with Alpine.js?

Keep the field values in `x-data`, and write a `reset` method that sets each one back to its default. Bind the fields with `x-model`, so the reset updates the screen. Calling `form.reset()` only clears the native DOM and can disagree with Alpine's state.

```html
<form
  x-data="{ name: '', email: '', reset() { this.name = ''; this.email = ''; } }"
>
  <input x-model="name" />
  <input x-model="email" />
  <button type="button" @click="reset()">Clear</button>
</form>
```

## 96: How do you handle checkboxes that feed an array with x-model?

Bind several checkboxes with the same `x-model` to one array. Alpine adds the value of each checked box to the array, and removes it when the box is unchecked. Give each box a `value` attribute.

```html
<div x-data="{ colors: [] }">
  <label><input type="checkbox" value="red" x-model="colors" /> Red</label>
  <label><input type="checkbox" value="blue" x-model="colors" /> Blue</label>
  <p x-text="colors.join(', ')"></p>
</div>
```

## 97: How do you use a select element with x-model?

Put `x-model` on the `<select>`. Its value matches the `value` attribute of the selected option. Use `.number` if the option values are numbers.

```html
<div x-data="{ size: 'm' }">
  <select x-model="size">
    <option value="s">Small</option>
    <option value="m">Medium</option>
    <option value="l">Large</option>
  </select>
</div>
```

## 98: How do you handle a failed fetch in Alpine?

Wrap the request in `try`/`catch`, check `response.ok`, and store the error in state so the template can show a message. A `fetch` call does not throw on HTTP errors like 404 or 500, so the `ok` check is required.

## 99: How do you keep state in localStorage without the Persist plugin?

Read the value in `x-data` when the component starts, and write it back with `$watch`. This works, but the Persist plugin does the same job with less code and handles the key and the default value for you.

```html
<div
  x-data="{ theme: localStorage.getItem('theme') || 'light' }"
  x-init="$watch('theme', v => localStorage.setItem('theme', v))"
>
  <button
    @click="theme = theme === 'light' ? 'dark' : 'light'"
    x-text="theme"
  ></button>
</div>
```

## 100: What are common mistakes beginners make with Alpine.js?

Common mistakes include forgetting `template` on `x-if` and `x-for`, using the index as the key in lists that change, using `x-html` with untrusted data, putting large logic inside attributes, registering `Alpine.data` or stores too late, and expecting `fetch` to throw on HTTP errors. Most of these show up as a console error or a directive that silently does nothing, so check the console first.

# Advanced Questions (101-150)

## 101: How does Alpine's reactivity system work?

Alpine v3 uses a reactivity system based on proxies, adapted from the Vue reactivity package. When you read a property inside an effect, Alpine records that dependency. When the property changes, the affected effects run again. This is why you do not list dependencies yourself, and why code outside a proxy does not trigger updates.

## 102: How are effects and dependencies tracked?

Each directive that reads state creates an effect. While the effect runs, Alpine records every reactive property it reads. The effect is subscribed to those properties. If a property is written, Alpine queues the effects that depend on it and runs them. Effects that no longer read a property are not subscribed to it, so the tracking stays accurate even when expressions change.

## 103: How does initialization order work for nested x-data scopes?

Alpine walks the DOM top down. It initializes the outer `x-data` scope first, then the inner ones, and it runs directives on each element in attribute order for that element. This means a child can read the parent's state during its own init, but the parent's `x-init` may not have run yet if the child depends on it. Keep setup in one place, or use stores for shared startup data.

## 104: How does Alpine react to DOM changes it did not cause?

Alpine uses a MutationObserver on the document. When elements are added, it initializes any Alpine attributes inside them. When elements are removed, it tears down their effects and listeners. This is why third party code that inserts markup usually works, as long as the inserted markup is valid.

## 105: What is the role of the MutationObserver in Alpine?

The MutationObserver is how Alpine knows about new or removed nodes after the first init. Without it, Alpine would need a manual init call for every DOM change. The cost is that very large DOM updates trigger a lot of observer work, so avoid replacing huge subtrees on every small change.

## 106: How does Alpine decide which directive runs first?

Alpine has an internal priority for directives. For example, `x-data` runs before any directive that reads its state, and `x-if` and `x-for` are handled before attribute bindings on their elements, because they decide whether the element exists. Within one element, Alpine sorts directives by this priority rather than by their order in the markup. Do not rely on attribute order for correctness.

## 107: How does x-for update the DOM when the list changes?

Alpine compares the old and new lists using the `key` values. Items that still exist keep their DOM nodes and state. New items get new nodes, and removed items have their nodes removed. Items that moved are reordered without rebuilding. Without a key, Alpine falls back to index based matching, which can reuse the wrong node when items are inserted or removed.

## 108: How does x-effect differ from $watch in dependency tracking?

`x-effect` tracks every reactive property it reads inside its expression, and it runs again when any of them change. `$watch` watches one specific property path, and gives you the new and old values. Use `$watch` when you need the old value or want to watch one path, and `x-effect` when the side effect uses several values together.

## 109: How would you write a custom directive that cleans up after itself?

Use the `cleanup` helper that Alpine passes to the directive callback. Register each listener or timer, and add a cleanup function for each one, so Alpine runs it when the element leaves the DOM.

```html
<script>
  document.addEventListener("alpine:init", () => {
    Alpine.directive("tick", (el, { expression }, { evaluate, cleanup }) => {
      const id = setInterval(() => evaluate(expression), 1000);
      cleanup(() => clearInterval(id));
    });
  });
</script>

<div x-data="{ n: 0 }" x-tick="n++"></div>
```

## 110: How do you avoid memory leaks with event listeners in custom code?

Remove every listener that you add outside Alpine. Store the handler reference, call `removeEventListener` in the cleanup function, and avoid closing over large objects that outlive the element. Long lived stores and window listeners are the usual source of leaks, so keep their count small and remove them when they are no longer needed.

## 111: What does the CSP build change in behavior?

The CSP build does not use `new Function` or `eval` to run expressions. Instead, it parses a limited expression syntax. Some forms that the standard build accepts, such as more complex inline expressions, are not available, and you should move that logic into `Alpine.data` component functions. Check the CSP build docs for the supported syntax before you migrate a large app.

## 112: How would you structure a large Alpine.js app?

Group the code by feature, not by directive type. Put each feature's components in `Alpine.data` in one file, keep shared state in a few stores, and use events for communication between features. Keep templates close to the server, and use one `alpine:init` file to register everything in one place. This keeps the app easy to test and easy for a new developer to read.

## 113: How do you handle security when rendering untrusted content?

Use `x-text` for any user provided text, because it escapes the value. Avoid `x-html` with untrusted data. If you must render HTML from users, sanitize it on the server with a trusted library, and keep the allowed tags and attributes strict. Also avoid building expression strings from user input, because Alpine evaluates the attribute text as code.

## 114: How do you find performance problems in an Alpine.js page?

Use the browser's performance tools to find long tasks and frequent layout changes. Check for big `x-for` lists without keys, watchers that run on every keystroke, and large numbers of elements with `x-show` that could use `x-if`. Measure before and after each change, because most Alpine pages are fast and the problem is usually in the markup or in the server data size.

## 115: How do you use Alpine.js with Web Components?

Alpine works on the regular DOM, so a custom element can use Alpine attributes inside its light DOM, which is the children you place in the element. Start Alpine once for the page, and make sure the custom element's content is in the document when Alpine scans it. Keep the state in the custom element or in a store, and test the element in each browser you support.

## 116: How do you avoid a flash of unstyled or raw markup before Alpine starts?

Add `x-cloak` to elements that should be hidden until Alpine runs, with the matching CSS rule. Load the script with `defer` near the end of the body or in the head, so it does not block the first paint. Render the server's default state so the page looks right even before any JavaScript runs.

## 117: How does Alpine behave with Turbo or other page navigation libraries?

Those libraries swap the page body without a full reload. Alpine needs to start for the new content, and scripts that were already loaded will not run again. Common problems are duplicate registrations, state that carries over between pages, and listeners on `document` that pile up. Check the integration guide for the library you use, and register components in a way that is safe to run more than once.

## 118: How do you keep a large set of components maintainable?

Register each component once with `Alpine.data`, and give it a clear name. Keep the template markup short, and move shared behavior into one helper or magic property. Write a small test for each component's logic. A new component should look like the others, so a reader can follow it without guessing how state is set up.

## 119: How do you design a multi step form in Alpine.js?

Keep the current step and the form data in one `x-data` object. Show each step with `x-show` or `x-if`, and add a `next` and `back` method that validates the current step before it moves. Submit all the data at the end with one request. Save the state with `$persist` if users might leave and come back.

## 120: How do you handle race conditions with async requests?

When the user types quickly, several requests can be in flight, and an older response can arrive after a newer one. Keep a counter or a request id in state, and ignore responses that are not the latest one. Another option is to cancel the old request with `AbortController`, so its response never arrives.

## 121: How do you cancel a stale fetch with AbortController?

Keep one controller in state. Before each new request, abort the previous one, and pass the new controller's `signal` to `fetch`. Catch the `AbortError` and ignore it, because the abort is expected.

```html
<div
  x-data="{
  controller: null,
  results: [],
  async search(q) {
    this.controller?.abort();
    this.controller = new AbortController();
    try {
      const res = await fetch('/api/search?q=' + encodeURIComponent(q), { signal: this.controller.signal });
      this.results = await res.json();
    } catch (e) {
      if (e.name !== 'AbortError') throw e;
    }
  }
}"
>
  <input @input.debounce.300ms="search($event.target.value)" />
</div>
```

## 122: How do you implement optimistic UI updates?

Update the state right away, then send the request. If the request fails, roll back the state and show an error. Keep a copy of the old value before the change so the rollback is simple. This makes the UI feel fast, but the rollback path must be tested, because users see the wrong state until the request finishes.

## 123: How do you combine x-teleport with focus trapping?

Teleport moves the modal to the end of the body, so the modal's `x-trap` must be on the teleported element, and it should use the same open state as the button. Give the dialog `role="dialog"` and `aria-modal="true"`. Return focus to the button that opened the modal when it closes, so keyboard users do not lose their place.

## 124: How do you make an Alpine.js dropdown accessible?

Use a button with `aria-expanded` and `aria-controls`, and a list with `role="menu"` or a plain list of links, depending on the pattern. Bind `aria-expanded` to the open state. Support the Escape key to close, the arrow keys to move between items, and focus return to the button when the menu closes. Test with a screen reader, because visual tests do not show missing labels or wrong roles.

## 125: How does Alpine work inside shadow DOM?

Alpine scans the regular document tree, and its DOM handling is built around that tree. Shadow DOM can work for simple cases, but you should test it in every browser you support, and check the docs for the version you use. If you need reliable encapsulation with Alpine, a simpler choice is often to keep Alpine out of the shadow root and pass data in through attributes.

## 126: What are the trade-offs of Alpine.js compared with React for a content site?

Alpine is smaller, needs no build step, and fits server rendered pages, so it loads quickly and is easy for a content team to edit. React gives a richer component model, strong typing support, and a large ecosystem, but it needs a build and more code on the client. For a content site with a few interactive parts, Alpine usually costs less. For a complex app with many views and shared state, React or Vue is often a better fit.

## 127: What are the trade-offs of Alpine.js compared with Vue?

Vue and Alpine share the same reactive style, but Vue is a full framework with single file components, a router, and a build step. Alpine works without any of that, and it lives in the HTML. Use Vue for an app with rich client side behavior and many components. Use Alpine when the server renders most of the page and only small parts need state.

## 128: When would you pick Alpine.js over htmx?

htmx fetches HTML from the server and swaps it into the page, so the server owns most of the state. Alpine keeps state in the browser. Pick htmx when the server should decide what the page shows after each action, and Alpine when the behavior is local, such as menus, tabs, and client side validation. Many projects use both: htmx for server updates and Alpine for the local behavior around them.

## 129: What should you check when you migrate from Alpine.js v2 to v3?

Read the upgrade guide first. The main areas to check are the reactivity changes that came with the rewrite, the removal of Internet Explorer 11 support, the renaming of `.away` to `.outside`, the way stores and components are registered inside `alpine:init`, and the plugins, which now come as separate packages. Test each interactive part, because a behavior change in one directive may look fine on the surface but break a rare case.

## 130: Why did Alpine v3 drop support for Internet Explorer 11?

v3 rewrote the reactive core on modern browser features, which IE11 does not support. Keeping IE11 would have meant shipping a larger build with polyfills for every user. Teams that still need IE11 should stay on v2 or use a polyfill strategy, and they should check their analytics before they decide.

## 131: How do you write end to end tests for Alpine.js components?

Use Playwright or Cypress to drive the page. Test the user flow, not the internal state. For example, open a dropdown, press the arrow keys, and check the highlighted item and the `aria-expanded` value. Keep the test data in the server or in a fixture, and wait for the visible result rather than fixed timers.

## 132: How does x-trap work with the inert attribute?

With the `.inert` modifier, `x-trap` marks the content outside the trapped element as inert, so keyboard focus and screen readers cannot reach it. This is stronger than only moving focus, because clicks and tabbing both stop at the boundary. Use it for modals, and check that the page still works after the modal closes.

## 133: How do you make the Escape key close a modal?

Listen for `keydown.escape` on the window while the modal is open. Put the listener on the element that contains the modal's state, with `.window` so it works no matter where focus is. Use `x-trap` for the focus part, and make sure the close action also returns focus to the trigger.

```html
<div x-data="{ open: false }" @keydown.window.escape="open = false">
  <button @click="open = true">Open</button>
  <div x-show="open" x-trap="open" role="dialog" aria-modal="true">
    <p>Dialog content</p>
    <button @click="open = false">Close</button>
  </div>
</div>
```

## 134: How do you build a command palette with Alpine?

Keep the query, the list of commands, and the highlighted index in one component. Filter the list with a computed getter, use the arrow keys to change the index, and run the command on Enter. Open the palette with a window level shortcut, and close it on Escape or when the user clicks outside.

## 135: How do you build infinite scroll with x-intersect?

Place a sentinel element at the end of the list with `x-intersect` on it. When the sentinel enters the viewport, fetch the next page and append the items. Keep a flag so the request is not sent twice, and stop when the server reports there are no more items.

```html
<div
  x-data="{ items: [], page: 1, busy: false, done: false, async more() {
  if (this.busy || this.done) return;
  this.busy = true;
  const res = await fetch('/api/items?page=' + this.page);
  const data = await res.json();
  this.items.push(...data.items);
  this.done = data.items.length === 0;
  this.page++;
  this.busy = false;
} }"
>
  <template x-for="item in items" :key="item.id">
    <p x-text="item.name"></p>
  </template>
  <div x-intersect="more()"></div>
</div>
```

## 136: How do you build a sortable and filterable table in Alpine?

Keep the rows, the filter text, and the sort column and direction in state. Compute the visible rows with a getter that filters and sorts a copy of the array. Never sort the original array in place inside the template, because that changes the source data on every render.

## 137: How do you handle dates and time zones in an Alpine UI?

Store dates in UTC or as ISO strings from the server, and format them for display with `Intl.DateTimeFormat` in the user's time zone. Keep the formatting in a helper or an `Alpine.magic`, so every template formats dates the same way. Avoid building dates from strings by hand, because the parsing rules differ between browsers.

## 138: How do you handle translated strings in Alpine templates?

Load the translations from the server as a JSON object into `x-data` or a store, then read keys in the markup. Keep the keys stable, and fall back to the default language when a key is missing. For complex plural rules, use `Intl.PluralRules` in a helper instead of writing the logic in attributes.

## 139: How does Alpine work with a service worker or offline caching?

Alpine runs in the page, so it behaves like any other script. The service worker caches the files, and Alpine's state lives only while the page is open unless you persist it. Use the Persist plugin or IndexedDB for data that must survive a reload or work offline, and show the user a clear message when a request fails because they are offline.

## 140: How do you debug an expression that fails in production?

Alpine evaluates expressions in a function, and an error inside one shows up in the console with the attribute text. Check the console first, then reproduce the problem with the same state in a test page. Move complex expressions into a named method, so the stack trace points to a readable function instead of a long attribute string.

## 141: How do you manage long lived stores and listeners?

Keep the number of global listeners low, and remove them when a feature is closed. Stores should hold only the state that several components share. Review stores after each feature change, because a store that keeps growing is a common source of slow updates and stale data.

## 142: What can go wrong when server HTML and Alpine state disagree?

Alpine starts from the markup the server sent, so the first paint can show one value, and then the state from `x-data` replaces it. This looks like a flicker or a value that jumps. Render the same default values on the server as the client, and use `x-cloak` or a skeleton for values that come from an API, so the user does not see the wrong state.

## 143: How do you keep Alpine templates safe from injected expressions?

Alpine evaluates the text of attributes such as `x-on` and `x-data` as code. If a user can change that text, they can run code on the page. Never put user input into an attribute expression. Pass user data as values, for example with `x-text` or a JSON value in a `data-` attribute, and keep the expression text fixed in your templates.

## 144: How do you set up Alpine with a strict CSP?

Use the CSP build so the page does not need `unsafe-eval`. Serve the script from your own origin or a trusted host, and add a nonce or hash if you use inline scripts. Keep the Alpine logic in `Alpine.data` functions loaded from a file, and check the CSP violation reports after each release.

## 145: How do you measure the cost of Alpine.js on a page?

Measure the script size after compression, the time from first byte to Alpine start, and the number of long tasks in the performance panel. Compare a page with and without Alpine, because the cost depends on how many components the page has. Remove plugins you do not use, since each one adds code.

## 146: How do you write a reusable Alpine.js plugin?

A plugin is a function that receives the Alpine object. Inside it, register directives, magics, components or stores with the normal methods. Export it, and register it with `Alpine.plugin` before the page starts.

```javascript
export default function (Alpine) {
  Alpine.directive("tooltip", (el, { expression }) => {
    el.title = expression;
  });
}
```

## 147: Why does the order of registration and directives matter?

Stores and components must exist before any element uses them, so they belong inside `alpine:init`. Directive priority also decides which attributes run first on an element, so a directive that changes the element's existence, such as `x-if`, should not depend on attributes that run later. Test the page after you add a new directive, because a wrong order can look fine in one place and break in another.

## 148: A page with a list of 5,000 items feels slow. What do you check?

First, check whether the list uses `x-for` with a stable `key`, and whether each item uses many directives. Reduce the number of items on screen with pagination or virtual scrolling. Move heavy filtering into a getter that runs once, not on every render. Check for watchers and effects that run on each keystroke, and measure again after each change.

## 149: How would you build a modal with a focus trap, scroll lock and Escape key?

Use `x-show` with `x-trap.noscroll.inert` bound to the open state, and listen for `keydown.escape` on the window. Give the dialog `role="dialog"` and `aria-modal="true"`, and label it with `aria-labelledby`. When the modal closes, return focus to the button that opened it. Test with the keyboard only, and with a screen reader, before you ship it.

## 150: A team wants to bring Alpine.js into a large legacy app. How do you roll it out?

Start with one small feature, such as a dropdown or a form toggle, and measure its effect on load time and bugs. Set a convention for file layout, component names and store names, and write it down in the team's guide. Add tests for the first few components, then expand to the next features. Keep the rest of the app as it is, so the team can stop or change direction without a big rewrite.
