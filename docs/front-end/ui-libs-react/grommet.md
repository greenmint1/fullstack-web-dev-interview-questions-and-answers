# Grommet Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions and answers about Grommet: 50 easy, 50 moderate and 50 advanced. The answers target Grommet 2.60.0 (the `grommet` package, with `grommet-icons` 4.14.0), used with React and styled-components. Component, prop and theme names were checked against the 2.60.0 type definitions.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Grommet and what problems does it solve?](#1-what-is-grommet-and-what-problems-does-it-solve)
- [2: How do you install Grommet in a React project?](#2-how-do-you-install-grommet-in-a-react-project)
- [3: Which peer dependencies does Grommet 2.60.0 declare?](#3-which-peer-dependencies-does-grommet-2600-declare)
- [4: Why does Grommet use styled-components?](#4-why-does-grommet-use-styled-components)
- [5: Why do you wrap your app in the Grommet component?](#5-why-do-you-wrap-your-app-in-the-grommet-component)
- [6: What does the Grommet component render?](#6-what-does-the-grommet-component-render)
- [7: What is the grommet theme and how do you pass it to Grommet?](#7-what-is-the-grommet-theme-and-how-do-you-pass-it-to-grommet)
- [8: What does the themeMode prop do?](#8-what-does-the-thememode-prop-do)
- [9: What is Box and what is it used for?](#9-what-is-box-and-what-is-it-used-for)
- [10: How do you set padding, gap and direction on a Box?](#10-how-do-you-set-padding-gap-and-direction-on-a-box)
- [11: What is the difference between Box and Grid?](#11-what-is-the-difference-between-box-and-grid)
- [12: What is Text and how is it different from Paragraph and Heading?](#12-what-is-text-and-how-is-it-different-from-paragraph-and-heading)
- [13: What is Heading and how do the levels work?](#13-what-is-heading-and-how-do-the-levels-work)
- [14: How do you make a Button primary?](#14-how-do-you-make-a-button-primary)
- [15: How do you add an icon from grommet-icons to a Button?](#15-how-do-you-add-an-icon-from-grommet-icons-to-a-button)
- [16: How do you use grommet-icons in a project?](#16-how-do-you-use-grommet-icons-in-a-project)
- [17: How do you set the size and color of a grommet-icons icon?](#17-how-do-you-set-the-size-and-color-of-a-grommet-icons-icon)
- [18: What does a11yTitle do on an icon?](#18-what-does-a11ytitle-do-on-an-icon)
- [19: What is Anchor and how do you use it?](#19-what-is-anchor-and-how-do-you-use-it)
- [20: What are edge sizes and how are they used?](#20-what-are-edge-sizes-and-how-are-they-used)
- [21: How does the background prop accept colors?](#21-how-does-the-background-prop-accept-colors)
- [22: What does the full prop do on Grommet?](#22-what-does-the-full-prop-do-on-grommet)
- [23: What are Header, Main, Footer and Page used for?](#23-what-are-header-main-footer-and-page-used-for)
- [24: What is Card and how is it structured?](#24-what-is-card-and-how-is-it-structured)
- [25: How do you render a TextInput inside a FormField?](#25-how-do-you-render-a-textinput-inside-a-formfield)
- [26: What is Form and what does its value prop do?](#26-what-is-form-and-what-does-its-value-prop-do)
- [27: What arguments does the Form onChange handler receive?](#27-what-arguments-does-the-form-onchange-handler-receive)
- [28: How do you handle submit in a Grommet Form?](#28-how-do-you-handle-submit-in-a-grommet-form)
- [29: What is the Select component and how do you pass options?](#29-what-is-the-select-component-and-how-do-you-pass-options)
- [30: How is CheckBox controlled in Grommet?](#30-how-is-checkbox-controlled-in-grommet)
- [31: What is RadioButtonGroup used for?](#31-what-is-radiobuttongroup-used-for)
- [32: What are Tabs and Tab in Grommet?](#32-what-are-tabs-and-tab-in-grommet)
- [33: What is Nav and how is it different from Menu?](#33-what-is-nav-and-how-is-it-different-from-menu)
- [34: What is Layer and when do you use it?](#34-what-is-layer-and-when-do-you-use-it)
- [35: What does modal mean on a Layer?](#35-what-does-modal-mean-on-a-layer)
- [36: What is Notification?](#36-what-is-notification)
- [37: What is Tip and when should you use it?](#37-what-is-tip-and-when-should-you-use-it)
- [38: What is Spinner used for?](#38-what-is-spinner-used-for)
- [39: What is Meter and what does it show?](#39-what-is-meter-and-what-does-it-show)
- [40: What is Stack and what is it used for?](#40-what-is-stack-and-what-is-it-used-for)
- [41: What is the Table component in Grommet?](#41-what-is-the-table-component-in-grommet)
- [42: How is DataTable different from Table?](#42-how-is-datatable-different-from-table)
- [43: What is Pagination and how does it work?](#43-what-is-pagination-and-how-does-it-work)
- [44: What is Menu?](#44-what-is-menu)
- [45: What is DropButton?](#45-what-is-dropbutton)
- [46: What is Tag and how is it used?](#46-what-is-tag-and-how-is-it-used)
- [47: What is Avatar?](#47-what-is-avatar)
- [48: What is Image and how is it different from a plain img tag?](#48-what-is-image-and-how-is-it-different-from-a-plain-img-tag)
- [49: What is the Markdown component?](#49-what-is-the-markdown-component)
- [50: What is SkipLink and why is it useful?](#50-what-is-skiplink-and-why-is-it-useful)

### Moderate Questions (51-100)

- [51: How do you customize the theme with the theme prop?](#51-how-do-you-customize-the-theme-with-the-theme-prop)
- [52: How does Grommet combine your theme with the base theme?](#52-how-does-grommet-combine-your-theme-with-the-base-theme)
- [53: What is deepMerge and where do you import it?](#53-what-is-deepmerge-and-where-do-you-import-it)
- [54: How do you style one component with the theme's extend property?](#54-how-do-you-style-one-component-with-the-themes-extend-property)
- [55: How do you read the theme inside your own component?](#55-how-do-you-read-the-theme-inside-your-own-component)
- [56: How do you build a dark mode toggle with themeMode?](#56-how-do-you-build-a-dark-mode-toggle-with-thememode)
- [57: How do you create a theme from a base spacing value with generate?](#57-how-do-you-create-a-theme-from-a-base-spacing-value-with-generate)
- [58: What is ResponsiveContext and how do you use it?](#58-what-is-responsivecontext-and-how-do-you-use-it)
- [59: What are the breakpoints in the theme and how are they used?](#59-what-are-the-breakpoints-in-the-theme-and-how-are-they-used)
- [60: How do you use the responsive prop on Box?](#60-how-do-you-use-the-responsive-prop-on-box)
- [61: How do you build a responsive Grid?](#61-how-do-you-build-a-responsive-grid)
- [62: How do you set a userAgent for device-based rendering?](#62-how-do-you-set-a-useragent-for-device-based-rendering)
- [63: How do you choose between a modal Layer and a non-modal overlay?](#63-how-do-you-choose-between-a-modal-layer-and-a-non-modal-overlay)
- [64: How do you close a Layer on Escape and on outside click?](#64-how-do-you-close-a-layer-on-escape-and-on-outside-click)
- [65: What is containerTarget and when do you change it?](#65-what-is-containertarget-and-when-do-you-change-it)
- [66: How do you add validation rules to a FormField?](#66-how-do-you-add-validation-rules-to-a-formfield)
- [67: How do you write a custom validation function for FormField?](#67-how-do-you-write-a-custom-validation-function-for-formfield)
- [68: How do you show errors that come from the server?](#68-how-do-you-show-errors-that-come-from-the-server)
- [69: What does validateOn do on FormField, and how does it differ from validate on Form?](#69-what-does-validateon-do-on-formfield-and-how-does-it-differ-from-validate-on-form)
- [70: How do you reset a Form?](#70-how-do-you-reset-a-form)
- [71: How do you build a DataTable inside a Data component?](#71-how-do-you-build-a-datatable-inside-a-data-component)
- [72: How do you turn on sorting in DataTable?](#72-how-do-you-turn-on-sorting-in-datatable)
- [73: How do you sort and filter on the server with DataTable?](#73-how-do-you-sort-and-filter-on-the-server-with-datatable)
- [74: How do you paginate a DataTable?](#74-how-do-you-paginate-a-datatable)
- [75: How do you add row selection to a DataTable?](#75-how-do-you-add-row-selection-to-a-datatable)
- [76: How do you customize DataTable cells with render, align and aggregate?](#76-how-do-you-customize-datatable-cells-with-render-align-and-aggregate)
- [77: What do DataSearch and DataFilters do inside a Data component?](#77-what-do-datasearch-and-datafilters-do-inside-a-data-component)
- [78: How do you save the state of a Data view?](#78-how-do-you-save-the-state-of-a-data-view)
- [79: How do you localize Grommet's built-in text with messages?](#79-how-do-you-localize-grommets-built-in-text-with-messages)
- [80: How do you show a Notification to the user?](#80-how-do-you-show-a-notification-to-the-user)
- [81: How do you use Grommet in a Next.js App Router project?](#81-how-do-you-use-grommet-in-a-nextjs-app-router-project)
- [82: How do you set up Grommet with the Next.js Pages Router?](#82-how-do-you-set-up-grommet-with-the-nextjs-pages-router)
- [83: How do you test a Grommet form with React Testing Library?](#83-how-do-you-test-a-grommet-form-with-react-testing-library)
- [84: Why should tests wrap Grommet components in a Grommet provider?](#84-why-should-tests-wrap-grommet-components-in-a-grommet-provider)
- [85: How do you test a Layer that opens and closes?](#85-how-do-you-test-a-layer-that-opens-and-closes)
- [86: What is RoutedAnchor and when do you use it?](#86-what-is-routedanchor-and-when-do-you-use-it)
- [87: What is RoutedButton and how is it different from RoutedAnchor?](#87-what-is-routedbutton-and-how-is-it-different-from-routedanchor)
- [88: What is the Wizard component?](#88-what-is-the-wizard-component)
- [89: How is Stepper different from Wizard?](#89-how-is-stepper-different-from-wizard)
- [90: How do you use Toolbar?](#90-how-do-you-use-toolbar)
- [91: How do you build a Carousel?](#91-how-do-you-build-a-carousel)
- [92: How do you use DateInput with a Calendar?](#92-how-do-you-use-dateinput-with-a-calendar)
- [93: How does InfiniteScroll load more items?](#93-how-does-infinitescroll-load-more-items)
- [94: How do you build a page layout with Sidebar and Page components?](#94-how-do-you-build-a-page-layout-with-sidebar-and-page-components)
- [95: What is the Keyboard component for?](#95-what-is-the-keyboard-component-for)
- [96: How do you position a Drop next to an element?](#96-how-do-you-position-a-drop-next-to-an-element)
- [97: What does the options prop on Grommet configure?](#97-what-does-the-options-prop-on-grommet-configure)
- [98: How do you support right-to-left languages?](#98-how-do-you-support-right-to-left-languages)
- [99: How do you style Anchor links with the theme?](#99-how-do-you-style-anchor-links-with-the-theme)
- [100: How do you announce a message to screen reader users?](#100-how-do-you-announce-a-message-to-screen-reader-users)

### Advanced Questions (101-150)

- [101: Why does the identity of the theme object matter to Grommet?](#101-why-does-the-identity-of-the-theme-object-matter-to-grommet)
- [102: Where should you define a static theme object?](#102-where-should-you-define-a-static-theme-object)
- [103: What does the cssVars prop do and when would you use it?](#103-what-does-the-cssvars-prop-do-and-when-would-you-use-it)
- [104: What is legacyColorIsDark and why does it exist?](#104-what-is-legacycolorisdark-and-why-does-it-exist)
- [105: How does Grommet decide whether the theme is dark?](#105-how-does-grommet-decide-whether-the-theme-is-dark)
- [106: How do light and dark color objects work with normalizeColor?](#106-how-do-light-and-dark-color-objects-work-with-normalizecolor)
- [107: What does the cssGap option change on Box?](#107-what-does-the-cssgap-option-change-on-box)
- [108: How do Grommet's styles get generated, and what does that cost at runtime?](#108-how-do-grommets-styles-get-generated-and-what-does-that-cost-at-runtime)
- [109: What goes wrong if two copies of styled-components are installed?](#109-what-goes-wrong-if-two-copies-of-styled-components-are-installed)
- [110: How do you move a Grommet app from styled-components v5 to v6?](#110-how-do-you-move-a-grommet-app-from-styled-components-v5-to-v6)
- [111: Why does Grommet avoid passing unknown props to DOM elements?](#111-why-does-grommet-avoid-passing-unknown-props-to-dom-elements)
- [112: What is @emotion/is-prop-valid used for in Grommet?](#112-what-is-emotionis-prop-valid-used-for-in-grommet)
- [113: How does Layer manage focus and stacking?](#113-how-does-layer-manage-focus-and-stacking)
- [114: What is RootsContext and how does it relate to focus trapping?](#114-what-is-rootscontext-and-how-does-it-relate-to-focus-trapping)
- [115: How does Data share state with its child components?](#115-how-does-data-share-state-with-its-child-components)
- [116: What should you check before using DataTable with a large data set?](#116-what-should-you-check-before-using-datatable-with-a-large-data-set)
- [117: What does buildState do inside DataTable?](#117-what-does-buildstate-do-inside-datatable)
- [118: How does groupBy work in DataTable?](#118-how-does-groupby-work-in-datatable)
- [119: How do rowDetails expand and collapse rows?](#119-how-do-rowdetails-expand-and-collapse-rows)
- [120: How do you reduce unnecessary re-renders around DataTable?](#120-how-do-you-reduce-unnecessary-re-renders-around-datatable)
- [121: How do you keep the bundle small when you import Grommet?](#121-how-do-you-keep-the-bundle-small-when-you-import-grommet)
- [122: How do you keep grommet-icons small?](#122-how-do-you-keep-grommet-icons-small)
- [123: How does server rendering choose the initial responsive size?](#123-how-does-server-rendering-choose-the-initial-responsive-size)
- [124: How do you avoid hydration mismatches caused by responsive layouts?](#124-how-do-you-avoid-hydration-mismatches-caused-by-responsive-layouts)
- [125: How does Grommet track the responsive size after the first render?](#125-how-does-grommet-track-the-responsive-size-after-the-first-render)
- [126: How do pluralized messages work with messages.format?](#126-how-do-pluralized-messages-work-with-messagesformat)
- [127: What does onAnalytics do on Grommet?](#127-what-does-onanalytics-do-on-grommet)
- [128: How do you write a custom component that follows the Grommet theme?](#128-how-do-you-write-a-custom-component-that-follows-the-grommet-theme)
- [129: How do you write an extend function that uses props and the theme?](#129-how-do-you-write-an-extend-function-that-uses-props-and-the-theme)
- [130: Why does ContainerTargetContext matter in nested portals?](#130-why-does-containertargetcontext-matter-in-nested-portals)
- [131: How do you make a Layer fully accessible?](#131-how-do-you-make-a-layer-fully-accessible)
- [132: How do SkipLinks work with the page structure?](#132-how-do-skiplinks-work-with-the-page-structure)
- [133: What should you check for accessibility in DataTable?](#133-what-should-you-check-for-accessibility-in-datatable)
- [134: How does Grommet approach color contrast for accessibility?](#134-how-does-grommet-approach-color-contrast-for-accessibility)
- [135: How do you make an icon-only Button accessible?](#135-how-do-you-make-an-icon-only-button-accessible)
- [136: When does Form call onValidate, and what does it receive?](#136-when-does-form-call-onvalidate-and-what-does-it-receive)
- [137: How do you build a multi-step form with Wizard and Form together?](#137-how-do-you-build-a-multi-step-form-with-wizard-and-form-together)
- [138: How do you add custom breakpoints to a theme?](#138-how-do-you-add-custom-breakpoints-to-a-theme)
- [139: What are the trade-offs of theme-driven styling compared with plain CSS?](#139-what-are-the-trade-offs-of-theme-driven-styling-compared-with-plain-css)
- [140: How do you migrate from Grommet v1 to v2?](#140-how-do-you-migrate-from-grommet-v1-to-v2)
- [141: How do you build a design system on top of Grommet?](#141-how-do-you-build-a-design-system-on-top-of-grommet)
- [142: When should you use Data and when should you write your own state?](#142-when-should-you-use-data-and-when-should-you-write-your-own-state)
- [143: How do Drop and Layer behave in a container with a transform or overflow?](#143-how-do-drop-and-layer-behave-in-a-container-with-a-transform-or-overflow)
- [144: How do you handle tabs whose content must load only when selected?](#144-how-do-you-handle-tabs-whose-content-must-load-only-when-selected)
- [145: How do you add a global default for many components?](#145-how-do-you-add-a-global-default-for-many-components)
- [146: How do you close a custom popover on Escape with Keyboard and Drop?](#146-how-do-you-close-a-custom-popover-on-escape-with-keyboard-and-drop)
- [147: How do you upgrade Grommet across minor versions safely?](#147-how-do-you-upgrade-grommet-across-minor-versions-safely)
- [148: What are common hydration pitfalls with Grommet in Next.js?](#148-what-are-common-hydration-pitfalls-with-grommet-in-nextjs)
- [149: Why might a theme value you set not appear in a component?](#149-why-might-a-theme-value-you-set-not-appear-in-a-component)
- [150: How would you design a responsive analytics dashboard with Grommet?](#150-how-would-you-design-a-responsive-analytics-dashboard-with-grommet)

---

# Easy Questions (1-50)

## 1: What is Grommet and what problems does it solve?

Grommet is a React component library from Hewlett Packard Enterprise. It provides layout primitives, form inputs, data components, overlays and icons that share one theme object, so colors, spacing and typography stay consistent across an app. Grommet also builds in keyboard support and screen reader attributes for most components. You style components with props such as `pad`, `gap` and `background` rather than writing separate CSS for each element.

## 2: How do you install Grommet in a React project?

Install the `grommet` package together with `grommet-icons` and `styled-components`. The icons package is a separate npm package, and Grommet depends on styled-components at runtime, so it must be installed in the app.

```bash
npm install grommet grommet-icons styled-components
```

## 3: Which peer dependencies does Grommet 2.60.0 declare?

Grommet 2.60.0 declares `react` and `react-dom` in the ranges `^16.6.1 || ^17.0.0 || ^18.0.0 || ^19.0.0`. It also declares `styled-components` as `^5.1.0 || ^6.0.0`. Its own dependencies include `grommet-icons`, `@emotion/is-prop-valid`, `markdown-to-jsx` and `prop-types`. Your app supplies React and styled-components, so the versions you install must fall inside those ranges.

## 4: Why does Grommet use styled-components?

Grommet builds its component styles with styled-components, which means each component reads values from the theme during render. Prop changes such as `pad="medium"` or `background="brand"` become CSS rules that come from the active theme. Because of this, you must have `styled-components` installed, and only one copy should be loaded in the app. Otherwise the theme context and style injection can fail to line up.

## 5: Why do you wrap your app in the Grommet component?

The `Grommet` component provides the theme, the responsive breakpoint, the message catalog and the portal target to every Grommet component below it. Without it, components fall back to missing values and some features, such as Layer and Drop positioning, do not work correctly. You normally render it once, near the root of the React tree.

```tsx
import { Grommet, Box, Text } from "grommet";

export function App() {
  return (
    <Grommet>
      <Box pad="medium">
        <Text>Hello from Grommet</Text>
      </Box>
    </Grommet>
  );
}
```

## 6: What does the Grommet component render?

Grommet renders a `div` with the base Grommet styles applied, such as the body font and text color from the theme. It also provides several React contexts: the theme, the responsive size, the message catalog, the container target and the options. Pass `full` to make the root fill the viewport, or `full="min"` to set only a minimum height of 100vh. Any extra props, such as `className` or `data-testid`, are passed to the root `div`.

## 7: What is the grommet theme and how do you pass it to Grommet?

The `grommet` export from `grommet/themes` is a complete theme object. You pass a theme to the `theme` prop of `Grommet`. Grommet merges your object with its built-in `base` theme, so you only need to list the values you want to change.

```tsx
import { Grommet } from "grommet";
import { grommet } from "grommet/themes";

export function App({ children }: { children: React.ReactNode }) {
  return <Grommet theme={grommet}>{children}</Grommet>;
}
```

## 8: What does the themeMode prop do?

The `themeMode` prop accepts `'light'`, `'dark'` or `'auto'`. In `'auto'` mode, Grommet checks `window.matchMedia('(prefers-color-scheme: dark)')` and switches to the dark palette when the user prefers dark mode. Grommet also sets `theme.dark` based on the background color, so components pick the right foreground colors. Use `themeMode` when you want the operating system setting to drive the theme.

```tsx
<Grommet themeMode="auto" theme={grommet}>
  {children}
</Grommet>
```

## 9: What is Box and what is it used for?

`Box` is Grommet's basic flexbox container. It is a `div` that accepts layout and style props such as `direction`, `align`, `justify`, `gap`, `pad`, `background`, `round` and `elevation`. Most Grommet layouts are built by nesting `Box` components. Use `as` (or the older `tag` prop) to render a different HTML element, such as `as="section"`.

```tsx
import { Box, Text } from "grommet";

export function Card() {
  return (
    <Box as="section" background="light-2" pad="medium" round="small">
      <Text>Account summary</Text>
    </Box>
  );
}
```

## 10: How do you set padding, gap and direction on a Box?

The `pad` prop takes a size name from the theme such as `"xsmall"`, `"small"`, `"medium"` or `"large"`, or an object with `horizontal` and `vertical` keys. `gap` sets the space between children and accepts the same edge size names. `direction` accepts `"row"`, `"column"`, `"row-reverse"` and `"column-reverse"`, and the default direction is `"column"`.

```tsx
<Box
  direction="row"
  gap="small"
  pad={{ horizontal: "medium", vertical: "small" }}
>
  <Box>First</Box>
  <Box>Second</Box>
</Box>
```

## 11: What is the difference between Box and Grid?

`Box` lays out children in one direction using flexbox, so it suits rows and columns of content. `Grid` uses CSS Grid, so you can define columns and rows and place children across them. Use `Grid` when the layout needs two dimensions, such as a dashboard with several cards in a grid. Both accept many of the same spacing and background props.

## 12: What is Text and how is it different from Paragraph and Heading?

`Text` renders a piece of inline text with the theme's body text styles and sizes. `Paragraph` renders a `p` element with paragraph spacing and a larger body size, and `Heading` renders an `h1` to `h6` element with heading styles. Use `Heading` for section titles so that the document outline stays correct. Use `Text` for small labels and inline words inside another element.

## 13: What is Heading and how do the levels work?

`Heading` renders a semantic heading tag and styles it using the theme's heading scale. The `level` prop sets which tag is used, from `1` to `6`, so the visual size and the document structure can be set separately. The `size` prop changes only the visual scale, such as `small` or `xlarge`. Choose the level from the page outline, not from the size you want.

```tsx
import { Heading } from 'grommet';

<Heading level={1}>Dashboard</Heading>
<Heading level={3} size="small">Recent orders</Heading>
```

## 14: How do you make a Button primary?

Set the `primary` prop on `Button`. Grommet then uses the theme's brand color for the background and a readable foreground color. Without `primary`, the button uses the default control style. Use `secondary` for an alternate button style.

```tsx
import { Button } from "grommet";

<Button primary label="Save" onClick={() => console.log("saved")} />;
```

## 15: How do you add an icon from grommet-icons to a Button?

Import the icon from `grommet-icons` and pass the element to the `icon` prop. Grommet places the icon before the label. For an icon-only button, leave out `label` and give the button an `a11yTitle` so screen readers can announce it.

```tsx
import { Button } from 'grommet';
import { Add } from 'grommet-icons';

<Button icon={<Add />} label="New item" primary />
<Button icon={<Add />} a11yTitle="Add item" />
```

## 16: How do you use grommet-icons in a project?

`grommet-icons` exports one React component per icon, such as `Edit`, `Search` and `FormSearch`. Each icon renders an `svg`. Import only the icons you use, which keeps the bundle small. The package is versioned separately from `grommet`, and version 4.14.0 is the one that pairs with Grommet 2.60.0.

```tsx
import { Edit, FormSearch } from 'grommet-icons';

<Edit />
<FormSearch color="brand" size="large" />
```

## 17: How do you set the size and color of a grommet-icons icon?

Use the `size` prop with the values `small`, `medium`, `large`, `xlarge` or a custom CSS size string. Use `color` to set a theme color name such as `"brand"` or `"status-critical"`, or any CSS color. Icons also accept the normal SVG attributes, so you can pass `style` or `className`.

```tsx
<Edit size="medium" color="brand" />
<Edit size="24px" color="#333333" />
```

## 18: What does a11yTitle do on an icon?

`a11yTitle` adds an accessible name to an icon. Grommet icons are decorative by default and are hidden from assistive technology. If an icon carries meaning on its own, remove the hidden state by passing `aria-hidden={undefined}` together with `a11yTitle`. Otherwise, leave it decorative and keep the visible text next to it.

```tsx
import { Alert } from "grommet-icons";

<Alert a11yTitle="Warning" aria-hidden={undefined} color="status-warning" />;
```

## 19: What is Anchor and how do you use it?

`Anchor` renders a link styled by the Grommet theme. Pass `href` for a normal link, and use `onClick` for an action that behaves like a link. Set `target="_blank"` for links that open a new tab. For links inside a client-side router, use `RoutedAnchor` instead, which you will see later.

```tsx
import { Anchor } from "grommet";

<Anchor href="https://grommet.io" label="Grommet site" target="_blank" />;
```

## 20: What are edge sizes and how are they used?

Edge sizes are named spacing values in the theme, such as `none`, `hair`, `xxsmall`, `xsmall`, `small`, `medium`, `large` and `xlarge`. Props such as `pad`, `margin` and `gap` accept these names instead of raw pixel values. Changing the theme's `global.edgeSize` changes the spacing everywhere the names are used. This is how one theme keeps spacing consistent across components.

## 21: How does the background prop accept colors?

The `background` prop accepts a color name from the theme, such as `"brand"`, `"light-2"` or `"dark-1"`, or a plain CSS color string. It can also take an object with `light` and `dark` keys, so the color changes with the theme mode. Grommet picks the foreground text color automatically based on how light or dark the background is.

```tsx
<Box background={{ light: "light-2", dark: "dark-1" }} pad="small">
  <Text>Adapts to light and dark modes</Text>
</Box>
```

## 22: What does the full prop do on Grommet?

`full` makes the root `div` fill the viewport. `full` set to `true` uses `width: 100vw` and `height: 100vh` and turns on overflow handling inside the root. `full="min"` sets only `min-height: 100vh`, so the page can grow past one screen. Grommet also adds a global style that sets `body` margin to zero when `full` is set.

## 23: What are Header, Main, Footer and Page used for?

`Header`, `Main` and `Footer` are layout components that render the semantic `header`, `main` and `footer` elements with theme padding and background styles. `Page`, `PageContent` and `PageHeader` provide a higher-level layout for a page with a standard content width and title area. Use the semantic elements so that screen readers can jump between regions. Each one still accepts Box-style props.

## 24: What is Card and how is it structured?

`Card` is a container with a background, rounded corners and elevation. Grommet provides `CardHeader`, `CardBody` and `CardFooter` to split the card into regions. Use the sub-components rather than setting padding on the card itself, so the spacing stays consistent with the theme.

```tsx
import {
  Card,
  CardBody,
  CardFooter,
  CardHeader,
  Heading,
  Button,
} from "grommet";

<Card>
  <CardHeader pad="medium">
    <Heading level={3} margin="none">
      Plan
    </Heading>
  </CardHeader>
  <CardBody pad="medium">Includes 10 seats.</CardBody>
  <CardFooter pad="medium" justify="end">
    <Button primary label="Choose" />
  </CardFooter>
</Card>;
```

## 25: How do you render a TextInput inside a FormField?

Wrap the input in `FormField` and give it a `label`. `FormField` draws the label, the help text and the error message, and it connects them to the input for screen readers. Pass `name` to the `TextInput` so that a surrounding `Form` can store its value. Use `FormField` for almost every input in a form.

```tsx
import { Form, FormField, TextInput, Button } from "grommet";

<Form onSubmit={({ value }) => console.log(value)}>
  <FormField name="email" label="Email" htmlFor="email-input">
    <TextInput id="email-input" name="email" type="email" />
  </FormField>
  <Button type="submit" primary label="Send" />
</Form>;
```

## 26: What is Form and what does its value prop do?

`Form` is a wrapper around a native `form` element that keeps the values of the fields inside it. Its `value` prop sets the starting values, and its keys match the `name` attributes of the fields. When you pass `value` and `onChange`, the form is controlled, so your state is the single source of truth. Without `value`, the form manages its own state.

## 27: What arguments does the Form onChange handler receive?

`onChange` receives two arguments: the new value object and an options object with a `touched` map. The `touched` map records which fields the user has interacted with, which helps you show errors only for those fields. Use `onChange` to mirror the form values into React state or to save drafts.

```tsx
import { useState } from "react";
import { Form } from "grommet";

type Profile = { name: string; email: string };

export function ProfileForm() {
  const [value, setValue] = useState<Profile>({ name: "", email: "" });

  return (
    <Form<Profile>
      value={value}
      onChange={(nextValue, { touched }) => {
        setValue(nextValue);
        console.log(touched);
      }}
    />
  );
}
```

## 28: How do you handle submit in a Grommet Form?

Pass an `onSubmit` handler. Grommet calls `event.preventDefault()` for you, and the handler receives an event object whose `value` property holds the current form values. Add a `Button` with `type="submit"` inside the form to trigger it. Use `onValidate` to run code after validation, and skip the submit when `valid` is false.

```tsx
<Form
  onSubmit={({ value }) => {
    console.log("submitting", value);
  }}
>
  <FormField name="city" label="City">
    <TextInput name="city" />
  </FormField>
  <Button type="submit" primary label="Submit" />
</Form>
```

## 29: What is the Select component and how do you pass options?

`Select` is a dropdown that lets the user pick one value from a list. Pass the choices with the `options` prop as an array of strings, numbers or objects. Use `value` and `onChange` to control the selected value, and `placeholder` to show a hint when nothing is selected. The `onChange` handler receives an object that includes the chosen `option`.

```tsx
import { useState } from "react";
import { Select } from "grommet";

const sizes = ["Small", "Medium", "Large"];

export function SizePicker() {
  const [size, setSize] = useState<string>();

  return (
    <Select
      placeholder="Choose a size"
      options={sizes}
      value={size}
      onChange={({ option }) => setSize(option)}
    />
  );
}
```

## 30: How is CheckBox controlled in Grommet?

`CheckBox` accepts a `checked` prop and an `onChange` handler that receives the event. You can also use the `label` prop to draw the text beside the box. Pass `checked` from state to make the box controlled, and update that state in `onChange`. Leave out `checked` only when you do not need to read the value back.

```tsx
import { useState } from "react";
import { CheckBox } from "grommet";

export function Terms() {
  const [accepted, setAccepted] = useState(false);

  return (
    <CheckBox
      label="I accept the terms"
      checked={accepted}
      onChange={(event) => setAccepted(event.target.checked)}
    />
  );
}
```

## 31: What is RadioButtonGroup used for?

`RadioButtonGroup` renders a set of radio buttons from an `options` array and lets the user select exactly one. Pass the chosen value through `value` and update it in `onChange`. The `name` prop groups the inputs for the browser, so keyboard arrow keys move between the choices. Use it when all choices should be visible at once. Use `Select` when the list is long.

```tsx
import { RadioButtonGroup } from "grommet";

<RadioButtonGroup
  name="plan"
  options={["Free", "Pro", "Team"]}
  value="Pro"
  onChange={(event) => console.log(event.target.value)}
/>;
```

## 32: What are Tabs and Tab in Grommet?

`Tabs` renders a row of tabs and the panel that goes with the active one. Each child is a `Tab` with a `title` and its content. Use `activeIndex` and `onActive` to control which tab is shown. The `Tabs` component handles the keyboard navigation between tabs for you.

```tsx
import { Tabs, Tab, Box, Text } from "grommet";

<Tabs>
  <Tab title="Overview">
    <Box pad="medium">
      <Text>Overview content</Text>
    </Box>
  </Tab>
  <Tab title="Activity">
    <Box pad="medium">
      <Text>Activity content</Text>
    </Box>
  </Tab>
</Tabs>;
```

## 33: What is Nav and how is it different from Menu?

`Nav` is a container that groups navigation links and buttons, and it renders a semantic `nav` element. `Menu` is a dropdown list of actions that opens from a trigger button and is not a page navigation region. Use `Nav` for the site navigation and `Menu` for a list of options attached to one control. Both accept Box layout props.

## 34: What is Layer and when do you use it?

`Layer` renders its children in a portal on top of the page. Use it for dialogs, side panels and full-screen overlays. The `Layer` is placed into the `containerTarget`, which is `document.body` by default. Use `onClickOutside` and `onEsc` to close it, and control its visibility with your own state.

```tsx
import { useState } from "react";
import { Button, Layer, Box, Heading } from "grommet";

export function Dialog() {
  const [open, setOpen] = useState(false);

  return (
    <>
      <Button label="Open" onClick={() => setOpen(true)} />
      {open && (
        <Layer
          onEsc={() => setOpen(false)}
          onClickOutside={() => setOpen(false)}
        >
          <Box pad="medium" gap="small">
            <Heading level={3} margin="none">
              Confirm
            </Heading>
            <Button label="Close" onClick={() => setOpen(false)} />
          </Box>
        </Layer>
      )}
    </>
  );
}
```

## 35: What does modal mean on a Layer?

`modal` defaults to `true`, which means the layer blocks interaction with the page behind it and draws a backdrop. Grommet also moves focus into the layer and returns it to the trigger when the layer closes. Set `modal={false}` for a non-modal layer, such as a side panel where the user should still reach the page.

## 36: What is Notification?

`Notification` shows a short message with a title, a message and a status color. It is meant to be shown for feedback such as a saved change or an error, and you can place it in a `Layer` or a `Toolbar`. The component renders a close button, and its label is set through the `messages.notification.close` entry of the Grommet `messages` prop.

## 37: What is Tip and when should you use it?

`Tip` shows a small text balloon next to its child when the user hovers or focuses it. Use it for short hints, such as what an icon-only button does. Keep tips short, because they are hidden until the user triggers them. Do not put essential instructions only inside a tip, since some users cannot hover.

## 38: What is Spinner used for?

`Spinner` is an animated indicator that shows a process is running and the page is waiting. You can set its size and color with props that follow the same pattern as the other components. Give the surrounding region an accessible label so screen reader users know what is loading. Use `Skeleton` when you want a placeholder that matches the shape of the content.

## 39: What is Meter and what does it show?

`Meter` displays a numeric value as a bar, circle, semicircle or pie chart. You set the current `value` and the `max`, and the component draws the proportion. Use `type` to choose the shape, and use the `size` prop to scale it. Meter is a good fit for progress and usage figures in dashboards.

## 40: What is Stack and what is it used for?

`Stack` places its children on top of each other in the same space. It is useful for overlaying a badge on an avatar or placing text over an image. Set `anchor` to control where the children align within the stack. Keep stacks simple, because overlapping content can be hard to read and to tab through.

## 41: What is the Table component in Grommet?

`Table` renders a native HTML table with Grommet styles. Compose it from `TableHeader`, `TableBody`, `TableFooter` and `TableRow`, and use `TableCell` for each cell. Use `Table` when you have a static set of rows and do not need sorting or selection. For larger or interactive data sets, use `DataTable` instead.

```tsx
import { Table, TableBody, TableCell, TableHeader, TableRow } from "grommet";

<Table>
  <TableHeader>
    <TableRow>
      <TableCell>Name</TableCell>
      <TableCell>Role</TableCell>
    </TableRow>
  </TableHeader>
  <TableBody>
    <TableRow>
      <TableCell>Ada</TableCell>
      <TableCell>Engineer</TableCell>
    </TableRow>
  </TableBody>
</Table>;
```

## 42: How is DataTable different from Table?

`DataTable` takes an array of data and a list of column definitions, then renders the rows itself. It adds sorting, pagination, row selection, column resizing, pinned headers and row details. `Table` is only the markup, so you write each row by hand. Choose `DataTable` when the rows come from an array and the user needs to interact with them.

## 43: What is Pagination and how does it work?

`Pagination` renders page controls for a list of items. You pass the total number of items with `numberItems`, the current `page` and the page size with `step`. The `onChange` handler is called when the user moves to another page. The component draws the page controls and an optional summary, and it does not fetch data, so your code must load the matching items.

## 44: What is Menu?

`Menu` shows a list of actions or options that opens from a trigger. You pass an `items` array where each item has a `label` and an `onClick` handler. `Menu` closes after an item is chosen and moves focus back to the trigger. Use it for actions such as "Edit" or "Delete" that belong to one row or one object.

```tsx
import { Menu } from "grommet";

<Menu
  label="Actions"
  items={[
    { label: "Edit", onClick: () => console.log("edit") },
    { label: "Delete", onClick: () => console.log("delete") },
  ]}
/>;
```

## 45: What is DropButton?

`DropButton` is a button that opens a `Drop`, which is a floating panel anchored to the button. The content of the panel is set with the `dropContent` prop. The panel closes when the user clicks outside it or presses Escape. Use it for small popovers such as a filter picker or a color chooser.

```tsx
import { DropButton, Box, Text } from "grommet";

<DropButton
  label="Options"
  dropContent={
    <Box pad="medium">
      <Text>Drop content</Text>
    </Box>
  }
/>;
```

## 46: What is Tag and how is it used?

`Tag` shows a short label, often used for a selected filter or category. Set the `name` for the text and `value` for the value shown. Tags can be removed by the user when you pass an `onRemove` handler, which shows a close control. Use tags to show active filters so that the user can see and clear them.

## 47: What is Avatar?

`Avatar` displays a round image or a short text fallback that identifies a user or an account. Pass `src` for an image. Set `size` to choose a small, medium or large avatar. Always set an accessible label on an avatar that stands for a person.

## 48: What is Image and how is it different from a plain img tag?

`Image` renders an `img` element with theme-aware helpers, such as `fit` for object-fit behavior and `alt` for the text alternative. It lets you pass Box layout props, so the image can sit in a sized region. Always provide `alt` text, and use an empty string for decorative images. A plain `img` tag works too, but `Image` lines up with the other Grommet props.

## 49: What is the Markdown component?

`Markdown` renders a Markdown string as HTML using Grommet's typography and component styles. It is a convenient way to show content from a CMS or a user document. Grommet uses the `markdown-to-jsx` library internally, which is one of its dependencies. Do not pass untrusted Markdown without checking it, because rendering it means the content becomes part of your page.

## 50: What is SkipLink and why is it useful?

`SkipLink` renders a link that lets keyboard users skip past repeated navigation and jump straight to the main content. It appears when it receives focus and targets a `SkipLinkTarget` placed on the main region. `SkipLinks` groups several skip links together. Place the skip link as the first focusable element on the page.

```tsx
import { SkipLinks, SkipLink, SkipLinkTarget, Main } from "grommet";

<>
  <SkipLinks>
    <SkipLink id="main-content" label="Skip to main content" />
  </SkipLinks>
  <Main>
    <SkipLinkTarget id="main-content" label="Main content" />
    {/* page content */}
  </Main>
</>;
```

# Moderate Questions (51-100)

## 51: How do you customize the theme with the theme prop?

Create a theme object that has only the keys you want to change, and pass it to the `theme` prop of `Grommet`. Colors live under `global.colors`, spacing under `global.edgeSize`, and component styles under keys such as `button` or `formField`. Grommet merges your object into the base theme at render time, so untouched values keep their defaults.

```tsx
import { Grommet } from "grommet";

const theme = {
  global: {
    colors: {
      brand: "#0F6CBD",
    },
  },
};

export function App({ children }: { children: React.ReactNode }) {
  return <Grommet theme={theme}>{children}</Grommet>;
}
```

## 52: How does Grommet combine your theme with the base theme?

On each render where the `theme` prop changes, Grommet calls `deepMerge(base, themeProp)` inside a `useMemo`. The merge goes deeper into nested objects, so `{ global: { colors: { brand } } }` replaces only the brand color and keeps the other colors. Grommet then adds its own computed fields, such as `dark` and `baseBackground`, to the merged result. Your input object is not changed.

## 53: What is deepMerge and where do you import it?

`deepMerge` is a utility that returns a new object by merging one or more source objects into a target, recursively for plain objects. Arrays and non-object values are replaced, not merged. You import it from `grommet/utils`, and Grommet uses the same function internally. It is useful when you build a theme from a shared base and need a small set of overrides.

```ts
import { deepMerge } from "grommet/utils";
import { base } from "grommet/themes";

const brandTheme = deepMerge(base, {
  global: { colors: { brand: "#7D4CDB" } },
});
```

## 54: How do you style one component with the theme's extend property?

Each component reads an `extend` value from its entry in the theme. The value can be a CSS string, a styled-components `css` result, or a function that receives the props and the theme. Use `extend` to add styles that the built-in props cannot express. Keep these overrides small, because they apply to every instance of the component.

```tsx
import { css } from "styled-components";
import { Grommet } from "grommet";
import { grommet } from "grommet/themes";

const theme = {
  ...grommet,
  button: {
    ...grommet.button,
    extend: css`
      letter-spacing: 0.02em;
    `,
  },
};

export function App({ children }: { children: React.ReactNode }) {
  return <Grommet theme={theme}>{children}</Grommet>;
}
```

## 55: How do you read the theme inside your own component?

Use `React.useContext(ThemeContext)`, where `ThemeContext` is exported from `grommet`. It gives you the merged theme object that the nearest `Grommet` provides. Use `grommet`'s `ThemeContext.Extend` when you need to change the theme for a subtree, such as one panel that uses a different brand color. Reading theme values through context keeps your component in step with the app theme.

```tsx
import { useContext } from "react";
import { ThemeContext } from "grommet";

export function ColorSwatch() {
  const theme = useContext(ThemeContext) as {
    global: { colors: { brand: string } };
  };

  return (
    <Box width="48px" height="48px" background={theme.global.colors.brand} />
  );
}
```

## 56: How do you build a dark mode toggle with themeMode?

Keep the mode in state and pass it to `themeMode` on `Grommet`. Grommet also computes `theme.dark` from the background color, so the theme stays consistent if you set a custom background. Use `'auto'` to start from the operating system setting and let the user override it. Store the chosen value in `localStorage` or a cookie if you want it to survive a reload.

```tsx
import { useState } from "react";
import { Grommet, Button } from "grommet";
import { grommet } from "grommet/themes";

export function App({ children }: { children: React.ReactNode }) {
  const [mode, setMode] = useState<"light" | "dark">("light");

  return (
    <Grommet theme={grommet} themeMode={mode}>
      <Button
        label={mode === "light" ? "Dark mode" : "Light mode"}
        onClick={() => setMode(mode === "light" ? "dark" : "light")}
      />
      {children}
    </Grommet>
  );
}
```

## 57: How do you create a theme from a base spacing value with generate?

The `generate` function takes a base spacing number and an optional scale, and it returns a full theme with edge sizes, sizes and breakpoints built from that spacing. The `base` theme is `generate(24)`. Use `generate` when you want the spacing scale to be larger or smaller than the default while keeping the same structure. Pass the returned object to the `theme` prop, and add color or font overrides with `deepMerge` if needed.

```ts
import { generate } from "grommet/themes";

const compactTheme = generate(16);
```

## 58: What is ResponsiveContext and how do you use it?

`ResponsiveContext` holds the current size category of the app, which is `'small'`, `'medium'` or `'large'`. The `Grommet` component sets it from the document width and updates it on window resize. Read it with `useContext` to render a different layout for each size. Use it when the layout needs to change structure, not only spacing.

```tsx
import { useContext } from "react";
import { ResponsiveContext, Box, Text } from "grommet";

export function Shell() {
  const size = useContext(ResponsiveContext);

  return (
    <Box direction={size === "small" ? "column" : "row"} gap="medium">
      <Text>Sidebar</Text>
      <Text>Content</Text>
    </Box>
  );
}
```

## 59: What are the breakpoints in the theme and how are they used?

The theme's `global.breakpoints` object defines the cut-off widths for `small`, `medium` and `large`. The `small` breakpoint has a `value` of 768 pixels, and `medium` has a value of 1536 pixels, with `large` covering everything wider. Each breakpoint can also override sizes such as `edgeSize` and `size`. Grommet picks the current breakpoint from the document width, and `ResponsiveContext` exposes the result.

## 60: How do you use the responsive prop on Box?

Layout components such as Box and Grid accept a `responsive` prop. Grid defaults it to `true`, which lets the component pick up the breakpoint-specific sizes from the theme. Set `responsive={false}` when a fixed spacing is required, for example in a component that must look the same at every width. The value `'container'` on Box is also accepted, which ties the sizing to the parent container rather than the window.

## 61: How do you build a responsive Grid?

`Grid` accepts a `columns` prop, and each entry can be a size name such as `'small'`, `'medium'` or `'1/3'`. Pass an array to define a fixed set of tracks, or use the `count` and `size` object form to fill the row with repeated columns. Combine the grid with `ResponsiveContext` when the number of columns should change with the screen size.

```tsx
import { Grid, Box, Text } from "grommet";

<Grid columns={{ count: "fill", size: "small" }} gap="medium">
  <Box pad="medium" background="light-2">
    <Text>One</Text>
  </Box>
  <Box pad="medium" background="light-2">
    <Text>Two</Text>
  </Box>
  <Box pad="medium" background="light-2">
    <Text>Three</Text>
  </Box>
</Grid>;
```

## 62: How do you set a userAgent for device-based rendering?

The `userAgent` prop on `Grommet` tells Grommet which device class to use for the first render, before the browser has measured the window. Grommet maps the device to the `deviceBreakpoints` in the theme, with `phone` mapped to `small`, `tablet` to `medium` and `computer` to `large`. On the server, you pass the request's user agent string. On the client, Grommet switches to the measured size after mount.

```tsx
import { Grommet } from "grommet";
import { grommet } from "grommet/themes";

export function App({
  userAgent,
  children,
}: {
  userAgent?: string;
  children: React.ReactNode;
}) {
  return (
    <Grommet theme={grommet} userAgent={userAgent}>
      {children}
    </Grommet>
  );
}
```

## 63: How do you choose between a modal Layer and a non-modal overlay?

A `Layer` is modal by default, so it adds a backdrop, traps focus and blocks the page behind it. For a non-modal overlay, such as a help panel that the user can work beside, set `modal={false}`. Use `position` to place it, for example `position="right"` for a side panel or `position="center"` for a dialog. Use `animation` to choose the entrance style, or set it to `'none'` for no motion.

```tsx
<Layer position="right" modal={false} onEsc={() => setOpen(false)}>
  <Box pad="medium" width="medium">
    Help content
  </Box>
</Layer>
```

## 64: How do you close a Layer on Escape and on outside click?

Pass `onEsc` and `onClickOutside` to `Layer` and update your open state inside each handler. The `onEsc` handler is called when the user presses Escape while focus is inside the layer. The `onClickOutside` handler runs when the user clicks the backdrop. Both handlers belong to the component that owns the open state, so keep the state there.

```tsx
<Layer onEsc={() => setOpen(false)} onClickOutside={() => setOpen(false)}>
  <Box pad="medium">Press Escape or click outside to close</Box>
</Layer>
```

## 65: What is containerTarget and when do you change it?

`containerTarget` is the DOM element where Grommet portals render Layer, Drop and other overlay content. It defaults to `document.body`. Change it when your app runs inside a shadow DOM, an iframe or a container with its own styles, so the overlay content stays inside that boundary. Pass an element reference, and Grommet provides it through `ContainerTargetContext`.

```tsx
import { useState } from "react";
import { Grommet } from "grommet";

export function WidgetRoot({ children }: { children: React.ReactNode }) {
  const [host, setHost] = useState<HTMLElement | null>(null);

  return (
    <div ref={setHost}>
      {host && <Grommet containerTarget={host}>{children}</Grommet>}
    </div>
  );
}
```

## 66: How do you add validation rules to a FormField?

Give `FormField` a `validate` prop with one or more rule objects. Each rule has a `regexp` and a `message`, and the `status` can be `'error'` or `'info'`. The `Form` runs the rules when the field value changes, when the field loses focus, or on submit, depending on the `validate` prop on `Form`. Use this for simple format checks such as a password strength check.

```tsx
import { Form, FormField, TextInput, Button } from "grommet";

<Form onSubmit={({ value }) => console.log(value)}>
  <FormField
    name="password"
    label="Password"
    validate={[
      { regexp: /[A-Z]/, message: "Add an uppercase letter", status: "error" },
      { regexp: /[0-9]/, message: "Add a number", status: "error" },
    ]}
  >
    <TextInput name="password" type="password" />
  </FormField>
  <Button type="submit" primary label="Save" />
</Form>;
```

## 67: How do you write a custom validation function for FormField?

A `validate` entry can also be a function. The function receives the current value of the field and returns a string to show as an error, or `undefined` when the value is valid. You can mix regular expression rules and functions in one array. Keep the functions pure, so they can run on every change without side effects.

```tsx
<FormField
  name="phone"
  label="Phone"
  validate={[
    { regexp: /^[0-9]*$/, message: "Numbers only" },
    (value: string | undefined) =>
      value && value.length > 10 ? "Use at most 10 digits" : undefined,
  ]}
>
  <TextInput name="phone" />
</FormField>
```

## 68: How do you show errors that come from the server?

Pass an `errors` object to `Form`, with keys that match the field names. Grommet displays each message next to its field. Set the server errors after a failed submit, and clear them when the user edits the value again. This keeps server-side rules visible in the same place as client-side rules.

```tsx
import { useState } from "react";
import { Form, FormField, TextInput, Button } from "grommet";

export function SignUp() {
  const [errors, setErrors] = useState<Record<string, string>>({});

  return (
    <Form
      errors={errors}
      onSubmit={async ({ value }) => {
        const response = await fetch("/api/signup", {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          body: JSON.stringify(value),
        });
        if (!response.ok) {
          setErrors({ email: "This email is already registered" });
        }
      }}
    >
      <FormField name="email" label="Email" error={errors.email}>
        <TextInput name="email" />
      </FormField>
      <Button type="submit" primary label="Sign up" />
    </Form>
  );
}
```

## 69: What does validateOn do on FormField, and how does it differ from validate on Form?

The `validate` prop on `Form` sets the default moment for validation for every field: `'blur'`, `'submit'` or `'change'`. The `validateOn` prop on a `FormField` overrides that choice for that one field. Use it when most fields should wait until blur, but a single field such as a search box should check on each keystroke. The rules themselves stay the same.

```tsx
<Form validate="blur">
  <FormField name="email" label="Email" validateOn="change">
    <TextInput name="email" />
  </FormField>
</Form>
```

## 70: How do you reset a Form?

`Form` renders a native `form` element, so a `Button` with `type="reset"` clears the form when clicked. Grommet calls your `onReset` handler as part of the reset, which is the place to clear any state that you keep outside the form. If you control the form with `value`, set the state back to its empty values in that handler so the controlled value matches what the user sees.

```tsx
import { useState } from "react";
import { Form, FormField, TextInput, Button } from "grommet";

export function NoteForm() {
  const [value, setValue] = useState({ title: "" });

  return (
    <Form
      value={value}
      onChange={(next) => setValue(next)}
      onReset={() => setValue({ title: "" })}
    >
      <FormField name="title" label="Title">
        <TextInput name="title" />
      </FormField>
      <Button type="reset" label="Clear" />
    </Form>
  );
}
```

## 71: How do you build a DataTable inside a Data component?

`Data` takes the rows as `data` and describes the fields in `properties`. Setting `toolbar` turns on the toolbar area above the table, and you place children such as `DataSearch`, `DataFilters` and `DataSummary` inside it. The `DataTable` child reads the rows from the `Data` context, so you pass only its `columns`. This setup keeps search, filters and the table in sync.

```tsx
import { Data, DataSearch, DataSummary, DataTable, Toolbar } from "grommet";

const people = [
  { name: "Ada", role: "Engineer" },
  { name: "Grace", role: "Admiral" },
];

<Data
  data={people}
  properties={{ name: { label: "Name" }, role: { label: "Role" } }}
  toolbar
>
  <Toolbar>
    <DataSearch />
  </Toolbar>
  <DataSummary />
  <DataTable
    columns={[{ property: "name", primary: true }, { property: "role" }]}
  />
</Data>;
```

## 72: How do you turn on sorting in DataTable?

Set `sortable` on the `DataTable`, or set `sortable` on individual column objects, so that only some columns can be sorted. The user clicks a header to sort, and Grommet calls `onSort` with the new property and direction. Pass the current `sort` prop to make the sort controlled. Without `sort`, DataTable keeps the sort state inside the component.

```tsx
import { useState } from "react";
import { DataTable, type ColumnConfig } from "grommet";

type Row = { name: string; score: number };

const columns: ColumnConfig<Row>[] = [
  { property: "name", header: "Name", primary: true, sortable: true },
  { property: "score", header: "Score", align: "end", sortable: true },
];

export function Scores({ rows }: { rows: Row[] }) {
  const [sort, setSort] = useState<{
    property: string;
    direction: "asc" | "desc";
  }>({
    property: "name",
    direction: "asc",
  });

  return (
    <DataTable columns={columns} data={rows} sort={sort} onSort={setSort} />
  );
}
```

## 73: How do you sort and filter on the server with DataTable?

Set `external: true` on the sort object, and DataTable will not sort the array itself. Pass the server-sorted rows as `data` and call your own request whenever `onSort` runs. Do the same for search by listening to `onSearch` and fetching the matching rows. This is the right approach for large tables that the browser should not hold in full.

```tsx
const [sort, setSort] = useState<{
  property: string;
  direction: "asc" | "desc";
  external: boolean;
}>({
  property: "created",
  direction: "desc",
  external: true,
});

<DataTable
  columns={columns}
  data={rows}
  sort={sort}
  onSort={(next) => {
    setSort({ ...next, external: true });
    refetch(next);
  }}
/>;
```

## 74: How do you paginate a DataTable?

Set `paginate` to `true` on `DataTable` and set `step` to the number of rows per page. Grommet draws the page controls below the table and only renders the rows for the current page. For a data set that loads in parts, use `onMore` with `step` to show more rows as the user scrolls, as in the infinite example in the Grommet stories.

```tsx
<DataTable columns={columns} data={people} paginate step={10} />
```

## 75: How do you add row selection to a DataTable?

Set `primaryKey` to the property that uniquely identifies a row, then pass the selected keys in `select`. The `onSelect` handler receives the new array of keys and the datum that changed. Set `allowSelectAll` to show a select-all control in the header. Keep the selection in state so that your page can act on the chosen rows.

```tsx
import { useState } from "react";
import { DataTable } from "grommet";

export function Selectable({ rows }: { rows: { id: string; name: string }[] }) {
  const [selected, setSelected] = useState<(string | number)[]>([]);

  return (
    <DataTable
      primaryKey="id"
      columns={[{ property: "name", primary: true }]}
      data={rows}
      select={selected}
      onSelect={(nextSelect) => setSelected(nextSelect)}
      allowSelectAll
    />
  );
}
```

## 76: How do you customize DataTable cells with render, align and aggregate?

Each column object in `columns` can have a `render` function that receives the row datum and returns the cell content. Use `align` to set horizontal alignment, and `units` to add a suffix such as "kg" to numbers. Set `aggregate` to `'sum'`, `'avg'`, `'min'` or `'max'` and `footer: { aggregate: true }` to show a total in the footer. These options keep formatting logic in the column definition, not in the row data.

```tsx
import { DataTable, Box, Text } from "grommet";

type Order = { id: string; total: number; status: "paid" | "open" };

const columns = [
  { property: "id", header: "Order", primary: true },
  {
    property: "total",
    header: "Total",
    align: "end" as const,
    aggregate: "sum" as const,
    footer: { aggregate: true },
    render: (datum: Order) => <Text>{`$${datum.total.toFixed(2)}`}</Text>,
  },
  {
    property: "status",
    header: "Status",
    render: (datum: Order) => (
      <Box
        background={datum.status === "paid" ? "status-ok" : "status-warning"}
        pad="xsmall"
        round="xsmall"
      >
        <Text>{datum.status}</Text>
      </Box>
    ),
  },
];

<DataTable columns={columns} data={orders} />;
```

## 77: What do DataSearch and DataFilters do inside a Data component?

`DataSearch` renders a search field that filters the rows of the surrounding `Data` by the properties marked as searchable. `DataFilters` renders a filter panel built from the `filter` settings in `properties`, such as a set of options for a status column. Both read and write the same view, so the table updates when the user types or picks a filter. Use `drop` on `DataFilters` to show the filters in a dropdown rather than a side panel, and use `updateOn="submit"` to apply the search only when the user presses Enter.

## 78: How do you save the state of a Data view?

`Data` accepts `view` and `onView`. The view object includes the search text, the sort, the page, the step and the visible columns. Store the view in your own state, or in the URL or `localStorage`, and pass it back as `view` on the next render. This way a user who sorted a table and then reloads the page sees the same table.

```tsx
import { useState } from "react";
import { Data, DataTable, View } from "grommet";

export function Saved({ rows }: { rows: object[] }) {
  const [view, setView] = useState<View>(() => {
    const raw = localStorage.getItem("people-view");
    return raw ? JSON.parse(raw) : { search: "" };
  });

  return (
    <Data
      data={rows}
      view={view}
      onView={(next) => {
        setView(next);
        localStorage.setItem("people-view", JSON.stringify(next));
      }}
      toolbar
    >
      <DataTable columns={[{ property: "name", primary: true }]} />
    </Data>
  );
}
```

## 79: How do you localize Grommet's built-in text with messages?

The `messages` prop on `Grommet` takes an object with a nested `messages` key, which holds the text for each component. Grommet merges your strings over its English defaults, so you only translate the keys you need. You can also pass a `format` function to produce text for plurals or to use an external translation library. The English defaults live in the package's `languages/default.json` file.

```tsx
import { Grommet, Button } from "grommet";
import { grommet } from "grommet/themes";

const messages = {
  messages: {
    form: {
      required: "Este campo es obligatorio",
      invalid: "Valor no válido",
    },
    dataSearch: {
      label: "Buscar",
    },
  },
};

export function App({ children }: { children: React.ReactNode }) {
  return (
    <Grommet theme={grommet} messages={messages}>
      {children}
    </Grommet>
  );
}
```

## 80: How do you show a Notification to the user?

Render `Notification` where you want the message to appear, or use its `toast` option to show a floating message at a screen position. Set `status` to a value such as `'normal'`, `'critical'`, `'warning'` or `'info'` to choose the color, and set `title` and `message`. Handle `onClose` to remove the notification from your state, and provide `actions` when the user needs a follow-up step.

```tsx
import { useState } from "react";
import { Notification } from "grommet";

export function SaveStatus() {
  const [visible, setVisible] = useState(true);

  if (!visible) return null;

  return (
    <Notification
      toast
      status="normal"
      title="Saved"
      message="Your changes are stored."
      onClose={() => setVisible(false)}
    />
  );
}
```

## 81: How do you use Grommet in a Next.js App Router project?

Grommet uses React context and hooks, so the `Grommet` provider must run in a client component. Create a small file that starts with `'use client'`, renders `Grommet` with your theme, and wraps the `children` prop. Import that wrapper in `app/layout.tsx`, which can remain a server component. Styled-components also needs a style registry for server rendering, so follow the registry pattern from the styled-components docs for App Router.

```tsx
// app/providers.tsx
"use client";

import { Grommet } from "grommet";
import { grommet } from "grommet/themes";

export function Providers({ children }: { children: React.ReactNode }) {
  return (
    <Grommet theme={grommet} full="min">
      {children}
    </Grommet>
  );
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

## 82: How do you set up Grommet with the Next.js Pages Router?

Wrap the page component in `_app.tsx` with `Grommet`. The Pages Router renders on the server and then hydrates in the browser, so keep the theme and `themeMode` values the same on both sides. Do not read `window` or `localStorage` during the first render, because that causes a hydration mismatch. Use an effect to load any client-only preference after mount.

```tsx
// pages/_app.tsx
import type { AppProps } from "next/app";
import { Grommet } from "grommet";
import { grommet } from "grommet/themes";

export default function App({ Component, pageProps }: AppProps) {
  return (
    <Grommet theme={grommet} full="min">
      <Component {...pageProps} />
    </Grommet>
  );
}
```

## 83: How do you test a Grommet form with React Testing Library?

Wrap the component under test in `Grommet`, so the theme and context exist, then use the same queries a user would use. Find inputs by their label text, type into them with `userEvent`, and submit the form with a button query. Grommet renders Layer content into `document.body`, so query with `screen` rather than the container returned by `render`. Use `waitFor` for validation messages that appear after a blur or submit. Assert on the text that your own `validate` rule returns, since that is the message the user sees.

```tsx
import { render, screen, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { Grommet } from "grommet";
import { grommet } from "grommet/themes";
import { SignUp } from "./SignUp";

test("shows a validation error for an empty email", async () => {
  render(
    <Grommet theme={grommet}>
      <SignUp />
    </Grommet>,
  );

  await userEvent.click(screen.getByRole("button", { name: "Sign up" }));

  await waitFor(() => {
    expect(screen.getByText("Enter an email")).toBeInTheDocument();
  });
});
```

## 84: Why should tests wrap Grommet components in a Grommet provider?

Many components read the theme, the message catalog and the responsive size from context. Without a `Grommet` provider, a component may read undefined theme values and throw, or render styles that differ from production. A small test helper that wraps the UI in `Grommet` keeps all tests consistent. Put that helper in one file and import it wherever you render Grommet components.

```tsx
// test-utils.tsx
import { ReactElement } from "react";
import { render, RenderOptions } from "@testing-library/react";
import { Grommet } from "grommet";
import { grommet } from "grommet/themes";

export function renderWithGrommet(ui: ReactElement, options?: RenderOptions) {
  return render(<Grommet theme={grommet}>{ui}</Grommet>, options);
}
```

## 85: How do you test a Layer that opens and closes?

Render a parent that opens the Layer with a button, click the button, and then assert on the text inside the layer with `screen`. Close the layer with the Escape key using `userEvent.keyboard('{Escape}')`, since `onEsc` is wired to the layer. Assert that the content is gone with `waitFor` or `queryByText` returning `null`. Layer's portal content is outside the test container, so use `screen` for every assertion.

```tsx
test("closes the dialog on Escape", async () => {
  renderWithGrommet(<Dialog />);

  await userEvent.click(screen.getByRole("button", { name: "Open" }));
  expect(screen.getByText("Confirm")).toBeInTheDocument();

  await userEvent.keyboard("{Escape}");
  await waitFor(() => {
    expect(screen.queryByText("Confirm")).not.toBeInTheDocument();
  });
});
```

## 86: What is RoutedAnchor and when do you use it?

`RoutedAnchor` renders an anchor for in-app navigation, and it takes a `path` prop rather than `href`. The `method` prop chooses whether the navigation pushes a new history entry or replaces the current one. Grommet's source describes this component as using the react-router link, so use it in apps that already use react-router. Use a plain `Anchor` with `href` for external links.

```tsx
import { RoutedAnchor } from "grommet";

<RoutedAnchor path="/settings" label="Settings" />;
<RoutedAnchor path="/login" method="replace" label="Sign in" />;
```

## 87: What is RoutedButton and how is it different from RoutedAnchor?

`RoutedButton` is a `Button` that navigates to a `path` when clicked. It has the same `path` and `method` props as `RoutedAnchor`. Use it when the navigation is a primary action, such as "Create project", and the element should look like a button. Use `RoutedAnchor` for links in running text or navigation lists.

```tsx
import { RoutedButton } from "grommet";

<RoutedButton primary label="Create project" path="/projects/new" />;
```

## 88: What is the Wizard component?

`Wizard` guides the user through a series of steps. Each step has an `id`, a `title`, a `render` function and an optional `validate` function. The `validate` function can return `true`, a string message, or an object with an `error` key, and the wizard blocks the next step until validation passes. Use `Wizard` for onboarding or checkout flows where each step depends on the last.

```tsx
import { Wizard, WizardStep } from "grommet";

const steps: WizardStep<{ name: string }>[] = [
  {
    id: "name",
    title: "Your name",
    render: () => <div>Name step</div>,
    validate: (value) => (value.name ? true : "Enter a name"),
  },
  {
    id: "review",
    title: "Review",
    render: () => <div>Review step</div>,
  },
];
```

## 89: How is Stepper different from Wizard?

`Stepper` only shows the progress through a list of steps, and it does not render the step content or control navigation. You pass `steps`, the `currentStep` id and an optional `direction`. Each step can have a `status` of `pending`, `completed`, `error` or `disabled`. Use `Stepper` to show progress above content that you render yourself, and use `Wizard` when the library should also manage the steps.

```tsx
import { Stepper } from "grommet";

<Stepper
  currentStep="payment"
  steps={[
    { id: "cart", title: "Cart", status: "completed" },
    { id: "payment", title: "Payment" },
    { id: "confirm", title: "Confirm", status: "disabled" },
  ]}
/>;
```

## 90: How do you use Toolbar?

`Toolbar` is a horizontal bar that groups actions and controls such as search, filters and buttons. Place it above a `DataTable` or at the top of a page section, and put the items you want to group as its children. Use a `Box` with `flex` as a spacer to push later items to the right.

```tsx
import { Toolbar, Button, Box } from "grommet";
import { Add } from "grommet-icons";

<Toolbar>
  <Box flex />
  <Button primary icon={<Add />} label="New" />
</Toolbar>;
```

## 91: How do you build a Carousel?

`Carousel` shows one child at a time from a list of children, and it supports arrow and selector controls. Set `controls` to `'arrows'`, `'selectors'` or `true`. Use `activeChild` with `onChild` to control the visible slide from your state, and `play` to advance the slides automatically. Give the carousel an `a11yTitle` so screen readers know what it shows.

```tsx
import { useState } from "react";
import { Carousel, Box, Heading } from "grommet";

export function Highlights() {
  const [active, setActive] = useState(0);

  return (
    <Carousel
      a11yTitle="Highlights"
      activeChild={active}
      onChild={(index: number) => setActive(index)}
      controls="selectors"
      fill
    >
      <Box pad="large">
        <Heading level={3}>First</Heading>
      </Box>
      <Box pad="large">
        <Heading level={3}>Second</Heading>
      </Box>
    </Carousel>
  );
}
```

## 92: How do you use DateInput with a Calendar?

`DateInput` is a text field with a calendar that opens from a button. The `format` prop sets the text format, such as `'mm/dd/yyyy'`, and `value` and `onChange` control the selected date string. You pass calendar options through `calendarProps`, and drop options through `dropProps`. Use `DateInput` when the user should type a date or pick one from the calendar.

```tsx
import { useState } from "react";
import { DateInput } from "grommet";

export function StartDate() {
  const [date, setDate] = useState<string>();

  return (
    <DateInput
      format="mm/dd/yyyy"
      value={date}
      onChange={({ value }) => setDate(value as string)}
    />
  );
}
```

## 93: How does InfiniteScroll load more items?

`InfiniteScroll` renders a list of `items` and calls `onMore` when the user scrolls near the end. The `show` prop sets how many items are visible, and `step` sets how many more are added each time. Use `replace` when you want the list to swap in the new page instead of appending it. Your code must load the next items in `onMore`, because the component only manages the visible count.

```tsx
import { useState } from "react";
import { InfiniteScroll, Text } from "grommet";

const all = Array.from({ length: 200 }, (_, i) => `Item ${i + 1}`);

export function Feed() {
  const [count, setCount] = useState(20);

  return (
    <InfiniteScroll
      items={all.slice(0, count)}
      step={20}
      onMore={() => setCount((c) => Math.min(c + 20, all.length))}
    >
      {(item: string) => <Text key={item}>{item}</Text>}
    </InfiniteScroll>
  );
}
```

## 94: How do you build a page layout with Sidebar and Page components?

Use `Page` as the outer container, then place `Sidebar` beside `PageContent`. `Sidebar` accepts `header` and `footer` props for fixed areas at its top and bottom, and its children form the body. Put a `Nav` inside the body for the links. Let the content region grow with the `flex` prop. On small screens, move the sidebar into a `Layer` that opens from a button, using `ResponsiveContext` to pick the layout.

```tsx
import {
  Page,
  PageContent,
  Sidebar,
  Nav,
  Header,
  Main,
  Heading,
  Anchor,
} from "grommet";

<Page>
  <Sidebar header={<Heading level={4}>Acme</Heading>}>
    <Nav>
      <Anchor href="/">Home</Anchor>
      <Anchor href="/reports">Reports</Anchor>
    </Nav>
  </Sidebar>
  <PageContent>
    <Header pad="medium">Dashboard</Header>
    <Main pad="medium">Content</Main>
  </PageContent>
</Page>;
```

## 95: What is the Keyboard component for?

`Keyboard` attaches key handlers to its children without you writing `addEventListener` calls. Use props such as `onEnter`, `onEsc`, `onUp` and `onDown` to respond to specific keys. The `target` prop chooses whether the listener is on the component or on the whole document. Use it for shortcuts that should work anywhere on the page, such as opening a search with a key.

```tsx
import { Keyboard, Box } from "grommet";

<Keyboard target="document" onEsc={() => closePanel()}>
  <Box>Press Escape to close this panel</Box>
</Keyboard>;
```

## 96: How do you position a Drop next to an element?

`Drop` is a floating panel that renders in a portal next to a `target` element. Pass the element as `target`, a `align` object such as `{ top: 'bottom', left: 'left' }`, and the content as children. Set `onClickOutside` and `onEsc` to close it. `DropButton` is built on the same floating panel, so reach for `Drop` directly only when you need your own trigger.

```tsx
import { useRef, useState } from "react";
import { Button, Drop, Box, Text } from "grommet";

export function Tooltipish() {
  const ref = useRef<HTMLButtonElement & HTMLAnchorElement>(null);
  const [open, setOpen] = useState(false);

  return (
    <>
      <Button ref={ref} label="Info" onClick={() => setOpen(!open)} />
      {open && ref.current && (
        <Drop
          target={ref.current}
          align={{ top: "bottom", left: "left" }}
          onClickOutside={() => setOpen(false)}
        >
          <Box pad="small">
            <Text>Details</Text>
          </Box>
        </Drop>
      )}
    </>
  );
}
```

## 97: What does the options prop on Grommet configure?

The `options` prop sets global behavior for Grommet components. The typed keys include `legacyColorIsDark`, `box.cssGap`, `layer.singleId`, `drop.checkContainingBlock` and `button.childrenPlain`. Each one changes how a specific component behaves, so read the release notes before turning one on. Keep the `options` object stable, because Grommet reads it through context.

```tsx
import { Grommet } from "grommet";
import { grommet } from "grommet/themes";

const options = {
  box: { cssGap: true },
};

export function App({ children }: { children: React.ReactNode }) {
  return (
    <Grommet theme={grommet} options={options}>
      {children}
    </Grommet>
  );
}
```

## 98: How do you support right-to-left languages?

Pass `dir="rtl"` to the `Grommet` component. Grommet stores the direction in the theme, and layout components flip their start and end sides for you. Set the `dir` attribute on the document's `html` element as well, so that native controls and the browser's text handling agree with the layout. Use `start` and `end` alignment values instead of `left` and `right` in your own props, so the layout still works in both directions.

```tsx
<Grommet theme={grommet} dir="rtl">
  {children}
</Grommet>
```

## 99: How do you style Anchor links with the theme?

Anchors read their colors and hover styles from the `anchor` entry of the theme, so change them there instead of writing CSS for each link. Set `color` on a single link when only that one should differ. Use the `extend` value in the theme to add styles across all anchors. Keep link text meaningful, because a screen reader lists links by their text.

```tsx
import { Grommet, Anchor } from "grommet";
import { grommet } from "grommet/themes";

const theme = {
  ...grommet,
  anchor: {
    ...grommet.anchor,
    color: { dark: "#8DB7FF", light: "#0F6CBD" },
  },
};

<Grommet theme={theme}>
  <Anchor href="/docs" label="Read the docs" />
</Grommet>;
```

## 100: How do you announce a message to screen reader users?

Grommet provides `AnnounceContext`, which holds a function with the signature `(message, mode, timeout)`. The `mode` can be `'off'`, `'polite'` or `'assertive'`, and the `timeout` sets how long the message stays in the live region. Use it for results that appear without a page change, such as "3 items deleted". Use `'polite'` for most messages, and reserve `'assertive'` for errors that need immediate attention.

```tsx
import { useContext } from "react";
import { AnnounceContext, Button } from "grommet";

export function DeleteButton({ onDelete }: { onDelete: () => void }) {
  const announce = useContext(AnnounceContext);

  return (
    <Button
      label="Delete"
      onClick={() => {
        onDelete();
        announce("Item deleted", "polite", 3000);
      }}
    />
  );
}
```

# Advanced Questions (101-150)

## 101: Why does the identity of the theme object matter to Grommet?

`Grommet` computes the merged theme inside `useMemo`, with `themeProp` in the dependency list. If you pass a new object on every render, the memo recomputes, a new theme object reaches every styled component, and the styles regenerate. This is slow for large trees and can make the whole app re-render on each parent update. Keep the theme in a module-level constant or memoize it when it depends on state.

```tsx
import { useMemo, useState } from "react";
import { Grommet } from "grommet";
import { grommet } from "grommet/themes";

export function App({
  accent,
  children,
}: {
  accent: string;
  children: React.ReactNode;
}) {
  const theme = useMemo(
    () => ({
      ...grommet,
      global: {
        ...grommet.global,
        colors: { ...grommet.global?.colors, brand: accent },
      },
    }),
    [accent],
  );

  return <Grommet theme={theme}>{children}</Grommet>;
}
```

## 102: Where should you define a static theme object?

Define a static theme at module scope, outside the component. A value created inside the render function is a new object on every render, so it defeats the `useMemo` check described in the previous answer. Module-level objects also make the theme easy to import into tests and Storybook. Freeze the object with `deepFreeze` from `grommet/utils` if you want to catch accidental mutation.

```ts
// theme.ts
import { deepMerge } from "grommet/utils";
import { grommet } from "grommet/themes";

export const appTheme = deepMerge(grommet, {
  global: { colors: { brand: "#0F6CBD" } },
});
```

## 103: What does the cssVars prop do and when would you use it?

`cssVars` on `Grommet` writes each string color in `global.colors` to a CSS custom property on the root element, named `--<color-name>`. The rule is applied in `StyledGrommet`, and object colors with `light` and `dark` keys are skipped. Use it when plain CSS outside Grommet, such as a third-party widget or a Tailwind class, needs the same palette. Remember that a custom property holds one value, so mode-specific colors still come from the theme.

```tsx
import { Grommet } from "grommet";
import { grommet } from "grommet/themes";

export function App({ children }: { children: React.ReactNode }) {
  return (
    <Grommet theme={grommet} cssVars>
      <div style={{ color: "var(--brand)" }}>{children}</div>
    </Grommet>
  );
}
```

## 104: What is legacyColorIsDark and why does it exist?

`options.legacyColorIsDark` restores the color heuristic that Grommet used before its WCAG-based contrast work. Grommet stores the flag in the theme under a private Symbol key, and the color helpers read it when they choose a foreground color for a background. The new heuristic picks text colors that meet WCAG contrast requirements, while the legacy one may pick colors that fail them. Turn it on only to keep the old appearance during a migration, and plan to remove it.

```tsx
<Grommet theme={grommet} options={{ legacyColorIsDark: true }}>
  {children}
</Grommet>
```

## 105: How does Grommet decide whether the theme is dark?

Grommet first checks the `themeMode` prop, then the theme's `defaultMode`. In `'auto'` mode it also checks `matchMedia` for the dark color scheme. After that, it normalizes the base background color and calls `backgroundIsDark` on it, and that result overwrites `theme.dark`. This means a light theme with a dark `background` prop still produces `dark: true`, which is what keeps the text readable.

## 106: How do light and dark color objects work with normalizeColor?

A color can be a string or an object with `light` and `dark` keys. The `normalizeColor` helper looks up a theme color name first, then picks the object key that matches the current mode, which is read from `theme.dark`. Passing a third `dark` argument overrides that choice. Components use this helper for every color prop, so you can define a color once and let each mode pick its value.

```ts
import { normalizeColor } from "grommet/utils";
import { grommet } from "grommet/themes";

const surface = normalizeColor({ light: "#FFFFFF", dark: "#1B1B1B" }, grommet);
```

## 107: What does the cssGap option change on Box?

`Box` has two ways to space its children. By default it applies margins to the children. When `cssGap` is set on the component, or `options.box.cssGap` is set globally, Box uses the CSS `gap` property on the container instead. The object form of `gap`, such as `gap={{ row: 'small', column: 'medium' }}`, always uses CSS gap. The CSS approach avoids edge margins on the first and last child and works well with wrapping layouts.

```tsx
import { Grommet, Box } from "grommet";
import { grommet } from "grommet/themes";

<Grommet theme={grommet} options={{ box: { cssGap: true } }}>
  <Box direction="row" wrap gap="small">
    <Box>One</Box>
    <Box>Two</Box>
  </Box>
</Grommet>;
```

## 108: How do Grommet's styles get generated, and what does that cost at runtime?

Grommet components are styled-components. Each one builds CSS from its props and the theme, and styled-components inserts the rules into the document head, reusing a class name when the output matches. Costs grow with the number of distinct prop combinations and the number of theme objects, not just with the number of DOM nodes. Keep the theme stable and reuse prop values, so the class cache stays small.

## 109: What goes wrong if two copies of styled-components are installed?

Each copy of styled-components keeps its own module state, including the theme context it uses to pass the theme down. If your app loads one copy and a dependency loads another, a component can end up reading a theme that the other copy never provided. The symptom is usually missing colors, unstyled components or an error about a missing theme value. Fix it by deduplicating the package with your package manager and checking that `npm ls styled-components` shows one version.

```bash
npm ls styled-components
npm dedupe
```

## 110: How do you move a Grommet app from styled-components v5 to v6?

Grommet 2.60.0 accepts both `^5.1.0` and `^6.0.0` as peer dependencies, so the upgrade is about your own code and the libraries around Grommet. Upgrade styled-components, remove the direct imports of deprecated helpers, and check the Next.js or server rendering setup, because the style registry API changed. Run the test suite and check the rendered colors in both light and dark modes, since style output is where differences show up first.

```bash
npm install styled-components@^6 grommet@2.60.0
npm ls styled-components
```

## 111: Why does Grommet avoid passing unknown props to DOM elements?

Grommet's styled wrappers pass `shouldForwardProp` to styled-components, using `@emotion/is-prop-valid`. Only props that are valid HTML attributes reach the DOM, so props such as `pad` or `elevation` do not show up as unknown attributes and trigger React warnings. Custom props that you add to a Grommet component are therefore not forwarded unless they are valid attributes. If you need a custom attribute, use a `data-` prefix, which passes the filter.

## 112: What is @emotion/is-prop-valid used for in Grommet?

It is a small helper that checks whether a string is a known React or HTML attribute name. Grommet uses it inside `utils/styles.js` as the `shouldForwardProp` filter for its styled components, which keeps the DOM clean. Because it is a dependency of `grommet` itself, you do not need to install it. It is a common pattern in styled-components libraries, and you can copy the same idea into your own components.

## 113: How does Layer manage focus and stacking?

`Layer` renders into the `containerTarget` through a portal, so it sits in a separate DOM branch and is not clipped by its parent's overflow. When a modal layer opens, it moves focus inside and records the element that had focus before. When the layer closes, Grommet restores focus to that element if the layer was modal, or if focus was inside a non-modal layer when it closed. Layers stack in the order they open, so the most recent one is on top.

## 114: What is RootsContext and how does it relate to focus trapping?

`Grommet` creates a `RootsContext` with a `roots` ref that holds the root element and any open focus containers. Components built on `FocusedContainer`, such as `Layer` and `Drop` when `trapFocus` is on, add themselves to this list while they are open. A focus listener then checks the list so only the topmost container keeps focus, which stops a dialog and a popover from fighting over the keyboard. You rarely use this context directly, but it explains why every overlay needs a `Grommet` ancestor.

## 115: How does Data share state with its child components?

`Data` provides a `DataContext` with the rows, the properties, the current view and the functions that change them. Children such as `DataTable`, `DataSearch`, `DataFilters` and `DataSummary` read from that context, which is why they need no `data` prop of their own. Any change to the view goes through a single update path, so the table, the search and the summary stay consistent. A form-based variant, `DataForm`, uses its own context for editing a record.

## 116: What should you check before using DataTable with a large data set?

The DataTable props that the typings expose focus on paging, external sorting and infinite loading through `paginate`, `step`, `onMore` and `sort.external`. The typings do not list a virtualization option, so do not assume that thousands of rendered rows will stay fast. Load the rows the user will see, sort and filter on the server with `external`, and keep the number of visible rows small. Measure the page with the browser profiler before you choose an approach.

## 117: What does buildState do inside DataTable?

`buildState.js` contains helpers that turn the raw rows, the sort and the filters into the rows that DataTable renders. Its `filterAndSortData` function applies filters and the search text, then sorts the result, and the helper functions read values through `datumValue`, which supports nested property paths. Knowing this helps when a sort looks wrong: the comparison uses the value returned for the property, not the raw object. Keep the data shape consistent across rows, because mixed types sort in unexpected ways.

## 118: How does groupBy work in DataTable?

`groupBy` takes an object with a `property` that names the field to group on, plus optional `expand` and `expandable` lists of group keys. It also accepts `expandLabel`, a `select` map of group states, and `onExpand` and `onSelect` handlers. DataTable builds the groups from the rows and renders a header row for each group that can be expanded. Use it for a table such as orders grouped by customer, where the group rows are summaries.

```tsx
import { DataTable } from "grommet";

<DataTable
  columns={[
    { property: "customer", primary: true },
    { property: "total", align: "end" },
  ]}
  data={orders}
  groupBy={{ property: "customer" }}
/>;
```

## 119: How do rowDetails expand and collapse rows?

`rowDetails` takes a `render` function that returns the content for an expanded row. The `expand` array holds the primary keys of the rows that are open, and `onExpand` receives the new key array and the datum that changed. Pass `primaryKey` to DataTable so the keys are stable across sorts and filters. Keep `expand` in state when other parts of the page need to know which rows are open.

```tsx
import { useState } from "react";
import { DataTable, Text } from "grommet";

export function Orders({
  rows,
}: {
  rows: { id: string; item: string; notes: string }[];
}) {
  const [expanded, setExpanded] = useState<(string | number)[]>([]);

  return (
    <DataTable
      primaryKey="id"
      columns={[{ property: "item", primary: true }]}
      data={rows}
      rowDetails={{
        render: (row: { notes: string }) => <Text>{row.notes}</Text>,
        expand: expanded,
        onExpand: (keys: (string | number)[]) => setExpanded(keys),
      }}
    />
  );
}
```

## 120: How do you reduce unnecessary re-renders around DataTable?

DataTable re-renders when its props change identity, so pass stable references where you can. Memoize the `columns` array with `useMemo`, define the `render` functions at module level, and keep `data` in state that changes only when the source changes. Avoid creating new `sort` or `select` objects on every render, since they trigger the same work. Profile before and after the change, because the gain depends on the size of the table.

```tsx
const columns = [{ property: "name", primary: true }, { property: "role" }];

export function Team({
  members,
}: {
  members: { name: string; role: string }[];
}) {
  return <DataTable columns={columns} data={members} primaryKey="name" />;
}
```

## 121: How do you keep the bundle small when you import Grommet?

Import named exports, such as `import { Box, Button } from 'grommet'`, and let your bundler tree-shake them. The `grommet` package sets `module` to `es6/index.js`, and its `sideEffects` field lists only the theme context file, so unused components can be dropped. Avoid importing from `grommet/es6` or deep paths unless you have a reason. Run a bundle analyzer after each change, since a single default import from a barrel file can still pull in more code than you expect.

## 122: How do you keep grommet-icons small?

Import each icon by name from `grommet-icons`, and the package sets `sideEffects` to `false`, so unused icons can be removed. `grommet-icons` also ships an `es6` build that bundlers prefer. Avoid building a list of icons from strings, because that forces the bundler to keep all of them. For a small app, import only the handful of icons the UI uses.

```tsx
import { Edit, Trash } from "grommet-icons";
```

## 123: How does server rendering choose the initial responsive size?

On the server there is no window, so `Grommet` uses the `userAgent` prop, when you pass one, to map the device to `deviceBreakpoints`. The mapping is `phone` to `small`, `tablet` to `medium` and `computer` to `large`. If no user agent is passed, the code falls back to the theme's tablet breakpoint, which is `medium`. The server and the client must choose the same first size, or the markup will not match during hydration.

## 124: How do you avoid hydration mismatches caused by responsive layouts?

Pass the same `userAgent` to `Grommet` on the server and in the client's first render, so both sides agree on the starting size. Read the measured size only after mount, since Grommet already does that in an effect and then updates the context. Avoid branching on `window.innerWidth` during render, which differs between the server and the browser. If a layout must differ, render the layout only after mount, using a flag set in `useEffect`.

```tsx
import { useEffect, useState } from "react";

export function Mounted({ children }: { children: React.ReactNode }) {
  const [mounted, setMounted] = useState(false);

  useEffect(() => setMounted(true), []);

  return mounted ? <>{children}</> : null;
}
```

## 125: How does Grommet track the responsive size after the first render?

`Grommet` adds a `resize` listener on the window inside `useEffect`, and on each event it reads the width of `document.body`, falling back to `window.innerWidth`. It passes that width to `getBreakpoint` with the theme's breakpoints, and stores the result in state. The listener is removed on unmount, and the effect depends on `theme`, so a new theme also recalculates the size. Components read this value through `ResponsiveContext`.

## 126: How do pluralized messages work with messages.format?

`Grommet` accepts a `messages.format` function that runs before the default catalog lookup. If your function returns a string, Grommet uses it, and if it returns `undefined`, Grommet falls back to its own format. Some built-in keys come in pairs, such as `dataSummary.items` and `dataSummary.itemsSingle`, so the text can follow the count. The `id` argument is the hierarchical key, and `values` holds the tokens to fill in. Use this hook to plug in an external i18n library for the messages that need plural rules.

```tsx
import { Grommet } from "grommet";
import { grommet } from "grommet/themes";

const messages = {
  format: ({
    id,
    messages: catalog,
    values,
  }: {
    id: string;
    messages: any;
    values?: any;
  }) => {
    if (id === "dataSummary.items" && values?.count !== undefined) {
      return values.count === 1 ? "1 item" : `${values.count} items`;
    }
    return undefined;
  },
};

<Grommet theme={grommet} messages={messages}>
  {children}
</Grommet>;
```

## 127: What does onAnalytics do on Grommet?

`onAnalytics` is a prop on `Grommet` that receives events from components that report usage, such as a button click or a form submission. Grommet provides this through `AnalyticsProvider`, so any component below the root can emit an event. Use it to send events to your own analytics tool, and keep the handler free of blocking work. Check the component docs for the exact event shape before you rely on a field.

```tsx
<Grommet
  theme={grommet}
  onAnalytics={(event) => {
    navigator.sendBeacon("/api/analytics", JSON.stringify(event));
  }}
>
  {children}
</Grommet>
```

## 128: How do you write a custom component that follows the Grommet theme?

Use `ThemeContext` in your component or build it from Grommet primitives such as `Box` and `Text`, which already read the theme. For values that Grommet does not expose as props, read the theme with `useContext` and use its colors and sizes. Avoid hard-coded hex colors, because they break in dark mode and when the brand changes. Put theme-based styles in one place so the rest of the app can reuse them.

```tsx
import { useContext } from "react";
import styled from "styled-components";
import { ThemeContext } from "grommet";

const Badge = styled.span<{ $color: string }>`
  padding: 2px 8px;
  border-radius: 999px;
  background: ${(props) => props.$color};
`;

export function StatusBadge({ label }: { label: string }) {
  const theme = useContext(ThemeContext) as {
    global: { colors: { brand: string } };
  };

  return <Badge $color={theme.global.colors.brand}>{label}</Badge>;
}
```

## 129: How do you write an extend function that uses props and the theme?

An `extend` function receives props that include `theme`, and it returns CSS as a string or a styled-components `css` value. Use it when the style depends on a prop, such as a size or a state. Read values from `theme.global` rather than hard-coded numbers. Keep the function small, because it runs whenever the component's props change.

```ts
import { css } from "styled-components";

export const buttonExtend = ({
  theme,
}: {
  theme: { global: { edgeSize: Record<string, string> } };
}) => css`
  letter-spacing: 0.02em;
  padding-inline: ${theme.global.edgeSize.small};
`;
```

## 130: Why does ContainerTargetContext matter in nested portals?

`ContainerTargetContext` gives every portal the same target element, set by the `containerTarget` prop on `Grommet`. A component nested inside a `Layer` still portals into that target rather than into its parent layer. If an app renders a second `Grommet` tree inside a widget, the inner tree should set its own `containerTarget`, so its overlays land in the widget and not in `document.body`. Mismatched targets are a common cause of overlays hidden behind other content.

## 131: How do you make a Layer fully accessible?

Give the layer a heading and use `a11yTitle` or `aria-labelledby` on its container so screen readers announce the purpose. Keep the default `modal` behavior, which traps focus and restores it on close. Close the layer on Escape, and make sure the close button is reachable by keyboard and has a clear label. Test the flow with a keyboard only and with a screen reader, because automated checks cannot confirm that the focus order makes sense.

```tsx
import { Layer, Box, Heading, Button } from "grommet";

<Layer onEsc={onClose} onClickOutside={onClose}>
  <Box pad="medium" gap="small" aria-labelledby="delete-title" role="dialog">
    <Heading id="delete-title" level={3} margin="none">
      Delete project?
    </Heading>
    <Button label="Cancel" onClick={onClose} />
  </Box>
</Layer>;
```

## 132: How do SkipLinks work with the page structure?

`SkipLinks` contains one or more `SkipLink` items, and each one points at a `SkipLinkTarget` by its `id`. The link appears when it receives keyboard focus, so sighted keyboard users see it and mouse users do not. Place the `SkipLinks` element before the header, and put the target at the start of the main region. Skip links help people who use a keyboard or a screen reader to move past repeated navigation.

## 133: What should you check for accessibility in DataTable?

Give the table an `a11yTitle` or a caption, so screen readers can name it. Set column headers with clear text, and make sure sortable headers announce their direction, which Grommet's messages support. Check that row selection has a label for the checkbox and that actions in each row are buttons with an accessible name. Test with keyboard navigation through the table, because the focus order follows the DOM.

```tsx
<DataTable
  a11yTitle="Team members"
  columns={[
    { property: "name", header: "Name", primary: true, sortable: true },
    { property: "role", header: "Role" },
  ]}
  data={members}
  sortable
/>
```

## 134: How does Grommet approach color contrast for accessibility?

Grommet's color helpers now choose foreground text colors that meet WCAG contrast requirements for the background they draw on. The `legacyColorIsDark` option keeps the older heuristic, which may choose colors that fail the contrast checks. Your own brand colors still need checking, because Grommet cannot guarantee contrast for colors you choose. Run an automated contrast checker on the theme's brand and status colors in both light and dark modes.

## 135: How do you make an icon-only Button accessible?

Give the button an `a11yTitle` so that the name is read by screen readers, and keep the icon decorative. Grommet icons are hidden from assistive technology by default, so the button's `a11yTitle` becomes its accessible name. Add a `tip` or visible text when the purpose is not obvious to sighted users. Do not rely on the icon's color alone to show a state.

```tsx
import { Button } from "grommet";
import { Trash } from "grommet-icons";

<Button icon={<Trash />} a11yTitle="Delete project" onClick={onDelete} />;
```

## 136: When does Form call onValidate, and what does it receive?

`onValidate` runs after validation completes, and it receives an object with `errors`, `infos`, `valid` and an optional `submitting` flag. It runs for the moment set by the form's `validate` prop, so a `'blur'` setting runs it when a field loses focus. Use it to enable a submit button only when the form is valid, or to log results. Do not use it to change the values, because the form is the owner of its state.

```tsx
import { useState } from "react";
import { Form, FormField, TextInput, Button } from "grommet";

export function Enabled() {
  const [valid, setValid] = useState(false);

  return (
    <Form
      validate="change"
      onValidate={(result) => setValid(result.valid)}
      onSubmit={() => console.log("ok")}
    >
      <FormField name="name" label="Name" required>
        <TextInput name="name" />
      </FormField>
      <Button type="submit" primary label="Save" disabled={!valid} />
    </Form>
  );
}
```

## 137: How do you build a multi-step form with Wizard and Form together?

Use a `Wizard` for the step order and navigation, and put a `Form` inside each step's `render` function. Keep the form values in the wizard's value object, so that moving between steps keeps the data. Put each step's rules in the step's `validate` function, which blocks the next step until it passes. Submit the combined value once, on the last step.

```tsx
const steps: WizardStep<{ name: string; email: string }>[] = [
  {
    id: "account",
    title: "Account",
    render: (step, api) => (
      <Form value={api.formValue} onChange={api.setFormValue}>
        <FormField name="name" label="Name">
          <TextInput name="name" />
        </FormField>
      </Form>
    ),
    validate: (value) => (value.name ? true : "Enter your name"),
  },
];
```

## 138: How do you add custom breakpoints to a theme?

Add keys to `global.breakpoints` in your theme, with a `value` in pixels for each size that has an upper limit. Grommet sorts the breakpoints by value and picks the first one that the width fits, so the last one has no limit. Each breakpoint can also override its own `edgeSize`, `size` and `borderSize`.

```ts
import { deepMerge } from "grommet/utils";
import { grommet } from "grommet/themes";

export const theme = deepMerge(grommet, {
  global: {
    breakpoints: {
      small: { value: 600 },
      medium: { value: 1100 },
      large: {},
    },
  },
});
```

## 139: What are the trade-offs of theme-driven styling compared with plain CSS?

Theme-driven styling keeps colors, spacing and typography in one object, so a rebrand is a change in one file and components stay consistent. The cost is runtime style generation, a dependency on styled-components, and a larger initial bundle than a pure CSS approach. Plain CSS is faster to load and easier for a designer to read, but it drifts over time unless you add tokens. Choose the theme approach when many teams share the components, and choose CSS when the page is mostly static.

## 140: How do you migrate from Grommet v1 to v2?

Grommet v1 and v2 have different component APIs and different theme shapes, so the change is a rewrite of the UI layer rather than a version bump. Start by installing v2 next to v1 and porting one page at a time, using the v2 components and theme. Check each prop you use against the v2 type definitions, because many names changed. Keep the v1 documentation for reference, since v2 code does not work with v1 themes or imports.

## 141: How do you build a design system on top of Grommet?

Create wrapper components that set the props your organization wants, such as a `PrimaryButton` that always sets `primary` and a fixed `size`. Keep the theme in one module, and export both the theme and the wrappers from a package. Expose only the props your team needs, so wrappers do not drift from the base components. Version the package, and test the wrappers against the Grommet version you pin.

```tsx
import { Button, ButtonExtendedProps } from "grommet";

export function PrimaryButton(props: ButtonExtendedProps) {
  return <Button primary {...props} />;
}
```

## 142: When should you use Data and when should you write your own state?

`Data` suits a list of records that the user searches, filters, sorts and pages through in the same screen. It gives you the toolbar, the view state and the connection between search and table. Write your own state when the list comes from a complex server query, when you need a custom sort that Data does not cover, or when the screen has little interaction. Keep the choice in mind when the team grows, because a shared `Data` pattern is easier to maintain.

## 143: How do Drop and Layer behave in a container with a transform or overflow?

A `Drop` or `Layer` renders through a portal into `containerTarget`, so it escapes `overflow: hidden` on its parent. A parent with a `transform` or `filter` creates a new containing block, which can shift the position a `Drop` computes. The `options.drop.checkContainingBlock` option tells Grommet to account for that containing block when it places the panel. Enable it when a `Drop` appears in the wrong place inside an animated or transformed container.

```tsx
<Grommet theme={grommet} options={{ drop: { checkContainingBlock: true } }}>
  {children}
</Grommet>
```

## 144: How do you handle tabs whose content must load only when selected?

`Tabs` renders the content of each `Tab` as its children, so it is simple to lazy-load inside the tab. Use `activeIndex` and `onActive` to know which tab is open, and load the data for that tab in an effect. Keep the loaded data in state, so switching back to a tab does not reload it. Give each panel a loading state with `Spinner`, so the user sees progress.

```tsx
import { useEffect, useState } from "react";
import { Tabs, Tab, Spinner, Box, Text } from "grommet";

export function Account({ userId }: { userId: string }) {
  const [active, setActive] = useState(0);
  const [activity, setActivity] = useState<string[] | null>(null);

  useEffect(() => {
    if (active === 1 && activity === null) {
      fetch(`/api/users/${userId}/activity`)
        .then((r) => r.json())
        .then(setActivity);
    }
  }, [active, activity, userId]);

  return (
    <Tabs activeIndex={active} onActive={setActive}>
      <Tab title="Profile">
        <Box pad="medium">
          <Text>Profile</Text>
        </Box>
      </Tab>
      <Tab title="Activity">
        <Box pad="medium">
          {activity ? <Text>{activity.length} events</Text> : <Spinner />}
        </Box>
      </Tab>
    </Tabs>
  );
}
```

## 145: How do you add a global default for many components?

The `defaultProps` export from `grommet` holds the base theme as `defaultProps.theme`, and `extendDefaultTheme` takes a theme object and extends that default. The typings show it as a function that returns nothing, so it is a startup-time call rather than a per-render one. For normal apps, the `theme` prop on `Grommet` is the right place, because it is scoped to one tree and easy to test. Reach for `extendDefaultTheme` only when you have a reason to change the shared default.

```ts
import { extendDefaultTheme } from "grommet";

extendDefaultTheme({
  global: { colors: { brand: "#0F6CBD" } },
} as any);
```

## 146: How do you close a custom popover on Escape with Keyboard and Drop?

Wrap the popover content in `Keyboard` with `onEsc` set to a close function, or set `onEsc` directly on `Drop`. The handler runs while focus is inside the popover, so also return focus to the trigger after closing. Use `trapFocus` when the popover is a dialog, and set `onClickOutside` for mouse users. Test the close path with keyboard only, since a missed focus return is easy to overlook.

```tsx
<Drop
  target={triggerRef.current!}
  onEsc={() => {
    setOpen(false);
    triggerRef.current?.focus();
  }}
  onClickOutside={() => setOpen(false)}
  trapFocus
>
  <Box pad="medium">Content</Box>
</Drop>
```

## 147: How do you upgrade Grommet across minor versions safely?

Read the release notes for each minor version between your current version and the target, and check the peer dependency ranges for React and styled-components. Upgrade `grommet` and `grommet-icons` together, since icon and component releases are tied. Run the full test suite and a visual comparison of key pages in light and dark modes. Pin the exact version in your lockfile and review the diff in the theme file, since theme defaults can change.

```bash
npm install grommet@2.60.0 grommet-icons@^4.14.0
npm ls grommet grommet-icons styled-components
```

## 148: What are common hydration pitfalls with Grommet in Next.js?

The most common pitfall is using `window`, `document` or `localStorage` during the first render, which gives different markup on the server and in the browser. Another is the responsive size, which must start from the same value on both sides. A third is a `Layer` or `Drop` opened during the first render, because the portal target does not exist on the server. Move browser-only logic into effects, and render overlays only after mount.

```tsx
"use client";

import { useEffect, useState } from "react";
import { Layer, Box } from "grommet";

export function Banner() {
  const [ready, setReady] = useState(false);

  useEffect(() => setReady(true), []);

  if (!ready) return null;

  return (
    <Layer position="bottom" modal={false}>
      <Box pad="small">Cookies are used on this site.</Box>
    </Layer>
  );
}
```

## 149: Why might a theme value you set not appear in a component?

The most common cause is a key that the component never reads, such as a misspelled color name or a key placed in the wrong place in the theme tree. Another cause is a prop that overrides the theme, such as a `color` set directly on the component. A third is a second `Grommet` provider lower in the tree, which replaces the theme for its children. Print the value with `useContext(ThemeContext)`, then find the component's entry in the theme type definitions to confirm the path.

```tsx
import { useContext } from "react";
import { ThemeContext, type ThemeType } from "grommet";

export function ThemeDebug() {
  const theme = useContext(ThemeContext) as ThemeType;
  console.log(JSON.stringify(theme.global?.colors?.brand));
  return null;
}
```

## 150: How would you design a responsive analytics dashboard with Grommet?

Start with a `Page` and a `Header` for the title and filters, then put the summary tiles in a `Grid` whose `columns` change with `ResponsiveContext`. Show each metric in a `Card` with a `Meter` or a chart, and put the detailed table in a `Data` component with `DataTable`, `DataSearch` and `DataFilters`. Keep the view state in the URL, use server-side sorting and paging for large tables, and load each tile independently so that one slow request does not block the page. Test the layout at small, medium and large widths, and check the keyboard path through the filters and table.

```tsx
import { useContext } from "react";
import {
  Page,
  PageContent,
  Header,
  Grid,
  Card,
  CardBody,
  Heading,
  Text,
  ResponsiveContext,
} from "grommet";

export function Dashboard({
  totals,
}: {
  totals: { label: string; value: string }[];
}) {
  const size = useContext(ResponsiveContext);

  return (
    <Page>
      <PageContent>
        <Header pad="medium">
          <Heading level={2} margin="none">
            Overview
          </Heading>
        </Header>
        <Grid
          columns={size === "small" ? ["full"] : ["1/3", "1/3", "1/3"]}
          gap="medium"
          pad="medium"
        >
          {totals.map((total) => (
            <Card key={total.label} pad="medium">
              <CardBody>
                <Text>{total.label}</Text>
                <Heading level={3} margin="none">
                  {total.value}
                </Heading>
              </CardBody>
            </Card>
          ))}
        </Grid>
      </PageContent>
    </Page>
  );
}
```
