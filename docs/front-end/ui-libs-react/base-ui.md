# Base UI Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 interview questions and answers about Base UI (`@base-ui/react`): 50 easy, 50 moderate and 50 advanced. Base UI is a library of unstyled React components from the MUI team. The answers target version 1.10.0 and use the `@base-ui/react` package with subpath imports such as `@base-ui/react/dialog`.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Base UI?](#1-what-is-base-ui)
- [2: What is the difference between Base UI and Material UI?](#2-what-is-the-difference-between-base-ui-and-material-ui)
- [3: Which package name should you install today?](#3-which-package-name-should-you-install-today)
- [4: How do you import a Base UI component?](#4-how-do-you-import-a-base-ui-component)
- [5: What does "compound component" mean in Base UI?](#5-what-does-compound-component-mean-in-base-ui)
- [6: What is the root part of a component?](#6-what-is-the-root-part-of-a-component)
- [7: What is a part in Base UI?](#7-what-is-a-part-in-base-ui)
- [8: What are the parts of a Dialog?](#8-what-are-the-parts-of-a-dialog)
- [9: Does Base UI include any default styles?](#9-does-base-ui-include-any-default-styles)
- [10: What does the className prop accept?](#10-what-does-the-classname-prop-accept)
- [11: What does the style prop accept?](#11-what-does-the-style-prop-accept)
- [12: What are data attributes in Base UI?](#12-what-are-data-attributes-in-base-ui)
- [13: How do Base UI data attributes differ from Radix's data-state?](#13-how-do-base-ui-data-attributes-differ-from-radixs-data-state)
- [14: Which data attribute does a disabled Base UI part get?](#14-which-data-attribute-does-a-disabled-base-ui-part-get)
- [15: What is data-checked and data-unchecked used for?](#15-what-is-data-checked-and-data-unchecked-used-for)
- [16: What is data-highlighted on a menu item?](#16-what-is-data-highlighted-on-a-menu-item)
- [17: What is data-pressed on a Menu trigger?](#17-what-is-data-pressed-on-a-menu-trigger)
- [18: What are CSS variables in Base UI?](#18-what-are-css-variables-in-base-ui)
- [19: Give an example of a CSS variable from a Base UI popup.](#19-give-an-example-of-a-css-variable-from-a-base-ui-popup)
- [20: What is --anchor-width used for?](#20-what-is---anchor-width-used-for)
- [21: What does --transform-origin do?](#21-what-does---transform-origin-do)
- [22: What is the render prop?](#22-what-is-the-render-prop)
- [23: Does Base UI support asChild?](#23-does-base-ui-support-aschild)
- [24: What does the render prop accept?](#24-what-does-the-render-prop-accept)
- [25: Why would you pass a function to render instead of an element?](#25-why-would-you-pass-a-function-to-render-instead-of-an-element)
- [26: What does mergeProps do in Base UI?](#26-what-does-mergeprops-do-in-base-ui)
- [27: Is a Base UI component controlled or uncontrolled?](#27-is-a-base-ui-component-controlled-or-uncontrolled)
- [28: How do you make a Dialog open by default?](#28-how-do-you-make-a-dialog-open-by-default)
- [29: How do you know when a Dialog opens or closes?](#29-how-do-you-know-when-a-dialog-opens-or-closes)
- [30: What is the Portal part for?](#30-what-is-the-portal-part-for)
- [31: What is Popover.Positioner and why does it exist?](#31-what-is-popoverpositioner-and-why-does-it-exist)
- [32: What parts does a Popover have?](#32-what-parts-does-a-popover-have)
- [33: How do you add an arrow to a popover?](#33-how-do-you-add-an-arrow-to-a-popover)
- [34: What is a Tooltip Provider for?](#34-what-is-a-tooltip-provider-for)
- [35: What parts does a Tooltip have?](#35-what-parts-does-a-tooltip-have)
- [36: What parts does a Menu have?](#36-what-parts-does-a-menu-have)
- [37: How do you render a Menu.Item as a link?](#37-how-do-you-render-a-menuitem-as-a-link)
- [38: What parts does a Tabs component have?](#38-what-parts-does-a-tabs-component-have)
- [39: What parts does an Accordion have?](#39-what-parts-does-an-accordion-have)
- [40: How do you change the heading level of an Accordion header?](#40-how-do-you-change-the-heading-level-of-an-accordion-header)
- [41: What parts does a Select have?](#41-what-parts-does-a-select-have)
- [42: How do you read the value of a Select?](#42-how-do-you-read-the-value-of-a-select)
- [43: What is Select.Value for?](#43-what-is-selectvalue-for)
- [44: How do you make a Switch?](#44-how-do-you-make-a-switch)
- [45: How do you listen for a Switch change?](#45-how-do-you-listen-for-a-switch-change)
- [46: What is a Checkbox Group?](#46-what-is-a-checkbox-group)
- [47: How do Radio Group and Radio work together?](#47-how-do-radio-group-and-radio-work-together)
- [48: What is the Toggle component?](#48-what-is-the-toggle-component)
- [49: What is the Slider used for?](#49-what-is-the-slider-used-for)
- [50: What does Base UI's Progress component do?](#50-what-does-base-uis-progress-component-do)

### Moderate Questions (51-100)

- [51: What is a detached trigger in Base UI?](#51-what-is-a-detached-trigger-in-base-ui)
- [52: How do you create and use a handle for a Dialog?](#52-how-do-you-create-and-use-a-handle-for-a-dialog)
- [53: How do you pass data from a trigger to a detached dialog?](#53-how-do-you-pass-data-from-a-trigger-to-a-detached-dialog)
- [54: Why would you use payload instead of React context or state?](#54-why-would-you-use-payload-instead-of-react-context-or-state)
- [55: What does the actionsRef prop on Dialog.Root do?](#55-what-does-the-actionsref-prop-on-dialogroot-do)
- [56: What does the modal prop control on a Dialog?](#56-what-does-the-modal-prop-control-on-a-dialog)
- [57: How do nested dialogs work?](#57-how-do-nested-dialogs-work)
- [58: How do you keep a Popover open or closed from your own code?](#58-how-do-you-keep-a-popover-open-or-closed-from-your-own-code)
- [59: How do you use a Menu submenu?](#59-how-do-you-use-a-menu-submenu)
- [60: How do you create a handle for a Tooltip or a Menu?](#60-how-do-you-create-a-handle-for-a-tooltip-or-a-menu)
- [61: How does Form submit field values?](#61-how-does-form-submit-field-values)
- [62: When do you use onSubmit instead of onFormSubmit on Form?](#62-when-do-you-use-onsubmit-instead-of-onformsubmit-on-form)
- [63: How do you show errors that come from your server?](#63-how-do-you-show-errors-that-come-from-your-server)
- [64: How do you write a custom validator for a field?](#64-how-do-you-write-a-custom-validator-for-a-field)
- [65: What does validationMode control?](#65-what-does-validationmode-control)
- [66: Why would you use validationDebounceTime?](#66-why-would-you-use-validationdebouncetime)
- [67: What does the match prop on Field.Error do?](#67-what-does-the-match-prop-on-fielderror-do)
- [68: How do native constraints work with Field.Control?](#68-how-do-native-constraints-work-with-fieldcontrol)
- [69: How do you label a Checkbox inside a Field?](#69-how-do-you-label-a-checkbox-inside-a-field)
- [70: How does the Toast manager work?](#70-how-does-the-toast-manager-work)
- [71: Which parts render a toast?](#71-which-parts-render-a-toast)
- [72: How do you animate a Popup as it closes?](#72-how-do-you-animate-a-popup-as-it-closes)
- [73: Why do transitions get preferred over CSS keyframe animations?](#73-why-do-transitions-get-preferred-over-css-keyframe-animations)
- [74: How do you use Motion (Framer Motion) with a Base UI popup?](#74-how-do-you-use-motion-framer-motion-with-a-base-ui-popup)
- [75: How do you control when a popup unmounts after closing?](#75-how-do-you-control-when-a-popup-unmounts-after-closing)
- [76: How do you use Base UI in a Next.js App Router project?](#76-how-do-you-use-base-ui-in-a-nextjs-app-router-project)
- [77: Does Base UI render on the server?](#77-does-base-ui-render-on-the-server)
- [78: What is the purpose of csp-provider?](#78-what-is-the-purpose-of-csp-provider)
- [79: What does DirectionProvider do?](#79-what-does-directionprovider-do)
- [80: How do you test a Base UI dialog with React Testing Library?](#80-how-do-you-test-a-base-ui-dialog-with-react-testing-library)
- [81: Why are my Base UI popups hard to test in jsdom?](#81-why-are-my-base-ui-popups-hard-to-test-in-jsdom)
- [82: How do you style Base UI with Tailwind CSS?](#82-how-do-you-style-base-ui-with-tailwind-css)
- [83: How do you style Base UI with CSS Modules?](#83-how-do-you-style-base-ui-with-css-modules)
- [84: How do you style a Base UI part with styled-components or Emotion?](#84-how-do-you-style-a-base-ui-part-with-styled-components-or-emotion)
- [85: What is a CssVars export?](#85-what-is-a-cssvars-export)
- [86: How do you change the element a Base UI part renders?](#86-how-do-you-change-the-element-a-base-ui-part-renders)
- [87: How do you use Base UI with an existing Link component from Next.js?](#87-how-do-you-use-base-ui-with-an-existing-link-component-from-nextjs)
- [88: What does a Base UI Tabs.Indicator do?](#88-what-does-a-base-ui-tabsindicator-do)
- [89: How do Tabs choose the active panel?](#89-how-do-tabs-choose-the-active-panel)
- [90: What is a Radio Group in Base UI?](#90-what-is-a-radio-group-in-base-ui)
- [91: How do you make a Slider with a range?](#91-how-do-you-make-a-slider-with-a-range)
- [92: What is the NumberField component?](#92-what-is-the-numberfield-component)
- [93: What is the OTP Field for?](#93-what-is-the-otp-field-for)
- [94: What is the Password Field?](#94-what-is-the-password-field)
- [95: What is the Autocomplete component?](#95-what-is-the-autocomplete-component)
- [96: How does Combobox differ from Select?](#96-how-does-combobox-differ-from-select)
- [97: What is the Collapsible component?](#97-what-is-the-collapsible-component)
- [98: What is the Navigation Menu?](#98-what-is-the-navigation-menu)
- [99: What does the Drawer component provide?](#99-what-does-the-drawer-component-provide)
- [100: What is the Preview Card?](#100-what-is-the-preview-card)

### Advanced Questions (101-150)

- [101: How does Base UI position popups?](#101-how-does-base-ui-position-popups)
- [102: Why does Base UI expose positioning as CSS variables?](#102-why-does-base-ui-expose-positioning-as-css-variables)
- [103: How does Base UI manage focus in a modal Dialog?](#103-how-does-base-ui-manage-focus-in-a-modal-dialog)
- [104: Where does focus go when a Dialog closes?](#104-where-does-focus-go-when-a-dialog-closes)
- [105: What is a non-modal dialog and when do you use it?](#105-what-is-a-non-modal-dialog-and-when-do-you-use-it)
- [106: How do outside presses work?](#106-how-do-outside-presses-work)
- [107: How do events from a portal reach React parents?](#107-how-do-events-from-a-portal-reach-react-parents)
- [108: What is event.preventBaseUIHandler()?](#108-what-is-eventpreventbaseuihandler)
- [109: How do refs work when you use the render prop?](#109-how-do-refs-work-when-you-use-the-render-prop)
- [110: What does mergeProps keep when two props have the same name?](#110-what-does-mergeprops-keep-when-two-props-have-the-same-name)
- [111: Which React versions does Base UI 1.10.0 support?](#111-which-react-versions-does-base-ui-1100-support)
- [112: Why are some peer dependencies optional?](#112-why-are-some-peer-dependencies-optional)
- [113: How does Base UI keep bundle size small?](#113-how-does-base-ui-keep-bundle-size-small)
- [114: Does Base UI add styles to your bundle?](#114-does-base-ui-add-styles-to-your-bundle)
- [115: How does Base UI link a Dialog's title and description to the popup?](#115-how-does-base-ui-link-a-dialogs-title-and-description-to-the-popup)
- [116: When should you use AlertDialog instead of Dialog?](#116-when-should-you-use-alertdialog-instead-of-dialog)
- [117: How does Base UI's Form work with server actions?](#117-how-does-base-uis-form-work-with-server-actions)
- [118: How does Base UI's Form differ from native validation?](#118-how-does-base-uis-form-differ-from-native-validation)
- [119: What does Field.Root's validationMode change for accessibility?](#119-what-does-fieldroots-validationmode-change-for-accessibility)
- [120: How do you make a Base UI animation respect reduced motion?](#120-how-do-you-make-a-base-ui-animation-respect-reduced-motion)
- [121: Which CSS properties should you animate in a Base UI popup?](#121-which-css-properties-should-you-animate-in-a-base-ui-popup)
- [122: What is the risk of switching a component between controlled and uncontrolled?](#122-what-is-the-risk-of-switching-a-component-between-controlled-and-uncontrolled)
- [123: How do you migrate from @base-ui-components/react to @base-ui/react?](#123-how-do-you-migrate-from-base-ui-componentsreact-to-base-uireact)
- [124: What changes when you migrate from Radix UI to Base UI?](#124-what-changes-when-you-migrate-from-radix-ui-to-base-ui)
- [125: How do you migrate a Radix Popover to Base UI?](#125-how-do-you-migrate-a-radix-popover-to-base-ui)
- [126: How would you build a design system on top of Base UI?](#126-how-would-you-build-a-design-system-on-top-of-base-ui)
- [127: How do design tokens connect to Base UI styles?](#127-how-do-design-tokens-connect-to-base-ui-styles)
- [128: How would you support dark mode with Base UI?](#128-how-would-you-support-dark-mode-with-base-ui)
- [129: How do you share one popup across many triggers?](#129-how-do-you-share-one-popup-across-many-triggers)
- [130: When should you use a detached trigger instead of a nested trigger?](#130-when-should-you-use-a-detached-trigger-instead-of-a-nested-trigger)
- [131: How would you build a command palette-style search with Base UI?](#131-how-would-you-build-a-command-palette-style-search-with-base-ui)
- [132: How do you handle a long list in a Select or Combobox?](#132-how-do-you-handle-a-long-list-in-a-select-or-combobox)
- [133: How do you keep many tooltips fast?](#133-how-do-you-keep-many-tooltips-fast)
- [134: How would you test keyboard behavior of a Menu?](#134-how-would-you-test-keyboard-behavior-of-a-menu)
- [135: How would you audit a Base UI dialog for accessibility?](#135-how-would-you-audit-a-base-ui-dialog-for-accessibility)
- [136: Compare Base UI with Radix UI.](#136-compare-base-ui-with-radix-ui)
- [137: Compare Base UI with React Aria Components.](#137-compare-base-ui-with-react-aria-components)
- [138: Compare Base UI with Headless UI.](#138-compare-base-ui-with-headless-ui)
- [139: Why is Base UI a good base for shadcn/ui-style components?](#139-why-is-base-ui-a-good-base-for-shadcnui-style-components)
- [140: What are the trade-offs of using Base UI with Tailwind?](#140-what-are-the-trade-offs-of-using-base-ui-with-tailwind)
- [141: How do you handle a Base UI popup inside a scrollable container?](#141-how-do-you-handle-a-base-ui-popup-inside-a-scrollable-container)
- [142: How do you handle a Base UI component inside a third-party modal?](#142-how-do-you-handle-a-base-ui-component-inside-a-third-party-modal)
- [143: What is keepMounted used for?](#143-what-is-keepmounted-used-for)
- [144: How would you build a multi-step wizard with Base UI?](#144-how-would-you-build-a-multi-step-wizard-with-base-ui)
- [145: How do you show a loading state on a Base UI submit button?](#145-how-do-you-show-a-loading-state-on-a-base-ui-submit-button)
- [146: How do you prevent double submits with a Form?](#146-how-do-you-prevent-double-submits-with-a-form)
- [147: What is a good way to organize Base UI code in a large repo?](#147-what-is-a-good-way-to-organize-base-ui-code-in-a-large-repo)
- [148: What would you check before upgrading Base UI to a new minor version?](#148-what-would-you-check-before-upgrading-base-ui-to-a-new-minor-version)
- [149: What are the main risks of using an unstyled library in production?](#149-what-are-the-main-risks-of-using-an-unstyled-library-in-production)
- [150: When would you choose not to use Base UI?](#150-when-would-you-choose-not-to-use-base-ui)

---

# Easy Questions (1-50)

## 1: What is Base UI?

Base UI is a library of headless React components and low-level hooks from the MUI team. The components ship with behavior, keyboard handling, focus management and ARIA attributes, but no styles, so you control the look with your own CSS, Tailwind or CSS-in-JS. The npm package is `@base-ui/react`, and each component family has its own subpath import, such as `@base-ui/react/dialog`.

## 2: What is the difference between Base UI and Material UI?

Material UI (`@mui/material`) ships components with Material Design styles built in, and you customize them through its theme system. Base UI has no styles at all. It shares a team and some ideas with Material UI, but you use it when you want to build your own design system from the behavior up.

## 3: Which package name should you install today?

Install `@base-ui/react`. The older `@base-ui-components/react` name is legacy and you should not start new projects with it. The legacy `@mui/base` package is also a different, older library and is not the current Base UI.

```bash
npm install @base-ui/react
```

## 4: How do you import a Base UI component?

Each component family is available under its own subpath. Parts are grouped on a namespace object, so the most common pattern is a named import of the namespace.

```tsx
import { Dialog } from "@base-ui/react/dialog";
import { Menu } from "@base-ui/react/menu";

export function Example() {
  return (
    <Dialog.Root>
      <Dialog.Trigger>Open</Dialog.Trigger>
    </Dialog.Root>
  );
}
```

## 5: What does "compound component" mean in Base UI?

A Base UI component is built from several parts that work together, such as `Dialog.Root`, `Dialog.Trigger`, `Dialog.Portal`, `Dialog.Popup`, `Dialog.Title` and `Dialog.Close`. The root holds the state, and the parts read it through context. You place each part where you want it in the markup, which gives you full control over the structure.

## 6: What is the root part of a component?

The root part, such as `Dialog.Root` or `Select.Root`, owns the state and the behavior of the component. It takes the controlled and uncontrolled props like `open`, `defaultOpen`, `value` and `defaultValue`, plus change callbacks. The other parts are rendered inside it and read from its context.

## 7: What is a part in Base UI?

A part is one piece of a component, such as a trigger, a popup, an item or an indicator. Each part renders a single DOM element by default, applies the right ARIA attributes, and accepts the same props as a normal element for that tag plus the Base UI props. Parts are the building blocks you combine to make a full component.

## 8: What are the parts of a Dialog?

The Dialog family includes `Root`, `Trigger`, `Portal`, `Backdrop`, `Viewport`, `Popup`, `Title`, `Description` and `Close`. A typical dialog uses `Root`, a `Trigger`, a `Portal` that contains a `Backdrop` and a `Popup`, and inside the popup a `Title`, a `Description` and a `Close` button.

```tsx
import { Dialog } from "@base-ui/react/dialog";

export function DeleteDialog() {
  return (
    <Dialog.Root>
      <Dialog.Trigger>Delete</Dialog.Trigger>
      <Dialog.Portal>
        <Dialog.Backdrop />
        <Dialog.Popup>
          <Dialog.Title>Delete this item?</Dialog.Title>
          <Dialog.Description>This cannot be undone.</Dialog.Description>
          <Dialog.Close>Cancel</Dialog.Close>
        </Dialog.Popup>
      </Dialog.Portal>
    </Dialog.Root>
  );
}
```

## 9: Does Base UI include any default styles?

No. Base UI renders elements with no CSS, so you style each part with `className`, `style`, data attributes or CSS variables. This is the main difference from component libraries like Material UI, Mantine or Chakra UI, which come with a visual design.

## 10: What does the className prop accept?

The `className` prop on a part accepts a string or a function. When you pass a function, Base UI calls it with the component's state, so you can choose classes based on whether the part is open, checked or highlighted.

```tsx
import { Switch } from "@base-ui/react/switch";

<Switch.Root className={(state) => (state.checked ? "switch on" : "switch")} />;
```

## 11: What does the style prop accept?

The `style` prop accepts a plain object or a function that receives the state and returns an object. It works the same way as `className`, so you can set inline styles based on state.

## 12: What are data attributes in Base UI?

Base UI sets data attributes on the rendered element to describe its state, such as `data-open`, `data-closed`, `data-disabled`, `data-checked` and `data-highlighted`. You style them with CSS attribute selectors or with Tailwind data variants. They let you style state without passing state into your own components.

```css
.Popup[data-open] {
  opacity: 1;
}

.Popup[data-closed] {
  opacity: 0;
}
```

## 13: How do Base UI data attributes differ from Radix's data-state?

Radix sets one attribute, `data-state="open"` or `data-state="closed"`, and you select on its value. Base UI uses separate boolean-style attributes, such as `data-open` and `data-closed`, which are present or absent. A Radix selector like `[data-state="open"]` becomes `[data-open]` in Base UI.

## 14: Which data attribute does a disabled Base UI part get?

Parts that can be disabled, such as a button or a field control, set `data-disabled` when they are disabled. You can style that state with `[data-disabled]` in CSS or with the `data-disabled:` variant in Tailwind.

## 15: What is data-checked and data-unchecked used for?

Checkable parts like `Switch.Root` and `Checkbox.Root` set `data-checked` when they are on and `data-unchecked` when they are off. You can target them to style the thumb or the track.

```css
.SwitchThumb[data-checked] {
  transform: translateX(16px);
}
```

## 16: What is data-highlighted on a menu item?

When a `Menu.Item` receives keyboard focus or pointer hover, Base UI sets `data-highlighted` on it. Styling this attribute gives the highlight effect that users expect from a menu without writing any JavaScript.

## 17: What is data-pressed on a Menu trigger?

When the menu is open, the `Menu.Trigger` element receives `data-pressed`, which lets you style the trigger as active. The Base UI styling guide shows this with Tailwind's `data-pressed:` variant.

## 18: What are CSS variables in Base UI?

Base UI exposes CSS custom properties from some parts, such as the positioner and the popup, so your CSS can use values that Base UI computes at runtime. Examples are `--anchor-width`, `--available-height`, `--popup-width` and `--transform-origin`. You read them with `var(--name)`.

## 19: Give an example of a CSS variable from a Base UI popup.

The `--available-height` variable holds the space left in the viewport for the popup. Setting `max-height` to that value stops a long menu from overflowing the screen.

```css
.Popup {
  max-height: var(--available-height);
  overflow: auto;
}
```

## 20: What is --anchor-width used for?

`--anchor-width` holds the width of the element that the popup is anchored to, which is usually the trigger. Use it to make a popup the same width as its trigger, such as a select list or a combobox listbox.

```css
.Popup {
  width: var(--anchor-width);
}
```

## 21: What does --transform-origin do?

`--transform-origin` gives the point from which a popup should scale during an animation, based on where it is placed relative to its anchor. You can use it with `transform-origin` so the scale animation starts from the correct side.

## 22: What is the render prop?

The `render` prop replaces the default element of a part. You pass a React element, such as `render={<a href="/docs" />}`, or a function that receives the props and the state. Base UI merges its own props and behavior into the element you pass, so the part keeps working. It is how Base UI handles composition.

```tsx
import { Menu } from "@base-ui/react/menu";

<Menu.Trigger render={<button className="menu-button" />}>
  Options
</Menu.Trigger>;
```

## 23: Does Base UI support asChild?

No. Base UI does not use an `asChild` prop. It uses the `render` prop for the same job. If you are coming from Radix UI or Radix-based libraries like shadcn/ui, replace `asChild` with `render`.

## 24: What does the render prop accept?

The `render` prop accepts either a React element or a function with the signature `(props, state) => ReactElement`. Use the element form for simple cases. Use the function form when you need the state to decide what to render or when you want full control over which props are spread onto the element.

## 25: Why would you pass a function to render instead of an element?

The function form gives you the state and the merged props as arguments, so you can render content that depends on the state, such as a checkmark when `state.checked` is true. It also avoids creating a new element on each render when performance matters.

```tsx
import { Switch } from "@base-ui/react/switch";

<Switch.Thumb
  render={(props, state) => (
    <span {...props}>{state.checked ? "On" : "Off"}</span>
  )}
/>;
```

## 26: What does mergeProps do in Base UI?

`mergeProps` combines two sets of props into one, which is useful when you write your own wrapper around a Base UI part. Class names are joined, handlers are chained so both run, and style objects are merged. It is exported from `@base-ui/react/merge-props`.

```tsx
import { mergeProps } from "@base-ui/react/merge-props";

const props = mergeProps(
  { className: "base", onClick: () => console.log("a") },
  { className: "extra", onClick: () => console.log("b") },
);
```

## 27: Is a Base UI component controlled or uncontrolled?

Most stateful components accept both styles. You pass `open` (or `value`, or `checked`) together with an `onOpenChange` (or `onValueChange`, or `onCheckedChange`) callback to control the state yourself. You pass a `defaultOpen` (or `defaultValue`, or `defaultChecked`) prop to let the component manage its own state.

## 28: How do you make a Dialog open by default?

Pass `defaultOpen` to `Dialog.Root`. The dialog starts open, and the user can close it. Use the `open` prop instead when your own code controls it.

```tsx
<Dialog.Root defaultOpen>{/* parts */}</Dialog.Root>
```

## 29: How do you know when a Dialog opens or closes?

Use the `onOpenChange` callback on `Dialog.Root`. It receives the new `open` value and an `eventDetails` object that explains the reason, such as a trigger press, an escape key press or an outside press.

```tsx
<Dialog.Root onOpenChange={(open, eventDetails) => console.log(open)}>
  {/* parts */}
</Dialog.Root>
```

## 30: What is the Portal part for?

`Portal` renders its children at the end of `document.body`, outside the normal DOM tree of your component. Popups use it so they are not clipped by an `overflow: hidden` ancestor and they stack above the rest of the page.

## 31: What is Popover.Positioner and why does it exist?

The `Positioner` part places the popup next to its anchor and keeps it inside the viewport. It sits between the `Portal` and the `Popup`, and it sets the positioning CSS variables such as `--anchor-width` and `--available-height` on the element.

## 32: What parts does a Popover have?

A popover uses `Root`, `Trigger`, `Portal`, `Positioner`, `Popup`, and optionally `Arrow`, `Title`, `Description` and `Close`. The `Trigger` opens the `Popup`, and the `Positioner` places it next to the trigger.

## 33: How do you add an arrow to a popover?

Render a `Popover.Arrow` inside the `Popover.Positioner`, next to the `Popover.Popup`. Base UI positions the arrow so it points at the anchor, and you style its shape with CSS.

## 34: What is a Tooltip Provider for?

`Tooltip.Provider` wraps a group of tooltips and shares timing settings between them, such as how long to wait before a tooltip opens. Put one provider near the top of your app or your section so every tooltip in it behaves the same way.

## 35: What parts does a Tooltip have?

A tooltip uses `Tooltip.Root`, `Tooltip.Trigger`, `Tooltip.Portal`, `Tooltip.Positioner` and `Tooltip.Popup`. It also has `Arrow` and `Viewport` parts. The trigger shows the popup on hover and focus.

## 36: What parts does a Menu have?

A menu uses `Menu.Root`, `Menu.Trigger`, `Menu.Portal`, `Menu.Positioner` and `Menu.Popup`. The items go inside the popup and use `Menu.Item`. Menus also have check and radio items, groups, submenus and a viewport for scrolling long lists.

## 37: How do you render a Menu.Item as a link?

Use `Menu.LinkItem` instead of `Menu.Item` when the item should navigate. It keeps the menu's keyboard behavior and renders an anchor element, so the browser handles the navigation.

## 38: What parts does a Tabs component have?

Tabs uses `Tabs.Root`, `Tabs.List`, `Tabs.Tab`, `Tabs.Panel` and `Tabs.Indicator`. The list holds the tabs, each tab has a panel, and the optional indicator is a moving element that sits under the active tab.

```tsx
import { Tabs } from "@base-ui/react/tabs";

<Tabs.Root defaultValue="one">
  <Tabs.List>
    <Tabs.Tab value="one">One</Tabs.Tab>
    <Tabs.Tab value="two">Two</Tabs.Tab>
    <Tabs.Indicator />
  </Tabs.List>
  <Tabs.Panel value="one">First panel</Tabs.Panel>
  <Tabs.Panel value="two">Second panel</Tabs.Panel>
</Tabs.Root>;
```

## 39: What parts does an Accordion have?

An accordion uses `Accordion.Root`, `Accordion.Item`, `Accordion.Header`, `Accordion.Trigger` and `Accordion.Panel`. Each item groups one header and its panel. The header is rendered as an `h3` by default, and you can change it with the `render` prop.

## 40: How do you change the heading level of an Accordion header?

Pass a `render` element to `Accordion.Header`, such as `render={<h2 />}`. The header then renders an `h2` instead of the default `h3`, and the accessible structure stays correct.

## 41: What parts does a Select have?

A select uses `Select.Root`, `Select.Trigger`, `Select.Value`, `Select.Icon`, `Select.Portal`, `Select.Positioner`, `Select.Popup`, `Select.List` and `Select.Item`. Each item can contain a `Select.ItemText` and an optional `Select.ItemIndicator`. `Select.Value` shows the selected label inside the trigger.

## 42: How do you read the value of a Select?

Pass `value` and `onValueChange` for a controlled select, or `defaultValue` for an uncontrolled one. The `onValueChange` callback receives the new value and an `eventDetails` object.

```tsx
const [fruit, setFruit] = useState<string | null>("apple");

<Select.Root value={fruit} onValueChange={(value) => setFruit(value)}>
  {/* parts */}
</Select.Root>;
```

## 43: What is Select.Value for?

`Select.Value` renders the label of the selected item inside the trigger, so users see what they picked. It can take a function child that receives the selected value, which helps when you need a custom display.

## 44: How do you make a Switch?

A switch uses `Switch.Root` for the track and `Switch.Thumb` for the moving knob. The thumb is a child of the root, and the root handles the checked state for you.

```tsx
import { Switch } from "@base-ui/react/switch";

<Switch.Root defaultChecked>
  <Switch.Thumb />
</Switch.Root>;
```

## 45: How do you listen for a Switch change?

Use the `onCheckedChange` callback. Pass `checked` for a controlled switch, or `defaultChecked` for an uncontrolled one. The callback receives the new boolean value.

## 46: What is a Checkbox Group?

`CheckboxGroup` wraps several checkboxes that belong together. It is exported from `@base-ui/react/checkbox-group`, and you use it with a `Fieldset` when you want a labeled group for assistive technology.

## 47: How do Radio Group and Radio work together?

`RadioGroup` owns the selected value, and each `Radio` in the group has its own `value`. Use `value` and `onValueChange` on the group to control it, or `defaultValue` to start it with a value. The group handles arrow-key navigation between its radios.

## 48: What is the Toggle component?

`Toggle` is a two-state button that stays pressed or unpressed when clicked. Its `pressed` state is exposed to your styles, so you can show the active look. `ToggleGroup` combines several toggles into one set, with either single or multiple selection.

## 49: What is the Slider used for?

`Slider` lets the user pick a number or a range by dragging a thumb along a track. It is part of Base UI's form-style inputs, and you pair it with a `Field` or a label for accessibility, as you would any other input.

## 50: What does Base UI's Progress component do?

`Progress` shows how far along a task is. Its parts are `Progress.Root`, `Progress.Track`, `Progress.Indicator`, `Progress.Value` and `Progress.Label`. Use it when you know the value, and style the indicator's width from the value in your own CSS or inline styles.

# Moderate Questions (51-100)

## 51: What is a detached trigger in Base UI?

A detached trigger is a trigger that is not rendered inside the same `Root` tree as its popup. You connect the trigger and the popup with a shared handle, so a button in your header can open a dialog that lives somewhere else in the page. Base UI calls this pattern a handle, and it is created with `createHandle`.

## 52: How do you create and use a handle for a Dialog?

Call `Dialog.createHandle()` once in a module that both the trigger and the dialog can import. Pass the handle to `Dialog.Trigger` and to `Dialog.Root`, and they find each other through it.

```tsx
import { Dialog } from "@base-ui/react/dialog";

export const settingsDialog = Dialog.createHandle();

export function SettingsButton() {
  return <Dialog.Trigger handle={settingsDialog}>Settings</Dialog.Trigger>;
}

export function SettingsDialog() {
  return (
    <Dialog.Root handle={settingsDialog}>
      <Dialog.Portal>
        <Dialog.Backdrop />
        <Dialog.Popup>
          <Dialog.Title>Settings</Dialog.Title>
          <Dialog.Close>Close</Dialog.Close>
        </Dialog.Popup>
      </Dialog.Portal>
    </Dialog.Root>
  );
}
```

## 53: How do you pass data from a trigger to a detached dialog?

Give the handle a payload type with a generic, then pass a `payload` prop to the trigger. The dialog's `Root` can take children as a function, and that function receives the payload, so the dialog can render the item that was clicked.

```tsx
import { Dialog } from "@base-ui/react/dialog";

type User = { id: string; name: string };
export const userDialog = Dialog.createHandle<User>();

<Dialog.Trigger handle={userDialog} payload={{ id: "1", name: "Ada" }}>
  Edit Ada
</Dialog.Trigger>;

<Dialog.Root handle={userDialog}>
  {({ payload }) => (
    <Dialog.Portal>
      <Dialog.Popup>
        <Dialog.Title>Edit {payload?.name}</Dialog.Title>
      </Dialog.Popup>
    </Dialog.Portal>
  )}
</Dialog.Root>;
```

## 54: Why would you use payload instead of React context or state?

A payload travels with the open action, so the dialog always gets the item from the most recent trigger click. You avoid lifting state into a shared parent or wiring a context just to pass one value. The payload is typed through the handle's generic, so TypeScript checks it.

## 55: What does the actionsRef prop on Dialog.Root do?

`actionsRef` gives you a ref that exposes imperative actions, such as `unmount` and `close`, on the root. You use it when you need to end the closing phase yourself, for example after an exit animation finishes. Pass a ref created with `useRef<Dialog.Root.Actions>(null)`.

## 56: What does the modal prop control on a Dialog?

The `modal` prop decides whether the dialog is modal. When `modal` is `true` or `'trap-focus'`, focus stays inside the popup, and Base UI renders a `Dialog.Close` inside the popup so screen reader users can always find a way out. A non-modal dialog lets focus move outside and does not block the page.

## 57: How do nested dialogs work?

Base UI sets `data-nested` on a dialog that sits inside another dialog, and it sets `data-nested-dialog-open` on the parent while a child is open. You can use these attributes to scale down or dim the parent dialog, which gives a stacked look. Each dialog still manages its own focus and open state.

## 58: How do you keep a Popover open or closed from your own code?

Pass `open` and `onOpenChange` to `Popover.Root`. Your state decides when the popover shows, and the callback tells you when the user dismisses it through a press outside, the escape key or the trigger.

```tsx
const [open, setOpen] = useState(false);

<Popover.Root open={open} onOpenChange={setOpen}>
  {/* parts */}
</Popover.Root>;
```

## 59: How do you use a Menu submenu?

Wrap the nested items in `Menu.SubmenuRoot`, and use `Menu.SubmenuTrigger` as the item that opens it. The submenu has its own `Menu.Positioner` and `Menu.Popup`, and the keyboard arrow keys move between the levels.

## 60: How do you create a handle for a Tooltip or a Menu?

Tooltip and Menu also export `createHandle`, which works the same way as the Dialog version. Create the handle in one module, pass it to the `Trigger` and to the `Root`, and the trigger can live in a different part of the tree.

## 61: How does Form submit field values?

`Form` collects the values of every `Field.Root` that has a `name`, and passes them to `onFormSubmit` as an object keyed by name. Base UI calls `preventDefault` on the native submit event for you, so you can send the values with `fetch` or any other client.

```tsx
import { Form } from "@base-ui/react/form";
import { Field } from "@base-ui/react/field";

<Form onFormSubmit={(values) => console.log(values.email)}>
  <Field.Root name="email">
    <Field.Label>Email</Field.Label>
    <Field.Control type="email" required />
    <Field.Error />
  </Field.Root>
  <button type="submit">Send</button>
</Form>;
```

## 62: When do you use onSubmit instead of onFormSubmit on Form?

Use `onSubmit` when you need the native event, such as to build a `FormData` object yourself from the form element. You then call `event.preventDefault()` in your handler. Use `onFormSubmit` for the common case where you only need the typed values.

## 63: How do you show errors that come from your server?

Pass an `errors` object to `Form`, keyed by the field names. Each value is a string or an array of strings. Base UI clears a field's error as soon as the value of that field changes, so the message disappears when the user edits the input.

```tsx
const [errors, setErrors] = useState<Record<string, string>>({});

<Form
  errors={errors}
  onSubmit={async (event) => {
    event.preventDefault();
    const result = await saveForm(new FormData(event.currentTarget));
    setErrors(result.errors ?? {});
  }}
>
  {/* fields */}
</Form>;
```

## 64: How do you write a custom validator for a field?

Pass a `validate` function to `Field.Root`. It can be sync or async. Return an error string when the value is invalid, and return `null` when it is valid. Base UI runs it after the native constraint validation passes.

## 65: What does validationMode control?

`validationMode` decides when Base UI runs validation on a field. The default is `onSubmit`, where fields validate when the form is submitted and then re-validate on change. `onBlur` validates when the user leaves the field, and `onChange` validates on every keystroke.

## 66: Why would you use validationDebounceTime?

Async validation, such as checking whether a username is free, should not run on every keystroke. `validationDebounceTime` waits for the user to pause before it calls `validate`, which reduces network requests. It works best with `validationMode="onChange"`.

```tsx
<Field.Root
  name="username"
  validationMode="onChange"
  validationDebounceTime={300}
  validate={async (value) => ((await isTaken(value)) ? "Name is taken." : null)}
>
  <Field.Label>Username</Field.Label>
  <Field.Control required />
  <Field.Error />
</Field.Root>
```

## 67: What does the match prop on Field.Error do?

`Field.Error` shows the native validation message for the field when it is invalid. Passing `match` lets you show a custom message for one validity state, such as `valueMissing` for an empty required field, and you can render separate `Field.Error` elements for different states.

```tsx
<Field.Error match="valueMissing">Please enter a name.</Field.Error>
<Field.Error match="tooShort">Use at least three characters.</Field.Error>
```

## 68: How do native constraints work with Field.Control?

`Field.Control` renders a native input and accepts the usual constraint attributes, such as `required`, `minLength`, `maxLength`, `pattern` and `type`. The browser checks them first, and the field reads the result for its validity state, so you get native behavior and accessibility without custom code.

## 69: How do you label a Checkbox inside a Field?

Wrap the checkbox in `Field.Label`, and Base UI labels it implicitly. This works for `Checkbox`, `Radio` and `Switch` as well as text inputs. You do not need a separate `htmlFor` id when the label wraps the control.

## 70: How does the Toast manager work?

`Toast.createToastManager()` returns a manager object with methods such as `add` and `close`. You call `toastManager.add({ title, description })` from anywhere in your code, and the `Toast.Provider` and `Toast.Viewport` render the toasts. The `add` method returns an id you can pass to `close` later.

```tsx
import { Toast } from "@base-ui/react/toast";

export const toastManager = Toast.createToastManager();

toastManager.add({ title: "Saved", description: "Your changes are live." });
```

## 71: Which parts render a toast?

A toast uses `Toast.Root`, `Toast.Content`, `Toast.Title`, `Toast.Description`, `Toast.Action` and `Toast.Close`. The provider wraps your app, the viewport holds the stack, and each root is one notification. `Toast.Action` is for a button such as Undo, and `Toast.Close` dismisses the toast.

## 72: How do you animate a Popup as it closes?

Base UI keeps the popup in the DOM during its closing phase so that CSS transitions and animations can finish. It sets `data-starting-style` and `data-ending-style` for transitions, and `data-open` and `data-closed` for keyframe animations. Your CSS defines the states, and Base UI removes the popup when the animation ends.

```css
.Popup {
  transition:
    opacity 150ms,
    transform 150ms;
}

.Popup[data-starting-style],
.Popup[data-ending-style] {
  opacity: 0;
  transform: scale(0.9);
}
```

## 73: Why do transitions get preferred over CSS keyframe animations?

Transitions can be cancelled midway, for example when the user opens and closes a popup quickly. Keyframe animations run to completion. The Base UI animation guide recommends transitions for this reason, so the popup reverses smoothly instead of jumping.

## 74: How do you use Motion (Framer Motion) with a Base UI popup?

Use the `render` prop on the `Popup` with a `motion.div`, and keep the portal mounted with `keepMounted` so the exit animation has room to run. An alternative is to wrap the popup in `AnimatePresence` and make the component controlled with `open`. Base UI detects Motion animations that change `opacity`.

## 75: How do you control when a popup unmounts after closing?

Call `preventUnmountOnClose()` from the `eventDetails` in `onOpenChange` when the popup closes. Base UI then waits until you call `unmount()` through the `actionsRef`, which you do after your own exit animation finishes. Without this call, Base UI unmounts the popup when its built-in closing phase ends.

```tsx
const actionsRef = useRef<Dialog.Root.Actions>(null);

<Dialog.Root
  actionsRef={actionsRef}
  onOpenChange={(open, eventDetails) => {
    if (!open) eventDetails.preventUnmountOnClose();
  }}
>
  {/* parts */}
</Dialog.Root>;
```

## 76: How do you use Base UI in a Next.js App Router project?

Components that hold state, use event handlers or render popups need the client. Put `'use client'` at the top of the file that imports Base UI parts, or in a small wrapper component, and import the server-rendered page around it. Base UI's root and popup components are client components, so this is the normal setup.

```tsx
"use client";

import { Dialog } from "@base-ui/react/dialog";

export function InfoDialog() {
  return (
    <Dialog.Root>
      <Dialog.Trigger>More info</Dialog.Trigger>
      {/* parts */}
    </Dialog.Root>
  );
}
```

## 77: Does Base UI render on the server?

Yes. The parts render their markup during server rendering. Portals need `document.body`, so they only render their children on the client, after mount. Closed popups render nothing unless you set `keepMounted`. Keep popup content that needs browser APIs inside the client component.

## 78: What is the purpose of csp-provider?

`CSPProvider` gives Base UI a nonce for the inline styles and scripts that it creates. If your app sets a Content Security Policy that blocks inline code without a nonce, wrap your app in the provider and pass the nonce from your server. Import it as `CSPProvider` from `@base-ui/react/csp-provider`.

## 79: What does DirectionProvider do?

`DirectionProvider` (from `@base-ui/react/direction-provider`) tells Base UI whether the content is `ltr` or `rtl`. Base UI components read the direction from this provider, and `useDirection` reads it in your own code. Use it when your app supports right-to-left languages instead of setting the direction only in CSS.

## 80: How do you test a Base UI dialog with React Testing Library?

Render the component, click the trigger with `userEvent`, and then query the dialog by its role. Base UI sets the `dialog` role on the popup and links the title and description with `aria-labelledby` and `aria-describedby`, so you can assert on the accessible name.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

test("opens the dialog", async () => {
  render(<DeleteDialog />);
  await userEvent.click(screen.getByRole("button", { name: "Delete" }));
  expect(
    await screen.findByRole("dialog", { name: "Delete this item?" }),
  ).toBeInTheDocument();
});
```

## 81: Why are my Base UI popups hard to test in jsdom?

jsdom does not calculate layout, so the positioning values and the animation lengths are not real. Tests that depend on `--anchor-width` or on exit animations can fail. Assert on the open state and the roles, and move visual checks into a browser test with Playwright.

## 82: How do you style Base UI with Tailwind CSS?

Use the Tailwind `data-*` variants on the part's `className`. For example, `data-open:opacity-100` applies when a popup is open and `data-highlighted:bg-neutral-100` styles a highlighted menu item. Tailwind's `data-[ending-style]` selectors handle the exit state.

```tsx
<Menu.Popup className="rounded-md bg-white p-1 shadow data-ending-style:scale-95 data-starting-style:scale-95" />
```

## 83: How do you style Base UI with CSS Modules?

Pass the module class names to the `className` prop of each part, and keep the state selectors in the module file. The styling guide uses this pattern with `styles.Popup` and `styles.Item`, and it shows the data attribute selectors in the same CSS file.

## 84: How do you style a Base UI part with styled-components or Emotion?

Wrap the part with the library's `styled` helper, such as `styled(Menu.Popup)`, and use the attribute or variable names that Base UI exports for each part. The `*DataAttributes` and `*CssVars` objects, such as `MenuItemDataAttributes.highlighted`, give you the names so you do not type them by hand.

## 85: What is a CssVars export?

Some parts export an object that lists their CSS variable names, such as `PopoverPopupCssVars` or `CollapsiblePanelCssVariables`. The keys map to variable names like `--available-height`. Use them in TypeScript code that builds styles, so a rename in a later version shows up as a type error.

## 86: How do you change the element a Base UI part renders?

Pass a `render` element to the part. For example, `<Tabs.Tab render={<a href="#billing" />} />` makes the tab an anchor. Base UI keeps the keyboard and ARIA behavior of the part, and the rendered element receives its props.

## 87: How do you use Base UI with an existing Link component from Next.js?

Pass your link component to `render`, such as `<Menu.LinkItem render={<Link href="/settings" />}>`. The component must forward its `ref` and spread the incoming props onto the anchor element, otherwise the menu cannot focus it.

## 88: What does a Base UI Tabs.Indicator do?

`Tabs.Indicator` is a moving element that marks the active tab. You place it inside `Tabs.List` and style it with your own CSS, and it follows the active tab as the selection changes. Check the Tabs API reference for the position values it exposes before you rely on them.

## 89: How do Tabs choose the active panel?

Each `Tabs.Tab` has a `value`, and the `Tabs.Panel` with the same `value` is shown. The root holds the active value, and you control it with `value` and `onValueChange`, or start it with `defaultValue`.

## 90: What is a Radio Group in Base UI?

A `RadioGroup` contains `Radio.Root` items and manages one selected value. Arrow keys move the selection between radios, and only one radio is in the tab order at a time. Use it for a single choice among a small set of options.

## 91: How do you make a Slider with a range?

Pass an array to `value` or `defaultValue` for a range slider, with one number for each thumb. The `onValueChange` callback then receives an array. Use `min`, `max` and `step` to limit the values.

## 92: What is the NumberField component?

`NumberField` is an input for numbers with increment and decrement buttons. Its `value` is a number or `null`, not a string, which makes it a good fit for quantities and prices. It is part of the form-style components and works with `Field` for labels and errors.

## 93: What is the OTP Field for?

`OTPField` renders a row of single-character inputs for one-time codes, such as a verification code from an SMS. Its parts are `OTPField.Root`, `OTPField.Input` and `OTPField.Separator`. Use it where users enter a short code from an SMS or an authenticator app.

## 94: What is the Password Field?

`PasswordField` is an input for passwords with a show and hide toggle. Its parts include `PasswordField.Root`, `PasswordField.Input` and `PasswordField.Toggle`, with `PasswordField.ToggleIndicator` for the icon inside the toggle.

## 95: What is the Autocomplete component?

`Autocomplete` is an input with a list of suggestions that filter as the user types. It is a building block for search boxes and tag inputs, and it handles keyboard navigation through the options. Choose it when the user types free text and can pick a suggestion.

## 96: How does Combobox differ from Select?

A `Select` picks one value from a list, and the user cannot type to find it. A `Combobox` combines an input with a filterable list, so the user types to narrow down the options. Use Select for short fixed lists and Combobox for longer lists or search.

## 97: What is the Collapsible component?

`Collapsible` shows and hides a block of content from a trigger. It has `Collapsible.Root`, `Collapsible.Trigger` and `Collapsible.Panel`, and it exposes `data-open` on the trigger and panel so you can rotate an icon or change a border.

## 98: What is the Navigation Menu?

`NavigationMenu` is a site navigation component with top-level items, links and dropdown panels. Its parts include `NavigationMenu.Root`, `NavigationMenu.List`, `NavigationMenu.Item`, `NavigationMenu.Trigger`, `NavigationMenu.Content` and `NavigationMenu.Link`. It suits the main header of a site.

## 99: What does the Drawer component provide?

`Drawer` is a panel that slides in from an edge of the screen, for example for mobile navigation or a side panel. Its parts follow the Dialog pattern, with `Drawer.Root`, `Drawer.Trigger`, `Drawer.Portal` and `Drawer.Popup`, and it adds `Drawer.SwipeArea` for swipe gestures. Use `Dialog` for centered modals.

## 100: What is the Preview Card?

`PreviewCard` shows extra information when the user hovers or focuses a link, such as a small profile or article summary. It opens after a short delay, and it is for supplementary content that the link text alone does not explain. The trigger is a link, so keyboard users can open it with focus.

# Advanced Questions (101-150)

## 101: How does Base UI position popups?

Base UI uses Floating UI (`@floating-ui/react-dom`) to calculate where a popup goes. The positioner measures the anchor, the popup and the viewport, then places the popup on the chosen side and flips or shifts it when it would overflow. It also publishes the measurements as CSS variables such as `--anchor-width` and `--available-height`, so your styles can react to the result.

## 102: Why does Base UI expose positioning as CSS variables?

Exposing measurements as variables keeps the layout decisions in CSS. A menu can set `max-height: var(--available-height)` and a select list can match `width: var(--anchor-width)` without any JavaScript in your component. Styles update on each reposition without you writing a listener for it.

## 103: How does Base UI manage focus in a modal Dialog?

A modal dialog traps focus inside the popup, so Tab and Shift+Tab cycle through its focusable elements. Base UI places focus guards at the edges of the portal, and the changelog shows that they fall back correctly when the next or previous focusable element is missing. Focus moves to the popup when it opens.

## 104: Where does focus go when a Dialog closes?

When the dialog closes, Base UI returns focus to the element that opened it, which is normally the trigger. Base UI skips return targets that are hidden, including targets inside a popup that is kept mounted with `keepMounted` but currently closed. This matters for keyboard and screen reader users, who would otherwise lose their place.

## 105: What is a non-modal dialog and when do you use it?

A non-modal dialog does not trap focus and does not block the page behind it. Set `modal={false}` on `Dialog.Root`. You use it for a panel that lets the user keep working in the page, such as a help panel or a floating editor. A non-modal dialog can still stay open when focus moves outside it, which you control with `disablePointerDismissal` on `Dialog.Root`. That prop also prevents closing on outside presses.

## 106: How do outside presses work?

Base UI listens for presses outside a popup and closes the popup when that happens. The changelog notes a fix that ignores outside presses which were stopped before they reached their target. That fix prevents a click on a nested control, such as a button inside a menu, from closing the menu by accident.

## 107: How do events from a portal reach React parents?

React events follow the React component tree, not the DOM tree. A popup rendered in a `Portal` therefore sends its events up to the component that rendered the portal. Base UI fixed a case where a portaled popup's event reached the same React ancestor twice, so handlers ran twice. Use the React tree to reason about events in portals.

## 108: What is event.preventBaseUIHandler()?

It is a method on the event that Base UI passes to handlers. When you pass a `render` element with its own click handler, that handler runs first, and calling `event.preventBaseUIHandler()` skips the Base UI handler that runs after it. Use it to replace one built-in behavior while the rest of the component keeps working.

## 109: How do refs work when you use the render prop?

When you pass an element to `render`, Base UI keeps every ref it needs. Both the part's ref and the element's own ref point to the same DOM node. The `mergeProps` helper behaves differently, because it keeps only the rightmost ref. Use `render` when you need the element's ref and Base UI's ref at the same time.

## 110: What does mergeProps keep when two props have the same name?

Class names are joined, and both click handlers run, with the render element's handler first. Style objects merge, with the element's values winning. For other props such as `id` or `title`, the rightmost value wins. Refs are the exception, since only the rightmost one is kept.

## 111: Which React versions does Base UI 1.10.0 support?

The peer dependency range lists `react` and `react-dom` at version 17, 18 and 19. The `@types/react` peer dependency is optional and covers the same major versions. Check the package's `peerDependencies` before you upgrade an older React app.

## 112: Why are some peer dependencies optional?

Packages such as `date-fns` and `@date-fns/tz` are optional peer dependencies. You install them only when you use the features that need them. Base UI does not force them into projects that never use those features, which keeps the install small.

## 113: How does Base UI keep bundle size small?

The package is marked with `sideEffects: false`, and every component family has its own subpath export such as `@base-ui/react/dialog`. Bundlers can remove the families you do not import. Import from the subpath instead of a barrel file when you care about size, and check the result with your bundler's analysis tool.

## 114: Does Base UI add styles to your bundle?

No. Base UI ships logic and ARIA wiring only, so the styling cost is entirely yours. This keeps the library small and lets you design the visual result, but it also means you own the focus styles, hover states and motion. Give each interactive part a visible focus style, since Base UI does not ship a focus ring.

## 115: How does Base UI link a Dialog's title and description to the popup?

The `Dialog.Title` and `Dialog.Description` parts register their rendered ids with the popup. Base UI then sets `aria-labelledby` and `aria-describedby` on the popup for you. The changelog notes that these ids are now registered from the rendered element, so a custom `id` on the title still works.

## 116: When should you use AlertDialog instead of Dialog?

Use `AlertDialog` for a confirmation that needs an answer before the user can continue, such as deleting data or leaving with unsaved changes. A regular `Dialog` is for general content, such as forms or detail views. Choosing the correct component tells assistive technology how serious the interruption is.

## 117: How does Base UI's Form work with server actions?

`Form` accepts an `action` prop that works with Server Functions and React's `useActionState`. You send the form data to the server, and the server returns errors as an object keyed by field name. You pass those errors to the `errors` prop, so the messages appear next to the right fields after the server responds.

## 118: How does Base UI's Form differ from native validation?

Native validation runs in the browser when the form submits, and it only checks constraint attributes. Base UI wraps the native checks and adds `validate` functions, validation modes and server errors in the same `Field` model.

## 119: What does Field.Root's validationMode change for accessibility?

The mode decides when an error message appears. `onBlur` avoids announcing an error while the user is still typing, which suits most forms. `onChange` gives instant feedback, which helps people fix mistakes sooner, but it can be noisy for screen reader users if messages change constantly. Choose the mode with the users' needs in mind.

## 120: How do you make a Base UI animation respect reduced motion?

Base UI does not turn off transitions for you, so put your transition and keyframe rules inside a `@media (prefers-reduced-motion: no-preference)` block, or set the duration to zero in the reduced motion case. Keep the state change itself, such as the popup becoming visible, so the interface still responds.

```css
.Popup {
  opacity: 1;
}

@media (prefers-reduced-motion: no-preference) {
  .Popup {
    transition: opacity 150ms;
  }
}
```

## 121: Which CSS properties should you animate in a Base UI popup?

Animate `transform` and `opacity`, since browsers can run those on the compositor without a layout pass. Animating `height`, `top` or `width` forces layout on every frame and can make popups stutter. The Base UI examples use `opacity` and `transform: scale()` for this reason.

## 122: What is the risk of switching a component between controlled and uncontrolled?

A component that starts with `value` undefined and then receives a defined value changes mode. React warns about this, and the displayed value can jump. Keep the prop controlled from the first render by initializing your state with `null` or an empty value, or stay uncontrolled with `defaultValue`.

## 123: How do you migrate from @base-ui-components/react to @base-ui/react?

Change the package name in `package.json` and update every import path, for example from `@base-ui-components/react/dialog` to `@base-ui/react/dialog`. The component names and props follow the same pattern, so most code only needs the import change. Run the type checker afterward to catch any import you missed.

## 124: What changes when you migrate from Radix UI to Base UI?

Base UI replaces `asChild` with `render`, and it uses `data-open` and `data-closed` where Radix uses `data-state`. Part names are similar, so `Dialog.Trigger`, `Dialog.Title`, `Dialog.Description` and `Dialog.Close` keep their names. `Dialog.Overlay` becomes `Dialog.Backdrop` and `Dialog.Content` becomes `Dialog.Popup`.

## 125: How do you migrate a Radix Popover to Base UI?

Rename `Popover.Content` to `Popover.Popup`, and wrap it in `Popover.Positioner`, which takes the placement props that Radix puts on Content. Confirm the prop names in the Popover API reference. Replace `asChild` on the trigger with `render`. Change styles that select `[data-state="open"]` to `[data-open]`, and check any custom animations, since the closing phase works differently.

```tsx
// Radix
<Popover.Content side="bottom" align="start" />

// Base UI
<Popover.Positioner side="bottom" align="start">
  <Popover.Popup />
</Popover.Positioner>
```

## 126: How would you build a design system on top of Base UI?

Start with a small set of wrapper components, one per Base UI family, such as `Button`, `Dialog` and `Select`. Each wrapper applies your design tokens through CSS variables and classes, and it exposes only the props your team needs. Put the wrappers in one package, so product code uses your components and never imports Base UI directly.

## 127: How do design tokens connect to Base UI styles?

Define tokens as CSS custom properties on `:root`, such as `--color-surface` and `--radius-md`. Your part classes read those tokens with `var()`. Base UI's own variables, such as `--available-height`, sit alongside your tokens, so you do not need to pass theme values through React props.

## 128: How would you support dark mode with Base UI?

Set the theme with a class or a data attribute on the `html` element, and let your token values change under that selector. Base UI parts do not need to know about the theme, because they only read your CSS. Keep the component markup the same for both themes.

## 129: How do you share one popup across many triggers?

Create one handle with `createHandle`, and render one `Root` and `Popup` that listens to it. Each trigger passes the same handle and its own `payload`. This pattern keeps a single dialog in the DOM and avoids mounting many copies.

## 130: When should you use a detached trigger instead of a nested trigger?

Use a detached trigger when the button and the popup live in different parts of the tree, such as a toolbar that opens a dialog defined in a page footer. Use a nested trigger when they are close together, because the nested form is simpler to read. The handle adds indirection, so use it only when the separation is real.

## 131: How would you build a command palette-style search with Base UI?

Use `Dialog` for the modal shell and an `Autocomplete` or `Combobox` for the search input and result list. Open the dialog from a keyboard shortcut with a detached trigger, or by calling the handle's `setOpen` action from a global listener. Keep the results list in a `List` so arrow keys move the highlight.

## 132: How do you handle a long list in a Select or Combobox?

Filter the items on the server or in memory before rendering, and keep the number of rendered items small. If the list is very long, consider virtualizing it with a library such as `react-window`, and keep Base UI's item parts as the rendered rows. Measure the result, because Base UI does not virtualize for you.

## 133: How do you keep many tooltips fast?

Wrap them in one `Tooltip.Provider` so they share timing and do not each set up their own delays. Keep the tooltip content light, and avoid rendering a heavy popup until it opens. The popup content mounts when the tooltip opens, so the cost is paid only on demand.

## 134: How would you test keyboard behavior of a Menu?

Use a user-event library to press `ArrowDown`, `ArrowUp`, `Enter` and `Escape` on the focused trigger and check which item carries the `data-highlighted` attribute or the focus. Base UI handles the key map, so your tests check the integration, not every key. Add one browser test in Playwright for the real focus behavior.

## 135: How would you audit a Base UI dialog for accessibility?

Check that the popup has an accessible name from `Dialog.Title`, that focus starts inside the popup, and that Escape closes it and returns focus to the trigger. Confirm the close button has a text label, and test with a screen reader at least once. Base UI covers the ARIA wiring, but the copy and the visual focus style are your responsibility.

## 136: Compare Base UI with Radix UI.

Both libraries are unstyled and provide accessible behavior. Radix uses `asChild` and `data-state`, and it is a long-standing set of primitives used by shadcn/ui. Base UI uses the `render` prop and separate data attributes, and it ships form components such as `Field`, `Form` and `NumberField` in the same package. Choose based on which composition model and component set fit your team.

## 137: Compare Base UI with React Aria Components.

React Aria Components, from Adobe, is a set of hook-based and component-based accessibility primitives with a strong internationalization story. Base UI is also unstyled, but its API is organized around compound parts with a `render` prop and data attributes. Choose React Aria when you need deep localization and low-level interaction hooks, and Base UI when you want ready-made compound parts.

## 138: Compare Base UI with Headless UI.

Headless UI is from the Tailwind Labs team and is also unstyled, with a focus on Tailwind workflows. Base UI has a broader set of components, including `Field`, `Form`, `Toast`, `Drawer` and `NavigationMenu`, and it documents its data attributes and CSS variables. Choose Headless UI for a small set of Tailwind-first components and Base UI for a wider component set.

## 139: Why is Base UI a good base for shadcn/ui-style components?

Base UI's compound parts map to the structure of most design system components, such as a `Dialog` with a `Trigger`, `Popup` and `Close`. Its `render` prop lets you swap the element without losing behavior, and its data attributes let you write styles with Tailwind variants. Many teams copy the same structure from shadcn/ui and replace the underlying primitives with Base UI.

## 140: What are the trade-offs of using Base UI with Tailwind?

Tailwind's data variants read Base UI's data attributes directly, so you avoid writing a state class for each part. The cost is a longer `className` string on each part, which you can move into a wrapper component. Keep the variant list in one file so the styles stay consistent.

## 141: How do you handle a Base UI popup inside a scrollable container?

Portal the popup to `document.body` with `Dialog.Portal` or the matching portal part, so it is not clipped by `overflow: hidden`. Positioning still uses the anchor, so the popup follows the trigger when the container scrolls. Use `--available-height` to limit the popup height in the viewport.

## 142: How do you handle a Base UI component inside a third-party modal?

Two focus traps can compete, so a popup opened inside another modal may send Tab focus to the wrong place. Test the combination with keyboard navigation, and check that Escape closes the inner popup first and returns focus to its trigger.

## 143: What is keepMounted used for?

`keepMounted` on a `Portal` keeps the popup's DOM in place when it is closed, which the animation guide uses for kept-mounted animations. The cost is extra DOM nodes for each popup, so use it when the closed state must stay rendered. Without it, the popup unmounts after the closing phase ends.

## 144: How would you build a multi-step wizard with Base UI?

Use `Tabs` for the step indicator, with `Tabs.Panel` for each step and a shared state object for the answers. Keep the values in your own state and pass them into each step's `Field` inputs. Validate each step with `Field.Root` before you switch the active tab.

## 145: How do you show a loading state on a Base UI submit button?

Keep the `Form` in control of the submit state with `useActionState` or your own `isSubmitting` flag. Set `disabled` on the button while the request runs, so `data-disabled` is applied and styles update. Show a progress indicator inside the button with a `Progress` part or a spinner.

## 146: How do you prevent double submits with a Form?

Disable the submit button while the submit handler runs, and ignore a second `onFormSubmit` call in your handler if a request is already pending. Track the pending state in React state, and read it in the handler before you start the request.

## 147: What is a good way to organize Base UI code in a large repo?

Put one wrapper file per component family in a `ui` folder, and export the wrappers from a single index. Keep the styles next to the wrappers, and keep each handle in the module that owns the popup. This layout makes it easy to find where a dialog is defined and where it is opened.

## 148: What would you check before upgrading Base UI to a new minor version?

Read the changelog for the versions between your current release and the target, and search it for the components you use. Run your Playwright and unit tests, and check the focus and keyboard behavior of popups, since many fixes affect those. Keep the upgrade in its own pull request, so a regression is easy to revert.

## 149: What are the main risks of using an unstyled library in production?

The main risks are visual inconsistency and missing focus or motion states, because you own all of that styling. Base UI's behavior is tested, but a custom style can hide focus or break a closing animation. Mitigate the risk with a wrapper layer, a small visual test suite and a review of the keyboard flow for each new component.

## 150: When would you choose not to use Base UI?

Choose a styled library such as Material UI, Mantine or Chakra UI when you want a complete visual design quickly and do not plan to customize it much. Choose a copy-paste approach like shadcn/ui when you want the source in your repo. Base UI fits best when you have a design system and need unstyled, accessible parts with full control over the markup.
