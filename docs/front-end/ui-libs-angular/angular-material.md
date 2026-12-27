# Angular Material Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions and answers about Angular Material: 50 easy, 50 moderate and 50 advanced. The answers target `@angular/material` version 22.3.5, the release that works with Angular 22 and 23. Where the answer depends on the Angular CDK, the CDK is named only as far as Material uses it.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Angular Material?](#1-what-is-angular-material)
- [2: How is Angular Material related to the Angular CDK?](#2-how-is-angular-material-related-to-the-angular-cdk)
- [3: Which Angular versions does Angular Material 22.3.5 support?](#3-which-angular-versions-does-angular-material-2235-support)
- [4: How do you add Angular Material to an Angular project?](#4-how-do-you-add-angular-material-to-an-angular-project)
- [5: What does the theme option of ng add do?](#5-what-does-the-theme-option-of-ng-add-do)
- [6: How do you include a prebuilt theme stylesheet manually?](#6-how-do-you-include-a-prebuilt-theme-stylesheet-manually)
- [7: How do you use a Material button in a standalone component?](#7-how-do-you-use-a-material-button-in-a-standalone-component)
- [8: Do you still need NgModules to use Angular Material?](#8-do-you-still-need-ngmodules-to-use-angular-material)
- [9: Which button attributes does Angular Material provide?](#9-which-button-attributes-does-angular-material-provide)
- [10: How does mat-icon display a ligature icon?](#10-how-does-mat-icon-display-a-ligature-icon)
- [11: How does mat-icon display an SVG icon?](#11-how-does-mat-icon-display-an-svg-icon)
- [12: What are the parts of a mat-card?](#12-what-are-the-parts-of-a-mat-card)
- [13: How do you build an app bar with mat-toolbar?](#13-how-do-you-build-an-app-bar-with-mat-toolbar)
- [14: How does the mat-sidenav layout work?](#14-how-does-the-mat-sidenav-layout-work)
- [15: What is the difference between mat-list and mat-nav-list?](#15-what-is-the-difference-between-mat-list-and-mat-nav-list)
- [16: How do you draw a divider between items?](#16-how-do-you-draw-a-divider-between-items)
- [17: How do you show a progress bar and a spinner?](#17-how-do-you-show-a-progress-bar-and-a-spinner)
- [18: How do you bind a mat-checkbox to a form?](#18-how-do-you-bind-a-mat-checkbox-to-a-form)
- [19: How do you group radio buttons with mat-radio-group?](#19-how-do-you-group-radio-buttons-with-mat-radio-group)
- [20: What is mat-slide-toggle used for?](#20-what-is-mat-slide-toggle-used-for)
- [21: How do you use mat-slider?](#21-how-do-you-use-mat-slider)
- [22: How do you build a dropdown with mat-select and mat-option?](#22-how-do-you-build-a-dropdown-with-mat-select-and-mat-option)
- [23: How do you add a text input inside mat-form-field?](#23-how-do-you-add-a-text-input-inside-mat-form-field)
- [24: What do mat-label, mat-hint and mat-error do?](#24-what-do-mat-label-mat-hint-and-mat-error-do)
- [25: When does mat-error appear?](#25-when-does-mat-error-appear)
- [26: How do you build tabs with mat-tab-group?](#26-how-do-you-build-tabs-with-mat-tab-group)
- [27: What is an expansion panel and how do you write one?](#27-what-is-an-expansion-panel-and-how-do-you-write-one)
- [28: How do you open a dropdown menu?](#28-how-do-you-open-a-dropdown-menu)
- [29: How do you add a tooltip to an element?](#29-how-do-you-add-a-tooltip-to-an-element)
- [30: How do you show a badge on an icon?](#30-how-do-you-show-a-badge-on-an-icon)
- [31: What are chips in Angular Material?](#31-what-are-chips-in-angular-material)
- [32: How do you create a group of toggle buttons?](#32-how-do-you-create-a-group-of-toggle-buttons)
- [33: How do you lay out tiles with mat-grid-list?](#33-how-do-you-lay-out-tiles-with-mat-grid-list)
- [34: What is mat-paginator used for?](#34-what-is-mat-paginator-used-for)
- [35: How do you render a basic data table with mat-table?](#35-how-do-you-render-a-basic-data-table-with-mat-table)
- [36: How does mat-stepper work?](#36-how-does-mat-stepper-work)
- [37: How do you add a date picker to a form?](#37-how-do-you-add-a-date-picker-to-a-form)
- [38: How does mat-autocomplete work?](#38-how-does-mat-autocomplete-work)
- [39: How do you open a dialog with MatDialog?](#39-how-do-you-open-a-dialog-with-matdialog)
- [40: How do you show a snack bar message?](#40-how-do-you-show-a-snack-bar-message)
- [41: What font does Angular Material use by default?](#41-what-font-does-angular-material-use-by-default)
- [42: What is the difference between Material Design 2 and Material Design 3 in this library?](#42-what-is-the-difference-between-material-design-2-and-material-design-3-in-this-library)
- [43: What is the matRipple directive?](#43-what-is-the-matripple-directive)
- [44: How do you check which schematics the library provides?](#44-how-do-you-check-which-schematics-the-library-provides)
- [45: How do you import a Material component into your app?](#45-how-do-you-import-a-material-component-into-your-app)
- [46: How do you disable a Material component?](#46-how-do-you-disable-a-material-component)
- [47: How do you set an indeterminate checkbox?](#47-how-do-you-set-an-indeterminate-checkbox)
- [48: What is the mat-stepper linear mode?](#48-what-is-the-mat-stepper-linear-mode)
- [49: What are the mat-tab-nav-bar and mat-tab-link elements?](#49-what-are-the-mat-tab-nav-bar-and-mat-tab-link-elements)
- [50: What is mat-tree and when do you use it?](#50-what-is-mat-tree-and-when-do-you-use-it)

### Moderate Questions (51-100)

- [51: How do you create a custom M3 theme in Sass?](#51-how-do-you-create-a-custom-m3-theme-in-sass)
- [52: What do the color, typography and density keys of a theme config control?](#52-what-do-the-color-typography-and-density-keys-of-a-theme-config-control)
- [53: What does mat.define-theme do, and how does it differ from mat.theme?](#53-what-does-matdefine-theme-do-and-how-does-it-differ-from-mattheme)
- [54: Which palettes can you use as the primary color?](#54-which-palettes-can-you-use-as-the-primary-color)
- [55: What are the valid values for theme-type?](#55-what-are-the-valid-values-for-theme-type)
- [56: How do you support light and dark mode in one theme?](#56-how-do-you-support-light-and-dark-mode-in-one-theme)
- [57: How does the density setting work?](#57-how-does-the-density-setting-work)
- [58: How do you change the fonts in the typography config?](#58-how-do-you-change-the-fonts-in-the-typography-config)
- [59: What does use-system-variables do?](#59-what-does-use-system-variables-do)
- [60: How do you override a system token in your theme?](#60-how-do-you-override-a-system-token-in-your-theme)
- [61: What is the second argument of the mat.theme mixin?](#61-what-is-the-second-argument-of-the-mattheme-mixin)
- [62: How do you read a value from a theme object?](#62-how-do-you-read-a-value-from-a-theme-object)
- [63: What does the system-classes mixin add to the stylesheet?](#63-what-does-the-system-classes-mixin-add-to-the-stylesheet)
- [64: What is typography-hierarchy for?](#64-what-is-typography-hierarchy-for)
- [65: How do you set a default appearance for all form fields?](#65-how-do-you-set-a-default-appearance-for-all-form-fields)
- [66: How do you open a bottom sheet and return a choice from it?](#66-how-do-you-open-a-bottom-sheet-and-return-a-choice-from-it)
- [67: How do you change the default tooltip delays for the whole app?](#67-how-do-you-change-the-default-tooltip-delays-for-the-whole-app)
- [68: How do you set default options for every dialog?](#68-how-do-you-set-default-options-for-every-dialog)
- [69: How do you pass data into a dialog and get a result back?](#69-how-do-you-pass-data-into-a-dialog-and-get-a-result-back)
- [70: How do you set the position of a snack bar?](#70-how-do-you-set-the-position-of-a-snack-bar)
- [71: How do you pass custom data to a snack bar component?](#71-how-do-you-pass-custom-data-to-a-snack-bar-component)
- [72: How do you change the paginator labels for another language?](#72-how-do-you-change-the-paginator-labels-for-another-language)
- [73: How do you sort a mat-table with MatSort?](#73-how-do-you-sort-a-mat-table-with-matsort)
- [74: How do you filter rows in a MatTableDataSource?](#74-how-do-you-filter-rows-in-a-mattabledatasource)
- [75: How do you connect a paginator to a MatTableDataSource?](#75-how-do-you-connect-a-paginator-to-a-mattabledatasource)
- [76: How do you sort on a nested property in a MatTableDataSource?](#76-how-do-you-sort-on-a-nested-property-in-a-mattabledatasource)
- [77: How do you choose the active tab from code?](#77-how-do-you-choose-the-active-tab-from-code)
- [78: How do you show a different text for each option in an autocomplete?](#78-how-do-you-show-a-different-text-for-each-option-in-an-autocomplete)
- [79: How do you make mat-select compare objects correctly in a reactive form?](#79-how-do-you-make-mat-select-compare-objects-correctly-in-a-reactive-form)
- [80: How do you change when a form field shows its error?](#80-how-do-you-change-when-a-form-field-shows-its-error)
- [81: How do you build a date range picker?](#81-how-do-you-build-a-date-range-picker)
- [82: How do you use Luxon, Moment or date-fns instead of native dates?](#82-how-do-you-use-luxon-moment-or-date-fns-instead-of-native-dates)
- [83: How do you set the locale for the date picker?](#83-how-do-you-set-the-locale-for-the-date-picker)
- [84: How do you use mat-timepicker?](#84-how-do-you-use-mat-timepicker)
- [85: How do you build a flat tree with MatTreeFlatDataSource?](#85-how-do-you-build-a-flat-tree-with-mattreeflatdatasource)
- [86: How do you accept chips typed into an input?](#86-how-do-you-accept-chips-typed-into-an-input)
- [87: How do you write a harness-based test for a button?](#87-how-do-you-write-a-harness-based-test-for-a-button)
- [88: How do you test a mat-select with a harness?](#88-how-do-you-test-a-mat-select-with-a-harness)
- [89: How do you test a dialog that opens in the overlay?](#89-how-do-you-test-a-dialog-that-opens-in-the-overlay)
- [90: How do you check the text of a snack bar in a test?](#90-how-do-you-check-the-text-of-a-snack-bar-in-a-test)
- [91: How do you assert the rows of a mat-table in a test?](#91-how-do-you-assert-the-rows-of-a-mat-table-in-a-test)
- [92: How do you set the value of an input in a harness test?](#92-how-do-you-set-the-value-of-an-input-in-a-harness-test)
- [93: How do you check the state of a checkbox in a test?](#93-how-do-you-check-the-state-of-a-checkbox-in-a-test)
- [94: What is MatIconTestingModule for?](#94-what-is-maticontestingmodule-for)
- [95: How do you test code that uses MatDialog without opening a real dialog?](#95-how-do-you-test-code-that-uses-matdialog-without-opening-a-real-dialog)
- [96: How do you use a density scale only for one part of a page?](#96-how-do-you-use-a-density-scale-only-for-one-part-of-a-page)
- [97: How do you style a Material component from your own stylesheet?](#97-how-do-you-style-a-material-component-from-your-own-stylesheet)
- [98: How do you add accessible labels to icon-only buttons?](#98-how-do-you-add-accessible-labels-to-icon-only-buttons)
- [99: How do you switch a sidenav from over to side on large screens?](#99-how-do-you-switch-a-sidenav-from-over-to-side-on-large-screens)
- [100: How do you keep a mat-table fast when it has thousands of rows?](#100-how-do-you-keep-a-mat-table-fast-when-it-has-thousands-of-rows)

### Advanced Questions (101-150)

- [101: How do Material components get their styles at runtime?](#101-how-do-material-components-get-their-styles-at-runtime)
- [102: Why does @angular/material declare sideEffects: false?](#102-why-does-angularmaterial-declare-sideeffects-false)
- [103: What do the MAT config tokens, such as MAT_BUTTON_CONFIG, do?](#103-what-do-the-mat-config-tokens-such-as-mat_button_config-do)
- [104: How does MAT_RIPPLE_GLOBAL_OPTIONS affect the whole app?](#104-how-does-mat_ripple_global_options-affect-the-whole-app)
- [105: How do the Material components handle Angular animations?](#105-how-do-the-material-components-handle-angular-animations)
- [106: How do you make a Material app work with zoneless change detection?](#106-how-do-you-make-a-material-app-work-with-zoneless-change-detection)
- [107: How do you use MatTableDataSource with signals?](#107-how-do-you-use-mattabledatasource-with-signals)
- [108: What is the cost of a large mat-table without paging or recycling?](#108-what-is-the-cost-of-a-large-mat-table-without-paging-or-recycling)
- [109: How do you make Material work with server-side rendering?](#109-how-do-you-make-material-work-with-server-side-rendering)
- [110: What is the risk of bypassSecurityTrustResourceUrl when you register icons?](#110-what-is-the-risk-of-bypasssecuritytrustresourceurl-when-you-register-icons)
- [111: How do you keep the sanitizer happy when you show user-supplied HTML in Material components?](#111-how-do-you-keep-the-sanitizer-happy-when-you-show-user-supplied-html-in-material-components)
- [112: How do you meet WCAG contrast rules with the Material theme?](#112-how-do-you-meet-wcag-contrast-rules-with-the-material-theme)
- [113: How does Material handle keyboard navigation in components?](#113-how-does-material-handle-keyboard-navigation-in-components)
- [114: How does the focus trap work in a MatDialog?](#114-how-does-the-focus-trap-work-in-a-matdialog)
- [115: How do you migrate a project from Material Design 2 theming to the M3 API?](#115-how-do-you-migrate-a-project-from-material-design-2-theming-to-the-m3-api)
- [116: What changed in the v22 ng update migration?](#116-what-changed-in-the-v22-ng-update-migration)
- [117: How do you update Material together with the CDK?](#117-how-do-you-update-material-together-with-the-cdk)
- [118: Why does a Material component render an empty or wrong size after the theme change?](#118-why-does-a-material-component-render-an-empty-or-wrong-size-after-the-theme-change)
- [119: How do you add a custom component token to a Material component?](#119-how-do-you-add-a-custom-component-token-to-a-material-component)
- [120: How do you use the custom density values for one component only?](#120-how-do-you-use-the-custom-density-values-for-one-component-only)
- [121: What does MatSortHeaderIntl do?](#121-what-does-matsortheaderintl-do)
- [122: How do you localize the date picker's month and year labels?](#122-how-do-you-localize-the-date-pickers-month-and-year-labels)
- [123: How do you reduce the size of the Material styles in the bundle?](#123-how-do-you-reduce-the-size-of-the-material-styles-in-the-bundle)
- [124: How do you test a theme change without a full rebuild?](#124-how-do-you-test-a-theme-change-without-a-full-rebuild)
- [125: What is the role of MatDrawerContainer and its content element in a layout?](#125-what-is-the-role-of-matdrawercontainer-and-its-content-element-in-a-layout)
- [126: How does the CDK overlay decide the stacking order of Material popups?](#126-how-does-the-cdk-overlay-decide-the-stacking-order-of-material-popups)
- [127: How do you change how a menu or select behaves when the page scrolls?](#127-how-do-you-change-how-a-menu-or-select-behaves-when-the-page-scrolls)
- [128: How do you render custom content inside a mat-menu?](#128-how-do-you-render-custom-content-inside-a-mat-menu)
- [129: How do you write a custom harness for your own component?](#129-how-do-you-write-a-custom-harness-for-your-own-component)
- [130: How do filters work in HarnessPredicate.with()?](#130-how-do-filters-work-in-harnesspredicatewith)
- [131: How do you use the harnesses in a Jest or a Vitest test?](#131-how-do-you-use-the-harnesses-in-a-jest-or-a-vitest-test)
- [132: How do you make a custom input work with mat-form-field?](#132-how-do-you-make-a-custom-input-work-with-mat-form-field)
- [133: How does a mat-form-field find its control?](#133-how-does-a-mat-form-field-find-its-control)
- [134: How do you make a mat-form-field react to Signal Forms?](#134-how-do-you-make-a-mat-form-field-react-to-signal-forms)
- [135: How do you keep a large mat-select fast when it has thousands of options?](#135-how-do-you-keep-a-large-mat-select-fast-when-it-has-thousands-of-options)
- [136: How does hydration affect Material components in an SSR app?](#136-how-does-hydration-affect-material-components-in-an-ssr-app)
- [137: How do you prevent XSS when a table cell shows user content?](#137-how-do-you-prevent-xss-when-a-table-cell-shows-user-content)
- [138: What do you check after ng update @angular/material to 22?](#138-what-do-you-check-after-ng-update-angularmaterial-to-22)
- [139: How do you avoid duplicate theme warnings when you include the theme twice?](#139-how-do-you-avoid-duplicate-theme-warnings-when-you-include-the-theme-twice)
- [140: What is the color-variants-backwards-compatibility mixin for?](#140-what-is-the-color-variants-backwards-compatibility-mixin-for)
- [141: How do you apply a brand theme at runtime without rebuilding?](#141-how-do-you-apply-a-brand-theme-at-runtime-without-rebuilding)
- [142: How do you handle a long admin page with a sticky header, a table and a paginator?](#142-how-do-you-handle-a-long-admin-page-with-a-sticky-header-a-table-and-a-paginator)
- [143: How do you add a bulk-select checkbox to a table?](#143-how-do-you-add-a-bulk-select-checkbox-to-a-table)
- [144: How do you stop a dialog from closing when the user clicks outside it?](#144-how-do-you-stop-a-dialog-from-closing-when-the-user-clicks-outside-it)
- [145: How do you show a loading state inside a button?](#145-how-do-you-show-a-loading-state-inside-a-button)
- [146: How do you build a responsive dashboard with cards that change columns?](#146-how-do-you-build-a-responsive-dashboard-with-cards-that-change-columns)
- [147: How do you handle a form that has a dialog, a select and a date picker, and must reset cleanly?](#147-how-do-you-handle-a-form-that-has-a-dialog-a-select-and-a-date-picker-and-must-reset-cleanly)
- [148: How do you reuse one theme across two apps in a monorepo?](#148-how-do-you-reuse-one-theme-across-two-apps-in-a-monorepo)
- [149: What should a code review check in a Material-based change?](#149-what-should-a-code-review-check-in-a-material-based-change)
- [150: What is the most common mistake people make with Angular Material?](#150-what-is-the-most-common-mistake-people-make-with-angular-material)

---

# Easy Questions (1-50)

## 1: What is Angular Material?

Angular Material is the official UI component library for Angular. It implements Google's Material Design and ships as the `@angular/material` npm package. Each component is a standalone Angular component or directive, so you import only what a page uses. The package has no runtime dependency on other UI kits. It depends on the Angular CDK and on the Angular core packages.

## 2: How is Angular Material related to the Angular CDK?

The CDK (`@angular/cdk`) holds the behavior that Material is built on, such as overlays, focus handling, drag and drop, layout detection and testing tools. Material adds the Material Design look and feel on top of it. `@angular/material` lists `@angular/cdk` as a peer dependency at the exact same version. For version 22.3.5 you install `@angular/cdk@22.3.5` next to `@angular/material@22.3.5`.

## 3: Which Angular versions does Angular Material 22.3.5 support?

The peer dependencies say `@angular/core`, `@angular/common`, `@angular/forms` and `@angular/platform-browser` must be `^22.0.0 || ^23.0.0`. It also accepts RxJS `^6.5.3 || ^7.4.0`. If your app runs on Angular 21 or earlier, you need an older Material release that matches that version.

## 4: How do you add Angular Material to an Angular project?

Run the `ng add` command in the project root. The CLI installs the packages and runs the `ng-add` schematic. The schematic takes a `theme` option and adds the matching prebuilt CSS to your build.

```bash
ng add @angular/material
```

## 5: What does the theme option of ng add do?

The `ng-add` schematic accepts a `theme` option. Its default is `azure-blue`. The schematic adds the matching prebuilt CSS file to your project styles. The package ships eight prebuilt themes: `indigo-pink`, `deeppurple-amber`, `pink-bluegrey`, `purple-green`, `azure-blue`, `rose-red`, `cyan-orange` and `magenta-violet`.

## 6: How do you include a prebuilt theme stylesheet manually?

Add the CSS file to the `styles` array in `angular.json`, or import it from your global stylesheet. The package exports each file under the `@angular/material/prebuilt-themes/` path.

```json
{
  "projects": {
    "my-app": {
      "architect": {
        "build": {
          "options": {
            "styles": [
              "@angular/material/prebuilt-themes/azure-blue.css",
              "src/styles.css"
            ]
          }
        }
      }
    }
  }
}
```

## 7: How do you use a Material button in a standalone component?

Import the component class from its entry point and add it to the `imports` array. Standalone is the default in Angular, so you do not set `standalone: true`.

```ts
import { Component } from "@angular/core";
import { MatButton } from "@angular/material/button";

@Component({
  selector: "app-save",
  imports: [MatButton],
  template: `<button mat-flat-button>Save</button>`,
})
export class SaveComponent {}
```

## 8: Do you still need NgModules to use Angular Material?

No. Each Material entry point exports standalone classes, so you can import them directly. The NgModule wrappers such as `MatButtonModule` still exist. You meet them mostly in older code bases or in shared modules that predate standalone components.

```ts
// Legacy NgModule style, still supported
import { NgModule } from "@angular/core";
import { MatButtonModule } from "@angular/material/button";

@NgModule({
  imports: [MatButtonModule],
})
export class SharedMaterialModule {}
```

## 9: Which button attributes does Angular Material provide?

The button directives are selected by attribute. The package provides `mat-button`, `mat-raised-button`, `mat-flat-button` and `mat-stroked-button`. It also provides the `MatIconButton` class for icon-only buttons. Each attribute sets a different visual style and uses the same click behavior as a native button.

```html
<button mat-button>Text</button>
<button mat-raised-button>Raised</button>
<button mat-flat-button>Flat</button>
<button mat-stroked-button>Outlined</button>
```

## 10: How does mat-icon display a ligature icon?

`mat-icon` takes the icon name as text content. A font such as Material Symbols turns the text into a glyph. The Angular Material package does not bundle that font, so you load it yourself in your HTML head or stylesheet.

```html
<mat-icon>home</mat-icon> <mat-icon>settings</mat-icon>
```

## 11: How does mat-icon display an SVG icon?

Set the `svgIcon` input to a name that you registered with `MatIconRegistry` beforehand. Call `addSvgIcon(name, url)` on the registry, with the URL marked safe through `DomSanitizer`, once at startup. Then the icon name is all the template needs.

```html
<mat-icon svgIcon="thumbs-up"></mat-icon>
```

## 12: What are the parts of a mat-card?

A card is a `mat-card` element with optional child parts. Material provides `mat-card-header`, `mat-card-title`, `mat-card-subtitle`, `mat-card-content`, `mat-card-actions` and `mat-card-footer`. It also provides image directives such as `mat-card-image`. The layout of the parts follows Material Design spacing rules.

```html
<mat-card>
  <mat-card-header>
    <mat-card-title>Angular Material</mat-card-title>
    <mat-card-subtitle>UI library</mat-card-subtitle>
  </mat-card-header>
  <mat-card-content>Components for Angular apps.</mat-card-content>
  <mat-card-actions>
    <button mat-button>Read more</button>
  </mat-card-actions>
</mat-card>
```

## 13: How do you build an app bar with mat-toolbar?

Use `mat-toolbar` as a container. Add a `mat-toolbar-row` element for each row of content. Put a menu button, the title and action buttons inside the rows.

```html
<mat-toolbar color="primary">
  <button mat-icon-button aria-label="Open menu">
    <mat-icon>menu</mat-icon>
  </button>
  <span>My App</span>
  <span class="spacer"></span>
  <button mat-button>Sign in</button>
</mat-toolbar>
```

## 14: How does the mat-sidenav layout work?

Wrap the layout in `mat-sidenav-container`. Put the side panel in a `mat-sidenav` element and the page body in `mat-sidenav-content`. The `mode` input takes `over`, `push` or `side`, which are the values of `MatDrawerMode`.

```html
<mat-sidenav-container>
  <mat-sidenav mode="side" [opened]="true">Navigation</mat-sidenav>
  <mat-sidenav-content>Page body</mat-sidenav-content>
</mat-sidenav-container>
```

## 15: What is the difference between mat-list and mat-nav-list?

`mat-list` is a generic list of items with optional avatars, icons and lines. `mat-nav-list` is a list that acts as navigation. Its items are links, written as `a[mat-list-item]`. Both use the `mat-list-item` directive for layout, and both expose `matListItemTitle` and `matListItemLine` for the text parts.

```html
<mat-nav-list>
  <a mat-list-item href="/home">
    <mat-icon matListItemIcon>home</mat-icon>
    <span matListItemTitle>Home</span>
  </a>
</mat-nav-list>
```

## 16: How do you draw a divider between items?

Add a `mat-divider` element between the items. The divider picks up the theme's outline color, so you do not set a color yourself. Use `vertical` to draw the line sideways inside a row.

```html
<mat-list>
  <mat-list-item>Inbox</mat-list-item>
  <mat-divider></mat-divider>
  <mat-list-item>Sent</mat-list-item>
</mat-list>
```

## 17: How do you show a progress bar and a spinner?

Use `mat-progress-bar` for a linear progress indicator. Use `mat-progress-spinner` for a circular one. The package also registers the shorter `mat-spinner` selector for the same spinner component. Set the `mode` input for determinate or indeterminate progress, and set `value` when you know the percentage.

```html
<mat-progress-bar mode="indeterminate"></mat-progress-bar>
<mat-spinner diameter="40"></mat-spinner>
```

## 18: How do you bind a mat-checkbox to a form?

Use `mat-checkbox` with `ngModel` or a reactive `FormControl`. Import `FormsModule` or `ReactiveFormsModule` in the component. The checkbox also has an `indeterminate` state for parent checkboxes that have some children checked.

```ts
import { Component } from "@angular/core";
import { FormControl, ReactiveFormsModule } from "@angular/forms";
import { MatCheckbox } from "@angular/material/checkbox";

@Component({
  selector: "app-terms",
  imports: [ReactiveFormsModule, MatCheckbox],
  template: `<mat-checkbox [formControl]="accept"
    >I accept the terms</mat-checkbox
  >`,
})
export class TermsComponent {
  readonly accept = new FormControl(false, { nonNullable: true });
}
```

## 19: How do you group radio buttons with mat-radio-group?

Wrap several `mat-radio-button` elements in a `mat-radio-group`. The group holds the value and the form binding. Each radio button sets its own `value`.

```html
<mat-radio-group [(ngModel)]="size">
  <mat-radio-button value="s">Small</mat-radio-button>
  <mat-radio-button value="m">Medium</mat-radio-button>
  <mat-radio-button value="l">Large</mat-radio-button>
</mat-radio-group>
```

## 20: What is mat-slide-toggle used for?

`mat-slide-toggle` is an on and off switch. It works with `ngModel` and reactive forms like the checkbox does. Use it for settings that take effect at once. Use a checkbox when the value is part of a form submit.

```html
<mat-slide-toggle [(ngModel)]="darkMode">Dark mode</mat-slide-toggle>
```

## 21: How do you use mat-slider?

Put an `input` with the `matSliderThumb` attribute inside `mat-slider`. The `min`, `max` and `step` attributes set the range. For a range slider, use two inputs with `matSliderStartThumb` and `matSliderEndThumb`.

```html
<mat-slider min="0" max="100" step="5">
  <input matSliderThumb [(ngModel)]="volume" />
</mat-slider>
```

## 22: How do you build a dropdown with mat-select and mat-option?

Put `mat-option` elements inside a `mat-select`. Bind the selected value with `ngModel` or a form control. Add `multiple` to allow several values. The panel uses the overlay from the CDK, so it opens above other content.

```html
<mat-form-field>
  <mat-label>Country</mat-label>
  <mat-select [(ngModel)]="country">
    <mat-option value="ge">Georgia</mat-option>
    <mat-option value="de">Germany</mat-option>
  </mat-select>
</mat-form-field>
```

## 23: How do you add a text input inside mat-form-field?

Put an `input` with the `matInput` attribute inside a `mat-form-field`. The form field draws the label, the underline or outline and the messages. Angular Material does not style plain inputs without it.

```html
<mat-form-field>
  <mat-label>Email</mat-label>
  <input matInput type="email" [formControl]="email" />
</mat-form-field>
```

## 24: What do mat-label, mat-hint and mat-error do?

`mat-label` is the floating label. `mat-hint` is helper text below the field. `mat-error` is the message shown when the control is invalid. Each one is a child of `mat-form-field`, and the form field places it in the right spot.

```html
<mat-form-field>
  <mat-label>Password</mat-label>
  <input matInput type="password" />
  <mat-hint>At least 8 characters</mat-hint>
  <mat-error>Password is required</mat-error>
</mat-form-field>
```

## 25: When does mat-error appear?

The default error state matcher shows errors when the control is invalid and the user has touched it or submitted the parent form. Only the `mat-error` element inside the form field is shown. You can change this rule with the `ErrorStateMatcher` class, which is covered in the moderate questions.

## 26: How do you build tabs with mat-tab-group?

Put one `mat-tab` element for each tab inside a `mat-tab-group`. Set the `label` input on each tab. Material renders the tab header and the body panel for you. By default the tab bodies are rendered lazily, and the content of an inactive tab is created when the user first opens it.

```html
<mat-tab-group>
  <mat-tab label="Overview">Overview content</mat-tab>
  <mat-tab label="Details">Details content</mat-tab>
</mat-tab-group>
```

## 27: What is an expansion panel and how do you write one?

An expansion panel is a section that the user can open and close. Use `mat-accordion` to group panels so only one opens at a time when `multi` is off. Each panel has a `mat-expansion-panel-header` with a `mat-panel-title` and an optional `mat-panel-description`.

```html
<mat-accordion>
  <mat-expansion-panel>
    <mat-expansion-panel-header>
      <mat-panel-title>Shipping</mat-panel-title>
      <mat-panel-description>Standard delivery</mat-panel-description>
    </mat-expansion-panel-header>
    <p>Orders arrive in three to five days.</p>
  </mat-expansion-panel>
</mat-accordion>
```

## 28: How do you open a dropdown menu?

Add a `matMenuTriggerFor` attribute to a button and point it at a template reference of a `mat-menu`. Each choice is a `mat-menu-item` element. Material positions the menu and closes it when the user picks an item or clicks outside.

```html
<button mat-button [matMenuTriggerFor]="actions">Actions</button>
<mat-menu #actions="matMenu">
  <button mat-menu-item>Rename</button>
  <button mat-menu-item>Delete</button>
</mat-menu>
```

## 29: How do you add a tooltip to an element?

Add the `matTooltip` attribute with the text. The tooltip directive comes from `@angular/material/tooltip`. Hover and focus show the tip, and the tip has a short delay that you can change with the default options token.

```ts
import { Component } from "@angular/core";
import { MatTooltip } from "@angular/material/tooltip";

@Component({
  selector: "app-toolbar-save",
  imports: [MatTooltip],
  template: `<button matTooltip="Save changes">Save</button>`,
})
export class ToolbarSaveComponent {}
```

## 30: How do you show a badge on an icon?

Add the `matBadge` directive to the element that needs the badge and set the badge text as its value. The badge sits at the corner of the host element. It is useful for unread counts on a toolbar icon.

```html
<button mat-icon-button aria-label="Notifications" matBadge="4">
  <mat-icon>notifications</mat-icon>
</button>
```

## 31: What are chips in Angular Material?

Chips are compact elements that show a tag, a filter or an input value. `mat-chip-set` groups them. `mat-chip` is the basic chip. `mat-chip-option` is a selectable chip. `mat-chip-row` is a chip that can be removed or edited, and it is used in a `mat-chip-grid` with `matChipInput`.

```html
<mat-chip-set aria-label="Fruit">
  <mat-chip>Apple</mat-chip>
  <mat-chip>Pear</mat-chip>
</mat-chip-set>
```

## 32: How do you create a group of toggle buttons?

Use `mat-button-toggle-group` with `mat-button-toggle` children. The group can allow one selected value or several. Each toggle sets a `value`.

```html
<mat-button-toggle-group [(ngModel)]="view" aria-label="View">
  <mat-button-toggle value="list">List</mat-button-toggle>
  <mat-button-toggle value="grid">Grid</mat-button-toggle>
</mat-button-toggle-group>
```

## 33: How do you lay out tiles with mat-grid-list?

Use `mat-grid-list` with a `cols` attribute and a `rowHeight` value. Put `mat-grid-tile` elements inside it. Each tile can span several columns with the `colspan` and `rowspan` inputs. This component is a fixed layout. For responsive layouts, many apps use CSS grid or flex instead.

```html
<mat-grid-list cols="3" rowHeight="120px">
  <mat-grid-tile colspan="2">Wide</mat-grid-tile>
  <mat-grid-tile>Small</mat-grid-tile>
</mat-grid-list>
```

## 34: What is mat-paginator used for?

`mat-paginator` shows page controls for a list of items. It takes a `length` input for the total count, a `pageSize` input and a `pageSizeOptions` array. It emits a `page` event whenever the user changes page, and you load the next page from there.

```html
<mat-paginator
  [length]="total"
  [pageSize]="10"
  [pageSizeOptions]="[10, 25, 50]"
  (page)="onPage($event)"
  aria-label="Select page"
></mat-paginator>
```

## 35: How do you render a basic data table with mat-table?

Put `table mat-table` on a `table` element with a `dataSource`. Define each column with `matColumnDef`, a header cell template and a body cell template. Then list the column names in a `matHeaderRowDef` row and a `matRowDef` row. The `dataSource` takes an array or a `MatTableDataSource`.

```html
<table mat-table [dataSource]="rows">
  <ng-container matColumnDef="name">
    <th mat-header-cell *matHeaderCellDef>Name</th>
    <td mat-cell *matCellDef="let row">{{ row.name }}</td>
  </ng-container>
  <tr mat-header-row *matHeaderRowDef="['name']"></tr>
  <tr mat-row *matRowDef="let row; columns: ['name']"></tr>
</table>
```

## 36: How does mat-stepper work?

`mat-stepper` shows a sequence of steps. Each step is a `mat-step` element with a `matStepLabel` child. The stepper shows the header and the active step, and the `matStepperNext` and `matStepperPrevious` buttons move between steps. Set `linear` on the stepper to block jumps ahead before a step is valid.

```html
<mat-stepper linear>
  <mat-step label="Account">
    <button matStepperNext>Next</button>
  </mat-step>
  <mat-step label="Done">Finished</mat-step>
</mat-stepper>
```

## 37: How do you add a date picker to a form?

Provide a date adapter, then add a `matDatepicker` input, a `mat-datepicker-toggle` and a `mat-datepicker` element. `provideNativeDateAdapter()` uses the browser's native `Date` object. The toggle opens the calendar panel. The input value is a `Date`.

```ts
import { Component } from "@angular/core";
import { FormControl, ReactiveFormsModule } from "@angular/forms";
import { provideNativeDateAdapter } from "@angular/material/core";
import { MatDatepickerModule } from "@angular/material/datepicker";

@Component({
  selector: "app-booking",
  imports: [ReactiveFormsModule, MatDatepickerModule],
  providers: [provideNativeDateAdapter()],
  template: `
    <mat-form-field>
      <mat-label>Check-in</mat-label>
      <input matInput [matDatepicker]="picker" [formControl]="checkIn" />
      <mat-datepicker-toggle
        matIconSuffix
        [for]="picker"
      ></mat-datepicker-toggle>
      <mat-datepicker #picker></mat-datepicker>
    </mat-form-field>
  `,
})
export class BookingComponent {
  readonly checkIn = new FormControl<Date | null>(null);
}
```

## 38: How does mat-autocomplete work?

Add the `matAutocomplete` attribute to an input and point it at a `mat-autocomplete` template reference. Put `mat-option` elements inside the autocomplete for each suggestion. Filter the options as the user types, and read the chosen value from the input's form control.

```html
<mat-form-field>
  <input matInput [matAutocomplete]="auto" [formControl]="city" />
</mat-form-field>
<mat-autocomplete #auto="matAutocomplete">
  @for (c of filtered(); track c) {
  <mat-option [value]="c">{{ c }}</mat-option>
  }
</mat-autocomplete>
```

## 39: How do you open a dialog with MatDialog?

Inject `MatDialog` and call `open` with a component class. It returns a `MatDialogRef`. Use `dialogRef.afterClosed()` to read the result. The dialog container is rendered in the CDK overlay, so it sits above the page.

```ts
import { Component, inject } from "@angular/core";
import { MatDialog } from "@angular/material/dialog";
import { MatButton } from "@angular/material/button";
import { ConfirmDialogComponent } from "./confirm-dialog.component";

@Component({
  selector: "app-delete-button",
  imports: [MatButton],
  template: `<button mat-button (click)="confirm()">Delete</button>`,
})
export class DeleteButtonComponent {
  private readonly dialog = inject(MatDialog);

  confirm(): void {
    this.dialog
      .open(ConfirmDialogComponent, { data: { name: "report.pdf" } })
      .afterClosed()
      .subscribe((ok) => console.log("Confirmed:", ok));
  }
}
```

## 40: How do you show a snack bar message?

Inject `MatSnackBar` and call `open` with the message text, an optional action label and an optional config object. The bar closes after its `duration`, or when the user presses the action.

```ts
import { Component, inject } from "@angular/core";
import { MatSnackBar } from "@angular/material/snack-bar";

@Component({
  selector: "app-save-notice",
  template: `<button (click)="saved()">Save</button>`,
})
export class SaveNoticeComponent {
  private readonly snackBar = inject(MatSnackBar);

  saved(): void {
    this.snackBar.open("Changes saved", "Undo", { duration: 4000 });
  }
}
```

## 41: What font does Angular Material use by default?

The default theme config sets the plain and brand font families to `Roboto, sans-serif`. The Material typography styles assume Roboto is loaded. If you use a different font, set `plain-family` and `brand-family` in the `typography` section of your theme. Forgetting this step often gives a mismatch between the design and the text metrics.

## 42: What is the difference between Material Design 2 and Material Design 3 in this library?

Material 3 is the default in the current theming API. It uses the `mat.theme` mixin and generates CSS custom properties with the `--mat-sys-` prefix. The older M2 API still exists under the `m2-` prefix, for example `mat.m2-define-light-theme`. New projects should use the M3 API, and older code bases can migrate one component at a time.

## 43: What is the matRipple directive?

`matRipple` adds the touch and click ripple effect to any element. Material components already include it. You add it to custom elements that need the same feedback. You can set the color and the disabled state with inputs on the directive.

```html
<div matRipple class="card-tile">Tap me</div>
```

## 44: How do you check which schematics the library provides?

The package provides an `ng-add` schematic, plus generators for common screens. You run them with `ng generate @angular/material:<name>`. The generators are `dashboard`, `table`, `navigation`, `tree` and `address-form`. There is also a theme generator, registered as `m3Theme` with the alias `theme-color`, and both names work.

```bash
ng generate @angular/material:table
ng generate @angular/material:navigation
ng generate @angular/material:theme-color
```

## 45: How do you import a Material component into your app?

Each component lives in its own entry point, named after the component folder. For example `@angular/material/button` exports `MatButton`, and `@angular/material/dialog` exports `MatDialog`. You never import from a deep file path inside the package. Only the documented entry points are supported.

```ts
import { MatButton } from "@angular/material/button";
import { MatDialog, MAT_DIALOG_DATA } from "@angular/material/dialog";
import { MatIcon } from "@angular/material/icon";
```

## 46: How do you disable a Material component?

Most components have a `disabled` input or attribute. A disabled button or checkbox does not respond to clicks and shows the disabled style. In a reactive form, you can call `control.disable()` instead, which also disables the input. The form field shows the disabled state for the matching control.

```html
<button mat-flat-button [disabled]="!canSave">Save</button>
<mat-checkbox disabled>Locked option</mat-checkbox>
```

## 47: How do you set an indeterminate checkbox?

Set the `indeterminate` input on a `mat-checkbox`. It shows a dash instead of a check mark, which means some of the children are selected. It is common for a parent checkbox that controls a list of child checkboxes. The checkbox does not change its own checked state when you set it.

```html
<mat-checkbox [indeterminate]="someSelected" [checked]="allSelected">
  Select all
</mat-checkbox>
```

## 48: What is the mat-stepper linear mode?

`linear` on `mat-stepper` stops the user from moving to a later step until the current step is valid. Each `mat-step` can take a `stepControl` input that points to a form group. The stepper uses that control's validity to decide whether the user may move on. Without `linear`, the user can click any step header to jump to it.

```html
<mat-stepper linear>
  <mat-step [stepControl]="nameForm">Name step</mat-step>
  <mat-step>Last step</mat-step>
</mat-stepper>
```

## 49: What are the mat-tab-nav-bar and mat-tab-link elements?

`mat-tab-nav-bar` is a tab bar that holds links to routes, not tab panels. Each entry is an element with the `mat-tab-link` attribute, which you typically place with a `routerLink`. Use it when each tab is a separate page, and use `mat-tab-group` when the tabs switch panels in place.

```html
<nav mat-tab-nav-bar [tabPanel]="panel">
  <a mat-tab-link routerLink="/overview" routerLinkActive="active">Overview</a>
  <a mat-tab-link routerLink="/settings" routerLinkActive="active">Settings</a>
</nav>
<mat-tab-nav-panel #panel></mat-tab-nav-panel>
```

## 50: What is mat-tree and when do you use it?

`mat-tree` displays hierarchical data, such as a file system or a menu with nested items. It has two modes: a flat tree, which uses `MatTreeFlatDataSource` and `MatTreeFlattener`, and a nested tree, which uses `MatTreeNestedDataSource`. Use a nested tree when each node already holds its children. Use a flat tree when you need to show levels with indentation and toggles.

```html
<mat-tree [dataSource]="dataSource" [childrenAccessor]="childrenOf">
  <mat-nested-tree-node *matTreeNodeDef="let node">
    {{ node.name }}
  </mat-nested-tree-node>
</mat-tree>
```

# Moderate Questions (51-100)

## 51: How do you create a custom M3 theme in Sass?

Use the `mat.theme` mixin with a config map that has `color`, `typography` and `density` keys. You include the mixin once in your global stylesheet, usually on the `html` selector. The mixin writes the CSS custom properties that every Material component reads. Import the package with `@use` so the `mat.` namespace is available.

```scss
@use "@angular/material" as mat;

html {
  @include mat.theme(
    (
      color: (
        primary: mat.$azure-palette,
        theme-type: light,
      ),
      typography: (
        plain-family: Roboto,
        brand-family: Roboto,
      ),
      density: 0,
    )
  );
}
```

## 52: What do the color, typography and density keys of a theme config control?

`color` sets the palettes and the light or dark type. `typography` sets the font families and the weights for the plain and brand text. `density` sets how tight the components are drawn. Each key is optional, and the library fills in a default for any key you leave out. The validator rejects keys it does not know, so a typo fails at build time.

## 53: What does mat.define-theme do, and how does it differ from mat.theme?

`mat.define-theme` builds a theme object from the same config and returns it as a value. `mat.theme` writes the CSS custom properties for a config. The `define-colors`, `define-typography` and `define-density` functions exist too, but they are deprecated. Use `define-theme` when you want to store a theme in a variable, and then pass it to the mixins that take a theme object.

```scss
@use "@angular/material" as mat;

$my-theme: mat.define-theme(
  (
    color: (
      primary: mat.$violet-palette,
    ),
    density: (
      scale: -1,
    ),
  )
);
```

## 54: Which palettes can you use as the primary color?

The package forwards twelve palettes as Sass variables with a `$name-palette` form. They include `$red-palette`, `$green-palette`, `$blue-palette`, `$yellow-palette`, `$cyan-palette`, `$magenta-palette`, `$orange-palette`, `$chartreuse-palette`, `$spring-green-palette`, `$azure-palette`, `$violet-palette` and `$rose-palette`. Pass one of them to the `primary` key. The `tertiary` key takes the same kind of value and defaults to the primary palette when you leave it out.

## 55: What are the valid values for theme-type?

The valid values are `light`, `dark` and `color-scheme`. `light` and `dark` produce one fixed scheme. `color-scheme` writes both schemes and picks one based on the `color-scheme` value of the page. Any other value fails validation with an error that names the allowed list.

## 56: How do you support light and dark mode in one theme?

Set `theme-type` to `color-scheme`. The generated values use `light-dark()` for each color, so the browser picks the right one. Then set `color-scheme: light dark` on the page root, or let the user's system preference decide. This is the approach to prefer over two separate theme includes, because it avoids duplicate CSS.

```scss
@use "@angular/material" as mat;

html {
  color-scheme: light dark;
  @include mat.theme(
    (
      color: (
        primary: mat.$azure-palette,
        theme-type: color-scheme,
      ),
    )
  );
}
```

## 57: How does the density setting work?

The `density` key takes a `scale` value. Zero is the default spacing. Negative values make components more compact, down to `-5`. The named values `minimum` and `maximum` are also accepted. Density changes padding and component sizes, so a dense data table uses a smaller scale than a touch-first kiosk screen.

```scss
@use "@angular/material" as mat;

.dense-area {
  @include mat.theme(
    (
      density: (
        scale: -3,
      ),
    )
  );
}
```

## 58: How do you change the fonts in the typography config?

Set `plain-family` and `brand-family` to a font list. The library also accepts `bold-weight`, `medium-weight` and `regular-weight` numbers, which default to 700, 500 and 400. Load the font files in your app first, because the theme only names the family.

```scss
@use "@angular/material" as mat;

html {
  @include mat.theme(
    (
      typography: (
        plain-family: (
          "Inter",
          sans-serif,
        ),
        brand-family: (
          "Inter",
          sans-serif,
        ),
        bold-weight: 700,
      ),
    )
  );
}
```

## 59: What does use-system-variables do?

When you set `use-system-variables: true` in the color or typography config, the generated values reference the `--mat-sys-` custom properties instead of fixed values. That lets you change the look of the whole app at runtime with one CSS rule. The `system-variables-prefix` key changes the prefix. The default prefix is `mat-sys`.

```scss
@use "@angular/material" as mat;

html {
  @include mat.theme(
    (
      color: (
        primary: mat.$rose-palette,
        use-system-variables: true,
      ),
    )
  );
}
```

## 60: How do you override a system token in your theme?

Use the `theme-overrides` mixin. It takes a map of system token names and writes them as CSS custom properties. Pass the overrides when you need one color or shape different from the generated theme, and keep the base theme for everything else. Do not write over the `--mat-sys-` names with plain CSS in a later stylesheet, because the result then depends on load order. Keep the overrides in the same place as the theme include.

## 61: What is the second argument of the mat.theme mixin?

The second argument is a map of overrides, the same as the `theme-overrides` mixin takes. It lets you adjust the generated values in the same call that defines the theme. The overrides map is applied after the config is resolved. It is a good place to put brand adjustments so the main config stays readable.

## 62: How do you read a value from a theme object?

Use the inspection functions. `get-theme-color`, `get-theme-typography` and `get-theme-density` return part of the theme. `get-theme-type` returns the type, and `get-theme-version` returns the theme version. `theme-has` tells you whether a theme includes a given section. Use these in a custom component mixin that needs the primary color, not in normal app styles.

```scss
@use "@angular/material" as mat;

$theme: mat.define-theme(
  (
    color: (
      primary: mat.$azure-palette,
    ),
  )
);
$has-density: mat.theme-has($theme, density);
```

## 63: What does the system-classes mixin add to the stylesheet?

`mat.system-classes()` writes utility classes that apply the theme's colors and typography. The output includes background and text color classes from the Material Design color roles. Include it once in your global styles when you want those classes in your own templates. Skip it when the app does not use them, to keep the bundle small.

```scss
@use "@angular/material" as mat;

@include mat.system-classes();
```

## 64: What is typography-hierarchy for?

The `typography-hierarchy` mixin writes the typography roles for headings and body text, such as headline, title, body and label sizes. Use it when your own text should match the Material type scale. It reads the typography config of the theme and does not add colors. Apply it on the element that wraps your text, so the sizes stay consistent with the components.

## 65: How do you set a default appearance for all form fields?

Provide `MAT_FORM_FIELD_DEFAULT_OPTIONS` in the app providers. The object takes `appearance`, which is `fill` or `outline`, and `subscriptSizing`, which is `fixed` or `dynamic`. Every `mat-form-field` in the app then uses those values unless it sets its own.

```ts
import { ApplicationConfig } from "@angular/core";
import { MAT_FORM_FIELD_DEFAULT_OPTIONS } from "@angular/material/form-field";

export const appConfig: ApplicationConfig = {
  providers: [
    {
      provide: MAT_FORM_FIELD_DEFAULT_OPTIONS,
      useValue: { appearance: "outline", subscriptSizing: "dynamic" },
    },
  ],
};
```

## 66: How do you open a bottom sheet and return a choice from it?

Inject `MatBottomSheet` and call `open` with a component class and a config. The config takes the `data` object, which the sheet component reads with `inject(MAT_BOTTOM_SHEET_DATA)`. The sheet closes with `ref.dismiss(result)`, and the caller reads that value from `afterDismissed()`. Set `hasBackdrop` in the config when you need to control the backdrop.

```ts
import { Component, inject } from "@angular/core";
import {
  MAT_BOTTOM_SHEET_DATA,
  MatBottomSheet,
  MatBottomSheetRef,
} from "@angular/material/bottom-sheet";
import { MatListModule } from "@angular/material/list";

@Component({
  selector: "app-share-sheet",
  imports: [MatListModule],
  template: `
    <mat-nav-list>
      @for (opt of data.options; track opt) {
        <a mat-list-item (click)="ref.dismiss(opt)">{{ opt }}</a>
      }
    </mat-nav-list>
  `,
})
export class ShareSheetComponent {
  readonly data = inject<{ options: string[] }>(MAT_BOTTOM_SHEET_DATA);
  readonly ref =
    inject<MatBottomSheetRef<ShareSheetComponent, string>>(MatBottomSheetRef);
}

@Component({
  selector: "app-share",
  template: `<button (click)="share()">Share</button>`,
})
export class ShareComponent {
  private readonly sheet = inject(MatBottomSheet);

  share(): void {
    this.sheet
      .open<ShareSheetComponent, { options: string[] }, string>(
        ShareSheetComponent,
        {
          data: { options: ["Email", "Copy link"] },
        },
      )
      .afterDismissed()
      .subscribe((choice) => console.log("Chosen:", choice));
  }
}
```

## 67: How do you change the default tooltip delays for the whole app?

Provide `MAT_TOOLTIP_DEFAULT_OPTIONS` with `showDelay` and `hideDelay` values in milliseconds. Each `matTooltip` uses those delays unless you override them on that element. This is a small, global setting and does not change the look of the tooltip.

```ts
import { ApplicationConfig } from "@angular/core";
import { MAT_TOOLTIP_DEFAULT_OPTIONS } from "@angular/material/tooltip";

export const appConfig: ApplicationConfig = {
  providers: [
    {
      provide: MAT_TOOLTIP_DEFAULT_OPTIONS,
      useValue: { showDelay: 300, hideDelay: 0 },
    },
  ],
};
```

## 68: How do you set default options for every dialog?

Provide `MAT_DIALOG_DEFAULT_OPTIONS`. The object takes the same fields as `MatDialogConfig`, such as `autoFocus` and `restoreFocus`. A config passed to `MatDialog.open` overrides the defaults for that one dialog.

```ts
import { ApplicationConfig } from "@angular/core";
import { MAT_DIALOG_DEFAULT_OPTIONS } from "@angular/material/dialog";

export const appConfig: ApplicationConfig = {
  providers: [
    {
      provide: MAT_DIALOG_DEFAULT_OPTIONS,
      useValue: { autoFocus: "first-tabbable" },
    },
  ],
};
```

## 69: How do you pass data into a dialog and get a result back?

Pass the data in the `data` field of the config. The dialog component reads it with `inject(MAT_DIALOG_DATA)`. The dialog closes with `dialogRef.close(value)`, and the caller reads that value from `afterClosed()`. Type the data and the result with the generic parameters of `MatDialog.open` to get compile-time checks.

```ts
import { Component, inject } from "@angular/core";
import { MAT_DIALOG_DATA, MatDialogRef } from "@angular/material/dialog";
import { MatButton } from "@angular/material/button";

export interface ConfirmData {
  name: string;
}

@Component({
  selector: "app-confirm-dialog",
  imports: [MatButton],
  template: `
    <h2 mat-dialog-title>Delete {{ data.name }}?</h2>
    <mat-dialog-actions>
      <button mat-button (click)="ref.close(false)">Cancel</button>
      <button mat-flat-button (click)="ref.close(true)">Delete</button>
    </mat-dialog-actions>
  `,
})
export class ConfirmDialogComponent {
  readonly data = inject<ConfirmData>(MAT_DIALOG_DATA);
  readonly ref =
    inject<MatDialogRef<ConfirmDialogComponent, boolean>>(MatDialogRef);
}
```

## 70: How do you set the position of a snack bar?

Set `horizontalPosition` and `verticalPosition` in the `MatSnackBarConfig` object. The horizontal values are `start`, `center`, `end`, `left` and `right`. The vertical values are `top` and `bottom`. The `start` and `end` values follow the text direction, which helps with right-to-left layouts.

```ts
this.snackBar.open("Uploaded", "OK", {
  horizontalPosition: "end",
  verticalPosition: "top",
  duration: 3000,
});
```

## 71: How do you pass custom data to a snack bar component?

Use `MAT_SNACK_BAR_DATA` in the component that the snack bar displays. The data is set in the snack bar config. Use this when the built-in message and action are not enough, for example when the snack bar needs a link and an icon.

```ts
import { Component, inject } from "@angular/core";
import { MAT_SNACK_BAR_DATA } from "@angular/material/snack-bar";

@Component({
  selector: "app-upload-snack",
  template: `<span>{{ data.message }}</span>`,
})
export class UploadSnackComponent {
  readonly data = inject<{ message: string }>(MAT_SNACK_BAR_DATA);
}
```

## 72: How do you change the paginator labels for another language?

Extend `MatPaginatorIntl` and provide your subclass in place of the default. The class holds the label strings and a `changes` stream. Set the new labels and emit on `changes` so the paginator updates on the page. This is the supported way to translate paginator text.

```ts
import { Injectable } from "@angular/core";
import { MatPaginatorIntl } from "@angular/material/paginator";

@Injectable()
export class GeorgianPaginatorIntl extends MatPaginatorIntl {
  override itemsPerPageLabel = "ელემენტი გვერდზე";
}
```

Register it with `{ provide: MatPaginatorIntl, useClass: GeorgianPaginatorIntl }` in the providers of the component or the app. Emit on `changes` after you change a label at runtime.

## 73: How do you sort a mat-table with MatSort?

Put the `matSort` directive on the table's container, add `mat-sort-header` to the header cells, and assign the sort to the data source. `MatTableDataSource.sort` takes the `MatSort` instance. The sort happens in the client, and the data source reorders its rows when the header changes.

```ts
import { AfterViewInit, Component, ViewChild, inject } from "@angular/core";
import { MatSort, MatSortModule } from "@angular/material/sort";
import { MatTableDataSource, MatTableModule } from "@angular/material/table";

@Component({
  selector: "app-people-table",
  imports: [MatTableModule, MatSortModule],
  templateUrl: "./people-table.html",
})
export class PeopleTableComponent implements AfterViewInit {
  readonly dataSource = new MatTableDataSource<{ name: string; age: number }>(
    [],
  );
  @ViewChild(MatSort) sort!: MatSort;

  ngAfterViewInit(): void {
    this.dataSource.sort = this.sort;
  }
}
```

## 74: How do you filter rows in a MatTableDataSource?

Set the `filter` property to a string. The data source runs the `filterPredicate` on each row and keeps the rows that match. The default predicate searches all the string values of a row. To limit the search, replace `filterPredicate` with your own function.

```ts
this.dataSource.filterPredicate = (row, filter) =>
  row.name.toLowerCase().includes(filter.trim().toLowerCase());
this.dataSource.filter = "ann";
```

## 75: How do you connect a paginator to a MatTableDataSource?

Assign the `MatPaginator` instance to the `paginator` property of the data source. The data source then slices the rows to the current page and updates the paginator's total. Read the paginator from a view query, and set it after the view is created.

```ts
import { AfterViewInit, Component, ViewChild } from "@angular/core";
import { MatPaginator } from "@angular/material/paginator";
import { MatTableDataSource } from "@angular/material/table";

@Component({
  selector: "app-list",
  imports: [MatPaginatorModule, MatTableModule],
  templateUrl: "./list.html",
})
export class ListComponent implements AfterViewInit {
  readonly dataSource = new MatTableDataSource<string>([]);
  @ViewChild(MatPaginator) paginator!: MatPaginator;

  ngAfterViewInit(): void {
    this.dataSource.paginator = this.paginator;
  }
}
```

## 76: How do you sort on a nested property in a MatTableDataSource?

The default sort reads a property with the column's name. For a nested value, set the `sortingDataAccessor` function on the data source. It returns the value to compare for each row and column. Return a number or a string, and handle `null` values so they sort last.

```ts
this.dataSource.sortingDataAccessor = (row, column) => {
  switch (column) {
    case "city":
      return row.address.city;
    default:
      return (row as unknown as Record<string, string | number>)[column];
  }
};
```

## 77: How do you choose the active tab from code?

Bind `selectedIndex` on `mat-tab-group` to a signal or property. Change the value to switch tabs. The `selectedTabChange` output tells you when the user changes the tab. Keep the index in sync with the route if the tabs need deep links.

```html
<mat-tab-group
  [selectedIndex]="activeTab()"
  (selectedTabChange)="activeTab.set($event.index)"
>
  <mat-tab label="One">First</mat-tab>
  <mat-tab label="Two">Second</mat-tab>
</mat-tab-group>
```

## 78: How do you show a different text for each option in an autocomplete?

Set the `displayWith` input on `mat-autocomplete`. The function takes the option value and returns the string that goes in the input. Use this when the option value is an object, such as a user, and the input should show the name.

```html
<mat-autocomplete #auto="matAutocomplete" [displayWith]="displayName">
  @for (user of users(); track user.id) {
  <mat-option [value]="user">{{ user.name }}</mat-option>
  }
</mat-autocomplete>
```

```ts
displayName(user: { name: string } | null): string {
  return user?.name ?? '';
}
```

## 79: How do you make mat-select compare objects correctly in a reactive form?

Set the `compareWith` input. Angular compares values with `===` by default, so two equal objects from different requests do not match. The function you pass must return `true` when two values refer to the same option, usually by comparing an `id` field.

```html
<mat-select [formControl]="owner" [compareWith]="sameId">
  @for (u of users; track u.id) {
  <mat-option [value]="u">{{ u.name }}</mat-option>
  }
</mat-select>
```

```ts
sameId = (a: { id: number } | null, b: { id: number } | null): boolean =>
  a?.id === b?.id;
```

## 80: How do you change when a form field shows its error?

Provide your own `ErrorStateMatcher` class. The default matcher returns true when the control is invalid and either touched or the form was submitted. Your matcher can show errors on every change, or only after the form is submitted. Provide it on the component that holds the form, so it applies only there.

```ts
import { Component } from "@angular/core";
import { ErrorStateMatcher } from "@angular/material/core";
import {
  FormControl,
  FormGroupDirective,
  NgForm,
  ReactiveFormsModule,
  Validators,
} from "@angular/forms";

export class DirtyErrorMatcher implements ErrorStateMatcher {
  isErrorState(
    control: FormControl | null,
    form: FormGroupDirective | NgForm | null,
  ): boolean {
    return !!control && control.invalid && (control.dirty || !!form?.submitted);
  }
}

@Component({
  selector: "app-signup",
  imports: [ReactiveFormsModule],
  providers: [{ provide: ErrorStateMatcher, useClass: DirtyErrorMatcher }],
  template: `<input [formControl]="email" />`,
})
export class SignupComponent {
  readonly email = new FormControl("", [Validators.required, Validators.email]);
}
```

## 81: How do you build a date range picker?

Use `mat-date-range-input` with two `input` children, one marked `matStartDate` and one marked `matEndDate`. Add a `mat-date-range-picker` and link it with the `matDatepicker` attribute on the range input. The result is a range object with a start and an end date.

```html
<mat-form-field>
  <mat-label>Trip dates</mat-label>
  <mat-date-range-input [rangePicker]="range">
    <input matStartDate placeholder="Start" />
    <input matEndDate placeholder="End" />
  </mat-date-range-input>
  <mat-datepicker-toggle matIconSuffix [for]="range"></mat-datepicker-toggle>
  <mat-date-range-picker #range></mat-date-range-picker>
</mat-form-field>
```

## 82: How do you use Luxon, Moment or date-fns instead of native dates?

Install the matching adapter package from the `@angular/material` group, such as `@angular/material-luxon-adapter`, `@angular/material-moment-adapter` or `@angular/material-date-fns-adapter`. Provide its adapter and the `MAT_DATE_FORMATS` for that library. The date picker then reads and writes the library's date type instead of `Date`.

The pattern is the same for every adapter. You provide the adapter class from the package under the `DateAdapter` token, and you provide your own format object under `MAT_DATE_FORMATS`. Check the adapter package's README for its exact class name and any options it needs, because those names are not part of the core package.

```ts
import { ApplicationConfig } from "@angular/core";
import { MAT_DATE_FORMATS } from "@angular/material/core";

export const MY_DATE_FORMATS = {
  parse: { dateInput: "d/M/yyyy" },
  display: { dateInput: "d/M/yyyy", monthYearLabel: "LLL yyyy" },
};

export const appConfig: ApplicationConfig = {
  providers: [{ provide: MAT_DATE_FORMATS, useValue: MY_DATE_FORMATS }],
};
```

## 83: How do you set the locale for the date picker?

Provide the `MAT_DATE_LOCALE` token with a locale string such as `de-DE`. The native date adapter uses that locale for the month names and the first day of the week. Set it once in the app providers so every picker follows the same language.

```ts
import { ApplicationConfig } from "@angular/core";
import { MAT_DATE_LOCALE } from "@angular/material/core";

export const appConfig: ApplicationConfig = {
  providers: [{ provide: MAT_DATE_LOCALE, useValue: "de-DE" }],
};
```

## 84: How do you use mat-timepicker?

Put the `matTimepicker` directive on an input and point it at a `mat-timepicker` element. Add a `mat-timepicker-toggle` for the clock button. The `MAT_TIMEPICKER_CONFIG` injection token holds shared timepicker defaults, so provide it in the app config when you want the same behavior everywhere.

```html
<mat-form-field>
  <input matInput [matTimepicker]="tp" placeholder="Start time" />
  <mat-timepicker-toggle matIconSuffix [for]="tp"></mat-timepicker-toggle>
</mat-form-field>
<mat-timepicker #tp></mat-timepicker>
```

## 85: How do you build a flat tree with MatTreeFlatDataSource?

A flat tree keeps every node in one array and computes indentation from a level value. You provide a `MatTreeFlattener` with a transformer, a level function, an expandable check and a children getter. Then you pass the flattener and the source data to `MatTreeFlatDataSource`. The tree uses the `treeControl` to open and close nodes.

```ts
import { Component } from "@angular/core";
import { FlatTreeControl } from "@angular/cdk/tree";
import {
  MatTreeFlatDataSource,
  MatTreeFlattener,
  MatTreeModule,
} from "@angular/material/tree";

interface FileNode {
  name: string;
  children?: FileNode[];
}
interface FlatNode {
  name: string;
  level: number;
  expandable: boolean;
}

@Component({
  selector: "app-file-tree",
  imports: [MatTreeModule],
  templateUrl: "./file-tree.html",
})
export class FileTreeComponent {
  readonly treeControl = new FlatTreeControl<FlatNode>(
    (n) => n.level,
    (n) => n.expandable,
  );

  private readonly flattener = new MatTreeFlattener<FileNode, FlatNode>(
    (node, level) => ({
      name: node.name,
      level,
      expandable: !!node.children?.length,
    }),
    (n) => n.level,
    (n) => n.expandable,
    (node) => node.children ?? [],
  );

  readonly dataSource = new MatTreeFlatDataSource(
    this.treeControl,
    this.flattener,
  );
  data: FileNode[] = [];
}
```

## 86: How do you accept chips typed into an input?

Use `mat-chip-grid` with a `matChipInput` element. Set `matChipInputFor` to the grid, and listen to `matChipInputTokenEnd` to add a chip. Each separator key, such as Enter or comma, emits the token. Clear the input after you add the value.

```html
<mat-form-field>
  <mat-chip-grid #grid>
    @for (tag of tags(); track tag) {
    <mat-chip-row (removed)="remove(tag)"
      >{{ tag }}
      <button matChipRemove aria-label="Remove {{ tag }}">
        <mat-icon>cancel</mat-icon>
      </button>
    </mat-chip-row>
    }
  </mat-chip-grid>
  <input
    placeholder="New tag"
    [matChipInputFor]="grid"
    [matChipInputSeparatorKeyCodes]="[13, 188]"
    (matChipInputTokenEnd)="add($event.value)"
  />
</mat-form-field>
```

## 87: How do you write a harness-based test for a button?

Create a `TestbedHarnessEnvironment` from the component fixture, then ask it for a `MatButtonHarness` filtered by its text. The harness clicks the button and waits for Angular to stabilize, so you do not call `detectChanges` yourself. Harnesses hide the DOM, so the test keeps working when the markup changes.

```ts
import { TestBed } from "@angular/core/testing";
import { TestbedHarnessEnvironment } from "@angular/cdk/testing/testbed";
import { MatButtonHarness } from "@angular/material/button/testing";
import { SaveComponent } from "./save.component";

it("clicks the save button", async () => {
  const fixture = TestBed.createComponent(SaveComponent);
  const loader = TestbedHarnessEnvironment.loader(fixture);
  const button = await loader.getHarness(
    MatButtonHarness.with({ text: "Save" }),
  );
  await button.click();
});
```

## 88: How do you test a mat-select with a harness?

Get a `MatSelectHarness` from the loader. Call `open()` to show the panel, `getOptions()` to read the list, and `clickOptions()` to pick one by text. The harness also has `getValueText()` to read the displayed value, which is the easiest assertion for a select.

```ts
const select = await loader.getHarness(MatSelectHarness);
await select.open();
await select.clickOptions({ text: "Germany" });
expect(await select.getValueText()).toBe("Germany");
```

## 89: How do you test a dialog that opens in the overlay?

The dialog is not inside the fixture's DOM, so use the document root loader. Call `TestbedHarnessEnvironment.documentRootLocatorFactory()` to get a loader for the whole document. Then ask for a `MatDialogHarness` from that loader. You can read its title with `getTitleText()` and close it with `close()`.

```ts
const documentLoader = TestbedHarnessEnvironment.documentRootLocatorFactory();
const dialog = await documentLoader.getHarness(MatDialogHarness);
expect(await dialog.getTitleText()).toBe("Delete report.pdf?");
await dialog.close();
```

## 90: How do you check the text of a snack bar in a test?

Get a `MatSnackBarHarness` from the document root loader, because the snack bar is in the overlay. Use `getMessage()` for the text, `hasAction()` to check for the action button and `dismissWithAction()` to press it.

```ts
const snack =
  await TestbedHarnessEnvironment.documentRootLocatorFactory().getHarness(
    MatSnackBarHarness,
  );
expect(await snack.getMessage()).toBe("Changes saved");
await snack.dismissWithAction();
```

## 91: How do you assert the rows of a mat-table in a test?

Get a `MatTableHarness` from the loader. Call `getRows()` for the body rows, and `getCellTextByIndex()` to read the text of each row. Use `getCellTextByColumnName()` when the column name is more stable than its position. The table harness does not depend on the cell markup, so it survives template changes.

```ts
const table = await loader.getHarness(MatTableHarness);
const rows = await table.getCellTextByIndex();
expect(rows[0]).toEqual(["Ann", "31"]);
```

## 92: How do you set the value of an input in a harness test?

Use `MatInputHarness.setValue`. The harness focuses the input, clears it and types the new value, which fires the same events a user would. Then call `getValue()` to check the result. Avoid setting `nativeElement.value` yourself, because the form control may not see the change.

```ts
const input = await loader.getHarness(
  MatInputHarness.with({ selector: '[name="email"]' }),
);
await input.setValue("ann@example.com");
expect(await input.getValue()).toBe("ann@example.com");
```

## 93: How do you check the state of a checkbox in a test?

Get a `MatCheckboxHarness` and read `isChecked()`, `isIndeterminate()` and `isDisabled()`. Call `check()`, `uncheck()` or `toggle()` to change it. The harness reads the state from the rendered class and the native input, so it matches what a user sees.

```ts
const box = await loader.getHarness(
  MatCheckboxHarness.with({ label: "Accept" }),
);
await box.check();
expect(await box.isChecked()).toBeTrue();
```

## 94: What is MatIconTestingModule for?

`MatIconTestingModule` replaces the real icon registry with a version that does not load SVG files over HTTP. Use it in unit tests that render `mat-icon` with `svgIcon`, so the test does not need a server. Import it in the test module next to the component under test.

```ts
TestBed.configureTestingModule({
  imports: [MyComponent, MatIconTestingModule],
});
```

## 95: How do you test code that uses MatDialog without opening a real dialog?

Provide a mock `MatDialog` in the test module. Replace the `open` method with a spy that returns an object with an `afterClosed()` observable. This keeps the test fast and checks only that the component opens the dialog with the right data.

```ts
const dialogSpy = jasmine.createSpyObj("MatDialog", ["open"]);
dialogSpy.open.and.returnValue({ afterClosed: () => of(true) });

TestBed.configureTestingModule({
  imports: [DeleteButtonComponent],
  providers: [{ provide: MatDialog, useValue: dialogSpy }],
});
```

## 96: How do you use a density scale only for one part of a page?

Include `mat.theme` with a `density` value inside a selector for that part. The generated custom properties apply to the components below the selector. This works because density is written as CSS custom properties, not as a global setting. Keep the base theme on `html` and add a narrower include for the dense area.

```scss
@use "@angular/material" as mat;

.data-grid-area {
  @include mat.theme(
    (
      density: (
        scale: -2,
      ),
    )
  );
}
```

## 97: How do you style a Material component from your own stylesheet?

Prefer the theme and the `--mat-sys-` custom properties, not the component's internal class names. Set a token on a container, and the components below it pick the value up. If you must target a component, use its host element selector and set `ViewEncapsulation.None` only in a global file. Avoid selectors that depend on internal class names of a component, because those are not public API.

```scss
.checkout {
  --mat-sys-primary: #0b57d0;
}
```

## 98: How do you add accessible labels to icon-only buttons?

Put an `aria-label` on the button, because `mat-icon` text is not read by screen readers. Use a clear verb, such as "Open menu" or "Delete row". If the button shows a tooltip, the `matTooltip` gives sighted users the same hint.

```html
<button mat-icon-button aria-label="Open menu" matTooltip="Open menu">
  <mat-icon>menu</mat-icon>
</button>
```

## 99: How do you switch a sidenav from over to side on large screens?

Use `BreakpointObserver` from the CDK in the component. Map its result to the `mode` value of `mat-sidenav`, and set `opened` at the same time. This keeps the layout correct without a page reload when the window resizes.

```ts
import { Component, inject, signal } from "@angular/core";
import { BreakpointObserver, Breakpoints } from "@angular/cdk/layout";
import { toSignal } from "@angular/core/rxjs-interop";
import { map } from "rxjs";
import { MatSidenavModule } from "@angular/material/sidenav";

@Component({
  selector: "app-shell",
  imports: [MatSidenavModule],
  templateUrl: "./shell.html",
})
export class ShellComponent {
  private readonly breakpoints = inject(BreakpointObserver);
  readonly isWide = toSignal(
    this.breakpoints.observe(Breakpoints.Web).pipe(map((r) => r.matches)),
    { initialValue: false },
  );
  readonly mode = signal<"over" | "side">("over");
}
```

## 100: How do you keep a mat-table fast when it has thousands of rows?

Use a paginator so the table renders one page at a time, which is the simplest fix. For large lists, use the `recycleRows` attribute on `mat-table`. It reuses row elements as the user scrolls, so the DOM stays small. Pair it with a virtual scroll viewport from the CDK when you need a fixed height.

```html
<table mat-table [dataSource]="rows" recycleRows></table>
```

# Advanced Questions (101-150)

## 101: How do Material components get their styles at runtime?

Angular Material components use two kinds of CSS. The structural styles describe layout and states, and the library adds them once per app when a component first needs them. The theme values come from the CSS custom properties that the `mat.theme` mixin writes on your root element. Because the components read those properties, one theme can restyle every component without a separate stylesheet per component.

## 102: Why does @angular/material declare sideEffects: false?

The flag tells bundlers that importing a module does not run code that must be kept. Each entry point is pure, so a build can drop components you never import. Combined with standalone imports, this keeps the bundle small. The flag does not help the prebuilt CSS files, which are global, so import only one theme.

## 103: What do the MAT config tokens, such as MAT_BUTTON_CONFIG, do?

The `MAT_*_CONFIG` tokens set library defaults for a component family. The package exports tokens such as `MAT_BUTTON_CONFIG`, `MAT_CARD_CONFIG`, `MAT_INPUT_CONFIG`, `MAT_SELECT_CONFIG` and `MAT_TABS_CONFIG`. You provide a partial config object in the root injector. A component reads the token when it is created, so a change after creation has no effect on existing instances.

## 104: How does MAT_RIPPLE_GLOBAL_OPTIONS affect the whole app?

It is an injection token for global ripple behavior. You provide it in the root injector to turn ripples off for the whole app or to change their defaults. Use it for kiosk screens or for reduced motion preferences. Components that set their own ripple settings still use their own values.

```ts
import { ApplicationConfig } from "@angular/core";
import { MAT_RIPPLE_GLOBAL_OPTIONS } from "@angular/material/core";

export const appConfig: ApplicationConfig = {
  providers: [
    { provide: MAT_RIPPLE_GLOBAL_OPTIONS, useValue: { disabled: true } },
  ],
};
```

## 105: How do the Material components handle Angular animations?

Several Material parts use Angular's animation system, such as overlays, expansion panels and snack bars. The package exports a `MATERIAL_ANIMATIONS` token and a set of internal helpers that read whether animations are enabled. Test setups usually switch animations off with Angular's no-op animations provider, and the components then skip the transition. Check the package exports before you depend on those helpers in app code, because only the documented public API is stable.

## 106: How do you make a Material app work with zoneless change detection?

Material components work in apps that run without zone.js. Your own code is responsible for telling Angular when state changes, so the rule is the same as for any Angular component. Use signals for data that drives a Material component, such as a table's `data` or a dialog's `open` flag. Keep event handlers in templates so Angular schedules a render after each user action.

```ts
import { Component, signal } from "@angular/core";
import { MatButton } from "@angular/material/button";

@Component({
  selector: "app-counter",
  imports: [MatButton],
  template: `<button mat-flat-button (click)="count.update((n) => n + 1)">
    {{ count() }}
  </button>`,
})
export class CounterComponent {
  readonly count = signal(0);
}
```

## 107: How do you use MatTableDataSource with signals?

`MatTableDataSource` is a class that emits its data through a `BehaviorSubject`-style stream. Keep the data source in a field, and feed it new rows with `data` after you read a signal. The clean pattern is to hold the rows in a signal, and call `dataSource.data = rows()` in an `effect`. Avoid rebuilding the data source on every change, because that resets the sort and page state.

```ts
import { Component, effect, signal } from "@angular/core";
import { MatTableDataSource, MatTableModule } from "@angular/material/table";

@Component({
  selector: "app-orders",
  imports: [MatTableModule],
  templateUrl: "./orders.html",
})
export class OrdersComponent {
  readonly rows = signal<{ id: number; total: number }[]>([]);
  readonly dataSource = new MatTableDataSource<{ id: number; total: number }>(
    [],
  );

  constructor() {
    effect(() => {
      this.dataSource.data = this.rows();
    });
  }
}
```

## 108: What is the cost of a large mat-table without paging or recycling?

Each row creates DOM nodes and bindings, so a table with thousands of rows slows down on render and on scroll. The table itself is fast, but the DOM is the cost. The fix is to page the data, use `recycleRows` to reuse row elements, or put the table in a CDK virtual scroll viewport. Measure with the browser performance panel before you pick one.

## 109: How do you make Material work with server-side rendering?

Material works with Angular SSR, because its components render to plain HTML. The risk is in code that touches `window`, `document` or the overlay container during the server render. Guard that code with `isPlatformBrowser`, and check the icon URLs, because `mat-icon` loads SVG files over HTTP. Use `MAT_ICON_LOCATION` when the server needs an absolute base for those URLs.

## 110: What is the risk of bypassSecurityTrustResourceUrl when you register icons?

It tells Angular that a URL is safe, so no sanitization happens. An attacker who can change the URL can load a hostile resource. Use it only for a URL you control, such as a file in your own `assets` folder. Never pass a URL from user input or from a query string to `addSvgIcon`.

## 111: How do you keep the sanitizer happy when you show user-supplied HTML in Material components?

Do not bypass the sanitizer for user HTML. Pass the text through interpolation, which escapes it, and use `mat-hint` or `mat-error` with plain text. If you must render rich text, sanitize it on the server or with a dedicated library before it reaches the template. Material does not parse HTML for you.

## 112: How do you meet WCAG contrast rules with the Material theme?

The theme generates a tonal palette, and the color roles pair foreground and background colors on purpose. Keep those pairs when you override a token, and check the result with a contrast checker. The `strong-focus-indicators` mixin adds a thicker focus outline when the design needs a stronger cue. Test the color scheme in dark mode too, because the same palette maps to different values.

## 113: How does Material handle keyboard navigation in components?

The CDK provides the keyboard model. `mat-select`, `mat-tab-group`, `mat-menu`, `mat-tree` and `mat-chip-listbox` use arrow keys, Home and End, and type-ahead. Components set the ARIA roles and states they need. Your job is to give each control an accessible name with `aria-label` or a visible `mat-label`, and to keep the focus order in the DOM order.

## 114: How does the focus trap work in a MatDialog?

The dialog uses the CDK focus trap, so Tab and Shift Tab stay inside the dialog while it is open. The `autoFocus` option sets which element gets focus when it opens, and `restoreFocus` returns focus to the trigger when it closes. Set `autoFocus` to a specific target when the first field is not the right starting point.

## 115: How do you migrate a project from Material Design 2 theming to the M3 API?

Replace the M2 `mat.m2-define-light-theme` call with the M3 `mat.theme` mixin. The M3 config takes `color`, `typography` and `density` keys, and the palette goes in the `primary` key as one of the `$name-palette` variables. The M2 functions still exist under the `m2-` prefix, so you can keep old component styles working while you move the rest of the app. Check each M2 function name in the package's `core/m2` folder before you copy it, because the M2 surface is larger than the M3 one.

```scss
@use "@angular/material" as mat;

html {
  @include mat.theme(
    (
      color: (
        primary: mat.$azure-palette,
        theme-type: light,
      ),
    )
  );
}
```

## 116: What changed in the v22 ng update migration?

Running `ng update @angular/material` triggers the `migration-v22` entry from the package. The migration name shows it targets version 22. In the 22.3.5 tarball, the migration data tables are empty, so the schematic mostly bumps versions and does not rewrite your templates. Read the release notes for the breaking changes, and run your tests after the update.

## 117: How do you update Material together with the CDK?

Update `@angular/material` and `@angular/cdk` to the same version, because the package declares the CDK as an exact peer. The package group in `ng update` lists both names, along with `@angular/aria`, `@angular/cdk-experimental` and the date adapters. Run the update from the same command so the Angular CLI keeps the versions in step.

```bash
ng update @angular/core @angular/cli
ng update @angular/material @angular/cdk
```

## 118: Why does a Material component render an empty or wrong size after the theme change?

The component reads its density and typography from CSS custom properties. If the theme include is inside a container that the component does not inherit from, the values are missing. Check that the `mat.theme` include is on `html`, or on a parent of the component. Density changes also need the component to re-render, so reload the page after you change the scale during development.

## 119: How do you add a custom component token to a Material component?

Use the component's token mixin to write values under a component prefix, or set a system token that the component reads as a fallback. The fallback is part of the CSS variable chain, so a component token wins when it is set. Keep custom tokens to a small set, and test them in both light and dark mode.

## 120: How do you use the custom density values for one component only?

Put the density include on a wrapper element that holds only that component. The component inherits the density through its CSS custom properties. Avoid changing the root density, because it affects every component on the page. This is the approach for a dense table inside a page with normal spacing.

## 121: What does MatSortHeaderIntl do?

`MatSortHeaderIntl` is an injectable class that holds the text the sort header uses for screen readers. It exposes a `changes` stream that notifies the header when a label changes. Extend it and provide your subclass when the labels need translation, and emit on `changes` after you update them.

## 122: How do you localize the date picker's month and year labels?

Extend `MatDatepickerIntl` and override the label strings, such as `calendarLabel`, `openCalendarLabel`, `prevMonthLabel` and `nextMonthLabel`. Provide your subclass in the app or component providers. Emit on `changes` after updating the labels. This is separate from the date format, which you set with `MAT_DATE_FORMATS`.

## 123: How do you reduce the size of the Material styles in the bundle?

Include only the themes and components your app uses. Use the `all-component-themes` mixin only when you need every component, and include component-specific theme mixins otherwise. Use one prebuilt theme file and do not load several. Check the output size with the bundle analyzer after each change.

## 124: How do you test a theme change without a full rebuild?

Use `mat.theme` values from a CSS custom property override in the browser devtools. Each token is a CSS variable, so changing it in the browser shows the effect at once. Move the settled values back into the Sass config after you check them. This is faster than rebuilding the app for each color test.

## 125: What is the role of MatDrawerContainer and its content element in a layout?

The container creates a flex layout and tracks the drawer state. The content element holds the page and resizes when a drawer opens in `push` or `side` mode. In `over` mode the content does not resize, and the drawer covers it. The container also gives you the backdrop and the keyboard close behavior.

## 126: How does the CDK overlay decide the stacking order of Material popups?

Dialogs, menus, selects, tooltips and snack bars all render into the CDK overlay container, which is a single element appended to the end of the body. Each overlay gets its own pane, and newer overlays stack above older ones in creation order. If your own fixed header uses a higher z-index than the overlay container, the popups appear under it. Fix that in your layout CSS, not with a global z-index override on the Material classes.

## 127: How do you change how a menu or select behaves when the page scrolls?

Provide a scroll strategy factory with the token for that component. Examples are `MAT_MENU_SCROLL_STRATEGY`, `MAT_SELECT_SCROLL_STRATEGY` and `MAT_TOOLTIP_SCROLL_STRATEGY`. The factory returns a CDK `ScrollStrategy`, such as a block or reposition strategy. Keep the choice per component family, because a strategy that suits a select can be wrong for a tooltip.

## 128: How do you render custom content inside a mat-menu?

Wrap the content in an `ng-template` with the `matMenuContent` attribute, and pass it to the menu. The template renders inside the menu panel when the menu opens. Use this when you need a form or a custom list in a menu, and not a plain list of `mat-menu-item` elements.

```html
<button mat-button [matMenuTriggerFor]="filters">Filters</button>
<mat-menu #filters="matMenu">
  <ng-template matMenuContent>
    <div class="filter-panel">Custom content</div>
  </ng-template>
</mat-menu>
```

## 129: How do you write a custom harness for your own component?

Extend `ComponentHarness` from the CDK testing package. Set a static `hostSelector` that matches your component's tag, and expose async methods for the actions and the reads. Inside the harness, use `this.locatorFor()` to find Material harnesses, such as `MatButtonHarness`, so your harness does not depend on their DOM.

```ts
import { ComponentHarness } from "@angular/cdk/testing";
import { MatButtonHarness } from "@angular/material/button/testing";

export class CheckoutHarness extends ComponentHarness {
  static hostSelector = "app-checkout";

  private readonly placeOrder = this.locatorFor(
    MatButtonHarness.with({ text: "Place order" }),
  );

  async submit(): Promise<void> {
    await (await this.placeOrder()).click();
  }
}
```

## 130: How do filters work in HarnessPredicate.with()?

Each harness class has a static `with` method that builds a `HarnessPredicate`. The predicate holds the filter options, such as `text`, `selector` or `label`, and the loader matches them against the rendered elements. The filter runs in the test, so the match happens after Angular has updated the DOM. Chain predicates with `add` when you need a stricter match, such as an option inside a given select.

```ts
const save = await loader.getHarness(MatButtonHarness.with({ text: /save/i }));
```

## 131: How do you use the harnesses in a Jest or a Vitest test?

The `TestbedHarnessEnvironment` does not depend on Jasmine. You create the loader from the fixture the same way in any runner that supports Angular's `TestBed`. The harness methods return promises, so use `await` in every step. Keep the `TestBed` setup in the runner's `beforeEach`, because harnesses need a fixture from it.

## 132: How do you make a custom input work with mat-form-field?

Make your component extend `MatFormFieldControl` and provide it under the same token. The form field reads the state from the control: `id`, `focused`, `empty`, `shouldLabelFloat`, `required`, `disabled` and `errorState`. It also listens to `stateChanges` so it updates when your control changes. Then the label, the hint and the error text work like they do on a native input.

```ts
import { Component, Input, inject } from "@angular/core";
import { MatFormFieldControl } from "@angular/material/form-field";
import { Subject } from "rxjs";

@Component({
  selector: "app-tag-input",
  providers: [{ provide: MatFormFieldControl, useExisting: TagInputComponent }],
  template: `<input [id]="id" />`,
})
export class TagInputComponent extends MatFormFieldControl<string> {
  readonly id = "tag-input-" + Math.random().toString(36).slice(2);
  readonly stateChanges = new Subject<void>();
  override readonly controlType = "tag-input";
  focused = false;
  empty = true;
  shouldLabelFloat = false;
  required = false;
  disabled = false;
  errorState = false;
  override value: string | null = null;
  setDescribedByIds(): void {}
  onContainerClick(): void {}
}
```

The example shows the members the form field reads. A real control also implements `ControlValueAccessor` to work with forms.

## 133: How does a mat-form-field find its control?

The form field queries its content for a `MatFormFieldControl`. The matching directive or component is the one the field uses for the label, the outline and the error state. Only one control is allowed per form field. If the query finds none, the field shows the content without the control states.

## 134: How do you make a mat-form-field react to Signal Forms?

Bind the control inside the form field with the `[formField]` directive from `@angular/forms/signals`. `matInput` and the other Material controls expose the bound field through the `ngField` member of `MatFormFieldControl`, so `mat-form-field` can read its state without an `NgControl`. Validation rules live in the schema function you pass to `form()`, and you show messages by reading the field's `errors()` signal.

```ts
import { Component, signal } from "@angular/core";
import { form, FormField, required } from "@angular/forms/signals";
import { MatFormFieldModule } from "@angular/material/form-field";
import { MatInputModule } from "@angular/material/input";

@Component({
  selector: "app-profile-form",
  imports: [FormField, MatFormFieldModule, MatInputModule],
  template: `
    <mat-form-field>
      <mat-label>Name</mat-label>
      <input matInput [formField]="profile.name" />
      @for (error of profile.name().errors(); track error.kind) {
        <mat-error>{{ error.message }}</mat-error>
      }
    </mat-form-field>
  `,
})
export class ProfileForm {
  readonly model = signal({ name: "" });
  readonly profile = form(this.model, (path) => {
    required(path.name, { message: "Name is required" });
  });
}
```

## 135: How do you keep a large mat-select fast when it has thousands of options?

Do not render thousands of `mat-option` elements at once. Use a CDK virtual scroll viewport inside a custom panel, or filter the list with a `mat-autocomplete` so only matches render. Keep the option values stable with `trackBy` on the `@for` loop. Measure the open time in the browser performance panel after each change.

## 136: How does hydration affect Material components in an SSR app?

Material components render to static HTML on the server, and the client hydrates them. A component that reads browser-only values during its first render can mismatch the server HTML. Keep the first render deterministic, and move browser-only reads into `afterNextRender`. Test the page with hydration enabled and look for console warnings about mismatched nodes.

## 137: How do you prevent XSS when a table cell shows user content?

Interpolate the value with `{{ }}`, which Angular escapes. Do not use `[innerHTML]` for user data. If a cell must show HTML, sanitize it first with a library that you trust, and keep the result out of the `bypassSecurityTrust` calls. The `mat-table` template has no special handling for HTML, so the cell template is the place to be careful.

## 138: What do you check after ng update @angular/material to 22?

Build the app and run every test. Look for compile errors from removed Sass functions, and for theme warnings about duplicate includes. Check that `@angular/cdk` is on the same version. Run the harness tests, because they catch changed DOM and changed behavior. Read the release notes for the breaking changes, since the migration data tables in the 22.3.5 tarball are empty.

## 139: How do you avoid duplicate theme warnings when you include the theme twice?

The theme writes the same CSS custom properties when you include it more than once, and the compiler then warns about duplicates. Include the theme once, on `html`, and use narrower includes only for the density or the color of a section. The package has a `theme-ignore-duplication-warnings` flag for the case where you know the duplication is intended. Use the flag sparingly, because it hides real mistakes.

## 140: What is the color-variants-backwards-compatibility mixin for?

It writes compatibility CSS so that color variants from the older M2 theming API keep their look after the move to M3. Include it only when your app still has templates or styles that depend on that behavior. New code should use the M3 color roles and the `color` input on components. Remove the mixin once the old templates are gone, because it adds CSS that the app no longer needs.

## 141: How do you apply a brand theme at runtime without rebuilding?

Set the `use-system-variables` key in the theme config so the generated values read CSS custom properties. Then define one class per brand on the root element that overrides those properties. Switch the class in code. The page updates at once, and you do not ship a second compiled theme.

```scss
@use "@angular/material" as mat;

html {
  @include mat.theme(
    (
      color: (
        primary: mat.$azure-palette,
        use-system-variables: true,
      ),
    )
  );
}

html.brand-rose {
  --mat-sys-primary: #b00020;
}
```

```ts
document.documentElement.classList.add("brand-rose");
```

## 142: How do you handle a long admin page with a sticky header, a table and a paginator?

Use a fixed-height container with `overflow: auto`, and put the table inside it. Set a `position: sticky` top on the `mat-header-row` cells, so the header stays visible while the rows scroll. Keep the paginator outside the scroll area so it stays at the bottom. Use a paginator for the data volume, and use `recycleRows` only if the page must show many rows at once.

## 143: How do you add a bulk-select checkbox to a table?

Use the CDK `SelectionModel` to hold the selected rows. Add a header checkbox with `indeterminate` set when some rows are selected, and a row checkbox for each row. The header toggles all rows, and each row checkbox toggles one row. Keep the model in one place, and read the selection from it when the user submits.

```ts
import { SelectionModel } from '@angular/cdk/collections';

readonly selection = new SelectionModel<{ id: number }>(true, []);

toggleAll(rows: { id: number }[]): void {
  const allSelected = rows.every((r) => this.selection.isSelected(r));
  if (allSelected) {
    this.selection.clear();
  } else {
    this.selection.select(...rows);
  }
}
```

## 144: How do you stop a dialog from closing when the user clicks outside it?

Set `disableClose` to `true` in the dialog config. The backdrop click and the Escape key then do nothing, so the user must press one of your buttons. Use this for forms with unsaved changes. Pair it with a button that asks the user to confirm before the dialog closes.

```ts
this.dialog.open(EditFormComponent, { disableClose: true });
```

## 145: How do you show a loading state inside a button?

Put a `mat-progress-spinner` inside the button and hide the label while the request runs. Set `disabled` on the button too, so the user cannot submit twice. Use a small diameter so the spinner fits the button height. Keep the text in the DOM for screen readers, and set `aria-busy` on the button while it waits.

```html
<button mat-flat-button [disabled]="saving()" [attr.aria-busy]="saving()">
  @if (saving()) {
  <mat-spinner diameter="18"></mat-spinner>
  } @else { Save }
</button>
```

## 146: How do you build a responsive dashboard with cards that change columns?

Use the CDK `BreakpointObserver` to read the viewport size, and set the number of columns in a signal. Pass the column count to a `mat-grid-list` `cols` input, or use CSS grid for the card layout. Keep the card contents the same at each size, so the DOM does not change when the layout does.

## 147: How do you handle a form that has a dialog, a select and a date picker, and must reset cleanly?

Use one `FormGroup` for the whole form, and call `reset()` on it when the dialog closes. Each Material control reads its value from the form, so the select and the date picker reset with the group. Close the overlays first, so a leftover panel does not keep a stale value. Test the reset with a harness that checks each control's value.

## 148: How do you reuse one theme across two apps in a monorepo?

Put the theme in a shared Sass file, such as `libs/ui/theme/_theme.scss`, and forward the `mat` module from it. Each app imports that file in its global styles and includes the `mat.theme` mixin on `html`. Keep the brand overrides in a separate file per app, so the shared file stays neutral. Build both apps after each theme change, because the Sass import path can differ between projects.

## 149: What should a code review check in a Material-based change?

Check that the theme is included once, on the root element, and that no component stylesheet overrides `--mat-sys-` tokens without a reason. Check that icon-only buttons have `aria-label`, that form fields have a `mat-label`, and that user content is not passed to `bypassSecurityTrust` calls. Check that tests use harnesses, not the component's internal class names. Finally, check that the Material and CDK versions match.

## 150: What is the most common mistake people make with Angular Material?

The most common mistake is writing custom CSS against the internal class names and Material's DOM structure. Those names are not public API, so a Material update can break the styles without warning. Use the theme tokens, the component inputs and the harnesses instead. The second most common mistake is including the theme more than once, which gives duplicate CSS and confusing overrides.
