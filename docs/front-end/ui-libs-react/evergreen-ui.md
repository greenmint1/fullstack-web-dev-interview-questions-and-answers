# Evergreen UI Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions on Evergreen UI, the React component kit from Segment: 50 easy, 50 moderate and 50 advanced. The answers target `evergreen-ui` version 7.1.9, the latest version I could confirm from the npm package. Check the maintenance and React version notes in question 2 and question 121 before you recommend it for a new project.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Evergreen UI and who maintains it?](#1-what-is-evergreen-ui-and-who-maintains-it)
- [2: How do you install Evergreen UI and which React versions does it support?](#2-how-do-you-install-evergreen-ui-and-which-react-versions-does-it-support)
- [3: What does the Pane component do?](#3-what-does-the-pane-component-do)
- [4: What is ui-box and how does it relate to Evergreen?](#4-what-is-ui-box-and-how-does-it-relate-to-evergreen)
- [5: How do you wrap an app in ThemeProvider?](#5-how-do-you-wrap-an-app-in-themeprovider)
- [6: What does mergeTheme do?](#6-what-does-mergetheme-do)
- [7: What is defaultTheme?](#7-what-is-defaulttheme)
- [8: How do you set a background, padding and border on a Pane?](#8-how-do-you-set-a-background-padding-and-border-on-a-pane)
- [9: What are the common Button appearances?](#9-what-are-the-common-button-appearances)
- [10: What intents does Evergreen define?](#10-what-intents-does-evergreen-define)
- [11: How do you create a primary Button?](#11-how-do-you-create-a-primary-button)
- [12: How do you make a danger Button?](#12-how-do-you-make-a-danger-button)
- [13: What is the difference between Button and IconButton?](#13-what-is-the-difference-between-button-and-iconbutton)
- [14: How do you show an icon in a Button?](#14-how-do-you-show-an-icon-in-a-button)
- [15: What is Text and how is it different from Paragraph?](#15-what-is-text-and-how-is-it-different-from-paragraph)
- [16: What do Heading and Strong do?](#16-what-do-heading-and-strong-do)
- [17: What are Badge and Pill used for?](#17-what-are-badge-and-pill-used-for)
- [18: How do you show a status with StatusIndicator?](#18-how-do-you-show-a-status-with-statusindicator)
- [19: What is Alert and how do you pick an intent?](#19-what-is-alert-and-how-do-you-pick-an-intent)
- [20: What is InlineAlert?](#20-what-is-inlinealert)
- [21: What does Spinner do?](#21-what-does-spinner-do)
- [22: What is the Tooltip component?](#22-what-is-the-tooltip-component)
- [23: How do you use TextInput with a label?](#23-how-do-you-use-textinput-with-a-label)
- [24: What is TextInputField?](#24-what-is-textinputfield)
- [25: What does Checkbox do?](#25-what-does-checkbox-do)
- [26: How do you use Radio and RadioGroup?](#26-how-do-you-use-radio-and-radiogroup)
- [27: What is Switch?](#27-what-is-switch)
- [28: What is Select and how do you use it?](#28-what-is-select-and-how-do-you-use-it)
- [29: What is Textarea?](#29-what-is-textarea)
- [30: What does Avatar show?](#30-what-does-avatar-show)
- [31: How do you build tabs with Tablist and Tab?](#31-how-do-you-build-tabs-with-tablist-and-tab)
- [32: What is Group used for?](#32-what-is-group-used-for)
- [33: How do you use the Icon component?](#33-how-do-you-use-the-icon-component)
- [34: What is Dialog?](#34-what-is-dialog)
- [35: What is EmptyState and when do you use it?](#35-what-is-emptystate-and-when-do-you-use-it)
- [36: How do you build a dropdown menu with Menu?](#36-how-do-you-build-a-dropdown-menu-with-menu)
- [37: What is Popover?](#37-what-is-popover)
- [38: What does Pagination do?](#38-what-does-pagination-do)
- [39: What are minorScale and majorScale?](#39-what-are-minorscale-and-majorscale)
- [40: How do you show a file picker?](#40-how-do-you-show-a-file-picker)
- [41: What is Link?](#41-what-is-link)
- [42: What are Code and Pre?](#42-what-are-code-and-pre)
- [43: What are UnorderedList, OrderedList and ListItem?](#43-what-are-unorderedlist-orderedlist-and-listitem)
- [44: What is FormField?](#44-what-is-formfield)
- [45: How do you show a success, warning or error message with the toaster?](#45-how-do-you-show-a-success-warning-or-error-message-with-the-toaster)
- [46: What is Pulsar?](#46-what-is-pulsar)
- [47: What is Stack and where does it fit?](#47-what-is-stack-and-where-does-it-fit)
- [48: What is Checkbox indeterminate state?](#48-what-is-checkbox-indeterminate-state)
- [49: What is the Tooltip difference from Popover?](#49-what-is-the-tooltip-difference-from-popover)
- [50: What do Badge and StatusIndicator have in common?](#50-what-do-badge-and-statusindicator-have-in-common)

### Moderate Questions (51-100)

- [51: How do you show a validation error on a text field?](#51-how-do-you-show-a-validation-error-on-a-text-field)
- [52: How do you lay out children in a row with Pane?](#52-how-do-you-lay-out-children-in-a-row-with-pane)
- [53: How do you override part of the default theme with mergeTheme?](#53-how-do-you-override-part-of-the-default-theme-with-mergetheme)
- [54: How do you add a custom Button appearance through the theme?](#54-how-do-you-add-a-custom-button-appearance-through-the-theme)
- [55: How do you read the theme inside your own component?](#55-how-do-you-read-the-theme-inside-your-own-component)
- [56: When do you use withTheme instead of useTheme?](#56-when-do-you-use-withtheme-instead-of-usetheme)
- [57: What is ThemeConsumer for?](#57-what-is-themeconsumer-for)
- [58: What happens when you nest two ThemeProviders?](#58-what-happens-when-you-nest-two-themeproviders)
- [59: How do Pane elevation and hoverElevation work?](#59-how-do-pane-elevation-and-hoverelevation-work)
- [60: How do you build a Dialog with a form?](#60-how-do-you-build-a-dialog-with-a-form)
- [61: How do you open a Popover on hover for extra help text?](#61-how-do-you-open-a-popover-on-hover-for-extra-help-text)
- [62: How do you build a multi-select list with Menu.OptionsGroup?](#62-how-do-you-build-a-multi-select-list-with-menuoptionsgroup)
- [63: How do you control a Select element?](#63-how-do-you-control-a-select-element)
- [64: How do you show a count next to a Tab?](#64-how-do-you-show-a-count-next-to-a-tab)
- [65: How do you pass options to a toast?](#65-how-do-you-pass-options-to-a-toast)
- [66: How do you remove one toast or clear all toasts?](#66-how-do-you-remove-one-toast-or-clear-all-toasts)
- [67: How do you put a Tooltip on a disabled Button?](#67-how-do-you-put-a-tooltip-on-a-disabled-button)
- [68: How do you open a SideSheet?](#68-how-do-you-open-a-sidesheet)
- [69: How do you stop a SideSheet from closing when there are unsaved changes?](#69-how-do-you-stop-a-sidesheet-from-closing-when-there-are-unsaved-changes)
- [70: How do you build a basic Table?](#70-how-do-you-build-a-basic-table)
- [71: How do you make Table rows selectable?](#71-how-do-you-make-table-rows-selectable)
- [72: What are SearchTableHeaderCell and SelectMenuCell for?](#72-what-are-searchtableheadercell-and-selectmenucell-for)
- [73: What is EditableCell?](#73-what-is-editablecell)
- [74: How do you virtualize a long Table?](#74-how-do-you-virtualize-a-long-table)
- [75: How do you use Combobox for a searchable list?](#75-how-do-you-use-combobox-for-a-searchable-list)
- [76: How do you load Combobox items from an API?](#76-how-do-you-load-combobox-items-from-an-api)
- [77: How does Autocomplete relate to Combobox?](#77-how-does-autocomplete-relate-to-combobox)
- [78: How do you use TagInput for multiple values?](#78-how-do-you-use-taginput-for-multiple-values)
- [79: How do you accept files with FileUploader?](#79-how-do-you-accept-files-with-fileuploader)
- [80: How do you compute totalPages when the data comes from a server?](#80-how-do-you-compute-totalpages-when-the-data-comes-from-a-server)
- [81: What is CornerDialog and when do you use it?](#81-what-is-cornerdialog-and-when-do-you-use-it)
- [82: How do you make a RadioGroup required in a form?](#82-how-do-you-make-a-radiogroup-required-in-a-form)
- [83: How do you show a loading Button?](#83-how-do-you-show-a-loading-button)
- [84: How do you show a validation message on a Textarea?](#84-how-do-you-show-a-validation-message-on-a-textarea)
- [85: How do you hide the close button and cancel button on a Dialog?](#85-how-do-you-hide-the-close-button-and-cancel-button-on-a-dialog)
- [86: What are Positioner and Portal used for?](#86-what-are-positioner-and-portal-used-for)
- [87: What is Overlay?](#87-what-is-overlay)
- [88: How do you test a Dialog with React Testing Library?](#88-how-do-you-test-a-dialog-with-react-testing-library)
- [89: What is SelectMenu and where does it appear?](#89-what-is-selectmenu-and-where-does-it-appear)
- [90: How do you show a loading state inside a Pane?](#90-how-do-you-show-a-loading-state-inside-a-pane)
- [91: How do you use Heading, Paragraph and Link for a content page?](#91-how-do-you-use-heading-paragraph-and-link-for-a-content-page)
- [92: How do you show a count Badge on an icon button?](#92-how-do-you-show-a-count-badge-on-an-icon-button)
- [93: How does Avatar handle a missing image?](#93-how-does-avatar-handle-a-missing-image)
- [94: What is CornerDialog's difference from toaster?](#94-what-is-cornerdialogs-difference-from-toaster)
- [95: How do you show a search empty state?](#95-how-do-you-show-a-search-empty-state)
- [96: How do you use Spinner with Button for a long action?](#96-how-do-you-use-spinner-with-button-for-a-long-action)
- [97: How do you structure a page with Evergreen layout components?](#97-how-do-you-structure-a-page-with-evergreen-layout-components)
- [98: Which Evergreen components can you use without the ThemeProvider?](#98-which-evergreen-components-can-you-use-without-the-themeprovider)
- [99: How do you use Evergreen in a Next.js App Router project?](#99-how-do-you-use-evergreen-in-a-nextjs-app-router-project)
- [100: How do you get tree shaking with Evergreen in Vite or webpack?](#100-how-do-you-get-tree-shaking-with-evergreen-in-vite-or-webpack)

### Advanced Questions (101-150)

- [101: How does ui-box turn style props into CSS?](#101-how-does-ui-box-turn-style-props-into-css)
- [102: Why did Evergreen 7 drop glamor and classicTheme?](#102-why-did-evergreen-7-drop-glamor-and-classictheme)
- [103: What does mergeTheme do with arrays?](#103-what-does-mergetheme-do-with-arrays)
- [104: How do you extract Evergreen styles for server-side rendering?](#104-how-do-you-extract-evergreen-styles-for-server-side-rendering)
- [105: What does autoHydrate do on the client?](#105-what-does-autohydrate-do-on-the-client)
- [106: What does the nonce option do in extractStyles?](#106-what-does-the-nonce-option-do-in-extractstyles)
- [107: How do you run Evergreen in a React 19 project?](#107-how-do-you-run-evergreen-in-a-react-19-project)
- [108: Why can a ThemeProvider value cause unnecessary renders?](#108-why-can-a-themeprovider-value-cause-unnecessary-renders)
- [109: How does the toaster work outside React components?](#109-how-does-the-toaster-work-outside-react-components)
- [110: How do StackingOrder values affect layering?](#110-how-do-stackingorder-values-affect-layering)
- [111: How do Dialog and Popover manage focus?](#111-how-do-dialog-and-popover-manage-focus)
- [112: How does Table.VirtualBody trade memory for scroll speed?](#112-how-does-tablevirtualbody-trade-memory-for-scroll-speed)
- [113: What are the package build outputs and which one should you use?](#113-what-are-the-package-build-outputs-and-which-one-should-you-use)
- [114: Why does the Combobox behavior depend on downshift?](#114-why-does-the-combobox-behavior-depend-on-downshift)
- [115: How does SideSheet manage focus and scroll?](#115-how-does-sidesheet-manage-focus-and-scroll)
- [116: What should you check for accessibility in Evergreen?](#116-what-should-you-check-for-accessibility-in-evergreen)
- [117: How do Table cells handle keyboard arrows?](#117-how-do-table-cells-handle-keyboard-arrows)
- [118: What does configureSafeHref do?](#118-what-does-configuresafehref-do)
- [119: What breaks when you migrate from Evergreen 6 to 7?](#119-what-breaks-when-you-migrate-from-evergreen-6-to-7)
- [120: How do you migrate away from Evergreen one screen at a time?](#120-how-do-you-migrate-away-from-evergreen-one-screen-at-a-time)
- [121: How do you assess the maintenance risk of Evergreen before you adopt it?](#121-how-do-you-assess-the-maintenance-risk-of-evergreen-before-you-adopt-it)
- [122: When should you choose Evergreen over a Radix-based library?](#122-when-should-you-choose-evergreen-over-a-radix-based-library)
- [123: How do you theme several brands in one app?](#123-how-do-you-theme-several-brands-in-one-app)
- [124: How do you debug a style that Evergreen does not apply?](#124-how-do-you-debug-a-style-that-evergreen-does-not-apply)
- [125: How do you keep a 10,000-row table responsive?](#125-how-do-you-keep-a-10000-row-table-responsive)
- [126: How do you avoid a Dialog appearing behind a Popover?](#126-how-do-you-avoid-a-dialog-appearing-behind-a-popover)
- [127: How do you migrate a Dialog-based confirm flow to a promise?](#127-how-do-you-migrate-a-dialog-based-confirm-flow-to-a-promise)
- [128: How do you fix an SSR hydration mismatch with Evergreen?](#128-how-do-you-fix-an-ssr-hydration-mismatch-with-evergreen)
- [129: Can you show a toast from a server component?](#129-can-you-show-a-toast-from-a-server-component)
- [130: What should you watch for when you upgrade React 17 to 18 with Evergreen?](#130-what-should-you-watch-for-when-you-upgrade-react-17-to-18-with-evergreen)
- [131: What are Evergreen's codemods?](#131-what-are-evergreens-codemods)
- [132: How do you type a custom theme in TypeScript?](#132-how-do-you-type-a-custom-theme-in-typescript)
- [133: What should you do about hoverElevation?](#133-what-should-you-do-about-hoverelevation)
- [134: How do you lazy load heavy Evergreen components?](#134-how-do-you-lazy-load-heavy-evergreen-components)
- [135: How do you audit Evergreen's bundle size?](#135-how-do-you-audit-evergreens-bundle-size)
- [136: How do you test Combobox with user-event?](#136-how-do-you-test-combobox-with-user-event)
- [137: How do you change Evergreen's default labels for other languages?](#137-how-do-you-change-evergreens-default-labels-for-other-languages)
- [138: What are the trade-offs of runtime CSS-in-JS in Evergreen?](#138-what-are-the-trade-offs-of-runtime-css-in-js-in-evergreen)
- [139: How do you import icons without pulling in every icon?](#139-how-do-you-import-icons-without-pulling-in-every-icon)
- [140: When would you choose Evergreen for a new enterprise dashboard?](#140-when-would-you-choose-evergreen-for-a-new-enterprise-dashboard)
- [141: How do you move from classicTheme to the default theme in v7?](#141-how-do-you-move-from-classictheme-to-the-default-theme-in-v7)
- [142: What happens to overrides that target glamor class names?](#142-what-happens-to-overrides-that-target-glamor-class-names)
- [143: What should a reviewer check when a PR adds evergreen-ui?](#143-what-should-a-reviewer-check-when-a-pr-adds-evergreen-ui)
- [144: How do you replace the removed SegmentedControl?](#144-how-do-you-replace-the-removed-segmentedcontrol)
- [145: How do you keep long text from breaking a Table layout?](#145-how-do-you-keep-long-text-from-breaking-a-table-layout)
- [146: How do you make Table rows accessible to keyboard users?](#146-how-do-you-make-table-rows-accessible-to-keyboard-users)
- [147: How do you connect Evergreen inputs to React Hook Form?](#147-how-do-you-connect-evergreen-inputs-to-react-hook-form)
- [148: How do you debounce a search that calls an API for a Combobox?](#148-how-do-you-debounce-a-search-that-calls-an-api-for-a-combobox)
- [149: How do you add a dark theme with Evergreen?](#149-how-do-you-add-a-dark-theme-with-evergreen)
- [150: What is the key takeaway for an interview answer about Evergreen?](#150-what-is-the-key-takeaway-for-an-interview-answer-about-evergreen)

---

# Easy Questions (1-50)

## 1: What is Evergreen UI and who maintains it?

Evergreen UI is a React component library built by Segment. It ships a set of styled primitives such as buttons, text inputs, tables, dialogs, side sheets and toasts, plus a theme object that controls colors, spacing and typography. The package name on npm is `evergreen-ui`, and the source is in the `segmentio/evergreen` repository on GitHub. Segment describes it as a UI kit for enterprise web products.

## 2: How do you install Evergreen UI and which React versions does it support?

Install it with npm or yarn. The package lists React 16.8, 17 and 18 as peer dependencies, so React 19 is outside the declared peer range and npm will report a peer conflict.

```bash
npm install evergreen-ui
# or
yarn add evergreen-ui
```

I could not confirm a recent release date or commit activity from the GitHub page, so check the repository before you pick it for a new project.

## 3: What does the Pane component do?

`Pane` is a plain `div` with styling props. You use it for containers, cards and layout blocks, and you control its background, border, padding, flex layout and elevation through props rather than CSS classes. `Card` is a related export from the same module. Use `Pane` when you need a general-purpose box.

```tsx
import { Pane, Text } from "evergreen-ui";

export function Panel() {
  return (
    <Pane background="tint1" border padding={16} elevation={1}>
      <Text>Project summary</Text>
    </Pane>
  );
}
```

## 4: What is ui-box and how does it relate to Evergreen?

`ui-box` is the styling engine that Segment wrote for its own libraries. Evergreen components accept style props such as `padding`, `display`, `background` and `color` because they build on `ui-box`. Evergreen 7 dropped the older `glamor` CSS library in favor of this approach. You rarely import `ui-box` directly, but it matters when you read the source or debug generated class names.

## 5: How do you wrap an app in ThemeProvider?

`ThemeProvider` is a React context provider. You pass a complete theme object to its `value` prop so every Evergreen component under it reads the same tokens. Most apps pass the default theme, or a copy of it with overrides.

```tsx
import { ThemeProvider, defaultTheme } from "evergreen-ui";

export function App({ children }: { children: React.ReactNode }) {
  return <ThemeProvider value={defaultTheme}>{children}</ThemeProvider>;
}
```

## 6: What does mergeTheme do?

`mergeTheme(destinationTheme, sourceTheme)` deep-merges two theme objects and returns a new object. It uses lodash `merge` internally and does not change either input. You use it to override a few tokens or component styles while keeping the rest of the default theme.

```tsx
import { mergeTheme, defaultTheme } from "evergreen-ui";

const brandTheme = mergeTheme(defaultTheme, {
  colors: {
    ...defaultTheme.colors,
    brand: "#0b6e4f",
  },
});
```

## 7: What is defaultTheme?

`defaultTheme` is the built-in theme object that Evergreen ships. It holds tokens such as colors, spacing, font sizes, shadows and the per-component style functions that Button, Alert and other components read. Treat it as read-only and build your own theme with `mergeTheme`.

## 8: How do you set a background, padding and border on a Pane?

Pass the style values as props. `background` accepts a theme token name such as `tint1` or a plain CSS color. `padding` and `border` take numbers or strings in the same way as other ui-box components.

```tsx
import { Pane } from "evergreen-ui";

export function Callout() {
  return (
    <Pane background="tint2" padding={24} borderTop>
      Notice
    </Pane>
  );
}
```

## 9: What are the common Button appearances?

Button supports the `appearance` prop. The default theme defines `default`, `primary` and `minimal` appearances. `default` is the standard outlined button, `primary` is the filled call-to-action style, and `minimal` has no border for low-emphasis actions.

```tsx
import { Button } from "evergreen-ui";

export function Actions() {
  return (
    <>
      <Button appearance="primary">Save</Button>
      <Button>Cancel</Button>
      <Button appearance="minimal">Learn more</Button>
    </>
  );
}
```

## 10: What intents does Evergreen define?

Intents set the semantic color of a component. The `Intent` constant has four values: `none`, `success`, `warning` and `danger`. Components such as Button, Alert, Toast and Dialog accept an `intent` prop with these values, so you can keep the meaning of a color the same across the app.

## 11: How do you create a primary Button?

Use `appearance="primary"`. You can combine it with `intent` to change the color, for example `intent="success"` for a confirm action.

```tsx
import { Button } from "evergreen-ui";

export function Confirm() {
  return (
    <Button
      appearance="primary"
      intent="success"
      onClick={() => console.log("saved")}
    >
      Confirm
    </Button>
  );
}
```

## 12: How do you make a danger Button?

Set `intent="danger"` on the Button. Pair it with `appearance="primary"` when the destructive action needs strong emphasis, such as a delete button in a confirmation step.

```tsx
import { Button } from "evergreen-ui";

export function DeleteButton({ onDelete }: { onDelete: () => void }) {
  return (
    <Button appearance="primary" intent="danger" onClick={onDelete}>
      Delete project
    </Button>
  );
}
```

## 13: What is the difference between Button and IconButton?

`Button` shows a text label, with optional icons before or after the text. `IconButton` shows only an icon. Its `icon` prop takes an icon component such as `CrossIcon`, and you must add an accessible name with `aria-label` because screen readers cannot read a missing label. Use `IconButton` for toolbars and compact actions, and always give it an `aria-label`.

```tsx
import { IconButton, CrossIcon } from "evergreen-ui";

export function CloseIcon({ onClose }: { onClose: () => void }) {
  return <IconButton icon={CrossIcon} aria-label="Close" onClick={onClose} />;
}
```

## 14: How do you show an icon in a Button?

Use the `iconBefore` or `iconAfter` props on Button. Import an icon component from Evergreen, such as `PlusIcon`, and pass it as the prop value.

```tsx
import { Button, PlusIcon } from "evergreen-ui";

export function NewItem() {
  return <Button iconBefore={PlusIcon}>New item</Button>;
}
```

## 15: What is Text and how is it different from Paragraph?

`Text` is meant for inline text with the theme's body typography, and it takes a `size` prop. `Paragraph` is the block-level counterpart for body copy. Use `Paragraph` for paragraphs and `Text` inside a sentence or label.

## 16: What do Heading and Strong do?

`Heading` applies the theme's heading typography and takes a `size` prop to choose the scale. `Strong` is the bold text export for emphasis. Typography components do not decide the document outline for you, so keep heading levels in order on the page for screen readers.

## 17: What are Badge and Pill used for?

`Badge` shows a short status or count with a colored background. Its `color` prop picks the palette color, and `isInteractive` makes it behave like a clickable element. `Pill` is a related export for rounded labels, so check its props in your installed version before you rely on them.

## 18: How do you show a status with StatusIndicator?

`StatusIndicator` shows a small colored dot with an optional label, which works well for online and offline states in lists. Pick the color with the `color` prop, and put the text label next to the indicator so the meaning does not depend on color alone.

```tsx
import { StatusIndicator } from "evergreen-ui";

export function ServiceStatus() {
  return <StatusIndicator color="success">Operational</StatusIndicator>;
}
```

## 19: What is Alert and how do you pick an intent?

`Alert` is a block-level message with a title and optional description. It takes an `intent` prop, and you should match the intent to the message: `success` for completed work, `warning` for something the user should check, and `danger` for an error that blocks the task.

```tsx
import { Alert } from "evergreen-ui";

export function SaveError() {
  return (
    <Alert intent="danger" title="Save failed">
      Check your network connection and try again.
    </Alert>
  );
}
```

## 20: What is InlineAlert?

`InlineAlert` is a compact message for form fields and small areas, without the larger block layout of `Alert`. Use it next to the control it refers to, such as under a form field, and keep the text short.

## 21: What does Spinner do?

`Spinner` shows a loading indicator. It takes a `size` prop and an optional `delay` in milliseconds, so the spinner does not flash on fast requests. Use it inside a button or a panel while data is loading, and pair it with text if the wait is long.

## 22: What is the Tooltip component?

`Tooltip` shows a small label when the user hovers or focuses its child. You pass the text in the `content` prop, and the child is the element that triggers it. Put tooltips on icon-only controls to explain what they do, and do not put essential content inside them because they can be missed.

```tsx
import { Tooltip, IconButton, ShareIcon } from "evergreen-ui";

export function Share() {
  return (
    <Tooltip content="Share this page">
      <IconButton icon={ShareIcon} aria-label="Share" />
    </Tooltip>
  );
}
```

## 23: How do you use TextInput with a label?

Use `TextInputField` when you want a label, hint and validation message around the input. `TextInput` is the bare input element. `TextInputField` takes a `label` prop and wraps the input in a `FormField`.

```tsx
import { TextInputField } from "evergreen-ui";

export function EmailField() {
  return (
    <TextInputField label="Email" type="email" placeholder="you@example.com" />
  );
}
```

## 24: What is TextInputField?

`TextInputField` combines a `FormField` label, the input and a validation message into one component. It saves you from wiring the label and error text yourself. Use it for typical form rows, and use the bare `TextInput` inside custom layouts.

## 25: What does Checkbox do?

`Checkbox` is a labeled checkbox. You pass the text as `label` and control its state with `checked` and `onChange`, or use `defaultChecked` for an uncontrolled version. It is a native input under the hood, so keyboard and screen reader behavior follows the browser's checkbox semantics.

```tsx
import { Checkbox } from "evergreen-ui";
import { useState } from "react";

export function Terms() {
  const [accepted, setAccepted] = useState(false);
  return (
    <Checkbox
      label="I accept the terms"
      checked={accepted}
      onChange={(e) => setAccepted(e.target.checked)}
    />
  );
}
```

## 26: How do you use Radio and RadioGroup?

`RadioGroup` takes an `options` array of `{ label, value, isDisabled }` objects and renders one radio per option. It has its own `value`, `defaultValue`, `onChange` and `label` props, so you do not need to wire each radio by hand. Use it when the options fit in a list and the user picks exactly one.

```tsx
import { RadioGroup } from "evergreen-ui";
import { useState } from "react";

const plans = [
  { label: "Starter", value: "starter" },
  { label: "Team", value: "team" },
  { label: "Enterprise", value: "enterprise", isDisabled: true },
];

export function PlanPicker() {
  const [plan, setPlan] = useState("starter");
  return (
    <RadioGroup
      label="Plan"
      options={plans}
      value={plan}
      onChange={(e) => setPlan(e.target.value)}
    />
  );
}
```

## 27: What is Switch?

`Switch` is a labeled on-off control for settings that take effect at once. It is controlled with `checked` and `onChange`, and it supports `disabled` and `isInvalid`. Use a Checkbox when the choice is part of a form submit, and a Switch when the change applies immediately.

## 28: What is Select and how do you use it?

`Select` is a styled native select element. You pass the `<option>` elements as children, and you control the value with `value` and `onChange`. `SelectField` wraps the select with a label and message, the same way `TextInputField` wraps `TextInput`.

```tsx
import { SelectField } from "evergreen-ui";

export function CountryField() {
  return (
    <SelectField label="Country" defaultValue="de">
      <option value="de">Germany</option>
      <option value="ge">Georgia</option>
    </SelectField>
  );
}
```

## 29: What is Textarea?

`Textarea` is the multi-line input in the same style as `TextInput`. `TextareaField` adds the label, hint and validation message in one component, which is the usual choice for form rows. Use it for comments, notes and free text fields.

## 30: What does Avatar show?

`Avatar` shows a user picture from the `src` prop. When no image is given, it falls back to initials generated from the `name` prop, and the `hashValue` and `color` props help keep the same person's color consistent across the app. Use it in lists, headers and comment threads.

## 31: How do you build tabs with Tablist and Tab?

Wrap a set of `Tab` elements in `Tablist`, and mark the active one with `isSelected`. Each `Tab` takes an `onSelect` handler, so you update your own state to show the matching panel. Evergreen does not render the panels for you.

```tsx
import { Tablist, Tab } from "evergreen-ui";
import { useState } from "react";

const tabs = ["Overview", "Members", "Billing"];

export function ProjectTabs() {
  const [selected, setSelected] = useState(0);
  return (
    <Tablist>
      {tabs.map((label, index) => (
        <Tab
          key={label}
          isSelected={index === selected}
          onSelect={() => setSelected(index)}
        >
          {label}
        </Tab>
      ))}
    </Tablist>
  );
}
```

## 32: What is Group used for?

`Group` joins several controls, usually Buttons, into one visual row with shared borders. It takes `children`, `className` and a `size` prop. Use it for segmented actions such as a set of view toggles, and put it around the buttons instead of spacing them by hand.

## 33: How do you use the Icon component?

`Icon` is the wrapper that renders an icon component with the theme's color and size rules. You pass an icon component such as `CrossIcon` to the `icon` prop, and you can set `color`, `size` and `title` on it. Use it when you need an icon outside a Button, for example next to a heading.

```tsx
import { Icon, WarningSignIcon } from "evergreen-ui";

export function WarningMark() {
  return <Icon icon={WarningSignIcon} size={16} />;
}
```

## 34: What is Dialog?

`Dialog` is a modal window with a title, body content and confirm and cancel buttons. You show it with `isShown`. Its `onConfirm` and `onCancel` handlers receive a `close` function, and `onCloseComplete` runs after the exit transition, which is where the parent clears its state. Use it for decisions that need the user's full attention, such as deleting a record.

```tsx
import { Dialog } from "evergreen-ui";

export function DeleteDialog({
  isShown,
  onClose,
  onConfirm,
}: {
  isShown: boolean;
  onClose: () => void;
  onConfirm: () => void;
}) {
  return (
    <Dialog
      isShown={isShown}
      title="Delete project?"
      intent="danger"
      confirmLabel="Delete"
      onConfirm={(close) => {
        onConfirm();
        close();
      }}
      onCancel={(close) => close()}
      onCloseComplete={onClose}
    >
      This removes the project and all of its files.
    </Dialog>
  );
}
```

## 35: What is EmptyState and when do you use it?

`EmptyState` fills an area that has no data yet. It takes a `title`, a `description`, an `icon` and call-to-action props such as `primaryCta`. Use it on first-run screens and empty lists, so the user sees what to do next instead of a blank panel.

## 36: How do you build a dropdown menu with Menu?

`Menu` is a list container with `Menu.Group`, `Menu.Item` and `Menu.Divider` children. Each `Menu.Item` takes an `onSelect` handler and an optional `icon`. You place the menu inside a `Popover`, which opens it from a trigger.

```tsx
import { Menu, Popover, Button } from "evergreen-ui";

export function ProjectMenu() {
  return (
    <Popover
      position="bottom-left"
      content={({ close }) => (
        <Menu>
          <Menu.Group>
            <Menu.Item
              onSelect={() => {
                console.log("rename");
                close();
              }}
            >
              Rename
            </Menu.Item>
            <Menu.Item
              onSelect={() => {
                console.log("duplicate");
                close();
              }}
            >
              Duplicate
            </Menu.Item>
          </Menu.Group>
          <Menu.Divider />
          <Menu.Item
            intent="danger"
            onSelect={() => {
              console.log("delete");
              close();
            }}
          >
            Delete
          </Menu.Item>
        </Menu>
      )}
    >
      <Button>Actions</Button>
    </Popover>
  );
}
```

## 37: What is Popover?

`Popover` shows floating content next to its child. Its `content` prop can be a node or a function that receives `{ close }`, and `position` sets the side it opens on. The default `trigger` is `click`, and `trigger="hover"` opens it on hover instead.

## 38: What does Pagination do?

`Pagination` renders page controls for a list. You pass the current `page` and `totalPages`, then handle the change in `onPageChange`, `onNextPage` or `onPreviousPage`. Keep the page number in your own state or the URL so the list stays correct when the user reloads.

```tsx
import { Pagination } from "evergreen-ui";
import { useState } from "react";

export function Results({ totalPages }: { totalPages: number }) {
  const [page, setPage] = useState(1);
  return (
    <Pagination page={page} totalPages={totalPages} onPageChange={setPage} />
  );
}
```

## 39: What are minorScale and majorScale?

They are helper functions for spacing that follow the Evergreen grid. `minorScale(x)` returns `x * 4` and `majorScale(x)` returns `x * 8`, and both throw a `TypeError` for non-integer input. Use them when you need a pixel value in your own styles that matches the rest of the layout.

```tsx
import { minorScale, majorScale } from "evergreen-ui";

const gap = majorScale(2); // 16
const inset = minorScale(3); // 12
```

## 40: How do you show a file picker?

`FilePicker` is a file input with Evergreen styling. It takes the usual `accept`, `multiple` and `disabled` props, and it calls `onChange` with the chosen files. Use it for a single control, and use `FileUploader` when you need drag and drop with a list of files.

## 41: What is Link?

`Link` is the styled anchor element from the typography set. Pass `href` and the link text as children, and use the same component across the app so link colors and focus styles match. For navigation inside a single-page app, use your router's link component instead.

## 42: What are Code and Pre?

`Code` renders inline code and `Pre` renders a block of preformatted code, both with the theme's monospace font and background. Use them in documentation pages and help text. They do not highlight syntax, so pair them with a highlighter library if you need colors.

## 43: What are UnorderedList, OrderedList and ListItem?

They are the list typography components. `UnorderedList` and `OrderedList` render the list containers, and `ListItem` renders each item with the theme's spacing. Use them for help text and content pages so lists match the rest of the Evergreen typography.

## 44: What is FormField?

`FormField` is the shared wrapper for labels, descriptions, hints and validation messages. It takes `label`, `labelFor`, `isRequired`, `description`, `hint` and `validationMessage` props. Use it when you need a custom input, such as a date picker, that should still look like the other fields.

```tsx
import { FormField } from "evergreen-ui";

export function StartDateField() {
  return (
    <FormField
      label="Start date"
      labelFor="start-date"
      hint="Format: YYYY-MM-DD"
      isRequired
    >
      <input id="start-date" type="date" />
    </FormField>
  );
}
```

## 45: How do you show a success, warning or error message with the toaster?

`toaster` is a shared object with `notify`, `success`, `warning` and `danger` methods. Each method takes a title and an optional settings object, and it shows a toast that sets its intent for you. Use the toaster for short messages after an action completes, and use `Alert` for messages that stay on the page.

```tsx
import { toaster } from "evergreen-ui";

export function notifySaved() {
  toaster.success("Changes saved");
}

export function notifyFailed() {
  toaster.danger("Could not save changes");
}
```

## 46: What is Pulsar?

`Pulsar` renders an animated marker that draws the eye to one spot, such as an unread indicator on an icon. It takes `size` and `position` props. Use it sparingly, because constant motion on a page is distracting.

## 47: What is Stack and where does it fit?

`Stack` sets a stacking context for layered UI such as overlays and toasts. It takes a `value` prop from `StackingOrder`, so nested layers keep their z-order without you picking numbers by hand. Most apps never need it directly, because Evergreen components wrap their own layers.

## 48: What is Checkbox indeterminate state?

`Checkbox` accepts an `indeterminate` prop that shows a dash instead of a check mark. Use it on a parent checkbox when only some child items are selected. Keep `checked` false in that state, and let the parent's click handler set all children at once.

```tsx
import { Checkbox } from "evergreen-ui";

export function SelectAll({
  someSelected,
  allSelected,
  onToggle,
}: {
  someSelected: boolean;
  allSelected: boolean;
  onToggle: () => void;
}) {
  return (
    <Checkbox
      label="Select all"
      checked={allSelected}
      indeterminate={someSelected && !allSelected}
      onChange={onToggle}
    />
  );
}
```

## 49: What is the Tooltip difference from Popover?

`Tooltip` shows a short text label, uses the `content` prop, and opens on hover or focus. `Popover` shows any node or a function that receives `close`, and it opens on click by default. Use Tooltip for labels and Popover for menus and forms.

## 50: What do Badge and StatusIndicator have in common?

Both show a small visual status next to other content. `Badge` is a labeled chip with a palette `color`, and `StatusIndicator` is a colored dot with a text label and a `dotSize` prop. Pick one per context: Badge for counts and tags, StatusIndicator for a live state such as service health.

# Moderate Questions (51-100)

## 51: How do you show a validation error on a text field?

Pass `isInvalid` to the input and put the message in `validationMessage` on `TextInputField`. The field then shows the error state and the message under the input. Keep the message short and tell the user how to fix the problem, not only that it failed.

```tsx
import { TextInputField } from "evergreen-ui";

export function NameField({ error }: { error?: string }) {
  return (
    <TextInputField
      label="Project name"
      isInvalid={Boolean(error)}
      validationMessage={error}
      required
    />
  );
}
```

## 52: How do you lay out children in a row with Pane?

Set `display="flex"` on the Pane and use the flex style props, such as `alignItems` and `justifyContent`. Pane accepts the same layout props as other ui-box components, so you do not need a separate CSS file for simple rows. For larger page layouts, nest Panes and keep each level focused on one job.

```tsx
import { Pane, Heading, Button } from "evergreen-ui";

export function PageHeader() {
  return (
    <Pane
      display="flex"
      alignItems="center"
      justifyContent="space-between"
      padding={16}
    >
      <Heading size={600}>Projects</Heading>
      <Button appearance="primary">New project</Button>
    </Pane>
  );
}
```

## 53: How do you override part of the default theme with mergeTheme?

Call `mergeTheme(defaultTheme, overrides)` and pass the result to `ThemeProvider`. Only the keys you give are replaced, and nested objects are merged, so you do not need to copy the whole theme. Keep the overrides in one module so the brand values live in one place.

```tsx
// theme.ts
import { defaultTheme, mergeTheme } from "evergreen-ui";

export const theme = mergeTheme(defaultTheme, {
  components: {
    Button: {
      baseStyle: {
        borderRadius: "4px",
      },
    },
  },
});
```

## 54: How do you add a custom Button appearance through the theme?

Each component in the theme has an `appearances` map, and a Button appearance is a style function or object keyed by name. You add your own key with `mergeTheme`, then use it through the `appearance` prop. Check the exact function signature in `defaultTheme` for your version, because the function receives the theme and the component props.

```tsx
import { defaultTheme, mergeTheme } from "evergreen-ui";

export const theme = mergeTheme(defaultTheme, {
  components: {
    Button: {
      appearances: {
        ghostDanger: {
          color: "#b42318",
          backgroundColor: "transparent",
        },
      },
    },
  },
});

// <Button appearance="ghostDanger">Remove</Button>
```

## 55: How do you read the theme inside your own component?

Use the `useTheme` hook. It returns the current theme object from the nearest `ThemeProvider`, so you can reuse Evergreen's colors and spacing in your own styled elements. Read tokens from the theme instead of hard-coding hex values, so a theme change updates your component too.

```tsx
import { useTheme } from "evergreen-ui";

export function ColorSwatch() {
  const theme = useTheme();
  return <span style={{ color: theme.colors.gray900 }}>Preview</span>;
}
```

## 56: When do you use withTheme instead of useTheme?

`withTheme` is a higher-order component that passes the theme as a prop to a class component or to an older component that cannot call hooks. New function components should use `useTheme`. You will meet `withTheme` mostly in older code that Evergreen 5 and 6 projects still contain.

## 57: What is ThemeConsumer for?

`ThemeConsumer` is the render-prop form of the theme context. It hands the theme to a function child, which is useful when a class component or a render callback needs the theme and cannot use `useTheme`. In new function components, `useTheme` is shorter and easier to read.

## 58: What happens when you nest two ThemeProviders?

The inner `ThemeProvider` replaces the outer value for its subtree, because the provider passes its `value` through React context. It does not merge the two themes. If you want the inner theme to keep the outer overrides, build it with `mergeTheme(outerTheme, innerOverrides)` before you pass it in.

## 59: How do Pane elevation and hoverElevation work?

`elevation` sets the shadow of a Pane from level 0 to 4. `hoverElevation` and `activeElevation` change the shadow on hover and press, which gives cards a clear hover state without custom CSS. The Evergreen source marks `hoverElevation` as a prop that might be deprecated, so check the typings before you depend on it.

```tsx
import { Pane } from "evergreen-ui";

export function ProjectCard({ children }: { children: React.ReactNode }) {
  return (
    <Pane elevation={1} hoverElevation={2} padding={16} background="white">
      {children}
    </Pane>
  );
}
```

## 60: How do you build a Dialog with a form?

Keep the form state in the parent, and call your submit logic from the Dialog's `onConfirm` handler. Pass `isConfirmLoading` while the request runs and `isConfirmDisabled` when the form is invalid. Close the dialog only after the request succeeds, so the user does not lose their input on an error.

```tsx
import { Dialog, TextInputField } from "evergreen-ui";
import { useState } from "react";

export function RenameDialog({
  isShown,
  onClose,
  onSave,
}: {
  isShown: boolean;
  onClose: () => void;
  onSave: (name: string) => Promise<void>;
}) {
  const [name, setName] = useState("");
  const [saving, setSaving] = useState(false);

  return (
    <Dialog
      isShown={isShown}
      title="Rename project"
      confirmLabel="Save"
      isConfirmLoading={saving}
      isConfirmDisabled={name.trim() === ""}
      onConfirm={async (close) => {
        setSaving(true);
        await onSave(name);
        setSaving(false);
        close();
      }}
      onCloseComplete={onClose}
    >
      <TextInputField
        label="Name"
        value={name}
        onChange={(e: React.ChangeEvent<HTMLInputElement>) =>
          setName(e.target.value)
        }
      />
    </Dialog>
  );
}
```

## 61: How do you open a Popover on hover for extra help text?

Set `trigger="hover"` on `Popover`, and pass the help text as `content`. Hover popovers are invisible to keyboard users, so make the trigger a focusable element and keep the important information visible on the page too. Use a Tooltip for very short labels.

## 62: How do you build a multi-select list with Menu.OptionsGroup?

`Menu.OptionsGroup` renders a list of selectable options with a `title`, an `options` array, a `selected` value and an `onChange` handler. Use it for filter menus where the user chooses one or more values. Keep the selected values in your own state so the menu stays in sync with the list it filters.

## 63: How do you control a Select element?

Pass `value` and `onChange` to keep the Select in React state. `onChange` gets the native change event, so read `e.target.value`. Avoid mixing `value` and `defaultValue` on the same element, which makes the control uncontrolled or controlled depending on the prop you read.

```tsx
import { Select } from "evergreen-ui";
import { useState } from "react";

export function RoleSelect() {
  const [role, setRole] = useState("viewer");
  return (
    <Select
      value={role}
      onChange={(e: React.ChangeEvent<HTMLSelectElement>) =>
        setRole(e.target.value)
      }
    >
      <option value="viewer">Viewer</option>
      <option value="editor">Editor</option>
    </Select>
  );
}
```

## 64: How do you show a count next to a Tab?

Put a `Badge` inside the `Tab` children, and update the count from your data. Keep the count short, such as a number, so the tab width stays stable. Read the count from the same source as the list it describes, so the two never disagree.

## 65: How do you pass options to a toast?

`toaster.success`, `toaster.warning`, `toaster.danger` and `toaster.notify` all take a settings object as the second argument. The settings include `duration` in seconds, `hasCloseButton`, `description` and `id`. Pass an `id` when a repeated message should replace the earlier toast instead of stacking.

```tsx
import { toaster } from "evergreen-ui";

export function notifyUploaded(fileName: string) {
  toaster.success(`${fileName} uploaded`, {
    hasCloseButton: true,
    id: "upload-status",
  });
}
```

## 66: How do you remove one toast or clear all toasts?

Give the toast an `id` in its settings, then call `toaster.remove(id)` to remove only that toast. Call `toaster.closeAll()` to close every open toast, for example when the user leaves a page. Remove toasts by id instead of counting them, because other parts of the app may also show toasts.

```tsx
import { toaster } from "evergreen-ui";

export function startSync() {
  toaster.notify("Syncing your changes", { id: "sync-status" });
}

export function finishSync() {
  toaster.remove("sync-status");
  toaster.success("Sync complete");
}
```

## 67: How do you put a Tooltip on a disabled Button?

Disabled buttons do not fire mouse events in many browsers, so the Tooltip may not open. Wrap the Button in a `span` and put the Tooltip on the wrapper. Give the Button its own visible text as well, so the reason for the disabled state is not hidden in the tooltip alone.

```tsx
import { Tooltip, Button } from "evergreen-ui";

export function ExportButton({ canExport }: { canExport: boolean }) {
  return (
    <Tooltip content={canExport ? "Export as CSV" : "Add rows to export"}>
      <span>
        <Button disabled={!canExport}>Export</Button>
      </span>
    </Tooltip>
  );
}
```

## 68: How do you open a SideSheet?

Render `SideSheet` with `isShown` set from your state, and pass the content as children. Set `position` to `right` for a detail panel, and set `width` to control its size. Clear your state in `onCloseComplete`, so the panel finishes its exit animation first.

```tsx
import { SideSheet, Pane } from "evergreen-ui";

export function DetailSheet({
  isShown,
  onClose,
}: {
  isShown: boolean;
  onClose: () => void;
}) {
  return (
    <SideSheet
      isShown={isShown}
      position="right"
      width={480}
      onCloseComplete={onClose}
    >
      <Pane padding={24}>Order details</Pane>
    </SideSheet>
  );
}
```

## 69: How do you stop a SideSheet from closing when there are unsaved changes?

Pass an `onBeforeClose` function to `SideSheet`. Return `false` from it to block the close, and let it return `true` when the user has no pending edits. Pair this with a confirm dialog so the user can choose to discard the changes.

```tsx
import { SideSheet } from "evergreen-ui";

export function EditSheet({
  isShown,
  isDirty,
  onClose,
  children,
}: {
  isShown: boolean;
  isDirty: boolean;
  onClose: () => void;
  children: React.ReactNode;
}) {
  return (
    <SideSheet
      isShown={isShown}
      onBeforeClose={() => !isDirty}
      onCloseComplete={onClose}
    >
      {children}
    </SideSheet>
  );
}
```

## 70: How do you build a basic Table?

Compose `Table` with `Table.Head`, `Table.TextHeaderCell`, `Table.Body`, `Table.Row` and `Table.TextCell`. Use the text variants for simple cells, and use the generic `Table.HeaderCell` and `Table.Cell` when you need custom content. The table stays a regular element tree, so each row can hold any React content.

```tsx
import { Table } from "evergreen-ui";

const users = [
  { id: 1, name: "Ada Lovelace", role: "Admin" },
  { id: 2, name: "Grace Hopper", role: "Editor" },
];

export function UsersTable() {
  return (
    <Table>
      <Table.Head>
        <Table.TextHeaderCell>Name</Table.TextHeaderCell>
        <Table.TextHeaderCell>Role</Table.TextHeaderCell>
      </Table.Head>
      <Table.Body>
        {users.map((user) => (
          <Table.Row key={user.id}>
            <Table.TextCell>{user.name}</Table.TextCell>
            <Table.TextCell>{user.role}</Table.TextCell>
          </Table.Row>
        ))}
      </Table.Body>
    </Table>
  );
}
```

## 71: How do you make Table rows selectable?

Set `isSelectable` on each `Table.Row`, and pass `isSelected` from your state. Use `onSelect` and `onDeselect` to update the state, and keep the selected ids in one place so bulk actions read the same data. The row also accepts `intent` and `appearance` for emphasis.

```tsx
import { Table } from "evergreen-ui";
import { useState } from "react";

export function SelectableRows({
  rows,
}: {
  rows: { id: string; name: string }[];
}) {
  const [selected, setSelected] = useState<string[]>([]);

  return (
    <Table>
      <Table.Body>
        {rows.map((row) => (
          <Table.Row
            key={row.id}
            isSelectable
            isSelected={selected.includes(row.id)}
            onSelect={() => setSelected((ids) => [...ids, row.id])}
            onDeselect={() =>
              setSelected((ids) => ids.filter((id) => id !== row.id))
            }
          >
            <Table.TextCell>{row.name}</Table.TextCell>
          </Table.Row>
        ))}
      </Table.Body>
    </Table>
  );
}
```

## 72: What are SearchTableHeaderCell and SelectMenuCell for?

`SearchTableHeaderCell` puts a search field in a table header, so the user can filter a column in place. `SelectMenuCell` shows a select menu inside a row, which suits per-row status or assignee changes. Both are exports of the table module, and you should read their typings in your installed version for the exact props.

## 73: What is EditableCell?

`Table.EditableCell` lets the user change a cell's value inline, such as a name or a quantity. Keep the saved value in your state or your server, and update it from the cell's change handler. Use it for quick edits, and use a Dialog or SideSheet for changes that need validation or several fields.

## 74: How do you virtualize a long Table?

Replace `Table.Body` with `Table.VirtualBody`, which renders only the rows near the viewport. Its props follow `react-tiny-virtual-list`, so you set `estimatedItemSize` for the average row height and `overscanCount` for the extra rows kept mounted. Set `allowAutoHeight` only when rows have variable heights, because it costs more work.

```tsx
import { Table } from "evergreen-ui";

export function LargeTable({ rows }: { rows: { id: string; name: string }[] }) {
  return (
    <Table>
      <Table.Head>
        <Table.TextHeaderCell>Name</Table.TextHeaderCell>
      </Table.Head>
      <Table.VirtualBody estimatedItemSize={40} overscanCount={5}>
        {rows.map((row) => (
          <Table.Row key={row.id} height={40}>
            <Table.TextCell>{row.name}</Table.TextCell>
          </Table.Row>
        ))}
      </Table.VirtualBody>
    </Table>
  );
}
```

## 75: How do you use Combobox for a searchable list?

Pass the `items` array, and use `itemToString` when the items are objects so the input can show a text label. Control the choice with `selectedItem` and `onChange`, or give a starting value with `initialSelectedItem`. Use `placeholder` for the empty state, and `openOnFocus` when the list should appear as soon as the user clicks in.

```tsx
import { Combobox } from "evergreen-ui";
import { useState } from "react";

const owners = [
  { id: "u1", name: "Ada Lovelace" },
  { id: "u2", name: "Grace Hopper" },
];

export function OwnerPicker() {
  const [owner, setOwner] = useState<(typeof owners)[number] | null>(null);

  return (
    <Combobox
      items={owners}
      itemToString={(item) => (item ? item.name : "")}
      selectedItem={owner}
      onChange={(item) => setOwner(item)}
      placeholder="Choose an owner"
      openOnFocus
    />
  );
}
```

## 76: How do you load Combobox items from an API?

Keep the fetched items in state, and pass them to `items`. Fetch in an effect or a data library, and show a loading state while the request runs. Combobox filters the array you give it, so for large or server-side search you need to fetch the matching items yourself.

```tsx
import { Combobox } from "evergreen-ui";
import { useEffect, useState } from "react";

type Customer = { id: string; name: string };

export function CustomerPicker() {
  const [customers, setCustomers] = useState<Customer[]>([]);
  const [selected, setSelected] = useState<Customer | null>(null);

  useEffect(() => {
    fetch("/api/customers")
      .then((res) => res.json())
      .then((data: Customer[]) => setCustomers(data));
  }, []);

  return (
    <Combobox
      items={customers}
      itemToString={(item) => (item ? item.name : "")}
      selectedItem={selected}
      onChange={(item) => setSelected(item)}
      placeholder="Find a customer"
    />
  );
}
```

## 77: How does Autocomplete relate to Combobox?

`Combobox` is built on top of `Autocomplete`. Autocomplete handles the text input, filtering and the list of matching items, and Combobox adds a button and a select-style interface on top. Use `Combobox` for picking one value from a list, and read the Autocomplete typings when you need to build a search field that does not show a button.

## 78: How do you use TagInput for multiple values?

`TagInput` turns typed text into tags. Pass the current `values` array, handle new tags in `onAdd`, and remove them in `onRemove`, which receives the tag and its index. The `separator` prop controls which character commits a tag, and `autocompleteItems` gives suggestions while the user types.

```tsx
import { TagInput } from "evergreen-ui";
import { useState } from "react";

export function LabelsField() {
  const [labels, setLabels] = useState<string[]>(["design"]);

  return (
    <TagInput
      values={labels}
      onAdd={(newValues) => setLabels((current) => [...current, ...newValues])}
      onRemove={(_value, index) =>
        setLabels((current) => current.filter((_, i) => i !== index))
      }
      inputProps={{ placeholder: "Add labels" }}
    />
  );
}
```

## 79: How do you accept files with FileUploader?

`FileUploader` supports drag and drop and a browse button. Limit the input with `acceptedMimeTypes`, `maxFiles` and `maxSizeInBytes`, and handle the result in `onAccepted` and `onRejected`. Keep the accepted file list in your state, and pass it back as `values` so the component shows what you stored.

```tsx
import { FileUploader, MimeType } from "evergreen-ui";
import { useState } from "react";

export function ReceiptUpload() {
  const [files, setFiles] = useState<File[]>([]);

  return (
    <FileUploader
      acceptedMimeTypes={[MimeType.pdf, MimeType.jpeg]}
      maxFiles={3}
      maxSizeInBytes={5 * 1024 * 1024}
      values={files}
      onAccepted={(accepted) =>
        setFiles((current) => [...current, ...accepted])
      }
      onRemove={(removed) =>
        setFiles((current) => current.filter((file) => file !== removed))
      }
      onRejected={(rejected) => console.warn("Rejected files", rejected)}
    />
  );
}
```

## 80: How do you compute totalPages when the data comes from a server?

Ask the server for the total row count, then divide by the page size and round up. Keep `page` in state or in the URL, and fetch the new page when `onPageChange` fires. Reset the page to 1 when the filters change, so the user does not land on an empty page.

```tsx
import { Pagination } from "evergreen-ui";
import { useState } from "react";

const PAGE_SIZE = 25;

export function PagedList({ totalRows }: { totalRows: number }) {
  const [page, setPage] = useState(1);
  const totalPages = Math.max(1, Math.ceil(totalRows / PAGE_SIZE));

  return (
    <Pagination page={page} totalPages={totalPages} onPageChange={setPage} />
  );
}
```

## 81: What is CornerDialog and when do you use it?

`CornerDialog` is a small card that appears in a corner of the screen, with a title, body text and optional confirm and cancel buttons. Its `position` prop picks the corner, and its default confirm label is "Learn More". Use it for non-blocking announcements, such as a new feature notice, and use `Dialog` when the user must decide before continuing.

## 82: How do you make a RadioGroup required in a form?

Set `isRequired` on `RadioGroup`, which shows the required marker on its label. Validate the choice in your submit handler, because a radio group does not block a form submit by itself. Show an error message next to the group when no option is selected.

```tsx
import { RadioGroup } from "evergreen-ui";
import { useState } from "react";

const options = [
  { label: "Email", value: "email" },
  { label: "Phone", value: "phone" },
];

export function ContactPreference() {
  const [value, setValue] = useState("");
  return (
    <RadioGroup
      label="Preferred contact"
      isRequired
      options={options}
      value={value}
      onChange={(e) => setValue(e.target.value)}
    />
  );
}
```

## 83: How do you show a loading Button?

Set `isLoading` on the Button. The Button disables itself while the flag is true, so the user cannot submit twice, and it keeps its size so the layout does not jump. Pair it with your own state that clears the flag when the request ends.

```tsx
import { Button } from "evergreen-ui";
import { useState } from "react";

export function SubmitButton({ onSubmit }: { onSubmit: () => Promise<void> }) {
  const [loading, setLoading] = useState(false);

  return (
    <Button
      appearance="primary"
      isLoading={loading}
      onClick={async () => {
        setLoading(true);
        try {
          await onSubmit();
        } finally {
          setLoading(false);
        }
      }}
    >
      Submit
    </Button>
  );
}
```

## 84: How do you show a validation message on a Textarea?

Use `TextareaField` with `isInvalid` and `validationMessage`, the same way you handle `TextInputField`. Set `inputHeight` when the default height is too small for the expected text. Keep the message near the field, so screen reader users hear it after the label.

## 85: How do you hide the close button and cancel button on a Dialog?

Set `hasClose={false}` to remove the X in the header, and `hasCancel={false}` to remove the cancel button. Use this for a required acknowledgment, where the user must press the confirm button. Keep `shouldCloseOnOverlayClick` and `shouldCloseOnEscapePress` in mind too, because those also close the dialog.

```tsx
import { Dialog } from "evergreen-ui";

export function AcknowledgeDialog({
  isShown,
  onAcknowledge,
}: {
  isShown: boolean;
  onAcknowledge: () => void;
}) {
  return (
    <Dialog
      isShown={isShown}
      title="Maintenance notice"
      confirmLabel="I understand"
      hasClose={false}
      hasCancel={false}
      shouldCloseOnOverlayClick={false}
      shouldCloseOnEscapePress={false}
      onConfirm={(close) => {
        onAcknowledge();
        close();
      }}
    >
      Your workspace will be read-only from 22:00 UTC.
    </Dialog>
  );
}
```

## 86: What are Positioner and Portal used for?

`Portal` renders its children into a separate DOM node at the end of the document, so they escape clipping and stacking issues from the parent. `Positioner` places a floating element next to a target element, using `position`, `target` and offsets. Evergreen's floating components are built on these pieces, and you need them directly only for custom floating UI.

## 87: What is Overlay?

`Overlay` is the low-level layer that Dialog and SideSheet build on. It takes `isShown`, handles Escape and click-outside closing, and can lock body scrolling with `preventBodyScrolling`. Use it for a custom modal panel, and keep the close logic in your own state.

## 88: How do you test a Dialog with React Testing Library?

Render the Dialog with `isShown` set to true, then find the confirm button by its role and name. Evergreen renders the Dialog with `role="dialog"`, so you can query it with `getByRole`. Click the confirm button and assert that your handler ran, which tests the behavior and not the animation.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { Dialog } from "evergreen-ui";

it("calls onConfirm when the user confirms", async () => {
  const onConfirm = jest.fn((close: () => void) => close());

  render(
    <Dialog isShown title="Delete" confirmLabel="Delete" onConfirm={onConfirm}>
      Are you sure?
    </Dialog>,
  );

  await userEvent.click(screen.getByRole("button", { name: "Delete" }));
  expect(onConfirm).toHaveBeenCalled();
});
```

## 89: What is SelectMenu and where does it appear?

`SelectMenu` is a searchable list used for choosing one or more values from a set of options. Evergreen uses it in table cells and filter UIs, such as `SelectMenuCell`. Read the SelectMenu typings in your installed version before you build on it, because its props are typed separately from the other form components.

## 90: How do you show a loading state inside a Pane?

Put a `Spinner` in a Pane with flex centering, and set a `delay` so fast requests do not flash the spinner. Keep the Pane's size fixed while loading, so the content below does not move when the data arrives. Add text next to the spinner when the wait can be long.

```tsx
import { Pane, Spinner, Text } from "evergreen-ui";

export function LoadingPanel() {
  return (
    <Pane
      display="flex"
      flexDirection="column"
      alignItems="center"
      justifyContent="center"
      height={200}
    >
      <Spinner delay={300} />
      <Text marginTop={12}>Loading projects</Text>
    </Pane>
  );
}
```

## 91: How do you use Heading, Paragraph and Link for a content page?

Use one `Heading` for the page title, then `Heading` for sections and `Paragraph` for body copy. Use `Link` for references, so the link color and focus style match the rest of the typography. Keep heading levels in order and do not pick a heading by its visual size alone.

## 92: How do you show a count Badge on an icon button?

Place a `Badge` next to the `IconButton` inside a `Pane` with `position="relative"`, and position the Badge over the corner of the icon. Update the count from your data, and cap large numbers such as `99+` so the badge stays small. Give the IconButton an `aria-label` that includes the count, so screen reader users hear it too.

## 93: How does Avatar handle a missing image?

When `src` is missing or fails, Avatar shows initials built from the `name` prop. The `getInitials` and `forceShowInitials` props let you change how the initials are made or show them even when an image exists. Use `hashValue` to keep the same user's color stable across pages.

```tsx
import { Avatar } from "evergreen-ui";

export function UserAvatar({
  name,
  photoUrl,
}: {
  name: string;
  photoUrl?: string;
}) {
  return <Avatar name={name} src={photoUrl} size={40} hashValue={name} />;
}
```

## 94: What is CornerDialog's difference from toaster?

A toaster message is a short, timed notification that closes by itself, and it is good for feedback after an action. A CornerDialog stays until the user closes it, and it can hold a title, body text and buttons. Use a toast for "Saved" and a CornerDialog for an announcement the user must read or act on.

## 95: How do you show a search empty state?

Use `EmptyState` with a short `title` and a `description` that explains the next step, such as checking the spelling or clearing a filter. The `icon` and `iconBgColor` props are required, and `icon` takes an element, not a component. Show it only after the search completes, so it does not appear while the request is still running.

```tsx
import { EmptyState, SearchIcon } from "evergreen-ui";

export function NoResults({ query }: { query: string }) {
  return (
    <EmptyState
      icon={<SearchIcon color="#8f95b2" />}
      iconBgColor="#edeff5"
      title="No results"
      description={`Nothing matches "${query}". Try a shorter search term.`}
    />
  );
}
```

## 96: How do you use Spinner with Button for a long action?

Use `Button` with `isLoading` for the action itself, and keep a `Spinner` for loading areas on the page. A Button spinner is part of the button, so you do not need another element. Use a page-level Spinner when the whole section is waiting for data.

## 97: How do you structure a page with Evergreen layout components?

Use a `Pane` as the page frame with flex layout, then `Heading` for the title and `Pane` blocks for each section. Put the actions in a `Group` or a row of Buttons, and keep spacing consistent with `minorScale` and `majorScale`. This keeps each page built from the same few parts.

## 98: Which Evergreen components can you use without the ThemeProvider?

Every Evergreen component reads the theme from context, so you should wrap the app in `ThemeProvider` once at the root. Without it, components fall back to the context's default value, and your overrides do not apply. Keep one provider at the top of the tree, unless you intend a separate theme for a part of the app.

## 99: How do you use Evergreen in a Next.js App Router project?

Evergreen components use React context and hooks, so the provider must run in a client component. Create a small `'use client'` file that wraps children in `ThemeProvider`, and import it in your root layout. Keep Server Components as the parents of this wrapper, and import Evergreen components only inside client files.

```tsx
// app/providers.tsx
"use client";

import { ThemeProvider, defaultTheme } from "evergreen-ui";

export function Providers({ children }: { children: React.ReactNode }) {
  return <ThemeProvider value={defaultTheme}>{children}</ThemeProvider>;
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

## 100: How do you get tree shaking with Evergreen in Vite or webpack?

The package is marked with `"sideEffects": false`, and it ships an ES module build through the `module` field, so bundlers can drop components you do not import. Import named exports from `'evergreen-ui'` rather than deep paths, and keep the imports at the top of each file. Check the bundle size after each change, because the theme object and icons add weight when you import many of them.

# Advanced Questions (101-150)

## 101: How does ui-box turn style props into CSS?

Evergreen components pass their style props to `ui-box`, which converts them into CSS rules and inserts those rules into a style sheet at render time. It keeps a cache of the rules it has generated, so the same style combination reuses one class name. Knowing this helps you read generated class names in dev tools and see why many distinct style props create many rules.

## 102: Why did Evergreen 7 drop glamor and classicTheme?

The v7 release notes describe the release as focused on stability and simplicity. It removed the `glamor` CSS library, the `classicTheme` export, and the `SidebarTab`, `Nudge` and `SegmentedControl` components. I could not find a detailed rationale beyond that summary, so treat the reasons as the release notes state them and check the migration guide before you rely on any specific motivation.

## 103: What does mergeTheme do with arrays?

`mergeTheme` calls lodash `merge`, which merges arrays by index rather than replacing them. If your override provides a shorter array than the default, the extra default entries remain in the result. Use plain object values for theme tokens when you want full control, and check the merged output in a test.

```tsx
import { mergeTheme, defaultTheme } from "evergreen-ui";

const merged = mergeTheme(defaultTheme, {
  components: {
    Button: {
      baseStyle: { borderRadius: "2px" },
    },
  },
});

console.log(merged.components.Button.baseStyle.borderRadius); // '2px'
```

## 104: How do you extract Evergreen styles for server-side rendering?

Call `extractStyles()` after `renderToString`, then put the returned `css` in a `<style>` tag and the `hydrationScript` in the page. The function returns `css`, `cache` and `hydrationScript`, and it takes an optional `nonce` for strict Content Security Policy setups. Do this on each request, because the cache holds the styles used by that render.

```tsx
import { renderToString } from "react-dom/server";
import { extractStyles } from "evergreen-ui";
import { App } from "./App";

export function renderPage() {
  const html = renderToString(<App />);
  const { css, hydrationScript } = extractStyles();

  return `<!doctype html>
<html>
  <head><style>${css}</style></head>
  <body>
    <div id="root">${html}</div>
    ${renderToString(hydrationScript)}
  </body>
</html>`;
}
```

## 105: What does autoHydrate do on the client?

`autoHydrate` reads the JSON that `extractStyles` wrote into the page, and passes its `uiBoxCache` to `ui-box`. This tells the client which style rules already exist, so it does not generate duplicates. Call it once in the client entry file before the first render, and do not call it inside components.

```tsx
// client entry
// autoHydrate lives in the ssr module and is not re-exported from the root in 7.1.9.
// Confirm the import path for your version before you copy this.
import { autoHydrate } from "evergreen-ui/commonjs/ssr";
import { hydrateRoot } from "react-dom/client";
import { App } from "./App";

autoHydrate();
hydrateRoot(document.getElementById("root")!, <App />);
```

## 106: What does the nonce option do in extractStyles?

The `nonce` option copies a nonce value onto the hydration `<script>` element. A strict Content Security Policy allows inline scripts only when they carry the matching nonce, so you pass the same value your server sends in the CSP header. Generate a new nonce for every response.

## 107: How do you run Evergreen in a React 19 project?

Evergreen 7.1.9 declares peer dependencies for React 16.8, 17 and 18, so React 19 falls outside the declared range and npm will report a peer dependency conflict. I could not confirm React 19 support from the package or the docs. Options are to pin React 18 for this app, use a version of your package manager's override feature with care, or test the app thoroughly and accept the risk. Do not hide the warning without a test plan.

## 108: Why can a ThemeProvider value cause unnecessary renders?

Context consumers re-render whenever the provider's `value` changes identity. If you create the theme object inside a component body, every render of the parent produces a new object, so every Evergreen component under the provider re-renders. Build the theme at module level, or wrap it in `useMemo` when it depends on props.

```tsx
import { ThemeProvider, mergeTheme, defaultTheme } from "evergreen-ui";
import { useMemo } from "react";

export function ThemedApp({
  accent,
  children,
}: {
  accent: string;
  children: React.ReactNode;
}) {
  const theme = useMemo(
    () =>
      mergeTheme(defaultTheme, {
        colors: { ...defaultTheme.colors, gray900: accent },
      }),
    [accent],
  );
  return <ThemeProvider value={theme}>{children}</ThemeProvider>;
}
```

## 109: How does the toaster work outside React components?

`toaster` is a module-level object. Its methods forward calls to a `ToastManager` that is mounted in the React tree, so you can call `toaster.success` from a utility function or a fetch callback. The shared state means toasts from different parts of the app land in one list. In tests, call `toaster.closeAll()` between cases so one test does not leave toasts behind for the next.

## 110: How do StackingOrder values affect layering?

`StackingOrder` names the layers that Evergreen uses: `FOCUSED`, `STACKING_CONTEXT`, `POSITIONER`, `OVERLAY` and `TOASTER`. The `Stack` component sets the layer for its subtree, so nested layers such as a Popover inside a Dialog are meant to stack without manual `z-index` values. If an element still appears behind another, check which `Stack` it lives in before you add a higher `zIndex` by hand.

## 111: How do Dialog and Popover manage focus?

Dialog uses `shouldAutoFocus`, which moves focus into the dialog when it opens, and `preventBodyScrolling` keeps the page from scrolling behind it. Popover has `bringFocusInside`, which is `false` by default, so you enable it when the popover contains a form or menu. Test focus order with the keyboard after every change to these props.

```tsx
import { Popover, TextInputField } from "evergreen-ui";

export function QuickAdd() {
  return (
    <Popover bringFocusInside content={<TextInputField label="Task name" />}>
      <button type="button">Add task</button>
    </Popover>
  );
}
```

## 112: How does Table.VirtualBody trade memory for scroll speed?

`VirtualBody` renders only the rows near the viewport, so the DOM stays small even with thousands of rows. The trade-off is that rows mount and unmount as the user scrolls, so browser find-in-page and some assistive tools see only the rows currently rendered. The docs also warn that `height="auto"` on rows reduces performance, so give rows a fixed height when you can.

## 113: What are the package build outputs and which one should you use?

The package has a `commonjs` build for Node and older bundlers, an `esm` build for modern bundlers, and a `umd` build used by the `unpkg` field for plain script tags. Bundlers read the `module` field and pick the `esm` build, which allows tree shaking. Use the default import path in a bundled app, and use the UMD file only when you load the library from a CDN without a build step.

## 114: Why does the Combobox behavior depend on downshift?

Evergreen's Autocomplete and Combobox depend on `downshift`, which manages the highlighted item, keyboard navigation and ARIA attributes for the list. This means keyboard support and ARIA roles come from a library that Evergreen pins. When you test Combobox, use the keyboard as well as the mouse, because the behavior of arrow keys and Enter is the part most likely to differ from your expectations.

## 115: How does SideSheet manage focus and scroll?

`SideSheet` takes `shouldAutoFocus` to move focus into the sheet when it opens, and `preventBodyScrolling` to stop the page behind it from scrolling. Its `onBeforeClose` hook runs before a close, and `shouldCloseOnEscapePress` and `shouldCloseOnOverlayClick` control the two dismiss paths. Turn off overlay close for forms that would lose data.

## 116: What should you check for accessibility in Evergreen?

Check each component's keyboard path and its name for screen readers. Dialog sets `role="dialog"` on its panel, and `IconButton` needs an `aria-label` because it has no visible text. Run axe or a similar checker on each page and test the main flows with the keyboard only, because a component can pass automated checks and still trap focus.

## 117: How do Table cells handle keyboard arrows?

`TableCell` accepts an `arrowKeysOverrides` shape, which lets you change how arrow keys move focus in a cell that holds an input or a menu. Use it when the default movement conflicts with the cell's own controls, such as a text field that needs the left and right arrows. Test the table with a keyboard before you ship a custom override.

## 118: What does configureSafeHref do?

`configureSafeHref` is re-exported from `ui-box`, and it lets you set how Evergreen components check `href` values before they render them. Use it when your app accepts link targets from users or a CMS, so you can block unsafe schemes such as `javascript:` URLs. Read the `ui-box` documentation for the exact configuration in your version, because the rules belong to that package.

## 119: What breaks when you migrate from Evergreen 6 to 7?

Evergreen 7 removed `classicTheme`, the `glamor` dependency, and the `SidebarTab`, `Nudge` and `SegmentedControl` components. Code that imports those names fails at build time, and code that relied on glamor class names or the classic theme shows different styles. The package ships codemods that you can run for some of these changes, so check the migration guide before you edit by hand.

## 120: How do you migrate away from Evergreen one screen at a time?

Start with one leaf component, such as a Badge or a Button, and wrap it in your own component with the same props. Replace the Evergreen import with your wrapper across the app, then swap the implementation in one place. Keep both libraries in the bundle only for the time it takes to finish, and remove the old theme provider when no screen uses it.

```tsx
// components/AppButton.tsx
import { Button } from "evergreen-ui";
// later: import { Button } from '@your-org/ui'

export type AppButtonProps = React.ComponentProps<typeof Button>;

export function AppButton(props: AppButtonProps) {
  return <Button {...props} />;
}
```

## 121: How do you assess the maintenance risk of Evergreen before you adopt it?

Look at the release history, the open issue count, the last commit date and whether the maintainer still responds to issues. For Evergreen, I could confirm version 7.1.9 on npm and the v7.0.0 release notes, but I could not confirm a recent release date or commit activity from the GitHub page. Check these yourself before adoption, and plan an exit path, because the React peer range is limited to 16.8 through 18.

## 122: When should you choose Evergreen over a Radix-based library?

Evergreen gives you a complete set of styled components and a single theme object, so a team can ship a consistent product without designing each control. A Radix-based library gives you unstyled, accessible primitives that you style yourself, which suits a custom design system. Choose Evergreen when the look is acceptable and the team values speed, and choose Radix when you need full visual control and an accessibility model you can audit against your own design.

## 123: How do you theme several brands in one app?

Create one theme per brand with `mergeTheme(defaultTheme, brandOverrides)`, then pick a theme at the root with `ThemeProvider`. Keep shared structure in `defaultTheme` and put only colors and radii in the brand files. Test each brand's theme against the same screens, because contrast and spacing can break in one brand and not another.

## 124: How do you debug a style that Evergreen does not apply?

Start by checking the theme value with `useTheme`, then check the component's computed style in dev tools. If the rule comes from `ui-box`, its class name will show in the element's class list, and a global CSS rule with higher specificity can override it. Fix the conflict in your global CSS scope rather than adding `!important` to Evergreen styles.

## 125: How do you keep a 10,000-row table responsive?

Use `Table.VirtualBody` with fixed row heights, and keep each cell's content simple. Compute derived values outside the row render, and avoid creating new handler functions for every row when the handler does not depend on the row. Measure with the browser profiler before and after each change, because the bottleneck is often the data preparation and not the table.

## 126: How do you avoid a Dialog appearing behind a Popover?

Put both inside the same React tree, and let Evergreen's stacking layers order them rather than setting `zIndex` by hand. If a Popover opens from inside a Dialog and ends up hidden, check that no ancestor creates its own stacking context with `transform`, `filter` or `opacity`, because those rules trap children inside the ancestor's layer. Move the offending ancestor out of the Dialog or render the Dialog from a higher level.

## 127: How do you migrate a Dialog-based confirm flow to a promise?

Wrap the Dialog in a small helper that resolves when the user confirms or cancels. Store the resolver in state, call it from `onConfirm` and `onCancel`, and clear it in `onCloseComplete`. Callers then write `await confirm(...)`, which keeps the business logic readable.

```tsx
import { Dialog } from "evergreen-ui";
import { useRef, useState } from "react";

export function useConfirm() {
  const [title, setTitle] = useState<string | null>(null);
  const resolver = useRef<(ok: boolean) => void>();

  const confirm = (message: string) =>
    new Promise<boolean>((resolve) => {
      resolver.current = resolve;
      setTitle(message);
    });

  const dialog = (
    <Dialog
      isShown={title !== null}
      title={title ?? ""}
      intent="danger"
      onConfirm={(close) => {
        resolver.current?.(true);
        close();
      }}
      onCancel={(close) => {
        resolver.current?.(false);
        close();
      }}
      onCloseComplete={() => setTitle(null)}
    >
      This action cannot be undone.
    </Dialog>
  );

  return { confirm, dialog };
}
```

## 128: How do you fix an SSR hydration mismatch with Evergreen?

Most mismatches come from rendering values that differ between server and client, such as dates, random ids or window size. Move those values into an effect that runs after mount, or pass a stable id from the server. Check that `autoHydrate` runs before `hydrateRoot`, because a missing hydration cache can make the first client render produce different class names.

## 129: Can you show a toast from a server component?

No. The toaster is a client-side object that depends on a mounted React tree, so server components cannot call it. Trigger the toast from a client component after a server action returns, for example in the `then` callback of a form submit. Return the result from the server and let the client decide what to show.

## 130: What should you watch for when you upgrade React 17 to 18 with Evergreen?

Evergreen 7.1.9 lists React 18 in its peer range, so the upgrade fits the declared support. Check the app for patterns that React 18 changed, such as rendering with `ReactDOM.render` instead of `createRoot`, and test overlays and toasts because they rely on portals and timers. Run the full UI test suite and the manual keyboard checks after the change.

## 131: What are Evergreen's codemods?

The package includes codemods in its `codemods` folder, written in TypeScript, for migrating code between major versions. They rewrite import names and removed APIs in your source files, so run them on a clean branch and review the diff. Treat them as a starting point, because they cannot fix styling that depended on removed glamor output or the classic theme.

## 132: How do you type a custom theme in TypeScript?

Use `typeof defaultTheme` as the type of your custom theme, and build the override with `mergeTheme`. The return type of `mergeTheme` is `any` in the 7.1.9 typings, so annotate the result yourself to catch typos in token names. This gives you editor help for the parts of the theme your code reads.

```tsx
import { defaultTheme, mergeTheme } from "evergreen-ui";

export type AppTheme = typeof defaultTheme;

export const appTheme: AppTheme = mergeTheme(defaultTheme, {
  colors: { ...defaultTheme.colors, gray900: "#0f172a" },
});
```

## 133: What should you do about hoverElevation?

The Evergreen source notes that `hoverElevation` might get deprecated. Avoid depending on it in new code, and use a CSS hover state or a small wrapper component if you need a hover shadow. Migrate existing usage in a separate change, so the diff is easy to review.

## 134: How do you lazy load heavy Evergreen components?

Load big components such as `FileUploader`, `Combobox` or a full page of Tables with `React.lazy`, and wrap them in `Suspense` with a `Spinner` fallback. Evergreen is a single package, so splitting by component helps only if the component is not used on the first screen. Measure the chunk sizes after the change, because shared pieces such as the theme stay in the main bundle.

```tsx
import { lazy, Suspense } from "react";
import { Spinner } from "evergreen-ui";

const FileUploader = lazy(() => import("./FileUploaderPanel"));

export function UploadPage() {
  return (
    <Suspense fallback={<Spinner />}>
      <FileUploader />
    </Suspense>
  );
}
```

## 135: How do you audit Evergreen's bundle size?

Build the app with production settings and run a bundle analyzer such as `source-map-explorer` or your bundler's visualizer. Check how much of the total comes from `evergreen-ui`, and whether the icons and tables you import are the ones you use. Compare the result before and after each change, and keep the numbers in the pull request.

```bash
npx source-map-explorer dist/assets/*.js
```

## 136: How do you test Combobox with user-event?

Render the Combobox with a short `items` array and an `onChange` mock. Type into the input with `userEvent.type`, then press `ArrowDown` and `Enter` to select the highlighted item, since keyboard behavior comes from downshift. Assert on the value your state received, not on the DOM class names, which change with the theme.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { Combobox } from "evergreen-ui";
import { useState } from "react";

const items = [{ name: "Alpha" }, { name: "Beta" }];

function Harness({ onPick }: { onPick: (name: string) => void }) {
  const [selected, setSelected] = useState<{ name: string } | null>(null);
  return (
    <Combobox
      items={items}
      itemToString={(item) => (item ? item.name : "")}
      selectedItem={selected}
      onChange={(item) => {
        setSelected(item);
        if (item) onPick(item.name);
      }}
      placeholder="Pick one"
    />
  );
}

it("reports the picked item", async () => {
  const onPick = jest.fn();
  render(<Harness onPick={onPick} />);

  const input = screen.getByPlaceholderText("Pick one");
  await userEvent.type(input, "Be");
  await userEvent.keyboard("{ArrowDown}{Enter}");

  expect(onPick).toHaveBeenCalledWith("Beta");
});
```

## 137: How do you change Evergreen's default labels for other languages?

Most default text comes from props with English defaults, such as `confirmLabel` and `cancelLabel` on Dialog, and `placeholder` on Combobox. Pass translated strings from your i18n library into those props. Check each component's typings for its label props, because not every built-in string is exposed as a prop.

## 138: What are the trade-offs of runtime CSS-in-JS in Evergreen?

Runtime style generation makes the theme dynamic, so you can switch themes and override tokens without a build step. The cost is extra JavaScript at render time, style insertion work in the browser, and the need for SSR extraction on the server. For content-heavy pages with many static elements, measure the cost first, and consider a static styling layer for those parts.

## 139: How do you import icons without pulling in every icon?

Import named icon components from `'evergreen-ui'`, such as `PlusIcon`, so bundlers can drop the icons you do not use. Avoid building icon names from strings, because a dynamic lookup keeps every icon in the bundle. Review the imports when you add an icon, and keep a shared icon file if many components use the same set.

## 140: When would you choose Evergreen for a new enterprise dashboard?

Evergreen fits a team that wants a complete, consistent set of components, including tables, dialogs, side sheets and toasters, without designing them first. The risks are the React peer range and the maintenance history, which you must check before you commit. For a new project that needs React 19 and a long support window, a library with a current React peer range is the safer default, and Evergreen is a good option for a stable app that already uses it.

## 141: How do you move from classicTheme to the default theme in v7?

The `classicTheme` export was removed in v7, so code that passed it to `ThemeProvider` no longer works. Start from `defaultTheme`, copy the classic values you still need into a `mergeTheme` override, and update the screens that look different. Compare the screens before and after with visual tests, because the look of many components changed.

## 142: What happens to overrides that target glamor class names?

Glamor was removed in v7, so selectors that targeted its generated class names no longer match anything. The fix is to move those overrides to theme tokens or to props on the component, which the library still supports. Search your CSS for the old class patterns during the migration, and remove the rules that no longer apply.

## 143: What should a reviewer check when a PR adds evergreen-ui?

Check the peer dependency range against the React version in the app, and confirm the license is compatible with your policy, since the package is MIT licensed. Review the transitive dependencies such as `downshift`, the lodash helpers and `ui-box`, and check the bundle size change. Ask whether the team has a plan if the library stops receiving updates.

## 144: How do you replace the removed SegmentedControl?

Use `Group` with `Button` children and mark the active option with a different `appearance`, such as `primary` for the selected item and `default` for the rest. Update the selected value in state and render the matching view. This keeps the look close to the old control without depending on a removed component.

```tsx
import { Group, Button } from "evergreen-ui";
import { useState } from "react";

const views = ["List", "Board", "Calendar"];

export function ViewSwitch() {
  const [view, setView] = useState("List");
  return (
    <Group>
      {views.map((name) => (
        <Button
          key={name}
          appearance={view === name ? "primary" : "default"}
          onClick={() => setView(name)}
        >
          {name}
        </Button>
      ))}
    </Group>
  );
}
```

## 145: How do you keep long text from breaking a Table layout?

Set a fixed or maximum width on the cell's container and truncate the text with CSS `overflow`, `text-overflow` and `white-space`. Put the full text in a `Tooltip` so the user can read it on hover. Test with the longest realistic value in your data, not a short sample.

## 146: How do you make Table rows accessible to keyboard users?

Make each interactive control in a row reachable with Tab, and give row actions clear names, such as "Delete Ada's project" rather than an icon-only label. Check that the selection checkboxes have labels, and that the row focus order matches the visual order. Test with a screen reader on the main flow before you ship a new table.

## 147: How do you connect Evergreen inputs to React Hook Form?

Use the `Controller` component for Evergreen inputs that do not expose a native ref in the way you need, and pass `value` and `onChange` from the controller's `field`. Put the validation message from `fieldState.error` into `validationMessage` on the field component. Keep one source of truth for each value, either the form library or your own state, not both.

## 148: How do you debounce a search that calls an API for a Combobox?

Combobox filters the `items` you pass, and the 7.1.9 typings I checked do not list a prop that reports each keystroke to your code. For server-side search, keep the query in your own state with a text input you control, debounce that state with an effect and a timer, and fetch the matching items into `items`. Show `isLoading` on the Combobox while the request runs. Confirm the exact hook-up in your version before you copy a pattern, because the input wiring is the part most likely to differ.

```tsx
import { useEffect, useState } from "react";

type User = { id: string; name: string };

export function useDebouncedUsers(query: string, delayMs = 250) {
  const [results, setResults] = useState<User[]>([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    const timer = setTimeout(async () => {
      setLoading(true);
      const res = await fetch(`/api/users?q=${encodeURIComponent(query)}`);
      setResults((await res.json()) as User[]);
      setLoading(false);
    }, delayMs);
    return () => clearTimeout(timer);
  }, [query, delayMs]);

  return { results, loading };
}
```

## 149: How do you add a dark theme with Evergreen?

Build a second theme object with `mergeTheme(defaultTheme, darkOverrides)`, where the overrides replace the background and text colors you use, then pass it to `ThemeProvider` based on the user's choice. Test contrast for every intent color, because the default intents were picked for a light background. Store the choice in one place, and read it when the app starts so the theme does not flash.

## 150: What is the key takeaway for an interview answer about Evergreen?

Evergreen is a complete, Segment-maintained component kit with one theme object, a strong set of data and overlay components, and a styling engine that needs SSR extraction. Its weak spots are the narrow React peer range, the maintenance signals I could not confirm, and the limits on how far you can change built-in behavior without overrides. A strong answer names those risks, shows the theme and SSR setup, and describes how you would migrate away if you had to.
