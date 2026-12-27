# Carbon Design System Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 Carbon Design System interview questions with answers: 50 easy, 50 moderate and 50 advanced. The answers target `@carbon/react` 1.123.0, the React implementation of Carbon v11, used with function components and hooks. They also cover the Sass setup, design tokens, the 16-column grid, UI Shell, DataTable, Carbon Web Components, Carbon Charts, Icons and the v10 to v11 migration. The examples use TypeScript and TSX, and the [Carbon documentation](https://carbondesignsystem.com) remains the reference for exact props in each release.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Carbon Design System?](#1-what-is-carbon-design-system)
- [2: How do you install Carbon for a React project?](#2-how-do-you-install-carbon-for-a-react-project)
- [3: Which React versions does @carbon/react 1.123.0 support?](#3-which-react-versions-does-carbonreact-11230-support)
- [4: What is the difference between @carbon/react, @carbon/styles and @carbon/icons-react?](#4-what-is-the-difference-between-carbonreact-carbonstyles-and-carbonicons-react)
- [5: How do you load Carbon's styles in a React app?](#5-how-do-you-load-carbons-styles-in-a-react-app)
- [6: What are the kind values for the Carbon Button?](#6-what-are-the-kind-values-for-the-carbon-button)
- [7: How do you add an icon to a Carbon Button?](#7-how-do-you-add-an-icon-to-a-carbon-button)
- [8: What does the Theme component do?](#8-what-does-the-theme-component-do)
- [9: What is GlobalTheme and how does it differ from Theme?](#9-what-is-globaltheme-and-how-does-it-differ-from-theme)
- [10: What are the four themes that Carbon ships?](#10-what-are-the-four-themes-that-carbon-ships)
- [11: What is the Layer component used for?](#11-what-is-the-layer-component-used-for)
- [12: How do you read the current layer level in a component?](#12-how-do-you-read-the-current-layer-level-in-a-component)
- [13: How does the Carbon grid work?](#13-how-does-the-carbon-grid-work)
- [14: Which breakpoints does the Column component accept?](#14-which-breakpoints-does-the-column-component-accept)
- [15: What do the narrow, condensed and fullWidth props on Grid do?](#15-what-do-the-narrow-condensed-and-fullwidth-props-on-grid-do)
- [16: What is the Tile component?](#16-what-is-the-tile-component)
- [17: What is the class name prefix Carbon uses in its CSS?](#17-what-is-the-class-name-prefix-carbon-uses-in-its-css)
- [18: What is Carbon's spacing scale?](#18-what-is-carbons-spacing-scale)
- [19: What motion tokens does Carbon provide?](#19-what-motion-tokens-does-carbon-provide)
- [20: Which colour tokens are used most often?](#20-which-colour-tokens-are-used-most-often)
- [21: Where do Carbon icons come from?](#21-where-do-carbon-icons-come-from)
- [22: What are Carbon pictograms and where are they?](#22-what-are-carbon-pictograms-and-where-are-they)
- [23: What is Carbon Web Components?](#23-what-is-carbon-web-components)
- [24: What is the DataTable component?](#24-what-is-the-datatable-component)
- [25: What are the two ways to pass a render function to DataTable?](#25-what-are-the-two-ways-to-pass-a-render-function-to-datatable)
- [26: How do you render a basic table without the DataTable helpers?](#26-how-do-you-render-a-basic-table-without-the-datatable-helpers)
- [27: What do getTableProps, getHeaderProps and getRowProps return?](#27-what-do-gettableprops-getheaderprops-and-getrowprops-return)
- [28: How do you add a toolbar above a DataTable?](#28-how-do-you-add-a-toolbar-above-a-datatable)
- [29: How do you enable row selection in a DataTable?](#29-how-do-you-enable-row-selection-in-a-datatable)
- [30: What are batch actions in a DataTable?](#30-what-are-batch-actions-in-a-datatable)
- [31: How do you make a column sortable in a DataTable?](#31-how-do-you-make-a-column-sortable-in-a-datatable)
- [32: How do you expand rows in a DataTable?](#32-how-do-you-expand-rows-in-a-datatable)
- [33: What are the main props of the Modal component?](#33-what-are-the-main-props-of-the-modal-component)
- [34: When should you use ComposedModal instead of Modal?](#34-when-should-you-use-composedmodal-instead-of-modal)
- [35: What is the UI Shell and which components does it include?](#35-what-is-the-ui-shell-and-which-components-does-it-include)
- [36: How do you build a side navigation with SideNav?](#36-how-do-you-build-a-side-navigation-with-sidenav)
- [37: What does the Content component do in the UI Shell?](#37-what-does-the-content-component-do-in-the-ui-shell)
- [38: What is SkipToContent and why use it?](#38-what-is-skiptocontent-and-why-use-it)
- [39: How do you build a text input with TextInput?](#39-how-do-you-build-a-text-input-with-textinput)
- [40: What is the difference between Select and Dropdown?](#40-what-is-the-difference-between-select-and-dropdown)
- [41: What is the Search component?](#41-what-is-the-search-component)
- [42: What is the Toggle component for?](#42-what-is-the-toggle-component-for)
- [43: What is InlineNotification and when do you use it?](#43-what-is-inlinenotification-and-when-do-you-use-it)
- [44: How do you show a loading state with Loading?](#44-how-do-you-show-a-loading-state-with-loading)
- [45: What is the Tag component used for?](#45-what-is-the-tag-component-used-for)
- [46: What is Tabs and how is it structured?](#46-what-is-tabs-and-how-is-it-structured)
- [47: What is the Stack component for?](#47-what-is-the-stack-component-for)
- [48: What is the Heading component?](#48-what-is-the-heading-component)
- [49: What do Carbon's FeatureFlags do?](#49-what-do-carbons-featureflags-do)
- [50: How do you type Carbon component props in TypeScript?](#50-how-do-you-type-carbon-component-props-in-typescript)

### Moderate Questions (51-100)

- [51: How do you show a validation error on a TextInput?](#51-how-do-you-show-a-validation-error-on-a-textinput)
- [52: How do you build a controlled Dropdown in Carbon?](#52-how-do-you-build-a-controlled-dropdown-in-carbon)
- [53: When would you choose ComboBox over Dropdown?](#53-when-would-you-choose-combobox-over-dropdown)
- [54: How do you add server-side pagination to a table?](#54-how-do-you-add-server-side-pagination-to-a-table)
- [55: How do you filter the rows of a DataTable yourself?](#55-how-do-you-filter-the-rows-of-a-datatable-yourself)
- [56: How do you add a custom sort to a DataTable column?](#56-how-do-you-add-a-custom-sort-to-a-datatable-column)
- [57: How do you use a Carbon DataTable in a Next.js App Router project?](#57-how-do-you-use-a-carbon-datatable-in-a-nextjs-app-router-project)
- [58: How do you import Carbon's global styles in Next.js?](#58-how-do-you-import-carbons-global-styles-in-nextjs)
- [59: How do you switch between light and dark themes at runtime?](#59-how-do-you-switch-between-light-and-dark-themes-at-runtime)
- [60: How do you test a component that uses Carbon with React Testing Library?](#60-how-do-you-test-a-component-that-uses-carbon-with-react-testing-library)
- [61: How do you configure Jest to handle Carbon's Sass imports?](#61-how-do-you-configure-jest-to-handle-carbons-sass-imports)
- [62: How do you give an icon-only Button an accessible name?](#62-how-do-you-give-an-icon-only-button-an-accessible-name)
- [63: How do you show a short help hint next to a control?](#63-how-do-you-show-a-short-help-hint-next-to-a-control)
- [64: How do you build a header menu with HeaderMenu?](#64-how-do-you-build-a-header-menu-with-headermenu)
- [65: How do you toggle the side navigation from the header?](#65-how-do-you-toggle-the-side-navigation-from-the-header)
- [66: What does OverflowMenu do and how do you add items to it?](#66-what-does-overflowmenu-do-and-how-do-you-add-items-to-it)
- [67: How do you use TableBatchActions to act on selected rows?](#67-how-do-you-use-tablebatchactions-to-act-on-selected-rows)
- [68: How do you show a toast after a save?](#68-how-do-you-show-a-toast-after-a-save)
- [69: What is the difference between Modal and ComposedModal for forms?](#69-what-is-the-difference-between-modal-and-composedmodal-for-forms)
- [70: How do you open a Modal from a button and return focus afterwards?](#70-how-do-you-open-a-modal-from-a-button-and-return-focus-afterwards)
- [71: How do you build a responsive layout with Grid and Column?](#71-how-do-you-build-a-responsive-layout-with-grid-and-column)
- [72: How do you lay out a form with Stack?](#72-how-do-you-lay-out-a-form-with-stack)
- [73: How do you add a date picker in Carbon?](#73-how-do-you-add-a-date-picker-in-carbon)
- [74: How do you use FileUploader in a form?](#74-how-do-you-use-fileuploader-in-a-form)
- [75: How do you make a Tabs component use controlled state?](#75-how-do-you-make-a-tabs-component-use-controlled-state)
- [76: How do you change Carbon's CSS class prefix in your app?](#76-how-do-you-change-carbons-css-class-prefix-in-your-app)
- [77: How do you include only some component styles to reduce CSS size?](#77-how-do-you-include-only-some-component-styles-to-reduce-css-size)
- [78: How do you use Carbon's colour tokens in your own CSS?](#78-how-do-you-use-carbons-colour-tokens-in-your-own-css)
- [79: How do you write Sass that uses Carbon's spacing and motion values?](#79-how-do-you-write-sass-that-uses-carbons-spacing-and-motion-values)
- [80: How do you use Carbon Web Components inside a React app?](#80-how-do-you-use-carbon-web-components-inside-a-react-app)
- [81: When would you use @carbon/web-components instead of @carbon/react?](#81-when-would-you-use-carbonweb-components-instead-of-carbonreact)
- [82: How do you add a Carbon chart to a React app?](#82-how-do-you-add-a-carbon-chart-to-a-react-app)
- [83: How do you import Carbon icons so the bundle stays small?](#83-how-do-you-import-carbon-icons-so-the-bundle-stays-small)
- [84: How do you use a pictogram in an empty state?](#84-how-do-you-use-a-pictogram-in-an-empty-state)
- [85: How do you show a loading placeholder for a table?](#85-how-do-you-show-a-loading-placeholder-for-a-table)
- [86: How do you use SkeletonText for a paragraph placeholder?](#86-how-do-you-use-skeletontext-for-a-paragraph-placeholder)
- [87: How do you group radio buttons with RadioButtonGroup?](#87-how-do-you-group-radio-buttons-with-radiobuttongroup)
- [88: How do you use a Checkbox with a label?](#88-how-do-you-use-a-checkbox-with-a-label)
- [89: How do you integrate Carbon form fields with React Hook Form?](#89-how-do-you-integrate-carbon-form-fields-with-react-hook-form)
- [90: What is the advantage of Carbon's Select over a plain HTML select in a form?](#90-what-is-the-advantage-of-carbons-select-over-a-plain-html-select-in-a-form)
- [91: How do you test row selection in a DataTable?](#91-how-do-you-test-row-selection-in-a-datatable)
- [92: How do you use Carbon with Tailwind CSS in the same project?](#92-how-do-you-use-carbon-with-tailwind-css-in-the-same-project)
- [93: How do you set a custom class name on a Carbon component?](#93-how-do-you-set-a-custom-class-name-on-a-carbon-component)
- [94: How do you show a dismissible inline notification?](#94-how-do-you-show-a-dismissible-inline-notification)
- [95: How do you show a status tag in a table cell?](#95-how-do-you-show-a-status-tag-in-a-table-cell)
- [96: How do you add a Search field that filters a list?](#96-how-do-you-add-a-search-field-that-filters-a-list)
- [97: How do you make a Toggle control a setting that saves on change?](#97-how-do-you-make-a-toggle-control-a-setting-that-saves-on-change)
- [98: How do you avoid re-rendering a large DataTable on every keystroke?](#98-how-do-you-avoid-re-rendering-a-large-datatable-on-every-keystroke)
- [99: How do you use an OverflowMenu in each row of a table?](#99-how-do-you-use-an-overflowmenu-in-each-row-of-a-table)
- [100: How do you customise the icon of a Button or Tile?](#100-how-do-you-customise-the-icon-of-a-button-or-tile)

### Advanced Questions (101-150)

- [101: Which third-party libraries does @carbon/react build on?](#101-which-third-party-libraries-does-carbonreact-build-on)
- [102: Why does Carbon depend on downshift for its combo boxes?](#102-why-does-carbon-depend-on-downshift-for-its-combo-boxes)
- [103: What do the @carbon/feature-flags package and the FeatureFlags component share?](#103-what-do-the-carbonfeature-flags-package-and-the-featureflags-component-share)
- [104: What does the enableV12Release flag change?](#104-what-does-the-enablev12release-flag-change)
- [105: What is enableDialogElement and why would you enable it?](#105-what-is-enabledialogelement-and-why-would-you-enable-it)
- [106: How does DataTable manage its data internally?](#106-how-does-datatable-manage-its-data-internally)
- [107: What does the rows prop require for DataTable to work well?](#107-what-does-the-rows-prop-require-for-datatable-to-work-well)
- [108: How does Carbon's grid decide between the CSS grid and the flex grid?](#108-how-does-carbons-grid-decide-between-the-css-grid-and-the-flex-grid)
- [109: How does a Theme or Layer decide which tokens to apply?](#109-how-does-a-theme-or-layer-decide-which-tokens-to-apply)
- [110: How do you handle a Carbon component that renders into a portal inside a dark theme?](#110-how-do-you-handle-a-carbon-component-that-renders-into-a-portal-inside-a-dark-theme)
- [111: How do you prevent hydration mismatches with Carbon in server-rendered React?](#111-how-do-you-prevent-hydration-mismatches-with-carbon-in-server-rendered-react)
- [112: How does Carbon's ESM build help bundle size?](#112-how-does-carbons-esm-build-help-bundle-size)
- [113: How do you find the largest contributors to a Carbon bundle?](#113-how-do-you-find-the-largest-contributors-to-a-carbon-bundle)
- [114: How do you migrate a project from Carbon v10 to v11?](#114-how-do-you-migrate-a-project-from-carbon-v10-to-v11)
- [115: What changes in the Sass setup when you move from v10 to v11?](#115-what-changes-in-the-sass-setup-when-you-move-from-v10-to-v11)
- [116: How would you handle a v10 Grid that used the bx class names in custom CSS?](#116-how-would-you-handle-a-v10-grid-that-used-the-bx-class-names-in-custom-css)
- [117: What are the trade-offs of using Carbon's Theme for a white-label product?](#117-what-are-the-trade-offs-of-using-carbons-theme-for-a-white-label-product)
- [118: How would you build a design system wrapper around Carbon?](#118-how-would-you-build-a-design-system-wrapper-around-carbon)
- [119: How do you keep accessibility when you wrap a Carbon component?](#119-how-do-you-keep-accessibility-when-you-wrap-a-carbon-component)
- [120: How does Modal manage focus and keyboard use?](#120-how-does-modal-manage-focus-and-keyboard-use)
- [121: What does SkipToContent add to the accessibility of a UI Shell page?](#121-what-does-skiptocontent-add-to-the-accessibility-of-a-ui-shell-page)
- [122: How do you make a custom sortable header accessible in a DataTable?](#122-how-do-you-make-a-custom-sortable-header-accessible-in-a-datatable)
- [123: How do you handle focus when you remove a row from a DataTable?](#123-how-do-you-handle-focus-when-you-remove-a-row-from-a-datatable)
- [124: What does Carbon's focus-outline mixin do?](#124-what-does-carbons-focus-outline-mixin-do)
- [125: Why should you avoid overriding Carbon's focus styles?](#125-why-should-you-avoid-overriding-carbons-focus-styles)
- [126: How would you show a table with 50,000 rows built on Carbon?](#126-how-would-you-show-a-table-with-50000-rows-built-on-carbon)
- [127: When would you pick DataTable over a headless table library?](#127-when-would-you-pick-datatable-over-a-headless-table-library)
- [128: How do you lazy-load Carbon charts so they do not slow the first page?](#128-how-do-you-lazy-load-carbon-charts-so-they-do-not-slow-the-first-page)
- [129: What problems come up when several micro-frontends each load their own @carbon/react?](#129-what-problems-come-up-when-several-micro-frontends-each-load-their-own-carbonreact)
- [130: How do you mix Carbon Web Components and @carbon/react in one app?](#130-how-do-you-mix-carbon-web-components-and-carbonreact-in-one-app)
- [131: How do you override Carbon's colour tokens for a brand?](#131-how-do-you-override-carbons-colour-tokens-for-a-brand)
- [132: What is the cost of deep nesting of Layer and Tile components?](#132-what-is-the-cost-of-deep-nesting-of-layer-and-tile-components)
- [133: Is user content escaped when you show it in a Carbon Tooltip or Notification?](#133-is-user-content-escaped-when-you-show-it-in-a-carbon-tooltip-or-notification)
- [134: When should an icon have an accessible name, and when should it be hidden?](#134-when-should-an-icon-have-an-accessible-name-and-when-should-it-be-hidden)
- [135: How do you roll out a new Carbon feature behind a flag?](#135-how-do-you-roll-out-a-new-carbon-feature-behind-a-flag)
- [136: How do you check a Carbon minor version upgrade safely?](#136-how-do-you-check-a-carbon-minor-version-upgrade-safely)
- [137: How do you migrate away from the deprecated FeatureFlags flags prop?](#137-how-do-you-migrate-away-from-the-deprecated-featureflags-flags-prop)
- [138: How do you make a Carbon Chart accessible?](#138-how-do-you-make-a-carbon-chart-accessible)
- [139: How do you respect the user's system colour preference in a Carbon app?](#139-how-do-you-respect-the-users-system-colour-preference-in-a-carbon-app)
- [140: How do you put a table inside an expanded row of another table?](#140-how-do-you-put-a-table-inside-an-expanded-row-of-another-table)
- [141: How do you support a runtime theme switch without reloading CSS?](#141-how-do-you-support-a-runtime-theme-switch-without-reloading-css)
- [142: How do you test a Carbon DatePicker form with time zones in mind?](#142-how-do-you-test-a-carbon-datepicker-form-with-time-zones-in-mind)
- [143: How do you write end-to-end tests for Carbon components with Playwright?](#143-how-do-you-write-end-to-end-tests-for-carbon-components-with-playwright)
- [144: How would you check that a Carbon page works at 200% zoom and in narrow viewports?](#144-how-would-you-check-that-a-carbon-page-works-at-200-zoom-and-in-narrow-viewports)
- [145: What should you check before promising right-to-left support with Carbon?](#145-what-should-you-check-before-promising-right-to-left-support-with-carbon)
- [146: When is Carbon the wrong design system to pick?](#146-when-is-carbon-the-wrong-design-system-to-pick)
- [147: How do you pin Carbon packages in a project that uses several of them?](#147-how-do-you-pin-carbon-packages-in-a-project-that-uses-several-of-them)
- [148: How would you prepare a Carbon app for the v12 release?](#148-how-would-you-prepare-a-carbon-app-for-the-v12-release)
- [149: How do you stop bundle size from growing as the team adds Carbon components?](#149-how-do-you-stop-bundle-size-from-growing-as-the-team-adds-carbon-components)
- [150: How do you structure a Carbon app so that it stays easy to upgrade?](#150-how-do-you-structure-a-carbon-app-so-that-it-stays-easy-to-upgrade)

---

# Easy Questions (1-50)

## 1: What is Carbon Design System?

Carbon is IBM's open-source design system. It provides design guidelines, design tokens, Sass styles, and component libraries for React, Web Components and other frameworks. The React library is published as `@carbon/react`, and its components follow IBM's Carbon design language, which is built for enterprise and data-dense products.

## 2: How do you install Carbon for a React project?

Install the React package together with `sass`, because Carbon's styles are written in Sass. Carbon's own packages (`@carbon/styles`, `@carbon/icons-react`, `@carbon/layout` and others) are installed as dependencies.

```bash
npm install @carbon/react sass
```

## 3: Which React versions does @carbon/react 1.123.0 support?

The peer dependencies of `@carbon/react` 1.123.0 accept React 16.8.6 and later up to React 19, which means `^16.8.6 || ^17.0.1 || ^18.2.0 || ^19.0.0`. It also needs `sass` `^1.33.0` and `react-is` and `react-dom` with the same ranges. Check the installed peer dependency warnings after upgrading React, because a mismatch shows up there first.

## 4: What is the difference between @carbon/react, @carbon/styles and @carbon/icons-react?

`@carbon/react` holds the React components, such as `Button`, `DataTable` and `Header`. `@carbon/styles` holds the Sass and CSS that style the components, the themes and the design tokens. `@carbon/icons-react` holds the icon components, and `@carbon/react` depends on both of the other packages, so you usually import icons and components from separate packages.

## 5: How do you load Carbon's styles in a React app?

Carbon's styles are not injected automatically by the component imports. Load them once in your app with a Sass entry file, using `@use`. Most apps put this in their global stylesheet and import that file from the root of the app.

```css
/* src/styles.scss */
@use "@carbon/react";
```

## 6: What are the kind values for the Carbon Button?

The `kind` prop sets the visual style of a `Button`. Carbon exports eight values, which are `primary`, `secondary`, `danger`, `ghost`, `danger--primary`, `danger--ghost`, `danger--tertiary` and `tertiary`. The default is `primary`, so you only pass `kind` when you want another style.

```tsx
import { Button } from "@carbon/react";

export function Actions() {
  return (
    <>
      <Button kind="primary">Save</Button>
      <Button kind="ghost">Cancel</Button>
      <Button kind="danger--ghost">Delete</Button>
    </>
  );
}
```

## 7: How do you add an icon to a Carbon Button?

Pass the icon component to the `renderIcon` prop. Carbon icons come from `@carbon/icons-react`, and you pass the component itself, not a rendered element, so Carbon can render it inside the button with the right size.

```tsx
import { Button } from "@carbon/react";
import { Add } from "@carbon/icons-react";

export function AddButton() {
  return <Button renderIcon={Add}>Add item</Button>;
}
```

## 8: What does the Theme component do?

`Theme` applies one of Carbon's four themes to the element it renders and to everything inside it. Use it when a part of the page needs a different theme from the rest of the app, such as a dark panel inside a light page. The `theme` prop accepts `white`, `g10`, `g90` or `g100`.

```tsx
import { Theme } from "@carbon/react";

export function DarkPanel() {
  return (
    <Theme theme="g100">
      <p>This paragraph uses the g100 theme.</p>
    </Theme>
  );
}
```

## 9: What is GlobalTheme and how does it differ from Theme?

`GlobalTheme` is the context provider that sets the theme for the whole React tree. `Theme` renders a wrapping element with its own theme class, so it changes the look of one region of the page. Use `GlobalTheme` at the top of the app to pick a theme for everything, and `Theme` for regions that differ.

## 10: What are the four themes that Carbon ships?

Carbon ships four themes: `white` (the light default), `g10` (a light gray theme), `g90` (a dark gray theme) and `g100` (the darkest theme). Each theme sets a different set of colour tokens for backgrounds, layers, text and interactive elements. Components do not need to change their code to work in each theme, because they read the tokens for the current theme.

## 11: What is the Layer component used for?

`Layer` marks a region of the page as a new level of depth. Carbon uses layers to choose the right background colours for nested components, so a card placed on a page automatically gets a different background from the page behind it. The `level` prop goes from 0 to 2, and the `withBackground` prop applies the layer background colour to the element.

```tsx
import { Layer, Tile } from "@carbon/react";

export function NestedCard() {
  return (
    <Layer level={1}>
      <Tile>
        <Layer level={2}>Inner content</Layer>
      </Tile>
    </Layer>
  );
}
```

## 12: How do you read the current layer level in a component?

Call the `useLayer` hook. It returns an object with a `level` field, which is `0`, `1` or `2`. Use it when a component needs to know how deep it sits, for example to pick a different border or hover style at each depth.

```tsx
import { useLayer } from "@carbon/react";

export function LayerLabel() {
  const { level } = useLayer();
  return <span>Layer level {level}</span>;
}
```

## 13: How does the Carbon grid work?

Carbon's grid is made of a `Grid` container that holds `Column` components, and each column spans a number of the grid's columns. At the widest breakpoint, called `max`, the grid has 16 columns. Narrower breakpoints use fewer columns, and each `Column` declares its span at each breakpoint it cares about.

## 14: Which breakpoints does the Column component accept?

The `Column` component accepts `sm`, `md`, `lg`, `xlg` and `max` props, and each one sets how many columns the element spans at that breakpoint. The `offset` prop moves the column to the right by a number of columns. The `max` breakpoint supports 16 columns, which is the widest layout.

```tsx
import { Column, Grid } from "@carbon/react";

export function Layout() {
  return (
    <Grid>
      <Column sm={4} md={8} lg={8} max={8}>
        Main
      </Column>
      <Column sm={4} md={8} lg={4} max={4} offset={0}>
        Side
      </Column>
    </Grid>
  );
}
```

## 15: What do the narrow, condensed and fullWidth props on Grid do?

`condensed` collapses the gutter between columns to 1px, which suits fluid layouts. `fullWidth` removes the default maximum width the grid sets, so the grid fills the whole width of its parent. `narrow` makes the container hang 16px into the gutter, which lines up the text of a page with and without containers.

## 16: What is the Tile component?

`Tile` is a plain surface that groups content, with a background and padding that match the current layer. It is a building block for cards and dashboard panels, and it is not interactive by itself. Carbon also provides `TileGroup` and `RadioTile` for choosing one option from a set of tiles.

## 17: What is the class name prefix Carbon uses in its CSS?

Carbon's CSS class names start with `cds`, such as `cds--btn` or `cds--data-table`. The prefix comes from the Sass variable `$prefix`, whose default in `@carbon/styles` is `'cds'`. Changing it is an advanced task that needs the Sass config, and it must be applied before the component styles are compiled.

## 18: What is Carbon's spacing scale?

Carbon's spacing scale is a set of design tokens from `spacing-01` to `spacing-13`, and each token is a fixed size in rem. Components and layouts use the tokens instead of hard-coded pixel values, so spacing stays consistent across the product. Use `spacing-05` for the common 16px gap between elements.

```scss
.card {
  padding: $spacing-05;
  gap: $spacing-03;
}
```

## 19: What motion tokens does Carbon provide?

Carbon's motion tokens include duration tokens such as `duration-fast-01`, `duration-fast-02`, `duration-moderate-01`, `duration-moderate-02`, `duration-slow-01` and `duration-slow-02`, plus easing tokens such as `easing-standard-productive`. Use these tokens in transitions so that your animations follow the same timing as Carbon's own components.

## 20: Which colour tokens are used most often?

Carbon's colour tokens describe what a colour is for, not its hex value. The most common ones are `$background` for the page, `$layer-01`, `$layer-02` and `$layer-03` for surfaces at each depth, `$interactive` for buttons and links, `$text-primary` for body text, `$border-subtle-01` for dividers and `$focus` for focus outlines. Tokens change with the theme, so the same token gives a dark value in `g100` and a light value in `white`.

## 21: Where do Carbon icons come from?

Carbon icons come from the `@carbon/icons-react` package, and each icon is a React component with a name that matches the icon, such as `Add`, `Search` or `TrashCan`. You import each icon by name, which lets bundlers drop the icons you do not use. The package also gives every icon a `size` prop, so you can set the size without a separate class.

```tsx
import { Search } from "@carbon/icons-react";

export function SearchIcon() {
  return <Search size={20} aria-label="Search" />;
}
```

## 22: What are Carbon pictograms and where are they?

Pictograms are larger illustrations that Carbon uses on empty states, onboarding screens and error pages. They ship in the `@carbon/pictograms-react` package as React components, and you import the ones you need by name. Pictograms are decorative, so the page should also show a heading or text that explains the state.

## 23: What is Carbon Web Components?

Carbon Web Components is a separate package, `@carbon/web-components`, that provides the same design as Carbon for React but as custom elements, such as `<cds-button>`. It works in any framework or in plain HTML, and it is not a dependency of `@carbon/react`. Use it when a project is not built with React, or when you want one set of elements across several frameworks.

## 24: What is the DataTable component?

`DataTable` is Carbon's table for data-heavy screens. You give it a `headers` array and a `rows` array, and it calls a render function with the state and helper props you need to draw the table. The component does not draw the table by itself, which lets you add selection, sorting, batch actions and expansion in the parts of the table you choose.

## 25: What are the two ways to pass a render function to DataTable?

`DataTable` accepts a render function either as the `children` prop or as the `render` prop, and both receive the same render-prop object. The render object includes `rows`, `headers`, `getTableProps`, `getHeaderProps` and `getRowProps`, which you spread onto the table elements. Choose one style for a whole project so every table reads the same way.

```tsx
import {
  DataTable,
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from "@carbon/react";

const headers = [
  { key: "name", header: "Name" },
  { key: "role", header: "Role" },
];

const rows = [{ id: "1", name: "Ada", role: "Engineer" }];

export function Team() {
  return (
    <DataTable rows={rows} headers={headers}>
      {({ rows, headers, getTableProps, getHeaderProps, getRowProps }) => (
        <Table {...getTableProps()}>
          <TableHead>
            <TableRow>
              {headers.map((header) => (
                <TableHeader {...getHeaderProps({ header })} key={header.key}>
                  {header.header}
                </TableHeader>
              ))}
            </TableRow>
          </TableHead>
          <TableBody>
            {rows.map((row) => (
              <TableRow {...getRowProps({ row })} key={row.id}>
                {row.cells.map((cell) => (
                  <TableCell key={cell.id}>{cell.value}</TableCell>
                ))}
              </TableRow>
            ))}
          </TableBody>
        </Table>
      )}
    </DataTable>
  );
}
```

## 26: How do you render a basic table without the DataTable helpers?

Carbon has a plain table set that you can use without `DataTable`. Wrap the table in `TableContainer`, then use `Table`, `TableHead`, `TableRow`, `TableHeader`, `TableBody` and `TableCell` for the rows and cells. Use this form for static data, and reach for `DataTable` when you need sorting, selection or batch actions.

```tsx
import {
  Table,
  TableBody,
  TableCell,
  TableContainer,
  TableHead,
  TableHeader,
  TableRow,
} from "@carbon/react";

export function StaticTable() {
  return (
    <TableContainer title="Services">
      <Table>
        <TableHead>
          <TableRow>
            <TableHeader>Name</TableHeader>
            <TableHeader>Status</TableHeader>
          </TableRow>
        </TableHead>
        <TableBody>
          <TableRow>
            <TableCell>API</TableCell>
            <TableCell>Running</TableCell>
          </TableRow>
        </TableBody>
      </Table>
    </TableContainer>
  );
}
```

## 27: What do getTableProps, getHeaderProps and getRowProps return?

Each of these helpers returns an object of props for one part of the table, so you spread the result onto the matching element. `getHeaderProps({ header })` returns the sort and id props for a header, and `getRowProps({ row })` returns the key, selection and expansion props for a row. Spreading the helper output keeps the ARIA and sort state in sync with the data.

## 28: How do you add a toolbar above a DataTable?

Render a `TableToolbar` at the top of the table and pass it the `getToolbarProps()` result. Carbon also exports `TableToolbarSearch` for a search field, which you place inside the toolbar. Keep the toolbar for global actions such as export or filters, and keep row actions in the row itself.

```tsx
<TableToolbar {...getToolbarProps()}>
  <TableToolbarSearch onChange={(_, value) => setQuery(value ?? "")} />
</TableToolbar>
```

## 29: How do you enable row selection in a DataTable?

Call `getSelectionProps({ row })` for each row and spread the result onto a `TableSelectRow`. Use `TableSelectAll` in the header to select every row, and pass its `getSelectionProps()` result too. The `selectedRows` value in the render object lists the rows that are selected, so you read it to act on the selection.

```tsx
<TableSelectRow {...getSelectionProps({ row })} />
```

## 30: What are batch actions in a DataTable?

Batch actions are the bar that appears above a table when one or more rows are selected. `getBatchActionProps()` tells you whether the bar should show, and it provides the `onCancel` callback that clears the selection. You render the bar with `TableBatchActions` and each action with `TableBatchAction`.

## 31: How do you make a column sortable in a DataTable?

Set `isSortable: true` on the header object in the `headers` array. Carbon then renders the header as a sort button, and the `getHeaderProps` result carries the current sort direction. Keep the `key` values stable, because Carbon uses them to track the sort state.

```tsx
const headers = [
  { key: "name", header: "Name", isSortable: true },
  { key: "size", header: "Size" },
];
```

## 32: How do you expand rows in a DataTable?

Carbon has expansion helpers for this. `getExpandHeaderProps()` gives the header control that expands all rows, and `getRowProps({ row })` includes the expand handler for each row. The `TableExpandRow`, `TableExpandHeader` and `TableExpandedRow` components render the expand controls and the details area under each row.

## 33: What are the main props of the Modal component?

`Modal` needs an `open` prop to show it and an `onRequestClose` handler, which runs when the user presses close or the Escape key. Pass `primaryButtonText` and `secondaryButtonText` for the buttons in the footer, and `onRequestSubmit` for the primary action. The `danger` prop changes the primary button to a danger style for destructive actions.

```tsx
import { Modal } from "@carbon/react";

export function DeleteDialog({
  open,
  onClose,
  onConfirm,
}: {
  open: boolean;
  onClose: () => void;
  onConfirm: () => void;
}) {
  return (
    <Modal
      open={open}
      danger
      modalHeading="Delete this item?"
      primaryButtonText="Delete"
      secondaryButtonText="Cancel"
      onRequestClose={onClose}
      onRequestSubmit={onConfirm}
    >
      This cannot be undone.
    </Modal>
  );
}
```

## 34: When should you use ComposedModal instead of Modal?

`ComposedModal` is for dialogs that need more structure than a heading, body and two buttons. You compose the dialog from parts, such as the header and the footer, which lets you place custom content and controls where you need them. Use `Modal` for simple confirmations and `ComposedModal` for forms or dialogs with several sections.

## 35: What is the UI Shell and which components does it include?

The UI Shell is Carbon's application frame, made of a top `Header`, a `SideNav` and the page `Content`. It includes `HeaderName`, `HeaderNavigation`, `HeaderMenuItem`, `HeaderGlobalBar` and `HeaderGlobalAction` for the header parts. Use it for the navigation that stays on screen while users move between pages.

## 36: How do you build a side navigation with SideNav?

Render `SideNav` with an `expanded` prop to set its open state, and put `SideNavItems` inside it with one `SideNavLink` for each destination. Use `isFixedNav` when the side nav should stay on screen, and `isChildOfHeader` when it sits inside the header area. Set `aria-label` on the `SideNav` so assistive technology can name the region.

```tsx
import { SideNav, SideNavItems, SideNavLink } from "@carbon/react";

export function AppNav({ expanded }: { expanded: boolean }) {
  return (
    <SideNav aria-label="Main" expanded={expanded} isFixedNav>
      <SideNavItems>
        <SideNavLink href="/dashboard">Dashboard</SideNavLink>
        <SideNavLink href="/reports">Reports</SideNavLink>
      </SideNavItems>
    </SideNav>
  );
}
```

## 37: What does the Content component do in the UI Shell?

`Content` is the main region of the page that sits beside the side navigation. It adds the padding and offset that keep the page content clear of the fixed header and side nav. Put your page content inside `Content` so the layout matches the rest of the shell.

## 38: What is SkipToContent and why use it?

`SkipToContent` renders a link that is hidden until it receives keyboard focus, and it jumps straight to the main content. It helps keyboard and screen reader users skip the header and navigation on every page. Place it as the first focusable element in the UI Shell.

## 39: How do you build a text input with TextInput?

`TextInput` renders a labelled text field. The `labelText` prop provides the visible label, which Carbon links to the input for screen readers, and `helperText`, `invalid` and `invalidText` show guidance or errors. Pass `id` when you need to refer to the input from elsewhere.

```tsx
import { TextInput } from "@carbon/react";

export function EmailField() {
  return (
    <TextInput
      id="email"
      labelText="Email"
      helperText="We will not share it."
      placeholder="name@example.com"
    />
  );
}
```

## 40: What is the difference between Select and Dropdown?

`Select` is a native HTML select element that Carbon styles, so it uses the browser's own picker and keyboard behaviour. `Dropdown` is a Carbon-built menu that renders its own list of items. Use `Select` for short lists where native behaviour is enough, and `Dropdown` when you need a custom menu.

## 41: What is the Search component?

`Search` is a text field with a search icon and a clear button. It fits page-level search, where the query is entered in a field and the page reacts to it. Pass `labelText` for an accessible name, and handle `onChange` to read the value as the user types.

## 42: What is the Toggle component for?

`Toggle` is an on and off switch for a single setting that takes effect immediately. Give it a `labelText` for its name, and set `toggled` with `onToggle` to make it controlled. Use a checkbox instead when the setting needs a confirm step.

## 43: What is InlineNotification and when do you use it?

`InlineNotification` shows a message inside the page, close to the content it relates to. Set its `kind` prop to a status such as `error`, `success` or `warning`, and give it a `title` and `subtitle`. Carbon also exports `ToastNotification` for short messages that appear in a corner and disappear on their own.

## 44: How do you show a loading state with Loading?

`Loading` renders Carbon's spinner. Pass `withOverlay` to cover the parent with a translucent layer while content loads, and `small` for a compact version inside a button or card. Use `DataTableSkeleton` or `SkeletonText` when the layout of the loaded content is known, since a skeleton keeps the page from jumping.

## 45: What is the Tag component used for?

`Tag` shows a short label that marks a status, a category or a filter value. Carbon's tags come in several types, and you choose one with the `type` prop, so tags with the same meaning always look the same. Use `Tag` for read-only labels and use a filter control when the user changes the value.

## 46: What is Tabs and how is it structured?

`Tabs` groups related content behind a row of tab buttons. You wrap a `TabList` with `Tab` items and a `TabPanels` section with `TabPanel` items, and only the selected panel is visible. Use tabs for sibling views of the same object, and do not use them for steps in a process.

## 47: What is the Stack component for?

`Stack` is a layout helper that puts its children in a column with a consistent gap. It uses Carbon's spacing tokens for the gap, so you pass a size instead of writing margin styles. Use it to space out form fields and sections without adding custom CSS.

## 48: What is the Heading component?

`Heading` renders a heading element with Carbon's type styles. The style is separate from the element, so you can use an `h2` for the document outline and still show a smaller heading style where the design needs it. Keep the heading levels in order so screen reader users can navigate the page.

## 49: What do Carbon's FeatureFlags do?

`FeatureFlags` is a component that turns on Carbon's preview behaviours for its subtree. You set individual boolean props such as `enableFocusWrapWithoutSentinels`, `enablePresence` or `enableV12Release`, and each flag controls one change. The `flags` object prop is deprecated, so new code should use the individual props.

```tsx
import { FeatureFlags } from "@carbon/react";

export function App({ children }: { children: React.ReactNode }) {
  return <FeatureFlags enableV12TileDefaultIcons>{children}</FeatureFlags>;
}
```

## 50: How do you type Carbon component props in TypeScript?

`@carbon/react` exports the prop types of its components, so you can import them and reuse them in your own components. For example, `ButtonProps` is exported as a type, and you use it to extend the props of a wrapper. It is generic over the rendered element, so write `ButtonProps<"button">`. This keeps your wrapper in step with the props Carbon supports in the version you have installed.

```tsx
import type { ButtonProps } from "@carbon/react";
import { Button } from "@carbon/react";

export function PrimaryButton(props: ButtonProps<"button">) {
  return <Button kind="primary" {...props} />;
}
```

# Moderate Questions (51-100)

## 51: How do you show a validation error on a TextInput?

Set `invalid` to `true` and pass the message in `invalidText`. Carbon shows the message under the field and connects it to the input for assistive technology, so you do not need to add `aria-describedby` yourself. Clear `invalid` as soon as the value is valid, so the message does not stay on screen.

```tsx
import { TextInput } from "@carbon/react";

export function ZipField({
  value,
  onChange,
  error,
}: {
  value: string;
  onChange: (value: string) => void;
  error?: string;
}) {
  return (
    <TextInput
      id="zip"
      labelText="ZIP code"
      value={value}
      onChange={(event) => onChange(event.target.value)}
      invalid={Boolean(error)}
      invalidText={error}
    />
  );
}
```

## 52: How do you build a controlled Dropdown in Carbon?

Pass the list to `items`, the current choice to `selectedItem`, and a handler to `onChange`. Each item is an object, so provide `itemToString` when the object does not have a plain `label` field to show. Keeping `selectedItem` in your state makes the dropdown easy to reset and to test.

```tsx
import { Dropdown } from "@carbon/react";
import { useState } from "react";

type Region = { id: string; text: string };
const regions: Region[] = [
  { id: "eu", text: "Europe" },
  { id: "us", text: "United States" },
];

export function RegionPicker() {
  const [selected, setSelected] = useState<Region>(regions[0]);
  return (
    <Dropdown
      id="region"
      titleText="Region"
      label="Choose a region"
      items={regions}
      itemToString={(item) => (item ? item.text : "")}
      selectedItem={selected}
      onChange={({ selectedItem }) => selectedItem && setSelected(selectedItem)}
    />
  );
}
```

## 53: When would you choose ComboBox over Dropdown?

`ComboBox` lets the user type into the field to narrow a long list, while `Dropdown` only lets the user pick from the list. Use `ComboBox` when the list has many items or when users know the name they want. It takes the same `items` and `itemToString` pattern, plus a `titleText` for its label.

## 54: How do you add server-side pagination to a table?

Carbon's `Pagination` component renders the page controls, and it takes `totalItems`, `pageSize`, `page` and an `onChange` handler. Keep the page number in your state and fetch the rows for that page, instead of loading every row and letting `DataTable` slice them. Pass only the current page into `rows`, so the table and the pager stay in step.

```tsx
import { Pagination } from "@carbon/react";
import { useState } from "react";

export function PagedFooter({ total }: { total: number }) {
  const [page, setPage] = useState(1);
  const [pageSize, setPageSize] = useState(10);
  return (
    <Pagination
      totalItems={total}
      page={page}
      pageSize={pageSize}
      pageSizes={[10, 25, 50]}
      onChange={({ page: nextPage, pageSize: nextSize }) => {
        setPage(nextPage);
        setPageSize(nextSize);
      }}
    />
  );
}
```

## 55: How do you filter the rows of a DataTable yourself?

`DataTable` has a `filterRows` prop that lets you control filtering, so you can use a search string from `TableToolbarSearch` to narrow the rows. Carbon calls the function with the rows and the current search state, and you return the rows to show. Doing the filter in the `DataTable` keeps selection and pagination in step with what the user sees.

## 56: How do you add a custom sort to a DataTable column?

`DataTable` accepts a `sortRow` prop for custom ordering. Carbon calls it with the two rows and the column key, and you return a number that tells it which row comes first, as with `Array.prototype.sort`. Use it for values that default string sorting gets wrong, such as dates or version numbers.

## 57: How do you use a Carbon DataTable in a Next.js App Router project?

Carbon's interactive components use React state and context, so the component that renders a `DataTable` or any other stateful component must be a Client Component. Put `'use client'` at the top of that file, and keep the data loading in a Server Component that passes the rows as props. This keeps the bundle small and lets the server fetch the data.

```tsx
"use client";

import { DataTable } from "@carbon/react";

export function ClientTable({
  rows,
  headers,
}: {
  rows: { id: string }[];
  headers: { key: string; header: string }[];
}) {
  return (
    <DataTable rows={rows} headers={headers}>
      {() => <p>Render the table here</p>}
    </DataTable>
  );
}
```

## 58: How do you import Carbon's global styles in Next.js?

Import the Sass entry file in the root layout, which is `app/layout.tsx` in the App Router. Next.js compiles the Sass when `sass` is installed, so you do not need a separate build step. Global styles belong in the root layout only, because importing them from a nested component is not allowed in the App Router.

```tsx
// app/layout.tsx
import "../styles/carbon.scss";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en">
      <body>{children}</body>
    </html>
  );
}
```

## 59: How do you switch between light and dark themes at runtime?

Keep the chosen theme in state, and pass it to `GlobalTheme` at the top of the app. When the user changes the choice, update the state, and optionally save it so it survives a reload. Carbon re-renders every component with the new tokens, so you do not need to change the components.

```tsx
import { GlobalTheme } from "@carbon/react";
import { useState } from "react";

export function ThemedApp({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<"white" | "g100">("white");
  return (
    <GlobalTheme theme={theme}>
      <button onClick={() => setTheme(theme === "white" ? "g100" : "white")}>
        Toggle theme
      </button>
      {children}
    </GlobalTheme>
  );
}
```

## 60: How do you test a component that uses Carbon with React Testing Library?

Render the component and query it by role and name, the same way a user would find it. Carbon renders real `button`, `input` and `table` elements, so `getByRole('button', { name: 'Save' })` and `getByRole('table')` work. Test the behaviour the user sees, instead of the Carbon class names, because class names are an implementation detail.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { Button } from "@carbon/react";

test("calls onClick when Save is pressed", async () => {
  const onClick = jest.fn();
  render(<Button onClick={onClick}>Save</Button>);
  await userEvent.click(screen.getByRole("button", { name: "Save" }));
  expect(onClick).toHaveBeenCalledTimes(1);
});
```

## 61: How do you configure Jest to handle Carbon's Sass imports?

Components in `@carbon/react` do not import Sass, but your app files and any shared styles do. Map `.scss` and `.css` imports to a stub in the Jest config, so tests do not try to compile them. This keeps the test run fast, and the styles are still checked by the browser build.

```ts
// jest.config.ts
export default {
  moduleNameMapper: {
    "\\.(css|scss)$": "identity-obj-proxy",
  },
};
```

## 62: How do you give an icon-only Button an accessible name?

Set `hasIconOnly` on the button and pass an `iconDescription`, which Carbon uses as the accessible label and as the tooltip. Without it the button has no text, and screen readers announce nothing useful. The icon itself should not carry its own label.

```tsx
import { Button } from "@carbon/react";
import { TrashCan } from "@carbon/icons-react";

export function DeleteIconButton({ onDelete }: { onDelete: () => void }) {
  return (
    <Button
      kind="ghost"
      hasIconOnly
      renderIcon={TrashCan}
      iconDescription="Delete item"
      onClick={onDelete}
    />
  );
}
```

## 63: How do you show a short help hint next to a control?

Use `Tooltip` for a short hint that appears on hover and focus, and wrap a control that does not need its own label. Use `Toggletip` when the content is longer or includes actions, because it opens on click and stays open until the user closes it. Pick the one that matches how much the user needs to read.

## 64: How do you build a header menu with HeaderMenu?

`HeaderMenu` holds a group of `HeaderMenuItem` links under one label in the header. Give each item an `href` and put them inside the `HeaderMenu` with an `aria-label` for the group. Use it for top-level sections of the app, and keep rarely used actions in `HeaderGlobalAction`.

## 65: How do you toggle the side navigation from the header?

Put a `HeaderMenuButton` in the header, and handle its `onClick` by flipping the `expanded` state that you pass to `SideNav`. Set `isCollapsible` when you want the button to show on small screens only. Keep the state in one place so the side nav and the button always agree.

```tsx
import { Header, HeaderMenuButton, HeaderName, SideNav } from "@carbon/react";
import { useState } from "react";

export function Shell() {
  const [expanded, setExpanded] = useState(false);
  return (
    <>
      <Header aria-label="Dashboard">
        <HeaderMenuButton
          aria-label="Open menu"
          isActive={expanded}
          onClick={() => setExpanded(!expanded)}
        />
        <HeaderName href="/" prefix="App">
          Dashboard
        </HeaderName>
      </Header>
      <SideNav aria-label="Main" expanded={expanded} isFixedNav />
    </>
  );
}
```

## 66: What does OverflowMenu do and how do you add items to it?

`OverflowMenu` renders an icon button that opens a menu of actions, and it is the usual place for row actions in a table. Put one `OverflowMenuItem` for each action, and set `danger` on the item that deletes. Use `flipped` when the menu would run off the side of the screen.

## 67: How do you use TableBatchActions to act on selected rows?

Render `TableBatchActions` with the values from `getBatchActionProps()`, which include `shouldShowBatchActions` and `totalSelected`. Put one `TableBatchAction` for each action, and give each one an `iconDescription` if it uses only an icon. Use the `onCancel` value to clear the selection from the bar.

```tsx
<TableBatchActions {...getBatchActionProps()}>
  <TableBatchAction
    renderIcon={TrashCan}
    iconDescription="Delete"
    onClick={deleteSelected}
  >
    Delete
  </TableBatchAction>
</TableBatchActions>
```

## 68: How do you show a toast after a save?

Render a `ToastNotification` with a `kind` of `success` and a `title`, then remove it from state when the user closes it or after a `timeout`. Use `InlineNotification` instead when the message belongs next to the form. Keep the toast short, and include the next step if the user needs to take one.

## 69: What is the difference between Modal and ComposedModal for forms?

`Modal` takes the body as children and two buttons, so it suits a short form with one submit action. `ComposedModal` takes `ModalHeader`, `ModalBody` and `ModalFooter` parts, which let you place longer content and controls in each section. Choose `ComposedModal` when the form has validation messages, tabs or several steps.

## 70: How do you open a Modal from a button and return focus afterwards?

Keep the `open` state in the parent, and set it from the button's `onClick`. Carbon's `Modal` moves focus into the dialog when it opens and returns focus to the element that was focused before it, so you do not need to manage focus yourself. Make sure the opening button stays in the DOM while the modal is open.

## 71: How do you build a responsive layout with Grid and Column?

Use `Grid` for the container and set the span of each `Column` at each breakpoint, such as `sm={4} md={4} lg={8}`. Columns with no value at a breakpoint take the full width of the grid there. Test the layout at each breakpoint, since the `max` breakpoint uses 16 columns and the others use fewer.

## 72: How do you lay out a form with Stack?

Wrap the fields in a `Stack` and pass a `gap` value that uses Carbon's spacing sizes. This keeps the vertical gaps the same across the form without adding margins to each field. Use `Grid` for two-column forms and `Stack` for the vertical order of fields.

## 73: How do you add a date picker in Carbon?

Use `DatePicker` with one or more `DatePickerInput` children, and set `datePickerType` to `single` or `range`. Give each input a `labelText`, and read the chosen dates in the `onChange` handler. Set `dateFormat` when the format should differ from the default.

## 74: How do you use FileUploader in a form?

`FileUploader` renders a drop area and a file button, and you read the chosen files in an `onChange` handler. Set `accept` to limit file types, and `multiple` to allow more than one file. Validate the file size and type in your code too, because the browser's `accept` hint is not a security check.

## 75: How do you make a Tabs component use controlled state?

Keep the selected index in your state and pass it to `Tabs` with `selectedIndex`, and update it from `onChange`. Controlled tabs let you open a specific tab from elsewhere in the page, such as a link. Keep the index in the URL when the tab should survive a reload.

```tsx
import { Tab, TabList, TabPanel, TabPanels, Tabs } from "@carbon/react";
import { useState } from "react";

export function Settings() {
  const [index, setIndex] = useState(0);
  return (
    <Tabs
      selectedIndex={index}
      onChange={({ selectedIndex }) => setIndex(selectedIndex)}
    >
      <TabList aria-label="Settings">
        <Tab>Profile</Tab>
        <Tab>Security</Tab>
      </TabList>
      <TabPanels>
        <TabPanel>Profile settings</TabPanel>
        <TabPanel>Security settings</TabPanel>
      </TabPanels>
    </Tabs>
  );
}
```

## 76: How do you change Carbon's CSS class prefix in your app?

Set `$prefix` in Carbon's config module before any other Carbon Sass loads. The default is `'cds'`, so the classes are `cds--btn` and similar. Use a different prefix only when the app must share a page with another Carbon build, because every consumer of the styles has to use the same value.

```scss
// styles/carbon.scss
@use "@carbon/styles/scss/config" with (
  $prefix: "app"
);
@use "@carbon/react";
```

## 77: How do you include only some component styles to reduce CSS size?

Carbon's Sass is split by component, so you can load only the components you use instead of the full stylesheet. Each folder under `@carbon/styles/scss/components` has an index file, and you `@use` the folder you need. This trims the CSS output, but you must still load the base styles that the components depend on.

```scss
@use "@carbon/styles/scss/components/button";
@use "@carbon/styles/scss/components/data-table";
```

## 78: How do you use Carbon's colour tokens in your own CSS?

Carbon exposes its colour tokens as CSS custom properties with the `--cds-` prefix, such as `--cds-text-primary` and `--cds-layer-01`. Use `var(--cds-text-primary)` in your own styles, so your colours change with the theme the same way Carbon's components do. Avoid hard-coded hex values, which stay the same in every theme.

```css
.note {
  color: var(--cds-text-primary);
  background-color: var(--cds-layer-01);
}
```

## 79: How do you write Sass that uses Carbon's spacing and motion values?

Carbon's Sass exposes its spacing tokens as variables such as `$spacing-05`, and its motion tokens as duration variables plus a `motion()` function that picks an easing curve. Carbon's own components use this pattern in their transitions, so using it in your styles keeps the timing consistent with the rest of the product. Check the names against the version you install, because Carbon adds and renames tokens over time.

```scss
@use "@carbon/styles/scss/spacing" as *;
@use "@carbon/styles/scss/motion" as *;

.card {
  padding: $spacing-05;
  transition: transform $duration-fast-02 motion(standard, productive);
}
```

## 80: How do you use Carbon Web Components inside a React app?

Import the element you need once, then write its custom element tag in your JSX. Carbon Web Components are separate from `@carbon/react`, so their elements and attributes follow their own API, not the React props. TypeScript does not know the custom tags, so declare them once. Check the element's documentation for attribute names before you use it in React.

```tsx
import type { DetailedHTMLProps, HTMLAttributes } from "react";
import "@carbon/web-components/es/components/button/index.js";

declare module "react" {
  namespace JSX {
    interface IntrinsicElements {
      "cds-button": DetailedHTMLProps<HTMLAttributes<HTMLElement>, HTMLElement>;
    }
  }
}

export function WebButton() {
  return <cds-button>Save</cds-button>;
}
```

## 81: When would you use @carbon/web-components instead of @carbon/react?

Use `@carbon/web-components` when the app is not React, such as an Angular, Vue or plain HTML page, or when several frameworks share one design. The elements are standard custom elements, so they work anywhere the browser supports them. In a React app, stay with `@carbon/react`, because its components are built for React and manage their own state.

## 82: How do you add a Carbon chart to a React app?

Install `@carbon/charts`, `@carbon/charts-react` and `d3`, then import the chart component and the charts stylesheet. The React wrapper renders the chart from the `data` and `options` props. Check the installed version's exports before you write the chart code, because the chart component names change between releases.

```bash
npm install @carbon/charts @carbon/charts-react d3
```

```tsx
import { ScaleTypes, SimpleBarChart } from "@carbon/charts-react";
import "@carbon/charts-react/styles.css";

const data = [
  { group: "Q1", value: 42000 },
  { group: "Q2", value: 51000 },
];

export function Revenue() {
  return (
    <SimpleBarChart
      data={data}
      options={{
        title: "Revenue",
        height: "320px",
        axes: {
          left: { mapsTo: "value" },
          bottom: { mapsTo: "group", scaleType: ScaleTypes.LABELS },
        },
      }}
    />
  );
}
```

## 83: How do you import Carbon icons so the bundle stays small?

Import each icon by its name from `@carbon/icons-react`, and the bundler keeps only the icons you use. Avoid importing a whole icon set into one object, because it can keep the whole set in the bundle. Pass the `size` prop to change the size, so you do not need a separate icon for each size.

```tsx
import { Add, Search } from "@carbon/icons-react";

export function Toolbar() {
  return (
    <>
      <Add size={16} aria-hidden="true" />
      <Search size={16} aria-hidden="true" />
    </>
  );
}
```

## 84: How do you use a pictogram in an empty state?

Import the pictogram component from `@carbon/pictograms-react` and place it above the empty state's heading and call to action. Pictograms are decorative, so mark them as hidden from assistive technology, and put the meaning in the text. Keep the illustration size consistent across the product so empty states look the same.

## 85: How do you show a loading placeholder for a table?

Use `DataTableSkeleton` to show the table's shape while the rows load. Set `rowCount`, `columnCount` and `showHeader` to match the table you will show, so the layout does not jump when the data arrives. Swap the skeleton for the real `DataTable` once the rows are ready.

```tsx
import { DataTableSkeleton } from "@carbon/react";

export function LoadingTable() {
  return <DataTableSkeleton rowCount={5} columnCount={4} showHeader />;
}
```

## 86: How do you use SkeletonText for a paragraph placeholder?

`SkeletonText` draws grey bars that stand in for text. Set `paragraph` for a block of lines, and `lineCount` to control how many lines appear. Use it while text loads so the layout does not shift when the real text arrives.

```tsx
import { SkeletonText } from "@carbon/react";

export function ArticlePlaceholder() {
  return <SkeletonText paragraph lineCount={4} />;
}
```

## 87: How do you group radio buttons with RadioButtonGroup?

Use `RadioButtonGroup` with a `legendText` for the group's label and a `name` shared by all the choices. Each `RadioButton` takes a `labelText` and a `value`, and the group's `onChange` gives you the selected value. Grouping the buttons this way gives screen readers the question and the options together.

```tsx
import { RadioButton, RadioButtonGroup } from "@carbon/react";

export function PlanPicker() {
  return (
    <RadioButtonGroup legendText="Plan" name="plan" defaultSelected="basic">
      <RadioButton labelText="Basic" value="basic" id="plan-basic" />
      <RadioButton labelText="Pro" value="pro" id="plan-pro" />
    </RadioButtonGroup>
  );
}
```

## 88: How do you use a Checkbox with a label?

`Checkbox` takes a `labelText` for its label and an `id` that links the two. Use `checked` with `onChange` to control it from your state. Use `Checkbox` for a single yes-or-no choice, and a group of checkboxes when the user can pick several options.

## 89: How do you integrate Carbon form fields with React Hook Form?

Wrap each Carbon field in a `Controller`, and pass the field's `value`, `onChange` and error state through its render function. Carbon fields behave like controlled inputs, so this works without extra adapters. Show `invalidText` from the form's error state so the message matches the validation rules.

```tsx
import { Controller, useForm } from "react-hook-form";
import { TextInput } from "@carbon/react";

type FormValues = { name: string };

export function NameForm() {
  const { control, handleSubmit } = useForm<FormValues>({
    defaultValues: { name: "" },
  });
  return (
    <form onSubmit={handleSubmit((values) => console.log(values))}>
      <Controller
        name="name"
        control={control}
        rules={{ required: "Enter a name" }}
        render={({ field, fieldState }) => (
          <TextInput
            id="name"
            labelText="Name"
            value={field.value}
            onChange={(event) => field.onChange(event.target.value)}
            invalid={Boolean(fieldState.error)}
            invalidText={fieldState.error?.message}
          />
        )}
      />
    </form>
  );
}
```

## 90: What is the advantage of Carbon's Select over a plain HTML select in a form?

`Select` gives you the same styling, label and helper text as the other Carbon fields, so a form looks consistent. It also wires up the label and the error text for you, which is easy to get wrong with raw markup. It still uses a native `select` element, so the browser's keyboard and mobile pickers keep working.

## 91: How do you test row selection in a DataTable?

Render the table, then click the row checkbox by its accessible name and check that the batch action bar appears. Use `getByRole('checkbox', { name: ... })` to find the checkbox, and `userEvent` to click it. Asserting on the visible result tests what the user sees, and it does not depend on Carbon's internal class names.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

test("shows batch actions after selecting a row", async () => {
  render(<UsersTable />);
  await userEvent.click(
    screen.getByRole("checkbox", { name: "Select row Ada" }),
  );
  expect(screen.getByText(/1 item selected/i)).toBeInTheDocument();
});
```

## 92: How do you use Carbon with Tailwind CSS in the same project?

Both systems set base styles, so the reset from one can change the look of the other. Keep Carbon's `cds` prefix so its class names do not collide with Tailwind's, and load Carbon's styles in a layer order that keeps your utilities on top. Check the page after each change, because preflight resets can change Carbon's spacing and fonts.

## 93: How do you set a custom class name on a Carbon component?

Most Carbon components accept a `className` prop that is added to the component's root element. Use it for layout, such as margins or widths, and keep the Carbon class names in place. Do not override Carbon's internal classes with `!important`, because the next Carbon release may change them.

```tsx
import { Button } from "@carbon/react";

export function WideButton() {
  return <Button className="wide-button">Continue</Button>;
}
```

## 94: How do you show a dismissible inline notification?

Use `InlineNotification` with `kind`, `title` and `subtitle`, and handle `onClose` by removing the notification from state. Return `false` from `onClose` if you want to keep it on screen, and the component stays visible. Keep the message next to the form or section it describes.

## 95: How do you show a status tag in a table cell?

Render a `Tag` inside the `TableCell` and choose its `type` to match the status, such as `green` for success or `red` for failure. Keep the text of the tag meaningful, because colour alone is not enough for users who cannot see it. Use the same tag type for the same status in every table, so users learn the meaning.

```tsx
import { Tag } from "@carbon/react";

export function StatusTag({ status }: { status: "ok" | "failed" }) {
  return status === "ok" ? (
    <Tag type="green">Running</Tag>
  ) : (
    <Tag type="red">Failed</Tag>
  );
}
```

## 96: How do you add a Search field that filters a list?

Render `Search` with a `labelText` and an `id`, and handle `onChange` to store the query. Filter the list in your code with the query, so the filter stays in sync with the list you display. Use `onClear` to reset the list when the user clears the field.

## 97: How do you make a Toggle control a setting that saves on change?

Pass `toggled` from your state and update it in `onToggle`, then save the new value to the server. Give the toggle a clear `labelText` and use `labelA` and `labelB` for the on and off text when the choice is not obvious. Show a notification when the save fails, and roll the toggle back to its old state.

## 98: How do you avoid re-rendering a large DataTable on every keystroke?

Keep the rows in a stable variable or in state, and move the search query into its own state so only the table's filter changes. Wrap the table in `React.memo` and memoize the `headers` array, so Carbon does not rebuild the table each time the parent renders. Measure the change with React DevTools before and after, so you know it helped.

## 99: How do you use an OverflowMenu in each row of a table?

Render an `OverflowMenu` inside the last `TableCell` of the row and give each action its own `OverflowMenuItem`. Set `iconDescription` on the menu so screen readers can name it. Keep the number of actions short, and move rarely used actions into the detail view.

## 100: How do you customise the icon of a Button or Tile?

Pass a different icon component to `renderIcon` on the `Button`, and use the `Tile` props for its own icon when the Tile supports them. Use icons from `@carbon/icons-react`, so the size and colour match the rest of the product. Reuse the same icon for the same action in every screen.

```tsx
import { Button } from "@carbon/react";
import { Download } from "@carbon/icons-react";

export function ExportButton() {
  return (
    <Button kind="tertiary" renderIcon={Download}>
      Export
    </Button>
  );
}
```

# Advanced Questions (101-150)

## 101: Which third-party libraries does @carbon/react build on?

`@carbon/react` depends on `@floating-ui/react` for positioning popovers, menus and tooltips, and on `downshift` for the keyboard and accessibility behaviour of selection controls such as `ComboBox`. It uses `tabbable` to find focusable elements, `flatpickr` for the date pickers, and `copy-to-clipboard` for the copy controls. Knowing these helps when a behaviour differs from what you expect, because the cause is often in one of these libraries.

## 102: Why does Carbon depend on downshift for its combo boxes?

Downshift handles the state and ARIA roles for combo boxes, including the list keyboard model, the active item and the announced text. Building that correctly by hand is hard, so Carbon uses a tested library and wraps it in Carbon's markup and styles. When you need to change how a `ComboBox` behaves, check whether the change belongs in Carbon's wrapper or in the Downshift state.

## 103: What do the @carbon/feature-flags package and the FeatureFlags component share?

The `@carbon/feature-flags` package holds the flag definitions and their defaults, and the `FeatureFlags` component provides values for them to a part of the React tree. Carbon's components read the flags through context, so a flag can change one subtree without changing the rest of the app. Use the component for a gradual rollout, and remove the flag once the behaviour becomes the default.

## 104: What does the enableV12Release flag change?

`enableV12Release` is a single switch that turns on every `enableV12*` flag and `enableFocusWrapWithoutSentinels` at once. The flags cover behaviour that Carbon plans to make the default in v12, such as default tile icons, the overflow menu and floating menu positioning. Turn on individual flags first when you test a change, so you can see which behaviour causes a problem.

## 105: What is enableDialogElement and why would you enable it?

`enableDialogElement` lets Carbon components use the browser's native `<dialog>` element. It is a preview flag, so turn it on for a test build first and check the modal flows, since focus handling and the backdrop can differ from the default implementation.

## 106: How does DataTable manage its data internally?

The `DataTable` comments describe a normalise-then-denormalise model. Carbon keeps the rows in a normalised state for quick updates to selection, sorting and expansion, and rebuilds the render output when the data changes. This is why you pass a stable `rows` array and use the helper functions, rather than changing the rows in place.

## 107: What does the rows prop require for DataTable to work well?

Each row needs an `id` that is unique and stable across renders, because Carbon uses it to track selection, expansion and the sort order. Each cell needs a `key` that matches a header `key`. Using the array index as the `id` breaks selection when the data is sorted or filtered, so always use a value from the data.

## 108: How does Carbon's grid decide between the CSS grid and the flex grid?

Carbon ships two grid implementations, `CSSGrid` and `FlexGrid`, and exports `FlexGrid` for places where it needs the flexbox layout. The `GridSettings` provider sets a `GridMode` of `'flexbox'` or `'css-grid'` for its subtree, and the `useGridSettings` hook reads it. Check the mode before you mix the two grid outputs in one layout, because their spacing and wrapping rules are not identical.

## 109: How does a Theme or Layer decide which tokens to apply?

`Theme` sets a theme class on its element, and the CSS custom properties from that theme apply to everything inside it. `Layer` sets the level, and Carbon's layer tokens such as `--cds-layer-01` change with the level, so nested surfaces get the right background. Because both work through the DOM and CSS, content rendered in a portal keeps React context but may not inherit the DOM class of the element that rendered it.

## 110: How do you handle a Carbon component that renders into a portal inside a dark theme?

Components such as `Modal`, `Tooltip` and menus can render into a portal at the end of the body, which is outside the `Theme` element in the DOM. Put a `Theme` or `GlobalTheme` at the app root, so the theme tokens apply to the whole document. Check the dark theme on the portal content, since it is the part most often missed.

## 111: How do you prevent hydration mismatches with Carbon in server-rendered React?

Carbon generates IDs for labels and ARIA links, and these IDs must match between the server and the client. The `IdPrefix` component sets a prefix for the IDs in a subtree, which keeps them stable across both renders. Also avoid rendering random or time-based values in the first render, because they differ on the server.

```tsx
import { IdPrefix } from "@carbon/react";

export function App({ children }: { children: React.ReactNode }) {
  return <IdPrefix prefix="app">{children}</IdPrefix>;
}
```

## 112: How does Carbon's ESM build help bundle size?

`@carbon/react` ships an `es` folder of ES modules next to its CommonJS build, so bundlers can shake out the components you do not import. Import each component from the package root and check the bundle report, because importing one module that pulls in many others can keep more code than expected. Avoid barrel imports of the whole package in code that runs on every page.

## 113: How do you find the largest contributors to a Carbon bundle?

Run your bundler's analysis tool, such as `webpack-bundle-analyzer` or `rollup-plugin-visualizer`, and look for `@carbon` modules in the output. Large entries usually come from icons, charts or the date picker, because each brings its own dependency. Replace whole-set imports with named imports and load heavy components such as charts only on the pages that use them.

## 114: How do you migrate a project from Carbon v10 to v11?

Replace `carbon-components-react` with `@carbon/react`, and update the Sass from the v10 `carbon-components` package to the v11 `@carbon/styles` modules. Carbon v11 uses the `cds` class prefix instead of v10's `bx` prefix, so update any custom CSS that targets the old class names. Carbon publishes an `@carbon/upgrade` CLI that runs codemods for some of the changes, which you run with `npx @carbon/upgrade`, and then run the tests and visual checks on each page.

## 115: What changes in the Sass setup when you move from v10 to v11?

v10 pulled in its styles with Sass `@import` from `carbon-components`, which Dart Sass has deprecated. In v11 you load the styles with `@use` from `@carbon/react` or `@carbon/styles`, and the configuration goes through `@use ... with (...)`. Move your custom theme and prefix settings into the config step, because v11 does not read the old `$prefix` import order.

## 116: How would you handle a v10 Grid that used the bx class names in custom CSS?

Rename the selectors from `bx--grid` and `bx--col` to the v11 `cds--grid` and `cds--col` names, and check the markup for any other `bx--` class. The layout rules may also change between versions, so compare the column spans at each breakpoint. Keep the custom CSS small, so the migration touches fewer lines.

## 117: What are the trade-offs of using Carbon's Theme for a white-label product?

Carbon's themes change the colour tokens, but a white-label product also needs its own brand colours, fonts and logo. You can override the tokens in your Sass config, which changes every component, or you can wrap parts of the app with a custom class that sets a few variables. Overriding the tokens keeps the components consistent, while a custom class is simpler and avoids a full rebuild of the Sass.

## 118: How would you build a design system wrapper around Carbon?

Make a thin layer of your own components that set the Carbon props your product always needs, such as `kind`, sizes and the icon for each action. Expose only the props your team uses, and type them with Carbon's exported prop types, so the wrapper stays in step with the library. Keep the wrapper small, because a large wrapper turns into a second design system that is harder to upgrade.

## 119: How do you keep accessibility when you wrap a Carbon component?

Forward the props that carry accessibility, such as `id`, `aria-label`, `aria-describedby` and the event handlers, to the Carbon component. Do not hide the label behind an icon-only control, and keep the `labelText` on input wrappers. Test the wrapper with a screen reader and with the keyboard, because a wrapper can drop a prop without a type error.

## 120: How does Modal manage focus and keyboard use?

`Modal` moves focus into the dialog when it opens, and it keeps focus inside while the dialog is open. Pressing Escape calls `onRequestClose`, and the focus returns to the element that opened the dialog when it closes. Your code must still provide a clear title through `modalHeading` and must not hide the dialog's buttons from keyboard users.

## 121: What does SkipToContent add to the accessibility of a UI Shell page?

`SkipToContent` gives keyboard users a way to jump past the header and side navigation to the main content on each page. Carbon hides the link until it receives focus, so it does not change the layout for mouse users. Its target must be an element with a matching id on the main content, so give the `Content` region that id and keep it the first region after the navigation.

## 122: How do you make a custom sortable header accessible in a DataTable?

Use the `getHeaderProps` result on the header, because Carbon sets `aria-sort` on the sorted column and renders the sort control as a button. Avoid replacing the sort button with a plain `div` with a click handler, because keyboard and screen reader users lose the state. Announce the sort change for large tables when the data loads asynchronously.

## 123: How do you handle focus when you remove a row from a DataTable?

When the row disappears, focus is lost to the body, which confuses keyboard users. Move focus to the next row, or to the table heading if there is no next row, after the delete finishes. Announce the change with a `ToastNotification` or a live region, so the result is not silent.

## 124: What does Carbon's focus-outline mixin do?

The `focus-outline` mixin in `@carbon/styles` draws the focus ring that Carbon components use, and it can draw the outline as a border or as an outline. Carbon uses the `$focus` colour token so the ring has enough contrast in every theme. Use the mixin in your custom styles, so your focus rings match the components around them.

## 125: Why should you avoid overriding Carbon's focus styles?

Carbon's focus ring is designed to meet contrast requirements in every theme, and a custom ring can drop below that level on a dark background. Keyboard users rely on the ring to find where they are, so a hidden or weak ring fails accessibility checks. If the default ring does not fit the brand, change the `$focus` token instead, and test each theme with the keyboard.

## 126: How would you show a table with 50,000 rows built on Carbon?

Do not send all 50,000 rows to the browser. Load one page from the server at a time, and pass only that page into `DataTable`, with the sort and filter values sent to the API. Carbon renders the rows it receives, so the page size decides the cost of each render. Use `Pagination` for the controls, and show a `DataTableSkeleton` while the next page loads.

## 127: When would you pick DataTable over a headless table library?

`DataTable` gives you Carbon's markup, selection, batch actions, expansion and styling in one component, which suits admin screens that follow the design system. A headless table library gives you the logic without markup, which suits custom layouts or very large datasets with your own virtualisation. Choose `DataTable` for consistency with the product, and accept that the markup and sizing follow Carbon's rules.

## 128: How do you lazy-load Carbon charts so they do not slow the first page?

Import the chart component with a dynamic `import()` in the route or the component that shows it, so the chart code loads only when the page is opened. Wrap the lazy component in `Suspense` with a `SkeletonPlaceholder` as the fallback. Measure the first load before and after, because the chart library adds weight that the first screen may not need.

```tsx
import { lazy, Suspense } from "react";
import { SkeletonPlaceholder } from "@carbon/react";

const Revenue = lazy(() => import("./Revenue"));

export function RevenuePage() {
  return (
    <Suspense fallback={<SkeletonPlaceholder />}>
      <Revenue />
    </Suspense>
  );
}
```

## 129: What problems come up when several micro-frontends each load their own @carbon/react?

Each copy brings its own CSS, and the copies can disagree about the version of the theme and tokens. React context such as `GlobalTheme` and `FeatureFlags` also does not pass between copies, so a theme set in one micro-frontend does not reach the others. Share one version of `react` and `@carbon/react` through the host, and give each micro-frontend the same `$prefix`.

## 130: How do you mix Carbon Web Components and @carbon/react in one app?

Use one library for each part of the page, and avoid building the same control twice in both. Carbon Web Components sit in the DOM as custom elements, so React passes props to them as attributes or properties, and event names can differ from React's. Load the web component modules once at the entry point, and document which elements come from which library.

## 131: How do you override Carbon's colour tokens for a brand?

Override the token values in the Sass theme configuration before the component styles are compiled, which changes every component that uses the token. Keep the overrides to a few tokens such as `$interactive` and the layer colours, because changing many tokens breaks the contrast checks that Carbon builds in. Check every theme after the change, not only the one you designed for.

## 132: What is the cost of deep nesting of Layer and Tile components?

Each `Layer` sets a level and each nested surface adds a background and padding, so deep nesting makes the layout heavier and harder to read. Carbon only supports three levels (0 to 2), so a fourth level has no defined colour in the system. Flatten the layout when the third level is needed, and use spacing and headings instead of more surfaces.

## 133: Is user content escaped when you show it in a Carbon Tooltip or Notification?

React escapes text children by default, so text from users shows as text and does not run as HTML. The risk comes from `dangerouslySetInnerHTML`, or from building the HTML string yourself before you pass it in. Pass plain strings to the `title`, `subtitle` and `children` props, and sanitise any HTML before it reaches a component that renders it.

## 134: When should an icon have an accessible name, and when should it be hidden?

An icon that is the only content of a control needs a name, which you give through `iconDescription` on `Button` or an `aria-label` on the control. An icon that sits beside visible text is decoration, so set `aria-hidden="true"` on it to stop screen readers reading the name twice. Make the choice in each place, because the same icon can be either one depending on the layout.

## 135: How do you roll out a new Carbon feature behind a flag?

Turn the flag on in one part of the tree with `FeatureFlags`, usually for one route or a percentage of users, and compare the two versions in the product. Test both versions in CI, because a flag left on in only one environment hides bugs until release. Remove the flag and its branch once the new behaviour is the default.

## 136: How do you check a Carbon minor version upgrade safely?

Read the release notes for the packages you use, because `@carbon/react`, `@carbon/icons-react`, `@carbon/charts-react` and `@carbon/web-components` have their own version numbers. Run the test suite and check the browser console in development, since Carbon warns about removed or changed props. Upgrade one package at a time, so a regression points to one change.

## 137: How do you migrate away from the deprecated FeatureFlags flags prop?

Move each entry in the `flags` object to its own boolean prop, such as `enableFocusWrapWithoutSentinels`. Carbon's codemod `featureflag-deprecate-flags-prop` does this automatically, and you run it with `npx @carbon/upgrade migrate featureflag-deprecate-flags-prop --write`. Review the diff afterward, because the codemod changes every matching file in the project.

## 138: How do you make a Carbon Chart accessible?

Charts are images to a screen reader unless they have text alternatives, so give each chart a title and a description in the page text. Offer the same data as a `DataTable` or a list beside the chart, which lets keyboard and screen reader users read the values. Do not rely on colour alone to tell series apart, and add labels or patterns where it matters.

## 139: How do you respect the user's system colour preference in a Carbon app?

Read `prefers-color-scheme` with `window.matchMedia` to choose the initial theme, and store the user's manual choice in `localStorage` so it wins on later visits. Pass the chosen theme to `GlobalTheme`, and update it when the system setting changes if the user has not chosen one. Read the value on the server with a default, so the server and the client agree on the first render.

## 140: How do you put a table inside an expanded row of another table?

Render the inner `DataTable` in the expanded row region, which `TableExpandedRow` provides, and keep its state separate from the outer table. Give the inner table its own `id` prefix, so the labels and keys do not collide with the outer table. Keep nesting to one level, because two levels of tables are hard to navigate with a keyboard.

## 141: How do you support a runtime theme switch without reloading CSS?

Carbon exposes its tokens as `--cds-` CSS custom properties, and the theme classes set those properties. Changing the theme class on a parent element changes the colours without a reload, which is the approach `Theme` and `GlobalTheme` take. Keep any brand tokens in custom properties too, so they switch with the same mechanism.

## 142: How do you test a Carbon DatePicker form with time zones in mind?

Set the test environment's time zone explicitly, so the date that appears in the input does not change with the machine that runs the test. Pick a date near midnight and check that it shows the same day in every zone you support. Store the value as a date in your own format, and convert it to the user's zone only when you display it.

## 143: How do you write end-to-end tests for Carbon components with Playwright?

Use role-based locators such as `getByRole('button', { name: 'Save' })` and `getByRole('table')`, which follow the accessible names that Carbon renders. Avoid the `cds--` class names in selectors, because they are styling details that change between releases. Keep tests on the user's path, such as filling a form and checking the result, not on Carbon's internal state.

## 144: How would you check that a Carbon page works at 200% zoom and in narrow viewports?

Set the browser zoom to 200% and resize the window, then check that content reflows into one column without losing information. Carbon's grid switches its column spans at each breakpoint, so check the layout at `sm`, `md` and `lg` widths. Look for tables and toolbars that need horizontal scrolling, and give them a responsive pattern.

## 145: What should you check before promising right-to-left support with Carbon?

Check Carbon's current documentation for right-to-left support, because the level of support changes across releases and components. Test the layout, icons and directional arrows in the target language, not only the text. Set the `dir` attribute on the document root, and check the components that place text and icons on a fixed side.

## 146: When is Carbon the wrong design system to pick?

Carbon suits enterprise and data-heavy products that need a consistent, accessible system with dense tables and forms. It is a weaker choice for a consumer brand that wants a distinct visual identity, because the components look like Carbon by design. Consider a lighter system, or a custom one built on Carbon's tokens, when the brand needs to lead the visuals.

## 147: How do you pin Carbon packages in a project that uses several of them?

Carbon publishes several packages with their own version numbers, such as `@carbon/react` 1.x, `@carbon/web-components` 2.x and `@carbon/charts-react` 1.x, so a single version number does not cover them all. Pin the versions that you tested together, and upgrade them in one change with a lockfile update. Check the peer dependencies of `@carbon/react`, such as `react` and `sass`, when you change the major version of any of them.

## 148: How would you prepare a Carbon app for the v12 release?

Turn on `enableV12Release` in a test environment to see the behaviour that Carbon plans to make default, and fix the layout, focus and tile changes that appear. Replace any deprecated props, such as the `flags` object on `FeatureFlags`, with the current props. Keep the flags in a test build until the release notes confirm which changes ship.

## 149: How do you stop bundle size from growing as the team adds Carbon components?

Add a bundle size budget to CI, so a pull request that adds a large import fails or warns before it merges. Review the bundle analysis when a new component or chart arrives, and check whether a lighter component can do the job. Import from the component's path, and avoid importing the whole package in shared files.

## 150: How do you structure a Carbon app so that it stays easy to upgrade?

Keep Carbon-specific code in a small set of wrapper components and in the Sass config, so changes between versions touch few files. Use the exported prop types and avoid reaching into Carbon's internal class names or DOM structure. Upgrade in small steps, with tests on each step, and keep the feature flags and deprecated props on a list that you remove over time.
