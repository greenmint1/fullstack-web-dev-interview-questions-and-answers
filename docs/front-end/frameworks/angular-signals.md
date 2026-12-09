# Angular Signals Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Angular 22, the latest stable release I could confirm at the time of writing. Where an API is newer or was experimental in an earlier version, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a signal in Angular?](#1-what-is-a-signal-in-angular)
- [2: How do you create a writable signal and change its value?](#2-how-do-you-create-a-writable-signal-and-change-its-value)
- [3: What is the difference between set and update?](#3-what-is-the-difference-between-set-and-update)
- [4: What does computed do?](#4-what-does-computed-do)
- [5: Is a computed signal calculated right away?](#5-is-a-computed-signal-calculated-right-away)
- [6: Can you write to a computed signal?](#6-can-you-write-to-a-computed-signal)
- [7: What does effect do?](#7-what-does-effect-do)
- [8: When should you not use effect?](#8-when-should-you-not-use-effect)
- [9: Where can you call effect?](#9-where-can-you-call-effect)
- [10: Do effects run synchronously when a signal changes?](#10-do-effects-run-synchronously-when-a-signal-changes)
- [11: What is a signal input?](#11-what-is-a-signal-input)
- [12: What is the difference between input() and the older @Input decorator?](#12-what-is-the-difference-between-input-and-the-older-input-decorator)
- [13: How do you make a signal input required?](#13-how-do-you-make-a-signal-input-required)
- [14: What is an output in Angular?](#14-what-is-an-output-in-angular)
- [15: How is output() different from EventEmitter?](#15-how-is-output-different-from-eventemitter)
- [16: What is model()?](#16-what-is-model)
- [17: What is the difference between model() and a plain input() plus an output()?](#17-what-is-the-difference-between-model-and-a-plain-input-plus-an-output)
- [18: What does viewChild return when it is a signal query?](#18-what-does-viewchild-return-when-it-is-a-signal-query)
- [19: What is the difference between viewChild and contentChild?](#19-what-is-the-difference-between-viewchild-and-contentchild)
- [20: Are viewChildren and contentChildren signal-based too?](#20-are-viewchildren-and-contentchildren-signal-based-too)
- [21: What is the difference between signal() and BehaviorSubject?](#21-what-is-the-difference-between-signal-and-behaviorsubject)
- [22: Does a signal emit the same value again when you set it to the same value?](#22-does-a-signal-emit-the-same-value-again-when-you-set-it-to-the-same-value)
- [23: Why do signals need new object references to update objects?](#23-why-do-signals-need-new-object-references-to-update-objects)
- [24: What does asReadonly do?](#24-what-does-asreadonly-do)
- [25: What does untracked do?](#25-what-does-untracked-do)
- [26: How do you use a signal in a template?](#26-how-do-you-use-a-signal-in-a-template)
- [27: Do you need the async pipe for signals?](#27-do-you-need-the-async-pipe-for-signals)
- [28: Why are signals good for change detection?](#28-why-are-signals-good-for-change-detection)
- [29: What is the difference between a signal and a plain variable in a component?](#29-what-is-the-difference-between-a-signal-and-a-plain-variable-in-a-component)
- [30: Can you have a signal of an array?](#30-can-you-have-a-signal-of-an-array)
- [31: What is toSignal?](#31-what-is-tosignal)
- [32: Why does toSignal need an initial value?](#32-why-does-tosignal-need-an-initial-value)
- [33: What does requireSync do in toSignal?](#33-what-does-requiresync-do-in-tosignal)
- [34: What is toObservable?](#34-what-is-toobservable)
- [35: When does toObservable emit?](#35-when-does-toobservable-emit)
- [36: How do you read the value of a signal without tracking it?](#36-how-do-you-read-the-value-of-a-signal-without-tracking-it)
- [37: Can a computed signal depend on another computed signal?](#37-can-a-computed-signal-depend-on-another-computed-signal)
- [38: Can you create a signal inside a computed or an effect?](#38-can-you-create-a-signal-inside-a-computed-or-an-effect)
- [39: Can you write a signal inside a computed?](#39-can-you-write-a-signal-inside-a-computed)
- [40: Can you write a signal inside an effect?](#40-can-you-write-a-signal-inside-an-effect)
- [41: What is the difference between effect and afterNextRender?](#41-what-is-the-difference-between-effect-and-afternextrender)
- [42: How do you clean up an effect?](#42-how-do-you-clean-up-an-effect)
- [43: What is a writable signal's update method useful for?](#43-what-is-a-writable-signals-update-method-useful-for)
- [44: How do you toggle a boolean signal?](#44-how-do-you-toggle-a-boolean-signal)
- [45: Are signal values deeply reactive?](#45-are-signal-values-deeply-reactive)
- [46: What is a signal's version in Angular?](#46-what-is-a-signals-version-in-angular)
- [47: Where do signals come from in the Angular package?](#47-where-do-signals-come-from-in-the-angular-package)
- [48: What is a readonly signal's type called?](#48-what-is-a-readonly-signals-type-called)
- [49: How do you type a signal that starts as null?](#49-how-do-you-type-a-signal-that-starts-as-null)
- [50: What is one common mistake with signals in templates?](#50-what-is-one-common-mistake-with-signals-in-templates)

### Moderate Questions (51-100)

- [51: What is linkedSignal?](#51-what-is-linkedsignal)
- [52: When would you use linkedSignal instead of computed?](#52-when-would-you-use-linkedsignal-instead-of-computed)
- [53: Does linkedSignal have a long form with previous state?](#53-does-linkedsignal-have-a-long-form-with-previous-state)
- [54: What is the resource API?](#54-what-is-the-resource-api)
- [55: How do you write a basic resource?](#55-how-do-you-write-a-basic-resource)
- [56: What are the status values of a resource?](#56-what-are-the-status-values-of-a-resource)
- [57: How does a resource handle a race between two requests?](#57-how-does-a-resource-handle-a-race-between-two-requests)
- [58: How do you reload a resource?](#58-how-do-you-reload-a-resource)
- [59: What is httpResource?](#59-what-is-httpresource)
- [60: How is httpResource different from resource?](#60-how-is-httpresource-different-from-resource)
- [61: What is rxResource?](#61-what-is-rxresource)
- [62: What is the difference between toSignal and resource?](#62-what-is-the-difference-between-tosignal-and-resource)
- [63: How do you handle errors in toSignal?](#63-how-do-you-handle-errors-in-tosignal)
- [64: What is the purpose of the manualCleanup option in toSignal?](#64-what-is-the-purpose-of-the-manualcleanup-option-in-tosignal)
- [65: How do you use signals with OnPush?](#65-how-do-you-use-signals-with-onpush)
- [66: Does a signal change always update an OnPush component?](#66-does-a-signal-change-always-update-an-onpush-component)
- [67: What does provideZonelessChangeDetection do?](#67-what-does-providezonelesschangedetection-do)
- [68: What changes when you go zoneless?](#68-what-changes-when-you-go-zoneless)
- [69: How do you find state that will break when you go zoneless?](#69-how-do-you-find-state-that-will-break-when-you-go-zoneless)
- [70: What is the difference between signal queries and decorator queries?](#70-what-is-the-difference-between-signal-queries-and-decorator-queries)
- [71: What does model() mean for two-way binding?](#71-what-does-model-mean-for-two-way-binding)
- [72: How do you make a model input required?](#72-how-do-you-make-a-model-input-required)
- [73: Can you transform an input value before it reaches the signal?](#73-can-you-transform-an-input-value-before-it-reaches-the-signal)
- [74: How do signal inputs interact with computed?](#74-how-do-signal-inputs-interact-with-computed)
- [75: What is the best way to react to input changes now?](#75-what-is-the-best-way-to-react-to-input-changes-now)
- [76: How do you write a signal form field?](#76-how-do-you-write-a-signal-form-field)
- [77: What were Signal Forms in Angular 21?](#77-what-were-signal-forms-in-angular-21)
- [78: How do validators work in Signal Forms?](#78-how-do-validators-work-in-signal-forms)
- [79: How do reactive forms and Signal Forms differ?](#79-how-do-reactive-forms-and-signal-forms-differ)
- [80: How do you get derived state, such as a total, from a form?](#80-how-do-you-get-derived-state-such-as-a-total-from-a-form)
- [81: What is the difference between a signal and a resource for loading data?](#81-what-is-the-difference-between-a-signal-and-a-resource-for-loading-data)
- [82: How do you debounce a signal value?](#82-how-do-you-debounce-a-signal-value)
- [83: How do you share signal state between components?](#83-how-do-you-share-signal-state-between-components)
- [84: Can a signal live outside a component?](#84-can-a-signal-live-outside-a-component)
- [85: What happens to an effect created in a component when the component is destroyed?](#85-what-happens-to-an-effect-created-in-a-component-when-the-component-is-destroyed)
- [86: What is DestroyRef used for with signals?](#86-what-is-destroyref-used-for-with-signals)
- [87: Why do you call effect in the constructor?](#87-why-do-you-call-effect-in-the-constructor)
- [88: What do you do when you need an effect outside the injection context?](#88-what-do-you-do-when-you-need-an-effect-outside-the-injection-context)
- [89: How does a signal interact with ngFor or @for?](#89-how-does-a-signal-interact-with-ngfor-or-for)
- [90: What is the difference between signal and computed for an array filter?](#90-what-is-the-difference-between-signal-and-computed-for-an-array-filter)
- [91: How do you test a component that uses signals?](#91-how-do-you-test-a-component-that-uses-signals)
- [92: How do you set an input in a test?](#92-how-do-you-set-an-input-in-a-test)
- [93: How do you test an effect?](#93-how-do-you-test-an-effect)
- [94: What does linkedSignal do when the source is an input?](#94-what-does-linkedsignal-do-when-the-source-is-an-input)
- [95: Can you use signals with HttpClient without httpResource?](#95-can-you-use-signals-with-httpclient-without-httpresource)
- [96: How does a signal get passed into a service method?](#96-how-does-a-signal-get-passed-into-a-service-method)
- [97: What is a common pattern for loading state in signals?](#97-what-is-a-common-pattern-for-loading-state-in-signals)
- [98: How do you avoid reading a signal inside a template function that runs too often?](#98-how-do-you-avoid-reading-a-signal-inside-a-template-function-that-runs-too-often)
- [99: What is the difference between a computed and a method used in a template?](#99-what-is-the-difference-between-a-computed-and-a-method-used-in-a-template)
- [100: How do you convert an existing component from @Input and ngOnChanges to signals?](#100-how-do-you-convert-an-existing-component-from-input-and-ngonchanges-to-signals)

### Advanced Questions (101-150)

- [101: How does Angular track signal dependencies internally?](#101-how-does-angular-track-signal-dependencies-internally)
- [102: What is the difference between push and pull in signals?](#102-what-is-the-difference-between-push-and-pull-in-signals)
- [103: Why are signals glitch free?](#103-why-are-signals-glitch-free)
- [104: What does the equal function do internally?](#104-what-does-the-equal-function-do-internally)
- [105: When are effects executed?](#105-when-are-effects-executed)
- [106: What is the difference between a root effect and a component effect?](#106-what-is-the-difference-between-a-root-effect-and-a-component-effect)
- [107: How do signal writes inside effects cause issues?](#107-how-do-signal-writes-inside-effects-cause-issues)
- [108: What is the problem with a circular computed dependency?](#108-what-is-the-problem-with-a-circular-computed-dependency)
- [109: How does SSR interact with signals?](#109-how-does-ssr-interact-with-signals)
- [110: How do you run browser-only code with signals during SSR?](#110-how-do-you-run-browser-only-code-with-signals-during-ssr)
- [111: How does hydration relate to signals?](#111-how-does-hydration-relate-to-signals)
- [112: How do you keep server and client signal state in sync?](#112-how-do-you-keep-server-and-client-signal-state-in-sync)
- [113: What is a memory leak risk with signals and subscriptions?](#113-what-is-a-memory-leak-risk-with-signals-and-subscriptions)
- [114: How do you test zoneless components that depend on signals?](#114-how-do-you-test-zoneless-components-that-depend-on-signals)
- [115: What is the risk of using signals inside a library's public API?](#115-what-is-the-risk-of-using-signals-inside-a-librarys-public-api)
- [116: How do you migrate an RxJS heavy service to signals?](#116-how-do-you-migrate-an-rxjs-heavy-service-to-signals)
- [117: How do signal queries behave during change detection?](#117-how-do-signal-queries-behave-during-change-detection)
- [118: What is the cost of a large number of signals?](#118-what-is-the-cost-of-a-large-number-of-signals)
- [119: How do you avoid recomputing expensive work in a computed?](#119-how-do-you-avoid-recomputing-expensive-work-in-a-computed)
- [120: What does a resource do with a stale value during a reload?](#120-what-does-a-resource-do-with-a-stale-value-during-a-reload)
- [121: How do you handle an error in resource?](#121-how-do-you-handle-an-error-in-resource)
- [122: What is the risk of putting a resource params function that reads a lot of signals?](#122-what-is-the-risk-of-putting-a-resource-params-function-that-reads-a-lot-of-signals)
- [123: How do signals relate to change detection in a mixed zone and zoneless app?](#123-how-do-signals-relate-to-change-detection-in-a-mixed-zone-and-zoneless-app)
- [124: How would you design a store with signals?](#124-how-would-you-design-a-store-with-signals)
- [125: How do you prevent a signal from being written from outside its owner?](#125-how-do-you-prevent-a-signal-from-being-written-from-outside-its-owner)
- [126: How do you migrate a project from zone.js to zoneless?](#126-how-do-you-migrate-a-project-from-zonejs-to-zoneless)
- [127: Which Angular version made zoneless stable and default for new apps?](#127-which-angular-version-made-zoneless-stable-and-default-for-new-apps)
- [128: How does a zoneless app know to update the view after an HTTP response?](#128-how-does-a-zoneless-app-know-to-update-the-view-after-an-http-response)
- [129: What are the trade-offs of using effect to sync state?](#129-what-are-the-trade-offs-of-using-effect-to-sync-state)
- [130: What is the difference between untracked and a separate read in an effect?](#130-what-is-the-difference-between-untracked-and-a-separate-read-in-an-effect)
- [131: How do you deal with derived state that must be writable and reset?](#131-how-do-you-deal-with-derived-state-that-must-be-writable-and-reset)
- [132: How would you implement a debounced search using only signals and effect?](#132-how-would-you-implement-a-debounced-search-using-only-signals-and-effect)
- [133: What is the role of the injection context in signal APIs?](#133-what-is-the-role-of-the-injection-context-in-signal-apis)
- [134: How does toSignal handle an Observable that completes?](#134-how-does-tosignal-handle-an-observable-that-completes)
- [135: How do you handle a signal value that is also a Promise?](#135-how-do-you-handle-a-signal-value-that-is-also-a-promise)
- [136: What are the benefits of signal based inputs for library authors?](#136-what-are-the-benefits-of-signal-based-inputs-for-library-authors)
- [137: Why might a signal input read in a constructor return the default value?](#137-why-might-a-signal-input-read-in-a-constructor-return-the-default-value)
- [138: What is the role of the ChangeDetectorRef in a signal world?](#138-what-is-the-role-of-the-changedetectorref-in-a-signal-world)
- [139: How does the async pipe interact with signals?](#139-how-does-the-async-pipe-interact-with-signals)
- [140: How do you expose a signal from a service to a template without leaking writes?](#140-how-do-you-expose-a-signal-from-a-service-to-a-template-without-leaking-writes)
- [141: How would you test a linkedSignal reset behavior?](#141-how-would-you-test-a-linkedsignal-reset-behavior)
- [142: What happens if you call set with the same reference for an array?](#142-what-happens-if-you-call-set-with-the-same-reference-for-an-array)
- [143: How do Signal Forms help with validation timing?](#143-how-do-signal-forms-help-with-validation-timing)
- [144: How do you handle async validation with signals?](#144-how-do-you-handle-async-validation-with-signals)
- [145: What is the risk of using a signal for every field in a large form?](#145-what-is-the-risk-of-using-a-signal-for-every-field-in-a-large-form)
- [146: How would you migrate a BehaviorSubject store to signals without breaking consumers?](#146-how-would-you-migrate-a-behaviorsubject-store-to-signals-without-breaking-consumers)
- [147: What is a good way to organize signal state in a large app?](#147-what-is-a-good-way-to-organize-signal-state-in-a-large-app)
- [148: How does Angular compare signal behavior in tests and in production?](#148-how-does-angular-compare-signal-behavior-in-tests-and-in-production)
- [149: What should you check before shipping a signal based refactor?](#149-what-should-you-check-before-shipping-a-signal-based-refactor)
- [150: How would you explain the value of signals to a team that knows RxJS well?](#150-how-would-you-explain-the-value-of-signals-to-a-team-that-knows-rxjs-well)

---

# Easy Questions (1-50)

## 1: What is a signal in Angular?

A signal is a wrapper around a value that tells Angular when that value changes. You read it by calling it like a function, and you change it with `set` or `update`. Angular uses this to know exactly which parts of a template or computation depend on the value, so it can update only what needs to change.

```typescript
import { signal } from "@angular/core";

const count = signal(0);
console.log(count()); // 0
count.set(5);
console.log(count()); // 5
```

## 2: How do you create a writable signal and change its value?

Call `signal()` with the starting value. Use `set()` to replace the value, or `update()` when the new value depends on the old one.

```typescript
import { signal } from "@angular/core";

const total = signal(10);
total.set(20);
total.update((value) => value + 1); // 21
```

## 3: What is the difference between set and update?

`set(value)` replaces the value with the one you pass in. `update(fn)` gives you the current value and expects a new value back. Use `update` when the next value depends on the previous one, so you do not read the value and write it back in two steps.

## 4: What does computed do?

`computed()` creates a read-only signal whose value is derived from other signals. Angular tracks which signals you read inside the function. When any of them change, the computed value is marked as stale and recalculated the next time someone reads it.

```typescript
import { signal, computed } from "@angular/core";

const price = signal(100);
const quantity = signal(2);
const total = computed(() => price() * quantity());

console.log(total()); // 200
quantity.set(3);
console.log(total()); // 300
```

## 5: Is a computed signal calculated right away?

No. A computed signal is lazy. Its function runs the first time you read it, and after that only when one of its dependencies has changed. If nothing reads it, the function never runs.

## 6: Can you write to a computed signal?

No. A computed signal has no `set` or `update` method. If you need a value that can be both derived and changed by the user, use `linkedSignal()`, which is covered later in this file.

## 7: What does effect do?

`effect()` runs a function whenever the signals it reads change. It is meant for side effects such as logging, updating the DOM through a non-template API, or syncing with local storage. It does not return a value that you use in templates.

```typescript
import { signal, effect } from "@angular/core";

const theme = signal("light");
effect(() => {
  localStorage.setItem("theme", theme());
});
```

## 8: When should you not use effect?

Avoid `effect` for deriving a value from other signals. Use `computed` for that. Avoid it for copying one signal into another signal, because that can cause extra updates and hard to follow logic. Use `effect` only when you need to reach outside Angular's reactive graph, such as to call a browser API.

## 9: Where can you call effect?

You must call `effect()` in an injection context, such as a component or service constructor, a field initializer, or a function that runs inside one. You can also pass an `injector` option to create it from anywhere. If you do neither, Angular throws an error.

## 10: Do effects run synchronously when a signal changes?

No. Effects are scheduled. They run later, during change detection in the current Angular version, so several changes in one tick can run the effect only once. Do not depend on an effect running right after a `set` call.

## 11: What is a signal input?

A signal input is an `input()` declared on a component or directive. It gives you a read-only signal that holds the value bound from the parent template. You read it by calling it, the same way as any other signal.

```typescript
import { Component, input } from "@angular/core";

@Component({
  selector: "app-greeting",
  template: `<p>Hello, {{ name() }}</p>`,
})
export class Greeting {
  name = input("guest");
}
```

## 12: What is the difference between input() and the older @Input decorator?

`input()` returns a signal, so the value is reactive, and it works with `computed` and `effect` without extra code. `@Input()` is a decorator on a plain property, and you have to use `ngOnChanges` or setters to react to changes. Both still work, but new code should use `input()`.

## 13: How do you make a signal input required?

Use `input.required<T>()`. The parent must bind a value, or the compiler reports an error. You do not give a default value for a required input.

```typescript
import { Component, input } from "@angular/core";

@Component({
  selector: "app-user-card",
  template: `<p>{{ userId() }}</p>`,
})
export class UserCard {
  userId = input.required<string>();
}
```

## 14: What is an output in Angular?

An output lets a child component send events to its parent. In the current API you create it with `output()`, which returns an `OutputEmitterRef`. You call `.emit(value)` to send an event, and the parent listens with the normal event binding syntax.

## 15: How is output() different from EventEmitter?

`output()` is the newer API and is used together with signal inputs. It returns an `OutputEmitterRef`, which has an `emit` method. `EventEmitter` from `@angular/core` with the `@Output` decorator is the older way. Both can be used, but new code should use `output()`.

```typescript
import { Component, output } from "@angular/core";

@Component({
  selector: "app-counter-button",
  template: `<button (click)="pressed.emit()">Add</button>`,
})
export class CounterButton {
  pressed = output();
}
```

## 16: What is model()?

`model()` creates a writable signal that works as an input and an output at the same time. The parent can bind it with two-way binding syntax `[(value)]`. Inside the child, you can call `set` or `update` on it, and the new value is sent back to the parent.

```typescript
import { Component, model } from "@angular/core";

@Component({
  selector: "app-toggle",
  template: `<button (click)="checked.set(!checked())">
    {{ checked() ? "On" : "Off" }}
  </button>`,
})
export class Toggle {
  checked = model(false);
}
```

## 17: What is the difference between model() and a plain input() plus an output()?

`model()` gives you both the input and the output in one declaration, and it is written in the child as a signal you can set directly. With `input()` and `output()` you need two declarations and an `emit` call to send the change back. `model()` is best for values that the child can change, such as a checkbox state.

## 18: What does viewChild return when it is a signal query?

`viewChild()` returns a signal that holds the first matching element or component in the component's own template, or `undefined` if it is not found. Because it is a signal, you can read it inside `computed` or `effect`. There is also `viewChild.required()`, which throws if the element is missing.

```typescript
import { Component, ElementRef, viewChild } from "@angular/core";

@Component({
  selector: "app-search",
  template: `<input #box />`,
})
export class Search {
  box = viewChild.required<ElementRef<HTMLInputElement>>("box");
}
```

## 19: What is the difference between viewChild and contentChild?

`viewChild` searches the component's own template. `contentChild` searches the content that the parent projected into the component with `<ng-content>`. Both have signal versions, and both have a `.required` variant.

## 20: Are viewChildren and contentChildren signal-based too?

Yes. `viewChildren()` and `contentChildren()` return a signal holding a read-only array of the matches. The array updates when the matching elements change, so a `computed` built on top of it stays current.

## 21: What is the difference between signal() and BehaviorSubject?

Both hold a current value and let you read and change it. A signal is read synchronously by calling it and works with the template and change detection directly. A `BehaviorSubject` is part of RxJS and emits values to subscribers, so you need `subscribe`, `async` pipe, or `toSignal` to use it in a template. Signals do not have operators like `debounceTime`; for those you still use RxJS.

## 22: Does a signal emit the same value again when you set it to the same value?

No. By default a signal uses `Object.is` to compare the old and new values. If the values are the same, the signal does not notify its consumers. You can pass a custom `equal` function in the options object to change this rule.

```typescript
import { signal } from "@angular/core";

const user = signal(
  { name: "Ana" },
  {
    equal: (a, b) => a.name === b.name,
  },
);
```

## 23: Why do signals need new object references to update objects?

The default equality check compares references. If you change a property on an existing object and call `set` with the same object, the check says nothing changed. The fix is to create a new object, for example with `update((u) => ({ ...u, name: 'Bo' }))`.

```typescript
import { signal } from "@angular/core";

const user = signal({ name: "Ana" });
user.update((current) => ({ ...current, name: "Bo" }));
```

## 24: What does asReadonly do?

`asReadonly()` returns a read-only view of a writable signal. Services often keep a private writable signal and expose the read-only version, so components can read the state but not change it.

```typescript
import { Injectable, signal } from "@angular/core";

@Injectable({ providedIn: "root" })
export class CartService {
  private readonly items = signal<string[]>([]);
  readonly cartItems = this.items.asReadonly();

  add(item: string) {
    this.items.update((list) => [...list, item]);
  }
}
```

## 25: What does untracked do?

`untracked()` runs a function and does not record any signal reads inside it as dependencies. Use it inside `computed` or `effect` when you need to read a value without rerunning the computation when that value changes.

```typescript
import { effect, signal, untracked } from "@angular/core";

const userId = signal(1);
const logCount = signal(0);

effect(() => {
  const id = userId();
  untracked(() => console.log(`user ${id}, log number ${logCount()}`));
});
```

## 26: How do you use a signal in a template?

Call the signal in the template like a function. Angular reads the current value and updates the view when the signal changes. You do not need the `async` pipe for a signal.

```html
<p>Count: {{ count() }}</p>
<button (click)="count.set(count() + 1)">Add</button>
```

## 27: Do you need the async pipe for signals?

No. The `async` pipe is for Observables and Promises. A signal is read by calling it, and Angular already tracks it. You would use `toSignal` if you have an Observable and want to read it as a signal in a template.

## 28: Why are signals good for change detection?

When a template reads a signal, Angular records that dependency. When the signal changes, Angular marks only the views that read it. This means a component can update even when its `ChangeDetectionStrategy` is `OnPush`, and no zone.js patch is needed to notice the change.

## 29: What is the difference between a signal and a plain variable in a component?

A plain variable changes without notifying Angular, so the view updates only when change detection happens to run. A signal notifies Angular directly when it changes. Because of this, signals let you write components that are correct without relying on zone.js.

## 30: Can you have a signal of an array?

Yes. Use `signal<string[]>([])`. To add an item, do not call `push`, because that changes the array in place and the default equality check will not notice. Create a new array with `update((list) => [...list, item])`.

## 31: What is toSignal?

`toSignal()` converts an Observable into a signal. It subscribes to the Observable and keeps the latest value in a signal. Because the subscription is created in an injection context, Angular cleans it up when the component or service is destroyed.

```typescript
import { Component, inject } from "@angular/core";
import { toSignal } from "@angular/core/rxjs-interop";
import { HttpClient } from "@angular/common/http";

@Component({
  selector: "app-todos",
  template: `<p>{{ count() }} todos</p>`,
})
export class Todos {
  private http = inject(HttpClient);
  count = toSignal(this.http.get<unknown[]>("/api/todos"), {
    initialValue: [],
  });
}
```

## 32: Why does toSignal need an initial value?

An Observable may not emit right away, but a signal must always have a value. You can pass `initialValue` to give it one. If you do not pass it, the signal type includes `undefined` until the first value arrives.

## 33: What does requireSync do in toSignal?

Setting `requireSync: true` tells `toSignal` that the Observable must emit synchronously, such as a `BehaviorSubject` or a `Store` selector. The signal then has no `undefined` in its type. If the Observable does not emit right away, Angular throws an error.

## 34: What is toObservable?

`toObservable()` does the reverse of `toSignal`. It takes a signal and returns an Observable that emits the signal's new values. This is useful when a stream-based library needs the values. Like `toSignal`, it needs an injection context or an `injector` option.

## 35: When does toObservable emit?

Signal changes are not emitted as soon as `set` is called. `toObservable` emits the new value during Angular's effect scheduling, so the emissions are asynchronous. If the signal changes several times before the scheduler runs, subscribers may see only the latest value.

## 36: How do you read the value of a signal without tracking it?

Use `untracked(() => mySignal())` inside a reactive context, or read it directly in ordinary code that is not inside `computed` or `effect`. Reading a signal outside a reactive context has no effect on dependencies, so it is just a normal read.

## 37: Can a computed signal depend on another computed signal?

Yes. A computed can read other computed signals and signals. Angular builds a graph and recalculates only the parts that changed. You can chain computed values as far as needed.

```typescript
import { computed, signal } from "@angular/core";

const items = signal([{ price: 5 }, { price: 10 }]);
const subtotal = computed(() =>
  items().reduce((sum, item) => sum + item.price, 0),
);
const tax = computed(() => subtotal() * 0.2);
```

## 38: Can you create a signal inside a computed or an effect?

You can, but you should avoid it for most cases. Creating a new signal inside a computed makes a new value each time the computed runs, so its consumers see a new source every time. Create signals at the top of a class or function, and read them inside reactive code.

## 39: Can you write a signal inside a computed?

No. Writing to a signal inside a computed throws an error, because a computed must be a pure derivation. Put writes in event handlers, in effects, or in the code that calls the service.

## 40: Can you write a signal inside an effect?

Yes. Since Angular 19 you can set signals inside an effect without the old `allowSignalWrites` flag. Still, keep writes in effects to a minimum, because each write can trigger more work. If you only need to derive a value, use `computed` instead.

## 41: What is the difference between effect and afterNextRender?

`effect` runs when its signal dependencies change, at any time after the component is created. `afterNextRender` runs once, after Angular has rendered the DOM, and is used when you need to measure or touch the DOM. Use `afterNextRender` for one-time DOM work and `effect` for work that follows state.

## 42: How do you clean up an effect?

The effect function receives an `onCleanup` callback. You pass a function to it, and Angular runs that function before the effect runs again and when the effect is destroyed. Use it to remove event listeners or cancel timers.

```typescript
import { effect, signal } from "@angular/core";

const size = signal(100);

effect((onCleanup) => {
  const id = setInterval(() => console.log(size()), 1000);
  onCleanup(() => clearInterval(id));
});
```

## 43: What is a writable signal's update method useful for?

`update` gives you the current value as an argument, so you can compute the next value from it safely. It is handy for counters, toggling booleans and adding to lists without reading the signal in a separate line.

## 44: How do you toggle a boolean signal?

Use `flag.update((value) => !value)`. This reads the current value and writes the opposite, in one call.

## 45: Are signal values deeply reactive?

No. A signal only tracks the reference it holds. If you hold an object and change a property inside it, the signal does not know. You need to replace the object with a new one, or use a more specific tool for nested state.

## 46: What is a signal's version in Angular?

This question has no single answer. Signals do not have a public version number in the API. If you mean the Angular version that added signals, that is Angular 16, where signals were first introduced as a developer preview.

## 47: Where do signals come from in the Angular package?

They come from `@angular/core`. The functions `signal`, `computed`, `effect`, `linkedSignal`, `input`, `output` and `model` are all exported from there. Interop helpers such as `toSignal` and `toObservable` are in `@angular/core/rxjs-interop`.

## 48: What is a readonly signal's type called?

The type is `Signal<T>`. A writable signal is `WritableSignal<T>`, which extends `Signal<T>`. Declaring a property as `Signal<T>` tells readers that they cannot call `set` or `update` on it.

## 49: How do you type a signal that starts as null?

Use a generic: `signal<User | null>(null)`. Without the generic, TypeScript infers `null` as the only type, and later assignments of a `User` will fail to compile.

## 50: What is one common mistake with signals in templates?

A common mistake is forgetting the parentheses, so the template uses the signal object instead of its value. Writing `{{ count }}` instead of `{{ count() }}` shows the signal's internal representation rather than the number. Always call the signal to read it.

# Moderate Questions (51-100)

## 51: What is linkedSignal?

`linkedSignal()` creates a writable signal whose value is reset from a source computation. It is like `computed`, but you can also call `set` or `update` on it. When the source changes, the linked signal takes the new derived value again, which discards any manual change.

```typescript
import { linkedSignal, signal } from "@angular/core";

const options = signal(["small", "medium", "large"]);
const selected = linkedSignal(() => options()[0]);

selected.set("medium"); // user picks a value
options.set(["xl", "xxl"]); // selected resets to 'xl'
```

## 52: When would you use linkedSignal instead of computed?

Use `linkedSignal` when the value is mostly derived from other state, but the user can also change it. A common case is a selected item that resets when the list of options changes. With `computed` you could not write to it, and with `signal` you would have to reset it yourself in an effect.

## 53: Does linkedSignal have a long form with previous state?

Yes. You can pass an object with `source` and `computation`. The computation receives the new source value and the previous value and state, so you can keep a selection when the list changes if the item still exists.

```typescript
import { linkedSignal, signal } from "@angular/core";

const items = signal([{ id: 1 }, { id: 2 }]);
const selectedId = linkedSignal({
  source: items,
  computation: (list, previous) => {
    const keep = list.find((item) => item.id === previous?.value);
    return keep ? keep.id : list[0].id;
  },
});
```

## 54: What is the resource API?

`resource()` is the API for loading asynchronous data as a signal. You give it a `params` function that returns the inputs, and a `loader` that returns a Promise. The resource exposes `value`, `status`, `error`, `isLoading` and a `reload` method as signals. It reruns the loader when the params change. It is stable as of Angular 22.

## 55: How do you write a basic resource?

Pass a `loader` that returns a Promise, and optionally a `params` function. The loader gets an object with `params` and an `abortSignal`. Pass the abort signal to `fetch` so that old requests are cancelled when the params change.

```typescript
import { resource, signal } from "@angular/core";

const userId = signal(1);

const user = resource({
  params: () => ({ id: userId() }),
  loader: async ({ params, abortSignal }) => {
    const res = await fetch(`/api/users/${params.id}`, { signal: abortSignal });
    return res.json();
  },
});
```

## 56: What are the status values of a resource?

The status signal reports states such as `idle`, `loading`, `reloading`, `resolved` and `error`. `loading` is used for the first load, and `reloading` happens when a new load starts while a previous value is still shown. Check `status()` to decide what the template should display.

## 57: How does a resource handle a race between two requests?

When the params change, the resource aborts the previous loader by firing its `abortSignal`. Only the latest result is written to `value`. Pass the signal to `fetch` or other cancelable calls, so the old work actually stops and does not waste network time.

## 58: How do you reload a resource?

Call `reload()` on the resource. It runs the loader again with the current params. Use it after a save or delete when you want fresh data from the server.

## 59: What is httpResource?

`httpResource()` is a resource built on `HttpClient`. You pass a function that returns a URL or a request config, and it fetches the data reactively. Like `resource`, it is stable as of Angular 22. It is useful when the data comes from an HTTP endpoint and you want the signal API without writing a loader.

```typescript
import { httpResource } from "@angular/common/http";
import { signal } from "@angular/core";

const productId = signal("42");
const product = httpResource<{ name: string }>(
  () => `/api/products/${productId()}`,
);
```

## 60: How is httpResource different from resource?

`resource` takes any async function, so you use it for fetch, databases, or any Promise. `httpResource` is for HTTP calls through Angular's `HttpClient`, which means it uses interceptors and the `HttpClient` configuration. Choose `httpResource` when the data is from an HTTP API that already goes through Angular.

## 61: What is rxResource?

`rxResource()` is the same idea as `resource`, but the loader returns an Observable instead of a Promise. Angular cancels the subscription when the params change. Use it when the data comes from an RxJS stream such as a store.

## 62: What is the difference between toSignal and resource?

`toSignal` wraps one Observable and gives its latest value as a signal. `resource` is built around a params signal and a loader, and it adds status, error and reload. Use `toSignal` for streams that already exist, and `resource` when you want a clear loading and error state for a request.

## 63: How do you handle errors in toSignal?

`toSignal` does not give you an error signal. If the Observable errors, the error is thrown when the signal is read. Handle errors in the Observable with `catchError` before passing it to `toSignal`, so the signal keeps a usable value.

## 64: What is the purpose of the manualCleanup option in toSignal?

By default, `toSignal` unsubscribes when the component or service is destroyed. Passing `manualCleanup: true` stops that behavior. You then have to unsubscribe yourself, but you can use it when the subscription should live longer than the injection context, for example in a service that is created outside a component.

## 65: How do you use signals with OnPush?

With `OnPush`, Angular checks a component only when its inputs change, an event fires, or a signal it reads in the template changes. Signals work well with `OnPush` because a template that reads a signal is updated when that signal changes, without a manual `markForCheck`.

## 66: Does a signal change always update an OnPush component?

Yes, when the template reads the signal directly or through a `computed` used in the template. The signal notifies Angular, and Angular updates that view. A signal changed in code the template does not read will not cause a template update.

## 67: What does provideZonelessChangeDetection do?

It turns off zone.js for the app and tells Angular to schedule updates based on signals, events and explicit calls such as `markForCheck`. You add it to the providers in `bootstrapApplication`. In Angular 21 new projects use zoneless by default, and in Angular 22 it is the normal way to run apps.

```typescript
import { bootstrapApplication } from "@angular/platform-browser";
import { provideZonelessChangeDetection } from "@angular/core";
import { App } from "./app/app";

bootstrapApplication(App, {
  providers: [provideZonelessChangeDetection()],
});
```

## 68: What changes when you go zoneless?

Angular no longer runs change detection after every async event such as a `setTimeout` or a `fetch` callback. Your app must make changes through signals, events, `async` pipe, or `markForCheck`. Code that changes a plain property and expects the view to update will stop working, so you need to convert that state to signals.

## 69: How do you find state that will break when you go zoneless?

Look for plain mutable fields that the template reads, timers that update fields without signals, and third-party code that changes state outside Angular's event handling. Convert those fields to signals or call `markForCheck` through `ChangeDetectorRef`. Test each route in the app after switching.

## 70: What is the difference between signal queries and decorator queries?

Signal queries such as `viewChild()` and `contentChild()` return signals, so you read them as functions and use them in `computed`. Decorator queries like `@ViewChild` set a property once the view is ready, and you need lifecycle hooks such as `ngAfterViewInit` to use them safely.

## 71: What does model() mean for two-way binding?

A parent uses `[(value)]="state"` on the child, and the child's `model()` is read and written through the same name. When the child calls `set`, Angular updates the parent's variable. This replaces the older pattern of an `@Input` plus an `@Output` with a `Change` suffix.

## 72: How do you make a model input required?

Use `model.required<T>()`. The parent must bind it, and the compiler reports an error if it is missing. Use it when the component cannot work without a value.

## 73: Can you transform an input value before it reaches the signal?

Yes. Pass a `transform` function in the options to `input()`. The function receives the raw value from the parent and returns the value stored in the signal. It is useful for converting strings to numbers or booleans.

```typescript
import { Component, input } from "@angular/core";

@Component({
  selector: "app-price",
  template: `<p>{{ amount() }}</p>`,
})
export class Price {
  amount = input(0, { transform: (value: string | number) => Number(value) });
}
```

## 74: How do signal inputs interact with computed?

A `computed` that reads an input updates when the parent changes the input. This removes the need for `ngOnChanges`. For example, you can compute a display label from an input and the template will always show the current value.

## 75: What is the best way to react to input changes now?

Use `computed` for values derived from inputs, and `effect` for side effects that must run when an input changes, such as calling a library. Avoid `ngOnChanges` in new code, since signal inputs remove the need for it in most cases.

## 76: How do you write a signal form field?

Signal Forms are the form API built on signals. You create the form model as a signal, then pass it to `form()` to get a field tree. Each field exposes its value and state as signals, so you read and update them like any other signal.

## 77: What were Signal Forms in Angular 21?

Signal Forms were added as an experimental API in Angular 21. In Angular 22 they are stable and the experimental warnings were removed. If you read an older guide, check whether it describes the experimental API.

## 78: How do validators work in Signal Forms?

Validation rules are written as a schema function that receives the field and attaches rules to it. The rules are reactive, so they re-run when the value changes. Errors and validity are exposed as signals, so you can show messages in the template without extra subscriptions.

## 79: How do reactive forms and Signal Forms differ?

Reactive forms use `FormControl`, `FormGroup` and Observables for `valueChanges`, and the state lives in those objects. Signal Forms store the value in a signal and expose state as signals. Signal Forms work well with `computed` and `effect`, and they avoid the need for `valueChanges` subscriptions in many cases.

## 80: How do you get derived state, such as a total, from a form?

You can read the form value in a `computed`, because the values are signals. For example, a `total` computed can read the quantity and price fields and update when either changes, without subscribing to any stream.

## 81: What is the difference between a signal and a resource for loading data?

A signal holds a value that you set directly. A resource holds a value that comes from an async load tied to params, and it tracks loading and error status for you. Use a signal for local state and a resource for data that must be fetched.

## 82: How do you debounce a signal value?

Signals do not have a built in debounce. You can use `toObservable`, apply RxJS `debounceTime`, and convert back with `toSignal`. Or you can write a small timer inside an `effect` and clear it with `onCleanup`. Use RxJS when the debounce is shared across many places.

```typescript
import { Component, inject, signal } from "@angular/core";
import { toObservable, toSignal } from "@angular/core/rxjs-interop";
import { debounceTime } from "rxjs";

@Component({ selector: "app-search", template: `<p>{{ debounced() }}</p>` })
export class Search {
  query = signal("");
  debounced = toSignal(toObservable(this.query).pipe(debounceTime(300)), {
    initialValue: "",
  });
}
```

## 83: How do you share signal state between components?

Create a service with `providedIn: 'root'`, put writable signals in it as private fields, and expose read-only versions with `asReadonly()`. Components inject the service and read the signals. Changes go through methods on the service, so the state stays in one place.

## 84: Can a signal live outside a component?

Yes. A module level signal or a signal in a service is a plain object. Components can read it in a template or in a computed. Because it is not tied to a component, it lives as long as the module or service does.

## 85: What happens to an effect created in a component when the component is destroyed?

Angular destroys the effect automatically when the component is destroyed. You do not need to unsubscribe. This applies to effects created in the constructor or in a field initializer, which are in the component's injection context.

## 86: What is DestroyRef used for with signals?

`DestroyRef` lets you run a callback when a component or service is destroyed. You use it to clean up work that is not tied to an effect, such as a `setInterval` created outside an effect. Inject it with `inject(DestroyRef)` and call `onDestroy` on it.

## 87: Why do you call effect in the constructor?

The constructor is an injection context, so `effect` can attach its lifetime to the component. Creating an effect in a method that runs later fails unless you pass an `injector` option. Calling it in the constructor or a field initializer is the simplest path.

## 88: What do you do when you need an effect outside the injection context?

Pass the injector in the options: `effect(() => ..., { injector })`. Get the injector with `inject(Injector)` in the constructor and store it. This lets you create an effect in a method that runs after construction.

## 89: How does a signal interact with ngFor or @for?

In an `@for` loop over a signal array, Angular re-renders only the changed items when you provide a `track` expression. Replacing the array with a new one is enough to trigger the update, so you should create new arrays rather than mutating the old one.

## 90: What is the difference between signal and computed for an array filter?

Store the source list in a `signal`, and the search text in another `signal`. Build the filtered list with a `computed` that reads both. The filtered result updates when either changes, and you never need to store a second copy of the list.

```typescript
import { computed, signal } from "@angular/core";

const products = signal([{ name: "Lamp" }, { name: "Desk" }]);
const query = signal("");
const visible = computed(() =>
  products().filter((p) =>
    p.name.toLowerCase().includes(query().toLowerCase()),
  ),
);
```

## 91: How do you test a component that uses signals?

Create the component with `TestBed`, set inputs with `fixture.componentRef.setInput`, and call `fixture.detectChanges()` to update the view. For signals in services, set the value with `set` in the test and check the DOM after change detection. With zoneless apps, call `await fixture.whenStable()` after changes that wait on async work.

## 92: How do you set an input in a test?

Use `fixture.componentRef.setInput('name', 'value')`. This is the supported way to set signal inputs because they are read-only from outside. Assigning to the property directly does not work for signal inputs.

## 93: How do you test an effect?

Create the effect inside the test's injection context, change the signal that it reads, and then run change detection or `TestBed.flushEffects()`. Then check the side effect. Effects are scheduled, so do not assert right after `set` without flushing.

## 94: What does linkedSignal do when the source is an input?

A `linkedSignal` can read an input as its source. When the parent changes the input, the linked signal resets to its computation. This is the usual way to keep a local copy of a value that the parent can override and reset.

## 95: Can you use signals with HttpClient without httpResource?

Yes. Call `toSignal` on the `HttpClient` Observable and pass an `initialValue`. This works well for simple requests. Use `httpResource` or `resource` when you also need reload, status, and params that drive the request.

## 96: How does a signal get passed into a service method?

Pass the signal itself, or read its value and pass it as an argument. Passing the signal is useful when the method should always read the latest value, such as inside a `computed` the method creates. Passing the value is simpler when the method runs once.

## 97: What is a common pattern for loading state in signals?

Store `loading`, `data` and `error` as separate signals, set them in the load method, and show each in the template. Alternatively, use `resource` and read `status()`, `value()` and `error()`, which gives the same result with less code.

## 98: How do you avoid reading a signal inside a template function that runs too often?

Move the read into a `computed` in the class. The template then reads the computed value, which is cached until its dependencies change. This keeps the template simple and avoids repeated work.

## 99: What is the difference between a computed and a method used in a template?

A method runs on each change detection pass, even when nothing it uses has changed. A `computed` caches its result and runs only when a dependency changes. Use `computed` for derived values and methods for event handlers.

## 100: How do you convert an existing component from @Input and ngOnChanges to signals?

Replace each `@Input()` property with `input()`, and read the value by calling it. Move logic from `ngOnChanges` into `computed` for derived values, or into `effect` for side effects. The parent's template bindings stay the same, so the migration can be done one component at a time.

# Advanced Questions (101-150)

## 101: How does Angular track signal dependencies internally?

When a computed or effect runs, Angular sets it as the active consumer. Each signal read during that run records the consumer as a dependent in the graph. Writes to a signal mark its dependents as dirty, and the graph is walked only as needed. This is why the tracking works without a zone or a dependency array.

## 102: What is the difference between push and pull in signals?

Angular uses a hybrid. When a signal changes, it pushes a dirty notification to the consumers that depend on it. The consumer does not recompute right away. It recomputes on read, if its dependencies actually changed. Computed values use this pull step, and effects are scheduled to run later.

## 103: Why are signals glitch free?

A glitch is when a derived value is seen in an inconsistent state, such as a total updated with a new price but an old quantity. Because computed values are recalculated on read from the current graph, a reader always sees a value that matches the current signal values. Angular also avoids running effects with a half updated graph.

## 104: What does the equal function do internally?

When a writable signal is set, Angular compares the old and new values with `equal`, which is `Object.is` by default. If they are equal, the signal does not mark its consumers dirty. A custom equal lets you suppress updates for values that are logically the same, such as objects with the same id.

## 105: When are effects executed?

Effects are scheduled after the current synchronous work, and they run as part of Angular's change detection flow in a supported version. Their exact timing depends on whether the effect is a component effect or a root effect. Do not depend on a particular microtask ordering. Test behavior with `TestBed.flushEffects()` instead.

## 106: What is the difference between a root effect and a component effect?

A component effect is created in a component's injection context and runs as part of that component's view update. A root effect is created with an injector that is not a component, such as one from a service. Root effects run independently of any view. Use root effects for global side effects like logging.

## 107: How do signal writes inside effects cause issues?

A write in an effect can make another effect run again, and a chain of writes can cause loops. Angular limits repeated runs and reports an error when it detects a loop. Keep writes in effects to a small set, and prefer `computed` or `linkedSignal` when the write is only a derivation.

## 108: What is the problem with a circular computed dependency?

If two computed signals read each other, the graph has a cycle and cannot produce a value. Angular detects the cycle and throws an error. Break the cycle by moving the shared value into a separate writable signal that both computed signals read.

## 109: How does SSR interact with signals?

On the server, the app renders once and the output is serialized as HTML. Signals work during rendering, but browser APIs such as `window` do not exist on the server. Keep browser-only code, such as `window` access, inside `afterNextRender` or inside an effect that checks the platform, so the server render does not fail.

## 110: How do you run browser-only code with signals during SSR?

Use `afterNextRender` for one-time DOM work, since it runs only in the browser after rendering. For reactive browser-only work, use an `effect` but check `isPlatformBrowser` before calling browser APIs. This keeps the server render from touching `window` or `document`.

## 111: How does hydration relate to signals?

Hydration reuses the server rendered DOM and attaches signals and event handlers. Signal state set on the server is passed to the browser through the transfer state mechanism, and the initial values must match the server output. A mismatch between server and browser values causes a hydration error.

## 112: How do you keep server and client signal state in sync?

Compute the initial state on the server and transfer it with Angular's `TransferState`, or read it from a `resource` that is resolved during SSR. Do not generate random ids or read the current time in a signal's initial value, since those will differ between the server and the browser.

## 113: What is a memory leak risk with signals and subscriptions?

`toSignal` cleans up automatically when its injection context is destroyed. The risk is a service that creates long lived effects or subscriptions outside any component, such as in a module level variable. Use `DestroyRef` or manual cleanup with `manualCleanup: true`, and release the resource when the service is no longer needed.

## 114: How do you test zoneless components that depend on signals?

Use `provideZonelessChangeDetection()` in the test module, or rely on the default in newer Angular versions. Call `fixture.detectChanges()` after setting signals or inputs. For async work, use `await fixture.whenStable()`. Avoid `fakeAsync` assumptions about zone based change detection.

## 115: What is the risk of using signals inside a library's public API?

A public signal is a commitment to a specific type and to the shape of the value. Expose `Signal<T>` for outputs and `input()` for inputs, not the writable signal. Keep writable state private, so consumers cannot change it in ways you did not plan.

## 116: How do you migrate an RxJS heavy service to signals?

Keep Observables for network streams and event sequences that need operators. Convert the state that the template reads into signals, and expose them with `toSignal` or `asReadonly`. This keeps the power of RxJS for streams and removes manual subscriptions in components.

## 117: How do signal queries behave during change detection?

Signal queries update when the matching elements change in the view. Reading them in a `computed` gives you the current result without waiting for a lifecycle hook. Note that a query inside an `@if` block is undefined while the block is hidden, so handle the undefined case.

## 118: What is the cost of a large number of signals?

Each signal and computed adds a node in the reactive graph. For most apps this is small, but a very large number of computed values that all depend on one hot signal can cause repeated work. Profile first, then group related state into one signal holding an object, or split heavy work into separate computed values that are read only when needed.

## 119: How do you avoid recomputing expensive work in a computed?

Keep the computed function pure and small, and split it into several computed values so that each one only depends on the inputs it needs. Angular caches each computed result, so a change to one dependency re-runs only the computeds that read it.

## 120: What does a resource do with a stale value during a reload?

During `reloading`, the previous value stays available through `value()` so the UI does not flicker. Check `status()` to show a spinner, and show the old value with a subtle state. This avoids blank screens during refresh.

## 121: How do you handle an error in resource?

Read `error()` and `status()`. When the loader throws, `status()` becomes `error` and `error()` holds the thrown value. Show a message in the template, and call `reload()` from a retry button. Do not rely on the value signal to carry the error.

## 122: What is the risk of putting a resource params function that reads a lot of signals?

Every signal read in `params` becomes a dependency, so a change to any of them starts a new load, even when the request does not need that value. Keep `params` limited to the values that really define the request, and read other values inside the loader with `untracked` when needed.

## 123: How do signals relate to change detection in a mixed zone and zoneless app?

During migration, a zone based app still runs change detection on events, and signals notify Angular as well. The two systems work together. Once a route is zoneless, it must not depend on zone triggers for updates, so test each route separately before removing zone.js.

## 124: How would you design a store with signals?

Use a service with private writable signals for state, computed values for selectors, and methods that update state. Expose read-only signals and a small command API. Keep side effects such as HTTP calls in the service, and write the result back with `set` or `update`. Add `effect` only for effects outside the store, such as persistence.

## 125: How do you prevent a signal from being written from outside its owner?

Keep the writable signal private and expose it through `asReadonly()`. For inputs, use `input()`, which is read-only from the component. For two-way data, use `model()` only when the child should write, and make the parent decide how to handle the change.

## 126: How do you migrate a project from zone.js to zoneless?

Start by checking which parts of the app rely on zone triggers. Find timers, third-party callbacks and plain fields that the template reads, and convert them to signals or call `markForCheck`. Then add `provideZonelessChangeDetection()` and remove `zone.js` from the polyfills. Run the test suite and the main user flows after each step.

## 127: Which Angular version made zoneless stable and default for new apps?

Zoneless change detection became stable in Angular 20.2, after a developer preview in Angular 20.0. Angular 21 made new applications zoneless by default. Check the official migration guide for the version your project uses, since defaults can differ between minor releases.

## 128: How does a zoneless app know to update the view after an HTTP response?

It does not, unless the response is written to a signal, the template uses an `async` pipe, or the code calls `markForCheck`. Using `toSignal` or `resource` for HTTP data is the simplest way, because setting the signal schedules the update.

## 129: What are the trade-offs of using effect to sync state?

An effect that copies state from one signal to another is a sign that `computed` or `linkedSignal` should be used. Effects run later and can create an extra frame of stale UI. They also make the data flow harder to trace. Use `effect` for side effects only.

## 130: What is the difference between untracked and a separate read in an effect?

Both avoid making a value a dependency. `untracked` is explicit about the intent, and it works inside a larger expression in the effect body. Reading a signal outside the effect function also avoids a dependency, but that only helps when the value is read before the effect is created, so `untracked` is the clearer choice.

## 131: How do you deal with derived state that must be writable and reset?

Use `linkedSignal`. Define the source as an existing signal or computed, and let the linked signal hold the current value. Writes change the local value, and a change to the source resets it. This is the pattern for a form field that starts with a server value and can be edited.

## 132: How would you implement a debounced search using only signals and effect?

Store the input in a `signal`, and in an `effect` start a timer with `setTimeout`. Clear the timer in `onCleanup` so each new input cancels the previous timer. Write the debounced value into a second signal inside the timer callback. This works, but RxJS `debounceTime` is simpler and easier to test.

## 133: What is the role of the injection context in signal APIs?

Several APIs, such as `effect`, `toSignal`, `toObservable` and `resource`, need an injection context to know which lifetime to use. Calling them inside a constructor or field initializer gives them the right owner. Pass an `injector` when you need them elsewhere.

## 134: How does toSignal handle an Observable that completes?

The signal keeps its last value after the Observable completes. It does not clear, and it does not reset to `initialValue`. If you need a reset on completion, handle that in the Observable or in the code that owns the signal.

## 135: How do you handle a signal value that is also a Promise?

Use `resource` with a loader that returns the Promise, or convert the Promise to a signal in your code with a `signal` and a `then` callback. Keep the signal's type explicit, for example `signal<User | null>(null)`, and show a loading state until it is set.

## 136: What are the benefits of signal based inputs for library authors?

Signal inputs make the value type and transform explicit, and they are read-only from the outside. Library components can read inputs in `computed` and `effect` without lifecycle hooks. Consumers get clear required and default behavior in the type system.

## 137: Why might a signal input read in a constructor return the default value?

The parent sets inputs after the constructor runs, so the first read in the constructor is too early for bound values. Read inputs in `computed`, in `effect` or in `afterNextRender` instead. These run after the input is set.

## 138: What is the role of the ChangeDetectorRef in a signal world?

It still exists for cases where a non-signal value changes, such as a third-party callback. `markForCheck` tells Angular to refresh the view on the next pass. In a fully signal based app you rarely need it, but it is useful during migration.

## 139: How does the async pipe interact with signals?

The `async` pipe works with Observables and Promises. A signal in the template does not need it. If you have a stream and a signal in the same template, convert the stream with `toSignal` so the template has one consistent style.

## 140: How do you expose a signal from a service to a template without leaking writes?

Return the result of `asReadonly()` from a getter or a field. The template gets `Signal<T>`, which has no `set` or `update` methods. Any writes must go through a method on the service.

## 141: How would you test a linkedSignal reset behavior?

Set the linked signal to a manual value, then change the source signal, and check that the linked signal returns to the computed value. This test covers both the write and the reset behavior, which are the two parts that matter.

## 142: What happens if you call set with the same reference for an array?

Nothing is notified, because the default equality uses `Object.is` and the reference has not changed. If you mutated the array with `push` before the call, the view will not update. Create a new array with a spread or `slice` and then call `set`.

## 143: How do Signal Forms help with validation timing?

Validation rules are reactive, so they run when the value changes and the error signals update with it. You decide when to show errors, for example after a field is touched, by reading the field state in the template. This avoids timing bugs that come from manually wiring `valueChanges` and `statusChanges` in reactive forms.

## 144: How do you handle async validation with signals?

Use a resource or an async rule in the form schema, so the validation request is tied to the field value through a signal. Cancel the previous request when the value changes, using the abort signal from the loader. Show a pending state while the check runs.

## 145: What is the risk of using a signal for every field in a large form?

Each field adds signals and computed nodes. For big forms this is usually fine, but many computed values that depend on all fields can recompute often. Group validation that depends on many fields into one computed, and avoid reading the whole form value in every field's template.

## 146: How would you migrate a BehaviorSubject store to signals without breaking consumers?

Keep the public method names and return a read-only signal from a getter that wraps the old subject with `toSignal`. Then move the state into a writable signal, and update the internal writes. Consumers that used `subscribe` can keep working by converting the signal with `toObservable` during the transition.

## 147: What is a good way to organize signal state in a large app?

Put state close to the feature that owns it, in a feature service or a store. Keep component state local with `signal`, and share state only through services. Use `computed` for selectors and expose read-only signals. This keeps the data flow easy to trace.

## 148: How does Angular compare signal behavior in tests and in production?

The reactive graph works the same way in both. The difference is timing: tests need an explicit flush of effects and change detection, and production relies on the scheduler. Write tests that call `TestBed.flushEffects()` or `await fixture.whenStable()` so assertions run after the scheduled work.

## 149: What should you check before shipping a signal based refactor?

Check that every template reads signals rather than plain mutable fields. Check that effects do not copy state that a computed could derive. Check the SSR output and hydration for mismatches, and check the zoneless setup if you use it. Run the tests and review loading and error states in each resource.

## 150: How would you explain the value of signals to a team that knows RxJS well?

Signals are for state that the view reads synchronously and that is always available. RxJS remains the right tool for streams, event sequences and operators such as debounce and switch. A good pattern is to use signals for the state the template reads, and RxJS for the streams that feed that state. The two work together through `toSignal` and `toObservable`.
