# shadcn/ui and Radix Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about shadcn/ui and Radix UI: 50 easy, 50 moderate and 50 advanced. The answers target the shadcn CLI v4 (run with `npx shadcn@latest`) and the unified `radix-ui` package for Radix Primitives. Styling examples use Tailwind CSS v4 and the code uses React function components.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is shadcn/ui?](#1-what-is-shadcnui)
- [2: How is shadcn/ui different from Material UI or Chakra UI?](#2-how-is-shadcnui-different-from-material-ui-or-chakra-ui)
- [3: What is Radix UI?](#3-what-is-radix-ui)
- [4: What does "unstyled" or "headless" mean for a UI component?](#4-what-does-unstyled-or-headless-mean-for-a-ui-component)
- [5: How does shadcn/ui relate to Radix UI?](#5-how-does-shadcnui-relate-to-radix-ui)
- [6: How do you start a new project with shadcn/ui?](#6-how-do-you-start-a-new-project-with-shadcnui)
- [7: How do you add a component such as a button?](#7-how-do-you-add-a-component-such-as-a-button)
- [8: Where does shadcn/ui put the component files?](#8-where-does-shadcnui-put-the-component-files)
- [9: What is the components.json file?](#9-what-is-the-componentsjson-file)
- [10: What does the cn helper do?](#10-what-does-the-cn-helper-do)
- [11: Why do shadcn/ui components accept a className prop?](#11-why-do-shadcnui-components-accept-a-classname-prop)
- [12: What CSS framework does shadcn/ui use?](#12-what-css-framework-does-shadcnui-use)
- [13: What are the theme variables in shadcn/ui?](#13-what-are-the-theme-variables-in-shadcnui)
- [14: How does dark mode work in shadcn/ui?](#14-how-does-dark-mode-work-in-shadcnui)
- [15: What is the Radix UI package you install today?](#15-what-is-the-radix-ui-package-you-install-today)
- [16: What were the older Radix packages?](#16-what-were-the-older-radix-packages)
- [17: How do you import a Radix primitive with the unified package?](#17-how-do-you-import-a-radix-primitive-with-the-unified-package)
- [18: What is a Dialog in Radix UI?](#18-what-is-a-dialog-in-radix-ui)
- [19: What does the Portal part do?](#19-what-does-the-portal-part-do)
- [20: Why does Dialog need a Title?](#20-why-does-dialog-need-a-title)
- [21: What is the Description part for?](#21-what-is-the-description-part-for)
- [22: What does the asChild prop do?](#22-what-does-the-aschild-prop-do)
- [23: How does asChild work with the shadcn Button?](#23-how-does-aschild-work-with-the-shadcn-button)
- [24: What is the Slot component?](#24-what-is-the-slot-component)
- [25: What is a data-state attribute?](#25-what-is-a-data-state-attribute)
- [26: How do you style an open Radix component with Tailwind?](#26-how-do-you-style-an-open-radix-component-with-tailwind)
- [27: What does Radix do for accessibility?](#27-what-does-radix-do-for-accessibility)
- [28: What is a controlled Radix component?](#28-what-is-a-controlled-radix-component)
- [29: What is defaultOpen used for?](#29-what-is-defaultopen-used-for)
- [30: What is the Popover component?](#30-what-is-the-popover-component)
- [31: What is a DropdownMenu?](#31-what-is-a-dropdownmenu)
- [32: What does the Tooltip component need in the tree?](#32-what-does-the-tooltip-component-need-in-the-tree)
- [33: What is the Select component?](#33-what-is-the-select-component)
- [34: Can a Radix Select item have an empty string as its value?](#34-can-a-radix-select-item-have-an-empty-string-as-its-value)
- [35: What is the Sheet component?](#35-what-is-the-sheet-component)
- [36: What is the difference between Dialog and AlertDialog?](#36-what-is-the-difference-between-dialog-and-alertdialog)
- [37: What does the Checkbox component return as its checked state?](#37-what-does-the-checkbox-component-return-as-its-checked-state)
- [38: What is the Switch component?](#38-what-is-the-switch-component)
- [39: What is the Label component for?](#39-what-is-the-label-component-for)
- [40: What is the Tabs component?](#40-what-is-the-tabs-component)
- [41: What does the Accordion type prop control?](#41-what-does-the-accordion-type-prop-control)
- [42: What is the Avatar component?](#42-what-is-the-avatar-component)
- [43: What is the Separator component?](#43-what-is-the-separator-component)
- [44: What does the Toast component look like in shadcn/ui today?](#44-what-does-the-toast-component-look-like-in-shadcnui-today)
- [45: How do you update a component that was added earlier?](#45-how-do-you-update-a-component-that-was-added-earlier)
- [46: What does the --dry-run flag do?](#46-what-does-the---dry-run-flag-do)
- [47: What is the Radix Themes package?](#47-what-is-the-radix-themes-package)
- [48: Does shadcn/ui need a specific framework?](#48-does-shadcnui-need-a-specific-framework)
- [49: Is shadcn/ui a runtime dependency of my app?](#49-is-shadcnui-a-runtime-dependency-of-my-app)
- [50: What is class-variance-authority used for in shadcn/ui?](#50-what-is-class-variance-authority-used-for-in-shadcnui)

### Moderate Questions (51-100)

- [51: How do you set up shadcn/ui in a Vite project with Tailwind v4?](#51-how-do-you-set-up-shadcnui-in-a-vite-project-with-tailwind-v4)
- [52: What does the tailwind section of components.json control?](#52-what-does-the-tailwind-section-of-componentsjson-control)
- [53: What is the difference between the radix and base-ui options in init?](#53-what-is-the-difference-between-the-radix-and-base-ui-options-in-init)
- [54: How do you migrate an existing project to the unified radix-ui package?](#54-how-do-you-migrate-an-existing-project-to-the-unified-radix-ui-package)
- [55: Why would a team move to the unified radix-ui package?](#55-why-would-a-team-move-to-the-unified-radix-ui-package)
- [56: How do you compose a shadcn Card with header, content and footer?](#56-how-do-you-compose-a-shadcn-card-with-header-content-and-footer)
- [57: How do you build a form with shadcn/ui?](#57-how-do-you-build-a-form-with-shadcnui)
- [58: Why does shadcn/ui use React Hook Form for forms?](#58-why-does-shadcnui-use-react-hook-form-for-forms)
- [59: How do you render a Dialog that is controlled from a parent component?](#59-how-do-you-render-a-dialog-that-is-controlled-from-a-parent-component)
- [60: How do you handle a click on a DropdownMenu item that should not close the menu?](#60-how-do-you-handle-a-click-on-a-dropdownmenu-item-that-should-not-close-the-menu)
- [61: What is the difference between onSelect and onClick on a Radix menu item?](#61-what-is-the-difference-between-onselect-and-onclick-on-a-radix-menu-item)
- [62: How do you open a Dialog from a DropdownMenu item?](#62-how-do-you-open-a-dialog-from-a-dropdownmenu-item)
- [63: What is a Radix Portal used for in a Select or Popover?](#63-what-is-a-radix-portal-used-for-in-a-select-or-popover)
- [64: How do you control the position of a Popover?](#64-how-do-you-control-the-position-of-a-popover)
- [65: What is collision detection in Radix positioning?](#65-what-is-collision-detection-in-radix-positioning)
- [66: How do you use a Tooltip on a disabled button?](#66-how-do-you-use-a-tooltip-on-a-disabled-button)
- [67: How do you make a Select controlled and reset it?](#67-how-do-you-make-a-select-controlled-and-reset-it)
- [68: How do you build a multi-select with shadcn/ui?](#68-how-do-you-build-a-multi-select-with-shadcnui)
- [69: What is the Command component?](#69-what-is-the-command-component)
- [70: How do you build a combobox with shadcn/ui?](#70-how-do-you-build-a-combobox-with-shadcnui)
- [71: What does the Sheet side prop do?](#71-what-does-the-sheet-side-prop-do)
- [72: How do you use Sheet for a mobile navigation menu?](#72-how-do-you-use-sheet-for-a-mobile-navigation-menu)
- [73: How do you style the overlay of a Dialog?](#73-how-do-you-style-the-overlay-of-a-dialog)
- [74: How are enter and exit animations done in shadcn/ui?](#74-how-are-enter-and-exit-animations-done-in-shadcnui)
- [75: What is Radix Presence?](#75-what-is-radix-presence)
- [76: How do you add a keyboard shortcut to close a Dialog?](#76-how-do-you-add-a-keyboard-shortcut-to-close-a-dialog)
- [77: How do you show a loading state inside a shadcn Button?](#77-how-do-you-show-a-loading-state-inside-a-shadcn-button)
- [78: What icon library does shadcn/ui use by default?](#78-what-icon-library-does-shadcnui-use-by-default)
- [79: How do you make a theme switcher for light and dark mode?](#79-how-do-you-make-a-theme-switcher-for-light-and-dark-mode)
- [80: How do you add a custom color to the shadcn theme?](#80-how-do-you-add-a-custom-color-to-the-shadcn-theme)
- [81: Why do shadcn/ui colors use oklch values?](#81-why-do-shadcnui-colors-use-oklch-values)
- [82: How do you change the border radius for the whole design?](#82-how-do-you-change-the-border-radius-for-the-whole-design)
- [83: What is the Input component and how is it styled?](#83-what-is-the-input-component-and-how-is-it-styled)
- [84: How do you show an error state on an Input?](#84-how-do-you-show-an-error-state-on-an-input)
- [85: How do you make a Calendar or date picker with shadcn/ui?](#85-how-do-you-make-a-calendar-or-date-picker-with-shadcnui)
- [86: What is the Table component in shadcn/ui?](#86-what-is-the-table-component-in-shadcnui)
- [87: How do you use the Data Table pattern with shadcn/ui?](#87-how-do-you-use-the-data-table-pattern-with-shadcnui)
- [88: How do you add a toast with Sonner after installing it?](#88-how-do-you-add-a-toast-with-sonner-after-installing-it)
- [89: How do you use the Sidebar component?](#89-how-do-you-use-the-sidebar-component)
- [90: What are the common causes of a Radix component not opening?](#90-what-are-the-common-causes-of-a-radix-component-not-opening)
- [91: Why does a Radix Dialog inside another Dialog close unexpectedly?](#91-why-does-a-radix-dialog-inside-another-dialog-close-unexpectedly)
- [92: How do you put a Dialog in a Server Component project?](#92-how-do-you-put-a-dialog-in-a-server-component-project)
- [93: Which shadcn/ui components need "use client" in a Next.js App Router project?](#93-which-shadcnui-components-need-use-client-in-a-nextjs-app-router-project)
- [94: How do you avoid hydration mismatches with Radix components in Next.js?](#94-how-do-you-avoid-hydration-mismatches-with-radix-components-in-nextjs)
- [95: How do you render a Radix Select with a value that comes from a server?](#95-how-do-you-render-a-radix-select-with-a-value-that-comes-from-a-server)
- [96: How do you test a shadcn/ui Dialog with Testing Library?](#96-how-do-you-test-a-shadcnui-dialog-with-testing-library)
- [97: Why do Radix components sometimes need pointer events set in tests?](#97-why-do-radix-components-sometimes-need-pointer-events-set-in-tests)
- [98: How do you use a Radix Slider?](#98-how-do-you-use-a-radix-slider)
- [99: What is the Toggle and ToggleGroup component?](#99-what-is-the-toggle-and-togglegroup-component)
- [100: What should you check before you copy a shadcn component into a project that already has a custom version?](#100-what-should-you-check-before-you-copy-a-shadcn-component-into-a-project-that-already-has-a-custom-version)

### Advanced Questions (101-150)

- [101: How does the shadcn CLI copy components, and what is the registry?](#101-how-does-the-shadcn-cli-copy-components-and-what-is-the-registry)
- [102: What is the difference between the registry item types?](#102-what-is-the-difference-between-the-registry-item-types)
- [103: How would you host a private component registry for your company?](#103-how-would-you-host-a-private-component-registry-for-your-company)
- [104: How do you keep a copied component in sync with upstream changes?](#104-how-do-you-keep-a-copied-component-in-sync-with-upstream-changes)
- [105: What trade-off does copy-into-your-repo create?](#105-what-trade-off-does-copy-into-your-repo-create)
- [106: How does Radix manage focus when a Dialog opens and closes?](#106-how-does-radix-manage-focus-when-a-dialog-opens-and-closes)
- [107: How would you customize where focus goes when a Dialog opens?](#107-how-would-you-customize-where-focus-goes-when-a-dialog-opens)
- [108: How does Radix implement the DismissableLayer?](#108-how-does-radix-implement-the-dismissablelayer)
- [109: How do you prevent a Dialog from closing on an outside click?](#109-how-do-you-prevent-a-dialog-from-closing-on-an-outside-click)
- [110: How do you handle a Radix component inside an iframe or shadow DOM?](#110-how-do-you-handle-a-radix-component-inside-an-iframe-or-shadow-dom)
- [111: What does the Presence component do for exit animations?](#111-what-does-the-presence-component-do-for-exit-animations)
- [112: How does a Radix Slot merge props with its child?](#112-how-does-a-radix-slot-merge-props-with-its-child)
- [113: What must a custom component do to work with asChild?](#113-what-must-a-custom-component-do-to-work-with-aschild)
- [114: What is the purpose of a Radix Collection?](#114-what-is-the-purpose-of-a-radix-collection)
- [115: How does typeahead work in a Radix Select or Menu?](#115-how-does-typeahead-work-in-a-radix-select-or-menu)
- [116: How do you make a Radix Select work with a large list of options?](#116-how-do-you-make-a-radix-select-work-with-a-large-list-of-options)
- [117: How do you make a shadcn form field accessible to screen readers?](#117-how-do-you-make-a-shadcn-form-field-accessible-to-screen-readers)
- [118: What is the purpose of the sr-only class?](#118-what-is-the-purpose-of-the-sr-only-class)
- [119: How do you test a Radix Dialog's focus behavior?](#119-how-do-you-test-a-radix-dialogs-focus-behavior)
- [120: How do you test a shadcn Select with user-event?](#120-how-do-you-test-a-shadcn-select-with-user-event)
- [121: How does the Tooltip provider timing affect a whole app?](#121-how-does-the-tooltip-provider-timing-affect-a-whole-app)
- [122: How do you handle server rendering of Radix components with preloaded state?](#122-how-do-you-handle-server-rendering-of-radix-components-with-preloaded-state)
- [123: What is the impact of React Server Components on shadcn/ui?](#123-what-is-the-impact-of-react-server-components-on-shadcnui)
- [124: How do you reduce the JavaScript size of a page that uses many Radix components?](#124-how-do-you-reduce-the-javascript-size-of-a-page-that-uses-many-radix-components)
- [125: How do you handle theming for portaled content that is outside the theme root?](#125-how-do-you-handle-theming-for-portaled-content-that-is-outside-the-theme-root)
- [126: What is the role of the Tailwind @custom-variant directive in dark mode?](#126-what-is-the-role-of-the-tailwind-custom-variant-directive-in-dark-mode)
- [127: How does the shadcn theme use CSS variables with @theme inline?](#127-how-does-the-shadcn-theme-use-css-variables-with-theme-inline)
- [128: Why can changing a theme variable not update a class in some cases?](#128-why-can-changing-a-theme-variable-not-update-a-class-in-some-cases)
- [129: How do you add a new variant to the shadcn Button?](#129-how-do-you-add-a-new-variant-to-the-shadcn-button)
- [130: How do you handle a component that needs both variant props and asChild?](#130-how-do-you-handle-a-component-that-needs-both-variant-props-and-aschild)
- [131: How do you make a Radix Dialog animate its size with height changes?](#131-how-do-you-make-a-radix-dialog-animate-its-size-with-height-changes)
- [132: How do you build a Command Palette with shadcn/ui?](#132-how-do-you-build-a-command-palette-with-shadcnui)
- [133: How do you handle keyboard shortcuts that should not fire inside an input?](#133-how-do-you-handle-keyboard-shortcuts-that-should-not-fire-inside-an-input)
- [134: How do you implement a multi-step Dialog wizard with Radix?](#134-how-do-you-implement-a-multi-step-dialog-wizard-with-radix)
- [135: What are the security considerations for rendering user content in shadcn components?](#135-what-are-the-security-considerations-for-rendering-user-content-in-shadcn-components)
- [136: How do you handle a Radix Popover in a list with many rows?](#136-how-do-you-handle-a-radix-popover-in-a-list-with-many-rows)
- [137: How does Radix handle the scroll lock when a Dialog opens?](#137-how-does-radix-handle-the-scroll-lock-when-a-dialog-opens)
- [138: What is the role of the Select value when the list changes?](#138-what-is-the-role-of-the-select-value-when-the-list-changes)
- [139: How do you handle the default and controlled modes in one component?](#139-how-do-you-handle-the-default-and-controlled-modes-in-one-component)
- [140: How do you migrate a project from Radix Themes to shadcn/ui?](#140-how-do-you-migrate-a-project-from-radix-themes-to-shadcnui)
- [141: How does the Radix Tabs component handle activation mode?](#141-how-does-the-radix-tabs-component-handle-activation-mode)
- [142: How do you design a Tabs component whose panels load data?](#142-how-do-you-design-a-tabs-component-whose-panels-load-data)
- [143: How do you style Radix components when the library renders into a different document?](#143-how-do-you-style-radix-components-when-the-library-renders-into-a-different-document)
- [144: What causes the "Maximum update depth exceeded" error with Radix refs?](#144-what-causes-the-maximum-update-depth-exceeded-error-with-radix-refs)
- [145: How do you handle a Select inside a Dialog that closes too early?](#145-how-do-you-handle-a-select-inside-a-dialog-that-closes-too-early)
- [146: How would you audit a shadcn/ui project for accessibility?](#146-how-would-you-audit-a-shadcnui-project-for-accessibility)
- [147: How do you handle a shadcn/ui version upgrade across breaking changes?](#147-how-do-you-handle-a-shadcnui-version-upgrade-across-breaking-changes)
- [148: How would you decide between a Radix primitive and a full component library?](#148-how-would-you-decide-between-a-radix-primitive-and-a-full-component-library)
- [149: How do you design an accessible custom Select from scratch versus using Radix?](#149-how-do-you-design-an-accessible-custom-select-from-scratch-versus-using-radix)
- [150: How would you explain the shadcn/ui and Radix stack in a system design review?](#150-how-would-you-explain-the-shadcnui-and-radix-stack-in-a-system-design-review)

---

# Easy Questions (1-50)

## 1: What is shadcn/ui?

shadcn/ui is a collection of ready-made React components that you style with Tailwind CSS. Unlike most component libraries, you do not install it as a package and import components from it. The CLI copies the component source code into your project, usually under `components/ui`, so you own the code and can change it freely.

## 2: How is shadcn/ui different from Material UI or Chakra UI?

Material UI and Chakra UI ship their components inside an npm package, and you customize them through a theme or props. shadcn/ui gives you the component files themselves. You edit those files directly, so there is no hidden library code to override and no version of the package that changes your markup under you.

## 3: What is Radix UI?

Radix UI is a set of unstyled React components, often called primitives, that handle behavior and accessibility. Examples include dialogs, dropdown menus, popovers, tabs and checkboxes. Radix takes care of keyboard handling, focus management, ARIA attributes and open or close state, while you decide how everything looks.

## 4: What does "unstyled" or "headless" mean for a UI component?

A headless component gives you the logic and the correct HTML structure but no visual styling. Radix renders elements with data attributes and ARIA roles, and you add your own classes. This lets you match any design system without fighting default styles.

## 5: How does shadcn/ui relate to Radix UI?

Most shadcn/ui components are built on top of Radix Primitives. For example, the Dialog component wraps Radix Dialog and adds Tailwind classes for the overlay, the content box and the close button. shadcn/ui supplies the look, and Radix supplies the behavior.

## 6: How do you start a new project with shadcn/ui?

For an existing project, run the init command from the project root. The CLI asks a few questions about the style, base color and CSS file location, then writes a `components.json` file and sets up the theme variables.

```bash
npx shadcn@latest init
```

For a brand new app, the CLI can also scaffold one with a template, for example `npx shadcn@latest init -t next`.

## 7: How do you add a component such as a button?

Use the `add` command with the component name. The CLI downloads the source, writes it into your components folder and installs any npm packages the component needs.

```bash
npx shadcn@latest add button
```

You can add several components at once by listing them after `add`, for example `npx shadcn@latest add button dialog card`.

## 8: Where does shadcn/ui put the component files?

By default the files go into `components/ui`, and the path comes from the `aliases` section of `components.json`. Once added, the file is ordinary project code. You import it with the alias, for example `import { Button } from "@/components/ui/button"`.

## 9: What is the components.json file?

`components.json` is the configuration file the shadcn CLI reads. It stores the style, whether React Server Components are in use, the Tailwind config and CSS file paths, the base color, the icon library and the import aliases. The CLI reads it every time you run `add`, so keep it in version control.

## 10: What does the cn helper do?

The `cn` helper is a small function in `lib/utils.js` (or `lib/utils.ts`) that joins class names and merges conflicting Tailwind classes. It uses `clsx` to handle conditional classes and `tailwind-merge` to remove duplicates, so the last conflicting class wins.

```js
import { clsx } from "clsx";
import { twMerge } from "tailwind-merge";

export function cn(...inputs) {
  return twMerge(clsx(inputs));
}
```

Components call `cn` so that a `className` prop passed by the caller can override the default styles.

## 11: Why do shadcn/ui components accept a className prop?

Because the code lives in your project, the caller should be able to adjust it. Each component passes its `className` through `cn`, so a call like `<Button className="w-full">` adds the width and overrides any conflicting default class.

## 12: What CSS framework does shadcn/ui use?

shadcn/ui uses Tailwind CSS. The components are written as Tailwind utility classes, and the theme colors are stored as CSS variables such as `--primary` and `--background`. Tailwind v4 is supported, and the CLI sets it up for new projects.

## 13: What are the theme variables in shadcn/ui?

The theme is a set of CSS variables defined in your global stylesheet. Names like `--background`, `--foreground`, `--primary` and `--muted` hold the colors. Tailwind maps them to utility classes, so `bg-primary` reads the `--primary` variable. Changing a variable updates every component that uses it.

## 14: How does dark mode work in shadcn/ui?

The stylesheet defines a second set of variables under a `.dark` selector. When the `dark` class is on the `html` element, the dark values apply. A common approach is to toggle that class with a small theme provider, or to use the `next-themes` package in Next.js.

## 15: What is the Radix UI package you install today?

The current way is to install one package named `radix-ui`. It exposes every Radix Primitive as a named export, so you write `import { Dialog } from "radix-ui"` and use `Dialog.Root`, `Dialog.Trigger` and the other parts from there.

```bash
npm install radix-ui
```

## 16: What were the older Radix packages?

Before the unified package, each primitive was published separately under the `@radix-ui` scope, such as `@radix-ui/react-dialog` and `@radix-ui/react-dropdown-menu`. Those packages still work, and older shadcn/ui projects may still use them, but new code should use the `radix-ui` package.

## 17: How do you import a Radix primitive with the unified package?

Import the namespace you need from `radix-ui` and use its parts with dot notation. The example below shows a dialog.

```jsx
import { Dialog } from "radix-ui";

export function InfoDialog() {
  return (
    <Dialog.Root>
      <Dialog.Trigger>Open</Dialog.Trigger>
      <Dialog.Portal>
        <Dialog.Overlay />
        <Dialog.Content>
          <Dialog.Title>About</Dialog.Title>
          <Dialog.Close>Close</Dialog.Close>
        </Dialog.Content>
      </Dialog.Portal>
    </Dialog.Root>
  );
}
```

## 18: What is a Dialog in Radix UI?

Dialog is a modal window that sits above the page. It traps focus while it is open, closes on the Escape key, and returns focus to the trigger when it closes. Radix provides the parts `Root`, `Trigger`, `Portal`, `Overlay`, `Content`, `Title`, `Description` and `Close`.

## 19: What does the Portal part do?

`Dialog.Portal` (and the Portal in other Radix components) renders its children into a node at the end of `document.body` instead of where they are written in the React tree. This keeps overlays from being clipped by a parent with `overflow: hidden` or a stacking context.

## 20: Why does Dialog need a Title?

The `Dialog.Title` part gives the dialog an accessible name for screen readers. Radix warns in the console if a dialog has no title. If you want the title hidden visually, wrap it in a class such as `sr-only` rather than removing it.

## 21: What is the Description part for?

`Dialog.Description` gives screen readers a longer explanation of what the dialog is for. Radix connects it to the content with `aria-describedby`. If you do not need one, you can set `aria-describedby={undefined}` on `Dialog.Content` to turn off the warning.

## 22: What does the asChild prop do?

`asChild` tells a Radix part to render its behavior onto its child element instead of creating its own DOM node. Radix passes its props and event handlers to that child. This lets you use a link, a button from another library or your own component as the trigger.

```jsx
import { Dialog } from "radix-ui";
import { Button } from "@/components/ui/button";

<Dialog.Trigger asChild>
  <Button variant="outline">Open</Button>
</Dialog.Trigger>;
```

## 23: How does asChild work with the shadcn Button?

The shadcn `Button` component supports `asChild` too, so you can render a link with button styles. You wrap a link inside `Button` with `asChild`, and the button classes are applied to the `<a>` element instead of a `<button>`.

```jsx
import Link from "next/link";
import { Button } from "@/components/ui/button";

<Button asChild>
  <Link href="/docs">Read the docs</Link>
</Button>;
```

## 24: What is the Slot component?

Slot is the helper behind `asChild`. It takes the props that a parent passes and merges them into its single child element, combining class names and chaining event handlers. shadcn/ui uses it for the `asChild` prop in many components.

## 25: What is a data-state attribute?

Many Radix parts set a `data-state` attribute that reflects their current state, such as `open` or `closed` for a dialog, or `checked` and `unchecked` for a checkbox. You can style those states in CSS or with Tailwind's data variants, for example `data-[state=open]:bg-accent`.

## 26: How do you style an open Radix component with Tailwind?

Use Tailwind's `data-[state=open]:` modifier on the element. This keeps the styling based on the state Radix already tracks, so you do not need to add your own open flag to the component.

```jsx
<Button className="data-[state=open]:bg-accent">Menu</Button>
```

## 27: What does Radix do for accessibility?

Radix handles the ARIA roles and attributes, keyboard navigation, focus trapping and focus restoration, and screen reader labels. Most primitives follow the WAI-ARIA patterns for their widget type. You still need to supply accessible names, such as the dialog title or a label for a form control.

## 28: What is a controlled Radix component?

A controlled component is one where you own the state. You pass `open` and `onOpenChange` to a Dialog, and Radix calls `onOpenChange` when the user tries to open or close it. You decide whether to accept the change.

```jsx
const [open, setOpen] = useState(false);

<Dialog.Root open={open} onOpenChange={setOpen}>
  {/* parts go here */}
</Dialog.Root>;
```

## 29: What is defaultOpen used for?

`defaultOpen` sets the starting state of an uncontrolled component, such as a dialog or an accordion, without tracking it in your code. Radix manages the state after the first render. Use `open` instead when other code needs to read or change the state.

## 30: What is the Popover component?

Popover is a floating panel anchored to a trigger, such as a date picker or a small form. It uses Radix's positioning, closes on outside click and Escape, and returns focus to the trigger. The shadcn Popover wraps Radix Popover with Tailwind classes.

## 31: What is a DropdownMenu?

DropdownMenu is a menu opened from a trigger button. It supports items, checkbox items, radio groups, labels, separators and nested submenus. It handles arrow key navigation and typeahead, which is harder to build by hand.

## 32: What does the Tooltip component need in the tree?

Radix Tooltip needs a `Tooltip.Provider` higher up the tree. The provider sets shared timing, such as how long to wait before showing a tooltip. The shadcn Tooltip component includes the provider in many versions, but you should check the component source in your project.

## 33: What is the Select component?

Select is a styled dropdown for choosing one value from a list. Radix Select renders a custom listbox instead of a native `<select>`, so you have full control over its look. Use `value` and `onValueChange` to control the selected value.

## 34: Can a Radix Select item have an empty string as its value?

No. Radix Select reserves the empty string to clear the selection and show the placeholder. If you give an item `value=""`, Radix throws an error. Use a non-empty value such as `"none"` for a "no choice" option and map it to `null` in your code.

## 35: What is the Sheet component?

Sheet is a panel that slides in from an edge of the screen, such as the right side for a settings panel. shadcn/ui builds it on Radix Dialog, so it has the same focus trap, Escape handling and accessibility behavior as a modal dialog.

## 36: What is the difference between Dialog and AlertDialog?

AlertDialog is for a message that needs an answer before the user continues, such as "Delete this project?". It has a cancel action and an action button, and clicking the overlay does not close it. Use Dialog for general content that the user can dismiss freely.

## 37: What does the Checkbox component return as its checked state?

Radix Checkbox sets `checked` to `true`, `false` or `"indeterminate"`. The indeterminate value is used for a parent checkbox when only some children are selected. You receive it through `onCheckedChange`.

## 38: What is the Switch component?

Switch is an on/off toggle. Radix Switch renders with `role="switch"` and `aria-checked`, so screen readers announce it as a switch rather than a checkbox. Use `checked` and `onCheckedChange` to control it.

## 39: What is the Label component for?

The Label component renders a `<label>` element for a form control. It is linked to the control with `htmlFor` or by nesting. The Radix version also stops double-clicking the label from selecting text, which is a small UX detail that often gets missed.

## 40: What is the Tabs component?

Tabs shows one panel at a time from a set of panels, switched by a tab list. Radix Tabs provides `Tabs.Root`, `Tabs.List`, `Tabs.Trigger` and `Tabs.Content`. It supports arrow keys to move between triggers and connects each trigger to its panel with ARIA attributes.

## 41: What does the Accordion type prop control?

The `type` prop is either `"single"` or `"multiple"`. With `single`, opening one item closes the others. With `multiple`, several items can be open at once. Radix requires you to set this prop, and it changes the value type to a string or an array of strings.

## 42: What is the Avatar component?

Avatar shows a user image with a fallback when the image is missing or still loading. It has `Avatar.Image` and `Avatar.Fallback` parts. The fallback appears only when the image fails to load, so you do not need to check for an error yourself.

## 43: What is the Separator component?

Separator is a thin line that divides content. Radix Separator sets the correct ARIA role, either `separator` or `none` depending on whether it has meaning for the page. You can set `orientation` to `horizontal` or `vertical`.

## 44: What does the Toast component look like in shadcn/ui today?

The older shadcn/ui toast component is deprecated. The current recommendation is to use Sonner, which is installed with `npx shadcn@latest add sonner`. You then render a `<Toaster />` once in the layout and call `toast()` from anywhere.

## 45: How do you update a component that was added earlier?

Run the `add` command again with the component name, and the CLI asks whether to overwrite the local file. To see what changed in the registry before you decide, use `npx shadcn@latest add button --diff`. Because the code is yours, check for local edits before you overwrite.

## 46: What does the --dry-run flag do?

`--dry-run` shows the files the `add` command would create or change without writing anything to disk. It is useful in a code review or when you want to see the npm packages a component will install before you commit to it.

## 47: What is the Radix Themes package?

Radix Themes is a separate package, `@radix-ui/themes`, that provides a full set of styled components and a theme system. It is different from the unstyled Radix Primitives. shadcn/ui does not use Radix Themes, so the two are not interchangeable in a shadcn project.

## 48: Does shadcn/ui need a specific framework?

No. shadcn/ui is React code, so it works in React apps built with Next.js, Vite, React Router, TanStack Start, Astro and others. The CLI has templates for several of these. The components themselves do not depend on a specific router.

## 49: Is shadcn/ui a runtime dependency of my app?

Not in the usual sense. The CLI is a build-time tool that copies files and adds npm dependencies such as `radix-ui`, `class-variance-authority` and `clsx`. Your app depends on those packages, not on a shadcn package that has to be imported at runtime.

## 50: What is class-variance-authority used for in shadcn/ui?

class-variance-authority, usually called cva, builds class strings from a set of variants, such as `variant` and `size`. shadcn/ui uses it in components like Button, so `<Button variant="destructive" size="sm">` maps to a fixed set of Tailwind classes.

```js
import { cva } from "class-variance-authority";

const buttonVariants = cva("inline-flex items-center rounded-md", {
  variants: {
    variant: {
      default: "bg-primary text-primary-foreground",
      outline: "border bg-background",
    },
  },
  defaultVariants: { variant: "default" },
});
```

# Moderate Questions (51-100)

## 51: How do you set up shadcn/ui in a Vite project with Tailwind v4?

Install Tailwind v4 with its Vite plugin, then run the shadcn init command. The Tailwind v4 setup does not use a `tailwind.config.js` file for theme values, so the CLI writes the theme into your CSS file instead. The import of Tailwind goes at the top of that CSS file.

```bash
npm install tailwindcss @tailwindcss/vite
npx shadcn@latest init
```

After init, check that `vite.config.js` includes the `tailwindcss()` plugin and that the `@` import alias resolves, since the generated components import from `@/components/ui/...`.

## 52: What does the tailwind section of components.json control?

Its `css` key points to the global stylesheet that holds the theme variables. With Tailwind v4 the `config` key is left empty, since Tailwind reads its settings from the CSS file. The `baseColor` key sets the starting palette for new components.

## 53: What is the difference between the radix and base-ui options in init?

Since CLI v4, `init --base` lets you choose the primitive library that the components use. `radix` builds on Radix Primitives, which is the default shadcn/ui setup covered in this file. `base-ui` uses a different primitive library, so the component APIs and imports change. Pick one at project start, and switching later means reworking components.

## 54: How do you migrate an existing project to the unified radix-ui package?

Run the migrate command. It rewrites the `@radix-ui/react-*` imports in your UI components to the single `radix-ui` package and installs that package.

```bash
npx shadcn@latest migrate radix
```

The command can take a path if you want to migrate a custom folder, for example `npx shadcn@latest migrate radix src/components/custom`. After the migration, remove any `@radix-ui/react-*` packages that nothing else uses.

## 55: Why would a team move to the unified radix-ui package?

It cuts the number of dependencies in `package.json`, because one package replaces many. It also keeps the Radix versions in step, since all primitives ship from one release line. Teams that add many components save time on installs and dependency updates.

## 56: How do you compose a shadcn Card with header, content and footer?

The Card component exports several parts, such as `CardHeader`, `CardTitle`, `CardDescription`, `CardContent` and `CardFooter`. You nest them as children of `Card`. Each part is a plain styled element, so you can add your own classes to any of them.

```jsx
import {
  Card,
  CardContent,
  CardDescription,
  CardFooter,
  CardHeader,
  CardTitle,
} from "@/components/ui/card";

<Card>
  <CardHeader>
    <CardTitle>Plan</CardTitle>
    <CardDescription>Billed monthly</CardDescription>
  </CardHeader>
  <CardContent>Unlimited projects</CardContent>
  <CardFooter>
    <button>Choose</button>
  </CardFooter>
</Card>;
```

## 57: How do you build a form with shadcn/ui?

shadcn/ui offers a Form component that wraps React Hook Form and Zod. You create a schema with Zod, pass its resolver to `useForm`, and render each field with `FormField`, `FormItem`, `FormLabel`, `FormControl` and `FormMessage`. The `FormControl` part passes the id and aria attributes to the input for you.

## 58: Why does shadcn/ui use React Hook Form for forms?

React Hook Form keeps input state in refs and only re-renders the fields that change, so it stays fast on large forms. It integrates with Zod through a resolver, so the same schema validates the input and gives the type for the submit handler. The shadcn Form components are thin wrappers that connect the two.

## 59: How do you render a Dialog that is controlled from a parent component?

Keep the `open` state in the parent and pass it to `Dialog.Root` with `onOpenChange`. Then child code can close the dialog by calling the setter. This is useful when the dialog opens after an action, such as a save, rather than from a button in the dialog's own trigger.

```jsx
function Page() {
  const [open, setOpen] = useState(false);

  return (
    <>
      <Button onClick={() => setOpen(true)}>Edit</Button>
      <EditDialog open={open} onOpenChange={setOpen} />
    </>
  );
}
```

## 60: How do you handle a click on a DropdownMenu item that should not close the menu?

Call `event.preventDefault()` in the item's `onSelect` handler. Radix closes the menu after a select event unless it is prevented. This is useful for an item that toggles a setting while the menu stays open.

```jsx
<DropdownMenuCheckboxItem
  checked={compact}
  onSelect={(event) => event.preventDefault()}
  onCheckedChange={setCompact}
>
  Compact view
</DropdownMenuCheckboxItem>
```

## 61: What is the difference between onSelect and onClick on a Radix menu item?

`onSelect` is the event Radix menus expose for choosing an item. It fires for mouse clicks and for keyboard selection with Enter or Space, and it is the event that closes the menu. Put menu actions in `onSelect` so both input methods behave the same way.

## 62: How do you open a Dialog from a DropdownMenu item?

Use the `onSelect` handler to set the dialog state, and render the Dialog outside the menu. If the Dialog is inside the menu's content, the menu closes and unmounts it. Keeping the Dialog outside the menu avoids that problem.

## 63: What is a Radix Portal used for in a Select or Popover?

The Portal renders the floating content at the end of the body, so it sits above other content and is not clipped by an `overflow: hidden` parent. Radix positions the content relative to the trigger using floating UI logic. You can set `container` on the Portal to render into a different element, for example inside a shadow root.

## 64: How do you control the position of a Popover?

Pass `side`, `align` and `sideOffset` to `PopoverContent`. `side` chooses top, right, bottom or left, `align` chooses start, center or end, and `sideOffset` sets the gap in pixels. Radix flips the placement automatically if there is not enough space, unless you turn that off.

## 65: What is collision detection in Radix positioning?

When the floating content would leave the viewport, Radix tries other sides and shifts the content to keep it visible. The `avoidCollisions` prop controls this and defaults to true. You can set `collisionPadding` to keep a margin from the viewport edge.

## 66: How do you use a Tooltip on a disabled button?

A disabled button does not receive pointer events, so the tooltip never opens. The usual fix is to wrap the button in a `span` that gets the trigger, then put the disabled button inside it. The span keeps receiving the hover.

```jsx
<Tooltip>
  <TooltipTrigger asChild>
    <span tabIndex={0}>
      <Button disabled>Save</Button>
    </span>
  </TooltipTrigger>
  <TooltipContent>Fill in the form first</TooltipContent>
</Tooltip>
```

## 67: How do you make a Select controlled and reset it?

Keep the value in state, pass it to `Select.Root` as `value`, and set `onValueChange`. To reset, set the state to the empty value. Remember that the empty string is not a valid item value, so use `undefined` or a placeholder option.

## 68: How do you build a multi-select with shadcn/ui?

Radix Select picks one value, so a multi-select is usually built with a Popover plus a Command list, or with a dropdown of checkbox items. The Command component is a search list built on the cmdk library. You keep an array of selected values in state and toggle each item in the list.

## 69: What is the Command component?

Command is a search box with a filtered list, built on the cmdk package. It handles keyboard navigation, filtering and grouping. shadcn/ui combines it with a Popover to build a combobox, a common pattern for searchable selects.

## 70: How do you build a combobox with shadcn/ui?

Put a `Command` inside a `Popover`. The trigger is a button that shows the selected label, and the popover content holds a `CommandInput` and a `CommandList` with `CommandItem` entries. On select, store the value and close the popover.

## 71: What does the Sheet side prop do?

`side` on `SheetContent` sets which edge the panel slides from: `top`, `right`, `bottom` or `left`. The default is `right`. The animation follows the chosen side, so the panel enters from that edge.

## 72: How do you use Sheet for a mobile navigation menu?

Render a button that opens the Sheet on small screens, and put the navigation links inside `SheetContent` with `side="left"`. You can hide the button on larger breakpoints with Tailwind responsive classes such as `md:hidden`. The Sheet's focus trap and Escape handling come from Radix Dialog.

## 73: How do you style the overlay of a Dialog?

The shadcn Dialog puts an overlay element in the portal with its own classes, such as a semi-transparent black background and a fade animation. To change it, edit the `DialogOverlay` in your local `dialog.tsx` file. The overlay animates through the `data-state` attribute, so keep the `data-[state=open]` and `data-[state=closed]` classes.

## 74: How are enter and exit animations done in shadcn/ui?

The components use the `tw-animate-css` package with Tailwind's data attribute modifiers. Classes such as `data-[state=open]:animate-in` and `data-[state=closed]:animate-out` play the animation when Radix changes the state. Radix keeps the element mounted during the exit animation, which is handled by Presence (see the next question).

## 75: What is Radix Presence?

Presence is the internal Radix helper that keeps a component mounted while its exit animation runs. It waits for the CSS animation to end before it removes the element. This is why an exit animation in a Dialog still plays before the content disappears from the DOM.

## 76: How do you add a keyboard shortcut to close a Dialog?

Radix already closes a Dialog on Escape. For another key, keep the dialog open state in your component, add a `keydown` listener in a `useEffect`, and call the setter. Remove the listener in the cleanup function so it does not stack up across renders.

## 77: How do you show a loading state inside a shadcn Button?

Set the `disabled` prop while the request runs, and show a spinner icon before the label. Use a spinner icon from `lucide-react`, such as `LoaderCircle`, with the `animate-spin` class. Keeping the icon in the same slot as the label avoids layout jumps.

```jsx
<Button disabled={isSaving}>
  {isSaving && <LoaderCircle className="animate-spin" />}
  Save
</Button>
```

## 78: What icon library does shadcn/ui use by default?

The default icon library is Lucide, installed as the `lucide-react` package. The CLI asks which icon library you want during init, and the `iconLibrary` key in `components.json` stores the choice. Components import icons from the library you chose.

## 79: How do you make a theme switcher for light and dark mode?

Store the choice in `localStorage`, read it on load, and toggle the `dark` class on the `html` element. Add a `system` option that reads `prefers-color-scheme` through `window.matchMedia`. A small provider with a React context makes the choice available to the switch button.

```js
function applyTheme(theme) {
  const isDark =
    theme === "dark" ||
    (theme === "system" &&
      window.matchMedia("(prefers-color-scheme: dark)").matches);
  document.documentElement.classList.toggle("dark", isDark);
}
```

## 80: How do you add a custom color to the shadcn theme?

Define the color as a CSS variable in both `:root` and `.dark` in your stylesheet. Then expose it to Tailwind with the `@theme inline` block so that classes such as `bg-brand` exist. This keeps the color working in dark mode without a separate class.

## 81: Why do shadcn/ui colors use oklch values?

The default themes use the OKLCH color space because it is more even to the eye than HSL. Changing lightness moves colors by a similar visual amount, which makes palettes easier to tune. You can still use hex or HSL values in your own variables.

## 82: How do you change the border radius for the whole design?

Change the `--radius` variable in the stylesheet. The components compute their smaller and larger radii from that value, such as `calc(var(--radius) - 2px)`. A single change updates buttons, cards and inputs together.

## 83: What is the Input component and how is it styled?

Input is a styled text field. It is a plain `<input>` element with Tailwind classes for border, focus ring, height and placeholder text. Because it is a native element, you pass any standard attribute such as `type`, `placeholder` or `aria-invalid`.

## 84: How do you show an error state on an Input?

Set `aria-invalid` on the input. The shadcn Input styles that attribute with the `aria-invalid:` variant, so the border turns red without extra code. Pair it with an error message linked through `aria-describedby`.

## 85: How do you make a Calendar or date picker with shadcn/ui?

shadcn/ui combines the Calendar component with a Popover. The Calendar is built on the react-day-picker package. You keep the selected date in state, render the Calendar inside `PopoverContent`, and close the popover on select.

## 86: What is the Table component in shadcn/ui?

Table is a set of styled wrappers around native table elements: `Table`, `TableHeader`, `TableBody`, `TableRow`, `TableHead` and `TableCell`. It is not a data grid, so sorting, filtering and pagination are your responsibility. For those features the shadcn docs point to TanStack Table.

## 87: How do you use the Data Table pattern with shadcn/ui?

Combine the Table components with TanStack Table. You define columns, create the table instance with `useReactTable`, and render its row model into the shadcn Table parts. The shadcn Data Table guide shows how to add sorting, filtering and pagination on top.

## 88: How do you add a toast with Sonner after installing it?

Add the `Toaster` component once near the root of the app, then call `toast.success`, `toast.error` or `toast` from anywhere. Sonner stacks and animates the toasts for you.

```jsx
import { Toaster } from "@/components/ui/sonner";
import { toast } from "sonner";

// in the root layout
<Toaster />;

// in any handler
toast.success("Saved");
```

## 89: How do you use the Sidebar component?

The Sidebar is a larger composed component with a provider, trigger and collapsible sections. It stores its open state and keeps it in a cookie or context. It is built from several smaller parts, so read the example in the docs and copy the structure rather than writing one from scratch.

## 90: What are the common causes of a Radix component not opening?

The trigger may be a disabled element, or a parent may stop pointer events. Another cause is a controlled `open` prop that never changes because `onOpenChange` is not set. A third is nesting two modal Radix components so the second one fights for the focus trap.

## 91: Why does a Radix Dialog inside another Dialog close unexpectedly?

Radix tracks open layers, so Escape and outside clicks should only affect the top layer. Problems still appear when an inner modal opens from an outer one, because focus and pointer handling get tangled, especially with custom triggers or portals. Where you can, avoid stacking two modals: swap the outer dialog's content for the second step, or open the second dialog after the first one closes.

## 92: How do you put a Dialog in a Server Component project?

Dialog uses state and event handlers, so it must be a Client Component. Add `"use client"` at the top of the file that holds the Dialog, or of the wrapper component. Server Components can still render the content passed as children, and you keep data fetching on the server.

## 93: Which shadcn/ui components need "use client" in a Next.js App Router project?

Any component that uses state, effects or event handlers needs it. Most interactive shadcn/ui components, such as Dialog, Select, Tabs and Form, have `"use client"` in their source already. Static components like Card and Badge usually do not need it, but check the file in your project.

## 94: How do you avoid hydration mismatches with Radix components in Next.js?

Radix generates ids for ARIA links, and those ids can differ between server and client if the markup depends on random or time values. Keep the server and first client render identical. Avoid reading `window` or `Date.now()` during render, and move client-only values into an effect.

## 95: How do you render a Radix Select with a value that comes from a server?

Pass the server value as the initial `value` prop once the data is available, and render the Select after that data loads. If you render it before the value is known, the trigger shows the placeholder. Re-render with the new value when the data arrives.

## 96: How do you test a shadcn/ui Dialog with Testing Library?

Click the trigger with `userEvent`, then query for the dialog by role. Radix renders the content in a portal, so use `screen` rather than the container from `render`. Check for the Dialog role and its accessible name, which comes from the Title part.

```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

await userEvent.click(screen.getByRole("button", { name: "Open" }));
expect(screen.getByRole("dialog", { name: "About" })).toBeInTheDocument();
```

## 97: Why do Radix components sometimes need pointer events set in tests?

Radix checks pointer events and uses layout APIs that jsdom does not fully support. Some tests fail with errors about `hasPointerCapture` or `scrollIntoView`. A common fix is to add small polyfills for those functions in the test setup file.

## 98: How do you use a Radix Slider?

Slider renders a track and a thumb with `Slider.Root`, `Slider.Track`, `Slider.Range` and `Slider.Thumb`. Pass an array for `value` and `defaultValue`, so one thumb is `[50]` and a range is `[20, 80]`. Use `onValueChange` to read the new array.

## 99: What is the Toggle and ToggleGroup component?

Toggle is a button that stays pressed or unpressed, built on Radix Toggle. ToggleGroup holds several toggles and can allow one or many pressed values through its `type` prop. Use them for filters, text formatting buttons and view switches.

## 100: What should you check before you copy a shadcn component into a project that already has a custom version?

Use `add --diff` to see the differences between your local file and the registry version. Keep your custom changes in the local file, merge only the parts you need, and run the app and tests after the merge. Overwriting without checking can remove a fix that the team made on purpose.

# Advanced Questions (101-150)

## 101: How does the shadcn CLI copy components, and what is the registry?

The CLI reads a registry, which is a set of JSON documents that describe each component. Each entry lists its source files, npm dependencies, Tailwind classes and CSS variables. `add` fetches the entry, writes the files into your project and installs the dependencies. The registry is a published contract, so the same entry gives the same files for every project.

## 102: What is the difference between the registry item types?

Registry items have types such as `registry:ui` for a component, `registry:lib` for a helper, `registry:hook` for a hook, `registry:block` for a larger composed screen, `registry:base` for a whole design system base, and `registry:font` for a font. The CLI uses the type to decide where each file goes in the project.

## 103: How would you host a private component registry for your company?

Build a JSON file for each component in the registry format, with the source file contents and dependencies. Host the files on a static server or CDN, then point `components.json` at them with the `registries` key, using a URL template with the item name. Teams can then run `add` for internal components the same way they run it for public ones. Keep an auth token out of the repo and read it from an environment variable when the server is private.

## 104: How do you keep a copied component in sync with upstream changes?

Use `add --diff` to compare the registry version with your local file. Because the code is yours, the sync is a manual merge. Record in a comment or in the commit message which upstream version you started from, so future merges are easier. Review the diff and keep local changes that the team depends on.

## 105: What trade-off does copy-into-your-repo create?

You gain full control and no hidden overrides, but you also take on maintenance. Security or accessibility fixes do not reach your project unless someone pulls them in. The copy also grows over time as local edits diverge. Teams that want automatic updates usually pick a packaged library instead.

## 106: How does Radix manage focus when a Dialog opens and closes?

On open, Radix moves focus into the dialog, usually to the first focusable element, and keeps Tab inside the content with a focus scope. On close it returns focus to the element that had focus before, which is normally the trigger. If the trigger has unmounted, the focus goes elsewhere, so you may need to set `onCloseAutoFocus` to choose the target.

## 107: How would you customize where focus goes when a Dialog opens?

Use `onOpenAutoFocus` on `Dialog.Content` and call `event.preventDefault()` to stop the default behavior, then focus your own element. This is useful for a dialog that contains a form, where the first field should get focus instead of the close button.

```jsx
<Dialog.Content
  onOpenAutoFocus={(event) => {
    event.preventDefault();
    emailRef.current?.focus();
  }}
>
```

## 108: How does Radix implement the DismissableLayer?

DismissableLayer is the internal helper that handles Escape, outside pointer events and focus outside the content. It keeps a stack of open layers, so only the top one reacts to Escape. Components such as Dialog, Popover, Select and DropdownMenu build on it, which is why they behave the same way for dismissal.

## 109: How do you prevent a Dialog from closing on an outside click?

Handle the `onPointerDownOutside` or `onInteractOutside` event on `Dialog.Content` and call `event.preventDefault()`. This keeps the dialog open for that interaction. Use this with care, because users expect outside clicks to dismiss a modal, and disabling it can trap them.

## 110: How do you handle a Radix component inside an iframe or shadow DOM?

Portals render into `document.body` by default, which is outside an iframe's document or a shadow root. Pass a `container` prop to the Portal that points to the right element in that document. Pointer and keyboard events also need to be considered, because the global document listeners may not see events inside a shadow root.

## 111: What does the Presence component do for exit animations?

Presence watches the `data-state` change and the CSS animation events. When the element leaves, Presence keeps it in the DOM until the `animationend` event fires, then unmounts it. If no animation is defined, it unmounts right away. This is why an animation defined on the element delays its removal.

## 112: How does a Radix Slot merge props with its child?

Slot merges props from the parent into its child element. Class names are concatenated, style objects are merged, and event handlers are chained so the child's handler runs too. Ref forwarding is also handled, so the child receives the ref from the parent. This is why `asChild` works with a custom component, as long as that component forwards its props and ref.

## 113: What must a custom component do to work with asChild?

It must spread the incoming props onto the DOM element it renders and forward its ref. If it drops the props, the trigger behavior is lost and events do not fire. In React 19 the ref is a regular prop, so the component receives it directly instead of through `forwardRef`.

```jsx
export function FancyButton({ className, ...props }) {
  return <button className={cn("fancy", className)} {...props} />;
}
```

## 114: What is the purpose of a Radix Collection?

A Collection is an internal helper used by components with many items, such as Select, Tabs and Menu. It keeps an ordered list of item refs so keyboard navigation and typeahead can move from one item to the next. It needs items to register in the right order, which is why items must render in a stable order.

## 115: How does typeahead work in a Radix Select or Menu?

When the user types a letter, Radix finds the next item whose text starts with those characters and focuses it. The search resets after a short pause. Items need text content that matches what the user sees, so icons or hidden labels can confuse the search.

## 116: How do you make a Radix Select work with a large list of options?

Radix Select renders every item into the DOM when it opens, which can be slow for thousands of options. For large lists, use a Combobox built on Command with filtering, or virtualize the list with a library such as TanStack Virtual. Keep the item count in the DOM low so the open animation stays smooth.

## 117: How do you make a shadcn form field accessible to screen readers?

The `FormControl` part sets the `id` on the input, the `FormLabel` uses `htmlFor` to point to it, and `FormMessage` is linked through `aria-describedby`. When the field has an error, `aria-invalid` is set. Check that the control keeps these attributes when you wrap it in your own component, because a wrapper that drops the props breaks the links.

## 118: What is the purpose of the sr-only class?

The `sr-only` class hides an element visually while leaving it in the accessibility tree, so screen readers still read it. Radix titles and labels often use it when the design does not show a visible heading. Hiding with `display: none` removes the element from screen readers, so it should not be used for this.

## 119: How do you test a Radix Dialog's focus behavior?

Open the dialog through the trigger, then check that `document.activeElement` is the first focusable element. Press Tab repeatedly and check that focus stays inside the dialog. Close it with Escape and check that focus returns to the trigger. Testing Library's `user.tab()` and `user.keyboard()` cover these steps.

## 120: How do you test a shadcn Select with user-event?

Open the Select by clicking the trigger, then select an option by role. Radix Select uses the `option` role for items, so `getByRole("option", { name: "Green" })` works. Remember that the listbox is rendered in a portal, so query from `screen`.

## 121: How does the Tooltip provider timing affect a whole app?

`Tooltip.Provider` sets `delayDuration` and `skipDelayDuration` for every tooltip under it. Once one tooltip has been shown, the next one opens immediately within the skip window. Put the provider high in the tree so the behavior is consistent across the app.

## 122: How do you handle server rendering of Radix components with preloaded state?

Render the Radix part with the controlled value from the server, and make sure the same value is used on the first client render. For a Dialog, pass the initial `open` state through props rather than reading it from a store that is only set on the client. This avoids a flash where the server and client disagree.

## 123: What is the impact of React Server Components on shadcn/ui?

Components that use Radix hooks or event props must run on the client. In practice you split the page: keep data fetching and layout in Server Components, and place interactive shadcn components in small Client Components. Passing server-rendered children into a client wrapper keeps the bundle smaller.

## 124: How do you reduce the JavaScript size of a page that uses many Radix components?

Import only the components you use. The unified `radix-ui` package tree-shakes, so unused primitives are dropped in a modern bundler. Lazy-load heavy components such as a Calendar or a Sheet with `React.lazy`, and split routes so a page only loads the components it renders.

## 125: How do you handle theming for portaled content that is outside the theme root?

Portaled content renders at the end of the body, so it does not inherit classes from a themed wrapper. Set the theme class on the `html` element, which is what the shadcn dark mode setup does, or pass a custom `container` to the Portal that carries the theme class. Check this with every new overlay type.

## 126: What is the role of the Tailwind @custom-variant directive in dark mode?

In Tailwind v4, the dark variant is defined in CSS with `@custom-variant dark (&:is(.dark *));`. It tells Tailwind to apply `dark:` classes when an ancestor has the `dark` class. The shadcn setup includes this line, so `dark:` modifiers work with the class-based toggle.

## 127: How does the shadcn theme use CSS variables with @theme inline?

The `@theme inline` block maps Tailwind color names to the CSS variables in `:root`. The `inline` keyword makes Tailwind write the variable reference directly into the utility, so `bg-primary` resolves to `var(--primary)` at runtime. This is what lets the dark class change colors without rebuilding the CSS.

## 128: Why can changing a theme variable not update a class in some cases?

If a color is defined only in the Tailwind config and not as a CSS variable, a change in `:root` will not reach it. Another cause is an arbitrary value like `bg-[#fff]`, which hard-codes the color and ignores the variable. Use the semantic classes such as `bg-background` so theme changes flow through.

## 129: How do you add a new variant to the shadcn Button?

Edit the `cva` config in the Button file and add a key under `variants.variant`, with a class string for it. Add the matching type if your code uses TypeScript and the variant prop is typed from the config. Keep the variant names consistent with the rest of the design system.

## 130: How do you handle a component that needs both variant props and asChild?

Accept `asChild` in the props, choose between `Slot` and the native element, and pass the class string from `cva` to whichever is rendered. This keeps the styling the same for a button and a link. The shadcn Button uses this pattern.

```jsx
const Comp = asChild ? Slot : "button";
return (
  <Comp
    className={cn(buttonVariants({ variant, size }), className)}
    {...props}
  />
);
```

## 131: How do you make a Radix Dialog animate its size with height changes?

Animate the content height with CSS and a fixed-size wrapper, or use a layout animation library such as Motion. The Radix part only handles the open and close state. Animating height in the content box needs the element size to be known, so measure it or use transform-based effects that do not change the layout.

## 132: How do you build a Command Palette with shadcn/ui?

Use a Dialog with a `CommandDialog` or a Command list inside it. Register a `keydown` listener for the shortcut, such as Ctrl K or Cmd K, on the window. Group the items with `CommandGroup`, and run each action in `onSelect`. The Command component handles the filtering and arrow key navigation.

## 133: How do you handle keyboard shortcuts that should not fire inside an input?

Check `event.target` in the listener and ignore the event when the target is an input, textarea or contenteditable element. Otherwise typing a letter in a search box triggers the shortcut. Call `event.preventDefault()` only for the combinations you own.

## 134: How do you implement a multi-step Dialog wizard with Radix?

Keep the step index in the parent state and render one content block for each step inside the same `Dialog.Content`. Use a single Dialog so the focus trap and overlay stay in place. Validate each step before you move on, and reset the state in `onOpenChange` when the dialog closes.

## 135: What are the security considerations for rendering user content in shadcn components?

Components such as Tooltip and Dialog render whatever React children you pass, which React escapes by default. The risk comes from `dangerouslySetInnerHTML` or from URLs passed to `href` on a link inside a Button with `asChild`. Validate URLs before you render them, and avoid HTML strings from users.

## 136: How do you handle a Radix Popover in a list with many rows?

Each Popover adds its own state and listeners, so a list with hundreds of popovers can get slow. Render the popover content only when it is open, which Radix does by default for the content part, and keep the trigger light. For very large lists, use one popover that moves between rows, which keeps the number of instances low.

## 137: How does Radix handle the scroll lock when a Dialog opens?

Modal components such as Dialog set `overflow: hidden` on the body to stop background scrolling. They also remove that style when the modal closes. This can conflict with another library that changes the body style, so check that both libraries restore the original value.

## 138: What is the role of the Select value when the list changes?

If the selected value is no longer in the list, Radix Select still holds that value, but the trigger may show nothing. Reconcile the state when the options change by resetting the value to a valid option or to `undefined`. This avoids a mismatch between the stored value and the visible label.

## 139: How do you handle the default and controlled modes in one component?

Pick one mode per component. For a component that can be both, accept `open` and `defaultOpen` props and use `open ?? internalOpen` to choose the state. This is the same pattern Radix uses internally, and it keeps the component usable in both cases.

## 140: How do you migrate a project from Radix Themes to shadcn/ui?

Move the layout and typography to Tailwind classes, since Radix Themes uses its own CSS variables and classes. Replace each Themes component with its shadcn counterpart, or with a Radix Primitive if there is no matching component. Remove the `Theme` wrapper and the Themes stylesheet, then check the color tokens because the names differ.

## 141: How does the Radix Tabs component handle activation mode?

Tabs has an `activationMode` prop with the values `automatic` and `manual`. In automatic mode, moving focus with arrow keys also selects the tab. In manual mode, the user must press Enter or Space to select it. Use manual when switching the tab triggers an expensive request.

## 142: How do you design a Tabs component whose panels load data?

Render the active panel only, and keep the data fetch in the panel component so it runs when the panel mounts. Use `Tabs.Content` with `forceMount` only when you need the panel kept in the DOM, since that keeps any state and requests alive. Cache the fetched data in a query library such as TanStack Query so switching tabs does not refetch.

## 143: How do you style Radix components when the library renders into a different document?

Styles for portaled content must reach the document where it renders. If you use CSS modules or a shadow root, load the stylesheet inside that root or into the target document's head. Tailwind classes work in the same way, since they are just class names in the global CSS.

## 144: What causes the "Maximum update depth exceeded" error with Radix refs?

A common cause is a callback ref that sets state and is recreated on every render. React calls the old ref with null and the new ref with the node, so each pass sets state again and triggers another render. Keep the callback stable with `useCallback`, or store the node in a `useRef` if you do not need a re-render when it changes.

## 145: How do you handle a Select inside a Dialog that closes too early?

Radix Select content is portaled, so it renders outside the Dialog's DOM node. Radix's layer tracking normally treats it as part of the open dialog, but a custom wrapper, a custom `container` on the Portal, or an `onPointerDownOutside` handler can make the Dialog see a click on the Select as outside. Check those props first, and make sure no handler calls `preventDefault` on pointer events that belong to the Select.

## 146: How would you audit a shadcn/ui project for accessibility?

Run an automated check such as axe through the test suite, then test the keyboard paths by hand: Tab order, Escape, arrow keys in menus and tabs, and focus return. Check that every control has a visible label or a `sr-only` label, and that color contrast meets the target level. Radix covers the widget patterns, but your own labels and copy are still your job.

## 147: How do you handle a shadcn/ui version upgrade across breaking changes?

Read the changelog for the components you use, then run `add --diff` on each file to see the changes. Upgrade the `radix-ui` package and the Tailwind version in a separate commit, and fix the build errors. Test the flows that use portals, forms and menus, because those change most often.

## 148: How would you decide between a Radix primitive and a full component library?

Use Radix when you need full control of the visuals and a design system of your own, and you are willing to write styles. Use a full library when speed matters more than custom visuals and the default look is acceptable. Compare the bundle size, the accessibility coverage and the number of upgrades you can afford.

## 149: How do you design an accessible custom Select from scratch versus using Radix?

Building it from scratch means handling the listbox role, `aria-activedescendant` or roving focus, typeahead, scroll into view, positioning, collision handling and dismissal. Each of those has edge cases that take time to get right. Radix or a shadcn Select covers these, so the team can focus on the design and the data.

## 150: How would you explain the shadcn/ui and Radix stack in a system design review?

shadcn/ui gives the team owned component code and Tailwind styles, which a CLI copies into the repo from a registry. Radix Primitives supply the behavior: focus, keyboard support, ARIA roles and dismissal, delivered through one `radix-ui` package. The team owns the styling, the theme tokens and the upgrade process, and the review should cover bundle size, accessibility checks and how copied code gets updated.
