# Flowbite React Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions about Flowbite React: 50 easy, 50 moderate and 50 advanced. The answers target `flowbite-react` 0.12.17, the React component library built on Tailwind CSS that sits on top of the Flowbite design system. The package still describes itself as a pre-release, so the answers name the current API and flag the parts that might change before a stable release.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Flowbite React?](#1-what-is-flowbite-react)
- [2: How is Flowbite React different from the vanilla Flowbite library?](#2-how-is-flowbite-react-different-from-the-vanilla-flowbite-library)
- [3: Which React versions does Flowbite React 0.12.17 support?](#3-which-react-versions-does-flowbite-react-01217-support)
- [4: How do you add Flowbite React to an existing project?](#4-how-do-you-add-flowbite-react-to-an-existing-project)
- [5: What does the init command create in a project?](#5-what-does-the-init-command-create-in-a-project)
- [6: What is create-flowbite-react, and when would you use it?](#6-what-is-create-flowbite-react-and-when-would-you-use-it)
- [7: Which Tailwind CSS versions does Flowbite React support?](#7-which-tailwind-css-versions-does-flowbite-react-support)
- [8: Why does Flowbite React need Tailwind to scan a generated class list?](#8-why-does-flowbite-react-need-tailwind-to-scan-a-generated-class-list)
- [9: What is the .flowbite-react/config.json file?](#9-what-is-the-flowbite-reactconfigjson-file)
- [10: What are the default values in the generated config?](#10-what-are-the-default-values-in-the-generated-config)
- [11: How do you import a component from Flowbite React?](#11-how-do-you-import-a-component-from-flowbite-react)
- [12: How do you change the color and size of a Button?](#12-how-do-you-change-the-color-and-size-of-a-button)
- [13: What do the outline and pill props on Button do?](#13-what-do-the-outline-and-pill-props-on-button-do)
- [14: How do you show and close a Modal?](#14-how-do-you-show-and-close-a-modal)
- [15: What does the dismissible prop on Modal do?](#15-what-does-the-dismissible-prop-on-modal-do)
- [16: How do you build a Navbar with a brand, links and a mobile toggle?](#16-how-do-you-build-a-navbar-with-a-brand-links-and-a-mobile-toggle)
- [17: What does the fluid prop on Navbar do?](#17-what-does-the-fluid-prop-on-navbar-do)
- [18: How do you show an Alert with a color and a dismiss button?](#18-how-do-you-show-an-alert-with-a-color-and-a-dismiss-button)
- [19: How do you create a labeled TextInput?](#19-how-do-you-create-a-labeled-textinput)
- [20: How do you build a Select and a Checkbox?](#20-how-do-you-build-a-select-and-a-checkbox)
- [21: How do you build tabs with TabItem?](#21-how-do-you-build-tabs-with-tabitem)
- [22: What does the Tooltip component do?](#22-what-does-the-tooltip-component-do)
- [23: How do you render a Table with striped and hoverable rows?](#23-how-do-you-render-a-table-with-striped-and-hoverable-rows)
- [24: How do you show a Badge with a color and an icon?](#24-how-do-you-show-a-badge-with-a-color-and-an-icon)
- [25: What does the Spinner component do?](#25-what-does-the-spinner-component-do)
- [26: Why does Flowbite React use flat component names like AccordionPanel?](#26-why-does-flowbite-react-use-flat-component-names-like-accordionpanel)
- [27: How does the Accordion component work?](#27-how-does-the-accordion-component-work)
- [28: How do you build a Dropdown menu?](#28-how-do-you-build-a-dropdown-menu)
- [29: What does the Dropdown arrowIcon prop do?](#29-what-does-the-dropdown-arrowicon-prop-do)
- [30: What are the required props of the Pagination component?](#30-what-are-the-required-props-of-the-pagination-component)
- [31: How do you show a Toast notification?](#31-how-do-you-show-a-toast-notification)
- [32: What does ThemeProvider do?](#32-what-does-themeprovider-do)
- [33: What is the root prop on ThemeProvider?](#33-what-is-the-root-prop-on-themeprovider)
- [34: What is createTheme, and what does it return?](#34-what-is-createtheme-and-what-does-it-return)
- [35: What does the useThemeMode hook return?](#35-what-does-the-usethememode-hook-return)
- [36: What is the DarkThemeToggle component?](#36-what-is-the-darkthemetoggle-component)
- [37: What does ThemeModeScript do?](#37-what-does-thememodescript-do)
- [38: What are the three theme mode values?](#38-what-are-the-three-theme-mode-values)
- [39: Where does Flowbite React store the theme mode?](#39-where-does-flowbite-react-store-the-theme-mode)
- [40: What does the placement prop control on floating components?](#40-what-does-the-placement-prop-control-on-floating-components)
- [41: What is the Datepicker component?](#41-what-is-the-datepicker-component)
- [42: How do you use Datepicker as a controlled input?](#42-how-do-you-use-datepicker-as-a-controlled-input)
- [43: What are the Views and WeekStart exports from Datepicker?](#43-what-are-the-views-and-weekstart-exports-from-datepicker)
- [44: What are the parts of the Sidebar component?](#44-what-are-the-parts-of-the-sidebar-component)
- [45: How do you build a Drawer with a header and items?](#45-how-do-you-build-a-drawer-with-a-header-and-items)
- [46: What is the Carousel component used for?](#46-what-is-the-carousel-component-used-for)
- [47: What does the Checkbox indeterminate prop do?](#47-what-does-the-checkbox-indeterminate-prop-do)
- [48: What does the Kbd component render?](#48-what-does-the-kbd-component-render)
- [49: How do you show a group of avatars?](#49-how-do-you-show-a-group-of-avatars)
- [50: How do you pass a custom element to a Button, such as a link?](#50-how-do-you-pass-a-custom-element-to-a-button-such-as-a-link)

### Moderate Questions (51-100)

- [51: What does the flowbite-react build command do?](#51-what-does-the-flowbite-react-build-command-do)
- [52: What does the flowbite-react dev command do?](#52-what-does-the-flowbite-react-dev-command-do)
- [53: What does the flowbite-react register command do?](#53-what-does-the-flowbite-react-register-command-do)
- [54: What does flowbite-react setup tailwindcss do?](#54-what-does-flowbite-react-setup-tailwindcss-do)
- [55: What does flowbite-react setup plugin do?](#55-what-does-flowbite-react-setup-plugin-do)
- [56: How do you wire the Flowbite plugin into Tailwind v4?](#56-how-do-you-wire-the-flowbite-plugin-into-tailwind-v4)
- [57: How do you wire the Flowbite plugin into Tailwind v3?](#57-how-do-you-wire-the-flowbite-plugin-into-tailwind-v3)
- [58: Why does the Tailwind setup need both a plugin and a class list?](#58-why-does-the-tailwind-setup-need-both-a-plugin-and-a-class-list)
- [59: How do you add the Flowbite plugin to a Vite project?](#59-how-do-you-add-the-flowbite-plugin-to-a-vite-project)
- [60: How do you enable Flowbite React in a Next.js project?](#60-how-do-you-enable-flowbite-react-in-a-nextjs-project)
- [61: Why do Flowbite components need a client boundary in the Next.js App Router?](#61-why-do-flowbite-components-need-a-client-boundary-in-the-nextjs-app-router)
- [62: How do you set up ThemeProvider in a Next.js App Router layout?](#62-how-do-you-set-up-themeprovider-in-a-nextjs-app-router-layout)
- [63: How do you restyle one Button with the theme prop?](#63-how-do-you-restyle-one-button-with-the-theme-prop)
- [64: What is the difference between merge and replace in applyTheme?](#64-what-is-the-difference-between-merge-and-replace-in-applytheme)
- [65: What does the clearTheme prop do?](#65-what-does-the-cleartheme-prop-do)
- [66: How do nested ThemeProvider components combine their values?](#66-how-do-nested-themeprovider-components-combine-their-values)
- [67: When do you use root on a nested ThemeProvider?](#67-when-do-you-use-root-on-a-nested-themeprovider)
- [68: How do you set default props for every component below a provider?](#68-how-do-you-set-default-props-for-every-component-below-a-provider)
- [69: How do you build a custom theme for your brand?](#69-how-do-you-build-a-custom-theme-for-your-brand)
- [70: How do you turn on dark mode with the ThemeModeScript component?](#70-how-do-you-turn-on-dark-mode-with-the-thememodescript-component)
- [71: What does the getThemeModeScript helper return?](#71-what-does-the-getthememodescript-helper-return)
- [72: How do you call initThemeMode on the client?](#72-how-do-you-call-initthememode-on-the-client)
- [73: How do you switch dark mode from your own button with useThemeMode?](#73-how-do-you-switch-dark-mode-from-your-own-button-with-usethememode)
- [74: How does the dark mode setup differ between Tailwind v3 and v4?](#74-how-does-the-dark-mode-setup-differ-between-tailwind-v3-and-v4)
- [75: How do you keep the theme mode in sync across browser tabs?](#75-how-do-you-keep-the-theme-mode-in-sync-across-browser-tabs)
- [76: How do you build a sign-up form with Flowbite React fields?](#76-how-do-you-build-a-sign-up-form-with-flowbite-react-fields)
- [77: How do you show a validation error with HelperText?](#77-how-do-you-show-a-validation-error-with-helpertext)
- [78: How do you control a Modal from a button in another component?](#78-how-do-you-control-a-modal-from-a-button-in-another-component)
- [79: How do you give a Dropdown a custom trigger?](#79-how-do-you-give-a-dropdown-a-custom-trigger)
- [80: How do you track the active tab in Tabs?](#80-how-do-you-track-the-active-tab-in-tabs)
- [81: How do you make the Navbar menu open and close on mobile?](#81-how-do-you-make-the-navbar-menu-open-and-close-on-mobile)
- [82: How do you connect Pagination to a data list?](#82-how-do-you-connect-pagination-to-a-data-list)
- [83: How do you use the table layout of Pagination?](#83-how-do-you-use-the-table-layout-of-pagination)
- [84: How do you build a Sidebar with links and an active item?](#84-how-do-you-build-a-sidebar-with-links-and-an-active-item)
- [85: How do you show a Toast after a successful save?](#85-how-do-you-show-a-toast-after-a-successful-save)
- [86: How do you add a Tooltip to a Button?](#86-how-do-you-add-a-tooltip-to-a-button)
- [87: How do you test a Flowbite React component with Testing Library?](#87-how-do-you-test-a-flowbite-react-component-with-testing-library)
- [88: Why do Flowbite components lose their styles in production?](#88-why-do-flowbite-components-lose-their-styles-in-production)
- [89: What causes Flowbite classes to be missing in Tailwind v4?](#89-what-causes-flowbite-classes-to-be-missing-in-tailwind-v4)
- [90: How do you run the class list build in a CI pipeline?](#90-how-do-you-run-the-class-list-build-in-a-ci-pipeline)
- [91: Why do theme overrides sometimes conflict with default classes?](#91-why-do-theme-overrides-sometimes-conflict-with-default-classes)
- [92: How do you use Datepicker with a form library?](#92-how-do-you-use-datepicker-with-a-form-library)
- [93: What does initialFocus do on Modal?](#93-what-does-initialfocus-do-on-modal)
- [94: What does the onClose handler of Drawer need to do?](#94-what-does-the-onclose-handler-of-drawer-need-to-do)
- [95: How do you build a Breadcrumb for a page?](#95-how-do-you-build-a-breadcrumb-for-a-page)
- [96: How do you show a required-field hint with HelperText and Label?](#96-how-do-you-show-a-required-field-hint-with-helpertext-and-label)
- [97: What does the alwaysOpen prop change in Accordion?](#97-what-does-the-alwaysopen-prop-change-in-accordion)
- [98: What does the migrate command do?](#98-what-does-the-migrate-command-do)
- [99: Which compound names does the migration map to flat names?](#99-which-compound-names-does-the-migration-map-to-flat-names)
- [100: How do you debug a ThemeProvider value that does not apply?](#100-how-do-you-debug-a-themeprovider-value-that-does-not-apply)

### Advanced Questions (101-150)

- [101: How does Flowbite React merge class names from the theme?](#101-how-does-flowbite-react-merge-class-names-from-the-theme)
- [102: How does theme resolution work internally?](#102-how-does-theme-resolution-work-internally)
- [103: Why does ThemeProvider memoize its context value?](#103-why-does-themeprovider-memoize-its-context-value)
- [104: Why do the theme props need stable references?](#104-why-do-the-theme-props-need-stable-references)
- [105: How does useStableMemo differ from useMemo?](#105-how-does-usestablememo-differ-from-usememo)
- [106: What does sideEffects: false in the package mean for bundle size?](#106-what-does-sideeffects-false-in-the-package-mean-for-bundle-size)
- [107: How does the class list keep the CSS bundle small?](#107-how-does-the-class-list-keep-the-css-bundle-small)
- [108: What is the prefix option in config.json and in the mode script?](#108-what-is-the-prefix-option-in-configjson-and-in-the-mode-script)
- [109: What does the rsc flag in config.json tell the CLI?](#109-what-does-the-rsc-flag-in-configjson-tell-the-cli)
- [110: How does the mode script avoid a flash of the wrong theme?](#110-how-does-the-mode-script-avoid-a-flash-of-the-wrong-theme)
- [111: How does the mode script react to a system theme change in auto mode?](#111-how-does-the-mode-script-react-to-a-system-theme-change-in-auto-mode)
- [112: Why does the mode script check for window and localStorage?](#112-why-does-the-mode-script-check-for-window-and-localstorage)
- [113: How do the floating components position their popups?](#113-how-do-the-floating-components-position-their-popups)
- [114: What accessibility features does Modal give you out of the box?](#114-what-accessibility-features-does-modal-give-you-out-of-the-box)
- [115: How do you give an icon-only Button an accessible name?](#115-how-do-you-give-an-icon-only-button-an-accessible-name)
- [116: How does Dropdown typeahead work?](#116-how-does-dropdown-typeahead-work)
- [117: How do the Datepicker language and weekStart props affect the calendar?](#117-how-do-the-datepicker-language-and-weekstart-props-affect-the-calendar)
- [118: How do you lazy load a heavy Flowbite component in Next.js?](#118-how-do-you-lazy-load-a-heavy-flowbite-component-in-nextjs)
- [119: How do you keep imports small in a large app?](#119-how-do-you-keep-imports-small-in-a-large-app)
- [120: What are the trade-offs of deep merging theme values?](#120-what-are-the-trade-offs-of-deep-merging-theme-values)
- [121: How would you build a design-system layer on top of Flowbite React?](#121-how-would-you-build-a-design-system-layer-on-top-of-flowbite-react)
- [122: What should you check when you upgrade Flowbite React to a new minor version?](#122-what-should-you-check-when-you-upgrade-flowbite-react-to-a-new-minor-version)
- [123: How do you move a project from Tailwind v3 config to v4 with Flowbite React?](#123-how-do-you-move-a-project-from-tailwind-v3-config-to-v4-with-flowbite-react)
- [124: How do you avoid XSS when you render user content inside an Alert or Toast?](#124-how-do-you-avoid-xss-when-you-render-user-content-inside-an-alert-or-toast)
- [125: What happens when a ThemeProvider has no parent provider?](#125-what-happens-when-a-themeprovider-has-no-parent-provider)
- [126: How would you set up a white-label app with two brands in Flowbite React?](#126-how-would-you-set-up-a-white-label-app-with-two-brands-in-flowbite-react)
- [127: How do you persist a user's dark mode choice across visits in a dashboard?](#127-how-do-you-persist-a-users-dark-mode-choice-across-visits-in-a-dashboard)
- [128: How do you structure a Next.js App Router app that uses Flowbite React?](#128-how-do-you-structure-a-nextjs-app-router-app-that-uses-flowbite-react)
- [129: How do you migrate a Vite app from Tailwind v3 to v4 with Flowbite React?](#129-how-do-you-migrate-a-vite-app-from-tailwind-v3-to-v4-with-flowbite-react)
- [130: When would you choose Flowbite React over the vanilla Flowbite library?](#130-when-would-you-choose-flowbite-react-over-the-vanilla-flowbite-library)
- [131: How would you choose between Flowbite React and a headless library such as Radix UI?](#131-how-would-you-choose-between-flowbite-react-and-a-headless-library-such-as-radix-ui)
- [132: Why does the library use flat component names, and what should a new codebase do?](#132-why-does-the-library-use-flat-component-names-and-what-should-a-new-codebase-do)
- [133: When do you override a theme globally, and when do you override one component?](#133-when-do-you-override-a-theme-globally-and-when-do-you-override-one-component)
- [134: What is a common pitfall when building a theme inside a component?](#134-what-is-a-common-pitfall-when-building-a-theme-inside-a-component)
- [135: Why might a new class not appear after you edit a component?](#135-why-might-a-new-class-not-appear-after-you-edit-a-component)
- [136: How do you keep a page with many Datepickers fast?](#136-how-do-you-keep-a-page-with-many-datepickers-fast)
- [137: How do you handle a large Table with many rows?](#137-how-do-you-handle-a-large-table-with-many-rows)
- [138: How do you check color contrast with custom theme colors?](#138-how-do-you-check-color-contrast-with-custom-theme-colors)
- [139: How do you make the DarkThemeToggle accessible?](#139-how-do-you-make-the-darkthemetoggle-accessible)
- [140: How do you test dark mode toggling in Vitest or Jest?](#140-how-do-you-test-dark-mode-toggling-in-vitest-or-jest)
- [141: What are the pitfalls of snapshot tests with Flowbite components?](#141-what-are-the-pitfalls-of-snapshot-tests-with-flowbite-components)
- [142: What is a checklist for components that render without styles in production?](#142-what-is-a-checklist-for-components-that-render-without-styles-in-production)
- [143: How do you avoid a hydration warning with ThemeModeScript in Next.js?](#143-how-do-you-avoid-a-hydration-warning-with-thememodescript-in-nextjs)
- [144: Why does a nested theme override not change a child component?](#144-why-does-a-nested-theme-override-not-change-a-child-component)
- [145: Why does dark: not apply in Tailwind v4 after you enable Flowbite dark mode?](#145-why-does-dark-not-apply-in-tailwind-v4-after-you-enable-flowbite-dark-mode)
- [146: How do you protect your app from breaking changes in a pre-release library?](#146-how-do-you-protect-your-app-from-breaking-changes-in-a-pre-release-library)
- [147: How do you write a custom component that accepts theme props?](#147-how-do-you-write-a-custom-component-that-accepts-theme-props)
- [148: What does WithoutThemingProps do in the package types?](#148-what-does-withoutthemingprops-do-in-the-package-types)
- [149: Which types should you use for a typed theme object?](#149-which-types-should-you-use-for-a-typed-theme-object)
- [150: How would you evaluate Flowbite React for a production project?](#150-how-would-you-evaluate-flowbite-react-for-a-production-project)

---

# Easy Questions (1-50)

## 1: What is Flowbite React?

Flowbite React is a set of React components styled with Tailwind CSS utility classes. It is published on npm as `flowbite-react`, and its components follow the Flowbite design system. You use it as a starting point for dashboards, marketing pages and forms, and you can restyle every part through a theme object.

## 2: How is Flowbite React different from the vanilla Flowbite library?

The vanilla Flowbite library is plain HTML and Tailwind classes, with JavaScript for interactive parts that is wired up through data attributes. Flowbite React ships the same design as React components with props, state and event handlers. Some components from vanilla Flowbite are not yet available in Flowbite React, so check the component list before you pick it for a project.

## 3: Which React versions does Flowbite React 0.12.17 support?

The package declares `react` and `react-dom` peer dependencies of `^18 || ^19`. It also declares `tailwindcss` as a peer dependency of `^3 || ^4`. You must install Tailwind yourself, because Flowbite React does not bring its own copy of Tailwind.

## 4: How do you add Flowbite React to an existing project?

Run the init command from the project root. It sets up the config folder and the Tailwind wiring that the components need.

```bash
npx flowbite-react@latest init
```

Then install the package with your package manager if the init step did not already do it.

## 5: What does the init command create in a project?

The init command creates a `.flowbite-react` folder with a `config.json` file and an init file for the components. It also updates your Tailwind setup so the class list that Flowbite React generates is scanned by Tailwind. The command is the recommended way to start because the wiring differs between Tailwind v3 and v4.

## 6: What is create-flowbite-react, and when would you use it?

`create-flowbite-react` is a project generator. It asks for a directory name, a template and whether to start a git repository, then creates a new app that already uses Flowbite React. Use it for a new project. Use `flowbite-react init` when you add the library to an app that already exists.

```bash
npx create-flowbite-react@latest
```

## 7: Which Tailwind CSS versions does Flowbite React support?

Flowbite React supports Tailwind CSS v3 and v4. The CLI detects the installed Tailwind major version and writes the matching setup. The default version in the generated config is 4, and the theme mode script also accepts a version of 3 or 4.

## 8: Why does Flowbite React need Tailwind to scan a generated class list?

Tailwind only emits CSS for class names it finds in your source files. Flowbite React writes the class names used by its components into `.flowbite-react/class-list.json`, and the Tailwind setup points at that file. Without that step, the components render but lose most of their styles in a production build.

## 9: What is the .flowbite-react/config.json file?

It is the project config that the CLI reads and writes. It stores the component folder, whether the project uses TypeScript and React Server Components, the Tailwind version and a few other settings. You normally let the CLI create it, and you can edit it if the defaults do not fit your project.

## 10: What are the default values in the generated config?

The default config from the package has `dark` set to `true`, `path` set to `"src/components"`, `prefix` set to an empty string, `rsc` and `tsx` set to `true`, and `version` set to `4`. It also has an empty `components` array and a `$schema` URL. Each value can be overridden when the file is created.

## 11: How do you import a component from Flowbite React?

Every component is a named export from the package root. You import the components you use and nothing else, which keeps the bundle small.

```tsx
import { Button, Card, TextInput } from "flowbite-react";

export function SignUpCard() {
  return (
    <Card>
      <TextInput placeholder="you@example.com" />
      <Button>Sign up</Button>
    </Card>
  );
}
```

## 12: How do you change the color and size of a Button?

Use the `color` and `size` props. The color names come from the theme, so `default`, `alternative`, `dark`, `light` and the named palette colors such as `blue` and `green` are all valid choices.

```tsx
import { Button } from "flowbite-react";

export function Actions() {
  return (
    <>
      <Button color="blue" size="lg">
        Save
      </Button>
      <Button color="alternative" size="sm">
        Cancel
      </Button>
    </>
  );
}
```

## 13: What do the outline and pill props on Button do?

`outline` switches the button to an outlined style, and `pill` gives it fully rounded corners. Both are boolean props, and they can be combined with `color` and `size`. They only change the classes that the theme supplies, so you can restyle them in the theme as well.

```tsx
import { Button } from "flowbite-react";

export function Tags() {
  return (
    <Button color="blue" outline pill>
      Tag
    </Button>
  );
}
```

## 14: How do you show and close a Modal?

The `Modal` component takes a `show` boolean and an `onClose` callback. You keep the open state in your own component and pass it down. The dialog content goes into `ModalHeader`, `ModalBody` and `ModalFooter`.

```tsx
import {
  Button,
  Modal,
  ModalBody,
  ModalFooter,
  ModalHeader,
} from "flowbite-react";
import { useState } from "react";

export function DeleteDialog() {
  const [open, setOpen] = useState(false);

  return (
    <>
      <Button color="red" onClick={() => setOpen(true)}>
        Delete
      </Button>
      <Modal show={open} onClose={() => setOpen(false)}>
        <ModalHeader>Delete item?</ModalHeader>
        <ModalBody>This cannot be undone.</ModalBody>
        <ModalFooter>
          <Button color="red" onClick={() => setOpen(false)}>
            Confirm
          </Button>
          <Button color="alternative" onClick={() => setOpen(false)}>
            Cancel
          </Button>
        </ModalFooter>
      </Modal>
    </>
  );
}
```

## 15: What does the dismissible prop on Modal do?

`dismissible` is a boolean prop on `Modal`. It controls whether the user can close the dialog by clicking outside it or with the escape key. Keep it on for simple confirmations, and turn it off when closing the dialog would lose unsaved work.

## 16: How do you build a Navbar with a brand, links and a mobile toggle?

Use `Navbar` as the outer element and fill it with `NavbarBrand`, `NavbarToggle`, `NavbarCollapse` and `NavbarLink`. The toggle opens the collapse section on small screens. The collapse section holds the links that appear in the mobile menu.

```tsx
import {
  Navbar,
  NavbarBrand,
  NavbarCollapse,
  NavbarLink,
  NavbarToggle,
} from "flowbite-react";

export function SiteNav() {
  return (
    <Navbar fluid>
      <NavbarBrand href="/">
        <span className="self-center text-xl font-semibold">Acme</span>
      </NavbarBrand>
      <NavbarToggle />
      <NavbarCollapse>
        <NavbarLink href="/" active>
          Home
        </NavbarLink>
        <NavbarLink href="/pricing">Pricing</NavbarLink>
      </NavbarCollapse>
    </Navbar>
  );
}
```

## 17: What does the fluid prop on Navbar do?

`fluid` removes the fixed maximum width from the navbar, so its content stretches to the full width of the page. Without it, the navbar is centered in a constrained container. Use `fluid` for app headers and leave it off for marketing pages that sit in a centered column.

## 18: How do you show an Alert with a color and a dismiss button?

`Alert` takes a `color` prop, an optional `icon` component and an `onDismiss` handler. When `onDismiss` is set, the alert shows a close button. The alert content is the children of the component.

```tsx
import { Alert } from "flowbite-react";
import { useState } from "react";

export function SaveNotice() {
  const [visible, setVisible] = useState(true);

  if (!visible) return null;

  return (
    <Alert color="success" onDismiss={() => setVisible(false)}>
      Your changes were saved.
    </Alert>
  );
}
```

## 19: How do you create a labeled TextInput?

Pair a `Label` with a `TextInput` and connect them with matching `htmlFor` and `id` values. The label gives the input an accessible name, and the input keeps the Flowbite styling. Keep the label text visible so that screen readers and sighted users get the same cue.

```tsx
import { Label, TextInput } from "flowbite-react";

export function EmailField() {
  return (
    <div>
      <Label htmlFor="email" className="mb-2 block">
        Email
      </Label>
      <TextInput
        id="email"
        type="email"
        placeholder="you@example.com"
        required
      />
    </div>
  );
}
```

## 20: How do you build a Select and a Checkbox?

`Select` wraps a native select element with Flowbite styles, so you pass options as children in the usual way. `Checkbox` is a styled native checkbox that you pair with a `Label`. Both accept the standard attributes of their native element.

```tsx
import { Checkbox, Label, Select } from "flowbite-react";

export function PlanForm() {
  return (
    <form>
      <Select id="plan" defaultValue="basic">
        <option value="basic">Basic</option>
        <option value="pro">Pro</option>
      </Select>
      <div className="flex items-center gap-2">
        <Checkbox id="terms" />
        <Label htmlFor="terms">I accept the terms</Label>
      </div>
    </form>
  );
}
```

## 21: How do you build tabs with TabItem?

`Tabs` holds one `TabItem` per tab, and each item has a `title` and optional `icon`. Set `active` on the item that should open first, and use `disabled` to block a tab. The `onActiveTabChange` callback on `Tabs` reports the index of the tab the user selected.

```tsx
import { TabItem, Tabs } from "flowbite-react";

export function ProfileTabs() {
  return (
    <Tabs onActiveTabChange={(index) => console.log(index)}>
      <TabItem active title="Profile">
        Profile settings
      </TabItem>
      <TabItem title="Security">Security settings</TabItem>
      <TabItem disabled title="Billing">
        Billing
      </TabItem>
    </Tabs>
  );
}
```

## 22: What does the Tooltip component do?

`Tooltip` wraps a trigger element and shows the `content` prop when the user hovers or clicks it. You can set where the tooltip appears with `placement`, and you can switch between `hover` and `click` with `trigger`. It is meant for short hints, not for long text or interactive content.

## 23: How do you render a Table with striped and hoverable rows?

Use `Table` with `striped` and `hoverable` props for the row effects. Build the header with `TableHead` and `TableHeadCell`, and the body with `TableBody`, `TableRow` and `TableCell`. This keeps the markup readable and lets Flowbite apply the table theme to each part.

```tsx
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeadCell,
  TableRow,
} from "flowbite-react";

export function UsersTable() {
  return (
    <Table striped hoverable>
      <TableHead>
        <TableHeadCell>Name</TableHeadCell>
        <TableHeadCell>Role</TableHeadCell>
      </TableHead>
      <TableBody>
        <TableRow>
          <TableCell>Ada</TableCell>
          <TableCell>Admin</TableCell>
        </TableRow>
      </TableBody>
    </Table>
  );
}
```

## 24: How do you show a Badge with a color and an icon?

`Badge` takes a `color` and `size` prop, plus an optional `icon` component. It is a small label for status, counts or categories. Keep the text short, because a badge is meant to be scanned quickly.

```tsx
import { Badge } from "flowbite-react";

export function StatusBadge() {
  return <Badge color="success">Active</Badge>;
}
```

## 25: What does the Spinner component do?

`Spinner` shows a loading indicator and takes `color`, `size` and a `light` flag for use on dark backgrounds. Place it inside a button or a loading region while a request runs. Pair it with an accessible text label, because the spinner alone does not tell a screen reader what is loading.

## 26: Why does Flowbite React use flat component names like AccordionPanel?

Current versions export each sub-part as its own component, such as `AccordionPanel`, `AccordionTitle` and `AccordionContent`. Older versions attached them to the parent with dot notation, such as `Accordion.Panel`. The flat names are the current API, and the CLI migration tool rewrites the dot form into the flat form.

## 27: How does the Accordion component work?

`Accordion` is the container, and each section is an `AccordionPanel` that holds an `AccordionTitle` and an `AccordionContent`. The `alwaysOpen` prop lets more than one panel stay open at once, and `flush` removes the outer borders. Use it for FAQs and settings groups where the user scans many sections.

```tsx
import {
  Accordion,
  AccordionContent,
  AccordionPanel,
  AccordionTitle,
} from "flowbite-react";

export function Faq() {
  return (
    <Accordion>
      <AccordionPanel>
        <AccordionTitle>What is your refund policy?</AccordionTitle>
        <AccordionContent>
          You can request a refund within 30 days.
        </AccordionContent>
      </AccordionPanel>
      <AccordionPanel>
        <AccordionTitle>Can I change my plan?</AccordionTitle>
        <AccordionContent>
          Yes, at any time from the billing page.
        </AccordionContent>
      </AccordionPanel>
    </Accordion>
  );
}
```

## 28: How do you build a Dropdown menu?

`Dropdown` takes a `label` for the trigger button, and its children are `DropdownItem`, `DropdownHeader` and `DropdownDivider` elements. The menu closes after a click by default, and `dismissOnClick` controls that behavior. Positioning comes from the package's floating layer, which is built on `@floating-ui/react`, so you do not position the menu yourself.

```tsx
import {
  Dropdown,
  DropdownDivider,
  DropdownHeader,
  DropdownItem,
} from "flowbite-react";

export function AccountMenu() {
  return (
    <Dropdown label="Account">
      <DropdownHeader>
        <span className="block text-sm">Signed in as ada@example.com</span>
      </DropdownHeader>
      <DropdownItem href="/settings">Settings</DropdownItem>
      <DropdownDivider />
      <DropdownItem>Sign out</DropdownItem>
    </Dropdown>
  );
}
```

## 29: What does the Dropdown arrowIcon prop do?

`arrowIcon` is a boolean prop that shows or hides the small chevron on the trigger button. Leave it on when the menu is a disclosure, and turn it off for a plain action button that happens to open a menu. It is a visual choice, so the menu works the same either way.

## 30: What are the required props of the Pagination component?

The default `Pagination` layout needs `currentPage`, `totalPages` and `onPageChange`. The `onPageChange` callback receives the new page number, and your component is responsible for storing it. The table layout needs different props, such as `itemsPerPage` and `totalItems`.

```tsx
import { Pagination } from "flowbite-react";
import { useState } from "react";

export function ArticlePager() {
  const [page, setPage] = useState(1);

  return (
    <Pagination currentPage={page} totalPages={12} onPageChange={setPage} />
  );
}
```

## 31: How do you show a Toast notification?

`Toast` is a container with a message and a `ToastToggle` button that closes it. Flowbite React does not add a global toast queue, so you render the toast from your own state and remove it when the user closes it. Keep the toast visible only while it is relevant.

```tsx
import { Toast, ToastToggle } from "flowbite-react";
import { useState } from "react";

export function UploadToast() {
  const [visible, setVisible] = useState(true);

  if (!visible) return null;

  return (
    <Toast>
      <div className="text-sm font-normal">File uploaded.</div>
      <ToastToggle onDismiss={() => setVisible(false)} />
    </Toast>
  );
}
```

## 32: What does ThemeProvider do?

`ThemeProvider` passes theme and component default props down the React tree through context. It accepts `theme`, `clearTheme`, `applyTheme` and `props`, and components below it read those values when they render. Nested providers merge with their parent unless you set `root`.

## 33: What is the root prop on ThemeProvider?

`root` is a boolean prop that stops a nested `ThemeProvider` from merging with its parent. When it is set, the inner provider starts from its own values only. Use it when a section of the app needs a clean theme that does not inherit the outer overrides.

## 34: What is createTheme, and what does it return?

`createTheme` takes a theme object and returns the same object without changes. It exists so that editors can give you autocomplete and type checking for the theme shape, and it has no runtime effect. Pass the result to `ThemeProvider` as its `theme` prop.

```tsx
import { createTheme } from "flowbite-react";

export const brandTheme = createTheme({
  button: {
    color: {
      brand: "bg-emerald-600 text-white hover:bg-emerald-700",
    },
  },
});
```

## 35: What does the useThemeMode hook return?

`useThemeMode` returns the stored `mode`, the `computedMode` that is actually applied, and three functions: `setMode`, `toggleMode` and `clearMode`. The mode is one of `light`, `dark` or `auto`. It lets your own controls read and change the color scheme without touching the document directly.

## 36: What is the DarkThemeToggle component?

`DarkThemeToggle` is a ready-made button that switches between light and dark mode. It shows a sun or moon icon, and you can replace the icons with the `iconLight` and `iconDark` props. It reads and writes the same mode that `useThemeMode` uses, so it stays in sync with your other controls.

```tsx
import { DarkThemeToggle } from "flowbite-react";

export function HeaderToggle() {
  return <DarkThemeToggle />;
}
```

## 37: What does ThemeModeScript do?

`ThemeModeScript` renders an inline script that sets the `dark` class on the `html` element before the page paints. Without it, users who chose dark mode can see a flash of the light theme on load. Render it in the `head` of the document or as early as your framework allows.

## 38: What are the three theme mode values?

The mode values are `light`, `dark` and `auto`. `auto` follows the operating system setting through the `prefers-color-scheme` media query, and it also updates when that setting changes. The default for `ThemeModeScript` is `auto`.

## 39: Where does Flowbite React store the theme mode?

It stores the mode in `localStorage` under the key `flowbite-theme-mode` by default. The `ThemeModeScript` component and the helper functions accept a `localStorageKey` option if you need another key. Use a different key when two apps share the same origin.

## 40: What does the placement prop control on floating components?

`placement` tells the floating component where to place its popup relative to the trigger, such as above or below it. Dropdown, Tooltip and Popover use the same floating positioning logic inside the package. The floating layer also repositions the popup when the preferred side does not fit, so the placement is a preference rather than a fixed position.

## 41: What is the Datepicker component?

`Datepicker` is an input that opens a calendar. It takes a `Date` value, an `onChange` handler that receives a `Date` or `null`, and optional limits through `minDate` and `maxDate`. Use it when the user picks a date from a calendar instead of typing it.

## 42: How do you use Datepicker as a controlled input?

Pass the `value` prop and update it in `onChange`. The handler receives a `Date` or `null`, so store the value in state with the same type. This keeps the calendar and your form data in sync.

```tsx
import { Datepicker } from "flowbite-react";
import { useState } from "react";

export function StartDate() {
  const [start, setStart] = useState<Date | null>(new Date());

  return (
    <Datepicker
      value={start}
      minDate={new Date()}
      onChange={(date) => setStart(date)}
    />
  );
}
```

## 43: What are the Views and WeekStart exports from Datepicker?

They are enums that the Datepicker helpers use. `Views` describes the calendar view that is active, such as days, months or years. `WeekStart` sets the first day of the week, which changes the column order in the calendar. You can import both when you need to set `weekStart` on the component.

## 44: What are the parts of the Sidebar component?

`Sidebar` is the container, and it holds `SidebarItems`, which contains one or more `SidebarItemGroup` elements. Each `SidebarItemGroup` has `SidebarItem` links. `SidebarLogo` and `SidebarCTA` add a brand area and a call-to-action block. The `SidebarCollapse` component adds an expandable group.

## 45: How do you build a Drawer with a header and items?

`Drawer` takes a `position`, an `open` boolean and an `onClose` callback that is required. Put `DrawerHeader` at the top, and place `DrawerItems` in the body. The `backdrop` prop controls whether the page behind the drawer is dimmed.

```tsx
import { Drawer, DrawerHeader, DrawerItems } from "flowbite-react";
import { useState } from "react";

export function MobileMenu() {
  const [open, setOpen] = useState(false);

  return (
    <Drawer open={open} onClose={() => setOpen(false)} position="left">
      <DrawerHeader title="Menu" />
      <DrawerItems>Menu items go here.</DrawerItems>
    </Drawer>
  );
}
```

## 46: What is the Carousel component used for?

`Carousel` shows a set of slides, one at a time, with controls to move between them. It is useful for image galleries and promotional banners. Keep the slides light, because every slide is rendered in the same tree.

## 47: What does the Checkbox indeterminate prop do?

`indeterminate` is a boolean prop that shows the checkbox in its mixed state. It is used when a parent checkbox controls a group of children and only some of them are checked. Use it only when the parent state really is mixed.

## 48: What does the Kbd component render?

`Kbd` renders a keyboard key label, styled like a physical key. It is a `kbd` element with Flowbite classes, so you pass the key name as children. Use it in help text or shortcut menus.

## 49: How do you show a group of avatars?

Use `AvatarGroup` to hold several `Avatar` elements. `AvatarGroupCounter` shows a summary tile, and its `total` prop sets the number it displays, such as the count of users you did not show. Place the counter at the end of the group.

## 50: How do you pass a custom element to a Button, such as a link?

Button props are polymorphic, so the `as` prop lets you render a different element while keeping the Button styles. This is useful when you want a router link that looks like a button. Check the element's own props, such as `href`, in the type definitions, because the Button type follows the element you pass to `as`.

# Moderate Questions (51-100)

## 51: What does the flowbite-react build command do?

The build command scans the project and writes the class names that the Flowbite React components use into `.flowbite-react/class-list.json`. Tailwind reads that file as a content source, so it can generate the CSS for those classes. Run it in CI or before a production build if the class list is not up to date.

```bash
npx flowbite-react build
```

## 52: What does the flowbite-react dev command do?

The dev command starts a development server that regenerates the class list as you edit files. It keeps Tailwind in step with the components you add during development. Use it while you work, and use `build` for one-off generation.

```bash
npx flowbite-react dev
```

## 53: What does the flowbite-react register command do?

The register command starts the Flowbite React process in development and keeps the class list updated in the background. Its help text describes it as registering the process for automatic class generation. It is an alternative to running `dev` in its own terminal.

## 54: What does flowbite-react setup tailwindcss do?

It configures Tailwind for the project. On Tailwind v4, it adds an `@import` of the Flowbite plugin and a `@source` line that points at the class list in your main CSS file. On Tailwind v3, it adds the class list to the `content` array and the plugin to `plugins` in the Tailwind config file.

```bash
npx flowbite-react setup tailwindcss
```

## 55: What does flowbite-react setup plugin do?

It adds the bundler plugin for your build tool, such as Vite, Next.js, webpack or Parcel. The plugin runs the class list generation as part of the build. The setup command picks the plugin that matches the bundler it finds in the project.

```bash
npx flowbite-react setup plugin
```

## 56: How do you wire the Flowbite plugin into Tailwind v4?

In Tailwind v4 the setup happens in CSS. You import the Flowbite plugin and tell Tailwind where the generated class list lives. The `@source` path is relative to the CSS file that contains it.

```css
/* src/index.css */
@import "tailwindcss";
@import "flowbite-react/plugin/tailwindcss";
@source "../.flowbite-react/class-list.json";
```

## 57: How do you wire the Flowbite plugin into Tailwind v3?

In Tailwind v3 the setup happens in the JavaScript config. You add the class list to `content` and load the plugin in `plugins`. The plugin is imported from the Tailwind subpath of the package.

```ts
// tailwind.config.ts
import flowbiteReact from "flowbite-react/plugin/tailwindcss";
import type { Config } from "tailwindcss";

const config: Config = {
  content: [".flowbite-react/class-list.json"],
  plugins: [flowbiteReact],
};

export default config;
```

## 58: Why does the Tailwind setup need both a plugin and a class list?

The plugin loads the Flowbite setup into Tailwind, and the class list tells Tailwind which class names to generate. Tailwind only scans the files you list, and the class strings that Flowbite components use live in the package's own code, not in your source files. The generated list covers those names, so the CSS exists when the components render.

## 59: How do you add the Flowbite plugin to a Vite project?

Import the default export from the Vite subpath and add it to the `plugins` array after React. The plugin keeps the class list current during `vite dev` and `vite build`. Keep the Tailwind setup from the CSS step as well.

```ts
// vite.config.ts
import react from "@vitejs/plugin-react";
import flowbiteReact from "flowbite-react/plugin/vite";
import { defineConfig } from "vite";

export default defineConfig({
  plugins: [react(), flowbiteReact()],
});
```

## 60: How do you enable Flowbite React in a Next.js project?

Wrap the Next.js config with `withFlowbiteReact`. The wrapper accepts either a config object or a function that receives the Next.js phase, and it returns a function that Next.js calls. It also adds `flowbite-react` to `experimental.optimizePackageImports`, and it runs the class generation during dev and build.

```ts
// next.config.ts
import withFlowbiteReact from "flowbite-react/plugin/nextjs";
import type { NextConfig } from "next";

const nextConfig: NextConfig = {
  reactStrictMode: true,
};

export default withFlowbiteReact(nextConfig);
```

## 61: Why do Flowbite components need a client boundary in the Next.js App Router?

The `ThemeProvider` source starts with a `"use client"` directive, and components that use hooks or browser APIs need to run on the client. Import Flowbite components into a client component, or put the provider in a client file and import that file into your server layout. Server components can still import Flowbite components directly when the component itself does not need state.

## 62: How do you set up ThemeProvider in a Next.js App Router layout?

Create a small client file that renders `ThemeProvider` around the children. Import it into the root layout, which stays a server component. Keep the theme object in a shared module so the same value is used across pages.

```tsx
// app/providers.tsx
"use client";

import { ThemeProvider } from "flowbite-react";
import type { ReactNode } from "react";

export function Providers({ children }: { children: ReactNode }) {
  return <ThemeProvider>{children}</ThemeProvider>;
}
```

```tsx
// app/layout.tsx
import type { ReactNode } from "react";
import { Providers } from "./providers";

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

## 63: How do you restyle one Button with the theme prop?

Most components accept a `theme` prop with the same shape as their theme section. Flowbite merges that object into the base theme, so you only write the keys you change. Use this for one-off styling, and use a shared theme for styles that repeat across the app.

```tsx
import { Button } from "flowbite-react";

export function CheckoutButton() {
  return (
    <Button color="blue" theme={{ base: "w-full justify-center" }}>
      Pay now
    </Button>
  );
}
```

## 64: What is the difference between merge and replace in applyTheme?

`applyTheme` controls how your theme changes meet the base theme. `"merge"` is the default, and it adds your classes to the base classes at each key. `"replace"` throws away the base value for the keys you set, so only your classes remain.

```tsx
import { Button, ThemeProvider } from "flowbite-react";

export function BrandSection() {
  return (
    <ThemeProvider
      theme={{ button: { base: "rounded-none font-bold" } }}
      applyTheme={{ button: { base: "replace" } }}
    >
      <Button>Replaced base classes</Button>
    </ThemeProvider>
  );
}
```

## 65: What does the clearTheme prop do?

`clearTheme` removes theme values that the base theme or a parent provider would otherwise supply. It accepts a boolean for a whole section or a partial object that mirrors the theme shape. Use it when you want a component to lose the default styling for one part.

## 66: How do nested ThemeProvider components combine their values?

When a provider sits inside another provider and `root` is not set, the inner provider merges its `theme`, `props`, `clearTheme` and `applyTheme` with the outer values. The theme values are merged with `tailwind-merge`, so conflicting classes resolve in favor of the inner value. The outer provider still controls everything the inner one does not change.

## 67: When do you use root on a nested ThemeProvider?

Use `root` when a section of the page should not inherit anything from the outer provider. For example, a marketing landing page inside an app shell may need its own palette and default props. Without `root`, the outer values would leak into that section.

```tsx
import { ThemeProvider } from "flowbite-react";
import type { ReactNode } from "react";

export function MarketingSection({ children }: { children: ReactNode }) {
  return (
    <ThemeProvider
      root
      theme={{ button: { color: { brand: "bg-rose-600 text-white" } } }}
    >
      {children}
    </ThemeProvider>
  );
}
```

## 68: How do you set default props for every component below a provider?

The `props` prop on `ThemeProvider` takes partial props keyed by component name. Each entry is merged into the props of that component below the provider. This is handy for defaults such as the button color on one page, without repeating them on every element.

```tsx
import { Button, ThemeProvider } from "flowbite-react";

export function SettingsPage() {
  return (
    <ThemeProvider props={{ button: { color: "alternative" } }}>
      <Button>Save</Button>
    </ThemeProvider>
  );
}
```

## 69: How do you build a custom theme for your brand?

Start from the default theme shape, write only the keys you change, and pass the object through `createTheme`. Then give it to `ThemeProvider` at the top of the app. Adding a custom color key, as shown, lets you use `color="brand"` on a Button.

```tsx
// theme.ts
import { createTheme } from "flowbite-react";

export const acmeTheme = createTheme({
  button: {
    color: {
      brand:
        "bg-violet-700 text-white hover:bg-violet-800 focus:ring-violet-300",
    },
  },
});
```

```tsx
// app.tsx
import { Button, ThemeProvider } from "flowbite-react";
import { acmeTheme } from "./theme";

export function App() {
  return (
    <ThemeProvider theme={acmeTheme}>
      <Button color="brand">Get started</Button>
    </ThemeProvider>
  );
}
```

## 70: How do you turn on dark mode with the ThemeModeScript component?

Render `ThemeModeScript` in the head of the document. It sets the `dark` class on the `html` element from the stored mode, or from the system setting when the mode is `auto`. Pass `defaultMode` if you want something other than `auto` for first-time visitors.

```tsx
import { ThemeModeScript } from "flowbite-react";
import type { ReactNode } from "react";

export function Document({ children }: { children: ReactNode }) {
  return (
    <html lang="en">
      <head>
        <ThemeModeScript defaultMode="light" />
      </head>
      <body>{children}</body>
    </html>
  );
}
```

## 71: What does the getThemeModeScript helper return?

It returns the script as a string, not as a React element. Use it when you need to inject the script in a way that `ThemeModeScript` does not cover, such as a server-rendered template that builds the head by hand. The string accepts the same options as the component, such as `defaultMode` and `localStorageKey`.

## 72: How do you call initThemeMode on the client?

`initThemeMode` runs the same logic as the script, once, in the browser. It reads the stored mode and sets or removes the `dark` class on `html`. Call it from client code when you do not render the script tag, for example in a single-page app entry file.

```ts
import { initThemeMode } from "flowbite-react";

initThemeMode({ defaultMode: "auto" });
```

## 73: How do you switch dark mode from your own button with useThemeMode?

Call `useThemeMode` in a client component and use its `toggleMode` or `setMode` function. The hook also returns `computedMode`, which is the mode that is applied after resolving `auto`. Render your icon from `computedMode`, so the icon matches what the user sees.

```tsx
"use client";

import { useThemeMode } from "flowbite-react";

export function ModeButton() {
  const { computedMode, toggleMode } = useThemeMode();

  return (
    <button type="button" onClick={toggleMode}>
      {computedMode === "dark" ? "Switch to light" : "Switch to dark"}
    </button>
  );
}
```

## 74: How does the dark mode setup differ between Tailwind v3 and v4?

The mode script adds the class `dark` to `html` in both versions. For v3 the class can carry a `prefix`, and the script adds the prefix when you pass it. Tailwind v4 uses the `dark` variant defined in CSS, so the `dark:` classes only match when the variant points at the class that the script sets.

```ts
import { getThemeModeScript } from "flowbite-react";

const script = getThemeModeScript({ version: 3, prefix: "tw-" });
```

## 75: How do you keep the theme mode in sync across browser tabs?

The mode script listens for `storage` events on the localStorage key. When one tab changes the mode, the other tabs update their `dark` class without a reload. The key defaults to `flowbite-theme-mode`, so you only need to set it when you rename the key.

## 76: How do you build a sign-up form with Flowbite React fields?

Combine `Label`, `TextInput`, `Checkbox` and `Button` inside a native `form`. Keep the labels tied to the inputs with `htmlFor` and `id`, and let the browser handle `required` and `type` validation. Handle the submit event in your own code, because Flowbite components do not manage form state.

```tsx
import { Button, Checkbox, Label, TextInput } from "flowbite-react";
import type { FormEvent } from "react";

export function SignUpForm() {
  function handleSubmit(event: FormEvent<HTMLFormElement>) {
    event.preventDefault();
    const data = new FormData(event.currentTarget);
    console.log(data.get("email"));
  }

  return (
    <form onSubmit={handleSubmit} className="flex max-w-md flex-col gap-4">
      <div>
        <Label htmlFor="email" className="mb-2 block">
          Email
        </Label>
        <TextInput id="email" name="email" type="email" required />
      </div>
      <div className="flex items-center gap-2">
        <Checkbox id="newsletter" name="newsletter" />
        <Label htmlFor="newsletter">Send me updates</Label>
      </div>
      <Button type="submit">Create account</Button>
    </form>
  );
}
```

## 77: How do you show a validation error with HelperText?

`HelperText` is a paragraph for hints and messages, and its `color` prop accepts the same state colors as other inputs, such as `failure`. Place it under the field it describes, and use the same message in your validation logic. Show it only after the user has interacted with the field, so the form does not start in an error state.

```tsx
import { HelperText, Label, TextInput } from "flowbite-react";

export function UsernameField({ error }: { error?: string }) {
  return (
    <div>
      <Label htmlFor="username" className="mb-2 block">
        Username
      </Label>
      <TextInput id="username" color={error ? "failure" : undefined} />
      {error ? <HelperText color="failure">{error}</HelperText> : null}
    </div>
  );
}
```

## 78: How do you control a Modal from a button in another component?

Keep the `show` state in the parent that owns the button and the modal, and pass the setter down. A child component can call a callback prop to open the modal. This keeps the modal as a single instance, which avoids duplicate dialogs when the same action appears in several places.

## 79: How do you give a Dropdown a custom trigger?

Use the `renderTrigger` prop. It receives the dropdown theme and must return a React element, which becomes the trigger. Use this when the trigger should be an icon, an avatar or a styled element instead of the default button.

```tsx
import { Avatar, Dropdown, DropdownItem } from "flowbite-react";

export function UserMenu() {
  return (
    <Dropdown
      inline
      renderTrigger={() => <Avatar rounded alt="Ada" img="/ada.jpg" />}
    >
      <DropdownItem>Profile</DropdownItem>
      <DropdownItem>Sign out</DropdownItem>
    </Dropdown>
  );
}
```

## 80: How do you track the active tab in Tabs?

Use the `onActiveTabChange` callback on `Tabs` to receive the index of the selected tab. Store that index in state when you need to sync it with the URL or another part of the page. Mark the starting tab with `active` on its `TabItem`.

```tsx
import { TabItem, Tabs } from "flowbite-react";
import { useState } from "react";

export function ReportTabs() {
  const [tab, setTab] = useState(0);

  return (
    <>
      <p className="mb-2 text-sm">Selected tab: {tab}</p>
      <Tabs onActiveTabChange={setTab}>
        <TabItem active title="Summary">
          Summary
        </TabItem>
        <TabItem title="Details">Details</TabItem>
      </Tabs>
    </>
  );
}
```

## 81: How do you make the Navbar menu open and close on mobile?

`NavbarToggle` and `NavbarCollapse` work together. The toggle button is shown on small screens, and the collapse section shows or hides the links based on the menu state. The navbar manages that state for you when you use these components inside a `Navbar`.

```tsx
import {
  Navbar,
  NavbarBrand,
  NavbarCollapse,
  NavbarLink,
  NavbarToggle,
} from "flowbite-react";

export function MobileNav() {
  return (
    <Navbar>
      <NavbarBrand href="/">Acme</NavbarBrand>
      <NavbarToggle />
      <NavbarCollapse>
        <NavbarLink href="/docs" active>
          Docs
        </NavbarLink>
        <NavbarLink href="/blog">Blog</NavbarLink>
      </NavbarCollapse>
    </Navbar>
  );
}
```

## 82: How do you connect Pagination to a data list?

Store the current page in state, slice your data for that page, and pass the page to `Pagination`. The `onPageChange` callback updates the state, and the list re-renders. Compute `totalPages` from the item count and the page size.

```tsx
import { Pagination } from "flowbite-react";
import { useState } from "react";

const PAGE_SIZE = 10;

export function PagedList({ items }: { items: string[] }) {
  const [page, setPage] = useState(1);
  const totalPages = Math.ceil(items.length / PAGE_SIZE);
  const visible = items.slice((page - 1) * PAGE_SIZE, page * PAGE_SIZE);

  return (
    <>
      <ul>
        {visible.map((item) => (
          <li key={item}>{item}</li>
        ))}
      </ul>
      <Pagination
        currentPage={page}
        totalPages={totalPages}
        onPageChange={setPage}
      />
    </>
  );
}
```

## 83: How do you use the table layout of Pagination?

Set `layout` to `"table"`, and pass `itemsPerPage` and `totalItems` along with `currentPage` and `onPageChange`. The table layout is meant for data tables, where the number of rows per page is part of the control. Compute the visible rows from the same page state in your component.

## 84: How do you build a Sidebar with links and an active item?

Use `SidebarItem` with `href` for each link, and mark the current page with `active`. Group related links in a `SidebarItemGroup`, and use `icon` to show an icon before the label. Check the active state against the current route in your framework, not by hand.

```tsx
import {
  Sidebar,
  SidebarItem,
  SidebarItemGroup,
  SidebarItems,
} from "flowbite-react";

export function AppSidebar({ path }: { path: string }) {
  return (
    <Sidebar aria-label="Main navigation">
      <SidebarItems>
        <SidebarItemGroup>
          <SidebarItem href="/dashboard" active={path === "/dashboard"}>
            Dashboard
          </SidebarItem>
          <SidebarItem href="/projects" active={path === "/projects"}>
            Projects
          </SidebarItem>
        </SidebarItemGroup>
      </SidebarItems>
    </Sidebar>
  );
}
```

## 85: How do you show a Toast after a successful save?

Set a flag in state after the save finishes, and render the `Toast` only while the flag is true. Let the `ToastToggle` clear the flag through `onDismiss`. This keeps the toast tied to the event that caused it.

```tsx
import { Button, Toast, ToastToggle } from "flowbite-react";
import { useState } from "react";

export function SaveWithToast() {
  const [saved, setSaved] = useState(false);

  return (
    <>
      <Button onClick={() => setSaved(true)}>Save</Button>
      {saved ? (
        <Toast>
          <div className="text-sm">Changes saved.</div>
          <ToastToggle onDismiss={() => setSaved(false)} />
        </Toast>
      ) : null}
    </>
  );
}
```

## 86: How do you add a Tooltip to a Button?

Wrap the element in `Tooltip` and pass the text as `content`. Use the default hover trigger for most controls, and switch to `trigger="click"` on touch-heavy screens. Do not put the only label of a control inside a tooltip, because the text is hidden until the user hovers or clicks.

```tsx
import { Button, Tooltip } from "flowbite-react";

export function ShareButton() {
  return (
    <Tooltip content="Copy link" placement="top">
      <Button color="light">Share</Button>
    </Tooltip>
  );
}
```

## 87: How do you test a Flowbite React component with Testing Library?

Render the component and query it by role and name, the same way you would for any React component. Flowbite components render plain HTML with accessible roles, so `getByRole` works for buttons, inputs and dialogs. Test the behavior you own, such as the callback that the button calls, instead of the Tailwind classes.

```tsx
import { Button } from "flowbite-react";
import { fireEvent, render, screen } from "@testing-library/react";
import { expect, it, vi } from "vitest";

it("calls onClick when the button is pressed", () => {
  const onClick = vi.fn();
  render(<Button onClick={onClick}>Save</Button>);

  fireEvent.click(screen.getByRole("button", { name: "Save" }));

  expect(onClick).toHaveBeenCalledTimes(1);
});
```

## 88: Why do Flowbite components lose their styles in production?

The usual cause is that Tailwind never generated the CSS for the Flowbite classes. Check that the class list file exists after the build, and that the Tailwind setup points at it. Run `flowbite-react build` in the build pipeline, or let the bundler plugin do it.

## 89: What causes Flowbite classes to be missing in Tailwind v4?

The most common cause is a wrong `@source` path. The path is relative to the CSS file, so moving the stylesheet breaks it. Open the CSS file and confirm that the path leads to `.flowbite-react/class-list.json`, then rebuild.

## 90: How do you run the class list build in a CI pipeline?

Add the build command as a step before the Tailwind build or the app build. This makes the class list exist when the CI environment starts from a clean checkout, because the generated file is in the output folder and not in version control. The command is the same one you run locally.

```bash
npx flowbite-react build
npm run build
```

## 91: Why do theme overrides sometimes conflict with default classes?

Flowbite merges theme strings with `tailwind-merge`, so when two classes conflict, the later one wins. If an override does not apply, the base class may come from a different Tailwind utility family. Use `applyTheme` set to `"replace"` for that key, or override the class that actually conflicts.

## 92: How do you use Datepicker with a form library?

Treat the `Datepicker` as a controlled input. Pass the `value` from your form state, and call `setValue` in `onChange`. Validation rules for the date belong to your form library, and the Datepicker only reports the chosen date.

```tsx
import { Datepicker } from "flowbite-react";
import { Controller, useForm } from "react-hook-form";

type Form = { dueDate: Date | null };

export function TaskDate() {
  const { control } = useForm<Form>({ defaultValues: { dueDate: null } });

  return (
    <Controller
      name="dueDate"
      control={control}
      render={({ field }) => (
        <Datepicker value={field.value} onChange={field.onChange} />
      )}
    />
  );
}
```

## 93: What does initialFocus do on Modal?

`initialFocus` sets which element receives focus when the modal opens. It accepts an index of a focusable element or a ref to the element. Set it when the first control is not the right place to start, such as a confirmation button in a destructive dialog that should stay unfocused.

## 94: What does the onClose handler of Drawer need to do?

`onClose` is a required prop, so the Drawer always has a way to ask its parent to close. The handler should set your `open` state to `false`. The Drawer does not change its own state, so the parent stays the source of truth.

## 95: How do you build a Breadcrumb for a page?

Wrap the path in `Breadcrumb` and add one `BreadcrumbItem` per level, with `href` on each link except the current page. Use the route data from your framework to build the items, so the trail stays correct when the route changes.

```tsx
import { Breadcrumb, BreadcrumbItem } from "flowbite-react";

export function ProjectCrumbs() {
  return (
    <Breadcrumb>
      <BreadcrumbItem href="/">Home</BreadcrumbItem>
      <BreadcrumbItem href="/projects">Projects</BreadcrumbItem>
      <BreadcrumbItem>Website redesign</BreadcrumbItem>
    </Breadcrumb>
  );
}
```

## 96: How do you show a required-field hint with HelperText and Label?

Put the hint in a `HelperText` directly after the input, and link the two with the input's `aria-describedby` attribute. The helper text does not connect to the input by itself, so the attribute is what screen readers use to announce it. Keep the hint short and specific.

```tsx
import { HelperText, Label, TextInput } from "flowbite-react";

export function PasswordField() {
  return (
    <div>
      <Label htmlFor="password" className="mb-2 block">
        Password
      </Label>
      <TextInput
        id="password"
        type="password"
        aria-describedby="password-hint"
        required
      />
      <HelperText id="password-hint">At least 12 characters.</HelperText>
    </div>
  );
}
```

## 97: What does the alwaysOpen prop change in Accordion?

By default, opening one panel closes the others. Setting `alwaysOpen` lets the user keep several panels open at once. Use it when the sections are independent, such as settings groups, and keep the default when the user should focus on one answer at a time.

## 98: What does the migrate command do?

The migrate command runs code transformations that update older Flowbite React code to current patterns. The compound component transformer, for example, rewrites dot notation such as `Accordion.Panel` into flat names such as `AccordionPanel`. Run it on a branch, review the diff, and then run the tests.

```bash
npx flowbite-react migrate
```

## 99: Which compound names does the migration map to flat names?

The transformer's map covers many components, such as `Accordion.Title` to `AccordionTitle`, `Avatar.Group` to `AvatarGroup`, `Modal.Header` to `ModalHeader` and `Navbar.Link` to `NavbarLink`. Check your imports after running it, because the new names must be imported from the package root.

## 100: How do you debug a ThemeProvider value that does not apply?

Check whether an outer provider or a `root` flag is changing the value. Log the output of `useThemeProvider` inside the component to see the merged theme, props and `applyTheme` values. Then fix the provider that sets the wrong value, rather than adding a second override.

```tsx
import { useThemeProvider } from "flowbite-react";

export function ThemeDebug() {
  const provider = useThemeProvider();
  console.log(provider.theme, provider.applyTheme, provider.clearTheme);
  return null;
}
```

# Advanced Questions (101-150)

## 101: How does Flowbite React merge class names from the theme?

The package has a `tailwind-merge` helper, and it bundles two versions of the library, one for each major Tailwind line. When a theme value is merged over a base value, the helper removes classes that conflict, so the last utility in each group wins. This is why a small override such as `bg-rose-600` replaces the default background instead of adding a second one.

## 102: How does theme resolution work internally?

The `resolveTheme` function takes a base theme and a list of custom themes, then deep merges them in order. It also applies `clearTheme` and `applyTheme` modifications after the merge. A memoized wrapper caches the result, so the same inputs do not trigger a new merge on every render.

## 103: Why does ThemeProvider memoize its context value?

`ThemeProvider` builds its context value inside `useMemo`, and the dependencies include the parent's values. Without memoization, every render of the provider would create a new object, and every consumer would re-render even when nothing changed. The memo keeps the context stable as long as the props stay the same.

## 104: Why do the theme props need stable references?

The provider compares its dependencies by reference, so a new object literal on every render causes a new context value. Move static theme objects to module scope, as with `createTheme` output in a separate file. In a component that builds the theme from state, a memoized object or the library's `useStableMemo` helper keeps the value steady.

## 105: How does useStableMemo differ from useMemo?

`useStableMemo` compares its dependency list with a deep equality check instead of reference equality. The value is recalculated only when the dependencies differ in content. This suits theme objects that are rebuilt on each render with the same values.

## 106: What does sideEffects: false in the package mean for bundle size?

It tells bundlers that importing a module does not run code that must be kept, so unused exports can be removed. Combined with named imports, this lets the bundler drop components your app never renders. The Next.js wrapper adds the package to `optimizePackageImports`, which makes the same effect work for barrel imports in Next.js builds.

## 107: How does the class list keep the CSS bundle small?

The class list contains only the class names that Flowbite components can emit, and Tailwind generates CSS for those names and for the classes in your own files. Tailwind does not ship the full utility set for every name in the library, so the final stylesheet contains what the project uses. The trade-off is that a new component or theme class needs the list to be rebuilt before Tailwind sees it.

## 108: What is the prefix option in config.json and in the mode script?

`prefix` is a string added before class names that the tooling generates, for example in the mode script class for Tailwind v3. Use it when your Tailwind config also uses a prefix, so the `dark` class matches your utilities. An empty string means no prefix, which is the default.

## 109: What does the rsc flag in config.json tell the CLI?

The `rsc` flag is a project setting that the CLI reads, and it defaults to `true` in the generated config. It is meant to describe whether the project uses React Server Components. Set it to match your app, and check the CLI output if you are unsure how the setting changes generated files.

## 110: How does the mode script avoid a flash of the wrong theme?

It runs inline in the document head, before the body is parsed. It reads the stored mode from `localStorage`, resolves `auto` through `matchMedia`, and sets the `dark` class on `html` in the same tick. By the time the first paint happens, the class is already present.

## 111: How does the mode script react to a system theme change in auto mode?

It adds a `change` listener to the `prefers-color-scheme` media query. When the operating system switches theme, the listener re-reads the stored mode and updates the class only if the mode is `auto`. Users who picked `light` or `dark` keep their choice.

## 112: Why does the mode script check for window and localStorage?

The script runs on the server during rendering and in environments without storage, so it guards those accesses. The package also has an `isClient` helper for the same reason. Code that touches `window` in a render path must follow the same guard, or it fails during server rendering.

## 113: How do the floating components position their popups?

Dropdown, Tooltip and Popover use the package's floating hook, which wraps `@floating-ui/react`. The hook measures the trigger and the popup, then places the popup according to the placement and collision rules. You get consistent positioning without writing your own calculations.

## 114: What accessibility features does Modal give you out of the box?

The `initialFocus` prop chooses which element receives focus when the dialog opens, and it accepts an index or a ref. The `dismissible` setting controls whether outside clicks and the escape key close it. You still need a visible title in `ModalHeader`, and you should confirm in the browser that focus returns to the trigger after the dialog closes.

## 115: How do you give an icon-only Button an accessible name?

Add an `aria-label` to the Button, because the icon has no text for a screen reader. Keep the label short and describe the action, such as "Close menu" rather than "X". Test the control with a screen reader or with the accessibility tree in the browser.

```tsx
import { Button } from "flowbite-react";
import { HiX } from "react-icons/hi";

export function CloseButton({ onClose }: { onClose: () => void }) {
  return (
    <Button color="light" aria-label="Close menu" onClick={onClose}>
      <HiX className="h-5 w-5" />
    </Button>
  );
}
```

## 116: How does Dropdown typeahead work?

The `enableTypeAhead` prop lets the user jump to a menu item by typing its first letters while the menu is open. This follows the keyboard pattern that users expect from native menus. Enable it for long lists, and keep item labels distinct so the matches are clear.

## 117: How do the Datepicker language and weekStart props affect the calendar?

`language` sets the locale used for month and weekday names. `weekStart` sets which day starts the week, using the `WeekStart` enum. Pass the same language your app uses for dates, so the calendar and the rest of the UI agree.

## 118: How do you lazy load a heavy Flowbite component in Next.js?

Use `next/dynamic` to import the component only when it is needed. Set `ssr: false` for components that depend on browser APIs, such as a date picker that reads the current locale. This keeps the first page load smaller when the component is below the fold or behind a click.

```tsx
import dynamic from "next/dynamic";

const Datepicker = dynamic(
  () => import("flowbite-react").then((mod) => mod.Datepicker),
  { ssr: false },
);

export function BookingForm() {
  return <Datepicker />;
}
```

## 119: How do you keep imports small in a large app?

Import named components from the package root, as the package is set up for tree shaking. Avoid importing the whole theme module when you need one component, and avoid barrel files in your own code that re-export everything. Measure the result with your bundler's report, because the savings depend on the rest of the app.

## 120: What are the trade-offs of deep merging theme values?

Deep merging lets you change one class in a large theme without copying the rest of it. The cost is that the final value of a key depends on every provider above it, which is harder to trace during debugging. Keep the number of nested providers small, and use `root` where a section needs isolation.

## 121: How would you build a design-system layer on top of Flowbite React?

Create one theme module with `createTheme`, one wrapper component for providers, and a set of thin components that set brand defaults through `props`. Other teams then import your wrappers rather than the raw components. This keeps brand decisions in one place, and it keeps the upgrade path to new Flowbite releases short.

## 122: What should you check when you upgrade Flowbite React to a new minor version?

Read the release notes for changed props, renamed components and theme keys. Run the migrate command on a branch, then review the diff and the visual output of the main screens. Because the package still describes itself as pre-release, test every upgrade before it goes to production.

## 123: How do you move a project from Tailwind v3 config to v4 with Flowbite React?

Replace the JavaScript config setup with the CSS setup. Add the Flowbite plugin import and the `@source` line to the main stylesheet, then remove the old `content` and `plugins` entries. Run `flowbite-react setup tailwindcss` after the change, and check that the generated class list is picked up by the build.

## 124: How do you avoid XSS when you render user content inside an Alert or Toast?

Flowbite components render their children as React nodes, so plain text is escaped by React. The risk comes from props such as `dangerouslySetInnerHTML` or from HTML strings that you pass to a component. Keep user input as text, and sanitize any rich content before you render it.

## 125: What happens when a ThemeProvider has no parent provider?

The provider uses only the values it receives, and the component uses the base theme for anything it does not override. There is no error for a missing parent, because the context value is created from the provider's own props. A component rendered without any provider still works with the package's default theme.

## 126: How would you set up a white-label app with two brands in Flowbite React?

Build one theme per brand with `createTheme`, and keep each theme in its own module. At the app root, choose the theme from the tenant and pass it to a single `ThemeProvider`. Shared components stay the same, so only the theme object changes per brand.

```tsx
import { createTheme, ThemeProvider } from "flowbite-react";
import type { ReactNode } from "react";

const brands = {
  acme: createTheme({ button: { color: { brand: "bg-sky-700 text-white" } } }),
  globex: createTheme({
    button: { color: { brand: "bg-amber-600 text-white" } },
  }),
};

export function BrandProvider({
  tenant,
  children,
}: {
  tenant: keyof typeof brands;
  children: ReactNode;
}) {
  return <ThemeProvider theme={brands[tenant]}>{children}</ThemeProvider>;
}
```

## 127: How do you persist a user's dark mode choice across visits in a dashboard?

Use `useThemeMode` to set the mode, and rely on the default `localStorage` key so the choice survives reloads. Render `ThemeModeScript` in the head so the saved choice applies before the page paints. If your app stores preferences on the server too, sync the saved value into `setMode` after login.

## 128: How do you structure a Next.js App Router app that uses Flowbite React?

Keep the root layout as a server component, and move `ThemeProvider` and `ThemeModeScript` into client or head-level files. Import Flowbite components where they are used, and mark only the components with state as client components. This keeps the server output small and still lets the UI use Flowbite's hooks.

## 129: How do you migrate a Vite app from Tailwind v3 to v4 with Flowbite React?

Upgrade Tailwind and remove the v3 config file, then move the Flowbite import and the `@source` line into the main stylesheet. Run `flowbite-react setup tailwindcss` to confirm the wiring, and check dark mode because `dark:` variants need the v4 setup. Review every page after the change, because spacing and border defaults changed between the Tailwind versions.

## 130: When would you choose Flowbite React over the vanilla Flowbite library?

Choose Flowbite React when the app is already built with React and you want typed props, controlled state and React event handling. Choose the vanilla library for server-rendered pages without React, or for a site that needs only a few interactive pieces. Check that the components you need exist in Flowbite React before you commit.

## 131: How would you choose between Flowbite React and a headless library such as Radix UI?

Flowbite React gives you styled components that match the Flowbite design, and you customize them through the theme. A headless library gives you behavior and accessibility, and you write all the styling yourself. Choose Flowbite React for a fast, consistent visual system, and choose a headless library when the design must be fully custom.

## 132: Why does the library use flat component names, and what should a new codebase do?

Flat names make each component a single import, which is easier for bundlers and for search. A new codebase should import the flat names from the start, and an old codebase should run the migrate command to convert the dot notation. Do not mix both styles in the same file, because the migration tool may not rewrite a mixed file cleanly.

## 133: When do you override a theme globally, and when do you override one component?

Override globally when the change is a brand decision, such as the primary color or the corner radius, because every component should follow it. Override one component through its `theme` prop when only one place needs a different style. A global change keeps the design consistent, and a local change avoids touching the shared theme for a one-off.

## 134: What is a common pitfall when building a theme inside a component?

The theme object is rebuilt on each render, so the provider sees a new reference and recalculates its merge. Move the theme to module scope when it does not depend on props or state. When it does depend on state, memoize it so the provider does not re-merge on every keystroke.

## 135: Why might a new class not appear after you edit a component?

The class list is generated, so a class you add to a theme string may not be in the list until the build or dev command runs again. Tailwind also reads the list only when it rebuilds, so a stale list can hide the new class. Restart the dev command or run `flowbite-react build`, then check the CSS output.

## 136: How do you keep a page with many Datepickers fast?

Render Datepickers only when they are visible, such as inside a modal or an expanded panel. Pass `inline` only where the calendar should always show, because each open calendar costs layout work. Keep the `value` and `onChange` handlers stable, so the inputs do not re-render for unrelated state changes.

## 137: How do you handle a large Table with many rows?

Paginate the data on the server or slice it on the client before you pass it to the table. Rendering thousands of `TableRow` elements at once slows down the page, even with striped or hoverable styles. For very large data, use a virtualized list or a dedicated data grid.

## 138: How do you check color contrast with custom theme colors?

Pick each brand color with a contrast checker against the text color used on it, and aim for at least the WCAG AA ratio for normal text. Check the hover and focus states, because they often use a lighter or darker shade. Test the dark mode colors separately, since the same token can fail on a dark background.

## 139: How do you make the DarkThemeToggle accessible?

The toggle is a button, so give it a clear name that describes the action. Use the `aria-label` prop if the icon is the only text, and keep the label in sync with the current mode. Test that keyboard users can reach and activate it with the Tab key and the Enter key.

## 140: How do you test dark mode toggling in Vitest or Jest?

The mode script and `useThemeMode` read `window.matchMedia` and `localStorage`, so the test environment must provide them. Mock `matchMedia` before rendering, clear `localStorage` between tests, and check the `dark` class on `document.documentElement`. Then click the toggle and assert the class changed.

```tsx
import { DarkThemeToggle } from "flowbite-react";
import { fireEvent, render, screen } from "@testing-library/react";
import { beforeEach, expect, it, vi } from "vitest";

beforeEach(() => {
  localStorage.clear();
  document.documentElement.classList.remove("dark");
  vi.stubGlobal("matchMedia", (query: string) => ({
    matches: false,
    media: query,
    addEventListener: vi.fn(),
    removeEventListener: vi.fn(),
  }));
});

it("adds the dark class when toggled", () => {
  render(<DarkThemeToggle />);

  fireEvent.click(screen.getByRole("button"));

  expect(document.documentElement.classList.contains("dark")).toBe(true);
});
```

## 141: What are the pitfalls of snapshot tests with Flowbite components?

Snapshots include every Tailwind class, so a theme change or a version upgrade breaks many snapshots at once. Use snapshots for structure in small components, and use behavior tests for interactions. When a snapshot changes because of styling, review the diff and update it on purpose.

## 142: What is a checklist for components that render without styles in production?

Confirm the class list file exists in the build output, and that the Tailwind setup points to it. Check that the CSS file contains the classes you expect, and that the setup for your Tailwind version is present. Finally, compare the development and production builds, because a missing plugin usually shows up only in production.

## 143: How do you avoid a hydration warning with ThemeModeScript in Next.js?

The script changes the `class` attribute of `html` before React hydrates, so React can report a mismatch. Add `suppressHydrationWarning` to the `html` element to tell React that the difference is expected. Keep that attribute on the root `html` element only.

```tsx
import type { ReactNode } from "react";

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="en" suppressHydrationWarning>
      <body>{children}</body>
    </html>
  );
}
```

## 144: Why does a nested theme override not change a child component?

The child may sit under a provider with `root` set, which resets the inherited values. Another cause is that a closer provider sets `clearTheme` for that key, which removes the value you expected. Use `useThemeProvider` inside the child to inspect the values that actually reached it.

## 145: Why does dark: not apply in Tailwind v4 after you enable Flowbite dark mode?

Tailwind v4 needs to know that the `dark` variant means the `dark` class on an ancestor, and that setup lives in CSS. If the variant is still the default media query, `dark:` follows the operating system and ignores the class the mode script sets. Add a custom `dark` variant that matches the class, as Tailwind documents for v4.

```css
@import "tailwindcss";
@custom-variant dark (&:where(.dark, .dark *));
```

## 146: How do you protect your app from breaking changes in a pre-release library?

Pin the exact version in `package.json` instead of using a range, so an install does not pick up a new release on its own. Read the changelog before each upgrade, and run your visual and interaction tests. Keep the upgrade in its own pull request, so a regression is easy to find and roll back.

## 147: How do you write a custom component that accepts theme props?

Extend the component props with `ThemingProps` for the theme shape of your component, and pass the `theme`, `clearTheme` and `applyTheme` props through to the base Flowbite component. Keep the base theme objects typed, so your component stays compatible with the rest of the library. This pattern lets your wrapper follow the same override rules as the built-in components.

```tsx
import { Button } from "flowbite-react";
import type { ComponentProps } from "react";

type PrimaryButtonProps = ComponentProps<typeof Button>;

export function PrimaryButton(props: PrimaryButtonProps) {
  return <Button color="blue" {...props} />;
}
```

## 148: What does WithoutThemingProps do in the package types?

It removes the `theme`, `clearTheme` and `applyTheme` keys from a props type, so you can describe the non-theme props of a component. Flowbite uses it when it builds the default props for each component inside a provider. Use the same type when you write a wrapper that should not accept theme overrides.

## 149: Which types should you use for a typed theme object?

Use `createTheme` to type a theme literal, because the function gives you autocomplete on the theme shape. Let the editor show the valid keys for each component instead of guessing them. The theme type declarations live inside the package's `types` module and are not re-exported from the root, so do not import them from `flowbite-react` directly.

## 150: How would you evaluate Flowbite React for a production project?

Start with the components your app needs and check that each one exists and has the props you use. Build a small spike with your Tailwind version, your bundler and dark mode, then measure the CSS and JavaScript output. Because the package describes itself as pre-release, also check the release cadence, the issue tracker and the migration story before you commit.
