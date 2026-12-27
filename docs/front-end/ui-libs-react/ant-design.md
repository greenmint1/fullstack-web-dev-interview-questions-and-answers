# Ant Design Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 Ant Design interview questions with answers: 50 easy, 50 moderate and 50 advanced. The answers target Ant Design 6 (antd 6.7, the current major line) used with React function components and hooks. Code examples use JavaScript and JSX, and the Ant Design docs remain the reference for exact prop lists in each release.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Ant Design?](#1-what-is-ant-design)
- [2: How do you install Ant Design?](#2-how-do-you-install-ant-design)
- [3: How do you import an Ant Design component?](#3-how-do-you-import-an-ant-design-component)
- [4: Do you need to import a CSS file for Ant Design?](#4-do-you-need-to-import-a-css-file-for-ant-design)
- [5: What is ConfigProvider?](#5-what-is-configprovider)
- [6: How do you change the language of built-in text?](#6-how-do-you-change-the-language-of-built-in-text)
- [7: How do you change the primary color of the theme?](#7-how-do-you-change-the-primary-color-of-the-theme)
- [8: What are design tokens in Ant Design?](#8-what-are-design-tokens-in-ant-design)
- [9: How do you turn on dark mode?](#9-how-do-you-turn-on-dark-mode)
- [10: What does the compact algorithm do?](#10-what-does-the-compact-algorithm-do)
- [11: What button types does Ant Design provide?](#11-what-button-types-does-ant-design-provide)
- [12: How do you show a loading state on a Button?](#12-how-do-you-show-a-loading-state-on-a-button)
- [13: Which input components does Ant Design offer?](#13-which-input-components-does-ant-design-offer)
- [14: What is the Form component?](#14-what-is-the-form-component)
- [15: What does Form.Item do?](#15-what-does-formitem-do)
- [16: How do you handle a form submit?](#16-how-do-you-handle-a-form-submit)
- [17: How do you add validation rules to a field?](#17-how-do-you-add-validation-rules-to-a-field)
- [18: What is onFinishFailed used for?](#18-what-is-onfinishfailed-used-for)
- [19: What does initialValues do on a Form?](#19-what-does-initialvalues-do-on-a-form)
- [20: What is Form.useForm?](#20-what-is-formuseform)
- [21: How do you set a field value from code?](#21-how-do-you-set-a-field-value-from-code)
- [22: How do you reset a form?](#22-how-do-you-reset-a-form)
- [23: What is the layout prop on Form?](#23-what-is-the-layout-prop-on-form)
- [24: How do you bind a Switch or Checkbox inside a Form.Item?](#24-how-do-you-bind-a-switch-or-checkbox-inside-a-formitem)
- [25: What is the Select component?](#25-what-is-the-select-component)
- [26: How do you allow multiple selections in Select?](#26-how-do-you-allow-multiple-selections-in-select)
- [27: How do you use dates with DatePicker?](#27-how-do-you-use-dates-with-datepicker)
- [28: What does Table need to render rows?](#28-what-does-table-need-to-render-rows)
- [29: How do you define a Table column?](#29-how-do-you-define-a-table-column)
- [30: How does Table paging work by default?](#30-how-does-table-paging-work-by-default)
- [31: What is the open prop on Modal?](#31-what-is-the-open-prop-on-modal)
- [32: What is Modal.confirm?](#32-what-is-modalconfirm)
- [33: How do you show a short message to the user?](#33-how-do-you-show-a-short-message-to-the-user)
- [34: How does notification differ from message?](#34-how-does-notification-differ-from-message)
- [35: What are the parts of the Layout component?](#35-what-are-the-parts-of-the-layout-component)
- [36: How do you build a navigation menu?](#36-how-do-you-build-a-navigation-menu)
- [37: What does Breadcrumb do?](#37-what-does-breadcrumb-do)
- [38: How do you create tabs?](#38-how-do-you-create-tabs)
- [39: What does Space do?](#39-what-does-space-do)
- [40: What are Row and Col?](#40-what-are-row-and-col)
- [41: What is the Flex component?](#41-what-is-the-flex-component)
- [42: Where do icons come from?](#42-where-do-icons-come-from)
- [43: What does Card do?](#43-what-does-card-do)
- [44: What does Typography provide?](#44-what-does-typography-provide)
- [45: How do you show a loading overlay?](#45-how-do-you-show-a-loading-overlay)
- [46: What is Alert used for?](#46-what-is-alert-used-for)
- [47: What do Tag, Badge and Avatar do?](#47-what-do-tag-badge-and-avatar-do)
- [48: What is the Drawer component?](#48-what-is-the-drawer-component)
- [49: How do you ask the user to confirm an action inline?](#49-how-do-you-ask-the-user-to-confirm-an-action-inline)
- [50: How does Upload work?](#50-how-does-upload-work)

### Moderate Questions (51-100)

- [51: How do you read the theme values inside a component?](#51-how-do-you-read-the-theme-values-inside-a-component)
- [52: How do you override the style of one component type across the app?](#52-how-do-you-override-the-style-of-one-component-type-across-the-app)
- [53: How do you nest themes for one section of a page?](#53-how-do-you-nest-themes-for-one-section-of-a-page)
- [54: How do you make a dynamic form list, such as adding several phone numbers?](#54-how-do-you-make-a-dynamic-form-list-such-as-adding-several-phone-numbers)
- [55: Why does Form.List need a key on each field?](#55-why-does-formlist-need-a-key-on-each-field)
- [56: How do you show a field that depends on another field?](#56-how-do-you-show-a-field-that-depends-on-another-field)
- [57: What does Form.useWatch do?](#57-what-does-formusewatch-do)
- [58: How do you validate a field against another field, such as a password confirmation?](#58-how-do-you-validate-a-field-against-another-field-such-as-a-password-confirmation)
- [59: How do you validate a form before running a custom action?](#59-how-do-you-validate-a-form-before-running-a-custom-action)
- [60: How do you scroll to the first invalid field?](#60-how-do-you-scroll-to-the-first-invalid-field)
- [61: What does the Table rowSelection prop do?](#61-what-does-the-table-rowselection-prop-do)
- [62: How do you control pagination in a Table?](#62-how-do-you-control-pagination-in-a-table)
- [63: How do you sort and filter a Table on the server?](#63-how-do-you-sort-and-filter-a-table-on-the-server)
- [64: How do you sort rows on the client side?](#64-how-do-you-sort-rows-on-the-client-side)
- [65: How do you show extra content for each row?](#65-how-do-you-show-extra-content-for-each-row)
- [66: How do you make a Table scroll while its header stays visible?](#66-how-do-you-make-a-table-scroll-while-its-header-stays-visible)
- [67: How do you render very large tables?](#67-how-do-you-render-very-large-tables)
- [68: How do you show a summary row at the bottom of a Table?](#68-how-do-you-show-a-summary-row-at-the-bottom-of-a-table)
- [69: How do you add a search box that loads options from an API?](#69-how-do-you-add-a-search-box-that-loads-options-from-an-api)
- [70: What is the difference between Select and AutoComplete?](#70-what-is-the-difference-between-select-and-autocomplete)
- [71: When would you use Cascader or TreeSelect?](#71-when-would-you-use-cascader-or-treeselect)
- [72: How do you use Upload with a controlled file list?](#72-how-do-you-use-upload-with-a-controlled-file-list)
- [73: How do you upload a file to your own server?](#73-how-do-you-upload-a-file-to-your-own-server)
- [74: How do you restrict which file types Upload accepts?](#74-how-do-you-restrict-which-file-types-upload-accepts)
- [75: How do you pick a date range?](#75-how-do-you-pick-a-date-range)
- [76: What is the difference between the static message API and App.useApp?](#76-what-is-the-difference-between-the-static-message-api-and-appuseapp)
- [77: How do you use Modal.useModal?](#77-how-do-you-use-modalusemodal)
- [78: What does destroyOnClose do on a Modal?](#78-what-does-destroyonclose-do-on-a-modal)
- [79: How do you change the drawer or modal size?](#79-how-do-you-change-the-drawer-or-modal-size)
- [80: How do you add custom styling to an Ant Design component?](#80-how-do-you-add-custom-styling-to-an-ant-design-component)
- [81: How do you set the layout direction for right to left languages?](#81-how-do-you-set-the-layout-direction-for-right-to-left-languages)
- [82: How do you make a responsive sidebar layout?](#82-how-do-you-make-a-responsive-sidebar-layout)
- [83: How do you keep the selected menu item in sync with the URL?](#83-how-do-you-keep-the-selected-menu-item-in-sync-with-the-url)
- [84: How do you build a nested menu?](#84-how-do-you-build-a-nested-menu)
- [85: How do you make a Form with a vertical layout and a fixed label width?](#85-how-do-you-make-a-form-with-a-vertical-layout-and-a-fixed-label-width)
- [86: How do you disable a whole form at once?](#86-how-do-you-disable-a-whole-form-at-once)
- [87: How do you handle async submit errors from the server?](#87-how-do-you-handle-async-submit-errors-from-the-server)
- [88: How do you set a default theme from the user's system preference?](#88-how-do-you-set-a-default-theme-from-the-users-system-preference)
- [89: What is the difference between theme.token and theme.components?](#89-what-is-the-difference-between-themetoken-and-themecomponents)
- [90: How do you use a custom font across Ant Design components?](#90-how-do-you-use-a-custom-font-across-ant-design-components)
- [91: How do you make a Table row clickable?](#91-how-do-you-make-a-table-row-clickable)
- [92: How do you control the table's column widths?](#92-how-do-you-control-the-tables-column-widths)
- [93: What does the Table rowKey prop do?](#93-what-does-the-table-rowkey-prop-do)
- [94: How do you download a table as a CSV file?](#94-how-do-you-download-a-table-as-a-csv-file)
- [95: How do you show a skeleton while data loads?](#95-how-do-you-show-a-skeleton-while-data-loads)
- [96: How do you show a count or statistic on a dashboard?](#96-how-do-you-show-a-count-or-statistic-on-a-dashboard)
- [97: How do you make a Steps component show progress through a wizard?](#97-how-do-you-make-a-steps-component-show-progress-through-a-wizard)
- [98: How do you add a tooltip to a disabled button?](#98-how-do-you-add-a-tooltip-to-a-disabled-button)
- [99: How do you test a component that uses Ant Design in Jest or Vitest?](#99-how-do-you-test-a-component-that-uses-ant-design-in-jest-or-vitest)
- [100: How do you query Ant Design components in a test?](#100-how-do-you-query-ant-design-components-in-a-test)

### Advanced Questions (101-150)

- [101: How does the CSS-in-JS engine in Ant Design work?](#101-how-does-the-css-in-js-engine-in-ant-design-work)
- [102: How does the token pipeline turn seed values into component styles?](#102-how-does-the-token-pipeline-turn-seed-values-into-component-styles)
- [103: What changes when cssVar is enabled?](#103-what-changes-when-cssvar-is-enabled)
- [104: What does zeroRuntime mode do, and what does it cost?](#104-what-does-zeroruntime-mode-do-and-what-does-it-cost)
- [105: How do you run two Ant Design apps on one page without style clashes?](#105-how-do-you-run-two-ant-design-apps-on-one-page-without-style-clashes)
- [106: How do you use Ant Design with Tailwind CSS?](#106-how-do-you-use-ant-design-with-tailwind-css)
- [107: How do you use Ant Design with the Next.js App Router?](#107-how-do-you-use-ant-design-with-the-nextjs-app-router)
- [108: Why do styles flash or go missing when you server render Ant Design?](#108-why-do-styles-flash-or-go-missing-when-you-server-render-ant-design)
- [109: What causes hydration mismatch errors with Ant Design?](#109-what-causes-hydration-mismatch-errors-with-ant-design)
- [110: How does tree shaking work with Ant Design?](#110-how-does-tree-shaking-work-with-ant-design)
- [111: How do you reduce the bundle size of a page that uses heavy components?](#111-how-do-you-reduce-the-bundle-size-of-a-page-that-uses-heavy-components)
- [112: How does Form decide what to re-render?](#112-how-does-form-decide-what-to-re-render)
- [113: How do you keep a large Table fast?](#113-how-do-you-keep-a-large-table-fast)
- [114: What race condition appears when a Table fetches data on each filter change?](#114-what-race-condition-appears-when-a-table-fetches-data-on-each-filter-change)
- [115: What is the difference between controlled and uncontrolled components in Ant Design?](#115-what-is-the-difference-between-controlled-and-uncontrolled-components-in-ant-design)
- [116: How do you build a custom control that works inside Form.Item?](#116-how-do-you-build-a-custom-control-that-works-inside-formitem)
- [117: What value shape does Select use, and when do you need labelInValue?](#117-what-value-shape-does-select-use-and-when-do-you-need-labelinvalue)
- [118: How should you store dates from a DatePicker in an API request?](#118-how-should-you-store-dates-from-a-datepicker-in-an-api-request)
- [119: How do you normalize form values before submit?](#119-how-do-you-normalize-form-values-before-submit)
- [120: How do you auto save a form draft?](#120-how-do-you-auto-save-a-form-draft)
- [121: How do you handle accessibility in an Ant Design form?](#121-how-do-you-handle-accessibility-in-an-ant-design-form)
- [122: How does focus work inside Modal and Drawer?](#122-how-does-focus-work-inside-modal-and-drawer)
- [123: How do you make Ant Design text localized for your own strings?](#123-how-do-you-make-ant-design-text-localized-for-your-own-strings)
- [124: How do you handle right to left styles in custom CSS?](#124-how-do-you-handle-right-to-left-styles-in-custom-css)
- [125: How do you manage a theme for several brands in one app?](#125-how-do-you-manage-a-theme-for-several-brands-in-one-app)
- [126: What is zIndexPopupBase used for?](#126-what-is-zindexpopupbase-used-for)
- [127: When should you use getPopupContainer?](#127-when-should-you-use-getpopupcontainer)
- [128: How do you handle errors thrown inside a Form submit handler?](#128-how-do-you-handle-errors-thrown-inside-a-form-submit-handler)
- [129: What goes wrong when you call a static message function during render?](#129-what-goes-wrong-when-you-call-a-static-message-function-during-render)
- [130: How do you test Select and DatePicker with Testing Library?](#130-how-do-you-test-select-and-datepicker-with-testing-library)
- [131: How do you test form validation messages?](#131-how-do-you-test-form-validation-messages)
- [132: How do you make a Table keep selections across pages?](#132-how-do-you-make-a-table-keep-selections-across-pages)
- [133: How do you migrate from Ant Design 5 to 6?](#133-how-do-you-migrate-from-ant-design-5-to-6)
- [134: What changed in Input.Search in version 6?](#134-what-changed-in-inputsearch-in-version-6)
- [135: How do you move a project from Moment to Day.js?](#135-how-do-you-move-a-project-from-moment-to-dayjs)
- [136: How do you move from Less variables to tokens?](#136-how-do-you-move-from-less-variables-to-tokens)
- [137: Why is it risky to override Ant Design class names directly?](#137-why-is-it-risky-to-override-ant-design-class-names-directly)
- [138: How do you decide between a Modal and a Drawer?](#138-how-do-you-decide-between-a-modal-and-a-drawer)
- [139: Why does Ant Design use a form store instead of plain React state?](#139-why-does-ant-design-use-a-form-store-instead-of-plain-react-state)
- [140: How would you debug a dashboard that loads slowly with several tables?](#140-how-would-you-debug-a-dashboard-that-loads-slowly-with-several-tables)
- [141: How would you speed up a form with about 200 fields?](#141-how-would-you-speed-up-a-form-with-about-200-fields)
- [142: How do you upload a large file with progress and retries?](#142-how-do-you-upload-a-large-file-with-progress-and-retries)
- [143: How do you keep a Table selection and its bulk actions correct after a delete?](#143-how-do-you-keep-a-table-selection-and-its-bulk-actions-correct-after-a-delete)
- [144: How do you build an app shell that several micro frontends share?](#144-how-do-you-build-an-app-shell-that-several-micro-frontends-share)
- [145: How do you mount Ant Design components in a non-React host page?](#145-how-do-you-mount-ant-design-components-in-a-non-react-host-page)
- [146: How do you stop user content from causing XSS through Ant Design?](#146-how-do-you-stop-user-content-from-causing-xss-through-ant-design)
- [147: How do you add a Content Security Policy to Ant Design?](#147-how-do-you-add-a-content-security-policy-to-ant-design)
- [148: Why does client side validation not make a form secure?](#148-why-does-client-side-validation-not-make-a-form-secure)
- [149: How should you pin antd and its related packages?](#149-how-should-you-pin-antd-and-its-related-packages)
- [150: How would you design a reusable admin shell with Ant Design for a team of ten developers?](#150-how-would-you-design-a-reusable-admin-shell-with-ant-design-for-a-team-of-ten-developers)

---

# Easy Questions (1-50)

## 1: What is Ant Design?

Ant Design (antd) is an open source React UI library with a large set of ready-made components such as tables, forms, menus, modals and date pickers. It follows a design language for enterprise web apps and ships with theming, internationalization and accessibility support out of the box.

## 2: How do you install Ant Design?

Install the `antd` package with npm, yarn or pnpm. React and React DOM are peer dependencies, so your project needs them too.

```bash
npm install antd
```

## 3: How do you import an Ant Design component?

Import named exports from the `antd` package. Modern builds tree-shake the library, so only the components you use end up in the bundle.

```jsx
import { Button, Input } from "antd";

export default function SearchBar() {
  return (
    <>
      <Input placeholder="Search" />
      <Button type="primary">Go</Button>
    </>
  );
}
```

## 4: Do you need to import a CSS file for Ant Design?

No. Since version 5, styles are generated with CSS-in-JS and injected at runtime, so you don't import a stylesheet to get the components styled. The `antd/dist/reset.css` file is optional. It only resets some browser defaults.

## 5: What is ConfigProvider?

`ConfigProvider` is a wrapper component that sets global options for every Ant Design component inside it. You use it to set the locale, the theme, the text direction and default props for some components. Nested providers override the values of their parents.

```jsx
import { ConfigProvider } from "antd";

export default function App({ children }) {
  return <ConfigProvider componentSize="middle">{children}</ConfigProvider>;
}
```

## 6: How do you change the language of built-in text?

Import a locale object from `antd/locale` and pass it to `ConfigProvider` through the `locale` prop. English is the default. The locale changes text such as pagination labels, date picker month names and empty-state messages.

```jsx
import { ConfigProvider } from "antd";
import zhCN from "antd/locale/zh_CN";

export default function App({ children }) {
  return <ConfigProvider locale={zhCN}>{children}</ConfigProvider>;
}
```

## 7: How do you change the primary color of the theme?

Pass a `theme` object to `ConfigProvider` with a `token` key. Tokens are named values such as `colorPrimary`, `borderRadius` and `fontSize`. Changing one seed token updates every component that depends on it.

```jsx
import { ConfigProvider } from "antd";

export default function App({ children }) {
  return (
    <ConfigProvider
      theme={{ token: { colorPrimary: "#722ed1", borderRadius: 4 } }}
    >
      {children}
    </ConfigProvider>
  );
}
```

## 8: What are design tokens in Ant Design?

Design tokens are the values that describe the look of the UI, such as colors, spacing, font sizes and radii. Ant Design groups them into seed tokens (the base values you set), map tokens (derived values) and alias tokens (named values that components read). You can read the current values in your own code with the `theme.useToken` hook.

## 9: How do you turn on dark mode?

Import the `theme` object from `antd` and set `theme.darkAlgorithm` as the `algorithm` in the theme prop of `ConfigProvider`. Ant Design computes a dark palette from the seed tokens.

```jsx
import { ConfigProvider, theme } from "antd";

export default function App({ children }) {
  return (
    <ConfigProvider theme={{ algorithm: theme.darkAlgorithm }}>
      {children}
    </ConfigProvider>
  );
}
```

## 10: What does the compact algorithm do?

`theme.compactAlgorithm` reduces the paddings and heights of components, so more content fits on the screen. You can combine it with the dark algorithm by passing an array: `algorithm: [theme.darkAlgorithm, theme.compactAlgorithm]`.

## 11: What button types does Ant Design provide?

The `type` prop accepts `primary`, `default`, `dashed`, `text` and `link`. Other props such as `danger`, `ghost`, `size`, `shape`, `icon`, `loading` and `disabled` change how the button looks or behaves. Check the docs for your version, since newer releases add variant and color props to Button.

## 12: How do you show a loading state on a Button?

Set the `loading` prop to `true`. The button shows a spinner and ignores clicks while the request runs. A common pattern is to store a boolean in state and flip it around an async call.

```jsx
import { useState } from "react";
import { Button } from "antd";

export default function SaveButton({ onSave }) {
  const [saving, setSaving] = useState(false);

  async function handleClick() {
    setSaving(true);
    try {
      await onSave();
    } finally {
      setSaving(false);
    }
  }

  return (
    <Button type="primary" loading={saving} onClick={handleClick}>
      Save
    </Button>
  );
}
```

## 13: Which input components does Ant Design offer?

`Input` is the single line text field. `Input.Password` masks the value and adds a visibility toggle. `Input.TextArea` is a multi line field, and `Input.Search` adds a search button. `Input.Search` fires `onSearch` when the user presses Enter or clicks the button.

## 14: What is the Form component?

`Form` is a wrapper that collects values from its child fields, validates them and calls a submit handler. It is built around `Form.Item`, which connects one control to a field name. You can use it without a state library because Ant Design keeps the field state inside the form store.

## 15: What does Form.Item do?

`Form.Item` adds a label, layout and validation messages around a control. Its `name` prop links the control to a field in the form store. Without `name`, the item only renders the layout and is not part of the submitted values.

## 16: How do you handle a form submit?

Pass a function to the `onFinish` prop of `Form`. Ant Design calls it with an object that holds the values of all named fields, but only after every field passes its validation rules.

```jsx
import { Button, Form, Input } from "antd";

export default function LoginForm() {
  function handleFinish(values) {
    console.log("submitted", values);
  }

  return (
    <Form onFinish={handleFinish} layout="vertical">
      <Form.Item name="username" label="Username">
        <Input />
      </Form.Item>
      <Button type="primary" htmlType="submit">
        Log in
      </Button>
    </Form>
  );
}
```

## 17: How do you add validation rules to a field?

Pass an array to the `rules` prop of `Form.Item`. Each rule is an object such as `{ required: true, message: 'Enter a name' }`, or `{ type: 'email' }`, or `{ min: 8 }`. A rule can also use a `pattern` regular expression or a custom `validator` function.

## 18: What is onFinishFailed used for?

`onFinishFailed` is called when the user submits the form and at least one field fails validation. It receives an object with `errorFields`, which lists each invalid field and its messages. Use it to log problems or to scroll to the first invalid field.

## 19: What does initialValues do on a Form?

`initialValues` sets the starting values of the fields when the form first mounts. It does not update the fields again after a re-render. To change values later, call `form.setFieldsValue`.

## 20: What is Form.useForm?

`Form.useForm()` is a hook that creates a form instance. You pass the instance to the `form` prop of `Form`, and then you can call methods on it from anywhere in the component. Common methods are `getFieldValue`, `getFieldsValue`, `setFieldsValue`, `validateFields` and `resetFields`.

```jsx
import { Button, Form, Input } from "antd";

export default function ProfileForm() {
  const [form] = Form.useForm();

  function fillDemo() {
    form.setFieldsValue({ name: "Ada Lovelace" });
  }

  return (
    <Form form={form}>
      <Form.Item name="name" label="Name">
        <Input />
      </Form.Item>
      <Button onClick={fillDemo}>Fill demo data</Button>
    </Form>
  );
}
```

## 21: How do you set a field value from code?

Call `form.setFieldsValue({ fieldName: value })` on the form instance from `Form.useForm`. It updates only the fields you pass. To change a single field, call `form.setFieldValue('email', 'a@example.com')` with the field name and the new value.

## 22: How do you reset a form?

Call `form.resetFields()`. It restores every field to its initial value and clears the validation messages. You can pass an array of names to reset only some fields.

## 23: What is the layout prop on Form?

The `layout` prop controls how labels sit next to their controls. The values are `horizontal` (the default), `vertical` (the label sits above the control) and `inline` (all fields share one row). Vertical layout is the usual choice for mobile and narrow screens.

## 24: How do you bind a Switch or Checkbox inside a Form.Item?

These controls use the `checked` prop instead of `value`. Add `valuePropName="checked"` to the `Form.Item` so Ant Design passes the field value to `checked`.

```jsx
<Form.Item name="subscribed" valuePropName="checked">
  <Switch />
</Form.Item>
```

## 25: What is the Select component?

`Select` is a dropdown that lets the user pick one value or several values. You pass the choices with the `options` prop, where each item looks like `{ label: 'Red', value: 'red' }`. Set `showSearch` to filter the list by typing, and `allowClear` to show a clear button.

## 26: How do you allow multiple selections in Select?

Set `mode="multiple"` to pick several values. The value becomes an array. Use `mode="tags"` if the user should also be able to type new values that are not in the list.

## 27: How do you use dates with DatePicker?

The `DatePicker` value is a Day.js object, not a native `Date`. Import `dayjs` to create or format values. Ant Design moved from Moment to Day.js in version 5, so older code that uses Moment objects needs to be converted.

```jsx
import dayjs from "dayjs";
import { DatePicker } from "antd";

export default function DueDate() {
  return <DatePicker defaultValue={dayjs("2026-12-09")} />;
}
```

## 28: What does Table need to render rows?

`Table` needs two main props: `columns` and `dataSource`. `columns` is an array that describes each column, and `dataSource` is the array of row objects. Each row needs a unique key, which the table reads from the `key` field by default or from the field named in `rowKey`.

## 29: How do you define a Table column?

A column object can have a `title`, a `dataIndex` (the key in the row object), a `key` and a `render` function. The `render` function receives the cell value and the row record, and returns what to show.

```jsx
import { Table, Tag } from "antd";

const columns = [
  { title: "Name", dataIndex: "name", key: "name" },
  {
    title: "Status",
    dataIndex: "status",
    key: "status",
    render: (status) => (
      <Tag color={status === "active" ? "green" : "default"}>{status}</Tag>
    ),
  },
];

const dataSource = [
  { key: "1", name: "Mia", status: "active" },
  { key: "2", name: "Leo", status: "invited" },
];

export default function UsersTable() {
  return <Table columns={columns} dataSource={dataSource} />;
}
```

## 30: How does Table paging work by default?

`Table` shows a pagination bar on its own, with 10 rows per page. You change the page size or hide the bar with the `pagination` prop. Set `pagination={false}` to show every row in one list.

## 31: What is the open prop on Modal?

`open` controls whether the modal is visible. Version 5 renamed the old `visible` prop to `open`. Pair it with `onCancel` to close the modal, and with `onOk` to handle the confirm button.

```jsx
import { useState } from "react";
import { Button, Modal } from "antd";

export default function DeleteDialog() {
  const [open, setOpen] = useState(false);

  return (
    <>
      <Button danger onClick={() => setOpen(true)}>
        Delete
      </Button>
      <Modal
        title="Delete item"
        open={open}
        onOk={() => setOpen(false)}
        onCancel={() => setOpen(false)}
      >
        This cannot be undone.
      </Modal>
    </>
  );
}
```

## 32: What is Modal.confirm?

`Modal.confirm` is a static method that opens a confirmation dialog without you writing any JSX for it. It returns an object you can use to close the dialog, and it accepts `title`, `content`, `onOk` and `onCancel`. Static methods are called outside the React render cycle, so they can't read the theme or locale from the nearest `ConfigProvider`. The `App.useApp` hook returns versions of these methods that do read that context.

## 33: How do you show a short message to the user?

Call `message.success`, `message.error`, `message.warning` or `message.info` with the text. The message appears at the top of the page for a few seconds and then closes. Use `message` for short, temporary feedback such as "Saved".

## 34: How does notification differ from message?

`notification` shows a larger box in a corner of the screen, with a title and a longer description. It stays open until the user closes it or a timeout runs out. In version 6, the `title` prop replaces the old `message` prop on notifications.

```jsx
import { notification } from "antd";

notification.open({
  title: "Upload finished",
  description: "Your file is ready to download.",
  placement: "topRight",
});
```

## 35: What are the parts of the Layout component?

The `Layout` component builds the page frame. It has `Layout.Header`, `Layout.Sider`, `Layout.Content` and `Layout.Footer`. Nest them inside each other to create the usual admin layout with a top bar, a side menu and a main area.

## 36: How do you build a navigation menu?

Use the `Menu` component and pass the entries to its `items` prop. Each item has a `key`, a `label` and an optional `icon`. Set `mode="inline"` for a side menu and `mode="horizontal"` for a top bar, and use `selectedKeys` to highlight the current page.

## 37: What does Breadcrumb do?

`Breadcrumb` shows the path to the current page as a row of links. Pass the path as an array to its `items` prop, where each item has a `title` and an optional `href`.

## 38: How do you create tabs?

Pass an array to the `items` prop of `Tabs`. Each object has a unique `key`, a `label` and `children`, which holds the content of the tab. The `onChange` callback runs when the user picks another tab.

## 39: What does Space do?

`Space` puts its children in a row or a column with an even gap between them. Set `size` to control the gap and `orientation` to choose the direction. Versions before 6 used `direction` for this prop, and `split` for the separator.

## 40: What are Row and Col?

`Row` and `Col` make a responsive grid. A row is split into 24 columns, and each `Col` takes a `span` value out of 24. Set breakpoint props such as `xs`, `sm`, `md` and `lg` to change the span at different screen widths, and use `gutter` on `Row` to add space between columns.

```jsx
import { Col, Row } from "antd";

export default function Cards() {
  return (
    <Row gutter={16}>
      <Col xs={24} md={12} lg={8}>
        First card
      </Col>
      <Col xs={24} md={12} lg={8}>
        Second card
      </Col>
      <Col xs={24} md={24} lg={8}>
        Third card
      </Col>
    </Row>
  );
}
```

## 41: What is the Flex component?

`Flex` is a layout helper built on CSS flexbox. Props such as `justify`, `align`, `gap` and `wrap` map to the matching flexbox properties. Use it when you need a simple row or column of items and don't want to write your own CSS.

## 42: Where do icons come from?

Icons live in the `@ant-design/icons` package, and `antd` depends on it. Import the icon you need by name, for example `import { SearchOutlined } from '@ant-design/icons';`, and pass it to the `icon` prop of a Button or to any other component that takes an icon.

## 43: What does Card do?

`Card` is a container with an optional `title`, an `extra` area in the header, and `actions` at the bottom. Put any content inside it as children. It is often used to group a summary, a chart or a form on a dashboard.

## 44: What does Typography provide?

`Typography` exports `Title`, `Text` and `Paragraph`. They style headings and text in one place. Some props add behavior, such as `copyable` for a copy button, `ellipsis` for shortening long text, and `editable` for inline editing.

## 45: How do you show a loading overlay?

Wrap the content in `Spin` and set `spinning` to `true`. The content stays rendered under a translucent layer with a spinner. Use `Spin` for a section of a page and a full screen overlay only when the whole page must wait.

## 46: What is Alert used for?

`Alert` shows a message box for information, success, warning or error states. Set `type`, add a `message` and an optional `description`, and use `showIcon` and `closable` to add an icon and a close button.

## 47: What do Tag, Badge and Avatar do?

`Tag` is a small label for a category or status. `Badge` puts a count or a dot on top of another element, such as an icon or a button. `Avatar` shows a user picture, initials or an icon in a round or square frame.

## 48: What is the Drawer component?

`Drawer` is a panel that slides in from an edge of the screen. Control it with `open` and `onClose`, and set `placement` to `left`, `right`, `top` or `bottom`. Use it for filters, details or edit forms that should not leave the current page.

## 49: How do you ask the user to confirm an action inline?

Wrap a button in `Popconfirm` and set a `title` and an `onConfirm` function. A small popup asks the user to confirm or cancel before the action runs. It is lighter than a full modal for simple actions such as deleting a row.

## 50: How does Upload work?

`Upload` lets the user pick files. By default it posts them to an `action` URL on its own. Return `false` from `beforeUpload` to stop the automatic upload, and keep the selected files in state through `fileList` and `onChange`. Use `customRequest` to send files with your own function, such as `fetch` or Axios.

# Moderate Questions (51-100)

## 51: How do you read the theme values inside a component?

Use the `theme.useToken` hook from `antd`. It returns the current token object, including the values of the active theme, so you can use them in inline styles or in your own CSS-in-JS. It must be called inside a component that sits under `ConfigProvider`.

```jsx
import { theme } from "antd";

export default function Highlight({ children }) {
  const { token } = theme.useToken();
  return <span style={{ color: token.colorPrimary }}>{children}</span>;
}
```

## 52: How do you override the style of one component type across the app?

Set component tokens in the `components` key of the theme. For example, `components: { Button: { borderRadius: 999 } }` changes only the buttons. This is the right place for one-off changes, and it keeps the global seed tokens unchanged.

## 53: How do you nest themes for one section of a page?

Put another `ConfigProvider` inside the page with its own `theme` prop. Ant Design merges the nested tokens with the parent values by default, so you only pass the tokens that change. Set `inherit: false` in the theme prop when you want the section to ignore the parent theme.

## 54: How do you make a dynamic form list, such as adding several phone numbers?

Use `Form.List`. Its child is a function that receives `fields`, `add` and `remove`. Render one `Form.Item` per field and give each item a name array like `[field.name, 'number']` so the values come back as an array of objects.

```jsx
import { Button, Form, Input, Space } from "antd";
import { MinusCircleOutlined, PlusOutlined } from "@ant-design/icons";

export default function PhoneNumbers() {
  return (
    <Form.List name="phones" initialValue={[{ number: "" }]}>
      {(fields, { add, remove }) => (
        <>
          {fields.map((field) => (
            <Space key={field.key} align="baseline">
              <Form.Item name={[field.name, "number"]}>
                <Input placeholder="Phone number" />
              </Form.Item>
              <MinusCircleOutlined onClick={() => remove(field.name)} />
            </Space>
          ))}
          <Button
            type="dashed"
            onClick={() => add({ number: "" })}
            icon={<PlusOutlined />}
          >
            Add phone
          </Button>
        </>
      )}
    </Form.List>
  );
}
```

## 55: Why does Form.List need a key on each field?

Each field returned by `Form.List` has a stable `key` that React needs to track rows when the user removes one. Using the array index as the key can attach the wrong value to a row after a removal. Use `field.key` for the React `key` and `field.name` for the form name.

## 56: How do you show a field that depends on another field?

Use `Form.Item` with `shouldUpdate`, or use the `dependencies` prop, so the item re-validates or re-renders when the other field changes. `shouldUpdate` gives you a render function that receives the form values, which is useful for conditional fields.

```jsx
<Form.Item
  noStyle
  shouldUpdate={(prev, next) => prev.hasCompany !== next.hasCompany}
>
  {({ getFieldValue }) =>
    getFieldValue("hasCompany") ? (
      <Form.Item name="company" label="Company">
        <Input />
      </Form.Item>
    ) : null
  }
</Form.Item>
```

## 57: What does Form.useWatch do?

`Form.useWatch` is a hook that returns the current value of one field, or of a list of fields, and re-renders the component when that value changes. It is cheaper than reading the whole form with `Form.Item shouldUpdate` because it only tracks the field you name. Version 6 also accepts dynamic name paths.

```jsx
const [form] = Form.useForm();
const country = Form.useWatch("country", form);
```

## 58: How do you validate a field against another field, such as a password confirmation?

Use a rule with a `validator` function. It receives the rule and the current value, and it reads the other field through `getFieldValue` from the rule's second argument. Return a promise that rejects with a message if the values don't match.

```jsx
<Form.Item
  name="confirm"
  dependencies={["password"]}
  rules={[
    ({ getFieldValue }) => ({
      validator(_, value) {
        if (!value || getFieldValue("password") === value) {
          return Promise.resolve();
        }
        return Promise.reject(new Error("The two passwords do not match"));
      },
    }),
  ]}
>
  <Input.Password />
</Form.Item>
```

## 59: How do you validate a form before running a custom action?

Call `form.validateFields()` on the form instance. It runs the rules for every field, or for the names you pass, and returns a promise that resolves with the values. When a rule fails, the promise rejects with an object that has `errorFields`. This is useful for a step in a wizard, where you want to check one step before moving to the next.

## 60: How do you scroll to the first invalid field?

Pass `scrollToFirstError` to `Form`. When a submit fails, the form scrolls the first invalid field into view. Use this on long forms, where the error would otherwise be out of sight.

## 61: What does the Table rowSelection prop do?

`rowSelection` adds a checkbox or radio column to the table. It takes `selectedRowKeys` and `onChange`, and optional settings such as `type` (`checkbox` or `radio`) and `getCheckboxProps` to disable some rows. The state lives in your component, so you can use the selected keys for bulk actions.

## 62: How do you control pagination in a Table?

Pass an object to `pagination` that includes `current`, `pageSize`, `total` and `onChange`. When you set `current` and `pageSize`, the table is controlled and only shows the page you pass. This is the usual setup for server side paging, where the server returns one page at a time.

## 63: How do you sort and filter a Table on the server?

Add `sorter: true` or `filters` to the column definitions. The `onChange` callback of the Table receives `pagination`, `filters` and `sorter`. Send those values to your API and set the rows from the response. Without `sorter: true` the table sorts the local array in the browser.

## 64: How do you sort rows on the client side?

Give a column a `sorter` function that compares two records, such as `sorter: (a, b) => a.age - b.age`. The table sorts the array in the browser when the user clicks the header. This works well for small data sets.

## 65: How do you show extra content for each row?

Use the `expandable` prop with an `expandedRowRender` function. The function gets the record and returns the content shown under the row when its arrow is clicked. Set `rowExpandable` to hide the arrow for rows that have nothing to show.

## 66: How do you make a Table scroll while its header stays visible?

Set `scroll={{ y: 400 }}` to limit the height of the body, and `scroll={{ x: 1200 }}` to allow horizontal scrolling for wide tables. Use `sticky` for a header that stays at the top when the page scrolls. Fixed columns use `fixed: 'left'` or `fixed: 'right'`, and newer versions also accept `start` and `end`.

## 67: How do you render very large tables?

Turn on `virtual` so the table only renders the rows that are visible, and give the table a fixed `scroll.y` height. Keep the row count reasonable on the client, and use server paging when the data grows past a few thousand rows.

## 68: How do you show a summary row at the bottom of a Table?

Pass a `summary` function to `Table`. It receives the current page data and returns a `Table.Summary` element. Inside it, `Table.Summary.Row` and `Table.Summary.Cell` render the totals.

## 69: How do you add a search box that loads options from an API?

Use `Select` with `showSearch`, `filterOption={false}` and an `onSearch` handler. Call your API inside `onSearch` and set the options from the response. Debounce the calls so the page doesn't send a request for every key press.

```jsx
import { useMemo, useState } from "react";
import { Select } from "antd";

function debounce(fn, wait) {
  let timer;
  return (...args) => {
    clearTimeout(timer);
    timer = setTimeout(() => fn(...args), wait);
  };
}

export default function UserPicker() {
  const [options, setOptions] = useState([]);

  const search = useMemo(
    () =>
      debounce(async (text) => {
        const res = await fetch(`/api/users?q=${encodeURIComponent(text)}`);
        const users = await res.json();
        setOptions(users.map((u) => ({ label: u.name, value: u.id })));
      }, 300),
    [],
  );

  return (
    <Select
      showSearch
      filterOption={false}
      onSearch={search}
      options={options}
    />
  );
}
```

## 70: What is the difference between Select and AutoComplete?

`Select` only accepts values from its options, so the user must pick an item from the list. `AutoComplete` lets the user type any text, and it shows suggestions as they type. Use `AutoComplete` for free text with hints, and `Select` when the value must match a known item.

## 71: When would you use Cascader or TreeSelect?

`Cascader` picks one value from nested levels, such as country, state and city, shown as panels that open one after another. `TreeSelect` shows a tree of nodes in a dropdown and can allow several selections. Choose `Cascader` for a fixed path, and `TreeSelect` for a tree of items.

## 72: How do you use Upload with a controlled file list?

Keep the file list in state, pass it to `fileList`, and update it in `onChange`. The `onChange` callback receives `info.fileList`, which you store. This lets you remove files, show progress or limit the count from your own code.

```jsx
import { useState } from "react";
import { Upload } from "antd";

export default function Attachments() {
  const [fileList, setFileList] = useState([]);

  return (
    <Upload
      fileList={fileList}
      beforeUpload={() => false}
      onChange={({ fileList: next }) => setFileList(next)}
      multiple
    >
      <button type="button">Select files</button>
    </Upload>
  );
}
```

## 73: How do you upload a file to your own server?

Use the `customRequest` prop. Ant Design passes an object with `file`, `onSuccess`, `onError` and `onProgress`. Send the file with `fetch` or Axios, and call `onSuccess` when the server returns a response. This gives you control over headers and authentication.

## 74: How do you restrict which file types Upload accepts?

Set the `accept` prop to a string like `image/png,image/jpeg`, or to a list of extensions such as `.pdf`. The browser uses it to filter the file picker. Check the type again in `beforeUpload`, because a user can still pick any file with the "All files" option.

## 75: How do you pick a date range?

Use `DatePicker.RangePicker`. Its value is an array of two Day.js objects, and `onChange` gives you the same array. Use the `disabledDate` prop to block dates, for example to stop the user from picking a date in the past.

```jsx
import dayjs from "dayjs";
import { DatePicker } from "antd";

export default function TripDates() {
  return (
    <DatePicker.RangePicker
      disabledDate={(current) => current && current < dayjs().startOf("day")}
    />
  );
}
```

## 76: What is the difference between the static message API and App.useApp?

The static `message` function works anywhere, but it doesn't read the theme, locale or direction from the nearest `ConfigProvider`. The `App` component wraps your app and gives you a context for these methods. Call `App.useApp()` inside a component to get `message`, `notification` and `modal` that follow your current configuration.

```jsx
import { App, Button } from "antd";

function SaveButton() {
  const { message } = App.useApp();
  return <Button onClick={() => message.success("Saved")}>Save</Button>;
}

export default function Root() {
  return (
    <App>
      <SaveButton />
    </App>
  );
}
```

## 77: How do you use Modal.useModal?

`Modal.useModal()` is a hook that returns a `modal` instance and a `contextHolder` element. Render `contextHolder` once in the component's JSX, then call `modal.confirm` from event handlers. Like `App.useApp`, it keeps the theme and locale from the nearest `ConfigProvider`.

## 78: What does destroyOnClose do on a Modal?

`destroyOnClose` unmounts the modal body when it closes, so the form inside starts fresh the next time it opens. Without it, the child state stays in memory and can show old values. `forceRender` does the opposite and renders the content before the first open.

## 79: How do you change the drawer or modal size?

Set `width` on `Modal` or `Drawer`. Both accept a number of pixels or a CSS string. Drawer also takes `height` for top and bottom placements. Use `styles` or `classNames` for finer control over the inner parts.

## 80: How do you add custom styling to an Ant Design component?

Use `className` or `style` on the component for the root element. For inner parts, use the semantic `classNames` and `styles` props, which take an object keyed by part name. Newer versions also let you set these defaults for every instance of a component through `ConfigProvider`.

```jsx
import { Card } from "antd";

export default function Promo() {
  return (
    <Card
      title="Pro plan"
      classNames={{ header: "promo-header" }}
      styles={{ body: { background: "#fafafa" } }}
    >
      Unlimited projects.
    </Card>
  );
}
```

## 81: How do you set the layout direction for right to left languages?

Set `direction="rtl"` on `ConfigProvider`. Ant Design flips its layouts, menus, tables and form labels to match. Pair it with the matching locale so the text and direction agree.

## 82: How do you make a responsive sidebar layout?

Give `Layout.Sider` a `breakpoint` prop, such as `lg`, and a `collapsedWidth`. Below that breakpoint the sider collapses, and the `onBreakpoint` and `onCollapse` callbacks tell you when the state changes. Use `collapsible` to add a toggle trigger.

## 83: How do you keep the selected menu item in sync with the URL?

Read the current path from your router, such as `useLocation` in React Router, and pass it as the `selectedKeys` array of `Menu`. Set `onClick` to navigate with your router. This keeps the highlighted item correct when the user uses the browser back button.

## 84: How do you build a nested menu?

Add a `children` array to a menu item to create a submenu. The `Menu` component renders it as an expandable group. Set `openKeys` and `onOpenChange` when you want to control which groups stay open.

## 85: How do you make a Form with a vertical layout and a fixed label width?

Use `layout="horizontal"` on `Form` and set `labelCol` and `wrapperCol` with `span` values, or use the `labelCol` prop on each `Form.Item`. This fixes the label column width. For most new forms, the vertical layout avoids this setup entirely.

## 86: How do you disable a whole form at once?

Set `disabled` on `Form`. It passes the state down to every control inside the form, such as inputs, selects and switches. Each control also accepts its own `disabled` prop when only some fields should be locked.

## 87: How do you handle async submit errors from the server?

Call `form.setFields` with an array of objects. Each object has a `name` and an `errors` array, and the messages appear under the matching fields. Use it after the server returns a validation error such as "email already taken".

```jsx
form.setFields([
  { name: "email", errors: ["This email is already registered"] },
]);
```

## 88: How do you set a default theme from the user's system preference?

Read `window.matchMedia('(prefers-color-scheme: dark)')` and pick `theme.darkAlgorithm` or the default algorithm based on the result. Store the user's choice in state or localStorage and pass the algorithm to `ConfigProvider`. Remember to listen for changes so the page updates when the system theme changes.

## 89: What is the difference between theme.token and theme.components?

`token` changes values for the whole app, such as the primary color or border radius, and every component that uses that token updates. `components` changes the tokens of one component type, for example `Table` row height. Use `token` for the brand, and `components` for a single control that needs a special look.

## 90: How do you use a custom font across Ant Design components?

Set `fontFamily` in the `token` object of `ConfigProvider`. Load the font with a `link` tag or a CSS `@font-face` rule. The components read the token, so you don't need to override each class.

## 91: How do you make a Table row clickable?

Use the `onRow` prop. It takes a function that receives the record and the row index, and returns event handlers such as `onClick`. Keep the click handler light for large tables, and avoid putting heavy work inside it.

## 92: How do you control the table's column widths?

Set `width` on each column, and use `ellipsis: true` on a column to trim long text with a tooltip. Combine fixed widths with `scroll.x` so the columns keep their size when the table is narrow.

## 93: What does the Table rowKey prop do?

`rowKey` tells the table which field or function to use as the unique key of each row. Pass a string such as `"id"` or a function such as `(record) => record.id`. A stable key lets React keep the rows in place when the data changes, which also keeps the selection state correct.

## 94: How do you download a table as a CSV file?

Ant Design doesn't include an export feature. Read the rows you need from the `dataSource` array, build a CSV string, and download it as a Blob with a temporary link. Use the same filtered data the user sees, so the file matches the table.

## 95: How do you show a skeleton while data loads?

Use `Skeleton` with `active` set to true. It shows gray placeholder shapes that match the layout of your content. Wrap your content with a `loading` check, and render the real component once the data arrives.

## 96: How do you show a count or statistic on a dashboard?

Use `Statistic` with a `title`, a `value` and an optional `prefix` or `suffix`. Set `precision` to control the decimal places. For a number that changes often, combine `Statistic` with `Statistic.Countdown` for timers.

## 97: How do you make a Steps component show progress through a wizard?

Pass an array to `items` on `Steps`, and set `current` to the index of the active step. Keep the current index in state, and move it forward after each step passes validation. Render the content for the current step below the component.

## 98: How do you add a tooltip to a disabled button?

A disabled button doesn't fire mouse events, so the tooltip won't open on it. Wrap the button in a `span` and put the `Tooltip` on the span. This is a common fix when a disabled button needs to explain why it can't be used.

## 99: How do you test a component that uses Ant Design in Jest or Vitest?

Render it with Testing Library inside a jsdom environment. jsdom doesn't implement `window.matchMedia`, which Ant Design uses for responsive layouts, so add a mock for it in your setup file. Ant Design also uses `ResizeObserver` in some components, so mock that too if your tests fail on it.

```js
// test setup file
Object.defineProperty(window, "matchMedia", {
  writable: true,
  value: (query) => ({
    matches: false,
    media: query,
    onchange: null,
    addListener: () => {},
    removeListener: () => {},
    addEventListener: () => {},
    removeEventListener: () => {},
    dispatchEvent: () => false,
  }),
});
```

## 100: How do you query Ant Design components in a test?

Use Testing Library queries such as `getByRole`, `getByLabelText` and `getByText`. Form fields are linked to their labels when you set the `label` prop, so `getByLabelText` works for them. Avoid selecting by Ant Design class names, because those can change between versions.

# Advanced Questions (101-150)

## 101: How does the CSS-in-JS engine in Ant Design work?

Ant Design uses the `@ant-design/cssinjs` package. Each component builds style objects from the active tokens, turns them into CSS strings, and inserts them into a `style` tag in the document head. The engine gives each style set a hash based on its content, so identical styles are inserted once and shared by all instances of a component.

## 102: How does the token pipeline turn seed values into component styles?

Seed tokens such as `colorPrimary` go through the active algorithm, which computes map tokens such as the color scale for hover and active states. Alias tokens are then built from the map tokens, and each component reads its own alias and component tokens. When you pass a new `theme` object, the pipeline runs again and the affected styles are regenerated.

## 103: What changes when cssVar is enabled?

With `theme.cssVar` enabled, Ant Design writes token values as CSS custom properties on the root element and refers to them with `var(--...)` in the component styles. A change to a token then updates the variable instead of regenerating every style rule. Version 6 makes this the default, so most apps get the behavior without extra setup. The `prefix` and `key` options of `cssVar` control the variable names and let you run several Ant Design roots on one page.

## 104: What does zeroRuntime mode do, and what does it cost?

`zeroRuntime` is a `theme` option of `ConfigProvider` that asks Ant Design to avoid generating styles in JavaScript while the page renders. It suits apps with a strict performance budget and a theme that changes rarely. Because the styles depend less on runtime work, a theme that changes often gets less benefit. Check the docs for your version for the exact limits, since they differ for nested themes.

## 105: How do you run two Ant Design apps on one page without style clashes?

Give each root its own `cssVar` `key`, and use a distinct `prefix` for the CSS variables, so the two sets don't overwrite each other. Each `ConfigProvider` then uses its own variables. This is the usual fix for micro frontends that each bundle antd.

## 106: How do you use Ant Design with Tailwind CSS?

Tailwind's preflight resets many base styles, and Ant Design's own reset can clash with it. Wrap the app in a `StyleProvider` from `@ant-design/cssinjs` and use the `layer` option so Ant Design styles go into a CSS cascade layer. Put the Tailwind layers in the same order, so the utility classes win when you need them. The `hashPriority` option of the same provider changes the selector weight of the generated classes.

## 107: How do you use Ant Design with the Next.js App Router?

Ant Design components use React state and browser APIs, so they must run on the client. Install `@ant-design/nextjs-registry` and wrap the children in `layout.js` with `AntdRegistry`. The registry collects the styles during server rendering and sends them to the page, which avoids a flash of unstyled content. Mark your own interactive components with `'use client'`.

```jsx
// app/layout.jsx
import { AntdRegistry } from "@ant-design/nextjs-registry";

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <AntdRegistry>{children}</AntdRegistry>
      </body>
    </html>
  );
}
```

## 108: Why do styles flash or go missing when you server render Ant Design?

The server renders HTML before the client builds the style tags, so the first paint can show unstyled components. The fix is to collect the generated styles on the server and insert them into the HTML head. The registry in the App Router does this for you. In the Pages Router, follow the SSR style extraction steps in the Ant Design docs for your version, so the styles are sent with the HTML.

## 109: What causes hydration mismatch errors with Ant Design?

A mismatch happens when the markup on the server differs from the first client render. Common causes are a `DatePicker` or a `Typography` value that depends on `Date.now()` or on the locale, and components that read `window` during the first render. Fix them by setting the value after mount in a `useEffect`, or by passing a fixed value from the server.

## 110: How does tree shaking work with Ant Design?

Ant Design ships ES modules, so bundlers such as webpack, Rollup and Vite can drop the components you don't import. Import from the package root, as in `import { Button } from 'antd'`, and let the bundler do the rest. Avoid deep imports like `antd/es/button` in new code, because they couple your app to the internal file layout. The `babel-plugin-import` setup from version 4 is no longer needed.

## 111: How do you reduce the bundle size of a page that uses heavy components?

Load large components with `React.lazy` and `Suspense`, for example a rich text editor or a chart that is only shown on one tab. Keep the icon imports named, so the bundler only includes the icons you use. Check the output with a bundle analyzer after each change.

## 112: How does Form decide what to re-render?

The `Form` keeps the values in an internal store instead of React state. A change to one field re-renders only the `Form.Item` that owns that field, plus any item that subscribes to it through `shouldUpdate`, `dependencies` or `useWatch`. Subscribing to the whole form, for example by reading all values in the parent component, causes a re-render on every key press.

## 113: How do you keep a large Table fast?

Keep the `columns` array stable with `useMemo`, because a new array triggers extra work on each render. Use a stable `rowKey`, and move expensive cell content into small memoized components. Turn on `virtual` with a fixed `scroll.y` height for long lists, and page the data on the server when the row count is very high.

## 114: What race condition appears when a Table fetches data on each filter change?

If the user changes a filter twice quickly, two requests can be in flight. The response that arrives last can be the older one, and the table shows the wrong data. Cancel the previous request with `AbortController` in your effect cleanup, or ignore responses whose request id is no longer the latest.

```jsx
import { useEffect, useState } from "react";

export function useUsers(filters) {
  const [rows, setRows] = useState([]);

  useEffect(() => {
    const controller = new AbortController();
    fetch(`/api/users?${new URLSearchParams(filters)}`, {
      signal: controller.signal,
    })
      .then((res) => res.json())
      .then(setRows)
      .catch((err) => {
        if (err.name !== "AbortError") throw err;
      });
    return () => controller.abort();
  }, [filters]);

  return rows;
}
```

## 115: What is the difference between controlled and uncontrolled components in Ant Design?

An uncontrolled component keeps its own state, and you read the value when you need it, for example with `defaultValue` or through a `Form` instance. A controlled component gets its value from props, such as `value` and `onChange` on `Select`, or `open` on `Modal`. Inside a `Form`, the form store is the source of truth, so use `Form.Item` instead of wiring `value` by hand.

## 116: How do you build a custom control that works inside Form.Item?

`Form.Item` passes `value` and `onChange` to its only child by default. Your control should accept those two props, call `onChange` with the new value, and ideally accept `id` and `disabled` too. Use `getValueProps` or `normalize` on `Form.Item` to convert between the stored value and the value your control expects.

```jsx
import { Form, Input } from "antd";

function TrimmedInput({ value, onChange, ...rest }) {
  return (
    <Input
      {...rest}
      value={value}
      onChange={(e) => onChange?.(e.target.value.trim())}
    />
  );
}

export default function SignupForm() {
  return (
    <Form>
      <Form.Item name="nickname" label="Nickname">
        <TrimmedInput />
      </Form.Item>
    </Form>
  );
}
```

## 117: What value shape does Select use, and when do you need labelInValue?

By default `Select` stores the `value` and shows its label. With `labelInValue` set to true, the value becomes an object with `value` and `label`, which is useful when the label comes from the server and is not in the options list. Pass the same shape back in `value` or the field may show the raw value instead of the label.

## 118: How should you store dates from a DatePicker in an API request?

The picker gives you a Day.js object. Convert it to an ISO string with `toISOString()` before you send it, and parse it back with `dayjs(isoString)` when you load it. Decide whether the value is a date only or a time with a zone, because that choice decides whether you need the Day.js `utc` and `timezone` plugins.

## 119: How do you normalize form values before submit?

Use `normalize` on `Form.Item` to change a value as it is saved to the form store, such as trimming spaces or upper casing a code. Use `getValueFromEvent` to read the value from a change event that is not a plain value, which the Upload component uses. Use `getValueProps` to change what the control receives.

## 120: How do you auto save a form draft?

Pass `onValuesChange` to `Form`. It receives the changed values and all current values. Debounce the save call so the app doesn't write to storage for each key press, and load the stored draft into `initialValues` on the next visit.

## 121: How do you handle accessibility in an Ant Design form?

Set a `label` on every `Form.Item` so the control gets a linked label, and keep the error messages inside the item so they appear next to the field. Make sure icon-only buttons have an `aria-label`, and check that keyboard focus order follows the visual layout.

## 122: How does focus work inside Modal and Drawer?

Both components trap focus inside the open panel and return focus to the element that opened them when they close. Set `autoFocus` on the field you want first. Avoid stacking one modal on top of another, since each one traps focus and the second one makes the first harder to return from. Open one overlay at a time when you can.

## 123: How do you make Ant Design text localized for your own strings?

`ConfigProvider` only changes text that Ant Design renders, such as "OK" and pagination labels. Your own labels need your own i18n library. For dates, also import the Day.js locale, such as `dayjs/locale/de`, and call `dayjs.locale('de')`, because `DatePicker` uses the locale set on Day.js.

## 124: How do you handle right to left styles in custom CSS?

Use CSS logical properties such as `margin-inline-start` and `padding-inline-end` instead of `margin-left` and `padding-right`. They flip with the `direction` of the page. Ant Design's own components already use logical properties, so the issue mostly shows up in your own classes.

## 125: How do you manage a theme for several brands in one app?

Keep a separate token object for each brand, and pass the one for the current tenant to `ConfigProvider` at the root. Use `components` for the few component changes each brand needs. Keep the seed tokens small and shared, so the derived colors stay consistent across brands.

## 126: What is zIndexPopupBase used for?

`zIndexPopupBase` is a `ConfigProvider` option that sets the base z-index for floating layers such as Modal, Drawer, Dropdown and Tooltip. Set it when your app has a fixed header or sidebar with a high z-index, so the popups appear above it. Set it once at the root, not in every nested provider.

## 127: When should you use getPopupContainer?

Floating layers attach to `document.body` by default. Use `getPopupContainer` on a component such as `Select`, `Dropdown` or `DatePicker` when the component sits in a scrolling container or a transformed element that clips the popup. Return the element that should hold the popup. The trade-off is that the popup then shares the scroll and clipping rules of that element.

## 128: How do you handle errors thrown inside a Form submit handler?

`onFinish` runs after validation succeeds, and any error it throws becomes an unhandled promise rejection if the handler is async. Wrap the body in `try` and `catch`, show the error with `message.error`, and clear the loading state in `finally`. Map server validation errors to the matching fields with `form.setFields`.

## 129: What goes wrong when you call a static message function during render?

Calling `message.success` during render runs a side effect on every render, which can show the same message many times. Call it in an event handler or in an effect with a clear dependency list. This also keeps the message out of the render phase, where React expects no side effects.

## 130: How do you test Select and DatePicker with Testing Library?

Both render their popups in a portal attached to `document.body`, so query the whole document, not the component container. Use `fireEvent.mouseDown` on the selector to open a `Select`, then click the option by its text. For `DatePicker`, type into the input when possible, because the calendar is harder to drive with clicks.

## 131: How do you test form validation messages?

Submit the form with `userEvent.click` on the submit button, then use `await screen.findByText` for the error message. The validation is async, so a plain `getByText` right after the click can run too early. Assert on the text the user sees, not on internal form state.

## 132: How do you make a Table keep selections across pages?

The `selectedRowKeys` array belongs to your state, not to the page. Keep the keys across page changes, and only update the list when the user selects or clears rows. If the data comes from the server, store the selected records as well, so the bulk action still has the data after the page changes.

## 133: How do you migrate from Ant Design 5 to 6?

Check the migration guide, then fix the renamed props. `Space` uses `orientation` and `separator` instead of `direction` and `split`. `Notification` uses `title` instead of `message`. `Table` pagination uses `placement` instead of `position`, and `Dropdown.Button` is removed in favor of `Space.Compact` with a `Dropdown`. Update `Progress` and `Collapse` props that changed to logical positions as well.

## 134: What changed in Input.Search in version 6?

The `addon*` props were removed from `Input.Search`. Build the button yourself with `Space.Compact`, which joins an `Input` and a `Button` on one line. The `enterButton` and `onSearch` props still exist for the common case.

## 135: How do you move a project from Moment to Day.js?

Replace every Moment object with a Day.js object, including the `DatePicker` value and the `defaultValue` in your forms. Change calls such as `moment()` to `dayjs()` and `.format()` patterns that differ between the two libraries. Import the locale files and plugins you need from `dayjs`, because Day.js loads them on demand.

## 136: How do you move from Less variables to tokens?

Version 5 replaced the Less theme with CSS-in-JS, so the Less `modifyVars` setup no longer works. Move each variable to the matching token in `ConfigProvider`, such as a brand color to `colorPrimary`. Remove the Less build step once the theme is complete, and check for overrides in your own stylesheets that target internal class names.

## 137: Why is it risky to override Ant Design class names directly?

Internal class names are not part of the public API, and they can change in a minor release or when the CSS-in-JS hash changes. Use tokens for the design, `components` for component-level changes, and the `className`, `style`, `classNames` and `styles` props for one-off changes. These paths survive upgrades much better than selectors.

## 138: How do you decide between a Modal and a Drawer?

A modal interrupts the user for a short task that needs a decision, such as a confirmation or a small form. A drawer keeps the page visible and suits longer edits, details or filters. Use a page when the task is long, has its own URL, or needs its own history entries.

## 139: Why does Ant Design use a form store instead of plain React state?

A store lets the form update one field without re-rendering every field, and it keeps validation state, touched state and error messages in one place. The trade-off is that the values live outside React state, so you read them through the form instance or hooks such as `useWatch`. This design is why large forms stay responsive.

## 140: How would you debug a dashboard that loads slowly with several tables?

Start with the bundle. Check the bundle analyzer and lazy load heavy panels. Next, check the request waterfall, since each table might fetch on mount. Then profile the render with React DevTools to find the components that re-render on every state change, and fix them with memoized columns and stable row keys. Virtualize tables that show many rows.

## 141: How would you speed up a form with about 200 fields?

Avoid reading all values in the parent component, because that re-renders the whole form on each key press. Split the form into sections with their own `Form.Item` groups, and subscribe only to the fields that drive conditional sections. Debounce any work that runs on change, such as a remote check, and validate on blur rather than on each key press where the rules allow it.

## 142: How do you upload a large file with progress and retries?

Split the file into chunks in the browser, send each chunk with `customRequest`, and report progress through the `onProgress` callback that Upload passes to your function. Retry a failed chunk a few times before you show an error. Let the server combine the chunks, and send the final result back through `onSuccess`.

## 143: How do you keep a Table selection and its bulk actions correct after a delete?

After the delete request succeeds, remove the deleted keys from `selectedRowKeys` and reload the current page. If the page is empty after the delete, move back one page. Doing this in one place avoids selected rows that no longer exist and bulk actions that run on the wrong rows.

## 144: How do you build an app shell that several micro frontends share?

Load one copy of Ant Design and one `App` provider in the shell, and expose the same `ConfigProvider` theme to the child apps through context. Use the same `cssVar` key in each app, so they share the variables and don't duplicate the style tags. Agree on a version range for `antd` and `react`, because two copies of React break hooks.

## 145: How do you mount Ant Design components in a non-React host page?

Create a React root with `createRoot` from `react-dom/client` inside a container element, and render your component there. Wrap it in `ConfigProvider` and `App` so the global settings apply. Unmount the root when the host removes the container, so the event listeners and styles don't leak.

## 146: How do you stop user content from causing XSS through Ant Design?

React escapes text by default, so plain text in a `Table` cell or `Typography` is safe. The risk is `dangerouslySetInnerHTML`, or a link built from user text, such as `href={userInput}` with a `javascript:` value. Sanitize any HTML with a library such as DOMPurify before you render it, and validate URLs against an allow list.

## 147: How do you add a Content Security Policy to Ant Design?

Ant Design injects styles at runtime, so a strict policy must allow them. Pass a nonce through the `csp` option of `ConfigProvider` so the generated style tags carry it. Avoid `unsafe-inline` for scripts, because the library itself doesn't need it.

## 148: Why does client side validation not make a form secure?

Rules in `Form.Item` run in the browser, so a user or an attacker can skip them with a direct API call. Use them for a good user experience, and repeat the same checks on the server. Treat the server response as the final answer, and map its errors back with `form.setFields`.

## 149: How should you pin antd and its related packages?

Install `antd` and `@ant-design/icons` with compatible versions, since the icon package and the component library are released together. Use semver ranges with care, because a minor release can add a new default or a changed prop. Read the changelog before a minor upgrade, and run the test suite after each one.

## 150: How would you design a reusable admin shell with Ant Design for a team of ten developers?

Put the theme tokens, `ConfigProvider` and `App` in one shared package, so every screen gets the same settings. Build the layout, menu and page header as components that read the routes from one config file. Write wrappers for the common table and form patterns, and document the props the team may use. Keep one owner for upgrades, so the team moves to each new major version together.
