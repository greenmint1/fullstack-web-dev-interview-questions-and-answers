# Blueprint UI Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 interview questions and answers about Blueprint, the React UI toolkit from Palantir. The questions are split into 50 easy, 50 moderate and 50 advanced items, and they cover the core, select, table, datetime, icons, labs, colors, theming, overlays, toasts, hotkeys, focus handling and the v4 to v6 migrations. The answers target `@blueprintjs/core` 6.25.1 with its v6 companion packages (`@blueprintjs/select` 6.4.8, `@blueprintjs/table` 6.3.8, `@blueprintjs/datetime` 6.3.8, `@blueprintjs/icons` 6.17.0 and `@blueprintjs/labs` 6.4.15).

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Blueprint?](#1-what-is-blueprint)
- [2: Which npm packages make up Blueprint?](#2-which-npm-packages-make-up-blueprint)
- [3: How do you install and style a Blueprint app?](#3-how-do-you-install-and-style-a-blueprint-app)
- [4: What is the bp6 class prefix?](#4-what-is-the-bp6-class-prefix)
- [5: How do you render a Button?](#5-how-do-you-render-a-button)
- [6: What is the difference between intent and variant on a Button?](#6-what-is-the-difference-between-intent-and-variant-on-a-button)
- [7: What does the Intent enum contain?](#7-what-does-the-intent-enum-contain)
- [8: How do you turn on the dark theme?](#8-how-do-you-turn-on-the-dark-theme)
- [9: How do you render an icon with the Icon component?](#9-how-do-you-render-an-icon-with-the-icon-component)
- [10: What are the sizes in IconSize?](#10-what-are-the-sizes-in-iconsize)
- [11: Which React versions does @blueprintjs/core 6 support?](#11-which-react-versions-does-blueprintjscore-6-support)
- [12: How do you render a Tag?](#12-how-do-you-render-a-tag)
- [13: What is a Card and when do you use it?](#13-what-is-a-card-and-when-do-you-use-it)
- [14: How do you build a form field with FormGroup and InputGroup?](#14-how-do-you-build-a-form-field-with-formgroup-and-inputgroup)
- [15: What is Navbar and what are its parts?](#15-what-is-navbar-and-what-are-its-parts)
- [16: How do you create a menu with Menu and MenuItem?](#16-how-do-you-create-a-menu-with-menu-and-menuitem)
- [17: How do you open a Dialog?](#17-how-do-you-open-a-dialog)
- [18: What does Tooltip do?](#18-what-does-tooltip-do)
- [19: What is Spinner used for?](#19-what-is-spinner-used-for)
- [20: What is NonIdealState?](#20-what-is-nonidealstate)
- [21: What is the Switch, Checkbox and Radio family?](#21-what-is-the-switch-checkbox-and-radio-family)
- [22: What is HTMLSelect and how is it different from Select?](#22-what-is-htmlselect-and-how-is-it-different-from-select)
- [23: What is Callout used for?](#23-what-is-callout-used-for)
- [24: What is Divider and how is it used?](#24-what-is-divider-and-how-is-it-used)
- [25: Why does Blueprint have names like Table2, Popover2 and DateInput2?](#25-why-does-blueprint-have-names-like-table2-popover2-and-dateinput2)
- [26: What is ButtonGroup for?](#26-what-is-buttongroup-for)
- [27: What is EditableText and how is it used?](#27-what-is-editabletext-and-how-is-it-used)
- [28: How do Tabs and Tab work together?](#28-how-do-tabs-and-tab-work-together)
- [29: What does Collapse do?](#29-what-does-collapse-do)
- [30: How do you show progress with ProgressBar?](#30-how-do-you-show-progress-with-progressbar)
- [31: What is Slider and how does it differ from RangeSlider?](#31-what-is-slider-and-how-does-it-differ-from-rangeslider)
- [32: What are Breadcrumbs used for?](#32-what-are-breadcrumbs-used-for)
- [33: What is HTMLTable and when should you use it?](#33-what-is-htmltable-and-when-should-you-use-it)
- [34: What is Drawer and how do you open it?](#34-what-is-drawer-and-how-do-you-open-it)
- [35: What does the Portal component do?](#35-what-does-the-portal-component-do)
- [36: What are Hotkeys and Hotkey?](#36-what-are-hotkeys-and-hotkey)
- [37: What is KeyComboTag?](#37-what-is-keycombotag)
- [38: What is the @blueprintjs/select package for?](#38-what-is-the-blueprintjsselect-package-for)
- [39: What is the @blueprintjs/table package for?](#39-what-is-the-blueprintjstable-package-for)
- [40: What is the @blueprintjs/datetime package for?](#40-what-is-the-blueprintjsdatetime-package-for)
- [41: What is @blueprintjs/labs for?](#41-what-is-blueprintjslabs-for)
- [42: What is @blueprintjs/colors and how does core use it?](#42-what-is-blueprintjscolors-and-how-does-core-use-it)
- [43: Which stylesheets does each package need?](#43-which-stylesheets-does-each-package-need)
- [44: What does OverlayToaster do?](#44-what-does-overlaytoaster-do)
- [45: How do you show a toast message?](#45-how-do-you-show-a-toast-message)
- [46: What is BlueprintProvider?](#46-what-is-blueprintprovider)
- [47: How do you refer to an icon by name?](#47-how-do-you-refer-to-an-icon-by-name)
- [48: What is the Classes export used for?](#48-what-is-the-classes-export-used-for)
- [49: What is ButtonGroup versus separate buttons in a toolbar?](#49-what-is-buttongroup-versus-separate-buttons-in-a-toolbar)
- [50: What does Section and SectionCard do?](#50-what-does-section-and-sectioncard-do)

### Moderate Questions (51-100)

- [51: How do you build a filterable single-select with Select?](#51-how-do-you-build-a-filterable-single-select-with-select)
- [52: When should you choose Suggest instead of Select?](#52-when-should-you-choose-suggest-instead-of-select)
- [53: How do itemsEqual and itemPredicate change selection and filtering?](#53-how-do-itemsequal-and-itempredicate-change-selection-and-filtering)
- [54: What does the activeItem prop do on a Select?](#54-what-does-the-activeitem-prop-do-on-a-select)
- [55: When would you use QueryList instead of Select?](#55-when-would-you-use-querylist-instead-of-select)
- [56: How do you render a basic Table?](#56-how-do-you-render-a-basic-table)
- [57: How do you make Table columns resizable?](#57-how-do-you-make-table-columns-resizable)
- [58: How does cell and row selection work in Table?](#58-how-does-cell-and-row-selection-work-in-table)
- [59: What are frozen columns and rows in Table?](#59-what-are-frozen-columns-and-rows-in-table)
- [60: How do you load rows lazily in a Table?](#60-how-do-you-load-rows-lazily-in-a-table)
- [61: How does DateInput store its value?](#61-how-does-dateinput-store-its-value)
- [62: How does DatePicker differ from DateInput?](#62-how-does-datepicker-differ-from-dateinput)
- [63: What does TimePicker store and how is it typed?](#63-what-does-timepicker-store-and-how-is-it-typed)
- [64: How do you build a form inside a Dialog?](#64-how-do-you-build-a-form-inside-a-dialog)
- [65: What is MultistepDialog and when would you use it?](#65-what-is-multistepdialog-and-when-would-you-use-it)
- [66: Why does OverlayToaster.create take an options argument?](#66-why-does-overlaytoastercreate-take-an-options-argument)
- [67: How long does a Toast stay on screen and how do you change it?](#67-how-long-does-a-toast-stay-on-screen-and-how-do-you-change-it)
- [68: How do you enable the hotkeys dialog app-wide?](#68-how-do-you-enable-the-hotkeys-dialog-app-wide)
- [69: How do you bind hotkeys in a component with useHotkeys?](#69-how-do-you-bind-hotkeys-in-a-component-with-usehotkeys)
- [70: What is the difference between a global and a local hotkey?](#70-what-is-the-difference-between-a-global-and-a-local-hotkey)
- [71: How do you add a right-click menu with ContextMenu?](#71-how-do-you-add-a-right-click-menu-with-contextmenu)
- [72: What is the showContextMenu function for?](#72-what-is-the-showcontextmenu-function-for)
- [73: How do you show a popover with PopoverNext?](#73-how-do-you-show-a-popover-with-popovernext)
- [74: How do you move from Popover to PopoverNext?](#74-how-do-you-move-from-popover-to-popovernext)
- [75: How do you build a floating panel with Overlay2?](#75-how-do-you-build-a-floating-panel-with-overlay2)
- [76: How do you apply the dark theme to a whole app?](#76-how-do-you-apply-the-dark-theme-to-a-whole-app)
- [77: What is ThemeProvider and what is its status?](#77-what-is-themeprovider-and-what-is-its-status)
- [78: How do you use the Blueprint color palette in your own components?](#78-how-do-you-use-the-blueprint-color-palette-in-your-own-components)
- [79: How do you control focus ring visibility with FocusStyleManager?](#79-how-do-you-control-focus-ring-visibility-with-focusstylemanager)
- [80: How do you migrate an Icon name to IconNext?](#80-how-do-you-migrate-an-icon-name-to-iconnext)
- [81: Why does Button have endIcon instead of rightIcon?](#81-why-does-button-have-endicon-instead-of-righticon)
- [82: What replaces the minimal and outlined boolean props on Button?](#82-what-replaces-the-minimal-and-outlined-boolean-props-on-button)
- [83: How do you migrate the large and small props to size?](#83-how-do-you-migrate-the-large-and-small-props-to-size)
- [84: How do you change where Blueprint portals render?](#84-how-do-you-change-where-blueprint-portals-render)
- [85: How do you render Blueprint inside an iframe?](#85-how-do-you-render-blueprint-inside-an-iframe)
- [86: How do you show validation errors on a form field?](#86-how-do-you-show-validation-errors-on-a-form-field)
- [87: How do you build a tag input for a list of strings?](#87-how-do-you-build-a-tag-input-for-a-list-of-strings)
- [88: How do you show hierarchical data with Tree?](#88-how-do-you-show-hierarchical-data-with-tree)
- [89: How do Tabs, Tab and TabPanel split their work?](#89-how-do-tabs-tab-and-tabpanel-split-their-work)
- [90: How do you lay out a page header with Navbar?](#90-how-do-you-lay-out-a-page-header-with-navbar)
- [91: How do you add a page section with a title and collapse?](#91-how-do-you-add-a-page-section-with-a-title-and-collapse)
- [92: How do you use HTMLSelect with an object list?](#92-how-do-you-use-htmlselect-with-an-object-list)
- [93: How do you test a Blueprint dialog with Testing Library?](#93-how-do-you-test-a-blueprint-dialog-with-testing-library)
- [94: How do you use Blueprint in a Next.js App Router project?](#94-how-do-you-use-blueprint-in-a-nextjs-app-router-project)
- [95: Why can server rendering show a mismatch with overlays?](#95-why-can-server-rendering-show-a-mismatch-with-overlays)
- [96: How do dialogs keep keyboard focus inside them?](#96-how-do-dialogs-keep-keyboard-focus-inside-them)
- [97: How do you make a custom control accessible with Blueprint icons?](#97-how-do-you-make-a-custom-control-accessible-with-blueprint-icons)
- [98: How does keyboard navigation work in Table?](#98-how-does-keyboard-navigation-work-in-table)
- [99: What does showDialogKeyCombo do in useHotkeys?](#99-what-does-showdialogkeycombo-do-in-usehotkeys)
- [100: How do you render large tables efficiently?](#100-how-do-you-render-large-tables-efficiently)

### Advanced Questions (101-150)

- [101: How does the overlay stack work in Blueprint v6?](#101-how-does-the-overlay-stack-work-in-blueprint-v6)
- [102: Why does Blueprint v6 require an OverlaysProvider?](#102-why-does-blueprint-v6-require-an-overlaysprovider)
- [103: How do OverlaysProvider and HotkeysProvider nest?](#103-how-do-overlaysprovider-and-hotkeysprovider-nest)
- [104: Why did PopoverNext replace Popover?](#104-why-did-popovernext-replace-popover)
- [105: How do middleware settings work on PopoverNext?](#105-how-do-middleware-settings-work-on-popovernext)
- [106: What do the ancestorScroll, ancestorResize and layoutShift props control?](#106-what-do-the-ancestorscroll-ancestorresize-and-layoutshift-props-control)
- [107: When should you use positioningStrategy on PopoverNext?](#107-when-should-you-use-positioningstrategy-on-popovernext)
- [108: Why does Overlay2 need a childRef in some cases?](#108-why-does-overlay2-need-a-childref-in-some-cases)
- [109: How does IconNext load its icon paths?](#109-how-does-iconnext-load-its-icon-paths)
- [110: How do you keep the icon bundle small?](#110-how-do-you-keep-the-icon-bundle-small)
- [111: Why does @blueprintjs/core declare sideEffects?](#111-why-does-blueprintjscore-declare-sideeffects)
- [112: What is blueprint-design-tokens.css and when do you load it?](#112-what-is-blueprint-design-tokenscss-and-when-do-you-load-it)
- [113: What changed about spacing in core 6.3.0?](#113-what-changed-about-spacing-in-core-630)
- [114: What is the experimental Theme API in v6?](#114-what-is-the-experimental-theme-api-in-v6)
- [115: Why does ThemeProvider have both theme and themesByVersion?](#115-why-does-themeprovider-have-both-theme-and-themesbyversion)
- [116: How does HotkeysProvider store the hotkeys that are registered?](#116-how-does-hotkeysprovider-store-the-hotkeys-that-are-registered)
- [117: What is the difference between allowInInput, preventDefault and stopPropagation?](#117-what-is-the-difference-between-allowininput-preventdefault-and-stoppropagation)
- [118: What do the RenderMode values mean in Table?](#118-what-do-the-rendermode-values-mean-in-table)
- [119: How do ghost cells and loadingOptions affect performance in Table?](#119-how-do-ghost-cells-and-loadingoptions-affect-performance-in-table)
- [120: How does focus mode differ between FocusMode.CELL and FocusMode.ROW in Table?](#120-how-does-focus-mode-differ-between-focusmodecell-and-focusmoderow-in-table)
- [121: Why do Table2 and EditableCell2 still exist?](#121-why-do-table2-and-editablecell2-still-exist)
- [122: What do Select2, MultiSelect2 and Suggest2 mean in v6?](#122-what-do-select2-multiselect2-and-suggest2-mean-in-v6)
- [123: How is @blueprintjs/datetime2 different from @blueprintjs/datetime?](#123-how-is-blueprintjsdatetime2-different-from-blueprintjsdatetime)
- [124: What did the move from Overlay to Overlay2 change?](#124-what-did-the-move-from-overlay-to-overlay2-change)
- [125: How does the Switch dark mode change in v6 affect custom styles?](#125-how-does-the-switch-dark-mode-change-in-v6-affect-custom-styles)
- [126: What changes when you move an app from Blueprint v4 to v5?](#126-what-changes-when-you-move-an-app-from-blueprint-v4-to-v5)
- [127: How did Popover2 change between v4 and v5?](#127-how-did-popover2-change-between-v4-and-v5)
- [128: What does core v6 export for tooltips and context menus, and what happened to the 2 names?](#128-what-does-core-v6-export-for-tooltips-and-context-menus-and-what-happened-to-the-2-names)
- [129: What happened to Toast2 in v6?](#129-what-happened-to-toast2-in-v6)
- [130: How do you migrate from OverlayToaster.createAsync to create?](#130-how-do-you-migrate-from-overlaytoastercreateasync-to-create)
- [131: What is the status of HotkeysTarget2 and HotkeysTarget in v6?](#131-what-is-the-status-of-hotkeystarget2-and-hotkeystarget-in-v6)
- [132: How do you migrate the minimal and outlined props on Button to v6?](#132-how-do-you-migrate-the-minimal-and-outlined-props-on-button-to-v6)
- [133: How do you replace rightIcon on Button?](#133-how-do-you-replace-righticon-on-button)
- [134: How do you replace large and small with size in v6?](#134-how-do-you-replace-large-and-small-with-size-in-v6)
- [135: Why did Alignment.LEFT and Alignment.RIGHT get deprecated?](#135-why-did-alignmentleft-and-alignmentright-get-deprecated)
- [136: How do you migrate Overlay to Overlay2?](#136-how-do-you-migrate-overlay-to-overlay2)
- [137: How does the DateInput2 migration work?](#137-how-does-the-dateinput2-migration-work)
- [138: How do you migrate Select2 and Suggest2 to v6?](#138-how-do-you-migrate-select2-and-suggest2-to-v6)
- [139: How do you migrate Table2 and EditableCell2?](#139-how-do-you-migrate-table2-and-editablecell2)
- [140: Which React versions does Blueprint v6 accept?](#140-which-react-versions-does-blueprint-v6-accept)
- [141: Why does the colors package stay on the 5.x line?](#141-why-does-the-colors-package-stay-on-the-5x-line)
- [142: What changed about Switch dark mode during v6?](#142-what-changed-about-switch-dark-mode-during-v6)
- [143: What was removed from DateInput defaults in v6?](#143-what-was-removed-from-dateinput-defaults-in-v6)
- [144: What does the 4 pixel spacing change mean for custom CSS?](#144-what-does-the-4-pixel-spacing-change-mean-for-custom-css)
- [145: How do you plan a v5 to v6 upgrade across several Blueprint packages?](#145-how-do-you-plan-a-v5-to-v6-upgrade-across-several-blueprint-packages)
- [146: What is the difference between Popover and PopoverNext for a migration with many menus?](#146-what-is-the-difference-between-popover-and-popovernext-for-a-migration-with-many-menus)
- [147: How do you handle a codebase that still imports from @blueprintjs/popover2?](#147-how-do-you-handle-a-codebase-that-still-imports-from-blueprintjspopover2)
- [148: How do you find deprecated Blueprint usage in a large project?](#148-how-do-you-find-deprecated-blueprint-usage-in-a-large-project)
- [149: What is the risk of skipping the OverlaysProvider in a v6 app?](#149-what-is-the-risk-of-skipping-the-overlaysprovider-in-a-v6-app)
- [150: A team has an app on Blueprint v4 with custom dark styles, Popover2 and Table2. What is your upgrade plan?](#150-a-team-has-an-app-on-blueprint-v4-with-custom-dark-styles-popover2-and-table2-what-is-your-upgrade-plan)

---

# Easy Questions (1-50)

## 1: What is Blueprint?

Blueprint is a React UI toolkit made by Palantir for building dense, data-heavy desktop web applications. It ships components such as buttons, forms, dialogs, tables and select menus, plus its own icon set and a theme based on design tokens. Blueprint is split into several npm packages, and the core package holds the most common components.

## 2: Which npm packages make up Blueprint?

The main packages are `@blueprintjs/core` for general components, `@blueprintjs/select` for select, multi-select, suggest and omnibar, `@blueprintjs/table` for spreadsheet-style grids, `@blueprintjs/datetime` for date and time pickers, `@blueprintjs/icons` for the icon set, and `@blueprintjs/labs` for experimental layout helpers like `Box` and `Flex`. The `@blueprintjs/colors` package provides the color palette that core uses internally. You only install the packages you need.

## 3: How do you install and style a Blueprint app?

Install the core package, then import its stylesheet once at the top of your app entry file. Blueprint does not inject its CSS for you, so skipping the import leaves every component unstyled.

```bash
npm install @blueprintjs/core @blueprintjs/icons
```

```tsx
// src/main.tsx
import "@blueprintjs/core/lib/css/blueprint.css";
import "@blueprintjs/icons/lib/css/blueprint-icons.css";
```

## 4: What is the bp6 class prefix?

Every Blueprint class name starts with a namespace, and in v6 that namespace is `bp6`. Classes such as `bp6-button` and `bp6-dark` come from it. Blueprint exports constants such as `Classes.DARK` for the important class names, so use those instead of writing the strings yourself.

```tsx
import { Classes } from "@blueprintjs/core";

console.log(Classes.DARK); // "bp6-dark"
```

## 5: How do you render a Button?

`Button` is the most used component in core. It takes an optional `text`, an `icon`, an `intent` and a `variant`, and it passes other props, such as `onClick`, to the rendered `<button>`. Use `AnchorButton` when the control should behave as a link.

```tsx
import { Button, Intent } from "@blueprintjs/core";

export function SaveButton({ onSave }: { onSave: () => void }) {
  return (
    <Button intent={Intent.PRIMARY} icon="floppy-disk" onClick={onSave}>
      Save
    </Button>
  );
}
```

## 6: What is the difference between intent and variant on a Button?

`intent` sets the semantic color, such as primary, success, warning or danger, and `Intent.NONE` is the neutral default. `variant` sets the visual style, such as a solid, minimal or outlined button. The two props are independent, so a minimal danger button is valid.

```tsx
import { Button, Intent } from "@blueprintjs/core";

<Button variant="solid" intent={Intent.DANGER} text="Delete" />
<Button variant="minimal" intent={Intent.DANGER} text="Delete" />
```

## 7: What does the Intent enum contain?

`Intent` is an exported object with the keys `NONE`, `PRIMARY`, `SUCCESS`, `WARNING` and `DANGER`. Components that accept an `intent` prop, such as `Button`, `Tag`, `Callout` and `ProgressBar`, use these values. Passing a plain string works at runtime, but the enum keeps code readable and type-checked.

## 8: How do you turn on the dark theme?

Add the `bp6-dark` class, exposed as `Classes.DARK`, to the root element of your page, usually `document.body` or a wrapper `div`. All Blueprint components inside that element switch to their dark colors. You do not need to rebuild the CSS, because both themes ship in the same stylesheet.

```tsx
import { Classes } from "@blueprintjs/core";

document.body.classList.add(Classes.DARK);
```

## 9: How do you render an icon with the Icon component?

`Icon` renders one of Blueprint's named icons as an inline SVG. Pass the name as the `icon` prop, and set `size` with the `IconSize` enum when you need a larger icon. Icons also accept an `intent` and a `color` prop.

```tsx
import { Icon, IconSize } from "@blueprintjs/core";

<Icon icon="search" size={IconSize.LARGE} />;
```

## 10: What are the sizes in IconSize?

`IconSize` is an enum with `STANDARD` at 16 pixels and `LARGE` at 20 pixels. Those are the two sizes that Blueprint's icon artwork is drawn for. Pick `STANDARD` for text-level icons and `LARGE` for icons next to bigger controls.

## 11: Which React versions does @blueprintjs/core 6 support?

The core package declares React 18 or 19 as peer dependencies, along with `react-dom` and optionally `@types/react`. The `@blueprintjs/datetime` package also accepts 18 or 19, but the older `@blueprintjs/datetime2` package declares React 18 only. Check the `peerDependencies` field before you upgrade React in a project that uses several Blueprint packages.

## 12: How do you render a Tag?

`Tag` shows a short label, often used for status or filters. It accepts children, an `intent`, and a `minimal` flag for a lighter look. Use `round` to get pill-shaped tags.

```tsx
import { Intent, Tag } from "@blueprintjs/core";

<Tag intent={Intent.SUCCESS} minimal round>
  Active
</Tag>;
```

## 13: What is a Card and when do you use it?

`Card` is a container with padding, a subtle border and a shadow for grouping related content. It accepts an `elevation` prop to control the shadow and an `interactive` prop when the card can be clicked. Use `Card` for dashboard tiles or list items, and use `Section` for page regions with a title.

## 14: How do you build a form field with FormGroup and InputGroup?

`FormGroup` wraps a label, optional helper text and a control, and `InputGroup` is the text input itself. Pass `labelFor` on the group so the label points at the input id. `helperText` shows below the control and is the natural place for hints or errors.

```tsx
import { FormGroup, InputGroup } from "@blueprintjs/core";

<FormGroup label="Email" labelFor="email" helperText="We never share it.">
  <InputGroup id="email" type="email" placeholder="you@example.com" />
</FormGroup>;
```

## 15: What is Navbar and what are its parts?

`Navbar` is a horizontal header bar. It is built from `NavbarGroup` for clusters of items, `NavbarHeading` for a title, and `NavbarDivider` for a vertical separator. Group the left-side items in one `NavbarGroup` with `align={Alignment.LEFT}` and the actions in another group with `Alignment.RIGHT`.

## 16: How do you create a menu with Menu and MenuItem?

`Menu` is a list container, and `MenuItem` is a row in it. Each item takes a `text`, an optional `icon` and an `onClick` handler. Menus are usually placed inside a `Popover` or a `Select` to show them on demand.

```tsx
import { Intent, Menu, MenuItem } from "@blueprintjs/core";

<Menu>
  <MenuItem icon="duplicate" text="Duplicate" onClick={() => {}} />
  <MenuItem
    icon="trash"
    text="Delete"
    intent={Intent.DANGER}
    onClick={() => {}}
  />
</Menu>;
```

## 17: How do you open a Dialog?

`Dialog` is a modal window controlled by the `isOpen` prop. It takes a `title`, an `onClose` handler that Blueprint calls on the close button and the Escape key, and children for the body. Put the content in `DialogBody` and the buttons in `DialogFooter`.

```tsx
import { Button, Dialog, DialogBody, DialogFooter } from "@blueprintjs/core";
import { useState } from "react";

export function ConfirmDialog() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <>
      <Button onClick={() => setIsOpen(true)} text="Open" />
      <Dialog isOpen={isOpen} onClose={() => setIsOpen(false)} title="Confirm">
        <DialogBody>Are you sure?</DialogBody>
        <DialogFooter
          actions={<Button onClick={() => setIsOpen(false)} text="OK" />}
        />
      </Dialog>
    </>
  );
}
```

## 18: What does Tooltip do?

`Tooltip` shows a short text hint when the user hovers or focuses its child element. The text goes in the `content` prop, and the child is the element that triggers it. Keep tooltip text short, because the tooltip is not meant to hold interactive content.

## 19: What is Spinner used for?

`Spinner` is a loading indicator that you place where content is still loading. It accepts a `size` prop with the `SpinnerSize` enum and an `intent` for its color. Pair it with `NonIdealState` when there is nothing to show yet.

## 20: What is NonIdealState?

`NonIdealState` is a placeholder for empty, loading or error screens. It takes a `title`, a `description`, an `icon` and an optional `action` element. Use it instead of ad hoc text so empty states look consistent across the app.

## 21: What is the Switch, Checkbox and Radio family?

These controls come from `@blueprintjs/core` and share the same API. Each one takes a `label`, a `checked` value and an `onChange` handler. `Switch` renders a toggle, while `Checkbox` and `Radio` render the classic box and circle.

```tsx
import { Checkbox, Switch } from "@blueprintjs/core";

<Checkbox label="Accept terms" checked={accepted} onChange={(e) => setAccepted(e.currentTarget.checked)} />
<Switch label="Notifications" checked={enabled} onChange={(e) => setEnabled(e.currentTarget.checked)} />
```

## 22: What is HTMLSelect and how is it different from Select?

`HTMLSelect` wraps the native `<select>` element with Blueprint styling. It takes an `options` array of strings, numbers or `{ label, value }` objects and an `onChange` handler. `Select` from `@blueprintjs/select` is a custom popover menu with filtering, so choose `HTMLSelect` for short fixed lists and `Select` for long or searchable lists.

```tsx
import { HTMLSelect } from "@blueprintjs/core";

<HTMLSelect
  options={[
    { label: "English", value: "en" },
    { label: "German", value: "de" },
  ]}
  onChange={(e) => setLocale(e.currentTarget.value)}
/>;
```

## 23: What is Callout used for?

`Callout` is an inline message box for information, warnings or errors that belongs inside the page flow. It takes an `intent` for its color, an optional `title` and an `icon`. Use `Callout` for persistent messages and `Toast` for short-lived notifications.

## 24: What is Divider and how is it used?

`Divider` draws a thin line to separate groups of controls. It is a presentational component with no required props. Put it between `ButtonGroup` sections or menu groups to show a visual break.

## 25: Why does Blueprint have names like Table2, Popover2 and DateInput2?

The number suffix marks a second generation of a component that was built with a newer design or API. Blueprint kept the old and the new versions side by side for a while so teams could migrate one screen at a time. In v6 many of those suffixed names are deprecated aliases, such as `Table2` and `Select2`, and the unsuffixed names such as `Table`, `PopoverNext` and `DateInput` are the current API. A few suffixed names, such as `Popover2` and `Tooltip2`, are no longer exported from core at all.

## 26: What is ButtonGroup for?

`ButtonGroup` joins several `Button` elements into one visual strip with shared borders. Use it for toolbars and segmented actions, such as "Day", "Week" and "Month". Its children should be `Button` elements, and it accepts `fill` to stretch the group across its container.

```tsx
import { Button, ButtonGroup } from "@blueprintjs/core";

<ButtonGroup>
  <Button text="Day" />
  <Button text="Week" />
  <Button text="Month" />
</ButtonGroup>;
```

## 27: What is EditableText and how is it used?

`EditableText` shows plain text that turns into an input when the user clicks it. Pass the current `value` and an `onChange` handler, and use `onConfirm` to receive the final value when editing ends. The `isEditing` prop controls whether the component is in edit mode. Use it for inline renaming of a title or label.

## 28: How do Tabs and Tab work together?

`Tabs` is the container, and each `Tab` is a tab header with a unique `id`. Keep the active tab in state and pass it as `selectedTabId`, then listen to `onChange` to update it. Use `TabPanel` inside `Tabs` when you want the body content to switch with the tabs.

```tsx
import { Tab, Tabs } from "@blueprintjs/core";
import { useState } from "react";

export function Settings() {
  const [tab, setTab] = useState("profile");

  return (
    <Tabs
      id="settings"
      selectedTabId={tab}
      onChange={(id) => setTab(String(id))}
    >
      <Tab id="profile" title="Profile" />
      <Tab id="billing" title="Billing" />
    </Tabs>
  );
}
```

## 29: What does Collapse do?

`Collapse` animates its children open and closed based on the `isOpen` prop. It is useful for disclosure panels and expandable filter sections. By default the children are unmounted while collapsed, and the `keepChildrenMounted` prop keeps them in the DOM if you need their state to survive.

## 30: How do you show progress with ProgressBar?

`ProgressBar` shows a bar filled to a `value` between 0 and 1. Omit `value` to show an indeterminate animation when the total duration is unknown. Set an `intent` to color the bar, such as success when a job completes.

```tsx
import { Intent, ProgressBar } from "@blueprintjs/core";

<ProgressBar value={0.4} intent={Intent.PRIMARY} />;
```

## 31: What is Slider and how does it differ from RangeSlider?

`Slider` lets the user pick a single number between `min` and `max`, and it reports changes through `onChange`. `RangeSlider` picks a pair of values for a range, and it uses a `NumberRange` tuple. Use the single slider for volume or opacity and the range slider for price or date filters.

## 32: What are Breadcrumbs used for?

`Breadcrumbs` renders a trail of links that show where the user is in a hierarchy. Each entry is an object with a `text` and an optional `href` or `onClick`. The last item is usually the current page, and it is rendered without a link.

## 33: What is HTMLTable and when should you use it?

`HTMLTable` is a styled wrapper around a native HTML `<table>`. It adds Blueprint spacing, borders and striping, and you write the rows yourself with plain `<tr>`, `<th>` and `<td>` elements. Use it for small static tables, and use the interactive `Table` from `@blueprintjs/table` for large or editable grids.

## 34: What is Drawer and how do you open it?

`Drawer` is a panel that slides in from the edge of the screen. It is controlled with `isOpen`, takes an `onClose` handler and a `title`, and accepts a `size` from the `DrawerSize` enum. Use it for secondary forms or details that should not replace the current page.

```tsx
import { Drawer, DrawerSize } from "@blueprintjs/core";

<Drawer
  isOpen={isOpen}
  onClose={() => setIsOpen(false)}
  title="Filters"
  size={DrawerSize.SMALL}
>
  {/* drawer content */}
</Drawer>;
```

## 35: What does the Portal component do?

`Portal` renders its children into a DOM node outside the current component tree, by default at the end of `document.body`. Blueprint uses portals internally for popovers, dialogs and toasts so they are not clipped by a parent with `overflow: hidden`. You can change the target container through the `PortalProvider` or `BlueprintProvider` settings.

## 36: What are Hotkeys and Hotkey?

`Hotkey` describes one keyboard shortcut with a `combo`, a `label` and an `onKeyDown` handler. `Hotkeys` is a container that groups several `Hotkey` children, and its children define the shortcut list. Blueprint's `HotkeysDialog` can show a help list built from the registered hotkeys. Use these components for shortcut help, and use `useHotkeys` or `HotkeysTarget` to bind the handlers in your own components.

## 37: What is KeyComboTag?

`KeyComboTag` renders a keyboard shortcut as a set of key caps, for example Ctrl plus S. It is meant for menus, tooltips and help text where a shortcut is shown next to a command. Pass the combo string, such as `"mod+s"`, and it displays the platform-specific keys.

## 38: What is the @blueprintjs/select package for?

`@blueprintjs/select` provides components for picking items from a list. `Select` opens a popover list for one choice, `MultiSelect` allows several, `Suggest` is an input with autocomplete, `Omnibar` is a command palette, and `QueryList` is a headless list you can render yourself. All of them share the same `items`, `itemRenderer` and `onItemSelect` ideas.

## 39: What is the @blueprintjs/table package for?

`@blueprintjs/table` provides `Table`, which renders large grids with virtualized rows and columns. You describe columns with `Column` and cells with `Cell` and a `cellRenderer` function. The table also supports selection, resizing and reordering through props.

## 40: What is the @blueprintjs/datetime package for?

`@blueprintjs/datetime` provides `DateInput`, `DatePicker`, `DateRangeInput`, `DateRangePicker`, `TimePicker` and `TimezoneSelect`. It replaces the older `@blueprintjs/datetime2` package, whose date components are now deprecated aliases. The package is built on `react-day-picker` and `date-fns`.

## 41: What is @blueprintjs/labs for?

`@blueprintjs/labs` holds components that are still experimental or not yet part of core. In v6 it exports `Box` and `Flex`, which are layout primitives that take spacing and alignment props. Import its stylesheet separately, for example from `@blueprintjs/labs/lib/css/blueprint-labs.css`.

```tsx
import { Box, Flex } from "@blueprintjs/labs";

<Flex gap={2}>
  <Box>Left</Box>
  <Box>Right</Box>
</Flex>;
```

## 42: What is @blueprintjs/colors and how does core use it?

`@blueprintjs/colors` exports a `Colors` object that maps names such as `BLUE3` to hex values from the Blueprint palette. Core declares it as a dependency, so it is installed automatically. Use it when you need a Blueprint color in your own CSS or a canvas chart.

```tsx
import { Colors } from "@blueprintjs/colors";

const accent = Colors.BLUE3;
```

## 43: Which stylesheets does each package need?

Each package ships its own CSS file. Core uses `@blueprintjs/core/lib/css/blueprint.css`, select uses `@blueprintjs/select/lib/css/blueprint-select.css`, table uses `@blueprintjs/table/lib/css/table.css`, datetime uses `@blueprintjs/datetime/lib/css/blueprint-datetime.css`, and labs uses `@blueprintjs/labs/lib/css/blueprint-labs.css`. Import only the stylesheets for the packages you use.

## 44: What does OverlayToaster do?

`OverlayToaster` renders a stack of toast notifications in a fixed corner of the screen. You create it once with `OverlayToaster.create()`, which returns a promise, and then call `show()` on the returned toaster. Toasts disappear on their own after a timeout unless you turn that off.

## 45: How do you show a toast message?

Create a toaster once, then call its `show` method with a `message` and an optional `intent`. The `show` call returns a key that you can pass to `dismiss` later. Keep the toaster in a module-level variable so you do not create one per click.

```tsx
import { Intent, OverlayToaster } from "@blueprintjs/core";

const toasterPromise = OverlayToaster.create({ position: "top" });

export async function notifySaved() {
  const toaster = await toasterPromise;
  toaster.show({ message: "Saved", intent: Intent.SUCCESS });
}
```

## 46: What is BlueprintProvider?

`BlueprintProvider` is a wrapper component that sets up global behavior for a Blueprint app in one place. It combines the overlay stack, the theme, the portal container and the hotkeys context. Wrap your app root with it once, instead of adding separate providers for each feature.

## 47: How do you refer to an icon by name?

Pass the icon name as a string to the `icon` prop of `Button`, `Icon`, `MenuItem` and many other components. Blueprint's names are lowercase and hyphenated, such as `"search"`, `"trash"` and `"floppy-disk"`. TypeScript checks the names against the `IconName` type, so a typo is reported at build time.

## 48: What is the Classes export used for?

`Classes` is an object of class name constants, such as `Classes.DARK` and `Classes.ACTIVE`. Blueprint builds the names from its namespace, so the constants stay correct if the namespace changes between versions. Use them in custom class names to target Blueprint state, for example `Classes.DIALOG_FOOTER_ACTIONS` for a footer layout.

## 49: What is ButtonGroup versus separate buttons in a toolbar?

Separate buttons have gaps between them, while a `ButtonGroup` removes the inner gaps and joins the borders. Use a group when the buttons act on the same selection, such as text alignment controls. Keep unrelated actions in separate groups with a `Divider` or `NavbarDivider` between them.

## 50: What does Section and SectionCard do?

`Section` is a page region with a title, optional collapse behavior and an `elevation` for its background. `SectionCard` is a `Section` with card-style padding for form blocks. Use them to organize long settings pages into titled groups.

# Moderate Questions (51-100)

## 51: How do you build a filterable single-select with Select?

`Select` from `@blueprintjs/select` is generic, so you type it with the item type. Pass the `items` array, an `itemRenderer` that returns a `MenuItem` for each item, and an `onItemSelect` handler. Set `filterable` to show a search box, and wrap a `Button` as the child, which Blueprint uses as the trigger.

```tsx
import { Button, MenuItem } from "@blueprintjs/core";
import { Select, type ItemRenderer } from "@blueprintjs/select";

interface Film {
  id: number;
  title: string;
}

const films: Film[] = [
  { id: 1, title: "Arrival" },
  { id: 2, title: "Dune" },
];

const renderFilm: ItemRenderer<Film> = (film, { handleClick, modifiers }) => (
  <MenuItem
    key={film.id}
    text={film.title}
    active={modifiers.active}
    onClick={handleClick}
  />
);

export function FilmPicker({ onPick }: { onPick: (film: Film) => void }) {
  return (
    <Select<Film>
      items={films}
      itemRenderer={renderFilm}
      filterable
      onItemSelect={onPick}
    >
      <Button text="Choose film" endIcon="caret-down" />
    </Select>
  );
}
```

## 52: When should you choose Suggest instead of Select?

`Suggest` is a text input that filters its list of matching items as the user types. `Select` opens its list from a button trigger, so it suits choices from a known set that the user scans rather than searches. Choose `Suggest` for search-as-you-type lookups such as a city or user search.

## 53: How do itemsEqual and itemPredicate change selection and filtering?

`itemsEqual` tells the component how to decide that two items are the same, so the selected item is highlighted correctly even when object references change. You can pass a property name such as `"id"` or a comparison function. `itemPredicate` decides which items match the typed query, and it receives the query and the item.

```tsx
import { Select, type ItemPredicate } from "@blueprintjs/select";

const matchesTitle: ItemPredicate<Film> = (query, film) =>
  film.title.toLowerCase().includes(query.toLowerCase());

<Select<Film>
  items={films}
  itemsEqual="id"
  itemPredicate={matchesTitle}
  itemRenderer={renderFilm}
  onItemSelect={onPick}
  filterable
>
  <Button text="Choose film" />
</Select>;
```

## 54: What does the activeItem prop do on a Select?

`activeItem` is the item that the list highlights when it opens, which controls where keyboard focus starts. It is separate from the selected value, so the highlighted row can differ from the item the user has chosen. Keep it in state when you need to control which row is highlighted.

## 55: When would you use QueryList instead of Select?

`QueryList` is a headless component that handles filtering, keyboard navigation and the active item for you, but it does not render a popover or a trigger. You render the item list yourself through its `renderer` function. Use it when the list lives inline in the page, such as a sidebar search results panel.

## 56: How do you render a basic Table?

Set `numRows` to the number of rows, then add one `Column` per column with a `cellRenderer` that returns a `Cell`. The cell renderer receives the row index and the column index, so it can look up your data. Import the table stylesheet once in your app.

```tsx
import { Cell, Column, Table } from "@blueprintjs/table";
import "@blueprintjs/table/lib/css/table.css";

const rows = [
  { name: "Ada", role: "Engineer" },
  { name: "Grace", role: "Admiral" },
];

export function People() {
  return (
    <Table numRows={rows.length} enableRowHeader={false}>
      <Column
        name="Name"
        cellRenderer={(row) => <Cell>{rows[row].name}</Cell>}
      />
      <Column
        name="Role"
        cellRenderer={(row) => <Cell>{rows[row].role}</Cell>}
      />
    </Table>
  );
}
```

## 57: How do you make Table columns resizable?

Set `enableColumnResizing` on the table and keep the widths in state through `columnWidths`. Listen to `onColumnWidthChanged` and store the new width for the column index it reports. Without the state, the table resets to its default widths on the next render.

```tsx
const [widths, setWidths] = useState<Array<number | null>>([200, 160]);

<Table
  numRows={rows.length}
  enableColumnResizing
  columnWidths={widths}
  onColumnWidthChanged={(index, width) =>
    setWidths((prev) => prev.map((w, i) => (i === index ? width : w)))
  }
>
  {/* columns */}
</Table>;
```

## 58: How does cell and row selection work in Table?

Use `selectionModes` to choose what the user can select, such as `SelectionModes.ROWS_AND_CELLS`, and read the chosen areas from `onSelection`. The callback receives an array of `Region` objects, not row objects, so you convert regions to row indices yourself. Use `SelectionModes.NONE` for read-only grids.

```tsx
import { SelectionModes, type Region } from "@blueprintjs/table";

const [regions, setRegions] = useState<Region[]>([]);

<Table
  numRows={rows.length}
  selectionModes={SelectionModes.ROWS_AND_CELLS}
  selectedRegions={regions}
  onSelection={setRegions}
>
  {/* columns */}
</Table>;
```

## 59: What are frozen columns and rows in Table?

`numFrozenColumns` and `numFrozenRows` keep the first columns or rows visible while the rest of the grid scrolls. They are useful for identifiers on the left and headers on top in wide data sets. Freeze only the few columns that the user needs to keep in view.

## 60: How do you load rows lazily in a Table?

Set `numRows` to the total number of rows on the server, and use `onVisibleCellsChange` to learn which rows are on screen. Fetch the rows for that range, store them, and render a loading state for rows you have not received yet. The `enableGhostCells` prop shows placeholder cells while data loads.

```tsx
<Table
  numRows={totalCount}
  enableGhostCells
  onVisibleCellsChange={(rowIndices) => {
    void loadRows(rowIndices.rowIndexStart, rowIndices.rowIndexEnd);
  }}
>
  {/* columns */}
</Table>
```

## 61: How does DateInput store its value?

`DateInput` from `@blueprintjs/datetime` stores its value as a string, not a `Date`. The `value` and `onChange` pair uses `string | null`, so you need `formatDate` and `parseDate` to convert between your format and the text shown. Pass them explicitly if you want to control the output format.

```tsx
import { DateInput } from "@blueprintjs/datetime";
import "@blueprintjs/datetime/lib/css/blueprint-datetime.css";

<DateInput
  value={isoDate}
  onChange={(newDate) => setIsoDate(newDate)}
  formatDate={(date) => date.toISOString().slice(0, 10)}
  parseDate={(str) => {
    const parsed = new Date(str);
    return Number.isNaN(parsed.getTime()) ? false : parsed;
  }}
  placeholder="YYYY-MM-DD"
/>;
```

## 62: How does DatePicker differ from DateInput?

`DatePicker` shows a calendar directly in the page, and its `value` and `onChange` use `Date` objects instead of strings. `DateInput` is a text field that opens a `DatePicker` in a popover. Use `DatePicker` for inline calendars and `DateInput` for form fields.

```tsx
import { DatePicker } from "@blueprintjs/datetime";

<DatePicker
  value={selected}
  onChange={(date, isUserChange) => {
    if (isUserChange) setSelected(date);
  }}
  minDate={new Date(2026, 0, 1)}
  maxDate={new Date(2026, 11, 31)}
/>;
```

## 63: What does TimePicker store and how is it typed?

`TimePicker` uses a `Date` for its `value` and passes a new `Date` to `onChange`. Only the time part is meaningful, so keep the date portion from your own state when you save the result. The component is part of `@blueprintjs/datetime`, not core.

## 64: How do you build a form inside a Dialog?

Keep the form state in the component that owns the dialog, and put the fields inside `DialogBody`. Put the submit and cancel buttons in `DialogFooter`, and close the dialog through `onClose` after a successful save. Blueprint handles the Escape key and the close button for you.

```tsx
import {
  Button,
  Dialog,
  DialogBody,
  DialogFooter,
  FormGroup,
  InputGroup,
} from "@blueprintjs/core";

<Dialog isOpen={isOpen} onClose={() => setIsOpen(false)} title="Rename project">
  <DialogBody>
    <FormGroup label="Name" labelFor="name">
      <InputGroup id="name" value={name} onValueChange={setName} />
    </FormGroup>
  </DialogBody>
  <DialogFooter
    actions={
      <>
        <Button text="Cancel" onClick={() => setIsOpen(false)} />
        <Button intent="primary" text="Save" onClick={save} />
      </>
    }
  />
</Dialog>;
```

## 65: What is MultistepDialog and when would you use it?

`MultistepDialog` is a dialog with a navigation bar for a sequence of steps, built from `DialogStep` children. Each step has an id, a title and its own content, and the dialog tracks the current step. Use it for wizards such as account setup, and keep each step short enough that users can finish it without losing context.

## 66: Why does OverlayToaster.create take an options argument?

The second argument controls where the toaster is mounted. The `container` option sets the DOM element that receives the toaster, and the optional `domRenderer` lets you control how React renders it, for example in an iframe. Without options, Blueprint appends the toaster to `document.body`.

## 67: How long does a Toast stay on screen and how do you change it?

A toast uses a `timeout` in milliseconds, and the default is 5000. A value of 0 or less turns off the automatic dismissal, which Blueprint discourages because the user must close each toast by hand. Use the `onDismiss` callback to learn whether the timeout expired or the user closed it.

```tsx
toaster.show({
  message: "Upload failed",
  intent: Intent.DANGER,
  timeout: 8000,
  onDismiss: (didTimeoutExpire) => {
    if (!didTimeoutExpire) console.log("User closed the toast");
  },
});
```

## 68: How do you enable the hotkeys dialog app-wide?

Wrap the app in `BlueprintProvider`, which includes a `HotkeysProvider` through its hotkeys props. Blueprint then collects every hotkey registered with `useHotkeys` or `HotkeysTarget` and lists them in one dialog. The dialog opens on the `?` key by default.

```tsx
import { BlueprintProvider } from "@blueprintjs/core";

export function Root({ children }: { children: React.ReactNode }) {
  return <BlueprintProvider>{children}</BlueprintProvider>;
}
```

## 69: How do you bind hotkeys in a component with useHotkeys?

Call `useHotkeys` with an array of hotkey configs, then attach the returned `handleKeyDown` and `handleKeyUp` to an element. The element must be focusable, because keyboard events only reach elements in the focus path. Each config has a `combo`, a `label` and an `onKeyDown` handler.

```tsx
import { useHotkeys } from "@blueprintjs/core";

export function Editor({ onSave }: { onSave: () => void }) {
  const { handleKeyDown, handleKeyUp } = useHotkeys([
    { combo: "mod+s", label: "Save", onKeyDown: onSave, preventDefault: true },
  ]);

  return (
    <div tabIndex={0} onKeyDown={handleKeyDown} onKeyUp={handleKeyUp}>
      {/* editor content */}
    </div>
  );
}
```

## 70: What is the difference between a global and a local hotkey?

A local hotkey only fires when the element that registered it has focus or is inside the focus path. A hotkey with `global: true` fires anywhere in the document. Use global hotkeys for app-wide actions such as opening search, and keep the rest local so they do not conflict.

## 71: How do you add a right-click menu with ContextMenu?

Wrap the element that should open the menu in `ContextMenu` and pass a `content` element. The content is usually a `Menu` of `MenuItem` entries. Blueprint opens the menu at the pointer position when the user right-clicks the child.

```tsx
import { ContextMenu, Menu, MenuItem } from "@blueprintjs/core";

<ContextMenu
  content={
    <Menu>
      <MenuItem text="Rename" />
      <MenuItem text="Delete" />
    </Menu>
  }
>
  <div>Right-click me</div>
</ContextMenu>;
```

## 72: What is the showContextMenu function for?

`showContextMenu` opens a context menu programmatically, for example from a handler that receives a native event you do not render directly. It shares one singleton instance, so you can call `hideContextMenu` to close the menu. Use it when the menu must be triggered by something other than a child element.

## 73: How do you show a popover with PopoverNext?

`PopoverNext` replaces the deprecated `Popover`. Wrap the trigger as its child, pass the floating content through `content`, and choose a `placement` such as `"bottom-start"`. Control visibility with `isOpen` and `onInteraction`, or let it manage its own state with `defaultIsOpen`.

```tsx
import { Button, PopoverNext } from "@blueprintjs/core";
import { useState } from "react";

export function HelpPopover() {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <PopoverNext
      isOpen={isOpen}
      onInteraction={(next) => setIsOpen(next)}
      placement="bottom-start"
      arrow
      content={<div style={{ padding: 12 }}>Press Ctrl+S to save.</div>}
    >
      <Button text="Help" />
    </PopoverNext>
  );
}
```

## 74: How do you move from Popover to PopoverNext?

Start by reading the props you pass to `Popover`, then map them to the `PopoverNext` props. Blueprint exports migration helpers, such as `popoverPropsToNextProps`, that convert the common props for you. Check the placement and boundary values after conversion, because the positioning engine changed from Popper to floating UI.

## 75: How do you build a floating panel with Overlay2?

`Overlay2` is the modern overlay primitive, and `Dialog` uses it internally. Render it with `isOpen`, an `onClose` handler and children that represent the panel content. Put an `OverlaysProvider` above it, which `BlueprintProvider` already does, so overlays stack in the correct order.

```tsx
import { Overlay2 } from "@blueprintjs/core";

<Overlay2 isOpen={isOpen} onClose={() => setIsOpen(false)} canOutsideClickClose>
  <div className="panel">Custom overlay content</div>
</Overlay2>;
```

## 76: How do you apply the dark theme to a whole app?

Add `Classes.DARK` to the root element, and keep the class on an ancestor of every Blueprint component. Portal content such as dialogs and popovers is mounted under `document.body`, so the class must be on `body` or a root that the portal inherits. Toggle the class from a setting, and keep the choice in local storage if you want it to persist.

```tsx
import { Classes } from "@blueprintjs/core";

export function setDarkMode(enabled: boolean) {
  document.body.classList.toggle(Classes.DARK, enabled);
}
```

## 77: What is ThemeProvider and what is its status?

`ThemeProvider` is an experimental component in v6 that supplies Blueprint color tokens from a `ThemeAPI` object. Set `isDarkMode` to choose the dark values and `theme` for custom colors. The docs say the API may change in later 6.x releases, so treat it as an opt-in feature.

## 78: How do you use the Blueprint color palette in your own components?

Import `Colors` from `@blueprintjs/colors` and use its values in inline styles or chart libraries. The palette includes shades such as `BLUE3`, and using it keeps your custom parts visually close to the Blueprint components. Read the values once and pass them through props or CSS variables.

```tsx
import { Colors } from "@blueprintjs/colors";

<div style={{ borderLeft: `4px solid ${Colors.BLUE3}`, padding: 8 }}>Note</div>;
```

## 79: How do you control focus ring visibility with FocusStyleManager?

`FocusStyleManager` decides when the focus outline appears. Call `FocusStyleManager.onlyShowFocusOnTabs()` once at app startup, so the outline shows only when the user navigates with the keyboard. Use `alwaysShowFocus()` when you need outlines visible for every focus change, such as in accessibility audits.

```tsx
import { FocusStyleManager } from "@blueprintjs/core";

FocusStyleManager.onlyShowFocusOnTabs();
```

## 80: How do you migrate an Icon name to IconNext?

`IconNext` takes the new icon names from `@blueprintjs/icons/next`, which are not always the same as the legacy names. Blueprint exports `legacyIconNameToIconNextName` and `iconNameToIconNextName` to convert names. Use these helpers during a migration, then replace the names in your code once the icons look right.

```tsx
import { IconNext } from "@blueprintjs/core";
import { legacyIconNameToIconNextName } from "@blueprintjs/icons";

<IconNext icon={legacyIconNameToIconNextName("search")} />;
```

## 81: Why does Button have endIcon instead of rightIcon?

`rightIcon` is deprecated in favor of `endIcon`, which places the icon after the text. The prop still works in v6 but is marked deprecated, so new code should use `endIcon`. Migrate by renaming the prop and keeping the same icon name.

```tsx
<Button text="Continue" endIcon="arrow-right" />
```

## 82: What replaces the minimal and outlined boolean props on Button?

Use `variant` instead, which accepts `"solid"`, `"minimal"` or `"outlined"`. The old booleans are deprecated, and `variant` covers all three styles in one prop. Set `variant` explicitly so the intent and style stay readable in review.

```tsx
<Button variant="minimal" text="Cancel" />
<Button variant="outlined" text="Details" />
```

## 83: How do you migrate the large and small props to size?

Many components, including `Button`, `InputGroup`, `Tabs`, `Menu` and `Tag`, deprecated the `large` and `small` booleans. Replace them with `size="large"` or `size="small"`, and omit the prop for the default size. Run a search for `large` and `small` props after the change, because some wrappers forward them to Blueprint.

```tsx
<InputGroup size="large" placeholder="Search" />
<Button size="small" text="Apply" />
```

## 84: How do you change where Blueprint portals render?

`BlueprintProvider` accepts a `portalContainer` option that sets the default target for portal content. You can also set `portalClassName` to add a class to the portal root. Use this when the app root is inside a container that needs the overlays to render somewhere else, such as a dedicated layer.

```tsx
const layer = document.getElementById("overlay-root") ?? undefined;

<BlueprintProvider portalContainer={layer}>{children}</BlueprintProvider>;
```

## 85: How do you render Blueprint inside an iframe?

Pass the iframe's document to the hotkeys and toaster code, because Blueprint's default uses the global `window.document`. The `useHotkeys` hook takes a `document` option, and `OverlayToaster.create` takes a `container` option. Create the portal container inside the iframe body so popovers and dialogs stay in the same window.

```tsx
const frameDoc = iframe.contentDocument!;
const { handleKeyDown } = useHotkeys(keys, { document: frameDoc });
```

## 86: How do you show validation errors on a form field?

Set `intent={Intent.DANGER}` on the input and pass the message as `helperText` on `FormGroup`. Keep the message next to the field, and use `aria-describedby` on the input if you render the text yourself. Clear the intent when the value becomes valid.

```tsx
<FormGroup
  label="Email"
  labelFor="email"
  helperText={error}
  intent={Intent.DANGER}
>
  <InputGroup
    id="email"
    intent={Intent.DANGER}
    value={email}
    onChange={onChange}
  />
</FormGroup>
```

## 87: How do you build a tag input for a list of strings?

`TagInput` takes a `values` array and an `onChange` handler that receives the new list. Keep the list in state so the component always shows what you stored. The `values` prop is typed as `React.ReactNode[]`, so the code below converts the entries back to strings when it saves them.

```tsx
import { TagInput } from "@blueprintjs/core";

<TagInput
  values={labels}
  onChange={(values) => setLabels(values.map(String))}
  placeholder="Add labels"
/>;
```

## 88: How do you show hierarchical data with Tree?

`Tree` takes a `contents` array of `TreeNodeInfo` objects. Each node has an `id`, a `label` and optional `childNodes`, and you control expansion with `isExpanded` on each node. Update the node tree immutably when the user expands or selects a row.

```tsx
import { Tree, type TreeNodeInfo } from "@blueprintjs/core";

const nodes: TreeNodeInfo[] = [
  {
    id: "docs",
    label: "Docs",
    isExpanded: true,
    childNodes: [{ id: "intro", label: "Intro" }],
  },
];

<Tree contents={nodes} onNodeClick={(node) => console.log(node.id)} />;
```

## 89: How do Tabs, Tab and TabPanel split their work?

`Tab` is a header button, `Tabs` manages the selected id and the header row, and `TabPanel` holds the content for a tab. You can render the panel inline with a `panel` prop on `Tab`, or render the panels separately as children of `Tabs`. Keep only one source of truth for the selected id.

## 90: How do you lay out a page header with Navbar?

Wrap the header in `Navbar`, then use `NavbarGroup` for the title and actions. Add a `NavbarDivider` between groups to separate them visually. The navbar sits at the top of the page and does not manage routing, so pair it with your router for navigation links.

## 91: How do you add a page section with a title and collapse?

Use `Section` with a `title` and set `collapsible` to let users fold the content. Choose an `elevation` for the background when sections are stacked. Keep the title short, because it is the only label visible while the section is collapsed.

```tsx
<Section title="Advanced" collapsible>
  <SectionCard>Advanced settings</SectionCard>
</Section>
```

## 92: How do you use HTMLSelect with an object list?

Pass the options as `{ label, value }` objects, and read the selected value from the change event with `e.currentTarget.value`. The value is always a string, so convert it back to the type you need before storing it. This keeps the component simple for short fixed lists.

```tsx
const sizes = [
  { label: "Small", value: "s" },
  { label: "Medium", value: "m" },
];

<HTMLSelect
  options={sizes}
  value={size}
  onChange={(e) => setSize(e.currentTarget.value)}
/>;
```

## 93: How do you test a Blueprint dialog with Testing Library?

Blueprint renders dialogs and popovers into a portal under `document.body`, so query the page with `screen` rather than inside the render container. Open the dialog by clicking its trigger, then wait for the dialog title with `findByRole`. Blueprint uses transitions, so use `waitFor` or `findBy` queries when you assert that something disappears.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";

await userEvent.click(screen.getByRole("button", { name: "Open" }));
expect(
  await screen.findByRole("dialog", { name: "Confirm" }),
).toBeInTheDocument();
```

## 94: How do you use Blueprint in a Next.js App Router project?

Blueprint components use browser APIs and React state, so render them from a client component. Put `"use client"` at the top of any file that imports interactive Blueprint components, and import the stylesheet in the root layout. Keep purely presentational wrappers as server components when they only forward props.

```tsx
"use client";

import { Button } from "@blueprintjs/core";

export function SaveButton() {
  return <Button text="Save" />;
}
```

## 95: Why can server rendering show a mismatch with overlays?

Portals and popovers need the DOM, so they render nothing during server rendering and appear only after hydration. Keep overlays closed by default so the server and client markup match. Avoid reading `document` in the render path of your own components, and move that work into effects.

## 96: How do dialogs keep keyboard focus inside them?

`Dialog` uses `Overlay2` internally, and the overlay keeps focus inside while it is open. Users can tab between controls inside the dialog, and focus returns to the element that opened it when the dialog closes, controlled by `shouldReturnFocusOnClose`. Leave `enforceFocus` on unless another library needs to manage focus.

## 97: How do you make a custom control accessible with Blueprint icons?

Blueprint icons are decorative by default, so give a clear label to the control rather than to the icon. Use an `aria-label` on `Button` when the button has only an icon, and keep visible text where you can. Test the result with a screen reader, because icon-only controls are a common failure point.

```tsx
<Button icon="trash" aria-label="Delete item" variant="minimal" />
```

## 98: How does keyboard navigation work in Table?

The table supports focus through `enableFocusedCell` and the `focusedCell` and `onFocusedCell` props. Use `focusMode` to choose whether focus moves by cell or by region. Keep the focused state in your component when you need to show a sidebar or status bar that depends on it.

## 99: What does showDialogKeyCombo do in useHotkeys?

`showDialogKeyCombo` sets the key combo that opens the hotkeys help dialog. The default is `"?"`, and setting it to `false` disables the built-in trigger. You can still open the dialog yourself through the `HotkeysContext`, which is useful when you add your own help button.

```tsx
useHotkeys(keys, { showDialogKeyCombo: "mod+/" });
```

## 100: How do you render large tables efficiently?

`Table` virtualizes its rows and columns, so only the visible cells are rendered. Keep the data in a memoized array, avoid creating a new `cellRenderer` on every render when you can, and set `numRows` to the true count so scrolling stays smooth. For server data, use ghost cells and lazy loading instead of loading everything at once.

# Advanced Questions (101-150)

## 101: How does the overlay stack work in Blueprint v6?

Blueprint keeps one application-wide stack of open overlays in the `OverlaysContext`. Each `Overlay2` pushes itself onto the stack when it opens and removes itself when it closes, so only the top overlay responds to the Escape key and outside clicks. The `OverlaysProvider` owns that stack, and `BlueprintProvider` creates one for you.

## 102: Why does Blueprint v6 require an OverlaysProvider?

The `hasProvider` flag in the overlay context reports whether a provider is present. The overlay migration notes say that v5 still worked without one, but that v6 no longer supports apps that skip the provider. A single provider at the root keeps one shared stack for every overlay in the app.

```tsx
import { BlueprintProvider } from "@blueprintjs/core";

createRoot(container).render(
  <BlueprintProvider>
    <App />
  </BlueprintProvider>,
);
```

## 103: How do OverlaysProvider and HotkeysProvider nest?

The Overlay2 migration notes say the `OverlaysProvider` must wrap the `HotkeysProvider`, so the outer provider is set up before the hotkeys dialog reads overlay state. `BlueprintProvider` applies this order for you, which is why most apps should not compose the providers by hand.

## 104: Why did PopoverNext replace Popover?

The original `Popover` relied on Popper.js through `react-popper`, which made it hard to share positioning logic with the rest of the overlay system. `PopoverNext` is built on `@floating-ui/react` and renders through `Overlay2`, so popovers, dialogs and menus follow the same stacking and focus rules. Core v6 still exports `Popover` as a deprecated component for existing code.

## 105: How do middleware settings work on PopoverNext?

The `middleware` prop takes a `MiddlewareConfig` that controls how the popover is positioned, and Blueprint converts its own placement and modifier options into floating-ui middleware. The `matchTargetWidth` prop covers the common case of a popover as wide as its trigger. Keep custom middleware small, because it runs on every position update.

## 106: What do the ancestorScroll, ancestorResize and layoutShift props control?

These boolean props tell `PopoverNext` when to recompute the position through its auto-update behavior. `ancestorScroll` reacts to scroll events on parent containers, `ancestorResize` reacts to window resizes, and `layoutShift` reacts to layout changes of the target. Turn off the ones you do not need to reduce work on pages with many popovers.

## 107: When should you use positioningStrategy on PopoverNext?

The positioning strategy decides whether the floating element uses `absolute` or `fixed` positioning. Use the default when the popover lives in a portal on `document.body`. Choose a different strategy only when a transformed ancestor or a scrolling container changes the coordinate space you expect.

## 108: Why does Overlay2 need a childRef in some cases?

When you give `Overlay2` a single child element and attach your own `ref` to it, you must pass the same ref as `childRef`. The overlay uses that element to run its open and close transitions correctly. With several children, you pass `childRefs` as a record, one entry per child.

## 109: How does IconNext load its icon paths?

`IconNext` loads the SVG path data for an icon with an async import, and `autoLoad` defaults to `true`. The first render of a new icon can show nothing until the import resolves, so keep the icon names static where you can. Set `autoLoad` to `false` when you want to decide yourself when the path data loads.

## 110: How do you keep the icon bundle small?

Use only the icon names you render, and avoid importing the complete path tables such as `IconSvgPaths16` and `IconSvgPaths20` into app code, because those objects contain every icon. Keeping the icon list small also keeps the lazy-loaded chunks small.

```tsx
import { IconNext } from "@blueprintjs/core";

<IconNext icon="magnifying-glass" />;
```

## 111: Why does @blueprintjs/core declare sideEffects?

The core package marks its CSS files and a few modules, such as the context menu singleton, as having side effects. Every other module is safe to tree-shake, so a bundler can drop components you never import. Keep that list intact when you add a module that registers global listeners at import time.

## 112: What is blueprint-design-tokens.css and when do you load it?

The core package ships `blueprint-design-tokens.css` next to `blueprint.css`. It defines the design token custom properties that components read, so you can use the same spacing and color values in your own CSS. Load it when your own styles need the same tokens, and keep the main stylesheet for the components themselves.

## 113: What changed about spacing in core 6.3.0?

Core 6.3.0 migrated components to spacing values based on a 4 pixel grid. Custom CSS that hard-coded the old spacing may look slightly different after an upgrade. Blueprint provides a stylelint rule called `prefer-spacing-variable` in its stylelint plugin, which steers new styles toward the spacing variables.

## 114: What is the experimental Theme API in v6?

The Theme API is a versioned `ThemeAPI` object with a `version` field, optional `borderRadius` and `fontFamily`, and a `colors` map per intent and state. The `ThemeProvider` converts that object into tokens and applies a light or dark value based on `isDarkMode`. Blueprint marks it experimental, so pin the Blueprint version when you depend on it.

## 115: Why does ThemeProvider have both theme and themesByVersion?

The `theme` prop is used when your code and the receiving Blueprint build use the same `ThemeAPI` type. `themesByVersion` is for overrides that a host forwards to a separately deployed widget, where the receiving copy of Blueprint picks the schema version it supports. When both are present, `theme` wins.

## 116: How does HotkeysProvider store the hotkeys that are registered?

The provider keeps a reducer-based context with the list of registered hotkeys, a flag for whether the dialog is open, and a `hasProvider` flag. Components dispatch `ADD_HOTKEYS` and `REMOVE_HOTKEYS` actions when they mount and unmount. The help dialog reads that list, so hotkeys registered outside a provider do not appear in it.

## 117: What is the difference between allowInInput, preventDefault and stopPropagation?

`allowInInput` lets a hotkey fire while the user is typing in an input or text area, so enable it only for shortcuts that should work inside fields. `preventDefault` calls `event.preventDefault()` before your handler runs, which stops the browser's own action for that key. `stopPropagation` stops the event from reaching ancestor handlers, so use it sparingly.

```tsx
useHotkeys([
  {
    combo: "mod+k",
    label: "Open search",
    global: true,
    allowInInput: false,
    preventDefault: true,
    onKeyDown: openSearch,
  },
]);
```

## 118: What do the RenderMode values mean in Table?

`RenderMode.BATCH` renders cells in batches across several animation frames, which keeps the UI responsive but can show a scan-line effect while batches finish. `RenderMode.BATCH_ON_UPDATE` renders everything synchronously on the first mount and then batches the later updates, such as scrolling, which avoids the artifact on first paint. `RenderMode.NONE` renders all cells at once, which the docs say can be slow on large tables or complex cells.

## 119: How do ghost cells and loadingOptions affect performance in Table?

Ghost cells let the table reserve space for rows that have not arrived yet, so scroll positions stay stable during lazy loading. `loadingOptions` tells the table which rows or columns are still loading, and it renders a placeholder for each. Together they avoid layout jumps, but a very large `numRows` with frequent updates still costs time to diff, so keep the data changes batched.

## 120: How does focus mode differ between FocusMode.CELL and FocusMode.ROW in Table?

`FocusMode.CELL` moves the keyboard focus one cell at a time, and `FocusMode.ROW` moves it across whole rows. Row mode suits list-like grids where an action applies to the record, and cell mode suits spreadsheet-style editing. Set `focusMode` explicitly, because the focus props that Blueprint marks as deprecated for `Table2` are replaced by `focusMode` in the current API.

## 121: Why do Table2 and EditableCell2 still exist?

They are deprecated aliases that point to the current `Table` and `EditableCell` components, so older code keeps working while you migrate. The aliases are typed as the new component, so the compiler reports the same props for both. New code should import `Table` and `EditableCell` directly.

## 122: What do Select2, MultiSelect2 and Suggest2 mean in v6?

They are deprecated aliases exported from `@blueprintjs/select` that point at the component family you should use instead, and the deprecation comments tell you to import the v1 API. The unsuffixed `Select`, `MultiSelect` and `Suggest` are the names to use in new code. Migrate by changing the import and checking the props against the current types.

## 123: How is @blueprintjs/datetime2 different from @blueprintjs/datetime?

`@blueprintjs/datetime2` is a deprecated package whose exports, such as `DateInput2`, `DateRangeInput2`, `TimePicker` and `TimezoneSelect`, now mark themselves as deprecated and say to import from `@blueprintjs/datetime`. The newer package is built on `react-day-picker` v8 and `date-fns`, and its components are the ones you should use. Its `Classes` export is deprecated, and `Datetime2Classes` is the replacement name in that package.

## 124: What did the move from Overlay to Overlay2 change?

`Overlay` is deprecated in core v6 and `Overlay2` is the replacement. `Overlay2` works with the `OverlaysProvider` stack, and it dropped the `defaultProps` pattern in core 6.3.2. Check any custom overlay wrapper for props that `Overlay2` no longer accepts, and test focus and Escape behavior after the switch.

## 125: How does the Switch dark mode change in v6 affect custom styles?

The v6.1.0 release removed the dark-mode specific styling from `Switch`. Custom CSS that you wrote to restyle a dark `Switch` may no longer match what the component renders. Compare the dark theme in a screenshot before and after the upgrade, and remove overrides that no longer do anything.

## 126: What changes when you move an app from Blueprint v4 to v5?

Blueprint v5 changed the CSS class namespace from `bp4` to `bp5`, so custom styles that used `bp4-` classes stop applying until you rename them. Several components that lived in separate `*2` packages, such as `Popover2`, moved into `@blueprintjs/core` as the unsuffixed names. Plan the upgrade around the namespace and the package moves, then fix the TypeScript errors that remain.

## 127: How did Popover2 change between v4 and v5?

In v4, `Popover2` lived in the separate `@blueprintjs/popover2` package. In v5 the component moved into `@blueprintjs/core` under the name `Popover`, so imports change from the `popover2` package to core. The separate package is still published for older projects, but core v6 does not export `Popover2`.

```tsx
// v4 style
import { Popover2 } from "@blueprintjs/popover2";

// v6 style
import { Popover } from "@blueprintjs/core";
```

## 128: What does core v6 export for tooltips and context menus, and what happened to the 2 names?

Core v6 exports `Tooltip` and `ContextMenu`, and it does not export `Tooltip2` or `ContextMenu2`. Code that imports those names fails to compile, so rename the imports to the unsuffixed components. The `@blueprintjs/eslint-plugin` rules can flag leftover `*2` usage during the migration.

## 129: What happened to Toast2 in v6?

`Toast2` is still exported, but it is a deprecated alias of `Toast`, and the code comment says to use `Toast` instead. The alias also exists as a type. Rename the import and keep the props you pass.

```tsx
import { Toast } from "@blueprintjs/core";

<Toast message="Saved" intent="success" />;
```

## 130: How do you migrate from OverlayToaster.createAsync to create?

`OverlayToaster.createAsync` is a deprecated alias kept for 5.x code. Replace it with `OverlayToaster.create`, which takes the same props and options and returns a promise of the toaster. No other code changes are needed for the typical use.

```tsx
// Before
const toaster = await OverlayToaster.createAsync({ position: "top" });

// After
const toaster = await OverlayToaster.create({ position: "top" });
```

## 131: What is the status of HotkeysTarget2 and HotkeysTarget in v6?

`HotkeysTarget` is the current component that wraps a child element with hotkey handlers, and it takes a `hotkeys` list plus optional `options`. `HotkeysTarget2` is a deprecated alias of it, and its render props type is deprecated as well. Use `HotkeysTarget` in new code and the `useHotkeys` hook for function components.

## 132: How do you migrate the minimal and outlined props on Button to v6?

Replace the boolean props with `variant`, which takes `"solid"`, `"minimal"` or `"outlined"`. The `minimal` and `outlined` props are deprecated, so they still compile but should be removed during the upgrade. Search the codebase for the two prop names, because `ButtonGroup` has the same two deprecations.

```tsx
// Before
<Button minimal text="Cancel" />

// After
<Button variant="minimal" text="Cancel" />
```

## 133: How do you replace rightIcon on Button?

Use `endIcon`, which renders the icon after the label. The `rightIcon` prop is deprecated, and `Tag` has the matching `endIcon` change. Rename the prop and keep the icon name the same.

```tsx
// Before
<Button text="Next" rightIcon="arrow-right" />

// After
<Button text="Next" endIcon="arrow-right" />
```

## 134: How do you replace large and small with size in v6?

Set `size="large"` or `size="small"` on the component, and drop the boolean. These booleans are deprecated across many controls, including `Button`, `InputGroup`, `TextArea`, `Menu`, `Tag` and `Tabs`. Run a codebase search for the old names, and review the result, since some props only exist on specific components.

## 135: Why did Alignment.LEFT and Alignment.RIGHT get deprecated?

Blueprint now uses logical alignment names, so `Alignment.START` and `Alignment.END` describe the position without assuming a text direction. The old `LEFT` and `RIGHT` values are deprecated, and their replacements are `START` and `END`. Update `NavbarGroup` and other `align` props to the new names during the upgrade.

## 136: How do you migrate Overlay to Overlay2?

`Overlay` is deprecated in core v6, and `Overlay2` is the replacement that works with the `OverlaysProvider` stack. Swap the component, keep the same `isOpen` and `onClose` props, and remove any `defaultProps` you set, since `Overlay2` no longer uses them. Then test Escape key handling and focus return on every screen that used the old overlay.

## 137: How does the DateInput2 migration work?

The `DateInput2` export from `@blueprintjs/datetime2` is a deprecated alias that points users to `DateInput` in `@blueprintjs/datetime`. Move the import to the new package and check the value type, because the current `DateInput` stores a string and takes `formatDate` and `parseDate` props. Run the screen tests after the change, since the formatting code is the most likely place for a regression.

## 138: How do you migrate Select2 and Suggest2 to v6?

Import `Select`, `MultiSelect` and `Suggest` from `@blueprintjs/select` instead, because the `*2` names are deprecated. Then compare the props with the current types, especially the `itemRenderer` and `onItemSelect` signatures. TypeScript will report any prop that changed.

## 139: How do you migrate Table2 and EditableCell2?

Replace the imports with `Table` and `EditableCell`, which are the current names in `@blueprintjs/table`. `Table2` and `EditableCell2` remain as deprecated aliases, and the props you pass should stay the same. Replace the deprecated focus props with `focusMode`, `focusedRegion` and `onFocusedRegion` at the same time.

## 140: Which React versions does Blueprint v6 accept?

Core v6 declares React 18 or 19 as peer dependencies, and the current `@blueprintjs/datetime` package accepts 18 or 19 too. The older `@blueprintjs/datetime2` package declares React 18 only, which is one more reason to move to `@blueprintjs/datetime` before upgrading React. Check the `peerDependencies` field in each package before you change the React version.

## 141: Why does the colors package stay on the 5.x line?

Core v6 depends on `@blueprintjs/colors` at `^5.1.16`, and the colors package has no 6.x release. Importing `Colors` from the 5.x package is the correct setup for a v6 app. Do not try to pin the colors package to a 6.x version, because none exists.

## 142: What changed about Switch dark mode during v6?

The v6.1.0 release removed dark-mode specific styling from `Switch`. If your app added custom dark overrides for the switch, they may no longer match the rendered output, so review the dark theme after the upgrade. Remove overrides that do nothing, and keep the dark theme controlled through `Classes.DARK`.

## 143: What was removed from DateInput defaults in v6?

Blueprint removed the `defaultProps` pattern from `DateInput` in datetime 6.0.6. Code that reads `DateInput.defaultProps` breaks after the upgrade. Pass the props you need explicitly, and keep any custom defaults in your wrapper component.

## 144: What does the 4 pixel spacing change mean for custom CSS?

Core 6.3.0 moved components to spacing values on a 4 pixel grid, so margins and paddings in Blueprint components may shift by a few pixels. Custom CSS that targets Blueprint classes with fixed pixel offsets can look misaligned after the upgrade. Use the spacing variables from the design tokens and enable the `prefer-spacing-variable` stylelint rule in new code.

## 145: How do you plan a v5 to v6 upgrade across several Blueprint packages?

Upgrade every Blueprint package to a matching 6.x version in one change, because the packages depend on each other. Then fix the namespace and imports, the deprecated props and the `*2` aliases, in that order. Run the app's tests and check the dark theme and keyboard flows, since overlays, hotkeys and focus behavior changed the most.

```bash
npm install @blueprintjs/core@6 @blueprintjs/select@6 @blueprintjs/table@6 @blueprintjs/datetime@6 @blueprintjs/icons@6 @blueprintjs/labs@6
```

## 146: What is the difference between Popover and PopoverNext for a migration with many menus?

`Popover` is deprecated in v6, while `PopoverNext` uses floating UI and `Overlay2`. For a large app, migrate the shared wrapper first, so each menu that uses it gets the new behavior at once. Then convert the remaining direct uses and test their keyboard and focus behavior.

## 147: How do you handle a codebase that still imports from @blueprintjs/popover2?

Keep the `popover2` package only while you migrate, and avoid mixing it with `PopoverNext` in the same component tree. Write a small wrapper that exposes the props you use, switch the wrapper to `PopoverNext` in one change, and then update the call sites. Remove the package once the imports are gone.

## 148: How do you find deprecated Blueprint usage in a large project?

Search for the deprecated names in your source, such as `Popover2`, `Table2`, `Select2`, `DateInput2`, `Toast2`, `HotkeysTarget2` and the `minimal`, `outlined`, `large` and `small` props. If you use the Blueprint ESLint plugin, enable the rules that flag the `*2` names, and let the TypeScript compiler report prop errors after each change. Work through one package at a time, so each change stays reviewable.

## 149: What is the risk of skipping the OverlaysProvider in a v6 app?

Overlays such as dialogs, popovers and toasts depend on the shared stack to decide which layer is on top, and the v6 docs say that apps without a provider are not supported. Without the provider, Escape and outside-click handling can act on the wrong layer when two overlays are open. Wrap the app in `BlueprintProvider` at the root, and test a dialog that opens a popover.

## 150: A team has an app on Blueprint v4 with custom dark styles, Popover2 and Table2. What is your upgrade plan?

Start by moving the app to v5 with the class namespace change and the package moves, then fix the TypeScript errors one package at a time. After that, upgrade to v6, replace `Toast2`, `Select2`, `Table2` and the `minimal`, `outlined`, `large` and `small` props, and move `Popover2` to `PopoverNext`. Finish with a review of the dark theme, because the `bp4` to `bp6` namespace change and the `Switch` dark-mode update both affect custom styles.
