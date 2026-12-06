# Formik Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 Formik interview questions with answers: 40 easy, 40 moderate and 40 advanced. The answers target Formik 2.4 (the current 2.x line) with React function components and hooks. Validation examples use Yup, since that is what most Formik projects use.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is Formik?](#1-what-is-formik)
- [2: What problems does Formik solve?](#2-what-problems-does-formik-solve)
- [3: How do you install Formik?](#3-how-do-you-install-formik)
- [4: What does a basic Formik form look like?](#4-what-does-a-basic-formik-form-look-like)
- [5: What is initialValues and why is it required?](#5-what-is-initialvalues-and-why-is-it-required)
- [6: What arguments does onSubmit receive?](#6-what-arguments-does-onsubmit-receive)
- [7: What is the Field component?](#7-what-is-the-field-component)
- [8: How do you render a select or textarea with Field?](#8-how-do-you-render-a-select-or-textarea-with-field)
- [9: What is the Form component?](#9-what-is-the-form-component)
- [10: What is the ErrorMessage component?](#10-what-is-the-errormessage-component)
- [11: What does "touched" mean in Formik?](#11-what-does-touched-mean-in-formik)
- [12: What is the errors object?](#12-what-is-the-errors-object)
- [13: How do you add validation with the validate prop?](#13-how-do-you-add-validation-with-the-validate-prop)
- [14: How does Formik work with Yup?](#14-how-does-formik-work-with-yup)
- [15: When does Formik run validation by default?](#15-when-does-formik-run-validation-by-default)
- [16: What is the useFormik hook?](#16-what-is-the-useformik-hook)
- [17: What is the downside of useFormik compared to the Formik component?](#17-what-is-the-downside-of-useformik-compared-to-the-formik-component)
- [18: What do handleChange and handleBlur do?](#18-what-do-handlechange-and-handleblur-do)
- [19: What is handleSubmit?](#19-what-is-handlesubmit)
- [20: What is isSubmitting used for?](#20-what-is-issubmitting-used-for)
- [21: Do you need to call setSubmitting(false) yourself?](#21-do-you-need-to-call-setsubmittingfalse-yourself)
- [22: What is the render props pattern in Formik?](#22-what-is-the-render-props-pattern-in-formik)
- [23: What does dirty mean?](#23-what-does-dirty-mean)
- [24: What does isValid mean?](#24-what-does-isvalid-mean)
- [25: How do you reset a Formik form?](#25-how-do-you-reset-a-formik-form)
- [26: How do you handle a checkbox in Formik?](#26-how-do-you-handle-a-checkbox-in-formik)
- [27: How do you build a group of checkboxes that store an array?](#27-how-do-you-build-a-group-of-checkboxes-that-store-an-array)
- [28: How do you handle radio buttons?](#28-how-do-you-handle-radio-buttons)
- [29: How do you work with nested values?](#29-how-do-you-work-with-nested-values)
- [30: What is setFieldValue?](#30-what-is-setfieldvalue)
- [31: What is setFieldTouched?](#31-what-is-setfieldtouched)
- [32: What is the status value in Formik?](#32-what-is-the-status-value-in-formik)
- [33: What is submitCount?](#33-what-is-submitcount)
- [34: How do you show errors only after submit?](#34-how-do-you-show-errors-only-after-submit)
- [35: What is the useFormikContext hook?](#35-what-is-the-useformikcontext-hook)
- [36: What is the useField hook?](#36-what-is-the-usefield-hook)
- [37: How do you use number inputs with Formik?](#37-how-do-you-use-number-inputs-with-formik)
- [38: How do you disable the submit button until the form is valid and changed?](#38-how-do-you-disable-the-submit-button-until-the-form-is-valid-and-changed)
- [39: Is Formik tied to any UI library?](#39-is-formik-tied-to-any-ui-library)
- [40: What is getFieldProps?](#40-what-is-getfieldprops)

### Moderate Questions (41-80)

- [41: How does field-level validation work?](#41-how-does-field-level-validation-work)
- [42: Can you use validate, validationSchema and field-level validation together?](#42-can-you-use-validate-validationschema-and-field-level-validation-together)
- [43: What is FieldArray?](#43-what-is-fieldarray)
- [44: Which helpers does FieldArray give you?](#44-which-helpers-does-fieldarray-give-you)
- [45: How do you show errors for items inside a FieldArray?](#45-how-do-you-show-errors-for-items-inside-a-fieldarray)
- [46: What does enableReinitialize do?](#46-what-does-enablereinitialize-do)
- [47: How do you load initial values from an API?](#47-how-do-you-load-initial-values-from-an-api)
- [48: How do you show errors that come back from the server?](#48-how-do-you-show-errors-that-come-back-from-the-server)
- [49: When should you use setStatus instead of setErrors?](#49-when-should-you-use-setstatus-instead-of-seterrors)
- [50: How do you do async validation?](#50-how-do-you-do-async-validation)
- [51: What is validateOnMount?](#51-what-is-validateonmount)
- [52: What are initialErrors and initialTouched?](#52-what-are-initialerrors-and-initialtouched)
- [53: What are the different ways to render a Field?](#53-what-are-the-different-ways-to-render-a-field)
- [54: How do you use Formik with Material UI inputs?](#54-how-do-you-use-formik-with-material-ui-inputs)
- [55: How do you connect a component that doesn't use normal input events, like react-select?](#55-how-do-you-connect-a-component-that-doesnt-use-normal-input-events-like-react-select)
- [56: How do you handle file uploads in Formik?](#56-how-do-you-handle-file-uploads-in-formik)
- [57: What are getFieldMeta and getFieldHelpers?](#57-what-are-getfieldmeta-and-getfieldhelpers)
- [58: How do you get access to Formik from outside the form component?](#58-how-do-you-get-access-to-formik-from-outside-the-form-component)
- [59: How do you put the submit button outside the form element, for example in a modal footer?](#59-how-do-you-put-the-submit-button-outside-the-form-element-for-example-in-a-modal-footer)
- [60: How do you make one field's validation depend on another field?](#60-how-do-you-make-one-fields-validation-depend-on-another-field)
- [61: How do you validate a "confirm password" field?](#61-how-do-you-validate-a-confirm-password-field)
- [62: Does Formik use Yup's transformed values when you submit?](#62-does-formik-use-yups-transformed-values-when-you-submit)
- [63: Why does Yup's required() fail for an empty string, and what does Formik do with empty strings?](#63-why-does-yups-required-fail-for-an-empty-string-and-what-does-formik-do-with-empty-strings)
- [64: What is withFormik?](#64-what-is-withformik)
- [65: What is connect in Formik?](#65-what-is-connect-in-formik)
- [66: How do you use Formik with TypeScript?](#66-how-do-you-use-formik-with-typescript)
- [67: How do you type useField?](#67-how-do-you-type-usefield)
- [68: How do you test a Formik form?](#68-how-do-you-test-a-formik-form)
- [69: What are validateForm and validateField?](#69-what-are-validateform-and-validatefield)
- [70: How do you build an auto-save form?](#70-how-do-you-build-an-auto-save-form)
- [71: How do you warn the user before leaving a page with unsaved changes?](#71-how-do-you-warn-the-user-before-leaving-a-page-with-unsaved-changes)
- [72: How do you build a multi-step form (wizard) with Formik?](#72-how-do-you-build-a-multi-step-form-wizard-with-formik)
- [73: How do you reset the form to the saved values after a successful submit?](#73-how-do-you-reset-the-form-to-the-saved-values-after-a-successful-submit)
- [74: How do you handle a multi-select element?](#74-how-do-you-handle-a-multi-select-element)
- [75: What value do you get from a date input?](#75-what-value-do-you-get-from-a-date-input)
- [76: The submit button does nothing. What are common causes?](#76-the-submit-button-does-nothing-what-are-common-causes)
- [77: A field has an error but it never shows on screen. Why?](#77-a-field-has-an-error-but-it-never-shows-on-screen-why)
- [78: What is FastField?](#78-what-is-fastfield)
- [79: How does Formik compare to React Hook Form?](#79-how-does-formik-compare-to-react-hook-form)
- [80: How do you reuse one form for both create and edit?](#80-how-do-you-reuse-one-form-for-both-create-and-edit)

### Advanced Questions (81-120)

- [81: How does Formik store form state internally?](#81-how-does-formik-store-form-state-internally)
- [82: Why does typing in one field re-render the whole form?](#82-why-does-typing-in-one-field-re-render-the-whole-form)
- [83: How does FastField avoid re-renders and when does it break?](#83-how-does-fastfield-avoid-re-renders-and-when-does-it-break)
- [84: How would you make a very large Formik form faster?](#84-how-would-you-make-a-very-large-formik-form-faster)
- [85: Validation is slow because a large Yup schema runs on every keystroke. What can you do?](#85-validation-is-slow-because-a-large-yup-schema-runs-on-every-keystroke-what-can-you-do)
- [86: How do you deal with race conditions in async validation?](#86-how-do-you-deal-with-race-conditions-in-async-validation)
- [87: Walk through what happens when a Formik form is submitted.](#87-walk-through-what-happens-when-a-formik-form-is-submitted)
- [88: Why might fields that aren't in initialValues behave strangely?](#88-why-might-fields-that-arent-in-initialvalues-behave-strangely)
- [89: How do getIn and setIn work, and what are their edge cases?](#89-how-do-getin-and-setin-work-and-what-are-their-edge-cases)
- [90: Why can errors for an array field sometimes be a string instead of an array?](#90-why-can-errors-for-an-array-field-sometimes-be-a-string-instead-of-an-array)
- [91: What is a common bug with enableReinitialize?](#91-what-is-a-common-bug-with-enablereinitialize)
- [92: How do you react to a value change, since Formik has no onChange prop for the whole form?](#92-how-do-you-react-to-a-value-change-since-formik-has-no-onchange-prop-for-the-whole-form)
- [93: How do you update one field when another changes without creating a loop?](#93-how-do-you-update-one-field-when-another-changes-without-creating-a-loop)
- [94: How do you set several fields at once?](#94-how-do-you-set-several-fields-at-once)
- [95: What does setFieldValue return and why does it matter?](#95-what-does-setfieldvalue-return-and-why-does-it-matter)
- [96: How would you build a form from a JSON schema or config?](#96-how-would-you-build-a-form-from-a-json-schema-or-config)
- [97: Can you use Zod instead of Yup?](#97-can-you-use-zod-instead-of-yup)
- [98: What happens to values and validation when a field is hidden or unmounted?](#98-what-happens-to-values-and-validation-when-a-field-is-hidden-or-unmounted)
- [99: What security points matter when using Formik?](#99-what-security-points-matter-when-using-formik)
- [100: How do you make a Formik form accessible?](#100-how-do-you-make-a-formik-form-accessible)
- [101: How do you focus the first invalid field after a failed submit?](#101-how-do-you-focus-the-first-invalid-field-after-a-failed-submit)
- [102: The API returns errors as a list. How do you map them to Formik?](#102-the-api-returns-errors-as-a-list-how-do-you-map-them-to-formik)
- [103: Is disabling the button with isSubmitting enough to stop double submits?](#103-is-disabling-the-button-with-issubmitting-enough-to-stop-double-submits)
- [104: How do you handle a FieldArray with thousands of rows?](#104-how-do-you-handle-a-fieldarray-with-thousands-of-rows)
- [105: Why is using the index as a key in a FieldArray a problem?](#105-why-is-using-the-index-as-a-key-in-a-fieldarray-a-problem)
- [106: How do you split a large form into reusable sections?](#106-how-do-you-split-a-large-form-into-reusable-sections)
- [107: Can you nest one Formik form inside another?](#107-can-you-nest-one-formik-form-inside-another)
- [108: How do you save a draft of the form and restore it later?](#108-how-do-you-save-a-draft-of-the-form-and-restore-it-later)
- [109: How do you use Formik in Next.js with the App Router?](#109-how-do-you-use-formik-in-nextjs-with-the-app-router)
- [110: How does Formik fit with React 19 form actions?](#110-how-does-formik-fit-with-react-19-form-actions)
- [111: Why do effects in Formik helper components run twice in development?](#111-why-do-effects-in-formik-helper-components-run-twice-in-development)
- [112: Formik is not updated often. How would you decide whether to keep using it?](#112-formik-is-not-updated-often-how-would-you-decide-whether-to-keep-using-it)
- [113: How would you migrate a Formik form to React Hook Form?](#113-how-would-you-migrate-a-formik-form-to-react-hook-form)
- [114: How do you test async validation and debounced logic?](#114-how-do-you-test-async-validation-and-debounced-logic)
- [115: How would you wrap Formik to enforce team conventions?](#115-how-would-you-wrap-formik-to-enforce-team-conventions)
- [116: How are FormikErrors and FormikTouched typed for nested values?](#116-how-are-formikerrors-and-formiktouched-typed-for-nested-values)
- [117: Why might a React.memo child still re-render in a Formik form?](#117-why-might-a-reactmemo-child-still-re-render-in-a-formik-form)
- [118: How does validateOnChange interact with setFieldValue and touched?](#118-how-does-validateonchange-interact-with-setfieldvalue-and-touched)
- [119: Why isn't the form valid on first render even though fields are empty and required?](#119-why-isnt-the-form-valid-on-first-render-even-though-fields-are-empty-and-required)
- [120: You need to build a checkout form with shipping, billing, a list of items and a coupon field. How would you design it with Formik?](#120-you-need-to-build-a-checkout-form-with-shipping-billing-a-list-of-items-and-a-coupon-field-how-would-you-design-it-with-formik)

---

# Easy Questions (1-40)

## 1: What is Formik?

Formik is a small library for building forms in React. It keeps track of the form values, validation errors, which fields were visited (touched) and whether the form is being submitted. You still write your own inputs and markup. Formik just handles the boring parts: reading values, running validation and handling submit.

## 2: What problems does Formik solve?

Without a library, every form needs its own `useState` calls, change handlers, blur handlers, error state and submit logic. Formik puts all of that in one place. The main things it helps with are:

- Getting values in and out of form state
- Validation and error messages
- Handling form submission

## 3: How do you install Formik?

Install it from npm. Yup is optional but most teams add it for schema validation.

```bash
npm install formik yup
```

Formik works with React 16.8 and later, because it uses hooks.

## 4: What does a basic Formik form look like?

You wrap the form in the `<Formik>` component, give it `initialValues` and an `onSubmit` function, and use `<Form>` and `<Field>` inside.

```jsx
import { Formik, Form, Field } from "formik";

export function LoginForm() {
  return (
    <Formik
      initialValues={{ email: "", password: "" }}
      onSubmit={(values) => {
        console.log(values);
      }}
    >
      <Form>
        <Field name="email" type="email" />
        <Field name="password" type="password" />
        <button type="submit">Log in</button>
      </Form>
    </Formik>
  );
}
```

## 5: What is initialValues and why is it required?

`initialValues` is the starting state of the form. Formik uses it to know which fields exist, what to show first, and to work out `dirty` (whether anything changed). Every field should have a value here, even if it is an empty string, so inputs start as controlled inputs and React does not warn about switching from uncontrolled to controlled.

## 6: What arguments does onSubmit receive?

`onSubmit(values, formikHelpers)` gets the current form values and an object with helper functions like `setSubmitting`, `resetForm`, `setErrors`, `setFieldError` and `setStatus`. It only runs if validation passes.

```jsx
onSubmit={async (values, { resetForm }) => {
  await api.saveUser(values);
  resetForm();
}}
```

## 7: What is the Field component?

`<Field>` connects an input to Formik by its `name`. It renders an `<input>` by default and wires up `value`, `onChange` and `onBlur` for you. You can pass any normal input attributes like `type`, `placeholder` or `className`, and they are passed through.

## 8: How do you render a select or textarea with Field?

Use the `as` prop.

```jsx
<Field name="bio" as="textarea" rows={4} />

<Field name="country" as="select">
  <option value="">Choose one</option>
  <option value="ge">Georgia</option>
  <option value="de">Germany</option>
</Field>
```

## 9: What is the Form component?

`<Form>` is a thin wrapper around a normal HTML `<form>`. It hooks the form's `onSubmit` to Formik's `handleSubmit` and `onReset` to `handleReset`, so you don't have to pass them yourself. It must be rendered inside `<Formik>`.

## 10: What is the ErrorMessage component?

`<ErrorMessage name="email" />` shows the error for one field, but only when the field has an error and has been touched. That rule stops the form from showing errors before the user has even reached a field.

```jsx
<Field name="email" type="email" />
<ErrorMessage name="email" component="div" className="error" />
```

## 11: What does "touched" mean in Formik?

`touched` is an object that has the same shape as your values and marks which fields the user has visited. A field becomes touched when it loses focus (blur). On submit, Formik marks all fields from `initialValues` as touched, so every error shows up at once.

## 12: What is the errors object?

`errors` holds the current validation messages, with the same shape as `values`. If `values.email` is invalid, `errors.email` contains the message string. If a field is valid, it has no key in `errors`.

## 13: How do you add validation with the validate prop?

Pass a `validate` function to `<Formik>`. It gets the values and returns an errors object. An empty object means the form is valid.

```jsx
<Formik
  initialValues={{ email: "" }}
  validate={(values) => {
    const errors = {};
    if (!values.email) {
      errors.email = "Required";
    } else if (!/^\S+@\S+\.\S+$/.test(values.email)) {
      errors.email = "Invalid email";
    }
    return errors;
  }}
  onSubmit={(values) => console.log(values)}
>
  {/* ... */}
</Formik>
```

## 14: How does Formik work with Yup?

Pass a Yup schema to the `validationSchema` prop. Formik runs it and turns Yup's errors into the `errors` object for you.

```jsx
import * as Yup from "yup";

const schema = Yup.object({
  name: Yup.string().required("Name is required"),
  age: Yup.number().min(18, "Must be 18 or older").required("Required"),
});

<Formik
  initialValues={{ name: "", age: "" }}
  validationSchema={schema}
  onSubmit={(values) => console.log(values)}
>
  {/* ... */}
</Formik>;
```

## 15: When does Formik run validation by default?

By default validation runs on every change, on every blur and before submit. You can turn off the first two with `validateOnChange={false}` and `validateOnBlur={false}`. Validation before submit always runs.

## 16: What is the useFormik hook?

`useFormik` is a hook that returns the same form state and helpers that `<Formik>` provides, but without creating a React context. It is useful for small forms where you wire inputs by hand.

```jsx
import { useFormik } from "formik";

export function Newsletter() {
  const formik = useFormik({
    initialValues: { email: "" },
    onSubmit: (values) => console.log(values),
  });

  return (
    <form onSubmit={formik.handleSubmit}>
      <input
        name="email"
        value={formik.values.email}
        onChange={formik.handleChange}
        onBlur={formik.handleBlur}
      />
      <button type="submit">Subscribe</button>
    </form>
  );
}
```

## 17: What is the downside of useFormik compared to the Formik component?

Because `useFormik` does not put anything in context, `<Field>`, `<ErrorMessage>`, `<FieldArray>` and `useField` will not work with it. You have to pass values and handlers to every input yourself. The Formik docs suggest using `<Formik>` (or `useFormikContext` under it) for most forms.

## 18: What do handleChange and handleBlur do?

`handleChange` reads the `name` and `value` from the input event and updates that field in `values`. `handleBlur` reads the `name` and marks the field as touched. Both depend on the input having a `name` (or `id`) attribute that matches a key in your values.

## 19: What is handleSubmit?

`handleSubmit` is the function you attach to a form's `onSubmit`. It prevents the default browser submit, marks all fields as touched, runs validation, and calls your `onSubmit` if there are no errors. `<Form>` attaches it for you.

## 20: What is isSubmitting used for?

`isSubmitting` is `true` while Formik is submitting. It is commonly used to disable the submit button so the user can't send the form twice.

```jsx
{
  ({ isSubmitting }) => (
    <Form>
      <Field name="email" />
      <button type="submit" disabled={isSubmitting}>
        Send
      </button>
    </Form>
  );
}
```

## 21: Do you need to call setSubmitting(false) yourself?

If your `onSubmit` returns a promise (for example it is an `async` function), Formik sets `isSubmitting` back to `false` when the promise settles. If `onSubmit` is synchronous, you have to call `setSubmitting(false)` yourself when your work is done.

## 22: What is the render props pattern in Formik?

You can pass a function as the child of `<Formik>`. Formik calls it with all its state and helpers, so you can read things like `values`, `errors` or `isSubmitting` in your JSX.

```jsx
<Formik initialValues={{ name: "" }} onSubmit={save}>
  {({ values, errors, touched }) => (
    <Form>
      <Field name="name" />
      {touched.name && errors.name && <span>{errors.name}</span>}
      <p>Hello {values.name}</p>
    </Form>
  )}
</Formik>
```

## 23: What does dirty mean?

`dirty` is `true` when the current values are different from `initialValues`. Formik does a deep compare. It's often used to disable a "Save" button when nothing changed, or to warn the user before leaving the page.

## 24: What does isValid mean?

`isValid` is `true` when the `errors` object is empty. Keep in mind that validation may not have run yet when the form first renders, so the form can be marked valid even with empty required fields. Use `validateOnMount` if you need errors right away.

## 25: How do you reset a Formik form?

Call `resetForm()` from the helpers or form props. With no arguments it goes back to `initialValues` and clears errors and touched. You can also pass new values to reset to.

```jsx
resetForm({ values: { email: "", password: "" } });
```

A `<button type="reset">` inside `<Form>` also resets the form, because `<Form>` wires up `handleReset`.

## 26: How do you handle a checkbox in Formik?

Use `<Field type="checkbox" name="..." />`. If the value in `initialValues` is a boolean and the field has no `value` prop, Formik toggles it between `true` and `false`.

```jsx
<Formik initialValues={{ acceptTerms: false }} onSubmit={save}>
  <Form>
    <label>
      <Field type="checkbox" name="acceptTerms" />I accept the terms
    </label>
  </Form>
</Formik>
```

## 27: How do you build a group of checkboxes that store an array?

Give several checkboxes the same `name` and different `value` props, and start with an empty array. Formik adds or removes each value when it's checked or unchecked.

```jsx
<Formik initialValues={{ toppings: [] }} onSubmit={save}>
  <Form>
    <label>
      <Field type="checkbox" name="toppings" value="cheese" /> Cheese
    </label>
    <label>
      <Field type="checkbox" name="toppings" value="olives" /> Olives
    </label>
  </Form>
</Formik>
```

## 28: How do you handle radio buttons?

Use `<Field type="radio">` with the same `name` and a different `value` for each option. The selected value is stored as a string.

```jsx
<label>
  <Field type="radio" name="plan" value="free" /> Free
</label>
<label>
  <Field type="radio" name="plan" value="pro" /> Pro
</label>
```

## 29: How do you work with nested values?

Use dot notation in the field name. Formik reads and writes the nested value for you.

```jsx
<Formik initialValues={{ address: { city: "", zip: "" } }} onSubmit={save}>
  <Form>
    <Field name="address.city" />
    <Field name="address.zip" />
  </Form>
</Formik>
```

Errors and touched follow the same shape, so the error for the city is `errors.address?.city`.

## 30: What is setFieldValue?

`setFieldValue(field, value)` sets one field's value from code. It's used for custom inputs that don't fire normal change events, like date pickers or file inputs. A third argument controls whether validation runs after the update (it follows `validateOnChange` by default).

```jsx
<DatePicker
  selected={values.birthday}
  onChange={(date) => setFieldValue("birthday", date)}
/>
```

## 31: What is setFieldTouched?

`setFieldTouched(field, isTouched = true)` marks a field as touched from code. Custom inputs that don't fire a normal blur event use it so their errors can show up.

## 32: What is the status value in Formik?

`status` is a free slot for anything that doesn't belong in `errors`, such as a success message or a general server error. You set it with `setStatus` and read it from the form props.

```jsx
onSubmit={async (values, { setStatus }) => {
  try {
    await api.send(values);
    setStatus({ success: 'Message sent' });
  } catch {
    setStatus({ error: 'Something went wrong' });
  }
}}
```

## 33: What is submitCount?

`submitCount` is the number of times the user tried to submit the form, counting failed attempts too. Teams use it to show a summary of errors only after the first submit attempt.

## 34: How do you show errors only after submit?

Check `submitCount` together with the error, instead of `touched`.

```jsx
{
  submitCount > 0 && errors.email && <div>{errors.email}</div>;
}
```

## 35: What is the useFormikContext hook?

`useFormikContext()` returns all the Formik state and helpers from the nearest `<Formik>` above it. You use it in child components that need to read values or call helpers without prop drilling.

```jsx
import { useFormikContext } from "formik";

function SubmitButton() {
  const { isSubmitting, dirty } = useFormikContext();
  return (
    <button type="submit" disabled={isSubmitting || !dirty}>
      Save
    </button>
  );
}
```

## 36: What is the useField hook?

`useField(name)` connects a custom component to one field. It returns `[field, meta, helpers]`: `field` has `name`, `value`, `onChange` and `onBlur`; `meta` has `error`, `touched` and `initialValue`; `helpers` has `setValue`, `setTouched` and `setError`.

```jsx
import { useField } from "formik";

function TextInput({ label, ...props }) {
  const [field, meta] = useField(props);
  return (
    <div>
      <label htmlFor={props.name}>{label}</label>
      <input id={props.name} {...field} {...props} />
      {meta.touched && meta.error && <div className="error">{meta.error}</div>}
    </div>
  );
}
```

## 37: How do you use number inputs with Formik?

Use `<Field type="number" name="age" />`. When the input type is `number` or `range`, `handleChange` turns the text into a number with `parseFloat`. If the input is empty or not a number, the stored value is an empty string, so your validation should handle that case.

## 38: How do you disable the submit button until the form is valid and changed?

Read `isValid` and `dirty` from the form props.

```jsx
<button type="submit" disabled={!(dirty && isValid) || isSubmitting}>
  Save
</button>
```

Many teams prefer to keep the button enabled and show errors on submit, because a disabled button doesn't tell the user what is wrong.

## 39: Is Formik tied to any UI library?

No. Formik only manages state and does not render styled components. You can use it with plain HTML, Material UI, Chakra, Ant Design or your own components. You just connect the inputs with `<Field>`, `useField` or `getFieldProps`.

## 40: What is getFieldProps?

`getFieldProps(name)` returns `{ name, value, onChange, onBlur }` for a field, so you can spread it onto an input instead of writing four props. It works with both `useFormik` and the `<Formik>` render props.

```jsx
<input type="text" {...formik.getFieldProps("firstName")} />
```

# Moderate Questions (41-80)

## 41: How does field-level validation work?

You can pass a `validate` function directly to `<Field>` (or to `useField`). It gets the field value and returns an error string, or `undefined` if the value is fine. It can also return a promise.

```jsx
function validateUsername(value) {
  if (!value) return "Required";
  if (value === "admin") return "This name is taken";
}

<Field name="username" validate={validateUsername} />;
```

This is handy when a field's rule lives with a reusable input component instead of in one big schema.

## 42: Can you use validate, validationSchema and field-level validation together?

Yes. Formik runs all three and merges the results into one `errors` object. If two sources return an error for the same field, the later one wins: the form-level `validate` result wins over the schema, and the schema wins over field-level validation. Mixing all three makes the rules harder to follow, so most teams pick one main approach.

## 43: What is FieldArray?

`<FieldArray>` helps you work with lists in your values, like a list of phone numbers or order items. It gives you helper functions to add, remove and move items, and Formik keeps `values`, `errors` and `touched` in sync for the whole list.

```jsx
import { Formik, Form, Field, FieldArray } from "formik";

<Formik initialValues={{ friends: [""] }} onSubmit={save}>
  {({ values }) => (
    <Form>
      <FieldArray name="friends">
        {({ push, remove }) => (
          <div>
            {values.friends.map((_, index) => (
              <div key={index}>
                <Field name={`friends.${index}`} />
                <button type="button" onClick={() => remove(index)}>
                  Remove
                </button>
              </div>
            ))}
            <button type="button" onClick={() => push("")}>
              Add friend
            </button>
          </div>
        )}
      </FieldArray>
    </Form>
  )}
</Formik>;
```

## 44: Which helpers does FieldArray give you?

The common ones are `push`, `pop`, `insert(index, value)`, `remove(index)`, `replace(index, value)`, `unshift`, `swap(indexA, indexB)` and `move(from, to)`. Each one updates values, errors and touched together, so error messages stay on the right row after you move or remove items.

## 45: How do you show errors for items inside a FieldArray?

The errors and touched objects mirror the array, so you read them by index. `<ErrorMessage>` with the full path is the simplest way.

```jsx
<Field name={`items.${index}.price`} />
<ErrorMessage name={`items.${index}.price`} component="div" />
```

If you read errors by hand, guard each level, since `errors.items` may be missing or may be a string (see question 90).

## 46: What does enableReinitialize do?

By default Formik reads `initialValues` only once. With `enableReinitialize`, Formik resets the form every time `initialValues` changes (it compares them deeply). This is useful when the initial data arrives later, for example from an API.

## 47: How do you load initial values from an API?

The simplest way is to wait for the data and render `<Formik>` only once you have it. Then `initialValues` is correct from the start and you don't need `enableReinitialize`.

```jsx
function EditUser({ id }) {
  const { data: user, isLoading } = useUser(id);
  if (isLoading) return <p>Loading...</p>;

  return (
    <Formik
      initialValues={{ name: user.name, email: user.email }}
      onSubmit={save}
    >
      {/* ... */}
    </Formik>
  );
}
```

If the form has to show before the data arrives, use `enableReinitialize` instead.

## 48: How do you show errors that come back from the server?

Catch the error in `onSubmit` and put the messages into Formik with `setErrors` or `setFieldError`. Those errors show up like normal validation errors.

```jsx
onSubmit={async (values, { setErrors }) => {
  try {
    await api.register(values);
  } catch (err) {
    if (err.status === 422) {
      setErrors({ email: 'This email is already registered' });
    }
  }
}}
```

Keep in mind that the next validation run will replace these errors, because they aren't part of your validation rules.

## 49: When should you use setStatus instead of setErrors?

Use `setErrors` or `setFieldError` for errors tied to a field. Use `setStatus` for things that are not about one field, like "Network error, try again" or "Saved". `status` is not touched by validation, so it stays until you change it or reset the form.

## 50: How do you do async validation?

Both the `validate` prop and field-level `validate` can return a promise. For form-level `validate`, the promise should resolve to an errors object. For field-level, it should resolve to an error string or `undefined`.

```jsx
async function validateUsername(value) {
  if (!value) return "Required";
  const taken = await api.isUsernameTaken(value);
  if (taken) return "Username is taken";
}

<Field name="username" validate={validateUsername} />;
```

Yup schemas with async `test` functions also work. While validation runs, `isValidating` is `true`.

## 51: What is validateOnMount?

With `validateOnMount`, Formik runs validation as soon as the form mounts. This fills the `errors` object right away, so `isValid` is accurate before the user types anything. Errors still only show if you also check `touched`, so the user won't see a page full of red messages at the start.

## 52: What are initialErrors and initialTouched?

They let you start the form with errors or touched fields already set. A common use is showing errors from a previous server response when the page loads. They are also restored when you call `resetForm()` without arguments.

## 53: What are the different ways to render a Field?

There are three:

- `as`: a string like `"select"` or a component. The component gets `name`, `value`, `onChange`, `onBlur` and any extra props.
- `children` as a function: it receives `{ field, form, meta }`.
- `component`: older API. The component gets `field` and `form` as props.

```jsx
<Field name="email">
  {({ field, meta }) => (
    <div>
      <input type="email" {...field} />
      {meta.touched && meta.error && <span>{meta.error}</span>}
    </div>
  )}
</Field>
```

In new code, `useField` inside your own input component is usually the cleanest option.

## 54: How do you use Formik with Material UI inputs?

MUI's `TextField` accepts `name`, `value`, `onChange` and `onBlur`, so you can spread the field props on it and show the error with its own props.

```jsx
import TextField from "@mui/material/TextField";
import { useField } from "formik";

function FormTextField({ name, label }) {
  const [field, meta] = useField(name);
  const showError = meta.touched && Boolean(meta.error);
  return (
    <TextField
      {...field}
      label={label}
      error={showError}
      helperText={showError ? meta.error : " "}
    />
  );
}
```

## 55: How do you connect a component that doesn't use normal input events, like react-select?

Use `useField` and call the helpers yourself, because react-select calls `onChange` with the selected option, not a DOM event.

```jsx
import Select from "react-select";
import { useField } from "formik";

function SelectField({ name, options }) {
  const [field, meta, helpers] = useField(name);
  return (
    <>
      <Select
        name={name}
        options={options}
        value={options.find((o) => o.value === field.value) ?? null}
        onChange={(option) => helpers.setValue(option?.value ?? "")}
        onBlur={() => helpers.setTouched(true)}
      />
      {meta.touched && meta.error && <div>{meta.error}</div>}
    </>
  );
}
```

## 56: How do you handle file uploads in Formik?

File inputs can't be controlled, so you don't use `<Field>` for them. Read the file from the change event and store it with `setFieldValue`. Then build a `FormData` in `onSubmit`.

```jsx
<input
  type="file"
  name="avatar"
  onChange={(e) => setFieldValue("avatar", e.currentTarget.files[0])}
/>
```

```js
onSubmit={async (values) => {
  const data = new FormData();
  data.append('avatar', values.avatar);
  await fetch('/api/avatar', { method: 'POST', body: data });
}}
```

## 57: What are getFieldMeta and getFieldHelpers?

They are the parts of `useField` you can call from the form props or `useFormik`. `getFieldMeta(name)` returns `{ value, error, touched, initialValue, initialTouched, initialError }`. `getFieldHelpers(name)` returns `{ setValue, setTouched, setError }`. They are useful when you use `useFormik` and can't use `useField`.

## 58: How do you get access to Formik from outside the form component?

Pass `innerRef` to `<Formik>`. The ref gets the Formik bag, so a parent can call `submitForm()`, `resetForm()` or read `values`.

```jsx
function Page() {
  const formRef = useRef(null);

  return (
    <>
      <Formik innerRef={formRef} initialValues={{ name: "" }} onSubmit={save}>
        <Form>
          <Field name="name" />
        </Form>
      </Formik>
      <button onClick={() => formRef.current?.submitForm()}>Save</button>
    </>
  );
}
```

## 59: How do you put the submit button outside the form element, for example in a modal footer?

You have two simple options. Give the `<Form>` an `id` and use `<button type="submit" form="that-id">`, which is plain HTML. Or keep a ref with `innerRef` and call `submitForm()`. If the button is still inside `<Formik>` but outside `<Form>`, you can also call `submitForm` from `useFormikContext`.

## 60: How do you make one field's validation depend on another field?

With Yup, use `.when()`.

```js
const schema = Yup.object({
  hasCompany: Yup.boolean(),
  companyName: Yup.string().when("hasCompany", {
    is: true,
    then: (s) => s.required("Company name is required"),
    otherwise: (s) => s.notRequired(),
  }),
});
```

In Yup 1.x, `then` and `otherwise` must be functions that take the schema. Passing a schema object directly was the old style.

## 61: How do you validate a "confirm password" field?

Use `Yup.ref` with `oneOf`.

```js
const schema = Yup.object({
  password: Yup.string().min(8, "At least 8 characters").required("Required"),
  confirmPassword: Yup.string()
    .oneOf([Yup.ref("password")], "Passwords must match")
    .required("Required"),
});
```

## 62: Does Formik use Yup's transformed values when you submit?

No. Formik uses Yup only for validation. Your `onSubmit` gets the raw values from the form, not the result of `schema.cast()`. If you want trimmed strings or real numbers, convert them yourself in `onSubmit`, for example with `schema.cast(values)`.

```js
onSubmit={async (values) => {
  const clean = schema.cast(values);
  await api.save(clean);
}}
```

## 63: Why does Yup's required() fail for an empty string, and what does Formik do with empty strings?

Before running a Yup schema, Formik turns empty strings into `undefined` (the helper is `prepareDataForValidation`). That way `Yup.string().required()` treats an empty input as missing and `Yup.number()` doesn't complain about `''` not being a number. Your stored values are not changed. Only the copy passed to Yup is.

## 64: What is withFormik?

`withFormik` is a higher-order component that wraps a component and gives it Formik props. It was popular with class components. It takes options like `mapPropsToValues`, `validationSchema`, `validate` and `handleSubmit`.

```jsx
import { withFormik } from "formik";

const MyForm = ({ values, handleChange, handleSubmit }) => (
  <form onSubmit={handleSubmit}>
    <input name="name" value={values.name} onChange={handleChange} />
    <button type="submit">Save</button>
  </form>
);

export default withFormik({
  mapPropsToValues: (props) => ({ name: props.user.name }),
  handleSubmit: (values, { props }) => props.onSave(values),
})(MyForm);
```

In new code the `<Formik>` component and hooks are preferred.

## 65: What is connect in Formik?

`connect` is a legacy higher-order component that injects the Formik context as a `formik` prop. It was used before hooks. Today `useFormikContext` does the same thing more simply.

## 66: How do you use Formik with TypeScript?

Formik is written in TypeScript. Define a type for the values and pass it as a generic, or let TypeScript infer it from `initialValues`. Helper types like `FormikHelpers`, `FormikProps` and `FormikErrors` help with typing.

```tsx
import { Formik, Form, Field, FormikHelpers } from "formik";

interface LoginValues {
  email: string;
  password: string;
}

export function Login() {
  return (
    <Formik<LoginValues>
      initialValues={{ email: "", password: "" }}
      onSubmit={async (values, helpers: FormikHelpers<LoginValues>) => {
        await login(values);
        helpers.resetForm();
      }}
    >
      <Form>
        <Field name="email" />
        <Field name="password" type="password" />
      </Form>
    </Formik>
  );
}
```

Field names are plain strings, so TypeScript won't catch a typo in `name="emial"`.

## 67: How do you type useField?

Pass the value type as a generic. Then `field.value` and `helpers.setValue` are typed.

```tsx
const [field, meta, helpers] = useField<number>("quantity");
helpers.setValue(field.value + 1);
```

## 68: How do you test a Formik form?

Test it like a user would with React Testing Library: type into inputs, click submit, and check what happened. Formik's validation and submit are async, so wait for results with `waitFor` or `findBy` queries.

```jsx
import { render, screen, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

test("submits the form", async () => {
  const onSubmit = jest.fn();
  render(<LoginForm onSubmit={onSubmit} />);

  await userEvent.type(screen.getByLabelText(/email/i), "a@b.com");
  await userEvent.type(screen.getByLabelText(/password/i), "secret123");
  await userEvent.click(screen.getByRole("button", { name: /log in/i }));

  await waitFor(() =>
    expect(onSubmit).toHaveBeenCalledWith(
      { email: "a@b.com", password: "secret123" },
      expect.anything(),
    ),
  );
});
```

## 69: What are validateForm and validateField?

`validateForm()` runs all validation and returns a promise with the errors. `validateField(name)` validates only one field. It uses that field's field-level `validate` if it has one, and otherwise the matching part of `validationSchema`. They are useful when you need to check validity manually, for example before moving to the next step in a wizard.

## 70: How do you build an auto-save form?

Watch the values in a child component with `useFormikContext`, wait a moment after the user stops typing, then save.

```jsx
function AutoSave({ delay = 1000 }) {
  const { values, dirty, submitForm } = useFormikContext();

  useEffect(() => {
    if (!dirty) return;
    const id = setTimeout(() => submitForm(), delay);
    return () => clearTimeout(id);
  }, [values, dirty, submitForm, delay]);

  return null;
}
```

Put `<AutoSave />` inside `<Form>`. To keep `dirty` correct after a save, reset the form with the saved values in `onSubmit`, for example `resetForm({ values })`.

## 71: How do you warn the user before leaving a page with unsaved changes?

Use `dirty` and listen to the browser's `beforeunload` event. For in-app navigation, use your router's blocking feature (for example `useBlocker` in React Router).

```jsx
function UnsavedChangesWarning() {
  const { dirty } = useFormikContext();

  useEffect(() => {
    if (!dirty) return;
    const handler = (e) => e.preventDefault();
    window.addEventListener("beforeunload", handler);
    return () => window.removeEventListener("beforeunload", handler);
  }, [dirty]);

  return null;
}
```

## 72: How do you build a multi-step form (wizard) with Formik?

A common approach is one `<Formik>` for the whole wizard, with a `step` state and a schema per step. Only the current step's fields are rendered and validated. On the last step `onSubmit` sends the data. On other steps it moves to the next step.

```jsx
const schemas = [stepOneSchema, stepTwoSchema];

function Wizard() {
  const [step, setStep] = useState(0);
  const isLast = step === schemas.length - 1;

  return (
    <Formik
      initialValues={{ name: "", email: "", plan: "" }}
      validationSchema={schemas[step]}
      onSubmit={async (values, helpers) => {
        if (!isLast) {
          helpers.setTouched({});
          setStep((s) => s + 1);
          return;
        }
        await api.signUp(values);
      }}
    >
      <Form>
        {step === 0 && <StepOne />}
        {step === 1 && <StepTwo />}
        <button type="submit">{isLast ? "Finish" : "Next"}</button>
      </Form>
    </Formik>
  );
}
```

## 73: How do you reset the form to the saved values after a successful submit?

Pass the saved values to `resetForm`. This clears touched and errors and makes the saved data the new baseline, so `dirty` becomes `false` again.

```js
onSubmit={async (values, { resetForm }) => {
  const saved = await api.update(values);
  resetForm({ values: saved });
}}
```

## 74: How do you handle a multi-select element?

Use `<Field as="select" multiple>` and start with an array. Formik's `handleChange` reads the selected options and stores an array of their values.

```jsx
<Field as="select" name="languages" multiple>
  <option value="js">JavaScript</option>
  <option value="ts">TypeScript</option>
  <option value="go">Go</option>
</Field>
```

## 75: What value do you get from a date input?

A plain `<input type="date">` gives a string like `"2026-12-06"`. Formik stores it as is. If your API needs a `Date` object or an ISO string, convert it in `onSubmit`. For Yup, `Yup.date()` can parse such strings during validation.

## 76: The submit button does nothing. What are common causes?

The most common causes are:

- Validation fails on a field that isn't on the screen, so no error is visible. Log `errors` to check.
- The button is not `type="submit"`, or it's outside the `<form>` element.
- A field is missing from `initialValues`, so it's never marked as touched and its error never shows.
- `onSubmit` throws an error that is swallowed, or `isSubmitting` is stuck at `true` because a sync `onSubmit` never called `setSubmitting(false)`.

## 77: A field has an error but it never shows on screen. Why?

Usually the field is not touched. This happens when the input has no `onBlur`, when the `name` doesn't match the key in values (for example `address.city` vs `city`), or when a custom component never calls `setTouched`. Check the `name` first, then check `touched` in React DevTools or by printing it.

## 78: What is FastField?

`<FastField>` is a version of `<Field>` that only re-renders when its own value, error or touched state changes. It also re-renders when `isSubmitting` changes, when the number of props passed to it changes, or when a custom `shouldUpdate` prop says so. It's meant for large forms where every keystroke re-rendering every input is too slow. It should only be used for fields that don't depend on other parts of the form state.

## 79: How does Formik compare to React Hook Form?

Formik uses controlled inputs and keeps all values in React state, so the whole form re-renders on every change. React Hook Form uses uncontrolled inputs and refs by default, so it re-renders much less and is usually faster for big forms. Formik's API is simple and easy to read, and many existing projects use it. React Hook Form gets more frequent updates, while Formik releases have been rare in recent years. For a new project many teams pick React Hook Form or TanStack Form, but Formik is still common in existing code.

## 80: How do you reuse one form for both create and edit?

Make the form a component that takes `initialValues` and an `onSubmit` prop. The create page passes empty values. The edit page loads the record first and passes its data.

```jsx
function ProductForm({ initialValues, onSubmit }) {
  return (
    <Formik
      initialValues={initialValues}
      validationSchema={productSchema}
      onSubmit={onSubmit}
    >
      <Form>
        <Field name="title" />
        <Field name="price" type="number" />
        <button type="submit">Save</button>
      </Form>
    </Formik>
  );
}

const emptyProduct = { title: "", price: "" };

<ProductForm initialValues={emptyProduct} onSubmit={createProduct} />;
<ProductForm initialValues={product} onSubmit={updateProduct} />;
```

# Advanced Questions (81-120)

## 81: How does Formik store form state internally?

In Formik 2, `useFormik` keeps `values`, `errors`, `touched`, `status`, `isSubmitting`, `isValidating` and `submitCount` in one `useReducer`. Each helper like `setFieldValue` dispatches an action to that reducer. Initial values, initial errors and the registered field-level validators are kept in refs. `<Formik>` calls `useFormik` and puts the result in a React context, which `Field`, `useField` and `useFormikContext` read.

## 82: Why does typing in one field re-render the whole form?

All form state lives in one reducer at the top, and the full Formik bag is passed down through one context. When any value changes, the context value changes, so every component that reads the context re-renders. That includes every `<Field>`, every `useField` component and every `<ErrorMessage>`. For small forms this is fine. For forms with hundreds of inputs it can make typing feel slow.

## 83: How does FastField avoid re-renders and when does it break?

`FastField` is a class component with `shouldComponentUpdate`. It compares only its own slice of `values`, `errors` and `touched`, plus `isSubmitting`, the number of props and an optional `shouldUpdate` function. If none of those changed, it skips the render.

It breaks when the field depends on other form state. For example, if a "state" select gets its options from `values.country`, a `FastField` won't see the country change and will show old options. Either use a normal `Field` there or pass a `shouldUpdate` function that also checks the other value.

```jsx
<FastField
  name="state"
  shouldUpdate={(next, prev) =>
    next.formik.values.country !== prev.formik.values.country ||
    next.formik.values.state !== prev.formik.values.state
  }
>
  {({ field }) => <StateSelect {...field} country={values.country} />}
</FastField>
```

## 84: How would you make a very large Formik form faster?

Some practical steps, roughly from easiest to hardest:

- Turn off `validateOnChange` and validate on blur and submit only.
- Use `FastField` for inputs that don't depend on other fields.
- Wrap heavy parts of the UI (tables, charts) in `React.memo` and pass them only the values they need, not the whole Formik bag.
- Split the page into several smaller Formik forms if the sections are saved separately.
- Virtualize long lists in `FieldArray` so only visible rows are rendered.
- Profile with the React DevTools Profiler before and after, so you know the change actually helped.

If none of this is enough, the form may need a library built around uncontrolled inputs or field subscriptions, like React Hook Form or TanStack Form.

## 85: Validation is slow because a large Yup schema runs on every keystroke. What can you do?

Formik runs the whole schema on each change, not just the field that changed. Options:

- Set `validateOnChange={false}` so validation runs on blur and submit.
- Move expensive rules (like server calls) to field-level validation on that one field.
- Cache or debounce the expensive part yourself, since Formik has no built-in debounce.
- Split the schema so each wizard step only validates its own fields.

## 86: How do you deal with race conditions in async validation?

If validation calls a server and the user keeps typing, an older slow request can finish after a newer one. A safer pattern is to cache results per value and cancel old requests with `AbortController`.

```js
const cache = new Map();
let controller;

export async function validateUsername(value) {
  if (!value) return "Required";
  if (cache.has(value)) return cache.get(value);

  controller?.abort();
  controller = new AbortController();
  try {
    const res = await fetch(
      `/api/username-taken?u=${encodeURIComponent(value)}`,
      {
        signal: controller.signal,
      },
    );
    const { taken } = await res.json();
    const error = taken ? "Username is taken" : undefined;
    cache.set(value, error);
    return error;
  } catch (err) {
    if (err.name === "AbortError") return undefined;
    throw err;
  }
}
```

Also check the value again on the server when the form is submitted, because client checks can always be skipped.

## 87: Walk through what happens when a Formik form is submitted.

1. `handleSubmit` calls `preventDefault` on the event and then `submitForm`.
2. Formik marks every field found in `initialValues` as touched, sets `isSubmitting` to `true` and increases `submitCount`.
3. It runs all validation: field-level, `validationSchema` and `validate`.
4. If there are errors, it sets `isSubmitting` back to `false` and stops. `onSubmit` is not called.
5. If there are no errors, it calls `onSubmit(values, helpers)`.
6. If `onSubmit` returns a promise, Formik sets `isSubmitting` to `false` when it settles. If not, you must do it yourself.

`submitForm()` returns a promise, so code that calls it can wait for the whole process.

## 88: Why might fields that aren't in initialValues behave strangely?

Formik decides which fields to touch on submit by walking `initialValues`. A field that's missing there won't be touched on submit, so its error won't show if you rely on `touched`. React may also warn about an input changing from uncontrolled to controlled, since its first value is `undefined`. Always list every field in `initialValues`, including nested objects and arrays.

## 89: How do getIn and setIn work, and what are their edge cases?

`getIn(obj, path)` and `setIn(obj, path, value)` are exported helpers that read and write nested values by a path like `"items.0.name"` or `"items[0].name"`. `setIn` copies only the objects along the path, so other parts keep the same reference.

Edge cases:

- If a part of the path is a number and the object there doesn't exist yet, `setIn` creates an array, not an object.
- Keys that contain dots can't be used as field names, because the dot is read as a path separator. Rename such keys before they reach Formik.

```js
import { getIn, setIn } from "formik";

const values = { items: [{ name: "Pen" }] };
getIn(values, "items.0.name"); // 'Pen'
setIn({}, "tags.0", "new"); // { tags: ['new'] }
```

## 90: Why can errors for an array field sometimes be a string instead of an array?

Errors mirror the values, but a rule on the array itself, like `Yup.array().min(1, 'Add at least one item')`, puts a single string at `errors.items`. Rules on the items put an array of objects there. So code like `errors.items[index].name` can crash or give wrong results. Check the type first.

```jsx
const itemsError = errors.items;
{
  typeof itemsError === "string" && <div>{itemsError}</div>;
}
{
  Array.isArray(itemsError) && itemsError[index]?.name && (
    <div>{itemsError[index].name}</div>
  );
}
```

## 91: What is a common bug with enableReinitialize?

If `initialValues` is a new object on every render and its contents change (for example it has `new Date()` or comes from a selector that builds a new object with different data), Formik keeps resetting the form, and the user loses what they typed. Formik compares deeply, so the same data in a new object is fine, but changing data is not. Build `initialValues` from stable data, for example with `useMemo`, and turn on `enableReinitialize` only when you really need to refresh the form from outside.

## 92: How do you react to a value change, since Formik has no onChange prop for the whole form?

Put a small component inside `<Formik>` that reads values with `useFormikContext` and runs an effect.

```jsx
function OnValuesChange({ onChange }) {
  const { values } = useFormikContext();
  useEffect(() => {
    onChange(values);
  }, [values, onChange]);
  return null;
}
```

Every value change creates a new `values` object, so the effect runs after each change. Make sure `onChange` is stable (wrap it in `useCallback`) and keep its work cheap.

## 93: How do you update one field when another changes without creating a loop?

Only set the second field when the first one actually changed, and only if the new value is different.

```jsx
function SyncSlug() {
  const { values, touched, setFieldValue } = useFormikContext();

  useEffect(() => {
    if (touched.slug) return;
    const slug = values.title.toLowerCase().trim().replace(/\s+/g, "-");
    if (slug !== values.slug) {
      setFieldValue("slug", slug, false);
    }
  }, [values.title, values.slug, touched.slug, setFieldValue]);

  return null;
}
```

Another option is a custom `onChange` on the first field that calls `setFieldValue` for both fields. That runs only on user input, which is often easier to reason about than an effect.

## 94: How do you set several fields at once?

Each `setFieldValue` call dispatches an update and can trigger validation. To change many fields together, call `setValues` once. In Formik 2.4 it also accepts a function that gets the previous values.

```js
setValues((prev) => ({
  ...prev,
  city: address.city,
  zip: address.zip,
  country: address.country,
}));
```

## 95: What does setFieldValue return and why does it matter?

In Formik 2.4, `setFieldValue` returns a promise. If it triggers validation, the promise resolves with the new errors. This lets you wait for validation after a programmatic change.

```js
const errors = await setFieldValue("email", "new@example.com", true);
if (!errors?.email) {
  await checkEmailOnServer();
}
```

The same goes for `setValues` and `setFieldTouched`.

## 96: How would you build a form from a JSON schema or config?

Keep a config array that describes the fields, generate `initialValues` and a Yup schema from it, and render inputs in a loop.

```jsx
const fields = [
  { name: "firstName", label: "First name", type: "text", required: true },
  { name: "age", label: "Age", type: "number", required: false },
];

const initialValues = Object.fromEntries(fields.map((f) => [f.name, ""]));

const schema = Yup.object(
  Object.fromEntries(
    fields.map((f) => {
      let rule = f.type === "number" ? Yup.number() : Yup.string();
      if (f.required) rule = rule.required(`${f.label} is required`);
      return [f.name, rule];
    }),
  ),
);

function DynamicForm({ onSubmit }) {
  return (
    <Formik
      initialValues={initialValues}
      validationSchema={schema}
      onSubmit={onSubmit}
    >
      <Form>
        {fields.map((f) => (
          <label key={f.name}>
            {f.label}
            <Field name={f.name} type={f.type} />
            <ErrorMessage name={f.name} component="div" />
          </label>
        ))}
        <button type="submit">Send</button>
      </Form>
    </Formik>
  );
}
```

If the config comes from a server, build the schema in `useMemo` so it isn't recreated on every render.

## 97: Can you use Zod instead of Yup?

Yes, through the `validate` prop. Run `safeParse` and turn each Zod issue into an error at its path. Formik's `setIn` makes this short.

```js
import { getIn, setIn } from "formik";
import { z } from "zod";

const schema = z.object({
  email: z.string().email("Invalid email"),
  age: z.coerce.number().min(18, "Must be 18 or older"),
});

export function zodValidate(values) {
  const result = schema.safeParse(values);
  if (result.success) return {};
  let errors = {};
  for (const issue of result.error.issues) {
    const path = issue.path.join(".");
    if (getIn(errors, path) === undefined) {
      errors = setIn(errors, path, issue.message);
    }
  }
  return errors;
}
```

There are also small community adapters, but the code above is easy to own and avoids an extra dependency.

## 98: What happens to values and validation when a field is hidden or unmounted?

Formik doesn't remove values when a field unmounts. The value stays in `values` and is sent on submit. Schema and `validate` rules still run on it, so a hidden required field can block submit with an error the user can't see. Field-level `validate` is different: it is unregistered when the field unmounts. Fix this by making the rule conditional with Yup's `when`, or by clearing the value with `setFieldValue` when you hide the field, or by removing hidden values in `onSubmit`.

## 99: What security points matter when using Formik?

- Client-side validation is for user experience only. Validate everything again on the server.
- Don't put secrets in `initialValues` or `status`. Form state is visible in React DevTools.
- Error messages are rendered as text by React, so they are escaped. Don't render server messages with `dangerouslySetInnerHTML`.
- Be careful when you persist drafts to `localStorage`: leave out passwords, card numbers and other sensitive fields.
- Don't build field names from untrusted input, since `setIn` writes to whatever path it is given.

## 100: How do you make a Formik form accessible?

Formik doesn't add any ARIA attributes, so you do it in your input components. Link labels to inputs, mark invalid fields and link them to their error text.

```jsx
function TextInput({ label, name, ...props }) {
  const [field, meta] = useField(name);
  const hasError = meta.touched && Boolean(meta.error);
  const errorId = `${name}-error`;

  return (
    <div>
      <label htmlFor={name}>{label}</label>
      <input
        id={name}
        {...field}
        {...props}
        aria-invalid={hasError}
        aria-describedby={hasError ? errorId : undefined}
      />
      {hasError && (
        <div id={errorId} role="alert">
          {meta.error}
        </div>
      )}
    </div>
  );
}
```

Also move focus to the first invalid field after a failed submit (see the next question).

## 101: How do you focus the first invalid field after a failed submit?

Formik has no built-in option for this. A small component can watch `submitCount` and focus the first input with an error.

```jsx
function FocusFirstError() {
  const { submitCount, isValid, errors } = useFormikContext();

  useEffect(() => {
    if (submitCount === 0 || isValid) return;
    const firstName = Object.keys(errors)[0];
    const el = document.querySelector(`[name="${firstName}"]`);
    el?.focus();
  }, [submitCount]);

  return null;
}
```

This works for flat forms. For nested values, flatten the errors object into paths first. The effect only runs when `submitCount` changes, so it won't steal focus while the user types.

## 102: The API returns errors as a list. How do you map them to Formik?

Many APIs return something like `[{ field: 'items[0].price', message: '...' }]`. Convert it with `setIn` and pass the result to `setErrors`. Formik's paths accept both `items.0.price` and `items[0].price`.

```js
import { setIn } from 'formik';

function toFormikErrors(apiErrors) {
  return apiErrors.reduce((acc, e) => setIn(acc, e.field, e.message), {});
}

onSubmit={async (values, { setErrors, setStatus }) => {
  const res = await fetch('/api/orders', { method: 'POST', body: JSON.stringify(values) });
  if (res.status === 422) {
    const body = await res.json();
    setErrors(toFormikErrors(body.errors));
    return;
  }
  if (!res.ok) setStatus({ error: 'Could not save the order' });
}}
```

Also mark those fields as touched if your UI only shows errors on touched fields. After submit they already are, since Formik touches all fields from `initialValues`.

## 103: Is disabling the button with isSubmitting enough to stop double submits?

Mostly, but not fully. `isSubmitting` is React state, so it updates after a render. A very fast double click or pressing Enter twice can start two submits before the button is disabled. If double submits are costly (payments, orders), also use a ref as a lock and an idempotency key on the server.

```jsx
const inFlight = useRef(false);

onSubmit={async (values) => {
  if (inFlight.current) return;
  inFlight.current = true;
  try {
    await api.placeOrder(values, { idempotencyKey: orderId });
  } finally {
    inFlight.current = false;
  }
}}
```

## 104: How do you handle a FieldArray with thousands of rows?

Rendering thousands of `Field` components that all re-render on each keystroke is slow. Options:

- Virtualize the list with a library like `react-window` or `@tanstack/react-virtual`, so only visible rows are mounted.
- Make each row a `React.memo` component that gets only its own item, error and touched data as props, and uses `FastField` inside.
- Validate on blur and submit only.
- For big data editing, consider editing rows in a modal with a small separate form, and keep the big list outside Formik.

## 105: Why is using the index as a key in a FieldArray a problem?

When you remove or move an item, React reuses DOM nodes by key. With index keys, the input that was at index 2 now shows the item that moved there, but things that are not in Formik state, like focus or a third-party input's internal state, stay with the old position. Give each item a stable id when you create it and use that as the key.

```jsx
push({ id: crypto.randomUUID(), name: "", qty: 1 });

{
  values.items.map((item, index) => <ItemRow key={item.id} index={index} />);
}
```

Strip the `id` in `onSubmit` if the API doesn't want it.

## 106: How do you split a large form into reusable sections?

Make each section a component that reads its fields with `useField` or `useFormikContext` and takes a name prefix. Then you can reuse one section for different parts of the values.

```jsx
function AddressFields({ prefix }) {
  return (
    <fieldset>
      <TextInput name={`${prefix}.street`} label="Street" />
      <TextInput name={`${prefix}.city`} label="City" />
    </fieldset>
  );
}

<AddressFields prefix="billingAddress" />
<AddressFields prefix="shippingAddress" />
```

Keep the matching Yup piece next to the component (for example `addressSchema`) and use it in the main schema for both prefixes.

## 107: Can you nest one Formik form inside another?

You can render a `<Formik>` inside another, and each one gets its own context, so `useFormikContext` reads the closest one. But you can't nest HTML `<form>` elements, so the inner form must not render `<Form>`. Submit it with `submitForm` from a button with `type="button"`. In most cases it's simpler to have one form with sections, or a separate form in a modal that writes its result into the parent with `setFieldValue`.

## 108: How do you save a draft of the form and restore it later?

Load the draft before creating the form and save changes with a debounced effect.

```jsx
const KEY = "signup-draft";

function PersistDraft() {
  const { values } = useFormikContext();
  useEffect(() => {
    const id = setTimeout(() => {
      const { password, ...safe } = values;
      localStorage.setItem(KEY, JSON.stringify(safe));
    }, 500);
    return () => clearTimeout(id);
  }, [values]);
  return null;
}

function SignupForm() {
  const [initialValues] = useState(() => ({
    ...emptyValues,
    ...JSON.parse(localStorage.getItem(KEY) ?? "{}"),
  }));

  return (
    <Formik
      initialValues={initialValues}
      onSubmit={async (values) => {
        await api.signUp(values);
        localStorage.removeItem(KEY);
      }}
    >
      <Form>
        {/* fields */}
        <PersistDraft />
      </Form>
    </Formik>
  );
}
```

Note that `initialValues` comes from the draft, so `dirty` compares to the draft, not to the empty form.

## 109: How do you use Formik in Next.js with the App Router?

Formik uses hooks and context, so it only runs in client components. Put `'use client'` at the top of the file that renders `<Formik>`. A server component can still load the initial data and pass it as props. In `onSubmit` you can call an API route or a server action like any async function.

```jsx
"use client";

import { Formik, Form, Field } from "formik";
import { updateProfile } from "./actions";

export function ProfileForm({ profile }) {
  return (
    <Formik
      initialValues={profile}
      onSubmit={(values) => updateProfile(values)}
    >
      <Form>
        <Field name="displayName" />
        <button type="submit">Save</button>
      </Form>
    </Formik>
  );
}
```

## 110: How does Formik fit with React 19 form actions?

React 19 added `<form action={fn}>`, `useActionState` and `useFormStatus`, which read data from `FormData` and work without JavaScript on the client when used with server actions. Formik doesn't use these. It keeps values in React state and submits through its own `onSubmit`. You can still call a server action from `onSubmit`, but you don't get progressive enhancement. For a simple form that posts to a server action, plain React 19 features may be enough. Formik makes more sense when you need rich client-side validation, field arrays and touched state.

## 111: Why do effects in Formik helper components run twice in development?

In React Strict Mode, React mounts components, unmounts them and mounts them again in development to find effects without proper cleanup. Helper components like auto-save or draft persistence will run their effect twice. That is expected. Make sure each effect cleans up its timers and listeners, and that running it twice doesn't send two requests.

## 112: Formik is not updated often. How would you decide whether to keep using it?

Things to check:

- Does it work with the React version you're moving to? Run your form tests and look at the open issues on GitHub for that version.
- Are there bugs you keep working around, or performance problems with big forms?
- How many forms do you have and how much custom code depends on Formik's API?
- What does the team already know?

If Formik works and the forms are small, keeping it is cheap. For new projects, or forms with performance problems, React Hook Form or TanStack Form are more active options. Moving can happen form by form, because both libraries can live in the same app.

## 113: How would you migrate a Formik form to React Hook Form?

Do it one form at a time:

1. Keep the same Yup schema and use `@hookform/resolvers/yup` with `useForm({ resolver: yupResolver(schema), defaultValues })`.
2. Replace `<Field>` with `register('name')` for native inputs, and `useField`-based components with `Controller` or `useController`.
3. Replace `FieldArray` with `useFieldArray`, which also gives each row a stable `id` for keys.
4. Replace `touched && error` checks with `formState.errors`, and `setFieldError` with `setError`.
5. Keep your existing tests that act like a user. If they pass without changes, the migration did not change behavior.

## 114: How do you test async validation and debounced logic?

Use fake timers for debounces and mock the network. With user-event you need to tell it about the fake timers.

```jsx
jest.useFakeTimers();
const user = userEvent.setup({ advanceTimers: jest.advanceTimersByTime });

test("shows taken username", async () => {
  server.use(
    http.get("/api/username-taken", () => HttpResponse.json({ taken: true })),
  );
  render(<SignupForm />);

  await user.type(screen.getByLabelText(/username/i), "john");
  await user.tab();

  expect(await screen.findByText(/username is taken/i)).toBeInTheDocument();
});
```

This example uses MSW to mock the request. Test the validation function on its own too, as a plain async function.

## 115: How would you wrap Formik to enforce team conventions?

Build a small wrapper component and a set of input components. The wrapper can set defaults (like `validateOnBlur` only), add helpers like `FocusFirstError`, and handle common server errors. The inputs handle labels, ARIA attributes and error display. Feature code then only declares fields and the schema.

```jsx
export function AppForm({ children, onSubmit, ...props }) {
  return (
    <Formik
      validateOnChange={false}
      onSubmit={async (values, helpers) => {
        try {
          await onSubmit(values, helpers);
        } catch (err) {
          if (err.fieldErrors) helpers.setErrors(err.fieldErrors);
          else helpers.setStatus({ error: "Something went wrong" });
        }
      }}
      {...props}
    >
      {(formik) => (
        <Form noValidate>
          {typeof children === "function" ? children(formik) : children}
          {formik.status?.error && (
            <div role="alert">{formik.status.error}</div>
          )}
          <FocusFirstError />
        </Form>
      )}
    </Formik>
  );
}
```

## 116: How are FormikErrors and FormikTouched typed for nested values?

`FormikErrors<Values>` maps each key to a string for primitive fields, to a nested `FormikErrors` for objects, and to `string | string[] | FormikErrors<Item>[]` for arrays. `FormikTouched<Values>` is similar but with booleans. This is why TypeScript makes you narrow array errors before reading `errors.items[0].name`, which matches the runtime problem in question 90.

```tsx
import { FormikErrors } from "formik";

type Values = { items: { name: string }[] };

function firstItemError(errors: FormikErrors<Values>) {
  const items = errors.items;
  if (Array.isArray(items)) {
    const first = items[0];
    return typeof first === "object" ? first?.name : first;
  }
  return items;
}
```

## 117: Why might a React.memo child still re-render in a Formik form?

If the child calls `useFormikContext`, `useField` or renders a `<Field>`, it re-renders on every context change no matter what `React.memo` says, because memo only checks props. Also, passing the whole Formik bag (or `values`) as a prop breaks memo, since those are new objects after each change. To get the benefit, read Formik state in a parent and pass only the small primitive values a child needs.

## 118: How does validateOnChange interact with setFieldValue and touched?

`setFieldValue` validates by default when `validateOnChange` is `true`, and `setFieldTouched` validates by default when `validateOnBlur` is `true`. Each also takes a last argument to override that. This matters when you set many fields from code: pass `false` to skip validation for all but the last call, or use `setValues` once, so you don't run the full schema many times in a row.

```js
await setFieldValue("street", address.street, false);
await setFieldValue("city", address.city, false);
await setFieldValue("zip", address.zip); // validates once here
```

## 119: Why isn't the form valid on first render even though fields are empty and required?

Formik doesn't run validation until something triggers it, so `errors` is `{}` at first and `isValid` is `true`. Ways to fix it:

- Use `validateOnMount`, which runs validation on mount.
- Pass `initialErrors` with known errors.
- Don't depend on `isValid` for the first state of the button, and show errors on submit instead.

Note that `validateOnMount` also runs again when `initialValues` change, and runs the full schema, so with heavy schemas it has a cost.

## 120: You need to build a checkout form with shipping, billing, a list of items and a coupon field. How would you design it with Formik?

A possible design:

- One `<Formik>` with `initialValues` shaped like the API payload: `shipping`, `billing`, `sameAsShipping`, `items` and `coupon`.
- One Yup schema built from smaller pieces. `addressSchema` is used for shipping, and for billing only `when` `sameAsShipping` is `false`.
- Reusable `<AddressFields prefix="..." />` sections built on `useField`.
- `FieldArray` for items, with stable ids as keys, `FastField` for quantity inputs, and `React.memo` rows.
- Coupon check as a field-level async validator, cached per code, since it's the only rule that calls the server.
- `validateOnChange={false}` to keep typing fast, plus `FocusFirstError` for failed submits.
- In `onSubmit`: copy shipping to billing when needed, call the API with an idempotency key, map 422 errors with `setIn` and `setErrors`, and use `setStatus` for payment failures.
- Tests with React Testing Library and MSW for the happy path, server errors and the coupon check.
