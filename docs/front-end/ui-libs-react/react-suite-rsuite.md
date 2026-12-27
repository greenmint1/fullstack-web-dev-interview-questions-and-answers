# React Suite (RSuite) Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 interview questions about RSuite: 50 easy, 50 moderate and 50 advanced. The answers target RSuite 6.3.1 (`rsuite` on npm) with React 18 or later. Where a v5 API still shows up in real projects, the answer says it is legacy and gives the v6 replacement.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is RSuite?](#1-what-is-rsuite)
- [2: What are the main differences between RSuite v5 and v6?](#2-what-are-the-main-differences-between-rsuite-v5-and-v6)
- [3: Which React versions does RSuite 6 support?](#3-which-react-versions-does-rsuite-6-support)
- [4: How do you install RSuite v6?](#4-how-do-you-install-rsuite-v6)
- [5: Which stylesheet does RSuite v6 use?](#5-which-stylesheet-does-rsuite-v6-use)
- [6: Why did RSuite move from Less to SCSS?](#6-why-did-rsuite-move-from-less-to-scss)
- [7: How do you change the primary color in v6?](#7-how-do-you-change-the-primary-color-in-v6)
- [8: What is --rs-primary-500?](#8-what-is---rs-primary-500)
- [9: How do you wrap an app with CustomProvider?](#9-how-do-you-wrap-an-app-with-customprovider)
- [10: What values does the theme prop of CustomProvider accept?](#10-what-values-does-the-theme-prop-of-customprovider-accept)
- [11: How do you set the locale for RSuite components?](#11-how-do-you-set-the-locale-for-rsuite-components)
- [12: What is the difference between appearance and color on Button?](#12-what-is-the-difference-between-appearance-and-color-on-button)
- [13: How do you show a loading state on a Button?](#13-how-do-you-show-a-loading-state-on-a-button)
- [14: What does autoLoading do on Button?](#14-what-does-autoloading-do-on-button)
- [15: How do you make a controlled Input?](#15-how-do-you-make-a-controlled-input)
- [16: How do Checkbox and CheckboxGroup work together?](#16-how-do-checkbox-and-checkboxgroup-work-together)
- [17: How do RadioGroup and Radio work?](#17-how-do-radiogroup-and-radio-work)
- [18: What is the Toggle component for?](#18-what-is-the-toggle-component-for)
- [19: What is the main job of the Form component?](#19-what-is-the-main-job-of-the-form-component)
- [20: What is Form.Control used for?](#20-what-is-formcontrol-used-for)
- [21: What is Form.Label used for?](#21-what-is-formlabel-used-for)
- [22: What does Form.ErrorMessage do?](#22-what-does-formerrormessage-do)
- [23: What does Form.Stack do?](#23-what-does-formstack-do)
- [24: What replaced Form.HelpText and Form.ControlLabel?](#24-what-replaced-formhelptext-and-formcontrollabel)
- [25: How do you open and close a Modal?](#25-how-do-you-open-and-close-a-modal)
- [26: What is toaster.push used for?](#26-what-is-toasterpush-used-for)
- [27: What is the Message component?](#27-what-is-the-message-component)
- [28: What is the Notification component?](#28-what-is-the-notification-component)
- [29: What are Row and Col in RSuite v6?](#29-what-are-row-and-col-in-rsuite-v6)
- [30: How do you write responsive Col spans in v6?](#30-how-do-you-write-responsive-col-spans-in-v6)
- [31: What is Container for?](#31-what-is-container-for)
- [32: What is the Stack component?](#32-what-is-the-stack-component)
- [33: What is Box in RSuite?](#33-what-is-box-in-rsuite)
- [34: What is the difference between Grid and FlexboxGrid?](#34-what-is-the-difference-between-grid-and-flexboxgrid)
- [35: What is the Table component?](#35-what-is-the-table-component)
- [36: What is Table.Column used for?](#36-what-is-tablecolumn-used-for)
- [37: What are Table.HeaderCell and Table.Cell?](#37-what-are-tableheadercell-and-tablecell)
- [38: What is the Pagination component for?](#38-what-is-the-pagination-component-for)
- [39: What is DatePicker used for?](#39-what-is-datepicker-used-for)
- [40: What value does DateRangePicker use?](#40-what-value-does-daterangepicker-use)
- [41: What is SelectPicker for?](#41-what-is-selectpicker-for)
- [42: What is the family of pickers in RSuite?](#42-what-is-the-family-of-pickers-in-rsuite)
- [43: What is the Avatar component?](#43-what-is-the-avatar-component)
- [44: What is the Tag component?](#44-what-is-the-tag-component)
- [45: What is the Loader component?](#45-what-is-the-loader-component)
- [46: What is the Placeholder component?](#46-what-is-the-placeholder-component)
- [47: What is the Tabs component?](#47-what-is-the-tabs-component)
- [48: What is the Nav component?](#48-what-is-the-nav-component)
- [49: What is the Dropdown component?](#49-what-is-the-dropdown-component)
- [50: What is the Sidenav component?](#50-what-is-the-sidenav-component)

### Moderate Questions (51-100)

- [51: How do you validate a Form with a Schema model?](#51-how-do-you-validate-a-form-with-a-schema-model)
- [52: Which rules does a StringType schema offer?](#52-which-rules-does-a-stringtype-schema-offer)
- [53: What does the checkTrigger prop do?](#53-what-does-the-checktrigger-prop-do)
- [54: How do formError and onCheck relate?](#54-how-do-formerror-and-oncheck-relate)
- [55: When does onSubmit run?](#55-when-does-onsubmit-run)
- [56: How do you use a third-party validator such as Yup or Zod with Form?](#56-how-do-you-use-a-third-party-validator-such-as-yup-or-zod-with-form)
- [57: What is a resolver's async warning about?](#57-what-is-a-resolvers-async-warning-about)
- [58: What does Form.ErrorSummary do?](#58-what-does-formerrorsummary-do)
- [59: How do you attach a DatePicker to a form field?](#59-how-do-you-attach-a-datepicker-to-a-form-field)
- [60: What do readOnly, plaintext and disabled do on Form?](#60-what-do-readonly-plaintext-and-disabled-do-on-form)
- [61: How do you lay out a form horizontally?](#61-how-do-you-lay-out-a-form-horizontally)
- [62: How do nested field values work in Form?](#62-how-do-nested-field-values-work-in-form)
- [63: How do you control the text format of a DatePicker?](#63-how-do-you-control-the-text-format-of-a-datepicker)
- [64: How do you disable some dates in a DatePicker?](#64-how-do-you-disable-some-dates-in-a-datepicker)
- [65: What are limitStartYear and limitEndYear for?](#65-what-are-limitstartyear-and-limitendyear-for)
- [66: How do you add quick ranges to a DateRangePicker?](#66-how-do-you-add-quick-ranges-to-a-daterangepicker)
- [67: What is the difference between DatePicker and DateInput?](#67-what-is-the-difference-between-datepicker-and-dateinput)
- [68: How do you show a time picker with meridian?](#68-how-do-you-show-a-time-picker-with-meridian)
- [69: What does the responsive prop do on pickers?](#69-what-does-the-responsive-prop-do-on-pickers)
- [70: Which picker props were renamed in v6?](#70-which-picker-props-were-renamed-in-v6)
- [71: How do CheckPicker and TagPicker store their values?](#71-how-do-checkpicker-and-tagpicker-store-their-values)
- [72: How do you make a SelectPicker searchable and clearable?](#72-how-do-you-make-a-selectpicker-searchable-and-clearable)
- [73: How do you control sorting in Table?](#73-how-do-you-control-sorting-in-table)
- [74: What is the difference between height and autoHeight on Table?](#74-what-is-the-difference-between-height-and-autoheight-on-table)
- [75: How do width, flexGrow and resizable work on Table.Column?](#75-how-do-width-flexgrow-and-resizable-work-on-tablecolumn)
- [76: How do you change default props for every component of one type?](#76-how-do-you-change-default-props-for-every-component-of-one-type)
- [77: How do you turn on dark mode in RSuite?](#77-how-do-you-turn-on-dark-mode-in-rsuite)
- [78: When should you use the high-contrast theme?](#78-when-should-you-use-the-high-contrast-theme)
- [79: How do you make a screen right-to-left?](#79-how-do-you-make-a-screen-right-to-left)
- [80: What do formatDate and parseDate do in CustomProvider?](#80-what-do-formatdate-and-parsedate-do-in-customprovider)
- [81: How do you load locales without shipping all of them?](#81-how-do-you-load-locales-without-shipping-all-of-them)
- [82: What is toastContainer for?](#82-what-is-toastcontainer-for)
- [83: How do you remove a toast that toaster.push created?](#83-how-do-you-remove-a-toast-that-toasterpush-created)
- [84: What is useDialog for?](#84-what-is-usedialog-for)
- [85: How do you use RSuite with the Next.js App Router?](#85-how-do-you-use-rsuite-with-the-nextjs-app-router)
- [86: How do you set up RSuite in a Vite React project?](#86-how-do-you-set-up-rsuite-in-a-vite-react-project)
- [87: What does disableRipple do?](#87-what-does-disableripple-do)
- [88: How does reduceMotion work?](#88-how-does-reducemotion-work)
- [89: How do you change the color of primary buttons?](#89-how-do-you-change-the-color-of-primary-buttons)
- [90: How do you limit a CSS variable override to one part of the page?](#90-how-do-you-limit-a-css-variable-override-to-one-part-of-the-page)
- [91: What sizes can Modal take?](#91-what-sizes-can-modal-take)
- [92: How do you put a Modal body into a scrollable layout?](#92-how-do-you-put-a-modal-body-into-a-scrollable-layout)
- [93: How do you test a component that uses RSuite pickers?](#93-how-do-you-test-a-component-that-uses-rsuite-pickers)
- [94: How do you show a loading state while a form submits?](#94-how-do-you-show-a-loading-state-while-a-form-submits)
- [95: When should you use Message, Notification or toaster?](#95-when-should-you-use-message-notification-or-toaster)
- [96: What is CommandPalette for?](#96-what-is-commandpalette-for)
- [97: What is Splitter used for?](#97-what-is-splitter-used-for)
- [98: What is EmptyState for?](#98-what-is-emptystate-for)
- [99: How do you show a horizontal timeline?](#99-how-do-you-show-a-horizontal-timeline)
- [100: What is Uploader for?](#100-what-is-uploader-for)

### Advanced Questions (101-150)

- [101: How do you plan a migration from RSuite v5 to v6?](#101-how-do-you-plan-a-migration-from-rsuite-v5-to-v6)
- [102: How do you move Less variable overrides to v6?](#102-how-do-you-move-less-variable-overrides-to-v6)
- [103: Why do custom overrides using physical CSS properties stop working?](#103-why-do-custom-overrides-using-physical-css-properties-stop-working)
- [104: What does the switch from px to rem mean for your styles?](#104-what-does-the-switch-from-px-to-rem-mean-for-your-styles)
- [105: Why does Form look different after the upgrade?](#105-why-does-form-look-different-after-the-upgrade)
- [106: How do you migrate the v5 Col props to v6?](#106-how-do-you-migrate-the-v5-col-props-to-v6)
- [107: What goes wrong when date-fns versions do not match?](#107-what-goes-wrong-when-date-fns-versions-do-not-match)
- [108: Why does RSuite 6 require React 18?](#108-why-does-rsuite-6-require-react-18)
- [109: How does tree-shaking work with RSuite?](#109-how-does-tree-shaking-work-with-rsuite)
- [110: What does the sideEffects field mean for styles?](#110-what-does-the-sideeffects-field-mean-for-styles)
- [111: How does Table handle large data sets?](#111-how-does-table-handle-large-data-sets)
- [112: When should you use a resolver instead of a Schema model in Form?](#112-when-should-you-use-a-resolver-instead-of-a-schema-model-in-form)
- [113: Can async validation show stale errors?](#113-can-async-validation-show-stale-errors)
- [114: What happens with IME input in RSuite text fields?](#114-what-happens-with-ime-input-in-rsuite-text-fields)
- [115: What accessibility work does RSuite 6.3 include?](#115-what-accessibility-work-does-rsuite-63-include)
- [116: How do you render RSuite on the server with per-request styles?](#116-how-do-you-render-rsuite-on-the-server-with-per-request-styles)
- [117: How do you use RSuite under a strict Content Security Policy?](#117-how-do-you-use-rsuite-under-a-strict-content-security-policy)
- [118: What causes hydration warnings with RSuite pickers?](#118-what-causes-hydration-warnings-with-rsuite-pickers)
- [119: How do you create a theme beyond light, dark and high-contrast?](#119-how-do-you-create-a-theme-beyond-light-dark-and-high-contrast)
- [120: How do the three built-in themes differ for custom CSS?](#120-how-do-the-three-built-in-themes-differ-for-custom-css)
- [121: What does the v6.3.0 ColorPicker add?](#121-what-does-the-v630-colorpicker-add)
- [122: How does useAsyncSearch avoid outdated results?](#122-how-does-useasyncsearch-avoid-outdated-results)
- [123: How does useClipboard report success?](#123-how-does-useclipboard-report-success)
- [124: What does useLocaleSearch do?](#124-what-does-uselocalesearch-do)
- [125: How does autoLoading handle errors on Button?](#125-how-does-autoloading-handle-errors-on-button)
- [126: How do you call validation or reset from outside a Form?](#126-how-do-you-call-validation-or-reset-from-outside-a-form)
- [127: What is the difference between formValue and formDefaultValue?](#127-what-is-the-difference-between-formvalue-and-formdefaultvalue)
- [128: How do you design a multi-step wizard with Form?](#128-how-do-you-design-a-multi-step-wizard-with-form)
- [129: How do you keep a large form fast?](#129-how-do-you-keep-a-large-form-fast)
- [130: How do server-side validation errors reach the right fields?](#130-how-do-server-side-validation-errors-reach-the-right-fields)
- [131: Why choose RSuite Table over a headless table library?](#131-why-choose-rsuite-table-over-a-headless-table-library)
- [132: How do you show expanded row content in Table?](#132-how-do-you-show-expanded-row-content-in-table)
- [133: What causes pickers to render behind a Modal or inside a clipped container?](#133-what-causes-pickers-to-render-behind-a-modal-or-inside-a-clipped-container)
- [134: How should you handle time zones with DatePicker?](#134-how-should-you-handle-time-zones-with-datepicker)
- [135: What does an inclusive date range mean in DateRangePicker?](#135-what-does-an-inclusive-date-range-mean-in-daterangepicker)
- [136: How do you keep long CheckPicker lists usable?](#136-how-do-you-keep-long-checkpicker-lists-usable)
- [137: How does the theme cascade work with several CSS imports?](#137-how-does-the-theme-cascade-work-with-several-css-imports)
- [138: How do you avoid a flash of the wrong theme on server-rendered pages?](#138-how-do-you-avoid-a-flash-of-the-wrong-theme-on-server-rendered-pages)
- [139: What are the trade-offs of importing the full RSuite stylesheet?](#139-what-are-the-trade-offs-of-importing-the-full-rsuite-stylesheet)
- [140: How do you test code that relies on resize and layout?](#140-how-do-you-test-code-that-relies-on-resize-and-layout)
- [141: What security points apply to RSuite forms?](#141-what-security-points-apply-to-rsuite-forms)
- [142: How do you design a white-label product with RSuite?](#142-how-do-you-design-a-white-label-product-with-rsuite)
- [143: What is the difference between theme and CSS variable overrides?](#143-what-is-the-difference-between-theme-and-css-variable-overrides)
- [144: How would you debug a Form that does not show an error?](#144-how-would-you-debug-a-form-that-does-not-show-an-error)
- [145: How do you handle a long-running Button action safely?](#145-how-do-you-handle-a-long-running-button-action-safely)
- [146: How would you choose between Form.Stack, Stack and Grid for a settings page?](#146-how-would-you-choose-between-formstack-stack-and-grid-for-a-settings-page)
- [147: How would you handle a page that uses many pickers with different locales?](#147-how-would-you-handle-a-page-that-uses-many-pickers-with-different-locales)
- [148: How would you add a command palette to an admin app?](#148-how-would-you-add-a-command-palette-to-an-admin-app)
- [149: How would you keep an RSuite app upgradeable after a minor release?](#149-how-would-you-keep-an-rsuite-app-upgradeable-after-a-minor-release)
- [150: How would you explain the main decision when adopting RSuite for a new product?](#150-how-would-you-explain-the-main-decision-when-adopting-rsuite-for-a-new-product)

---

# Easy Questions (1-50)

## 1: What is RSuite?

RSuite (React Suite) is a React component library with a large set of ready-made components, such as Button, Form, DatePicker, Table and Modal. It ships styles, theming through CSS variables and a `CustomProvider` for language, theme and direction. The package is published on npm as `rsuite`, and its docs live at rsuitejs.com.

## 2: What are the main differences between RSuite v5 and v6?

v6 replaces the Less source with SCSS and moves theming to CSS variables on `:root`. Less and Sass variable overrides are no longer supported. v6 also renames some components and props, redesigns the Grid responsive API, and adds `Form.Stack` because `Form` no longer applies layout by default. Interviewers often expect you to name the Less-to-SCSS change first.

## 3: Which React versions does RSuite 6 support?

RSuite 6 requires React 18.0.0 or later, as declared by its `peerDependencies`. React 17 is not supported because v6 relies on hooks such as `useId`. Internet Explorer 11 is not supported either.

## 4: How do you install RSuite v6?

Install the package, plus `date-fns` v4 because RSuite depends on it. Then import the compiled stylesheet once, near the top of your app entry file.

```bash
npm install rsuite date-fns@^4
```

```tsx
import "rsuite/dist/rsuite.min.css";
import { CustomProvider } from "rsuite";
```

## 5: Which stylesheet does RSuite v6 use?

The compiled stylesheet is `rsuite/dist/rsuite.min.css`, and this path did not change from v5. The package no longer ships Less files. It ships compiled CSS and SCSS source. If your project imported Less files or relied on removed class names, you need to update those imports.

## 6: Why did RSuite move from Less to SCSS?

The move makes RSuite's styles build with the same toolchain as most modern projects. The migration guide also says that runtime and build-time Less or Sass variable overrides are no longer supported. Customization happens through CSS variables instead, which work in the browser and do not need a build step.

## 7: How do you change the primary color in v6?

Override the primary scale with CSS variables, such as `--rs-primary-500`, in your own global stylesheet. Declare the overrides after the RSuite stylesheet is loaded, so they take effect. Other variables, such as `--rs-btn-primary-bg`, reference the primary scale, so they follow the change.

```css
/* styles/global.css, loaded after rsuite.min.css */
:root {
  --rs-primary-500: #0f766e;
}
```

## 8: What is --rs-primary-500?

It is one step of the primary color scale in RSuite v6. The scale runs from `--rs-primary-50` to `--rs-primary-900`, and there is no standalone `--rs-primary` variable. Components read the scale through semantic variables, so changing one step changes every component that uses it.

## 9: How do you wrap an app with CustomProvider?

Wrap the root of the React tree with `CustomProvider`. It supplies global settings such as language, theme, direction and per-component default props. Place it above any RSuite component you render.

```tsx
import { CustomProvider } from "rsuite";

export default function App() {
  return (
    <CustomProvider theme="light">
      <main>Application content</main>
    </CustomProvider>
  );
}
```

## 10: What values does the theme prop of CustomProvider accept?

It accepts `'light'`, `'dark'` and `'high-contrast'`. Set it on `CustomProvider` to switch every RSuite component below it.

## 11: How do you set the locale for RSuite components?

Import a locale object and pass it to the `locale` prop of `CustomProvider`. Locale objects are exported from the `rsuite/locales` entry, for example `zhCN` and `enUS`. The default locale is en-GB, so set the locale explicitly if your app needs another one.

```tsx
import { CustomProvider } from "rsuite";
import { zhCN } from "rsuite/locales";

<CustomProvider locale={zhCN}>
  <App />
</CustomProvider>;
```

## 12: What is the difference between appearance and color on Button?

`appearance` controls how the button is drawn, such as filled, outlined or subtle. `color` picks the color preset, such as blue or red. The two props combine, so you can have a red subtle button. Check the Button page for the current list of allowed values, because the presets were updated in v6.3.1.

```tsx
import { Button } from "rsuite";

<Button appearance="primary" color="red">
  Delete
</Button>;
```

## 13: How do you show a loading state on a Button?

Set the `loading` prop to `true` while the work is running. The button shows a spinner and blocks repeat activation. The v6.3.1 release fixed the spinner so it keeps rotating after CSS optimization, and it respects reduced motion preferences.

```tsx
import { Button } from "rsuite";

<Button loading={isSaving}>Save</Button>;
```

## 14: What does autoLoading do on Button?

`autoLoading` tracks the promise returned by an `onClick` handler. The button shows the loading state until the promise settles, and it blocks clicks in the meantime. It was added in v6.3.0, and `onClickError` receives failures.

```tsx
import { Button } from "rsuite";

<Button
  autoLoading
  onClick={async () => {
    await fetch("/api/publish", { method: "POST" });
  }}
>
  Publish
</Button>;
```

## 15: How do you make a controlled Input?

Keep the value in React state, pass it to `value`, and update it in `onChange`. RSuite's `Input` forwards the native input props, so the usual React pattern works.

```tsx
import { useState } from "react";
import { Input } from "rsuite";

export default function NameField() {
  const [name, setName] = useState("");
  return (
    <Input
      value={name}
      onChange={(value) => setName(value)}
      placeholder="Name"
    />
  );
}
```

## 16: How do Checkbox and CheckboxGroup work together?

`CheckboxGroup` holds an array of selected values, and each `Checkbox` inside it has a `value`. The group's `value` and `onChange` props control the selection. Use the group when several checkboxes share one list of answers.

```tsx
import { useState } from "react";
import { Checkbox, CheckboxGroup } from "rsuite";

export default function Toppings() {
  const [value, setValue] = useState<string[]>(["cheese"]);
  return (
    <CheckboxGroup
      name="toppings"
      value={value}
      onChange={(v) => setValue(v as string[])}
    >
      <Checkbox value="cheese">Cheese</Checkbox>
      <Checkbox value="ham">Ham</Checkbox>
    </CheckboxGroup>
  );
}
```

## 17: How do RadioGroup and Radio work?

`RadioGroup` owns the selected value and renders a `Radio` for each option. Each `Radio` sets its own `value`, and the group controls the selection through `value` and `onChange`. The group is the right choice when only one option can be selected.

```tsx
import { Radio, RadioGroup } from "rsuite";

<RadioGroup name="plan" defaultValue="free">
  <Radio value="free">Free</Radio>
  <Radio value="pro">Pro</Radio>
</RadioGroup>;
```

## 18: What is the Toggle component for?

`Toggle` is an on and off switch, used for settings where the user turns one option on or off immediately. It is a better fit than a checkbox when the change takes effect right away. Use `checked` with `onChange` to control it from state.

## 19: What is the main job of the Form component?

`Form` wires a set of fields to one form value. It holds the values, runs validation, reports errors and handles submit. You pass `formValue` and `onChange` to control the data, and `onSubmit` receives the validated value.

## 20: What is Form.Control used for?

`Form.Control` connects one field to the form. Its `name` prop is the key in the form value, and `accepter` chooses the input component to render, such as `Input` or `DatePicker`. It also shows the field's error message when validation fails.

```tsx
import { Form, Input } from "rsuite";

<Form.Control name="email" accepter={Input} />;
```

## 21: What is Form.Label used for?

`Form.Label` renders the label for a field. It replaces the v5 `Form.ControlLabel`, which still works as a deprecated alias. Pair it with `Form.Control` inside a `Form.Group` for the standard layout.

## 22: What does Form.ErrorMessage do?

`Form.ErrorMessage` displays the validation error for one field. When the field is valid it renders nothing, so you can leave it in place. Form.Control also accepts an `errorMessage` prop for the simpler case.

## 23: What does Form.Stack do?

`Form.Stack` lays out the fields of a form with spacing between them. In v6, `Form` no longer applies layout or child spacing on its own, so you use `Form.Stack` to get the standard vertical arrangement. `Form` still accepts `layout` and `fluid` and wraps its children in a `Form.Stack` automatically.

## 24: What replaced Form.HelpText and Form.ControlLabel?

`Form.Text` replaces `Form.HelpText`, and `Form.Label` replaces `Form.ControlLabel`. The v5 names still work as deprecated aliases, but new code should use the v6 names. The migration guide lists both as part of the v6 changes.

## 25: How do you open and close a Modal?

Control the modal with the `open` prop and an `onClose` handler. The component is rendered inside your tree, and the parent state decides whether it is visible. Use the `size` prop for the width.

```tsx
import { useState } from "react";
import { Button, Modal } from "rsuite";

export default function ConfirmModal() {
  const [open, setOpen] = useState(false);
  return (
    <>
      <Button onClick={() => setOpen(true)}>Open</Button>
      <Modal open={open} onClose={() => setOpen(false)}>
        <Modal.Body>Are you sure?</Modal.Body>
      </Modal>
    </>
  );
}
```

## 26: What is toaster.push used for?

`toaster.push` shows a transient message outside the normal component tree. You pass it a React node, usually a `Message`, and it returns a key you can use to remove that toast. It is the imperative way to show feedback after an API call finishes.

```tsx
import { Message, toaster } from "rsuite";

toaster.push(<Message type="success">Saved</Message>, {
  placement: "topEnd",
  duration: 3000,
});
```

## 27: What is the Message component?

`Message` shows a status box with a `type` such as success, info, warning or error. It can show an icon and a close button. Use it inline for form feedback, or pass it to `toaster.push` to show it as a toast.

## 28: What is the Notification component?

`Notification` is a panel for a longer message, with a title and body, that sits in a corner of the screen. It is used for updates the user may want to read later, such as a new comment. For a quick, short confirmation, `toaster.push` with a `Message` is usually simpler.

## 29: What are Row and Col in RSuite v6?

`Row` and `Col` form a responsive grid based on the layout's columns. `Row` is the horizontal container, and each `Col` takes a share of its width through `span`. Use them for page layouts and dashboards that need to adapt to the screen width.

```tsx
import { Col, Grid, Row } from "rsuite";

<Grid fluid>
  <Row>
    <Col span={12}>Left</Col>
    <Col span={12}>Right</Col>
  </Row>
</Grid>;
```

## 30: How do you write responsive Col spans in v6?

Pass an object to `span`, with one key per breakpoint, such as `xs` or `md`. The v5 props `xs`, `sm`, `md` and their `Offset`, `Push` and `Pull` variants are deprecated, and the migration guide tells you to replace them with the `span` object.

```tsx
import { Col } from "rsuite";

<Col span={{ xs: 24, md: 8 }}>Sidebar</Col>;
```

## 31: What is Container for?

`Container` is a layout wrapper that holds a page's main content and sets the outer width. It usually sits inside the app shell, next to a `Header`, `Content` and `Footer`. Use `Container` when you want a page-level frame, and use `Grid` for the columns inside it.

## 32: What is the Stack component?

`Stack` lays out its children in a row or column with a consistent gap. It is the spacing tool for most small layouts, such as a toolbar of buttons. `Form.Stack` does the same job inside a form.

## 33: What is Box in RSuite?

`Box` is a flexbox wrapper that takes layout values as props, such as direction and alignment. Use it when you need a flex container without writing your own class. The v6 migration guide lists `Box` as one of the replacements for the deprecated `FlexboxGrid`.

## 34: What is the difference between Grid and FlexboxGrid?

`Grid` uses CSS Grid, and `FlexboxGrid` uses flexbox. In v6, `FlexboxGrid` is deprecated. The migration guide suggests `Row` and `Col` for column layouts, `Grid` for CSS Grid, `Box` for flexbox and `Stack` for spacing.

## 35: What is the Table component?

`Table` renders rows of data with fixed or flexible columns, and it can sort, resize and expand rows. It is built on the `rsuite-table` package, which RSuite depends on. You pass the rows to `data` and describe the columns with `Table.Column`.

## 36: What is Table.Column used for?

`Table.Column` describes one column. It holds a `width`, a `flexGrow` value for flexible widths, `sortable`, `resizable` and `fixed` settings. It wraps a `HeaderCell` and a `Cell`.

## 37: What are Table.HeaderCell and Table.Cell?

`Table.HeaderCell` renders the title of a column, and `Table.Cell` renders each value in the body. The `Cell` reads a field from each row through `dataKey`. You can also give `Cell` a custom child to render a button or badge.

```tsx
import { Table } from "rsuite";

const { Column, HeaderCell, Cell } = Table;

const rows = [{ id: 1, name: "Ada" }];

<Table data={rows} rowKey="id" height={300}>
  <Column width={200} sortable>
    <HeaderCell>Name</HeaderCell>
    <Cell dataKey="name" />
  </Column>
</Table>;
```

## 38: What is the Pagination component for?

`Pagination` lets the user move between pages of a long list, and it shows the current page and the total. It is a controlled component, so your state holds the active page. Pair it with a server call or a slice of the data array.

## 39: What is DatePicker used for?

`DatePicker` lets the user choose a single date, and it opens a calendar popup. It also accepts typed input when `editable` is set. Its `format` prop sets the text shown in the field.

## 40: What value does DateRangePicker use?

`DateRangePicker` works with a pair of dates, and its value is `[start, end]` when a range is set. It is `null` when the range is empty. Its `ranges` prop adds quick presets, such as the last seven days.

## 41: What is SelectPicker for?

`SelectPicker` is a single-select dropdown with an optional search box. You pass it a `data` array of items, and it returns the selected value. It replaces the native select element when you need a styled, searchable list.

## 42: What is the family of pickers in RSuite?

RSuite groups its inputs that open a popup into the pickers. They include `DatePicker`, `DateRangePicker`, `TimePicker`, `SelectPicker`, `CheckPicker`, `TagPicker`, `CascadeTree` and `ColorPicker`. Most share the same popup, search and keyboard behavior, so learning one helps with the rest.

## 43: What is the Avatar component?

`Avatar` shows a user image, initials or an icon inside a rounded shape. Use it in lists, headers and comment threads. `AvatarGroup` stacks several avatars together.

## 44: What is the Tag component?

`Tag` is a small label, often removable, that shows a value such as a category or a filter. It is the building block of `TagGroup` and `TagInput`. Use it when a value needs to look like a chip rather than plain text.

## 45: What is the Loader component?

`Loader` is a spinner that shows work is in progress. You can place it inside a container while data loads, or use a `Button` with `loading` for the same effect on a single action. It is not a full-page overlay by itself.

## 46: What is the Placeholder component?

`Placeholder` shows gray skeleton shapes while content loads, which keeps the page layout stable. RSuite includes helpers such as `Placeholder.Paragraph`, `Placeholder.Graph` and `Placeholder.Grid` for common shapes. Use them in place of spinners when the final layout is known.

## 47: What is the Tabs component?

`Tabs` switches between panels, one for each tab. It has a list of tab headers and shows the panel that matches the active key. Use it for grouping related content on one page, not for page navigation between URLs.

## 48: What is the Nav component?

`Nav` is a navigation list for a menu or a set of links. It works with `Navbar` for the top bar and with `Sidenav` for a side menu. In v6, the `pullRight` prop is deprecated, and the migration guide tells you to wrap `Nav` in `Navbar.Content` instead.

## 49: What is the Dropdown component?

`Dropdown` is a button that opens a menu of actions. Its items are `Dropdown.Item` and `Dropdown.Menu` in the v6 API, and it is a good fit for row actions such as edit or delete. Use `Dropdown` for actions, and use `SelectPicker` when the user chooses a value for a field.

## 50: What is the Sidenav component?

`Sidenav` is a vertical navigation menu, often placed in a `Sidebar`. It holds groups and items and can collapse to icons. It pairs with `Nav` inside the layout, and `SidenavToggle` opens and closes it on small screens.

# Moderate Questions (51-100)

## 51: How do you validate a Form with a Schema model?

Define a `Schema.Model` with one rule set per field, then pass it to the `model` prop of `Form`. RSuite's `Schema` comes from the `schema-typed` package. Each `Form.Control` with a matching `name` shows its error when the rule fails.

```tsx
import { Form, Input, Schema, Button } from "rsuite";
import { useState } from "react";

const { StringType } = Schema.Types;

const model = Schema.Model({
  email: StringType()
    .isRequired("Email is required")
    .isEmail("Enter a valid email"),
  name: StringType()
    .isRequired("Name is required")
    .minLength(2, "At least 2 characters"),
});

export default function SignUp() {
  const [value, setValue] = useState({ email: "", name: "" });
  return (
    <Form
      model={model}
      formValue={value}
      onChange={(next) => setValue(next as typeof value)}
      onSubmit={(v) => console.log(v)}
    >
      <Form.Control name="email" />
      <Form.Control name="name" />
      <Button type="submit" appearance="primary">
        Sign up
      </Button>
    </Form>
  );
}
```

## 52: Which rules does a StringType schema offer?

`StringType` has chained rule methods such as `isRequired`, `isEmail`, `minLength`, `rangeLength` and `isOneOf`. Each method takes an optional error message as its last argument. Chain them in the order you want the user to see the errors, because the first failing rule decides the message.

## 53: What does the checkTrigger prop do?

`checkTrigger` decides when the form runs validation for a field. It accepts `'change'`, `'blur'` or `'none'`, and `null` is also part of the type. Use `'blur'` for fields such as email, where a message shown on every keystroke is distracting. Use `'change'` when instant feedback helps, such as a password strength hint.

## 54: How do formError and onCheck relate?

`onCheck` fires with the current error map each time validation runs, and `formError` lets you control that map from outside. Use `onCheck` to mirror errors into your own state, such as enabling a save button only when the form has no errors. Passing `formError` makes the errors controlled, so the form shows exactly what you give it.

## 55: When does onSubmit run?

`onSubmit` runs only after the form passes validation. Its first argument is the form value, typed as `V | null`, and the second is the native submit event. Do not rely on the value being non-null in the handler, because the type allows null even though validation has passed.

## 56: How do you use a third-party validator such as Yup or Zod with Form?

Pass a `resolver` prop. The resolver receives the form value and returns an object with an `errors` key, where each key is a field name and an empty object means the form is valid. Use the resolver when your validation already lives in Zod, Yup or another library.

```tsx
import { Form, Input } from "rsuite";
import { z } from "zod";

const schema = z.object({ email: z.string().email("Enter a valid email") });

const resolver = (formValue: Record<string, any>) => {
  const result = schema.safeParse(formValue);
  if (result.success) return { errors: {} };
  const errors: Record<string, string> = {};
  for (const issue of result.error.issues) {
    errors[issue.path[0] as string] = issue.message;
  }
  return { errors };
};

<Form resolver={resolver}>
  <Form.Control name="email" accepter={Input} />
</Form>;
```

## 57: What is a resolver's async warning about?

The `resolver` prop documentation notes that an asynchronous resolver makes the synchronous `check()` method return `false` and log a warning. Use `checkAsync()` on the form instance when you need the result, or rely on `onSubmit`, which always waits for the resolver. Do not call the sync method from a render path when the resolver is async.

## 58: What does Form.ErrorSummary do?

`Form.ErrorSummary` lists every validation error on the page in one place. Selecting an entry moves focus to the matching field. It helps users fix a long form, especially on screen readers, where a message near the top is easier to find than field-level errors alone.

## 59: How do you attach a DatePicker to a form field?

Give `Form.Control` the `accepter` prop set to `DatePicker`, and set `name` to the key in the form value. The form stores the `Date` object that the picker returns. Keep the schema type as `DateType` when you validate it.

```tsx
import { DatePicker, Form, Schema } from "rsuite";

const { DateType } = Schema.Types;
const model = Schema.Model({
  startsOn: DateType().isRequired("Pick a start date"),
});

<Form model={model}>
  <Form.Control name="startsOn" accepter={DatePicker} />
</Form>;
```

## 60: What do readOnly, plaintext and disabled do on Form?

`disabled` turns off every field in the form. `readOnly` keeps the values but stops edits, and `plaintext` shows the values as text without input chrome. Use `plaintext` for a details view that looks like a form but cannot be changed.

## 61: How do you lay out a form horizontally?

Set `layout="horizontal"` on `Form`. The label sits beside the control instead of above it, which suits dense admin screens. In v6, the default layout is no longer `vertical`, so set the value you want explicitly.

## 62: How do nested field values work in Form?

Schema-typed models describe nested objects with `Schema.Types.ObjectType`, and the form value mirrors the same shape. Keep the parent object in `formValue` and the child rules in the nested model so validation and the stored value stay in step. Check the Form page for the current nested-field support, because the `nestedField` prop is documented there rather than in the basic examples.

## 63: How do you control the text format of a DatePicker?

Set the `format` prop to a date-fns style pattern such as `'dd/MM/yyyy'`. Set `editable` to let the user type the date into the field. RSuite formats with date-fns v4, so use the same token style as that library.

```tsx
import { DatePicker } from "rsuite";

<DatePicker format="dd/MM/yyyy" editable />;
```

## 64: How do you disable some dates in a DatePicker?

Pass a function to `shouldDisableDate`. It receives a `Date` and returns `true` for the dates that cannot be picked. Use it for weekends, holidays or dates outside a booking window.

```tsx
import { DatePicker } from "rsuite";

const isWeekend = (date: Date) => [0, 6].includes(date.getDay());

<DatePicker shouldDisableDate={isWeekend} />;
```

## 65: What are limitStartYear and limitEndYear for?

They limit the years the calendar offers, which keeps a date of birth picker from showing a century of options. Set them as numbers when you want a fixed range. Combine them with `weekStart` and `isoWeek` to match the calendar convention of your users.

## 66: How do you add quick ranges to a DateRangePicker?

Pass an array to the `ranges` prop. Each entry has a label and a value function, and clicking an entry sets the range immediately. Use it for common windows such as "last 7 days" in analytics screens.

## 67: What is the difference between DatePicker and DateInput?

`DatePicker` is the full control with a popup calendar. `DateInput` is the text field only, without a calendar, and it fits when the user types a date and no popup is needed. Pick `DatePicker` when mouse and touch users need a calendar, and `DateInput` for simple entry.

## 68: How do you show a time picker with meridian?

Use `TimePicker` and set `showMeridian` for a 12-hour clock with AM and PM. Use `hideMinutes` or `hideSeconds` to limit the time to hours when the precision is not needed. Both take a function that receives the value and the date, and return `true` to hide it.

## 69: What does the responsive prop do on pickers?

In v6.3.0, `responsive` accepts a breakpoint or a media query, and it decides when the picker switches to its responsive presentation. Use it for pickers in forms that appear on both phones and desktops, and test the switch on a narrow screen.

## 70: Which picker props were renamed in v6?

The v6 names are `popupClassName` for `menuClassName`, `popupStyle` for `menuStyle`, `popupAutoWidth` for `menuAutoWidth`, and `listboxMaxHeight` for `menuMaxHeight`. The render props are also renamed, with `renderListbox`, `renderOption`, `renderOptionGroup` and `renderCheckbox` replacing the v5 `renderMenu` family. Update these when you migrate, because the v5 names are gone.

## 71: How do CheckPicker and TagPicker store their values?

Both store an array of selected values, and the `data` prop lists the options. `CheckPicker` shows the checked items in its toggle, and `TagPicker` shows each selected value as a tag. `CheckPicker` enables `searchable` by default, so set `searchable={false}` only when the list is short. Set `cleanable` to let the user clear the selection.

```tsx
import { useState } from "react";
import { CheckPicker } from "rsuite";

const data = [
  { label: "Red", value: "red" },
  { label: "Green", value: "green" },
];

export default function Colors() {
  const [value, setValue] = useState<string[]>([]);
  return (
    <CheckPicker data={data} value={value} onChange={setValue} searchable />
  );
}
```

## 72: How do you make a SelectPicker searchable and clearable?

Set `searchable` for a filter box in the list and `cleanable` for a clear button in the toggle. Keep `data` as a stable array so the list does not re-render on every keystroke. If the list is remote, use the `useAsyncSearch` hook from RSuite to cancel outdated requests.

## 73: How do you control sorting in Table?

Set `sortColumn` and `sortType` from state, and update them in `onSortColumn`. The table calls `onSortColumn` with the data key and the next sort type, so you can sort the array or ask the server for the sorted rows. Mark each column with `sortable` so the header shows the control.

```tsx
import { useState, useMemo } from "react";
import { Table } from "rsuite";

const { Column, HeaderCell, Cell } = Table;

export default function People({
  rows,
}: {
  rows: { id: number; name: string }[];
}) {
  const [sortColumn, setSortColumn] = useState<string>("name");
  const [sortType, setSortType] = useState<"asc" | "desc">("asc");

  const sorted = useMemo(() => {
    const copy = [...rows];
    copy.sort((a, b) => (a.name > b.name ? 1 : -1));
    return sortType === "asc" ? copy : copy.reverse();
  }, [rows, sortType]);

  return (
    <Table
      data={sorted}
      rowKey="id"
      sortColumn={sortColumn}
      sortType={sortType}
      onSortColumn={(key, type) => {
        setSortColumn(key);
        setSortType(type ?? "asc");
      }}
    >
      <Column flexGrow={1} sortable>
        <HeaderCell>Name</HeaderCell>
        <Cell dataKey="name" />
      </Column>
    </Table>
  );
}
```

## 74: What is the difference between height and autoHeight on Table?

`height` sets a fixed table height in pixels, and the body scrolls inside it. `autoHeight` lets the table grow with its rows, and `maxHeight` caps that growth. The two are not meant to be combined, so choose one based on whether the page should scroll as a whole or the table should.

## 75: How do width, flexGrow and resizable work on Table.Column?

`width` sets a fixed pixel width. `flexGrow` lets a column share the free space with other flexible columns, and it cannot be combined with `resizable` or a fixed `width`. Use `resizable` on fixed-width columns when the user should drag the edge to resize them.

## 76: How do you change default props for every component of one type?

Pass the `components` prop to `CustomProvider` with a `defaultProps` entry for each component. This sets a size or appearance once for the whole app, and a component's own props still win. It is the simplest way to make all buttons small without editing each one.

```tsx
import { CustomProvider } from "rsuite";

<CustomProvider components={{ Button: { defaultProps: { size: "sm" } } }}>
  <App />
</CustomProvider>;
```

## 77: How do you turn on dark mode in RSuite?

Set `theme="dark"` on `CustomProvider`. It is the official switch for RSuite's built-in dark palette, and every component below the provider follows it. Keep the value in your app state if you want a user toggle that persists between visits.

```tsx
import { useState } from "react";
import { CustomProvider, Toggle } from "rsuite";

export default function ThemedApp() {
  const [dark, setDark] = useState(false);
  return (
    <CustomProvider theme={dark ? "dark" : "light"}>
      <Toggle checked={dark} onChange={setDark} />
    </CustomProvider>
  );
}
```

## 78: When should you use the high-contrast theme?

Use `theme="high-contrast"` for users who need stronger contrast between text, borders and backgrounds. It is a separate theme alongside `light` and `dark`. Offer it from an accessibility setting rather than as a default.

## 79: How do you make a screen right-to-left?

Set the `rtl` prop on `CustomProvider` so components flip their layout, and set `dir="rtl"` on the document or a wrapping element so the text direction matches. The docs say that a left-to-right page with an RTL section needs both attributes on that section. Test with a real RTL language, because mirrored icons and spacing are easy to miss.

```tsx
import { CustomProvider } from "rsuite";

<CustomProvider rtl>
  <div dir="rtl">{/* Arabic or Hebrew content */}</div>
</CustomProvider>;
```

## 80: What do formatDate and parseDate do in CustomProvider?

They override how RSuite formats and parses dates across the app. Use them when your product needs a calendar system or a date library other than the default date-fns setup. Both functions must handle the same format strings that the pickers pass in, or the date fields will show the wrong text.

## 81: How do you load locales without shipping all of them?

Import only the locale objects you use from `rsuite/locales`, such as `zhCN` or `enUS`, rather than the whole set. Each locale is a separate module in the package, so a bundler that tree-shakes can drop the ones you never import. For a locale chosen at runtime, load the module with a dynamic `import()` and keep it in state until it resolves. Verify the bundle size after you change this, because the result depends on your bundler setup.

```tsx
import { useEffect, useState } from "react";
import { CustomProvider } from "rsuite";

type Props = React.ComponentProps<typeof CustomProvider>;

export default function LocalizedApp({ code }: { code: "zh_CN" | "de_DE" }) {
  const [locale, setLocale] = useState<Props["locale"]>();
  useEffect(() => {
    import(`rsuite/locales/${code}`).then((m) => setLocale(m.default));
  }, [code]);
  return <CustomProvider locale={locale}>{/* app */}</CustomProvider>;
}
```

## 82: What is toastContainer for?

`toastContainer` tells RSuite which DOM element should host toasts. It accepts an element, a function that returns one, or `null`. Use it when toasts must render inside a specific part of the app, such as a container that matches the app's stacking context.

## 83: How do you remove a toast that toaster.push created?

`toaster.push` returns a key, or a promise of one when the toast container still has to mount, so `await` it. Pass that key to `toaster.remove` to close one toast, or call `toaster.clear()` to close them all. Store the key when the toast should disappear as soon as a task finishes.

```tsx
import { Message, toaster } from "rsuite";

const key = await toaster.push(<Message type="info">Uploading</Message>);

// later, when the upload ends
if (key) toaster.remove(key);
```

## 84: What is useDialog for?

`useDialog` opens alert, confirm and prompt dialogs and returns a promise for each one. Import the dialog stylesheet with `rsuite/useDialog/styles/index.css`, since v6.3.0 added the separate styles. Use it for short, blocking decisions, such as confirming a delete, instead of building a modal by hand.

```tsx
import { useDialog } from "rsuite";

export default function DeleteButton({ onDelete }: { onDelete: () => void }) {
  const { confirm } = useDialog();
  return (
    <button
      onClick={async () => {
        await confirm("Delete this item?");
        onDelete();
      }}
    >
      Delete
    </button>
  );
}
```

## 85: How do you use RSuite with the Next.js App Router?

Import the stylesheet in the root layout, and put `CustomProvider` in a client component, because it uses React state and browser APIs. Mark that wrapper with `'use client'` and render it from the server layout. Server components can still import RSuite components that do not need the browser.

```tsx
// app/providers.tsx
"use client";

import type { ReactNode } from "react";
import { CustomProvider } from "rsuite";

export default function Providers({ children }: { children: ReactNode }) {
  return <CustomProvider theme="light">{children}</CustomProvider>;
}
```

```tsx
// app/layout.tsx
import "rsuite/dist/rsuite.min.css";
import type { ReactNode } from "react";
import Providers from "./providers";

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="en">
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

## 86: How do you set up RSuite in a Vite React project?

Install `rsuite` and `date-fns@^4`, then import the stylesheet once in `main.tsx` before rendering the app. Wrap the root in `CustomProvider` for locale and theme. Vite handles the CSS import without extra configuration because the stylesheet is compiled.

## 87: What does disableRipple do?

`disableRipple` turns off the ripple effect on `Button`, `Nav.Item` and `Pagination`. Set it on `CustomProvider` to switch it off across the app, or on a single component. Use it when the animation is distracting, or in tests where it adds noise.

## 88: How does reduceMotion work?

`reduceMotion` reduces the built-in transitions in components such as `Modal` and `Drawer`. If you do not set it, RSuite follows the operating system's `prefers-reduced-motion` setting. A value you pass to a single component overrides the one from `CustomProvider`.

## 89: How do you change the color of primary buttons?

Override the button variables such as `--rs-btn-primary-bg` and `--rs-btn-primary-text` in your stylesheet. The text color is set separately, so change both when the background is light. Since v6.3.1, primary button text is white on the default blue and on all seven presets, and some backgrounds are darker to keep a 4.5:1 contrast ratio.

```css
:root {
  --rs-btn-primary-bg: #1d4ed8;
  --rs-btn-primary-text: #ffffff;
}
```

## 90: How do you limit a CSS variable override to one part of the page?

Declare the overrides on a scoped selector, such as a class on a wrapper, instead of `:root`. The docs recommend a scoped selector for one-off changes, because the same component can appear in many places and a global override affects all of them. Variables cascade, so the nearest matching declaration wins.

```css
.billing-page {
  --rs-btn-primary-bg: #047857;
}
```

## 91: What sizes can Modal take?

The `size` prop accepts a named size, `'full'`, a number, or a string such as `'50%'`. A number sets the width in pixels, and `'full'` covers the viewport. Use a named size for consistency across the app, and reserve custom widths for dialogs with unusual content.

## 92: How do you put a Modal body into a scrollable layout?

Use `Modal.Body` for the content, `Modal.Header` with `Modal.Title` for the heading and `Modal.Footer` for the actions. The body scrolls when its content is taller than the viewport, and the header and footer stay in place. Keep the actions in the footer so the same position works on every dialog.

## 93: How do you test a component that uses RSuite pickers?

Render the component inside `CustomProvider` in the test, so locale and theme match the app. Query the field by its label, and open the popup with a user event before selecting an option. Keep the test on visible behavior rather than the internal class names, because class names can change between minor versions.

## 94: How do you show a loading state while a form submits?

Use `autoLoading` on the submit `Button`, or track the submit state in your own code and pass it to `loading`. The button stays disabled while the async work runs, so the user cannot submit twice. Handle failures with `onClickError` or with a `Message` in the form.

## 95: When should you use Message, Notification or toaster?

Use `Message` for feedback that belongs next to a form or a section. Use `toaster.push` for a short, temporary confirmation after an action. Use `Notification` for a longer update the user may read later. Picking one by its lifetime keeps the interface from stacking too many alerts.

## 96: What is CommandPalette for?

`CommandPalette` is a searchable list of commands, grouped by category, which opens from a keyboard shortcut. It was added in v6.3.0. It searches by label, keyword and group, and you can pass your own results when the search runs on a server.

## 97: What is Splitter used for?

`Splitter` divides a workspace into resizable panels. Each panel can have percentage limits, the user can drag the divider with a pointer, and the keys can resize it too. It was added in v6.3.0 and suits editors, file browsers and dashboards with side panels.

## 98: What is EmptyState for?

`EmptyState` explains why a list or page has no content and offers an action to fix it. Typical actions are clearing filters or creating the first item. It was added in v6.3.0, and it is clearer than a blank table.

## 99: How do you show a horizontal timeline?

Use `Timeline` with the `horizontal` prop, which lays the events out in a row instead of a column. The prop arrived in v6.3.0. Use it for milestones and project phases that read left to right.

## 100: What is Uploader for?

`Uploader` lets the user choose one or more files and shows the upload list. Keep the file list in your own state so the component stays controlled, and send the files to the server from your handler. Check the Uploader page for the current prop names before you wire it up.

# Advanced Questions (101-150)

## 101: How do you plan a migration from RSuite v5 to v6?

Start by upgrading to the latest v5 release and fixing every console warning, because v6 removes props that v5 marked as deprecated. Then install `rsuite@6`, `date-fns@^4` and React 18 or later, and work through the v6 breaking changes page by page. Run the app with the Less-to-SCSS and CSS variable changes in a branch, and check each form, picker and table, since layout and naming changed the most in those areas.

## 102: How do you move Less variable overrides to v6?

v6 does not accept Less or Sass variable overrides at build time or at runtime, so the old overrides need to become CSS variables on `:root`. Find the value each variable controlled in v5, then find the matching `--rs-*` variable in the CSS variables page and set it in your global stylesheet. Check the result visually, because some values now come from semantic variables that depend on the primary scale.

## 103: Why do custom overrides using physical CSS properties stop working?

v6 switched several properties to logical properties, such as `margin-inline-start` instead of `margin-left`, and `padding-block-start` instead of `padding-top`. An override written with the physical property no longer matches the rule that now applies. Rewrite these overrides with the logical names, and test in an RTL layout, since logical properties also make RTL work without extra CSS.

## 104: What does the switch from px to rem mean for your styles?

Font sizes and spacing in v6 use `rem`, which scales with the user's root font size. That helps users who increase their browser's default text size. Custom CSS that sets absolute pixel sizes for RSuite elements can now look too large or too small next to the components, so convert those values to `rem` as well.

## 105: Why does Form look different after the upgrade?

In v6, `Form` no longer applies a layout or child spacing by default, and the default `layout` is no longer `vertical`. The fix is to wrap the fields in `Form.Stack` or to set `layout` explicitly. Without that change, fields sit too close together and the labels may move, so review every form after upgrading.

## 106: How do you migrate the v5 Col props to v6?

Replace the separate breakpoint props with the `span` object, so `xs={24} md={8}` becomes `span={{ xs: 24, md: 8 }}`. The deprecated `Offset`, `Push` and `Pull` props follow the same pattern. Search your code for each breakpoint prop, because the old props are removed in v6 and the page will not show an error for every one.

## 107: What goes wrong when date-fns versions do not match?

RSuite v6 needs `date-fns` v4. When the project also has v3 or another copy in `node_modules`, the pickers can format and parse with different locale data, and the dates can show up differently. Check with `npm ls date-fns` and deduplicate the install, so that one copy of v4 serves all packages.

## 108: Why does RSuite 6 require React 18?

RSuite v6 uses hooks that React 18 provides, such as `useId`, to generate stable IDs for form fields and overlays. React 17 does not have that hook, so v6 cannot run on it. Upgrade React before upgrading RSuite, and check that other UI packages in the project also support React 18.

## 109: How does tree-shaking work with RSuite?

The package has an ES module build with `module` set to `esm/index.js`, and its `sideEffects` list covers only the style files. A bundler can therefore drop components you do not import, as long as you import them by name from `rsuite`. The package defines a `size-limit` budget for the full browser bundle of 300 kB gzipped, so measure your own bundle after you add or remove components.

## 110: What does the sideEffects field mean for styles?

It tells the bundler which files may run code when they are imported, and RSuite lists its style files there. The bundler keeps those style imports even when no JavaScript is used from them. If a style is dropped by mistake, check the build output for the CSS file, because the components will render without their look.

## 111: How does Table handle large data sets?

`Table` is built on `rsuite-table`, and RSuite lists `react-window` among its dependencies. For long data, give the table a fixed `height` and a stable `rowKey`, and profile with your real data before you rely on it. Keep the rows themselves light: avoid heavy components inside each `Cell`, because every visible row renders them.

## 112: When should you use a resolver instead of a Schema model in Form?

Use `model` when the validation rules are already written as RSuite schema types, and the form only needs field-level checks. Use `resolver` when a shared schema already exists in Zod or Yup, or when you need asynchronous checks that call the server. The resolver approach keeps one source of truth for the backend and the form, but the errors come back as a plain map, so you map them to field names yourself.

## 113: Can async validation show stale errors?

RSuite v6.3.0 fixed cases where an old asynchronous validation result could appear after the form was reset or a field was removed. The fix discards results from earlier requests. Still, design async validators to be cancelable and keyed by the current value, so a slow response for an old input cannot overwrite a newer error.

## 114: What happens with IME input in RSuite text fields?

Input methods, such as Japanese or Chinese keyboards, compose text before it is committed. v6.3.0 avoids selecting a picker item or submitting a text value while the composition is still open. If you write your own key handlers on top of RSuite inputs, check `event.nativeEvent.isComposing` before you treat Enter as a submit.

## 115: What accessibility work does RSuite 6.3 include?

RSuite respects the reduced motion preference, supports keyboard navigation in the time columns of a calendar and links tooltips to their triggers. `Form.ErrorSummary` moves focus to a chosen field, which helps screen reader users. Test each custom component you build on top of RSuite with a keyboard and a screen reader, because a wrapper can break the focus order even when the library is correct.

## 116: How do you render RSuite on the server with per-request styles?

Create a registry with `createStyleRegistry()` for each request, and wrap the app in `StyleRegistry` with that registry. The registry collects the styles that system props generate for that render, so one request's styles do not leak into another's. Send the collected styles with the HTML response, as your framework's style collection step expects.

```tsx
import { createStyleRegistry, StyleRegistry } from "rsuite";

export function renderApp(App: React.ComponentType) {
  const registry = createStyleRegistry();
  return (
    <StyleRegistry registry={registry}>
      <App />
    </StyleRegistry>
  );
}
```

## 117: How do you use RSuite under a strict Content Security Policy?

Pass the server nonce to `CustomProvider` through the `csp` prop, as `csp={{ nonce }}`. The docs say the nonce covers the inline styles that `@rsuite/icons` needs for icon animations. The `disableInlineStyles` prop turns inline styles off, but check the affected components visually before you use it, because some styles may then be missing.

## 118: What causes hydration warnings with RSuite pickers?

A picker that reads the current time or a locale on the server can render different text than on the client. A common case is a `DatePicker` whose value comes from `new Date()` during render. Compute the value in an effect or pass it from the server, so the first client render matches the HTML.

## 119: How do you create a theme beyond light, dark and high-contrast?

Set the variables for your own palette under a scoped class, starting from the variables of the built-in theme you are closest to. The variables cascade from the scope, so one page can use a brand palette while the rest of the app stays on the default. Check the contrast of every text and background pair, because a custom palette can break the accessibility the built-in themes provide.

## 120: How do the three built-in themes differ for custom CSS?

Each theme defines its own set of CSS variables for backgrounds, text, borders and buttons. Custom CSS should refer to the variables, not fixed colors, so the rules follow the theme. Overrides written as hex values stay the same in every theme, which breaks dark mode for those elements.

## 121: What does the v6.3.0 ColorPicker add?

`ColorPicker` supports sRGB colors, opacity, presets and entry in HEX, RGB or HSL format. The format switch keeps the input in place, and a form can submit the value through the native form attribute. Store the value in one format in your data, and convert when you display it, so the stored value does not depend on the UI choice.

## 122: How does useAsyncSearch avoid outdated results?

`useAsyncSearch` takes a controlled `query` and a `search` function that receives an `AbortSignal`. When the query changes, the hook aborts the previous request and starts a new one, so older responses are ignored. Pass the signal to `fetch` inside `search`, and set `enabled` to `false` to stop searching and clear the results.

## 123: How does useClipboard report success?

The hook returns `copy`, which writes the text and resolves to `true` when the clipboard write succeeds, plus a `copied` flag that resets after a timeout. The `timeout` option sets that delay in milliseconds, and `0` turns off the automatic reset. Use the flag to change the button label, and check the returned error for failures such as a denied permission.

```tsx
import { Button, useClipboard } from "rsuite";

export default function CopyLink({ url }: { url: string }) {
  const { copy, copied } = useClipboard({ timeout: 2000 });
  return (
    <Button onClick={() => copy(url)}>{copied ? "Copied" : "Copy link"}</Button>
  );
}
```

## 124: What does useLocaleSearch do?

`useLocaleSearch` matches local records against a query in a way that respects the current locale. It is useful for searching a list you already have in memory, such as a list of countries, without calling a server. Use it with `useAsyncSearch` when the list is local for some inputs and remote for others.

## 125: How does autoLoading handle errors on Button?

`autoLoading` shows the loading state while the handler's promise is pending, and it clears the state when the promise settles. A rejected promise is passed to `onClickError`, so you can show a message there. Catch errors inside the handler when you need a specific message for one action, and keep `onClickError` for the shared handling.

## 126: How do you call validation or reset from outside a Form?

Attach a ref to the `Form` and call the instance methods. `check` runs synchronous validation and returns a boolean, `checkAsync` waits for the resolver, `reset` restores the default values and `cleanErrors` removes messages. Use the ref when a parent button needs to validate a form it does not own, and keep the ref calls out of the render path.

```tsx
import { useRef } from "react";
import { Button, Form, FormInstance, Input } from "rsuite";

export default function Editor() {
  const formRef = useRef<FormInstance>(null);
  return (
    <>
      <Form ref={formRef} formDefaultValue={{ title: "" }}>
        <Form.Control name="title" accepter={Input} />
      </Form>
      <Button onClick={() => formRef.current?.reset()}>Discard</Button>
    </>
  );
}
```

## 127: What is the difference between formValue and formDefaultValue?

`formValue` makes the form controlled, so the parent owns the data and must update it in `onChange`. `formDefaultValue` seeds an uncontrolled form, and the form keeps its own state after the first render. Pick the controlled version when other parts of the page read the values, and the uncontrolled one for simple forms that only submit once.

## 128: How do you design a multi-step wizard with Form?

Keep one `formValue` for the whole wizard, so the data survives when the user moves between steps. Validate only the fields of the current step by using `checkForField` or by building a schema for each step. Run the full validation before the final submit, because a step can be skipped by a back button or a direct link.

## 129: How do you keep a large form fast?

Define the schema model and resolver outside the component, so they are not rebuilt on every render. Update only the field that changed by keeping the value as state and using `onChange` with the new value. Split the form into smaller components when the parts update independently, and profile with React DevTools before adding `memo` in many places.

## 130: How do server-side validation errors reach the right fields?

Map the server response to the field names, then pass that object to `formError` so the form shows it. Clear the server errors when the user edits the field, or they stay on screen after the problem is fixed. Keep the client rules for fast feedback and treat the server as the source of truth for uniqueness and permission checks.

```tsx
import { Form, Input } from "rsuite";
import { useState } from "react";

export default function SignupForm() {
  const [serverErrors, setServerErrors] = useState<Record<string, string>>({});
  const [value, setValue] = useState({ email: "" });

  return (
    <Form
      formValue={value}
      onChange={(next) => {
        setValue(next as typeof value);
        setServerErrors({});
      }}
      formError={serverErrors}
      onSubmit={async (v) => {
        const res = await fetch("/api/signup", {
          method: "POST",
          body: JSON.stringify(v),
        });
        if (!res.ok) setServerErrors(await res.json());
      }}
    >
      <Form.Control name="email" accepter={Input} />
    </Form>
  );
}
```

## 131: Why choose RSuite Table over a headless table library?

RSuite Table gives you styled columns, sorting, resizing and expansion with the library's theme, so the screens match the rest of the app with little work. A headless library gives more control over markup and behavior, but you write the styling and the accessibility details yourself. Choose RSuite when the design system is already RSuite, and a headless option when the table needs an unusual layout.

## 132: How do you show expanded row content in Table?

Pass a `renderRowExpanded` function that receives the row and returns the content to show under it. Keep the expanded content light, because it renders for each open row. Store the open row keys in state if other controls must expand or collapse rows.

```tsx
import { Table } from "rsuite";

const { Column, HeaderCell, Cell } = Table;

<Table
  data={orders}
  rowKey="id"
  renderRowExpanded={(row) => <div>Items: {row?.items.length}</div>}
>
  <Column flexGrow={1}>
    <HeaderCell>Order</HeaderCell>
    <Cell dataKey="id" />
  </Column>
</Table>;
```

## 133: What causes pickers to render behind a Modal or inside a clipped container?

Popups are positioned over the page, and a parent with `overflow: hidden` or a higher stacking context can clip them. The fix is usually to render the popup in a container that sits above the modal, or to adjust the stacking order with the `--rs-zindex-modal` variable and related z-index variables. Test pickers inside every dialog and drawer in the app, because the fix often depends on where the picker sits.

## 134: How should you handle time zones with DatePicker?

A `Date` object holds one instant, and the picker shows it in the user's local time zone. Store date-only values as strings such as `2026-12-27` when no time matters, and convert them only at the edges. Sending a `Date` to the server as an ISO string keeps the instant, but a date-only field can shift by one day when parsed in a different zone.

## 135: What does an inclusive date range mean in DateRangePicker?

Both ends of the range are usually dates the user picked, and the value is the pair of those dates. Decide in your code whether the end date counts as a full day, because a timestamp at midnight excludes most of that day. Compare ranges by day rather than by time when the business rule is about days.

## 136: How do you keep long CheckPicker lists usable?

Keep `searchable` enabled, which is the default, so the user can narrow the list, and load the options from the server with `useAsyncSearch` when the full list is too big to ship. Keep the value as an array of keys and map them to labels for display, so the stored state stays small. Measure the popup with a long list, because the rendering cost grows with the number of options.

## 137: How does the theme cascade work with several CSS imports?

Styles from later imports override earlier ones when the selectors have the same specificity, so load the RSuite stylesheet first and your overrides after it. A declaration on `:root` and one on `.billing-page` have equal specificity, so the order matters for them. Inside the page, the class sets the variable on a closer element, and the nearest declaration wins for everything below it, which makes a scoped override predictable.

## 138: How do you avoid a flash of the wrong theme on server-rendered pages?

Read the saved theme on the server, from a cookie for example, and pass it to `CustomProvider` during the first render. Set it before the client hydrates, so the first paint uses the right palette. A theme chosen only in client code shows the default first, and users see the change happen.

## 139: What are the trade-offs of importing the full RSuite stylesheet?

The full stylesheet is convenient and covers every component, but it adds CSS the page may never use. Import it once in the app entry for most projects. Measure the CSS size with your bundler before you split it, because the savings are small for many apps and the setup cost is real.

## 140: How do you test code that relies on resize and layout?

Some RSuite components measure their container, and RSuite depends on `@juggle/resize-observer`. In jsdom, layout does not exist, so tests for tables and responsive pickers may need mocks for sizes or `matchMedia`. Test the behavior you own, such as the callback values, and keep layout checks for a browser test.

## 141: What security points apply to RSuite forms?

RSuite renders text through React, so values are escaped unless you pass HTML yourself. Avoid `dangerouslySetInnerHTML` inside `Cell` renderers or labels. Validation in the browser improves the user experience but does not protect the server, so the API must validate every field again.

## 142: How do you design a white-label product with RSuite?

Keep one RSuite build, and move each brand's colors, radius and font values into CSS variables under a brand class or a `:root` block that the brand loads. The components then follow the brand without a different build. Test contrast for each brand, because a palette that works for one brand may fail for another.

## 143: What is the difference between theme and CSS variable overrides?

`theme` switches RSuite's built-in palette among `light`, `dark` and `high-contrast`. CSS variables change individual values, such as the primary color, inside that palette. Use `theme` for the mode the user chooses, and variables for brand or product colors that apply in every mode.

## 144: How would you debug a Form that does not show an error?

Check that the `name` of `Form.Control` matches a key in the schema or in the resolver result, because a mismatched name produces no error. Confirm `checkTrigger` runs on the event you expect, and read the `formError` object in `onCheck`. Remove the custom `accepter` temporarily, to see whether the component is passing the error on.

## 145: How do you handle a long-running Button action safely?

Use `autoLoading` so the button blocks repeat clicks while the promise is pending. Add a server-side guard as well, because a double submit can come from another tab or a retry. Show the outcome with a `Message` or `toaster.push`, so the user knows whether the change was saved.

## 146: How would you choose between Form.Stack, Stack and Grid for a settings page?

Use `Form.Stack` for the fields inside a form, because it spaces the labels and controls. Use `Stack` for spacing between groups of content, such as a section header and its panel. Use `Grid` and `Row`/`Col` when the settings sit in columns that change with the screen width.

## 147: How would you handle a page that uses many pickers with different locales?

The locale belongs to `CustomProvider`, so one page has one locale at a time. For a single section that needs another language, wrap it in a second provider with its own `locale`. Format any text you build yourself with the same locale, so the labels and pickers agree.

## 148: How would you add a command palette to an admin app?

Use `CommandPalette` with a list of commands grouped by area, such as navigation and actions. Each command should use a label and keywords that users are likely to type. For large or remote data, supply your own results and load them as the user types, rather than filtering a huge static list.

## 149: How would you keep an RSuite app upgradeable after a minor release?

Pin the minor version, read the release notes for each change, and rely on the documented props rather than on class names. Remove deprecated props as soon as the console warns about them, because the v6 migration showed that removals arrive in major versions. Run your form, table and picker tests after each upgrade.

## 150: How would you explain the main decision when adopting RSuite for a new product?

RSuite gives a complete set of styled components, forms, pickers and tables in one package, with theming through CSS variables and locale support in `CustomProvider`. The trade-offs are the React 18 requirement, the SCSS and CSS variable model that replaced Less in v6, and a visual style that shapes the product. Choose it when the team wants a single consistent system and accepts those constraints, and compare it with a headless library when the design must be custom.
