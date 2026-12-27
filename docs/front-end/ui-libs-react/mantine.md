# Mantine Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions and answers about Mantine: 50 easy, 50 moderate and 50 advanced. The answers target Mantine v9, with `@mantine/core` 9.9.2 and the matching `@mantine/hooks`, `@mantine/form`, `@mantine/dates`, `@mantine/notifications` and `@mantine/modals` packages. Where v9 changed a default or a prop name, the answer says so, and it notes the v8 and v7 behavior where people still meet it.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Mantine?](#1-what-is-mantine)
- [2: How do you install Mantine v9 in a React project?](#2-how-do-you-install-mantine-v9-in-a-react-project)
- [3: Which packages make up Mantine, and when do you need each one?](#3-which-packages-make-up-mantine-and-when-do-you-need-each-one)
- [4: Which CSS file do you import, and why does each package need its own?](#4-which-css-file-do-you-import-and-why-does-each-package-need-its-own)
- [5: What does MantineProvider do?](#5-what-does-mantineprovider-do)
- [6: How do you pass a custom theme to MantineProvider?](#6-how-do-you-pass-a-custom-theme-to-mantineprovider)
- [7: What does createTheme do?](#7-what-does-createtheme-do)
- [8: How do you render a Button, and which variants does it support?](#8-how-do-you-render-a-button-and-which-variants-does-it-support)
- [9: How do the size and radius props work?](#9-how-do-the-size-and-radius-props-work)
- [10: Which values can the color prop take?](#10-which-values-can-the-color-prop-take)
- [11: How does the c prop replace the old color prop on Text?](#11-how-does-the-c-prop-replace-the-old-color-prop-on-text)
- [12: What is the Box component?](#12-what-is-the-box-component)
- [13: Which style props does Mantine support?](#13-which-style-props-does-mantine-support)
- [14: What is the mod prop?](#14-what-is-the-mod-prop)
- [15: What are Group and Stack for?](#15-what-are-group-and-stack-for)
- [16: What does the Container component do?](#16-what-does-the-container-component-do)
- [17: What is SimpleGrid and when would you use it?](#17-what-is-simplegrid-and-when-would-you-use-it)
- [18: How does the Grid component work, and what changed in v9?](#18-how-does-the-grid-component-work-and-what-changed-in-v9)
- [19: What do Title and Text do, and how do you set the heading level?](#19-what-do-title-and-text-do-and-how-do-you-set-the-heading-level)
- [20: How do the theme spacing values work?](#20-how-do-the-theme-spacing-values-work)
- [21: What are the default breakpoints in Mantine?](#21-what-are-the-default-breakpoints-in-mantine)
- [22: How do you add a labeled TextInput with a description and an error?](#22-how-do-you-add-a-labeled-textinput-with-a-description-and-an-error)
- [23: How do Checkbox, Switch and Radio differ?](#23-how-do-checkbox-switch-and-radio-differ)
- [24: How do you use Checkbox.Group with a value array?](#24-how-do-you-use-checkboxgroup-with-a-value-array)
- [25: What is the difference between Select and Combobox?](#25-what-is-the-difference-between-select-and-combobox)
- [26: How do you open and close a Modal?](#26-how-do-you-open-and-close-a-modal)
- [27: What is useDisclosure?](#27-what-is-usedisclosure)
- [28: How do you show a notification with @mantine/notifications?](#28-how-do-you-show-a-notification-with-mantinenotifications)
- [29: What does the Notifications component do?](#29-what-does-the-notifications-component-do)
- [30: How do you build a dropdown menu with Menu?](#30-how-do-you-build-a-dropdown-menu-with-menu)
- [31: How do Tabs work?](#31-how-do-tabs-work)
- [32: What is AppShell and how do you build a page layout with it?](#32-what-is-appshell-and-how-do-you-build-a-page-layout-with-it)
- [33: What is the Paper component?](#33-what-is-the-paper-component)
- [34: What are Card and Card.Section?](#34-what-are-card-and-cardsection)
- [35: What is Badge used for?](#35-what-is-badge-used-for)
- [36: What is Avatar and how does it fall back when there is no image?](#36-what-is-avatar-and-how-does-it-fall-back-when-there-is-no-image)
- [37: What is ActionIcon and how does it differ from Button?](#37-what-is-actionicon-and-how-does-it-differ-from-button)
- [38: How do you add a Tooltip to a control?](#38-how-do-you-add-a-tooltip-to-a-control)
- [39: What are Loader and Skeleton for?](#39-what-are-loader-and-skeleton-for)
- [40: How do Alert and notifications differ?](#40-how-do-alert-and-notifications-differ)
- [41: What is Divider used for?](#41-what-is-divider-used-for)
- [42: What is ScrollArea and when do you need it?](#42-what-is-scrollarea-and-when-do-you-need-it)
- [43: How does Anchor differ from a plain link?](#43-how-does-anchor-differ-from-a-plain-link)
- [44: What is the Burger component for?](#44-what-is-the-burger-component-for)
- [45: How do you set the default color scheme?](#45-how-do-you-set-the-default-color-scheme)
- [46: How do you read and change the color scheme at runtime?](#46-how-do-you-read-and-change-the-color-scheme-at-runtime)
- [47: What is ColorSchemeScript for?](#47-what-is-colorschemescript-for)
- [48: What is useComputedColorScheme?](#48-what-is-usecomputedcolorscheme)
- [49: What does the light-dark function do in Mantine CSS?](#49-what-does-the-light-dark-function-do-in-mantine-css)
- [50: What is the @mantine/hooks package for?](#50-what-is-the-mantinehooks-package-for)

### Moderate Questions (51-100)

- [51: How do you manage a form with useForm from @mantine/form?](#51-how-do-you-manage-a-form-with-useform-from-mantineform)
- [52: Which built-in validators does @mantine/form provide?](#52-which-built-in-validators-does-mantineform-provide)
- [53: How do you validate a URL and a value from a fixed list in v9?](#53-how-do-you-validate-a-url-and-a-value-from-a-fixed-list-in-v9)
- [54: How do async validation rules work in v9?](#54-how-do-async-validation-rules-work-in-v9)
- [55: What does validateDebounce do?](#55-what-does-validatedebounce-do)
- [56: How do you use a schema library such as Zod with useForm in v9?](#56-how-do-you-use-a-schema-library-such-as-zod-with-useform-in-v9)
- [57: Why is zodResolver missing from @mantine/form in v9?](#57-why-is-zodresolver-missing-from-mantineform-in-v9)
- [58: How do you handle submit and invalid submit with form.onSubmit?](#58-how-do-you-handle-submit-and-invalid-submit-with-formonsubmit)
- [59: How do you set, reset and clear field values and errors?](#59-how-do-you-set-reset-and-clear-field-values-and-errors)
- [60: What does getInputProps return for checkboxes and radios?](#60-what-does-getinputprops-return-for-checkboxes-and-radios)
- [61: How do you update a nested field in a form?](#61-how-do-you-update-a-nested-field-in-a-form)
- [62: How does DatePickerInput store its value in v8 and v9?](#62-how-does-datepickerinput-store-its-value-in-v8-and-v9)
- [63: How do you set the locale and the first day of the week for date pickers?](#63-how-do-you-set-the-locale-and-the-first-day-of-the-week-for-date-pickers)
- [64: What is clearSectionMode and when would you use it?](#64-what-is-clearsectionmode-and-when-would-you-use-it)
- [65: How do you handle time zones with date pickers?](#65-how-do-you-handle-time-zones-with-date-pickers)
- [66: How did DateTimePicker's time input props change?](#66-how-did-datetimepickers-time-input-props-change)
- [67: How do you show, update and hide a notification?](#67-how-do-you-show-update-and-hide-a-notification)
- [68: What is pauseResetOnHover and what changed in v9?](#68-what-is-pauseresetonhover-and-what-changed-in-v9)
- [69: How do you open a confirmation dialog from code with @mantine/modals?](#69-how-do-you-open-a-confirmation-dialog-from-code-with-mantinemodals)
- [70: What is the difference between openConfirmModal and openContextModal?](#70-what-is-the-difference-between-openconfirmmodal-and-opencontextmodal)
- [71: What do the common Modal props do?](#71-what-do-the-common-modal-props-do)
- [72: What changed in Dialog in v9?](#72-what-changed-in-dialog-in-v9)
- [73: What is the Styles API and how do you use the classNames prop?](#73-what-is-the-styles-api-and-how-do-you-use-the-classnames-prop)
- [74: When should you use the styles prop instead of classNames?](#74-when-should-you-use-the-styles-prop-instead-of-classnames)
- [75: What does the vars prop do?](#75-what-does-the-vars-prop-do)
- [76: What does the unstyled prop do?](#76-what-does-the-unstyled-prop-do)
- [77: What is the attributes prop and when do you use it?](#77-what-is-the-attributes-prop-and-when-do-you-use-it)
- [78: How do you set default props and class names for every instance of a component?](#78-how-do-you-set-default-props-and-class-names-for-every-instance-of-a-component)
- [79: How do you style Mantine components with CSS modules?](#79-how-do-you-style-mantine-components-with-css-modules)
- [80: How do you set up postcss-preset-mantine?](#80-how-do-you-set-up-postcss-preset-mantine)
- [81: What do the rem and em functions do in Mantine CSS?](#81-what-do-the-rem-and-em-functions-do-in-mantine-css)
- [82: How do the light and dark mixins work, and how do they differ from light-dark()?](#82-how-do-the-light-and-dark-mixins-work-and-how-do-they-differ-from-light-dark)
- [83: Which CSS variables does Mantine expose, and how do you use them?](#83-which-css-variables-does-mantine-expose-and-how-do-you-use-them)
- [84: What changed with theme.defaultRadius in v9?](#84-what-changed-with-themedefaultradius-in-v9)
- [85: What is theme.fontWeights and why would you change it?](#85-what-is-themefontweights-and-why-would-you-change-it)
- [86: What do primaryColor and primaryShade control?](#86-what-do-primarycolor-and-primaryshade-control)
- [87: How do you add a custom color palette?](#87-how-do-you-add-a-custom-color-palette)
- [88: How does forceColorScheme interact with setColorScheme?](#88-how-does-forcecolorscheme-interact-with-setcolorscheme)
- [89: How do you store the color scheme under your own key?](#89-how-do-you-store-the-color-scheme-under-your-own-key)
- [90: How do you use useComputedColorScheme with server rendering?](#90-how-do-you-use-usecomputedcolorscheme-with-server-rendering)
- [91: How do you set up Mantine in a Next.js App Router project?](#91-how-do-you-set-up-mantine-in-a-nextjs-app-router-project)
- [92: How do you set up Mantine in a Next.js Pages Router project?](#92-how-do-you-set-up-mantine-in-a-nextjs-pages-router-project)
- [93: What is mantineHtmlProps for?](#93-what-is-mantinehtmlprops-for)
- [94: How do you set up Mantine in a Vite React project?](#94-how-do-you-set-up-mantine-in-a-vite-react-project)
- [95: How do you read a media query in React, and how does it behave during SSR?](#95-how-do-you-read-a-media-query-in-react-and-how-does-it-behave-during-ssr)
- [96: What does useLocalStorage return when you omit the default value?](#96-what-does-uselocalstorage-return-when-you-omit-the-default-value)
- [97: How do you debounce a value in Mantine?](#97-how-do-you-debounce-a-value-in-mantine)
- [98: How do you test Mantine components with Jest or Vitest in jsdom?](#98-how-do-you-test-mantine-components-with-jest-or-vitest-in-jsdom)
- [99: How do you write a render helper so tests get the Mantine theme?](#99-how-do-you-write-a-render-helper-so-tests-get-the-mantine-theme)
- [100: What should you check first when upgrading from v8 to v9?](#100-what-should-you-check-first-when-upgrading-from-v8-to-v9)

### Advanced Questions (101-150)

- [101: How does Mantine turn props into styles at runtime?](#101-how-does-mantine-turn-props-into-styles-at-runtime)
- [102: What does cssVariablesResolver do, and how do you use the v8 resolver?](#102-what-does-cssvariablesresolver-do-and-how-do-you-use-the-v8-resolver)
- [103: Why did the light variant change to solid colors in v9?](#103-why-did-the-light-variant-change-to-solid-colors-in-v9)
- [104: Why do compound components fail in React Server Components, and how do you fix it?](#104-why-do-compound-components-fail-in-react-server-components-and-how-do-you-fix-it)
- [105: How does Mantine avoid a flash of the wrong color scheme during hydration?](#105-how-does-mantine-avoid-a-flash-of-the-wrong-color-scheme-during-hydration)
- [106: How do you write a custom colorSchemeManager that stores the choice in a cookie?](#106-how-do-you-write-a-custom-colorschememanager-that-stores-the-choice-in-a-cookie)
- [107: What do classNamesPrefix and withGlobalClasses control?](#107-what-do-classnamesprefix-and-withglobalclasses-control)
- [108: How do CSS layers help when Mantine styles conflict with your CSS?](#108-how-do-css-layers-help-when-mantine-styles-conflict-with-your-css)
- [109: How do you reduce the CSS that Mantine ships to the browser?](#109-how-do-you-reduce-the-css-that-mantine-ships-to-the-browser)
- [110: What makes a Mantine app's bundle grow, and which packages are heavy?](#110-what-makes-a-mantine-apps-bundle-grow-and-which-packages-are-heavy)
- [111: How do you limit the dayjs weight in @mantine/dates?](#111-how-do-you-limit-the-dayjs-weight-in-mantinedates)
- [112: How does the Portal reuseTargetNode setting affect z-index problems?](#112-how-does-the-portal-reusetargetnode-setting-affect-z-index-problems)
- [113: What does hideDetached do on Popover and Tooltip?](#113-what-does-hidedetached-do-on-popover-and-tooltip)
- [114: What changed for Menu.Item hover styles in v8, and how do you style hover now?](#114-what-changed-for-menuitem-hover-styles-in-v8-and-how-do-you-style-hover-now)
- [115: What changed in Tree in v9, and how do you control its state?](#115-what-changed-in-tree-in-v9-and-how-do-you-control-its-state)
- [116: Why did useMouse split into useMouse and useMousePosition in v9?](#116-why-did-usemouse-split-into-usemouse-and-usemouseposition-in-v9)
- [117: How did useFullscreen change in v9?](#117-how-did-usefullscreen-change-in-v9)
- [118: How do you migrate useMutationObserver to v9?](#118-how-do-you-migrate-usemutationobserver-to-v9)
- [119: How did useHeadroom change in v9?](#119-how-did-useheadroom-change-in-v9)
- [120: What is the risk in the useResizeObserver change?](#120-what-is-the-risk-in-the-useresizeobserver-change)
- [121: When does a form validation function return a Promise in @mantine/form?](#121-when-does-a-form-validation-function-return-a-promise-in-mantineform)
- [122: What is the TransformedValues generic in useForm?](#122-what-is-the-transformedvalues-generic-in-useform)
- [123: Why use schemaResolver with the sync option?](#123-why-use-schemaresolver-with-the-sync-option)
- [124: How do you prevent a stale async validation from showing an error?](#124-how-do-you-prevent-a-stale-async-validation-from-showing-an-error)
- [125: What does useVirtualizedCombobox do, and when should you use it?](#125-what-does-usevirtualizedcombobox-do-and-when-should-you-use-it)
- [126: What is the @mantine/schedule package, and how is it different from the date pickers?](#126-what-is-the-mantineschedule-package-and-how-is-it-different-from-the-date-pickers)
- [127: What are OverflowList and Marquee for?](#127-what-are-overflowlist-and-marquee-for)
- [128: What did v9 add for Collapse and useCollapse?](#128-what-did-v9-add-for-collapse-and-usecollapse)
- [129: What does keepMounted do in v9, and why does it matter?](#129-what-does-keepmounted-do-in-v9-and-why-does-it-matter)
- [130: What value types can Select and MultiSelect take in v9?](#130-what-value-types-can-select-and-multiselect-take-in-v9)
- [131: How did v9 add generic value types to the selection components?](#131-how-did-v9-add-generic-value-types-to-the-selection-components)
- [132: How do you limit the number of selected values in v9?](#132-how-do-you-limit-the-number-of-selected-values-in-v9)
- [133: What is renderPill used for?](#133-what-is-renderpill-used-for)
- [134: What did v9 add to Highlight?](#134-what-did-v9-add-to-highlight)
- [135: What is the difference between polymorphic and createPolymorphicComponent?](#135-what-is-the-difference-between-polymorphic-and-createpolymorphiccomponent)
- [136: How do you handle spacing in Grid now that negative margins are gone?](#136-how-do-you-handle-spacing-in-grid-now-that-negative-margins-are-gone)
- [137: Why was TypographyStylesProvider renamed to Typography?](#137-why-was-typographystylesprovider-renamed-to-typography)
- [138: What changed in Spoiler in v9?](#138-what-changed-in-spoiler-in-v9)
- [139: What are the new logical style props mis, mie, pis and pie?](#139-what-are-the-new-logical-style-props-mis-mie-pis-and-pie)
- [140: How does the mod prop handle names in v9?](#140-how-does-the-mod-prop-handle-names-in-v9)
- [141: What do loading and loadingPosition do on inputs?](#141-what-do-loading-and-loadingposition-do-on-inputs)
- [142: What does fullWidth do on the calendar and picker components in v9?](#142-what-does-fullwidth-do-on-the-calendar-and-picker-components-in-v9)
- [143: Why should a form field use the label prop instead of only a placeholder?](#143-why-should-a-form-field-use-the-label-prop-instead-of-only-a-placeholder)
- [144: How do you make icon-only controls accessible?](#144-how-do-you-make-icon-only-controls-accessible)
- [145: What security detail should you check with ColorSchemeScript and Content Security Policy?](#145-what-security-detail-should-you-check-with-colorschemescript-and-content-security-policy)
- [146: A customer says the app looks different after the upgrade to v9. How do you track it down?](#146-a-customer-says-the-app-looks-different-after-the-upgrade-to-v9-how-do-you-track-it-down)
- [147: How do you support several brands with different themes in one codebase?](#147-how-do-you-support-several-brands-with-different-themes-in-one-codebase)
- [148: When would you choose Mantine over a headless library such as Radix UI or React Aria?](#148-when-would-you-choose-mantine-over-a-headless-library-such-as-radix-ui-or-react-aria)
- [149: Can you use Mantine's Table for a large data grid?](#149-can-you-use-mantines-table-for-a-large-data-grid)
- [150: How do you validate a multi-step wizard one step at a time?](#150-how-do-you-validate-a-multi-step-wizard-one-step-at-a-time)

---

# Easy Questions (1-50)

## 1: What is Mantine?

Mantine is an open source React component library with a theme system, hooks and a set of add-on packages for forms, dates, notifications and modals. Its components are styled with CSS modules and CSS variables, not with a runtime CSS-in-JS engine. You customize them through a theme object, the Styles API and plain CSS. The current major version is v9.

## 2: How do you install Mantine v9 in a React project?

Install the core package and the hooks package. Mantine v9 requires React 19.2 or later. You then import the core stylesheet once, at the top of your app entry file, and wrap the app in `MantineProvider`.

```bash
npm install @mantine/core @mantine/hooks
```

```tsx
// main.tsx or app/layout.tsx
import "@mantine/core/styles.css";
import { MantineProvider } from "@mantine/core";

export default function App({ children }: { children: React.ReactNode }) {
  return <MantineProvider>{children}</MantineProvider>;
}
```

## 3: Which packages make up Mantine, and when do you need each one?

The `@mantine/core` package holds the UI components and the theme engine. `@mantine/hooks` holds general-purpose React hooks, and the core package depends on it. The other packages are optional: `@mantine/form` for forms, `@mantine/dates` for date and time pickers, `@mantine/notifications` for toasts, `@mantine/modals` for modals opened from code, and `@mantine/schedule` for calendar views (new in v9). You install only the ones you use, and each add-on has its own stylesheet.

## 4: Which CSS file do you import, and why does each package need its own?

You import `@mantine/core/styles.css` for the core components. Each add-on package has a `styles.css` file of its own, for example `@mantine/dates/styles.css`, and the date pickers do not render correctly without it. Importing the stylesheets is a separate step from importing the components, so a missing stylesheet usually shows up as unstyled or broken layout, not as a runtime error.

```tsx
import "@mantine/core/styles.css";
import "@mantine/dates/styles.css";
import "@mantine/notifications/styles.css";
```

## 5: What does MantineProvider do?

`MantineProvider` supplies the theme, the color scheme state and the CSS variables that every Mantine component reads. Components rendered outside it will not get the theme, and hooks such as `useMantineTheme` and `useMantineColorScheme` will fail or return defaults. It is normally rendered once, high in the tree, and it wraps everything that uses Mantine.

## 6: How do you pass a custom theme to MantineProvider?

You create the theme with `createTheme` and pass it to the `theme` prop. `createTheme` returns the same object it receives, but it gives TypeScript the right types for your overrides. Only the keys you set are changed, and everything else keeps its default.

```tsx
import { MantineProvider, createTheme } from "@mantine/core";

const theme = createTheme({
  primaryColor: "indigo",
  defaultRadius: "md",
});

export default function App({ children }: { children: React.ReactNode }) {
  return <MantineProvider theme={theme}>{children}</MantineProvider>;
}
```

## 7: What does createTheme do?

`createTheme` is a typed identity helper. It accepts overrides for colors, spacing, radius, breakpoints, font sizes, font weights and component defaults under `components`, and it returns the same object. Its main value is the type checking that it gives your overrides. You can build the theme in one module and reuse it across apps or tests.

## 8: How do you render a Button, and which variants does it support?

`Button` is the main action component. The `variant` prop accepts `filled`, `light`, `outline`, `transparent`, `white`, `subtle`, `default` and `gradient`. `filled` is the default. The `color` prop takes a theme color name, and `size` takes `xs`, `sm`, `md`, `lg` or `xl`.

```tsx
import { Button, Group } from "@mantine/core";

export function Actions() {
  return (
    <Group>
      <Button>Save</Button>
      <Button variant="light" color="teal">
        Draft
      </Button>
      <Button variant="outline" size="lg">
        Cancel
      </Button>
    </Group>
  );
}
```

## 9: How do the size and radius props work?

Most components accept a `size` prop with the values `xs`, `sm`, `md`, `lg` and `xl`, and a `radius` prop that takes the same keys or a CSS length. The theme holds the values behind these names, so changing `theme.radius` or `theme.fontSizes` changes every component that uses the key. A raw length such as `radius="10px"` skips the theme and applies to that one element.

## 10: Which values can the color prop take?

The `color` prop takes a key from `theme.colors`, such as `blue` or `red`, optionally with a shade. A shade is written as `blue.6` or as a number on some components. Mantine also ships a set of default palettes, and you can add your own with a tuple of ten shades under `theme.colors`.

## 11: How does the c prop replace the old color prop on Text?

In v9, `Text` and `Anchor` no longer accept a `color` prop. You use `c` instead, which takes the same theme color values and also accepts CSS colors. This is one of the most common breaking changes when upgrading from v8.

```tsx
import { Text } from "@mantine/core";

export function Notes() {
  return (
    <>
      <Text c="dimmed">Last saved 2 minutes ago</Text>
      <Text c="red.7" fw={600}>
        Upload failed
      </Text>
    </>
  );
}
```

## 12: What is the Box component?

`Box` is a `div` that accepts Mantine style props, so you can set margin, padding, color and size without writing CSS. The `component` prop changes the element it renders, and `Box` forwards the `ref`. It is the building block that many other Mantine components are made from. Use it when you need a styled wrapper and do not need any behavior.

## 13: Which style props does Mantine support?

Style props are shorthand props that set CSS values from the theme. Common ones are `m`, `p`, `mt`, `px`, `bg`, `c`, `w`, `h`, `miw`, `maw`, `fz`, `fw`, `ta`, `pos` and `display`. Spacing values such as `md` or `xl` come from `theme.spacing`, so `p="md"` adapts when the theme changes. Use `sx` or CSS modules instead when you need pseudo-classes or media queries.

```tsx
import { Box } from "@mantine/core";

export function Panel() {
  return (
    <Box p="md" mt="lg" bg="gray.0" maw={480}>
      Settings
    </Box>
  );
}
```

## 14: What is the mod prop?

The `mod` prop adds data attributes to an element, which lets CSS target a component state without a class name. Passing `mod={{ loading: true }}` renders a `data-loading` attribute, and `mod={{ disabled: true }}` renders `data-disabled`. In v9, camelCase keys are converted to kebab-case attributes. You then style the state with a selector such as `[data-loading]`.

## 15: What are Group and Stack for?

`Group` lays children out in a row and `Stack` lays them out in a column. Both use the `gap` prop for spacing, and `Group` also takes `justify` and `align` for alignment. They replace most hand-written flexbox wrappers in Mantine apps.

```tsx
import { Group, Stack, Button, Text } from "@mantine/core";

export function Confirm() {
  return (
    <Stack gap="sm">
      <Text>Delete this project?</Text>
      <Group justify="flex-end">
        <Button variant="default">Cancel</Button>
        <Button color="red">Delete</Button>
      </Group>
    </Stack>
  );
}
```

## 16: What does the Container component do?

`Container` centers content and limits its width. Its `size` prop accepts the same `xs` to `xl` keys as other components, and it sets the maximum width of the content. It is the usual wrapper for page content, but it adds little styling beyond width and horizontal padding.

## 17: What is SimpleGrid and when would you use it?

`SimpleGrid` lays out equal-width items in columns. The `cols` prop takes a number or a responsive object keyed by breakpoints, and `spacing` controls the gap. It is the right choice for cards or tiles where all items share a width. For column spans that differ, use `Grid`.

```tsx
import { SimpleGrid, Card, Text } from "@mantine/core";

export function Tiles() {
  return (
    <SimpleGrid cols={{ base: 1, sm: 2, lg: 4 }} spacing="md">
      <Card withBorder>
        <Text>Users</Text>
      </Card>
      <Card withBorder>
        <Text>Orders</Text>
      </Card>
      <Card withBorder>
        <Text>Revenue</Text>
      </Card>
      <Card withBorder>
        <Text>Refunds</Text>
      </Card>
    </SimpleGrid>
  );
}
```

## 18: How does the Grid component work, and what changed in v9?

`Grid` is a 12-column layout made of `Grid.Col` children. Each column takes a `span`, which can be a number or a responsive object. In v9 the `gutter` prop was renamed to `gap`, and Grid now uses CSS `gap` for spacing, so the old `overflow="hidden"` workaround is no longer needed. Negative margins were removed as well.

```tsx
import { Grid } from "@mantine/core";

export function Layout() {
  return (
    <Grid gap="md">
      <Grid.Col span={{ base: 12, md: 8 }}>Main content</Grid.Col>
      <Grid.Col span={{ base: 12, md: 4 }}>Sidebar</Grid.Col>
    </Grid>
  );
}
```

## 19: What do Title and Text do, and how do you set the heading level?

`Title` renders a heading and `Text` renders a paragraph or inline text. `Title` takes an `order` prop from 1 to 6 that sets the heading level, and the visual size follows the theme's heading sizes, which is separate from the HTML level. Use `order` to get the right document outline and `fz` or `size` to adjust the look.

```tsx
import { Title, Text } from "@mantine/core";

export function Intro() {
  return (
    <>
      <Title order={1}>Dashboard</Title>
      <Text size="sm" c="dimmed">
        Updated today
      </Text>
    </>
  );
}
```

## 20: How do the theme spacing values work?

`theme.spacing` maps keys such as `xs`, `sm`, `md`, `lg` and `xl` to rem values, and components and style props read them. You change the scale in `createTheme`, and every `p`, `m` and `gap` that uses a key follows the change. A number or CSS length bypasses the scale, so `p={12}` is a fixed size.

## 21: What are the default breakpoints in Mantine?

The default breakpoints are `xs` at 36em, `sm` at 48em, `md` at 62em, `lg` at 75em and `xl` at 88em. Responsive props such as `cols` and `span` use these keys, and so do CSS mixins from `postcss-preset-mantine`. You change them in `createTheme` under `breakpoints`, and the new values apply to every responsive prop.

## 22: How do you add a labeled TextInput with a description and an error?

`TextInput` renders a labeled input. Its `label`, `description`, `error` and `placeholder` props render text around the field and connect it for screen readers, so you should use them instead of a separate element. Passing a non-empty `error` string marks the input as invalid.

```tsx
import { TextInput } from "@mantine/core";

export function EmailField() {
  return (
    <TextInput
      label="Work email"
      description="We will send the invoice here"
      placeholder="you@company.com"
      error="Enter a valid email address"
      withAsterisk
    />
  );
}
```

## 23: How do Checkbox, Switch and Radio differ?

`Checkbox` is for one or more independent yes or no choices, `Switch` is for an on or off setting that takes effect right away, and `Radio` is for picking one option from a set. `Checkbox.Group` and `Radio.Group` manage a list of values, and v9 adds a `maxSelectedValues` prop to the group components so you can cap the number of selections. Each component takes a `label` prop.

## 24: How do you use Checkbox.Group with a value array?

`Checkbox.Group` takes a `value` array and an `onChange` handler that receives the new array. Each `Checkbox` inside it has a `value` that identifies it in that array. This keeps the group controlled from your own state.

```tsx
import { useState } from "react";
import { Checkbox, Stack } from "@mantine/core";

export function Channels() {
  const [channels, setChannels] = useState<string[]>(["email"]);

  return (
    <Checkbox.Group
      label="Notify me by"
      value={channels}
      onChange={setChannels}
    >
      <Stack mt="xs">
        <Checkbox value="email" label="Email" />
        <Checkbox value="sms" label="SMS" />
        <Checkbox value="push" label="Push" />
      </Stack>
    </Checkbox.Group>
  );
}
```

## 25: What is the difference between Select and Combobox?

`Select` is a ready-made dropdown for picking one value from a list of strings or `{ value, label }` objects. `Combobox` is the lower-level building block that `Select`, `Autocomplete`, `MultiSelect` and `TagsInput` are made from. You use `Combobox` when you need a custom dropdown with your own options, search and rendering.

## 26: How do you open and close a Modal?

`Modal` is controlled by two props: `opened` tells it whether to show, and `onClose` runs when the user dismisses it with the close button, the Escape key or a click outside. The usual pattern is to keep the state with `useDisclosure` from `@mantine/hooks`, which returns the boolean and `open`, `close` and `toggle` functions.

```tsx
import { Button, Modal } from "@mantine/core";
import { useDisclosure } from "@mantine/hooks";

export function EditProfile() {
  const [opened, { open, close }] = useDisclosure(false);

  return (
    <>
      <Button onClick={open}>Edit profile</Button>
      <Modal opened={opened} onClose={close} title="Edit profile" centered>
        Profile form goes here
      </Modal>
    </>
  );
}
```

## 27: What is useDisclosure?

`useDisclosure` is a hook from `@mantine/hooks` that manages a boolean state with helper functions. It returns a tuple: the current value, and an object with `open`, `close` and `toggle`. It is the standard way to drive `Modal`, `Drawer`, `Collapse` and `Popover` from code, and it keeps the state logic out of your component.

## 28: How do you show a notification with @mantine/notifications?

You render the `Notifications` component once inside `MantineProvider`, then call `notifications.show` from anywhere in your code. The call accepts a `title`, a `message`, a `color` and an `autoClose` time, and it returns an id you can pass to `notifications.hide` or `notifications.update`. The package also needs its own stylesheet.

```tsx
import { Notifications, notifications } from "@mantine/notifications";
import "@mantine/notifications/styles.css";

export function App() {
  return (
    <>
      <Notifications position="top-right" />
      <button
        onClick={() =>
          notifications.show({
            title: "Saved",
            message: "Your changes are live",
            color: "teal",
          })
        }
      >
        Save
      </button>
    </>
  );
}
```

## 29: What does the Notifications component do?

`Notifications` is the container that renders the toast stack. It must be mounted once, usually next to your app root, because `notifications.show` only updates the store that this component reads. Its props control the `position`, the maximum number of visible notifications with `limit`, and the spacing between them. If no toast appears, check that the component is mounted.

## 30: How do you build a dropdown menu with Menu?

`Menu` uses three subcomponents: `Menu.Target` wraps the element that opens the menu, `Menu.Dropdown` holds the panel, and `Menu.Item` holds each action. Mantine handles focus, keyboard navigation and closing on selection. Use `Menu.Label` and `Menu.Divider` to group items.

```tsx
import { Button, Menu } from "@mantine/core";

export function ProjectMenu() {
  return (
    <Menu shadow="md" width={200}>
      <Menu.Target>
        <Button variant="default">Actions</Button>
      </Menu.Target>
      <Menu.Dropdown>
        <Menu.Label>Project</Menu.Label>
        <Menu.Item>Rename</Menu.Item>
        <Menu.Item>Duplicate</Menu.Item>
        <Menu.Divider />
        <Menu.Item color="red">Delete</Menu.Item>
      </Menu.Dropdown>
    </Menu>
  );
}
```

## 31: How do Tabs work?

`Tabs` links a list of `Tabs.Tab` triggers to `Tabs.Panel` contents through a shared `value`. You set the first tab with `defaultValue` for uncontrolled use, or pass `value` and `onChange` to control it. Each panel renders only when its tab is active, unless you set `keepMounted` on the panel.

```tsx
import { Tabs } from "@mantine/core";

export function ProfileTabs() {
  return (
    <Tabs defaultValue="general">
      <Tabs.List>
        <Tabs.Tab value="general">General</Tabs.Tab>
        <Tabs.Tab value="security">Security</Tabs.Tab>
      </Tabs.List>
      <Tabs.Panel value="general" pt="md">
        General settings
      </Tabs.Panel>
      <Tabs.Panel value="security" pt="md">
        Password and 2FA
      </Tabs.Panel>
    </Tabs>
  );
}
```

## 32: What is AppShell and how do you build a page layout with it?

`AppShell` is the page frame with a header, an optional navbar, an aside and a footer, plus a `Main` area for content. You set the size of each region through its config prop, such as `header={{ height: 60 }}` and `navbar={{ width: 240, breakpoint: 'sm', collapsed: { mobile: !opened } }}`. The config also controls when the navbar collapses on small screens.

```tsx
import { AppShell, Burger, Group } from "@mantine/core";
import { useDisclosure } from "@mantine/hooks";

export function Frame({ children }: { children: React.ReactNode }) {
  const [opened, { toggle }] = useDisclosure();

  return (
    <AppShell
      header={{ height: 60 }}
      navbar={{ width: 240, breakpoint: "sm", collapsed: { mobile: !opened } }}
      padding="md"
    >
      <AppShell.Header>
        <Group h="100%" px="md">
          <Burger opened={opened} onClick={toggle} hiddenFrom="sm" size="sm" />
          Acme
        </Group>
      </AppShell.Header>
      <AppShell.Navbar p="md">Navigation</AppShell.Navbar>
      <AppShell.Main>{children}</AppShell.Main>
    </AppShell>
  );
}
```

## 33: What is the Paper component?

`Paper` is a surface with a background, an optional border, a radius and a shadow. It is a plain container, with no layout rules of its own. Use it when you want a raised panel that matches the theme, and reach for `Card` when the content has a header, a body and footer sections.

## 34: What are Card and Card.Section?

`Card` is a styled container for a self-contained item such as a product or a summary. `Card.Section` holds parts that should go edge to edge, such as an image at the top, so they skip the card padding. The `withBorder`, `padding` and `radius` props control the look.

```tsx
import { Card, Image, Text, Badge, Group } from "@mantine/core";

export function ProductCard() {
  return (
    <Card withBorder padding="lg" radius="md" w={300}>
      <Card.Section>
        <Image src="/shoe.jpg" height={160} alt="Running shoe" />
      </Card.Section>
      <Group justify="space-between" mt="md">
        <Text fw={600}>Trail runner</Text>
        <Badge>New</Badge>
      </Group>
    </Card>
  );
}
```

## 35: What is Badge used for?

`Badge` is a small label that shows a status, count or category. Its `variant` prop works like `Button`, so you can use `filled`, `light` or `outline`, and `color` picks the theme color. It takes no interaction, so use `Chip` or `Button` when the user needs to act on it.

## 36: What is Avatar and how does it fall back when there is no image?

`Avatar` shows a user image, or a fallback when the image is missing or fails to load. You pass `src` and `alt` for an image, or children such as initials for the fallback. The `radius` prop controls the shape, and `size` takes the usual size keys.

```tsx
import { Avatar } from "@mantine/core";

export function UserAvatars() {
  return (
    <>
      <Avatar src="/ana.jpg" alt="Ana Silva" radius="xl" />
      <Avatar color="blue" radius="xl">
        AS
      </Avatar>
    </>
  );
}
```

## 37: What is ActionIcon and how does it differ from Button?

`ActionIcon` is a square button that holds only an icon, which suits toolbars and compact controls. Because it has no visible text, give it an `aria-label` so screen readers can announce it. It shares the `variant`, `color` and `size` props with `Button`.

```tsx
import { ActionIcon } from "@mantine/core";
import { IconTrash } from "@tabler/icons-react";

export function DeleteIcon() {
  return (
    <ActionIcon variant="subtle" color="red" aria-label="Delete item">
      <IconTrash size={18} />
    </ActionIcon>
  );
}
```

## 38: How do you add a Tooltip to a control?

`Tooltip` wraps a single child and shows a label on hover and keyboard focus. The `label` prop holds the text, and `position` and `withArrow` adjust placement and look. Tooltips are for short hints, not for essential information, because touch users may never see them.

```tsx
import { ActionIcon, Tooltip } from "@mantine/core";
import { IconCopy } from "@tabler/icons-react";

export function CopyLink() {
  return (
    <Tooltip label="Copy link" withArrow position="bottom">
      <ActionIcon variant="default" aria-label="Copy link">
        <IconCopy size={18} />
      </ActionIcon>
    </Tooltip>
  );
}
```

## 39: What are Loader and Skeleton for?

`Loader` is a spinner that signals work in progress, and its `size` and `color` props adjust it. `Skeleton` is a placeholder shaped like the content it replaces, and it shows while data loads. You wrap the real content in `Skeleton` with `visible` set to the loading state, which keeps the layout stable and avoids a jump when the data arrives.

## 40: How do Alert and notifications differ?

`Alert` is inline content that stays on the page, such as a warning above a form. `notifications.show` creates a transient toast that closes itself after a delay unless you set `autoClose={false}`. Use an `Alert` for information that the user must read in context, and a notification for an action result that does not need to stay.

## 41: What is Divider used for?

`Divider` draws a horizontal or vertical line that separates content. It takes an optional `label` for titled sections, and `labelPosition` moves that label. It is decorative, so it adds no meaning for assistive technology.

## 42: What is ScrollArea and when do you need it?

`ScrollArea` wraps content in a scroll container that uses custom scrollbars styled by the theme. You set its height with `h` or `mah`, and its `type` prop controls when the scrollbar shows, such as `hover` or `always`. Use it for panels and lists where the browser's default scrollbar does not match the design.

## 43: How does Anchor differ from a plain link?

`Anchor` renders an `<a>` element with Mantine's link styles, underline behavior and focus ring. It takes the same props as an HTML anchor, including `href` and `target`. In v9, use `c` instead of `color` to set its color.

```tsx
import { Anchor, Text } from "@mantine/core";

export function Footer() {
  return (
    <Text size="sm">
      Read the{" "}
      <Anchor href="/terms" c="blue.7">
        terms of service
      </Anchor>
      .
    </Text>
  );
}
```

## 44: What is the Burger component for?

`Burger` is an animated icon button that toggles a menu on small screens. It takes an `opened` boolean for its state and an `onClick` handler. Its `hiddenFrom` and `visibleFrom` props hide it at certain breakpoints, so you can pair it with `AppShell` navigation.

## 45: How do you set the default color scheme?

You pass `defaultColorScheme` to `MantineProvider`. It accepts `light`, `dark` or `auto`, where `auto` follows the operating system setting. Mantine falls back to `light` when the prop is not set, and you should pass the same value to `ColorSchemeScript` when you render it on the server.

```tsx
import { MantineProvider } from "@mantine/core";

export function App({ children }: { children: React.ReactNode }) {
  return (
    <MantineProvider defaultColorScheme="auto">{children}</MantineProvider>
  );
}
```

## 46: How do you read and change the color scheme at runtime?

`useMantineColorScheme` returns the stored value in `colorScheme` and functions to change it. `setColorScheme` accepts `light`, `dark` or `auto`, `clearColorScheme` removes the stored value and resets to the default, and `toggleColorScheme` flips between the two. The hook must run inside `MantineProvider`.

```tsx
import { ActionIcon } from "@mantine/core";
import { useMantineColorScheme, useComputedColorScheme } from "@mantine/core";
import { IconMoon, IconSun } from "@tabler/icons-react";

export function ThemeToggle() {
  const { setColorScheme } = useMantineColorScheme();
  const computed = useComputedColorScheme("light");

  return (
    <ActionIcon
      variant="default"
      aria-label="Toggle color scheme"
      onClick={() => setColorScheme(computed === "dark" ? "light" : "dark")}
    >
      {computed === "dark" ? <IconSun size={18} /> : <IconMoon size={18} />}
    </ActionIcon>
  );
}
```

## 47: What is ColorSchemeScript for?

`ColorSchemeScript` renders a small inline script in the document head. The script sets the `data-mantine-color-scheme` attribute on `<html>` before React hydrates, so the page does not flash in the wrong scheme. You need it in server-rendered apps, and it should be placed in `<head>`.

## 48: What is useComputedColorScheme?

`useComputedColorScheme` returns the scheme that is actually applied, which is always `light` or `dark`. When the stored value is `auto`, it resolves to the operating system setting. It takes a fallback value as its first argument, and it is the right hook for toggles and for choosing an icon or a chart palette.

## 49: What does the light-dark function do in Mantine CSS?

`light-dark()` is a CSS function that Mantine's PostCSS preset rewrites so it works with the color scheme attribute. You write `light-dark(#fff, #1a1b1e)` and the first value applies in light mode, the second in dark mode. It is a shorter alternative to writing separate `@mixin light` and `@mixin dark` blocks for simple color changes.

## 50: What is the @mantine/hooks package for?

`@mantine/hooks` is a set of general hooks that Mantine's own components use, and you can use them in any React component. Common examples are `useDisclosure` for open and closed state, `useDebouncedValue` for delayed search input, `useMediaQuery` for responsive logic and `useLocalStorage` for persisted settings. You can use it without any other Mantine package.

```tsx
import { useState } from "react";
import { TextInput } from "@mantine/core";
import { useDebouncedValue, useMediaQuery } from "@mantine/hooks";

export function Search() {
  const [query, setQuery] = useState("");
  const [debounced] = useDebouncedValue(query, 300);
  const isSmall = useMediaQuery("(max-width: 48em)");

  return (
    <TextInput
      placeholder={isSmall ? "Search" : "Search projects"}
      value={query}
      onChange={(e) => setQuery(e.currentTarget.value)}
      description={debounced ? `Searching for ${debounced}` : undefined}
    />
  );
}
```

# Moderate Questions (51-100)

## 51: How do you manage a form with useForm from @mantine/form?

`useForm` holds the values, errors and touched state for a form, and it returns helpers such as `getInputProps`, `onSubmit` and `reset`. You pass `initialValues` and a `validate` object keyed by field name, where each rule returns an error string or `null`. `getInputProps` returns the `value`, `onChange` and `error` props for each input, so you can spread it onto the component.

```tsx
import { Button, TextInput } from "@mantine/core";
import { useForm, isEmail, isNotEmpty } from "@mantine/form";

export function SignUp() {
  const form = useForm({
    mode: "uncontrolled",
    initialValues: { name: "", email: "" },
    validate: {
      name: isNotEmpty("Name is required"),
      email: isEmail("Enter a valid email"),
    },
  });

  return (
    <form onSubmit={form.onSubmit((values) => console.log(values))}>
      <TextInput label="Name" {...form.getInputProps("name")} />
      <TextInput label="Email" {...form.getInputProps("email")} mt="sm" />
      <Button type="submit" mt="md">
        Sign up
      </Button>
    </form>
  );
}
```

## 52: Which built-in validators does @mantine/form provide?

The package exports small validator factories such as `isNotEmpty`, `isEmail`, `isUrl`, `isInRange`, `hasLength`, `matches` and `isOneOf`. Each one takes an optional error message and returns a function that checks the value. You can also write your own function, which receives the value and the full form values. Mixing built-ins with custom functions is the common pattern.

## 53: How do you validate a URL and a value from a fixed list in v9?

`isUrl` and `isOneOf` are new validators in v9. `isUrl` checks that a value is a URL, and `isOneOf` checks that the value is one of an array you pass. Both take the error message as the last argument, which keeps the rule list short and readable.

```tsx
import { useForm, isUrl, isOneOf } from "@mantine/form";

const form = useForm({
  initialValues: { website: "", plan: "free" },
  validate: {
    website: isUrl("Enter a full URL, such as https://example.com"),
    plan: isOneOf(["free", "pro", "team"], "Choose a listed plan"),
  },
});
```

## 54: How do async validation rules work in v9?

In v9, a validation rule can return a Promise, which lets you check a value against a server, such as whether a username is free. The hook then exposes `form.validating` and `form.isValidating(path)` so you can show a spinner for the field. Each rule receives an `AbortSignal` as its fourth argument, so you can cancel an outdated request when the value changes again.

```tsx
import { useForm } from "@mantine/form";

const form = useForm({
  initialValues: { username: "" },
  validate: {
    username: async (value, values, path, signal) => {
      if (!value.trim()) return "Username is required";
      const res = await fetch(`/api/usernames/${value}`, { signal });
      const { taken } = await res.json();
      return taken ? "That username is taken" : null;
    },
  },
});
```

## 55: What does validateDebounce do?

`validateDebounce` is a number of milliseconds that delays validation after a change, so a slow or networked rule does not run on every keystroke. It applies to the change-driven validation of a field. Set it when you have async rules or expensive checks, and leave it unset for synchronous rules where instant feedback is better.

## 56: How do you use a schema library such as Zod with useForm in v9?

`schemaResolver` accepts any schema that follows the Standard Schema spec, including Zod v4, Valibot and ArkType. You pass the schema to `schemaResolver` and then to `validate`. Passing `{ sync: true }` makes the return types synchronous when your schema has no async steps.

```tsx
import { z } from "zod";
import { useForm, schemaResolver } from "@mantine/form";

const schema = z.object({
  name: z.string().min(2, "Name is too short"),
  age: z.number().int().min(18, "You must be 18 or older"),
});

const form = useForm({
  initialValues: { name: "", age: 0 },
  validate: schemaResolver(schema, { sync: true }),
});
```

## 57: Why is zodResolver missing from @mantine/form in v9?

The v9 release removed the `zodResolver` export. The generic `schemaResolver` replaces it, and it works with any Standard Schema library rather than only Zod. If you upgrade from v8 and see an import error, replace the import and the call with `schemaResolver(schema)`.

## 58: How do you handle submit and invalid submit with form.onSubmit?

`form.onSubmit` takes two callbacks. The first receives the values when validation passes, and the second, optional one receives the errors when it fails. It also calls `event.preventDefault()` for you, so you do not have to write that yourself.

```tsx
<form
  onSubmit={form.onSubmit(
    (values) => saveProfile(values),
    (errors) => console.warn("Fix these fields first", errors),
  )}
>
  {/* inputs */}
</form>
```

## 59: How do you set, reset and clear field values and errors?

The form object provides `setFieldValue` to change one field, `setValues` to change several, `setFieldError` and `setErrors` to show server errors, and `reset` to return to the initial values. `clearErrors` removes the messages without touching the values. These functions are the way to update the form from code, such as after a server response.

```tsx
form.setFieldValue("email", "ana@example.com");
form.setErrors({ email: "This address is already registered" });
form.clearErrors();
form.reset();
```

## 60: What does getInputProps return for checkboxes and radios?

`getInputProps` returns props that fit the component you spread them onto. For a checkbox you pass `{ type: 'checkbox' }`, which makes the returned props use `checked` instead of `value`. For a radio group you pass `{ type: 'radio' }`, and v9 supports this type for the same purpose.

```tsx
import { Checkbox, Radio } from '@mantine/core';

<Checkbox label="I accept the terms" {...form.getInputProps('terms', { type: 'checkbox' })} />
<Radio value="monthly" label="Monthly" {...form.getInputProps('billing', { type: 'radio' })} />
```

## 61: How do you update a nested field in a form?

`getInputProps` and `setFieldValue` accept dot paths and numeric indexes, such as `address.city` or `items.0.quantity`. This keeps the value shape you send to the server, so you do not need a flat structure for the form. Use the same path string in `validate` to attach errors to the nested field.

```tsx
const form = useForm({
  initialValues: { address: { city: "", zip: "" } },
  validate: {
    "address.zip": (value) =>
      /^\d{5}$/.test(value) ? null : "Use five digits",
  },
});

<TextInput label="City" {...form.getInputProps("address.city")} />;
```

## 62: How does DatePickerInput store its value in v8 and v9?

The date components in `@mantine/dates` pass date strings to `onChange`, not `Date` objects, which started in v8. The string format is `YYYY-MM-DD` by default, and `valueFormat` changes how the value is displayed. You convert it to a `Date` when you need date math, or you use dayjs for parsing.

```tsx
import { useState } from "react";
import { DatePickerInput } from "@mantine/dates";
import "@mantine/dates/styles.css";

export function StartDate() {
  const [value, setValue] = useState<string | null>(null);

  return (
    <DatePickerInput
      label="Start date"
      placeholder="Pick a date"
      value={value}
      onChange={setValue}
      valueFormat="DD MMM YYYY"
    />
  );
}
```

## 63: How do you set the locale and the first day of the week for date pickers?

You wrap the pickers in `DatesProvider` and pass a `settings` object. The `locale` value is a dayjs locale name, and `firstDayOfWeek` sets the start of the week, where 0 is Sunday and 1 is Monday. These settings apply to every picker inside the provider.

```tsx
import "dayjs/locale/de";
import { DatesProvider, DatePickerInput } from "@mantine/dates";

export function GermanCalendar() {
  return (
    <DatesProvider settings={{ locale: "de", firstDayOfWeek: 1 }}>
      <DatePickerInput label="Datum" />
    </DatesProvider>
  );
}
```

## 64: What is clearSectionMode and when would you use it?

`clearSectionMode` is a v9 prop on the input components that have a clear button, including `Select`, `Autocomplete`, `MultiSelect`, `TagsInput`, `FileInput` and the date pickers. It controls where the clear control appears: `both`, `rightSection` or `clear`. Use it when the default placement clashes with another right-side control, such as a unit label.

## 65: How do you handle time zones with date pickers?

The `timezone` setting on `DatesProvider` was removed in v8, so the library no longer converts values for you. Keep the stored value as a date string or an ISO timestamp, and do the time zone conversion with dayjs or your own date code at the edge of the app. Treat the picker value as a calendar date, not as an instant.

## 66: How did DateTimePicker's time input props change?

In v8, `timeInputProps` was renamed to `timePickerProps`. The new name is used on `DateTimePicker` to pass props to its time control. If you see the old prop after an upgrade, rename it, because TypeScript will flag it.

```tsx
import { DateTimePicker } from "@mantine/dates";

// Code written for v7 passed timeInputProps; v8 and later use timePickerProps.
export function Start() {
  return (
    <DateTimePicker label="Starts at" placeholder="Pick a date and time" />
  );
}
```

## 67: How do you show, update and hide a notification?

`notifications.show` returns an id. You pass that id to `notifications.update` to change the content, such as switching a loading toast to a success toast, and to `notifications.hide` to remove it. Use the same id so the toast updates in place instead of adding a new one.

```tsx
import { notifications } from "@mantine/notifications";

export async function upload(file: File) {
  const id = notifications.show({
    title: "Uploading",
    message: file.name,
    loading: true,
    autoClose: false,
  });

  try {
    await send(file);
    notifications.update({
      id,
      title: "Done",
      message: file.name,
      color: "teal",
      loading: false,
      autoClose: 3000,
    });
  } catch {
    notifications.update({
      id,
      title: "Upload failed",
      message: file.name,
      color: "red",
      loading: false,
      autoClose: 5000,
    });
  }
}

declare function send(file: File): Promise<void>;
```

## 68: What is pauseResetOnHover and what changed in v9?

`pauseResetOnHover` controls what happens to the auto-close timers when the pointer is over the notifications. It accepts `all` or `notification`. In v9 the default changed so that hovering pauses all visible notifications together, and you set `pauseResetOnHover="notification"` on `Notifications` to get the per-notification behavior from v8.

## 69: How do you open a confirmation dialog from code with @mantine/modals?

You wrap the app in `ModalsProvider` from `@mantine/modals` and call `modals.openConfirmModal` from anywhere. The call takes a `title`, the body as `children`, `labels` for the buttons, `confirmProps` for the confirm button styling and `onConfirm`. It is a good fit for destructive actions where a full custom modal would be too much.

```tsx
import { Text } from "@mantine/core";
import { ModalsProvider, modals } from "@mantine/modals";

export function DeleteButtonHandler({ onDelete }: { onDelete: () => void }) {
  return (
    <button
      onClick={() =>
        modals.openConfirmModal({
          title: "Delete project",
          children: <Text size="sm">This cannot be undone.</Text>,
          labels: { confirm: "Delete", cancel: "Cancel" },
          confirmProps: { color: "red" },
          onConfirm: onDelete,
        })
      }
    >
      Delete
    </button>
  );
}

// In your app root: <ModalsProvider>{children}</ModalsProvider>
```

## 70: What is the difference between openConfirmModal and openContextModal?

`openConfirmModal` builds a standard confirm dialog from a few props. `openContextModal` opens a modal component that you register by name in the `modals` prop of `ModalsProvider`, and it receives its own `innerProps`. Use the context variant when the modal has a form or needs its own state, because it keeps the component in your code tree and you pass only serializable data.

```tsx
import { ModalsProvider, modals } from "@mantine/modals";
import type { ContextModalProps } from "@mantine/modals";

function RenameModal({
  context,
  id,
  innerProps,
}: ContextModalProps<{ name: string }>) {
  return (
    <button onClick={() => context.closeModal(id)}>
      Close {innerProps.name}
    </button>
  );
}

const modalRegistry = { rename: RenameModal };

// <ModalsProvider modals={modalRegistry}>{children}</ModalsProvider>
// modals.openContextModal({ modal: 'rename', title: 'Rename', innerProps: { name: 'Q3 plan' } });
```

## 71: What do the common Modal props do?

`title` renders the heading, `centered` vertically centers the dialog, and `withCloseButton` shows or hides the X button. `closeOnClickOutside` and `closeOnEscape` control the other dismiss paths, and `size` sets the width. Use `onClose` to update your state, so the modal and your state stay in sync.

## 72: What changed in Dialog in v9?

`Dialog` enables `withBorder` by default in v9, so it draws a border unless you turn the border off. This is a visual change that affects every `Dialog` that did not set the prop, so check screens that use it after upgrading. Set `withBorder={false}` to keep the old look.

## 73: What is the Styles API and how do you use the classNames prop?

The Styles API is the way to change the inner elements of a Mantine component, such as the `label` and `input` inside `TextInput`. Each component lists its selectors in its docs, and `classNames` maps those selector names to class names. You usually pass classes from a CSS module, which keeps the styling in one file.

```tsx
import { TextInput } from "@mantine/core";
import classes from "./Field.module.css";

export function BrandField() {
  return (
    <TextInput
      label="Company"
      classNames={{
        root: classes.root,
        label: classes.label,
        input: classes.input,
      }}
    />
  );
}
```

## 74: When should you use the styles prop instead of classNames?

The `styles` prop takes an object of inline style objects keyed by selector. It is handy for a quick one-off change, but inline styles beat class names in specificity, so a class cannot override them without `!important`. It also cannot hold pseudo-classes or media queries. Prefer `classNames` for anything that needs hover states or breakpoints.

## 75: What does the vars prop do?

`vars` is a resolver function that sets the CSS variables a component uses for its sizes and colors, such as `--button-height`. It receives the theme and the component props, so the values can depend on the `size` or `variant` prop. You can pass it inline or set it once with `Button.extend` in `theme.components`.

## 76: What does the unstyled prop do?

`unstyled` removes the default Mantine styles from a component, so it renders its structure and behavior without its look. You then style it yourself with CSS or class names. It is useful when a design system needs Mantine's accessible behavior, such as a combobox or a tree, with its own visual language.

```tsx
import { Button } from "@mantine/core";

export function PlainButton() {
  return (
    <Button unstyled className="brand-button">
      Continue
    </Button>
  );
}
```

## 77: What is the attributes prop and when do you use it?

`attributes` adds HTML attributes to the inner elements of a component, keyed by selector. It is the clean way to add test ids or `data-*` attributes to a specific part, such as the label of a `Button`, without wrapping it. It follows the same selector names as `classNames` and `styles`.

```tsx
import { Button } from "@mantine/core";

export function CheckoutButton() {
  return (
    <Button
      attributes={{
        root: { "data-testid": "checkout-root" },
        label: { "data-testid": "checkout-label" },
      }}
    >
      Checkout
    </Button>
  );
}
```

## 78: How do you set default props and class names for every instance of a component?

You use `Component.extend` inside `theme.components`. The `defaultProps` key sets the default props, and `classNames`, `styles` and `vars` apply to every instance across the app. This is how a design system keeps one button style without repeating props in each file.

```tsx
import { Button, createTheme } from "@mantine/core";

export const theme = createTheme({
  components: {
    Button: Button.extend({
      defaultProps: { radius: "xl", size: "md" },
      classNames: { root: "brand-button" },
    }),
  },
});
```

## 79: How do you style Mantine components with CSS modules?

Mantine components are styled with CSS modules, so you can use the same approach in your own code. You write a `.module.css` file, import it as an object, and pass its class names through `classNames` or `className`. The build tool hashes the class names, which avoids collisions between files.

```css
/* Field.module.css */
.root {
  padding: var(--mantine-spacing-xs);
}

.input {
  border-color: var(--mantine-color-indigo-5);
}
```

```tsx
import { TextInput } from "@mantine/core";
import classes from "./Field.module.css";

export function Field() {
  return (
    <TextInput
      label="Name"
      classNames={{ root: classes.root, input: classes.input }}
    />
  );
}
```

## 80: How do you set up postcss-preset-mantine?

The preset is a PostCSS plugin that adds Mantine's `rem`, `em`, `light-dark`, `alpha` and mixin helpers to your CSS. You install it as a dev dependency and register it in your PostCSS config. The preset has its own version number, separate from `@mantine/core`, and the latest version on npm is 1.18.0, so do not pin it to the core version.

```bash
npm install --save-dev postcss-preset-mantine
```

```js
// postcss.config.cjs
module.exports = {
  plugins: {
    "postcss-preset-mantine": {},
  },
};
```

## 81: What do the rem and em functions do in Mantine CSS?

`rem()` converts a pixel value to rem, using the 16px = 1rem convention, and multiplies by the Mantine scale. `em()` does the same for `em` units, and it is mainly used in media queries, where browsers expect `em`. Writing `rem(16px)` keeps spacing consistent when users change their font size.

```css
.card {
  padding: rem(20px);
  max-width: rem(480px);
}

@media (max-width: em(768px)) {
  .card {
    padding: rem(12px);
  }
}
```

## 82: How do the light and dark mixins work, and how do they differ from light-dark()?

`@mixin light` and `@mixin dark` wrap rules that should apply only in that color scheme. The `-root` variants apply the rules to `:root` and `html`, and the `where-*` variants have lower specificity because they use `:where()`. The `light-dark()` function is shorter for a single property, while mixins are better when a whole block changes.

```css
.panel {
  background: var(--mantine-color-gray-0);

  @mixin dark {
    background: var(--mantine-color-dark-6);
  }
}
```

## 83: Which CSS variables does Mantine expose, and how do you use them?

Mantine writes its theme into CSS variables such as `--mantine-color-blue-6`, `--mantine-radius-md` and `--mantine-font-weight-medium`. Your own CSS can read them with `var()`, so it follows the theme without a JavaScript dependency. In v9 the font weights are exposed as `--mantine-font-weight-regular`, `--mantine-font-weight-medium` and `--mantine-font-weight-bold`.

```css
.badge {
  font-weight: var(--mantine-font-weight-bold);
  border-radius: var(--mantine-radius-md);
  color: var(--mantine-color-blue-7);
}
```

## 84: What changed with theme.defaultRadius in v9?

The default radius moved from `sm` in v8 to `md` in v9. Every component that uses the default radius looks slightly rounder after the upgrade, so screenshots and snapshot tests may change. Set `defaultRadius: 'sm'` in `createTheme` to keep the older look.

```tsx
import { createTheme } from "@mantine/core";

export const theme = createTheme({
  defaultRadius: "sm",
});
```

## 85: What is theme.fontWeights and why would you change it?

`theme.fontWeights` maps the names `regular`, `medium` and `bold` to numeric weights. In v9 the medium weight is 600, up from 500, and the three values are exposed as CSS variables. Components use these variables instead of hard-coded weights, so you can change the brand weight in one place.

```tsx
import { createTheme } from "@mantine/core";

export const theme = createTheme({
  fontWeights: {
    regular: "400",
    medium: "500",
    bold: "700",
  },
});
```

## 86: What do primaryColor and primaryShade control?

`primaryColor` names the theme color that Mantine uses for default and filled controls, such as the primary button. `primaryShade` picks the shade from that palette, and it can be one number or an object with separate light and dark values. Changing these two keys re-colors most of the library at once.

```tsx
import { createTheme } from "@mantine/core";

export const theme = createTheme({
  primaryColor: "indigo",
  primaryShade: { light: 6, dark: 8 },
});
```

## 87: How do you add a custom color palette?

You add a key under `colors` with an array of ten strings, ordered from the lightest shade at index 0 to the darkest at index 9. Components then accept that key in their `color` prop, and CSS can read `--mantine-color-brand-6`. Use a tool to generate the shades from one brand color, so the palette keeps even contrast.

```tsx
import { createTheme, MantineColorsTuple } from "@mantine/core";

const brand: MantineColorsTuple = [
  "#eef7ff",
  "#d9ebff",
  "#b3d6ff",
  "#8cc1ff",
  "#66adff",
  "#3f98ff",
  "#1f7fe6",
  "#1464b4",
  "#0c4a82",
  "#063055",
];

export const theme = createTheme({
  colors: { brand },
  primaryColor: "brand",
});
```

## 88: How does forceColorScheme interact with setColorScheme?

`forceColorScheme` locks the app to `light` or `dark`. When it is set, `defaultColorScheme` and `colorSchemeManager` are ignored, and `setColorScheme` cannot change the value. Use it for pages that must always appear in one scheme, such as a print preview, and pass the same value to `ColorSchemeScript` so the first paint matches.

```tsx
import { ColorSchemeScript, MantineProvider } from "@mantine/core";

export function Root({ children }: { children: React.ReactNode }) {
  return (
    <>
      <ColorSchemeScript forceColorScheme="light" />
      <MantineProvider forceColorScheme="light">{children}</MantineProvider>
    </>
  );
}
```

## 89: How do you store the color scheme under your own key?

`localStorageColorSchemeManager` creates a manager that saves the choice in local storage. Its `key` option defaults to `mantine-color-scheme`, so you set a custom key when more than one app runs on the same origin. You pass the manager to `colorSchemeManager` on `MantineProvider`.

```tsx
import { localStorageColorSchemeManager, MantineProvider } from "@mantine/core";

const colorSchemeManager = localStorageColorSchemeManager({
  key: "acme-color-scheme",
});

export function App({ children }: { children: React.ReactNode }) {
  return (
    <MantineProvider colorSchemeManager={colorSchemeManager}>
      {children}
    </MantineProvider>
  );
}
```

## 90: How do you use useComputedColorScheme with server rendering?

`useComputedColorScheme` returns `light` or `dark`, resolving `auto` to the system setting. On the server there is no system setting, so the first render uses the fallback you pass. Passing `{ getInitialValueInEffect: true }` tells the hook to read the real value after mount, which avoids a hydration mismatch in components that depend on the scheme.

```tsx
import { useComputedColorScheme } from "@mantine/core";

export function Logo() {
  const scheme = useComputedColorScheme("light", {
    getInitialValueInEffect: true,
  });
  return (
    <img src={scheme === "dark" ? "/logo-dark.svg" : "/logo.svg"} alt="Acme" />
  );
}
```

## 91: How do you set up Mantine in a Next.js App Router project?

You put `ColorSchemeScript` in the `<head>` of the root layout, spread `mantineHtmlProps` onto `<html>`, and wrap the children in `MantineProvider`. Import the core stylesheet in the same file. Mantine's entry points already include the `'use client'` directive, so you do not add it to your layout, with one exception covered later.

```tsx
// app/layout.tsx
import "@mantine/core/styles.css";
import {
  ColorSchemeScript,
  MantineProvider,
  mantineHtmlProps,
} from "@mantine/core";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en" {...mantineHtmlProps}>
      <head>
        <ColorSchemeScript />
      </head>
      <body>
        <MantineProvider>{children}</MantineProvider>
      </body>
    </html>
  );
}
```

## 92: How do you set up Mantine in a Next.js Pages Router project?

In the Pages Router the provider goes in `pages/_app.tsx`, and `ColorSchemeScript` goes in `pages/_document.tsx`, inside the document head. The guide passes `defaultColorScheme="auto"` to `ColorSchemeScript` in this setup, and the value must match the one on `MantineProvider`. Mismatched values cause a flash of the wrong color scheme.

```tsx
// pages/_document.tsx
import { Html, Head, Main, NextScript } from "next/document";
import { ColorSchemeScript } from "@mantine/core";

export default function Document() {
  return (
    <Html lang="en">
      <Head>
        <ColorSchemeScript defaultColorScheme="auto" />
      </Head>
      <body>
        <Main />
        <NextScript />
      </body>
    </Html>
  );
}
```

## 93: What is mantineHtmlProps for?

`mantineHtmlProps` is an object with two attributes that the `<html>` element needs: `suppressHydrationWarning` and `data-mantine-color-scheme`. The color scheme script writes the second attribute before React hydrates, so React would otherwise report a mismatch. Spreading the object onto `<html>` in a Next.js App Router layout is the documented way to add both.

## 94: How do you set up Mantine in a Vite React project?

Vite has no server rendering, so you import the core stylesheet in your entry file and wrap the root in `MantineProvider`. You do not need `ColorSchemeScript` unless you add server rendering later. Add `postcss-preset-mantine` to your PostCSS config if you use its helpers in CSS.

```tsx
// src/main.tsx
import React from "react";
import ReactDOM from "react-dom/client";
import "@mantine/core/styles.css";
import { MantineProvider } from "@mantine/core";
import { App } from "./App";

ReactDOM.createRoot(document.getElementById("root")!).render(
  <React.StrictMode>
    <MantineProvider defaultColorScheme="auto">
      <App />
    </MantineProvider>
  </React.StrictMode>,
);
```

## 95: How do you read a media query in React, and how does it behave during SSR?

`useMediaQuery` returns a boolean for a CSS media query. The second argument is the value for the first render, and the third argument can set `getInitialValueInEffect`. Setting it to `true` makes the hook return the initial value on the first render and the real value after mount, which avoids a hydration mismatch when the server cannot know the viewport size.

```tsx
import { useMediaQuery } from "@mantine/hooks";

export function Nav() {
  const isMobile = useMediaQuery("(max-width: 48em)", false, {
    getInitialValueInEffect: true,
  });
  return <nav data-layout={isMobile ? "drawer" : "sidebar"} />;
}
```

## 96: What does useLocalStorage return when you omit the default value?

In v8 and later, `useLocalStorage` returns `string | undefined` when you do not pass a `defaultValue`, because the stored value may not exist yet. Pass a default when you need a string everywhere, and handle `undefined` when the key is not set. The same change applies to `readLocalStorageValue` and the session storage variants.

```tsx
import { useLocalStorage } from "@mantine/hooks";

export function ThemeChoice() {
  const [choice, setChoice] = useLocalStorage<string>({
    key: "ui-choice",
    defaultValue: "compact",
  });
  return <button onClick={() => setChoice("comfortable")}>{choice}</button>;
}
```

## 97: How do you debounce a value in Mantine?

`useDebouncedValue` takes a value and a delay in milliseconds, and it returns the value after the input has been still for that long. It is the usual way to delay a search request or an expensive filter. You pass the original value to the input and the debounced value to the request.

```tsx
import { useEffect, useState } from "react";
import { TextInput } from "@mantine/core";
import { useDebouncedValue } from "@mantine/hooks";

export function SearchBox() {
  const [query, setQuery] = useState("");
  const [debounced] = useDebouncedValue(query, 400);

  useEffect(() => {
    if (debounced) console.log("search for", debounced);
  }, [debounced]);

  return (
    <TextInput
      value={query}
      onChange={(e) => setQuery(e.currentTarget.value)}
    />
  );
}
```

## 98: How do you test Mantine components with Jest or Vitest in jsdom?

jsdom does not implement `window.matchMedia`, and Mantine's media query hooks call it, so tests that render responsive components fail without a stub. The usual fix is a small mock in the test setup file that returns a `matches` value for each query. Keep the mock in one shared file so every test gets the same behavior.

```ts
// test/setup.ts
import { vi } from "vitest";

Object.defineProperty(window, "matchMedia", {
  writable: true,
  value: vi.fn().mockImplementation((query: string) => ({
    matches: false,
    media: query,
    onchange: null,
    addListener: vi.fn(),
    removeListener: vi.fn(),
    addEventListener: vi.fn(),
    removeEventListener: vi.fn(),
    dispatchEvent: vi.fn(),
  })),
});
```

## 99: How do you write a render helper so tests get the Mantine theme?

Mantine components read the theme from context, so rendering one without `MantineProvider` gives it the wrong defaults or an error. Write a custom `render` function that wraps the UI in the provider and call it in every test. Some components also use `ResizeObserver`, which jsdom lacks, so stub that in the same setup file.

```tsx
// test/render.tsx
import { render } from "@testing-library/react";
import { MantineProvider } from "@mantine/core";
import type { ReactElement } from "react";

export function renderWithMantine(ui: ReactElement) {
  return render(<MantineProvider>{ui}</MantineProvider>);
}
```

## 100: What should you check first when upgrading from v8 to v9?

Start with the renamed and removed props, because those fail at compile time. Replace `color` on `Text` and `Anchor` with `c`, rename `gutter` to `gap` on `Grid`, rename `TypographyStylesProvider` to `Typography`, and change `in` to `expanded` on `Collapse`. Then review the visual defaults, which changed the default radius, the medium font weight, light variant colors, and the Dialog border and notification hover behavior.

```tsx
// Before (v8)
<Text color="dimmed">Note</Text>
<Grid gutter="md">{/* columns */}</Grid>
<Collapse in={opened}>Details</Collapse>

// After (v9)
<Text c="dimmed">Note</Text>
<Grid gap="md">{/* columns */}</Grid>
<Collapse expanded={opened}>Details</Collapse>
```

# Advanced Questions (101-150)

## 101: How does Mantine turn props into styles at runtime?

Each component resolves its styles in three layers: static CSS modules that set the defaults, CSS variables that carry the theme values, and the props that override those values through classes, data attributes and the `vars`, `styles` and `classNames` resolvers. The CSS variables are computed once per provider, so a theme change updates every component without re-rendering their class names. Most of the work is in the CSS, which is why a Mantine app ships very little JavaScript for styling.

## 102: What does cssVariablesResolver do, and how do you use the v8 resolver?

`cssVariablesResolver` is a prop on `MantineProvider` that builds the CSS variables for the document root from the theme. You can replace it to change how colors, spacing or radius are written. In v9, the light variant uses solid colors, so Mantine exports `v8CssVariablesResolver` for teams that want the v8 transparent colors back. You pass it to the same prop.

```tsx
import { MantineProvider, v8CssVariablesResolver } from "@mantine/core";

export function App({ children }: { children: React.ReactNode }) {
  return (
    <MantineProvider cssVariablesResolver={v8CssVariablesResolver}>
      {children}
    </MantineProvider>
  );
}
```

## 103: Why did the light variant change to solid colors in v9?

The light variant in v8 used a transparent tint of the color, which looked soft but could fail contrast checks on some backgrounds. v9 uses opaque colors, so the text contrast is easier to predict across backgrounds and themes. The trade-off is that tinted surfaces look different, so review them in both schemes after upgrading, and use `v8CssVariablesResolver` only as a temporary bridge.

## 104: Why do compound components fail in React Server Components, and how do you fix it?

Components such as `Popover` expose their parts as properties, for example `Popover.Target` and `Popover.Dropdown`. Those properties are read during render in a way that server components do not support, so the import fails in a server file. You either add `'use client'` to the file that uses them, or import the flat exports, such as `PopoverTarget` and `PopoverDropdown`, which work from a server component.

```tsx
// Works in a server component: flat names
import { Popover, PopoverTarget, PopoverDropdown } from "@mantine/core";

export function Hint() {
  return (
    <Popover>
      <PopoverTarget>
        <button>Info</button>
      </PopoverTarget>
      <PopoverDropdown>More details</PopoverDropdown>
    </Popover>
  );
}
```

## 105: How does Mantine avoid a flash of the wrong color scheme during hydration?

`ColorSchemeScript` renders a script that runs before React starts. The script reads the stored choice and sets `data-mantine-color-scheme` on `<html>`, so the first paint already uses the right colors. The server cannot know the stored choice, so the `<html>` element carries `suppressHydrationWarning`, which tells React that the attribute can differ between the server and the client.

## 106: How do you write a custom colorSchemeManager that stores the choice in a cookie?

A manager is an object with `get`, `set`, `subscribe`, `unsubscribe` and `clear` methods. The provider calls `get` on load, `set` when the user changes the scheme, and `subscribe` to react to changes from other tabs or windows. The cookie version must also work on the server, which means reading the cookie in the request and passing the value into the provider, so the first render matches what the browser will show.

```ts
import type {
  MantineColorScheme,
  MantineColorSchemeManager,
} from "@mantine/core";

export function cookieColorSchemeManager(
  name = "color-scheme",
): MantineColorSchemeManager {
  return {
    get(defaultValue: MantineColorScheme) {
      const match = document.cookie.match(
        new RegExp(`(?:^|; )${name}=([^;]+)`),
      );
      return (match?.[1] as MantineColorScheme) ?? defaultValue;
    },
    set(value: MantineColorScheme) {
      document.cookie = `${name}=${value}; path=/; max-age=31536000`;
    },
    subscribe() {},
    unsubscribe() {},
    clear() {
      document.cookie = `${name}=; path=/; max-age=0`;
    },
  };
}
```

## 107: What do classNamesPrefix and withGlobalClasses control?

`classNamesPrefix` changes the prefix of the static class names, which default to `mantine-`, such as `mantine-Button-root`. You set it on `MantineProvider` when the app must avoid clashes with another library that uses the same names. `withStaticClasses` turns the static class names on or off, and `withGlobalClasses` controls the global classes that Mantine adds through a `<style />` tag. Keep global classes on if you use the `hiddenFrom`, `visibleFrom`, `lightHidden` or `darkHidden` props, because those props depend on them.

## 108: How do CSS layers help when Mantine styles conflict with your CSS?

Mantine's `styles.layer.css` file wraps the library rules in `@layer mantine`. Browsers rank layered rules below unlayered rules, so any plain CSS in your app wins over Mantine's defaults without a `!important`. Import `styles.layer.css` instead of `styles.css` when your app already uses cascade layers, and place your own layers in the order you want.

```css
/* app.css */
@layer base, mantine, components;

@layer components {
  .checkout-button {
    border-radius: 999px;
  }
}
```

```tsx
import "@mantine/core/styles.layer.css";
```

## 109: How do you reduce the CSS that Mantine ships to the browser?

The full `styles.css` file includes every component. The package also exposes one stylesheet per component, such as `@mantine/core/styles/Button.css`, plus `baseline.css`, `default-css-variables.css` and `global.css` for the global parts. Import only the components you use and the base files, which keeps the stylesheet small. Check the bundle output after changing the imports, because a missing component stylesheet shows up as unstyled UI.

```tsx
import "@mantine/core/styles/baseline.css";
import "@mantine/core/styles/default-css-variables.css";
import "@mantine/core/styles/global.css";
import "@mantine/core/styles/Button.css";
import "@mantine/core/styles/Input.css";
```

## 110: What makes a Mantine app's bundle grow, and which packages are heavy?

The bundle size comes from the components you import, the stylesheets, and the optional packages. `@mantine/dates` needs `dayjs`, which is a peer dependency, so the date locales you import add to the bundle. `@mantine/charts` depends on Recharts, and `@mantine/tiptap` depends on Tiptap, so those two bring in their own large dependencies. Import from the packages you use only, and measure with a bundle analyzer before deciding which parts to trim.

## 111: How do you limit the dayjs weight in @mantine/dates?

Mantine uses dayjs for every date calculation, and dayjs loads a locale file only when you import it. You import just the locales you need, such as `dayjs/locale/de`, and you do not import the whole locale set. This keeps the date code small while still letting `DatesProvider` set the language for the pickers.

## 112: How does the Portal reuseTargetNode setting affect z-index problems?

In v8, `reuseTargetNode` became `true` by default for `Portal`, so Mantine reuses an existing target element instead of creating a new one on each open. This avoids a class of stacking problems, but it can still surprise you when an app moves or removes the target. Set `reuseTargetNode` to `false` in the theme if you see z-index issues after that change, and check the stacking order with the browser's devtools.

## 113: What does hideDetached do on Popover and Tooltip?

In v8 the `hideDetached` prop was added and defaults to `true`, which hides the dropdown when its target element leaves the page. The default prevents floating panels from staying on screen after their anchor is gone, which is common in lists that re-render. Set `hideDetached={false}` to keep the older behavior when your design needs the panel to stay open.

## 114: What changed for Menu.Item hover styles in v8, and how do you style hover now?

The `data-hovered` attribute was removed from `Menu.Item` in v8. You style the hover and keyboard focus states with CSS selectors such as `:hover` and `:focus`, which work with the keyboard and the pointer. If your code or tests relied on the attribute, switch those selectors to the pseudo-classes.

```css
.menuItem:hover,
.menuItem:focus-visible {
  background: var(--mantine-color-gray-1);
}
```

## 115: What changed in Tree in v9, and how do you control its state?

In v9, `Tree` no longer sets `data-hovered` on nodes, so hover styles move to `:hover`. The state setters `setExpandedState`, `setSelectedState` and `setCheckedState` in `useTree` no longer accept callbacks. For controlled use, you pass `expandedState`, `selectedState` and `checkedState` to the `useTree` hook, and you update them with the change handlers `onExpandedStateChange`, `onSelectedStateChange` and `onCheckedStateChange`. The expanded state is a record of node values to booleans, while the selected and checked states are arrays of values.

```tsx
import { useState } from "react";
import { Tree, useTree, type TreeNodeData } from "@mantine/core";

const data: TreeNodeData[] = [
  { value: "docs", label: "Docs", children: [{ value: "api", label: "API" }] },
];

export function Explorer() {
  const [expanded, setExpanded] = useState<Record<string, boolean>>({
    docs: true,
  });
  const tree = useTree({
    expandedState: expanded,
    onExpandedStateChange: setExpanded,
  });

  return <Tree data={data} tree={tree} />;
}
```

## 116: Why did useMouse split into useMouse and useMousePosition in v9?

In v9, `useMouse` tracks the element that its returned `ref` is attached to, so the coordinates are relative to that element. `useMousePosition` tracks the position across the whole document. The split makes the two cases explicit, because the old hook did different things depending on how you used it.

## 117: How did useFullscreen change in v9?

`useFullscreen` was split into `useFullscreenElement`, which works with a ref to the element you want to make fullscreen, and `useFullscreenDocument`, which controls fullscreen for the whole page. Replacing the old hook means choosing the one that matches your use case. The split also makes the ref-based version clearer in code that renders many elements.

## 118: How do you migrate useMutationObserver to v9?

The third argument was removed from `useMutationObserver` in v9. The replacement is `useMutationObserverTarget`, which takes the target as its third argument, so the call looks different from the old one. Update the call site when you upgrade and check that the observer still receives the element you expect.

## 119: How did useHeadroom change in v9?

In v9 `useHeadroom` returns an object with `pinned` and `scrollProgress` instead of a single boolean. The v9 release also added a `scrollDistance` option, which defaults to 100, to control how far the user must scroll before the header state changes. Code that used the boolean must read `.pinned` from the new object.

## 120: What is the risk in the useResizeObserver change?

The v9 release moved `useResizeObserver` and `useMutationObserver` to callback refs. A callback ref runs when the element mounts or unmounts, so the observer is set up and torn down with the element itself. The release notes flag this as a possibly breaking change, so test any component that reads the size of an element that appears and disappears conditionally.

## 121: When does a form validation function return a Promise in @mantine/form?

In v9, `validate`, `validateField` and `isValid` return a Promise only when the form has at least one async rule. If every rule is synchronous, they return plain values, so existing code that calls them synchronously keeps working. This keeps the API the same for simple forms while supporting async checks in the same form object.

## 122: What is the TransformedValues generic in useForm?

In v9, `useForm` takes a second type argument for the transformed values, which is the shape of the object that `transformValues` returns. The first generic is still the form values. The older form of the generic, which took the transform function type, was replaced, so code that passed a function type there needs updating.

```tsx
import { useForm } from "@mantine/form";

type FormValues = { price: string; tags: string };
type Payload = { price: number; tags: string[] };

const form = useForm<FormValues, Payload>({
  initialValues: { price: "", tags: "" },
  transformValues: (values) => ({
    price: Number(values.price),
    tags: values.tags.split(",").map((t) => t.trim()),
  }),
});

// form.onSubmit((payload) => ...) receives Payload
```

## 123: Why use schemaResolver with the sync option?

`schemaResolver` returns a validation function that works with any Standard Schema library. When you pass `{ sync: true }`, Mantine knows the schema has no async steps, so the return types are synchronous and you can call `form.validate()` without awaiting. Leave the option off when the schema contains async refinements, so the form handles the Promise.

## 124: How do you prevent a stale async validation from showing an error?

Each async rule receives an `AbortSignal` as its fourth argument. Pass that signal to `fetch`, so a request for an old value is cancelled when the value changes again. Combine this with `validateDebounce` to avoid starting a request for every keystroke, which keeps the form from showing an error for a value the user already replaced.

## 125: What does useVirtualizedCombobox do, and when should you use it?

`useVirtualizedCombobox` is a hook in the Mantine core package that works with `Combobox` to render only the visible options of a long list. Without it, a dropdown with thousands of options creates thousands of DOM nodes, which makes opening it slow. Reach for it when the option list is large, and test scrolling and keyboard navigation on realistic data, because virtualized lists need extra care with focus.

## 126: What is the @mantine/schedule package, and how is it different from the date pickers?

`@mantine/schedule` is a new package in v9 for calendar views of events. It provides `Schedule` as the container, along with `DayView`, `WeekView`, `MonthView`, `YearView` and `MobileMonthView`. The date pickers in `@mantine/dates` select a date for a form field, while the schedule package shows a range of time with events in it, so the two solve different problems.

## 127: What are OverflowList and Marquee for?

`OverflowList` and `Marquee` are new components in v9. `OverflowList` is for a row of items that should show as many as fit and collapse the rest, and `Marquee` is for content that scrolls continuously across a line. Both are new, so check their props in the v9 docs before you build on them, because their APIs are newer than the rest of the library.

## 128: What did v9 add for Collapse and useCollapse?

`Collapse` takes an `expanded` prop in v9, which replaced the `in` prop from v8. The v9 release also added horizontal orientation to `Collapse`, and a `useCollapse` hook for building your own animated panel from the same behavior. Use the hook when the component is not a `Collapse` but needs the same height transition.

## 129: What does keepMounted do in v9, and why does it matter?

`keepMounted` keeps the content of a panel in the DOM when it is hidden, so state such as typed input or scroll position survives a tab change. In v9 `Stepper` and `Tree` gained the prop, and `Collapse`, `NavLink`, `Accordion.Panel` and `Tabs.Panel` accept `keepMounted={false}`. Mantine uses React 19's `Activity` for this in the transition components, which keeps the hidden content's state without rendering it.

## 130: What value types can Select and MultiSelect take in v9?

In v9, `Select` and `MultiSelect` accept number primitives as their values, not just strings. This removes a common workaround where ids were converted to strings and back. The components also accept generic value types, so the typed values in your code match the values the user picks.

## 131: How did v9 add generic value types to the selection components?

In v9 several components gained generic value types, including `SegmentedControl`, `Select`, `MultiSelect`, `Chip.Group`, `Switch.Group`, `Checkbox.Group` and `Radio.Group`. The generic lets TypeScript infer the value type from the options you pass, so the change handler receives the right type without a cast. Code that relied on string-only types may need small changes in its handler signatures.

## 132: How do you limit the number of selected values in v9?

`MultiSelect` takes an `onMaxValues` callback and `TagsInput` takes an `onMaxTags` callback, both of which run when the user tries to add more than the limit. `Checkbox.Group` and `Switch.Group` take a `maxSelectedValues` prop that caps the selection. Using these props keeps the limit in the component, so the UI and the state do not drift apart.

## 133: What is renderPill used for?

`renderPill` is a v9 prop on `MultiSelect` and `TagsInput` that lets you control how each selected value is drawn. Use it for a custom chip with an avatar, a status color or a remove button, instead of the default pill. Keep the rendered content short, because long labels make the input harder to scan on small screens.

## 134: What did v9 add to Highlight?

`Highlight` gained per-term colors and a `wholeWord` option in v9. You can match several search terms, each with its own color, and limit a match to whole words. These are useful in search results where the terms come from a user query and need clear visual grouping.

## 135: What is the difference between polymorphic and createPolymorphicComponent?

The v9 changelog renames `createPolymorphicComponent` to `polymorphic`, and the new name is the one to use in new code. A polymorphic component can render as a different element through a `component` prop while keeping its own prop types, which is how Mantine components accept `component="a"` and still type their props. If you wrote your own component factory, rename the call and check the types after the change.

## 136: How do you handle spacing in Grid now that negative margins are gone?

In v9 `Grid` uses CSS `gap` and no longer uses negative margins, so the outer edges of the grid no longer extend past the container. If the old layout depended on the negative margin, add padding to the parent or use the `gap` prop on the grid to space the columns. Test the page at each breakpoint, because the space around the grid changes.

## 137: Why was TypographyStylesProvider renamed to Typography?

In v9, `TypographyStylesProvider` was renamed to `Typography`, which is shorter and matches the other provider components. The old name still shows up in code written for v8 and earlier, and it is the import to replace. The component's job is the same: it applies the theme's typography styles to plain HTML content inside it, such as content from a CMS.

## 138: What changed in Spoiler in v9?

`Spoiler`'s `initialState` prop was renamed to `defaultExpanded` in v9, which makes it clear that the value only sets the starting state. Code that passes `initialState` needs the new name, and TypeScript reports it after the upgrade. The rest of the behavior, such as the show more and show less controls, is unchanged.

## 139: What are the new logical style props mis, mie, pis and pie?

They are v9 style props that set margin and padding on the start and end sides of an element, using logical properties. `mis` and `mie` set margin-inline-start and margin-inline-end, and `pis` and `pie` do the same for padding. Using them instead of `ml` and `mr` means the spacing follows the text direction, which matters for right-to-left languages.

```tsx
import { Box } from "@mantine/core";

export function Breadcrumb() {
  return (
    <Box mis="md" pie="sm">
      Home
    </Box>
  );
}
```

## 140: How does the mod prop handle names in v9?

In v9, `mod` converts camelCase keys to kebab-case data attributes. So `mod={{ isOpen: true }}` renders `data-is-open` instead of an attribute with an uppercase letter. Write the selectors in CSS with the kebab-case name, such as `[data-is-open]`, so they match the rendered attribute.

## 141: What do loading and loadingPosition do on inputs?

In v9, input components accept a `loading` prop that shows a spinner in the field, which suits a search box that fetches results as the user types. `loadingPosition` moves the spinner to the left or right side of the input. Use it to show progress without replacing the field with a separate loader, so the layout does not shift.

## 142: What does fullWidth do on the calendar and picker components in v9?

In v9, `Calendar`, `DatePicker`, `MonthPicker` and `YearPicker` accept a `fullWidth` prop. It makes the component fill the width of its container, which suits a sidebar or a card. Without it the picker keeps its natural width, which can leave a gap when it sits in a wide column.

## 143: Why should a form field use the label prop instead of only a placeholder?

A placeholder disappears when the user types, and many screen readers announce it poorly, so it cannot be the only label. Mantine's `label` and `description` props render visible text and connect it to the input for assistive technology. Keep the placeholder for an example value, such as a sample date format, and never use it to explain what the field is for.

## 144: How do you make icon-only controls accessible?

An `ActionIcon` has no visible text, so it needs an `aria-label` that names the action, such as "Delete item" rather than "Delete". A `Tooltip` helps sighted users, but it does not replace the label, because touch users may never see it. Test that the control receives focus with the keyboard and that its name shows up in the browser's accessibility tree.

## 145: What security detail should you check with ColorSchemeScript and Content Security Policy?

`ColorSchemeScript` renders an inline script, so a strict Content Security Policy blocks it unless you allow it. The component passes extra script props through, including `nonce`, so you can add the nonce that your server generates for each request. Set the same nonce in your CSP header, or the color scheme script will not run and the page may flash the wrong scheme.

```tsx
import { ColorSchemeScript } from "@mantine/core";

export function Head({ nonce }: { nonce: string }) {
  return <ColorSchemeScript nonce={nonce} />;
}
```

## 146: A customer says the app looks different after the upgrade to v9. How do you track it down?

Start with the visual defaults that changed in v9: the default radius moved from `sm` to `md`, the medium font weight moved from 500 to 600, the light variant uses solid colors, and `Dialog` draws a border by default. Compare the screenshots from before and after the upgrade, then check whether the theme overrides the old defaults. Restore the old value in `createTheme` for the change you do not want, and keep the rest of the new design.

## 147: How do you support several brands with different themes in one codebase?

Create one `createTheme` result per brand, and pass the right one to `MantineProvider` based on the request or the user's account. Keep the brand colors in `colors` and the spacing or radius in the theme keys, so each brand is a small object. Use `forceColorScheme` only for pages that must not follow the user's choice, because it also stops the scheme switch from working.

## 148: When would you choose Mantine over a headless library such as Radix UI or React Aria?

Mantine is a styled library with a theme, many ready-made components and add-on packages for forms, dates and notifications. Headless libraries give you accessible behavior with no styles, which suits a design system that already has its own visual language. Choose Mantine when speed to a consistent look matters more than full control of every pixel, and choose a headless library when the design system must own the markup and styling.

## 149: Can you use Mantine's Table for a large data grid?

Mantine's `Table` component is a styled HTML table, which works well for a few hundred rows that the page renders at once. It does not virtualize rows, so a grid with thousands of rows will be slow to render and scroll. For large datasets, use a grid library with virtualization or server-side paging, and keep Mantine for the surrounding layout and controls.

## 150: How do you validate a multi-step wizard one step at a time?

Keep one `useForm` for the whole wizard, and validate only the fields of the current step when the user presses Next. `form.validateField` checks a single field, so you can loop over that step's paths before you move on, and block the transition when any field fails. Keep the schema for each step separate, so the final submit validates everything once more before the data is sent.
