# Chakra UI Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about Chakra UI: 50 easy, 50 moderate and 50 advanced. The answers target Chakra UI v3 (the 3.x line of `@chakra-ui/react`), which replaced the v2 theme API with `createSystem`, moved many components to a compound pattern and added a CLI for copying snippets into your project. Where an older v2 API still shows up in real projects, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Chakra UI?](#1-what-is-chakra-ui)
- [2: How do you install Chakra UI v3 in a React project?](#2-how-do-you-install-chakra-ui-v3-in-a-react-project)
- [3: Why does Chakra UI v3 still need @emotion/react?](#3-why-does-chakra-ui-v3-still-need-emotionreact)
- [4: Why do you wrap the app in ChakraProvider, and what does its value prop take?](#4-why-do-you-wrap-the-app-in-chakraprovider-and-what-does-its-value-prop-take)
- [5: What is defaultSystem?](#5-what-is-defaultsystem)
- [6: What does the Box component do?](#6-what-does-the-box-component-do)
- [7: What is the difference between Flex and Stack?](#7-what-is-the-difference-between-flex-and-stack)
- [8: How do you center content in Chakra UI?](#8-how-do-you-center-content-in-chakra-ui)
- [9: What is the difference between Grid and SimpleGrid?](#9-what-is-the-difference-between-grid-and-simplegrid)
- [10: What are style props?](#10-what-are-style-props)
- [11: How do responsive style props work?](#11-how-do-responsive-style-props-work)
- [12: Which breakpoints does Chakra UI have by default?](#12-which-breakpoints-does-chakra-ui-have-by-default)
- [13: How do you set a text color with a theme token?](#13-how-do-you-set-a-text-color-with-a-theme-token)
- [14: What is colorPalette and how is it used?](#14-what-is-colorpalette-and-how-is-it-used)
- [15: How do you use the Heading and Text components?](#15-how-do-you-use-the-heading-and-text-components)
- [16: How do you create a basic button?](#16-how-do-you-create-a-basic-button)
- [17: Which variants does Button support in v3?](#17-which-variants-does-button-support-in-v3)
- [18: How do you show a loading state on a button?](#18-how-do-you-show-a-loading-state-on-a-button)
- [19: What is IconButton used for?](#19-what-is-iconbutton-used-for)
- [20: What is the Field component for?](#20-what-is-the-field-component-for)
- [21: How do you show a validation error on an input?](#21-how-do-you-show-a-validation-error-on-an-input)
- [22: How do you add a Checkbox in Chakra UI v3?](#22-how-do-you-add-a-checkbox-in-chakra-ui-v3)
- [23: How do you add a Switch in Chakra UI v3?](#23-how-do-you-add-a-switch-in-chakra-ui-v3)
- [24: What is Badge used for?](#24-what-is-badge-used-for)
- [25: How do you show an alert message?](#25-how-do-you-show-an-alert-message)
- [26: How do you display an avatar with a fallback?](#26-how-do-you-display-an-avatar-with-a-fallback)
- [27: How do you build a card?](#27-how-do-you-build-a-card)
- [28: How do you show a loading spinner?](#28-how-do-you-show-a-loading-spinner)
- [29: What is Skeleton used for?](#29-what-is-skeleton-used-for)
- [30: How do you add a link?](#30-how-do-you-add-a-link)
- [31: How do you render a list of items?](#31-how-do-you-render-a-list-of-items)
- [32: How do you show a tag with a close button?](#32-how-do-you-show-a-tag-with-a-close-button)
- [33: What replaces the Divider component?](#33-what-replaces-the-divider-component)
- [34: How do you build a table?](#34-how-do-you-build-a-table)
- [35: How do you display a statistic with a label and a value?](#35-how-do-you-display-a-statistic-with-a-label-and-a-value)
- [36: What is Kbd used for?](#36-what-is-kbd-used-for)
- [37: What is the Code component?](#37-what-is-the-code-component)
- [38: How do you open a dialog with Dialog.Root?](#38-how-do-you-open-a-dialog-with-dialogroot)
- [39: What changed between the v2 Modal and the v3 Dialog?](#39-what-changed-between-the-v2-modal-and-the-v3-dialog)
- [40: How do you control a Tabs component?](#40-how-do-you-control-a-tabs-component)
- [41: How do you build an accordion?](#41-how-do-you-build-an-accordion)
- [42: How do you build a dropdown menu?](#42-how-do-you-build-a-dropdown-menu)
- [43: How do you render a native select in v3?](#43-how-do-you-render-a-native-select-in-v3)
- [44: How do you use icons with Chakra UI?](#44-how-do-you-use-icons-with-chakra-ui)
- [45: How do you display an image?](#45-how-do-you-display-an-image)
- [46: How do you show or hide an element at a breakpoint?](#46-how-do-you-show-or-hide-an-element-at-a-breakpoint)
- [47: What is the css prop?](#47-what-is-the-css-prop)
- [48: How do you style hover and focus states?](#48-how-do-you-style-hover-and-focus-states)
- [49: How do you style an element differently in dark mode?](#49-how-do-you-style-an-element-differently-in-dark-mode)
- [50: How do you switch between light and dark mode?](#50-how-do-you-switch-between-light-and-dark-mode)

### Moderate Questions (51-100)

- [51: How do you create a custom system with createSystem?](#51-how-do-you-create-a-custom-system-with-createsystem)
- [52: What does defineConfig do?](#52-what-does-defineconfig-do)
- [53: How do you add brand colors as tokens?](#53-how-do-you-add-brand-colors-as-tokens)
- [54: What are semantic tokens and how do you set them for dark mode?](#54-what-are-semantic-tokens-and-how-do-you-set-them-for-dark-mode)
- [55: How do you change the default variant or size of a component?](#55-how-do-you-change-the-default-variant-or-size-of-a-component)
- [56: What is defineSlotRecipe and when do you need it?](#56-what-is-defineslotrecipe-and-when-do-you-need-it)
- [57: How do you set global styles?](#57-how-do-you-set-global-styles)
- [58: How do you turn off the CSS reset?](#58-how-do-you-turn-off-the-css-reset)
- [59: How do you define text styles and layer styles?](#59-how-do-you-define-text-styles-and-layer-styles)
- [60: How do you customize breakpoints?](#60-how-do-you-customize-breakpoints)
- [61: How do you migrate from extendTheme?](#61-how-do-you-migrate-from-extendtheme)
- [62: How do you run more than one brand theme in the same app?](#62-how-do-you-run-more-than-one-brand-theme-in-the-same-app)
- [63: How do you build a form with react-hook-form and Chakra UI?](#63-how-do-you-build-a-form-with-react-hook-form-and-chakra-ui)
- [64: How do you use Fieldset to group related inputs?](#64-how-do-you-use-fieldset-to-group-related-inputs)
- [65: How do you build a password input?](#65-how-do-you-build-a-password-input)
- [66: How do you use a number input?](#66-how-do-you-use-a-number-input)
- [67: How do you render a Select with a list of items?](#67-how-do-you-render-a-select-with-a-list-of-items)
- [68: How do you open a Drawer from the side of the screen?](#68-how-do-you-open-a-drawer-from-the-side-of-the-screen)
- [69: How do you show toast notifications?](#69-how-do-you-show-toast-notifications)
- [70: How do you show a tooltip?](#70-how-do-you-show-a-tooltip)
- [71: How do you put a tooltip on a disabled button?](#71-how-do-you-put-a-tooltip-on-a-disabled-button)
- [72: What is the difference between Popover and HoverCard?](#72-what-is-the-difference-between-popover-and-hovercard)
- [73: What does Portal do and when do you need it?](#73-what-does-portal-do-and-when-do-you-need-it)
- [74: How do you return a result from a Dialog to the caller?](#74-how-do-you-return-a-result-from-a-dialog-to-the-caller)
- [75: How do you change a layout's direction at different screen sizes?](#75-how-do-you-change-a-layouts-direction-at-different-screen-sizes)
- [76: What does useBreakpointValue do and when should you avoid it?](#76-what-does-usebreakpointvalue-do-and-when-should-you-avoid-it)
- [77: What does Container do?](#77-what-does-container-do)
- [78: How do you render a Chakra button as a router link?](#78-how-do-you-render-a-chakra-button-as-a-router-link)
- [79: How do you wrap a custom component so it accepts Chakra style props?](#79-how-do-you-wrap-a-custom-component-so-it-accepts-chakra-style-props)
- [80: What does lazyMount and unmountOnExit do on Tabs?](#80-what-does-lazymount-and-unmountonexit-do-on-tabs)
- [81: How do you animate a Dialog when it opens?](#81-how-do-you-animate-a-dialog-when-it-opens)
- [82: What is the _motionReduce condition used for?](#82-what-is-the-_motionreduce-condition-used-for)
- [83: How do you build a multi-step flow with Steps?](#83-how-do-you-build-a-multi-step-flow-with-steps)
- [84: How do you show progress with Progress and ProgressCircle?](#84-how-do-you-show-progress-with-progress-and-progresscircle)
- [85: How do you build breadcrumbs?](#85-how-do-you-build-breadcrumbs)
- [86: How do you test components that use Chakra UI?](#86-how-do-you-test-components-that-use-chakra-ui)
- [87: How do you use Chakra UI in a Next.js App Router project?](#87-how-do-you-use-chakra-ui-in-a-nextjs-app-router-project)
- [88: Why does color mode cause a hydration warning, and how do you fix it?](#88-why-does-color-mode-cause-a-hydration-warning-and-how-do-you-fix-it)
- [89: How do you use the Pagination component?](#89-how-do-you-use-the-pagination-component)
- [90: What is the difference between a gap and a margin for spacing?](#90-what-is-the-difference-between-a-gap-and-a-margin-for-spacing)
- [91: How do you keep a sortable table accessible?](#91-how-do-you-keep-a-sortable-table-accessible)
- [92: How do you make a Dialog that is not dismissed by clicking outside?](#92-how-do-you-make-a-dialog-that-is-not-dismissed-by-clicking-outside)
- [93: How do you link to an external site safely?](#93-how-do-you-link-to-an-external-site-safely)
- [94: How do you submit a form with a Chakra Button?](#94-how-do-you-submit-a-form-with-a-chakra-button)
- [95: How do you disable a button while a request is in progress?](#95-how-do-you-disable-a-button-while-a-request-is-in-progress)
- [96: How do you show a link-style action inside a paragraph?](#96-how-do-you-show-a-link-style-action-inside-a-paragraph)
- [97: How do you change the default color of an element without touching every usage?](#97-how-do-you-change-the-default-color-of-an-element-without-touching-every-usage)
- [98: How do you use the colorPalette prop with a semantic token?](#98-how-do-you-use-the-colorpalette-prop-with-a-semantic-token)
- [99: Which v2 props were renamed in v3?](#99-which-v2-props-were-renamed-in-v3)
- [100: How do you upgrade a v2 project with the codemod?](#100-how-do-you-upgrade-a-v2-project-with-the-codemod)

### Advanced Questions (101-150)

- [101: How is Chakra UI v3 built internally?](#101-how-is-chakra-ui-v3-built-internally)
- [102: How does a style prop turn into CSS?](#102-how-does-a-style-prop-turn-into-css)
- [103: What is the role of conditions in the v3 style engine?](#103-what-is-the-role-of-conditions-in-the-v3-style-engine)
- [104: How do recipes differ from the css prop for component styling?](#104-how-do-recipes-differ-from-the-css-prop-for-component-styling)
- [105: How does the precedence between the css prop and style props work?](#105-how-does-the-precedence-between-the-css-prop-and-style-props-work)
- [106: How do you keep bundle size small when using Chakra UI?](#106-how-do-you-keep-bundle-size-small-when-using-chakra-ui)
- [107: What are the main performance costs in a large Chakra UI page?](#107-what-are-the-main-performance-costs-in-a-large-chakra-ui-page)
- [108: How do you reduce re-renders when a dialog holds a large form?](#108-how-do-you-reduce-re-renders-when-a-dialog-holds-a-large-form)
- [109: How do you work with Portal and z-index conflicts?](#109-how-do-you-work-with-portal-and-z-index-conflicts)
- [110: How do you handle nested dialogs or a menu inside a dialog?](#110-how-do-you-handle-nested-dialogs-or-a-menu-inside-a-dialog)
- [111: How does focus management work in Dialog?](#111-how-does-focus-management-work-in-dialog)
- [112: How do you make a Chakra UI form accessible?](#112-how-do-you-make-a-chakra-ui-form-accessible)
- [113: How do the Chakra style props interact with prefers-reduced-motion?](#113-how-do-the-chakra-style-props-interact-with-prefers-reduced-motion)
- [114: How do you handle server-side rendering with Chakra UI?](#114-how-do-you-handle-server-side-rendering-with-chakra-ui)
- [115: Why can useBreakpointValue cause a layout flash on first render?](#115-why-can-usebreakpointvalue-cause-a-layout-flash-on-first-render)
- [116: How do you design a token architecture for a large product?](#116-how-do-you-design-a-token-architecture-for-a-large-product)
- [117: How would you share a Chakra UI design system across several apps?](#117-how-would-you-share-a-chakra-ui-design-system-across-several-apps)
- [118: How do you migrate a large v2 codebase safely?](#118-how-do-you-migrate-a-large-v2-codebase-safely)
- [119: How do you handle custom components that wrap a Chakra component and change their behavior?](#119-how-do-you-handle-custom-components-that-wrap-a-chakra-component-and-change-their-behavior)
- [120: What are the pitfalls of overriding a recipe's variant with the css prop?](#120-what-are-the-pitfalls-of-overriding-a-recipes-variant-with-the-css-prop)
- [121: How do you structure a multi-tenant app with different themes per customer?](#121-how-do-you-structure-a-multi-tenant-app-with-different-themes-per-customer)
- [122: How do you test visual changes to a Chakra UI theme?](#122-how-do-you-test-visual-changes-to-a-chakra-ui-theme)
- [123: How do you test keyboard behavior of a Dialog or Menu?](#123-how-do-you-test-keyboard-behavior-of-a-dialog-or-menu)
- [124: How do you handle very long lists inside a Select or Menu?](#124-how-do-you-handle-very-long-lists-inside-a-select-or-menu)
- [125: What should you check before using a snippet in a production project?](#125-what-should-you-check-before-using-a-snippet-in-a-production-project)
- [126: How do you build a reusable compound component on top of Chakra parts?](#126-how-do-you-build-a-reusable-compound-component-on-top-of-chakra-parts)
- [127: How do you add a custom slot recipe to an existing component?](#127-how-do-you-add-a-custom-slot-recipe-to-an-existing-component)
- [128: What happens if two places use different systems in one tree?](#128-what-happens-if-two-places-use-different-systems-in-one-tree)
- [129: How do you debug a style that doesn't apply?](#129-how-do-you-debug-a-style-that-doesnt-apply)
- [130: How do you handle CSS injection risks when style values come from user input?](#130-how-do-you-handle-css-injection-risks-when-style-values-come-from-user-input)
- [131: How do you secure links and images that come from user content?](#131-how-do-you-secure-links-and-images-that-come-from-user-content)
- [132: What is the Stack versus Flex trade-off for responsive design at scale?](#132-what-is-the-stack-versus-flex-trade-off-for-responsive-design-at-scale)
- [133: How would you build a settings page with dirty-state handling?](#133-how-would-you-build-a-settings-page-with-dirty-state-handling)
- [134: How would you build a data table with server-side sorting and pagination?](#134-how-would-you-build-a-data-table-with-server-side-sorting-and-pagination)
- [135: How do you choose between a Dialog and a separate page for a flow?](#135-how-do-you-choose-between-a-dialog-and-a-separate-page-for-a-flow)
- [136: How do you handle a Tooltip on a touch device?](#136-how-do-you-handle-a-tooltip-on-a-touch-device)
- [137: How do you build a command palette with Chakra UI?](#137-how-do-you-build-a-command-palette-with-chakra-ui)
- [138: What is the performance impact of many toasts?](#138-what-is-the-performance-impact-of-many-toasts)
- [139: How do you handle errors from a failed request in a Chakra UI form?](#139-how-do-you-handle-errors-from-a-failed-request-in-a-chakra-ui-form)
- [140: How do you make a dark mode that respects the system setting by default?](#140-how-do-you-make-a-dark-mode-that-respects-the-system-setting-by-default)
- [141: How do you write a custom hook that reads the current theme token?](#141-how-do-you-write-a-custom-hook-that-reads-the-current-theme-token)
- [142: How would you introduce Chakra UI into an existing app that uses another component library?](#142-how-would-you-introduce-chakra-ui-into-an-existing-app-that-uses-another-component-library)
- [143: How do you keep Chakra UI components accessible when they are used in a canvas or a chart?](#143-how-do-you-keep-chakra-ui-components-accessible-when-they-are-used-in-a-canvas-or-a-chart)
- [144: How do you prevent a flash of unstyled content with a theme loaded at runtime?](#144-how-do-you-prevent-a-flash-of-unstyled-content-with-a-theme-loaded-at-runtime)
- [145: What trade-offs come with building a custom component library on Chakra's recipes?](#145-what-trade-offs-come-with-building-a-custom-component-library-on-chakras-recipes)
- [146: How would you handle a theme change that must ship without a full redeploy?](#146-how-would-you-handle-a-theme-change-that-must-ship-without-a-full-redeploy)
- [147: How do you monitor Chakra UI in production?](#147-how-do-you-monitor-chakra-ui-in-production)
- [148: How do you review a pull request that changes a Chakra UI theme?](#148-how-do-you-review-a-pull-request-that-changes-a-chakra-ui-theme)
- [149: What is your approach when a Chakra UI upgrade changes a component's behavior?](#149-what-is-your-approach-when-a-chakra-ui-upgrade-changes-a-components-behavior)
- [150: How would you explain the difference between a snippet and a package dependency to a team?](#150-how-would-you-explain-the-difference-between-a-snippet-and-a-package-dependency-to-a-team)

---

# Easy Questions (1-50)

## 1: What is Chakra UI?

Chakra UI is a React component library for building user interfaces. It includes accessible components such as dialogs, menus, tabs and form fields, along with a style system based on props, so you often don't need separate CSS files. Its theme holds design tokens like colors, spacing and fonts, and components read those tokens. Version 3 rebuilt the library on top of Ark UI for component behavior.

## 2: How do you install Chakra UI v3 in a React project?

Install the `@chakra-ui/react` package together with its Emotion peer dependency.

```bash
npm i @chakra-ui/react @emotion/react
```

## 3: Why does Chakra UI v3 still need @emotion/react?

Chakra v3 uses Emotion for its runtime styling, so `@emotion/react` stays as a required dependency. The v3 migration guide says to remove `@emotion/styled` and `framer-motion` from an older project, but keep `@emotion/react`.

## 4: Why do you wrap the app in ChakraProvider, and what does its value prop take?

`ChakraProvider` passes the system object to every Chakra component below it. The system holds the tokens, recipes and conditions that the components use. In v3 you pass the system with the `value` prop. In v2 the prop was called `theme`.

```jsx
import { ChakraProvider, defaultSystem } from "@chakra-ui/react";

export function App({ children }) {
  return <ChakraProvider value={defaultSystem}>{children}</ChakraProvider>;
}
```

## 5: What is defaultSystem?

`defaultSystem` is a ready-made system that Chakra builds from `defaultConfig`. Use it when you don't need a custom theme. When you do need a custom theme, call `createSystem(defaultConfig, yourConfig)` and pass the result to `ChakraProvider`.

## 6: What does the Box component do?

`Box` is a general purpose element that accepts style props. It renders a `div` by default. You can change the element with the `as` prop, for example `<Box as="section">`, and the styles still apply.

```jsx
import { Box } from "@chakra-ui/react";

<Box as="section" p="4" bg="gray.100" borderRadius="md">
  Content
</Box>;
```

## 7: What is the difference between Flex and Stack?

`Flex` is a flexbox container. You control it with props such as `direction`, `align`, `justify` and `wrap`. `Stack` is also a flex container, but it is meant for spacing children in a row or column. Its default direction is a column, and you set the gap with the `gap` prop.

```jsx
<Stack gap="3">
  <Text>First</Text>
  <Text>Second</Text>
</Stack>

<Flex justify="space-between" align="center">
  <Text>Left</Text>
  <Button>Right</Button>
</Flex>
```

## 8: How do you center content in Chakra UI?

Use the `Center` component. It centers its children both horizontally and vertically. For a single element that should sit in the middle of a positioned parent, `AbsoluteCenter` is another option.

```jsx
import { Center, Spinner } from "@chakra-ui/react";

<Center h="200px">
  <Spinner />
</Center>;
```

## 9: What is the difference between Grid and SimpleGrid?

`Grid` exposes CSS grid props directly, such as `templateColumns`, `templateRows` and `gap`. `SimpleGrid` is a shortcut for the common case of equal columns. You set a `columns` count, or a `minChildWidth` value, and it lays out the children for you.

```jsx
<SimpleGrid columns={{ base: 1, md: 3 }} gap="4">
  <Box>One</Box>
  <Box>Two</Box>
  <Box>Three</Box>
</SimpleGrid>
```

## 10: What are style props?

Style props are props on Chakra components that map to CSS properties. For example, `p` sets padding, `mt` sets margin top, `bg` sets background, `color` sets text color and `fontSize` sets the font size. Chakra converts them into CSS for you, and it reads values from the theme tokens when the value matches a token name.

## 11: How do responsive style props work?

You pass an object whose keys are breakpoint names. Chakra applies each value from that breakpoint and up. Use `base` for the smallest screens.

```jsx
<Box w={{ base: "100%", md: "50%" }} fontSize={{ base: "sm", lg: "lg" }}>
  Responsive box
</Box>
```

## 12: Which breakpoints does Chakra UI have by default?

The default breakpoints are `base`, `sm`, `md`, `lg`, `xl` and `2xl`. `base` is the smallest size and applies everywhere. You can rename or change the pixel values in the `theme.breakpoints` part of your system config.

## 13: How do you set a text color with a theme token?

You pass a token name as a string. Palette tokens look like `blue.600`. Semantic tokens describe a purpose instead of a shade, for example `fg.muted` for secondary text. Semantic tokens switch automatically in dark mode if the theme defines them.

```jsx
<Text color="blue.600">Palette token</Text>
<Text color="fg.muted">Semantic token</Text>
```

## 14: What is colorPalette and how is it used?

`colorPalette` sets which color palette a component and its children use. It replaces the v2 `colorScheme` prop. Setting it on a parent gives every child the same palette, so you can theme a group of buttons with one prop.

```jsx
<Stack colorPalette="teal">
  <Button>Save</Button>
  <Button variant="outline">Cancel</Button>
</Stack>
```

## 15: How do you use the Heading and Text components?

`Heading` renders an `h1` to `h6` element by default, and the `size` prop sets the visual size without changing the semantic level. Use the `as` prop to pick the element separately from the look. `Text` renders a `p` and accepts text style props like `fontWeight` and `lineHeight`.

```jsx
<Heading as="h2" size="lg">Order summary</Heading>
<Text fontWeight="medium">Total: 42 USD</Text>
```

## 16: How do you create a basic button?

Import `Button` and pass its visual options as props. `variant` controls the look, `size` controls the dimensions and `colorPalette` sets the color.

```jsx
import { Button } from "@chakra-ui/react";

<Button colorPalette="blue" variant="solid" size="md">
  Save
</Button>;
```

## 17: Which variants does Button support in v3?

The v3 button variants are `solid` (the default), `subtle`, `surface`, `outline`, `ghost` and `plain`. Each variant reads the same `colorPalette`, so you can mix variants and palettes freely. Choose `ghost` or `plain` for low-emphasis actions.

## 18: How do you show a loading state on a button?

Set the `loading` prop. The button keeps its width, hides its content and shows a spinner. Pass `loadingText` if you want different text while loading.

```jsx
<Button loading loadingText="Saving">
  Save
</Button>
```

## 19: What is IconButton used for?

`IconButton` is a button that holds only an icon. Because it has no visible text, always give it an `aria-label` so screen readers can announce its purpose.

```jsx
import { IconButton } from "@chakra-ui/react";
import { LuPlus } from "react-icons/lu";

<IconButton aria-label="Add item" variant="ghost">
  <LuPlus />
</IconButton>;
```

## 20: What is the Field component for?

`Field` groups a form control with its label, helper text and error text. You render `Field.Root`, then put `Field.Label`, the input and `Field.HelperText` or `Field.ErrorText` inside it. The root also connects the label to the input, so clicking the label focuses the field.

## 21: How do you show a validation error on an input?

Set `invalid` on `Field.Root` and render `Field.ErrorText` when there is a message. The input gets error styles and the text is linked to the field for assistive technology.

```jsx
import { Field, Input } from "@chakra-ui/react";

<Field.Root invalid={Boolean(error)}>
  <Field.Label>Email</Field.Label>
  <Input type="email" />
  <Field.ErrorText>{error}</Field.ErrorText>
</Field.Root>;
```

## 22: How do you add a Checkbox in Chakra UI v3?

The styled Checkbox is delivered as a snippet. Run the Chakra CLI snippet command, pick the checkbox, and the file is copied into your project. Because the code lives in your project, you can change it as you need. The underlying behavior comes from Ark UI.

## 23: How do you add a Switch in Chakra UI v3?

Like Checkbox, the styled Switch is added with the Chakra CLI snippet command. After you copy it into your project, you use it like any other component in your code. Pass `checked` and `onCheckedChange` if you need to control the state.

## 24: What is Badge used for?

`Badge` shows a short label such as a status, count or tag. It accepts `variant` values like `solid`, `subtle`, `surface` and `outline`, and it takes a `colorPalette` prop for its color.

```jsx
<Badge colorPalette="green" variant="solid">
  Live
</Badge>
```

## 25: How do you show an alert message?

Use the `Alert.Root` compound component. Set `status` to `info`, `success`, `warning` or `error`. Put an `Alert.Indicator` for the icon, and wrap the text in `Alert.Content` with `Alert.Title` and `Alert.Description`.

```jsx
import { Alert } from "@chakra-ui/react";

<Alert.Root status="error">
  <Alert.Indicator />
  <Alert.Content>
    <Alert.Title>Payment failed</Alert.Title>
    <Alert.Description>
      Check your card details and try again.
    </Alert.Description>
  </Alert.Content>
</Alert.Root>;
```

## 26: How do you display an avatar with a fallback?

Use `Avatar.Root` with an `Avatar.Image` for the picture and an `Avatar.Fallback` that shows initials or an icon. If the image fails to load, Chakra shows the fallback instead.

```jsx
import { Avatar } from "@chakra-ui/react";

<Avatar.Root>
  <Avatar.Image src="/photos/ada.jpg" />
  <Avatar.Fallback name="Ada Lovelace" />
</Avatar.Root>;
```

## 27: How do you build a card?

Use `Card.Root` as the container and add optional parts such as `Card.Header`, `Card.Body` and `Card.Footer`. Put headings in `Card.Title` and secondary text in `Card.Description`. Each part handles its own padding, so you don't need to add spacing by hand.

## 28: How do you show a loading spinner?

Render the `Spinner` component. Its `size` prop sets the diameter and `colorPalette` sets the color. Combine it with `Center` to place it in a section while data loads.

```jsx
<Spinner size="lg" colorPalette="purple" />
```

## 29: What is Skeleton used for?

`Skeleton` shows an animated placeholder shape while content is loading. Give it the same width and height as the content it replaces, so the layout does not jump when the real data arrives.

```jsx
<Skeleton height="20px" width="60%" />
```

## 30: How do you add a link?

Use the `Link` component with an `href`. It renders an anchor element. The `variant` prop lets you show the link with an underline or without one. For links to pages inside a router app, use `asChild` with the router's link component.

## 31: How do you render a list of items?

Use `List.Root` for the container and `List.Item` for each entry. Set `as="ol"` on the root for a numbered list. `List.Indicator` lets you add a custom marker in front of each item.

```jsx
import { List } from "@chakra-ui/react";

<List.Root as="ol">
  <List.Item>Install the package</List.Item>
  <List.Item>Wrap the app in a provider</List.Item>
</List.Root>;
```

## 32: How do you show a tag with a close button?

Use `Tag.Root` with `Tag.Label` for the text and `Tag.EndElement` for a trailing element such as a close button. Tags are useful for filters or selected items that the user can remove.

## 33: What replaces the Divider component?

The v3 `Separator` component replaces `Divider`. It draws a line between sections. Set `orientation="vertical"` when you need a vertical line inside a flex row.

```jsx
import { Separator } from "@chakra-ui/react";

<Separator />;
```

## 34: How do you build a table?

Use the compound parts `Table.Root`, `Table.Header`, `Table.Body`, `Table.Row`, `Table.ColumnHeader` and `Table.Cell`. Map your data into rows inside `Table.Body`, and give each row a stable `key`.

```jsx
<Table.Root>
  <Table.Header>
    <Table.Row>
      <Table.ColumnHeader>Name</Table.ColumnHeader>
      <Table.ColumnHeader>Role</Table.ColumnHeader>
    </Table.Row>
  </Table.Header>
  <Table.Body>
    {users.map((user) => (
      <Table.Row key={user.id}>
        <Table.Cell>{user.name}</Table.Cell>
        <Table.Cell>{user.role}</Table.Cell>
      </Table.Row>
    ))}
  </Table.Body>
</Table.Root>
```

## 35: How do you display a statistic with a label and a value?

Use the `Stat` compound component. `Stat.Label` holds the name of the metric, `Stat.ValueText` holds the number and `Stat.HelpText` can add a note such as a change percentage.

## 36: What is Kbd used for?

`Kbd` styles keyboard shortcuts so they look like keys, for example `Ctrl` and `K`. It is an inline element, so you can place several of them next to each other in a sentence or in a menu item.

```jsx
<Kbd>Ctrl</Kbd> + <Kbd>K</Kbd>;
```

## 37: What is the Code component?

`Code` formats inline code in a monospace font with a subtle background. Use it for function names, file names or short commands inside running text. For longer blocks, render a `pre` element and place the code inside it.

## 38: How do you open a dialog with Dialog.Root?

Wrap the page in `Dialog.Root` and pass the `open` state with an `onOpenChange` handler. Put a `Dialog.Trigger` on the button that opens it. Inside, use `Dialog.Backdrop`, `Dialog.Positioner` and `Dialog.Content`. Add `Dialog.CloseTrigger` to let the user close it.

```jsx
import { Button, Dialog, Portal } from "@chakra-ui/react";

<Dialog.Root open={open} onOpenChange={(e) => setOpen(e.open)}>
  <Dialog.Trigger asChild>
    <Button>Open</Button>
  </Dialog.Trigger>
  <Portal>
    <Dialog.Backdrop />
    <Dialog.Positioner>
      <Dialog.Content>
        <Dialog.Header>
          <Dialog.Title>Delete project</Dialog.Title>
        </Dialog.Header>
        <Dialog.Body>This cannot be undone.</Dialog.Body>
        <Dialog.Footer>
          <Dialog.CloseTrigger asChild>
            <Button variant="outline">Cancel</Button>
          </Dialog.CloseTrigger>
        </Dialog.Footer>
      </Dialog.Content>
    </Dialog.Positioner>
  </Portal>
</Dialog.Root>;
```

## 39: What changed between the v2 Modal and the v3 Dialog?

In v2, `Modal` with `ModalContent` and the `isOpen` and `onClose` props was the main overlay. In v3 it became `Dialog.Root`, with `Dialog.Content` inside `Dialog.Positioner`. The prop `isOpen` became `open`, and `onClose` became `onOpenChange`, which receives an object with an `open` field. The large v2 sizes `2xl` to `6xl` map to `xl` in v3.

## 40: How do you control a Tabs component?

Pass the active tab's `value` to `Tabs.Root` and update it in `onValueChange`. Each `Tabs.Trigger` and `Tabs.Content` needs a matching `value`. Without the controlled props, use `defaultValue` for the initial tab and let Chakra manage the state.

```jsx
import { Tabs } from "@chakra-ui/react";

<Tabs.Root value={tab} onValueChange={(e) => setTab(e.value)}>
  <Tabs.List>
    <Tabs.Trigger value="overview">Overview</Tabs.Trigger>
    <Tabs.Trigger value="billing">Billing</Tabs.Trigger>
  </Tabs.List>
  <Tabs.Content value="overview">Overview content</Tabs.Content>
  <Tabs.Content value="billing">Billing content</Tabs.Content>
</Tabs.Root>;
```

## 41: How do you build an accordion?

Use `Accordion.Root` with `Accordion.Item` for each section. Each item needs a `value`. `Accordion.ItemTrigger` is the clickable header, `Accordion.ItemIndicator` shows the open and closed arrow and `Accordion.ItemContent` holds the body. Set `multiple` to allow several items open at once and `collapsible` to let the open item close.

## 42: How do you build a dropdown menu?

Wrap the page in `Menu.Root`. Put a `Menu.Trigger` with `asChild` around your button, then render `Menu.Positioner` with `Menu.Content` inside it. Each choice is a `Menu.Item` with a `value`, and the `onSelect` handler on `Menu.Root` receives the picked value.

```jsx
<Menu.Root onSelect={(e) => console.log(e.value)}>
  <Menu.Trigger asChild>
    <Button variant="outline">Actions</Button>
  </Menu.Trigger>
  <Portal>
    <Menu.Positioner>
      <Menu.Content>
        <Menu.Item value="rename">Rename</Menu.Item>
        <Menu.Item value="delete">Delete</Menu.Item>
      </Menu.Content>
    </Menu.Positioner>
  </Portal>
</Menu.Root>
```

## 43: How do you render a native select in v3?

Use `NativeSelect.Root` with `NativeSelect.Field` for the native `select` element and `NativeSelect.Indicator` for the arrow. This is the v3 replacement for the v2 `Select` when you want the browser's own picker. For a custom styled dropdown, the Select snippet builds on a collection made with `createListCollection`.

```jsx
import { NativeSelect } from "@chakra-ui/react";

<NativeSelect.Root>
  <NativeSelect.Field>
    <option value="us">United States</option>
    <option value="ge">Georgia</option>
  </NativeSelect.Field>
  <NativeSelect.Indicator />
</NativeSelect.Root>;
```

## 44: How do you use icons with Chakra UI?

Chakra v3 removed its own icon package, so you use an icon library such as `react-icons`. Render the icon element directly, or wrap it in `Icon` with `as` when you want style props like `color` and `boxSize` to apply.

```jsx
import { Icon } from "@chakra-ui/react";
import { LuCheck } from "react-icons/lu";

<Icon as={LuCheck} boxSize="5" color="green.500" />;
```

## 45: How do you display an image?

Use the `Image` component. It replaces the v2 `Img` component. Pass `src` and always pass `alt`, so screen readers get a description. Set `fit` or `objectFit` to control how the image fills its box.

```jsx
import { Image } from "@chakra-ui/react";

<Image
  src="/images/team.jpg"
  alt="The support team"
  width="320px"
  borderRadius="md"
/>;
```

## 46: How do you show or hide an element at a breakpoint?

Use the `hideFrom` and `hideBelow` props on `Box` or any other component that accepts style props. The `Show` and `Hide` components from v2 were removed in v3, so these props replace them.

```jsx
<Box hideBelow="md">Visible on medium screens and up</Box>
<Box hideFrom="md">Visible below medium screens</Box>
```

## 47: What is the css prop?

The `css` prop takes an object of CSS rules for a single element. It can hold nested selectors, and each nested selector needs a leading `&` in v3. It replaces the v2 `sx` prop and `__css`.

```jsx
<Box
  css={{
    "& svg": { color: "red.500" },
    "&:hover": { textDecoration: "underline" },
  }}
>
  <svg />
</Box>
```

## 48: How do you style hover and focus states?

Use condition props that start with an underscore, such as `_hover`, `_focus` and `_focusVisible`. Each takes a style object. The styles only apply while the condition is active.

```jsx
<Button
  _hover={{ bg: "blue.600" }}
  _focusVisible={{ outline: "2px solid", outlineColor: "blue.300" }}
>
  Hover me
</Button>
```

## 49: How do you style an element differently in dark mode?

Use the `_dark` condition with a style object. The style applies when the color mode is dark. Semantic tokens do the same job more cleanly, because the theme chooses the right value for each mode.

```jsx
<Box bg="white" _dark={{ bg: "gray.900" }} color="fg">
  Adapts to the color mode
</Box>
```

## 50: How do you switch between light and dark mode?

The color mode setup is added with a snippet, which creates a provider and a `useColorMode` hook in your project. The hook gives you the current mode and a function such as `toggleColorMode` that switches it. Chakra uses `next-themes` for this in the snippet, so the mode survives page reloads.

```jsx
import { IconButton } from "@chakra-ui/react";
import { useColorMode } from "@/components/ui/color-mode";

export function ModeToggle() {
  const { toggleColorMode } = useColorMode();
  return (
    <IconButton aria-label="Toggle color mode" onClick={toggleColorMode} />
  );
}
```

# Moderate Questions (51-100)

## 51: How do you create a custom system with createSystem?

Call `createSystem` with `defaultConfig` as the first argument and your overrides as the second. The result is a system object you pass to `ChakraProvider`. Keeping `defaultConfig` in the call means you extend Chakra's defaults instead of replacing them.

```jsx
import { ChakraProvider, createSystem, defaultConfig } from "@chakra-ui/react";

const system = createSystem(defaultConfig, {
  theme: {
    tokens: {
      fonts: {
        body: { value: "Inter, sans-serif" },
      },
    },
  },
});

export function App({ children }) {
  return <ChakraProvider value={system}>{children}</ChakraProvider>;
}
```

## 52: What does defineConfig do?

`defineConfig` is a helper that returns the config object it receives. It doesn't change the values. Its main benefit is editor support: when you use it, the editor knows which keys a config can hold and shows autocomplete and type errors in TypeScript projects.

## 53: How do you add brand colors as tokens?

Add a palette under `theme.tokens.colors`. Each token value is wrapped in an object with a `value` key, which is a v3 rule. Chakra then builds shades like `brand.500` from the palette you give it.

```jsx
import { createSystem, defaultConfig, defineConfig } from "@chakra-ui/react";

const config = defineConfig({
  theme: {
    tokens: {
      colors: {
        brand: {
          50: { value: "#eef7ff" },
          500: { value: "#1769aa" },
          900: { value: "#0b2e4f" },
        },
      },
    },
  },
});

export const system = createSystem(defaultConfig, config);
```

## 54: What are semantic tokens and how do you set them for dark mode?

Semantic tokens name a role, such as `bg.panel` or `fg.muted`, instead of a shade. You give each one a `base` value for light mode and a `_dark` value for dark mode. Components that use the token switch automatically when the color mode changes.

```jsx
const config = defineConfig({
  theme: {
    semanticTokens: {
      colors: {
        "bg.panel": {
          value: { base: "white", _dark: "gray.800" },
        },
      },
    },
  },
});
```

## 55: How do you change the default variant or size of a component?

Write a recipe with `defineRecipe` and set `defaultVariants` and `variants` for the component. Register it under `theme.recipes` in your config. Chakra merges it with the built-in recipe for that component, so you only describe what changes.

```jsx
const buttonRecipe = defineRecipe({
  defaultVariants: { variant: "solid", size: "md" },
  variants: {
    variant: {
      pill: {
        borderRadius: "full",
        px: "6",
      },
    },
  },
});

const config = defineConfig({
  theme: { recipes: { button: buttonRecipe } },
});
```

## 56: What is defineSlotRecipe and when do you need it?

A slot recipe styles a component that has several parts, such as a Dialog with a backdrop, content and header. Each part is a named slot with its own styles. Use `defineSlotRecipe` for those components, and use `defineRecipe` for single-element components like Button.

## 57: How do you set global styles?

Put CSS rules under `globalCss` in the config. The rules apply to the whole document, so you can set the body background or link colors. Keep global rules few, since component styles are easier to reason about when they stay on the component.

```jsx
const config = defineConfig({
  globalCss: {
    body: {
      bg: "bg.canvas",
      color: "fg",
    },
  },
});
```

## 58: How do you turn off the CSS reset?

Pass `preflight: false` as the second argument to `createSystem`. Preflight is Chakra's base CSS reset. In v2 you did this with the `resetCss` option, which the v3 migration guide replaced with this call.

```jsx
const system = createSystem(defaultConfig, { preflight: false });
```

## 59: How do you define text styles and layer styles?

Add `textStyles` and `layerStyles` to the theme in your config. A text style groups font size, weight and line height. A layer style groups background, border and shadow. Apply them with the `textStyle` prop or the `layerStyle` prop. The v2 `apply` prop was removed in v3.

```jsx
const config = defineConfig({
  theme: {
    textStyles: {
      caption: {
        value: { fontSize: "xs", lineHeight: "short", color: "fg.muted" },
      },
    },
  },
});

<Text textStyle="caption">Last saved 2 minutes ago</Text>;
```

## 60: How do you customize breakpoints?

Set `breakpoints` inside `theme` in your config. Each key is a breakpoint name and each value is a width. Responsive props then use your names, so a `tablet` breakpoint works in the same way as `md`.

```jsx
const config = defineConfig({
  theme: {
    breakpoints: {
      tablet: "768px",
      laptop: "1024px",
    },
  },
});
```

## 61: How do you migrate from extendTheme?

`extendTheme` from v2 is replaced by `createSystem(defaultConfig, config)`. The main change is the token format: every token value must sit inside `{ value: ... }`. Also move `ChakraProvider`'s `theme` prop to `value`, and move any `resetCss` setting to `preflight`.

```jsx
// v2
const theme = extendTheme({ colors: { brand: { 500: "#1769aa" } } });

// v3
const system = createSystem(defaultConfig, {
  theme: { tokens: { colors: { brand: { 500: { value: "#1769aa" } } } } },
});
```

## 62: How do you run more than one brand theme in the same app?

Create one system per brand with `createSystem`, then choose the system at runtime. You can pass a different system to `ChakraProvider` based on the user's account or the domain. Keep the shared parts in one base config and only change the brand tokens for each system.

## 63: How do you build a form with react-hook-form and Chakra UI?

Use `Controller` for inputs that Chakra renders with its own state, or `register` for native inputs. Connect `errors` to the `invalid` prop of `Field.Root`, and show `Field.ErrorText` with the message. This keeps the validation state and the visual state in sync.

```jsx
import { Controller, useForm } from "react-hook-form";
import { Button, Field, Input, Stack } from "@chakra-ui/react";

export function SignUp() {
  const {
    control,
    handleSubmit,
    formState: { errors },
  } = useForm({
    defaultValues: { email: "" },
  });

  return (
    <form onSubmit={handleSubmit((values) => console.log(values))}>
      <Stack gap="4">
        <Controller
          name="email"
          control={control}
          rules={{ required: "Email is required" }}
          render={({ field }) => (
            <Field.Root invalid={Boolean(errors.email)}>
              <Field.Label>Email</Field.Label>
              <Input {...field} type="email" />
              <Field.ErrorText>{errors.email?.message}</Field.ErrorText>
            </Field.Root>
          )}
        />
        <Button type="submit">Sign up</Button>
      </Stack>
    </form>
  );
}
```

## 64: How do you use Fieldset to group related inputs?

Wrap the inputs in `Fieldset.Root`, put a `Fieldset.Legend` at the top, and place the inputs inside `Fieldset.Content`. The legend describes the whole group to screen readers. Use it for a set of radio buttons or a set of address fields.

## 65: How do you build a password input?

The styled password input is a snippet that you add with the Chakra CLI. It includes a visibility toggle. Because it is copied into your project, you can change the toggle behavior or the icon without patching the library.

## 66: How do you use a number input?

The styled number input is a snippet. It adds increment and decrement buttons and handles keyboard arrows. Read the value from the change handler, which gives you a string, and convert it to a number yourself when you need math.

## 67: How do you render a Select with a list of items?

Create the items with `createListCollection`, then pass the collection to the select root. Each item needs a `value` and a `label`. The Select snippet builds the trigger, content and item parts for you. Use this for a styled dropdown, and use `NativeSelect` when a native picker is enough.

```jsx
import { createListCollection } from "@chakra-ui/react";

const countries = createListCollection({
  items: [
    { label: "United States", value: "us" },
    { label: "Georgia", value: "ge" },
  ],
});
```

## 68: How do you open a Drawer from the side of the screen?

Use `Drawer.Root` with a `placement` prop. The common values are `start`, `end`, `top` and `bottom`. Build the panel with `Drawer.Backdrop`, `Drawer.Positioner` and `Drawer.Content`, the same way as a Dialog. A Drawer is a good fit for mobile navigation.

## 69: How do you show toast notifications?

Create a toaster with `createToaster` at module level. Render the `Toaster` component once in your app with the toaster passed as a prop, and call `toaster.create` from anywhere to show a message. The v2 `useToast` hook and its options moved to this API.

```jsx
import { Toaster, createToaster } from "@chakra-ui/react";

export const toaster = createToaster({
  placement: "top-end",
  pauseOnPageIdle: true,
});

export function AppToaster() {
  return <Toaster toaster={toaster} />;
}

toaster.create({
  title: "Saved",
  description: "Your changes are live.",
  type: "success",
});
```

## 70: How do you show a tooltip?

The styled Tooltip is a snippet that you add with the Chakra CLI. Pass the tooltip text as `content`. The v2 `label` prop was renamed to `content`, the `hasArrow` prop became `showArrow`, and the placement now goes in `positioning`.

## 71: How do you put a tooltip on a disabled button?

Disabled buttons don't fire mouse events in most browsers, so the tooltip never opens. Wrap the button in a `span` (or another plain element) and attach the tooltip to the wrapper. The wrapper keeps receiving pointer events while the button stays disabled.

## 72: What is the difference between Popover and HoverCard?

`Popover` opens on click and stays open until the user closes it or clicks away. It suits menus, filters and small forms. `HoverCard` opens when the pointer rests over its trigger, which suits previews and extra details. In v2 you achieved hover behavior with `Popover` and `trigger="hover"`, which v3 replaces with `HoverCard`.

## 73: What does Portal do and when do you need it?

`Portal` renders its children into a container at the end of the document body. It helps when a parent has `overflow: hidden` or a stacking context that would clip or cover a dialog, menu or tooltip. Dialog and Menu examples often wrap their content in `Portal` for this reason.

## 74: How do you return a result from a Dialog to the caller?

Pass a callback prop into the component that owns the dialog, and call it when the user confirms. Keep the dialog's `open` state in the parent, so the parent can close the dialog after the callback finishes. This keeps the dialog simple and reusable.

```jsx
<ConfirmDialog
  open={open}
  onOpenChange={setOpen}
  onConfirm={() => {
    deleteProject(id);
    setOpen(false);
  }}
/>
```

## 75: How do you change a layout's direction at different screen sizes?

Pass an object to the `direction` prop of `Stack` or `Flex`. Use `base` for the small screen value and the breakpoint names for larger screens. This is a common way to switch a row of cards into a column on mobile.

```jsx
<Stack direction={{ base: "column", md: "row" }} gap="4">
  <Box flex="1">Left</Box>
  <Box flex="1">Right</Box>
</Stack>
```

## 76: What does useBreakpointValue do and when should you avoid it?

`useBreakpointValue` returns a different value depending on the current breakpoint, and it re-renders when the breakpoint changes. Use it when the logic must run in JavaScript, such as choosing how many items to fetch. Prefer responsive style props for layout, because CSS handles those without a re-render.

```jsx
import { useBreakpointValue } from "@chakra-ui/react";

const pageSize = useBreakpointValue({ base: 5, md: 10 });
```

## 77: What does Container do?

`Container` sets a maximum width for its content and centers it on the page. Use it as the outer wrapper of a page section so long lines of text don't stretch across a wide screen. You can change the width with the `maxW` prop.

## 78: How do you render a Chakra button as a router link?

Set `asChild` on the button and put the router's link element inside it. Chakra passes its style props and accessibility attributes to the child, so the result is one anchor element that looks like a button. This avoids nesting an anchor inside a button.

```jsx
import { Button } from "@chakra-ui/react";
import { Link } from "react-router-dom";

<Button asChild variant="outline">
  <Link to="/settings">Settings</Link>
</Button>;
```

## 79: How do you wrap a custom component so it accepts Chakra style props?

Spread the remaining props onto a Chakra component. Set defaults first, then spread `props` last, so callers can override them. In React 19 you can read `ref` as a normal prop. In React 18 you wrap the component with `forwardRef`.

```jsx
import { Box } from "@chakra-ui/react";

export function Panel({ children, ...props }) {
  return (
    <Box p="4" borderWidth="1px" borderRadius="md" {...props}>
      {children}
    </Box>
  );
}

<Panel mt="6" bg="bg.panel">
  Profile
</Panel>;
```

## 80: What does lazyMount and unmountOnExit do on Tabs?

`lazyMount` delays rendering a tab's content until the tab is first opened. `unmountOnExit` removes the content from the DOM when the user leaves the tab. Use them on tabs with heavy content, such as charts or large forms, to reduce the first render cost.

## 81: How do you animate a Dialog when it opens?

Chakra sets `data-state` attributes on the dialog parts as they open and close. Use the `_open` and `_closed` conditions to apply a CSS animation in each state. Define the keyframes in your global CSS or theme, and keep the duration short so the UI stays responsive.

```jsx
<Dialog.Content
  _open={{ animationName: "fade-in", animationDuration: "200ms" }}
  _closed={{ animationName: "fade-out", animationDuration: "150ms" }}
/>
```

## 82: What is the _motionReduce condition used for?

`_motionReduce` applies styles when the user has asked the operating system for less motion. Put your animations inside it, or turn them off, to respect that setting. This is an accessibility requirement for people who get dizzy or distracted by movement.

```jsx
<Spinner _motionReduce={{ animationDuration: "3s" }} />
```

## 83: How do you build a multi-step flow with Steps?

Use the `Steps` compound component. Set `count` to the number of steps and `step` to the current index. `Steps.List` holds one `Steps.Item` per step, and `Steps.Content` shows the panel for each index. `Steps.NextTrigger` and `Steps.PrevTrigger` move the user between steps.

## 84: How do you show progress with Progress and ProgressCircle?

`Progress.Root` takes a `value` from 0 to 100 and holds a `Progress.Track` with a `Progress.Range` inside. For a round indicator, use `ProgressCircle`, which replaces the v2 `CircularProgress`. Set `value` on both to show the same percentage.

```jsx
<Progress.Root value={60} maxW="sm">
  <Progress.Track>
    <Progress.Range />
  </Progress.Track>
</Progress.Root>
```

## 85: How do you build breadcrumbs?

Use `Breadcrumb.Root`, then `Breadcrumb.List` for the list, one `Breadcrumb.Item` per level and `Breadcrumb.Link` for each link. Add `Breadcrumb.Separator` between items and `Breadcrumb.CurrentLink` for the page the user is on. The current link also gets `aria-current` for screen readers.

## 86: How do you test components that use Chakra UI?

Render the component inside a `ChakraProvider` that uses `defaultSystem`, or your own system, so the styles and tokens resolve. jsdom doesn't implement `window.matchMedia`, so mock it when a component reads a breakpoint or color mode. Query elements by role and label, which is the same way the component's accessibility attributes are set.

```jsx
import { render, screen } from "@testing-library/react";
import { ChakraProvider, defaultSystem } from "@chakra-ui/react";
import { SaveButton } from "./SaveButton";

test("shows the label", () => {
  render(
    <ChakraProvider value={defaultSystem}>
      <SaveButton />
    </ChakraProvider>,
  );
  expect(screen.getByRole("button", { name: "Save" })).toBeInTheDocument();
});
```

## 87: How do you use Chakra UI in a Next.js App Router project?

Chakra's provider uses React state and context, so it must run on the client. Put it in a file with `"use client"` at the top, then import that provider into the root layout. Server components can still render Chakra components that don't need state, but any component with event handlers needs the client directive.

## 88: Why does color mode cause a hydration warning, and how do you fix it?

The server renders the page without knowing the user's saved color mode, so the first client render can differ from the server HTML. Add `suppressHydrationWarning` to the `html` element in the root layout. The color mode provider from the snippet then sets the class before the page paints.

```jsx
<html lang="en" suppressHydrationWarning>
  <body>{children}</body>
</html>
```

## 89: How do you use the Pagination component?

The styled Pagination is a snippet. It takes the total number of items, the page size and the current page, then calls a handler when the user picks another page. Keep the page number in your own state or the URL, and pass it to the component as a controlled value.

## 90: What is the difference between a gap and a margin for spacing?

`gap` sets space between children inside a flex, grid or stack container. You set it once on the parent and it never adds space at the outer edges. Margin sets space on one element, and it adds space on every side you set. Prefer `gap` for lists of children, so the spacing stays consistent when items are added or removed.

## 91: How do you keep a sortable table accessible?

Put `aria-sort` on the column header that is sorted, and make the header clickable with a button inside it. Keyboard users need to reach the button, so don't rely only on a click handler on the `Table.ColumnHeader`. Update the sort state in your code and derive the sorted rows from it.

```jsx
<Table.ColumnHeader aria-sort={sortKey === "name" ? sortDir : undefined}>
  <Button variant="ghost" size="sm" onClick={() => toggleSort("name")}>
    Name
  </Button>
</Table.ColumnHeader>
```

## 92: How do you make a Dialog that is not dismissed by clicking outside?

Set `closeOnInteractOutside` to `false` on `Dialog.Root`. The user then has to press a button, such as a Cancel or Save button, to close it. Use this for forms where a misclick would lose data.

```jsx
<Dialog.Root
  open={open}
  onOpenChange={(e) => setOpen(e.open)}
  closeOnInteractOutside={false}
>
  {/* parts go here */}
</Dialog.Root>
```

## 93: How do you link to an external site safely?

Set `target="_blank"` together with `rel="noopener noreferrer"`. The `rel` value stops the new page from accessing the `window.opener` object and hides the referrer. Chakra's `Link` renders a normal anchor, so these attributes behave as they do in plain HTML.

```jsx
<Link href="https://example.com" target="_blank" rel="noopener noreferrer">
  Example
</Link>
```

## 94: How do you submit a form with a Chakra Button?

Set `type="submit"` on the button and put it inside a `form` element. Pass the submit handler to the form's `onSubmit`. Chakra's button renders a native `button`, so the browser uses the `type` value to decide whether to submit.

```jsx
<form onSubmit={handleSubmit}>
  <Button type="submit">Create account</Button>
</form>
```

## 95: How do you disable a button while a request is in progress?

Use the `disabled` prop together with `loading`. `loading` shows the spinner, and `disabled` stops a second click from sending the request again. Set both in the same state, so the user sees that the action is still running.

```jsx
<Button loading={isSaving} disabled={isSaving}>
  Save
</Button>
```

## 96: How do you show a link-style action inside a paragraph?

Use `Link` with `as="button"` or wrap a `Button` in `variant="plain"` when the action is not a page navigation. For a navigation link inside text, use `Link` with `href`. Pick the element that matches the behavior, so screen readers and keyboard users get the right role.

## 97: How do you change the default color of an element without touching every usage?

Set a default in a recipe or a slot recipe in your config, rather than passing the color prop on each element. Components that share the recipe then pick up the change everywhere. Pass a prop at a single call site only when that one instance needs a different look.

## 98: How do you use the colorPalette prop with a semantic token?

The `colorPalette` prop sets the palette that palette-based tokens use, such as `solid` and `contrast` roles inside a component. You set it on a parent with `colorPalette`, and children that read tokens like `colorPalette.solid` pick up that palette. This is how one Stack can switch an entire group of buttons to another color.

## 99: Which v2 props were renamed in v3?

Many boolean props lost their `is` prefix, so `isDisabled` became `disabled`, `isInvalid` became `invalid` and `isLoading` became `loading`. `colorScheme` became `colorPalette`. `noOfLines` became `lineClamp`, and `truncated` became `truncate`. Check the v3 migration guide for the full list, since codemods handle many of these.

## 100: How do you upgrade a v2 project with the codemod?

Run the Chakra codemod from the project root. Use the `--dry` flag first to preview the changes without writing them. Node 20.x or later is required. After the codemod, fix what it can't rewrite by hand, such as custom theme code and components with custom wrappers, then run the app and the tests.

```bash
npx @chakra-ui/codemod upgrade --dry
npx @chakra-ui/codemod upgrade
```

# Advanced Questions (101-150)

## 101: How is Chakra UI v3 built internally?

Chakra v3 combines two layers. Ark UI supplies the headless behavior and accessibility for components like Dialog, Menu and Tabs, including focus management and keyboard handling. Chakra adds the styled parts, the system object with tokens and recipes, and the style props that turn values into CSS classes. Keeping the layers apart means a bug in behavior and a bug in styling can be fixed in different places.

## 102: How does a style prop turn into CSS?

When a component renders, Chakra reads each style prop, looks up any token references in the system, applies conditions such as `_hover` or `_dark`, and produces a CSS rule. The rule gets a generated class name, so identical styles share one class. Because the work happens against the system object, a token change updates every component that uses it.

## 103: What is the role of conditions in the v3 style engine?

A condition is a named selector or media query, such as `_hover`, `_dark`, `_osDark` or `hideBelow`. The style engine maps each condition to a CSS selector or media query at build or render time. Custom conditions can be added in the config, which is useful for states like `_selected` in your own design system.

## 104: How do recipes differ from the css prop for component styling?

Recipes are shared style definitions with variants and sizes, so every instance of a component gets the same rules, and the variant names become props. The `css` prop applies one-off styles to a single element. Put repeated patterns in a recipe, and keep the `css` prop for exceptional cases, so the design stays consistent and the markup stays readable.

## 105: How does the precedence between the css prop and style props work?

Styles from the recipe apply first, then style props, then the `css` prop. The later layer wins when two rules target the same property. If a value is not changing, check the element's computed style in the browser inspector, because a parent recipe or a condition can override it without showing in the component code.

## 106: How do you keep bundle size small when using Chakra UI?

Import named components from `@chakra-ui/react`, and let your bundler drop what you don't use. Avoid importing whole icon packages when you need two icons, and import icons from their subpath, for example `react-icons/lu`. Remove the unused snippet files from your project, since they are copied source code that the bundler still sees.

## 107: What are the main performance costs in a large Chakra UI page?

Rendering a large list of components that each compute styles is the most common cost. Large tables and lists should use pagination or virtualization, so only visible rows mount. Avoid creating new style objects inside render loops, and move constant `css` objects outside the component, so the style engine can reuse the same classes.

## 108: How do you reduce re-renders when a dialog holds a large form?

Keep the dialog's `open` state in a small parent component, and move the form into its own child component. Then typing in the form does not re-render the trigger or the page behind it. Use `lazyMount` and `unmountOnExit` on the content, so the form mounts only while it is shown.

## 109: How do you work with Portal and z-index conflicts?

Portaled content is placed at the end of the body, so its stacking order depends on the z-index inside the portal, not on the trigger's parents. If a dialog still appears behind another element, check for a parent with a transform or a fixed position that creates a new stacking context. Use the theme's `zIndex` tokens for consistent layering across the app.

## 110: How do you handle nested dialogs or a menu inside a dialog?

Each overlay portals its own content, so nested overlays stack in the order they open. Keep the inner overlay's state in its own component, so closing one does not close the other. Check the focus order with the keyboard, because focus returns to the trigger that opened each overlay when it closes.

## 111: How does focus management work in Dialog?

Dialog traps focus inside the content while it is open, so Tab cycles through the dialog's controls. It moves focus to the first focusable element when it opens and returns focus to the trigger when it closes. If the first focusable control is not the right starting point, the Dialog has an option for the initial focus target, so you can point it at the input that matters.

## 112: How do you make a Chakra UI form accessible?

Every input needs a label. The `Field` parts link the label, helper text and error text to the input with generated ids, so use them instead of raw elements. Announce errors by keeping `Field.ErrorText` in the DOM with the `invalid` state set. Test with the keyboard and a screen reader, since the library gives you the attributes but can't check the content you write.

## 113: How do the Chakra style props interact with prefers-reduced-motion?

Use the `_motionReduce` condition on every animated element, and remove the motion instead of only slowing it. The Spinner and Skeleton shapes use animation, so check them in a reduced motion setting. Check the built-in animated parts, such as Spinner and Skeleton, with reduced motion turned on, and disable their animation with the condition when it is distracting. Custom animations need the same check.

## 114: How do you handle server-side rendering with Chakra UI?

Render the app on the server with the same system config as the client, so the first HTML matches the first client render. The color mode is the most common source of mismatch, so set the initial class on the `html` element from a cookie or a `next-themes` script. Avoid reading `window` or `matchMedia` during render, and move those reads into effects.

## 115: Why can useBreakpointValue cause a layout flash on first render?

On the server there is no window width, so `useBreakpointValue` returns a default value, and the client may pick a different one after hydration. The layout then jumps once the real breakpoint is known. Prefer responsive style props for layout, and use the hook only for logic that can wait until mount.

## 116: How do you design a token architecture for a large product?

Split tokens into two tiers. Primitive tokens hold raw values such as `blue.500` and the spacing scale. Semantic tokens map roles like `bg.panel` and `fg.muted` to primitives, with a `base` and `_dark` value for each. Components use only semantic tokens, so a rebrand or a dark theme change touches the semantic layer and not every component.

## 117: How would you share a Chakra UI design system across several apps?

Put the config, the recipes and the custom components in a shared package in a monorepo. Each app imports the same `createSystem` call from that package and passes the result to its provider. Keep app-specific tokens in each app's own config, and version the shared package, so a token change does not break an app without notice.

## 118: How do you migrate a large v2 codebase safely?

Upgrade in steps rather than in one change. Run the codemod first with `--dry`, review the diff and commit it. Then move the theme to `createSystem`, fix component renames like `Modal` to `Dialog` in one area at a time, and run the test suite after each step. Keep the app working at each commit, so a rollback is easy.

## 119: How do you handle custom components that wrap a Chakra component and change their behavior?

Keep the wrapper thin. Pass the public props to the Chakra component and add only the logic the wrapper needs. Use the same prop names as the underlying component, so callers can switch without learning new ones. If the wrapper grows, move the shared style into a recipe instead of adding more props.

## 120: What are the pitfalls of overriding a recipe's variant with the css prop?

The `css` prop has higher precedence than the recipe, so it can silently override a variant's color or spacing in one place only. That makes the component look different from others with the same variant. Add a new variant to the recipe when the style is reused, and keep the `css` prop for one-off changes.

## 121: How do you structure a multi-tenant app with different themes per customer?

Build one base config and a small object of overrides per tenant. Create a system for each tenant with `createSystem`, and cache the systems by tenant id, so the same object is reused on each render. Load the tenant's system at the top of the app, pass it to the provider, and avoid mixing tenant styles in the same subtree.

## 122: How do you test visual changes to a Chakra UI theme?

Use visual regression tests with a tool such as Playwright screenshots. Capture the key pages in light and dark mode, since semantic tokens change the colors in each. Compare the screenshots after each theme change, and review the diffs before merging, because a small token change can affect many components.

## 123: How do you test keyboard behavior of a Dialog or Menu?

Use a test library that simulates the keyboard, such as `@testing-library/user-event`. Open the overlay, press Escape, and check that it closes and that focus returns to the trigger. For Menu, press the arrow keys and Enter, then check which item was selected. Ark UI tests its own behavior, so focus your tests on your app's logic and content.

## 124: How do you handle very long lists inside a Select or Menu?

Build the collection once, and keep the items in a stable array so the component doesn't re-create its state on every render. For thousands of items, fetch on demand and filter with a Combobox pattern, instead of rendering every option. Keep the visible list short enough that scrolling stays smooth.

## 125: What should you check before using a snippet in a production project?

Snippets are copied into your project, so they become your code and you own their updates. Read the copied file, check the imports and the APIs it uses against the version you installed, and run its tests. Record which snippets you added and which version they came from, so you know what to update during a Chakra upgrade.

## 126: How do you build a reusable compound component on top of Chakra parts?

Create a component that renders the Chakra parts in a fixed structure, and expose the parts as properties of one exported object, such as `Panel.Header` and `Panel.Body`. Pass shared state through React context when child parts need it. This keeps the API close to Chakra's own compound components, so users of your component read the same way as Chakra's docs.

## 127: How do you add a custom slot recipe to an existing component?

Define the slot recipe with `defineSlotRecipe`, using the same slot names as the built-in component. Add your variants under `variants`, then register the recipe under `theme.slotRecipes` in the config. Because the slot names match, Chakra merges your rules into the existing component without replacing its other slots.

## 128: What happens if two places use different systems in one tree?

Each `ChakraProvider` sets the system for the components below it. A nested provider with a different system overrides the outer one for its subtree, so tokens and recipes switch in that area only. This works for embedded widgets, but keep the providers few, since each one adds to the work the style engine does.

## 129: How do you debug a style that doesn't apply?

Inspect the element in the browser, then check which class is applied and which rule wins in the cascade. Confirm the token name exists in the system, since a misspelled token name is passed through as a raw value and may do nothing. Check the condition selector, because `_hover` only applies when the pointer is over the element.

## 130: How do you handle CSS injection risks when style values come from user input?

Never place raw user strings in a `css` object or a style prop that accepts arbitrary CSS. Map user choices to a fixed list of allowed values, such as a palette name from a known set, and fall back to a default for anything else. This keeps the styles in your control and avoids a whole class of injection bugs.

## 131: How do you secure links and images that come from user content?

Validate `href` values before rendering them, and allow only `http`, `https` and `mailto` schemes, so `javascript:` URLs are rejected. For images, check the `src` host or use a proxy that you control. Add `rel="noopener noreferrer"` on links that open in a new tab, as with any anchor element.

## 132: What is the Stack versus Flex trade-off for responsive design at scale?

`Stack` is short to write and handles gaps and direction, but it is a column by default and gives less control over alignment rules. `Flex` exposes every flexbox property, which suits complex alignment. For large design systems, pick one as the standard for each layout pattern, so the team doesn't mix them in the same screen without a reason.

## 133: How would you build a settings page with dirty-state handling?

Keep the form values in react-hook-form with the saved values as `defaultValues`. Use `formState.isDirty` to enable the Save button only when something changed, and show a warning when the user leaves with unsaved changes. Store the saved values after a successful request, and reset the form to them, so the dirty state clears.

```jsx
const {
  formState: { isDirty },
  reset,
} = useForm({ defaultValues: settings });

<Button
  disabled={!isDirty}
  onClick={async () => {
    await saveSettings(values);
    reset(values);
  }}
>
  Save changes
</Button>;
```

## 134: How would you build a data table with server-side sorting and pagination?

Store the sort key, direction and page in the URL, so refreshing the page keeps the view. Fetch one page of rows from the server with those values, and render them in `Table.Body`. Show `Skeleton` rows while the request runs, and keep the previous page on screen until the next one arrives, so the table doesn't flicker.

## 135: How do you choose between a Dialog and a separate page for a flow?

Use a Dialog for a short, focused task that the user finishes in one step, such as confirming a delete. Use a separate page or a route for a longer flow, or one that users may want to bookmark or share. A Dialog that holds a multi-step wizard is hard to navigate with the back button, so a route is often the better choice.

## 136: How do you handle a Tooltip on a touch device?

Touch devices don't have hover, so a tooltip that depends on hover never appears. Show the same information as visible text, or open the tooltip on tap through the component's trigger handling. Keep the tooltip text short, and never put a required action only in a tooltip.

## 137: How do you build a command palette with Chakra UI?

Use a Dialog as the container, a text input at the top and a list of results below. Store the commands in an array, filter them on each keystroke, and move the highlighted index with the arrow keys. Handle Enter to run the highlighted command, and close the dialog after it runs. Ark UI's own list behavior helps with focus, but the filtering and the commands are your code.

## 138: What is the performance impact of many toasts?

Each toast is a small component that mounts and animates, so a burst of toasts can cause layout work and visual noise. Limit how many you show at once, and merge repeated messages into one toast, for example by adding a count to its title. Avoid creating a toast inside a render loop, since each render would fire another one.

## 139: How do you handle errors from a failed request in a Chakra UI form?

Map server validation errors to the matching fields with `setError` from react-hook-form, so each field shows its own message. For a general failure, show an `Alert` with `status="error"` above the form. Keep the user's input, so they can retry without typing again.

## 140: How do you make a dark mode that respects the system setting by default?

Use the snippet's color mode provider with the system preference as the default, so the first visit follows the operating system. Store the user's choice when they toggle, and read it on the next visit. Define the colors as semantic tokens with `base` and `_dark` values, so the switch needs no per-component code.

## 141: How do you write a custom hook that reads the current theme token?

Keep token names as strings and pass them to style props, so Chakra resolves them at render time. Avoid copying raw color values into JavaScript for styling, because a copied hex value stops following the theme when the color mode changes. A hook is useful for logic, such as choosing which state to show, while the look stays in the style props.

## 142: How would you introduce Chakra UI into an existing app that uses another component library?

Add Chakra's provider at the top of the app, then migrate one screen at a time. Use the provider's `preflight: false` option in the config if the other library's CSS conflicts with Chakra's reset. Keep both libraries' theme settings separate until the migration is complete, so you can compare the two visually.

## 143: How do you keep Chakra UI components accessible when they are used in a canvas or a chart?

Chakra renders the surrounding controls, such as legends, buttons and tooltips, but the chart drawing is up to the chart library. Put text alternatives in the DOM, such as a table or a summary paragraph, and link the chart to them with `aria-describedby`. Keep the color contrast of the labels above the WCAG threshold, since the tokens don't check it for you.

## 144: How do you prevent a flash of unstyled content with a theme loaded at runtime?

Render the provider only after the theme is ready, or show a neutral placeholder layout that matches the final size. Load the theme on the server, so the first HTML already has the right tokens. Avoid loading a second theme in an effect that changes the colors after the first paint.

## 145: What trade-offs come with building a custom component library on Chakra's recipes?

Recipes give you typed variants and shared rules, but a large recipe set becomes hard to change because every component depends on it. Keep recipes small, and split them by component. Test a recipe change by rendering each variant, since one change can alter many screens.

## 146: How would you handle a theme change that must ship without a full redeploy?

Keep the theme in a versioned JSON file or a remote config, and build the system from it at startup. Validate the file before using it, and fall back to the last good version if validation fails. Remember that token values are used in CSS, so a bad value produces a broken style rather than a crash, and a test that renders each page catches it.

## 147: How do you monitor Chakra UI in production?

Track the core web vitals, such as Largest Contentful Paint and Cumulative Layout Shift, since a late-loading theme or a skeleton that doesn't match the final size shows up there. Log errors from the toaster and the form submit handlers, because a failed request is easy to miss when the UI only shows a small message. Check the bundle size in each release to catch an accidental import of a large icon set.

## 148: How do you review a pull request that changes a Chakra UI theme?

Check that new tokens are added to the right tier, primitive or semantic, and that components use the semantic names. Confirm each semantic token has both a `base` and a `_dark` value, and that text colors keep enough contrast on each background. Ask for screenshots in light and dark mode, since reviewing the config alone misses how the colors look on the page.

## 149: What is your approach when a Chakra UI upgrade changes a component's behavior?

Read the release notes and the migration guide for the component, then write a small test that captures the current behavior before you upgrade. Upgrade in a separate branch, run the tests and compare the screenshots. Fix behavior changes at the call sites, and pin the version until the team has tested the whole app.

## 150: How would you explain the difference between a snippet and a package dependency to a team?

A package dependency is installed from npm and updated with the package manager, so you receive fixes automatically, but you can't change its source without patching it. A snippet is copied into your project with the Chakra CLI, so you can change it freely and it becomes part of your code. Choose a snippet when you need to change the look or behavior, and choose the package when you want the library to handle updates for you.
