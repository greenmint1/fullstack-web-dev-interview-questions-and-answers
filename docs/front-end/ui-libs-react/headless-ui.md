# Headless UI Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions and answers about Headless UI for React: 50 easy, 50 moderate and 50 advanced. The answers target `@headlessui/react` version 2.2.10, the v2 API with standalone component names such as `MenuButton` and `DialogPanel`. Where the older dot notation (`Menu.Button`) still appears in codebases, the answers call it out as legacy.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Headless UI?](#1-what-is-headless-ui)
- [2: How do you install Headless UI in a React project?](#2-how-do-you-install-headless-ui-in-a-react-project)
- [3: Which React versions does Headless UI support?](#3-which-react-versions-does-headless-ui-support)
- [4: What is the difference between Headless UI v1 and v2?](#4-what-is-the-difference-between-headless-ui-v1-and-v2)
- [5: How do you import the components in v2?](#5-how-do-you-import-the-components-in-v2)
- [6: What does the Menu component render by default?](#6-what-does-the-menu-component-render-by-default)
- [7: How do you build a basic dropdown menu?](#7-how-do-you-build-a-basic-dropdown-menu)
- [8: Why do you prefer data attributes over render props for styling in v2?](#8-why-do-you-prefer-data-attributes-over-render-props-for-styling-in-v2)
- [9: Which data attribute appears when a menu item has keyboard or mouse focus?](#9-which-data-attribute-appears-when-a-menu-item-has-keyboard-or-mouse-focus)
- [10: What is the Button component?](#10-what-is-the-button-component)
- [11: How do you render a Switch that toggles a boolean?](#11-how-do-you-render-a-switch-that-toggles-a-boolean)
- [12: What does the Label component do?](#12-what-does-the-label-component-do)
- [13: What is the Description component for?](#13-what-is-the-description-component-for)
- [14: What is the Field component?](#14-what-is-the-field-component)
- [15: How do you build a text input with a label and a hint?](#15-how-do-you-build-a-text-input-with-a-label-and-a-hint)
- [16: What is the Input component?](#16-what-is-the-input-component)
- [17: What does the Textarea component provide?](#17-what-does-the-textarea-component-provide)
- [18: What is the Select component?](#18-what-is-the-select-component)
- [19: How do you create a fieldset with a legend?](#19-how-do-you-create-a-fieldset-with-a-legend)
- [20: What is the Checkbox component?](#20-what-is-the-checkbox-component)
- [21: How do you make a Checkbox controlled?](#21-how-do-you-make-a-checkbox-controlled)
- [22: What is the Radio group component?](#22-what-is-the-radio-group-component)
- [23: Which components make up a tabs widget in Headless UI?](#23-which-components-make-up-a-tabs-widget-in-headless-ui)
- [24: How do you render a basic tabs component?](#24-how-do-you-render-a-basic-tabs-component)
- [25: What does the Disclosure component do?](#25-what-does-the-disclosure-component-do)
- [26: What does the DisclosurePanel do when the disclosure is closed?](#26-what-does-the-disclosurepanel-do-when-the-disclosure-is-closed)
- [27: What is the Dialog component?](#27-what-is-the-dialog-component)
- [28: Which props does Dialog require?](#28-which-props-does-dialog-require)
- [29: How do you render a basic modal dialog?](#29-how-do-you-render-a-basic-modal-dialog)
- [30: What is the DialogTitle component for?](#30-what-is-the-dialogtitle-component-for)
- [31: What is the DialogBackdrop component?](#31-what-is-the-dialogbackdrop-component)
- [32: What is the Portal component?](#32-what-is-the-portal-component)
- [33: What is the Popover component?](#33-what-is-the-popover-component)
- [34: What is the Listbox component?](#34-what-is-the-listbox-component)
- [35: How do you build a basic Listbox?](#35-how-do-you-build-a-basic-listbox)
- [36: What is the Combobox component?](#36-what-is-the-combobox-component)
- [37: What is the ComboboxInput component for?](#37-what-is-the-comboboxinput-component-for)
- [38: Why is displayValue needed on ComboboxInput?](#38-why-is-displayvalue-needed-on-comboboxinput)
- [39: What is the ComboboxButton component?](#39-what-is-the-comboboxbutton-component)
- [40: What is the Menu anchor prop?](#40-what-is-the-menu-anchor-prop)
- [41: Which placements are valid for the anchor prop?](#41-which-placements-are-valid-for-the-anchor-prop)
- [42: What happens to Menu items when the menu closes?](#42-what-happens-to-menu-items-when-the-menu-closes)
- [43: How do you close a Dialog or Popover from a child button?](#43-how-do-you-close-a-dialog-or-popover-from-a-child-button)
- [44: What is the Transition component?](#44-what-is-the-transition-component)
- [45: Which class props does Transition accept?](#45-which-class-props-does-transition-accept)
- [46: How do you fade in a panel with Transition?](#46-how-do-you-fade-in-a-panel-with-transition)
- [47: What is the transition prop on Dialog and TransitionChild?](#47-what-is-the-transition-prop-on-dialog-and-transitionchild)
- [48: What are the transition event callbacks?](#48-what-are-the-transition-event-callbacks)
- [49: How do you make a component render with a custom element?](#49-how-do-you-make-a-component-render-with-a-custom-element)
- [50: How can you style a component based on its state?](#50-how-can-you-style-a-component-based-on-its-state)

### Moderate Questions (51-100)

- [51: How do you use Headless UI in a Next.js App Router project?](#51-how-do-you-use-headless-ui-in-a-nextjs-app-router-project)
- [52: Why does a Dialog need a Portal in some layouts?](#52-why-does-a-dialog-need-a-portal-in-some-layouts)
- [53: How do you control the initial focus inside a Dialog?](#53-how-do-you-control-the-initial-focus-inside-a-dialog)
- [54: What is the difference between autoFocus and initialFocus?](#54-what-is-the-difference-between-autofocus-and-initialfocus)
- [55: How do you handle a form submit with Headless UI controls?](#55-how-do-you-handle-a-form-submit-with-headless-ui-controls)
- [56: How do you show a validation error on a Field?](#56-how-do-you-show-a-validation-error-on-a-field)
- [57: How does the disabled prop on Field work?](#57-how-does-the-disabled-prop-on-field-work)
- [58: How do you build a searchable Combobox that fetches results?](#58-how-do-you-build-a-searchable-combobox-that-fetches-results)
- [59: What does the nullable behavior of Combobox mean in v2?](#59-what-does-the-nullable-behavior-of-combobox-mean-in-v2)
- [60: How do you allow multiple selections in a Listbox?](#60-how-do-you-allow-multiple-selections-in-a-listbox)
- [61: What does the by prop do on Listbox and Combobox?](#61-what-does-the-by-prop-do-on-listbox-and-combobox)
- [62: How does the virtual prop help with long option lists?](#62-how-does-the-virtual-prop-help-with-long-option-lists)
- [63: How do you prevent an option from being selected?](#63-how-do-you-prevent-an-option-from-being-selected)
- [64: How does keyboard navigation work in a Menu?](#64-how-does-keyboard-navigation-work-in-a-menu)
- [65: How do you group Menu items with headings and separators?](#65-how-do-you-group-menu-items-with-headings-and-separators)
- [66: How do you put a link inside a MenuItem?](#66-how-do-you-put-a-link-inside-a-menuitem)
- [67: How do you control which tab is selected?](#67-how-do-you-control-which-tab-is-selected)
- [68: What does the manual prop on TabGroup do?](#68-what-does-the-manual-prop-on-tabgroup-do)
- [69: How do you lay out tabs vertically?](#69-how-do-you-lay-out-tabs-vertically)
- [70: How do you render a popover with a form inside?](#70-how-do-you-render-a-popover-with-a-form-inside)
- [71: What is PopoverGroup for?](#71-what-is-popovergroup-for)
- [72: How do you group Switch controls?](#72-how-do-you-group-switch-controls)
- [73: How do you display a loading state inside a Combobox?](#73-how-do-you-display-a-loading-state-inside-a-combobox)
- [74: How do you test a Headless UI Dialog with React Testing Library?](#74-how-do-you-test-a-headless-ui-dialog-with-react-testing-library)
- [75: How do you test a Listbox selection?](#75-how-do-you-test-a-listbox-selection)
- [76: How do you animate a Dialog when it opens and closes?](#76-how-do-you-animate-a-dialog-when-it-opens-and-closes)
- [77: What are the data-closed and data-enter attributes used for?](#77-what-are-the-data-closed-and-data-enter-attributes-used-for)
- [78: How do Transition's class props differ from the data attributes?](#78-how-do-transitions-class-props-differ-from-the-data-attributes)
- [79: How do you run code after a leave animation finishes?](#79-how-do-you-run-code-after-a-leave-animation-finishes)
- [80: How do you run code before an element enters?](#80-how-do-you-run-code-before-an-element-enters)
- [81: How do you make a Menu render through a portal?](#81-how-do-you-make-a-menu-render-through-a-portal)
- [82: What does the modal prop on MenuItems do?](#82-what-does-the-modal-prop-on-menuitems-do)
- [83: How does the horizontal prop change a Listbox?](#83-how-does-the-horizontal-prop-change-a-listbox)
- [84: How do you render a Listbox selection with a custom label?](#84-how-do-you-render-a-listbox-selection-with-a-custom-label)
- [85: What does the static prop do on a render-prop component?](#85-what-does-the-static-prop-do-on-a-render-prop-component)
- [86: What does the unmount prop do?](#86-what-does-the-unmount-prop-do)
- [87: When should a TabPanel stay mounted?](#87-when-should-a-tabpanel-stay-mounted)
- [88: What is the DataInteractive component?](#88-what-is-the-datainteractive-component)
- [89: How do you move focus to a specific element inside a Dialog?](#89-how-do-you-move-focus-to-a-specific-element-inside-a-dialog)
- [90: What is the FocusTrap component?](#90-what-is-the-focustrap-component)
- [91: How do you show a tooltip with Headless UI?](#91-how-do-you-show-a-tooltip-with-headless-ui)
- [92: How do you close a Popover from inside its panel?](#92-how-do-you-close-a-popover-from-inside-its-panel)
- [93: How do you pass the open state of a Dialog to a child component?](#93-how-do-you-pass-the-open-state-of-a-dialog-to-a-child-component)
- [94: How do you handle nested dialogs?](#94-how-do-you-handle-nested-dialogs)
- [95: How do you make a Combobox case-insensitive when filtering?](#95-how-do-you-make-a-combobox-case-insensitive-when-filtering)
- [96: What does autoFocus do on ComboboxInput?](#96-what-does-autofocus-do-on-comboboxinput)
- [97: How do you use RadioGroup with a form library such as React Hook Form?](#97-how-do-you-use-radiogroup-with-a-form-library-such-as-react-hook-form)
- [98: How do you style an icon-only Button for accessibility?](#98-how-do-you-style-an-icon-only-button-for-accessibility)
- [99: How do you use Headless UI with Tailwind CSS 3 instead of 4?](#99-how-do-you-use-headless-ui-with-tailwind-css-3-instead-of-4)
- [100: How do you migrate a v1 dot notation component to v2?](#100-how-do-you-migrate-a-v1-dot-notation-component-to-v2)

### Advanced Questions (101-150)

- [101: How is the open state of Dialog and Menu managed internally?](#101-how-is-the-open-state-of-dialog-and-menu-managed-internally)
- [102: What do the RenderStrategy and Static features control?](#102-what-do-the-renderstrategy-and-static-features-control)
- [103: Why does Headless UI render data attributes with an empty value?](#103-why-does-headless-ui-render-data-attributes-with-an-empty-value)
- [104: What is the purpose of the open-closed context?](#104-what-is-the-purpose-of-the-open-closed-context)
- [105: How does Dialog lock scroll on the page?](#105-how-does-dialog-lock-scroll-on-the-page)
- [106: What does inert do for modal components?](#106-what-does-inert-do-for-modal-components)
- [107: Why does Headless UI use a portal for floating panels?](#107-why-does-headless-ui-use-a-portal-for-floating-panels)
- [108: What does the anchor prop use under the hood?](#108-what-does-the-anchor-prop-use-under-the-hood)
- [109: How does the anchor selection placement work in Listbox?](#109-how-does-the-anchor-selection-placement-work-in-listbox)
- [110: How do the ESM and CJS builds differ?](#110-how-do-the-esm-and-cjs-builds-differ)
- [111: How does tree shaking help bundle size?](#111-how-does-tree-shaking-help-bundle-size)
- [112: How do you keep the bundle small when using many Headless UI components?](#112-how-do-you-keep-the-bundle-small-when-using-many-headless-ui-components)
- [113: How does Headless UI handle server rendering and hydration?](#113-how-does-headless-ui-handle-server-rendering-and-hydration)
- [114: Why can hydration warnings appear with Headless UI in Next.js?](#114-why-can-hydration-warnings-appear-with-headless-ui-in-nextjs)
- [115: How do the generated ids work?](#115-how-do-the-generated-ids-work)
- [116: How do you test focus behavior in jsdom?](#116-how-do-you-test-focus-behavior-in-jsdom)
- [117: What ARIA roles does a Listbox expose?](#117-what-aria-roles-does-a-listbox-expose)
- [118: How does a Combobox differ from a Listbox for accessibility?](#118-how-does-a-combobox-differ-from-a-listbox-for-accessibility)
- [119: How do you make a custom Tab look accessible when disabled?](#119-how-do-you-make-a-custom-tab-look-accessible-when-disabled)
- [120: What are the performance costs of rendering many MenuItems?](#120-what-are-the-performance-costs-of-rendering-many-menuitems)
- [121: How do you reduce re-renders in a Combobox with a large list?](#121-how-do-you-reduce-re-renders-in-a-combobox-with-a-large-list)
- [122: How does Transition interact with CSS animations that are interrupted?](#122-how-does-transition-interact-with-css-animations-that-are-interrupted)
- [123: Which CSS properties are safe to animate in these transitions?](#123-which-css-properties-are-safe-to-animate-in-these-transitions)
- [124: How do you handle Escape when a Dialog contains a Combobox?](#124-how-do-you-handle-escape-when-a-dialog-contains-a-combobox)
- [125: How do you prevent a click inside a Dialog from closing it?](#125-how-do-you-prevent-a-click-inside-a-dialog-from-closing-it)
- [126: How does Headless UI pass refs to its components?](#126-how-does-headless-ui-pass-refs-to-its-components)
- [127: How do you wrap a Headless UI component in your own component?](#127-how-do-you-wrap-a-headless-ui-component-in-your-own-component)
- [128: What changed about ref handling in React 19?](#128-what-changed-about-ref-handling-in-react-19)
- [129: How do Headless UI components use Tailwind classes for state?](#129-how-do-headless-ui-components-use-tailwind-classes-for-state)
- [130: How do you respect reduced motion in a Transition?](#130-how-do-you-respect-reduced-motion-in-a-transition)
- [131: How do you connect Headless UI form controls to server validation errors?](#131-how-do-you-connect-headless-ui-form-controls-to-server-validation-errors)
- [132: How do you use Listbox with a server action form?](#132-how-do-you-use-listbox-with-a-server-action-form)
- [133: What is the security risk with displayValue and user-provided text?](#133-what-is-the-security-risk-with-displayvalue-and-user-provided-text)
- [134: Does Headless UI add any inline styles that conflict with a Content Security Policy?](#134-does-headless-ui-add-any-inline-styles-that-conflict-with-a-content-security-policy)
- [135: How do you use Headless UI inside a Shadow DOM?](#135-how-do-you-use-headless-ui-inside-a-shadow-dom)
- [136: What should you consider before choosing Headless UI over a styled library?](#136-what-should-you-consider-before-choosing-headless-ui-over-a-styled-library)
- [137: How does Headless UI compare to Radix UI?](#137-how-does-headless-ui-compare-to-radix-ui)
- [138: How do you design a command palette with Headless UI?](#138-how-do-you-design-a-command-palette-with-headless-ui)
- [139: How would you build a multi-select with async search?](#139-how-would-you-build-a-multi-select-with-async-search)
- [140: How do you design a settings page with grouped toggles?](#140-how-do-you-design-a-settings-page-with-grouped-toggles)
- [141: How do you handle long option lists with keyboard navigation and virtualization?](#141-how-do-you-handle-long-option-lists-with-keyboard-navigation-and-virtualization)
- [142: How do you test the keyboard path of a custom Menu?](#142-how-do-you-test-the-keyboard-path-of-a-custom-menu)
- [143: How do you avoid focus traps that block users in a Dialog?](#143-how-do-you-avoid-focus-traps-that-block-users-in-a-dialog)
- [144: What is the risk of nesting a Dialog inside a Popover?](#144-what-is-the-risk-of-nesting-a-dialog-inside-a-popover)
- [145: How do you migrate a project from Headless UI v1 to v2 safely?](#145-how-do-you-migrate-a-project-from-headless-ui-v1-to-v2-safely)
- [146: How do you handle the removal of the nullable prop on Combobox?](#146-how-do-you-handle-the-removal-of-the-nullable-prop-on-combobox)
- [147: How do you choose between Dialog and Popover for a confirmation?](#147-how-do-you-choose-between-dialog-and-popover-for-a-confirmation)
- [148: How do you design a responsive navigation menu with Popover groups?](#148-how-do-you-design-a-responsive-navigation-menu-with-popover-groups)
- [149: How do you keep a Headless UI app accessible across the components together?](#149-how-do-you-keep-a-headless-ui-app-accessible-across-the-components-together)
- [150: What are the trade-offs of building with many Headless UI primitives in one app?](#150-what-are-the-trade-offs-of-building-with-many-headless-ui-primitives-in-one-app)

---

# Easy Questions (1-50)

## 1: What is Headless UI?

Headless UI is a set of unstyled, accessible UI components for React, built by the Tailwind Labs team. The components handle behavior such as keyboard navigation, focus management, ARIA attributes and state, and they render no visual styling. You bring the markup and the CSS, which is why the library pairs well with Tailwind CSS.

## 2: How do you install Headless UI in a React project?

Install the `@headlessui/react` package with your package manager. The package supports React 18 and React 19 as peer dependencies.

```bash
npm install @headlessui/react
```

## 3: Which React versions does Headless UI support?

The package declares `react` and `react-dom` peer dependencies of `^18 || ^19 || ^19.0.0-rc` in version 2.2.10. It works in React 18 and React 19 projects. Check the peer dependency range in the version you install before you upgrade React.

## 4: What is the difference between Headless UI v1 and v2?

Version 2 moved from dot notation such as `Menu.Button` to standalone named exports such as `MenuButton`. The v2 components also use the `anchor` prop for positioning, the `transition` prop on `Dialog`, and data attributes for state. Dot notation still works in v2 but is marked as deprecated in the type definitions.

## 5: How do you import the components in v2?

You import each part as a named export from the package root. This is the style the current docs use.

```tsx
import { Menu, MenuButton, MenuItem, MenuItems } from "@headlessui/react";
```

## 6: What does the Menu component render by default?

`Menu` renders no DOM element of its own. It is a context provider that tracks the open state and the active item. `MenuButton` renders a `button` element by default, and `MenuItems` renders a `div`.

## 7: How do you build a basic dropdown menu?

Wrap the trigger and the list in `Menu`, then place a `MenuButton` and a `MenuItems` list inside it. Each option is a `MenuItem`. Headless UI handles opening, keyboard navigation and closing for you.

```tsx
import { Menu, MenuButton, MenuItem, MenuItems } from "@headlessui/react";

export function ActionsMenu() {
  return (
    <Menu>
      <MenuButton className="rounded bg-slate-800 px-3 py-2 text-white">
        Actions
      </MenuButton>
      <MenuItems
        anchor="bottom start"
        className="mt-2 w-40 rounded bg-white shadow"
      >
        <MenuItem>
          {({ focus }) => (
            <button
              className={
                focus
                  ? "bg-slate-100 w-full px-3 py-2 text-left"
                  : "w-full px-3 py-2 text-left"
              }
            >
              Edit
            </button>
          )}
        </MenuItem>
        <MenuItem>
          <button className="w-full px-3 py-2 text-left">Delete</button>
        </MenuItem>
      </MenuItems>
    </Menu>
  );
}
```

## 8: Why do you prefer data attributes over render props for styling in v2?

Data attributes let you style state with CSS alone, so you do not have to pass a function to `className` for every state change. Tailwind CSS 4 has built-in variants such as `data-open:` and `data-focus:` that map to them. Render props still work, but data attributes keep the markup and styles easier to read.

## 9: Which data attribute appears when a menu item has keyboard or mouse focus?

A `MenuItem` gets the `data-focus` attribute while it is focused. It is an empty attribute that appears only when the state is true. You can target it with `[data-focus]` in CSS or with the `data-focus:` variant in Tailwind.

```tsx
<MenuItem>
  <a href="/profile" className="block px-3 py-2 data-focus:bg-slate-100">
    Profile
  </a>
</MenuItem>
```

## 10: What is the Button component?

`Button` is a thin wrapper that renders a `button` element and exposes state such as `hover`, `active`, `focus` and `disabled` as data attributes and render props. It is useful when you want consistent focus and hover handling without writing the state logic yourself. It is a low-level building block, and many components in the library use the same pattern.

## 11: How do you render a Switch that toggles a boolean?

Use the `Switch` component with `checked` and `onChange`. The switch renders a `button` with `role="switch"`, and it toggles when clicked or when the user presses Space.

```tsx
import { useState } from "react";
import { Switch } from "@headlessui/react";

export function NotificationsToggle() {
  const [enabled, setEnabled] = useState(false);

  return (
    <Switch
      checked={enabled}
      onChange={setEnabled}
      className="group relative inline-flex h-6 w-11 items-center rounded-full bg-gray-300 data-checked:bg-blue-600"
    >
      <span className="size-4 translate-x-1 rounded-full bg-white transition group-data-checked:translate-x-6" />
    </Switch>
  );
}
```

## 12: What does the Label component do?

`Label` renders a `label` element and connects it to the control it belongs to, so the control gets an accessible name. Inside a `Field`, Headless UI wires the label and the input together automatically. You can use `Label` on its own when a control sits outside a `Field`.

## 13: What is the Description component for?

`Description` renders helper text, such as a hint under an input or a note under a switch. Headless UI links it to the control with `aria-describedby`, so screen readers read it with the control. Inside a `Field`, the description is connected automatically.

## 14: What is the Field component?

`Field` is a wrapper that groups a `Label`, an input and a `Description`. It shares its `disabled` state with its children and sets up the ids that connect them. Using `Field` removes the need to write `htmlFor` and `aria-describedby` yourself.

## 15: How do you build a text input with a label and a hint?

Place `Label`, `Input` and `Description` inside a `Field`. Headless UI generates the ids and connects the three parts. Pass `invalid` to `Input` to mark it as invalid.

```tsx
import { Description, Field, Input, Label } from "@headlessui/react";

export function EmailField() {
  return (
    <Field>
      <Label className="block text-sm font-medium">Email</Label>
      <Description className="text-sm text-gray-500">
        We never share it.
      </Description>
      <Input
        type="email"
        name="email"
        className="mt-1 w-full rounded border px-3 py-2 data-invalid:border-red-500"
      />
    </Field>
  );
}
```

## 16: What is the Input component?

`Input` renders an `input` element and accepts the `disabled` and `invalid` props that Headless UI adds. It is an unstyled form control that participates in a `Field`. When `invalid` is set, the state is exposed as a `data-invalid` attribute, so your CSS can react to it.

## 17: What does the Textarea component provide?

`Textarea` is the multi-line counterpart of `Input`. It renders a `textarea` element and works inside `Field` in the same way. Use it when you need the same label, description and invalid state handling for longer text.

## 18: What is the Select component?

`Select` renders a native `select` element with the same `Field` integration as the other form controls. It is not a custom dropdown. For a custom dropdown with a listbox UI, use `Listbox` instead.

## 19: How do you create a fieldset with a legend?

Wrap related controls in `Fieldset` and add a `Legend` inside it. The fieldset groups the controls for assistive technology, and the legend labels the group. Use this pattern for a set of checkboxes or radio buttons.

```tsx
import { Fieldset, Legend, Field, Label, Checkbox } from "@headlessui/react";

export function Notifications() {
  return (
    <Fieldset>
      <Legend className="font-semibold">Notify me about</Legend>
      <Field className="flex items-center gap-2">
        <Checkbox
          name="email"
          className="size-4 border data-checked:bg-blue-600"
        />
        <Label>Email</Label>
      </Field>
    </Fieldset>
  );
}
```

## 20: What is the Checkbox component?

`Checkbox` renders a `span` with `role="checkbox"`, so it can be styled freely. Its `checked` and `onChange` props work like a controlled input. Pass `name` to include the value in a native form submission.

## 21: How do you make a Checkbox controlled?

Store the checked state in React state and pass it to `checked`. Update the state in `onChange`. The checkbox reads its visual state from the `checked` prop, so the state lives in your component.

```tsx
import { useState } from "react";
import { Checkbox, Field, Label } from "@headlessui/react";

export function TermsCheckbox() {
  const [accepted, setAccepted] = useState(false);

  return (
    <Field className="flex items-center gap-2">
      <Checkbox
        checked={accepted}
        onChange={setAccepted}
        className="size-4 border data-checked:bg-blue-600"
      />
      <Label>I accept the terms</Label>
    </Field>
  );
}
```

## 22: What is the Radio group component?

`RadioGroup` manages a set of `Radio` options and exposes one selected value. It takes `value` and `onChange`, and it handles arrow-key navigation between options, as a native radio group does. Each option is a `Radio` with its own `value`.

## 23: Which components make up a tabs widget in Headless UI?

A tabs widget is made of `TabGroup`, `TabList`, `Tab`, `TabPanels` and `TabPanel`. `TabGroup` holds the state and `TabList` holds the tab buttons. `TabPanels` contains the panel for each tab. The old names were `Tab.Group`, `Tab.List` and the others.

## 24: How do you render a basic tabs component?

Use `TabGroup` as the root, then render one `TabList` and one `TabPanels` inside it. Each `Tab` in the list pairs with a `TabPanel` in the same order. The group switches the visible panel when a tab is selected.

```tsx
import { Tab, TabGroup, TabList, TabPanel, TabPanels } from "@headlessui/react";

export function ProfileTabs() {
  return (
    <TabGroup>
      <TabList className="flex gap-2">
        <Tab className="rounded px-3 py-2 data-selected:bg-blue-600 data-selected:text-white">
          Overview
        </Tab>
        <Tab className="rounded px-3 py-2 data-selected:bg-blue-600 data-selected:text-white">
          Settings
        </Tab>
      </TabList>
      <TabPanels>
        <TabPanel>Overview content</TabPanel>
        <TabPanel>Settings content</TabPanel>
      </TabPanels>
    </TabGroup>
  );
}
```

## 25: What does the Disclosure component do?

`Disclosure` shows and hides a section of content, such as an accordion item. It contains a `DisclosureButton` that toggles the open state and a `DisclosurePanel` with the content. The button gets `aria-expanded` and the panel is hidden when closed.

## 26: What does the DisclosurePanel do when the disclosure is closed?

`DisclosurePanel` shows and hides its content as the disclosure opens and closes. The panel's content is only visible while the disclosure is open, and the button controls it through `aria-expanded`. Use the `DisclosureButton` to toggle it from a click or keyboard press, and keep the panel content inside `DisclosurePanel` so Headless UI can manage it.

## 27: What is the Dialog component?

`Dialog` renders a modal that traps focus, locks scroll on the page and closes on the Escape key. It is controlled with the `open` prop and reports close requests through `onClose`. The dialog content goes inside a `DialogPanel`, and an optional `DialogBackdrop` covers the page behind it.

## 28: Which props does Dialog require?

Dialog needs `onClose` in addition to `open`. Headless UI calls it when the user presses Escape or clicks outside the panel. The callback receives a boolean value, so you usually write `onClose={setOpen}` with a state setter.

## 29: How do you render a basic modal dialog?

Keep the open state in your component, then pass it to `Dialog` with `onClose`. Put the content inside `DialogPanel`, and give the heading a `DialogTitle` so the dialog gets an accessible name.

```tsx
import { useState } from "react";
import {
  Dialog,
  DialogBackdrop,
  DialogPanel,
  DialogTitle,
} from "@headlessui/react";

export function DeleteConfirm() {
  const [open, setOpen] = useState(false);

  return (
    <>
      <button onClick={() => setOpen(true)}>Delete account</button>
      <Dialog open={open} onClose={setOpen} className="relative z-50">
        <DialogBackdrop className="fixed inset-0 bg-black/30" />
        <div className="fixed inset-0 flex items-center justify-center p-4">
          <DialogPanel className="max-w-md rounded bg-white p-6">
            <DialogTitle className="text-lg font-semibold">
              Delete your account?
            </DialogTitle>
            <button onClick={() => setOpen(false)}>Cancel</button>
          </DialogPanel>
        </div>
      </Dialog>
    </>
  );
}
```

## 30: What is the DialogTitle component for?

`DialogTitle` renders the heading of a dialog and connects it to the dialog with `aria-labelledby`. Screen readers announce the title when the dialog opens. Use it instead of a plain heading inside a dialog.

## 31: What is the DialogBackdrop component?

`DialogBackdrop` renders the overlay behind the dialog panel. It is a separate element, so you can style it with a background color and a blur. It is optional, and the dialog still works without it.

## 32: What is the Portal component?

`Portal` renders its children into a DOM node at the end of `document.body`, outside the parent's stacking and overflow context. Headless UI uses portals for menus, dialogs and popovers when they need to float above other content. You can use it directly when you need the same escape from layout constraints.

## 33: What is the Popover component?

`Popover` is a disclosure that shows a floating panel anchored to a button, such as a filter or a help card. It contains a `PopoverButton` that toggles the panel and a `PopoverPanel` that holds the content. Unlike a menu, the panel can hold any content, including form fields.

## 34: What is the Listbox component?

`Listbox` is a custom select control. It holds the selected `value`, and it contains a `ListboxButton`, a `ListboxOptions` list and one `ListboxOption` per choice. Unlike the native `Select`, you control the look of the list.

## 35: How do you build a basic Listbox?

Keep the selected value in state, pass it to `Listbox` with `onChange`, and render the options from an array. The button shows the current choice through `ListboxSelectedOption` or your own text.

```tsx
import { useState } from "react";
import {
  Listbox,
  ListboxButton,
  ListboxOption,
  ListboxOptions,
} from "@headlessui/react";

const sizes = ["Small", "Medium", "Large"];

export function SizePicker() {
  const [size, setSize] = useState(sizes[0]);

  return (
    <Listbox value={size} onChange={setSize}>
      <ListboxButton className="rounded border px-3 py-2">{size}</ListboxButton>
      <ListboxOptions anchor="bottom" className="rounded bg-white shadow">
        {sizes.map((s) => (
          <ListboxOption
            key={s}
            value={s}
            className="px-3 py-2 data-focus:bg-slate-100"
          >
            {s}
          </ListboxOption>
        ))}
      </ListboxOptions>
    </Listbox>
  );
}
```

## 36: What is the Combobox component?

`Combobox` is a searchable select. It pairs a `ComboboxInput` where the user types with a `ComboboxOptions` list filtered by the text. It takes the same `value` and `onChange` props as `Listbox`, and it supports `multiple` for multi-select.

## 37: What is the ComboboxInput component for?

`ComboboxInput` renders the text field of a combobox. You pass `displayValue` to convert the selected item into the text shown in the field. Your own code filters the options as the user types, using `onChange` on the input.

## 38: Why is displayValue needed on ComboboxInput?

The combobox stores the selected object, such as `{ id: 1, name: 'Ada' }`, and the text field needs a string. `displayValue` maps the selected item to that string. Without it, the field shows an object that cannot be displayed as text.

## 39: What is the ComboboxButton component?

`ComboboxButton` renders a toggle button, often an arrow, that opens and closes the options list. It is optional, because the input can open the list on its own. Use it when you want a visible control for the dropdown.

## 40: What is the Menu anchor prop?

The `anchor` prop on `MenuItems` positions the list relative to the menu button. A string such as `"bottom start"` sets the side and the alignment. You can also pass an object with `to`, `gap`, `offset` and `padding` for finer control.

```tsx
<MenuItems anchor={{ to: "bottom start", gap: "4px", padding: "8px" }}>
  <MenuItem>
    <button>Copy link</button>
  </MenuItem>
</MenuItems>
```

## 41: Which placements are valid for the anchor prop?

The sides are `top`, `right`, `bottom` and `left`. You can add an alignment of `start` or `end` after the side, as in `top start` or `bottom end`. A side on its own places the panel on that edge without an alignment suffix.

## 42: What happens to Menu items when the menu closes?

Choosing an item closes the menu, and Headless UI moves focus back to the `MenuButton`. This keeps keyboard users in place. The menu render prop also receives a `close` function, which you can call from your own code to close the menu programmatically.

## 43: How do you close a Dialog or Popover from a child button?

Use the `CloseButton` component inside the dialog or popover. It closes the nearest container without you passing `setOpen` down to it. The same behavior is available through the `useClose` hook, which returns a function you can call from any child.

```tsx
import { CloseButton } from "@headlessui/react";

export function PanelFooter() {
  return <CloseButton className="rounded px-3 py-2">Close</CloseButton>;
}
```

## 44: What is the Transition component?

`Transition` animates an element when it enters and leaves the DOM. You control it with the `show` prop, and it applies classes at each stage of the animation. Pair it with `TransitionChild` when a part of the tree should animate separately.

## 45: Which class props does Transition accept?

The class props are `enter`, `enterFrom`, `enterTo`, `leave`, `leaveFrom` and `leaveTo`. The `enter` classes apply during the entry, the `From` classes are the starting state, and the `To` classes are the end state. The `entered` class is deprecated, because `enterTo` and `leaveTo` stay applied after the transition finishes.

## 46: How do you fade in a panel with Transition?

Render `Transition` with `show` bound to your open state, and add the class props for each stage. Use `TransitionChild` on the element that should animate.

```tsx
import type { ReactNode } from "react";
import { Transition, TransitionChild } from "@headlessui/react";

export function FadeIn({
  open,
  children,
}: {
  open: boolean;
  children: ReactNode;
}) {
  return (
    <Transition show={open}>
      <TransitionChild
        enter="transition ease-out duration-200"
        enterFrom="opacity-0"
        enterTo="opacity-100"
        leave="transition ease-in duration-150"
        leaveFrom="opacity-100"
        leaveTo="opacity-0"
      >
        <div>{children}</div>
      </TransitionChild>
    </Transition>
  );
}
```

## 47: What is the transition prop on Dialog and TransitionChild?

The `transition` prop is a boolean that turns on the transition behavior for a component that has no `Transition` wrapper. On `Dialog`, it lets the dialog animate in and out when `open` changes. You still set the class props on the child elements that should animate.

## 48: What are the transition event callbacks?

Transition accepts `beforeEnter`, `afterEnter`, `beforeLeave` and `afterLeave`. They run at the start and end of each stage. Use them when you need to run code after an animation, such as focusing an element.

## 49: How do you make a component render with a custom element?

Pass the `as` prop to choose the element. For example, `<MenuItem as="a" href="/docs">` renders an anchor and keeps the Headless UI behavior. Most components in the library accept `as`. When you pass a child element instead of a tag name, Headless UI merges its props into that child.

## 50: How can you style a component based on its state?

Headless UI sets a `data-` attribute for each state that is true, such as `data-open`, `data-focus` or `data-checked`. You target them in CSS with `[data-open]` or, in Tailwind CSS 4, with variants such as `data-open:bg-blue-100`. This works without passing functions to `className`.

# Moderate Questions (51-100)

## 51: How do you use Headless UI in a Next.js App Router project?

The interactive components use React state and browser events, so the file that uses them needs the `"use client"` directive. Put the directive at the top of the component file. Server components can import the client components, but they cannot hold the state themselves.

```tsx
"use client";

import { Menu, MenuButton, MenuItems } from "@headlessui/react";

export function UserMenu() {
  return (
    <Menu>
      <MenuButton>Account</MenuButton>
      <MenuItems anchor="bottom end">{/* items */}</MenuItems>
    </Menu>
  );
}
```

## 52: Why does a Dialog need a Portal in some layouts?

A dialog that renders inside a parent with `overflow: hidden`, a transform or a low z-index can be clipped or stacked behind other content. Headless UI's floating components, such as menus and popovers, render through a portal, and the standalone `Portal` component gives you the same escape for your own elements. The practical fix is to check the stacking context of your layout first, then move the element out of the clipping parent or raise its z-index.

## 53: How do you control the initial focus inside a Dialog?

Pass a ref to the `initialFocus` prop on `Dialog`. Headless UI focuses that element when the dialog opens, which is useful when the first field is not the first focusable element. You can also add `data-autofocus` to an element inside the dialog.

```tsx
import { useRef } from "react";
import { Dialog, DialogPanel } from "@headlessui/react";

export function RenameDialog({
  open,
  onClose,
}: {
  open: boolean;
  onClose: (v: boolean) => void;
}) {
  const nameRef = useRef<HTMLInputElement>(null);

  return (
    <Dialog open={open} onClose={onClose} initialFocus={nameRef}>
      <DialogPanel>
        <input ref={nameRef} className="border px-2 py-1" />
      </DialogPanel>
    </Dialog>
  );
}
```

## 54: What is the difference between autoFocus and initialFocus?

`autoFocus` is a prop on a single control, such as `Input` or `ComboboxButton`, that asks Headless UI to focus it when it mounts. `initialFocus` is a prop on `Dialog` that points to the element to focus when the dialog opens. Use `initialFocus` when the target is inside the dialog and you want one clear owner of the focus decision.

## 55: How do you handle a form submit with Headless UI controls?

Give each control a `name` prop. Headless UI renders a hidden input for controls such as `Listbox`, `Combobox`, `Switch` and `RadioGroup`, so the native `form` submission includes their value. Read the values from `FormData` in your submit handler.

```tsx
"use client";

import {
  Field,
  Label,
  Listbox,
  ListboxButton,
  ListboxOption,
  ListboxOptions,
  Switch,
} from "@headlessui/react";
import { useState } from "react";

const plans = ["free", "pro"];

export function SignupForm() {
  const [plan, setPlan] = useState("free");
  const [newsletter, setNewsletter] = useState(false);

  return (
    <form action="/api/signup" method="post">
      <Listbox name="plan" value={plan} onChange={setPlan}>
        <ListboxButton>{plan}</ListboxButton>
        <ListboxOptions>
          {plans.map((p) => (
            <ListboxOption key={p} value={p}>
              {p}
            </ListboxOption>
          ))}
        </ListboxOptions>
      </Listbox>
      <Field className="flex items-center gap-2">
        <Switch
          name="newsletter"
          checked={newsletter}
          onChange={setNewsletter}
        />
        <Label>Send me the newsletter</Label>
      </Field>
    </form>
  );
}
```

## 56: How do you show a validation error on a Field?

Set `invalid` on `Input` or `Textarea` when the value fails your rule, and render a `Description` or your own message with the error text. The invalid state adds a `data-invalid` attribute, so you can change the border color in CSS. Keep the message inside the `Field` so screen readers link it to the input.

## 57: How does the disabled prop on Field work?

`Field` passes its `disabled` state to the controls inside it. A disabled `Field` disables its `Input`, `Select` and other controls without you repeating the prop on each one. Use it for a group of related fields that become unavailable together.

## 58: How do you build a searchable Combobox that fetches results?

Store the query text in state and update it in `ComboboxInput`'s `onChange`. Fetch matching results for the query, then render them in `ComboboxOptions`. Use `immediate` when the list should open as soon as the user focuses the input, before any text is typed.

```tsx
"use client";

import { useEffect, useState } from "react";
import {
  Combobox,
  ComboboxInput,
  ComboboxOption,
  ComboboxOptions,
} from "@headlessui/react";

type User = { id: number; name: string };

export function UserSearch() {
  const [query, setQuery] = useState("");
  const [selected, setSelected] = useState<User | null>(null);
  const [results, setResults] = useState<User[]>([]);

  useEffect(() => {
    const controller = new AbortController();
    fetch(`/api/users?q=${encodeURIComponent(query)}`, {
      signal: controller.signal,
    })
      .then((r) => r.json())
      .then(setResults)
      .catch(() => {});
    return () => controller.abort();
  }, [query]);

  return (
    <Combobox value={selected} onChange={setSelected}>
      <ComboboxInput
        displayValue={(u: User) => u?.name ?? ""}
        onChange={(e) => setQuery(e.target.value)}
      />
      <ComboboxOptions anchor="bottom">
        {results.map((u) => (
          <ComboboxOption key={u.id} value={u}>
            {u.name}
          </ComboboxOption>
        ))}
      </ComboboxOptions>
    </Combobox>
  );
}
```

## 59: What does the nullable behavior of Combobox mean in v2?

In v2 the `Combobox` is nullable by default, so the value can be `null` when nothing is selected. The `nullable` prop is deprecated and no longer needed. Type your state as `T | null` to match.

## 60: How do you allow multiple selections in a Listbox?

Pass `multiple` to `Listbox` and make the value an array. The `onChange` callback then receives the full array each time the selection changes. Use the same pattern for `Combobox` with `multiple`.

```tsx
"use client";

import { useState } from "react";
import {
  Listbox,
  ListboxButton,
  ListboxOption,
  ListboxOptions,
} from "@headlessui/react";

const tags = ["design", "frontend", "backend"];

export function TagPicker() {
  const [selected, setSelected] = useState<string[]>([]);

  return (
    <Listbox multiple value={selected} onChange={setSelected}>
      <ListboxButton>
        {selected.length ? selected.join(", ") : "Pick tags"}
      </ListboxButton>
      <ListboxOptions anchor="bottom">
        {tags.map((t) => (
          <ListboxOption key={t} value={t}>
            {t}
          </ListboxOption>
        ))}
      </ListboxOptions>
    </Listbox>
  );
}
```

## 61: What does the by prop do on Listbox and Combobox?

The `by` prop tells the component how to compare two values. Pass a property name such as `"id"`, or a comparison function. Without it, objects are compared by reference, so a fresh object from a fetch will not match the selected one.

## 62: How does the virtual prop help with long option lists?

The `virtual` prop on `Combobox` takes the full `options` array and renders only the options that are visible. It is meant for lists with thousands of items, where rendering every `ComboboxOption` would slow the page. The `disabled` callback in `virtual` marks options that cannot be chosen.

## 63: How do you prevent an option from being selected?

Pass `disabled` to the `ListboxOption`, `ComboboxOption` or `MenuItem`. The option stays visible but is skipped during keyboard navigation and cannot be chosen by click. Use it for items that exist but are not available right now.

## 64: How does keyboard navigation work in a Menu?

Once the menu opens, the arrow keys move between `MenuItem` elements, Enter chooses the focused item, and Escape closes the menu. Typing letters jumps to items that start with those letters. You do not need to write these handlers yourself.

## 65: How do you group Menu items with headings and separators?

Use `MenuSection` to group items, `MenuHeading` to title a group and `MenuSeparator` to draw a divider between groups. These components keep the keyboard navigation working across the groups. They are v2 components, so they replace the older pattern of wrapping items in plain `div` elements.

```tsx
import {
  Menu,
  MenuButton,
  MenuHeading,
  MenuItem,
  MenuItems,
  MenuSection,
  MenuSeparator,
} from "@headlessui/react";

export function FileMenu() {
  return (
    <Menu>
      <MenuButton>File</MenuButton>
      <MenuItems anchor="bottom start">
        <MenuSection>
          <MenuHeading className="px-3 py-1 text-xs text-gray-500">
            Document
          </MenuHeading>
          <MenuItem>
            <button>New</button>
          </MenuItem>
          <MenuItem>
            <button>Open</button>
          </MenuItem>
        </MenuSection>
        <MenuSeparator className="my-1 h-px bg-gray-200" />
        <MenuItem>
          <button>Exit</button>
        </MenuItem>
      </MenuItems>
    </Menu>
  );
}
```

## 66: How do you put a link inside a MenuItem?

Set the `as` prop on `MenuItem` to `a` and pass the `href`. The item keeps its keyboard and focus behavior, and the link works as normal navigation. Without `as`, a link inside a `button` is not valid HTML.

## 67: How do you control which tab is selected?

Use the `selectedIndex` and `onChange` props on `TabGroup` for a controlled tab set. The `onChange` callback receives the index of the tab the user chose. For an uncontrolled set, use `defaultIndex` to pick the starting tab.

## 68: What does the manual prop on TabGroup do?

By default, a tab is selected as soon as it receives focus with the arrow keys. With `manual`, the arrow keys only move the focus, and the user presses Enter or Space to select the tab. Use it when switching a panel is expensive, such as loading data.

## 69: How do you lay out tabs vertically?

Pass `vertical` to `TabGroup` and place the `TabList` beside the `TabPanels` in a flex or grid container. The arrow keys switch to up and down navigation. The ARIA orientation is set for you.

## 70: How do you render a popover with a form inside?

Use `Popover`, `PopoverButton` and `PopoverPanel`. The panel can hold any element, including `Field` components, so you can build a filter or a sign-in card. Use `anchor` on the panel to place it beside the button.

```tsx
import {
  Popover,
  PopoverButton,
  PopoverPanel,
  Field,
  Label,
  Input,
} from "@headlessui/react";

export function FilterPopover() {
  return (
    <Popover>
      <PopoverButton>Filter</PopoverButton>
      <PopoverPanel
        anchor="bottom start"
        className="mt-2 rounded bg-white p-4 shadow"
      >
        <Field>
          <Label>Name contains</Label>
          <Input name="q" className="border px-2 py-1" />
        </Field>
      </PopoverPanel>
    </Popover>
  );
}
```

## 71: What is PopoverGroup for?

`PopoverGroup` groups several popovers so they coordinate their open state, which suits a navigation bar with several dropdown panels. Wrap the popovers in a `PopoverGroup` to get this coordination. Check the popover docs for the exact interaction in your version before you rely on it.

## 72: How do you group Switch controls?

`SwitchGroup` wraps a set of switches and gives them a shared label and description. Use `SwitchLabel` and `SwitchDescription` inside the group. This is the pattern for a list of toggles that belong to one setting.

## 73: How do you display a loading state inside a Combobox?

Render your own loading row inside `ComboboxOptions` when the fetch is in progress. Show the row with a `ComboboxOption` that has `disabled` set, or with a plain element that is not an option. Remove it when the results arrive so the list does not show stale items.

## 74: How do you test a Headless UI Dialog with React Testing Library?

Render the component and open the dialog by clicking its trigger. Query the dialog by its role, which is `dialog`, and check that the title is present. Press Escape with `userEvent.keyboard` to confirm the `onClose` callback runs.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { DeleteConfirm } from "./DeleteConfirm";

test("opens and closes the dialog", async () => {
  const user = userEvent.setup();
  render(<DeleteConfirm />);

  await user.click(screen.getByRole("button", { name: /delete account/i }));
  expect(screen.getByRole("dialog")).toBeInTheDocument();

  await user.keyboard("{Escape}");
  expect(screen.queryByRole("dialog")).not.toBeInTheDocument();
});
```

## 75: How do you test a Listbox selection?

Click the `ListboxButton` to open the list, then click the option by its role. Check that the button text now shows the selected value. Use `findByRole` when the options render after an animation or an async step.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { SizePicker } from "./SizePicker";

test("selects a size", async () => {
  const user = userEvent.setup();
  render(<SizePicker />);

  await user.click(screen.getByRole("button", { name: "Small" }));
  await user.click(await screen.findByRole("option", { name: "Large" }));

  expect(screen.getByRole("button", { name: "Large" })).toBeInTheDocument();
});
```

## 76: How do you animate a Dialog when it opens and closes?

Add the `transition` prop to `Dialog`, then style the `DialogBackdrop` and `DialogPanel` with transition classes. While the element is hidden, Headless UI sets a `data-closed` attribute, so you can write the starting styles as `data-closed:` variants. The dialog stays in the DOM until the leave animation ends, so the exit animation plays fully. Keep the Escape and outside click handling as before.

```tsx
<Dialog open={open} onClose={setOpen} transition className="relative z-50">
  <DialogBackdrop className="fixed inset-0 bg-black/30 transition duration-300 ease-out data-closed:opacity-0" />
  <div className="fixed inset-0 flex items-center justify-center p-4">
    <DialogPanel className="rounded bg-white p-6 transition duration-300 ease-out data-closed:scale-95 data-closed:opacity-0">
      {/* content */}
    </DialogPanel>
  </div>
</Dialog>
```

## 77: What are the data-closed and data-enter attributes used for?

`data-closed` is the state attribute that marks an element as hidden during a transition. It is the natural starting style for an enter animation and the end style for a leave animation. In Tailwind CSS 4 you write it as the `data-closed:` variant, and in plain CSS as `[data-closed]`.

## 78: How do Transition's class props differ from the data attributes?

Class props such as `enterFrom` add plain CSS classes for each stage of a `Transition` or `TransitionChild`. Data attributes are set by Headless UI on the element and let you write the same styles as CSS selectors or Tailwind variants on any element inside the dialog or panel. Both work, and you can mix them.

## 79: How do you run code after a leave animation finishes?

Pass `afterLeave` to `TransitionChild` or `Transition`. It runs once the element has finished leaving the DOM. Use it for cleanup that must wait for the animation, such as removing a temporary item from state.

## 80: How do you run code before an element enters?

Use `beforeEnter` on the same component. It runs before the enter stage begins, which lets you measure or prepare the element. Pair it with `afterEnter` when you need to focus a field after the element is visible.

## 81: How do you make a Menu render through a portal?

Use the `portal` prop on `MenuItems`. With it, the list renders at the end of `document.body`, which prevents clipping by a parent with `overflow: hidden`. The `anchor` prop keeps the list positioned next to the button.

## 82: What does the modal prop on MenuItems do?

`modal` tells Headless UI to make the rest of the page inert while the menu is open, which prevents clicks and focus outside it. It suits menus that act like a dialog, such as a confirm list. Most menus do not need it.

## 83: How does the horizontal prop change a Listbox?

`horizontal` makes the Listbox use left and right arrow keys instead of up and down keys. Use it with options laid out in a row, such as a segmented picker. Set the `horizontal` prop on the `Listbox` root element.

## 84: How do you render a Listbox selection with a custom label?

Use `ListboxSelectedOption` inside `ListboxButton`. It displays the label of the currently selected option, and you pass the option nodes through its `options` prop. Its `placeholder` prop shows text when nothing is selected. Use `ListboxLabel` only in legacy code, because the current pattern is the `Label` component.

```tsx
import type { ReactNode } from "react";
import {
  Listbox,
  ListboxButton,
  ListboxSelectedOption,
} from "@headlessui/react";

export function ColorButton({
  value,
  onChange,
  optionNodes,
}: {
  value: string | undefined;
  onChange: (v: string) => void;
  optionNodes: ReactNode;
}) {
  return (
    <Listbox value={value} onChange={onChange}>
      <ListboxButton>
        <ListboxSelectedOption
          options={optionNodes}
          placeholder="Pick a color"
        />
      </ListboxButton>
    </Listbox>
  );
}
```

## 85: What does the static prop do on a render-prop component?

Some components accept a `static` prop, which keeps the element in the DOM and leaves its visibility to you. It works with a `Transition` or with the `show` prop on a feature-enabled component. For ordinary animated visibility, use `Transition` or the `transition` prop, and reach for `static` only when you manage the element yourself.

## 86: What does the unmount prop do?

The `unmount` prop controls what happens when a component is hidden. By default the element is removed from the DOM. Setting `unmount={false}` keeps it in the DOM with the `hidden` attribute instead, so its state survives while hidden.

## 87: When should a TabPanel stay mounted?

Keep a `TabPanel` mounted when it contains a form or a video, so typed values and playback survive a tab switch. Use the `unmount` prop on `TabPanel` to change this behavior. Mounting every panel costs memory, so only keep the ones whose state matters.

## 88: What is the DataInteractive component?

`DataInteractive` adds the Headless UI state attributes, such as hover and focus, to an element that is not one of the built-in components. It is useful for a custom element inside a `Menu` or `Listbox` that should pick up the same styling. Choose its element with `as`, or pass a child element.

## 89: How do you move focus to a specific element inside a Dialog?

You can use `initialFocus` on `Dialog`, or place `data-autofocus` on the element. The focus trap checks for `data-autofocus` when the dialog opens. If neither is set, the first focusable element receives focus.

## 90: What is the FocusTrap component?

`FocusTrap` keeps keyboard focus inside its children, which is useful for custom panels that are not dialogs. Its `features` prop takes flags from the `FocusTrapFeatures` enum, such as `InitialFocus`, `TabLock`, `FocusLock`, `RestoreFocus` and `AutoFocus`. Combine them with the bitwise OR operator. Use it when you build a drawer or an overlay that Headless UI does not provide.

## 91: How do you show a tooltip with Headless UI?

Use `Tooltip`, `TooltipTrigger` and `TooltipPanel`. The trigger wraps the element that shows the tip, and the panel holds the text. Place the panel with the `anchor` prop, and tune timing with `showDelayMs` and `hideDelayMs` on `Tooltip`.

## 92: How do you close a Popover from inside its panel?

Use `CloseButton` or the `useClose` hook inside the `PopoverPanel`. Both close the nearest popover without you passing the open state down. This keeps the panel content reusable.

## 93: How do you pass the open state of a Dialog to a child component?

Wrap the dialog content in a child component and read the open state from props, which you pass down yourself. The `Dialog` render prop also receives an `open` value, so you can read it in the children function. Keep the state owner in one place to avoid two sources of truth.

## 94: How do you handle nested dialogs?

Render the inner `Dialog` inside the outer `DialogPanel`, and give each its own open state and `onClose`. Keep the two open flags separate so closing one does not close the other. Test the Escape key on the nested setup, and confirm in the browser that focus returns to the right element when each dialog closes.

## 95: How do you make a Combobox case-insensitive when filtering?

Lowercase both the query and the option label before you compare them. Do the filter in your own code, because Headless UI does not filter the options for you. Keep the filtered array in a memo or a derived value so the options update when the query changes.

```tsx
const filtered = useMemo(() => {
  const q = query.trim().toLowerCase();
  return people.filter((p) => p.name.toLowerCase().includes(q));
}, [people, query]);
```

## 96: What does autoFocus do on ComboboxInput?

`autoFocus` tells the input to take focus when it mounts. Use it in a dialog or a popover where the input is the main action. Avoid it on pages with several inputs, because it moves focus without a user action.

## 97: How do you use RadioGroup with a form library such as React Hook Form?

Use the `Controller` from React Hook Form, or the `useController` hook, so the radio group receives its `value` and `onChange` from the form state. Pass the `name` to `RadioGroup` only if you also want the native form submission to include it. Keep one owner for the value.

## 98: How do you style an icon-only Button for accessibility?

Give the button an accessible name with `aria-label`, because the icon has no text. Headless UI does not add a label for you. Add a visible focus style through the `data-focus` attribute so keyboard users see where they are.

```tsx
<Button
  aria-label="Close menu"
  className="rounded p-2 data-focus:ring-2 data-focus:ring-blue-500"
>
  <XIcon className="size-4" />
</Button>
```

## 99: How do you use Headless UI with Tailwind CSS 3 instead of 4?

Tailwind CSS 3 has no built-in `data-open:` variant, so you use arbitrary variants such as `data-[open]:bg-blue-100` or `data-[focus]:ring`. The data attribute names stay the same. Tailwind CSS 4 offers the shorter `data-open:` syntax.

## 100: How do you migrate a v1 dot notation component to v2?

Replace each dot component with its standalone name and import it from the package root. For example, `<Menu.Button>` becomes `<MenuButton>`, and `<Dialog.Panel>` becomes `<DialogPanel>`. Move any `Dialog.Title` to `DialogTitle` and the other parts the same way.

```tsx
// v1 (legacy)
<Menu.Button>Open</Menu.Button>;

// v2
import { MenuButton } from "@headlessui/react";
<MenuButton>Open</MenuButton>;
```

# Advanced Questions (101-150)

## 101: How is the open state of Dialog and Menu managed internally?

Several components in the package use a small state machine with a store, and the machines live in the `machines` folder of the build. The store holds the open state and the active item, and components subscribe to it with a hook. This is why Headless UI can coordinate focus, scroll lock and close behavior across related parts. You rarely touch the machine directly, but knowing it exists helps when you read a stack trace.

## 102: What do the RenderStrategy and Static features control?

Components that render children conditionally declare render features. `RenderStrategy` lets the consumer choose between unmounting and hiding through the `unmount` prop. `Static` lets the consumer take control of visibility, through the `static` prop, so the element stays in the DOM and an outside library such as a motion library can animate it. Both are passed as feature flags to the internal render function.

## 103: Why does Headless UI render data attributes with an empty value?

A state such as `open` is a boolean in the render prop, and only the `true` states become attributes. The render function writes `data-open=""` for a true value and also writes a `data-headlessui-state` attribute that lists the true states as words. The empty value lets CSS selectors such as `[data-open]` match without comparing strings.

## 104: What is the purpose of the open-closed context?

The open-closed context lets a child component know whether its parent is open or closed, without the parent passing a prop through every layer. Transition and the render function use this context to decide when a child should be visible. It also lets the transition wait for the leave animation before unmounting.

## 105: How does Dialog lock scroll on the page?

While a dialog is open, Headless UI locks scrolling on the document through its scroll lock hook, and it restores the previous overflow styles when the dialog closes. Because the lock is tied to the open dialog, you should not set your own `overflow` styles on `body` at the same time, or the restore step can override them.

## 106: What does inert do for modal components?

Headless UI sets the `inert` attribute on the sibling elements outside an open modal. Inert elements cannot receive focus or pointer events, and assistive technology skips them. The `use-inert-others` hook manages this, and it restores the attribute when the modal closes.

## 107: Why does Headless UI use a portal for floating panels?

A portal moves the panel to the end of the document body, so ancestors with `overflow: hidden`, `transform` or a low z-index cannot clip it. The `portal` prop on `MenuItems` turns this on for menus. The anchor position still follows the trigger, because the floating positioning measures the trigger element.

## 108: What does the anchor prop use under the hood?

The anchor prop uses floating positioning from the `@floating-ui/react` package, which is a regular dependency of Headless UI. It computes the side, the alignment, the gap, the offset and the padding relative to the viewport. The results are also written to CSS custom properties such as `--button-width` and `--input-width`, which let you size the panel to the trigger.

```tsx
<MenuItems
  anchor="bottom start"
  className="w-[var(--button-width)] rounded bg-white shadow"
>
  <MenuItem>
    <button>Option</button>
  </MenuItem>
</MenuItems>
```

## 109: How does the anchor selection placement work in Listbox?

`ListboxOptions` accepts a `selection` placement in its anchor, as in `anchor="selection start"`. The panel then opens so the selected option sits over the button, the way a native select on some platforms does. This needs the selected option to be rendered, so it works best with a value set on mount.

## 110: How do the ESM and CJS builds differ?

The package ships an ES module entry for bundlers and a CommonJS entry for older tooling, and the `exports` map in package.json selects between them. The CommonJS entry picks a production or development file from `process.env.NODE_ENV`, and the development file includes extra warnings. Import the package by its name and let your bundler handle the rest, rather than importing a build file path yourself.

## 111: How does tree shaking help bundle size?

The package declares `"sideEffects": false` and publishes ES modules, so named imports let a bundler drop the components you do not use. Importing from the package root keeps tree shaking working, so you do not need deep import paths. Check your bundle analyzer after you add a component, because a shared hook can pull in more code than expected.

## 112: How do you keep the bundle small when using many Headless UI components?

Import only the components you use, and avoid re-exporting the whole package from a barrel file in your own code. Lazy load heavy panels with `React.lazy` when they open rarely, such as a settings dialog. Measure the result with the production build, because the development build is larger.

## 113: How does Headless UI handle server rendering and hydration?

The components render on the server with their closed or default state. The `use-server-handoff-complete` hook waits until the client has hydrated before some features switch on, which prevents a mismatch between the server markup and the first client render. Portals and browser-only effects run only in the client.

## 114: Why can hydration warnings appear with Headless UI in Next.js?

A hydration warning usually means the server and client rendered different markup. Common causes are a `Dialog` or `Listbox` opened on first render from `localStorage`, or an id generated with `Math.random`. Keep the initial open state the same on both sides, and read browser-only values in an effect.

## 115: How do the generated ids work?

Headless UI generates ids for labels, descriptions and the ARIA relationships, so that `aria-labelledby` and `aria-describedby` point to the right elements. Ids are stable across renders in the same tree. If you render the same component twice on a page, each instance gets its own id.

## 116: How do you test focus behavior in jsdom?

jsdom does not run layout or the real focus rules the way a browser does. Assert focus with `expect(element).toHaveFocus()` after an action, and rely on the component's own focus rules instead of checking CSS. Confirm the final focus behavior in a real browser with Playwright, because some focus traps only behave correctly there.

## 117: What ARIA roles does a Listbox expose?

`ListboxButton` gets `aria-haspopup="listbox"` and `aria-expanded`, and `ListboxOptions` gets `role="listbox"`. Each `ListboxOption` gets `role="option"` and `aria-selected`. The `multiple` prop sets `aria-multiselectable` on the list.

## 118: How does a Combobox differ from a Listbox for accessibility?

A combobox places the focus in the text input, which uses `aria-activedescendant` to point at the highlighted option. A listbox keeps the focus on the list items themselves. The combobox pattern suits search, and the listbox suits a fixed set of choices.

## 119: How do you make a custom Tab look accessible when disabled?

Pass `disabled` to the `Tab`, which keeps it in the list and skips it for keyboard navigation. Screen readers still announce the tab as disabled, which is the expected behavior. Add a visible style through `data-disabled` so sighted users see the state too.

## 120: What are the performance costs of rendering many MenuItems?

Each `MenuItem` registers with the menu for navigation, so a menu with thousands of items becomes slow to open. Limit the items, group them with `MenuSection`, or switch to a virtualized list. For large selectable lists, use the `virtual` prop on `Combobox` instead of rendering every option.

## 121: How do you reduce re-renders in a Combobox with a large list?

Memoize the filtered options with `useMemo` and keep the option components pure with `React.memo`. Pass a stable `displayValue` function defined outside the render. Put the query state in the smallest component that needs it, so typing does not re-render the whole page.

## 122: How does Transition interact with CSS animations that are interrupted?

When `show` flips during an animation, the transition moves to the new direction rather than jumping to the end. Keep the enter and leave classes on the same properties, and avoid adding a second CSS transition or animation to the same property, because the two can fight each other.

## 123: Which CSS properties are safe to animate in these transitions?

Animate `opacity` and `transform` because the browser can run them on the compositor, which avoids layout work. Avoid animating `height` or `top` on a large panel, because each frame triggers layout. This advice is general CSS performance guidance, and it applies to the `enter` and `leave` classes too.

## 124: How do you handle Escape when a Dialog contains a Combobox?

A Combobox list and its parent Dialog both respond to Escape, so the expected behavior is that one press closes the list and a second press closes the dialog. Confirm this order in a browser test. A custom `keydown` listener on a parent element can change the order, so avoid adding one to the dialog.

## 125: How do you prevent a click inside a Dialog from closing it?

Do not put the click handler on the `DialogBackdrop`. The dialog closes on an outside click, which is a click on the area outside the `DialogPanel`. Clicks inside the panel stay in the dialog. If you need a custom rule, control the `open` prop yourself and ignore the `onClose` call with a condition.

## 126: How does Headless UI pass refs to its components?

Each component forwards its ref to the root DOM element it renders, such as the `button` for `MenuButton` or the `div` for `DialogPanel`. Headless UI also merges refs internally when it needs its own references, so your ref still works. Use a ref when you need to measure the element or move focus to it.

## 127: How do you wrap a Headless UI component in your own component?

Accept the props you want to forward and spread the rest onto the Headless UI component, so consumers can still pass `as`, `className` and event handlers. In React 19 you can read `ref` as a normal prop, and in React 18 you need `forwardRef`. Keep the state props, such as `open`, in your wrapper so the Headless UI behavior stays intact.

```tsx
import { MenuButton, type MenuButtonProps } from "@headlessui/react";

export function ToolbarButton(props: MenuButtonProps) {
  return (
    <MenuButton
      className="rounded px-2 py-1 data-active:bg-slate-200"
      {...props}
    />
  );
}
```

## 128: What changed about ref handling in React 19?

React 19 passes `ref` as a regular prop to function components, so you no longer need `forwardRef` for your own wrappers. Headless UI declares its components to accept `ref` as a prop, so both patterns work. Older React 18 projects still need `forwardRef`, which is why the peer range covers both majors.

## 129: How do Headless UI components use Tailwind classes for state?

The state attributes such as `data-open` and `data-focus` make Tailwind variants a natural fit. In Tailwind CSS 4 you write `data-open:bg-slate-200`, and the variant only matches while the attribute is present. This keeps state styling in the class list, and it avoids passing a function to `className` for each component.

## 130: How do you respect reduced motion in a Transition?

Wrap the animation classes in a `motion-safe:` variant in Tailwind, or use a `prefers-reduced-motion` media query in plain CSS. With the variant, users who ask for less motion see the element change without the transition. Keep the state change itself, because only the animation is reduced.

```tsx
<TransitionChild
  enter="motion-safe:transition motion-safe:duration-200"
  enterFrom="opacity-0"
  enterTo="opacity-100"
>
  <div>Content</div>
</TransitionChild>
```

## 131: How do you connect Headless UI form controls to server validation errors?

Render the server error with `Description` or your own text inside the `Field`, and set `invalid` on the control when the error exists. If you use a React form action with `useActionState`, read the returned errors and pass them into the state of the control. Keep the error text in the same `Field` so the description is announced with the control.

## 132: How do you use Listbox with a server action form?

Give the `Listbox` a `name`, and keep its value in state so the form renders the current selection. The hidden input carries the value on submit, so the action reads it from `FormData`. Reset the state after a successful submit, because a server action does not clear client state for you.

## 133: What is the security risk with displayValue and user-provided text?

`displayValue` returns a string that React renders as text, so it is safe against script injection by default. The risk comes when you render user text as HTML, such as with `dangerouslySetInnerHTML` inside an option. Keep option labels as plain text, and sanitize any HTML before you use it.

## 134: Does Headless UI add any inline styles that conflict with a Content Security Policy?

Some parts of Headless UI write inline styles at runtime. The `Hidden` render strategy, for example, hides an element with an inline `display: none` style, and floating panels get their position from inline styles as well. A strict CSP that blocks inline style attributes can break those features. Check the browser console for CSP violations after you tighten the policy, and test the anchored panels and hidden panels in a production build.

## 135: How do you use Headless UI inside a Shadow DOM?

Portals render into `document.body` by default, which is outside the shadow root, so the styles of your component do not apply there. Check the portal target when your component lives in a web component. Keep the floating panels inside the shadow root if your build supports it, or give the panel its own styles.

## 136: What should you consider before choosing Headless UI over a styled library?

Headless UI suits a team that has its own design system and wants accessible behavior without a visual theme. A styled library such as Material UI or Chakra UI gives faster results when you want a ready look. The trade-off is that you write and maintain all the styles, and you keep the accessibility behavior from the library.

## 137: How does Headless UI compare to Radix UI?

Both libraries give unstyled, accessible primitives for React. Headless UI is made by the Tailwind Labs team and integrates closely with Tailwind CSS through data attributes. Radix UI exposes more primitives and uses `data-state` attributes. Pick the one whose component set and API match your needs, because you cannot mix their state models easily in one component.

## 138: How do you design a command palette with Headless UI?

Use a `Dialog` for the shell, a `Combobox` for the search input and results, and a `DialogBackdrop` for the overlay. Filter the commands in your own code, and run the selected command in the combobox `onChange`. Close the dialog after the command runs, so the focus returns to the page that opened it.

## 139: How would you build a multi-select with async search?

Use `Combobox` with `multiple`, store the selected array of objects, and keep the query in state. Fetch results when the query changes, and cancel the previous request with an `AbortController`. Set `by="id"` so the selected objects match the fetched ones, and render the chips from the selected array.

## 140: How do you design a settings page with grouped toggles?

Group the toggles with `SwitchGroup`, and give each `Switch` a `SwitchLabel` and a `SwitchDescription`. Save each change to the server or to state, and show the pending state with `disabled` on the switch. Keep the labels visible, because they are the accessible names.

## 141: How do you handle long option lists with keyboard navigation and virtualization?

Use the `virtual` prop on `Combobox`, which renders only the visible options and keeps the keyboard navigation working over the full list. Keep the option height fixed so the scroll position calculation is stable. Test with a screen reader, because the number of rendered options changes as you scroll.

## 142: How do you test the keyboard path of a custom Menu?

Open the menu with a keyboard event on the button, then move the focus with arrow keys and press Enter on an item. Assert that the focused item has `data-focus` and that the menu closes after the choice. Run the same test with a pointer to confirm both paths behave the same.

## 143: How do you avoid focus traps that block users in a Dialog?

Make sure the dialog has a visible close button, and that Escape closes it. Keep the number of focusable elements small, and use `initialFocus` to start on the most useful control. Never open a dialog from a hover state, because a keyboard user cannot reach it.

## 144: What is the risk of nesting a Dialog inside a Popover?

The popover panel unmounts when it closes, so any dialog rendered inside it goes away with it. Keep the dialog's open state in a parent component and render the `Dialog` outside the `PopoverPanel`. That way the dialog stays open after the popover closes, and you control its focus return target yourself.

## 145: How do you migrate a project from Headless UI v1 to v2 safely?

Upgrade the package in a branch, then replace the dot notation components with the standalone names in batches. Replace `Transition.Child` with `TransitionChild` and `Transition.Root` with `Transition`, since the dot forms are deprecated. Run the component tests and the browser checks for every dialog, menu and combobox, because v2 adds props such as `anchor` and changes how state is exposed on the DOM.

## 146: How do you handle the removal of the nullable prop on Combobox?

In v2 the Combobox treats `null` as the empty value by default, so the `nullable` prop only exists for older code. Remove the prop, and type the state as `T | null`. Check each consumer for code that assumed a non-null value, because TypeScript will flag those paths after the change.

## 147: How do you choose between Dialog and Popover for a confirmation?

Use a `Dialog` when the user must answer before continuing, because the dialog blocks the page and traps focus. Use a `Popover` for a small, optional panel that the user can ignore, such as a filter. A confirmation that changes data belongs in a dialog, because the modal focus behavior protects the user from acting on the wrong item.

## 148: How do you design a responsive navigation menu with Popover groups?

Use `PopoverGroup` to wrap the desktop nav items, and switch to a `Disclosure` list for mobile. The `Disclosure` renders in the page flow, so it suits a narrow screen. Keep one set of links in the data model, and render it twice with different components.

## 149: How do you keep a Headless UI app accessible across the components together?

Give every control a visible label, use `Field` for form inputs, and give icon-only buttons an `aria-label`. Test each dialog with a keyboard and a screen reader, and check that the focus returns after each close. Use `prefers-reduced-motion` for animations, and check the color contrast of every `data-focus` and `data-checked` state.

## 150: What are the trade-offs of building with many Headless UI primitives in one app?

Using many primitives gives you full control of the design, and the behavior stays consistent across the app. The cost is that you must style each state, and you must test the combinations, such as a dialog that contains a combobox. Document the shared patterns in one place, so each team member builds the same dialog, listbox and menu the same way.
