# Fluent UI Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions and answers about Fluent UI React: 50 easy, 50 moderate and 50 advanced. The answers target Fluent UI React v9, the `@fluentui/react-components` package, version 9.75.3. The legacy v8 package (`@fluentui/react`) appears only where it matters for migration.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Fluent UI React?](#1-what-is-fluent-ui-react)
- [2: What is the difference between Fluent UI v8 and v9?](#2-what-is-the-difference-between-fluent-ui-v8-and-v9)
- [3: How do you install Fluent UI React v9?](#3-how-do-you-install-fluent-ui-react-v9)
- [4: What does FluentProvider do?](#4-what-does-fluentprovider-do)
- [5: How do you apply a built-in theme with FluentProvider?](#5-how-do-you-apply-a-built-in-theme-with-fluentprovider)
- [6: What is webDarkTheme and how do you switch themes at runtime?](#6-what-is-webdarktheme-and-how-do-you-switch-themes-at-runtime)
- [7: What is teamsLightTheme used for?](#7-what-is-teamslighttheme-used-for)
- [8: What are design tokens in Fluent UI?](#8-what-are-design-tokens-in-fluent-ui)
- [9: How do you read a design token in your own styles?](#9-how-do-you-read-a-design-token-in-your-own-styles)
- [10: What is Griffel?](#10-what-is-griffel)
- [11: How do you create component styles with makeStyles?](#11-how-do-you-create-component-styles-with-makestyles)
- [12: What is the difference between makeStyles and inline styles in Fluent UI?](#12-what-is-the-difference-between-makestyles-and-inline-styles-in-fluent-ui)
- [13: What are the appearance values of the Button component?](#13-what-are-the-appearance-values-of-the-button-component)
- [14: How do you set the size and an icon on a Button?](#14-how-do-you-set-the-size-and-an-icon-on-a-button)
- [15: What are the Text components Title1, Subtitle1 and Body1 used for?](#15-what-are-the-text-components-title1-subtitle1-and-body1-used-for)
- [16: How do you build a labeled input with Field and Input?](#16-how-do-you-build-a-labeled-input-with-field-and-input)
- [17: How do you render a Checkbox and read its value?](#17-how-do-you-render-a-checkbox-and-read-its-value)
- [18: How do you use a Switch component?](#18-how-do-you-use-a-switch-component)
- [19: Where do Fluent icons come from?](#19-where-do-fluent-icons-come-from)
- [20: How do you build a dropdown menu with Menu, MenuTrigger and MenuItem?](#20-how-do-you-build-a-dropdown-menu-with-menu-menutrigger-and-menuitem)
- [21: What does the Tooltip component do and what is its relationship prop?](#21-what-does-the-tooltip-component-do-and-what-is-its-relationship-prop)
- [22: How do you show a loading state with Spinner?](#22-how-do-you-show-a-loading-state-with-spinner)
- [23: How do you show a user with Avatar and Persona?](#23-how-do-you-show-a-user-with-avatar-and-persona)
- [24: How do you structure content with Card and CardHeader?](#24-how-do-you-structure-content-with-card-and-cardheader)
- [25: How do you build tabs with TabList and Tab?](#25-how-do-you-build-tabs-with-tablist-and-tab)
- [26: How is a Dialog structured in Fluent UI v9?](#26-how-is-a-dialog-structured-in-fluent-ui-v9)
- [27: How do you control whether a Dialog is open?](#27-how-do-you-control-whether-a-dialog-is-open)
- [28: How do you use the Textarea component?](#28-how-do-you-use-the-textarea-component)
- [29: What is the SearchBox component for?](#29-what-is-the-searchbox-component-for)
- [30: How do you build a single-select list with Dropdown and Option?](#30-how-do-you-build-a-single-select-list-with-dropdown-and-option)
- [31: When should you use Combobox instead of Dropdown?](#31-when-should-you-use-combobox-instead-of-dropdown)
- [32: How do RadioGroup and Radio work together?](#32-how-do-radiogroup-and-radio-work-together)
- [33: What is the Label component and when do you use it alone?](#33-what-is-the-label-component-and-when-do-you-use-it-alone)
- [34: How do you show an inline status message with MessageBar?](#34-how-do-you-show-an-inline-status-message-with-messagebar)
- [35: How do you build a toolbar with Toolbar, ToolbarButton and ToolbarDivider?](#35-how-do-you-build-a-toolbar-with-toolbar-toolbarbutton-and-toolbardivider)
- [36: How do you show a loading placeholder with Skeleton and SkeletonItem?](#36-how-do-you-show-a-loading-placeholder-with-skeleton-and-skeletonitem)
- [37: How do you build an expandable section with Accordion?](#37-how-do-you-build-an-expandable-section-with-accordion)
- [38: How do you build a breadcrumb trail?](#38-how-do-you-build-a-breadcrumb-trail)
- [39: How do you render a table with Table, TableHeader and TableRow?](#39-how-do-you-render-a-table-with-table-tableheader-and-tablerow)
- [40: How do you show progress with ProgressBar?](#40-how-do-you-show-progress-with-progressbar)
- [41: How do you use Popover with a trigger?](#41-how-do-you-use-popover-with-a-trigger)
- [42: How do you create a link with the Link component?](#42-how-do-you-create-a-link-with-the-link-component)
- [43: What does the Divider component do?](#43-what-does-the-divider-component-do)
- [44: How do the Text props size, weight and truncate work?](#44-how-do-the-text-props-size-weight-and-truncate-work)
- [45: What is the useId hook used for in Fluent UI?](#45-what-is-the-useid-hook-used-for-in-fluent-ui)
- [46: How do the contentBefore and contentAfter props on Input work?](#46-how-do-the-contentbefore-and-contentafter-props-on-input-work)
- [47: When should you use MenuButton or SplitButton instead of Button?](#47-when-should-you-use-menubutton-or-splitbutton-instead-of-button)
- [48: What is the Tag component used for?](#48-what-is-the-tag-component-used-for)
- [49: How do you use spacing tokens for layout?](#49-how-do-you-use-spacing-tokens-for-layout)
- [50: What is the shape prop on Button?](#50-what-is-the-shape-prop-on-button)

### Moderate Questions (51-100)

- [51: How do you show toast notifications with Toaster and useToastController?](#51-how-do-you-show-toast-notifications-with-toaster-and-usetoastcontroller)
- [52: Why does a Toaster need a toasterId?](#52-why-does-a-toaster-need-a-toasterid)
- [53: How do you control the position and timeout of a toast?](#53-how-do-you-control-the-position-and-timeout-of-a-toast)
- [54: How do you apply style variants that depend on props?](#54-how-do-you-apply-style-variants-that-depend-on-props)
- [55: What does mergeClasses do?](#55-what-does-mergeclasses-do)
- [56: What are shorthands in Griffel and why do they exist?](#56-what-are-shorthands-in-griffel-and-why-do-they-exist)
- [57: How do you override the styles of a Fluent component from your own code?](#57-how-do-you-override-the-styles-of-a-fluent-component-from-your-own-code)
- [58: What is makeResetStyles and when would you use it?](#58-what-is-makeresetstyles-and-when-would-you-use-it)
- [59: How do slots work when you pass content to a Fluent component?](#59-how-do-slots-work-when-you-pass-content-to-a-fluent-component)
- [60: How do useArrowNavigationGroup and useFocusableGroup help with keyboard focus?](#60-how-do-usearrownavigationgroup-and-usefocusablegroup-help-with-keyboard-focus)
- [61: How do you render a basic DataGrid?](#61-how-do-you-render-a-basic-datagrid)
- [62: How does the DataGridBody render function work?](#62-how-does-the-datagridbody-render-function-work)
- [63: How do you keep DataGrid sort state under your control?](#63-how-do-you-keep-datagrid-sort-state-under-your-control)
- [64: How do you enable row selection in a DataGrid?](#64-how-do-you-enable-row-selection-in-a-datagrid)
- [65: How do you make DataGrid columns resizable?](#65-how-do-you-make-datagrid-columns-resizable)
- [66: What does createTableColumn do?](#66-what-does-createtablecolumn-do)
- [67: How do you build a custom brand theme with createLightTheme?](#67-how-do-you-build-a-custom-brand-theme-with-createlighttheme)
- [68: How do you follow the operating system color scheme?](#68-how-do-you-follow-the-operating-system-color-scheme)
- [69: Can you put a different theme on one part of the page?](#69-can-you-put-a-different-theme-on-one-part-of-the-page)
- [70: Why do Dialog and Menu content need FluentProvider, and what does applyStylesToPortals do?](#70-why-do-dialog-and-menu-content-need-fluentprovider-and-what-does-applystylestoportals-do)
- [71: How do you set up right-to-left layout?](#71-how-do-you-set-up-right-to-left-layout)
- [72: How do you test Fluent UI components with Testing Library?](#72-how-do-you-test-fluent-ui-components-with-testing-library)
- [73: How do you connect Fluent Input and Field to react-hook-form?](#73-how-do-you-connect-fluent-input-and-field-to-react-hook-form)
- [74: How do you set up FluentProvider in a Next.js App Router project?](#74-how-do-you-set-up-fluentprovider-in-a-nextjs-app-router-project)
- [75: How do you set up FluentProvider in a Next.js Pages Router project?](#75-how-do-you-set-up-fluentprovider-in-a-nextjs-pages-router-project)
- [76: What is the Portal component and when do you need a custom mount node?](#76-what-is-the-portal-component-and-when-do-you-need-a-custom-mount-node)
- [77: How do you use Fluent UI inside an iframe?](#77-how-do-you-use-fluent-ui-inside-an-iframe)
- [78: How do you control a Menu from your own state?](#78-how-do-you-control-a-menu-from-your-own-state)
- [79: How do you create checkable menu items with MenuItemCheckbox and MenuItemRadio?](#79-how-do-you-create-checkable-menu-items-with-menuitemcheckbox-and-menuitemradio)
- [80: How do you allow several values in a Combobox?](#80-how-do-you-allow-several-values-in-a-combobox)
- [81: What are the modal types of a Dialog?](#81-what-are-the-modal-types-of-a-dialog)
- [82: How do you build a side panel with Drawer?](#82-how-do-you-build-a-side-panel-with-drawer)
- [83: How do you control the Tooltip arrow and visibility?](#83-how-do-you-control-the-tooltip-arrow-and-visibility)
- [84: How do you control which accordion panels are open?](#84-how-do-you-control-which-accordion-panels-are-open)
- [85: How do you build a tree view with Tree and TreeItem?](#85-how-do-you-build-a-tree-view-with-tree-and-treeitem)
- [86: How do you make a Card selectable?](#86-how-do-you-make-a-card-selectable)
- [87: How do you display an image with the Image component?](#87-how-do-you-display-an-image-with-the-image-component)
- [88: How do you show a loading state on a button?](#88-how-do-you-show-a-loading-state-on-a-button)
- [89: How do you show a list of form errors with MessageBar?](#89-how-do-you-show-a-list-of-form-errors-with-messagebar)
- [90: Why should makeStyles be called at module scope?](#90-why-should-makestyles-be-called-at-module-scope)
- [91: What does the useFluent hook give you?](#91-what-does-the-usefluent-hook-give-you)
- [92: How do you add a Spinner to a DataGrid loading state?](#92-how-do-you-add-a-spinner-to-a-datagrid-loading-state)
- [93: How do you handle the Toaster position on a mobile screen?](#93-how-do-you-handle-the-toaster-position-on-a-mobile-screen)
- [94: How do you use Persona with a presence badge?](#94-how-do-you-use-persona-with-a-presence-badge)
- [95: What is a common way to test a Fluent Dialog?](#95-what-is-a-common-way-to-test-a-fluent-dialog)
- [96: How do you make a Button navigate to another page?](#96-how-do-you-make-a-button-navigate-to-another-page)
- [97: Why do you wrap parts of a page in a Fluent Field instead of using a plain label?](#97-why-do-you-wrap-parts-of-a-page-in-a-fluent-field-instead-of-using-a-plain-label)
- [98: How do you run a Fluent v8 to v9 migration one component at a time?](#98-how-do-you-run-a-fluent-v8-to-v9-migration-one-component-at-a-time)
- [99: How do you map v8 PrimaryButton and DefaultButton to v9?](#99-how-do-you-map-v8-primarybutton-and-defaultbutton-to-v9)
- [100: What is the main reason to use the v8 migration shims instead of rewriting everything?](#100-what-is-the-main-reason-to-use-the-v8-migration-shims-instead-of-rewriting-everything)

### Advanced Questions (101-150)

- [101: How does Griffel turn makeStyles objects into CSS at build time and at runtime?](#101-how-does-griffel-turn-makestyles-objects-into-css-at-build-time-and-at-runtime)
- [102: Why does Griffel merge classes with mergeClasses instead of relying on CSS order?](#102-why-does-griffel-merge-classes-with-mergeclasses-instead-of-relying-on-css-order)
- [103: How do you write pseudo-classes and media queries in makeStyles?](#103-how-do-you-write-pseudo-classes-and-media-queries-in-makestyles)
- [104: What is the performance cost of CSS variables on the FluentProvider?](#104-what-is-the-performance-cost-of-css-variables-on-the-fluentprovider)
- [105: How should you override individual tokens in a custom theme?](#105-how-should-you-override-individual-tokens-in-a-custom-theme)
- [106: Why do the High Contrast themes not need custom work?](#106-why-do-the-high-contrast-themes-not-need-custom-work)
- [107: What is the difference between a rendered class and a static style in Griffel?](#107-what-is-the-difference-between-a-rendered-class-and-a-static-style-in-griffel)
- [108: How does server-side rendering work with Griffel?](#108-how-does-server-side-rendering-work-with-griffel)
- [109: What are React 18 strict mode issues in Fluent UI v9?](#109-what-are-react-18-strict-mode-issues-in-fluent-ui-v9)
- [110: Why can ids generated on the server differ from the client?](#110-why-can-ids-generated-on-the-server-differ-from-the-client)
- [111: Why do Portal-based components need care during SSR?](#111-why-do-portal-based-components-need-care-during-ssr)
- [112: How does tree shaking work with @fluentui/react-components?](#112-how-does-tree-shaking-work-with-fluentuireact-components)
- [113: How do you keep icon bundles small?](#113-how-do-you-keep-icon-bundles-small)
- [114: How does Fluent UI handle focus when a Dialog closes?](#114-how-does-fluent-ui-handle-focus-when-a-dialog-closes)
- [115: How do you make a custom component keep focus inside a group?](#115-how-do-you-make-a-custom-component-keep-focus-inside-a-group)
- [116: What are the accessibility responsibilities for a Field with custom content?](#116-what-are-the-accessibility-responsibilities-for-a-field-with-custom-content)
- [117: How do you build a custom table with headless table hooks?](#117-how-do-you-build-a-custom-table-with-headless-table-hooks)
- [118: Why should you avoid the unstable hooks in production code?](#118-why-should-you-avoid-the-unstable-hooks-in-production-code)
- [119: What are custom style hooks and when do you use them?](#119-what-are-custom-style-hooks-and-when-do-you-use-them)
- [120: How do you forward refs to Fluent components?](#120-how-do-you-forward-refs-to-fluent-components)
- [121: What does getNativeElementProps do for component authors?](#121-what-does-getnativeelementprops-do-for-component-authors)
- [122: How do slots and the slot helper work for component authors?](#122-how-do-slots-and-the-slot-helper-work-for-component-authors)
- [123: What is the hook-based composition pattern in Fluent UI?](#123-what-is-the-hook-based-composition-pattern-in-fluent-ui)
- [124: When should you choose DataGrid over the low-level Table components?](#124-when-should-you-choose-datagrid-over-the-low-level-table-components)
- [125: What are the trade-offs of wrapping Fluent components in your own component library?](#125-what-are-the-trade-offs-of-wrapping-fluent-components-in-your-own-component-library)
- [126: How do you build a theme from user-provided brand colors safely?](#126-how-do-you-build-a-theme-from-user-provided-brand-colors-safely)
- [127: Why does a DataGrid re-render slowly when the parent re-renders?](#127-why-does-a-datagrid-re-render-slowly-when-the-parent-re-renders)
- [128: What is the Griffel SSR renderer's role in streaming HTML?](#128-what-is-the-griffel-ssr-renderers-role-in-streaming-html)
- [129: How do you test the theme switching behavior without a browser?](#129-how-do-you-test-the-theme-switching-behavior-without-a-browser)
- [130: What changes when you upgrade the @fluentui/react-components minor version?](#130-what-changes-when-you-upgrade-the-fluentuireact-components-minor-version)
- [131: What deprecations appear in the Fluent v9 changelog?](#131-what-deprecations-appear-in-the-fluent-v9-changelog)
- [132: How do you structure a large upgrade of Fluent UI across many packages?](#132-how-do-you-structure-a-large-upgrade-of-fluent-ui-across-many-packages)
- [133: How do you handle a Fluent component that does not yet offer a prop you need?](#133-how-do-you-handle-a-fluent-component-that-does-not-yet-offer-a-prop-you-need)
- [134: How do you debug a component that renders without styles?](#134-how-do-you-debug-a-component-that-renders-without-styles)
- [135: How do you debug a focus problem inside a Dialog?](#135-how-do-you-debug-a-focus-problem-inside-a-dialog)
- [136: How do you handle an icon that does not render in a Button?](#136-how-do-you-handle-an-icon-that-does-not-render-in-a-button)
- [137: How do you add a theme switcher that persists the choice?](#137-how-do-you-add-a-theme-switcher-that-persists-the-choice)
- [138: How do you keep Fluent UI and the rest of a Next.js app in step during migration?](#138-how-do-you-keep-fluent-ui-and-the-rest-of-a-nextjs-app-in-step-during-migration)
- [139: What are the trade-offs of using Fluent UI for a consumer product?](#139-what-are-the-trade-offs-of-using-fluent-ui-for-a-consumer-product)
- [140: How do you decide between Fluent UI, a headless library and a styled library?](#140-how-do-you-decide-between-fluent-ui-a-headless-library-and-a-styled-library)
- [141: How do you check accessibility of Fluent UI components in your app?](#141-how-do-you-check-accessibility-of-fluent-ui-components-in-your-app)
- [142: How do you handle a v8 theme when moving to v9?](#142-how-do-you-handle-a-v8-theme-when-moving-to-v9)
- [143: How does the color mapping from v8 to v9 work?](#143-how-does-the-color-mapping-from-v8-to-v9-work)
- [144: What breaks when moving from merge-styles to Griffel?](#144-what-breaks-when-moving-from-merge-styles-to-griffel)
- [145: How do you run v8 and v9 side by side during a migration?](#145-how-do-you-run-v8-and-v9-side-by-side-during-a-migration)
- [146: What is a design decision you should document when you choose Fluent UI?](#146-what-is-a-design-decision-you-should-document-when-you-choose-fluent-ui)
- [147: Scenario: a dashboard with thousands of rows loads slowly. What do you check?](#147-scenario-a-dashboard-with-thousands-of-rows-loads-slowly-what-do-you-check)
- [148: Scenario: a settings form must validate on submit and show a summary of errors. How do you build it?](#148-scenario-a-settings-form-must-validate-on-submit-and-show-a-summary-of-errors-how-do-you-build-it)
- [149: Scenario: an app must switch to a customer's brand colors at runtime. How do you design it?](#149-scenario-an-app-must-switch-to-a-customers-brand-colors-at-runtime-how-do-you-design-it)
- [150: Scenario: styles are missing inside an iframe-based editor. What do you check?](#150-scenario-styles-are-missing-inside-an-iframe-based-editor-what-do-you-check)

---

# Easy Questions (1-50)

## 1: What is Fluent UI React?

Fluent UI React is Microsoft's React component library for building interfaces that follow the Fluent design system. It provides accessible components such as buttons, dialogs, menus, inputs and data grids, along with a theming system based on design tokens. The current major version is v9, published as `@fluentui/react-components`.

## 2: What is the difference between Fluent UI v8 and v9?

Fluent UI v8 is the older package, `@fluentui/react`, which styles components with Merge Styles and uses a different component API. Fluent UI v9 is published as `@fluentui/react-components`, uses Griffel for styling and CSS variables for theming, and is the version that receives new components. New projects should start with v9, and v8 is treated as legacy.

## 3: How do you install Fluent UI React v9?

Install the single package that re-exports the full v9 component set. Fluent UI v9 supports React versions from 16.14 up to, but not including, 20, as declared in its peer dependencies.

```bash
npm install @fluentui/react-components
```

## 4: What does FluentProvider do?

`FluentProvider` supplies a theme to every Fluent component inside it. It converts the theme's tokens into CSS variables on a wrapping `div`, and components read those variables for their colors, spacing and typography. Without a `FluentProvider` above them, components render without the correct theme values, so you should place one at the root of the app.

## 5: How do you apply a built-in theme with FluentProvider?

Import one of the predefined themes and pass it to the `theme` prop. `webLightTheme` is the default choice for web apps, and the other predefined themes follow the same pattern.

```tsx
import {
  FluentProvider,
  webLightTheme,
  Button,
} from "@fluentui/react-components";

export function App() {
  return (
    <FluentProvider theme={webLightTheme}>
      <Button appearance="primary">Save</Button>
    </FluentProvider>
  );
}
```

## 6: What is webDarkTheme and how do you switch themes at runtime?

`webDarkTheme` is the dark variant of the web theme. To switch themes at runtime, keep the choice in React state and pass the matching theme object to `FluentProvider`. Because the provider updates its CSS variables when the `theme` prop changes, components do not need to re-render with new styles.

```tsx
import { useState } from "react";
import {
  Button,
  FluentProvider,
  webDarkTheme,
  webLightTheme,
} from "@fluentui/react-components";

export function ThemeSwitcher() {
  const [dark, setDark] = useState(false);

  return (
    <FluentProvider theme={dark ? webDarkTheme : webLightTheme}>
      <Button onClick={() => setDark(!dark)}>Toggle theme</Button>
    </FluentProvider>
  );
}
```

## 7: What is teamsLightTheme used for?

`teamsLightTheme` is the predefined theme that matches the Microsoft Teams look. It is useful when your app runs inside Teams or needs to visually match it. Other predefined themes include `teamsDarkTheme` and `teamsHighContrastTheme`, and you pick the one that suits your product.

## 8: What are design tokens in Fluent UI?

Design tokens are named values for color, typography, spacing, radius, shadow and motion, such as `colorBrandBackground` or `fontSizeBase300`. A theme is an object that maps token names to values, and components read those values rather than hard-coding them. Changing a token in the theme changes every component that uses it.

## 9: How do you read a design token in your own styles?

Import `tokens` from the library and use it as a style value. Tokens resolve to CSS variables at runtime, so the value follows the active theme. Use tokens instead of hard-coded colors so your custom code matches the rest of the UI in light and dark themes.

```tsx
import { makeStyles, tokens } from "@fluentui/react-components";

const useStyles = makeStyles({
  banner: {
    backgroundColor: tokens.colorBrandBackground,
    color: tokens.colorNeutralForegroundOnBrand,
    padding: "12px 16px",
    borderRadius: tokens.borderRadiusMedium,
  },
});
```

## 10: What is Griffel?

Griffel is the CSS-in-JS styling library that Fluent UI v9 uses. It turns style objects into atomic CSS classes, and on production builds it can generate those classes at build time instead of at runtime. Fluent UI exposes the Griffel APIs you need, such as `makeStyles`, `makeResetStyles`, `mergeClasses` and `shorthands`, so you usually import them from `@fluentui/react-components`.

## 11: How do you create component styles with makeStyles?

Call `makeStyles` at module scope with an object whose keys are class names and whose values are style objects. It returns a hook. Call that hook inside your component and apply the returned class names to elements. Styles are written in camelCase, as in React inline styles, and tokens can be used as values.

```tsx
import { makeStyles, tokens } from "@fluentui/react-components";

const useStyles = makeStyles({
  card: {
    display: "flex",
    flexDirection: "column",
    gap: "8px",
    padding: "16px",
    backgroundColor: tokens.colorNeutralBackground1,
    border: `1px solid ${tokens.colorNeutralStroke1}`,
    borderRadius: tokens.borderRadiusLarge,
  },
});

export function ProfileCard() {
  const classes = useStyles();
  return <div className={classes.card}>Ada Lovelace</div>;
}
```

## 12: What is the difference between makeStyles and inline styles in Fluent UI?

Inline `style` objects are applied directly to the element and cannot express pseudo-classes, media queries or theme tokens in a reusable way. `makeStyles` produces class names that support selectors such as `:hover`, `:focus-visible` and nested media queries, and it works with the theme. Use `makeStyles` for component styling and reserve inline styles for values that change per render.

## 13: What are the appearance values of the Button component?

The `appearance` prop controls the visual weight of a `Button`. The common values are `secondary` (the default), `primary`, `outline`, `subtle` and `transparent`. Choose `primary` for the main action on a screen, and `subtle` or `transparent` for low-emphasis actions inside toolbars.

```tsx
import { Button } from "@fluentui/react-components";

export function Actions() {
  return (
    <>
      <Button appearance="primary">Save</Button>
      <Button appearance="outline">Cancel</Button>
      <Button appearance="subtle">More</Button>
    </>
  );
}
```

## 14: How do you set the size and an icon on a Button?

Use the `size` prop with `small`, `medium` or `large`, which defaults to `medium`. Pass an icon element to the `icon` prop, and the button places it before the text. Icon components come from `@fluentui/react-icons`, which is a separate package.

```tsx
import { Button } from "@fluentui/react-components";
import { AddRegular } from "@fluentui/react-icons";

export function NewItemButton() {
  return (
    <Button size="large" appearance="primary" icon={<AddRegular />}>
      New item
    </Button>
  );
}
```

## 15: What are the Text components Title1, Subtitle1 and Body1 used for?

Fluent UI provides text components that apply the typography tokens for each text role. `Title1`, `Subtitle1`, `Body1` and `Caption1` are the components you will see most often. Using them keeps font size, weight and line height consistent with the theme, instead of setting those values by hand.

```tsx
import { Body1, Caption1, Title1 } from "@fluentui/react-components";

export function ArticleHeader() {
  return (
    <>
      <Title1>Quarterly report</Title1>
      <Body1>Revenue grew in every region this quarter.</Body1>
      <Caption1>Updated today</Caption1>
    </>
  );
}
```

## 16: How do you build a labeled input with Field and Input?

Wrap an `Input` in a `Field` and pass the text to the `label` prop. `Field` connects the label to the control for accessibility and shows the `validationMessage` text when the field is invalid. Set `required` on the `Field` to mark the field as required.

```tsx
import { useState } from "react";
import { Field, Input } from "@fluentui/react-components";

export function NameField() {
  const [name, setName] = useState("");

  return (
    <Field
      label="Full name"
      required
      validationMessage={name.length === 0 ? "Name is required" : undefined}
      validationState={name.length === 0 ? "error" : "none"}
    >
      <Input value={name} onChange={(_, data) => setName(data.value)} />
    </Field>
  );
}
```

## 17: How do you render a Checkbox and read its value?

The `Checkbox` component takes a `checked` prop and an `onChange` handler. The handler receives the event and a data object, and the new state is in `data.checked`. The value can be `true`, `false` or `mixed`, so use a check for `true` when you store a plain boolean.

```tsx
import { useState } from "react";
import { Checkbox } from "@fluentui/react-components";

export function TermsCheckbox() {
  const [accepted, setAccepted] = useState(false);

  return (
    <Checkbox
      label="I accept the terms"
      checked={accepted}
      onChange={(_, data) => setAccepted(data.checked === true)}
    />
  );
}
```

## 18: How do you use a Switch component?

`Switch` is the on/off control in Fluent UI. It follows the same controlled pattern as `Checkbox`, with a `checked` prop and an `onChange` handler that reads `data.checked`. Use a `Switch` for settings that take effect immediately, and a `Checkbox` for values that the user submits with a form.

```tsx
import { useState } from "react";
import { Switch } from "@fluentui/react-components";

export function NotificationsSwitch() {
  const [enabled, setEnabled] = useState(true);

  return (
    <Switch
      label="Email notifications"
      checked={enabled}
      onChange={(_, data) => setEnabled(data.checked)}
    />
  );
}
```

## 19: Where do Fluent icons come from?

Fluent icons are distributed in the separate `@fluentui/react-icons` package, not in the main components package. Each icon is a React component with a name that ends in `Regular` or `Filled`, such as `AddRegular` or `SaveFilled`. Install the package with `npm install @fluentui/react-icons` and import only the icons you use so that the bundler can drop the rest.

```tsx
import { SaveFilled, SearchRegular } from "@fluentui/react-icons";

export function Toolbar() {
  return (
    <div>
      <SearchRegular fontSize={20} />
      <SaveFilled fontSize={20} />
    </div>
  );
}
```

## 20: How do you build a dropdown menu with Menu, MenuTrigger and MenuItem?

A `Menu` contains a `MenuTrigger`, which wraps the element that opens the menu, and a `MenuPopover` that holds a `MenuList` of `MenuItem` elements. The trigger's child is usually a `Button`, and `disableButtonEnhancement` stops the trigger from wrapping the button's own props. Each `MenuItem` can carry an `onClick` handler.

```tsx
import {
  Button,
  Menu,
  MenuItem,
  MenuList,
  MenuPopover,
  MenuTrigger,
} from "@fluentui/react-components";

export function FileMenu() {
  return (
    <Menu>
      <MenuTrigger disableButtonEnhancement>
        <Button>File</Button>
      </MenuTrigger>
      <MenuPopover>
        <MenuList>
          <MenuItem onClick={() => console.log("new")}>New</MenuItem>
          <MenuItem onClick={() => console.log("open")}>Open</MenuItem>
        </MenuList>
      </MenuPopover>
    </Menu>
  );
}
```

## 21: What does the Tooltip component do and what is its relationship prop?

`Tooltip` shows a short text label when the user hovers over or focuses its child element. The `content` prop holds the text, and the `relationship` prop tells assistive technology how the tooltip relates to the element: `label` when the tooltip names the element, `description` when it adds extra detail, or `inaccessible` when it is purely visual. Choose the value that matches the meaning of the text.

```tsx
import { Button, Tooltip } from "@fluentui/react-components";
import { DeleteRegular } from "@fluentui/react-icons";

export function DeleteButton() {
  return (
    <Tooltip content="Delete item" relationship="label">
      <Button icon={<DeleteRegular />} aria-label="Delete item" />
    </Tooltip>
  );
}
```

## 22: How do you show a loading state with Spinner?

`Spinner` renders an animated progress indicator. Its `size` prop accepts values from `extra-tiny` through `extra-large`, and the `label` prop adds visible text beside it, which is also read by screen readers. Show the spinner while data loads and remove it when the content is ready.

```tsx
import { Spinner } from "@fluentui/react-components";

export function LoadingState() {
  return <Spinner size="small" label="Loading orders" labelPosition="after" />;
}
```

## 23: How do you show a user with Avatar and Persona?

`Avatar` displays a user's picture or initials, and you set the `name` prop so it can generate the initials when no image is given. `Persona` combines an avatar with the user's name and secondary text, such as a role or email address. Use `Persona` for lists of people and `Avatar` when you need only the image.

```tsx
import { Avatar, Persona } from "@fluentui/react-components";

export function AuthorRow() {
  return (
    <>
      <Avatar name="Grace Hopper" size={32} />
      <Persona
        name="Grace Hopper"
        secondaryText="Engineering lead"
        avatar={{ name: "Grace Hopper" }}
      />
    </>
  );
}
```

## 24: How do you structure content with Card and CardHeader?

`Card` is a surface that groups related content, with a border, rounded corners and padding from the theme. `CardHeader` renders a title and an optional description inside the card, and it can accept an action element through the `action` prop. Cards are a good default for dashboard tiles and list items.

```tsx
import { Button, Card, CardHeader, Text } from "@fluentui/react-components";

export function SalesCard() {
  return (
    <Card style={{ width: 320 }}>
      <CardHeader
        header={<Text weight="semibold">Monthly sales</Text>}
        description={<Text size={200}>Updated 5 minutes ago</Text>}
        action={<Button appearance="subtle">View</Button>}
      />
      <Text>Revenue is up 12% compared with last month.</Text>
    </Card>
  );
}
```

## 25: How do you build tabs with TabList and Tab?

`TabList` is the container for the clickable tabs, and each `Tab` has a `value` that identifies it. Fluent UI v9 has no `Tabs` wrapper and no panel component, so you render the content for the selected value yourself. Pass a `defaultSelectedValue` for uncontrolled use, or `selectedValue` with `onTabSelect` for controlled use. The `onTabSelect` handler receives `data.value`, the value of the tab the user chose.

```tsx
import { useState } from "react";
import { Tab, TabList } from "@fluentui/react-components";
import type { SelectTabData, SelectTabEvent } from "@fluentui/react-components";

export function SettingsTabs() {
  const [selected, setSelected] = useState("profile");

  const onTabSelect = (_: SelectTabEvent, data: SelectTabData) => {
    setSelected(String(data.value));
  };

  return (
    <>
      <TabList selectedValue={selected} onTabSelect={onTabSelect}>
        <Tab value="profile">Profile</Tab>
        <Tab value="security">Security</Tab>
      </TabList>
      {selected === "profile" ? <p>Profile form</p> : <p>Security form</p>}
    </>
  );
}
```

## 26: How is a Dialog structured in Fluent UI v9?

A `Dialog` is built from several parts: `DialogTrigger` wraps the element that opens it, `DialogSurface` is the modal panel, and inside it you place `DialogBody`, which holds `DialogTitle`, `DialogContent` and `DialogActions`. The parts are separate components so that you control the layout of the title, body text and buttons. Keep the actions in `DialogActions` so they follow the standard spacing.

```tsx
import {
  Button,
  Dialog,
  DialogActions,
  DialogBody,
  DialogContent,
  DialogSurface,
  DialogTitle,
  DialogTrigger,
} from "@fluentui/react-components";

export function DeleteDialog() {
  return (
    <Dialog>
      <DialogTrigger disableButtonEnhancement>
        <Button>Delete project</Button>
      </DialogTrigger>
      <DialogSurface>
        <DialogBody>
          <DialogTitle>Delete project?</DialogTitle>
          <DialogContent>This action cannot be undone.</DialogContent>
          <DialogActions>
            <DialogTrigger disableButtonEnhancement>
              <Button appearance="secondary">Cancel</Button>
            </DialogTrigger>
            <Button appearance="primary">Delete</Button>
          </DialogActions>
        </DialogBody>
      </DialogSurface>
    </Dialog>
  );
}
```

## 27: How do you control whether a Dialog is open?

Pass the `open` prop and an `onOpenChange` handler to `Dialog`. The handler receives the event and a data object whose `open` field tells you the requested state, so you can store it in React state. This controlled approach lets you close the dialog after an async action finishes.

```tsx
import { useState } from "react";
import {
  Button,
  Dialog,
  DialogBody,
  DialogSurface,
  DialogTitle,
} from "@fluentui/react-components";
import type {
  DialogOpenChangeData,
  DialogOpenChangeEvent,
} from "@fluentui/react-components";

export function ControlledDialog() {
  const [open, setOpen] = useState(false);

  const onOpenChange = (
    _: DialogOpenChangeEvent,
    data: DialogOpenChangeData,
  ) => {
    setOpen(data.open);
  };

  return (
    <>
      <Button onClick={() => setOpen(true)}>Open</Button>
      <Dialog open={open} onOpenChange={onOpenChange}>
        <DialogSurface>
          <DialogBody>
            <DialogTitle>Settings</DialogTitle>
            <Button onClick={() => setOpen(false)}>Close</Button>
          </DialogBody>
        </DialogSurface>
      </Dialog>
    </>
  );
}
```

## 28: How do you use the Textarea component?

`Textarea` works like `Input` and takes `value` and `onChange`. Its `onChange` handler receives the event and a data object, and the current text is in `data.value`. Wrap it in a `Field` to get a label and validation text, as you do with `Input`.

```tsx
import { useState } from "react";
import { Field, Textarea } from "@fluentui/react-components";

export function NotesField() {
  const [notes, setNotes] = useState("");

  return (
    <Field label="Notes" hint="Optional">
      <Textarea
        value={notes}
        onChange={(_, data) => setNotes(data.value)}
        resize="vertical"
      />
    </Field>
  );
}
```

## 29: What is the SearchBox component for?

`SearchBox` is an input styled for search, with a search icon and a clear button. It follows the same controlled pattern as `Input`, with `value` and an `onChange` handler that reads `data.value`. Give it a `placeholder` and an `aria-label` so the purpose of the field is clear to all users.

```tsx
import { useState } from "react";
import { SearchBox } from "@fluentui/react-components";

export function ProductSearch() {
  const [query, setQuery] = useState("");

  return (
    <SearchBox
      placeholder="Search products"
      aria-label="Search products"
      value={query}
      onChange={(_, data) => setQuery(data.value)}
    />
  );
}
```

## 30: How do you build a single-select list with Dropdown and Option?

`Dropdown` shows the current selection and opens a list of `Option` children. Each `Option` has a `value` and displays its text as children. The handler `onOptionSelect` receives `data.optionValue` for the choice the user made, which you store in state.

```tsx
import { useState } from "react";
import { Dropdown, Option } from "@fluentui/react-components";
import type { DropdownProps } from "@fluentui/react-components";

export function CountryDropdown() {
  const [country, setCountry] = useState<string>("uk");

  const onOptionSelect: DropdownProps["onOptionSelect"] = (_, data) => {
    setCountry(data.optionValue ?? "uk");
  };

  return (
    <Dropdown
      aria-label="Country"
      value={country === "uk" ? "United Kingdom" : "Georgia"}
      selectedOptions={[country]}
      onOptionSelect={onOptionSelect}
    >
      <Option value="uk">United Kingdom</Option>
      <Option value="ge">Georgia</Option>
    </Dropdown>
  );
}
```

## 31: When should you use Combobox instead of Dropdown?

`Combobox` combines a text input with a filterable list of options, so the user can type to narrow the choices. Use `Dropdown` when the list is short and the user only picks from it, and `Combobox` when the list is long or the user may type a value that is not in the list. Both use `Option` children and an `onOptionSelect` handler.

```tsx
import { Combobox, Option } from "@fluentui/react-components";

const cities = ["Berlin", "Lisbon", "Tbilisi", "Toronto"];

export function CityCombobox() {
  return (
    <Combobox aria-label="City" placeholder="Type a city">
      {cities.map((city) => (
        <Option key={city} value={city}>
          {city}
        </Option>
      ))}
    </Combobox>
  );
}
```

## 32: How do RadioGroup and Radio work together?

`RadioGroup` manages a set of `Radio` buttons that share one value. Set `value` and an `onChange` handler on the group, and give each `Radio` its own `value`. The handler receives the event and a data object whose `value` is the chosen radio's value, which keeps the group a single controlled field.

```tsx
import { useState } from "react";
import { Radio, RadioGroup } from "@fluentui/react-components";

export function PlanPicker() {
  const [plan, setPlan] = useState("monthly");

  return (
    <RadioGroup value={plan} onChange={(_, data) => setPlan(data.value)}>
      <Radio value="monthly" label="Monthly" />
      <Radio value="yearly" label="Yearly" />
    </RadioGroup>
  );
}
```

## 33: What is the Label component and when do you use it alone?

`Label` renders the text that names a form control, and it applies the theme's label typography and color. Inside a `Field`, the label is rendered for you, so you do not need `Label`. Use `Label` on its own when you pair a control with a custom layout that `Field` does not cover, and connect it to the control with `htmlFor`.

```tsx
import { Input, Label } from "@fluentui/react-components";

export function InlineLabelledInput() {
  return (
    <>
      <Label htmlFor="coupon">Coupon code</Label>
      <Input id="coupon" />
    </>
  );
}
```

## 34: How do you show an inline status message with MessageBar?

`MessageBar` displays a short message across the page or inside a form, and its `intent` prop sets the style and icon. The valid intents are `info`, `success`, `warning` and `error`. Put the text inside `MessageBarBody`, and use `MessageBarTitle` when the message needs a heading.

```tsx
import {
  MessageBar,
  MessageBarBody,
  MessageBarTitle,
} from "@fluentui/react-components";

export function SavedNotice() {
  return (
    <MessageBar intent="success">
      <MessageBarBody>
        <MessageBarTitle>Saved</MessageBarTitle>
        Your changes are live.
      </MessageBarBody>
    </MessageBar>
  );
}
```

## 35: How do you build a toolbar with Toolbar, ToolbarButton and ToolbarDivider?

`Toolbar` groups related actions and handles keyboard navigation between them with the arrow keys, which is the expected pattern for toolbars. Place `ToolbarButton` items inside it, and use `ToolbarDivider` to separate groups. Use `ToolbarButton` instead of `Button` inside toolbars so the buttons take part in the toolbar's focus management.

```tsx
import {
  Toolbar,
  ToolbarButton,
  ToolbarDivider,
} from "@fluentui/react-components";
import {
  TextBoldRegular,
  TextItalicRegular,
  TextUnderlineRegular,
} from "@fluentui/react-icons";

export function FormatToolbar() {
  return (
    <Toolbar aria-label="Text formatting">
      <ToolbarButton aria-label="Bold" icon={<TextBoldRegular />} />
      <ToolbarButton aria-label="Italic" icon={<TextItalicRegular />} />
      <ToolbarDivider />
      <ToolbarButton aria-label="Underline" icon={<TextUnderlineRegular />} />
    </Toolbar>
  );
}
```

## 36: How do you show a loading placeholder with Skeleton and SkeletonItem?

`Skeleton` is a container that animates while content loads, and `SkeletonItem` draws the placeholder shapes inside it. The `size` prop on `SkeletonItem` sets the height of each shape, and you can pass a `shape` prop to make it round. Render the skeleton in the same layout as the real content, so the page does not jump when the data arrives.

```tsx
import { Skeleton, SkeletonItem } from "@fluentui/react-components";

export function ProfileSkeleton() {
  return (
    <Skeleton aria-label="Loading profile">
      <SkeletonItem shape="circle" size={40} />
      <SkeletonItem size={16} />
      <SkeletonItem size={16} />
    </Skeleton>
  );
}
```

## 37: How do you build an expandable section with Accordion?

`Accordion` groups `AccordionItem` elements, and each item has an `AccordionHeader` that toggles an `AccordionPanel`. Set `multiple` on the accordion to allow more than one panel to stay open at once. Each item needs a `value` so the accordion can track which panels are open.

```tsx
import {
  Accordion,
  AccordionHeader,
  AccordionItem,
  AccordionPanel,
} from "@fluentui/react-components";

export function FaqAccordion() {
  return (
    <Accordion collapsible multiple>
      <AccordionItem value="1">
        <AccordionHeader>What is included?</AccordionHeader>
        <AccordionPanel>Every plan includes unlimited projects.</AccordionPanel>
      </AccordionItem>
      <AccordionItem value="2">
        <AccordionHeader>Can I cancel?</AccordionHeader>
        <AccordionPanel>Yes, you can cancel at any time.</AccordionPanel>
      </AccordionItem>
    </Accordion>
  );
}
```

## 38: How do you build a breadcrumb trail?

`Breadcrumb` renders a navigation trail, and each step is a `BreadcrumbItem` that contains a `BreadcrumbButton` or `BreadcrumbLink`. `BreadcrumbDivider` renders the separator between steps. Mark the current page with `BreadcrumbButton` and `current`, so assistive technology announces it as the current location.

```tsx
import {
  Breadcrumb,
  BreadcrumbButton,
  BreadcrumbDivider,
  BreadcrumbItem,
} from "@fluentui/react-components";

export function ProjectBreadcrumb() {
  return (
    <Breadcrumb aria-label="Breadcrumb">
      <BreadcrumbItem>
        <BreadcrumbButton>Projects</BreadcrumbButton>
      </BreadcrumbItem>
      <BreadcrumbDivider />
      <BreadcrumbItem>
        <BreadcrumbButton current>Website redesign</BreadcrumbButton>
      </BreadcrumbItem>
    </Breadcrumb>
  );
}
```

## 39: How do you render a table with Table, TableHeader and TableRow?

The low-level `Table` family renders a semantic `table` element. `Table` wraps the content, `TableHeader` holds the header row, `TableBody` holds the data rows, and `TableRow`, `TableHeaderCell` and `TableCell` make up each row. Use this family for simple static tables, and move to `DataGrid` when you need sorting, selection or resizable columns.

```tsx
import {
  Table,
  TableBody,
  TableCell,
  TableHeader,
  TableHeaderCell,
  TableRow,
} from "@fluentui/react-components";

export function OrdersTable() {
  return (
    <Table aria-label="Orders">
      <TableHeader>
        <TableRow>
          <TableHeaderCell>Order</TableHeaderCell>
          <TableHeaderCell>Total</TableHeaderCell>
        </TableRow>
      </TableHeader>
      <TableBody>
        <TableRow>
          <TableCell>#1042</TableCell>
          <TableCell>$80.00</TableCell>
        </TableRow>
      </TableBody>
    </Table>
  );
}
```

## 40: How do you show progress with ProgressBar?

`ProgressBar` shows a horizontal bar. Pass a `value` between 0 and `max` for a determinate bar, or omit `value` for an indeterminate bar that animates without a known end. Add `aria-label` or `aria-labelledby` so screen readers can name the task being measured.

```tsx
import { ProgressBar } from "@fluentui/react-components";

export function UploadProgress({ uploaded }: { uploaded: number }) {
  return (
    <ProgressBar aria-label="Upload progress" value={uploaded} max={100} />
  );
}
```

## 41: How do you use Popover with a trigger?

`Popover` shows floating content that is attached to a trigger, and it is closed by default. Wrap a `Button` in `PopoverTrigger` and put the floating content in `PopoverSurface`. Use `Popover` for rich content such as a small form, and use `Tooltip` for short hint text.

```tsx
import {
  Button,
  Popover,
  PopoverSurface,
  PopoverTrigger,
  Text,
} from "@fluentui/react-components";

export function InfoPopover() {
  return (
    <Popover>
      <PopoverTrigger disableButtonEnhancement>
        <Button>Show details</Button>
      </PopoverTrigger>
      <PopoverSurface>
        <Text>Your trial ends in 7 days.</Text>
      </PopoverSurface>
    </Popover>
  );
}
```

## 42: How do you create a link with the Link component?

`Link` renders an anchor element with the theme's link colors, hover and focus styles. Pass the destination in `href` as you would for a plain anchor. Use `appearance="subtle"` for links that should blend into body text.

```tsx
import { Link } from "@fluentui/react-components";

export function DocsLink() {
  return (
    <Link href="https://react.fluentui.dev" target="_blank" rel="noreferrer">
      Fluent UI documentation
    </Link>
  );
}
```

## 43: What does the Divider component do?

`Divider` draws a thin horizontal rule that separates sections, using the theme's stroke color. It also accepts children, which render a label in the middle of the line, and an `appearance` prop with a `subtle` value for a lighter rule. Use it to separate groups of content, and avoid it for spacing between every item.

```tsx
import { Divider, Text } from "@fluentui/react-components";

export function SectionBreak() {
  return (
    <>
      <Text>Personal details</Text>
      <Divider appearance="subtle" />
      <Text>Billing details</Text>
    </>
  );
}
```

## 44: How do the Text props size, weight and truncate work?

`Text` is the general-purpose text element, and its props adjust the typography without a separate component. `size` takes a number from 100 to 900 that maps to the theme's font sizes, `weight` takes `regular`, `medium`, `semibold` or `bold`, and `truncate` shortens overflowing text with an ellipsis. Use these props for one-off changes and typography components such as `Body1` for text roles.

```tsx
import { Text } from "@fluentui/react-components";

export function ArticleTitle() {
  return (
    <>
      <Text size={500} weight="semibold">
        Release notes
      </Text>
      <Text truncate wrap={false} block>
        A very long sentence that will be cut off with an ellipsis when it no
        longer fits.
      </Text>
    </>
  );
}
```

## 45: What is the useId hook used for in Fluent UI?

`useId` returns a stable, unique string that you can use for `id` attributes. Fluent UI components need unique ids to connect labels, descriptions and error messages with the controls they describe, and `useId` avoids collisions when the same component appears several times on a page. Call it inside a component and reuse the value for the related elements.

```tsx
import { Input, Label, useId } from "@fluentui/react-components";

export function EmailInput() {
  const inputId = useId("email");

  return (
    <>
      <Label htmlFor={inputId}>Email</Label>
      <Input id={inputId} type="email" />
    </>
  );
}
```

## 46: How do the contentBefore and contentAfter props on Input work?

`Input` has slot props named `contentBefore` and `contentAfter` that render content inside the field on either side of the text. They accept strings, icons and other elements, which makes them useful for units, currency symbols or icons. The slot content is styled by the component, so it matches the field's size and state.

```tsx
import { useState } from "react";
import { Input, Text } from "@fluentui/react-components";

export function PriceInput() {
  const [price, setPrice] = useState("");

  return (
    <Input
      type="number"
      value={price}
      onChange={(_, data) => setPrice(data.value)}
      contentBefore={<Text>$</Text>}
      contentAfter={<Text>USD</Text>}
    />
  );
}
```

## 47: When should you use MenuButton or SplitButton instead of Button?

`MenuButton` is a button that opens a `Menu` when clicked, and `SplitButton` pairs a primary action with a menu of secondary actions. Use `MenuButton` when every action lives in the menu, and `SplitButton` when one action is the common default. Both reuse the `Menu`, `MenuTrigger`, `MenuPopover` and `MenuList` parts you already know.

```tsx
import {
  Menu,
  MenuItem,
  MenuList,
  MenuPopover,
  MenuTrigger,
  SplitButton,
} from "@fluentui/react-components";

export function ExportButton() {
  return (
    <Menu>
      <MenuTrigger disableButtonEnhancement>
        {(triggerProps) => (
          <SplitButton
            primaryActionButton={{ onClick: () => console.log("pdf") }}
            menuButton={triggerProps}
          >
            Export PDF
          </SplitButton>
        )}
      </MenuTrigger>
      <MenuPopover>
        <MenuList>
          <MenuItem onClick={() => console.log("csv")}>Export CSV</MenuItem>
        </MenuList>
      </MenuPopover>
    </Menu>
  );
}
```

## 48: What is the Tag component used for?

`Tag` shows a small label, often a category or a selected filter value. It can be made dismissible so the user can remove it, and it has a `value` that is useful when the tag stands for a selection in a list. Use `TagGroup` when several tags need to be managed together. Dismissal is handled there: `onDismiss` on `TagGroup` receives the `value` of the tag the user removed.

```tsx
import { useState } from "react";
import { Tag, TagGroup } from "@fluentui/react-components";

export function ActiveFilters() {
  const [filters, setFilters] = useState(["draft", "archived"]);

  return (
    <TagGroup
      aria-label="Active filters"
      onDismiss={(_, data) =>
        setFilters((current) => current.filter((f) => f !== data.value))
      }
    >
      {filters.map((filter) => (
        <Tag key={filter} value={filter} dismissible>
          {filter}
        </Tag>
      ))}
    </TagGroup>
  );
}
```

## 49: How do you use spacing tokens for layout?

Spacing tokens such as `tokens.spacingHorizontalM` and `tokens.spacingVerticalL` keep gaps and padding consistent with the theme. Use them in `makeStyles` in the same way as color tokens. Hard-coded pixel values work, but tokens keep your layout aligned with the rest of the Fluent UI components when the density or theme changes.

```tsx
import { makeStyles, tokens } from "@fluentui/react-components";

const useStyles = makeStyles({
  stack: {
    display: "flex",
    flexDirection: "column",
    rowGap: tokens.spacingVerticalM,
    padding: tokens.spacingHorizontalL,
  },
});
```

## 50: What is the shape prop on Button?

The `shape` prop controls the corner style of a `Button`. The values are `rounded` (the default), `circular` and `square`. A circular button works well for icon-only actions, while square buttons suit dense toolbars. Pair an icon-only button with an `aria-label`, because the icon carries no text for screen readers.

```tsx
import { Button } from "@fluentui/react-components";
import { EditRegular } from "@fluentui/react-icons";

export function EditIconButton() {
  return <Button shape="circular" icon={<EditRegular />} aria-label="Edit" />;
}
```

# Moderate Questions (51-100)

## 51: How do you show toast notifications with Toaster and useToastController?

Place a `Toaster` once near the root of the app, inside `FluentProvider`, and give it an id. In any component, call `useToastController` with the same id and use the `dispatchToast` function it returns to show a toast. The toast content is built from `Toast`, `ToastTitle` and `ToastBody`, and the `intent` option sets the color and icon.

```tsx
import {
  Button,
  Toast,
  ToastBody,
  ToastTitle,
  Toaster,
  useToastController,
} from "@fluentui/react-components";

export const TOASTER_ID = "app-toaster";

export function AppToaster() {
  return <Toaster toasterId={TOASTER_ID} />;
}

export function SaveButton() {
  const { dispatchToast } = useToastController(TOASTER_ID);

  const onSave = () => {
    dispatchToast(
      <Toast>
        <ToastTitle>Saved</ToastTitle>
        <ToastBody>Your document is up to date.</ToastBody>
      </Toast>,
      { intent: "success" },
    );
  };

  return <Button onClick={onSave}>Save</Button>;
}
```

## 52: Why does a Toaster need a toasterId?

The `toasterId` connects a `Toaster` to the component that dispatches toasts. `useToastController(toasterId)` sends the toast to the `Toaster` with the same id, so several toasters can exist side by side, for example one for the page and one for a dialog. Use a constant string for the id, and use the same value in both places.

```tsx
import { Toaster, useToastController } from "@fluentui/react-components";

const TOASTER_ID = "page-toaster";

export function Page() {
  return (
    <>
      <Toaster toasterId={TOASTER_ID} />
      <ReportActions />
    </>
  );
}

function ReportActions() {
  const { dispatchToast } = useToastController(TOASTER_ID);
  return (
    <button onClick={() => dispatchToast("Report queued", { intent: "info" })}>
      Run
    </button>
  );
}
```

## 53: How do you control the position and timeout of a toast?

`position` decides where the toast appears, and the valid values are `top-end`, `top-start`, `bottom-end`, `bottom-start`, `top` and `bottom`. `timeout` sets how long the toast stays on screen in milliseconds. You can set these on the `Toaster` for every toast, and override `position`, `timeout` or `intent` for a single call to `dispatchToast`.

```tsx
import {
  Toast,
  ToastTitle,
  Toaster,
  useToastController,
} from "@fluentui/react-components";

const TOASTER_ID = "bottom-toaster";

export function BottomToaster() {
  return (
    <Toaster toasterId={TOASTER_ID} position="bottom-end" timeout={4000} />
  );
}

export function ErrorTrigger() {
  const { dispatchToast } = useToastController(TOASTER_ID);

  return (
    <button
      onClick={() =>
        dispatchToast(
          <Toast>
            <ToastTitle>Upload failed</ToastTitle>
          </Toast>,
          { intent: "error", position: "top", timeout: 6000 },
        )
      }
    >
      Upload
    </button>
  );
}
```

## 54: How do you apply style variants that depend on props?

Put each variant in its own key in `makeStyles` and choose the class in the component based on the prop. This keeps all styles in one static object, which Griffel can compile without running your code at render time. Avoid building style objects inside the component body, because that creates new classes on every render.

```tsx
import { makeStyles, mergeClasses, tokens } from "@fluentui/react-components";

const useStyles = makeStyles({
  base: {
    padding: "8px 12px",
    borderRadius: tokens.borderRadiusMedium,
    borderLeftWidth: "4px",
    borderLeftStyle: "solid",
  },
  info: { borderLeftColor: tokens.colorBrandStroke1 },
  danger: { borderLeftColor: tokens.colorPaletteRedBorder1 },
});

type Props = { tone: "info" | "danger"; children: React.ReactNode };

export function Callout({ tone, children }: Props) {
  const classes = useStyles();
  return (
    <div className={mergeClasses(classes.base, classes[tone])}>{children}</div>
  );
}
```

## 55: What does mergeClasses do?

`mergeClasses` combines several Griffel class names into one class string. Griffel uses atomic classes, so when two classes set the same CSS property, a plain `className` string would keep both and the result would be unpredictable. `mergeClasses` keeps only the last value for each property, in the same way as `Object.assign`, so put the most specific class last.

```tsx
import { makeStyles, mergeClasses, tokens } from "@fluentui/react-components";

const useStyles = makeStyles({
  base: { color: tokens.colorNeutralForeground1, padding: "8px" },
  highlighted: { color: tokens.colorBrandForeground1 },
});

export function Label({ highlighted = false }: { highlighted?: boolean }) {
  const classes = useStyles();
  return (
    <span
      className={mergeClasses(classes.base, highlighted && classes.highlighted)}
    >
      Status
    </span>
  );
}
```

## 56: What are shorthands in Griffel and why do they exist?

Griffel does not accept CSS shorthand properties such as `padding: '8px 12px'` written as separate longhands, so Fluent UI provides `shorthands` helpers that expand into longhand properties. Use them to set a group of related properties at once, such as `shorthands.padding`, `shorthands.margin`, `shorthands.border` or `shorthands.borderRadius`. The helpers keep your style objects readable while still producing longhand CSS.

```tsx
import { makeStyles, shorthands, tokens } from "@fluentui/react-components";

const useStyles = makeStyles({
  pill: {
    ...shorthands.padding("4px", "12px"),
    ...shorthands.border("1px", "solid", tokens.colorNeutralStroke1),
    ...shorthands.borderRadius(tokens.borderRadiusCircular),
  },
});
```

## 57: How do you override the styles of a Fluent component from your own code?

Create your own class with `makeStyles`, and pass it to the component's `className` prop. Then combine it with any class the component already applies using `mergeClasses`, so the parent's values win over the component's values. Avoid targeting Fluent's generated class names with global CSS, because those names are hashed and can change.

```tsx
import {
  Button,
  makeStyles,
  mergeClasses,
  tokens,
} from "@fluentui/react-components";

const useStyles = makeStyles({
  danger: {
    backgroundColor: tokens.colorPaletteRedBackground3,
    color: tokens.colorNeutralForegroundOnBrand,
  },
});

export function DangerButton(props: React.ComponentProps<typeof Button>) {
  const classes = useStyles();
  return (
    <Button
      {...props}
      className={mergeClasses(classes.danger, props.className)}
    />
  );
}
```

## 58: What is makeResetStyles and when would you use it?

`makeResetStyles` creates a style set that is applied without a hook and is intended for resetting or setting base styles on a root element, such as a body or a container that holds many components. It returns a hook like `makeStyles`, but the styles it creates are not merged in the same way. Use `makeStyles` for component classes and reach for `makeResetStyles` only when you need a one-time base reset, for example on a wrapper that contains a third-party element.

```tsx
import {
  makeResetStyles,
  makeStyles,
  tokens,
} from "@fluentui/react-components";

const useResetStyles = makeResetStyles({
  fontFamily: tokens.fontFamilyBase,
  color: tokens.colorNeutralForeground1,
});

const useLayoutStyles = makeStyles({
  root: { display: "grid", gap: tokens.spacingVerticalM },
});

export function ReportWrapper({ children }: { children: React.ReactNode }) {
  const resetClass = useResetStyles();
  const classes = useLayoutStyles();
  return (
    <section className={`${resetClass} ${classes.root}`}>{children}</section>
  );
}
```

## 59: How do slots work when you pass content to a Fluent component?

Each slot of a Fluent component is exposed as a top-level prop with the same name, such as `contentBefore` on `Input`. A slot accepts a plain value, a JSX element, or an object with the props of the component the slot renders. The object form lets you pass props such as a status to a nested component without creating that component yourself.

```tsx
import { Avatar, Input } from "@fluentui/react-components";

export function StatusAvatar() {
  return <Avatar name="Ada Lovelace" badge={{ status: "available" }} />;
}

export function SearchInput() {
  return <Input contentBefore="Search:" placeholder="Type to filter" />;
}
```

## 60: How do useArrowNavigationGroup and useFocusableGroup help with keyboard focus?

Both are hooks that manage keyboard focus for a group of elements. `useArrowNavigationGroup` moves focus between items with the arrow keys, which suits toolbars and lists, while `useFocusableGroup` changes how the Tab key moves through a group, so the group behaves as one focus unit. Use them when you build a custom widget that needs focus behavior the built-in components do not provide, and spread the returned attributes onto the container element.

```tsx
import { Button, useArrowNavigationGroup } from "@fluentui/react-components";

export function CustomToolbar() {
  const arrowNavigation = useArrowNavigationGroup({ axis: "horizontal" });

  return (
    <div role="toolbar" aria-label="Quick actions" {...arrowNavigation}>
      <Button>Undo</Button>
      <Button>Redo</Button>
      <Button>Copy</Button>
    </div>
  );
}
```

## 61: How do you render a basic DataGrid?

`DataGrid` is the full-featured table in Fluent UI v9, and it is exported from `@fluentui/react-components`. Pass the rows as `items` and the column definitions as `columns`, and give each row a stable id with `getRowId`. Render the header with `DataGridHeader` and `DataGridHeaderCell`, and the rows with `DataGridBody` and `DataGridRow`.

```tsx
import {
  DataGrid,
  DataGridBody,
  DataGridCell,
  DataGridHeader,
  DataGridHeaderCell,
  DataGridRow,
  createTableColumn,
  TableCellLayout,
} from "@fluentui/react-components";

type Invoice = { id: string; customer: string; total: number };

const items: Invoice[] = [
  { id: "inv-1", customer: "Acme", total: 1200 },
  { id: "inv-2", customer: "Globex", total: 480 },
];

const columns = [
  createTableColumn<Invoice>({
    columnId: "customer",
    renderHeaderCell: () => "Customer",
    renderCell: (item) => <TableCellLayout>{item.customer}</TableCellLayout>,
  }),
  createTableColumn<Invoice>({
    columnId: "total",
    renderHeaderCell: () => "Total",
    renderCell: (item) => <TableCellLayout>{item.total}</TableCellLayout>,
  }),
];

export function InvoiceGrid() {
  return (
    <DataGrid
      items={items}
      columns={columns}
      getRowId={(item) => item.id}
      aria-label="Invoices"
    >
      <DataGridHeader>
        <DataGridRow>
          {({ renderHeaderCell }) => (
            <DataGridHeaderCell>{renderHeaderCell()}</DataGridHeaderCell>
          )}
        </DataGridRow>
      </DataGridHeader>
      <DataGridBody<Invoice>>
        {({ item, rowId }) => (
          <DataGridRow<Invoice> key={rowId}>
            {({ renderCell }) => (
              <DataGridCell>{renderCell(item)}</DataGridCell>
            )}
          </DataGridRow>
        )}
      </DataGridBody>
    </DataGrid>
  );
}
```

## 62: How does the DataGridBody render function work?

`DataGridBody` takes a render function as its child, and React calls it once for each item with `item` and `rowId`. Inside it you return a `DataGridRow` whose own child is another render function that receives `renderCell` for each column. Use `renderCell(item)` inside `DataGridCell`, so the cell content matches the column definition.

```tsx
import {
  DataGridBody,
  DataGridCell,
  DataGridRow,
} from "@fluentui/react-components";

type Task = { id: string; title: string };

export function TaskRows({ tasks }: { tasks: Task[] }) {
  return (
    <DataGridBody<Task>>
      {({ item, rowId }) => (
        <DataGridRow<Task> key={rowId}>
          {({ renderCell }) => <DataGridCell>{renderCell(item)}</DataGridCell>}
        </DataGridRow>
      )}
    </DataGridBody>
  );
}
```

## 63: How do you keep DataGrid sort state under your control?

`DataGrid` accepts `sortState` and `onSortChange` as a controlled pair, the same way the other controlled components work. Each column gets a `compare` function through `createTableColumn`, and the grid calls `onSortChange` with the next sort state when the user activates a sortable header. Store that state in React and sort the rows yourself, or send the state to your server when the data is large.

```tsx
import { useState } from "react";
import {
  DataGrid,
  createTableColumn,
  TableCellLayout,
} from "@fluentui/react-components";
import type { DataGridProps } from "@fluentui/react-components";

type SortState = Parameters<NonNullable<DataGridProps["onSortChange"]>>[1];

type Row = { id: string; name: string };

const columns = [
  createTableColumn<Row>({
    columnId: "name",
    compare: (a, b) => a.name.localeCompare(b.name),
    renderHeaderCell: () => "Name",
    renderCell: (item) => <TableCellLayout>{item.name}</TableCellLayout>,
  }),
];

export function SortableNames({ rows }: { rows: Row[] }) {
  const [sortState, setSortState] = useState<SortState>({
    sortColumn: "name",
    sortDirection: "ascending",
  });

  return (
    <DataGrid
      items={rows}
      columns={columns}
      getRowId={(row) => row.id}
      sortState={sortState}
      onSortChange={(_, next) => setSortState(next)}
    />
  );
}
```

## 64: How do you enable row selection in a DataGrid?

Set `selectionMode` on the `DataGrid` to `single` or `multiselect`, and keep the chosen rows in `selectedItems`. The `onSelectionChange` handler receives the new selection as data, so you can store it in state. Each row that should show a checkbox needs a `selectionCell` prop on `DataGridRow`, which renders the selection control for that row.

```tsx
import { useState } from "react";
import {
  DataGrid,
  DataGridBody,
  DataGridCell,
  DataGridRow,
  DataGridHeader,
  DataGridHeaderCell,
  createTableColumn,
  TableCellLayout,
} from "@fluentui/react-components";

type Server = { id: string; host: string };

const columns = [
  createTableColumn<Server>({
    columnId: "host",
    renderHeaderCell: () => "Host",
    renderCell: (item) => <TableCellLayout>{item.host}</TableCellLayout>,
  }),
];

export function ServerSelector({ servers }: { servers: Server[] }) {
  const [selected, setSelected] = useState<Set<string | number>>(new Set());

  return (
    <DataGrid
      items={servers}
      columns={columns}
      getRowId={(s) => s.id}
      selectionMode="multiselect"
      selectedItems={selected}
      onSelectionChange={(_, data) => setSelected(new Set(data.selectedItems))}
      aria-label="Servers"
    >
      <DataGridHeader>
        <DataGridRow selectionCell={{ "aria-label": "Select all servers" }}>
          {({ renderHeaderCell }) => (
            <DataGridHeaderCell>{renderHeaderCell()}</DataGridHeaderCell>
          )}
        </DataGridRow>
      </DataGridHeader>
      <DataGridBody<Server>>
        {({ item, rowId }) => (
          <DataGridRow<Server>
            key={rowId}
            selectionCell={{ "aria-label": `Select ${item.host}` }}
          >
            {({ renderCell }) => (
              <DataGridCell>{renderCell(item)}</DataGridCell>
            )}
          </DataGridRow>
        )}
      </DataGridBody>
    </DataGrid>
  );
}
```

## 65: How do you make DataGrid columns resizable?

Set `resizableColumns` on the `DataGrid` to let users drag column edges. Use `columnSizingOptions` to set a minimum width, an ideal width and the padding for each column, keyed by column id. The `onColumnResize` handler reports the new sizes if you need to save them between visits.

```tsx
import {
  DataGrid,
  createTableColumn,
  TableCellLayout,
} from "@fluentui/react-components";
import type { TableColumnSizingOptions } from "@fluentui/react-components";

type Row = { id: string; name: string; email: string };

const columns = [
  createTableColumn<Row>({
    columnId: "name",
    renderHeaderCell: () => "Name",
    renderCell: (item) => <TableCellLayout>{item.name}</TableCellLayout>,
  }),
  createTableColumn<Row>({
    columnId: "email",
    renderHeaderCell: () => "Email",
    renderCell: (item) => <TableCellLayout>{item.email}</TableCellLayout>,
  }),
];

const columnSizingOptions: TableColumnSizingOptions = {
  name: { minWidth: 120, idealWidth: 180 },
  email: { minWidth: 200, idealWidth: 280 },
};

export function ResizableUsers({ rows }: { rows: Row[] }) {
  return (
    <DataGrid
      items={rows}
      columns={columns}
      getRowId={(r) => r.id}
      resizableColumns
      columnSizingOptions={columnSizingOptions}
      aria-label="Users"
    />
  );
}
```

## 66: What does createTableColumn do?

`createTableColumn` is a helper that returns a column definition with defaults filled in. You pass a `columnId` and the render functions, and it returns the object that `DataGrid` expects, including a `compare` function. Use one `createTableColumn` call per column and define the columns outside the component, so the array is not rebuilt on every render.

```tsx
import { createTableColumn, TableCellLayout } from "@fluentui/react-components";

type Order = { id: string; placedAt: Date; total: number };

export const orderColumns = [
  createTableColumn<Order>({
    columnId: "placedAt",
    compare: (a, b) => a.placedAt.getTime() - b.placedAt.getTime(),
    renderHeaderCell: () => "Placed",
    renderCell: (item) => (
      <TableCellLayout>{item.placedAt.toLocaleDateString()}</TableCellLayout>
    ),
  }),
  createTableColumn<Order>({
    columnId: "total",
    compare: (a, b) => a.total - b.total,
    renderHeaderCell: () => "Total",
    renderCell: (item) => (
      <TableCellLayout>{item.total.toFixed(2)}</TableCellLayout>
    ),
  }),
];
```

## 67: How do you build a custom brand theme with createLightTheme?

Fluent UI derives a full theme from a brand ramp, which is an object of 16 colors keyed from `10` to `160`, typed as `BrandVariants`. Pass the ramp to `createLightTheme` or `createDarkTheme` to get a theme object, and give that to `FluentProvider`. Generate the ramp with a design tool, because hand-picking 16 shades is error-prone.

```tsx
import {
  BrandVariants,
  createDarkTheme,
  createLightTheme,
  FluentProvider,
} from "@fluentui/react-components";

const brand: BrandVariants = {
  10: "#061B0D",
  20: "#0D2E18",
  30: "#15421F",
  40: "#1D5A2A",
  50: "#25733A",
  60: "#2E8C47",
  70: "#3AA455",
  80: "#4CB969",
  90: "#68C982",
  100: "#86D79B",
  110: "#A5E4B6",
  120: "#C2EFD0",
  130: "#DDF7E6",
  140: "#EEFBF3",
  150: "#F6FDF9",
  160: "#FBFEFC",
};

export const lightTheme = createLightTheme(brand);
export const darkTheme = createDarkTheme(brand);

export function BrandedApp({ children }: { children: React.ReactNode }) {
  return <FluentProvider theme={lightTheme}>{children}</FluentProvider>;
}
```

## 68: How do you follow the operating system color scheme?

Read the `prefers-color-scheme` media query in the browser, keep the result in state, and pass `webLightTheme` or `webDarkTheme` to `FluentProvider` based on it. Listen for changes to the query so the theme updates when the user switches the OS setting while the app is open. Fluent UI does not read the OS setting for you, so this logic belongs in your app.

```tsx
import { useEffect, useState } from "react";
import {
  FluentProvider,
  webDarkTheme,
  webLightTheme,
} from "@fluentui/react-components";

function usePrefersDark(): boolean {
  const query = "(prefers-color-scheme: dark)";
  const [dark, setDark] = useState(() => window.matchMedia(query).matches);

  useEffect(() => {
    const media = window.matchMedia(query);
    const onChange = (event: MediaQueryListEvent) => setDark(event.matches);
    media.addEventListener("change", onChange);
    return () => media.removeEventListener("change", onChange);
  }, []);

  return dark;
}

export function ThemedRoot({ children }: { children: React.ReactNode }) {
  const dark = usePrefersDark();
  return (
    <FluentProvider theme={dark ? webDarkTheme : webLightTheme}>
      {children}
    </FluentProvider>
  );
}
```

## 69: Can you put a different theme on one part of the page?

Yes. A nested `FluentProvider` overrides the theme for everything below it, so you can give a sidebar or a preview panel its own theme. Tokens inside the nested provider resolve to the nested theme, and the outer components keep the outer theme. Keep nesting shallow, because each provider adds its own set of CSS variables to the DOM.

```tsx
import {
  Button,
  FluentProvider,
  webDarkTheme,
  webLightTheme,
} from "@fluentui/react-components";

export function PageWithDarkPanel() {
  return (
    <FluentProvider theme={webLightTheme}>
      <Button appearance="primary">Light page action</Button>
      <FluentProvider theme={webDarkTheme}>
        <div style={{ padding: 16 }}>
          <Button appearance="primary">Dark panel action</Button>
        </div>
      </FluentProvider>
    </FluentProvider>
  );
}
```

## 70: Why do Dialog and Menu content need FluentProvider, and what does applyStylesToPortals do?

Dialogs, menus, tooltips and other floating content render through a portal into `document.body`, outside the DOM position of your component. `FluentProvider` passes its theme styles into those portals, and the `applyStylesToPortals` prop controls this, defaulting to `true`. Set it to `false` only when you deliberately want portal content to ignore the provider's theme, which is rare.

```tsx
import { FluentProvider, webLightTheme } from "@fluentui/react-components";

export function App() {
  return (
    <FluentProvider theme={webLightTheme} applyStylesToPortals>
      {/* Dialogs and menus opened inside this tree receive the same theme. */}
      <main>Application content</main>
    </FluentProvider>
  );
}
```

## 71: How do you set up right-to-left layout?

Pass `dir="rtl"` to `FluentProvider`, and set the `lang` attribute on the `html` element to the language code of your app. The provider sets the text direction and the generated styles for the subtree, so components mirror their layout. Test RTL with real content, because your own `makeStyles` values that use left and right need to be mirrored by hand or by logical properties.

```tsx
import {
  FluentProvider,
  webLightTheme,
  Button,
} from "@fluentui/react-components";

export function ArabicShell() {
  return (
    <FluentProvider theme={webLightTheme} dir="rtl">
      <div style={{ padding: 16 }}>
        <Button appearance="primary">حفظ</Button>
      </div>
    </FluentProvider>
  );
}
```

## 72: How do you test Fluent UI components with Testing Library?

Create a small render helper that wraps the component in `FluentProvider`, so the component gets its theme and portals work as they do in the app. Then query elements by role and name, which is how Fluent components expose themselves to assistive technology. Test behavior through user events, not Griffel class names, because the class names are generated and can change.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import {
  Button,
  FluentProvider,
  webLightTheme,
} from "@fluentui/react-components";

function renderWithTheme(ui: React.ReactElement) {
  return render(<FluentProvider theme={webLightTheme}>{ui}</FluentProvider>);
}

test("calls onClick when the button is pressed", async () => {
  const onClick = jest.fn();
  renderWithTheme(<Button onClick={onClick}>Save</Button>);

  await userEvent.click(screen.getByRole("button", { name: "Save" }));

  expect(onClick).toHaveBeenCalledTimes(1);
});
```

## 73: How do you connect Fluent Input and Field to react-hook-form?

Use react-hook-form's `Controller` to bridge the form state and the Fluent control. Render the `Field` with the `validationMessage` from `fieldState.error`, and pass `field.value` and `field.onChange` to the `Input`, reading the new text from `data.value`. Keep the validation rules in the `Controller` so the message and the control stay in sync.

```tsx
import { useForm, Controller } from "react-hook-form";
import { Button, Field, Input } from "@fluentui/react-components";

type FormValues = { email: string };

export function SignupForm() {
  const { control, handleSubmit } = useForm<FormValues>({
    defaultValues: { email: "" },
  });

  return (
    <form onSubmit={handleSubmit((values) => console.log(values))}>
      <Controller
        name="email"
        control={control}
        rules={{ required: "Email is required" }}
        render={({ field, fieldState }) => (
          <Field
            label="Email"
            required
            validationState={fieldState.error ? "error" : "none"}
            validationMessage={fieldState.error?.message}
          >
            <Input
              type="email"
              value={field.value}
              onChange={(_, data) => field.onChange(data.value)}
              onBlur={field.onBlur}
            />
          </Field>
        )}
      />
      <Button type="submit" appearance="primary">
        Sign up
      </Button>
    </form>
  );
}
```

## 74: How do you set up FluentProvider in a Next.js App Router project?

In the App Router, the layout is a server component, but `FluentProvider` uses browser hooks, so put it in a separate client component. Create `providers.tsx` with the `"use client"` directive, render `FluentProvider` inside it, and wrap `children` with that component in `layout.tsx`. The page components can then stay on the server while the Fluent UI components run on the client.

```tsx
// app/providers.tsx
"use client";

import { FluentProvider, webLightTheme } from "@fluentui/react-components";

export function Providers({ children }: { children: React.ReactNode }) {
  return <FluentProvider theme={webLightTheme}>{children}</FluentProvider>;
}
```

```tsx
// app/layout.tsx
import { Providers } from "./providers";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>
        <Providers>{children}</Providers>
      </body>
    </html>
  );
}
```

## 75: How do you set up FluentProvider in a Next.js Pages Router project?

In the Pages Router, wrap the page component in `_app.tsx` with `FluentProvider`. Because the pages are rendered on the server and hydrated on the client, make sure the theme is the same on both sides, which a fixed theme object gives you. Use `dir` and the theme prop on the provider, and avoid reading the window or the OS setting during the first render.

```tsx
// pages/_app.tsx
import type { AppProps } from "next/app";
import { FluentProvider, webLightTheme } from "@fluentui/react-components";

export default function App({ Component, pageProps }: AppProps) {
  return (
    <FluentProvider theme={webLightTheme}>
      <Component {...pageProps} />
    </FluentProvider>
  );
}
```

## 76: What is the Portal component and when do you need a custom mount node?

`Portal` renders its children into a different part of the DOM, by default a new node appended to `document.body`. Fluent UI uses it internally for dialogs, menus and tooltips, and you can use it for your own overlays. Pass `mountNode` when the content must live inside a specific container, such as an element with its own stacking context.

```tsx
import { Portal, Text } from "@fluentui/react-components";

export function ContainerOverlay({ container }: { container: HTMLElement }) {
  return (
    <Portal mountNode={container}>
      <Text>Rendered inside the chosen container.</Text>
    </Portal>
  );
}
```

## 77: How do you use Fluent UI inside an iframe?

Fluent UI styles are injected into the document that the provider is attached to, so an iframe needs its own `FluentProvider` and its own Griffel renderer. Pass the iframe's `document` to `FluentProvider` through `targetDocument`, and pass the same document to `RendererProvider` from `@griffel/react`. Without both, components inside the frame render unstyled.

```tsx
import { FluentProvider, webLightTheme } from "@fluentui/react-components";

export function FrameContent({
  frameDocument,
  children,
}: {
  frameDocument: Document;
  children: React.ReactNode;
}) {
  return (
    <FluentProvider theme={webLightTheme} targetDocument={frameDocument}>
      {children}
    </FluentProvider>
  );
}
```

## 78: How do you control a Menu from your own state?

Give `Menu` the `open` prop and an `onOpenChange` handler, the same pattern as `Dialog`. The handler receives a data object with the requested `open` value, so you can close the menu after an item action or when an async request finishes. Without these props, the menu manages its own open state.

```tsx
import { useState } from "react";
import {
  Button,
  Menu,
  MenuItem,
  MenuList,
  MenuPopover,
  MenuTrigger,
} from "@fluentui/react-components";

export function ControlledMenu() {
  const [open, setOpen] = useState(false);

  return (
    <Menu open={open} onOpenChange={(_, data) => setOpen(data.open)}>
      <MenuTrigger disableButtonEnhancement>
        <Button>Options</Button>
      </MenuTrigger>
      <MenuPopover>
        <MenuList>
          <MenuItem onClick={() => setOpen(false)}>Rename</MenuItem>
          <MenuItem onClick={() => setOpen(false)}>Duplicate</MenuItem>
        </MenuList>
      </MenuPopover>
    </Menu>
  );
}
```

## 79: How do you create checkable menu items with MenuItemCheckbox and MenuItemRadio?

`MenuItemCheckbox` and `MenuItemRadio` render menu items that show a check mark, and `MenuGroup` with `MenuGroupHeader` groups them under a heading. Each item has a `name` for its group and a `value`. Keep the checked values in your state as a record of group name to selected values, pass it to `Menu` as `checkedValues`, and update it in `onCheckedValueChange`. Use `MenuItemRadio` for choices where only one can be on at a time.

```tsx
import { useState } from "react";
import {
  Button,
  Menu,
  MenuGroup,
  MenuGroupHeader,
  MenuItemCheckbox,
  MenuItemRadio,
  MenuList,
  MenuPopover,
  MenuTrigger,
} from "@fluentui/react-components";

export function ViewMenu() {
  const [checkedValues, setCheckedValues] = useState<Record<string, string[]>>({
    show: ["grid"],
    density: ["comfortable"],
  });

  return (
    <Menu
      checkedValues={checkedValues}
      onCheckedValueChange={(_, { name, checkedItems }) =>
        setCheckedValues((current) => ({ ...current, [name]: checkedItems }))
      }
    >
      <MenuTrigger disableButtonEnhancement>
        <Button>View</Button>
      </MenuTrigger>
      <MenuPopover>
        <MenuList>
          <MenuItemCheckbox name="show" value="grid">
            Show grid
          </MenuItemCheckbox>
          <MenuGroup>
            <MenuGroupHeader>Density</MenuGroupHeader>
            <MenuItemRadio name="density" value="compact">
              Compact
            </MenuItemRadio>
            <MenuItemRadio name="density" value="comfortable">
              Comfortable
            </MenuItemRadio>
          </MenuGroup>
        </MenuList>
      </MenuPopover>
    </Menu>
  );
}
```

## 80: How do you allow several values in a Combobox?

Set the `multiselect` prop on `Combobox`. Keep the chosen values in an array and pass it to `selectedOptions`, and read `data.selectedOptions` in `onOptionSelect` to update that array. The combobox shows the selected values in its input, so use `value` to control the text the user sees.

```tsx
import { useState } from "react";
import { Combobox, Option } from "@fluentui/react-components";
import type { ComboboxProps } from "@fluentui/react-components";

const tags = ["bug", "design", "docs", "urgent"];

export function TagPicker() {
  const [selected, setSelected] = useState<string[]>([]);

  const onOptionSelect: ComboboxProps["onOptionSelect"] = (_, data) => {
    setSelected(data.selectedOptions);
  };

  return (
    <Combobox
      multiselect
      aria-label="Tags"
      placeholder="Choose tags"
      selectedOptions={selected}
      value={selected.join(", ")}
      onOptionSelect={onOptionSelect}
    >
      {tags.map((tag) => (
        <Option key={tag} value={tag}>
          {tag}
        </Option>
      ))}
    </Combobox>
  );
}
```

## 81: What are the modal types of a Dialog?

The `modalType` prop on `Dialog` accepts `modal`, `non-modal` and `alert`. A modal dialog blocks the page behind it and traps focus, which is the default. Use `non-modal` for panels that let the user keep working in the page, and `alert` for urgent messages that need an explicit answer, which screen readers announce more assertively.

```tsx
import {
  Button,
  Dialog,
  DialogBody,
  DialogContent,
  DialogSurface,
  DialogTitle,
  DialogTrigger,
} from "@fluentui/react-components";

export function UrgentAlert() {
  return (
    <Dialog modalType="alert">
      <DialogTrigger disableButtonEnhancement>
        <Button>Show alert</Button>
      </DialogTrigger>
      <DialogSurface>
        <DialogBody>
          <DialogTitle>Session expiring</DialogTitle>
          <DialogContent>
            Save your work now to avoid losing changes.
          </DialogContent>
        </DialogBody>
      </DialogSurface>
    </Dialog>
  );
}
```

## 82: How do you build a side panel with Drawer?

`Drawer` is a panel that slides in from an edge of the window. Control it with `open` and `onOpenChange`, choose the edge with `position`, which accepts `start`, `end` or `bottom`, and put the content in `DrawerHeader` and `DrawerBody`. Drawers suit filters, details and settings that the user may open repeatedly.

```tsx
import { useState } from "react";
import {
  Button,
  Drawer,
  DrawerBody,
  DrawerHeader,
  DrawerHeaderTitle,
} from "@fluentui/react-components";
import { DismissRegular } from "@fluentui/react-icons";

export function DetailsDrawer() {
  const [open, setOpen] = useState(false);

  return (
    <>
      <Button onClick={() => setOpen(true)}>Show details</Button>
      <Drawer
        open={open}
        position="end"
        onOpenChange={(_, data) => setOpen(data.open)}
      >
        <DrawerHeader>
          <DrawerHeaderTitle
            action={
              <Button
                appearance="subtle"
                icon={<DismissRegular />}
                onClick={() => setOpen(false)}
                aria-label="Close"
              />
            }
          >
            Order details
          </DrawerHeaderTitle>
        </DrawerHeader>
        <DrawerBody>Order #1042 shipped on Monday.</DrawerBody>
      </Drawer>
    </>
  );
}
```

## 83: How do you control the Tooltip arrow and visibility?

`Tooltip` accepts `withArrow` to draw a pointer toward its target, and `positioning` to choose the side of the target it appears on. Its `visible` and `onVisibleChange` props give you control over showing the tooltip, which is useful in tests or when a tooltip should appear after an error. Keep tooltip text short, since it is not meant for long instructions.

```tsx
import { useState } from "react";
import { Button, Tooltip } from "@fluentui/react-components";

export function ArrowTooltip() {
  const [visible, setVisible] = useState(false);

  return (
    <Tooltip
      content="Copy link"
      relationship="label"
      withArrow
      visible={visible}
      onVisibleChange={(_, data) => setVisible(data.visible)}
    >
      <Button>Copy</Button>
    </Tooltip>
  );
}
```

## 84: How do you control which accordion panels are open?

Pass `openItems` and an `onToggle` handler to `Accordion`. `openItems` is the list of item values that are open, and `onToggle` gives you the item value the user toggled, which you use to update that list. Use this when other parts of the page need to open or close a panel, or when you need to save the open state.

```tsx
import { useState } from "react";
import {
  Accordion,
  AccordionHeader,
  AccordionItem,
  AccordionPanel,
  Button,
} from "@fluentui/react-components";
import type {
  AccordionToggleData,
  AccordionToggleEvent,
} from "@fluentui/react-components";

export function ControlledAccordion() {
  const [openItems, setOpenItems] = useState<string[]>(["shipping"]);

  const onToggle = (_: AccordionToggleEvent, data: AccordionToggleData) => {
    setOpenItems(data.openItems as string[]);
  };

  return (
    <>
      <Button onClick={() => setOpenItems(["shipping", "returns"])}>
        Open all
      </Button>
      <Accordion multiple openItems={openItems} onToggle={onToggle}>
        <AccordionItem value="shipping">
          <AccordionHeader>Shipping</AccordionHeader>
          <AccordionPanel>Orders ship within two days.</AccordionPanel>
        </AccordionItem>
        <AccordionItem value="returns">
          <AccordionHeader>Returns</AccordionHeader>
          <AccordionPanel>Returns are accepted for 30 days.</AccordionPanel>
        </AccordionItem>
      </Accordion>
    </>
  );
}
```

## 85: How do you build a tree view with Tree and TreeItem?

`Tree` renders a hierarchical list, and each `TreeItem` is a node. A node that has children puts them in a nested `Tree`, and `TreeItemLayout` lays out the content of the node, including the icon and the text. Tree items support keyboard navigation with the arrow keys out of the box, so you only need to supply the structure and labels.

```tsx
import { Tree, TreeItem, TreeItemLayout } from "@fluentui/react-components";

export function FileTree() {
  return (
    <Tree aria-label="Project files">
      <TreeItem itemType="branch" value="src">
        <TreeItemLayout>src</TreeItemLayout>
        <Tree>
          <TreeItem itemType="leaf" value="app">
            <TreeItemLayout>App.tsx</TreeItemLayout>
          </TreeItem>
          <TreeItem itemType="leaf" value="index">
            <TreeItemLayout>index.tsx</TreeItemLayout>
          </TreeItem>
        </Tree>
      </TreeItem>
    </Tree>
  );
}
```

## 86: How do you make a Card selectable?

A `Card` becomes selectable when you pass `selected`, `defaultSelected` or `onSelectionChange`. For controlled use, pass `selected` together with `onSelectionChange`. The handler receives the event and a data object with the new `selected` value. Use selectable cards for choices such as a plan or a template, and use a `RadioGroup` when the choice must be announced as part of a group.

```tsx
import { useState } from "react";
import { Card, CardHeader, Text } from "@fluentui/react-components";

export function PlanCard({ name, price }: { name: string; price: string }) {
  const [selected, setSelected] = useState(false);

  return (
    <Card
      selected={selected}
      onSelectionChange={(_, data) => setSelected(data.selected)}
      aria-label={`${name} plan`}
    >
      <CardHeader
        header={<Text weight="semibold">{name}</Text>}
        description={<Text>{price}</Text>}
      />
    </Card>
  );
}
```

## 87: How do you display an image with the Image component?

`Image` renders an `img` element with Fluent styling. The `fit` prop sets how the picture fills its box and accepts `none`, `center`, `contain`, `cover` and `default`, and the `shape` prop can round the corners or make the image circular. Always pass `alt` text, which is required for accessibility when the image carries information.

```tsx
import { Image } from "@fluentui/react-components";

export function ProductPhoto() {
  return (
    <Image
      src="/images/headphones.jpg"
      alt="Wireless headphones on a desk"
      width={240}
      height={160}
      fit="cover"
      shape="rounded"
    />
  );
}
```

## 88: How do you show a loading state on a button?

Put a `Spinner` in the button's `icon` slot while the request runs, and set `disabled` so the user cannot submit twice. Fluent's `Spinner` takes a small size that suits the button height. Swap the icon back when the request finishes, and keep the button text the same so the layout does not shift.

```tsx
import { useState } from "react";
import { Button, Spinner } from "@fluentui/react-components";

export function SubmitButton({ onSubmit }: { onSubmit: () => Promise<void> }) {
  const [busy, setBusy] = useState(false);

  const handleClick = async () => {
    setBusy(true);
    try {
      await onSubmit();
    } finally {
      setBusy(false);
    }
  };

  return (
    <Button
      appearance="primary"
      disabled={busy}
      onClick={handleClick}
      icon={busy ? <Spinner size="tiny" /> : undefined}
    >
      Submit
    </Button>
  );
}
```

## 89: How do you show a list of form errors with MessageBar?

Collect the validation messages into an array and render a `MessageBar` with `intent="error"` above the form when the array is not empty. List each message inside `MessageBarBody`, and move focus to the summary when the user submits, so screen reader users hear the problems. Keep the per-field `validationMessage` as well, so each field also shows its own error.

```tsx
import {
  MessageBar,
  MessageBarBody,
  MessageBarTitle,
} from "@fluentui/react-components";

export function ErrorSummary({ errors }: { errors: string[] }) {
  if (errors.length === 0) return null;

  return (
    <MessageBar intent="error">
      <MessageBarBody>
        <MessageBarTitle>
          Fix {errors.length} problem(s) to continue
        </MessageBarTitle>
        <ul>
          {errors.map((message) => (
            <li key={message}>{message}</li>
          ))}
        </ul>
      </MessageBarBody>
    </MessageBar>
  );
}
```

## 90: Why should makeStyles be called at module scope?

`makeStyles` builds its style object and registers the Griffel classes when it runs, and the returned hook reads those classes. Calling it inside a component creates a new set of styles on every render, which wastes work and can produce extra class names. Define each `makeStyles` at module scope and call the returned hook inside the component.

```tsx
import { makeStyles, tokens } from "@fluentui/react-components";

// Good: defined once at module scope.
const useStyles = makeStyles({
  title: { color: tokens.colorNeutralForeground1 },
});

export function Heading({ text }: { text: string }) {
  const classes = useStyles();
  return <h2 className={classes.title}>{text}</h2>;
}
```

## 91: What does the useFluent hook give you?

`useFluent` returns the context values that the nearest `FluentProvider` supplies, including the target document and the text direction. Custom components use it when they need to attach listeners to the right document or to respect `dir`. Only read the values you need, and prefer the component props when they are available.

```tsx
import { useEffect } from "react";
import { useFluent } from "@fluentui/react-components";

export function ScrollWatcher() {
  const { targetDocument } = useFluent();

  useEffect(() => {
    if (!targetDocument) return;
    const onScroll = () =>
      console.log(targetDocument.documentElement.scrollTop);
    targetDocument.addEventListener("scroll", onScroll);
    return () => targetDocument.removeEventListener("scroll", onScroll);
  }, [targetDocument]);

  return null;
}
```

## 92: How do you add a Spinner to a DataGrid loading state?

Render the spinner in place of the rows while the data loads, and render the grid normally when the data is ready. Keeping the `DataGrid` mounted and replacing only its body avoids losing the header and column layout. Give the `Spinner` a `label` so the loading state is announced to screen readers.

```tsx
import { Spinner } from "@fluentui/react-components";

export function LoadingRows() {
  return (
    <div style={{ display: "flex", justifyContent: "center", padding: 24 }}>
      <Spinner label="Loading rows" labelPosition="below" />
    </div>
  );
}
```

## 93: How do you handle the Toaster position on a mobile screen?

Set the `position` on the `Toaster` for the layout you want on desktop, and choose a bottom position for small screens where the top area is taken up by navigation. Use a media query check in JavaScript to pick the position when the app mounts. Keep the toast text short, because long toasts cover too much of a small screen.

```tsx
import { Toaster } from "@fluentui/react-components";

export function ResponsiveToaster() {
  const isSmall =
    typeof window !== "undefined" &&
    window.matchMedia("(max-width: 600px)").matches;

  return (
    <Toaster toasterId="responsive" position={isSmall ? "bottom" : "top-end"} />
  );
}
```

## 94: How do you use Persona with a presence badge?

`Persona` accepts an `avatar` slot, and the `avatar` props can include a `badge` with a presence `status`. The `status` values include `available`, `away`, `busy`, `do-not-disturb`, `offline` and `out-of-office`. Use this to show a user's availability next to their name in lists and chats.

```tsx
import { Persona } from "@fluentui/react-components";

export function TeammateRow() {
  return (
    <Persona
      name="Katherine Johnson"
      secondaryText="Available"
      avatar={{ badge: { status: "available" } }}
    />
  );
}
```

## 95: What is a common way to test a Fluent Dialog?

Dialogs render in a portal, so query them from the `document` with Testing Library's `screen` rather than from the container returned by `render`. Find the dialog by its role, which is `dialog` for `Dialog`, and then assert on the content inside it. The `toBeInTheDocument` matcher comes from `@testing-library/jest-dom`. Wait for the dialog to appear with `findByRole`, because the open animation can delay the element.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import {
  Button,
  Dialog,
  DialogBody,
  DialogContent,
  DialogSurface,
  DialogTitle,
  DialogTrigger,
  FluentProvider,
  webLightTheme,
} from "@fluentui/react-components";

function Example() {
  return (
    <Dialog>
      <DialogTrigger disableButtonEnhancement>
        <Button>Open</Button>
      </DialogTrigger>
      <DialogSurface>
        <DialogBody>
          <DialogTitle>Confirm</DialogTitle>
          <DialogContent>Are you sure?</DialogContent>
        </DialogBody>
      </DialogSurface>
    </Dialog>
  );
}

test("opens the confirm dialog", async () => {
  render(
    <FluentProvider theme={webLightTheme}>
      <Example />
    </FluentProvider>,
  );
  await userEvent.click(screen.getByRole("button", { name: "Open" }));
  expect(await screen.findByRole("dialog")).toBeInTheDocument();
});
```

## 96: How do you make a Button navigate to another page?

Fluent's `Button` renders a native `button` element, so it has no `href`, and wrapping a button in an anchor produces invalid, confusing markup. Use `Link` for navigation that should read as a link. When a control must look like a button but navigate, call your router from `onClick` on the `Button` instead.

```tsx
"use client";

import { useRouter } from "next/navigation";
import { Button, Link } from "@fluentui/react-components";

export function DocsActions() {
  const router = useRouter();

  return (
    <>
      <Link href="/docs">Read the docs</Link>
      <Button
        appearance="primary"
        onClick={() => router.push("/docs/getting-started")}
      >
        Get started
      </Button>
    </>
  );
}
```

## 97: Why do you wrap parts of a page in a Fluent Field instead of using a plain label?

`Field` connects the label, the hint and the validation message to the control inside it, and it sets the right `aria-describedby` and `aria-invalid` attributes for you. A plain `label` element can connect to the control, but it does not show validation text or required state in the same place. Use `Field` for form controls so all of these states stay consistent across the form.

```tsx
import { Field, Input } from "@fluentui/react-components";

export function PhoneField({ error }: { error?: string }) {
  return (
    <Field
      label="Phone"
      hint="Include the country code"
      validationMessage={error}
      validationState={error ? "error" : "none"}
    >
      <Input type="tel" />
    </Field>
  );
}
```

## 98: How do you run a Fluent v8 to v9 migration one component at a time?

Install `@fluentui/react-components` next to your v8 code and move one component at a time, changing its import to the v9 package and updating its props. v9 is designed to run side by side with v8, so you can keep the old `ThemeProvider` for the parts that still use v8 and add a `FluentProvider` for the migrated parts. The migration packages `@fluentui/react-migration-v8-v9` and `@fluentui/react-migration-v0-v9` provide shim components for the gaps.

```tsx
// v8 code keeps its ThemeProvider. Migrated screens use FluentProvider.
import {
  Button,
  FluentProvider,
  webLightTheme,
} from "@fluentui/react-components";

export function MigratedSettings() {
  return (
    <FluentProvider theme={webLightTheme}>
      <Button appearance="primary">Save</Button>
    </FluentProvider>
  );
}
```

## 99: How do you map v8 PrimaryButton and DefaultButton to v9?

In v9, `PrimaryButton` becomes `Button` with `appearance="primary"`, and `DefaultButton` becomes `Button` with the default appearance, which is `secondary`. The v8 `menuProps` object changes to a `Menu` with `MenuTrigger`, `MenuPopover` and `MenuList` as children. Check the component mapping page for each control, because some props were renamed, not just moved.

```tsx
// v8: <PrimaryButton text="Save" onClick={save} />
// v9:
import { Button } from "@fluentui/react-components";

export function SaveAction({ save }: { save: () => void }) {
  return (
    <Button appearance="primary" onClick={save}>
      Save
    </Button>
  );
}
```

## 100: What is the main reason to use the v8 migration shims instead of rewriting everything?

The shims let you keep v8 screens working while you migrate them in small steps, so you do not need one large rewrite that blocks releases. They wrap v9 components in an API that matches the v8 props for common controls, which lowers the risk for large apps. Plan to remove the shims once each screen is migrated, because they add bundle size and hide the v9 props you should learn.

```tsx
// Install once while migrating, then remove after the last v8 screen is gone.
// npm install @fluentui/react-migration-v8-v9
```

# Advanced Questions (101-150)

## 101: How does Griffel turn makeStyles objects into CSS at build time and at runtime?

Griffel compiles each `makeStyles` object into atomic CSS rules, which means one rule per CSS property and value pair, such as `color: red`. At runtime, the hook returns class names for those rules and inserts only the rules that are not already on the page. When build-time extraction is configured, the rules are generated during the build, so the runtime does less work. Because the classes are generated, you should never depend on their names.

## 102: Why does Griffel merge classes with mergeClasses instead of relying on CSS order?

Atomic classes are small, so two classes that set the same property do not override each other by their position in a stylesheet in a predictable way. `mergeClasses` resolves this by keeping the last value for each property it sees, in the order you pass the classes. The result is a single class string, so the outcome does not depend on which rules Griffel inserted first.

## 103: How do you write pseudo-classes and media queries in makeStyles?

Griffel supports nested selector keys inside a style object, such as `':hover'`, `':focus-visible'` and `':disabled'`, and it also accepts media query keys written as `'@media (max-width: 600px)'`. Nest the state or breakpoint keys inside the style for the element, so one class contains the full behavior. Keep the number of breakpoints small, because each rule adds to the stylesheet.

```tsx
import { makeStyles, tokens } from "@fluentui/react-components";

const useStyles = makeStyles({
  link: {
    color: tokens.colorBrandForegroundLink,
    ":hover": { textDecorationLine: "underline" },
    ":focus-visible": {
      outlineStyle: "solid",
      outlineWidth: "2px",
      outlineColor: tokens.colorStrokeFocus2,
    },
    "@media (max-width: 600px)": { fontSize: tokens.fontSizeBase200 },
  },
});
```

## 104: What is the performance cost of CSS variables on the FluentProvider?

`FluentProvider` writes every token as a CSS variable on its root `div`, so each node in the subtree inherits the whole set through the cascade. That makes theme changes cheap, because the variables update in one place, but adding many custom tokens increases the number of variables every element carries. Keep custom tokens to what the design needs, and avoid creating a new theme object on each render, because a new object causes the variables to be rewritten.

## 105: How should you override individual tokens in a custom theme?

Spread the predefined theme and override only the tokens you need, so the rest of the design stays consistent with the library. Put the theme object at module scope or memoize it, so the provider does not rewrite its variables on every render. The Fluent team advises against changing many tokens by hand, because the predefined theme is built from a consistent set of values.

```tsx
import { FluentProvider, webLightTheme } from "@fluentui/react-components";
import type { Theme } from "@fluentui/react-components";

const brandTheme: Theme = {
  ...webLightTheme,
  colorBrandBackground: "#0f6cbd",
  colorBrandBackgroundHover: "#115ea3",
};

export function BrandProvider({ children }: { children: React.ReactNode }) {
  return <FluentProvider theme={brandTheme}>{children}</FluentProvider>;
}
```

## 106: Why do the High Contrast themes not need custom work?

Fluent components detect Windows High Contrast mode through the system colors, and they switch to those colors automatically. The Fluent team asks you not to use the high contrast themes directly in your app, because the components already support the mode and a custom high contrast theme would conflict with the system colors. Test your own custom CSS in that mode, since `makeStyles` values you write yourself do not get the same treatment.

## 107: What is the difference between a rendered class and a static style in Griffel?

`makeStyles` returns classes that are applied to elements and that respond to props and state. `makeStaticStyles` is used for global rules that do not belong to a component, such as base typography or a reset for the document. Use `makeStaticStyles` sparingly, because its rules are global and can affect elements outside the Fluent components.

## 108: How does server-side rendering work with Griffel?

On the server, Griffel must collect the CSS for the classes that the render produces and send it to the browser with the HTML, or the page will flash unstyled. The `RendererProvider` component from `@griffel/react` passes a renderer to the tree, and `renderToStyleElements` returns the style elements for the rendered output. The Fluent docs have separate Next.js guides for the App Router and the Pages Router, and you should follow the one that matches your project instead of wiring the renderer by hand.

## 109: What are React 18 strict mode issues in Fluent UI v9?

The Fluent docs note that some bugs appear with Fluent UI v9 in React 18 only when strict mode is on, because strict mode double-invokes effects and renders. When you see an odd focus, portal or hydration problem, turn strict mode off temporarily to see whether it goes away, and then report the issue with a minimal repro. Do not leave strict mode off by default, because it is the best tool for finding other bugs.

## 110: Why can ids generated on the server differ from the client?

If you build ids with a counter or `Math.random` in the render, the server and client produce different values, which causes hydration warnings when the label and control ids do not match. `useId` from Fluent UI is designed to produce the same id on both sides, so use it for any `id` that connects a label to a control. Avoid computing ids from data that exists only on the client.

## 111: Why do Portal-based components need care during SSR?

A portal mounts into a DOM node such as `document.body`, and the server has no `document`. Portal content therefore cannot appear in the server HTML, so a dialog or menu that is open during the first server render shows up only after the client takes over. The Fluent docs have a page on the limitations with portals in SSR. Set the initial state of floating content to closed, and open it in an effect or after a user action, so the server and client agree on the first render.

## 112: How does tree shaking work with @fluentui/react-components?

The package is published as ES modules and declares `sideEffects: false`, so a bundler can drop the components you do not import when the build is production. Import named components from the root package, as in `import { Button } from '@fluentui/react-components'`, and avoid importing from internal paths. Check the bundle with an analyzer after you add a component, because a single barrel import can still pull in more code than expected in some setups.

## 113: How do you keep icon bundles small?

Import only the icons you use by name from `@fluentui/react-icons`. The icon package is a separate install from the components, so its size is driven by the icons you import rather than by the component library. Avoid wildcard imports and dynamic lookups by name, because they stop the bundler from knowing which icons to keep.

```tsx
import { AddRegular, SaveRegular } from "@fluentui/react-icons";

export function Actions() {
  return (
    <>
      <AddRegular />
      <SaveRegular />
    </>
  );
}
```

## 114: How does Fluent UI handle focus when a Dialog closes?

Fluent's focus management, built on the Tabster library, moves focus into a dialog when it opens and returns it to the trigger when it closes. The `useRestoreFocusTarget` hook is exported for custom components that need to put focus back on a specific element after they close. Give the trigger a visible, stable place in the page, because focus restoration fails if the element is removed or re-rendered while the dialog is open.

## 115: How do you make a custom component keep focus inside a group?

Use `useFocusableGroup` on a container that holds related controls, so the group controls how the Tab key enters and leaves it. Use `useArrowNavigationGroup` when the arrow keys should move between items, as in toolbars and lists. Combine these with the native element for the group's role, such as `toolbar` or `listbox`, so assistive technology announces the right pattern.

## 116: What are the accessibility responsibilities for a Field with custom content?

`Field` sets up the label, the hint and the validation message, and it connects them to the child control. When you put a custom control inside a `Field`, the control must accept the `id` and the `aria` attributes that `Field` passes, or the label will not be linked. Test custom controls with a screen reader and with keyboard only, because a visually correct control can still be unusable.

## 117: How do you build a custom table with headless table hooks?

`useTableFeatures` takes the rows and column definitions and returns a table state, and plugins such as `useTableSort` and `useTableSelection` add behavior to that state. This is the same machinery that `DataGrid` uses, so you can build a custom table layout while keeping sorting and selection logic. Use this route when the layout is unusual, and keep `DataGrid` when the standard layout is enough.

```tsx
import { useState } from "react";
import {
  createTableColumn,
  useTableFeatures,
  useTableSort,
} from "@fluentui/react-components";
import type { DataGridProps } from "@fluentui/react-components";

type SortState = Parameters<NonNullable<DataGridProps["onSortChange"]>>[1];

type Row = { id: string; name: string };

const columns = [
  createTableColumn<Row>({
    columnId: "name",
    compare: (a, b) => a.name.localeCompare(b.name),
    renderHeaderCell: () => "Name",
    renderCell: (item) => item.name,
  }),
];

export function useNameTable(rows: Row[]) {
  const [sortState, setSortState] = useState<SortState>({
    sortColumn: "name",
    sortDirection: "ascending",
  });

  return useTableFeatures({ columns, items: rows, getRowId: (row) => row.id }, [
    useTableSort({ sortState, onSortChange: (_, next) => setSortState(next) }),
  ]);
}
```

## 118: Why should you avoid the unstable hooks in production code?

Fluent marks some hooks with the `_unstable` suffix, such as `useTableColumnSizing_unstable`, to show that their API can change in a minor release. An unstable hook may work today and change its arguments or return value later, which breaks your code without a major version bump. Use stable APIs where they exist, and if you must use an unstable one, pin the version and read the changelog before each upgrade.

## 119: What are custom style hooks and when do you use them?

Fluent components accept a `customStyleHooks_unstable` setting on `FluentProvider`, which lets you replace the style hook for a component across the whole tree. It is an unstable API, so use it only when a theme token cannot express the change you need, such as a structural style that the component does not expose. Prefer `className` overrides with `mergeClasses` for one-off changes, because they are stable and easier to review.

## 120: How do you forward refs to Fluent components?

Fluent components forward refs to their root element, so you can pass a `ref` to `Button`, `Input` or `Dialog` surfaces and get the DOM node. Use the ref to measure, focus or scroll the element, and avoid reading its class names. For components that render a wrapper, the ref points to the outermost element that the component renders.

```tsx
import { useRef } from "react";
import { Button, Input } from "@fluentui/react-components";

export function FocusOnMount() {
  const inputRef = useRef<HTMLInputElement>(null);

  return (
    <>
      <Input ref={inputRef} placeholder="Search" />
      <Button onClick={() => inputRef.current?.focus()}>Focus search</Button>
    </>
  );
}
```

## 121: What does getNativeElementProps do for component authors?

`getNativeElementProps` filters a props object down to the attributes that the native element accepts, so a custom component can pass through valid DOM props such as `aria-label` and `data-*` attributes without leaking its own props. It takes the element name and the props, and returns the filtered set. Use it when you wrap a native element and want the wrapper to behave like the element underneath.

## 122: How do slots and the slot helper work for component authors?

A component declares each slot in its props type with the `Slot` type from `@fluentui/react-utilities`, and the `slot` helper converts the prop value into an element with the right type. `slot.always` creates a slot that always renders, while `slot.optional` renders only when the prop is provided. Use the helper when you build a component that should accept user-supplied content, because it keeps the same `as` and props-object behavior that the built-in components have.

## 123: What is the hook-based composition pattern in Fluent UI?

Fluent components are split into a hook, such as `useButton_unstable`, which computes state and slots from props, and a render function that turns that state into JSX. This lets a custom component reuse the behavior of a built-in component while rendering its own structure. Because these hooks are marked unstable, treat the pattern as an advanced option, and prefer composing stable components first.

## 124: When should you choose DataGrid over the low-level Table components?

`DataGrid` brings sorting, selection, resizable columns and keyboard focus handling, so it suits data-heavy screens such as admin lists. The low-level `Table` components only render semantic table markup, so they suit a few static rows, such as a summary in a report. The cost of `DataGrid` is more code and more concepts, so do not use it for data that never changes or never needs sorting.

## 125: What are the trade-offs of wrapping Fluent components in your own component library?

A wrapper gives you one place to change props, theme usage and defaults, which limits the blast radius of a Fluent upgrade. The cost is a second API that your team must learn and document, and wrappers often drift from the upstream props. Wrap only the components your product uses often, and keep the wrapper props close to the Fluent props so that migrations stay simple.

## 126: How do you build a theme from user-provided brand colors safely?

Validate the input before you pass it to `createLightTheme`, because the factory expects exactly the 16 ramp steps and valid CSS color strings. Check each value against a strict pattern such as a six-digit hex code, and reject the whole ramp when any step is missing. The Fluent docs also note that theme values are escaped when serialized, but that escaping is not a full CSS validator, so validation is still your job.

```tsx
import { createLightTheme } from "@fluentui/react-components";
import type { BrandVariants } from "@fluentui/react-components";

const STEPS = [
  10, 20, 30, 40, 50, 60, 70, 80, 90, 100, 110, 120, 130, 140, 150, 160,
] as const;
const HEX = /^#[0-9a-fA-F]{6}$/;

export function themeFromRamp(input: Record<string, string>) {
  const ramp = {} as BrandVariants;

  for (const step of STEPS) {
    const value = input[String(step)];
    if (!value || !HEX.test(value)) {
      throw new Error(`Invalid brand color at step ${step}`);
    }
    ramp[step] = value;
  }

  return createLightTheme(ramp);
}
```

## 127: Why does a DataGrid re-render slowly when the parent re-renders?

`DataGrid` re-renders its rows when its props change, and inline column arrays or new render functions count as changed props on every parent render. Define `columns` at module scope or memoize them with `useMemo`, and keep `items` stable between renders. Pass a stable `getRowId` function, because an inline function also changes the identity on each render.

## 128: What is the Griffel SSR renderer's role in streaming HTML?

When a server streams HTML, the browser needs the Griffel rules for the components it receives, or those components look unstyled until the rules arrive. The Griffel renderer must be set up so that the rules it produces are sent with the HTML, and the Fluent docs cover the exact setup for each framework. Keep the provider at the top of the tree, so every component uses the same renderer.

## 129: How do you test the theme switching behavior without a browser?

Render the themed component twice, once inside each theme, and compare the computed style where it matters, or assert that the provider received the expected theme object. In jsdom, the CSS variables are not computed from the stylesheet, so assert on your own state rather than on the rendered colors. Use a visual regression tool for the actual color checks.

## 130: What changes when you upgrade the @fluentui/react-components minor version?

Fluent v9 uses semantic versioning, so a minor release can add components and props, but breaking changes wait for a major version. The changelog records fixes, new features and deprecations for each release, so read the entries for every minor version between your current release and the target. Some changes are marked as technically breaking, such as a Tabster coupling fix in the tag group, so check those entries carefully.

## 131: What deprecations appear in the Fluent v9 changelog?

The packaged changelog records deprecations such as `createSlideStyles`, which the motion refactor replaced with motion components and a `surfaceMotion` slot. Deprecated APIs keep working for a while, but new code should move to the replacement that the changelog names. Search the changelog for the word deprecate before each upgrade, and update your code while the old API still exists, so the change stays small.

## 132: How do you structure a large upgrade of Fluent UI across many packages?

Upgrade `@fluentui/react-components` first, then the packages that depend on it, and keep the versions of the Fluent family in step with one another. Run your tests and visual checks after each step, because a mismatch between internal packages can produce duplicate Griffel rules or unexpected styles. Commit the upgrade in its own change, separate from feature work, so a rollback stays simple.

## 133: How do you handle a Fluent component that does not yet offer a prop you need?

First check whether the prop exists on a slot or a sub-component, because many Fluent components expose their parts as slots, such as `contentBefore` on `Input`. If not, wrap the component and apply the change with a `className` built from `makeStyles` and `mergeClasses`. Report the gap upstream when it is a general need, and keep your wrapper small so that removing it later is easy.

## 134: How do you debug a component that renders without styles?

Check first that the component is inside a `FluentProvider`, and that the provider is not inside a different document or iframe without `targetDocument`. Next, inspect the root element for the CSS variables, because missing variables point to a provider problem, and check whether the generated class names are present in the document head. Last, look for a second copy of `@fluentui/react-components` or `@griffel/react` in your bundle, since two copies can register styles in separate renderers.

## 135: How do you debug a focus problem inside a Dialog?

Check whether the content that should be focused is inside the `DialogSurface`, because focus can only move to elements in the dialog's tree. Look for `tabIndex` values above zero, which break the natural tab order that Tabster follows. Use the browser's accessibility tree to confirm the role and name of each control, since most focus issues come from elements that look interactive but have no role.

## 136: How do you handle an icon that does not render in a Button?

Confirm that the icon is passed as an element to the `icon` prop, such as `icon={<AddRegular />}`, and not as a component type. Then confirm that the icon name exists in the installed version of `@fluentui/react-icons`, because icons are renamed between major releases. Add an `aria-label` to icon-only buttons so the control stays accessible even when the icon is missing.

## 137: How do you add a theme switcher that persists the choice?

Store the chosen theme name in `localStorage`, read it on the client, and pass the matching theme object to `FluentProvider`. Read the value inside an effect or after mount, so the server and client render the same default first and avoid a hydration mismatch. Fall back to the operating system setting when no value is stored.

```tsx
"use client";

import { useEffect, useState } from "react";
import {
  FluentProvider,
  webDarkTheme,
  webLightTheme,
} from "@fluentui/react-components";

const KEY = "theme";

export function PersistedThemeProvider({
  children,
}: {
  children: React.ReactNode;
}) {
  const [dark, setDark] = useState(false);

  useEffect(() => {
    const saved = window.localStorage.getItem(KEY);
    const prefersDark = window.matchMedia(
      "(prefers-color-scheme: dark)",
    ).matches;
    setDark(saved ? saved === "dark" : prefersDark);
  }, []);

  return (
    <FluentProvider theme={dark ? webDarkTheme : webLightTheme}>
      {children}
    </FluentProvider>
  );
}
```

## 138: How do you keep Fluent UI and the rest of a Next.js app in step during migration?

Keep the Fluent provider in one client component, and make every page render inside it, so migrated pages and unmigrated pages share one theme. Add the Fluent CSS setup from the Next.js guide once, not per page, so the styles are not registered twice. Check the page at the boundary between migrated and unmigrated screens, because spacing and typography differ between the old and new components.

## 139: What are the trade-offs of using Fluent UI for a consumer product?

Fluent UI is built around the Fluent design language, which suits Microsoft-style productivity apps, and its tokens make a consistent look easy. A consumer product with a distinct brand may need more theme work and some custom components to avoid looking like a Microsoft product. Weigh the design fit, the bundle size, and the team's familiarity with Griffel before you commit.

## 140: How do you decide between Fluent UI, a headless library and a styled library?

A styled library such as Fluent gives you complete components quickly, with design and accessibility decided for you. A headless library gives you accessible behavior and leaves all styling to you, which suits a custom design system. Choose Fluent when the design fits and speed matters, and choose a headless option when your design departs from Fluent's visual rules.

## 141: How do you check accessibility of Fluent UI components in your app?

Use automated checks such as axe in your tests to catch missing names and roles, and then check keyboard navigation by hand, because automated tools miss focus order problems. Test with a screen reader on the flows that matter most, such as forms and dialogs. Review every icon-only control for an accessible name, since Fluent cannot name a control that you did not label.

## 142: How do you handle a v8 theme when moving to v9?

Use the migration shim `createV9Theme` from the migration package to map your existing v8 theme to a v9 theme during the transition. This keeps your brand colors while the components change underneath. Once every screen uses v9 components, replace the shim with a theme built from `createLightTheme` and your brand ramp, which is the long-term setup.

## 143: How does the color mapping from v8 to v9 work?

v8 used palette slots such as `themePrimary`, while v9 uses semantic tokens such as `colorBrandBackground` and `colorNeutralForeground1`. The Fluent docs provide a color mapping page that shows which v9 token replaces each v8 palette value. Use that mapping as the source of truth when you restyle your own code, and avoid copying hex values directly, because the v9 tokens change with the theme.

## 144: What breaks when moving from merge-styles to Griffel?

Code that depends on v8 `mergeStyles` or `styled` helpers stops working in v9, because v9 uses Griffel classes instead of the v8 style engine. Styles written as v8 style objects must become `makeStyles` objects, with shorthands replacing the combined CSS properties. Plan this change per component, and remove the v8 style imports once the component no longer needs them.

## 145: How do you run v8 and v9 side by side during a migration?

v9 is designed to run next to v8, so both can be on the same page while you migrate. Keep each provider scoped to its own part of the tree, and use the migration shims for components you have not moved yet. Watch the bundle size, because both libraries ship code, and set a date to remove the v8 dependency.

## 146: What is a design decision you should document when you choose Fluent UI?

Record which theme you use, whether you build a brand ramp, how you handle dark mode, and which components you wrap or customize. These choices affect every screen, and a future team member needs them to keep the app consistent. Keep the record next to the code, so it changes with the theme and the wrappers.

## 147: Scenario: a dashboard with thousands of rows loads slowly. What do you check?

Start by checking whether the page renders all the rows at once, and whether the row and column definitions are rebuilt on every render. Move sorting and filtering to the server when the data set is large, and send only the page the user is viewing. Measure with the browser profiler before changing code, so you fix the real cost rather than a guess.

## 148: Scenario: a settings form must validate on submit and show a summary of errors. How do you build it?

Use `Field` for each control with its own `validationMessage`, collect all messages into a list on submit, and show them in a `MessageBar` above the form. Move focus to the summary, so screen reader users hear the problems, and focus the first invalid field when the user chooses to fix it. Keep the validation rules in one place, so the field messages and the summary always match.

## 149: Scenario: an app must switch to a customer's brand colors at runtime. How do you design it?

Generate a brand ramp for each customer ahead of time, validate it, and build one theme object per customer with `createLightTheme` and `createDarkTheme`. Cache the theme objects by customer id, so the provider receives the same object on every render and does not rewrite its variables. Load the customer's theme before the first render, which avoids a flash of the default theme.

## 150: Scenario: styles are missing inside an iframe-based editor. What do you check?

Confirm that the provider inside the frame receives the frame's document through `targetDocument`, and that the Griffel renderer uses the same document through `RendererProvider`. Check that the frame's head contains the generated style elements and that the page is not loading a second copy of the library in the frame. Once those match, test the portal content, because dialogs and menus in the frame need the same provider.
