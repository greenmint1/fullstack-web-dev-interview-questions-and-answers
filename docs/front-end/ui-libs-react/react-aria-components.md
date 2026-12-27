# React Aria Components Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions on React Aria Components: 50 easy, 50 moderate and 50 advanced. The answers target `react-aria-components` 1.23.0, the styled-component layer built on the React Aria hooks from Adobe. Code examples use TypeScript and import from `react-aria-components` unless a question says otherwise.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is React Aria Components?](#1-what-is-react-aria-components)
- [2: Which package do you install to use React Aria Components?](#2-which-package-do-you-install-to-use-react-aria-components)
- [3: Which React versions does React Aria Components support?](#3-which-react-versions-does-react-aria-components-support)
- [4: How do you import a component from React Aria Components?](#4-how-do-you-import-a-component-from-react-aria-components)
- [5: What is the main difference between React Aria Components and the React Aria hooks?](#5-what-is-the-main-difference-between-react-aria-components-and-the-react-aria-hooks)
- [6: What does "unstyled" mean in this library?](#6-what-does-unstyled-mean-in-this-library)
- [7: What is the default class name of a React Aria Components button?](#7-what-is-the-default-class-name-of-a-react-aria-components-button)
- [8: How do you pass a custom class name to a component?](#8-how-do-you-pass-a-custom-class-name-to-a-component)
- [9: What are render props in React Aria Components?](#9-what-are-render-props-in-react-aria-components)
- [10: Which state flags does a Button expose in its render props?](#10-which-state-flags-does-a-button-expose-in-its-render-props)
- [11: What are data attributes in React Aria Components?](#11-what-are-data-attributes-in-react-aria-components)
- [12: How do you style a pressed button with a data attribute in CSS?](#12-how-do-you-style-a-pressed-button-with-a-data-attribute-in-css)
- [13: Why would you prefer data attributes over render props for styling?](#13-why-would-you-prefer-data-attributes-over-render-props-for-styling)
- [14: What is a slot in React Aria Components?](#14-what-is-a-slot-in-react-aria-components)
- [15: What is a context in React Aria Components?](#15-what-is-a-context-in-react-aria-components)
- [16: How do you pass props to many components at once using context?](#16-how-do-you-pass-props-to-many-components-at-once-using-context)
- [17: What does the TextField component do?](#17-what-does-the-textfield-component-do)
- [18: How do you connect a label to an input in React Aria Components?](#18-how-do-you-connect-a-label-to-an-input-in-react-aria-components)
- [19: What does isDisabled do on a component?](#19-what-does-isdisabled-do-on-a-component)
- [20: What is the Button component and what does it render by default?](#20-what-is-the-button-component-and-what-does-it-render-by-default)
- [21: Why use onPress instead of onClick on a React Aria Components button?](#21-why-use-onpress-instead-of-onclick-on-a-react-aria-components-button)
- [22: What is the Heading component used for?](#22-what-is-the-heading-component-used-for)
- [23: What is the Checkbox component and how is it labeled?](#23-what-is-the-checkbox-component-and-how-is-it-labeled)
- [24: What is the difference between controlled and uncontrolled state in these components?](#24-what-is-the-difference-between-controlled-and-uncontrolled-state-in-these-components)
- [25: What does the Select component render?](#25-what-does-the-select-component-render)
- [26: How do you show a popover in React Aria Components?](#26-how-do-you-show-a-popover-in-react-aria-components)
- [27: What is DialogTrigger for?](#27-what-is-dialogtrigger-for)
- [28: What is the Dialog component?](#28-what-is-the-dialog-component)
- [29: What is the Modal component?](#29-what-is-the-modal-component)
- [30: What does isDismissable do on a Modal?](#30-what-does-isdismissable-do-on-a-modal)
- [31: How do you make a list of items in React Aria Components?](#31-how-do-you-make-a-list-of-items-in-react-aria-components)
- [32: What is the items prop and where does it apply?](#32-what-is-the-items-prop-and-where-does-it-apply)
- [33: What does the ComboBox component do?](#33-what-does-the-combobox-component-do)
- [34: What is the SearchField component?](#34-what-is-the-searchfield-component)
- [35: What is the NumberField component?](#35-what-is-the-numberfield-component)
- [36: What is a Group component?](#36-what-is-a-group-component)
- [37: What is the Tabs component?](#37-what-is-the-tabs-component)
- [38: What is the Menu component?](#38-what-is-the-menu-component)
- [39: What does MenuTrigger do?](#39-what-does-menutrigger-do)
- [40: What is the Toggle style component called in this library?](#40-what-is-the-toggle-style-component-called-in-this-library)
- [41: What is the Switch component?](#41-what-is-the-switch-component)
- [42: What is the RadioGroup component?](#42-what-is-the-radiogroup-component)
- [43: What is the CheckboxGroup component?](#43-what-is-the-checkboxgroup-component)
- [44: What is the Slider component?](#44-what-is-the-slider-component)
- [45: What does ProgressBar render?](#45-what-does-progressbar-render)
- [46: What is the Tooltip component?](#46-what-is-the-tooltip-component)
- [47: What does TooltipTrigger do?](#47-what-does-tooltiptrigger-do)
- [48: What is Form used for in React Aria Components?](#48-what-is-form-used-for-in-react-aria-components)
- [49: What is FieldError for?](#49-what-is-fielderror-for)
- [50: What is Text used for inside a component?](#50-what-is-text-used-for-inside-a-component)

### Moderate Questions (51-100)

- [51: How do you use Tailwind CSS with React Aria Components?](#51-how-do-you-use-tailwind-css-with-react-aria-components)
- [52: How do you compose state-based class names without a helper?](#52-how-do-you-compose-state-based-class-names-without-a-helper)
- [53: What is the composeRenderProps helper for?](#53-what-is-the-composerenderprops-helper-for)
- [54: How do you build a wrapper component that still accepts render props?](#54-how-do-you-build-a-wrapper-component-that-still-accepts-render-props)
- [55: What is useRenderProps for?](#55-what-is-userenderprops-for)
- [56: What happens if you set a slot name that no parent component expects?](#56-what-happens-if-you-set-a-slot-name-that-no-parent-component-expects)
- [57: How do you use a slot to place a button in the footer of a dialog?](#57-how-do-you-use-a-slot-to-place-a-button-in-the-footer-of-a-dialog)
- [58: How does the Dialog render prop give you a close function?](#58-how-does-the-dialog-render-prop-give-you-a-close-function)
- [59: How do you control a Modal from your own state?](#59-how-do-you-control-a-modal-from-your-own-state)
- [60: What happens to focus when a modal closes?](#60-what-happens-to-focus-when-a-modal-closes)
- [61: How do you validate a TextField with a required rule?](#61-how-do-you-validate-a-textfield-with-a-required-rule)
- [62: What does validationBehavior control on a Form?](#62-what-does-validationbehavior-control-on-a-form)
- [63: How do you show server-side validation errors on a Form?](#63-how-do-you-show-server-side-validation-errors-on-a-form)
- [64: How do you validate with a custom function on a field?](#64-how-do-you-validate-with-a-custom-function-on-a-field)
- [65: How do you read the value of an uncontrolled form on submit?](#65-how-do-you-read-the-value-of-an-uncontrolled-form-on-submit)
- [66: How do you use React Aria Components with a form library such as React Hook Form?](#66-how-do-you-use-react-aria-components-with-a-form-library-such-as-react-hook-form)
- [67: What is the DatePicker component?](#67-what-is-the-datepicker-component)
- [68: How do you render a calendar on its own?](#68-how-do-you-render-a-calendar-on-its-own)
- [69: Which package provides the date objects that these components use?](#69-which-package-provides-the-date-objects-that-these-components-use)
- [70: How do you change the locale for the date and number components?](#70-how-do-you-change-the-locale-for-the-date-and-number-components)
- [71: How does I18nProvider affect right-to-left layouts?](#71-how-does-i18nprovider-affect-right-to-left-layouts)
- [72: How do you use ListBox with a virtualized list for many items?](#72-how-do-you-use-listbox-with-a-virtualized-list-for-many-items)
- [73: What is the role of Virtualizer for a Table?](#73-what-is-the-role-of-virtualizer-for-a-table)
- [74: What is the Table component?](#74-what-is-the-table-component)
- [75: How do you make a table column sortable?](#75-how-do-you-make-a-table-column-sortable)
- [76: How do you add row selection to a Table?](#76-how-do-you-add-row-selection-to-a-table)
- [77: What is the Selection type and what values can it hold?](#77-what-is-the-selection-type-and-what-values-can-it-hold)
- [78: What is the difference between selectionMode and selectionBehavior?](#78-what-is-the-difference-between-selectionmode-and-selectionbehavior)
- [79: How do you disable a single row in a Table or ListBox?](#79-how-do-you-disable-a-single-row-in-a-table-or-listbox)
- [80: How do you respond when a user activates a row?](#80-how-do-you-respond-when-a-user-activates-a-row)
- [81: What does the Collection component do?](#81-what-does-the-collection-component-do)
- [82: What is useListData and why use it?](#82-what-is-uselistdata-and-why-use-it)
- [83: What is useAsyncList and when do you use it?](#83-what-is-useasynclist-and-when-do-you-use-it)
- [84: What is useTreeData for?](#84-what-is-usetreedata-for)
- [85: How do you build a tree of expandable items?](#85-how-do-you-build-a-tree-of-expandable-items)
- [86: What is the TagGroup component?](#86-what-is-the-taggroup-component)
- [87: How do you let users remove a tag?](#87-how-do-you-let-users-remove-a-tag)
- [88: What is GridList and how does it differ from ListBox?](#88-what-is-gridlist-and-how-does-it-differ-from-listbox)
- [89: How do you make a list draggable?](#89-how-do-you-make-a-list-draggable)
- [90: How do you handle a drop that reorders items?](#90-how-do-you-handle-a-drop-that-reorders-items)
- [91: What is the DropIndicator component for?](#91-what-is-the-dropindicator-component-for)
- [92: What does FileTrigger do?](#92-what-does-filetrigger-do)
- [93: What is the DropZone component?](#93-what-is-the-dropzone-component)
- [94: How do you test a React Aria Components button with Testing Library?](#94-how-do-you-test-a-react-aria-components-button-with-testing-library)
- [95: Why might a test of a Select need extra steps?](#95-why-might-a-test-of-a-select-need-extra-steps)
- [96: How do you query a ListBox item by its text in a test?](#96-how-do-you-query-a-listbox-item-by-its-text-in-a-test)
- [97: How do you test a Form submit handler?](#97-how-do-you-test-a-form-submit-handler)
- [98: Where should the disabled state of a control come from when a wrapper and a context both set it?](#98-where-should-the-disabled-state-of-a-control-come-from-when-a-wrapper-and-a-context-both-set-it)
- [99: How do you keep the same look for focus rings across components?](#99-how-do-you-keep-the-same-look-for-focus-rings-across-components)
- [100: How do you add a loading indicator to a ListBox or Table that loads more items?](#100-how-do-you-add-a-loading-indicator-to-a-listbox-or-table-that-loads-more-items)

### Advanced Questions (101-150)

- [101: How are React Aria Components, React Aria and React Stately related?](#101-how-are-react-aria-components-react-aria-and-react-stately-related)
- [102: When should you pick React Aria hooks instead of React Aria Components?](#102-when-should-you-pick-react-aria-hooks-instead-of-react-aria-components)
- [103: How does React Spectrum relate to React Aria Components?](#103-how-does-react-spectrum-relate-to-react-aria-components)
- [104: What is the difference between React Stately state and the components' own state?](#104-what-is-the-difference-between-react-stately-state-and-the-components-own-state)
- [105: How does the collection system work internally?](#105-how-does-the-collection-system-work-internally)
- [106: What is the purpose of CollectionBuilder?](#106-what-is-the-purpose-of-collectionbuilder)
- [107: What is createLeafComponent used for?](#107-what-is-createleafcomponent-used-for)
- [108: What is createBranchComponent used for?](#108-what-is-createbranchcomponent-used-for)
- [109: What is the Collection renderer context?](#109-what-is-the-collection-renderer-context)
- [110: How does Virtualizer decide which items to render?](#110-how-does-virtualizer-decide-which-items-to-render)
- [111: What is the difference between ListLayout and GridLayout?](#111-what-is-the-difference-between-listlayout-and-gridlayout)
- [112: What is WaterfallLayout used for?](#112-what-is-waterfalllayout-used-for)
- [113: Why does Virtualizer need an estimated item size?](#113-why-does-virtualizer-need-an-estimated-item-size)
- [114: What does shouldObserveItemSize change on Virtualizer?](#114-what-does-shouldobserveitemsize-change-on-virtualizer)
- [115: How do you virtualize a Table with fixed-height rows?](#115-how-do-you-virtualize-a-table-with-fixed-height-rows)
- [116: What is a performance risk with render props on large lists?](#116-what-is-a-performance-risk-with-render-props-on-large-lists)
- [117: How do you reduce re-renders when the selection changes in a big table?](#117-how-do-you-reduce-re-renders-when-the-selection-changes-in-a-big-table)
- [118: How does bundle size compare when you import only the components you need?](#118-how-does-bundle-size-compare-when-you-import-only-the-components-you-need)
- [119: How do you check accessibility of a React Aria Components app?](#119-how-do-you-check-accessibility-of-a-react-aria-components-app)
- [120: Why does every collection need an accessible name?](#120-why-does-every-collection-need-an-accessible-name)
- [121: How do you label a Select for screen readers?](#121-how-do-you-label-a-select-for-screen-readers)
- [122: What is the aria-describedby link used for in fields?](#122-what-is-the-aria-describedby-link-used-for-in-fields)
- [123: How does a focus ring show only for keyboard users?](#123-how-does-a-focus-ring-show-only-for-keyboard-users)
- [124: How do you make a custom component keyboard accessible with these tools?](#124-how-do-you-make-a-custom-component-keyboard-accessible-with-these-tools)
- [125: What is Focusable used for?](#125-what-is-focusable-used-for)
- [126: Does React Aria Components work with server-side rendering in Next.js?](#126-does-react-aria-components-work-with-server-side-rendering-in-nextjs)
- [127: Why can you see a hydration mismatch when using a Popover or Select on the server?](#127-why-can-you-see-a-hydration-mismatch-when-using-a-popover-or-select-on-the-server)
- [128: How do you use React Aria Components with server actions in Next.js?](#128-how-do-you-use-react-aria-components-with-server-actions-in-nextjs)
- [129: How should you handle a validation error returned from a server action?](#129-how-should-you-handle-a-validation-error-returned-from-a-server-action)
- [130: What is the difference between validationBehavior="native" and "aria" for security and UX?](#130-what-is-the-difference-between-validationbehaviornative-and-aria-for-security-and-ux)
- [131: How do you migrate from @react-aria hooks to React Aria Components?](#131-how-do-you-migrate-from-react-aria-hooks-to-react-aria-components)
- [132: Why should you prefer the className render function over hard-coded class strings for state styles?](#132-why-should-you-prefer-the-classname-render-function-over-hard-coded-class-strings-for-state-styles)
- [133: Why pass an array to the items prop instead of mapping over it in the children?](#133-why-pass-an-array-to-the-items-prop-instead-of-mapping-over-it-in-the-children)
- [134: What should you do when a React Aria Components upgrade changes a class name?](#134-what-should-you-do-when-a-react-aria-components-upgrade-changes-a-class-name)
- [135: How do you keep styles consistent across design system components built on these primitives?](#135-how-do-you-keep-styles-consistent-across-design-system-components-built-on-these-primitives)
- [136: How do you handle a component that must work in an iframe or shadow DOM?](#136-how-do-you-handle-a-component-that-must-work-in-an-iframe-or-shadow-dom)
- [137: Why might a Popover appear behind other content in a complex layout?](#137-why-might-a-popover-appear-behind-other-content-in-a-complex-layout)
- [138: How do you handle a long-running action that must stop when a dialog closes?](#138-how-do-you-handle-a-long-running-action-that-must-stop-when-a-dialog-closes)
- [139: What is the risk of putting a Modal inside a component that re-mounts often?](#139-what-is-the-risk-of-putting-a-modal-inside-a-component-that-re-mounts-often)
- [140: How do you choose between Select and ComboBox?](#140-how-do-you-choose-between-select-and-combobox)
- [141: How do you set up a custom ListBox that also needs context from a parent?](#141-how-do-you-set-up-a-custom-listbox-that-also-needs-context-from-a-parent)
- [142: What does DialogTrigger do with focus when the dialog contains a form?](#142-what-does-dialogtrigger-do-with-focus-when-the-dialog-contains-a-form)
- [143: What is SharedElementTransition for?](#143-what-is-sharedelementtransition-for)
- [144: What is PreviewTrigger used for?](#144-what-is-previewtrigger-used-for)
- [145: What is the Wizard component and what is it built on?](#145-what-is-the-wizard-component-and-what-is-it-built-on)
- [146: How do you show toast notifications with React Aria Components?](#146-how-do-you-show-toast-notifications-with-react-aria-components)
- [147: What is the Sheet component for?](#147-what-is-the-sheet-component-for)
- [148: How do you make the columns of a Table resizable?](#148-how-do-you-make-the-columns-of-a-table-resizable)
- [149: How do you decide between a React Aria Components button and a plain HTML button in production code?](#149-how-do-you-decide-between-a-react-aria-components-button-and-a-plain-html-button-in-production-code)
- [150: What is the biggest trade-off of using React Aria Components in a large team?](#150-what-is-the-biggest-trade-off-of-using-react-aria-components-in-a-large-team)

---

# Easy Questions (1-50)

## 1: What is React Aria Components?

React Aria Components is a library of unstyled, accessible React components built on top of the React Aria hooks from Adobe. Each component ships the markup, ARIA attributes, keyboard handling and focus management, and leaves the visual styling to you. You style it with plain CSS, Tailwind, or any other CSS approach through `className` and `style` props.

## 2: Which package do you install to use React Aria Components?

You install the `react-aria-components` package from npm. Its current version this file targets is 1.23.0. It depends on `react-aria` and `react-stately`, so you do not install those separately for normal use.

```bash
npm install react-aria-components
```

## 3: Which React versions does React Aria Components support?

The package lists React 16.8 through 19 as peer dependencies, so it works with React 16.8 and later up to React 19. Check the `peerDependencies` field of the installed version if you need the exact range for a project.

## 4: How do you import a component from React Aria Components?

You import named components from the package root. Each component is a plain React component you can use directly in JSX.

```tsx
import { Button, TextField, Label, Input } from "react-aria-components";

export function Signup() {
  return (
    <TextField>
      <Label>Email</Label>
      <Input />
      <Button>Subscribe</Button>
    </TextField>
  );
}
```

## 5: What is the main difference between React Aria Components and the React Aria hooks?

The hooks such as `useButton` and `useTextField` return props that you spread onto your own elements, so you write all the markup. React Aria Components wraps those hooks in ready-made components with the right elements and ARIA wiring already in place. Use the components for most UI, and drop down to the hooks when you need full control over the DOM.

## 6: What does "unstyled" mean in this library?

The components render semantic HTML with no default colors, spacing, borders or typography. They add class names such as `react-aria-Button` as hooks for your own styles, but they do not ship a theme. This keeps the bundle free of design decisions and lets you match any design system.

## 7: What is the default class name of a React Aria Components button?

Each component has a default class name that begins with `react-aria-`. For example, a `Button` gets `react-aria-Button` unless you pass your own `className`. You can use these names as selectors in plain CSS while you build a theme.

```css
.react-aria-Button {
  padding: 0.5rem 1rem;
  border-radius: 6px;
}
```

## 8: How do you pass a custom class name to a component?

Pass a string to `className`. When you pass a string, it replaces the default class name, so the built-in `react-aria-Button` hook is lost. If you need to keep it, pass a function that receives render props and returns the combined string.

```tsx
import { Button } from "react-aria-components";

<Button className="btn btn-primary">Save</Button>;
```

## 9: What are render props in React Aria Components?

Render props are values the component computes from its state, such as whether it is hovered, pressed or focused. Props like `className`, `style` and `children` accept a function that receives these values. This lets you change the appearance based on state without writing your own event handlers.

## 10: Which state flags does a Button expose in its render props?

A `Button` exposes `isHovered`, `isPressed`, `isFocused`, `isFocusVisible` and `isDisabled`. You read them from the function you pass to `className` or `children`. The names are the same for other components where the state applies.

```tsx
import { Button } from "react-aria-components";

<Button
  className={({ isHovered, isPressed }) =>
    `btn ${isHovered ? "btn-hover" : ""} ${isPressed ? "btn-pressed" : ""}`
  }
>
  Click me
</Button>;
```

## 11: What are data attributes in React Aria Components?

Components mirror their state into `data-` attributes on the rendered element, such as `data-hovered`, `data-pressed`, `data-focus-visible`, `data-disabled` and `data-selected`. The attribute is present only when the state is true. You can target them in CSS without any JavaScript.

## 12: How do you style a pressed button with a data attribute in CSS?

Use an attribute selector on the `data-pressed` attribute. This works without any JavaScript state because the component sets the attribute for you.

```css
.react-aria-Button[data-pressed] {
  transform: scale(0.98);
}

.react-aria-Button[data-focus-visible] {
  outline: 2px solid #2563eb;
  outline-offset: 2px;
}
```

## 13: Why would you prefer data attributes over render props for styling?

Data attributes keep styling in CSS and out of your React code. Render props are useful when you need a value in JavaScript, for example to show an icon. For most visual states, a selector on `data-*` is shorter and avoids re-rendering concerns.

## 14: What is a slot in React Aria Components?

A slot is a named part of a composite component, such as the title or description inside a `Dialog`. You mark an element with a `slot` prop, and the parent component gives it the right props through context. This is how a `Heading` inside a `Dialog` gets the dialog title ID without you wiring it manually.

```tsx
import { Dialog, Heading } from "react-aria-components";

<Dialog>
  <Heading slot="title">Delete file</Heading>
  <p>This cannot be undone.</p>
</Dialog>;
```

## 15: What is a context in React Aria Components?

A context is a React context that a parent component provides so that its children receive props automatically. Each component has a context such as `ButtonContext` or `TextContext`. You can use these contexts to pass shared props, such as `isDisabled`, down a tree of components you do not control.

## 16: How do you pass props to many components at once using context?

Each component context is a React context, so you render its `Provider` and pass the props you want to share as `value`. Components below that provider read the value and merge it into their own props. This avoids repeating the same prop on every child.

```tsx
import { Button, ButtonContext } from "react-aria-components";

<ButtonContext.Provider value={{ className: "btn", isDisabled: false }}>
  <Button>Save</Button>
  <Button>Cancel</Button>
</ButtonContext.Provider>;
```

## 17: What does the TextField component do?

`TextField` is a wrapper that connects a label, an input and optional description and error text. It sets the `id` and `aria-describedby` links for you. You place `Label`, `Input`, `Text` and `FieldError` inside it and they are wired automatically.

## 18: How do you connect a label to an input in React Aria Components?

Put the `Label` and the `Input` inside the same `TextField`. The component generates the IDs and sets `for` and `aria-labelledby` as needed. You do not write those attributes by hand.

```tsx
import { Input, Label, TextField } from "react-aria-components";

<TextField>
  <Label>Full name</Label>
  <Input />
</TextField>;
```

## 19: What does isDisabled do on a component?

`isDisabled` prevents interaction with the component and marks it as disabled for assistive technology. The component sets `data-disabled` and it does not fire press or change events. You pass it as a normal boolean prop.

## 20: What is the Button component and what does it render by default?

`Button` is a pressable control that renders a native `button` element by default. It handles mouse, touch, keyboard and focus behavior through the React Aria press hooks. It also supports the `onPress` event, which fires for click, tap and Enter or Space.

```tsx
import { Button } from "react-aria-components";

<Button onPress={() => console.log("pressed")}>Go</Button>;
```

## 21: Why use onPress instead of onClick on a React Aria Components button?

`onPress` gives one event for mouse, touch, keyboard and virtual pointers, so behavior matches across input types. `onClick` can fire for keyboard input in different ways and misses some touch details. The library documents `onPress` as the primary press event.

## 22: What is the Heading component used for?

`Heading` renders a heading element and gets its ID from a slot context when it sits inside a component like `Dialog` or `Table`. You can set its level with the `level` prop, which picks the `h1` to `h6` element. It helps keep the document outline correct.

## 23: What is the Checkbox component and how is it labeled?

`Checkbox` is an accessible checkbox that exposes a checked state and keyboard behavior. You place its label as children, and the component wraps the input and label together. The component manages the `isSelected` state for controlled use.

```tsx
import { Checkbox } from "react-aria-components";

<Checkbox>Accept the terms</Checkbox>;
```

## 24: What is the difference between controlled and uncontrolled state in these components?

An uncontrolled component keeps its own state, and you set an initial value with a `default` prop such as `defaultSelected`. A controlled component takes its value from you with a prop such as `isSelected`, and you update it in a change handler. Controlled mode is needed when other parts of your UI must read or change the value.

## 25: What does the Select component render?

`Select` is a dropdown with a trigger button, a popover and a listbox. It takes a `SelectValue` to show the current selection and a `ListBox` for the options. The popover is positioned for you and keyboard navigation works out of the box.

```tsx
import {
  Button,
  ListBox,
  ListBoxItem,
  Popover,
  Select,
  SelectValue,
} from "react-aria-components";

<Select>
  <Button>
    <SelectValue />
  </Button>
  <Popover>
    <ListBox>
      <ListBoxItem id="small">Small</ListBoxItem>
      <ListBoxItem id="large">Large</ListBoxItem>
    </ListBox>
  </Popover>
</Select>;
```

## 26: How do you show a popover in React Aria Components?

Use the `Popover` component inside a trigger that controls it, such as a `DialogTrigger` or a `Select`. The popover opens when the trigger is pressed and closes on outside press or Escape. You can set its position with the `placement` prop.

```tsx
import { Button, Dialog, DialogTrigger, Popover } from "react-aria-components";

<DialogTrigger>
  <Button>Info</Button>
  <Popover placement="bottom start">
    <Dialog>
      <p>Some helpful text.</p>
    </Dialog>
  </Popover>
</DialogTrigger>;
```

## 27: What is DialogTrigger for?

`DialogTrigger` connects a trigger element, such as a `Button`, to a `Dialog`, `Popover` or `Modal` that it contains. It handles opening, closing and returning focus to the trigger after the overlay closes. You can control the open state with `isOpen` and `onOpenChange`.

## 28: What is the Dialog component?

`Dialog` renders an accessible dialog region with the correct `role` and focus management. It is usually placed inside a `Modal`, `Popover` or `DialogTrigger`. A `Heading` with `slot="title"` gives it an accessible name.

## 29: What is the Modal component?

`Modal` renders an overlay that blocks interaction with the page behind it, and it contains a `Dialog`. It traps focus inside while open, and it restores focus when it closes. You control dismissal with props such as `isDismissable`.

## 30: What does isDismissable do on a Modal?

When `isDismissable` is true, pressing outside the modal closes it. Escape still closes it unless you disable keyboard dismissal. You use it for light dialogs where losing a form value is not a risk.

## 31: How do you make a list of items in React Aria Components?

Use `ListBox` with `ListBoxItem` children, and give each item a unique `id`. The list handles arrow-key navigation, typeahead and selection. You can render the items from an array with the `items` prop and a function child.

```tsx
import { ListBox, ListBoxItem } from "react-aria-components";

const fruits = [
  { id: "apple", name: "Apple" },
  { id: "banana", name: "Banana" },
];

<ListBox aria-label="Fruits" items={fruits}>
  {(item) => <ListBoxItem>{item.name}</ListBoxItem>}
</ListBox>;
```

## 32: What is the items prop and where does it apply?

The `items` prop takes an array of objects for collection components such as `ListBox`, `Table`, `Tree`, `GridList` and `ComboBox`. The children are then a function that receives each item and returns an element. Each item needs an `id`, or the collection uses the key you define with the `getKey` option of the data hook.

## 33: What does the ComboBox component do?

`ComboBox` combines a text input with a listbox so users can type to filter options. It works with `Input`, `Button`, `Popover` and `ListBox`, and the items can come from the `items` prop. It is the accessible combination of a search field and a dropdown.

## 34: What is the SearchField component?

`SearchField` is an input for search queries with a built-in clear button. It exposes its value through `value` and `onChange` props, and it handles Escape to clear. Use it instead of a plain `TextField` when the field is a search box.

## 35: What is the NumberField component?

`NumberField` is a numeric input with increment and decrement buttons. It handles locale-aware number formatting and keyboard arrows. You set bounds with `minValue` and `maxValue` and the step with `step`.

```tsx
import {
  Button,
  Group,
  Input,
  Label,
  NumberField,
} from "react-aria-components";

<NumberField defaultValue={2} minValue={0} maxValue={10}>
  <Label>Quantity</Label>
  <Group>
    <Button slot="decrement">-</Button>
    <Input />
    <Button slot="increment">+</Button>
  </Group>
</NumberField>;
```

## 36: What is a Group component?

`Group` is a wrapper that groups related controls and sets a `role="group"` for assistive technology. It is often used to place an input next to its buttons, as in a `NumberField`. It also sets the `data-focus-within` state so you can style the group when any child is focused.

## 37: What is the Tabs component?

`Tabs` renders a set of tabs, each controlling a panel. You use `TabList`, `Tab` and `TabPanel` inside it. The keyboard arrow keys move between tabs, and `selectedKey` with `onSelectionChange` controls which tab is active.

```tsx
import { Tab, TabList, TabPanel, Tabs } from "react-aria-components";

<Tabs>
  <TabList aria-label="Settings">
    <Tab id="profile">Profile</Tab>
    <Tab id="billing">Billing</Tab>
  </TabList>
  <TabPanel id="profile">Profile form</TabPanel>
  <TabPanel id="billing">Billing form</TabPanel>
</Tabs>;
```

## 38: What is the Menu component?

`Menu` is a list of actions shown in a popover, usually opened by a `MenuTrigger`. Items are `MenuItem` elements and the `onAction` prop fires when one is chosen. It supports keyboard navigation and submenus.

## 39: What does MenuTrigger do?

`MenuTrigger` wires a trigger button to a `Menu` in a popover. It opens the menu on press and returns focus to the trigger when the menu closes. You put the trigger button and the menu as its two children.

## 40: What is the Toggle style component called in this library?

The toggle components are `ToggleButton` and `ToggleButtonGroup`. A `ToggleButton` holds a pressed or selected state, and a group can allow one or many selected items. The selected state appears as `data-selected` on the button.

## 41: What is the Switch component?

`Switch` is an on-off control that uses a `switch` role for assistive technology. You place visual parts inside it and use the `isSelected` and `onChange` props to read or set its state. It is the right choice for settings that take effect right away.

## 42: What is the RadioGroup component?

`RadioGroup` groups `Radio` elements so that only one option is selected at a time. It takes `value` and `onChange` for controlled use and a `Label` for its name. Arrow keys move the selection through the group.

## 43: What is the CheckboxGroup component?

`CheckboxGroup` groups several `Checkbox` elements and tracks an array of selected values. You give each `Checkbox` a `value` and the group receives the list in `onChange`. It sets the group role and labels it for assistive technology.

## 44: What is the Slider component?

`Slider` lets users pick a value within a range by dragging a thumb or using the arrow keys. It contains a `SliderTrack` and one or more `SliderThumb` elements. You set the range with `minValue`, `maxValue` and `step`.

## 45: What does ProgressBar render?

`ProgressBar` shows progress with a `progressbar` role and a value between `minValue` and `maxValue`. Use `value` for a determinate bar and leave it out for an indeterminate one. You can add a `Label` and a value text using the component's children.

## 46: What is the Tooltip component?

`Tooltip` shows extra information when a trigger is hovered or focused. It is paired with a `TooltipTrigger` that wraps the element and sets the delay. Tooltips are announced by screen readers through the trigger's `aria-describedby`.

## 47: What does TooltipTrigger do?

`TooltipTrigger` connects a trigger element to a `Tooltip` and controls when it opens. You set `delay` and `closeDelay` to control the timing in milliseconds. It handles hover and focus, so you do not wire events by hand.

## 48: What is Form used for in React Aria Components?

`Form` renders a native `form` element and adds validation display support for the fields inside it. You can set `validationBehavior` to `native` for browser validation or `aria` for ARIA-only validation. It accepts a `validationErrors` object to show server-side errors on fields.

```tsx
import { Button, Form, Input, Label, TextField } from "react-aria-components";

<Form
  onSubmit={(e) => {
    e.preventDefault();
  }}
>
  <TextField name="email" isRequired>
    <Label>Email</Label>
    <Input />
  </TextField>
  <Button type="submit">Send</Button>
</Form>;
```

## 49: What is FieldError for?

`FieldError` displays the validation message of a field. It appears only when the field is invalid, and you can place it inside a `TextField`, `Checkbox` or other field component. Its text comes from the validation state of the field.

## 50: What is Text used for inside a component?

`Text` renders a text element and gets its ID through a slot, so it can be the description or the error message of a field. It keeps the links between the field and its helper text correct. Use it for descriptions instead of a plain `p` inside a `TextField`.

# Moderate Questions (51-100)

## 51: How do you use Tailwind CSS with React Aria Components?

You can pass Tailwind utility classes straight to the `className` prop, and use the render prop function to switch classes by state. The official Tailwind plugin, `tailwindcss-react-aria-components`, adds variants that map to the `data-*` attributes, so you can write classes like `pressed:` or `selected:`. The plugin is a separate package from the components.

```tsx
import { Button } from "react-aria-components";

<Button className="rounded-md bg-blue-600 px-4 py-2 text-white pressed:bg-blue-700 focus-visible:ring-2">
  Save
</Button>;
```

## 52: How do you compose state-based class names without a helper?

Pass a function to `className`, read the render props, and return a string. This works without any extra library. For more complex conditions, a helper such as `clsx` keeps the code readable.

```tsx
import { Button } from "react-aria-components";

<Button
  className={({ isPressed, isDisabled }) =>
    ["btn", isPressed && "btn-pressed", isDisabled && "btn-disabled"]
      .filter(Boolean)
      .join(" ")
  }
>
  Submit
</Button>;
```

## 53: What is the composeRenderProps helper for?

`composeRenderProps` combines a function that a user passes with the library's own render props, so that both sets of values are available. It is used when you write a wrapper component that accepts `className` or `style` as either a string or a function. You get a function that returns the merged result.

## 54: How do you build a wrapper component that still accepts render props?

Accept the same prop types as the library component, then pass them through with `composeRenderProps`. The wrapper uses the library's render props and your own value together. This keeps your component as flexible as the original.

```tsx
import { Button, ButtonProps, composeRenderProps } from "react-aria-components";

export function PrimaryButton(props: ButtonProps) {
  return (
    <Button
      {...props}
      className={composeRenderProps(
        props.className,
        (className) => `primary ${className}`,
      )}
    />
  );
}
```

## 55: What is useRenderProps for?

`useRenderProps` is the hook the components use internally to turn a `className`, `style` or `children` value into a final value. You pass it the props and the state you computed, and it calls your function with the render props when one is given. Most app code does not need it, but it is the tool to reach for when you build your own component that accepts the same prop types.

## 56: What happens if you set a slot name that no parent component expects?

A slot only has an effect when a parent component reads a slot context. A `Heading` with `slot="title"` inside a `Dialog` gets the dialog's title ID, but the same `Heading` outside a dialog has no parent to link to. Pass a slot name that the parent does not define, and the element receives no extra props, so check the slot names in the component docs.

## 57: How do you use a slot to place a button in the footer of a dialog?

Mark the element with the slot name, and the parent component decides which context it reads. For a `Dialog`, the `Button` placed inside a footer can use the default slot. Named slots let you pass the right props to each part of a composite component without extra wiring.

```tsx
import { Button, Dialog, Heading } from "react-aria-components";

<Dialog>
  {({ close }) => (
    <>
      <Heading slot="title">Confirm</Heading>
      <p>Continue with this action?</p>
      <Button onPress={close}>Close</Button>
    </>
  )}
</Dialog>;
```

## 58: How does the Dialog render prop give you a close function?

The `Dialog` children can be a function that receives render props, including `close`. You call `close` to dismiss the overlay that contains the dialog. This avoids passing an `onOpenChange` callback down to the footer buttons.

## 59: How do you control a Modal from your own state?

Put the open state in React state and pass it to `Modal` through `isOpen` and `onOpenChange`. When the user dismisses the modal, the library calls `onOpenChange` with `false`, and you update your state. Use this pattern when a button elsewhere in the page opens the modal.

```tsx
import { Button, Dialog, Heading, Modal } from "react-aria-components";
import { useState } from "react";

export function ConfirmModal() {
  const [isOpen, setOpen] = useState(false);
  return (
    <>
      <Button onPress={() => setOpen(true)}>Delete</Button>
      <Modal isOpen={isOpen} onOpenChange={setOpen}>
        <Dialog>
          <Heading slot="title">Delete item?</Heading>
        </Dialog>
      </Modal>
    </>
  );
}
```

## 60: What happens to focus when a modal closes?

The library returns focus to the element that opened the overlay. This is handled by the `DialogTrigger` or by the modal's own focus restore logic. If you open the modal from your own state, make sure the opening element stays mounted so focus has a target.

## 61: How do you validate a TextField with a required rule?

Set `isRequired` on the `TextField`, and the component marks the input as required for assistive technology and native validation. The `FieldError` shows the message when the field is invalid and the form is submitted. You can give a custom message with a validation function.

```tsx
import {
  Button,
  FieldError,
  Form,
  Input,
  Label,
  TextField,
} from "react-aria-components";

<Form>
  <TextField isRequired name="name">
    <Label>Name</Label>
    <Input />
    <FieldError>Please enter your name.</FieldError>
  </TextField>
  <Button type="submit">Save</Button>
</Form>;
```

## 62: What does validationBehavior control on a Form?

It controls how validation is reported. `native` uses the browser's constraint validation, so the browser blocks the submit and shows its own messages. `aria` lets the form submit and announces errors through ARIA, so you can show errors in your own UI and handle them in your submit code. The choice changes how you write submit handling.

## 63: How do you show server-side validation errors on a Form?

Pass a `validationErrors` object to `Form`, where each key matches a field `name`. The matching `FieldError` shows the message from the server. Clear the errors when the user edits the field, so stale messages disappear.

```tsx
import {
  Form,
  FieldError,
  Input,
  Label,
  TextField,
} from "react-aria-components";

const serverErrors = { email: "This email is already registered." };

<Form validationErrors={serverErrors}>
  <TextField name="email">
    <Label>Email</Label>
    <Input />
    <FieldError />
  </TextField>
</Form>;
```

## 64: How do you validate with a custom function on a field?

Pass a `validate` function to the field. It receives the value and returns a string for an error, or `null` or `undefined` when the value is valid. The function runs when the value changes or the form is submitted, depending on the validation behavior.

```tsx
import { FieldError, Input, Label, TextField } from "react-aria-components";

<TextField
  name="username"
  validate={(value) => (value.length < 3 ? "Use at least 3 characters." : null)}
>
  <Label>Username</Label>
  <Input />
  <FieldError />
</TextField>;
```

## 65: How do you read the value of an uncontrolled form on submit?

Use the `FormData` object in the form's `onSubmit` handler. Each field with a `name` is included. Call `event.preventDefault()` first if you want to handle the submit yourself.

```tsx
import { Form, Input, Label, TextField, Button } from "react-aria-components";

<Form
  onSubmit={(e) => {
    e.preventDefault();
    const data = new FormData(e.currentTarget);
    console.log(data.get("email"));
  }}
>
  <TextField name="email">
    <Label>Email</Label>
    <Input />
  </TextField>
  <Button type="submit">Send</Button>
</Form>;
```

## 66: How do you use React Aria Components with a form library such as React Hook Form?

You use the field components as controlled inputs. Pass `value` and `onChange` from the form library's controller to the `TextField`, and show the error through `FieldError` when `isInvalid` is set. This keeps the field's ARIA wiring while the form library owns the state.

## 67: What is the DatePicker component?

`DatePicker` combines a `DateField` for typed input with a `Calendar` in a popover. It handles locale formatting, keyboard navigation in the calendar and the open and close behavior. Use it for a single date selection.

## 68: How do you render a calendar on its own?

Use the `Calendar` component with `CalendarGrid`, `CalendarCell` and the header components. It takes `value` or `defaultValue` as a `CalendarDate` from `@internationalized/date`. It is a full control with no input field attached.

## 69: Which package provides the date objects that these components use?

The date components use `@internationalized/date`. Its `CalendarDate`, `CalendarDateTime` and `ZonedDateTime` types are the values you pass to `value` and read from `onChange`. Native JavaScript `Date` objects are not used by these components.

```tsx
import { CalendarDate } from "@internationalized/date";
import { DatePicker } from "react-aria-components";

<DatePicker defaultValue={new CalendarDate(2026, 12, 27)}>
  {/* DateInput and Popover go here */}
</DatePicker>;
```

## 70: How do you change the locale for the date and number components?

Wrap your app or part of it in `I18nProvider` and set the `locale` prop, such as `de-DE`. Formatting, calendar names and text direction then follow that locale. Without the provider, the components use the browser locale.

```tsx
import { I18nProvider } from "react-aria-components";

<I18nProvider locale="de-DE">
  {/* date and number fields here use German formats */}
</I18nProvider>;
```

## 71: How does I18nProvider affect right-to-left layouts?

Setting an RTL locale such as `ar-AE` makes the components report a right-to-left direction. The keyboard arrow behavior in sliders and listboxes flips, and the `dir` attribute follows the locale. You still need CSS that handles the layout direction.

## 72: How do you use ListBox with a virtualized list for many items?

Wrap the `ListBox` in `Virtualizer` and pass a layout such as `ListLayout`. The virtualizer renders only the rows in view and the layout sets each row's height. Use it for lists with thousands of items.

```tsx
import {
  ListBox,
  ListBoxItem,
  ListLayout,
  Virtualizer,
} from "react-aria-components";

<Virtualizer layout={ListLayout} layoutOptions={{ rowHeight: 32 }}>
  <ListBox aria-label="Countries" items={countries}>
    {(item) => <ListBoxItem>{item.name}</ListBoxItem>}
  </ListBox>
</Virtualizer>;
```

## 73: What is the role of Virtualizer for a Table?

For a `Table`, you pair `Virtualizer` with `TableLayout` so that rows and column widths are computed for the layout. The `rowHeight` option sets a fixed row size. The table renders only the visible rows, which keeps long data sets responsive.

## 74: What is the Table component?

`Table` renders an accessible data grid with `TableHeader`, `Column`, `TableBody`, `Row` and `Cell`. It supports selection, sorting, row actions and drag and drop. You pass `items` to `TableBody` to render data from an array.

```tsx
import {
  Cell,
  Column,
  Row,
  Table,
  TableBody,
  TableHeader,
} from "react-aria-components";

<Table aria-label="Files">
  <TableHeader>
    <Column isRowHeader>Name</Column>
    <Column>Size</Column>
  </TableHeader>
  <TableBody items={files}>
    {(file) => (
      <Row id={file.id}>
        <Cell>{file.name}</Cell>
        <Cell>{file.size}</Cell>
      </Row>
    )}
  </TableBody>
</Table>;
```

## 75: How do you make a table column sortable?

Set `allowsSorting` on the `Column`, then pass `sortDescriptor` and `onSortChange` to the `Table`. You update the items in your state when the sort changes. The library tracks the direction for you as `ascending` or `descending`.

```tsx
import { useState } from "react";
import {
  Column,
  Table,
  TableHeader,
  type SortDescriptor,
} from "react-aria-components";

const [sortDescriptor, setSortDescriptor] = useState<SortDescriptor>({
  column: "name",
  direction: "ascending",
});

<Table sortDescriptor={sortDescriptor} onSortChange={setSortDescriptor}>
  <TableHeader>
    <Column id="name" allowsSorting>
      Name
    </Column>
  </TableHeader>
  {/* TableBody goes here */}
</Table>;
```

## 76: How do you add row selection to a Table?

Set `selectionMode` on the `Table` to `single` or `multiple`, and control the selection with `selectedKeys` and `onSelectionChange` if you need it. Each row needs a unique `id`. The table adds a checkbox column automatically when the mode is `multiple`.

```tsx
import { useState } from "react";
import { Selection, Table } from "react-aria-components";

const [selected, setSelected] = useState<Selection>(new Set());

<Table
  aria-label="Users"
  selectionMode="multiple"
  selectedKeys={selected}
  onSelectionChange={setSelected}
>
  {/* TableHeader and TableBody go here */}
</Table>;
```

## 77: What is the Selection type and what values can it hold?

`Selection` is either the string `all`, meaning every item is selected, or a `Set` of item keys. Check for `all` before you iterate over the set. Use `Set` operations to read the chosen keys in your handler.

## 78: What is the difference between selectionMode and selectionBehavior?

`selectionMode` decides how many items can be selected, using `none`, `single` or `multiple`. `selectionBehavior` decides what a click does, such as `toggle` to add and remove a row or `replace` to select only the clicked row. Both are props on the collection components.

## 79: How do you disable a single row in a Table or ListBox?

Pass the row's key to `disabledKeys` on the collection, or set `isDisabled` on the item. Disabled items can be focused but not selected or pressed. Screen readers announce them as dimmed.

## 80: How do you respond when a user activates a row?

Use `onAction` on a `ListBox`, `GridList` or `Menu`, or `onRowAction` on a `Table`. The handler receives the item key. This is the right event for navigation, and it is separate from the selection event.

```tsx
import { Row, Table } from "react-aria-components";

<Table
  aria-label="Projects"
  onRowAction={(key) => router.push(`/projects/${key}`)}
>
  {/* TableHeader and TableBody go here */}
</Table>;
```

## 81: What does the Collection component do?

`Collection` renders the items of a collection from a data source and a render function. It works with the `items` prop and passes each item to the children function. It is useful when you build your own collection component on top of the library.

## 82: What is useListData and why use it?

`useListData` is a hook from the stately layer that manages an array of items with methods such as `append`, `remove`, `update` and `move`. You pass its `items` to a collection and call its methods from your handlers. It is the simplest way to keep a list in sync with the UI.

```tsx
import { useListData } from "react-aria-components";
import { ListBox, ListBoxItem } from "react-aria-components";

const list = useListData({
  initialItems: [{ id: "a", name: "Alpha" }],
});

<ListBox aria-label="Items" items={list.items}>
  {(item) => <ListBoxItem>{item.name}</ListBoxItem>}
</ListBox>;
```

## 83: What is useAsyncList and when do you use it?

`useAsyncList` loads items from an async function, and it handles loading state, sorting and error states. You give it a `load` function that returns the items for a page, and a `sort` function if you need server-side sorting. Use it for remote data in a table or list.

## 84: What is useTreeData for?

`useTreeData` builds a tree from a flat or nested list and gives you helper methods for moving and updating nodes. You pass its `items` to a `Tree`. It is the matching data hook for the `Tree` component.

## 85: How do you build a tree of expandable items?

Use `Tree` with `TreeItem` elements, and nest child items inside each `TreeItem`. The tree handles arrow keys to expand and collapse. Control the expanded state with `expandedKeys` and `onExpandedChange` when you need to save it.

## 86: What is the TagGroup component?

`TagGroup` renders a set of `Tag` elements that users can select or remove. It has a `TagList` for the items and an optional `Label`. Use it for chips, filters and labels that the user can remove.

## 87: How do you let users remove a tag?

Set `allowsRemoving` on the `TagGroup`, and provide an `onRemove` handler that deletes the key from your state. Each tag shows a remove button that the library focuses in the right order when items change.

## 88: What is GridList and how does it differ from ListBox?

`GridList` is a list where each item can contain interactive elements, such as buttons and checkboxes, and it uses grid keyboard navigation. `ListBox` is for picking one or more options, with focus on the value. Use `GridList` when each row has its own actions.

## 89: How do you make a list draggable?

Create the drag and drop hooks with `useDragAndDrop` and pass the result to the collection as `dragAndDropHooks`. You provide `getItems` to build the drag data for each item, and `renderDragPreview` for the preview. The collection then handles keyboard and pointer dragging.

```tsx
import { ListBox, ListBoxItem, useDragAndDrop } from "react-aria-components";

const { dragAndDropHooks } = useDragAndDrop({
  getItems: (keys) => [...keys].map((key) => ({ "text/plain": String(key) })),
});

<ListBox aria-label="Tasks" dragAndDropHooks={dragAndDropHooks}>
  {/* ListBoxItems go here */}
</ListBox>;
```

## 90: How do you handle a drop that reorders items?

Provide an `onReorder` or `onMove` handler in the `useDragAndDrop` options. The event tells you which keys moved and the target key. You update your list state with that order, and the library handles the visual drop indicator.

## 91: What is the DropIndicator component for?

`DropIndicator` draws the line or highlight that shows where a dragged item will land. The library renders it between items during a drag. You can style it with CSS by targeting its `react-aria-DropIndicator` class name.

## 92: What does FileTrigger do?

`FileTrigger` opens the native file picker from a button press and calls `onSelect` with the chosen files. It is a wrapper that renders a hidden file input and passes the click to it. Set `acceptedFileTypes` and `allowsMultiple` to control what the user can pick.

```tsx
import { Button, FileTrigger } from "react-aria-components";

<FileTrigger
  acceptedFileTypes={["image/png", "image/jpeg"]}
  allowsMultiple
  onSelect={(files) => {
    if (files) console.log(Array.from(files));
  }}
>
  <Button>Upload images</Button>
</FileTrigger>;
```

## 93: What is the DropZone component?

`DropZone` is a target that accepts files or text dropped from outside the page. It reports its drop-target state through a data attribute, so you can highlight it with CSS while a drag is over it. Pair it with a `Button` or text inside it to explain what to do.

## 94: How do you test a React Aria Components button with Testing Library?

Use `@testing-library/react` to render the component and `@testing-library/user-event` to interact with it. Query by role and name, then fire a click. The `onPress` handler runs because the press events are based on pointer and keyboard events.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { Button } from "react-aria-components";

it("calls onPress", async () => {
  const onPress = vi.fn();
  render(<Button onPress={onPress}>Save</Button>);
  await userEvent.click(screen.getByRole("button", { name: "Save" }));
  expect(onPress).toHaveBeenCalledTimes(1);
});
```

## 95: Why might a test of a Select need extra steps?

The listbox sits in a popover that only exists after the trigger opens, so the test must open the trigger first and then query the options with `screen`, not the render container. Use `userEvent` for interactions, because it fires the pointer and keyboard sequence that the press hooks listen for, which a bare `fireEvent.click` may not cover.

## 96: How do you query a ListBox item by its text in a test?

Query the `option` role with the item name. The `ListBoxItem` renders with `role="option"`, so `getByRole('option', { name: 'Apple' })` is the stable choice. Avoid selecting by the class name, because class names are styling details.

## 97: How do you test a Form submit handler?

Render the `Form` with an `onSubmit` mock, fill the fields with `userEvent.type`, and click the submit button. Check that the mock received the `FormData` or the expected values. Test the error messages by submitting an empty required field and checking for the `FieldError` text.

## 98: Where should the disabled state of a control come from when a wrapper and a context both set it?

If a wrapper sets `isDisabled` as a prop and a parent context also sets it, the two values can disagree. Decide on one source of truth, such as the context for a whole form, and pass the disabled value only from there. Check the component's resolved `data-disabled` attribute in a test to confirm what the user sees.

## 99: How do you keep the same look for focus rings across components?

Use one shared CSS rule keyed on `[data-focus-visible]`, and apply it to every component class. This keeps the ring consistent and avoids showing it on mouse clicks. Put the rule in a single stylesheet so it applies to all components.

```css
.react-aria-Button[data-focus-visible],
.react-aria-TextField input[data-focus-visible],
.react-aria-ListBoxItem[data-focus-visible] {
  outline: 2px solid #2563eb;
  outline-offset: 2px;
}
```

## 100: How do you add a loading indicator to a ListBox or Table that loads more items?

Place a `ListBoxLoadMoreItem` or `TableLoadMoreItem` at the end of the collection, and set its `isLoading` prop while a page is in flight. Fetch the next page from your load-more handler, which the collection calls when the sentinel row comes into view. `useAsyncList` is a good source for this data, since it tracks the loading state for you.

# Advanced Questions (101-150)

## 101: How are React Aria Components, React Aria and React Stately related?

React Aria provides the low-level hooks, such as `useButton`, that handle accessibility, focus and interaction. React Stately provides state hooks, such as `useListState` and `useComboBoxState`, that manage values and collections without any DOM. React Aria Components is the layer that combines both into ready-made components, and it depends on `react-aria` and `react-stately` as packages.

## 102: When should you pick React Aria hooks instead of React Aria Components?

Pick the hooks when you need a DOM structure that the components cannot produce, such as a custom wrapper element that sits between parts of a control. Also use them when you need to support an older React version or avoid the component context overhead. Most product UI is faster to build with the components, and the hooks give full control at the cost of more code.

## 103: How does React Spectrum relate to React Aria Components?

React Spectrum is Adobe's styled design system, with components that use the same React Aria hooks and come with Spectrum styling. React Aria Components are the unstyled version of the same accessibility and interaction logic, so you can build your own look. Both are maintained in the same repository, and they share the same interaction behavior.

## 104: What is the difference between React Stately state and the components' own state?

Stately hooks hold the logic for values, selection, sorting and open state, and they return plain objects with no DOM. The components call these hooks internally and expose the state through render props and data attributes. You can use a stately hook yourself when you need the state outside a component, such as to share selection with a toolbar.

## 105: How does the collection system work internally?

Collection components build a tree of nodes from the children you pass, using `CollectionBuilder` in the current versions. Each node has a key and a type, and the stately layer reads that tree to answer questions such as which item is next. Because the tree is separate from the DOM, the same collection can render as a list, a table or a virtualized view.

## 106: What is the purpose of CollectionBuilder?

`CollectionBuilder` is the exported component that runs the collection build step. It renders your children in a pass that records the nodes, and then renders the visible output from those nodes. Custom collection components use it so that their items take part in the same keyboard and selection logic as the built-in ones.

## 107: What is createLeafComponent used for?

`createLeafComponent` creates a component that is a leaf of a collection, such as a single list item or a table cell. Your leaf component receives the item props and registers itself into the collection tree. It is for building a custom collection item type that the library does not provide.

## 108: What is createBranchComponent used for?

`createBranchComponent` creates a component that can hold children, such as a section or a row group. It lets your custom structure register nested nodes in the same tree as the built-in components. It is the counterpart of `createLeafComponent` for container nodes.

## 109: What is the Collection renderer context?

The collection renderer context lets a component swap how a collection's nodes are turned into elements. The default renderer draws the collection as usual, and a custom renderer can change the markup without changing the collection logic. It is used by the library's virtualizer and by advanced custom components.

## 110: How does Virtualizer decide which items to render?

`Virtualizer` asks its layout for the position and size of each item, then renders only the items that intersect the visible area. The layout, such as `ListLayout`, `GridLayout` or `TableLayout`, computes those rectangles from the options you pass. As the user scrolls, the virtualizer updates the set of visible items.

## 111: What is the difference between ListLayout and GridLayout?

`ListLayout` arranges items in a single vertical column with a fixed or estimated row height. `GridLayout` arranges items in rows and columns, and it uses the item width and gap to lay them out. Pick `ListLayout` for lists and `GridLayout` for card grids.

## 112: What is WaterfallLayout used for?

`WaterfallLayout` arranges items into columns of varying heights, like a Pinterest style masonry grid. It places each new item in the shortest column so the grid looks even. Use it when items have different heights and you want to avoid large gaps.

## 113: Why does Virtualizer need an estimated item size?

The virtualizer must know roughly how tall each row is before it measures it. An accurate `rowHeight` or `estimatedRowHeight` keeps the scrollbar and the rendered range stable. If the estimate is far from the real size, the scrollbar jumps as items are measured.

## 114: What does shouldObserveItemSize change on Virtualizer?

When this option is on, the virtualizer watches the rendered items with a resize observer and updates the layout when their size changes. It is useful when item heights depend on content, such as wrapped text. It costs more work per frame, so leave it off when rows have fixed heights.

## 115: How do you virtualize a Table with fixed-height rows?

Wrap the `Table` in a `Virtualizer` with `TableLayout`, and set a `rowHeight` in the layout options. Give the table container a fixed height and `overflow` so the scroll area exists. Only the rows in view are rendered in the DOM.

```tsx
import { Table, TableLayout, Virtualizer } from "react-aria-components";

<div style={{ height: 400, overflow: "auto" }}>
  <Virtualizer layout={TableLayout} layoutOptions={{ rowHeight: 40 }}>
    <Table aria-label="Orders">{/* TableHeader and TableBody go here */}</Table>
  </Virtualizer>
</div>;
```

## 116: What is a performance risk with render props on large lists?

The render function runs for every item that is rendered, so an expensive computation inside it runs many times per scroll. Keep heavy work outside the item function, and memoize the items array with `useMemo`. Pass stable callback references to avoid re-rendering the whole collection on each state change.

## 117: How do you reduce re-renders when the selection changes in a big table?

Keep the `selectedKeys` state as a single `Set` in the parent, and avoid creating a new `Set` when the value is unchanged. Memoize the `items` array and the column definitions so they do not change identity on each render. Split row rendering into a memoized child component when each row does expensive work.

## 118: How does bundle size compare when you import only the components you need?

The package is set up with per-component entry points, and modern bundlers tree-shake unused components. Import from the root for convenience, but check the built output of your app to confirm that unused components are removed. Use the bundle analyzer of your build tool to measure the effect rather than relying on assumptions.

## 119: How do you check accessibility of a React Aria Components app?

Use the built-in roles and labels first, then run an automated checker such as axe in your tests. Check keyboard navigation with Tab, arrow keys and Escape for each composite widget. Test with a screen reader on at least one platform, since automated tools miss announcement and focus order problems.

## 120: Why does every collection need an accessible name?

A `ListBox`, `Table`, `Tree` or `Menu` without a name is announced with a generic role, and users cannot tell what it is. Set `aria-label` or link a `Label` with `aria-labelledby`. The library does not create a name for you, because only you know what the collection means.

## 121: How do you label a Select for screen readers?

Put a `Label` inside the `Select`, and the library links the label to the trigger button. The trigger announces the label and the selected value. Without a label, the control has no accessible name even if it displays a value.

## 122: What is the aria-describedby link used for in fields?

The `Text` description and the `FieldError` message are linked to the input through `aria-describedby`. Screen readers read these after the label when the user focuses the input. The library creates the link automatically when the text sits inside the field.

## 123: How does a focus ring show only for keyboard users?

The components set `data-focus-visible` only when the element receives focus from a keyboard or an assistive technology, not from a mouse click. Style the ring with that attribute instead of `:focus`. This matches the browser default while keeping mouse users free of rings.

## 124: How do you make a custom component keyboard accessible with these tools?

Use the matching React Aria hook for the behavior, such as `useButton` or `useFocusRing`, and spread the returned props on your own element. The hook handles keyboard events and ARIA attributes. You provide the markup and the visual states.

## 125: What is Focusable used for?

`Focusable` makes a child element focusable and handles the focus events of its children. It is used when a custom element should join the focus order and expose the same focus state as the library components. It keeps focus and blur consistent with the rest of the page.

## 126: Does React Aria Components work with server-side rendering in Next.js?

Yes, the components render on the server and hydrate on the client. The package uses the `client-only` import in some entry points, so the components that need the browser must run in a client component. In Next.js App Router, add `'use client'` at the top of any file that uses the components and passes them event handlers.

```tsx
"use client";

import { Button } from "react-aria-components";

export function SaveButton() {
  return <Button onPress={() => console.log("saved")}>Save</Button>;
}
```

## 127: Why can you see a hydration mismatch when using a Popover or Select on the server?

Popovers and trigger positions depend on measurements that exist only in the browser. The server output and the first client render can differ when ids or sizes come from random or time-based values. Keep the components inside a client boundary and avoid reading `window` or `Date.now()` during render.

## 128: How do you use React Aria Components with server actions in Next.js?

Keep the form in a client component. In its `onSubmit` handler, call `event.preventDefault()`, read the `FormData`, and send it to the server action. Show the returned errors through `validationErrors` on `Form`. This keeps the validation UI in the library while the data work runs on the server.

## 129: How should you handle a validation error returned from a server action?

Map the returned error object to the field names and pass it to `Form` as `validationErrors`. The field shows its `FieldError` message and the focus can move to the first invalid field. Clear the server error state when the user edits that field.

## 130: What is the difference between validationBehavior="native" and "aria" for security and UX?

`native` uses browser constraint validation, which blocks submission on the client and also gives users built-in messages. `aria` lets the form submit and reports the errors through ARIA, which is useful when you run your own server validation. Neither replaces server-side validation, because a client can send any request.

## 131: How do you migrate from @react-aria hooks to React Aria Components?

Replace your hand-written markup with the matching component, and move the hook props to the component props, such as `onPress` and `isDisabled`. Remove the hook spreads and the ids you generated manually. Migrate one composite widget at a time and test keyboard behavior after each change.

## 132: Why should you prefer the className render function over hard-coded class strings for state styles?

A string `className` cannot react to state, so any pressed or selected styling would need your own event handlers and extra state. The render function receives `isPressed`, `isSelected` and the rest on every render, so the class follows the component state. It is the same mechanism the Tailwind plugin's state variants rely on in the data attributes.

## 133: Why pass an array to the items prop instead of mapping over it in the children?

Mapping in the children creates the elements directly, so the collection only sees the rendered nodes. Passing `items` with a function child lets the collection know the data, so keyboard navigation, selection and sorting work from the data itself. The same pattern is used by `Table`, `Tree` and `ComboBox`.

## 134: What should you do when a React Aria Components upgrade changes a class name?

Check the changelog for renamed class names and data attributes, then update your CSS selectors. Search your stylesheets for the old `react-aria-` names and the data attributes you target. Run the visual tests on the main screens after the upgrade.

## 135: How do you keep styles consistent across design system components built on these primitives?

Put the shared tokens in CSS variables, and use one class per component variant on top of the `react-aria-` class names. Keep the state rules, such as pressed and focus-visible, in one shared stylesheet. This makes theme changes a token change rather than a set of edits across components.

## 136: How do you handle a component that must work in an iframe or shadow DOM?

Components that use portals, such as `Popover` and `Modal`, render into `document.body` by default. In an iframe or shadow DOM, you need to pass a container or render the overlay inside the same root that holds your styles. Test focus and keyboard events in that environment, since focus traps depend on the document.

## 137: Why might a Popover appear behind other content in a complex layout?

The popover renders in a portal at the end of the body, so it can be covered by an element that has a higher `z-index` in your own stacking context. Set a z-index on `.react-aria-Popover` in your stylesheet that is higher than the page content. Check transform and filter parents, since they create new stacking contexts.

## 138: How do you handle a long-running action that must stop when a dialog closes?

Use the `Dialog` close function and an `AbortController` in the action that starts the work. Abort it in the cleanup of the effect that owns the request, or in the `onOpenChange` handler when the dialog closes. This prevents a late response from updating state after the user dismissed the dialog.

## 139: What is the risk of putting a Modal inside a component that re-mounts often?

Each mount creates a new overlay and focus trap, and a remount during an open dialog can lose focus or restore it to the wrong element. Keep the modal mounted at a stable place in the tree and control it with `isOpen`. Move the state up to a parent that does not re-mount.

## 140: How do you choose between Select and ComboBox?

Use `Select` when the list is short and the user only picks one value from a known set. Use `ComboBox` when the list is long or the user may type a value that is not in the list. `ComboBox` adds an input with filtering, so it costs more to test and style.

## 141: How do you set up a custom ListBox that also needs context from a parent?

Read the context in the child with the matching `useContextProps` or the component's context object, and merge it with the child's own props. Use the matching context's `Provider` when the child is far down the tree, and give it the value to share. Test that a prop set directly on the child still wins over the provided default.

## 142: What does DialogTrigger do with focus when the dialog contains a form?

The dialog moves focus into its content when it opens, and the trigger gets focus back when it closes. Check the focus order with the keyboard, and set `autoFocus` on the field you want focused first, since that is the explicit choice rather than an assumption about the first element.

## 143: What is SharedElementTransition for?

`SharedElementTransition` coordinates animations between elements that move from one place to another, such as a list item that opens into a dialog. It uses the same element identity across the two states to animate the change. It is an advanced component for transitions that the CSS alone cannot express.

## 144: What is PreviewTrigger used for?

`PreviewTrigger` shows a preview popover when a user hovers over a trigger for a short time, such as a link preview. It controls the delay and closes when the pointer leaves. Use it for supplementary content, not for actions, since the content must not be the only way to reach something.

## 145: What is the Wizard component and what is it built on?

`Wizard` is a multi-step flow component exported with `WizardStepList`, `WizardStep`, `WizardPanels` and `WizardPanel`. Its props extend the `Tabs` props, so the steps behave like tabs with a step list and a panel for each step. Check the current docs before you build on it, since the step API is newer than the core components.

## 146: How do you show toast notifications with React Aria Components?

The toast components are marked unstable, so their names carry the `UNSTABLE_` prefix. You create a queue with `UNSTABLE_ToastQueue`, render `UNSTABLE_ToastRegion` with a `UNSTABLE_ToastList` and `UNSTABLE_Toast` items, and call the queue's `add` method to show a message. Use the queue from a single place in your app, and keep important messages from auto-closing.

## 147: What is the Sheet component for?

`Sheet` is a side panel built from `SheetTrigger`, `SheetOverlay`, `SheetBackdrop` and `SheetContent`. It opens over the page like a drawer and handles focus and dismissal for you. Use it for secondary forms and filters, and check the current docs because the sheet API is newer than the core components.

## 148: How do you make the columns of a Table resizable?

Wrap the table in `ResizableTableContainer` and place a `ColumnResizer` inside each column header that should resize. The container keeps the widths of the columns in state while the user drags a handle. Test both mouse drag and keyboard resizing, since the two use separate input paths.

## 149: How do you decide between a React Aria Components button and a plain HTML button in production code?

Use the component when the control needs a press event for mouse, touch and keyboard, or when it sits inside a composite widget that expects the library's context. A plain `button` is fine for simple submit or reset actions inside a native form. The library adds value when the behavior is shared, and you lose nothing by starting with the component.

## 150: What is the biggest trade-off of using React Aria Components in a large team?

The main trade-off is more upfront styling and testing work, because the components ship no visual design and each state needs a rule. In return you get consistent accessibility, keyboard behavior and internationalization that a team would otherwise build component by component. Document the class names, data attributes and context usage so new developers follow the same patterns.
