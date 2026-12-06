# TanStack Form Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 interview questions and answers about TanStack Form: 40 easy, 40 moderate and 40 advanced. The answers target TanStack Form v1 (the stable line) and mostly use the React adapter, `@tanstack/react-form`. The core ideas are the same in the Vue, Angular, Solid, Svelte, Lit and Preact adapters.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Form?](#1-what-is-tanstack-form)
- [2: What does "headless" mean for a form library?](#2-what-does-headless-mean-for-a-form-library)
- [3: How do you install TanStack Form for React?](#3-how-do-you-install-tanstack-form-for-react)
- [4: How do you create a basic form with useForm?](#4-how-do-you-create-a-basic-form-with-useform)
- [5: Why do you need to call e.preventDefault() in the submit handler?](#5-why-do-you-need-to-call-epreventdefault-in-the-submit-handler)
- [6: What is the purpose of defaultValues?](#6-what-is-the-purpose-of-defaultvalues)
- [7: What is the form.Field component?](#7-what-is-the-formfield-component)
- [8: What does the field object give you inside the render function?](#8-what-does-the-field-object-give-you-inside-the-render-function)
- [9: What is the difference between field.handleChange and field.setValue?](#9-what-is-the-difference-between-fieldhandlechange-and-fieldsetvalue)
- [10: How do you show validation errors for a field?](#10-how-do-you-show-validation-errors-for-a-field)
- [11: How does a validator function work?](#11-how-does-a-validator-function-work)
- [12: What validation events does TanStack Form support?](#12-what-validation-events-does-tanstack-form-support)
- [13: How do you validate a field only when it loses focus?](#13-how-do-you-validate-a-field-only-when-it-loses-focus)
- [14: What is the difference between isTouched and isDirty?](#14-what-is-the-difference-between-istouched-and-isdirty)
- [15: What is isPristine?](#15-what-is-ispristine)
- [16: What is isBlurred?](#16-what-is-isblurred)
- [17: How do you disable the submit button while the form is invalid or submitting?](#17-how-do-you-disable-the-submit-button-while-the-form-is-invalid-or-submitting)
- [18: What does canSubmit mean?](#18-what-does-cansubmit-mean)
- [19: What is form.Subscribe used for?](#19-what-is-formsubscribe-used-for)
- [20: What is the useStore hook?](#20-what-is-the-usestore-hook)
- [21: Why should you always pass a selector to useStore?](#21-why-should-you-always-pass-a-selector-to-usestore)
- [22: How do you reset a form?](#22-how-do-you-reset-a-form)
- [23: What arguments does onSubmit receive?](#23-what-arguments-does-onsubmit-receive)
- [24: Does TanStack Form wait for an async onSubmit?](#24-does-tanstack-form-wait-for-an-async-onsubmit)
- [25: What are submissionAttempts and isSubmitted?](#25-what-are-submissionattempts-and-issubmitted)
- [26: How do you handle a checkbox field?](#26-how-do-you-handle-a-checkbox-field)
- [27: How do you handle a number input?](#27-how-do-you-handle-a-number-input)
- [28: How do you handle a select field?](#28-how-do-you-handle-a-select-field)
- [29: How do you access nested values in a field name?](#29-how-do-you-access-nested-values-in-a-field-name)
- [30: Is TanStack Form controlled or uncontrolled?](#30-is-tanstack-form-controlled-or-uncontrolled)
- [31: Which frameworks does TanStack Form support?](#31-which-frameworks-does-tanstack-form-support)
- [32: How is TanStack Form different from React Hook Form?](#32-how-is-tanstack-form-different-from-react-hook-form)
- [33: Can you use TanStack Form without TypeScript?](#33-can-you-use-tanstack-form-without-typescript)
- [34: What is an async validator?](#34-what-is-an-async-validator)
- [35: What does onChangeAsyncDebounceMs do?](#35-what-does-onchangeasyncdebouncems-do)
- [36: How do you show a loading indicator during async validation?](#36-how-do-you-show-a-loading-indicator-during-async-validation)
- [37: How do you use a Zod schema to validate a field?](#37-how-do-you-use-a-zod-schema-to-validate-a-field)
- [38: What is Standard Schema?](#38-what-is-standard-schema)
- [39: How do you validate the whole form at once?](#39-how-do-you-validate-the-whole-form-at-once)
- [40: How do you show form-level errors?](#40-how-do-you-show-form-level-errors)

### Moderate Questions (41-80)

- [41: How do you build an array field, like a list of people?](#41-how-do-you-build-an-array-field-like-a-list-of-people)
- [42: What helper methods do array fields have?](#42-what-helper-methods-do-array-fields-have)
- [43: Why do the array helpers matter compared to just calling handleChange with a new array?](#43-why-do-the-array-helpers-matter-compared-to-just-calling-handlechange-with-a-new-array)
- [44: What are field listeners?](#44-what-are-field-listeners)
- [45: How do you debounce a listener?](#45-how-do-you-debounce-a-listener)
- [46: What is the difference between a listener and a validator?](#46-what-is-the-difference-between-a-listener-and-a-validator)
- [47: How do you revalidate a field when another field changes?](#47-how-do-you-revalidate-a-field-when-another-field-changes)
- [48: How do you set errors on specific fields from a form-level validator?](#48-how-do-you-set-errors-on-specific-fields-from-a-form-level-validator)
- [49: How do you validate the whole form with one Zod schema?](#49-how-do-you-validate-the-whole-form-with-one-zod-schema)
- [50: What is errorMap and how is it different from errors?](#50-what-is-errormap-and-how-is-it-different-from-errors)
- [51: What is formOptions and why use it?](#51-what-is-formoptions-and-why-use-it)
- [52: How do you set a field value from code?](#52-how-do-you-set-a-field-value-from-code)
- [53: How do you read a field value outside its Field component?](#53-how-do-you-read-a-field-value-outside-its-field-component)
- [54: How do you trigger validation manually?](#54-how-do-you-trigger-validation-manually)
- [55: How do you run code when the user submits an invalid form?](#55-how-do-you-run-code-when-the-user-submits-an-invalid-form)
- [56: How do you pass extra data to onSubmit, like which button was clicked?](#56-how-do-you-pass-extra-data-to-onsubmit-like-which-button-was-clicked)
- [57: How do you load initial values from an API?](#57-how-do-you-load-initial-values-from-an-api)
- [58: How do you reset the form to new values instead of the original defaults?](#58-how-do-you-reset-the-form-to-new-values-instead-of-the-original-defaults)
- [59: How do you reset a single field?](#59-how-do-you-reset-a-single-field)
- [60: What does createFormHook do?](#60-what-does-createformhook-do)
- [61: How do you write a reusable TextField component for createFormHook?](#61-how-do-you-write-a-reusable-textfield-component-for-createformhook)
- [62: How do you use useAppForm and AppField?](#62-how-do-you-use-useappform-and-appfield)
- [63: What is withForm used for?](#63-what-is-withform-used-for)
- [64: How do you write a SubmitButton form component?](#64-how-do-you-write-a-submitbutton-form-component)
- [65: How do you show server errors after submit?](#65-how-do-you-show-server-errors-after-submit)
- [66: How do you build a multi-step (wizard) form?](#66-how-do-you-build-a-multi-step-wizard-form)
- [67: How do you handle conditional fields that appear and disappear?](#67-how-do-you-handle-conditional-fields-that-appear-and-disappear)
- [68: How do you build a radio group?](#68-how-do-you-build-a-radio-group)
- [69: How do you handle a file input?](#69-how-do-you-handle-a-file-input)
- [70: How do you integrate TanStack Form with a UI library like MUI or shadcn/ui?](#70-how-do-you-integrate-tanstack-form-with-a-ui-library-like-mui-or-shadcnui)
- [71: What is the useField hook and when would you use it?](#71-what-is-the-usefield-hook-and-when-would-you-use-it)
- [72: How do you validate a field when the form mounts?](#72-how-do-you-validate-a-field-when-the-form-mounts)
- [73: What does asyncAlways do?](#73-what-does-asyncalways-do)
- [74: How do you use TanStack Form in Vue?](#74-how-do-you-use-tanstack-form-in-vue)
- [75: How do you use TanStack Form in Angular?](#75-how-do-you-use-tanstack-form-in-angular)
- [76: How do you debug a TanStack Form?](#76-how-do-you-debug-a-tanstack-form)
- [77: How do you test a TanStack Form component?](#77-how-do-you-test-a-tanstack-form-component)
- [78: How do you focus the first invalid field after a failed submit?](#78-how-do-you-focus-the-first-invalid-field-after-a-failed-submit)
- [79: How do you compute a value from other fields, like a total price?](#79-how-do-you-compute-a-value-from-other-fields-like-a-total-price)
- [80: What is a field's defaultValue option and when is it useful?](#80-what-is-a-fields-defaultvalue-option-and-when-is-it-useful)

### Advanced Questions (81-120)

- [81: How is TanStack Form built under the hood?](#81-how-is-tanstack-form-built-under-the-hood)
- [82: Why does typing in one field not re-render the whole form?](#82-why-does-typing-in-one-field-not-re-render-the-whole-form)
- [83: How does useStore decide whether to re-render?](#83-how-does-usestore-decide-whether-to-re-render)
- [84: How does TanStack Form infer the types of field names?](#84-how-does-tanstack-form-infer-the-types-of-field-names)
- [85: Why does TanStack Form discourage passing generics to useForm?](#85-why-does-tanstack-form-discourage-passing-generics-to-useform)
- [86: How do you type defaultValues when the initial value is empty or null?](#86-how-do-you-type-defaultvalues-when-the-initial-value-is-empty-or-null)
- [87: In what order do validators run, and how do sync and async validators interact?](#87-in-what-order-do-validators-run-and-how-do-sync-and-async-validators-interact)
- [88: How does TanStack Form deal with race conditions in async validation?](#88-how-does-tanstack-form-deal-with-race-conditions-in-async-validation)
- [89: What is onDynamic and revalidateLogic?](#89-what-is-ondynamic-and-revalidatelogic)
- [90: Why does a schema with transforms cause trouble in onSubmit?](#90-why-does-a-schema-with-transforms-cause-trouble-in-onsubmit)
- [91: What is withFieldGroup and how is it different from withForm?](#91-what-is-withfieldgroup-and-how-is-it-different-from-withform)
- [92: How do you lazy load heavy field components with createFormHook?](#92-how-do-you-lazy-load-heavy-field-components-with-createformhook)
- [93: How do you validate on the server with Next.js server actions?](#93-how-do-you-validate-on-the-server-with-nextjs-server-actions)
- [94: How does server validation work with TanStack Start?](#94-how-does-server-validation-work-with-tanstack-start)
- [95: What is the transform option and what problem does mergeForm solve?](#95-what-is-the-transform-option-and-what-problem-does-mergeform-solve)
- [96: Why is client-side validation not enough, and how do you avoid writing rules twice?](#96-why-is-client-side-validation-not-enough-and-how-do-you-avoid-writing-rules-twice)
- [97: What happens to a field's value when its component unmounts?](#97-what-happens-to-a-fields-value-when-its-component-unmounts)
- [98: What problems can using the array index as a React key cause in array fields?](#98-what-problems-can-using-the-array-index-as-a-react-key-cause-in-array-fields)
- [99: How would you build a form with hundreds of fields and keep it fast?](#99-how-would-you-build-a-form-with-hundreds-of-fields-and-keep-it-fast)
- [100: How would you implement autosave without saving invalid data?](#100-how-would-you-implement-autosave-without-saving-invalid-data)
- [101: How do form-level listeners differ from field listeners?](#101-how-do-form-level-listeners-differ-from-field-listeners)
- [102: How do you build a form from a JSON config, like a form builder?](#102-how-do-you-build-a-form-from-a-json-config-like-a-form-builder)
- [103: How do you use TanStack Form without any UI framework?](#103-how-do-you-use-tanstack-form-without-any-ui-framework)
- [104: How would you unit test complex validation rules without rendering?](#104-how-would-you-unit-test-complex-validation-rules-without-rendering)
- [105: How do you make a TanStack Form accessible?](#105-how-do-you-make-a-tanstack-form-accessible)
- [106: How do you map server-side field errors from an API response onto the form?](#106-how-do-you-map-server-side-field-errors-from-an-api-response-onto-the-form)
- [107: What does canSubmitWhenInvalid do and when would you use it?](#107-what-does-cansubmitwheninvalid-do-and-when-would-you-use-it)
- [108: What is disableErrorFlat?](#108-what-is-disableerrorflat)
- [109: Can validators return objects instead of strings?](#109-can-validators-return-objects-instead-of-strings)
- [110: How would you translate validation messages?](#110-how-would-you-translate-validation-messages)
- [111: How do you handle dependent async data, like loading cities when a country changes?](#111-how-do-you-handle-dependent-async-data-like-loading-cities-when-a-country-changes)
- [112: How do you prevent double submits?](#112-how-do-you-prevent-double-submits)
- [113: How do you warn a user about unsaved changes before leaving the page?](#113-how-do-you-warn-a-user-about-unsaved-changes-before-leaving-the-page)
- [114: How would you share one form across several routes, like a checkout flow on separate pages?](#114-how-would-you-share-one-form-across-several-routes-like-a-checkout-flow-on-separate-pages)
- [115: How does TanStack Form compare to React 19 form actions alone?](#115-how-does-tanstack-form-compare-to-react-19-form-actions-alone)
- [116: What are the trade-offs of field-level vs form-level validation?](#116-what-are-the-trade-offs-of-field-level-vs-form-level-validation)
- [117: How do you write a generic component that accepts any form?](#117-how-do-you-write-a-generic-component-that-accepts-any-form)
- [118: Your async username check shows "taken" for a name that is free. How would you debug it?](#118-your-async-username-check-shows-taken-for-a-name-that-is-free-how-would-you-debug-it)
- [119: What changes in v2 of TanStack Form?](#119-what-changes-in-v2-of-tanstack-form)
- [120: When would you not choose TanStack Form?](#120-when-would-you-not-choose-tanstack-form)

---

# Easy Questions (1-40)

## 1: What is TanStack Form?

TanStack Form is a headless library for building forms. It keeps track of form values, validation, errors, touched and dirty state, and submission. It does not ship any inputs or styles, so you render your own markup and connect it to the form.

It is written in TypeScript and is fully type-safe: field names, values and errors are inferred from your default values. It has adapters for React, Vue, Angular, Solid, Svelte, Lit and Preact.

## 2: What does "headless" mean for a form library?

Headless means the library gives you the logic and state, but no UI. TanStack Form will not render an `<input>` or an error message for you. You decide what markup and which component library to use (plain HTML, MUI, shadcn/ui, Chakra and so on), and you wire it up with values and handlers from the field.

The upside is full control over the look and behavior. The downside is that you write a bit more code at first, which most teams solve with their own reusable field components.

## 3: How do you install TanStack Form for React?

Install the React adapter package:

```bash
npm install @tanstack/react-form
```

The core logic lives in `@tanstack/form-core`, which the adapter pulls in for you. Other frameworks have their own packages, for example `@tanstack/vue-form`, `@tanstack/angular-form`, `@tanstack/solid-form` and `@tanstack/svelte-form`.

## 4: How do you create a basic form with useForm?

Call `useForm` with `defaultValues` and an `onSubmit` handler. Then render fields with `form.Field` and call `form.handleSubmit()` on submit.

```jsx
import { useForm } from "@tanstack/react-form";

export function SignupForm() {
  const form = useForm({
    defaultValues: { email: "" },
    onSubmit: async ({ value }) => {
      console.log("submitted", value);
    },
  });

  return (
    <form
      onSubmit={(e) => {
        e.preventDefault();
        form.handleSubmit();
      }}
    >
      <form.Field name="email">
        {(field) => (
          <input
            value={field.state.value}
            onChange={(e) => field.handleChange(e.target.value)}
            onBlur={field.handleBlur}
          />
        )}
      </form.Field>
      <button type="submit">Sign up</button>
    </form>
  );
}
```

## 5: Why do you need to call e.preventDefault() in the submit handler?

A normal HTML form submit reloads the page or navigates to the `action` URL. Calling `e.preventDefault()` stops that, so `form.handleSubmit()` can run validation and your `onSubmit` code in JavaScript. Many people also call `e.stopPropagation()` so a nested form does not trigger a parent form's submit.

## 6: What is the purpose of defaultValues?

`defaultValues` sets the starting value of every field. TanStack Form also uses it to infer types, so if `defaultValues` is `{ age: 0 }`, then `field.state.value` for `age` is a `number`. It is also the value the form goes back to when you call `form.reset()`, and it is what fields compare against to know if they still have their default value.

## 7: What is the form.Field component?

`form.Field` connects one value in the form to your UI. You give it a `name` and a render function as children. The render function receives a `field` object with the current value, meta data like errors, and handlers like `handleChange` and `handleBlur`.

Each `form.Field` subscribes only to its own slice of state, so typing in one field does not re-render the others.

## 8: What does the field object give you inside the render function?

The most used parts are:

- `field.name`: the field's path, for example `"email"` or `"people[0].name"`
- `field.state.value`: the current value
- `field.state.meta`: errors, `isTouched`, `isDirty`, `isValidating` and more
- `field.handleChange(value)`: updates the value and runs change validation
- `field.handleBlur()`: marks the field as blurred and runs blur validation
- `field.form`: the parent form instance

## 9: What is the difference between field.handleChange and field.setValue?

`field.handleChange(value)` is meant for user input. It updates the value, marks the field as touched and dirty, and runs the `onChange` validators and listeners.

`field.setValue(value)` is a lower-level method. It also updates the value, but it is meant for code that sets values directly. In everyday components, use `handleChange` for inputs.

## 10: How do you show validation errors for a field?

Read `field.state.meta.errors`, which is an array. Usually you only show errors once the field was touched, so the user isn't greeted with red text.

```jsx
<form.Field
  name="username"
  validators={{
    onChange: ({ value }) =>
      value.length < 3 ? "Username must be at least 3 characters" : undefined,
  }}
>
  {(field) => (
    <>
      <input
        value={field.state.value}
        onChange={(e) => field.handleChange(e.target.value)}
        onBlur={field.handleBlur}
      />
      {field.state.meta.isTouched && field.state.meta.errors.length > 0 && (
        <em>{field.state.meta.errors.join(", ")}</em>
      )}
    </>
  )}
</form.Field>
```

## 11: How does a validator function work?

A validator is a function that receives the current value and returns an error or nothing. If it returns `undefined` (or another falsy value), the field is valid. If it returns a string or an object, that becomes the error.

Field validators receive `{ value, fieldApi }`. Form-level validators receive `{ value, formApi }`, where `value` is all form values.

## 12: What validation events does TanStack Form support?

You can attach validators to these events in the `validators` option:

- `onMount`: when the field or form mounts
- `onChange`: on every value change
- `onBlur`: when the field loses focus
- `onSubmit`: when the form is submitted
- `onDynamic`: rules that change based on submit state (used with `revalidateLogic`)

Most of them have async versions too: `onChangeAsync`, `onBlurAsync`, `onSubmitAsync` and `onDynamicAsync`.

## 13: How do you validate a field only when it loses focus?

Use `onBlur` instead of `onChange` in the `validators` option, and make sure the input calls `field.handleBlur`.

```jsx
<form.Field
  name="email"
  validators={{
    onBlur: ({ value }) =>
      !value.includes("@") ? "Enter a valid email" : undefined,
  }}
>
  {(field) => (
    <input
      value={field.state.value}
      onChange={(e) => field.handleChange(e.target.value)}
      onBlur={field.handleBlur}
    />
  )}
</form.Field>
```

If you forget `onBlur={field.handleBlur}`, blur validation never runs.

## 14: What is the difference between isTouched and isDirty?

`isTouched` becomes `true` as soon as the user changes the field or blurs it. `isDirty` becomes `true` once the value has been changed at least once.

In v1, `isDirty` stays `true` even if the user changes the value back to the default. If you want to know whether the value currently equals the default, use `isDefaultValue`.

## 15: What is isPristine?

`isPristine` is the opposite of `isDirty`. It is `true` while the user has not changed the field yet. Once the value changes, it becomes `false` and stays that way until the field or form is reset.

## 16: What is isBlurred?

`isBlurred` is a meta flag that turns `true` after `field.handleBlur()` has been called at least once. It is useful when you want to show errors only after the user leaves a field, not while they are still typing.

## 17: How do you disable the submit button while the form is invalid or submitting?

Subscribe to `canSubmit` and `isSubmitting` with `form.Subscribe`:

```jsx
<form.Subscribe selector={(state) => [state.canSubmit, state.isSubmitting]}>
  {([canSubmit, isSubmitting]) => (
    <button type="submit" disabled={!canSubmit}>
      {isSubmitting ? "Saving..." : "Save"}
    </button>
  )}
</form.Subscribe>
```

Only this part re-renders when those two values change.

## 18: What does canSubmit mean?

`canSubmit` is `false` when the form has errors after the user has interacted with it, or while it is submitting. Note that a fresh form with no touched fields can still have `canSubmit` as `true` even if its values would fail validation, because validators have not run yet. Validation runs on submit anyway, so invalid data won't reach `onSubmit`.

## 19: What is form.Subscribe used for?

`form.Subscribe` lets a part of your UI react to form state without re-rendering the whole form component. You pass a `selector` that picks the values you need, and the children render function gets the selected result. It re-renders only when the selected value changes.

It is often used for submit buttons, live previews and "you have unsaved changes" messages.

## 20: What is the useStore hook?

`useStore` reads form state inside a component and re-renders when the selected slice changes. You pass the form's store and a selector.

```jsx
import { useStore } from "@tanstack/react-form";

const firstName = useStore(form.store, (state) => state.values.firstName);
```

Use `useStore` when you need the value in your component logic. Use `form.Subscribe` when you only need it in a piece of JSX.

## 21: Why should you always pass a selector to useStore?

Without a selector, the component subscribes to the whole form state and re-renders on every keystroke in any field. With a selector, it re-renders only when the picked value changes. On a big form this is the difference between a snappy UI and a laggy one.

## 22: How do you reset a form?

Call `form.reset()`. It sets all values back to `defaultValues` and clears touched, dirty and error state.

```jsx
<button type="button" onClick={() => form.reset()}>
  Reset
</button>
```

Use `type="button"` (or `type="reset"` together with `e.preventDefault()`), so the button doesn't trigger a native form reset or submit.

## 23: What arguments does onSubmit receive?

`onSubmit` receives an object with:

- `value`: the current form values
- `formApi`: the form instance, useful for `formApi.reset()` after a successful save
- `meta`: extra data passed to `handleSubmit` (see `onSubmitMeta`)

```js
onSubmit: async ({ value, formApi }) => {
  await saveUser(value);
  formApi.reset();
};
```

## 24: Does TanStack Form wait for an async onSubmit?

Yes. If `onSubmit` returns a promise, `isSubmitting` stays `true` until it resolves or rejects. That makes it easy to show a spinner and disable the button during the request.

## 25: What are submissionAttempts and isSubmitted?

`submissionAttempts` counts how many times the user tried to submit, including failed attempts. `isSubmitted` becomes `true` after a submit finished. `isSubmitSuccessful` tells you whether the last submit completed without validation errors or a thrown error in `onSubmit`.

A common use of `submissionAttempts` is to show all errors only after the first submit attempt.

## 26: How do you handle a checkbox field?

Use `checked` instead of `value` and pass `e.target.checked` to `handleChange`.

```jsx
<form.Field name="acceptTerms">
  {(field) => (
    <label>
      <input
        type="checkbox"
        checked={field.state.value}
        onChange={(e) => field.handleChange(e.target.checked)}
        onBlur={field.handleBlur}
      />
      I accept the terms
    </label>
  )}
</form.Field>
```

The default value should be a boolean, for example `acceptTerms: false`.

## 27: How do you handle a number input?

`e.target.value` is always a string, so convert it before calling `handleChange`. Otherwise the stored value becomes a string even though the type says `number`.

```jsx
<input
  type="number"
  value={field.state.value}
  onChange={(e) => field.handleChange(e.target.valueAsNumber)}
/>
```

You can also use `Number(e.target.value)`. Decide how to handle an empty input, since it gives `NaN`.

## 28: How do you handle a select field?

It works like a text input. Bind `value` and call `handleChange` with `e.target.value`.

```jsx
<form.Field name="country">
  {(field) => (
    <select
      value={field.state.value}
      onChange={(e) => field.handleChange(e.target.value)}
    >
      <option value="">Choose a country</option>
      <option value="ge">Georgia</option>
      <option value="de">Germany</option>
    </select>
  )}
</form.Field>
```

## 29: How do you access nested values in a field name?

Use dot notation for objects and brackets for arrays. TanStack Form type-checks these paths.

```jsx
<form.Field name="address.city">{/* ... */}</form.Field>
<form.Field name="contacts[0].phone">{/* ... */}</form.Field>
```

If you type a path that doesn't exist in `defaultValues`, TypeScript shows an error.

## 30: Is TanStack Form controlled or uncontrolled?

It is controlled. The form store holds the value, and your input reads `field.state.value` and writes back through `field.handleChange`. This makes the value always available to validators, listeners and other fields. Because each field subscribes separately, controlled inputs don't cause the whole form to re-render.

## 31: Which frameworks does TanStack Form support?

It has official adapters for React, Vue, Angular, Solid, Svelte, Lit and Preact. All of them share `@tanstack/form-core`, so concepts like `FormApi`, `FieldApi`, validators and meta state are the same. Only the way you bind to the UI changes per framework.

## 32: How is TanStack Form different from React Hook Form?

React Hook Form mostly uses uncontrolled inputs with refs and is React only. TanStack Form uses controlled inputs with a fine-grained store, works across several frameworks, and has very strong type inference for field names and values without extra generics.

Both are fast and both support schema validation. TanStack Form tends to need more code for simple forms but gives more control in complex ones, for example with linked fields, async validation with debouncing and form composition.

## 33: Can you use TanStack Form without TypeScript?

Yes, it works in plain JavaScript. You just lose the type checking of field names and values. The library is designed TypeScript first, so you get the most out of it when you write TS, but nothing in the API requires it.

## 34: What is an async validator?

An async validator returns a promise. It is useful for checks that need the server, like "is this username taken?".

```jsx
<form.Field
  name="username"
  validators={{
    onChangeAsyncDebounceMs: 500,
    onChangeAsync: async ({ value }) => {
      const res = await fetch(
        `/api/username-available?u=${encodeURIComponent(value)}`,
      );
      const { available } = await res.json();
      return available ? undefined : "This username is taken";
    },
  }}
>
  {/* ... */}
</form.Field>
```

While it runs, `field.state.meta.isValidating` is `true`.

## 35: What does onChangeAsyncDebounceMs do?

It waits a number of milliseconds after the last change before running `onChangeAsync`. Without it, an async check fires on every keystroke and floods your API. There is also `onBlurAsyncDebounceMs`, and the field-level `asyncDebounceMs` option sets a default for all async validators of that field.

## 36: How do you show a loading indicator during async validation?

Read `field.state.meta.isValidating`:

```jsx
{
  field.state.meta.isValidating && <span>Checking...</span>;
}
```

For the whole form, `form.state.isValidating` (or `isFieldsValidating`) tells you whether any validation is still running.

## 37: How do you use a Zod schema to validate a field?

TanStack Form v1 supports Standard Schema, so you can pass a Zod, Valibot or ArkType schema directly as a validator. No adapter package is needed.

```jsx
import { z } from "zod";

<form.Field
  name="age"
  validators={{ onChange: z.number().min(18, "You must be 18 or older") }}
>
  {(field) => (
    <>
      <input
        type="number"
        value={field.state.value}
        onChange={(e) => field.handleChange(e.target.valueAsNumber)}
      />
      {field.state.meta.errors.map((err) => (
        <p key={err?.message}>{err?.message}</p>
      ))}
    </>
  )}
</form.Field>;
```

With a schema, errors are issue objects, so you read `.message`.

## 38: What is Standard Schema?

Standard Schema is a small shared interface that validation libraries implement, such as Zod, Valibot, ArkType and Effect Schema. Because they share one interface, tools like TanStack Form can accept any of them without a separate adapter for each library. In older (pre-v1) versions you needed packages like `@tanstack/zod-form-adapter`; those are legacy now.

## 39: How do you validate the whole form at once?

Put validators on `useForm` instead of on a field. A form-level validator gets all values.

```js
const form = useForm({
  defaultValues: { password: "", confirm: "" },
  validators: {
    onChange: ({ value }) =>
      value.password !== value.confirm ? "Passwords do not match" : undefined,
  },
  onSubmit: ({ value }) => console.log(value),
});
```

The error appears in `form.state.errors`.

## 40: How do you show form-level errors?

Subscribe to `state.errors` (or `state.errorMap` if you need to know which event caused the error):

```jsx
<form.Subscribe selector={(state) => state.errors}>
  {(errors) => errors.length > 0 && <p role="alert">{errors.join(", ")}</p>}
</form.Subscribe>
```

# Moderate Questions (41-80)

## 41: How do you build an array field, like a list of people?

Give the field `mode="array"`. Then render one sub-field per item using an indexed name, and use `pushValue` and `removeValue` to change the list.

```jsx
const form = useForm({
  defaultValues: { people: [{ name: "" }] },
  onSubmit: ({ value }) => console.log(value),
});

<form.Field name="people" mode="array">
  {(field) => (
    <div>
      {field.state.value.map((_, i) => (
        <div key={i}>
          <form.Field name={`people[${i}].name`}>
            {(sub) => (
              <input
                value={sub.state.value}
                onChange={(e) => sub.handleChange(e.target.value)}
              />
            )}
          </form.Field>
          <button type="button" onClick={() => field.removeValue(i)}>
            Remove
          </button>
        </div>
      ))}
      <button type="button" onClick={() => field.pushValue({ name: "" })}>
        Add person
      </button>
    </div>
  )}
</form.Field>;
```

## 42: What helper methods do array fields have?

On the field object you get:

- `pushValue(item)`: add to the end
- `insertValue(index, item)`: add at a position
- `removeValue(index)`: remove one item
- `replaceValue(index, item)`: replace one item
- `swapValues(a, b)`: swap two items
- `moveValue(from, to)`: move an item
- `clearValues()`: empty the array

The form has matching methods that take a field name first, such as `form.pushFieldValue('people', item)` and `form.removeFieldValue('people', 0)`.

## 43: Why do the array helpers matter compared to just calling handleChange with a new array?

The helpers also keep the meta state in sync. When you remove item 2, the touched and error state of item 3 has to move to index 2. If you rebuild the array yourself with `handleChange`, values move but meta can stay at the old index, so an error can show up next to the wrong row.

## 44: What are field listeners?

Listeners let you run side effects when something happens to a field, without mixing that code into validation. You can listen to `onChange`, `onBlur`, `onMount` and `onSubmit`.

```jsx
<form.Field
  name="country"
  listeners={{
    onChange: ({ value }) => {
      form.setFieldValue("province", "");
    },
  }}
>
  {/* ... */}
</form.Field>
```

Here, picking a new country clears the province field.

## 45: How do you debounce a listener?

Use `onChangeDebounceMs` (or `onBlurDebounceMs`) inside `listeners`. This is handy for things like autosave.

```jsx
listeners={{
  onChangeDebounceMs: 800,
  onChange: ({ value }) => saveDraft({ notes: value }),
}}
```

## 46: What is the difference between a listener and a validator?

A validator decides whether a value is valid and returns an error. A listener just reacts to an event and returns nothing that the form uses. Use validators for rules and messages, and listeners for side effects like resetting another field, saving a draft or sending analytics.

## 47: How do you revalidate a field when another field changes?

Use `onChangeListenTo` (or `onBlurListenTo`) in the dependent field's validators. A common example is "confirm password":

```jsx
<form.Field
  name="confirmPassword"
  validators={{
    onChangeListenTo: ["password"],
    onChange: ({ value, fieldApi }) =>
      value !== fieldApi.form.getFieldValue("password")
        ? "Passwords do not match"
        : undefined,
  }}
>
  {/* ... */}
</form.Field>
```

Now when `password` changes, `confirmPassword` validates again.

## 48: How do you set errors on specific fields from a form-level validator?

Return an object with `form` and `fields` keys. Each key in `fields` is a field name.

```js
const form = useForm({
  defaultValues: { startDate: "", endDate: "" },
  validators: {
    onChange: ({ value }) => {
      if (value.endDate && value.endDate < value.startDate) {
        return {
          form: "Check the dates",
          fields: { endDate: "End date must be after start date" },
        };
      }
      return undefined;
    },
  },
});
```

The field error shows up in that field's `meta.errors`, so field components don't need to know the rule lives at the form level.

## 49: How do you validate the whole form with one Zod schema?

Pass the schema as a form validator. Errors are mapped to the matching fields by path.

```js
import { z } from "zod";

const schema = z.object({
  email: z.string().email("Invalid email"),
  age: z.number().min(18, "Must be 18 or older"),
});

const form = useForm({
  defaultValues: { email: "", age: 0 },
  validators: { onChange: schema },
  onSubmit: ({ value }) => console.log(value),
});
```

Each field still reads its own errors from `field.state.meta.errors`.

## 50: What is errorMap and how is it different from errors?

`errors` is a flat array of all current errors for a field or form. `errorMap` is an object keyed by the event that produced the error: `onChange`, `onBlur`, `onSubmit`, `onMount`, `onServer` and so on.

Use `errorMap` when you want to show different things depending on the source, for example only showing `onSubmit` errors after a submit attempt.

```jsx
{
  field.state.meta.errorMap.onBlur && <p>{field.state.meta.errorMap.onBlur}</p>;
}
```

## 51: What is formOptions and why use it?

`formOptions` creates a typed options object you can share between files. You define default values and validators once and reuse them in `useForm`, in `withForm` components and on the server.

```js
import { formOptions } from "@tanstack/react-form";

export const userFormOpts = formOptions({
  defaultValues: { firstName: "", lastName: "", age: 0 },
});

// later
const form = useForm({ ...userFormOpts, onSubmit: ({ value }) => save(value) });
```

## 52: How do you set a field value from code?

Use `form.setFieldValue(name, value)`. It also accepts an updater function.

```js
form.setFieldValue("quantity", (old) => old + 1);
```

You can pass options as a third argument, for example `{ dontUpdateMeta: true }` if the change should not mark the field as touched or dirty.

## 53: How do you read a field value outside its Field component?

For a one-time read, like inside an event handler, use `form.getFieldValue('email')` or `form.state.values.email`. For a value that drives rendering, use `useStore(form.store, (s) => s.values.email)` or `form.Subscribe`, otherwise your component won't re-render when it changes.

## 54: How do you trigger validation manually?

Use `form.validateField(name, cause)` for one field or `form.validateAllFields(cause)` for all of them. The cause is the event to run, such as `'change'`, `'blur'` or `'submit'`. On a field instance you can call `field.validate('change')`.

This is common in multi-step forms, where you validate the fields of the current step before moving on.

## 55: How do you run code when the user submits an invalid form?

Use the `onSubmitInvalid` option. It runs instead of `onSubmit` when validation fails.

```js
const form = useForm({
  defaultValues: { email: "" },
  onSubmit: ({ value }) => save(value),
  onSubmitInvalid: ({ value, formApi }) => {
    console.log("Invalid submit", formApi.state.errors);
  },
});
```

It is a good place to scroll to or focus the first invalid input.

## 56: How do you pass extra data to onSubmit, like which button was clicked?

Set `onSubmitMeta` in the options to declare the default and the type, then pass meta to `handleSubmit`.

```jsx
const form = useForm({
  defaultValues: { title: "" },
  onSubmitMeta: { action: "save" },
  onSubmit: async ({ value, meta }) => {
    if (meta.action === "publish") await publish(value);
    else await saveDraft(value);
  },
});

<button type="button" onClick={() => form.handleSubmit({ action: "publish" })}>
  Publish
</button>;
```

## 57: How do you load initial values from an API?

The simplest way is to wait for the data and then render the form with it as `defaultValues`. With TanStack Query:

```jsx
function EditUserPage({ id }) {
  const { data, isPending } = useQuery({
    queryKey: ["user", id],
    queryFn: () => getUser(id),
  });
  if (isPending) return <p>Loading...</p>;
  return <EditUserForm user={data} />;
}

function EditUserForm({ user }) {
  const form = useForm({
    defaultValues: { name: user.name, email: user.email },
    onSubmit: ({ value }) => updateUser(user.id, value),
  });
  // ...
}
```

Splitting the form into its own component means `useForm` runs only once the data exists. If you need to swap data later, call `form.reset(newValues)` or give the form component a `key`.

## 58: How do you reset the form to new values instead of the original defaults?

Pass the values to `reset`:

```js
form.reset({ name: "Nino", email: "nino@example.com" });
```

By default this also makes those values the new defaults. If you want to keep the old defaults and only change the current values, pass `{ keepDefaultValues: true }` as the second argument.

## 59: How do you reset a single field?

Call `form.resetField('email')`. It puts that one field back to its default value and clears its meta, without touching the rest of the form.

## 60: What does createFormHook do?

`createFormHook` builds a custom version of `useForm` for your app, with your own field and form components already attached. This cuts a lot of repeated wiring.

```jsx
import { createFormHook, createFormHookContexts } from "@tanstack/react-form";

export const { fieldContext, formContext, useFieldContext, useFormContext } =
  createFormHookContexts();

export const { useAppForm, withForm } = createFormHook({
  fieldContext,
  formContext,
  fieldComponents: { TextField },
  formComponents: { SubmitButton },
});
```

## 61: How do you write a reusable TextField component for createFormHook?

Read the field from context with `useFieldContext`. You give it the value type, and you don't need to pass the field as a prop.

```jsx
import { useFieldContext } from "./form-context";

export function TextField({ label }) {
  const field = useFieldContext();
  return (
    <label>
      {label}
      <input
        value={field.state.value}
        onChange={(e) => field.handleChange(e.target.value)}
        onBlur={field.handleBlur}
      />
      {field.state.meta.isTouched &&
        field.state.meta.errors.map((err) => (
          <em key={String(err)}>{String(err)}</em>
        ))}
    </label>
  );
}
```

In TypeScript you would write `useFieldContext<string>()`.

## 62: How do you use useAppForm and AppField?

`useAppForm` takes the same options as `useForm`. Use `form.AppField` instead of `form.Field` to get your registered field components on the `field` object, and wrap form components in `form.AppForm`.

```jsx
function ProfileForm() {
  const form = useAppForm({
    defaultValues: { name: "" },
    onSubmit: ({ value }) => save(value),
  });

  return (
    <form
      onSubmit={(e) => {
        e.preventDefault();
        form.handleSubmit();
      }}
    >
      <form.AppField name="name">
        {(field) => <field.TextField label="Name" />}
      </form.AppField>
      <form.AppForm>
        <form.SubmitButton />
      </form.AppForm>
    </form>
  );
}
```

## 63: What is withForm used for?

`withForm` lets you split a large form into smaller components while keeping full type safety. You give it the form options (so it knows the types), extra props, and a render function that receives `form`.

```jsx
const AddressSection = withForm({
  ...checkoutFormOpts,
  props: { title: "Address" },
  render: function Render({ form, title }) {
    return (
      <fieldset>
        <legend>{title}</legend>
        <form.AppField name="address.city">
          {(f) => <f.TextField label="City" />}
        </form.AppField>
      </fieldset>
    );
  },
});

// usage
<AddressSection form={form} title="Shipping address" />;
```

Use a named function in `render`, not an arrow function, so the React ESLint rules of hooks don't complain.

## 64: How do you write a SubmitButton form component?

Use `useFormContext` to get the form, then subscribe to the state you need.

```jsx
export function SubmitButton({ label = "Submit" }) {
  const form = useFormContext();
  return (
    <form.Subscribe selector={(s) => s.isSubmitting}>
      {(isSubmitting) => (
        <button type="submit" disabled={isSubmitting}>
          {label}
        </button>
      )}
    </form.Subscribe>
  );
}
```

It must be rendered inside `form.AppForm` so the context exists.

## 65: How do you show server errors after submit?

One clean way is a form-level `onSubmitAsync` validator that calls the server and returns field errors. These land in the matching fields like any other error.

```js
const form = useForm({
  defaultValues: { email: "" },
  validators: {
    onSubmitAsync: async ({ value }) => {
      const res = await fetch("/api/check", {
        method: "POST",
        body: JSON.stringify(value),
      });
      if (res.status === 409) {
        return { fields: { email: "This email is already registered" } };
      }
      return undefined;
    },
  },
  onSubmit: ({ value }) => save(value),
});
```

If the error only shows up during the real save, you can also call `formApi.setFieldMeta` in `onSubmit` to put the message on the field.

## 66: How do you build a multi-step (wizard) form?

Keep one `useForm` for all steps and render only the current step's fields. Values of hidden steps stay in the form store, so going back keeps the data. Before moving forward, validate the current step's fields:

```js
async function next() {
  await Promise.all(
    stepFields[step].map((name) => form.validateField(name, "submit")),
  );
  const hasErrors = stepFields[step].some(
    (name) => form.getFieldMeta(name)?.errors.length > 0,
  );
  if (!hasErrors) setStep(step + 1);
}
```

On the last step, call `form.handleSubmit()` to validate everything and submit.

## 67: How do you handle conditional fields that appear and disappear?

Render the field only when the condition is true, based on a value read with `form.Subscribe` or `useStore`. When the field unmounts, its value stays in the form state. If the hidden value should not be submitted, clear it in a listener or remove it in `onSubmit`. You can also call `form.deleteField(name)` to remove the field's value and meta.

## 68: How do you build a radio group?

Render one input per option and compare each option with the current value.

```jsx
<form.Field name="plan">
  {(field) =>
    ["free", "pro", "team"].map((plan) => (
      <label key={plan}>
        <input
          type="radio"
          name={field.name}
          value={plan}
          checked={field.state.value === plan}
          onChange={() => field.handleChange(plan)}
          onBlur={field.handleBlur}
        />
        {plan}
      </label>
    ))
  }
</form.Field>
```

## 69: How do you handle a file input?

File inputs can't be controlled with a `value`, so only handle `onChange` and store the `File` object.

```jsx
<form.Field
  name="avatar"
  validators={{
    onChange: ({ value }) =>
      value && value.size > 2_000_000 ? "File must be under 2 MB" : undefined,
  }}
>
  {(field) => (
    <input
      type="file"
      accept="image/*"
      onChange={(e) => field.handleChange(e.target.files?.[0] ?? null)}
    />
  )}
</form.Field>
```

Set the default to `null`. In `onSubmit`, put the file into a `FormData` object for the upload.

## 70: How do you integrate TanStack Form with a UI library like MUI or shadcn/ui?

Pass the field's value and handlers into the library component, and map the meta to its error props.

```jsx
<form.Field name="email">
  {(field) => (
    <TextField
      label="Email"
      value={field.state.value}
      onChange={(e) => field.handleChange(e.target.value)}
      onBlur={field.handleBlur}
      error={field.state.meta.isTouched && !field.state.meta.isValid}
      helperText={field.state.meta.errors[0]}
    />
  )}
</form.Field>
```

Doing this once inside a `createFormHook` field component keeps the rest of the code short.

## 71: What is the useField hook and when would you use it?

`useField` creates a field from a hook instead of a component: `const field = useField({ form, name: 'email' })`. It is less common than `form.Field`. The component version is usually preferred because it scopes re-renders to the field's own markup, while `useField` re-renders the whole component that calls it.

## 72: How do you validate a field when the form mounts?

Use `onMount`. This shows errors right away, for example when editing saved data that is no longer valid.

```jsx
<form.Field
  name="phone"
  validators={{
    onMount: ({ value }) =>
      !value ? "Phone number is now required" : undefined,
  }}
>
  {/* ... */}
</form.Field>
```

Note that an `onMount` error at form level can keep `canSubmit` false from the start.

## 73: What does asyncAlways do?

By default, if a sync validator for an event fails, the async validator for that event is skipped. There is no point asking the server if the value is already wrong locally. Setting `asyncAlways: true` on the field makes async validators run even when sync ones fail.

## 74: How do you use TanStack Form in Vue?

Install `@tanstack/vue-form`. The API is almost the same; fields use a scoped slot.

```vue
<script setup>
import { useForm } from "@tanstack/vue-form";

const form = useForm({
  defaultValues: { name: "" },
  onSubmit: async ({ value }) => console.log(value),
});
</script>

<template>
  <form @submit.prevent="form.handleSubmit">
    <form.Field name="name">
      <template v-slot="{ field }">
        <input
          :value="field.state.value"
          @input="(e) => field.handleChange(e.target.value)"
          @blur="field.handleBlur"
        />
      </template>
    </form.Field>
    <button type="submit">Save</button>
  </form>
</template>
```

## 75: How do you use TanStack Form in Angular?

Install `@tanstack/angular-form`. Create the form with `injectForm`, and connect fields with the `tanstackField` directive.

```ts
import { Component } from "@angular/core";
import { injectForm, TanStackField } from "@tanstack/angular-form";

@Component({
  selector: "app-name-form",
  imports: [TanStackField],
  template: `
    <ng-container [tanstackField]="form" name="name" #name="field">
      <input
        [value]="name.api.state.value"
        (input)="name.api.handleChange($any($event).target.value)"
        (blur)="name.api.handleBlur()"
      />
    </ng-container>
    <button (click)="form.handleSubmit()">Save</button>
  `,
})
export class NameFormComponent {
  form = injectForm({
    defaultValues: { name: "" },
    onSubmit: ({ value }) => console.log(value),
  });
}
```

Use `injectStore(this.form, selector)` to read form state as a signal.

## 76: How do you debug a TanStack Form?

The official option is the devtools plugin. Install `@tanstack/react-devtools` and `@tanstack/react-form-devtools`, then render the devtools near the root:

```jsx
import { TanStackDevtools } from "@tanstack/react-devtools";
import { formDevtoolsPlugin } from "@tanstack/react-form-devtools";

<TanStackDevtools plugins={[formDevtoolsPlugin()]} />;
```

It shows values, field meta and validation state of mounted forms. A quick alternative is printing `form.state` with `form.Subscribe` and `JSON.stringify`.

## 77: How do you test a TanStack Form component?

Test it like a user would with React Testing Library: type into inputs, blur, submit, and check what appears.

```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

test("shows an error for a short username", async () => {
  const user = userEvent.setup();
  render(<SignupForm />);
  await user.type(screen.getByLabelText(/username/i), "ab");
  await user.tab();
  expect(await screen.findByText(/at least 3 characters/i)).toBeInTheDocument();
});
```

Use `findBy` queries for async validators, and fake timers if you test debounced validation.

## 78: How do you focus the first invalid field after a failed submit?

In `onSubmitInvalid`, find the first input with `aria-invalid="true"` and focus it. This works if your field components set `aria-invalid` from the meta.

```js
onSubmitInvalid: () => {
  const el = document.querySelector('[aria-invalid="true"]');
  if (el instanceof HTMLElement) el.focus();
},
```

## 79: How do you compute a value from other fields, like a total price?

Read the values you need with `useStore` or `form.Subscribe` and calculate it during render. You don't need a separate field for derived data.

```jsx
<form.Subscribe selector={(s) => s.values.items}>
  {(items) => (
    <p>Total: {items.reduce((sum, i) => sum + i.price * i.qty, 0)}</p>
  )}
</form.Subscribe>
```

If the server needs the total, calculate it again on the server instead of trusting the client.

## 80: What is a field's defaultValue option and when is it useful?

A field can set its own `defaultValue`, which is used if the form's `defaultValues` doesn't have that key. It's useful for fields that are added later, like conditional fields. Still, putting all defaults in `useForm` is clearer, because types and resets then come from one place.

# Advanced Questions (81-120)

## 81: How is TanStack Form built under the hood?

The core, `@tanstack/form-core`, has two main classes: `FormApi` and `FieldApi`. The state lives in TanStack Store, a small reactive store with derived values. Framework adapters like `@tanstack/react-form` are thin layers: they create the core objects, subscribe to the store and re-render when the selected state changes.

Because all logic is in the framework-free core, behavior is the same in React, Vue, Angular and the rest.

## 82: Why does typing in one field not re-render the whole form?

`useForm` itself does not subscribe the component to form state. Each `form.Field`, `form.Subscribe` or `useStore` call subscribes to its own slice through a selector. When a value changes, the store notifies subscribers, and only those whose selected value changed re-render. That is why you should keep `form.state` reads out of the main render and use selectors instead.

## 83: How does useStore decide whether to re-render?

It runs your selector on each store change and compares the new result with the old one. React's `useStore` from TanStack Store uses a shallow comparison by default, so returning a small array or object like `[s.canSubmit, s.isSubmitting]` is fine. But returning a newly built nested structure, like `s.values.items.map(...)`, gives a new object every time and causes a re-render on every change. Select the raw data and compute in render instead.

## 84: How does TanStack Form infer the types of field names?

It uses the type of `defaultValues` to build a union of all valid paths with a utility type (`DeepKeys`). For `{ user: { name: string }, tags: string[] }` the valid names include `"user"`, `"user.name"`, `"tags"` and `` `tags[${number}]` ``. Then `DeepValue` gives the value type at a path. This is why `name="user.nmae"` is a type error and why `field.state.value` has the right type without any generics.

## 85: Why does TanStack Form discourage passing generics to useForm?

`FormApi` has many generic parameters (values, and the type of each validator on each event, plus submit meta). Writing them by hand is error prone and breaks when the library adds one. The docs recommend letting inference do the work from `defaultValues` and validators. If you need a typed object to pass around, use `formOptions`, `withForm`, or `ReturnType<typeof useAppForm>` instead of spelling out `FormApi<...>`.

## 86: How do you type defaultValues when the initial value is empty or null?

Inference uses the literal shape you pass, so `{ birthday: null }` gives the type `null`, which you can never change. Write the type explicitly on the object:

```ts
type Values = { birthday: Date | null; tags: string[] };

const defaultValues: Values = { birthday: null, tags: [] };

const form = useForm({ defaultValues, onSubmit: ({ value }) => save(value) });
```

Using `as Values` on the object also works, but a typed variable is safer because it still checks the shape.

## 87: In what order do validators run, and how do sync and async validators interact?

For a given event (for example change), the sync validator runs first. If it returns an error, the async validator for that event is skipped, unless `asyncAlways` is set. If sync passes, the async validator runs after its debounce. Field and form validators both run for the event, and a field error coming from the form validator (through the `fields` key) is merged into that field's `errorMap`.

## 88: How does TanStack Form deal with race conditions in async validation?

Each new async validation for a field cancels the previous one. Async validators receive an `AbortSignal`, so you can pass it to `fetch` and cancel the real request too:

```js
validators: {
  onChangeAsyncDebounceMs: 400,
  onChangeAsync: async ({ value, signal }) => {
    const res = await fetch(`/api/slug-free?slug=${encodeURIComponent(value)}`, { signal });
    const { free } = await res.json();
    return free ? undefined : 'Slug already used';
  },
},
```

Without this, a slow response for an older value could overwrite the result for the newest value.

## 89: What is onDynamic and revalidateLogic?

`onDynamic` is a validator whose timing can change based on the form's submit state. You turn it on by passing `revalidateLogic()` as the form's `validationLogic`.

```js
import { revalidateLogic, useForm } from "@tanstack/react-form";

const form = useForm({
  defaultValues: { email: "" },
  validationLogic: revalidateLogic({
    mode: "submit",
    modeAfterSubmission: "change",
  }),
  validators: {
    onDynamic: ({ value }) =>
      !value.email ? { fields: { email: "Email is required" } } : undefined,
  },
});
```

This gives the common UX: no errors while the user fills the form, validation on the first submit, and live revalidation on change after that. Without `revalidateLogic`, `onDynamic` never runs.

## 90: Why does a schema with transforms cause trouble in onSubmit?

The form stores the schema's input type, not its output type. Validators only check the value; they do not replace the stored value with the parsed result. So if your Zod schema uses `.transform()` or `z.coerce`, `value` in `onSubmit` is still the raw input.

Parse it yourself when you need the output:

```js
onSubmit: async ({ value, formApi }) => {
  const parsed = schema.parse(value);
  await save(parsed);
},
```

`formApi.parseValuesWithSchema(schema)` is also available and returns the issues if parsing fails.

## 91: What is withFieldGroup and how is it different from withForm?

`withForm` builds a section that is tied to one specific form type. `withFieldGroup` builds a reusable group of fields that only knows the shape of its own part, so you can plug it into any form that has a matching sub-object.

```jsx
const PasswordFields = withFieldGroup({
  defaultValues: { password: "", confirmPassword: "" },
  render: function Render({ group }) {
    return (
      <>
        <group.AppField name="password">
          {(f) => <f.TextField label="Password" />}
        </group.AppField>
        <group.AppField name="confirmPassword">
          {(f) => <f.TextField label="Confirm password" />}
        </group.AppField>
      </>
    );
  },
});

<PasswordFields form={form} fields="account" />;
```

The `fields` prop says where the group lives in the parent form. You can also pass an object that maps group keys to different parent paths.

## 92: How do you lazy load heavy field components with createFormHook?

Field and form components passed to `createFormHook` can be `React.lazy` components. They load only when used, and you wrap the form in `Suspense`.

```jsx
import { lazy } from "react";

const RichTextField = lazy(() => import("./RichTextField"));

export const { useAppForm } = createFormHook({
  fieldContext,
  formContext,
  fieldComponents: { TextField, RichTextField },
  formComponents: { SubmitButton },
});
```

This keeps something like a rich text editor out of the main bundle.

## 93: How do you validate on the server with Next.js server actions?

Use `@tanstack/react-form-nextjs`. Share `formOptions` between client and server, create a validator with `createServerValidate`, and merge the server state back with `useTransform` and `mergeForm`.

```js
// action.js
"use server";
import {
  createServerValidate,
  ServerValidateError,
} from "@tanstack/react-form-nextjs";
import { formOpts } from "./shared";

const serverValidate = createServerValidate({
  ...formOpts,
  onServerValidate: ({ value }) =>
    value.age < 12 ? "Must be 12 or older" : undefined,
});

export async function signup(prev, formData) {
  try {
    const data = await serverValidate(formData);
    // save data
  } catch (e) {
    if (e instanceof ServerValidateError) return e.formState;
    throw e;
  }
}
```

```jsx
// client
"use client";
import { useActionState } from "react";
import {
  initialFormState,
  mergeForm,
  useForm,
  useTransform,
} from "@tanstack/react-form-nextjs";

const [state, action] = useActionState(signup, initialFormState);
const form = useForm({
  ...formOpts,
  transform: useTransform((base) => mergeForm(base, state), [state]),
});
```

The form element uses `action={action}` so it also works before JavaScript loads.

## 94: How does server validation work with TanStack Start?

There is a separate package, `@tanstack/react-form-start`. The idea is the same as with Next.js: `createServerValidate` runs your server rules, a server function validates the submitted `FormData`, and the client merges the returned state with `useTransform` and `mergeForm`. On the server you read the stored form state with `getFormData()` so the page can render errors during SSR. There is also a Remix adapter package with the same pattern.

## 95: What is the transform option and what problem does mergeForm solve?

`transform` lets you change the form state from outside the form on each render. Its main use is server state: after a server action returns errors or values, `mergeForm(baseForm, serverState)` copies them into the client form so the fields show the server errors. Without it, the client form would know nothing about what the server said.

## 96: Why is client-side validation not enough, and how do you avoid writing rules twice?

Anyone can skip client code and send a request straight to your API, so the server must validate every input again. To avoid two copies of the rules, keep one schema (for example Zod) in a shared module. Use it as a form validator on the client and call `schema.parse` (or `createServerValidate`) on the server. Server-only checks like uniqueness still live on the server.

## 97: What happens to a field's value when its component unmounts?

The value and most meta stay in the form state. Unmounting only removes the field instance and its validators. So a hidden field's value is still submitted, and a field that remounts gets its old value back. If you really want the data gone, call `form.deleteField(name)` or clear it in a listener.

## 98: What problems can using the array index as a React key cause in array fields?

When you remove or reorder items, index keys make React reuse DOM nodes for different data. Uncontrolled bits like focus, cursor position or third-party widget state can stick to the wrong row. Since TanStack Form fields are controlled, values usually stay right, but for sortable lists it's better to give each item a stable `id` in the data and use it as the key.

```js
field.pushValue({ id: crypto.randomUUID(), name: "" });
```

## 99: How would you build a form with hundreds of fields and keep it fast?

- Render each input through its own `form.Field` so updates stay local.
- Never read `form.state` or call `useStore` without a selector in the parent component.
- Prefer `onBlur` validation or debounce async validators instead of heavy `onChange` checks.
- Avoid one huge form-level schema on `onChange` for very large forms, since it runs on every keystroke; field-level rules or `onBlur`/`onSubmit` are cheaper.
- Split the UI with `withForm` and use virtualization for long lists.

TanStack Form has an official "large form" example that follows these ideas.

## 100: How would you implement autosave without saving invalid data?

Use a form-level listener with a debounce, and check validity before saving.

```js
const form = useForm({
  defaultValues: draft,
  listeners: {
    onChangeDebounceMs: 1000,
    onChange: ({ formApi }) => {
      if (formApi.state.isValid) saveDraft(formApi.state.values);
    },
  },
});
```

Keep the autosave separate from the real `onSubmit`. Also think about failed saves and saves that come back out of order; a version number or "last write wins" check on the server helps.

## 101: How do form-level listeners differ from field listeners?

Field listeners fire for one field. Form-level listeners are set on `useForm` and fire for changes in any field. They receive `formApi` and also the `fieldApi` of the field that triggered the event, so you can react to "any change" in one place, for example for autosave or analytics.

## 102: How do you build a form from a JSON config, like a form builder?

Store the config as an array of field definitions and map over it. Build `defaultValues` from the config first, so types and reset work.

```jsx
const config = [
  { name: "firstName", label: "First name", type: "text", required: true },
  { name: "age", label: "Age", type: "number" },
];

const defaultValues = Object.fromEntries(
  config.map((f) => [f.name, f.type === "number" ? 0 : ""]),
);

{
  config.map((def) => (
    <form.Field
      key={def.name}
      name={def.name}
      validators={{
        onBlur: ({ value }) =>
          def.required && !value ? "Required" : undefined,
      }}
    >
      {(field) => <DynamicInput def={def} field={field} />}
    </form.Field>
  ));
}
```

You lose some compile-time type checking here because the names come from runtime data, so validate the config itself too.

## 103: How do you use TanStack Form without any UI framework?

Create the core objects yourself and mount them.

```js
import { FieldApi, FormApi } from "@tanstack/form-core";

const form = new FormApi({
  defaultValues: { email: "" },
  onSubmit: ({ value }) => console.log(value),
});
form.mount();

const email = new FieldApi({
  form,
  name: "email",
  validators: { onChange: ({ value }) => (!value ? "Required" : undefined) },
});
email.mount();

form.store.subscribe(() => {
  console.log(form.state.values, email.state.meta.errors);
});

email.handleChange("a@b.com");
```

This is how the adapters work inside, and it is useful for unit testing form logic with no DOM.

## 104: How would you unit test complex validation rules without rendering?

Use `FormApi` and `FieldApi` from `@tanstack/form-core` (or `formOptions` shared with the app) in a plain test. Mount the form, set values, call `validateAllFields('submit')`, then check `form.state.errors` or `form.getFieldMeta(name).errors`. These tests run fast and don't break when the markup changes. Keep a few UI tests on top to check that errors are actually shown.

## 105: How do you make a TanStack Form accessible?

The library doesn't render markup, so accessibility is your job:

- Connect labels to inputs with `htmlFor` and `id`.
- Set `aria-invalid` when the field has errors.
- Link the error text with `aria-describedby`.
- Use `role="alert"` or a live region for form-level errors.
- Move focus to the first invalid field after a failed submit.

```jsx
<input
  id={field.name}
  aria-invalid={!field.state.meta.isValid}
  aria-describedby={`${field.name}-error`}
  value={field.state.value}
  onChange={(e) => field.handleChange(e.target.value)}
/>
<p id={`${field.name}-error`}>{field.state.meta.errors[0]}</p>
```

Building this once into your `createFormHook` components means every form gets it for free.

## 106: How do you map server-side field errors from an API response onto the form?

If the API returns something like `{ errors: { email: 'Taken', 'address.zip': 'Invalid' } }`, return it from a form-level `onSubmitAsync` validator under `fields`. The paths must match the form's field names.

```js
validators: {
  onSubmitAsync: async ({ value }) => {
    const res = await api.save(value);
    if (!res.ok) return { form: res.message, fields: res.errors };
    return undefined;
  },
},
```

The errors land in the `onSubmit` slot of the `errorMap`, and they clear when the user submits again. If the save itself happens here, keep `onSubmit` small (for example only redirecting), so the request doesn't run twice.

## 107: What does canSubmitWhenInvalid do and when would you use it?

By default `canSubmit` turns false when the form has errors. Setting `canSubmitWhenInvalid: true` keeps the submit button enabled even with errors. This is useful when you want users to click submit and then see all errors at once, instead of staring at a disabled button with no explanation. Validation still runs on submit, so `onSubmit` still won't get invalid data.

## 108: What is disableErrorFlat?

By default the `errors` array is a flat list built from all entries of `errorMap`. If a validator returns an array or a structured object, flattening can hide the structure you need. Setting `disableErrorFlat: true` on a field keeps errors as they were returned, so you can render complex error objects yourself, for example a list of password rules with a check mark next to each.

## 109: Can validators return objects instead of strings?

Yes. The error type is inferred from what your validators return, so you can return objects with a code, a message or extra data.

```js
validators: {
  onChange: ({ value }) =>
    value.length < 8 ? { code: 'too_short', min: 8 } : undefined,
},
```

This is useful for i18n: you return a code from the validator and translate it in the UI, instead of storing English text in validation logic.

## 110: How would you translate validation messages?

Return message keys or error codes from validators instead of final text, then translate when rendering:

```jsx
{
  field.state.meta.errors.map((err) => (
    <p key={err.code}>{t(`errors.${err.code}`, err)}</p>
  ));
}
```

With Zod, you can use custom messages that are keys, or a Zod error map, so schema errors also come out translated. Keeping translation in the UI layer means changing language doesn't require revalidating the form.

## 111: How do you handle dependent async data, like loading cities when a country changes?

Read the selected country with `useStore`, then fetch cities with TanStack Query keyed by the country. Clear the city when the country changes with a listener.

```jsx
const country = useStore(form.store, (s) => s.values.country);
const { data: cities = [] } = useQuery({
  queryKey: ["cities", country],
  queryFn: () => getCities(country),
  enabled: Boolean(country),
});

<form.Field
  name="country"
  listeners={{ onChange: () => form.setFieldValue("city", "") }}
>
  {/* ... */}
</form.Field>;
```

Keep fetched lists in the query cache, not in form values, so the form only holds what the user chose.

## 112: How do you prevent double submits?

`isSubmitting` is true while your async `onSubmit` runs, so disable the button with it. `handleSubmit` can still be called from code or by pressing Enter, so for important actions also guard on the server, for example with an idempotency key sent with the request. The client check improves UX; the server check is what keeps data correct.

## 113: How do you warn a user about unsaved changes before leaving the page?

Watch `isDirty` (or compare with defaults using `isDefaultValue` on fields) and add a `beforeunload` handler while it's true.

```jsx
const isDirty = useStore(form.store, (s) => s.isDirty);

useEffect(() => {
  if (!isDirty) return;
  const handler = (e) => e.preventDefault();
  window.addEventListener("beforeunload", handler);
  return () => window.removeEventListener("beforeunload", handler);
}, [isDirty]);
```

Remember that `isDirty` stays true after the user changes a value back. Reset the form after a successful save so the warning goes away. For in-app navigation, use your router's blocking feature (for example `useBlocker` in TanStack Router).

## 114: How would you share one form across several routes, like a checkout flow on separate pages?

A form instance lives in a component, so if each step is a separate route, the form is lost on navigation. Options:

- Put `useForm` in a layout route that wraps all steps and pass it down with context.
- Save step values to a store, URL or `sessionStorage` and use them as `defaultValues` for the next step.
- Keep all steps on one route and switch with local state.

The layout option keeps validation and dirty state in one place, which is usually the simplest.

## 115: How does TanStack Form compare to React 19 form actions alone?

React 19 actions and `useActionState` handle submission, pending state and progressive enhancement, but they don't give you per-field state, touched/dirty tracking, async field validation or typed field paths. TanStack Form fills those gaps and can work together with actions, as in the Next.js and Start integrations. For a tiny form, plain actions may be enough; for anything with real client validation, a form library saves a lot of code.

## 116: What are the trade-offs of field-level vs form-level validation?

Field-level validators are close to the input, run only for that field and are cheap. Form-level validators (often one schema) keep all rules in one place and can easily check rules that span fields, but on `onChange` they run for every keystroke in any field. A common mix is a schema at form level on `onSubmit` or `onDynamic` for completeness, plus cheap field-level `onChange`/`onBlur` checks for quick feedback.

## 117: How do you write a generic component that accepts any form?

Don't try to type a fully generic `FormApi`; it gets messy fast. Better options:

- Make field components generic over the value only and read the field from `useFieldContext<T>()`.
- Use `withFieldGroup` for groups that only care about a sub-shape.
- If a component must take the form as a prop, type it with `ReturnType<typeof useAppForm>` from your form hook, or use `withForm` with shared `formOptions`.

These keep inference working without listing every generic parameter by hand.

## 118: Your async username check shows "taken" for a name that is free. How would you debug it?

Things to check:

- Is the request cancelled when the value changes? Pass `signal` to `fetch`, or an old response may win.
- Is the debounce set, or is every keystroke firing requests?
- Is the value URL encoded in the query string?
- Does the API compare case-insensitively when the UI doesn't (or the other way round)?
- Is the result cached somewhere (browser, CDN, TanStack Query) with a stale key?

The form devtools and the network tab together usually show which response set the error.

## 119: What changes in v2 of TanStack Form?

At the time of writing, v2 is in alpha and v1 is the stable line you should use in production. The main changes in the v2 alpha are:

- Validators become a pipeline: an ordered list where each validator says which events trigger it, instead of one slot per event like `onChange` or `onBlur`.
- `defaultValues` on the form is required, and field-level `defaultValue` and `defaultMeta` are gone.
- Server validation can live in the shared form options, so client and server use one options object.
- Field components can be typed with the value types they accept, so putting a number input on a string field is a type error.
- No CommonJS build, Node.js 18 or newer, and the React adapter drops React 17.

Check the official "Migrating from v1" guide before upgrading, and don't mix v1 and v2 docs, since the site has separate versions of each page.

## 120: When would you not choose TanStack Form?

- Very simple forms, like a search box or a single newsletter input, where `useState` or a plain form action is enough.
- A team already deep into React Hook Form or Formik with lots of shared components, where switching costs more than it saves.
- A project that needs ready-made UI or a JSON-schema form generator, since TanStack Form is headless and won't render fields for you.

It shines in larger, type-heavy apps with complex validation, dynamic fields and several frameworks or server integrations.
