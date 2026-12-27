# Forms and Validation Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about forms and validation in front end development: 50 easy, 50 moderate and 50 advanced. It covers native HTML forms, the Constraint Validation API, controlled and uncontrolled inputs, schema validation with Zod, accessibility, async and server validation. The answers target modern browsers, React 19 and Zod 4, with code in JavaScript and HTML.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a form element in HTML and what does it do?](#1-what-is-a-form-element-in-html-and-what-does-it-do)
- [2: What do the action and method attributes on a form do?](#2-what-do-the-action-and-method-attributes-on-a-form-do)
- [3: Why does the name attribute matter on form controls?](#3-why-does-the-name-attribute-matter-on-form-controls)
- [4: How does the type attribute on an input change its behavior?](#4-how-does-the-type-attribute-on-an-input-change-its-behavior)
- [5: What does the required attribute do?](#5-what-does-the-required-attribute-do)
- [6: How do pattern, minlength and maxlength work on text inputs?](#6-how-do-pattern-minlength-and-maxlength-work-on-text-inputs)
- [7: What do min, max and step do on number and date inputs?](#7-what-do-min-max-and-step-do-on-number-and-date-inputs)
- [8: Why does the label element matter for forms?](#8-why-does-the-label-element-matter-for-forms)
- [9: What are fieldset and legend used for?](#9-what-are-fieldset-and-legend-used-for)
- [10: Why is placeholder text a poor replacement for a label?](#10-why-is-placeholder-text-a-poor-replacement-for-a-label)
- [11: What does the autocomplete attribute do and which values are useful?](#11-what-does-the-autocomplete-attribute-do-and-which-values-are-useful)
- [12: What does the inputmode attribute do?](#12-what-does-the-inputmode-attribute-do)
- [13: What is the default type of a button inside a form?](#13-what-is-the-default-type-of-a-button-inside-a-form)
- [14: How do you skip browser validation for one button or the whole form?](#14-how-do-you-skip-browser-validation-for-one-button-or-the-whole-form)
- [15: What happens when a user presses Enter in a text field?](#15-what-happens-when-a-user-presses-enter-in-a-text-field)
- [16: How do you read the values of a form with FormData?](#16-how-do-you-read-the-values-of-a-form-with-formdata)
- [17: How do you read multiple values for the same field name?](#17-how-do-you-read-multiple-values-for-the-same-field-name)
- [18: What is the difference between disabled and readonly for submission?](#18-what-is-the-difference-between-disabled-and-readonly-for-submission)
- [19: Why are unchecked checkboxes missing from the form data?](#19-why-are-unchecked-checkboxes-missing-from-the-form-data)
- [20: How do you stop a form from reloading the page on submit?](#20-how-do-you-stop-a-form-from-reloading-the-page-on-submit)
- [21: What is the submitter property on a submit event?](#21-what-is-the-submitter-property-on-a-submit-event)
- [22: How does requestSubmit differ from submit on a form?](#22-how-does-requestsubmit-differ-from-submit-on-a-form)
- [23: What is the datalist element used for?](#23-what-is-the-datalist-element-used-for)
- [24: How do file inputs work with forms?](#24-how-do-file-inputs-work-with-forms)
- [25: What does the form attribute on an input do?](#25-what-does-the-form-attribute-on-an-input-do)
- [26: What is the Constraint Validation API?](#26-what-is-the-constraint-validation-api)
- [27: What is the validity property on a form control?](#27-what-is-the-validity-property-on-a-form-control)
- [28: What is the difference between checkValidity and reportValidity?](#28-what-is-the-difference-between-checkvalidity-and-reportvalidity)
- [29: What is validationMessage?](#29-what-is-validationmessage)
- [30: How do you set a custom validation message?](#30-how-do-you-set-a-custom-validation-message)
- [31: When does the invalid event fire?](#31-when-does-the-invalid-event-fire)
- [32: What does the :invalid CSS pseudo-class match, and why is it a problem?](#32-what-does-the-invalid-css-pseudo-class-match-and-why-is-it-a-problem)
- [33: What is the :user-invalid pseudo-class?](#33-what-is-the-user-invalid-pseudo-class)
- [34: Which controls are excluded from constraint validation?](#34-which-controls-are-excluded-from-constraint-validation)
- [35: How do you move focus to the first invalid field after a failed submit?](#35-how-do-you-move-focus-to-the-first-invalid-field-after-a-failed-submit)
- [36: What does the novalidate attribute do?](#36-what-does-the-novalidate-attribute-do)
- [37: How can you validate a field when the user leaves it?](#37-how-can-you-validate-a-field-when-the-user-leaves-it)
- [38: What is the difference between client-side and server-side validation?](#38-what-is-the-difference-between-client-side-and-server-side-validation)
- [39: Why is client-side validation alone not enough?](#39-why-is-client-side-validation-alone-not-enough)
- [40: What is a controlled input in React?](#40-what-is-a-controlled-input-in-react)
- [41: What is an uncontrolled input in React?](#41-what-is-an-uncontrolled-input-in-react)
- [42: What is wrong with writing a regex to validate every email address?](#42-what-is-wrong-with-writing-a-regex-to-validate-every-email-address)
- [43: What does badInput mean on a validity object?](#43-what-does-badinput-mean-on-a-validity-object)
- [44: Why should you trim input values before validating them?](#44-why-should-you-trim-input-values-before-validating-them)
- [45: What is the difference between validation and sanitization?](#45-what-is-the-difference-between-validation-and-sanitization)
- [46: What does a 422 status code mean in a form API?](#46-what-does-a-422-status-code-mean-in-a-form-api)
- [47: What is the difference between field-level and form-level errors?](#47-what-is-the-difference-between-field-level-and-form-level-errors)
- [48: How should you mark required and optional fields?](#48-how-should-you-mark-required-and-optional-fields)
- [49: Why should you show a summary of errors at the top of a long form?](#49-why-should-you-show-a-summary-of-errors-at-the-top-of-a-long-form)
- [50: What are some good rules for writing error messages?](#50-what-are-some-good-rules-for-writing-error-messages)

### Moderate Questions (51-100)

- [51: How do you build a controlled form in React with useState?](#51-how-do-you-build-a-controlled-form-in-react-with-usestate)
- [52: What is the difference between one state object and one state per field?](#52-what-is-the-difference-between-one-state-object-and-one-state-per-field)
- [53: How does the action prop on a form work in React 19?](#53-how-does-the-action-prop-on-a-form-work-in-react-19)
- [54: What does useActionState do?](#54-what-does-useactionstate-do)
- [55: What does useFormStatus do and where must you call it?](#55-what-does-useformstatus-do-and-where-must-you-call-it)
- [56: How do you validate a form with Zod before sending it?](#56-how-do-you-validate-a-form-with-zod-before-sending-it)
- [57: What is Zod and why do teams use schema validation?](#57-what-is-zod-and-why-do-teams-use-schema-validation)
- [58: How do you get a TypeScript type from a Zod schema?](#58-how-do-you-get-a-typescript-type-from-a-zod-schema)
- [59: What is the difference between parse and safeParse?](#59-what-is-the-difference-between-parse-and-safeparse)
- [60: How do you turn Zod errors into a field-by-field error object?](#60-how-do-you-turn-zod-errors-into-a-field-by-field-error-object)
- [61: Why do number inputs need z.coerce in Zod?](#61-why-do-number-inputs-need-zcoerce-in-zod)
- [62: How do you check that two fields match in Zod?](#62-how-do-you-check-that-two-fields-match-in-zod)
- [63: What is z.email and how is it different from z.string().email?](#63-what-is-zemail-and-how-is-it-different-from-zstringemail)
- [64: How do you make a field optional, nullable or give it a default in Zod?](#64-how-do-you-make-a-field-optional-nullable-or-give-it-a-default-in-zod)
- [65: How do transforms work in Zod?](#65-how-do-transforms-work-in-zod)
- [66: What is a discriminated union and when does it help in forms?](#66-what-is-a-discriminated-union-and-when-does-it-help-in-forms)
- [67: How can you share one schema between the browser and the server?](#67-how-can-you-share-one-schema-between-the-browser-and-the-server)
- [68: How do you connect Zod errors to form fields in React?](#68-how-do-you-connect-zod-errors-to-form-fields-in-react)
- [69: How do you link an error message to its input for screen readers?](#69-how-do-you-link-an-error-message-to-its-input-for-screen-readers)
- [70: When should you set aria-invalid on an input?](#70-when-should-you-set-aria-invalid-on-an-input)
- [71: Should form error messages use role alert or a live region?](#71-should-form-error-messages-use-role-alert-or-a-live-region)
- [72: Why should focus move after a failed submit?](#72-why-should-focus-move-after-a-failed-submit)
- [73: How do you label a group of radio buttons accessibly?](#73-how-do-you-label-a-group-of-radio-buttons-accessibly)
- [74: What is aria-errormessage and why is aria-describedby used more often?](#74-what-is-aria-errormessage-and-why-is-aria-describedby-used-more-often)
- [75: Why should error states not rely on color alone?](#75-why-should-error-states-not-rely-on-color-alone)
- [76: What is async validation and when is it useful?](#76-what-is-async-validation-and-when-is-it-useful)
- [77: How do you debounce async validation?](#77-how-do-you-debounce-async-validation)
- [78: How do you cancel an outdated validation request?](#78-how-do-you-cancel-an-outdated-validation-request)
- [79: What is a race condition in async validation?](#79-what-is-a-race-condition-in-async-validation)
- [80: How do you handle a 409 conflict from the server during submit?](#80-how-do-you-handle-a-409-conflict-from-the-server-during-submit)
- [81: How do you show server errors on specific fields?](#81-how-do-you-show-server-errors-on-specific-fields)
- [82: What is React Hook Form and what does it do?](#82-what-is-react-hook-form-and-what-does-it-do)
- [83: Why do uncontrolled inputs give better performance in large forms?](#83-why-do-uncontrolled-inputs-give-better-performance-in-large-forms)
- [84: What is Formik and where does it fit today?](#84-what-is-formik-and-where-does-it-fit-today)
- [85: How do you validate a multi-step form?](#85-how-do-you-validate-a-multi-step-form)
- [86: How do you save form drafts so users do not lose input?](#86-how-do-you-save-form-drafts-so-users-do-not-lose-input)
- [87: What do the dirty and touched states mean?](#87-what-do-the-dirty-and-touched-states-mean)
- [88: How do you stop a form from being submitted twice?](#88-how-do-you-stop-a-form-from-being-submitted-twice)
- [89: How do you validate file uploads?](#89-how-do-you-validate-file-uploads)
- [90: What does the accept attribute on a file input do?](#90-what-does-the-accept-attribute-on-a-file-input-do)
- [91: How do you check that a start date comes before an end date?](#91-how-do-you-check-that-a-start-date-comes-before-an-end-date)
- [92: How should you validate phone numbers?](#92-how-should-you-validate-phone-numbers)
- [93: Why is a long email regex a bad idea?](#93-why-is-a-long-email-regex-a-bad-idea)
- [94: How do date inputs avoid time zone bugs?](#94-how-do-date-inputs-avoid-time-zone-bugs)
- [95: How do you write good password rules?](#95-how-do-you-write-good-password-rules)
- [96: Why should you allow pasting into password fields?](#96-why-should-you-allow-pasting-into-password-fields)
- [97: What are the autocomplete values for passwords?](#97-what-are-the-autocomplete-values-for-passwords)
- [98: How do you announce a success message after a form saves?](#98-how-do-you-announce-a-success-message-after-a-form-saves)
- [99: How do you test a form with Testing Library?](#99-how-do-you-test-a-form-with-testing-library)
- [100: What should a good form validation test cover?](#100-what-should-a-good-form-validation-test-cover)

### Advanced Questions (101-150)

- [101: How do you keep validation rules consistent across a large app?](#101-how-do-you-keep-validation-rules-consistent-across-a-large-app)
- [102: How do you keep a large form fast on every keystroke?](#102-how-do-you-keep-a-large-form-fast-on-every-keystroke)
- [103: How do you handle a form with hundreds of fields?](#103-how-do-you-handle-a-form-with-hundreds-of-fields)
- [104: How do you handle lists of fields that the user can add or remove?](#104-how-do-you-handle-lists-of-fields-that-the-user-can-add-or-remove)
- [105: How does a form post protect against cross-site request forgery?](#105-how-does-a-form-post-protect-against-cross-site-request-forgery)
- [106: Is user input in a form a cross-site scripting risk?](#106-is-user-input-in-a-form-a-cross-site-scripting-risk)
- [107: What is a mass assignment bug in form handling?](#107-what-is-a-mass-assignment-bug-in-form-handling)
- [108: How do you protect public forms from bots?](#108-how-do-you-protect-public-forms-from-bots)
- [109: How do you build a honeypot field?](#109-how-do-you-build-a-honeypot-field)
- [110: Why should you normalize Unicode text in form input?](#110-why-should-you-normalize-unicode-text-in-form-input)
- [111: How do you measure the length of a text field correctly?](#111-how-do-you-measure-the-length-of-a-text-field-correctly)
- [112: How do you handle numbers typed in different locales?](#112-how-do-you-handle-numbers-typed-in-different-locales)
- [113: How should you store money values in forms?](#113-how-should-you-store-money-values-in-forms)
- [114: Why is strict email validation risky for internationalized addresses?](#114-why-is-strict-email-validation-risky-for-internationalized-addresses)
- [115: How do you make a form submit safe to retry after a network error?](#115-how-do-you-make-a-form-submit-safe-to-retry-after-a-network-error)
- [116: What is optimistic UI in a form and how do you roll it back?](#116-what-is-optimistic-ui-in-a-form-and-how-do-you-roll-it-back)
- [117: How do you test form accessibility?](#117-how-do-you-test-form-accessibility)
- [118: How do you handle translated error messages?](#118-how-do-you-handle-translated-error-messages)
- [119: Why do autofill and password managers break some controlled inputs?](#119-why-do-autofill-and-password-managers-break-some-controlled-inputs)
- [120: How do you warn users about unsaved changes?](#120-how-do-you-warn-users-about-unsaved-changes)
- [121: What causes hydration problems in server-rendered forms?](#121-what-causes-hydration-problems-in-server-rendered-forms)
- [122: What is progressive enhancement for forms?](#122-what-is-progressive-enhancement-for-forms)
- [123: How should a server return validation errors in its response?](#123-how-should-a-server-return-validation-errors-in-its-response)
- [124: How do you prevent lost updates when two people edit the same record?](#124-how-do-you-prevent-lost-updates-when-two-people-edit-the-same-record)
- [125: A checkout form loses the user's input after a server error. What do you do?](#125-a-checkout-form-loses-the-users-input-after-a-server-error-what-do-you-do)
- [126: A signup form feels slow on mobile. How do you find the cause?](#126-a-signup-form-feels-slow-on-mobile-how-do-you-find-the-cause)
- [127: Screen reader users say errors are not announced. What do you check?](#127-screen-reader-users-say-errors-are-not-announced-what-do-you-check)
- [128: Why does the same pattern rule pass in one browser and fail in another?](#128-why-does-the-same-pattern-rule-pass-in-one-browser-and-fail-in-another)
- [129: How does a large Zod schema affect bundle size?](#129-how-does-a-large-zod-schema-affect-bundle-size)
- [130: A form submit goes through a proxy and some fields disappear. What do you check?](#130-a-form-submit-goes-through-a-proxy-and-some-fields-disappear-what-do-you-check)
- [131: How do you validate a credit card number?](#131-how-do-you-validate-a-credit-card-number)
- [132: How do you validate an IBAN?](#132-how-do-you-validate-an-iban)
- [133: How do you use address autocomplete from a third-party service safely?](#133-how-do-you-use-address-autocomplete-from-a-third-party-service-safely)
- [134: How do you check a file upload by its contents, not its name?](#134-how-do-you-check-a-file-upload-by-its-contents-not-its-name)
- [135: How do you validate a form with conditional fields?](#135-how-do-you-validate-a-form-with-conditional-fields)
- [136: How do you test validation rules with property-based testing?](#136-how-do-you-test-validation-rules-with-property-based-testing)
- [137: What changed when moving from Zod v3 to v4?](#137-what-changed-when-moving-from-zod-v3-to-v4)
- [138: What are the trade-offs between native browser validation and a JavaScript library?](#138-what-are-the-trade-offs-between-native-browser-validation-and-a-javascript-library)
- [139: When should you validate on each keystroke, on blur or on submit?](#139-when-should-you-validate-on-each-keystroke-on-blur-or-on-submit)
- [140: How do you make a custom combobox accessible?](#140-how-do-you-make-a-custom-combobox-accessible)
- [141: Should you use a native date input or a custom date picker?](#141-should-you-use-a-native-date-input-or-a-custom-date-picker)
- [142: How do you avoid leaking which accounts exist in a password reset form?](#142-how-do-you-avoid-leaking-which-accounts-exist-in-a-password-reset-form)
- [143: How do you show a rate limit error from the server?](#143-how-do-you-show-a-rate-limit-error-from-the-server)
- [144: What should you log about form submissions?](#144-what-should-you-log-about-form-submissions)
- [145: How do you validate a JSON API request compared with an HTML form post?](#145-how-do-you-validate-a-json-api-request-compared-with-an-html-form-post)
- [146: How do you generate forms from a JSON Schema or OpenAPI definition?](#146-how-do-you-generate-forms-from-a-json-schema-or-openapi-definition)
- [147: What is the difference between an empty string, undefined and null in forms?](#147-what-is-the-difference-between-an-empty-string-undefined-and-null-in-forms)
- [148: How should you store decimal numbers such as prices in forms?](#148-how-should-you-store-decimal-numbers-such-as-prices-in-forms)
- [149: Why should a form in a banking app treat validation as an audit issue?](#149-why-should-a-form-in-a-banking-app-treat-validation-as-an-audit-issue)
- [150: How would you design the validation for a large sign-up and onboarding flow?](#150-how-would-you-design-the-validation-for-a-large-sign-up-and-onboarding-flow)

---

# Easy Questions (1-50)

## 1: What is a form element in HTML and what does it do?

The `<form>` element groups input controls and sends their values to a server or handles them in JavaScript. When the user submits, the browser collects the values from every named control inside the form. Without a form, inputs still exist, but nothing bundles them together for submission.

## 2: What do the action and method attributes on a form do?

The `action` attribute sets the URL the form data goes to. If you leave it out, the form submits to the current page. The `method` attribute sets the HTTP method. `GET` puts the data in the query string and is fine for search filters. `POST` sends the data in the request body and is the right choice for anything that changes data or carries sensitive values.

```html
<form action="/signup" method="post">
  <!-- controls go here -->
</form>
```

## 3: Why does the name attribute matter on form controls?

A control without a `name` is left out of the submitted data. Browsers build the payload from `name` and `value` pairs, so a field with no name never reaches the server. The `id` attribute is for linking a label or for CSS and JavaScript lookups, and it does not affect submission.

## 4: How does the type attribute on an input change its behavior?

The `type` tells the browser what kind of data to expect. `email`, `url` and `tel` bring up the right mobile keyboard and get basic checks from the browser. `number`, `date` and `range` give built-in pickers or steppers and validate their format. Using the right type gives you free validation and better input help without any JavaScript.

## 5: What does the required attribute do?

`required` tells the browser the field must have a value before the form can submit. The browser shows its own message and blocks submission if the field is empty. It also sets the `:required` pseudo-class, so you can style required fields in CSS. It only works on controls that can be validated, such as `input`, `select` and `textarea`.

## 6: How do pattern, minlength and maxlength work on text inputs?

`minlength` and `maxlength` limit the number of characters the user can type, and the browser checks them during validation. `pattern` takes a regular expression that the whole value must match. Keep the pattern simple and always write a title or a custom message, because the default browser text does not explain what the pattern expects.

```html
<input
  name="username"
  minlength="3"
  maxlength="20"
  pattern="[a-z0-9_]+"
  title="Use 3 to 20 lowercase letters, numbers or underscores"
  required
/>
```

## 7: What do min, max and step do on number and date inputs?

`min` and `max` set the lowest and highest allowed values. `step` sets the allowed increments starting from `min`, or from 0 if `min` is missing. For a price with cents you would use `step="0.01"`. The browser marks values outside these limits as invalid and the form will not submit until they are fixed.

## 8: Why does the label element matter for forms?

A label gives the input its accessible name, which screen readers announce when the input gets focus. Connect them with `for` matching the input's `id`, or wrap the input inside the label. Clicking the label also moves focus to the input, which makes the target bigger. A missing label is one of the most common accessibility problems in forms.

```html
<label for="email">Email address</label>
<input id="email" name="email" type="email" autocomplete="email" />
```

## 9: What are fieldset and legend used for?

A `fieldset` groups related controls, such as a set of radio buttons or a shipping address block. The `legend` gives the group a name that screen readers read before each control inside it. Without the legend, a radio button labelled "Home" does not say what it is a choice for.

## 10: Why is placeholder text a poor replacement for a label?

Placeholder text disappears once the user types, so people lose the hint while they fill in the field. Many placeholders also fail the contrast check, and some screen readers skip them. Always use a visible label, and keep the placeholder for an example format like "name@example.com" if you use one at all.

## 11: What does the autocomplete attribute do and which values are useful?

`autocomplete` tells the browser and password managers what the field holds, so they can fill it in. Useful values include `name`, `email`, `tel`, `street-address`, `postal-code`, `one-time-code` for SMS codes, `current-password` for login and `new-password` for sign-up or password change. Correct values save users time and reduce errors.

## 12: What does the inputmode attribute do?

`inputmode` picks the on-screen keyboard on mobile devices without changing the value type. For example, `inputmode="numeric"` shows a number pad for a PIN or card number, and `inputmode="decimal"` shows a keypad with a decimal point. Use it when you want a text field, such as a card number with spaces, but still want the right keyboard.

## 13: What is the default type of a button inside a form?

A `<button>` inside a form has the type `submit` by default, so clicking it submits the form. If a button should only run JavaScript, such as opening a dialog or adding a row, set `type="button"`. Otherwise it submits the form by accident, which is a common bug in forms with extra buttons.

## 14: How do you skip browser validation for one button or the whole form?

Add `novalidate` to the `<form>` element to turn off the browser's built-in checks for the whole form. To skip checks for one button, add `formnovalidate` to that button. A common case is a "Save draft" button that should submit even when required fields are empty.

```html
<form novalidate>
  <input name="title" required />
  <button type="submit">Publish</button>
  <button type="submit" formnovalidate name="intent" value="draft">
    Save draft
  </button>
</form>
```

## 15: What happens when a user presses Enter in a text field?

Pressing Enter in a text input submits the form, which is called implicit submission. The browser uses the first submit button in the form as the default. If the form has no submit button, implicit submission only happens when it has a single text-like input. Keep a real submit button in the form so the behavior is predictable.

## 16: How do you read the values of a form with FormData?

`new FormData(form)` reads all named controls and returns their current values as key and value pairs. It handles text, selects, checkboxes, radio buttons and files for you. Use `Object.fromEntries` if you need a plain object, but be aware that repeated names will overwrite each other.

```js
const form = document.querySelector("#signup");
form.addEventListener("submit", (event) => {
  event.preventDefault();
  const data = Object.fromEntries(new FormData(form));
  console.log(data.email);
});
```

## 17: How do you read multiple values for the same field name?

Repeated names, such as several checkboxes that share `name="interest"`, produce several entries. `FormData.getAll('interest')` returns them as an array. `Object.fromEntries` would keep only the last one, so use `getAll` for any field that can have more than one value.

## 18: What is the difference between disabled and readonly for submission?

A `disabled` control is skipped during submission and cannot be focused. A `readonly` control can be focused and its value is still submitted, but the user cannot change it. Use `readonly` for a value the user should see and send, and `disabled` only when the value should not be sent at all.

## 19: Why are unchecked checkboxes missing from the form data?

The browser only includes a checkbox or radio button in the submitted data when it is checked. An unchecked box produces no entry at all, so the server cannot tell "unchecked" from "field not sent". Many developers add a hidden input with the same name and value `false` before the checkbox to make the value always present.

```html
<input type="hidden" name="newsletter" value="false" />
<input type="checkbox" name="newsletter" value="true" />
```

## 20: How do you stop a form from reloading the page on submit?

Call `event.preventDefault()` in the submit event handler. The browser then skips its default action, which is sending a full page request. You then handle the data with `fetch` or your own code. Forget this call and the page reloads, which is one of the first things to check when a JavaScript form seems to do nothing.

## 21: What is the submitter property on a submit event?

The `SubmitEvent` has a `submitter` property that points to the button that triggered the submit. It helps when one form has several buttons, such as "Save" and "Delete", and you want different behavior for each. Check `event.submitter?.name` or `event.submitter?.value` to branch on the button.

## 22: How does requestSubmit differ from submit on a form?

`form.submit()` sends the form right away and skips validation and the submit event. `form.requestSubmit()` behaves like a user clicking a submit button, so it runs constraint validation and fires the submit event first. Use `requestSubmit` when you want the same checks and handlers a user click would trigger.

## 23: What is the datalist element used for?

A `datalist` gives an `input` a list of suggested values. The browser shows the suggestions as the user types, and the user can still enter anything else. Connect them with the input's `list` attribute matching the datalist's `id`. It is a simple way to offer autocomplete for things like country names, though it does not force the user to pick from the list.

## 24: How do file inputs work with forms?

A file input sends the selected files as `File` objects in the form data. A plain HTML form with a file field needs `enctype="multipart/form-data"`, or a `FormData` object when you use `fetch`. The `accept` attribute limits which file types the picker shows, but it is only a hint, so check the type again on the server.

## 25: What does the form attribute on an input do?

The `form` attribute on a control points to a form by its `id`, even when the control sits outside the `<form>` element in the markup. This lets you place a submit button in a page header or footer and still submit the main form. It is useful for layouts where the form tag cannot wrap every control.

```html
<form id="profile"><input name="name" /></form>
<button type="submit" form="profile">Save</button>
```

## 26: What is the Constraint Validation API?

It is a set of browser features that let you check and report form errors with standard APIs. Each form control has properties such as `validity`, `validationMessage` and `willValidate`, and methods such as `checkValidity()` and `reportValidity()`. The browser runs these checks on the same rules that HTML attributes like `required` and `pattern` set up.

## 27: What is the validity property on a form control?

`input.validity` is a `ValidityState` object with boolean flags. The main flags are `valueMissing`, `typeMismatch`, `patternMismatch`, `tooShort`, `tooLong`, `rangeUnderflow`, `rangeOverflow`, `stepMismatch`, `badInput` and `customError`. The `valid` flag is true only when all the others are false. You can read these to show a message that matches the actual problem.

```js
const input = document.querySelector("#email");
if (input.validity.typeMismatch) {
  console.log("That does not look like an email address");
}
```

## 28: What is the difference between checkValidity and reportValidity?

Both check the control or form and return `true` or `false`. `checkValidity()` only returns the result. `reportValidity()` also shows the browser's error bubble on the first invalid field and fires `invalid` events. Use `reportValidity()` when you want the user to see the problem, and `checkValidity()` when you only need to know the answer.

## 29: What is validationMessage?

`validationMessage` holds the text the browser would show for the current validation error, in the user's language. It is an empty string when the control is valid. You can use it in your own error display, but its wording is not fully under your control, so many teams write their own messages with the `validity` flags instead.

## 30: How do you set a custom validation message?

Call `input.setCustomValidity('message')` to mark the field invalid with your own text. Pass an empty string to mark it valid again. You must clear the custom message when the value is fixed, or the field stays invalid forever. A common pattern is to call `setCustomValidity` inside an `input` event listener.

```js
const password = document.querySelector("#password");
const confirm = document.querySelector("#confirm");

function checkMatch() {
  confirm.setCustomValidity(
    confirm.value === password.value ? "" : "Passwords do not match",
  );
}
confirm.addEventListener("input", checkMatch);
```

## 31: When does the invalid event fire?

The `invalid` event fires on a control when its validation fails during a `checkValidity()`, `reportValidity()` or a form submit attempt. It does not fire on every keystroke. The event does not bubble, so attach the listener to the control or use the capture phase on the form. It is useful for custom styling or error tracking.

## 32: What does the :invalid CSS pseudo-class match, and why is it a problem?

`:invalid` matches any control that fails validation, including fields that are empty and have not been touched. This means a fresh form with required fields shows red borders before the user has typed anything. That is annoying for users, which is why newer selectors and JavaScript timing are used to delay the error styling.

```css
input:invalid {
  border-color: #b00020;
}
```

## 33: What is the :user-invalid pseudo-class?

`:user-invalid` matches a control that is invalid and has been interacted with by the user, such as by typing into it and leaving it. It avoids showing errors before the user has done anything. It has been broadly available in browsers since late 2023, so you can use it directly, but keep a fallback style for older browsers.

```css
input:user-invalid {
  border-color: #b00020;
}
input:user-valid {
  border-color: #137333;
}
```

## 34: Which controls are excluded from constraint validation?

A control has `willValidate` set to `false` when it is disabled, read only, inside a disabled fieldset, or a button that does not submit. Those controls are skipped, so their `required` attributes have no effect. Keep this in mind when you disable a field in JavaScript, because the form may then submit with an empty value.

## 35: How do you move focus to the first invalid field after a failed submit?

Browsers focus the first invalid control on a native submit, but custom submit handlers need to do it manually. Find the first invalid element with `form.querySelector(':invalid')` or with your own list of errors, then call `focus()` on it. This helps keyboard and screen reader users find the problem without searching the whole form.

```js
form.addEventListener("submit", (event) => {
  if (!form.checkValidity()) {
    event.preventDefault();
    form.querySelector(":invalid").focus();
  }
});
```

## 36: What does the novalidate attribute do?

`novalidate` on a form tells the browser to skip its built-in checks during submission. The form still fires its `submit` event, so your own code must check the data. Teams often set it when they use a validation library and want one set of error messages, which means you must do the checking yourself.

## 37: How can you validate a field when the user leaves it?

Listen for the `blur` or `change` event on the control, then call `reportValidity()` or your own check. Using `focusout` also works because it bubbles, so one listener on the form handles all the fields. Validating on blur gives feedback earlier than submit, but avoid showing errors while the user is still typing.

## 38: What is the difference between client-side and server-side validation?

Client-side validation runs in the browser and gives fast feedback without a network round trip. Server-side validation runs on your server, where the rules are enforced and data is stored. Client-side checks improve the user experience, and server-side checks protect your data. You need both.

## 39: Why is client-side validation alone not enough?

Anyone can send a request to your API without using your form, by using curl, a script or browser developer tools. They can also disable JavaScript or edit the HTML. The server must check every rule again, because the browser checks can be removed or bypassed. Treat client checks as a convenience only.

## 40: What is a controlled input in React?

A controlled input has its value stored in React state. You pass `value` and an `onChange` handler, so React decides what the input shows. Every change goes through your state, which makes it easy to validate, format or reset the value. The trade-off is that every keystroke can trigger a re-render.

```jsx
function EmailField() {
  const [email, setEmail] = useState("");
  return <input value={email} onChange={(e) => setEmail(e.target.value)} />;
}
```

## 41: What is an uncontrolled input in React?

An uncontrolled input keeps its value in the DOM, not in React state. You read the value when you need it, usually with a ref or with `FormData` on submit. Uncontrolled inputs cause fewer re-renders, which is useful for large forms, but you lose the ability to update the value directly from state.

```jsx
function SearchForm() {
  const inputRef = useRef(null);
  function handleSubmit(event) {
    event.preventDefault();
    console.log(inputRef.current.value);
  }
  return (
    <form onSubmit={handleSubmit}>
      <input ref={inputRef} name="q" />
    </form>
  );
}
```

## 42: What is wrong with writing a regex to validate every email address?

Email addresses are defined by complex standards, and many valid ones look odd, such as those with plus signs or quoted local parts. A regex that rejects valid addresses causes real users to be blocked. A simple check for the basic `name@domain` shape is enough for the form, and the real test is sending a confirmation email.

## 43: What does badInput mean on a validity object?

`badInput` is true when the browser could not convert what the user typed into the control's value type. For example, typing letters into a `type="number"` input in some browsers gives `badInput` and an empty `value`. Show a message that tells the user the value must be a number, because the `value` property will look empty.

## 44: Why should you trim input values before validating them?

Users often paste values with leading or trailing spaces, such as an email with a space after it. If you check the raw value, a required field with only spaces may pass or a valid email may fail. Trim strings before checking, and store the trimmed value so the database stays clean.

```js
const email = String(formData.get("email") ?? "").trim();
```

## 45: What is the difference between validation and sanitization?

Validation checks whether the input meets the rules and rejects it if it does not. Sanitization changes the input to make it safe or consistent, such as stripping whitespace or removing HTML tags. Validate first, then sanitize only where the rules allow it. Sanitizing HTML is a specialized job, and a library designed for it is safer than custom code.

## 46: What does a 422 status code mean in a form API?

HTTP `422 Unprocessable Content` means the request is well formed, but the data fails the server's rules. Many APIs return 400 for malformed requests and 422 for validation failures. Pair the status with a response body that lists each field and its problem, so the frontend can show errors next to the right inputs.

## 47: What is the difference between field-level and form-level errors?

A field-level error belongs to one input, such as "Email is required" under the email field. A form-level error applies to the whole form, such as "Your session expired" or a generic "Something went wrong". Keep both in your error model so each message appears in the right place.

## 48: How should you mark required and optional fields?

Many teams mark only the optional fields with "(optional)" if most fields are required, or mark required fields with an asterisk and a note explaining the asterisk. Either way, use the same rule across the form. Do not rely on color or an asterisk alone, because screen readers may not announce it.

## 49: Why should you show a summary of errors at the top of a long form?

A summary lets users see every problem at once instead of finding them one at a time. Each item in the summary should link to its field, so keyboard users can jump straight there. Place the summary near the submit button or at the top of the form, and move focus to it after a failed submit.

## 50: What are some good rules for writing error messages?

Say what went wrong and how to fix it, in plain language. "Enter a date after March 1" is better than "Invalid date". Avoid blaming the user and avoid technical codes. Keep the same wording for the same problem across the app, and make sure the message is linked to its field so screen readers announce it.

# Moderate Questions (51-100)

## 51: How do you build a controlled form in React with useState?

Keep one piece of state per field, or one object for the whole form, and update it in each `onChange`. Use the state values in the `value` props and in the submit handler. This gives you full control over every field, but for large forms the amount of state code grows quickly, so many teams switch to a form library later.

```jsx
const [form, setForm] = useState({ name: "", email: "" });

function handleChange(event) {
  const { name, value } = event.target;
  setForm((prev) => ({ ...prev, [name]: value }));
}
```

## 52: What is the difference between one state object and one state per field?

A single object is tidy when fields are updated together, and it works with the `name` attribute in `onChange`. Separate state values are simpler to read and avoid unneeded re-renders in large forms when only one field changes. Either works. Pick one approach and keep it consistent across the codebase.

## 53: How does the action prop on a form work in React 19?

React 19 lets you pass a function to a `<form>` element's `action` prop. React calls it with a `FormData` object when the form submits, and it handles the default page reload for you. The function can be async, which makes it a good fit for sending data to a server. Form actions also reset uncontrolled inputs after a successful submit.

```jsx
async function signup(formData) {
  const email = formData.get("email");
  await fetch("/api/signup", {
    method: "POST",
    body: JSON.stringify({ email }),
  });
}

export function SignupForm() {
  return (
    <form action={signup}>
      <input name="email" type="email" required />
      <button type="submit">Sign up</button>
    </form>
  );
}
```

## 54: What does useActionState do?

`useActionState` connects an action function to state. It returns the current state, a wrapped action to pass to the form, and an `isPending` flag. The action receives the previous state and the form data, and its return value becomes the new state. It suits forms that show server errors, because the errors come back as state.

```jsx
import { useActionState } from "react";

async function createUser(prevState, formData) {
  const email = formData.get("email");
  if (!email.includes("@")) {
    return { error: "Enter a valid email" };
  }
  return { error: null };
}

export function CreateUserForm() {
  const [state, formAction, isPending] = useActionState(createUser, {
    error: null,
  });
  return (
    <form action={formAction}>
      <input name="email" />
      {state.error && <p role="alert">{state.error}</p>}
      <button disabled={isPending}>Create</button>
    </form>
  );
}
```

## 55: What does useFormStatus do and where must you call it?

`useFormStatus` reads the status of the nearest parent form, including whether it is pending and what data it is sending. It must be called in a component that is rendered inside the `<form>`, not in the component that renders the form itself. It is handy for a submit button that disables itself while the form submits.

## 56: How do you validate a form with Zod before sending it?

Define a schema that describes the valid shape of the data, then call `safeParse` on the input. If the result has `success: false`, show the errors. If it has `success: true`, send `result.data`, which contains the parsed and typed values. Keep the rules in the schema, so the form code does not repeat them.

```js
import { z } from "zod";

const signupSchema = z.object({
  email: z.email(),
  password: z.string().min(12),
});

const result = signupSchema.safeParse({
  email: "ana@example.com",
  password: "correct horse battery",
});
if (!result.success) {
  console.log(result.error.issues);
}
```

## 57: What is Zod and why do teams use schema validation?

Zod is a TypeScript-first library for defining schemas and checking data against them at runtime. A single schema can give you runtime checks and TypeScript types, so the rules and the types never drift apart. Schemas also work on the server, which lets the same rules guard both sides of a request.

## 58: How do you get a TypeScript type from a Zod schema?

Use `z.infer<typeof schema>` to get the output type of a schema, which is the type of the parsed data. Use `z.input` when you need the type of the data before parsing, such as a form's raw values with strings where numbers will be. This keeps your form and API types tied to one definition.

```ts
import { z } from "zod";

const userSchema = z.object({
  name: z.string(),
  age: z.coerce.number().int().min(18),
});

type User = z.infer<typeof userSchema>;
type UserInput = z.input<typeof userSchema>;
```

## 59: What is the difference between parse and safeParse?

`parse` returns the parsed value on success and throws a `ZodError` on failure. `safeParse` never throws. It returns an object with `success` set to true or false, plus either `data` or `error`. Use `safeParse` in form code, where a failed check is normal and should not break the flow.

## 60: How do you turn Zod errors into a field-by-field error object?

Loop over `error.issues`. Each issue has a `path` array, such as `['address', 'zip']`, and a `message`. Join the path to make a key, and store the first message for each key. This map is what you pass to your form inputs and to the error summary.

```js
function toFieldErrors(error) {
  const fieldErrors = {};
  for (const issue of error.issues) {
    const key = issue.path.join(".");
    if (!fieldErrors[key]) {
      fieldErrors[key] = issue.message;
    }
  }
  return fieldErrors;
}
```

## 61: Why do number inputs need z.coerce in Zod?

Form values from `FormData` and from `input.value` are always strings. A schema of `z.number()` rejects `"42"`, so the form fails even though the user typed a number. `z.coerce.number()` converts the string to a number before the checks run. Be careful with empty strings, because `Number('')` is `0`, so add a check for empty input if it matters.

## 62: How do you check that two fields match in Zod?

Use `.refine` on the object schema, and set `path` so the error appears on the right field. The check receives the whole parsed object, so you can compare fields. For more than one rule, `superRefine` lets you add several issues at once.

```js
const passwordForm = z
  .object({
    password: z.string().min(12),
    confirm: z.string(),
  })
  .refine((data) => data.password === data.confirm, {
    message: "Passwords do not match",
    path: ["confirm"],
  });
```

## 63: What is z.email and how is it different from z.string().email?

In Zod v4, string formats such as email, URL and UUID are top-level functions, so you write `z.email()`. The older `z.string().email()` still appears in many codebases, and v4 keeps it only as a deprecated form. Use the top-level function in new code, and check the Zod docs for the exact version your project uses.

## 64: How do you make a field optional, nullable or give it a default in Zod?

`.optional()` lets the key be missing or `undefined`. `.nullable()` allows `null`. `.default(value)` fills in a value when the input is `undefined`. For forms, an empty text box usually sends `''`, so you often need `.optional()` combined with a transform that turns empty strings into `undefined`.

## 65: How do transforms work in Zod?

`.transform` runs a function after the value passes the checks and changes the output. For example, you can trim a string or convert a date string into a `Date` object. The output type changes, so `z.infer` returns the transformed type, while `z.input` still describes the raw input.

```js
const contactSchema = z.object({
  email: z
    .string()
    .trim()
    .transform((value) => value.toLowerCase()),
});
```

## 66: What is a discriminated union and when does it help in forms?

A discriminated union is a set of object shapes that share a field, such as `type`, which tells them apart. Forms with different modes, such as a personal or a business account, can use one schema for each mode. Zod checks only the matching shape, so the error messages stay specific to that mode.

```js
const accountSchema = z.discriminatedUnion("type", [
  z.object({ type: z.literal("personal"), name: z.string() }),
  z.object({
    type: z.literal("business"),
    companyName: z.string(),
    taxId: z.string(),
  }),
]);
```

## 67: How can you share one schema between the browser and the server?

Put the schema in a module that both your frontend and backend import. It runs the same rules in both places, so the user sees the same errors the server would produce. Make sure the module does not import server-only code, and watch the bundle size of the schema on the client.

## 68: How do you connect Zod errors to form fields in React?

Run `safeParse` in the submit handler, convert the issues to a field error object, and store that object in state. Each input reads its own error and displays it. Clear the error for a field when its value changes, so stale messages do not stay on screen.

## 69: How do you link an error message to its input for screen readers?

Give the error element an `id`, then add `aria-describedby` with that id to the input. Screen readers then read the error after the label when the input gets focus. Only add the attribute while an error is shown, or point it to an element that is always in the DOM and changes its text.

```jsx
<label htmlFor="email">Email</label>
<input id="email" aria-invalid={Boolean(errors.email)}
  aria-describedby={errors.email ? 'email-error' : undefined} />
{errors.email && <p id="email-error">{errors.email}</p>}
```

## 70: When should you set aria-invalid on an input?

Set `aria-invalid="true"` on an input when its current value fails validation, and remove it once the value is valid. It tells assistive technology that the field has an error. Set it only when the error is visible, so the state matches what the user sees.

## 71: Should form error messages use role alert or a live region?

If an error appears after a user action, such as a failed submit, `role="alert"` announces it immediately. Use it for the summary or for a message that appears once. Do not use it on every field, because repeated alerts can overwhelm users. Use `role="status"` for less urgent updates, such as "Saved".

## 72: Why should focus move after a failed submit?

Without a focus change, a keyboard or screen reader user may not know the form failed. Moving focus to the error summary or the first invalid field makes the problem clear. Make the summary focusable with `tabIndex={-1}`, then call `.focus()` on it after the errors are set.

## 73: How do you label a group of radio buttons accessibly?

Wrap the radio buttons in a `fieldset` and give it a `legend` with the question, such as "Delivery method". Each radio still needs its own label. Screen readers then read the question before each option, so the user knows what the choice is for.

```html
<fieldset>
  <legend>Delivery method</legend>
  <label><input type="radio" name="delivery" value="post" /> Post</label>
  <label><input type="radio" name="delivery" value="pickup" /> Pickup</label>
</fieldset>
```

## 74: What is aria-errormessage and why is aria-describedby used more often?

`aria-errormessage` points to the element that holds the error text, which seems more exact. Its support in screen readers is less consistent than `aria-describedby`. Most teams use `aria-describedby` for the error text and `aria-invalid` for the state, because that pair works widely.

## 75: Why should error states not rely on color alone?

Users with color blindness may not see a red border, and some users have monochrome screens. WCAG asks that information is not conveyed by color alone, and that errors are identified in text. Pair the red border with an icon and a clear text message next to the field.

## 76: What is async validation and when is it useful?

Async validation checks a value against a source that takes time to answer, such as a server. Typical examples are checking whether a username is taken or whether a discount code is valid. The check runs in the background while the user keeps working, and the field shows a pending state until the answer comes back.

## 77: How do you debounce async validation?

Wait until the user pauses typing before you send the request. A debounce timer resets on every keystroke and runs the check only after a short delay, such as 300 ms. This cuts down on requests and avoids showing errors for partial input.

```js
function debounce(fn, delay) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), delay);
  };
}

const checkUsername = debounce(async (value) => {
  const res = await fetch(`/api/usernames/${encodeURIComponent(value)}`);
  // update the field state with the result
}, 300);
```

## 78: How do you cancel an outdated validation request?

Create an `AbortController` for each request and abort the previous one before starting a new request. Pass the signal to `fetch`. The aborted request rejects with an `AbortError`, which you should ignore. This stops old requests from using bandwidth and from changing the UI later.

```js
let controller;

async function validateUsername(value) {
  controller?.abort();
  controller = new AbortController();
  const res = await fetch(`/api/usernames/${encodeURIComponent(value)}`, {
    signal: controller.signal,
  });
  return res.json();
}
```

## 79: What is a race condition in async validation?

A race happens when an older request finishes after a newer one and overwrites the result. The user then sees an error for a value they already changed. Abort old requests, or compare the value in the response with the current value before you update the UI.

## 80: How do you handle a 409 conflict from the server during submit?

A 409 usually means the data changed, such as a duplicate key or a record another user edited. Show a message that explains what conflicted and what the user can do, and keep their input so they do not lose work. If the conflict is on a unique field, attach the error to that field.

## 81: How do you show server errors on specific fields?

Return a body that maps field names to messages, then set those errors in your form state. In React Hook Form, `setError('email', { message })` does this. Clear the server error when the user edits that field, since the old error no longer matches the value.

## 82: What is React Hook Form and what does it do?

React Hook Form is a popular library for forms in React. It keeps values mostly uncontrolled, registers inputs with `register`, and runs validation through `handleSubmit`. It supports schema resolvers, so you can use Zod for the rules. It re-renders less than a fully controlled form, which helps with large forms.

```jsx
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";

const {
  register,
  handleSubmit,
  formState: { errors },
} = useForm({
  resolver: zodResolver(signupSchema),
});

<form onSubmit={handleSubmit(onValid)}>
  <input {...register("email")} />
  {errors.email && <p>{errors.email.message}</p>}
</form>;
```

## 83: Why do uncontrolled inputs give better performance in large forms?

A controlled input re-renders the component each time its value changes. Uncontrolled inputs leave the value in the DOM, so typing does not trigger React work for every key press. Libraries use this to subscribe each field separately, so only the changed field and its error update.

## 84: What is Formik and where does it fit today?

Formik is an older form library for React that uses controlled state and a context-based API. Many existing codebases still use it, so you may need to read it in an interview. For new projects, many teams choose React Hook Form, the built-in React 19 form actions, or a lighter approach, depending on the app.

## 85: How do you validate a multi-step form?

Give each step its own schema and validate only that step before moving on. Combine the schemas at the end for the final submit. Keep the data for all steps in one place, so the user can go back without losing values, and check the full schema again on the server.

```js
const steps = [personalSchema, addressSchema, paymentSchema];
const finalSchema = personalSchema.merge(addressSchema).merge(paymentSchema);
```

## 86: How do you save form drafts so users do not lose input?

Save the values to `localStorage` or to the server on a debounce, and load them when the form opens. Clear the draft after a successful submit. Do not store passwords, card numbers or other sensitive data in `localStorage`, because any script on the page can read it.

## 87: What do the dirty and touched states mean?

`dirty` means the value has changed from its starting value. `touched` means the user has focused the field and left it at least once. Many form libraries use these two states to decide when to show errors. For example, show an error only when a field is touched and invalid.

## 88: How do you stop a form from being submitted twice?

Disable the submit button while the request is in flight, and ignore submit events while a request is pending. React 19 gives you `isPending` from `useActionState` or `useFormStatus`, which covers this. On the server, an idempotency key helps when the request is retried after a network error.

## 89: How do you validate file uploads?

Check the file size and MIME type in the browser for a quick message, and use the `accept` attribute to limit the picker. Repeat all checks on the server, because the browser's values can be faked. Also limit the number of files and set a maximum size on the server or proxy so large uploads cannot fill your disk.

```js
const file = formData.get("avatar");
if (file.size > 5 * 1024 * 1024) {
  return { error: "Image must be 5 MB or less" };
}
if (!["image/png", "image/jpeg"].includes(file.type)) {
  return { error: "Use a PNG or JPEG image" };
}
```

## 90: What does the accept attribute on a file input do?

`accept` tells the file picker which file types to show, such as `image/*` or `.pdf`. It is a hint for the user, not a security check, because users can often choose "All files" in the picker. Always check the real file type on the server, for example by reading the file's first bytes.

## 91: How do you check that a start date comes before an end date?

Add a cross-field rule in your schema with `refine`, and set `path` to the end date field. Compare the two values as dates, and skip the check if either field is empty so the required checks report that instead. Use the same comparison on the server.

```js
const bookingSchema = z
  .object({ start: z.string(), end: z.string() })
  .refine((d) => !d.start || !d.end || d.end >= d.start, {
    message: "End date must be on or after the start date",
    path: ["end"],
  });
```

## 92: How should you validate phone numbers?

Phone formats differ across countries, so a single regex is rarely right. Accept common characters like spaces, dashes and a leading plus, then strip them and check the digit count. For strict checks, use a library such as libphonenumber, which knows each country's rules. The best test is sending a code by SMS.

## 93: Why is a long email regex a bad idea?

A complex regex is hard to read, and it can reject valid addresses or cause slow matching on crafted input. The standard for email syntax is very broad. Check the shape with a simple rule, then confirm ownership by sending a link or code to the address.

## 94: How do date inputs avoid time zone bugs?

A `type="date"` input gives a value in `YYYY-MM-DD` form with no time and no zone. Send that string as-is for a calendar date like a birthday. Converting it with `new Date('2026-12-09')` can shift the day in some time zones, because the string is read as UTC. Use the Temporal API or a date library when you need real date math.

## 95: How do you write good password rules?

Current guidance from NIST favors length over complicated character rules, such as a minimum of 8 characters with a check against known breached passwords. Avoid forced password changes on a schedule. Show a strength meter if it helps, but do not block a password just because a meter gives it a low score.

## 96: Why should you allow pasting into password fields?

Users who rely on password managers paste generated passwords, and blocking paste makes them type long random strings by hand, which leads to weaker passwords or lockouts. Blocking paste does not improve security. Let the `paste` event work and use the `autocomplete` values for the password fields.

## 97: What are the autocomplete values for passwords?

Use `current-password` for the login password field, so password managers fill in the saved password. Use `new-password` for sign-up and password change fields, so managers offer to generate a strong one. For a one-time code, use `one-time-code`, which lets some phones suggest the SMS code above the keyboard.

## 98: How do you announce a success message after a form saves?

Show a short message in a region with `role="status"` so screen readers read it without moving focus. Keep the message short, such as "Profile saved". For a full page change, you can move focus to the heading of the new page instead, because the screen reader reads from the focused element.

## 99: How do you test a form with Testing Library?

Query inputs by their label, type with `userEvent`, click the submit button, and check the text on the screen. This tests the form the way a user sees it and checks that labels are linked correctly. Avoid test IDs for form fields when a label query works, because the query also checks accessibility.

```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

test("shows an error for a bad email", async () => {
  const user = userEvent.setup();
  render(<SignupForm />);
  await user.type(screen.getByLabelText(/email/i), "not-an-email");
  await user.click(screen.getByRole("button", { name: /sign up/i }));
  expect(await screen.findByText(/valid email/i)).toBeInTheDocument();
});
```

## 100: What should a good form validation test cover?

Test the happy path, each validation rule, the error messages, the error links to the fields, and what happens on a server error. Also test that the submit button is disabled while a request is pending, and that the form resets or keeps input correctly after an error. Schema tests can run without rendering, which makes them fast.

# Advanced Questions (101-150)

## 101: How do you keep validation rules consistent across a large app?

Store each form's schema in one shared module, export the types, and import them in both the UI and the API layer. Put error message text in one place too, so the same problem reads the same way everywhere. Review schema changes like API changes, since a stricter rule can break clients that already send data.

## 102: How do you keep a large form fast on every keystroke?

Keep inputs uncontrolled or subscribe each field to its own state, so typing does not re-render the whole form. Run cheap checks on change and expensive checks, such as async calls, only on blur or submit. Memoize field components that do not depend on the changed value.

## 103: How do you handle a form with hundreds of fields?

Split it into sections or pages and validate each section separately. Render only the visible sections when that is possible, and load heavy widgets lazily. Keep the complete schema for the final submit, and report the first section that has errors so the user can jump to it.

## 104: How do you handle lists of fields that the user can add or remove?

Use a field array API, such as `useFieldArray` in React Hook Form, or keep an array in state with a stable `id` for each item. Never use the array index as the React key when items can be reordered or removed, because the wrong input can keep its old value and error. Validate the array in the schema with `z.array`, and add item-level rules inside it.

## 105: How does a form post protect against cross-site request forgery?

A malicious site can make a browser submit a form to your site using the user's cookies. Defenses include a CSRF token that the server puts in the form and checks on submit, `SameSite` cookies, and checking the `Origin` or `Referer` header. Modern frameworks often include one of these by default, so check your setup instead of assuming.

## 106: Is user input in a form a cross-site scripting risk?

Yes, if you put it into the page without escaping. React escapes text by default, so `{value}` is safe. The risk comes from `dangerouslySetInnerHTML`, string concatenation into HTML, or unsafe URLs in `href`. Validate URLs with an allowlist of schemes, such as `https:`, before you render them as links.

## 107: What is a mass assignment bug in form handling?

It happens when the server copies every submitted field into a database record, so a user can send extra fields such as `isAdmin: true`. Pick the allowed fields explicitly, or parse the body with a strict schema that rejects unknown keys. In Zod, use `.strict()` on the object to reject extra keys.

## 108: How do you protect public forms from bots?

Combine rate limits per IP and per account, a honeypot field, and a CAPTCHA or proof-of-work check for risky actions. Rate limits work on the server, so they hold up when JavaScript is off. Track failures so you can tighten rules when a form is under attack.

## 109: How do you build a honeypot field?

Add an input that real users never see, hide it from assistive technology and keyboard focus, and reject submissions where it has a value. Bots tend to fill every field. Name the field in a way that looks real, such as "website", but do not rely on it alone, because smarter bots skip hidden fields.

```html
<div style="position:absolute; left:-10000px" aria-hidden="true">
  <label
    >Leave this empty <input name="website" tabindex="-1" autocomplete="off"
  /></label>
</div>
```

```js
if (formData.get("website")) {
  return { status: 204 }; // pretend success, do not store anything
}
```

## 110: Why should you normalize Unicode text in form input?

The same visible text can be stored as different byte sequences, such as a letter with an accent built from two code points or one. Duplicate checks then miss matches, and lookups fail. Normalize strings with `value.normalize('NFC')` before you compare or store them.

## 111: How do you measure the length of a text field correctly?

`String.prototype.length` counts UTF-16 code units, so an emoji can count as 2 or more. Count user-visible characters with `Intl.Segmenter` using the `grapheme` granularity. Use the same counting method on the client and the server, or a limit will pass in one place and fail in the other.

```js
const segmenter = new Intl.Segmenter("en", { granularity: "grapheme" });
const count = [...segmenter.segment(value)].length;
```

## 112: How do you handle numbers typed in different locales?

Users in some countries write `1.234,56` while others write `1,234.56`. A `type="number"` input expects a dot as the decimal separator and returns an empty value for the comma form. For locale-aware input, use `type="text"` with `inputmode="decimal"`, then parse with rules for the user's locale, and format output with `Intl.NumberFormat`.

## 113: How should you store money values in forms?

Do not store money as a floating point number, because values like 0.1 + 0.2 are not exact. Convert the input to an integer count of cents or the smallest currency unit, then do math on integers. Use `step="0.01"` on the input for a better browser check, and round on the server with the same rule.

## 114: Why is strict email validation risky for internationalized addresses?

Email addresses can include Unicode in the domain and sometimes in the local part, and some valid addresses use characters that simple patterns reject. A strict regex may block real customers. Accept the broad shape, normalize the domain to its ASCII form when you need it, and confirm the address by email.

## 115: How do you make a form submit safe to retry after a network error?

Generate an idempotency key on the client when the form loads, send it with the request, and store the result on the server under that key. If the same key comes again, return the saved result instead of creating a second record. Without this, a retry after a timeout can create duplicate orders.

```js
const idempotencyKey = crypto.randomUUID();

await fetch("/api/orders", {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    "Idempotency-Key": idempotencyKey,
  },
  body: JSON.stringify(order),
});
```

## 116: What is optimistic UI in a form and how do you roll it back?

Optimistic UI shows the saved state right away, before the server confirms it. If the server rejects the change, you restore the previous value and show the error. This makes the app feel fast, but it only works for changes that rarely fail. Keep a copy of the old state so the rollback is exact.

## 117: How do you test form accessibility?

Run an automated tool such as axe-core in your test suite to catch missing labels, bad ARIA and contrast problems. Then test by hand with a keyboard only, and with a screen reader like VoiceOver or NVDA. Automated tools find about a third of accessibility problems, so manual checks are still needed.

## 118: How do you handle translated error messages?

Use message keys in your schema, such as `auth.email.invalid`, and translate the keys in the UI layer. The server can return keys instead of text, so each client shows the right language. Avoid building sentences by joining translated fragments, because word order differs between languages.

## 119: Why do autofill and password managers break some controlled inputs?

Browsers can set an input's value directly, without firing the React `onChange` event that updates state. The screen shows a value that the state does not know about, and the form submits the wrong data. Read the values from `FormData` on submit or listen for `input` and `change` events to sync the state.

## 120: How do you warn users about unsaved changes?

Track whether the form is dirty and add a `beforeunload` listener while it is. Set `event.preventDefault()` in that listener to trigger the browser's leave-page prompt. For in-app navigation, block the route change with your router's API, and remove the listener when the form is saved or clean.

```js
function onBeforeUnload(event) {
  event.preventDefault();
}
window.addEventListener("beforeunload", onBeforeUnload);
// remove it when the form is clean or saved
window.removeEventListener("beforeunload", onBeforeUnload);
```

## 121: What causes hydration problems in server-rendered forms?

Hydration fails when the HTML from the server does not match what the client renders on its first pass. Form values from `localStorage`, dates or random IDs are common causes. Set the initial value from the server data, and load browser-only values in an effect after the first render.

## 122: What is progressive enhancement for forms?

Build the form so it works with plain HTML and a server, then add JavaScript for better feedback. A form with a real `action`, `method` and `name` attributes still submits when scripts are slow or blocked. Framework server actions and form actions follow this idea by working before the client code loads.

## 123: How should a server return validation errors in its response?

Use one consistent shape, such as a status code, a top-level message, and a map of field names to messages. A simple shape looks like this:

```json
{
  "message": "Please fix the highlighted fields",
  "fieldErrors": {
    "email": "Enter a valid email address",
    "password": "Use at least 12 characters"
  }
}
```

Keep the field names the same as the request field names, so the client can map them without guessing.

## 124: How do you prevent lost updates when two people edit the same record?

Use optimistic locking. Send a version number or an `ETag` with the update, and the server accepts it only when the version still matches, using `If-Match` in HTTP. If it does not match, return `412 Precondition Failed` or `409 Conflict`, and show the user the latest data to merge.

## 125: A checkout form loses the user's input after a server error. What do you do?

Keep the form state in the client when the request fails, and do not reset it on error. Show the server message next to the right field or in the summary. Make sure the sensitive card fields are not reused in the wrong way, and send the minimal data the server needs. Log the error with an ID the user can quote to support.

## 126: A signup form feels slow on mobile. How do you find the cause?

Check the network waterfall first, because a validation script or a slow async check on every keystroke is a common cause. Measure the time from the submit click to the response, and look for large JavaScript bundles on the form page. Then profile input handling, since re-rendering a big controlled form can make typing lag on low-end phones.

## 127: Screen reader users say errors are not announced. What do you check?

Confirm that each input has a label, that `aria-invalid` is set when the error shows, and that `aria-describedby` points to the error text. Check that the error element is in the DOM when the error appears, because a live region added with the error text is often skipped. Add focus management on submit so the user lands on the problem.

## 128: Why does the same pattern rule pass in one browser and fail in another?

Browsers have differed on how the `pattern` attribute treats special characters, and newer browsers compile it with the `v` flag. Some escape sequences that worked before are now errors, and a few characters need escaping in a different way. Keep patterns simple, test them in each target browser, and check the rule again on the server with a regex that you control.

## 129: How does a large Zod schema affect bundle size?

Each schema adds code to the client bundle, and deeply nested schemas with many refinements add more. Zod v4 is smaller than v3, but large schemas still count. For admin-only or rarely used forms, load the form and its schema lazily with a dynamic import, so users who never open the form do not pay for it.

## 130: A form submit goes through a proxy and some fields disappear. What do you check?

Check that every field has a `name`, that the fields are not `disabled` (which removes them from the submit), and that the content type matches what the server expects. Some proxies drop empty values or reject multipart bodies above a size limit. Log the raw body on the server to see what actually arrived.

## 131: How do you validate a credit card number?

Check the digit count and format in the browser, then run the Luhn algorithm, which catches most typos. Luhn does not prove the card is real, so use a payment provider's tokenization for the real check. Never store raw card numbers yourself, because that brings in PCI compliance work.

```js
function passesLuhn(digits) {
  let sum = 0;
  let double = false;
  for (let i = digits.length - 1; i >= 0; i--) {
    let d = Number(digits[i]);
    if (double) {
      d *= 2;
      if (d > 9) d -= 9;
    }
    sum += d;
    double = !double;
  }
  return sum % 10 === 0;
}
```

## 132: How do you validate an IBAN?

Remove spaces, check the country code and length format, move the first four characters to the end, and convert letters to numbers where A is 10 and Z is 35. The resulting number must have a remainder of 1 when divided by 97. Use `BigInt` because the number is too long for a normal JavaScript number.

```js
function isValidIban(input) {
  const iban = input.replace(/\s+/g, "").toUpperCase();
  if (!/^[A-Z]{2}\d{2}[A-Z0-9]{11,30}$/.test(iban)) return false;
  const rearranged = iban.slice(4) + iban.slice(0, 4);
  const numeric = [...rearranged]
    .map((ch) => (/[A-Z]/.test(ch) ? String(ch.charCodeAt(0) - 55) : ch))
    .join("");
  return BigInt(numeric) % 97n === 1n;
}
```

## 133: How do you use address autocomplete from a third-party service safely?

Treat the suggestions as a convenience and keep manual entry available when the service fails or returns nothing. Store the address the user confirmed, not the raw suggestion, and validate it on the server. Watch the usage limits and the terms of the service, and do not send sensitive form data to a service you have not approved.

## 134: How do you check a file upload by its contents, not its name?

File names and MIME types come from the client and can be faked. Read the first bytes, called magic bytes, on the server and compare them with known signatures, such as `89 50 4E 47` for PNG. For images, also decode the file with an image library to make sure it is valid and to strip metadata.

## 135: How do you validate a form with conditional fields?

Use a discriminated union or a schema that changes with the other values. Clear the values of fields that are hidden, so stale data does not reach the server. In React Hook Form, unregister hidden fields when they unmount, or set `shouldUnregister` on the form.

## 136: How do you test validation rules with property-based testing?

Property-based tests generate many random inputs and check that a rule holds for all of them. With `fast-check`, you can assert that a trimmed name never has leading spaces, or that a valid schema output always parses again. This catches edge cases that hand-written examples miss, such as empty strings, Unicode and very long values.

```js
import fc from "fast-check";

test("trimmed names contain no leading spaces", () => {
  fc.assert(
    fc.property(fc.string(), (raw) => {
      const name = raw.trim();
      return name === name.trimStart();
    }),
  );
});
```

## 137: What changed when moving from Zod v3 to v4?

Several string formats moved to top-level functions, such as `z.email()`, and error handling APIs changed. Some helper methods were renamed or deprecated, so check the migration guide before upgrading. Test your error messages after upgrading, because the default messages and the shape of the issues can differ.

## 138: What are the trade-offs between native browser validation and a JavaScript library?

Native validation is free, works without JavaScript, and is accessible by default, but its messages are hard to style and translate. A library gives full control over messages, cross-field rules and async checks, but adds code and must be kept in sync with the server. Many teams use native attributes for the basics and a schema for the business rules.

## 139: When should you validate on each keystroke, on blur or on submit?

Validate on submit for the first pass, since users expect a check when they finish. Validate on blur for fields where errors are easy to fix right away, such as an email. Validate on change only after a field has an error, so the error clears as soon as it is fixed. This pattern is often described as reward early, punish late.

## 140: How do you make a custom combobox accessible?

Follow the ARIA combobox pattern, with a text input that has `role="combobox"`, a list popup with `role="listbox"`, and `aria-expanded`, `aria-activedescendant` and arrow key support. Test the whole flow with a keyboard and a screen reader. A native `select` or `datalist` is simpler and should be preferred when they meet the need.

## 141: Should you use a native date input or a custom date picker?

Native `type="date"` inputs are accessible, work on mobile, and need no extra code, but their look and their first day of the week depend on the browser and locale. A custom picker gives full design control but must handle keyboard use, focus, screen readers and typed input. Many apps use the native input unless the design requires a custom one.

## 142: How do you avoid leaking which accounts exist in a password reset form?

Return the same message whether or not the email matches an account, such as "If that address is registered, we sent a link". Keep the response time similar for both cases, because a faster response for missing accounts can leak the same information. Rate limit the form to stop attackers from testing many addresses.

## 143: How do you show a rate limit error from the server?

A `429 Too Many Requests` response may include a `Retry-After` header with the wait time in seconds or as a date. Show the user how long to wait, and disable the submit button until then. Do not retry automatically in a tight loop, because that makes the rate limit worse.

## 144: What should you log about form submissions?

Log the event, the form name, the result and an error code, along with a request ID. Do not log passwords, card numbers, tokens or full personal data. Mask or hash the values you need for debugging, and set retention limits, because logs often outlive the data they describe.

## 145: How do you validate a JSON API request compared with an HTML form post?

Check the `Content-Type` header first, then parse the body with a schema. HTML form posts arrive as `application/x-www-form-urlencoded` or `multipart/form-data`, where every value is a string. JSON can carry numbers, booleans and nested objects, so the schema must match the real JSON types, and numeric strings may need coercion.

## 146: How do you generate forms from a JSON Schema or OpenAPI definition?

Schema-driven forms read field types, rules and labels from one definition, which keeps the API, docs and UI in sync. The trade-off is that generated forms look generic and are harder to customize for complex layouts or cross-field logic. Use generated forms for admin tools and internal screens, and hand-build the public ones.

## 147: What is the difference between an empty string, undefined and null in forms?

An empty text box usually sends `''`, a missing field is `undefined` in the parsed object, and `null` is an explicit "no value". Your database and API should use one meaning for "no value", so queries and updates behave the same way. Normalize these values on the server, and decide whether an empty string should clear a stored value or leave it alone.

## 148: How should you store decimal numbers such as prices in forms?

Keep prices as integers in the smallest unit, such as cents, in the database and in the API. Accept the user's input as text, parse it with a locale-aware rule, then convert to integer cents. This avoids rounding errors and makes totals exact.

## 149: Why should a form in a banking app treat validation as an audit issue?

Banking rules often come from regulations, so each rule must be traceable and tested. Log the decisions for sensitive actions, keep the same rules on the client and server, and version the schemas so you can show what rules applied at a given time. Avoid silently changing a rule, because a stricter or looser check can break compliance.

## 150: How would you design the validation for a large sign-up and onboarding flow?

Start with a shared schema for each step and one for the full submission, stored in a common module. Validate natively for the basics, then add cross-field and async checks with clear messages linked to each field. Save drafts, handle conflicts and retries with idempotency keys, and test the rules with unit tests, browser tests and accessibility checks. Measure where users drop off, and change the rules only when the data shows a real problem.
