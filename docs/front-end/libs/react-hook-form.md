# React Hook Form Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 interview questions and answers about React Hook Form: 40 easy, 40 moderate and 40 advanced. The answers target React Hook Form v7 (7.93 at the time of writing) with React 19 and `@hookform/resolvers` v5. Code examples are in JavaScript (JSX), with TypeScript only where the question is about types.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is React Hook Form?](#1-what-is-react-hook-form)
- [2: How do you install React Hook Form?](#2-how-do-you-install-react-hook-form)
- [3: What does a basic form look like with React Hook Form?](#3-what-does-a-basic-form-look-like-with-react-hook-form)
- [4: What does useForm return?](#4-what-does-useform-return)
- [5: What does the register function do?](#5-what-does-the-register-function-do)
- [6: What does handleSubmit do?](#6-what-does-handlesubmit-do)
- [7: Why is React Hook Form considered fast?](#7-why-is-react-hook-form-considered-fast)
- [8: What is the difference between controlled and uncontrolled inputs?](#8-what-is-the-difference-between-controlled-and-uncontrolled-inputs)
- [9: How do you add required validation to a field?](#9-how-do-you-add-required-validation-to-a-field)
- [10: Which built-in validation rules does register support?](#10-which-built-in-validation-rules-does-register-support)
- [11: How do you show error messages?](#11-how-do-you-show-error-messages)
- [12: How do you validate a field with a regular expression?](#12-how-do-you-validate-a-field-with-a-regular-expression)
- [13: How do you write a custom validation function?](#13-how-do-you-write-a-custom-validation-function)
- [14: What are defaultValues and why should you set them?](#14-what-are-defaultvalues-and-why-should-you-set-them)
- [15: What is formState?](#15-what-is-formstate)
- [16: What does isDirty mean?](#16-what-does-isdirty-mean)
- [17: What is the difference between dirtyFields and touchedFields?](#17-what-is-the-difference-between-dirtyfields-and-touchedfields)
- [18: What does the mode option do?](#18-what-does-the-mode-option-do)
- [19: What is reValidateMode?](#19-what-is-revalidatemode)
- [20: How do you read the current value of a field while the user types?](#20-how-do-you-read-the-current-value-of-a-field-while-the-user-types)
- [21: What is the difference between watch and getValues?](#21-what-is-the-difference-between-watch-and-getvalues)
- [22: How do you set a field value from code?](#22-how-do-you-set-a-field-value-from-code)
- [23: How do you reset a form?](#23-how-do-you-reset-a-form)
- [24: How do you disable the submit button while the form is submitting?](#24-how-do-you-disable-the-submit-button-while-the-form-is-submitting)
- [25: How do you register a checkbox?](#25-how-do-you-register-a-checkbox)
- [26: How do you register radio buttons and selects?](#26-how-do-you-register-radio-buttons-and-selects)
- [27: How do you get a number instead of a string from an input?](#27-how-do-you-get-a-number-instead-of-a-string-from-an-input)
- [28: How do you use nested field names?](#28-how-do-you-use-nested-field-names)
- [29: What is the Controller component?](#29-what-is-the-controller-component)
- [30: When should you use Controller instead of register?](#30-when-should-you-use-controller-instead-of-register)
- [31: What is useFieldArray?](#31-what-is-usefieldarray)
- [32: Why should you use field.id as the key in useFieldArray?](#32-why-should-you-use-fieldid-as-the-key-in-usefieldarray)
- [33: How do you trigger validation manually?](#33-how-do-you-trigger-validation-manually)
- [34: How do you set an error yourself?](#34-how-do-you-set-an-error-yourself)
- [35: What does clearErrors do?](#35-what-does-clearerrors-do)
- [36: How do you focus a field from code?](#36-how-do-you-focus-a-field-from-code)
- [37: What is useFormContext and FormProvider for?](#37-what-is-useformcontext-and-formprovider-for)
- [38: What is the ErrorMessage component?](#38-what-is-the-errormessage-component)
- [39: What is the DevTool and how do you add it?](#39-what-is-the-devtool-and-how-do-you-add-it)
- [40: How does React Hook Form compare with Formik?](#40-how-does-react-hook-form-compare-with-formik)

### Moderate Questions (41-80)

- [41: How do you use Zod with React Hook Form?](#41-how-do-you-use-zod-with-react-hook-form)
- [42: What is a resolver?](#42-what-is-a-resolver)
- [43: Can you mix register rules with a resolver?](#43-can-you-mix-register-rules-with-a-resolver)
- [44: How does the submitted data change when a Zod schema transforms values?](#44-how-does-the-submitted-data-change-when-a-zod-schema-transforms-values)
- [45: How do you type a form with TypeScript?](#45-how-do-you-type-a-form-with-typescript)
- [46: How do you load default values from an API?](#46-how-do-you-load-default-values-from-an-api)
- [47: What is the difference between the values and defaultValues props?](#47-what-is-the-difference-between-the-values-and-defaultvalues-props)
- [48: How do you reset the form after a successful submit?](#48-how-do-you-reset-the-form-after-a-successful-submit)
- [49: What options does reset accept?](#49-what-options-does-reset-accept)
- [50: What is resetField?](#50-what-is-resetfield)
- [51: What is useController and how is it different from Controller?](#51-what-is-usecontroller-and-how-is-it-different-from-controller)
- [52: What is fieldState in Controller and useController?](#52-what-is-fieldstate-in-controller-and-usecontroller)
- [53: How do you connect an MUI TextField?](#53-how-do-you-connect-an-mui-textfield)
- [54: What does useWatch do and why is it better than watch in some cases?](#54-what-does-usewatch-do-and-why-is-it-better-than-watch-in-some-cases)
- [55: What is useFormState?](#55-what-is-useformstate)
- [56: How do you validate one field based on another?](#56-how-do-you-validate-one-field-based-on-another)
- [57: What is the deps option in register?](#57-what-is-the-deps-option-in-register)
- [58: How do you do async validation, like checking if a username is taken?](#58-how-do-you-do-async-validation-like-checking-if-a-username-is-taken)
- [59: How do you show all errors for a field instead of only the first one?](#59-how-do-you-show-all-errors-for-a-field-instead-of-only-the-first-one)
- [60: How do you build a multi-step (wizard) form?](#60-how-do-you-build-a-multi-step-wizard-form)
- [61: What does shouldUnregister do?](#61-what-does-shouldunregister-do)
- [62: How do you handle conditional fields?](#62-how-do-you-handle-conditional-fields)
- [63: What does the disabled option do?](#63-what-does-the-disabled-option-do)
- [64: What are the main useFieldArray methods?](#64-what-are-the-main-usefieldarray-methods)
- [65: How do you validate a field array as a whole?](#65-how-do-you-validate-a-field-array-as-a-whole)
- [66: Why do field array items need full default values when you append?](#66-why-do-field-array-items-need-full-default-values-when-you-append)
- [67: How do you send only changed fields to the server?](#67-how-do-you-send-only-changed-fields-to-the-server)
- [68: What is getFieldState?](#68-what-is-getfieldstate)
- [69: How do you handle server errors that do not belong to any field?](#69-how-do-you-handle-server-errors-that-do-not-belong-to-any-field)
- [70: What does isValid need to work correctly?](#70-what-does-isvalid-need-to-work-correctly)
- [71: How do you watch all values and run a side effect without re-rendering?](#71-how-do-you-watch-all-values-and-run-a-side-effect-without-re-rendering)
- [72: How do you use React Hook Form with a file input?](#72-how-do-you-use-react-hook-form-with-a-file-input)
- [73: How do you test a form built with React Hook Form?](#73-how-do-you-test-a-form-built-with-react-hook-form)
- [74: Why does my onSubmit never run?](#74-why-does-my-onsubmit-never-run)
- [75: How do you set many values at once?](#75-how-do-you-set-many-values-at-once)
- [76: How do you use a custom input component with register?](#76-how-do-you-use-a-custom-input-component-with-register)
- [77: What is the difference between setValue on a field array and using useFieldArray methods?](#77-what-is-the-difference-between-setvalue-on-a-field-array-and-using-usefieldarray-methods)
- [78: What does delayError do?](#78-what-does-delayerror-do)
- [79: What does shouldUseNativeValidation do?](#79-what-does-shouldusenativevalidation-do)
- [80: How do you use React Hook Form with React Native?](#80-how-do-you-use-react-hook-form-with-react-native)

### Advanced Questions (81-120)

- [81: How does React Hook Form store values internally?](#81-how-does-react-hook-form-store-values-internally)
- [82: How does the formState proxy decide what to re-render?](#82-how-does-the-formstate-proxy-decide-what-to-re-render)
- [83: Why should you not spread or pass the whole formState around?](#83-why-should-you-not-spread-or-pass-the-whole-formstate-around)
- [84: How would you find and fix slow typing in a large form?](#84-how-would-you-find-and-fix-slow-typing-in-a-large-form)
- [85: What does the compute option of useWatch do?](#85-what-does-the-compute-option-of-usewatch-do)
- [86: What are the Watch and FormStateSubscribe components?](#86-what-are-the-watch-and-formstatesubscribe-components)
- [87: What is createFormControl used for?](#87-what-is-createformcontrol-used-for)
- [88: How does form-level validation with the validate option of useForm work?](#88-how-does-form-level-validation-with-the-validate-option-of-useform-work)
- [89: How do you write a type-safe reusable input component?](#89-how-do-you-write-a-type-safe-reusable-input-component)
- [90: How do you make field arrays fast with hundreds of rows?](#90-how-do-you-make-field-arrays-fast-with-hundreds-of-rows)
- [91: Why can useFieldArray and shouldUnregister: true behave badly together?](#91-why-can-usefieldarray-and-shouldunregister-true-behave-badly-together)
- [92: How do you pass extra data to a resolver?](#92-how-do-you-pass-extra-data-to-a-resolver)
- [93: What options does zodResolver accept?](#93-what-options-does-zodresolver-accept)
- [94: How do you handle a race condition in async validation?](#94-how-do-you-handle-a-race-condition-in-async-validation)
- [95: Is client-side validation with React Hook Form enough?](#95-is-client-side-validation-with-react-hook-form-enough)
- [96: How do you map server validation errors back to fields?](#96-how-do-you-map-server-validation-errors-back-to-fields)
- [97: How do you use React Hook Form with Next.js server actions?](#97-how-do-you-use-react-hook-form-with-nextjs-server-actions)
- [98: What are the Form component and the progressive option?](#98-what-are-the-form-component-and-the-progressive-option)
- [99: What happens if onSubmit throws an error?](#99-what-happens-if-onsubmit-throws-an-error)
- [100: How do you build a form from a JSON config?](#100-how-do-you-build-a-form-from-a-json-config)
- [101: How do you implement autosave?](#101-how-do-you-implement-autosave)
- [102: How do you warn the user before leaving a page with unsaved changes?](#102-how-do-you-warn-the-user-before-leaving-a-page-with-unsaved-changes)
- [103: How do you handle nested forms, like a form inside a modal inside another form?](#103-how-do-you-handle-nested-forms-like-a-form-inside-a-modal-inside-another-form)
- [104: How do you make forms accessible with React Hook Form?](#104-how-do-you-make-forms-accessible-with-react-hook-form)
- [105: Does React Hook Form work with the React Compiler?](#105-does-react-hook-form-work-with-the-react-compiler)
- [106: What is the difference between watch with a callback and subscribe?](#106-what-is-the-difference-between-watch-with-a-callback-and-subscribe)
- [107: How do you build cascading selects, like country then city?](#107-how-do-you-build-cascading-selects-like-country-then-city)
- [108: How do you handle dates and time zones in forms?](#108-how-do-you-handle-dates-and-time-zones-in-forms)
- [109: Why is a number field NaN, and how do you handle empty numbers?](#109-why-is-a-number-field-nan-and-how-do-you-handle-empty-numbers)
- [110: How do you keep a form in sync with a server cache like TanStack Query?](#110-how-do-you-keep-a-form-in-sync-with-a-server-cache-like-tanstack-query)
- [111: What problems appear when the values prop gets a new object every render?](#111-what-problems-appear-when-the-values-prop-gets-a-new-object-every-render)
- [112: How do you share a form between several components without prop drilling, while keeping renders low?](#112-how-do-you-share-a-form-between-several-components-without-prop-drilling-while-keeping-renders-low)
- [113: How would you design a big form system for a large app?](#113-how-would-you-design-a-big-form-system-for-a-large-app)
- [114: How do you test a component that uses useFormContext?](#114-how-do-you-test-a-component-that-uses-useformcontext)
- [115: What happens when you call setValue on a field that is not registered?](#115-what-happens-when-you-call-setvalue-on-a-field-that-is-not-registered)
- [116: How does reset with keepDirtyValues work with fields the user edited?](#116-how-does-reset-with-keepdirtyvalues-work-with-fields-the-user-edited)
- [117: When would you choose a different form library instead of React Hook Form?](#117-when-would-you-choose-a-different-form-library-instead-of-react-hook-form)
- [118: How do you migrate a Formik form to React Hook Form?](#118-how-do-you-migrate-a-formik-form-to-react-hook-form)
- [119: How can a field array item get the wrong values after remove or insert?](#119-how-can-a-field-array-item-get-the-wrong-values-after-remove-or-insert)
- [120: How do you debug a field that keeps its old value after reset?](#120-how-do-you-debug-a-field-that-keeps-its-old-value-after-reset)

---

# Easy Questions (1-40)

## 1: What is React Hook Form?

React Hook Form is a small library for building forms in React. It gives you a `useForm` hook that tracks field values, validation errors and form state like "is dirty" or "is submitting".

Its main idea is that inputs stay uncontrolled by default. The library reads values from the DOM through refs instead of keeping every keystroke in React state, so typing in a field does not re-render the whole form.

## 2: How do you install React Hook Form?

Install it from npm:

```bash
npm install react-hook-form
```

It has no runtime dependencies besides React. If you want schema validation with Zod, Yup or similar libraries, also install `@hookform/resolvers` and the schema library itself.

## 3: What does a basic form look like with React Hook Form?

You call `useForm`, spread `register` on each input, and wrap your submit function with `handleSubmit`.

```jsx
import { useForm } from "react-hook-form";

export default function LoginForm() {
  const { register, handleSubmit } = useForm();

  const onSubmit = (data) => {
    console.log(data); // { email: "...", password: "..." }
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("email")} />
      <input type="password" {...register("password")} />
      <button type="submit">Log in</button>
    </form>
  );
}
```

## 4: What does useForm return?

`useForm` returns an object with the methods and state you need to run the form. The ones you use most often are:

- `register` to connect inputs
- `handleSubmit` to wrap your submit handler
- `formState` with `errors`, `isDirty`, `isSubmitting` and other flags
- `watch` to read values as they change
- `setValue`, `getValues`, `reset` and `trigger`
- `control` to pass to `Controller`, `useFieldArray`, `useWatch` and similar APIs

## 5: What does the register function do?

`register(name, options)` connects an input to the form. It returns an object with `name`, `ref`, `onChange` and `onBlur`, and you spread it onto the input.

The `ref` lets the library read the DOM value directly. The `onChange` and `onBlur` handlers let it run validation and update form state at the right time. The second argument holds validation rules like `required` or `minLength`.

## 6: What does handleSubmit do?

`handleSubmit(onValid, onInvalid)` returns an event handler for the form's `onSubmit`. When the form is submitted it:

1. Calls `preventDefault` on the event.
2. Runs validation on all fields.
3. Calls `onValid(data, event)` if everything passes, or `onInvalid(errors, event)` if not.

```jsx
<form onSubmit={handleSubmit(onSubmit, (errors) => console.log(errors))}>
```

## 7: Why is React Hook Form considered fast?

Most form libraries store each field value in React state, so every keystroke re-renders the form. React Hook Form keeps values inside its own form control object and reads them from refs, so typing does not trigger a re-render unless you subscribe to that value.

It also only re-renders for the parts of `formState` you actually read. If you never read `isDirty`, changes to it will not re-render your component.

## 8: What is the difference between controlled and uncontrolled inputs?

A controlled input gets its value from React state through the `value` prop and updates state on every change. An uncontrolled input keeps its own value in the DOM, and you read it with a ref when you need it.

React Hook Form uses uncontrolled inputs by default, which is why `register` gives you a `ref`. For components that only work as controlled ones, like many UI library selects or date pickers, you use `Controller` or `useController`.

## 9: How do you add required validation to a field?

Pass `required` in the options of `register`. You can give `true` or a message string.

```jsx
<input {...register("name", { required: "Name is required" })} />
```

If the field is empty when validation runs, `formState.errors.name` will contain `{ type: "required", message: "Name is required" }`.

## 10: Which built-in validation rules does register support?

The built-in rules are:

- `required`
- `min` and `max` for numbers and dates
- `minLength` and `maxLength` for strings
- `pattern` for a regular expression
- `validate` for your own function or an object of functions

```jsx
<input
  {...register("age", {
    required: true,
    min: { value: 18, message: "You must be 18 or older" },
    max: 120,
  })}
/>
```

## 11: How do you show error messages?

Read `errors` from `formState` and render the message for each field.

```jsx
const {
  register,
  handleSubmit,
  formState: { errors },
} = useForm();

return (
  <>
    <input {...register("email", { required: "Email is required" })} />
    {errors.email && <p role="alert">{errors.email.message}</p>}
  </>
);
```

Each error object has a `type` (like `"required"`) and a `message`. Nested fields use nested keys, for example `errors.address?.city?.message`.

## 12: How do you validate a field with a regular expression?

Use the `pattern` rule with a value and a message.

```jsx
<input
  {...register("email", {
    pattern: {
      value: /^[^\s@]+@[^\s@]+\.[^\s@]+$/,
      message: "Enter a valid email",
    },
  })}
/>
```

`pattern` only checks values that are not empty. Add `required` too if the field must be filled.

## 13: How do you write a custom validation function?

Use the `validate` option. Return `true` when the value is fine, or a string (the error message) or `false` when it is not.

```jsx
<input
  {...register("username", {
    validate: (value) => value !== "admin" || "This username is taken",
  })}
/>
```

You can also pass an object of functions. Each key becomes the error `type`:

```jsx
register("password", {
  validate: {
    hasNumber: (v) => /\d/.test(v) || "Add at least one number",
    longEnough: (v) => v.length >= 8 || "Use at least 8 characters",
  },
});
```

## 14: What are defaultValues and why should you set them?

`defaultValues` sets the starting value of every field.

```jsx
const { register } = useForm({
  defaultValues: { firstName: "", age: 0, newsletter: false },
});
```

Setting them is a good habit because `isDirty` and `dirtyFields` compare current values against them, `reset()` returns the form to them, and they avoid `undefined` values for fields that are not mounted yet. Avoid `undefined` as a default value; use an empty string or `null` instead.

## 15: What is formState?

`formState` holds information about the whole form:

- `errors`
- `isDirty` and `dirtyFields`
- `touchedFields`
- `isSubmitting`, `isSubmitted`, `isSubmitSuccessful` and `submitCount`
- `isValid` and `isValidating`
- `isLoading` (while async default values load)
- `disabled`

It is wrapped in a proxy. You must read the properties you care about during render, otherwise the form will not re-render when they change.

## 16: What does isDirty mean?

`isDirty` is `true` when any field value is different from its default value. If the user changes a field and then changes it back to the default, `isDirty` becomes `false` again.

It is useful for things like disabling the save button until something changes, or warning the user before they leave the page with unsaved changes.

## 17: What is the difference between dirtyFields and touchedFields?

`dirtyFields` marks fields whose value is different from the default value. `touchedFields` marks fields the user has focused and then left (a blur event), even if they did not change anything.

A common use: only show an error after a field is touched, or only send the changed fields to the server by reading `dirtyFields`.

## 18: What does the mode option do?

`mode` controls when validation runs before the first submit:

- `onSubmit` (default): only when the form is submitted
- `onBlur`: when a field loses focus
- `onChange`: on every change
- `onTouched`: on the first blur, then on every change
- `all`: on blur and on change

```jsx
useForm({ mode: "onBlur" });
```

`onChange` validates on every keystroke, so it does the most work.

## 19: What is reValidateMode?

`reValidateMode` controls when fields are validated again after the form has been submitted once. It can be `onChange` (default), `onBlur` or `onSubmit`.

So with the defaults, the user gets no errors while typing at first, then after a failed submit the errors update live as they fix each field.

## 20: How do you read the current value of a field while the user types?

Use `watch` or `useWatch`.

```jsx
const { register, watch } = useForm();
const plan = watch("plan");

return (
  <>
    <select {...register("plan")}>
      <option value="free">Free</option>
      <option value="pro">Pro</option>
    </select>
    {plan === "pro" && <input {...register("cardNumber")} />}
  </>
);
```

`watch` re-renders the component that called `useForm` whenever the watched value changes. If that is too much, use `useWatch` in a smaller child component.

## 21: What is the difference between watch and getValues?

`watch` subscribes to changes and causes a re-render when the value changes. `getValues` just reads the current values once and does not subscribe to anything.

Use `getValues` inside event handlers or validation functions where you need the latest value but do not want re-renders. Use `watch` or `useWatch` when the UI must update as the value changes.

## 22: How do you set a field value from code?

Use `setValue(name, value, options)`.

```jsx
setValue("country", "GE", {
  shouldValidate: true,
  shouldDirty: true,
  shouldTouch: true,
});
```

By default `setValue` does not validate the field or mark it dirty or touched. Pass the options when you need those.

## 23: How do you reset a form?

Call `reset()`. Without arguments it puts every field back to `defaultValues` and clears errors, dirty, touched and submit state.

```jsx
const { reset } = useForm({ defaultValues: { title: "" } });

// clear the form after a successful save
const onSubmit = async (data) => {
  await saveNote(data);
  reset();
};
```

You can also pass new values, `reset({ title: "Draft" })`, which become the new default values.

## 24: How do you disable the submit button while the form is submitting?

Make the submit handler async and read `isSubmitting`. It stays `true` until the promise from your handler settles.

```jsx
const {
  handleSubmit,
  formState: { isSubmitting },
} = useForm();

const onSubmit = async (data) => {
  await fetch("/api/signup", { method: "POST", body: JSON.stringify(data) });
};

<button disabled={isSubmitting}>{isSubmitting ? "Saving..." : "Save"}</button>;
```

## 25: How do you register a checkbox?

Register it like any other input. A single checkbox gives a boolean.

```jsx
<input type="checkbox" {...register("acceptTerms", { required: true })} />
```

If you register several checkboxes with the same name and different `value` attributes, you get an array of the checked values:

```jsx
<input type="checkbox" value="red" {...register("colors")} />
<input type="checkbox" value="blue" {...register("colors")} />
// colors: ["red"] or ["red", "blue"]
```

## 26: How do you register radio buttons and selects?

Radio buttons share the same name. The value is the `value` attribute of the checked one.

```jsx
<label><input type="radio" value="card" {...register("payment")} /> Card</label>
<label><input type="radio" value="cash" {...register("payment")} /> Cash</label>

<select {...register("size")}>
  <option value="s">Small</option>
  <option value="m">Medium</option>
</select>
```

For a `<select multiple>`, the value is an array of the selected options.

## 27: How do you get a number instead of a string from an input?

HTML inputs always give strings. Use `valueAsNumber` (or `valueAsDate` for dates) in `register`.

```jsx
<input type="number" {...register("quantity", { valueAsNumber: true })} />
```

If the input is empty you get `NaN`. For other conversions, use `setValueAs`:

```jsx
register("tags", { setValueAs: (v) => v.split(",").map((t) => t.trim()) });
```

These options only work for native inputs registered with `register`.

## 28: How do you use nested field names?

Use dot notation in the name. The submitted data will be a nested object.

```jsx
<input {...register("address.street")} />
<input {...register("address.city")} />
<input {...register("phones.0")} />
// { address: { street: "", city: "" }, phones: [""] }
```

Errors follow the same shape: `errors.address?.city`. Do not start a field name with a number or use names with dots that should not be nested.

## 29: What is the Controller component?

`Controller` wraps a controlled component so React Hook Form can manage it. You give it `name`, `control` and a `render` function. The render function gets a `field` object with `value`, `onChange`, `onBlur`, `ref`, `name` and `disabled`.

```jsx
import { Controller, useForm } from "react-hook-form";
import Select from "react-select";

const { control } = useForm();

<Controller
  name="country"
  control={control}
  rules={{ required: true }}
  render={({ field }) => <Select {...field} options={countryOptions} />}
/>;
```

## 30: When should you use Controller instead of register?

Use `register` for native inputs and for components that forward a ref to a real input and call `onChange` with an event.

Use `Controller` (or `useController`) for components that do not expose the native input, call `onChange` with a value instead of an event, or need a `value` prop to work. Examples are React Select, MUI `Autocomplete`, date pickers and sliders from UI libraries.

## 31: What is useFieldArray?

`useFieldArray` manages a list of field groups that the user can add to or remove from, like several phone numbers or order items.

```jsx
const { control, register } = useForm({
  defaultValues: { phones: [{ number: "" }] },
});
const { fields, append, remove } = useFieldArray({ control, name: "phones" });

return (
  <>
    {fields.map((field, index) => (
      <div key={field.id}>
        <input {...register(`phones.${index}.number`)} />
        <button type="button" onClick={() => remove(index)}>
          Remove
        </button>
      </div>
    ))}
    <button type="button" onClick={() => append({ number: "" })}>
      Add phone
    </button>
  </>
);
```

## 32: Why should you use field.id as the key in useFieldArray?

`useFieldArray` creates a unique `id` for each item. Using it as the `key` lets React keep the right DOM input with the right item when you insert, remove or move items.

If you use the index as the key, removing the first item would make React reuse the first input for what used to be the second item, and the values in the DOM can end up in the wrong rows.

## 33: How do you trigger validation manually?

Use `trigger`. It validates and returns a promise that resolves to `true` if the fields are valid.

```jsx
const goToNextStep = async () => {
  const ok = await trigger(["firstName", "lastName"]);
  if (ok) setStep(2);
};
```

Call `trigger()` with no arguments to validate the whole form, or pass one name or an array of names.

## 34: How do you set an error yourself?

Use `setError`. This is common for errors that come back from the server.

```jsx
const onSubmit = async (data) => {
  const res = await fetch("/api/register", {
    method: "POST",
    body: JSON.stringify(data),
  });
  if (res.status === 409) {
    setError("email", { type: "server", message: "Email already in use" });
  }
};
```

A manual error does not block the next submit by itself; it is cleared when that field is validated again or when you call `clearErrors`.

## 35: What does clearErrors do?

`clearErrors` removes errors from `formState.errors`. Call it with no arguments to clear all, with a name to clear one, or with an array of names.

```jsx
clearErrors("email");
clearErrors(["email", "password"]);
clearErrors();
```

It only removes the error objects. It does not change values or run validation.

## 36: How do you focus a field from code?

Use `setFocus(name)`. The field must be registered with a `ref`.

```jsx
useEffect(() => {
  setFocus("firstName");
}, [setFocus]);
```

You can pass `{ shouldSelect: true }` to also select the text. On a failed submit, the first field with an error gets focus automatically because `shouldFocusError` is `true` by default.

## 37: What is useFormContext and FormProvider for?

They let deeply nested components use the form without passing props down every level. Wrap the form in `FormProvider` with all the methods from `useForm`, then call `useFormContext()` in any child.

```jsx
function App() {
  const methods = useForm();
  return (
    <FormProvider {...methods}>
      <form onSubmit={methods.handleSubmit(console.log)}>
        <AddressFields />
      </form>
    </FormProvider>
  );
}

function AddressFields() {
  const { register } = useFormContext();
  return <input {...register("address.city")} />;
}
```

## 38: What is the ErrorMessage component?

`ErrorMessage` comes from a separate package, `@hookform/error-message`. It renders the message of a field error if it exists, so you do not have to write the optional checks yourself.

```jsx
import { ErrorMessage } from "@hookform/error-message";

<ErrorMessage
  errors={errors}
  name="address.city"
  render={({ message }) => <p className="error">{message}</p>}
/>;
```

It is handy for nested names, where `errors.address?.city?.message` gets long.

## 39: What is the DevTool and how do you add it?

`@hookform/devtools` is a small panel that shows field values, errors, dirty and touched state while you develop.

```jsx
import { DevTool } from "@hookform/devtools";

const { control } = useForm();

return (
  <>
    <form>{/* fields */}</form>
    <DevTool control={control} />
  </>
);
```

Render it only in development so it does not end up in your production bundle.

## 40: How does React Hook Form compare with Formik?

Both handle values, validation and submit state, but they work differently:

- Formik keeps values in React state and uses controlled inputs. React Hook Form uses uncontrolled inputs and refs, so it re-renders much less.
- React Hook Form has a smaller bundle and no dependencies.
- React Hook Form has built-in hooks like `useFieldArray`, `useWatch` and `useFormState` for fine-grained updates.
- Formik has been updated very rarely in recent years, while React Hook Form is actively maintained.

Formik is still common in older code bases, so it is worth knowing both.

# Moderate Questions (41-80)

## 41: How do you use Zod with React Hook Form?

Install `zod` and `@hookform/resolvers`, then pass `zodResolver(schema)` as the `resolver`. The schema replaces the rules you would pass to `register`.

```jsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const schema = z.object({
  email: z.email("Enter a valid email"),
  age: z.coerce.number().min(18, "You must be 18 or older"),
});

export function SignupForm() {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm({
    resolver: zodResolver(schema),
    defaultValues: { email: "", age: 18 },
  });

  return (
    <form onSubmit={handleSubmit((data) => console.log(data))}>
      <input {...register("email")} />
      {errors.email && <p>{errors.email.message}</p>}
      <input type="number" {...register("age")} />
      {errors.age && <p>{errors.age.message}</p>}
      <button>Sign up</button>
    </form>
  );
}
```

`@hookform/resolvers` v5 supports both Zod 3 and Zod 4.

## 42: What is a resolver?

A resolver is a function that validates the whole form values object and returns `{ values, errors }`. React Hook Form calls it instead of running the built-in `register` rules.

`@hookform/resolvers` ships ready-made resolvers for Zod, Yup, Valibot, Joi, ArkType, Superstruct, Standard Schema and others. You can also write your own:

```jsx
const resolver = async (values) => {
  const errors = {};
  if (!values.name) {
    errors.name = { type: "required", message: "Name is required" };
  }
  return { values: Object.keys(errors).length ? {} : values, errors };
};

useForm({ resolver });
```

## 43: Can you mix register rules with a resolver?

No. When a `resolver` is set, the validation rules passed to `register` (like `required` or `minLength`) are ignored. Put all rules in the schema.

Options that are not validation rules, like `valueAsNumber`, `setValueAs`, `deps`, `onChange` and `shouldUnregister`, still work with a resolver.

## 44: How does the submitted data change when a Zod schema transforms values?

The `onSubmit` handler receives the output of the schema, not the raw input. If the schema coerces a string to a number or trims text, `data` in `onSubmit` has the transformed values, while the form fields keep the raw values.

In TypeScript you can type this with three generics: input type, context and output type.

```tsx
const schema = z.object({ age: z.string().transform(Number) });

const form = useForm<z.input<typeof schema>, unknown, z.output<typeof schema>>({
  resolver: zodResolver(schema),
});
// form.handleSubmit((data) => data.age) -> data.age is number
```

With `@hookform/resolvers` v5, `useForm({ resolver: zodResolver(schema) })` infers these types for you.

## 45: How do you type a form with TypeScript?

Pass your values type as the generic. `register`, `setValue`, `watch` and `errors` then check the field names and value types.

```tsx
type FormValues = {
  firstName: string;
  address: { city: string };
};

const { register, handleSubmit } = useForm<FormValues>({
  defaultValues: { firstName: "", address: { city: "" } },
});

register("address.city"); // ok
register("address.zip"); // type error
```

When you use a schema, you can derive the type with `z.infer<typeof schema>` so it never gets out of sync.

## 46: How do you load default values from an API?

You have two options. Pass an async function as `defaultValues`:

```jsx
const { register, formState } = useForm({
  defaultValues: async () => {
    const res = await fetch("/api/profile");
    return res.json();
  },
});

if (formState.isLoading) return <p>Loading...</p>;
```

Or fetch the data elsewhere (for example with TanStack Query) and pass it to the `values` prop, which updates the form when the data changes. The async function only runs once, when the form mounts.

## 47: What is the difference between the values and defaultValues props?

`defaultValues` is read once when the form is created. Changing it later does nothing unless you call `reset`.

`values` is reactive. When the object you pass changes, the form resets to it (and it also becomes the new default values). It is meant for data that comes from outside, like a server response.

```jsx
const { data } = useQuery({ queryKey: ["user", id], queryFn: fetchUser });
const form = useForm({ values: data, resetOptions: { keepDirtyValues: true } });
```

`keepDirtyValues` keeps what the user has already typed when new data arrives.

## 48: How do you reset the form after a successful submit?

Do not call `reset` inside `onSubmit` before the submission finishes if you need `isSubmitSuccessful`. The recommended pattern is to call it in an effect:

```jsx
const { reset, formState } = useForm({ defaultValues: { message: "" } });

useEffect(() => {
  if (formState.isSubmitSuccessful) {
    reset();
  }
}, [formState.isSubmitSuccessful, reset]);
```

This way the reset runs after the form state has been updated for the submit.

## 49: What options does reset accept?

The second argument of `reset` keeps parts of the state:

- `keepErrors`, `keepDirty`, `keepTouched`, `keepIsValid`
- `keepValues` keeps current values but resets state
- `keepDefaultValues` keeps the old defaults when you pass new values
- `keepDirtyValues` updates only fields the user has not changed
- `keepIsSubmitted`, `keepIsSubmitSuccessful`, `keepSubmitCount`

```jsx
reset(serverData, { keepDirtyValues: true });
```

## 50: What is resetField?

`resetField(name, options)` resets a single field: its value, error, dirty and touched state. You can also set a new default value for it.

```jsx
resetField("password");
resetField("country", { defaultValue: "US" });
resetField("email", { keepError: true });
```

It is useful when one part of the form must be cleared, for example clearing the "state" field when the user changes country.

## 51: What is useController and how is it different from Controller?

`useController` is the hook version of `Controller`. You use it to build your own reusable input components.

```jsx
function TextField({ name, control, rules, label }) {
  const {
    field,
    fieldState: { error },
  } = useController({ name, control, rules });

  return (
    <label>
      {label}
      <input {...field} value={field.value ?? ""} />
      {error && <span>{error.message}</span>}
    </label>
  );
}
```

`Controller` is just a component that calls `useController` and passes the result to `render`.

## 52: What is fieldState in Controller and useController?

`fieldState` holds the state of one field:

- `invalid`
- `isDirty`
- `isTouched`
- `isValidating`
- `error`

It saves you from reading `formState.errors` with a long path, and it only re-renders that controlled field.

## 53: How do you connect an MUI TextField?

MUI `TextField` passes `inputRef` to the real input, so you can use `register` and map `ref` yourself, or use `Controller`, which is the usual choice:

```jsx
<Controller
  name="email"
  control={control}
  rules={{ required: "Email is required" }}
  render={({ field, fieldState }) => (
    <TextField
      {...field}
      label="Email"
      error={!!fieldState.error}
      helperText={fieldState.error?.message}
    />
  )}
/>
```

Give the field a default value (an empty string) so MUI does not warn about switching from uncontrolled to controlled.

## 54: What does useWatch do and why is it better than watch in some cases?

`useWatch` subscribes to field values like `watch`, but the re-render happens only in the component that calls it, not in the component that owns `useForm`.

```jsx
function Total({ control }) {
  const items = useWatch({ control, name: "items" });
  const total = items.reduce((sum, i) => sum + i.price * i.qty, 0);
  return <p>Total: {total}</p>;
}
```

Put it in a small child component so a big form does not re-render on each keystroke.

## 55: What is useFormState?

`useFormState` lets a child component subscribe to form state (errors, dirty, submitting) without making the parent form re-render.

```jsx
function SubmitButton({ control }) {
  const { isSubmitting, isValid } = useFormState({ control });
  return <button disabled={isSubmitting || !isValid}>Save</button>;
}
```

You can limit it to specific fields with `name` and `exact`.

## 56: How do you validate one field based on another?

The `validate` function receives the field value and all form values as its second argument.

```jsx
<input
  type="password"
  {...register("confirmPassword", {
    validate: (value, formValues) =>
      value === formValues.password || "Passwords do not match",
  })}
/>
```

Validation only runs for the field being changed. If the user edits `password` after `confirmPassword`, call `trigger("confirmPassword")` (or use the `deps` option, see the next question) to recheck it.

## 57: What is the deps option in register?

`deps` lists other fields that should be validated again when this field changes.

```jsx
register("startDate", { deps: ["endDate"] });
register("endDate", {
  validate: (end, values) =>
    end >= values.startDate || "End must be after start",
});
```

Now changing `startDate` also re-validates `endDate`. It works together with the `mode` and `reValidateMode` settings.

## 58: How do you do async validation, like checking if a username is taken?

`validate` can return a promise.

```jsx
register("username", {
  validate: async (value) => {
    const res = await fetch(
      `/api/users/check?name=${encodeURIComponent(value)}`,
    );
    const { available } = await res.json();
    return available || "Username is taken";
  },
});
```

While it runs, `formState.isValidating` and `validatingFields.username` are `true`. With `mode: "onChange"` this would call the API on each keystroke, so prefer `onBlur` mode or debounce the check.

## 59: How do you show all errors for a field instead of only the first one?

Set `criteriaMode: "all"`. Each error then has a `types` object with every failed rule.

```jsx
const {
  formState: { errors },
} = useForm({ criteriaMode: "all" });

register("password", {
  minLength: { value: 8, message: "At least 8 characters" },
  pattern: { value: /\d/, message: "At least one number" },
});

// errors.password.types -> { minLength: "...", pattern: "..." }
```

The default, `"firstError"`, stops at the first failed rule.

## 60: How do you build a multi-step (wizard) form?

There are two common ways:

1. One `useForm` for all steps. Render only the current step's fields and keep `shouldUnregister: false` (the default) so values from hidden steps stay. Call `trigger` with the current step's field names before moving on.
2. A separate form per step, with the collected data stored in a parent state or a store like Zustand, and the final submit sending everything.

```jsx
const stepFields = [
  ["name", "email"],
  ["street", "city"],
];

const next = async () => {
  if (await trigger(stepFields[step])) setStep(step + 1);
};
```

The first way is simpler. The second fits when each step has its own schema or route.

## 61: What does shouldUnregister do?

With `shouldUnregister: false` (the default), a field's value stays in the form even after its input unmounts. With `shouldUnregister: true`, the value is removed when the input unmounts, so it is not in the submitted data.

```jsx
useForm({ shouldUnregister: true });
// or per field
register("discountCode", { shouldUnregister: true });
```

Use it for conditional fields you do not want to send when they are hidden.

## 62: How do you handle conditional fields?

Watch the controlling value and render the dependent field only when needed.

```jsx
const hasCompany = watch("hasCompany");

return (
  <>
    <input type="checkbox" {...register("hasCompany")} />
    {hasCompany && (
      <input
        {...register("companyName", { required: true, shouldUnregister: true })}
      />
    )}
  </>
);
```

With `shouldUnregister: true` on the hidden field, its value and validation go away when it is not shown. Without it, the old value would still be submitted and its validation could still run on submit. With a schema, use something like `z.discriminatedUnion` or refinements so validation matches what is shown.

## 63: What does the disabled option do?

`disabled` can be set on the whole form in `useForm` or per field in `register`. A disabled field is not validated and its value is `undefined` in the submitted data, the same way the browser skips disabled inputs in a native form submit.

```jsx
const { register } = useForm({ disabled: isSaving });
register("email", { disabled: !canEditEmail });
```

If you want the value submitted but not editable, use `readOnly` on the input instead.

## 64: What are the main useFieldArray methods?

- `append` and `prepend` add items at the end or start
- `insert(index, value)` adds at a position
- `remove(index)` removes one item, or all when called without arguments
- `swap(a, b)` and `move(from, to)` reorder items
- `update(index, value)` replaces an item
- `replace(values)` replaces the whole array

Each method takes full objects. Pass all fields of the item, for example `append({ name: "", qty: 1 })`, not `append()`.

## 65: How do you validate a field array as a whole?

Pass `rules` to `useFieldArray`. They run on the array itself.

```jsx
const { fields } = useFieldArray({
  control,
  name: "guests",
  rules: { minLength: { value: 1, message: "Add at least one guest" } },
});

// error shows up here
errors.guests?.root?.message;
```

The array level error lives in `errors.guests.root`. With a resolver, put the rule in the schema, for example `z.array(guestSchema).min(1)`.

## 66: Why do field array items need full default values when you append?

React Hook Form uses the object you pass to create the inputs' starting values. If you call `append({})`, the fields start `undefined`, which can turn inputs uncontrolled and confuse dirty checks.

```jsx
append({ name: "", email: "" }, { shouldFocus: true });
```

The `shouldFocus` option (true by default) focuses the first field of the new item. You can also pass `focusName` or `focusIndex` to choose a different one.

## 67: How do you send only changed fields to the server?

Use `dirtyFields` to pick values that changed.

```js
function getDirtyValues(dirtyFields, values) {
  return Object.fromEntries(
    Object.keys(dirtyFields).map((key) => [
      key,
      typeof dirtyFields[key] === "object"
        ? getDirtyValues(dirtyFields[key], values[key])
        : values[key],
    ]),
  );
}

const onSubmit = (data) => {
  const changes = getDirtyValues(formState.dirtyFields, data);
  return fetch("/api/profile", {
    method: "PATCH",
    body: JSON.stringify(changes),
  });
};
```

Read `dirtyFields` during render so the proxy subscribes to it. Arrays may need extra handling depending on your API.

## 68: What is getFieldState?

`getFieldState(name)` returns `{ invalid, isDirty, isTouched, isValidating, error }` for one field. It is a plain read, not a subscription.

```jsx
const { getFieldState, formState } = useForm();
// subscribe to the parts you read
const { errors, dirtyFields } = formState;
const emailState = getFieldState("email");
```

Because it does not subscribe, you must read the matching `formState` properties (or pass `formState` as the second argument) to get fresh results on re-render.

## 69: How do you handle server errors that do not belong to any field?

Use a `root` error.

```jsx
const onSubmit = async (data) => {
  try {
    await api.save(data);
  } catch {
    setError("root.serverError", {
      type: "500",
      message: "Could not save. Try again.",
    });
  }
};

{
  errors.root?.serverError && <p>{errors.root.serverError.message}</p>;
}
```

`root` errors are not tied to an input, so they do not block the next submit; they are cleared when the form is submitted again.

## 70: What does isValid need to work correctly?

`isValid` tells you whether the whole form passes validation. React Hook Form computes it on mount and after changes, but only when you read it, since `formState` is a proxy.

It works with all modes. Remember that `setError` does not change `isValid`, because `isValid` is always computed from the validation rules or the resolver. Disabling the submit button with `!isValid` is fine, but many teams prefer to keep the button enabled and show errors on submit, which is easier for users to understand.

## 71: How do you watch all values and run a side effect without re-rendering?

Use `subscribe`, which was added in 7.55. It calls your callback without re-rendering the component.

```jsx
const { subscribe } = useForm();

useEffect(() => {
  const unsubscribe = subscribe({
    formState: { values: true },
    callback: ({ values }) => {
      localStorage.setItem("draft", JSON.stringify(values));
    },
  });
  return unsubscribe;
}, [subscribe]);
```

Older code does the same with `watch((values, { name, type }) => ...)` and calls `.unsubscribe()` on the returned object.

## 72: How do you use React Hook Form with a file input?

Register it like a normal input. The value is a `FileList`.

```jsx
<input
  type="file"
  accept="image/*"
  {...register("avatar", { required: true })}
/>;

const onSubmit = async (data) => {
  const body = new FormData();
  body.append("avatar", data.avatar[0]);
  await fetch("/api/avatar", { method: "POST", body });
};
```

You can validate size or type with `validate: (files) => files[0]?.size < 2_000_000 || "Max 2 MB"`. With Zod, use `z.instanceof(FileList)` or a custom refine, and keep in mind `FileList` does not exist on the server.

## 73: How do you test a form built with React Hook Form?

Test it through the UI with React Testing Library and `user-event`. You do not need to mock the library.

```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

test("shows required error", async () => {
  const onSubmit = vi.fn();
  render(<LoginForm onSubmit={onSubmit} />);

  await userEvent.click(screen.getByRole("button", { name: /log in/i }));

  expect(await screen.findByRole("alert")).toHaveTextContent(
    "Email is required",
  );
  expect(onSubmit).not.toHaveBeenCalled();
});
```

Validation is async, so use `findBy` queries or `waitFor` when you check errors.

## 74: Why does my onSubmit never run?

Common causes:

- A validation rule fails, but no error message is shown for that field. Pass a second callback to `handleSubmit` and log the errors.
- The resolver schema has a field that is not in the form, so it is always invalid.
- A hidden field kept its old value because `shouldUnregister` is `false`.
- The button is not `type="submit"` or is outside the `<form>`.
- `handleSubmit(onSubmit)()` is not attached to the form; for example someone wrote `onSubmit={handleSubmit}`.

## 75: How do you set many values at once?

`reset(values)` replaces all values and resets the form state. If you only want to change values without touching dirty or submit state, call `setValue` on a parent path:

```jsx
setValue(
  "address",
  { street: "Main 1", city: "Tbilisi" },
  { shouldDirty: true },
);
```

Newer 7.x releases also have `setValues(values, options)` for setting several fields in one call. It is recent, so check that your installed version has it before you use it.

## 76: How do you use a custom input component with register?

The component must pass the `ref` and the handlers to the real input. In React 19, `ref` is a normal prop for function components:

```jsx
function Input({ label, ...props }) {
  return (
    <label>
      {label}
      <input {...props} />
    </label>
  );
}

<Input label="Name" {...register("name")} />;
```

In React 18 and earlier you need `forwardRef`, otherwise the ref is dropped and React Hook Form cannot read the value or focus the field.

## 77: What is the difference between setValue on a field array and using useFieldArray methods?

`useFieldArray` keeps its own `fields` list with generated ids. If you change the array with `setValue("items", newArray)`, the values change but the rendered rows may not match the new list in some cases.

Use `replace(newArray)` or `update(index, item)` from `useFieldArray` when you want to change the list structure. Use `setValue` for a single nested value like `items.2.qty`.

## 78: What does delayError do?

`delayError` waits a number of milliseconds before showing a new error. If the user fixes the value before then, the error never appears.

```jsx
useForm({ mode: "onChange", delayError: 500 });
```

This makes `onChange` validation less noisy while the user is still typing.

## 79: What does shouldUseNativeValidation do?

With `shouldUseNativeValidation: true`, React Hook Form sends error messages to the browser's Constraint Validation API (`setCustomValidity` and `reportValidity`). The browser then shows its own error bubbles and the `:invalid` CSS state.

It works with both `register` rules and resolvers. It is a quick way to get basic error UI, but the native bubbles are hard to style.

## 80: How do you use React Hook Form with React Native?

`register` needs DOM refs, so in React Native you use `Controller` or `useController` for every field and wire `value`, `onChangeText` and `onBlur` yourself.

```jsx
<Controller
  control={control}
  name="email"
  rules={{ required: true }}
  render={({ field: { onChange, onBlur, value } }) => (
    <TextInput onBlur={onBlur} onChangeText={onChange} value={value} />
  )}
/>
```

Submit by calling `handleSubmit(onSubmit)()` from a button's `onPress`.

# Advanced Questions (81-120)

## 81: How does React Hook Form store values internally?

`useForm` creates one `control` object and keeps it in a ref for the life of the component. Inside it there is a field registry (`_fields`, which holds each field's ref and rules), a values object (`_formValues`), the default values (`_defaultValues`), the current form state, and a set of small subjects (a simple pub/sub) for state and array changes.

When an input fires `onChange`, the library updates `_formValues`, runs validation if the mode says so, and then pushes a message through the subjects. Only hooks that subscribed to that kind of change, like `useWatch` or `useFormState`, re-render. The underscore fields are private and can change between versions, so do not use them in app code.

## 82: How does the formState proxy decide what to re-render?

`formState` is returned through a `Proxy`. When your component reads, for example, `formState.isDirty`, the getter marks `isDirty` as "in use" for that subscriber. When the form later computes a state update, it compares only the marked keys and skips the re-render if none of them changed.

This is why you must read the values during render, for example by destructuring `const { errors, isDirty } = formState`. Reading them only inside a callback or an effect that runs later means the proxy never sees the access, and the component will not update.

## 83: Why should you not spread or pass the whole formState around?

Spreading `{...formState}` or passing `formState` to a memoized child reads every property, so the form subscribes to all of them and re-renders on every change. It also hides which state each child really uses.

Destructure only what you need, or move the subscription into the child with `useFormState({ control, name })`. That keeps updates local to the small component that needs them.

## 84: How would you find and fix slow typing in a large form?

Steps that usually help:

1. Use the React DevTools Profiler to see which components re-render on each key press.
2. Replace `watch()` at the top of the form with `useWatch` in small child components.
3. Move `formState` reads into children with `useFormState` and the `name` option.
4. Avoid `mode: "onChange"` with a heavy resolver; use `onBlur` or `onTouched`, or `delayError`.
5. Wrap expensive child sections in `React.memo` and pass stable props (`control` is stable).
6. For very long field arrays, render only the visible rows with a virtualization library.

A full Zod schema runs over the whole form on every validation, so a big schema with `onChange` mode can be the slow part even when renders are fine.

## 85: What does the compute option of useWatch do?

`compute` lets you subscribe to a derived value. The component re-renders only when the computed result changes, not on every change of the watched fields.

```jsx
function SubmitHint({ control }) {
  const isLong = useWatch({
    control,
    name: "bio",
    compute: (bio) => bio.length > 200,
  });
  return isLong ? <p>Your bio will be shortened in previews.</p> : null;
}
```

Without `compute`, the hint would re-render on each character typed.

## 86: What are the Watch and FormStateSubscribe components?

They are render prop versions of `useWatch` and `useFormState`. They let you subscribe right inside JSX without creating a separate child component.

```jsx
import { Watch, FormStateSubscribe } from "react-hook-form";

<Watch
  control={control}
  name="price"
  render={(price) => <span>{(price * 1.18).toFixed(2)} incl. tax</span>}
/>

<FormStateSubscribe
  control={control}
  name="email"
  render={({ errors }) => <span>{errors.email?.message}</span>}
/>
```

Only the render prop output re-renders, not the component that holds the form. They are new in v7, so older code will not have them.

## 87: What is createFormControl used for?

`createFormControl` creates the form control outside of React. You get the methods (`register`, `handleSubmit`, `subscribe` and others) and a `formControl` object you pass to `useForm`.

```jsx
import { createFormControl, useForm } from "react-hook-form";

export const { formControl, subscribe, setValue } = createFormControl({
  defaultValues: { search: "" },
});

// anywhere outside React
subscribe({
  formState: { values: true },
  callback: ({ values }) => analytics.track("search", values.search),
});

function SearchForm() {
  const { register } = useForm({ formControl });
  return <input {...register("search")} />;
}
```

It helps when non-React code needs to read or set form values, or when you want the form to live in a module, similar to a store.

## 88: How does form-level validation with the validate option of useForm work?

Recent versions accept a `validate` function in `useForm`. It gets `formValues`, `formState`, the event type and the changed field name, and can return `true`, a message string, or an object of field errors.

```jsx
useForm({
  validate: ({ formValues }) =>
    formValues.min <= formValues.max || "Min must not be greater than max",
});
```

It is useful for rules across several fields when you do not want a full schema library. Check that your installed version has it, because older 7.x releases do not.

## 89: How do you write a type-safe reusable input component?

Use the `FieldValues`, `FieldPath` and `Control` types so the component accepts any form but still checks the field name.

```tsx
import {
  useController,
  type Control,
  type FieldPath,
  type FieldValues,
} from "react-hook-form";

type Props<T extends FieldValues> = {
  control: Control<T>;
  name: FieldPath<T>;
  label: string;
};

export function TextInput<T extends FieldValues>({
  control,
  name,
  label,
}: Props<T>) {
  const { field, fieldState } = useController({ control, name });
  return (
    <label>
      {label}
      <input {...field} aria-invalid={fieldState.invalid} />
      {fieldState.error && <span>{fieldState.error.message}</span>}
    </label>
  );
}
```

Passing a wrong `name` is now a compile error at the call site.

## 90: How do you make field arrays fast with hundreds of rows?

- Use `field.id` as the key so React does not rebuild rows on insert or remove.
- Move each row into a memoized component that reads its own values with `useWatch` and its own errors with `useFormState({ name: "items.3" })`.
- Do not call `watch("items")` in the parent; that re-renders every row on every change.
- Keep inputs uncontrolled with `register` where you can.
- Virtualize the list with a library like TanStack Virtual. With virtualization, unmounted rows must keep their values, so keep `shouldUnregister: false`.

## 91: Why can useFieldArray and shouldUnregister: true behave badly together?

With `shouldUnregister: true`, a value is removed when its input unmounts. During reordering or virtualization, rows unmount and mount again, so values can disappear or reset to defaults.

`useFieldArray` keeps its own copy of the array, but the inputs inside each row are still registered and unregistered as they mount. For dynamic lists, keep `shouldUnregister` off and remove items with `remove` instead.

## 92: How do you pass extra data to a resolver?

Use the `context` option of `useForm`. It is passed as the second argument to the resolver, and it can change between renders.

```jsx
const resolver = async (values, context, options) => {
  const schema = context.isAdmin ? adminSchema : userSchema;
  return zodResolver(schema)(values, context, options);
};

useForm({ resolver, context: { isAdmin: user.role === "admin" } });
```

This is a simple way to switch schemas or pass limits from props without recreating the form.

## 93: What options does zodResolver accept?

`zodResolver(schema, schemaOptions, resolverOptions)` takes:

- `schemaOptions`: passed to Zod's parse, for example a custom error map.
- `resolverOptions.mode`: `"async"` (default, uses `parseAsync`) or `"sync"` for schemas with no async refinements.
- `resolverOptions.raw`: when `true`, `onSubmit` gets the raw input values instead of the parsed output.

```jsx
zodResolver(schema, undefined, { mode: "sync", raw: false });
```

The other resolvers in `@hookform/resolvers` follow a similar shape.

## 94: How do you handle a race condition in async validation?

If a slow request for an old value finishes after a newer one, the old result can overwrite the new error state. React Hook Form runs validation per change, but it does not cancel your fetches.

A simple fix is to remember the latest value and ignore outdated answers:

```jsx
const latest = useRef("");

register("username", {
  validate: async (value) => {
    latest.current = value;
    const res = await fetch(`/api/check?u=${encodeURIComponent(value)}`);
    const { available } = await res.json();
    if (latest.current !== value) return true; // a newer check will decide
    return available || "Username is taken";
  },
});
```

Combine it with `mode: "onBlur"` or debouncing so you do not send a request on every key press.

## 95: Is client-side validation with React Hook Form enough?

No. Anyone can skip the browser and call your API directly. React Hook Form validation is for user experience: fast feedback and fewer bad requests.

The server must validate again. A good pattern is to share one Zod schema between client and server, so the rules are the same, and to return server errors in a shape you can map back with `setError`.

```js
// server (Node.js)
const result = signupSchema.safeParse(req.body);
if (!result.success) {
  return res
    .status(400)
    .json({ errors: z.flattenError(result.error).fieldErrors });
}
```

## 96: How do you map server validation errors back to fields?

Return errors keyed by field path from the API and call `setError` for each one.

```jsx
const onSubmit = async (data) => {
  const res = await fetch("/api/signup", {
    method: "POST",
    body: JSON.stringify(data),
  });
  if (res.status === 400) {
    const { errors } = await res.json(); // { email: ["Already used"] }
    Object.entries(errors).forEach(([name, messages], i) => {
      setError(
        name,
        { type: "server", message: messages[0] },
        { shouldFocus: i === 0 },
      );
    });
    return;
  }
};
```

Another option is the `errors` prop of `useForm`, which syncs errors from outside (for example from a server action result) into the form.

## 97: How do you use React Hook Form with Next.js server actions?

React Hook Form runs on the client, so the form component must be a client component. A common setup is to validate on the client with `handleSubmit`, then call the server action with the data, and validate again on the server with the same schema.

```jsx
"use client";
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { createPost } from "./actions";
import { postSchema } from "./schema";

export function PostForm() {
  const { register, handleSubmit, setError } = useForm({
    resolver: zodResolver(postSchema),
  });

  const onSubmit = async (data) => {
    const result = await createPost(data);
    if (result?.errors?.title) {
      setError("title", { message: result.errors.title[0] });
    }
  };

  return <form onSubmit={handleSubmit(onSubmit)}>{/* fields */}</form>;
}
```

If you also want the form to work before JavaScript loads, you need a native `action`, which is a different setup (see the next question).

## 98: What are the Form component and the progressive option?

`Form` is a component from React Hook Form that submits the form data to an endpoint for you. With `progressive: true` in `useForm`, the built-in rules are also written as HTML attributes, so the form can still submit as a normal HTML form before JavaScript has loaded.

```jsx
import { Form, useForm } from "react-hook-form";

const { register, control } = useForm({ progressive: true });

<Form
  action="/api/contact"
  method="post"
  control={control}
  encType="application/json"
  onSuccess={() => alert("Sent")}
  onError={({ response }) => console.log(response?.status)}
>
  <input {...register("email", { required: true })} />
  <button>Send</button>
</Form>;
```

`Form` is still marked as beta in the docs, and most teams keep using `handleSubmit` with their own fetch code.

## 99: What happens if onSubmit throws an error?

`handleSubmit` sets `isSubmitting` back to `false` and `isSubmitSuccessful` to `false`, and then throws the error again so you can see it. It does not put anything into `errors` for you.

So you should catch errors yourself inside `onSubmit` and show them, for example with a `root` error:

```jsx
const onSubmit = async (data) => {
  try {
    await save(data);
  } catch (err) {
    setError("root", { message: err.message });
  }
};
```

## 100: How do you build a form from a JSON config?

Keep a list of field definitions and map each type to a component. Rules can live in the config or be turned into a schema.

```jsx
const fields = [
  {
    name: "firstName",
    label: "First name",
    type: "text",
    rules: { required: "Required" },
  },
  { name: "age", label: "Age", type: "number", rules: { min: 18 } },
  { name: "role", label: "Role", type: "select", options: ["dev", "qa"] },
];

function DynamicForm({ onSubmit }) {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm();
  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      {fields.map((f) => (
        <label key={f.name}>
          {f.label}
          {f.type === "select" ? (
            <select {...register(f.name, f.rules)}>
              {f.options.map((o) => (
                <option key={o}>{o}</option>
              ))}
            </select>
          ) : (
            <input
              type={f.type}
              {...register(f.name, {
                ...f.rules,
                valueAsNumber: f.type === "number",
              })}
            />
          )}
          {errors[f.name] && <span>{errors[f.name].message}</span>}
        </label>
      ))}
      <button>Save</button>
    </form>
  );
}
```

Validate the config itself, and never build regular expressions from config sent by users, because a bad pattern can freeze the browser (ReDoS).

## 101: How do you implement autosave?

Subscribe to value changes, debounce them and save only when the form is dirty and valid.

```jsx
const { subscribe, trigger, getValues } = useForm({ defaultValues });

useEffect(() => {
  let timer;
  const unsubscribe = subscribe({
    formState: { values: true },
    callback: () => {
      clearTimeout(timer);
      timer = setTimeout(async () => {
        if (await trigger()) {
          await saveDraft(getValues());
        }
      }, 1000);
    },
  });
  return () => {
    clearTimeout(timer);
    unsubscribe();
  };
}, [subscribe, trigger, getValues]);
```

After a successful save, call `reset(getValues(), { keepValues: true })` if you want `isDirty` to go back to `false` so the new values count as the saved state.

## 102: How do you warn the user before leaving a page with unsaved changes?

Read `isDirty` and add a `beforeunload` listener while it is `true`.

```jsx
const {
  formState: { isDirty, isSubmitSuccessful },
} = useForm();

useEffect(() => {
  if (!isDirty || isSubmitSuccessful) return;
  const handler = (e) => {
    e.preventDefault();
  };
  window.addEventListener("beforeunload", handler);
  return () => window.removeEventListener("beforeunload", handler);
}, [isDirty, isSubmitSuccessful]);
```

This only covers closing the tab or reloading. For in-app navigation, use the blocking API of your router, for example `useBlocker` in React Router.

## 103: How do you handle nested forms, like a form inside a modal inside another form?

HTML does not allow a `<form>` inside another `<form>`. Use a separate `useForm` for the inner part, render the modal through a portal so its `<form>` is outside the outer one in the DOM, and stop the submit event from reaching the outer form.

```jsx
<form
  onSubmit={(e) => {
    e.stopPropagation();
    innerForm.handleSubmit(onAddAddress)(e);
  }}
>
```

React events bubble through the React tree even across portals, which is why `stopPropagation` is still needed. When the inner form is done, push its result into the outer form with `append` or `setValue`.

## 104: How do you make forms accessible with React Hook Form?

The library does not add ARIA attributes for you, so you should:

- Link every input to a `<label>`.
- Set `aria-invalid` when the field has an error.
- Connect the error text with `aria-describedby` and give the message `role="alert"` or a live region.
- Keep `shouldFocusError: true` so focus moves to the first invalid field on submit.

```jsx
<label htmlFor="email">Email</label>
<input
  id="email"
  aria-invalid={errors.email ? "true" : "false"}
  aria-describedby={errors.email ? "email-error" : undefined}
  {...register("email", { required: "Email is required" })}
/>
{errors.email && <p id="email-error" role="alert">{errors.email.message}</p>}
```

## 105: Does React Hook Form work with the React Compiler?

Mostly yes, but `watch` is a known problem. The compiler assumes values returned from hooks do not change unless their inputs change, and the value from `watch` can change without that, so the compiler may skip the update and show stale values.

Use `useWatch` instead, which uses normal React subscriptions and works well with the compiler. Also do not read `formState` properties in ways the compiler may memoize away, for example inside `useMemo` with missing dependencies.

## 106: What is the difference between watch with a callback and subscribe?

Both let you react to changes without re-rendering. `watch(callback)` gives you `(values, { name, type })` for value changes only. It returns an object with `unsubscribe`.

`subscribe` is newer and more flexible. You choose which form state to listen to (values, errors, dirty and so on), you can filter by field `name` with `exact`, and it returns a plain unsubscribe function. For new code, `subscribe` is the better choice, and the callback form of `watch` may go away in a future major version.

## 107: How do you build cascading selects, like country then city?

Watch the parent field, load options when it changes, and reset the child.

```jsx
function CitySelect({ control, register, resetField }) {
  const country = useWatch({ control, name: "country" });
  const [cities, setCities] = useState([]);

  useEffect(() => {
    if (!country) return;
    resetField("city", { defaultValue: "" });
    const controller = new AbortController();
    fetch(`/api/cities?country=${country}`, { signal: controller.signal })
      .then((r) => r.json())
      .then(setCities)
      .catch(() => {});
    return () => controller.abort();
  }, [country, resetField]);

  return (
    <select {...register("city", { required: true })}>
      <option value="">Choose a city</option>
      {cities.map((c) => (
        <option key={c.id} value={c.id}>
          {c.name}
        </option>
      ))}
    </select>
  );
}
```

The `AbortController` drops responses for a country the user already changed. In real apps TanStack Query does the same job with less code.

## 108: How do you handle dates and time zones in forms?

`<input type="date">` gives a `"YYYY-MM-DD"` string. `valueAsDate: true` turns it into a `Date` at midnight UTC, which can show as the previous day in time zones west of UTC.

It is usually safer to keep the date as a string in the form, validate the format, and convert it in one place before sending it to the server. For date pickers from UI libraries, use `Controller` and decide on one format (for example ISO strings) for the stored value.

## 109: Why is a number field NaN, and how do you handle empty numbers?

With `valueAsNumber: true`, an empty input becomes `NaN`. `required` treats `NaN` as empty, but other checks and schemas may not.

Some options:

- Use `setValueAs: (v) => (v === "" ? null : Number(v))` and allow `null` in your schema.
- With Zod, use `z.coerce.number()`, but remember that `Number("")` is `0`, so an empty input becomes `0`, not an error. Add a `z.preprocess` step to turn `""` into `undefined` if empty should fail.

Pick one rule for "empty" and use it everywhere in the app.

## 110: How do you keep a form in sync with a server cache like TanStack Query?

Pass the query data to `values` and use `resetOptions` so the user's edits are not lost.

```jsx
const { data } = useQuery({ queryKey: ["settings"], queryFn: fetchSettings });

const form = useForm({
  defaultValues: { theme: "light", emails: true },
  values: data,
  resetOptions: { keepDirtyValues: true },
});

const mutation = useMutation({
  mutationFn: saveSettings,
  onSuccess: (saved) => form.reset(saved),
});
```

Make sure `data` keeps the same object reference between renders when nothing changed. TanStack Query does this, but building a new object in render each time would reset the form on every render.

## 111: What problems appear when the values prop gets a new object every render?

The form compares the `values` prop to the previous one. If you write `values={{ ...data }}` or map the data in render without `useMemo`, the reference changes each time, and the form keeps resetting. Users see their typing disappear, and you can get a render loop.

Memoize derived values:

```jsx
const formValues = useMemo(() => toFormValues(data), [data]);
useForm({ values: formValues });
```

## 112: How do you share a form between several components without prop drilling, while keeping renders low?

Use `FormProvider` and `useFormContext`, but be aware that `useFormContext` returns all methods including `formState`. Reading `formState` from context subscribes that component the same way it would in the parent.

To keep renders low, in children use `useFormContext()` only for `register` and `control`, and get state with `useWatch` and `useFormState` for the exact fields you need. Wrap big sections in `React.memo`; the methods from `useForm` are stable, so memo works.

## 113: How would you design a big form system for a large app?

A common setup:

- One shared set of input components built on `useController`, typed with `FieldPath` and `Control`, that handle label, error, and ARIA in one place.
- Zod schemas as the single source of rules, shared with the backend where possible.
- One helper to map API errors to `setError`.
- Consistent defaults across the app, for example `mode: "onTouched"` and `shouldFocusError: true`.
- Field arrays and heavy sections split into memoized components that use `useWatch` and `useFormState`.
- Integration tests with React Testing Library for each important form.

This keeps forms looking and acting the same, and keeps business rules out of components.

## 114: How do you test a component that uses useFormContext?

Wrap it in a small helper that creates a real form and renders a `FormProvider`.

```jsx
function renderWithForm(ui, { defaultValues = {} } = {}) {
  function Wrapper({ children }) {
    const methods = useForm({ defaultValues });
    return (
      <FormProvider {...methods}>
        <form>{children}</form>
      </FormProvider>
    );
  }
  return render(ui, { wrapper: Wrapper });
}

test("address fields render with defaults", () => {
  renderWithForm(<AddressFields />, {
    defaultValues: { address: { city: "Tbilisi" } },
  });
  expect(screen.getByLabelText(/city/i)).toHaveValue("Tbilisi");
});
```

Avoid mocking `useFormContext`. A real form is simple to create and catches more bugs.

## 115: What happens when you call setValue on a field that is not registered?

The value is still stored in the form values, and it will be in the submitted data. Since there is no field, no validation rules run for it unless you use a resolver, which checks the whole values object.

This is a valid way to keep hidden or computed data in the form, but it can surprise people. If you need validation without an input, register the field without spreading it: `register("userId", { required: true })` in an effect, or use a schema.

## 116: How does reset with keepDirtyValues work with fields the user edited?

`reset(newValues, { keepDirtyValues: true })` updates only the fields that are not dirty. Fields the user changed keep their current values, and the rest take the new values. The new values become the defaults.

This is the right option when background data (a refetch, a websocket update) arrives while the user is editing. Without it, the refresh would erase what the user typed.

## 117: When would you choose a different form library instead of React Hook Form?

Some cases:

- You use TanStack Start or want a headless, fully typed library with the same API in React, Vue, Solid and others. TanStack Form is a good fit.
- The form is very small, like a single search box. Plain React state or a native `<form action>` with `useActionState` in React 19 is enough.
- You want forms that work fully without JavaScript and are handled by server actions. React 19 actions with server validation can be simpler.
- The app is built around Formik already. Migrating has a cost, so it may not be worth it unless performance is a real problem.

For most React apps with medium or complex forms, React Hook Form is still a solid default.

## 118: How do you migrate a Formik form to React Hook Form?

Map the concepts one to one:

- `initialValues` becomes `defaultValues`.
- `validationSchema` (Yup) becomes `resolver: yupResolver(schema)`.
- `<Field name="x" />` becomes `<input {...register("x")} />`, or `Controller` for custom inputs.
- `useField` becomes `useController`.
- `FieldArray` becomes `useFieldArray`.
- `setFieldValue` becomes `setValue`, `setFieldError` becomes `setError`.
- `onSubmit(values, helpers)` becomes `handleSubmit(onSubmit)`, and `isSubmitting` comes from `formState`.

Move one form at a time, keep the existing Yup schemas at first, and cover each form with a test before switching it.

## 119: How can a field array item get the wrong values after remove or insert?

Usual causes:

- The `key` is the index instead of `field.id`, so React reuses DOM inputs for different items.
- The inputs are controlled with a `value` from `fields[index]`. The `fields` array is only a snapshot for rendering keys and default values, not live values. Read live values with `useWatch` instead.
- The code calls `setValue` on the whole array instead of the `useFieldArray` methods, so the internal ids and the values get out of sync.
- Several actions are called in the same tick, like `remove(0); append(x)`. Each action should be its own step.

## 120: How do you debug a field that keeps its old value after reset?

Check these in order:

1. Is the field a controlled component without `Controller`? Then the library cannot update the UI. Use `Controller`.
2. Does a custom input drop the `ref`? Without it, reset cannot write to the DOM.
3. Is your component keeping its own `useState` copy of the value? Remove it and use the form value directly.
4. Is `values` (the prop) set to something that overwrites the reset right after?

`DevTool` is the quickest way to see what the form really holds compared with what the input shows.
