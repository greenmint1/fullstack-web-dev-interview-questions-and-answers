# Material UI (MUI) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about Material UI (MUI): 50 easy, 50 moderate and 50 advanced. The answers target Material UI v9 (the `@mui/material` package, version 9.x, released in April 2026). Where data grids or date pickers come up, the answers use MUI X v9, which shares the same major version number.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Material UI?](#1-what-is-material-ui)
- [2: What is Material Design, and how is it related to MUI?](#2-what-is-material-design-and-how-is-it-related-to-mui)
- [3: How do you install Material UI in a React project?](#3-how-do-you-install-material-ui-in-a-react-project)
- [4: Why does Material UI need @emotion/react and @emotion/styled?](#4-why-does-material-ui-need-emotionreact-and-emotionstyled)
- [5: What is the @mui/icons-material package for?](#5-what-is-the-muiicons-material-package-for)
- [6: How do you render a basic Button?](#6-how-do-you-render-a-basic-button)
- [7: What button variants does MUI provide?](#7-what-button-variants-does-mui-provide)
- [8: Which values can the color prop take?](#8-which-values-can-the-color-prop-take)
- [9: What is the sx prop?](#9-what-is-the-sx-prop)
- [10: How is sx different from the style prop?](#10-how-is-sx-different-from-the-style-prop)
- [11: What is the Box component?](#11-what-is-the-box-component)
- [12: What is the Stack component used for?](#12-what-is-the-stack-component-used-for)
- [13: What does the Container component do?](#13-what-does-the-container-component-do)
- [14: How does the Typography component work?](#14-how-does-the-typography-component-work)
- [15: How do you change the HTML element that Typography renders?](#15-how-do-you-change-the-html-element-that-typography-renders)
- [16: How do you build a grid layout with the Grid component?](#16-how-do-you-build-a-grid-layout-with-the-grid-component)
- [17: What is the default spacing unit in MUI?](#17-what-is-the-default-spacing-unit-in-mui)
- [18: What are the default breakpoints in MUI?](#18-what-are-the-default-breakpoints-in-mui)
- [19: What does ThemeProvider do?](#19-what-does-themeprovider-do)
- [20: What is createTheme used for?](#20-what-is-createtheme-used-for)
- [21: What is CssBaseline?](#21-what-is-cssbaseline)
- [22: How do you add a text field with a label?](#22-how-do-you-add-a-text-field-with-a-label)
- [23: What do FormControl and FormControlLabel do?](#23-what-do-formcontrol-and-formcontrollabel-do)
- [24: How do you create a checkbox, switch or radio button?](#24-how-do-you-create-a-checkbox-switch-or-radio-button)
- [25: How do you open and close a Dialog?](#25-how-do-you-open-and-close-a-dialog)
- [26: What is the Snackbar component for?](#26-what-is-the-snackbar-component-for)
- [27: What are AppBar and Toolbar?](#27-what-are-appbar-and-toolbar)
- [28: What is the Drawer component?](#28-what-is-the-drawer-component)
- [29: What are Chip and Avatar?](#29-what-are-chip-and-avatar)
- [30: What are Card, CardContent and CardActions?](#30-what-are-card-cardcontent-and-cardactions)
- [31: What is IconButton?](#31-what-is-iconbutton)
- [32: How do you put an icon before or after a button label?](#32-how-do-you-put-an-icon-before-or-after-a-button-label)
- [33: What does the Divider component do?](#33-what-does-the-divider-component-do)
- [34: How does the Tooltip component work?](#34-how-does-the-tooltip-component-work)
- [35: What is the difference between Menu and Popover?](#35-what-is-the-difference-between-menu-and-popover)
- [36: What are Tabs and Tab?](#36-what-are-tabs-and-tab)
- [37: What is the Paper component?](#37-what-is-the-paper-component)
- [38: What are Skeleton, CircularProgress and LinearProgress for?](#38-what-are-skeleton-circularprogress-and-linearprogress-for)
- [39: What does the Badge component do?](#39-what-does-the-badge-component-do)
- [40: What are List, ListItem, ListItemButton and ListItemText?](#40-what-are-list-listitem-listitembutton-and-listitemtext)
- [41: What are Table, TableHead, TableBody and TableRow?](#41-what-are-table-tablehead-tablebody-and-tablerow)
- [42: What is Autocomplete?](#42-what-is-autocomplete)
- [43: What are Link and Breadcrumbs?](#43-what-are-link-and-breadcrumbs)
- [44: What does the Pagination component do?](#44-what-does-the-pagination-component-do)
- [45: Is Material UI the same as Material Design?](#45-is-material-ui-the-same-as-material-design)
- [46: How do you write responsive styles with sx?](#46-how-do-you-write-responsive-styles-with-sx)
- [47: What is the array syntax for responsive values in sx?](#47-what-is-the-array-syntax-for-responsive-values-in-sx)
- [48: What is ButtonGroup?](#48-what-is-buttongroup)
- [49: What is the Accordion component?](#49-what-is-the-accordion-component)
- [50: What is the Fab component?](#50-what-is-the-fab-component)

### Moderate Questions (51-100)

- [51: How do you change the primary color of the theme?](#51-how-do-you-change-the-primary-color-of-the-theme)
- [52: How do you add a custom color to the palette?](#52-how-do-you-add-a-custom-color-to-the-palette)
- [53: How do you change the fonts across the whole app?](#53-how-do-you-change-the-fonts-across-the-whole-app)
- [54: What are default props in the theme?](#54-what-are-default-props-in-the-theme)
- [55: What are styleOverrides in the theme?](#55-what-are-styleoverrides-in-the-theme)
- [56: What are theme variants?](#56-what-are-theme-variants)
- [57: How does the styled function work?](#57-how-does-the-styled-function-work)
- [58: What does shouldForwardProp do?](#58-what-does-shouldforwardprop-do)
- [59: What are slots and slotProps?](#59-what-are-slots-and-slotprops)
- [60: How do you pass props to the input inside a TextField in v9?](#60-how-do-you-pass-props-to-the-input-inside-a-textfield-in-v9)
- [61: How do you connect MUI TextField to react-hook-form?](#61-how-do-you-connect-mui-textfield-to-react-hook-form)
- [62: How does Autocomplete use options and labels?](#62-how-does-autocomplete-use-options-and-labels)
- [63: How do you allow multiple selections in Autocomplete?](#63-how-do-you-allow-multiple-selections-in-autocomplete)
- [64: How do you build server-side search with Autocomplete?](#64-how-do-you-build-server-side-search-with-autocomplete)
- [65: How does the Select component work?](#65-how-does-the-select-component-work)
- [66: What does the reason argument in Dialog onClose tell you?](#66-what-does-the-reason-argument-in-dialog-onclose-tell-you)
- [67: How do you use useMediaQuery?](#67-how-do-you-use-usemediaquery)
- [68: What do the theme.breakpoints helpers return?](#68-what-do-the-themebreakpoints-helpers-return)
- [69: How do responsive sizes work in Grid?](#69-how-do-responsive-sizes-work-in-grid)
- [70: How do you add space or an offset to a Grid item?](#70-how-do-you-add-space-or-an-offset-to-a-grid-item)
- [71: When should you use Stack and when should you use Grid?](#71-when-should-you-use-stack-and-when-should-you-use-grid)
- [72: How do you show a Tooltip on a disabled button?](#72-how-do-you-show-a-tooltip-on-a-disabled-button)
- [73: How do you show a Snackbar with an Alert?](#73-how-do-you-show-a-snackbar-with-an-alert)
- [74: How do you add a dark mode toggle?](#74-how-do-you-add-a-dark-mode-toggle)
- [75: What does the cssVariables option do?](#75-what-does-the-cssvariables-option-do)
- [76: How do you set up light and dark color schemes?](#76-how-do-you-set-up-light-and-dark-color-schemes)
- [77: What is InitColorSchemeScript and why does it matter?](#77-what-is-initcolorschemescript-and-why-does-it-matter)
- [78: How do you open a Menu from a button?](#78-how-do-you-open-a-menu-from-a-button)
- [79: How do you use Popover with content that is not a list?](#79-how-do-you-use-popover-with-content-that-is-not-a-list)
- [80: How do you switch between temporary and permanent drawers?](#80-how-do-you-switch-between-temporary-and-permanent-drawers)
- [81: How do you add sorting to a Table?](#81-how-do-you-add-sorting-to-a-table)
- [82: How does TablePagination work?](#82-how-does-tablepagination-work)
- [83: How do you render a basic DataGrid?](#83-how-do-you-render-a-basic-datagrid)
- [84: How do you load DataGrid pages from a server?](#84-how-do-you-load-datagrid-pages-from-a-server)
- [85: How do you use DatePicker?](#85-how-do-you-use-datepicker)
- [86: What are Fade, Grow, Slide and Zoom?](#86-what-are-fade-grow-slide-and-zoom)
- [87: What is ToggleButtonGroup?](#87-what-is-togglebuttongroup)
- [88: How do you build a Stepper?](#88-how-do-you-build-a-stepper)
- [89: How do you use Tabs with React Router?](#89-how-do-you-use-tabs-with-react-router)
- [90: How do you use the MUI Link with React Router?](#90-how-do-you-use-the-mui-link-with-react-router)
- [91: How do you make a Button render as a link?](#91-how-do-you-make-a-button-render-as-a-link)
- [92: How do you turn off the ripple effect?](#92-how-do-you-turn-off-the-ripple-effect)
- [93: Can sx slow down a large list?](#93-can-sx-slow-down-a-large-list)
- [94: How do you show a loading overlay?](#94-how-do-you-show-a-loading-overlay)
- [95: What is ClickAwayListener?](#95-what-is-clickawaylistener)
- [96: What is Portal and when do you use it?](#96-what-is-portal-and-when-do-you-use-it)
- [97: When would you use Modal directly instead of Dialog?](#97-when-would-you-use-modal-directly-instead-of-dialog)
- [98: How do you find the style that applies to an MUI element?](#98-how-do-you-find-the-style-that-applies-to-an-mui-element)
- [99: How do you read the theme inside a component?](#99-how-do-you-read-the-theme-inside-a-component)
- [100: How do you change the theme for one part of the page?](#100-how-do-you-change-the-theme-for-one-part-of-the-page)

### Advanced Questions (101-150)

- [101: How does MUI generate and insert its styles?](#101-how-does-mui-generate-and-insert-its-styles)
- [102: What does StyledEngineProvider with injectFirst do?](#102-what-does-styledengineprovider-with-injectfirst-do)
- [103: How do you use MUI together with Tailwind CSS?](#103-how-do-you-use-mui-together-with-tailwind-css)
- [104: What does the cssVariables option change at runtime?](#104-what-does-the-cssvariables-option-change-at-runtime)
- [105: How do you use MUI with the Next.js App Router?](#105-how-do-you-use-mui-with-the-nextjs-app-router)
- [106: Why does the App Router need a special cache provider?](#106-why-does-the-app-router-need-a-special-cache-provider)
- [107: How do you avoid a hydration mismatch with color schemes?](#107-how-do-you-avoid-a-hydration-mismatch-with-color-schemes)
- [108: How do you keep the bundle small when importing MUI?](#108-how-do-you-keep-the-bundle-small-when-importing-mui)
- [109: How do you reduce the size of icon bundles?](#109-how-do-you-reduce-the-size-of-icon-bundles)
- [110: How does Emotion cache work across components?](#110-how-does-emotion-cache-work-across-components)
- [111: Why can dynamic sx values hurt performance?](#111-why-can-dynamic-sx-values-hurt-performance)
- [112: How does MUI resolve multiple theme variants?](#112-how-does-mui-resolve-multiple-theme-variants)
- [113: In what order are styles combined for an MUI component?](#113-in-what-order-are-styles-combined-for-an-mui-component)
- [114: How do you build a custom component that keeps theme props?](#114-how-do-you-build-a-custom-component-that-keeps-theme-props)
- [115: How do you add a custom palette key in TypeScript?](#115-how-do-you-add-a-custom-palette-key-in-typescript)
- [116: How do you write a wrapper component that forwards refs?](#116-how-do-you-write-a-wrapper-component-that-forwards-refs)
- [117: How do the slots pattern and slot props work together?](#117-how-do-the-slots-pattern-and-slot-props-work-together)
- [118: What replaced GridLegacy in v9?](#118-what-replaced-gridlegacy-in-v9)
- [119: How does MUI handle focus in a Dialog?](#119-how-does-mui-handle-focus-in-a-dialog)
- [120: How does MUI support accessibility in complex components?](#120-how-does-mui-support-accessibility-in-complex-components)
- [121: What changed for focus in Menu and Tabs in v9?](#121-what-changed-for-focus-in-menu-and-tabs-in-v9)
- [122: How do you migrate Autocomplete to the v9 API?](#122-how-do-you-migrate-autocomplete-to-the-v9-api)
- [123: What is a good plan for upgrading an app to MUI v9?](#123-what-is-a-good-plan-for-upgrading-an-app-to-mui-v9)
- [124: What are codemods and how does MUI use them?](#124-what-are-codemods-and-how-does-mui-use-them)
- [125: Why were system props like mt and color removed from Box and Typography?](#125-why-were-system-props-like-mt-and-color-removed-from-box-and-typography)
- [126: What does the nativeButton prop do in v9?](#126-what-does-the-nativebutton-prop-do-in-v9)
- [127: How did the click events change in ButtonBase in v9?](#127-how-did-the-click-events-change-in-buttonbase-in-v9)
- [128: What does the pointer event change in Slider mean for custom code?](#128-what-does-the-pointer-event-change-in-slider-mean-for-custom-code)
- [129: How do you handle very large tables and lists?](#129-how-do-you-handle-very-large-tables-and-lists)
- [130: How does DataGrid virtualization work?](#130-how-does-datagrid-virtualization-work)
- [131: How do you do server-side sorting and filtering in DataGrid?](#131-how-do-you-do-server-side-sorting-and-filtering-in-datagrid)
- [132: How do you customize DataGrid with slots and column types?](#132-how-do-you-customize-datagrid-with-slots-and-column-types)
- [133: How do controlled and uncontrolled components work in MUI?](#133-how-do-controlled-and-uncontrolled-components-work-in-mui)
- [134: How do you test MUI components with React Testing Library?](#134-how-do-you-test-mui-components-with-react-testing-library)
- [135: How do you test a Dialog or Menu that renders in a portal?](#135-how-do-you-test-a-dialog-or-menu-that-renders-in-a-portal)
- [136: How do you handle multi-brand theming?](#136-how-do-you-handle-multi-brand-theming)
- [137: Do portal components receive the theme?](#137-do-portal-components-receive-the-theme)
- [138: How does Popper decide where to place content?](#138-how-does-popper-decide-where-to-place-content)
- [139: How do you keep large forms fast?](#139-how-do-you-keep-large-forms-fast)
- [140: How do you support right-to-left layouts?](#140-how-do-you-support-right-to-left-layouts)
- [141: Why does the Emotion cache need a container option in some apps?](#141-why-does-the-emotion-cache-need-a-container-option-in-some-apps)
- [142: How do you render user-supplied HTML safely with Typography?](#142-how-do-you-render-user-supplied-html-safely-with-typography)
- [143: How do you build a design system on top of MUI?](#143-how-do-you-build-a-design-system-on-top-of-mui)
- [144: How do you choose between MUI and Base UI?](#144-how-do-you-choose-between-mui-and-base-ui)
- [145: A Select inside a Dialog appears behind the dialog. What do you check?](#145-a-select-inside-a-dialog-appears-behind-the-dialog-what-do-you-check)
- [146: Why does a Tooltip warn that its child is disabled?](#146-why-does-a-tooltip-warn-that-its-child-is-disabled)
- [147: How do you avoid hydration mismatches with useMediaQuery?](#147-how-do-you-avoid-hydration-mismatches-with-usemediaquery)
- [148: Why does sx not work on my custom component?](#148-why-does-sx-not-work-on-my-custom-component)
- [149: How do you handle a complex app with a large MUI codebase?](#149-how-do-you-handle-a-complex-app-with-a-large-mui-codebase)
- [150: Design a settings page for a SaaS app using MUI. What do you use, and why?](#150-design-a-settings-page-for-a-saas-app-using-mui-what-do-you-use-and-why)

---

# Easy Questions (1-50)

## 1: What is Material UI?

Material UI, also written as MUI, is a React component library that follows Google's Material Design guidelines. It gives you ready-made components such as buttons, text fields, dialogs, menus, tables and data grids. You import them from `@mui/material` and style them with theme settings or the `sx` prop.

## 2: What is Material Design, and how is it related to MUI?

Material Design is a design system from Google. It describes how components should look, move and behave, including spacing, elevation (shadows), colors and motion. MUI turns those guidelines into React components, so you get the Material look without designing each piece yourself.

## 3: How do you install Material UI in a React project?

Install the core package together with its styling peer dependencies. The icons are a separate package.

```bash
npm install @mui/material @emotion/react @emotion/styled
npm install @mui/icons-material
```

Check the installation page in the MUI docs for the React version that the current release supports.

## 4: Why does Material UI need @emotion/react and @emotion/styled?

MUI uses Emotion as its default styling engine. Emotion generates the CSS classes for every component at runtime and inserts them into the page. `@emotion/react` and `@emotion/styled` are peer dependencies, so the package manager does not install them for you. You must add them yourself.

## 5: What is the @mui/icons-material package for?

It contains the Material Design icons as React components. Each icon is a separate module, so you import only the ones you use.

```jsx
import DeleteIcon from "@mui/icons-material/Delete";
import SearchIcon from "@mui/icons-material/Search";
```

Importing from the per-icon path keeps the bundle small.

## 6: How do you render a basic Button?

Import `Button` from `@mui/material` and pass the label as children. The `variant`, `color` and `size` props control how it looks.

```jsx
import Button from "@mui/material/Button";

export default function SaveButton() {
  return (
    <Button
      variant="contained"
      color="primary"
      size="medium"
      onClick={() => console.log("saved")}
    >
      Save
    </Button>
  );
}
```

## 7: What button variants does MUI provide?

The `variant` prop accepts `text`, `outlined` and `contained`. `text` is the flattest style and works well for less important actions. `outlined` adds a border, and `contained` adds a filled background with a shadow. `contained` is the default for the primary action on a screen.

## 8: Which values can the color prop take?

Most components accept `default`, `primary`, `secondary`, `error`, `info`, `success` and `warning`. Buttons and some other components also accept `inherit`, which takes the color from the parent element. The values map to palette entries in the theme, so changing the theme changes every component that uses them.

## 9: What is the sx prop?

The `sx` prop lets you write style rules directly on any MUI component. It accepts an object with CSS properties and shortcuts that use the theme. The values are converted to a class name, so you can use pseudo selectors, media queries and nested selectors.

```jsx
<Box
  sx={{
    p: 2,
    bgcolor: "primary.main",
    color: "common.white",
    "&:hover": { opacity: 0.9 },
  }}
/>
```

## 10: How is sx different from the style prop?

The `style` prop sets inline CSS on one element. Inline styles cannot use theme values, pseudo selectors or media queries. `sx` creates a class name with Emotion, reads values from the theme (for example `p: 2` becomes 16px with the default spacing), and supports responsive values. Use `sx` for MUI components and `style` only when you need a value computed at runtime.

## 11: What is the Box component?

`Box` is a `div` that accepts the `sx` prop and the `component` prop. It is the basic layout building block in MUI. You can change the rendered element with `component`, for example `<Box component="section" sx={{ py: 4 }}>`.

## 12: What is the Stack component used for?

`Stack` arranges its children in one row or one column with equal space between them. The `direction` prop sets the axis and `spacing` sets the gap, using theme spacing units.

```jsx
import Stack from "@mui/material/Stack";

<Stack direction="row" spacing={2}>
  <Button>One</Button>
  <Button>Two</Button>
</Stack>;
```

## 13: What does the Container component do?

`Container` centers its content horizontally and limits its width to the size of the current breakpoint. The `maxWidth` prop takes `xs`, `sm`, `md`, `lg`, `xl` or `false`. Use it as the outer wrapper of a page so long lines do not stretch across wide screens.

## 14: How does the Typography component work?

`Typography` renders text with the font styles from the theme. The `variant` prop picks a text style such as `h1`, `h2`, `subtitle1`, `body1`, `body2`, `caption` or `button`. Use it instead of plain `p` or `h1` tags when you want the theme's font settings.

```jsx
<Typography variant="h4" component="h1" gutterBottom>
  Dashboard
</Typography>
```

## 15: How do you change the HTML element that Typography renders?

Use the `component` prop. The `variant` controls the look and `component` controls the tag, so they are independent. For example, `<Typography variant="h2" component="h1">` looks like an h2 but is an h1 in the document.

## 16: How do you build a grid layout with the Grid component?

Wrap the items in a `Grid` with `container`, then give each item a `size`. The `size` prop is a number out of 12 columns. It replaces the old `xs`, `sm` and `md` props.

```jsx
import Grid from "@mui/material/Grid";

<Grid container spacing={2}>
  <Grid size={{ xs: 12, md: 6 }}>Left</Grid>
  <Grid size={{ xs: 12, md: 6 }}>Right</Grid>
</Grid>;
```

## 17: What is the default spacing unit in MUI?

The default spacing unit is 8px. Spacing values in `sx`, `Stack`, `Grid` and `theme.spacing` are multiplied by this unit. So `p: 2` in `sx` gives 16px, and `theme.spacing(3)` returns `'24px'`.

## 18: What are the default breakpoints in MUI?

The default breakpoints are `xs` at 0px, `sm` at 600px, `md` at 900px, `lg` at 1200px and `xl` at 1536px. They are used by responsive props such as `sx` values in arrays or objects, `Grid` sizes and `theme.breakpoints` helpers. You can change them in `createTheme`.

## 19: What does ThemeProvider do?

`ThemeProvider` passes a theme object down the component tree through React context. Every MUI component inside it reads colors, typography, spacing and breakpoints from that theme. Components outside the provider use the default MUI theme.

```jsx
import { ThemeProvider, createTheme } from "@mui/material/styles";

const theme = createTheme();

<ThemeProvider theme={theme}>
  <App />
</ThemeProvider>;
```

## 20: What is createTheme used for?

`createTheme` builds a complete theme object from the options you pass. It fills in every missing value with the MUI defaults. You use it to set the palette, typography, spacing, breakpoints and per-component defaults, then give the result to `ThemeProvider`.

## 21: What is CssBaseline?

`CssBaseline` is a component that applies a small reset of global styles. It normalizes margins, sets the body background and font from the theme, and makes sure box sizing is consistent. Put it once near the root of your app, inside `ThemeProvider`.

```jsx
import CssBaseline from "@mui/material/CssBaseline";

<ThemeProvider theme={theme}>
  <CssBaseline />
  <App />
</ThemeProvider>;
```

## 22: How do you add a text field with a label?

Use `TextField`. The `label` prop shows a floating label, `variant` picks the style (`outlined` is the default), and `value` and `onChange` control the input.

```jsx
import TextField from "@mui/material/TextField";

<TextField
  label="Email"
  variant="outlined"
  value={email}
  onChange={(e) => setEmail(e.target.value)}
/>;
```

## 23: What do FormControl and FormControlLabel do?

`FormControl` groups a label, an input and helper text, and it shares the error and disabled state with its children. `FormControlLabel` pairs a control such as a `Checkbox` or `Switch` with a text label. Clicking the label toggles the control, which makes it easier to use.

## 24: How do you create a checkbox, switch or radio button?

Import the control and pair it with `FormControlLabel` for a text label. Each control takes `checked` and `onChange`.

```jsx
import Checkbox from "@mui/material/Checkbox";
import FormControlLabel from "@mui/material/FormControlLabel";

<FormControlLabel
  control={
    <Checkbox checked={agree} onChange={(e) => setAgree(e.target.checked)} />
  }
  label="I agree to the terms"
/>;
```

## 25: How do you open and close a Dialog?

Keep an `open` boolean in state and pass it to `Dialog`. The `onClose` callback runs when the user clicks the backdrop or presses Escape, so set the state to `false` there. Put the buttons inside `DialogActions`.

```jsx
import Dialog from "@mui/material/Dialog";
import DialogTitle from "@mui/material/DialogTitle";
import DialogContent from "@mui/material/DialogContent";
import DialogActions from "@mui/material/DialogActions";

<Dialog open={open} onClose={() => setOpen(false)}>
  <DialogTitle>Delete item?</DialogTitle>
  <DialogContent>This cannot be undone.</DialogContent>
  <DialogActions>
    <Button onClick={() => setOpen(false)}>Cancel</Button>
  </DialogActions>
</Dialog>;
```

## 26: What is the Snackbar component for?

`Snackbar` shows a short, temporary message at the edge of the screen, such as "Saved". It hides itself after `autoHideDuration` milliseconds, and it calls `onClose` when that time passes. Pair it with an `Alert` to add a colored status style.

## 27: What are AppBar and Toolbar?

`AppBar` is the top bar of a page, usually holding the title, navigation and actions. Its `position` prop can be `fixed`, `absolute`, `sticky`, `static` or `relative`. `Toolbar` goes inside it and lays out the content with the correct height and padding for the screen size.

## 28: What is the Drawer component?

`Drawer` is a panel that slides in from an edge of the screen. It is often used for side navigation. The `variant` prop sets how it behaves: `temporary` (the default) overlays the page and closes on outside click, `persistent` stays open until closed, and `permanent` is always visible.

## 29: What are Chip and Avatar?

`Chip` shows a compact element for a tag, filter or small piece of information. It can be clickable and deletable through `onClick` and `onDelete`. `Avatar` shows a user image, initials or an icon in a circle or square shape. Both appear often in lists and headers.

## 30: What are Card, CardContent and CardActions?

`Card` is a surface with elevation for grouping related content. `CardContent` adds padding around the main body, and `CardActions` holds buttons at the bottom. `Card` uses `Paper` internally, so you can control its shadow with the `elevation` prop.

## 31: What is IconButton?

`IconButton` is a round button that holds only an icon. Always give it an accessible name, using `aria-label` or visible text in a tooltip, because screen readers cannot read an icon.

```jsx
import IconButton from "@mui/material/IconButton";
import DeleteIcon from "@mui/icons-material/Delete";

<IconButton aria-label="Delete item" onClick={handleDelete}>
  <DeleteIcon />
</IconButton>;
```

## 32: How do you put an icon before or after a button label?

Use the `startIcon` and `endIcon` props on `Button`. They take any element, usually an icon component from `@mui/icons-material`.

```jsx
import SendIcon from "@mui/icons-material/Send";

<Button variant="contained" endIcon={<SendIcon />}>
  Send
</Button>;
```

## 33: What does the Divider component do?

`Divider` draws a thin line to separate sections of content. It works in a column by default. Set `orientation="vertical"` for a vertical line, and `flexItem` when it sits inside a flex row such as a `Stack`.

## 34: How does the Tooltip component work?

`Tooltip` shows a short text hint when the user hovers or focuses its child. The `title` prop holds the text. The child must be able to hold a ref and accept mouse and focus events, so a plain DOM element or an MUI component works, but a custom function component needs to forward its ref.

## 35: What is the difference between Menu and Popover?

`Menu` is a list of options that opens next to an element, and it manages keyboard focus between its `MenuItem` children. `Popover` is a more general floating panel that can hold any content. Both are positioned by an `anchorEl` element and are closed through `onClose`.

## 36: What are Tabs and Tab?

`Tabs` shows a row of tabs, and `Tab` is one item in that row. The `value` prop on `Tabs` must match the `value` of the active `Tab`. The `onChange` handler receives the new value, which you use to switch the content below.

```jsx
<Tabs value={value} onChange={(event, newValue) => setValue(newValue)}>
  <Tab label="Overview" value="overview" />
  <Tab label="Settings" value="settings" />
</Tabs>
```

## 37: What is the Paper component?

`Paper` is a surface with a background color and a shadow. Its `elevation` prop goes from 0 to 24 and controls the depth of the shadow. Many other components, such as `Card`, `Menu` and `Dialog`, use `Paper` internally.

## 38: What are Skeleton, CircularProgress and LinearProgress for?

`Skeleton` shows a gray placeholder shape while content loads. `CircularProgress` is a spinning circle, and `LinearProgress` is a horizontal bar. Use the spinner when the length of the wait is unknown and the bar when you know how far along the task is, by setting `variant="determinate"` and `value`.

## 39: What does the Badge component do?

`Badge` puts a small label or dot on the corner of another element, such as an icon. It is commonly used for unread counts. The `badgeContent` prop sets the number, and `color` and `max` control its look and the largest number it shows.

## 40: What are List, ListItem, ListItemButton and ListItemText?

`List` is a container with list semantics. `ListItem` is a row inside it, and `ListItemButton` makes the row clickable with hover and focus styles. `ListItemText` renders the primary and secondary text in a consistent layout, and `ListItemIcon` places an icon at the start of the row.

## 41: What are Table, TableHead, TableBody and TableRow?

These components build a semantic HTML table with MUI styles. `Table` is the outer element, `TableHead` and `TableBody` group the rows, `TableRow` is one row, and `TableCell` holds the cell content. Wrap the table in `TableContainer` so it gets a paper surface and can scroll horizontally on small screens.

## 42: What is Autocomplete?

`Autocomplete` is an input that suggests options as the user types. You pass an `options` array and a `renderInput` function that returns a `TextField`. It handles keyboard selection, filtering and the dropdown list for you.

```jsx
import Autocomplete from "@mui/material/Autocomplete";

<Autocomplete
  options={["React", "Vue", "Svelte"]}
  renderInput={(params) => <TextField {...params} label="Framework" />}
/>;
```

## 43: What are Link and Breadcrumbs?

`Link` is a text link styled with the theme's link colors. Its `underline` prop controls when the underline appears. `Breadcrumbs` shows the path to the current page as a list of links separated by a symbol, and you pass the `Link` elements as children.

## 44: What does the Pagination component do?

`Pagination` shows page number buttons for a list of items that is split into pages. You pass the total number of pages in `count`, the current page in `page`, and an `onChange` handler that receives the new page number. It only shows the controls. Your code must fetch or slice the data.

## 45: Is Material UI the same as Material Design?

No. Material Design is the specification written by Google, and Material UI is one implementation of it for React. MUI follows most of the specification, but it also adds components and APIs that are specific to React, such as the `sx` prop and the theme system. You can also customize MUI so that it looks very different from the default Material style.

## 46: How do you write responsive styles with sx?

Pass an object whose keys are breakpoint names. Each value applies from that breakpoint upwards, so the style at `md` also applies to `lg` and `xl` unless you override it.

```jsx
<Box sx={{ width: { xs: "100%", md: "50%" }, fontSize: { xs: 14, md: 18 } }} />
```

## 47: What is the array syntax for responsive values in sx?

The array syntax lists values in order from the smallest breakpoint to the largest. The first value applies to `xs`, the second to `sm`, and so on. A `null` skips a breakpoint, which keeps the value from the previous breakpoint.

```jsx
<Box sx={{ width: ["100%", "50%", "33%"] }} />
```

The object syntax is easier to read when you skip breakpoints or use many of them, so many teams prefer it.

## 48: What is ButtonGroup?

`ButtonGroup` joins several buttons into one visual group with shared borders. It takes the same `variant`, `color` and `size` props as `Button`, and you can set those values once on the group. Use it for related choices, such as "Day", "Week" and "Month".

## 49: What is the Accordion component?

`Accordion` is a collapsible section. Its `AccordionSummary` is the clickable header, and its `AccordionDetails` is the content that appears when the section expands. Use `defaultExpanded` to open one by default, or `expanded` and `onChange` to control it yourself.

## 50: What is the Fab component?

`Fab` is a floating action button, a round button that sits on top of the page for the main action. Use `color`, `size` and `variant` (`circular` or `extended`) to change its look. `extended` shows a text label next to the icon.

# Moderate Questions (51-100)

## 51: How do you change the primary color of the theme?

Set `palette.primary` in `createTheme`. You can pass a single hex value, which MUI expands into `main`, `light`, `dark` and `contrastText`, or give the full object yourself.

```jsx
const theme = createTheme({
  palette: {
    primary: { main: "#0b6e4f" },
    secondary: { main: "#f4a261" },
  },
});
```

## 52: How do you add a custom color to the palette?

Add a new key under `palette` and give it a color object. Components can then read it with the `sx` shortcut or `theme.palette`. In TypeScript you also need to tell the compiler about the new key.

```jsx
const theme = createTheme({
  palette: {
    brand: { main: "#6a4c93", contrastText: "#fff" },
  },
});

<Box sx={{ bgcolor: "brand.main", color: "brand.contrastText" }} />;
```

## 53: How do you change the fonts across the whole app?

Set `typography.fontFamily` in the theme. You can also change the size, weight and line height of each variant, such as `h1` or `body1`.

```jsx
const theme = createTheme({
  typography: {
    fontFamily: '"Inter", "Helvetica", sans-serif',
    h1: { fontSize: "3rem", fontWeight: 700 },
  },
});
```

Load the font itself with a `link` tag or `@font-face`, because the theme only names it.

## 54: What are default props in the theme?

Under `components`, you can set `defaultProps` for a specific component name, such as `MuiButton`. Every instance of that component then gets those props unless a component sets them explicitly.

```jsx
const theme = createTheme({
  components: {
    MuiButton: {
      defaultProps: { disableElevation: true, variant: "contained" },
    },
  },
});
```

## 55: What are styleOverrides in the theme?

`styleOverrides` changes the CSS of a component's internal parts across the whole app. The keys are slot names such as `root`, and the values are style objects or functions that receive the props and theme. They are the right place for a global change to how every button looks.

```jsx
components: {
  MuiButton: {
    styleOverrides: {
      root: { textTransform: 'none', borderRadius: 8 },
    },
  },
},
```

## 56: What are theme variants?

Variants let a component have named styles that you choose with its `variant` prop. You define them under `components.<Name>.variants` as an array. Each entry has a `props` object that must match and a `style` object that applies when it does.

```jsx
const theme = createTheme({
  components: {
    MuiButton: {
      variants: [
        {
          props: { variant: "dashed" },
          style: { border: "1px dashed currentColor" },
        },
      ],
    },
  },
});

<Button variant="dashed">Upload</Button>;
```

Variant names outside MUI's built-in set, such as `dashed` here, work only when the theme defines them.

## 57: How does the styled function work?

`styled` from `@mui/material/styles` creates a new component from an existing one and attaches CSS to it. You pass a template object or a function that receives the props and the theme. The result is a normal React component.

```jsx
import { styled } from "@mui/material/styles";
import Button from "@mui/material/Button";

const RoundButton = styled(Button)(({ theme }) => ({
  borderRadius: theme.shape.borderRadius * 4,
  padding: theme.spacing(1, 3),
}));
```

## 58: What does shouldForwardProp do?

`shouldForwardProp` decides which props go on to the wrapped component or DOM element. Custom props that the styles need, such as `isActive`, should not reach the DOM, or React warns about unknown attributes. You pass a function to the `styled` options that returns `false` for those names.

```jsx
const Item = styled("div", {
  shouldForwardProp: (prop) => prop !== "isActive",
})(({ isActive }) => ({
  fontWeight: isActive ? 700 : 400,
}));
```

## 59: What are slots and slotProps?

Many MUI components are made of named parts, such as the root element, the input or the icon. `slots` lets you replace one part with your own component. `slotProps` passes props to a part without replacing it. Together they replace the older `components` and `componentsProps` APIs.

```jsx
<Autocomplete
  slots={{ paper: MyPaper }}
  slotProps={{ listbox: { sx: { maxHeight: 240 } } }}
  options={options}
  renderInput={(params) => <TextField {...params} />}
/>
```

## 60: How do you pass props to the input inside a TextField in v9?

In v9 the older `InputProps` and `inputProps` props are removed. Use `slotProps.input` for props of the underlying input component, such as an adornment. Use `slotProps.htmlInput` for props of the native `input` element, such as `min` or `maxLength`.

```jsx
<TextField
  label="Price"
  slotProps={{
    input: {
      endAdornment: <InputAdornment position="end">USD</InputAdornment>,
    },
    htmlInput: { min: 0, step: "0.01" },
  }}
/>
```

## 61: How do you connect MUI TextField to react-hook-form?

Use `Controller` from react-hook-form, which wraps the field and passes `value`, `onChange`, `onBlur` and `ref` into the MUI component. `Controller` gives you `field` and `fieldState`, so you can show the error text.

```jsx
import { Controller, useForm } from "react-hook-form";
import TextField from "@mui/material/TextField";

const { control, handleSubmit } = useForm({ defaultValues: { name: "" } });

<Controller
  name="name"
  control={control}
  rules={{ required: "Name is required" }}
  render={({ field, fieldState }) => (
    <TextField
      {...field}
      label="Name"
      error={!!fieldState.error}
      helperText={fieldState.error?.message}
    />
  )}
/>;
```

## 62: How does Autocomplete use options and labels?

Autocomplete needs a function that turns each option into text. The default `getOptionLabel` expects strings, so for objects you pass your own function. Use `isOptionEqualToValue` to tell it when two objects are the same, which matters when the selected value is a new object from the server.

```jsx
<Autocomplete
  options={users}
  getOptionLabel={(user) => user.name}
  isOptionEqualToValue={(option, value) => option.id === value.id}
  renderInput={(params) => <TextField {...params} label="User" />}
/>
```

## 63: How do you allow multiple selections in Autocomplete?

Set `multiple`, and make `value` an array. The selected items appear as chips inside the input. In v9 the way to render the selected values changed, so use `renderValue` to customize them.

```jsx
<Autocomplete
  multiple
  options={tags}
  value={selectedTags}
  onChange={(event, newValue) => setSelectedTags(newValue)}
  renderInput={(params) => <TextField {...params} label="Tags" />}
/>
```

## 64: How do you build server-side search with Autocomplete?

Turn off client-side filtering with `filterOptions={(x) => x}`, then listen to `onInputChange` and fetch new options. Use the `loading` prop to show progress while the request runs. Debounce the request so you do not send one for every keystroke.

```jsx
<Autocomplete
  options={results}
  filterOptions={(x) => x}
  loading={loading}
  onInputChange={(event, text) => fetchResults(text)}
  renderInput={(params) => <TextField {...params} label="Search" />}
/>
```

## 65: How does the Select component work?

`Select` shows a dropdown with `MenuItem` children. Give it a `value` and an `onChange` handler, and the handler receives an event whose `target.value` is the new value. Each `MenuItem` needs a `value` prop that matches what you store in state.

```jsx
import Select from "@mui/material/Select";
import MenuItem from "@mui/material/MenuItem";

<Select value={size} onChange={(e) => setSize(e.target.value)}>
  <MenuItem value="s">Small</MenuItem>
  <MenuItem value="m">Medium</MenuItem>
</Select>;
```

## 66: What does the reason argument in Dialog onClose tell you?

The `onClose` callback receives an event and a `reason` string. The reason is `backdropClick` or `escapeKeyDown`, so you can ignore one of them. This replaces the `disableEscapeKeyDown` prop, which v9 removed.

```jsx
<Dialog
  open={open}
  onClose={(event, reason) => {
    if (reason === "backdropClick") return; // keep the dialog open
    setOpen(false);
  }}
/>
```

## 67: How do you use useMediaQuery?

`useMediaQuery` returns `true` when a CSS media query matches. You can pass a query string or a theme breakpoint helper. Use it when the JavaScript logic should change, not only the styles. For pure layout changes, `sx` breakpoints are enough.

```jsx
import useMediaQuery from "@mui/material/useMediaQuery";
import { useTheme } from "@mui/material/styles";

const theme = useTheme();
const isDesktop = useMediaQuery(theme.breakpoints.up("md"));
```

## 68: What do the theme.breakpoints helpers return?

`theme.breakpoints.up('md')` returns a media query string for the `md` breakpoint and wider. `down('md')` returns the query for narrower screens. `between('sm', 'md')` covers a range, and `only('md')` covers exactly that breakpoint. The strings work with `useMediaQuery` and with `@media` in `styled` or `sx`.

## 69: How do responsive sizes work in Grid?

The `size` prop accepts an object with breakpoint keys, the same as `sx`. Each item can change its width at each screen size. A value of `'grow'` lets the item fill the remaining space in a row.

```jsx
<Grid container spacing={2}>
  <Grid size={{ xs: 12, sm: "grow" }}>Main</Grid>
  <Grid size={{ xs: 12, sm: "auto" }}>Sidebar</Grid>
</Grid>
```

## 70: How do you add space or an offset to a Grid item?

The `offset` prop shifts an item to the right by a number of columns, which leaves an empty gap before it. It takes the same breakpoint object as `size`. Use it to center a smaller block or to skip a column, without adding an empty item.

```jsx
<Grid container>
  <Grid size={6} offset={3}>
    Centered half-width item
  </Grid>
</Grid>
```

## 71: When should you use Stack and when should you use Grid?

Use `Stack` for a single row or column of items where the gap is all you need. Use `Grid` when you want a 12-column layout where items wrap and change width at each breakpoint. A page often uses a `Grid` for the overall layout and `Stack` for the items inside each cell.

## 72: How do you show a Tooltip on a disabled button?

A disabled button does not fire mouse events, so the tooltip would never open. Wrap the button in a `span` and put the tooltip on the `span`. MUI also shows a console warning in this case, so the wrapper removes that warning.

```jsx
<Tooltip title="You need to accept the terms first">
  <span>
    <Button disabled>Continue</Button>
  </span>
</Tooltip>
```

## 73: How do you show a Snackbar with an Alert?

Put an `Alert` inside the `Snackbar` as its child. The `severity` prop sets the color and icon, and the `onClose` handler on the Snackbar hides it. Keep the open state in your own component.

```jsx
import Snackbar from "@mui/material/Snackbar";
import Alert from "@mui/material/Alert";

<Snackbar open={open} autoHideDuration={4000} onClose={() => setOpen(false)}>
  <Alert severity="success" onClose={() => setOpen(false)}>
    Changes saved
  </Alert>
</Snackbar>;
```

## 74: How do you add a dark mode toggle?

With color schemes enabled in the theme, call the `useColorScheme` hook from `@mui/material/styles`. It returns `mode` and `setMode`. Set the mode to `'light'`, `'dark'` or `'system'` from a button or a menu.

```jsx
import { useColorScheme } from "@mui/material/styles";
import Button from "@mui/material/Button";

function ThemeToggle() {
  const { mode, setMode } = useColorScheme();
  return (
    <Button onClick={() => setMode(mode === "dark" ? "light" : "dark")}>
      Switch theme
    </Button>
  );
}
```

## 75: What does the cssVariables option do?

When `cssVariables` is turned on in `createTheme`, MUI writes theme values as CSS custom properties on the root element, such as `--mui-palette-primary-main`. Components then read those variables, so switching between light and dark mode only changes the variables, and the components do not re-render. Plain CSS can use the same variables too.

## 76: How do you set up light and dark color schemes?

Put a `colorSchemes` object in `createTheme` with one entry for `light` and one for `dark`. Each entry can override the palette. Turn on `cssVariables` as well, and MUI builds the theme for both modes at once.

```jsx
const theme = createTheme({
  cssVariables: true,
  colorSchemes: {
    light: { palette: { background: { default: "#fafafa" } } },
    dark: { palette: { background: { default: "#121212" } } },
  },
});
```

## 77: What is InitColorSchemeScript and why does it matter?

`InitColorSchemeScript` is a component that adds a small inline script to the document head. The script sets the right color scheme class before the page paints, so users do not see a flash of the wrong theme. Render it before the rest of the app, usually as the first child of `body`.

```jsx
import InitColorSchemeScript from "@mui/material/InitColorSchemeScript";

<body>
  <InitColorSchemeScript attribute="class" />
  <ThemeProvider theme={theme}>
    <App />
  </ThemeProvider>
</body>;
```

## 78: How do you open a Menu from a button?

Store the button element in state with a ref or the click event's `currentTarget`, and pass it to the `Menu` as `anchorEl`. The `open` prop is `Boolean(anchorEl)`, and `onClose` sets the anchor back to `null`.

```jsx
const [anchorEl, setAnchorEl] = useState(null);

<Button onClick={(e) => setAnchorEl(e.currentTarget)}>Open</Button>
<Menu anchorEl={anchorEl} open={Boolean(anchorEl)} onClose={() => setAnchorEl(null)}>
  <MenuItem onClick={() => setAnchorEl(null)}>Profile</MenuItem>
</Menu>
```

## 79: How do you use Popover with content that is not a list?

`Popover` takes the same `anchorEl`, `open` and `onClose` props as `Menu`. Its children can be any layout, such as a form or a short message. Set `anchorOrigin` and `transformOrigin` to control where the panel attaches to the anchor.

```jsx
<Popover
  open={open}
  anchorEl={anchorEl}
  onClose={() => setAnchorEl(null)}
  anchorOrigin={{ vertical: "bottom", horizontal: "left" }}
>
  <Box sx={{ p: 2 }}>Filter settings go here</Box>
</Popover>
```

## 80: How do you switch between temporary and permanent drawers?

Use the `variant` prop on `Drawer` and choose based on screen size. A common pattern reads `useMediaQuery` and sets `variant="permanent"` on desktop and `variant="temporary"` on mobile. The `open` and `onClose` props only matter for the temporary variant.

```jsx
const isDesktop = useMediaQuery(theme.breakpoints.up("md"));

<Drawer
  variant={isDesktop ? "permanent" : "temporary"}
  open={isDesktop || open}
  onClose={() => setOpen(false)}
>
  <List>...</List>
</Drawer>;
```

## 81: How do you add sorting to a Table?

Use `TableSortLabel` inside a `TableCell` that has `sortDirection`. Keep the current column and direction in state, and sort the rows yourself before rendering them. MUI does not sort the data for you in the plain `Table`.

```jsx
<TableCell sortDirection={orderBy === "name" ? order : false}>
  <TableSortLabel
    active={orderBy === "name"}
    direction={orderBy === "name" ? order : "asc"}
    onClick={() => handleSort("name")}
  >
    Name
  </TableSortLabel>
</TableCell>
```

## 82: How does TablePagination work?

`TablePagination` shows the page controls and the rows-per-page selector under a table. You pass `count` (the total number of rows), `page` (zero-based), `rowsPerPage`, and handlers for `onPageChange` and `onRowsPerPageChange`. It does not slice the rows, so your code must render only the current page.

```jsx
<TablePagination
  component="div"
  count={rows.length}
  page={page}
  rowsPerPage={rowsPerPage}
  onPageChange={(event, newPage) => setPage(newPage)}
  onRowsPerPageChange={(e) => {
    setRowsPerPage(+e.target.value);
    setPage(0);
  }}
/>
```

## 83: How do you render a basic DataGrid?

Install `@mui/x-data-grid` and pass `rows` and `columns` to `DataGrid`. Each row needs a unique `id` field, or you must pass `getRowId`. The grid has a fixed height, so wrap it in a container with a height or pass `height` through the parent.

```jsx
import { DataGrid } from "@mui/x-data-grid";

const columns = [
  { field: "name", headerName: "Name", width: 180 },
  { field: "role", headerName: "Role", width: 140 },
];

<div style={{ height: 400, width: "100%" }}>
  <DataGrid rows={rows} columns={columns} />
</div>;
```

## 84: How do you load DataGrid pages from a server?

Set `paginationMode="server"` and give `rowCount` the total from the server. Keep the `paginationModel` in state, and fetch the matching page in `onPaginationModelChange`. The grid only renders the rows you pass in, so the server must return the page.

```jsx
<DataGrid
  rows={rows}
  columns={columns}
  rowCount={totalCount}
  paginationMode="server"
  paginationModel={paginationModel}
  onPaginationModelChange={setPaginationModel}
  loading={loading}
/>
```

## 85: How do you use DatePicker?

Wrap the app or form in `LocalizationProvider` and give it a date adapter. The adapter connects the picker to a date library. `AdapterDayjs` is one option, and it needs the `dayjs` package installed.

```jsx
import { LocalizationProvider, DatePicker } from "@mui/x-date-pickers";
import { AdapterDayjs } from "@mui/x-date-pickers/AdapterDayjs";

<LocalizationProvider dateAdapter={AdapterDayjs}>
  <DatePicker label="Start date" value={startDate} onChange={setStartDate} />
</LocalizationProvider>;
```

## 86: What are Fade, Grow, Slide and Zoom?

These are transition components that animate an element when it mounts or unmounts. They are used for dialogs, menus, tooltips and any element that uses the `TransitionComponent` or `slots.transition` slot. You can also use them directly by wrapping your own content and passing `in`.

## 87: What is ToggleButtonGroup?

`ToggleButtonGroup` is a set of buttons where one or more can be selected, like a text style toolbar. Each `ToggleButton` has a `value`. The `onChange` handler receives the new value, which is `null` when the user deselects the only selected item when `exclusive` is set.

```jsx
<ToggleButtonGroup
  value={align}
  exclusive
  onChange={(e, next) => setAlign(next)}
>
  <ToggleButton value="left">Left</ToggleButton>
  <ToggleButton value="center">Center</ToggleButton>
</ToggleButtonGroup>
```

## 88: How do you build a Stepper?

Render a `Stepper` with an `activeStep` number, and put one `Step` with a `StepLabel` inside for each step. The `activeStep` index is zero-based. Move it forward in a button handler to go to the next step.

```jsx
<Stepper activeStep={activeStep}>
  <Step>
    <StepLabel>Account</StepLabel>
  </Step>
  <Step>
    <StepLabel>Address</StepLabel>
  </Step>
  <Step>
    <StepLabel>Review</StepLabel>
  </Step>
</Stepper>
```

## 89: How do you use Tabs with React Router?

Give each `Tab` a `component` of `Link` from React Router and an `to` value. Compute the current `value` from `useLocation`, so the active tab follows the URL. This keeps the tabs in sync with the browser's back and forward buttons.

```jsx
import { Link as RouterLink, useLocation } from "react-router";

const location = useLocation();

<Tabs value={location.pathname}>
  <Tab label="Overview" value="/reports" component={RouterLink} to="/reports" />
  <Tab
    label="Details"
    value="/reports/details"
    component={RouterLink}
    to="/reports/details"
  />
</Tabs>;
```

## 90: How do you use the MUI Link with React Router?

Pass the router's link component with the `component` prop, so the element is a real anchor that the router controls. The `to` prop then works as it does in the router. Use the same pattern on `Button` when a button should navigate.

```jsx
import Link from "@mui/material/Link";
import { Link as RouterLink } from "react-router";

<Link component={RouterLink} to="/settings" underline="hover">
  Settings
</Link>;
```

## 91: How do you make a Button render as a link?

Set `href` on `Button`. MUI then renders an `a` element, which gives the browser's normal link behavior, including middle-click to open in a new tab. You can also pass `component` to use a router link as shown in the previous answer.

```jsx
<Button
  href="https://example.com/docs"
  target="_blank"
  rel="noopener noreferrer"
>
  Read the docs
</Button>
```

## 92: How do you turn off the ripple effect?

Set `disableRipple` on a component such as `Button`, `IconButton` or `ListItemButton`. This removes the click animation but keeps the hover and focus styles. You can also turn it off for the whole app through the theme's `components` settings.

## 93: Can sx slow down a large list?

It can, if each row creates many unique style rules. Emotion caches class names by their CSS, so rows with the same styles share one class. Problems appear when each row builds a new style object with values that differ per row. Move the shared styles into one object outside the list, or use a `styled` component, so the styles are created once.

## 94: How do you show a loading overlay?

Use `Backdrop` with a `CircularProgress` inside it. Set `open` to the loading state and `sx={{ zIndex: (theme) => theme.zIndex.drawer + 1 }}` if the overlay must sit above the app's drawer. The backdrop covers the page and blocks clicks while the request runs.

```jsx
<Backdrop
  open={loading}
  sx={{ color: "#fff", zIndex: (theme) => theme.zIndex.drawer + 1 }}
>
  <CircularProgress color="inherit" />
</Backdrop>
```

## 95: What is ClickAwayListener?

`ClickAwayListener` runs a callback when the user clicks outside its child. It is useful for custom dropdowns or panels that are not MUI's `Menu` or `Popover`. The child must be a single element that can hold a ref.

```jsx
import ClickAwayListener from "@mui/material/ClickAwayListener";

<ClickAwayListener onClickAway={() => setOpen(false)}>
  <Box>{open && <Panel />}</Box>
</ClickAwayListener>;
```

## 96: What is Portal and when do you use it?

`Portal` renders its children into a DOM node outside the parent component, by default at the end of `body`. Dialogs, menus and tooltips use it so that they are not clipped by a parent with `overflow: hidden`. You can use it directly, and `disablePortal` on some components turns it off.

## 97: When would you use Modal directly instead of Dialog?

`Dialog` is a `Modal` with a paper surface and standard title and content slots. Use `Modal` when you need a custom panel, such as a full-screen image viewer. You must give it one child element that can hold a ref, and it handles the backdrop, focus trap and Escape key for you.

## 98: How do you find the style that applies to an MUI element?

Open the browser developer tools and inspect the element. Most MUI elements get class names like `MuiButton-root` and `MuiButton-containedPrimary`, so you can search for them. The Emotion classes that hold the styles appear as `css-` names in the page, and their rules show which `sx`, `styleOverrides` or theme values apply.

## 99: How do you read the theme inside a component?

Call `useTheme` from `@mui/material/styles`. It returns the theme from the nearest `ThemeProvider`. Use it when you need a value in JavaScript, such as a color for a canvas or a breakpoint for a hook. For styles, prefer `sx` or `styled`, which read the theme for you.

```jsx
import { useTheme } from "@mui/material/styles";

function Chart() {
  const theme = useTheme();
  return <canvas data-color={theme.palette.primary.main} />;
}
```

## 100: How do you change the theme for one part of the page?

Nest a second `ThemeProvider` around that part. The inner provider's theme replaces the outer one for every component inside it. Pass a complete theme created with `createTheme`. If you want to build on the outer theme instead, pass a function, which receives the outer theme and returns the new one.

```jsx
const darkTheme = createTheme({ palette: { mode: "dark" } });

<ThemeProvider theme={appTheme}>
  <Header />
  <ThemeProvider theme={darkTheme}>
    <Sidebar />
  </ThemeProvider>
</ThemeProvider>;
```

# Advanced Questions (101-150)

## 101: How does MUI generate and insert its styles?

By default MUI uses Emotion. Each `sx` object, `styled` call and theme override is turned into CSS text, hashed into a class name and inserted into a `style` tag in the document. Identical CSS reuses the same class, which keeps the number of rules small. This happens at render time in the browser, or on the server during SSR, where Emotion collects the styles and sends them in the HTML.

## 102: What does StyledEngineProvider with injectFirst do?

`StyledEngineProvider` controls where MUI's style tags are placed in the document head. With `injectFirst`, MUI inserts its styles before any other styles, so your own CSS wins when the specificity is equal. This matters when the app also loads global CSS from another library, such as Bootstrap or a CSS reset.

```jsx
import { StyledEngineProvider } from "@mui/material/styles";

<StyledEngineProvider injectFirst>
  <App />
</StyledEngineProvider>;
```

## 103: How do you use MUI together with Tailwind CSS?

Put `injectFirst` on `StyledEngineProvider` so MUI styles come first, then let Tailwind utility classes override them where needed. Tailwind's preflight reset can clash with `CssBaseline`, so turn off one of them. Some teams also wrap the Tailwind CSS in a CSS cascade layer so the order is explicit and does not depend on import order.

## 104: What does the cssVariables option change at runtime?

With `cssVariables` on, the theme values become CSS custom properties on `:root` or on a selector you choose. A `sx` value such as `color: 'primary.main'` is written as `var(--mui-palette-primary-main)`. A theme change or a color scheme switch updates the variables in the browser, so the styles update without MUI generating new class names.

## 105: How do you use MUI with the Next.js App Router?

Components that use hooks, events or the theme must be client components, so put `'use client'` at the top of those files. Layout and page files can stay on the server. Wrap the app in `AppRouterCacheProvider` from `@mui/material-nextjs/v15-appRouter` (or the path that matches your Next.js version) so Emotion styles are collected during server rendering.

```jsx
"use client";

import { AppRouterCacheProvider } from "@mui/material-nextjs/v15-appRouter";

export default function RootLayout({ children }) {
  return <AppRouterCacheProvider>{children}</AppRouterCacheProvider>;
}
```

## 106: Why does the App Router need a special cache provider?

Next.js App Router streams HTML in chunks and reads styles from the server response. Without a cache provider, Emotion styles that are created during rendering can arrive too late or get lost, which causes a flash of unstyled content. `AppRouterCacheProvider` hooks Emotion into the streaming render, so the styles are sent with the first HTML.

## 107: How do you avoid a hydration mismatch with color schemes?

The server does not know the user's saved theme, so the first render on the client can differ from the server HTML. Render `InitColorSchemeScript` before the app so the saved choice is applied before the first paint. In components that show mode-dependent UI, such as a toggle icon, wait until the component has mounted on the client before you render the value from `useColorScheme`, and show a neutral placeholder until then.

## 108: How do you keep the bundle small when importing MUI?

Import each component from its own path, such as `@mui/material/Button`, or rely on a bundler that removes unused code from the barrel import `@mui/material`. Path imports are the safest option across tools. Bundlers such as Next.js can also rewrite barrel imports through a setting like `optimizePackageImports`, which you should verify in your build output.

## 109: How do you reduce the size of icon bundles?

Import icons from their individual files, such as `@mui/icons-material/Delete`, and avoid `import { Delete } from '@mui/icons-material'`, which can pull in a much larger module in some setups. Keep the number of icons small in shared layouts. Check the bundle with a visualizer tool to confirm the result.

## 110: How does Emotion cache work across components?

Emotion keeps a cache that maps a serialized CSS string to its class name. When two elements request the same styles, they reuse one class. A cache per request is needed on the server, so one user's styles never leak into another user's HTML. On the client there is one cache, which is created by the default `CacheProvider`.

## 111: Why can dynamic sx values hurt performance?

Each new combination of CSS values creates a new class name and a new `style` rule. If you build a style from a value that changes on every frame, such as a mouse position, Emotion does a lot of work and the browser recalculates styles often. Move the changing value into a CSS variable or a plain `style` prop, and keep the rest of the styles stable.

## 112: How does MUI resolve multiple theme variants?

MUI applies every variant whose `props` object matches the component's props, in the order they appear in the array. Later entries override earlier ones for the same CSS property. Keep the matches specific, so one variant does not unexpectedly apply to another combination of props.

## 113: In what order are styles combined for an MUI component?

MUI merges styles from several sources. The base styles of the component come first, then the theme's `styleOverrides` and variants, then the props that change the look, such as `color` and `size`, and the `sx` prop comes last. Because `sx` is last, it wins over the other sources when the same property appears in more than one place.

## 114: How do you build a custom component that keeps theme props?

Use `styled` on a MUI component and pass a `shouldForwardProp` function for your custom props. The new component keeps the theme behavior and its `sx` support, and you can read the theme values in the style function.

```jsx
const StatusChip = styled(Chip, {
  shouldForwardProp: (prop) => prop !== "status",
})(({ theme, status }) => ({
  borderColor:
    status === "ok" ? theme.palette.success.main : theme.palette.error.main,
}));
```

## 115: How do you add a custom palette key in TypeScript?

Use module augmentation. Declare the new palette key in the `@mui/material/styles` module, and then TypeScript accepts the key in `createTheme` and in `sx`. Without this, the compiler rejects the custom key.

```ts
import "@mui/material/styles";

declare module "@mui/material/styles" {
  interface Palette {
    brand: Palette["primary"];
  }
  interface PaletteOptions {
    brand?: PaletteOptions["primary"];
  }
}
```

## 116: How do you write a wrapper component that forwards refs?

Use `forwardRef` when your component wraps an MUI component and should pass a ref to the DOM element. Spread the remaining props onto the MUI component, so `sx`, `className` and event handlers still work for the caller. React 19 also accepts `ref` as a normal prop, which makes the wrapper simpler in new code.

```jsx
import { forwardRef } from "react";
import Button from "@mui/material/Button";

export const PrimaryButton = forwardRef(function PrimaryButton(props, ref) {
  return <Button ref={ref} variant="contained" {...props} />;
});
```

## 117: How do the slots pattern and slot props work together?

Each slot is a name for one part of the component's DOM, such as `root`, `input` or `paper`. You pass a component to `slots` to replace that part, and an object to `slotProps` to change the props of the default part. The component passes the right props to each slot, so your replacement still receives the state and event handlers it needs.

## 118: What replaced GridLegacy in v9?

In v9 `GridLegacy` was removed, and `Grid` is the flexbox-based grid that uses the `size` prop. It was introduced as Grid2 in the v5 releases and became the default `Grid` in v7. Code that used `item`, `xs`, `sm` and the other legacy props must move to `size`. The codemods in the upgrade guide cover most of these changes, but check the edge cases by hand.

## 119: How does MUI handle focus in a Dialog?

The `Dialog` uses a focus trap, so Tab and Shift Tab stay inside the dialog while it is open. When it closes, focus returns to the element that had it before. Set `autoFocus` on a control inside the dialog to choose the first focused element. Avoid removing the dialog's own focus handling, because screen reader users depend on it.

## 120: How does MUI support accessibility in complex components?

Most components set the right ARIA roles and states for you. Menus and tabs use a roving `tabindex`, so only the active item is in the tab order, and arrow keys move focus between items. Give dialogs a title through `aria-labelledby` (MUI does this when you use `DialogTitle`), and always label icon-only buttons.

## 121: What changed for focus in Menu and Tabs in v9?

v9 changed how `Menu`, `MenuList` and `Tabs` handle focus and `tabindex`. Tab and MenuItem now throw an error when they are used outside a `Tabs` or `Menu`, which catches mistakes earlier. If your code depended on the old focus order or on the old tab index values, test the keyboard flow again after the upgrade.

## 122: How do you migrate Autocomplete to the v9 API?

The `renderTags` prop became `renderValue`. The `getTagProps` function became `getItemProps`, and `focusedTag` became `focusedItem`. With `freeSolo`, `getOptionLabel` and `isOptionEqualToValue` now accept strings as well as objects, so you can drop code that converted strings to objects.

## 123: What is a good plan for upgrading an app to MUI v9?

Upgrade one major version at a time, starting from your current version, so each codemod and changelog applies. Read the upgrade guide for the target major version and run the matching `@mui/codemod` version. Then fix the remaining changes by hand, such as removed props, changed `slots` names and focus behavior. Finally, run the test suite and check the keyboard and screen reader behavior of the components you changed.

## 124: What are codemods and how does MUI use them?

A codemod is a script that rewrites source code automatically. MUI publishes codemods in the `@mui/codemod` package. Each codemod targets one change, such as moving Grid props to `size`. Run the one that matches your target version, review the diff with `git diff`, and run the formatter afterward.

## 125: Why were system props like mt and color removed from Box and Typography?

System props were a shortcut for spacing and color on components, such as `<Box mt={2}>`. They made the component API larger and mixed styling with layout props. `sx` covers the same cases with one consistent syntax, and it supports the same theme shortcuts. In v9 these props are removed, so move them into `sx`, for example `<Box sx={{ mt: 2 }}>`.

## 126: What does the nativeButton prop do in v9?

`nativeButton` is a prop on `ButtonBase` and the components built on it. It tells the component whether the root element is a real `button`. When it is `false`, for example on a `div` used as a clickable card, MUI adds the role and keyboard handling that a native button would have. Set it when you render a button-like component as a different element.

## 127: How did the click events change in ButtonBase in v9?

In v9 Enter and Space presses bubble up the tree like other events, so a parent listener sees them. `onClick` is now typed to receive a `MouseEvent`, so update handlers that expect a different event shape. Disabled elements that are not native buttons no longer run their handlers. Review any custom code that checks `event.detail` or that relies on handlers running on disabled elements.

## 128: What does the pointer event change in Slider mean for custom code?

`Slider` now uses pointer events instead of mouse events. If you attached `onMouseDown` to a slider or to a wrapper that depends on the slider's drag behavior, switch to `onPointerDown`. Pointer events also cover touch and pen input, so the same code works on mobile without a separate touch handler.

## 129: How do you handle very large tables and lists?

Use virtualization, which renders only the rows that are on screen. MUI X `DataGrid` does this for you, so it stays fast with thousands of rows. For plain MUI lists, use a library such as `react-window` or TanStack Virtual with `ListItemButton` rows, and keep the row height fixed so the math is simple.

## 130: How does DataGrid virtualization work?

The grid measures the visible area and renders only the rows and columns that fit, plus a small buffer. As the user scrolls, it unmounts the rows that leave the view and mounts the new ones. Fixed row heights make this faster, because the grid can calculate positions without measuring each row. Custom cell renderers should be light, since they run for every visible cell.

## 131: How do you do server-side sorting and filtering in DataGrid?

Set `sortingMode="server"` and `filterMode="server"`, then listen to `onSortModelChange` and `onFilterModelChange`. Send the sort and filter models to your API, and pass back only the rows for the current page. Keep `rowCount` in sync with the filtered total, so the pagination numbers are correct.

```jsx
<DataGrid
  rows={rows}
  columns={columns}
  sortingMode="server"
  filterMode="server"
  onSortModelChange={(model) => setSortModel(model)}
  onFilterModelChange={(model) => setFilterModel(model)}
  rowCount={total}
  paginationMode="server"
/>
```

## 132: How do you customize DataGrid with slots and column types?

DataGrid lets you replace its toolbar, footer, and other parts through `slots`, and change their props through `slotProps`. Column types let you define a shared set of defaults, such as a `date` column with a custom formatter, and reuse them across columns. This keeps the column definitions short and consistent.

## 133: How do controlled and uncontrolled components work in MUI?

A controlled component gets its value from the `value` prop and reports changes through `onChange`. An uncontrolled component keeps its own state and starts from `defaultValue` or `defaultChecked`. MUI supports both, and mixing them on one element causes React warnings. Pick one approach per field, and keep controlled fields in sync with your form library or state.

## 134: How do you test MUI components with React Testing Library?

Query by role and label, the way a user finds the control, for example `getByRole('button', { name: 'Save' })` or `getByLabelText('Email')`. For a `Select`, open it with a click on the combobox, then pick the option with `getByRole('option')`. Use `userEvent` rather than `fireEvent`, because it runs the full sequence of events that MUI listens to.

```jsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

await userEvent.click(screen.getByRole("combobox"));
await userEvent.click(screen.getByRole("option", { name: "Medium" }));
```

## 135: How do you test a Dialog or Menu that renders in a portal?

The portal content is attached to `document.body`, not to the component's container. `screen` searches the whole document, so `screen.getByRole('dialog')` finds it. Assert that the dialog is gone after a close action with `waitForElementToBeRemoved` or `expect(...).not.toBeInTheDocument()` because the transition takes a moment to finish.

## 136: How do you handle multi-brand theming?

Create one theme per brand with `createTheme` and choose the theme at the top level, based on the domain, a user setting, or a build flag. Keep shared options, such as the component defaults, in a base object and spread it into each brand theme. Use nested `ThemeProvider` only for small local changes, not for whole brands.

## 137: Do portal components receive the theme?

Yes. A portal only changes where the DOM nodes are placed. React context still flows through the component tree, so a `Dialog` rendered inside a `ThemeProvider` reads that theme even when its DOM is at the end of `body`. This is also why the Emotion cache and the theme must be shared across the whole React tree.

## 138: How does Popper decide where to place content?

`Popper` places its children next to an `anchorEl` based on `placement`, such as `bottom-start`. When there is not enough room, it flips to another side and keeps the content inside the viewport. The `disablePortal` prop keeps the content in its parent DOM node, which can help when the content must move with a scrolling parent.

## 139: How do you keep large forms fast?

Each controlled `TextField` re-renders on every keystroke, so a form with many fields can lag. Use react-hook-form with `Controller` for each field, so only the changed field re-renders. Split large forms into smaller components, and memoize the field components that do not need to update when the rest of the form changes.

## 140: How do you support right-to-left layouts?

Set `direction: 'rtl'` in `createTheme`. MUI then flips margins, paddings and some icons. Add an Emotion cache with the `stylis-plugin-rtl` plugin, so the CSS that uses physical left and right values is flipped too.

```jsx
import createCache from "@emotion/cache";
import { CacheProvider } from "@emotion/react";
import rtlPlugin from "stylis-plugin-rtl";

const rtlCache = createCache({ key: "muirtl", stylisPlugins: [rtlPlugin] });

<CacheProvider value={rtlCache}>
  <ThemeProvider theme={createTheme({ direction: "rtl" })}>
    <App />
  </ThemeProvider>
</CacheProvider>;
```

## 141: Why does the Emotion cache need a container option in some apps?

Emotion inserts style tags into `document.head` by default. Inside an iframe or a shadow DOM, the styles must go into that document or root instead. `createCache({ key, container })` sets the element where Emotion places its style tags. Use a unique `key` for each cache, so two caches on the same page do not clash.

## 142: How do you render user-supplied HTML safely with Typography?

Do not pass raw HTML into `Typography` with `dangerouslySetInnerHTML` unless it has been sanitized. Sanitize the HTML with a library such as DOMPurify on the server or before rendering, and render it into a container with the `component` prop set to a safe tag. Most content can be shown as plain text, which avoids the risk.

## 143: How do you build a design system on top of MUI?

Wrap the MUI components in your own components that set the variant, size and color defaults your brand uses. Keep the theme as the single source of values, and expose your own props for the cases you support. This keeps app teams from using raw MUI values that break the brand, and it makes future MUI upgrades easier to manage.

## 144: How do you choose between MUI and Base UI?

Base UI, published as `@base-ui/react`, is the unstyled component library from the MUI team. It supplies the behavior and accessibility without any styles, so you can use your own design system. MUI is the right choice when you want the Material look and the theme system out of the box. Base UI fits teams that already have a design system and want the behavior without the Material styles.

## 145: A Select inside a Dialog appears behind the dialog. What do you check?

Both the dialog and the menu use the theme's `zIndex` values. Check that the menu is rendered in a portal, which is the default, and that no parent has a `transform` or `z-index` that creates a new stacking context. If a custom container is involved, set the `container` or `disablePortal` prop to fix the layering.

## 146: Why does a Tooltip warn that its child is disabled?

A disabled button does not fire mouse events, so the tooltip cannot open or close on it. MUI warns to remind you. Wrap the disabled element in a `span`, as shown in the moderate section, and put the tooltip on the `span`.

## 147: How do you avoid hydration mismatches with useMediaQuery?

On the server there is no window, so `useMediaQuery` cannot know the answer in the first render. This can cause a mismatch between server HTML and the client. Pass `defaultMatches` to set the value used for the first render. Leave `noSsr` at its default of `false`, so the hook renders `defaultMatches` on the server and on the first client render, then updates after mount. Choose the default that matches the most common device.

```jsx
const isDesktop = useMediaQuery(theme.breakpoints.up("md"), {
  defaultMatches: false,
});
```

## 148: Why does sx not work on my custom component?

`sx` is a prop that MUI components read. A custom component receives `sx` as a plain prop and does nothing with it unless it passes it on to an MUI element. Spread the props onto the MUI component, or wrap your component with `styled` to get `sx` support for free.

## 149: How do you handle a complex app with a large MUI codebase?

Set up one theme, one set of wrapper components and one place for data fetching and forms, so the screens stay consistent. Use the DataGrid and date pickers from MUI X for the heavy UI, and load them with dynamic imports on the routes that need them. Measure bundle size and rendering time in each release, and keep the upgrade path in mind by using public APIs and not the internal class names.

## 150: Design a settings page for a SaaS app using MUI. What do you use, and why?

Use a `Container` with a `Stack` for the page layout, a `Tabs` row or a `Drawer` for sections, and a `Grid` for form fields in two columns on desktop and one column on mobile. Use `react-hook-form` with `Controller` for the fields, and `Snackbar` with `Alert` for the save result. Keep the theme in one file, use `sx` for one-off layout, and create a small wrapper for repeated patterns like a labeled section. This gives a consistent look, small components and a clear path for testing and future changes.
