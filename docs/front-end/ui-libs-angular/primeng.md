# PrimeNG Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions on PrimeNG: 50 easy, 50 moderate and 50 advanced. It targets PrimeNG 22.1.6, which is built for Angular 22. The questions cover components, the data table, overlays, forms, styled and unstyled modes, presets and design tokens, pass-through, CSS layers, Tailwind, migrations and licensing.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is PrimeNG, and who maintains it?](#1-what-is-primeng-and-who-maintains-it)
- [2: Which Angular versions does PrimeNG 22 support?](#2-which-angular-versions-does-primeng-22-support)
- [3: How do you install PrimeNG and its theme package?](#3-how-do-you-install-primeng-and-its-theme-package)
- [4: How do you register PrimeNG in a standalone Angular app?](#4-how-do-you-register-primeng-in-a-standalone-angular-app)
- [5: Why does PrimeNG use subpath imports like primeng/button?](#5-why-does-primeng-use-subpath-imports-like-primengbutton)
- [6: How do you add a button with a label and an icon?](#6-how-do-you-add-a-button-with-a-label-and-an-icon)
- [7: What styling options does p-button offer?](#7-what-styling-options-does-p-button-offer)
- [8: How do you show a loading spinner on a button?](#8-how-do-you-show-a-loading-spinner-on-a-button)
- [9: What is the severity input on p-button for?](#9-what-is-the-severity-input-on-p-button-for)
- [10: How do you use PrimeIcons in a PrimeNG template?](#10-how-do-you-use-primeicons-in-a-primeng-template)
- [11: How do you add a dropdown with p-select?](#11-how-do-you-add-a-dropdown-with-p-select)
- [12: How do you style a native input with PrimeNG?](#12-how-do-you-style-a-native-input-with-primeng)
- [13: What are p-iconfield and p-inputicon used for?](#13-what-are-p-iconfield-and-p-inputicon-used-for)
- [14: How do you open and close a p-dialog?](#14-how-do-you-open-and-close-a-p-dialog)
- [15: How do you show a toast notification?](#15-how-do-you-show-a-toast-notification)
- [16: Which input sets the rows of a p-table?](#16-which-input-sets-the-rows-of-a-p-table)
- [17: How do you add pagination to a p-table?](#17-how-do-you-add-pagination-to-a-p-table)
- [18: Which template slots can a p-table use?](#18-which-template-slots-can-a-p-table-use)
- [19: How do you make a column sortable in p-table?](#19-how-do-you-make-a-column-sortable-in-p-table)
- [20: How do you let users select rows in a p-table?](#20-how-do-you-let-users-select-rows-in-a-p-table)
- [21: What is the dataKey input on p-table for?](#21-what-is-the-datakey-input-on-p-table-for)
- [22: How do you show a message when the table has no rows?](#22-how-do-you-show-a-message-when-the-table-has-no-rows)
- [23: What does ripple do in providePrimeNG?](#23-what-does-ripple-do-in-provideprimeng)
- [24: What does the inputVariant option change?](#24-what-does-the-inputvariant-option-change)
- [25: What is the unstyled option in PrimeNG?](#25-what-is-the-unstyled-option-in-primeng)
- [26: Which built-in presets does @primeuix/themes ship?](#26-which-built-in-presets-does-primeuixthemes-ship)
- [27: How do you import a preset such as Lara?](#27-how-do-you-import-a-preset-such-as-lara)
- [28: What is a design token in PrimeNG?](#28-what-is-a-design-token-in-primeng)
- [29: How do you use a CSS variable that PrimeNG generated?](#29-how-do-you-use-a-css-variable-that-primeng-generated)
- [30: Which component shows a card layout?](#30-which-component-shows-a-card-layout)
- [31: How do you show a status label with p-tag?](#31-how-do-you-show-a-status-label-with-p-tag)
- [32: What does p-badge display?](#32-what-does-p-badge-display)
- [33: How do you show a user avatar?](#33-how-do-you-show-a-user-avatar)
- [34: How do you create a checkbox with PrimeNG?](#34-how-do-you-create-a-checkbox-with-primeng)
- [35: How do you build a group of radio buttons?](#35-how-do-you-build-a-group-of-radio-buttons)
- [36: How do you add a numeric input?](#36-how-do-you-add-a-numeric-input)
- [37: How do you create a password field with a strength meter?](#37-how-do-you-create-a-password-field-with-a-strength-meter)
- [38: How do you pick a date with p-datepicker?](#38-how-do-you-pick-a-date-with-p-datepicker)
- [39: How do you let the user choose several items from a list?](#39-how-do-you-let-the-user-choose-several-items-from-a-list)
- [40: How do you show a slider?](#40-how-do-you-show-a-slider)
- [41: What does p-progressbar show?](#41-what-does-p-progressbar-show)
- [42: How do you show a confirmation before a delete?](#42-how-do-you-show-a-confirmation-before-a-delete)
- [43: What does the pTooltip directive do?](#43-what-does-the-ptooltip-directive-do)
- [44: What is p-divider for?](#44-what-is-p-divider-for)
- [45: How do you show a message box?](#45-how-do-you-show-a-message-box)
- [46: What is p-skeleton used for?](#46-what-is-p-skeleton-used-for)
- [47: How do you upload files with p-fileupload?](#47-how-do-you-upload-files-with-p-fileupload)
- [48: What does the p-accordion component do?](#48-what-does-the-p-accordion-component-do)
- [49: How do you get the list of components that PrimeNG exports?](#49-how-do-you-get-the-list-of-components-that-primeng-exports)
- [50: What is the difference between a toast and a message in PrimeNG?](#50-what-is-the-difference-between-a-toast-and-a-message-in-primeng)

### Moderate Questions (51-100)

- [51: How do you bind a reactive form control to p-select?](#51-how-do-you-bind-a-reactive-form-control-to-p-select)
- [52: How do you show a validation error on a PrimeNG input?](#52-how-do-you-show-a-validation-error-on-a-primeng-input)
- [53: How do you make a server-side paginated table with lazy?](#53-how-do-you-make-a-server-side-paginated-table-with-lazy)
- [54: How do you filter all columns at once in p-table?](#54-how-do-you-filter-all-columns-at-once-in-p-table)
- [55: How do you add a filter to one column?](#55-how-do-you-add-a-filter-to-one-column)
- [56: What is the difference between single and multiple sorting in p-table?](#56-what-is-the-difference-between-single-and-multiple-sorting-in-p-table)
- [57: How do you run code after the user changes the page?](#57-how-do-you-run-code-after-the-user-changes-the-page)
- [58: How do you add an expandable row to a p-table?](#58-how-do-you-add-an-expandable-row-to-a-p-table)
- [59: How do you make a table scroll with a fixed header?](#59-how-do-you-make-a-table-scroll-with-a-fixed-header)
- [60: How do you keep some columns fixed while the rest scroll?](#60-how-do-you-keep-some-columns-fixed-while-the-rest-scroll)
- [61: How do you let users resize and reorder columns?](#61-how-do-you-let-users-resize-and-reorder-columns)
- [62: How do you edit one cell at a time in p-table?](#62-how-do-you-edit-one-cell-at-a-time-in-p-table)
- [63: How do you edit a whole row at once?](#63-how-do-you-edit-a-whole-row-at-once)
- [64: When should you use virtual scrolling in p-table?](#64-when-should-you-use-virtual-scrolling-in-p-table)
- [65: How do you save table state across page reloads?](#65-how-do-you-save-table-state-across-page-reloads)
- [66: How do you add a context menu to table rows?](#66-how-do-you-add-a-context-menu-to-table-rows)
- [67: How do you group rows in p-table by a field?](#67-how-do-you-group-rows-in-p-table-by-a-field)
- [68: How do you export table data to CSV?](#68-how-do-you-export-table-data-to-csv)
- [69: What does filterMatchModeOptions in providePrimeNG do?](#69-what-does-filtermatchmodeoptions-in-provideprimeng-do)
- [70: How do you make a dialog open in the body instead of inside its parent?](#70-how-do-you-make-a-dialog-open-in-the-body-instead-of-inside-its-parent)
- [71: How do you open a dialog from a service with DialogService?](#71-how-do-you-open-a-dialog-from-a-service-with-dialogservice)
- [72: When do you pick p-confirmpopup over p-confirmdialog?](#72-when-do-you-pick-p-confirmpopup-over-p-confirmdialog)
- [73: How do you set the z-index for overlays?](#73-how-do-you-set-the-z-index-for-overlays)
- [74: How do you change where all overlays are attached?](#74-how-do-you-change-where-all-overlays-are-attached)
- [75: How do you build a menu with p-menu?](#75-how-do-you-build-a-menu-with-p-menu)
- [76: How do you use a template-driven form with ngModel in PrimeNG?](#76-how-do-you-use-a-template-driven-form-with-ngmodel-in-primeng)
- [77: How do you make form fields fill the full width of their container?](#77-how-do-you-make-form-fields-fill-the-full-width-of-their-container)
- [78: How do you add a floating label above an input?](#78-how-do-you-add-a-floating-label-above-an-input)
- [79: How do you attach text or a button to an input?](#79-how-do-you-attach-text-or-a-button-to-an-input)
- [80: How do you show a currency with p-inputnumber?](#80-how-do-you-show-a-currency-with-p-inputnumber)
- [81: How do you use a PrimeNG component in a zoneless Angular app?](#81-how-do-you-use-a-primeng-component-in-a-zoneless-angular-app)
- [82: What is the difference between the styled and unstyled modes?](#82-what-is-the-difference-between-the-styled-and-unstyled-modes)
- [83: How do you turn on unstyled mode for the whole app?](#83-how-do-you-turn-on-unstyled-mode-for-the-whole-app)
- [84: How do you turn off the theme for one component only?](#84-how-do-you-turn-off-the-theme-for-one-component-only)
- [85: What does the pt (pass-through) input do?](#85-what-does-the-pt-pass-through-input-do)
- [86: How do you set pass-through options for every component?](#86-how-do-you-set-pass-through-options-for-every-component)
- [87: What does ptOptions control?](#87-what-does-ptoptions-control)
- [88: How do you change the primary color of the theme?](#88-how-do-you-change-the-primary-color-of-the-theme)
- [89: How do you extend a preset without copying it?](#89-how-do-you-extend-a-preset-without-copying-it)
- [90: How do you override the style of one component through presets?](#90-how-do-you-override-the-style-of-one-component-through-presets)
- [91: How do you turn on dark mode in PrimeNG?](#91-how-do-you-turn-on-dark-mode-in-primeng)
- [92: What does the overlayOptions option in providePrimeNG set?](#92-what-does-the-overlayoptions-option-in-provideprimeng-set)
- [93: How do you use the theme tokens in your own CSS?](#93-how-do-you-use-the-theme-tokens-in-your-own-css)
- [94: How do you change the font size or spacing for one component?](#94-how-do-you-change-the-font-size-or-spacing-for-one-component)
- [95: How do you show the content of a dialog in a scrollable area?](#95-how-do-you-show-the-content-of-a-dialog-in-a-scrollable-area)
- [96: How do you change the paginator labels for another language?](#96-how-do-you-change-the-paginator-labels-for-another-language)
- [97: Which icon font does PrimeNG use by default?](#97-which-icon-font-does-primeng-use-by-default)
- [98: How do you add a toast in a specific corner?](#98-how-do-you-add-a-toast-in-a-specific-corner)
- [99: How do you change the ripple effect on a single button?](#99-how-do-you-change-the-ripple-effect-on-a-single-button)
- [100: What is the styleclass directive used for?](#100-what-is-the-styleclass-directive-used-for)

### Advanced Questions (101-150)

- [101: How does PrimeNG generate its theme CSS at runtime?](#101-how-does-primeng-generate-its-theme-css-at-runtime)
- [102: What does the dt() function do in a preset?](#102-what-does-the-dt-function-do-in-a-preset)
- [103: What is a CSS layer and why does PrimeNG use one?](#103-what-is-a-css-layer-and-why-does-primeng-use-one)
- [104: How do you configure the PrimeNG CSS layer?](#104-how-do-you-configure-the-primeng-css-layer)
- [105: Why do the layer names have to match between the config and the CSS?](#105-why-do-the-layer-names-have-to-match-between-the-config-and-the-css)
- [106: How does the preflight option relate to CSS resets?](#106-how-does-the-preflight-option-relate-to-css-resets)
- [107: How do you integrate PrimeNG with Tailwind CSS?](#107-how-do-you-integrate-primeng-with-tailwind-css)
- [108: How do you stop Tailwind utilities from losing to PrimeNG styles?](#108-how-do-you-stop-tailwind-utilities-from-losing-to-primeng-styles)
- [109: What is the difference between the PrimeNG pt and Tailwind classes?](#109-what-is-the-difference-between-the-primeng-pt-and-tailwind-classes)
- [110: Why do pass-through class names get merged or replaced?](#110-why-do-pass-through-class-names-get-merged-or-replaced)
- [111: What is the isolation feature, and when would you use it?](#111-what-is-the-isolation-feature-and-when-would-you-use-it)
- [112: How do you add a Content Security Policy nonce for PrimeNG styles?](#112-how-do-you-add-a-content-security-policy-nonce-for-primeng-styles)
- [113: What is the difference between @primeng/themes and @primeuix/themes?](#113-what-is-the-difference-between-primengthemes-and-primeuixthemes)
- [114: What should you check when you upgrade from PrimeNG 21 to 22?](#114-what-should-you-check-when-you-upgrade-from-primeng-21-to-22)
- [115: What are the main changes when moving from PrimeNG 19 to 20?](#115-what-are-the-main-changes-when-moving-from-primeng-19-to-20)
- [116: How would you handle a PrimeNG API that a migration guide marks as deprecated?](#116-how-would-you-handle-a-primeng-api-that-a-migration-guide-marks-as-deprecated)
- [117: How do you test a component that uses p-table in a unit test?](#117-how-do-you-test-a-component-that-uses-p-table-in-a-unit-test)
- [118: How do you test a p-dialog that opens from a button?](#118-how-do-you-test-a-p-dialog-that-opens-from-a-button)
- [119: How do you keep bundle size small with PrimeNG?](#119-how-do-you-keep-bundle-size-small-with-primeng)
- [120: How do you make a page with many PrimeNG components render faster?](#120-how-do-you-make-a-page-with-many-primeng-components-render-faster)
- [121: What accessibility inputs do PrimeNG components have?](#121-what-accessibility-inputs-do-primeng-components-have)
- [122: How does ariaFilterLabel on p-select help screen reader users?](#122-how-does-ariafilterlabel-on-p-select-help-screen-reader-users)
- [123: How do you support right-to-left layouts?](#123-how-do-you-support-right-to-left-layouts)
- [124: What is the license option in providePrimeNG?](#124-what-is-the-license-option-in-provideprimeng)
- [125: Where do you keep the PrimeNG license key?](#125-where-do-you-keep-the-primeng-license-key)
- [126: Is PrimeNG free to use in a commercial product?](#126-is-primeng-free-to-use-in-a-commercial-product)
- [127: Is PrimeNG still open source under MIT?](#127-is-primeng-still-open-source-under-mit)
- [128: What is a PrimeNG LTS release?](#128-what-is-a-primeng-lts-release)
- [129: How long is PrimeNG supported after a new Angular release?](#129-how-long-is-primeng-supported-after-a-new-angular-release)
- [130: How would you choose between PrimeNG and Angular Material for a new admin app?](#130-how-would-you-choose-between-primeng-and-angular-material-for-a-new-admin-app)
- [131: What is the trade-off between using a built-in preset and building a custom theme?](#131-what-is-the-trade-off-between-using-a-built-in-preset-and-building-a-custom-theme)
- [132: How would you design a reusable data grid wrapper around p-table?](#132-how-would-you-design-a-reusable-data-grid-wrapper-around-p-table)
- [133: How would you add server-side sorting and filtering to a table?](#133-how-would-you-add-server-side-sorting-and-filtering-to-a-table)
- [134: A p-table shows the wrong row after the data refreshes. What is the likely cause?](#134-a-p-table-shows-the-wrong-row-after-the-data-refreshes-what-is-the-likely-cause)
- [135: A p-select does not show the selected label after you load data. Why?](#135-a-p-select-does-not-show-the-selected-label-after-you-load-data-why)
- [136: A dialog shows behind other content. How do you fix it?](#136-a-dialog-shows-behind-other-content-how-do-you-fix-it)
- [137: A toast does not appear. What do you check?](#137-a-toast-does-not-appear-what-do-you-check)
- [138: The PrimeNG styles look wrong after you add Tailwind. What is the likely cause?](#138-the-primeng-styles-look-wrong-after-you-add-tailwind-what-is-the-likely-cause)
- [139: A pass-through class does not apply. How do you debug it?](#139-a-pass-through-class-does-not-apply-how-do-you-debug-it)
- [140: Why does providePrimeNG need to run only once?](#140-why-does-provideprimeng-need-to-run-only-once)
- [141: What happens if the @primeuix/themes version does not match primeng?](#141-what-happens-if-the-primeuixthemes-version-does-not-match-primeng)
- [142: How would you migrate from p-dropdown to p-select?](#142-how-would-you-migrate-from-p-dropdown-to-p-select)
- [143: How would you handle ngModel in a new zoneless app with PrimeNG?](#143-how-would-you-handle-ngmodel-in-a-new-zoneless-app-with-primeng)
- [144: How do you use PrimeNG with server-side rendering?](#144-how-do-you-use-primeng-with-server-side-rendering)
- [145: Which browser APIs do PrimeNG overlays need?](#145-which-browser-apis-do-primeng-overlays-need)
- [146: How do you handle a very large dataset that cannot fit in memory?](#146-how-do-you-handle-a-very-large-dataset-that-cannot-fit-in-memory)
- [147: How would you test that the theme switches between light and dark mode?](#147-how-would-you-test-that-the-theme-switches-between-light-and-dark-mode)
- [148: What should you check before you upgrade the theme tokens in production?](#148-what-should-you-check-before-you-upgrade-the-theme-tokens-in-production)
- [149: How would you plan a PrimeNG upgrade for a large Angular app?](#149-how-would-you-plan-a-primeng-upgrade-for-a-large-angular-app)
- [150: What questions should you ask about PrimeNG licensing before you adopt it?](#150-what-questions-should-you-ask-about-primeng-licensing-before-you-adopt-it)

---

# Easy Questions (1-50)

## 1: What is PrimeNG, and who maintains it?

PrimeNG is a set of UI components for Angular. PrimeTek Informatics builds it, and it is part of the PrimeUI family that also includes PrimeReact and PrimeVue. It gives you ready-made components such as buttons, tables, dialogs, selects and menus, so you do not build those from scratch.

## 2: Which Angular versions does PrimeNG 22 support?

PrimeNG 22.1.6 declares peer dependencies on `@angular/core`, `@angular/common`, `@angular/forms`, `@angular/router`, `@angular/platform-browser` and `@angular/cdk`, all at `^22.1.0`. So you should use PrimeNG 22 with Angular 22. For an older app, use the PrimeNG major that matches your Angular major.

## 3: How do you install PrimeNG and its theme package?

Install PrimeNG together with the theme package `@primeuix/themes`. The theme package holds the design presets such as Aura.

```bash
npm install primeng @primeuix/themes
```

## 4: How do you register PrimeNG in a standalone Angular app?

Call `providePrimeNG` in the application config and pass a theme preset. The `preset` is a token set, and `Aura` is one of the built-in presets.

```ts
// app.config.ts
import { ApplicationConfig } from "@angular/core";
import { providePrimeNG } from "primeng/config";
import Aura from "@primeuix/themes/aura";

export const appConfig: ApplicationConfig = {
  providers: [
    providePrimeNG({
      theme: {
        preset: Aura,
      },
    }),
  ],
};
```

## 5: Why does PrimeNG use subpath imports like primeng/button?

Each component has its own entry point, for example `primeng/button`, `primeng/table` and `primeng/select`. You import only the components you use, and the bundler can drop the rest. A standalone component imports the entry points it needs in its `imports` array.

## 6: How do you add a button with a label and an icon?

Use the `p-button` component with the `label` and `icon` inputs. The icon uses PrimeIcons class names, such as `pi pi-check`.

```ts
import { Component } from "@angular/core";
import { Button } from "primeng/button";

@Component({
  selector: "app-save",
  imports: [Button],
  template: `<p-button label="Save" icon="pi pi-check" />`,
})
export class SaveComponent {}
```

## 7: What styling options does p-button offer?

The `p-button` component has boolean inputs for common looks. These include `outlined`, `text`, `raised`, `rounded`, `plain` and `link`. It also has `size`, `severity`, `variant`, `fluid` and `iconOnly`.

```html
<p-button label="Delete" severity="danger" [outlined]="true" />
<p-button label="Cancel" [text]="true" />
<p-button icon="pi pi-search" [rounded]="true" [iconOnly]="true" />
```

## 8: How do you show a loading spinner on a button?

Bind a boolean to the `loading` input of `p-button`. While it is true, the button shows a spinner and the `loadingIcon` input can change the icon.

```ts
import { Component, signal } from "@angular/core";
import { Button } from "primeng/button";

@Component({
  selector: "app-submit",
  imports: [Button],
  template: `<p-button
    label="Submit"
    [loading]="saving()"
    (onClick)="submit()"
  />`,
})
export class SubmitComponent {
  saving = signal(false);

  submit() {
    this.saving.set(true);
    // call the API, then set saving back to false
  }
}
```

## 9: What is the severity input on p-button for?

The `severity` input sets the color role of the button. Values such as `success`, `info`, `warn` and `danger` map to the semantic colors in the theme. Use it to signal intent, for example `danger` for a delete action.

## 10: How do you use PrimeIcons in a PrimeNG template?

PrimeNG depends on `@primeicons/angular`, and the icon font uses the `pi` class prefix. Put a class such as `pi pi-user` on an element, or use the `icon` input of a component that accepts one. Icon names follow the PrimeIcons catalog.

## 11: How do you add a dropdown with p-select?

Use `p-select` with an `options` array. Set `optionLabel` to the property that shows as text, and `optionValue` to the property that is stored as the value. Bind the value with `ngModel` or a form control.

```ts
import { Component } from "@angular/core";
import { FormsModule } from "@angular/forms";
import { Select } from "primeng/select";

interface City {
  name: string;
  code: string;
}

@Component({
  selector: "app-city",
  imports: [FormsModule, Select],
  template: `
    <p-select
      [options]="cities"
      [(ngModel)]="selected"
      optionLabel="name"
      optionValue="code"
      placeholder="Pick a city"
    />
  `,
})
export class CityComponent {
  cities: City[] = [
    { name: "Tbilisi", code: "TBS" },
    { name: "Berlin", code: "BER" },
  ];
  selected: string | null = null;
}
```

## 12: How do you style a native input with PrimeNG?

Add the `pInputText` attribute to a native `<input>` element. The directive applies the PrimeNG input styles and works with `ngModel` and reactive forms.

```html
<input pInputText [(ngModel)]="name" placeholder="Your name" />
```

## 13: What are p-iconfield and p-inputicon used for?

`p-iconfield` wraps an input and places an icon inside it. `p-inputicon` holds the icon itself. Together they add a search icon or a clear icon inside the text field.

```html
<p-iconfield>
  <p-inputicon class="pi pi-search" />
  <input pInputText placeholder="Search" />
</p-iconfield>
```

## 14: How do you open and close a p-dialog?

Bind a boolean to the `visible` model of `p-dialog` with two-way binding. Setting the boolean to true opens the dialog, and the close button sets it back to false.

```ts
import { Component, signal } from "@angular/core";
import { Button } from "primeng/button";
import { Dialog } from "primeng/dialog";

@Component({
  selector: "app-edit",
  imports: [Button, Dialog],
  template: `
    <p-button label="Edit" (onClick)="visible.set(true)" />
    <p-dialog header="Edit profile" [modal]="true" [(visible)]="visible">
      <p>Dialog body</p>
    </p-dialog>
  `,
})
export class EditComponent {
  visible = signal(false);
}
```

## 15: How do you show a toast notification?

Place `<p-toast />` once in your root or page template. Inject `MessageService` and call `add` with a severity, a summary and a detail text.

```ts
import { Component, inject } from "@angular/core";
import { MessageService } from "primeng/api";
import { Toast } from "primeng/toast";
import { Button } from "primeng/button";

@Component({
  selector: "app-notify",
  imports: [Toast, Button],
  providers: [MessageService],
  template: `
    <p-toast />
    <p-button label="Notify" (onClick)="notify()" />
  `,
})
export class NotifyComponent {
  private messages = inject(MessageService);

  notify() {
    this.messages.add({
      severity: "success",
      summary: "Saved",
      detail: "Your changes are stored.",
    });
  }
}
```

## 16: Which input sets the rows of a p-table?

The `value` input of `p-table` takes the array of rows. Its TypeScript property is `valueInput`, and the public name in templates is `value`. Pass a plain array or a signal-derived array.

```html
<p-table [value]="products">
  <ng-template #header>
    <tr>
      <th>Name</th>
      <th>Price</th>
    </tr>
  </ng-template>
  <ng-template #body let-product>
    <tr>
      <td>{{ product.name }}</td>
      <td>{{ product.price }}</td>
    </tr>
  </ng-template>
</p-table>
```

## 17: How do you add pagination to a p-table?

Set `[paginator]="true"` and a page size with `[rows]`. The `rows` value is a model, so you can bind it two ways. `rowsPerPageOptions` adds a dropdown to change the page size.

```html
<p-table
  [value]="products"
  [paginator]="true"
  [rows]="10"
  [rowsPerPageOptions]="[10, 25, 50]"
>
  <!-- header and body templates -->
</p-table>
```

## 18: Which template slots can a p-table use?

You can place `<ng-template>` blocks with template reference names such as `#caption`, `#header`, `#body`, `#footer` and `#emptymessage`. Each block gets the row data with a `let-` variable on `#body`. Table also has slots for frozen rows, row groups and the paginator.

## 19: How do you make a column sortable in p-table?

Add the `pSortableColumn` directive to each header cell and give it the field name. Add `<p-sort-icon>` inside the cell to show the sort arrow.

```html
<th pSortableColumn="name">Name <p-sort-icon field="name" /></th>
```

## 20: How do you let users select rows in a p-table?

Set `selectionMode` to `multiple` or `single`, and bind the `selection` model. Add `pSelectableRow` to each body row so it responds to clicks.

```html
<p-table
  [value]="products"
  selectionMode="multiple"
  [(selection)]="picked"
  dataKey="id"
>
  <ng-template #body let-product>
    <tr [pSelectableRow]="product">
      <td><p-table-checkbox [value]="product" /></td>
      <td>{{ product.name }}</td>
    </tr>
  </ng-template>
</p-table>
```

## 21: What is the dataKey input on p-table for?

`dataKey` names the unique field of each row, such as `id`. PrimeNG uses it to track selection, expanded rows and editing state when the array is replaced by a new one.

## 22: How do you show a message when the table has no rows?

Add an `#emptymessage` template to `p-table`. It renders when the `value` array is empty or when filtering removes every row.

```html
<ng-template #emptymessage>
  <tr>
    <td colspan="3">No products found.</td>
  </tr>
</ng-template>
```

## 23: What does ripple do in providePrimeNG?

The `ripple` option turns on the Material-style click ripple on supported components. It is a boolean in the configuration object. The default is off, so you set `ripple: true` to enable it globally.

```ts
providePrimeNG({ ripple: true, theme: { preset: Aura } });
```

## 24: What does the inputVariant option change?

The `inputVariant` option sets the default look of form fields. Its values are `outlined` and `filled`. A field can still override it with its own `variant` input.

## 25: What is the unstyled option in PrimeNG?

The `unstyled` option turns off PrimeNG's built-in theme, so components render with no visual styles. You then style them yourself, usually with pass-through attributes. You can set it globally in `providePrimeNG` or on a single component.

## 26: Which built-in presets does @primeuix/themes ship?

The package ships four presets: Aura, Lara, Material and Nora. Each one covers about 91 components with a full set of design tokens.

## 27: How do you import a preset such as Lara?

Import the preset from its subpath in `@primeuix/themes`. The subpath matches the preset name in lowercase.

```ts
import Lara from "@primeuix/themes/lara";

providePrimeNG({ theme: { preset: Lara } });
```

## 28: What is a design token in PrimeNG?

A design token is a named value such as a color, a radius or a spacing step. A preset is a tree of these tokens, and PrimeNG turns them into CSS variables at runtime. Changing a token changes every component that uses it.

## 29: How do you use a CSS variable that PrimeNG generated?

PrimeNG writes CSS custom properties to the document, and you can read them in your own styles with `var()`. This lets your app match the theme without copying values.

```css
.promo-card {
  border-radius: var(--p-card-border-radius);
}
```

## 30: Which component shows a card layout?

Use `p-card` for a card with an optional header, body and footer. It is a plain container, so you place your content inside it.

```html
<p-card header="Account">
  <p>Your plan renews on the first day of each month.</p>
</p-card>
```

## 31: How do you show a status label with p-tag?

Use `p-tag` with a `value` input for the text, and `severity` for the color. Tags are small labels for states such as "Active" or "Overdue".

```html
<p-tag value="Active" severity="success" />
<p-tag value="Overdue" severity="danger" />
```

## 32: What does p-badge display?

`p-badge` is a small counter or dot. Put it next to a label or an icon to show a count such as unread messages. Its `value` input holds the text shown in the badge.

## 33: How do you show a user avatar?

Use `p-avatar` with a `label` for initials, an `icon` or an `image` input. A `p-avatar-group` shows several avatars in a stack.

```html
<p-avatar label="DM" shape="circle" />
```

## 34: How do you create a checkbox with PrimeNG?

Use `p-checkbox` with `[(ngModel)]` or a form control. Set `binary` when the checkbox holds a single boolean.

```html
<p-checkbox [(ngModel)]="accepted" [binary]="true" inputId="terms" />
<label for="terms">I accept the terms</label>
```

## 35: How do you build a group of radio buttons?

Put one `p-radiobutton` per option, give each a `value`, and bind all of them to the same model with `ngModel`. Pair each with a label that has the same `inputId`.

```html
@for (opt of plans; track opt.value) {
<p-radiobutton [inputId]="opt.value" [value]="opt.value" [(ngModel)]="plan" />
<label [for]="opt.value">{{ opt.label }}</label>
}
```

## 36: How do you add a numeric input?

Use `p-inputnumber` and bind it with `ngModel`. It supports `min`, `max`, `showButtons` and formatting options such as `mode`, `currency` and `locale`. It handles the number type, so you do not parse the text yourself.

```html
<p-inputnumber
  [(ngModel)]="quantity"
  [min]="1"
  [max]="99"
  [showButtons]="true"
/>
```

## 37: How do you create a password field with a strength meter?

Use `p-password`. Set `[feedback]="true"` to show the strength meter, and `toggleMask` to add an eye button that shows the text.

```html
<p-password [(ngModel)]="password" [toggleMask]="true" [feedback]="true" />
```

## 38: How do you pick a date with p-datepicker?

Use `p-datepicker` with `ngModel` or a form control. Set `dateFormat` for the display format, and `showIcon` to add a calendar button. The model value is a `Date`.

```html
<p-datepicker [(ngModel)]="start" dateFormat="yy-mm-dd" [showIcon]="true" />
```

## 39: How do you let the user choose several items from a list?

Use `p-multiselect` with `options`, `optionLabel` and a model array. Set `filter` to add a search box, and `display` to control how chips show.

```html
<p-multiselect
  [options]="tags"
  [(ngModel)]="picked"
  optionLabel="name"
  [filter]="true"
  placeholder="Pick tags"
/>
```

## 40: How do you show a slider?

Use `p-slider` with a number or an array model. Set `min`, `max` and `step`. A two-value array makes a range slider.

```html
<p-slider [(ngModel)]="volume" [min]="0" [max]="100" />
```

## 41: What does p-progressbar show?

It shows progress as a bar. Bind a `value` from 0 to 100. Use it for uploads and long tasks where you know the percent done.

```html
<p-progressbar [value]="progress()" />
```

## 42: How do you show a confirmation before a delete?

Use `p-confirmdialog` once in the page, and inject `ConfirmationService`. Call `confirm` with a message and the `accept` and `reject` callbacks.

```ts
import { Component, inject } from "@angular/core";
import { ConfirmationService } from "primeng/api";
import { ConfirmDialog } from "primeng/confirmdialog";

@Component({
  selector: "app-delete",
  imports: [ConfirmDialog],
  providers: [ConfirmationService],
  template: `<p-confirmdialog />`,
})
export class DeleteComponent {
  private confirm = inject(ConfirmationService);

  askDelete() {
    this.confirm.confirm({
      message: "Delete this item?",
      accept: () => {
        /* delete */
      },
      reject: () => {
        /* keep */
      },
    });
  }
}
```

## 43: What does the pTooltip directive do?

`pTooltip` attaches a tooltip to any element. Set the text as the directive value, and use `tooltipPosition` for the side. It is a directive, so you add it to a button or an icon.

```html
<p-button icon="pi pi-trash" pTooltip="Delete" tooltipPosition="top" />
```

## 44: What is p-divider for?

`p-divider` draws a line between sections. It can be horizontal or vertical, and it can carry a label in the middle.

```html
<p-divider align="left">Options</p-divider>
```

## 45: How do you show a message box?

Use `p-message` with a `severity` input. It is an inline notice, unlike a toast, which pops up and goes away.

```html
<p-message severity="warn">Your trial ends in three days.</p-message>
```

## 46: What is p-skeleton used for?

It shows a placeholder shape while content loads. Use it in place of text, images or cards until the data arrives. It helps the layout keep its size during loading.

## 47: How do you upload files with p-fileupload?

Use `p-fileupload` with a `url` for the server endpoint, or with `customUpload` and a handler you write. It shows a file list and a button to choose files.

```html
<p-fileupload
  mode="basic"
  [auto]="true"
  url="/api/upload"
  chooseLabel="Choose"
/>
```

## 48: What does the p-accordion component do?

It groups content in collapsible panels. Each panel has a header, and the user opens one or more at a time. Use it for long forms or FAQs.

```html
<p-accordion [value]="'0'">
  <p-accordion-panel value="0">
    <p-accordion-header>Shipping</p-accordion-header>
    <p-accordion-content>Ships in two days.</p-accordion-content>
  </p-accordion-panel>
</p-accordion>
```

## 49: How do you get the list of components that PrimeNG exports?

Each component has its own entry point in the package. The `exports` map in `primeng/package.json` lists them, for example `primeng/select` and `primeng/table`. Look there, or check the PrimeNG docs site, before you import a name.

## 50: What is the difference between a toast and a message in PrimeNG?

A `p-message` sits in the page layout as a fixed notice. A toast from `p-toast` floats over the page, is added by `MessageService` from code, and disappears after a set time. Use a message for a state that stays visible, and a toast for an event that just happened.

# Moderate Questions (51-100)

## 51: How do you bind a reactive form control to p-select?

Create a `FormControl` and pass it with `[formControl]`, or use `formControlName` inside a `FormGroup`. PrimeNG components implement `ControlValueAccessor`, so they behave like native inputs in Angular forms. Import `ReactiveFormsModule` in the component.

```ts
import { Component } from "@angular/core";
import { FormControl, ReactiveFormsModule, Validators } from "@angular/forms";
import { Select } from "primeng/select";

@Component({
  selector: "app-role",
  imports: [ReactiveFormsModule, Select],
  template: `<p-select
    [formControl]="role"
    [options]="roles"
    placeholder="Role"
  />`,
})
export class RoleComponent {
  roles = ["Admin", "Editor", "Viewer"];
  role = new FormControl<string | null>(null, Validators.required);
}
```

## 52: How do you show a validation error on a PrimeNG input?

Most PrimeNG form fields accept an `invalid` input. Bind it to the control's state so the field shows the error border. Put the error message next to the field in your own template.

```html
<input
  pInputText
  [formControl]="email"
  [invalid]="email.invalid && email.touched"
/>
```

## 53: How do you make a server-side paginated table with lazy?

Set `[lazy]="true"` on `p-table`, and handle the `onLazyLoad` output. The event carries the page offset and the sort and filter state. Fetch only the page you need, and set `totalRecords` to the full count.

```html
<p-table
  [value]="rows()"
  [lazy]="true"
  [paginator]="true"
  [rows]="20"
  [totalRecords]="total()"
  (onLazyLoad)="load($event)"
>
  <!-- templates -->
</p-table>
```

```ts
import { Component, signal } from "@angular/core";
import { TableLazyLoadEvent } from "primeng/table";

export class UsersComponent {
  rows = signal<unknown[]>([]);
  total = signal(0);

  load(event: TableLazyLoadEvent) {
    const first = event.first ?? 0;
    const rows = event.rows ?? 20;
    // request rows from first to first + rows on the server, then update rows and total
  }
}
```

## 54: How do you filter all columns at once in p-table?

Set `globalFilterFields` to the list of fields to search. Then read the table from a template reference and call `filterGlobal` with the search text and a match mode such as `contains`.

```html
<input
  pInputText
  (input)="table.filterGlobal($any($event.target).value, 'contains')"
/>
<p-table #table [value]="products" [globalFilterFields]="['name', 'category']">
  <!-- templates -->
</p-table>
```

## 55: How do you add a filter to one column?

Add a `p-column-filter` inside a header cell and set its `field`. The filter then filters just that column.

```html
<th>Price <p-column-filter field="price" type="numeric" /></th>
```

## 56: What is the difference between single and multiple sorting in p-table?

Single sort orders by one column at a time. Set `sortMode` to `multiple` to let the user hold a key and sort by several columns. The `multiSortMetaInput` and `sortFieldInput` inputs let you set the initial sort from your code.

## 57: How do you run code after the user changes the page?

Listen to the `onPage` output. It fires when the page or the page size changes, and the event gives the new `first` and `rows` values. Use it to save the page in the URL or to load more data.

```html
<p-table
  [value]="rows"
  [paginator]="true"
  [rows]="10"
  (onPage)="savePage($event)"
/>
```

## 58: How do you add an expandable row to a p-table?

Add a `pRowToggler` button in a body row and an `#expandedrow` template. Set `dataKey` on the table so PrimeNG can track which rows are open.

```html
<p-table [value]="orders" dataKey="id">
  <ng-template #body let-order let-expanded="expanded">
    <tr>
      <td>
        <button
          type="button"
          pButton
          [pRowToggler]="order"
          [icon]="expanded ? 'pi pi-chevron-down' : 'pi pi-chevron-right'"
        ></button>
      </td>
      <td>{{ order.id }}</td>
    </tr>
  </ng-template>
  <ng-template #expandedrow let-order>
    <tr>
      <td colspan="2">{{ order.items.length }} items</td>
    </tr>
  </ng-template>
</p-table>
```

## 59: How do you make a table scroll with a fixed header?

Set `scrollable` to true and give `scrollHeight` a height such as `400px`. The header stays in place while the body scrolls.

```html
<p-table [value]="products" [scrollable]="true" scrollHeight="400px" />
```

## 60: How do you keep some columns fixed while the rest scroll?

Add `pFrozenColumn` to the cells you want fixed, and combine it with `scrollable`. Frozen columns stay on the left edge during horizontal scroll. Set `frozenWidth` if the frozen area has a fixed width.

## 61: How do you let users resize and reorder columns?

Set `resizableColumns` and `reorderableColumns` on the table. Add `pResizableColumn` to the header cells you want to resize, and `pReorderableColumn` to the cells you want to drag. Listen to `onColResize` or `onColReorder` to save the new layout.

```html
<p-table
  [value]="products"
  [resizableColumns]="true"
  [reorderableColumns]="true"
  (onColReorder)="saveLayout()"
>
  <!-- header cells with pResizableColumn and pReorderableColumn -->
</p-table>
```

## 62: How do you edit one cell at a time in p-table?

Set `editMode` to `cell`. Wrap the cell content in a `p-cellEditor` with an `#input` template and a display template, and add `pEditableColumn` to the cell. Listen to `onEditComplete` to save the change.

```html
<p-table [value]="products" editMode="cell" (onEditComplete)="save($event)">
  <ng-template #body let-product>
    <tr>
      <td pEditableColumn>
        <p-cell-editor>
          <ng-template #input>
            <input pInputText [(ngModel)]="product.price" />
          </ng-template>
          <ng-template #output>{{ product.price }}</ng-template>
        </p-cell-editor>
      </td>
    </tr>
  </ng-template>
</p-table>
```

## 63: How do you edit a whole row at once?

Set `editMode` to `row`. Put `pInitEditableRow` on the edit button, and `pSaveEditableRow` and `pCancelEditableRow` on the save and cancel buttons. Each row switches to editing controls while it is in edit state.

## 64: When should you use virtual scrolling in p-table?

Use `virtualScroll` when the table has thousands of rows. Set `virtualScrollItemSize` to the height of one row in pixels, and set a `scrollHeight` so the viewport is fixed. Only the visible rows are rendered, so the DOM stays small.

```html
<p-table
  [value]="bigList"
  [virtualScroll]="true"
  [virtualScrollItemSize]="46"
  scrollHeight="500px"
/>
```

## 65: How do you save table state across page reloads?

Set `stateKey` to a unique name for the table, and optionally `stateStorage` set to `session` or `local`. PrimeNG then stores the page, sort, filter and selection. The `onStateSave` and `onStateRestore` outputs let you hook into the process.

```html
<p-table [value]="products" stateKey="products-table" stateStorage="local" />
```

## 66: How do you add a context menu to table rows?

Set `contextMenu` to true on the table, and add `pContextMenuRow` to each row with the row data. Put a `p-contextmenu` in the page and bind its `model`. Handle the `onContextMenuSelect` output to act on the chosen row.

```html
<p-table
  [value]="products"
  [contextMenu]="true"
  [(contextMenuSelection)]="selectedRow"
  dataKey="id"
>
  <!-- rows with [pContextMenuRow]="product" -->
</p-table>
<p-contextmenu [model]="items" />
```

## 67: How do you group rows in p-table by a field?

Set `rowGroupMode` to `subheader` and `groupRowsBy` to the field name. The table must be sorted by that field, so set `sortField` to the same field. Use a `#groupheader` template to show the group title.

## 68: How do you export table data to CSV?

Set `exportFilename` for the download name and call the table's export method from a button. Use `csvSeparator` to change the delimiter. The export uses the table's current data after filtering.

```html
<p-table #table [value]="products" exportFilename="products" csvSeparator=";" />
<p-button label="Export" (onClick)="table.exportCSV()" />
```

## 69: What does filterMatchModeOptions in providePrimeNG do?

It sets the list of match modes that filters can use, such as `contains`, `equals` and `startsWith`. It is a global setting in `PrimeNGConfigType`. Use it to limit the modes users see, or to add a custom mode.

## 70: How do you make a dialog open in the body instead of inside its parent?

Set `appendTo` on `p-dialog` to `body`. This moves the dialog out of its host element, so parent CSS such as `overflow: hidden` or a transform does not clip it.

```html
<p-dialog header="Preview" [(visible)]="open" appendTo="body" />
```

## 71: How do you open a dialog from a service with DialogService?

Use `DialogService` from `primeng/dynamicdialog` to open a component by type. Pass the component, a header and a config object. The service returns a `DynamicDialogRef` that you can use to close the dialog and read its result.

```ts
import { Component, inject } from "@angular/core";
import { DialogService, DynamicDialogRef } from "primeng/dynamicdialog";
import { ProfileEditComponent } from "./profile-edit.component";

@Component({ selector: "app-open", template: `` })
export class OpenComponent {
  private dialogs = inject(DialogService);

  open() {
    const ref: DynamicDialogRef = this.dialogs.open(ProfileEditComponent, {
      header: "Edit profile",
      width: "40rem",
    });
    ref.onClose.subscribe((result) => console.log(result));
  }
}
```

## 72: When do you pick p-confirmpopup over p-confirmdialog?

Use `p-confirmdialog` for a modal question that blocks the page. Use `p-confirmpopup` for a small question that sits next to the button that triggered it. Both are driven by `ConfirmationService`.

## 73: How do you set the z-index for overlays?

Pass a `zIndex` object to `providePrimeNG` with the `modal`, `overlay`, `menu` and `tooltip` values. Use it when your app has its own fixed headers or drawers that would cover PrimeNG overlays.

```ts
providePrimeNG({
  zIndex: { modal: 1100, overlay: 1000, menu: 1000, tooltip: 1100 },
  theme: { preset: Aura },
});
```

## 74: How do you change where all overlays are attached?

Set `overlayAppendTo` in `providePrimeNG`. It is the default target for overlays such as selects, menus and date pickers. You can also override `appendTo` on one component.

## 75: How do you build a menu with p-menu?

Create a `MenuItem[]` array from `primeng/api` and pass it to `p-menu` with `[model]`. Each item has a `label`, an `icon` and an optional `command` function.

```ts
import { MenuItem } from 'primeng/api';

items: MenuItem[] = [
  { label: 'Rename', icon: 'pi pi-pencil', command: () => this.rename() },
  { label: 'Delete', icon: 'pi pi-trash', command: () => this.remove() }
];
```

## 76: How do you use a template-driven form with ngModel in PrimeNG?

Import `FormsModule` and bind each PrimeNG component with `[(ngModel)]`. PrimeNG inputs update the model on every change, just like native inputs. Use `name` on each field so the form can track it.

```ts
import { Component } from "@angular/core";
import { FormsModule } from "@angular/forms";
import { InputText } from "primeng/inputtext";

@Component({
  selector: "app-contact",
  imports: [FormsModule, InputText],
  template: `<input pInputText name="email" [(ngModel)]="email" />`,
})
export class ContactComponent {
  email = "";
}
```

## 77: How do you make form fields fill the full width of their container?

Set `fluid` on the field, or wrap the form in `p-fluid`. Fluid fields stretch to 100% of their parent, which is useful for mobile layouts and grid cells.

```html
<p-fluid>
  <input pInputText placeholder="Name" />
  <p-select [options]="roles" placeholder="Role" />
</p-fluid>
```

## 78: How do you add a floating label above an input?

Wrap the input and its `label` in `p-floatlabel`. The label sits inside the field when it is empty and moves up when the user types. Give the input an `id` that matches the label's `for`.

```html
<p-floatlabel variant="on">
  <input pInputText id="username" [(ngModel)]="username" />
  <label for="username">Username</label>
</p-floatlabel>
```

## 79: How do you attach text or a button to an input?

Use `p-inputgroup` with `p-inputgroup-addon` elements. The addon is a fixed piece of the input row, such as a currency sign or a button.

```html
<p-inputgroup>
  <p-inputgroup-addon>$</p-inputgroup-addon>
  <input pInputText [(ngModel)]="price" />
</p-inputgroup>
```

## 80: How do you show a currency with p-inputnumber?

Set `mode` to `currency` and `currency` to the ISO code, for example `USD`. The component formats the value and keeps a number in the model. Use `locale` for the number format.

```html
<p-inputnumber
  [(ngModel)]="total"
  mode="currency"
  currency="USD"
  locale="en-US"
/>
```

## 81: How do you use a PrimeNG component in a zoneless Angular app?

Use signals with `model()` or `signal()` for the values you bind, and use `input()` or `output()` in your own components. PrimeNG components use signal inputs internally, so they update without `zone.js`. Avoid mutating plain arrays that you pass to `p-table`, and assign a new array instead.

```ts
rows = signal<Product[]>([]);

add(p: Product) {
  this.rows.update(list => [...list, p]);
}
```

## 82: What is the difference between the styled and unstyled modes?

In styled mode, PrimeNG injects the theme CSS and the components look ready to use. In unstyled mode, the components render their structure and behavior with no visual theme, so you provide the styles. Use styled mode for quick builds and unstyled mode when the design system is custom.

## 83: How do you turn on unstyled mode for the whole app?

Set `unstyled: true` in `providePrimeNG`. Then the theme preset is not applied and components get no default styles. Add your own CSS, or use pass-through attributes to add classes.

```ts
providePrimeNG({ unstyled: true });
```

## 84: How do you turn off the theme for one component only?

Set `[unstyled]="true"` on that component. The rest of the app keeps the global theme. This works for button and input components that expose an `unstyled` input.

```html
<p-button label="Plain" [unstyled]="true" styleClass="my-button" />
```

## 85: What does the pt (pass-through) input do?

The `pt` input passes attributes, classes and styles to the internal parts of a component. Each part has a key, such as `root` or `label`. You use it to restyle a single section without changing the theme.

```html
<p-button
  label="Save"
  [pt]="{ root: { class: 'rounded-full px-6' }, label: { class: 'font-bold' } }"
/>
```

## 86: How do you set pass-through options for every component?

Pass a `pt` object to `providePrimeNG`. The keys are component names such as `dialog`, `table` or `button`, and the values follow the same shape as the component's `pt` input. Global pass-through applies before any per-component `pt`.

```ts
providePrimeNG({
  theme: { preset: Aura },
  pt: {
    button: { root: { class: "shadow-none" } },
  },
});
```

## 87: What does ptOptions control?

`ptOptions` sets how pass-through objects are merged. Its `mergeSections` option decides whether the global and local sections are combined per section. Its `mergeProps` option sets whether attributes such as `class` are merged or replaced. The default merges both.

```ts
providePrimeNG({
  ptOptions: { mergeSections: true, mergeProps: true },
});
```

## 88: How do you change the primary color of the theme?

Call `updatePrimaryPalette` from `@primeuix/themes` or `@primeuix/styled` with a palette object. The palette has keys from 50 to 950. It updates the primary color in every component that uses the primary token.

```ts
import { updatePrimaryPalette } from "@primeuix/styled";

updatePrimaryPalette({
  50: "#eef2ff",
  500: "#6366f1",
  600: "#4f46e5",
  950: "#1e1b4b",
});
```

## 89: How do you extend a preset without copying it?

Call `definePreset` with the base preset and an object of overrides. It returns a new preset that you pass to `usePreset` or to `providePrimeNG`. The base preset stays unchanged.

```ts
import { definePreset } from "@primeuix/themes";
import Aura from "@primeuix/themes/aura";

const BrandPreset = definePreset(Aura, {
  semantic: {
    primary: { 500: "{violet.500}", 600: "{violet.600}" },
  },
});
```

## 90: How do you override the style of one component through presets?

Add a `components` key in the `definePreset` overrides, and set the component's token. The token names match the component's section in the preset. This changes that component everywhere, not just one instance.

```ts
const BrandPreset = definePreset(Aura, {
  components: {
    button: {
      root: { borderRadius: "2rem" },
    },
  },
});
```

## 91: How do you turn on dark mode in PrimeNG?

PrimeNG uses the `darkModeSelector` theme option to decide when to use the dark tokens. The default is `system`, which follows the OS setting. Set the option to a CSS selector, such as `.app-dark`, to let your own toggle control it.

```ts
providePrimeNG({
  theme: {
    preset: Aura,
    options: { darkModeSelector: ".app-dark" },
  },
});
```

```ts
// toggle the class on the root element
document.documentElement.classList.toggle("app-dark");
```

## 92: What does the overlayOptions option in providePrimeNG set?

It is a global object of default overlay settings, typed as `OverlayOptions` from `primeng/api`. Overlay components such as selects, menus and dialogs read it when they open. Use it when you want one default for all overlays, and set the same option on a component when one overlay needs its own values.

## 93: How do you use the theme tokens in your own CSS?

Read the generated CSS variables with `var()`. PrimeNG uses the `--p-` prefix for tokens. Pick the variable from the browser's computed styles, or from the token list in the preset.

```css
.hero {
  color: var(--p-primary-color);
}
```

## 94: How do you change the font size or spacing for one component?

Use the component's token overrides in a preset, or pass a class through `pt`. For a single instance, pass a class with `styleClass`. Prefer tokens when you want the change to work in both light and dark mode.

## 95: How do you show the content of a dialog in a scrollable area?

Set `[contentStyle]` on `p-dialog` with a `max-height` and `overflow: auto`. Or use `contentStyleClass` to attach a class with those rules. The header and the footer stay in place.

```html
<p-dialog
  header="Terms"
  [(visible)]="open"
  [contentStyle]="{ 'max-height': '60vh', overflow: 'auto' }"
/>
```

## 96: How do you change the paginator labels for another language?

Set the `translation` object in `providePrimeNG`. It holds labels such as `dayNames`, `monthNames` and `emptyMessage`. Set `filterLocale` on components that filter text.

```ts
providePrimeNG({
  translation: {
    dayNames: [
      "Sunday",
      "Monday",
      "Tuesday",
      "Wednesday",
      "Thursday",
      "Friday",
      "Saturday",
    ],
  },
});
```

## 97: Which icon font does PrimeNG use by default?

PrimeNG uses PrimeIcons. The package `@primeicons/angular` supplies the icon components, and the CSS classes start with `pi`. Use `pi pi-user` on a plain element to show an icon.

## 98: How do you add a toast in a specific corner?

Set `position` on `p-toast`. The value is one of the corner or edge names such as `top-right` or `bottom-center`. Set `life` on the message to control how long it shows.

```html
<p-toast position="bottom-right" />
```

## 99: How do you change the ripple effect on a single button?

Turn on `ripple` globally in `providePrimeNG`, and components that support ripple will animate on click. The ripple is not a per-component input in the config, so use a global switch to change it for the whole app.

## 100: What is the styleclass directive used for?

The `styleClass` directive from `primeng/styleclass` toggles CSS classes on another element when the user clicks a trigger. It is useful for small show and hide behaviors, such as a sidebar that opens from a button, without writing your own handler.

# Advanced Questions (101-150)

## 101: How does PrimeNG generate its theme CSS at runtime?

The `@primeuix/styled` runtime reads a preset, resolves the `{token.path}` references, and writes CSS custom properties. It then injects the component styles from `@primeuix/styles` into the document. The result is one set of variables that every component reads.

## 102: What does the dt() function do in a preset?

`dt()` is the design token reference helper used in component styles. It resolves a token path such as `dt('button.border.radius')` against the active preset. It lets component CSS stay in sync with the preset, so a token override reaches every component that uses it.

## 103: What is a CSS layer and why does PrimeNG use one?

A CSS layer, from `@layer`, groups rules into a named priority band. Rules in a later layer win over earlier layers, no matter how specific their selectors are. PrimeNG can put its styles in a named layer, so your own unlayered or later-layer CSS overrides it without `!important`.

## 104: How do you configure the PrimeNG CSS layer?

Pass a `cssLayer` object under the theme `options`. Give it a `name` for the layer and an `order` string that lists the layer order. Then declare the same order in your global stylesheet before any other rules.

```ts
providePrimeNG({
  theme: {
    preset: Aura,
    options: {
      cssLayer: { name: "primeng", order: "theme, base, primeng" },
    },
  },
});
```

```css
/* styles.css */
@layer theme, base, primeng, utilities;
```

## 105: Why do the layer names have to match between the config and the CSS?

The browser decides which layer wins from the order you declare in CSS. If the config names a layer that is not declared, or declares it in a different order, PrimeNG's styles can fall above or below your own rules. Declare the layer order once at the top of the global stylesheet and keep the config in sync with it.

## 106: How does the preflight option relate to CSS resets?

The `preflight` option in `PrimeNGConfigType` controls whether PrimeNG includes its base reset styles. Turn it off if your app already has a reset, such as Tailwind's preflight. This avoids two resets fighting over margins and fonts.

## 107: How do you integrate PrimeNG with Tailwind CSS?

PrimeNG's core package has no Tailwind dependency. The integration point is the `tailwindcss-primeui` plugin published by PrimeTek on npm, so check its README for the classes it adds. Install it from npm and register it in the stylesheet with `@plugin` for Tailwind v4, or in `tailwind.config.js` for Tailwind v3.

```css
/* styles.css, Tailwind v4 */
@import "tailwindcss";
@plugin "tailwindcss-primeui";
```

```bash
npm install tailwindcss-primeui
```

## 108: How do you stop Tailwind utilities from losing to PrimeNG styles?

Put PrimeNG and Tailwind in separate CSS layers and order the layers so the utilities come last. Use the `cssLayer` option on the PrimeNG side, and declare the order in your stylesheet. Then a Tailwind utility like `rounded-full` wins over the component default.

## 109: What is the difference between the PrimeNG pt and Tailwind classes?

The `pt` input and `providePrimeNG({ pt })` place classes on named parts of a component, so you can target a button's label or a table's header. Tailwind classes are plain CSS utilities. You use both together: `pt` decides where the class goes, and Tailwind decides what it does.

## 110: Why do pass-through class names get merged or replaced?

The `mergeProps` option in `ptOptions` decides how two `class` values combine. When it merges, the global class and the local class both apply. When it replaces, the local value wins. Check this when a class seems to disappear.

## 111: What is the isolation feature, and when would you use it?

PrimeNG has an isolation module at `primeng/isolation` for running components inside a shadow root. It keeps PrimeNG styles and the host page's styles apart. Use `injectIsolation()` in an injection context to get the current isolation object, and retain a shadow root with it. The API is marked experimental in the typings.

## 112: How do you add a Content Security Policy nonce for PrimeNG styles?

Pass the nonce in the `csp` option of the theme configuration. PrimeNG then adds that nonce to the `<style>` tags it injects. Your server must send the same nonce in the policy header.

```ts
providePrimeNG({
  theme: {
    preset: Aura,
    csp: { nonce: myNonce },
  },
});
```

## 113: What is the difference between @primeng/themes and @primeuix/themes?

`@primeng/themes` was the old theme package for PrimeNG. Its npm page now says it is no longer maintained and points to `@primeuix/themes`. New code should import presets from `@primeuix/themes`. The `@primeng/themes` package on npm is at version 21.0.4, so it is not a copy of the current presets.

## 114: What should you check when you upgrade from PrimeNG 21 to 22?

Check the Angular version first, since PrimeNG 22.1.6 peers on Angular 22. Replace imports from `@primeng/themes` with `@primeuix/themes`. Search the code for every API that the PrimeNG migration guide lists as removed or deprecated. Then run the tests and visually check the theme, since sizing and spacing tokens can change.

## 115: What are the main changes when moving from PrimeNG 19 to 20?

The v20 migration guide is at primeng.org/migration/v20. The v19 theme setup used `@primeng/themes` and `providePrimeNG` with a `theme` object. Check the v20 guide for component input renames and removed legacy APIs, and run a build to find each breaking change.

## 116: How would you handle a PrimeNG API that a migration guide marks as deprecated?

Find every usage with a text search for the old name, and replace it with the new input or template slot. Do this one component at a time and run the tests after each group. Keep a short list of replacements so the team knows what changed.

## 117: How do you test a component that uses p-table in a unit test?

Import the component under test and any PrimeNG modules it uses. Provide `providePrimeNG` with the preset, or a mock, so the test runs the same config as the app. Then query the rendered rows in the DOM and check the text, and set `value` through the component's own state.

```ts
TestBed.configureTestingModule({
  imports: [ProductsComponent],
  providers: [providePrimeNG({ theme: { preset: Aura } })],
});
```

## 118: How do you test a p-dialog that opens from a button?

Set the `visible` model to true in the test, or click the trigger button. Then query the dialog content from `document.body`, since the dialog may use `appendTo="body"`. Close it by setting `visible` to false and check the output that you expect.

## 119: How do you keep bundle size small with PrimeNG?

Import each component from its own subpath entry, such as `primeng/table`, not from the root. Avoid importing the whole icon set. Use the production build and check the output with a bundle analyzer. Remove unused components from your standalone `imports` arrays.

## 120: How do you make a page with many PrimeNG components render faster?

Use `virtualScroll` for long tables, and use `lazy` loading so the server returns one page at a time. Avoid creating new option arrays in templates, since the change detection checks them each time. Use `OnPush` components and signals for state.

## 121: What accessibility inputs do PrimeNG components have?

Many components accept `ariaLabel` and `ariaLabelledBy`. The `p-button` component takes `ariaLabel`, and `p-select` takes `ariaLabelledBy` and `ariaFilterLabel`. Use them for icon-only controls, and set `inputId` on fields so the matching `label` works.

```html
<p-button icon="pi pi-trash" [iconOnly]="true" ariaLabel="Delete row" />
```

## 122: How does ariaFilterLabel on p-select help screen reader users?

It sets the accessible name of the search box inside the dropdown. A screen reader reads it when the user focuses the filter field. Without it, the field has no clear name.

## 123: How do you support right-to-left layouts?

Set the `rtl` input on `p-dialog` for dialogs, and set the layout direction on the page with `dir="rtl"`. Then check the table, paginator and menus visually, since their icons and alignment depend on direction.

## 124: What is the license option in providePrimeNG?

The `license` option takes the license key string for the PrimeUI commercial or community license. The package verifies the key offline and does not send telemetry. If the key is missing or expired, PrimeNG can show a license notice, so set it before you ship.

```ts
providePrimeNG({
  license: environment.primeNgLicense,
  theme: { preset: Aura },
});
```

## 125: Where do you keep the PrimeNG license key?

Store it in an environment variable or a secret manager, and load it at build or start time. Do not commit it to the repository. The license package is `@primeui/license-manager`, and it is a dependency of `primeng`.

## 126: Is PrimeNG free to use in a commercial product?

It depends on the PrimeUI license. The Community License is free for organizations under $1,000,000 annual gross revenue, fewer than 5 developers, fewer than 10 employees and under $3,000,000 in outside funding. Other organizations need a paid Commercial License, which is per developer. Check the current terms at primeui.dev/licenses before you decide.

## 127: Is PrimeNG still open source under MIT?

The `primeng` 22.1.6 package does not use the MIT license. Its LICENSE.md refers to the PrimeUI License, and it says a valid license key is required. The PrimeNG community page says that older releases were MIT and that only the `-lts` builds need a paid key. Read the license file of the exact version you install.

## 128: What is a PrimeNG LTS release?

LTS releases are older major versions that PrimeTek supports for longer, and the LTS builds use a `-lts` version suffix. The community page says those versions need a paid key, and that a key is tied to one major version. Compare the LTS terms with the current PrimeUI license before you pick a version.

## 129: How long is PrimeNG supported after a new Angular release?

PrimeNG follows Angular's major version, so each new Angular major has a matching PrimeNG major. The peer dependencies in the package show the Angular range, which for 22.1.6 is `^22.1.0`. Plan an upgrade when Angular ships a new major, because a PrimeNG major can lag by weeks.

## 130: How would you choose between PrimeNG and Angular Material for a new admin app?

PrimeNG has a wider set of data components, including a rich `p-table` with editing, column resizing, frozen columns and virtual scrolling. It also offers several presets, so the look can change without rewriting components. Angular Material follows Material Design closely and is maintained by the Angular team. Pick PrimeNG for dense enterprise screens, and confirm the license fits your company.

## 131: What is the trade-off between using a built-in preset and building a custom theme?

A built-in preset gives a working look in minutes and keeps the tokens consistent. A custom theme with `definePreset` costs more time to design, but it matches your brand exactly. Start from Aura or Lara and extend it, rather than writing every token from scratch.

## 132: How would you design a reusable data grid wrapper around p-table?

Create a standalone component with `input()` for `value`, `columns` and `rows`, and an `output()` for paging and selection. Keep `p-table` in the wrapper's template, and expose the templates the parent needs with `contentChild`. Use the wrapper's inputs to set `lazy` and `dataKey`, so every screen behaves the same way.

## 133: How would you add server-side sorting and filtering to a table?

Set `lazy` and handle `onLazyLoad`. The event gives you the sort and filter state, so you can build the server query from it. Build a query from those values, send it to the server, and return the page with the total count. Keep the `totalRecords` value in sync, so the paginator is correct.

## 134: A p-table shows the wrong row after the data refreshes. What is the likely cause?

The table probably has no `dataKey`, so PrimeNG matches rows by position. When the array is replaced, selection and expansion state can point to the wrong item. Set `dataKey` to a unique field such as `id`, and check that the ids are stable across refreshes.

## 135: A p-select does not show the selected label after you load data. Why?

The model value probably does not match the `optionValue` of any option. This happens when the data loads after the model is set, or when the types differ, for example a number and a string. Make sure the model and the option values have the same type, and set the model after the options arrive.

## 136: A dialog shows behind other content. How do you fix it?

Check the z-index first. Set `zIndex.modal` in `providePrimeNG`, and make it higher than your own fixed headers. Also check whether a parent element has `transform` or `overflow: hidden`, and use `appendTo="body"` to move the dialog out of it.

## 137: A toast does not appear. What do you check?

Check that `<p-toast />` is in the template of a component that stays on screen. Check that `MessageService` is provided at the right level, because a service provided in a child component is a different instance from one provided at the root. Then check the severity and that `summary` or `detail` are set.

## 138: The PrimeNG styles look wrong after you add Tailwind. What is the likely cause?

The two style sets probably compete without layers. Check that the Tailwind preflight is not resetting styles that PrimeNG expects, and that the `cssLayer` order is declared at the top of the stylesheet. Use the browser's computed styles to see which rule wins.

## 139: A pass-through class does not apply. How do you debug it?

Check the key path first, for example `root` or `label`, because a wrong key is ignored without an error. Then check `ptOptions` for `mergeProps`. Finally, inspect the element in the browser to see whether the class is on the element you expect.

## 140: Why does providePrimeNG need to run only once?

It registers the root configuration, including the theme, the translation and the global pass-through. Calling it in a feature route or a child component creates a second configuration that can override the first. Put it once in `app.config.ts` or the root `bootstrapApplication` providers.

## 141: What happens if the @primeuix/themes version does not match primeng?

The preset token names can differ between versions, so some component styles may be missing or misaligned. Install the theme package version that the PrimeNG docs list for your release. Use the same major for both packages.

## 142: How would you migrate from p-dropdown to p-select?

Older PrimeNG versions had `p-dropdown`, and newer ones use `p-select`. Rename the element to `p-select`, then check each input and output against the migration guide and the typings. Run the form tests after the change.

## 143: How would you handle ngModel in a new zoneless app with PrimeNG?

Keep `ngModel` for simple forms, and make sure the bound object changes by reference when you update it. For new screens, prefer reactive forms with `FormControl` and signals for local state. Test each form in the zoneless setup, because change detection now runs only when signals or events fire.

## 144: How do you use PrimeNG with server-side rendering?

Render the page with Angular SSR, and check that the theme styles are present in the server HTML. Keep browser-only code, such as `document` or `window`, out of the first render. Check the PrimeNG docs for the current SSR notes before you ship, since the behavior depends on the version.

## 145: Which browser APIs do PrimeNG overlays need?

Overlays use the DOM to position panels and listen for scroll and resize. Run them only in a browser context in SSR. Use `isPlatformBrowser` from `@angular/common` to guard any manual call you make to an overlay API.

## 146: How do you handle a very large dataset that cannot fit in memory?

Use lazy loading with server paging, so the client only holds one page. Add `virtualScroll` when the user must scroll a long page of rows. Combine both with `stateKey` only when the saved state is small.

## 147: How would you test that the theme switches between light and dark mode?

Toggle the class or attribute that your `darkModeSelector` expects, then check a computed color on a PrimeNG component. Compare the value with the expected dark token. Run this in a browser test, since jsdom does not compute the full cascade.

## 148: What should you check before you upgrade the theme tokens in production?

Compare screenshots of the main screens before and after the upgrade. Check dialogs, tables, forms and menus in both light and dark mode. Watch for sizing changes, since the newer presets use different base sizes.

## 149: How would you plan a PrimeNG upgrade for a large Angular app?

First, confirm the PrimeNG major matches your Angular major. Read the migration guide for every version between your current and target release. Upgrade `primeng` and `@primeuix/themes` in one branch, fix the build errors, then run the test suite and a visual review. Ship behind a release check if your team can.

## 150: What questions should you ask about PrimeNG licensing before you adopt it?

Ask whether your company fits the Community License limits, and whether you need one paid seat per developer. Ask who holds the license key and how it is rotated. Check the terms for the exact version you use, because older versions and the LTS builds differ. Confirm the answers with PrimeTek or your legal team, not only with a blog post.
