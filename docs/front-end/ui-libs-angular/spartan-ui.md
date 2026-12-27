# Spartan UI Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 interview questions about Spartan UI: 50 easy, 50 moderate and 50 advanced. The answers target `@spartan-ng/brain` 1.11.3 and `@spartan-ng/cli` 1.11.3. The brain peer dependencies allow Angular 21 and 22, and Spartan's docs list Angular 22 as the current supported line.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Spartan UI, and how is it different from a classic component library like Angular Material?](#1-what-is-spartan-ui-and-how-is-it-different-from-a-classic-component-library-like-angular-material)
- [2: What are the brain and helm layers in Spartan UI?](#2-what-are-the-brain-and-helm-layers-in-spartan-ui)
- [3: What does a helm component look like in a template?](#3-what-does-a-helm-component-look-like-in-a-template)
- [4: What does "copy-in" mean for Spartan, and why does it matter?](#4-what-does-copy-in-mean-for-spartan-and-why-does-it-matter)
- [5: How do you install the Spartan CLI and set up an Angular CLI project?](#5-how-do-you-install-the-spartan-cli-and-set-up-an-angular-cli-project)
- [6: What does the init generator do?](#6-what-does-the-init-generator-do)
- [7: How do you add one component with the CLI?](#7-how-do-you-add-one-component-with-the-cli)
- [8: How do you add every Spartan component in one command?](#8-how-do-you-add-every-spartan-component-in-one-command)
- [9: What happens when you run the ui generator without a component name?](#9-what-happens-when-you-run-the-ui-generator-without-a-component-name)
- [10: What does the ui-theme generator do, and when do you run it?](#10-what-does-the-ui-theme-generator-do-and-when-do-you-run-it)
- [11: What does the info generator print?](#11-what-does-the-info-generator-print)
- [12: Why does Spartan require Tailwind CSS v4?](#12-why-does-spartan-require-tailwind-css-v4)
- [13: Which lines does the styles file need for Tailwind and Spartan?](#13-which-lines-does-the-styles-file-need-for-tailwind-and-spartan)
- [14: What is hlm-tailwind-preset.css?](#14-what-is-hlm-tailwind-presetcss)
- [15: Which elements does the hlmBtn directive attach to?](#15-which-elements-does-the-hlmbtn-directive-attach-to)
- [16: What button variants does hlmBtn support?](#16-what-button-variants-does-hlmbtn-support)
- [17: What sizes does hlmBtn support?](#17-what-sizes-does-hlmbtn-support)
- [18: How do you use an icon inside a Spartan button?](#18-how-do-you-use-an-icon-inside-a-spartan-button)
- [19: How do you open a dialog with the helm components?](#19-how-do-you-open-a-dialog-with-the-helm-components)
- [20: Which imports does the dialog example need?](#20-which-imports-does-the-dialog-example-need)
- [21: Which directives make up a helm dialog?](#21-which-directives-make-up-a-helm-dialog)
- [22: Which directives make up a helm table?](#22-which-directives-make-up-a-helm-table)
- [23: What does hlmTableContainer do?](#23-what-does-hlmtablecontainer-do)
- [24: How does hlm-field group a form control?](#24-how-does-hlm-field-group-a-form-control)
- [25: How do hlmInput and hlmLabel style native form elements?](#25-how-do-hlminput-and-hlmlabel-style-native-form-elements)
- [26: What is the hlm helper, and where does it come from?](#26-what-is-the-hlm-helper-and-where-does-it-come-from)
- [27: What does the classes() helper do in a helm directive?](#27-what-does-the-classes-helper-do-in-a-helm-directive)
- [28: Why does the CLI use the cn package instead of clsx plus tailwind-merge?](#28-why-does-the-cli-use-the-cn-package-instead-of-clsx-plus-tailwind-merge)
- [29: What is class-variance-authority, and where do helm components use it?](#29-what-is-class-variance-authority-and-where-do-helm-components-use-it)
- [30: What is components.json, and who creates it?](#30-what-is-componentsjson-and-who-creates-it)
- [31: Which fields can go in components.json?](#31-which-fields-can-go-in-componentsjson)
- [32: Which style values can components.json use?](#32-which-style-values-can-componentsjson-use)
- [33: What is importAlias, and what does it change?](#33-what-is-importalias-and-what-does-it-change)
- [34: What is the difference between the Angular CLI and Nx commands for Spartan?](#34-what-is-the-difference-between-the-angular-cli-and-nx-commands-for-spartan)
- [35: Which Angular versions does Spartan support?](#35-which-angular-versions-does-spartan-support)
- [36: How is dark mode turned on in Spartan?](#36-how-is-dark-mode-turned-on-in-spartan)
- [37: How are the theme colors defined in the styles file?](#37-how-are-the-theme-colors-defined-in-the-styles-file)
- [38: How does a CSS variable such as --primary become a Tailwind class?](#38-how-does-a-css-variable-such-as---primary-become-a-tailwind-class)
- [39: How do you add a custom color to the Spartan theme?](#39-how-do-you-add-a-custom-color-to-the-spartan-theme)
- [40: What do the brn and hlm prefixes tell you?](#40-what-do-the-brn-and-hlm-prefixes-tell-you)
- [41: What import path does a generated helm button use?](#41-what-import-path-does-a-generated-helm-button-use)
- [42: How do you open a dialog from code with HlmDialogService?](#42-how-do-you-open-a-dialog-from-code-with-hlmdialogservice)
- [43: Which options does HlmDialogService.open accept?](#43-which-options-does-hlmdialogserviceopen-accept)
- [44: What does provideSpartanHlm() do?](#44-what-does-providespartanhlm-do)
- [45: What is hlm-toaster for?](#45-what-is-hlm-toaster-for)
- [46: Which elements make up a helm tabs component?](#46-which-elements-make-up-a-helm-tabs-component)
- [47: What does hlm-field-error do?](#47-what-does-hlm-field-error-do)
- [48: What does the ui generator add to package.json?](#48-what-does-the-ui-generator-add-to-packagejson)
- [49: Why does Spartan copy component source instead of importing it from node_modules?](#49-why-does-spartan-copy-component-source-instead-of-importing-it-from-node_modules)
- [50: Where does the CLI put the generated files for a component?](#50-where-does-the-cli-put-the-generated-files-for-a-component)

### Moderate Questions (51-100)

- [51: Why should a dynamic component passed to HlmDialogService.open not be wrapped in hlm-dialog-content?](#51-why-should-a-dynamic-component-passed-to-hlmdialogserviceopen-not-be-wrapped-in-hlm-dialog-content)
- [52: How do you hide the close button on a dialog that the service opens?](#52-how-do-you-hide-the-close-button-on-a-dialog-that-the-service-opens)
- [53: How do you add extra classes to a dialog panel opened by the service?](#53-how-do-you-add-extra-classes-to-a-dialog-panel-opened-by-the-service)
- [54: How do you stop a dialog from closing when the user clicks outside it?](#54-how-do-you-stop-a-dialog-from-closing-when-the-user-clicks-outside-it)
- [55: How do you give a dialog an accessible name and description?](#55-how-do-you-give-a-dialog-an-accessible-name-and-description)
- [56: When do you use an alert dialog instead of a dialog?](#56-when-do-you-use-an-alert-dialog-instead-of-a-dialog)
- [57: What is the difference between a sheet and a drawer in Spartan?](#57-what-is-the-difference-between-a-sheet-and-a-drawer-in-spartan)
- [58: How do you build a validated form with Spartan's field components?](#58-how-do-you-build-a-validated-form-with-spartans-field-components)
- [59: When does the field error show up, and who controls that?](#59-when-does-the-field-error-show-up-and-who-controls-that)
- [60: How does the field link the label, description and error to the control?](#60-how-does-the-field-link-the-label-description-and-error-to-the-control)
- [61: What does the migration migrate-input-id change?](#61-what-does-the-migration-migrate-input-id-change)
- [62: How do you build a data table with Spartan?](#62-how-do-you-build-a-data-table-with-spartan)
- [63: How does the data table docs example enable sorting?](#63-how-does-the-data-table-docs-example-enable-sorting)
- [64: How does the docs example implement pagination?](#64-how-does-the-docs-example-implement-pagination)
- [65: How does the data table handle row selection?](#65-how-does-the-data-table-handle-row-selection)
- [66: How do you add a column visibility menu to the table?](#66-how-do-you-add-a-column-visibility-menu-to-the-table)
- [67: How do you add dark mode with a toggle in an Angular app?](#67-how-do-you-add-dark-mode-with-a-toggle-in-an-angular-app)
- [68: How do you change the base color or theme in an existing project?](#68-how-do-you-change-the-base-color-or-theme-in-an-existing-project)
- [69: How do you change the corner radius across all components?](#69-how-do-you-change-the-corner-radius-across-all-components)
- [70: What does the ui-theme generator write into the styles file?](#70-what-does-the-ui-theme-generator-write-into-the-styles-file)
- [71: How do you scope a Spartan theme to one part of the page?](#71-how-do-you-scope-a-spartan-theme-to-one-part-of-the-page)
- [72: What does the style setting in components.json change?](#72-what-does-the-style-setting-in-componentsjson-change)
- [73: How do you use Spartan in an Nx workspace?](#73-how-do-you-use-spartan-in-an-nx-workspace)
- [74: What does the healthcheck generator do?](#74-what-does-the-healthcheck-generator-do)
- [75: How do you run a Spartan migration generator after an upgrade?](#75-how-do-you-run-a-spartan-migration-generator-after-an-upgrade)
- [76: How do you get a newer version of a helm component you already copied?](#76-how-do-you-get-a-newer-version-of-a-helm-component-you-already-copied)
- [77: How do you upgrade @spartan-ng/brain?](#77-how-do-you-upgrade-spartan-ngbrain)
- [78: How do you change the classes of a helm button without touching the variants?](#78-how-do-you-change-the-classes-of-a-helm-button-without-touching-the-variants)
- [79: How do you add a new button variant to the helm button?](#79-how-do-you-add-a-new-button-variant-to-the-helm-button)
- [80: How do you merge extra classes into a helm component?](#80-how-do-you-merge-extra-classes-into-a-helm-component)
- [81: How do you write your own helm-style directive that uses the classes() helper?](#81-how-do-you-write-your-own-helm-style-directive-that-uses-the-classes-helper)
- [82: How do you set default variant and size for all buttons in the app?](#82-how-do-you-set-default-variant-and-size-for-all-buttons-in-the-app)
- [83: How do you change a helm button's classes from code?](#83-how-do-you-change-a-helm-buttons-classes-from-code)
- [84: How do you group related buttons together?](#84-how-do-you-group-related-buttons-together)
- [85: How do you lay out a multi-field form inside a dialog?](#85-how-do-you-lay-out-a-multi-field-form-inside-a-dialog)
- [86: How do you show a separator between field sections?](#86-how-do-you-show-a-separator-between-field-sections)
- [87: What does the helm combobox look like?](#87-what-does-the-helm-combobox-look-like)
- [88: How does the helm select differ from a native select?](#88-how-does-the-helm-select-differ-from-a-native-select)
- [89: How do you use the helm tabs in a page?](#89-how-do-you-use-the-helm-tabs-in-a-page)
- [90: How do you add a dropdown menu to a button?](#90-how-do-you-add-a-dropdown-menu-to-a-button)
- [91: How do you show toast messages in Spartan?](#91-how-do-you-show-toast-messages-in-spartan)
- [92: How do you render an avatar with a fallback?](#92-how-do-you-render-an-avatar-with-a-fallback)
- [93: How do you build an accordion with Spartan?](#93-how-do-you-build-an-accordion-with-spartan)
- [94: How do you use a date picker with Spartan?](#94-how-do-you-use-a-date-picker-with-spartan)
- [95: How do you move a shadcn/ui project to Spartan?](#95-how-do-you-move-a-shadcnui-project-to-spartan)
- [96: What is the trade-off between Spartan and Angular Material for a new app?](#96-what-is-the-trade-off-between-spartan-and-angular-material-for-a-new-app)
- [97: How do you show an empty state with the helm empty components?](#97-how-do-you-show-an-empty-state-with-the-helm-empty-components)
- [98: Which components does the CLI list as available?](#98-which-components-does-the-cli-list-as-available)
- [99: What does hlmDialogOverlay do?](#99-what-does-hlmdialogoverlay-do)
- [100: Why does a helm button show no styles after you add it?](#100-why-does-a-helm-button-show-no-styles-after-you-add-it)

### Advanced Questions (101-150)

- [101: How does the helm button reuse the brain button behavior?](#101-how-does-the-helm-button-reuse-the-brain-button-behavior)
- [102: Why does the button read its defaults from an injection token?](#102-why-does-the-button-read-its-defaults-from-an-injection-token)
- [103: How does classes() update the host without a [class] binding?](#103-how-does-classes-update-the-host-without-a-class-binding)
- [104: Where does the brain core entry point fit in?](#104-where-does-the-brain-core-entry-point-fit-in)
- [105: Why does Spartan split brain into secondary entry points?](#105-why-does-spartan-split-brain-into-secondary-entry-points)
- [106: Why do sheets and dialogs appear behind a fixed toaster in Angular 21?](#106-why-do-sheets-and-dialogs-appear-behind-a-fixed-toaster-in-angular-21)
- [107: How does the dialog handle focus?](#107-how-does-the-dialog-handle-focus)
- [108: How do you control where focus lands when a dialog opens?](#108-how-do-you-control-where-focus-lands-when-a-dialog-opens)
- [109: How does the dialog set its ARIA role?](#109-how-does-the-dialog-set-its-aria-role)
- [110: What label does the close button have, and why does it matter?](#110-what-label-does-the-close-button-have-and-why-does-it-matter)
- [111: How do you make an icon-only button accessible?](#111-how-do-you-make-an-icon-only-button-accessible)
- [112: How does the field component wire up error messages for screen readers?](#112-how-does-the-field-component-wire-up-error-messages-for-screen-readers)
- [113: How would you test the ARIA roles of a Spartan dialog in unit tests?](#113-how-would-you-test-the-aria-roles-of-a-spartan-dialog-in-unit-tests)
- [114: What changes when a data table uses server-side data?](#114-what-changes-when-a-data-table-uses-server-side-data)
- [115: Why does the data table declare features with tableFeatures()?](#115-why-does-the-data-table-declare-features-with-tablefeatures)
- [116: How do helm components fit a zoneless Angular app?](#116-how-do-helm-components-fit-a-zoneless-angular-app)
- [117: How does the theme prefix affect nested themes?](#117-how-does-the-theme-prefix-affect-nested-themes)
- [118: How do you avoid a flash of the wrong theme on page load?](#118-how-do-you-avoid-a-flash-of-the-wrong-theme-on-page-load)
- [119: What do you check when you upgrade Angular within the Spartan support window?](#119-what-do-you-check-when-you-upgrade-angular-within-the-spartan-support-window)
- [120: How do you upgrade a project from Angular 21 to Angular 22 with Spartan?](#120-how-do-you-upgrade-a-project-from-angular-21-to-angular-22-with-spartan)
- [121: How do the migration generators keep upgrades safe?](#121-how-do-the-migration-generators-keep-upgrades-safe)
- [122: What is the difference between migrate-helm-imports and migrate-helm-libraries?](#122-what-is-the-difference-between-migrate-helm-imports-and-migrate-helm-libraries)
- [123: What does migrate-brn-checkbox-changed-event change?](#123-what-does-migrate-brn-checkbox-changed-event-change)
- [124: What does migrate-select change?](#124-what-does-migrate-select-change)
- [125: How do you run a healthcheck in CI?](#125-how-do-you-run-a-healthcheck-in-ci)
- [126: What license do Spartan's packages use, and what does that allow?](#126-what-license-do-spartans-packages-use-and-what-does-that-allow)
- [127: How does Spartan compare with shadcn/ui?](#127-how-does-spartan-compare-with-shadcnui)
- [128: What does the data-slot attribute on helm components do?](#128-what-does-the-data-slot-attribute-on-helm-components-do)
- [129: How are the helm style classes like spartan-button-variant-default defined?](#129-how-are-the-helm-style-classes-like-spartan-button-variant-default-defined)
- [130: What does hlmDialogOverlay need from the theme?](#130-what-does-hlmdialogoverlay-need-from-the-theme)
- [131: How do Spartan dialogs animate on open and close?](#131-how-do-spartan-dialogs-animate-on-open-and-close)
- [132: How do you control where an overlay is positioned?](#132-how-do-you-control-where-an-overlay-is-positioned)
- [133: How does a brain dialog report its state to the parent?](#133-how-does-a-brain-dialog-report-its-state-to-the-parent)
- [134: What is the difference between closed and closing$ on the dialog?](#134-what-is-the-difference-between-closed-and-closing-on-the-dialog)
- [135: What does the ErrorStateMatcher class do in brain forms?](#135-what-does-the-errorstatematcher-class-do-in-brain-forms)
- [136: Why does the table keep hlmTableContainer separate from hlmTable?](#136-why-does-the-table-keep-hlmtablecontainer-separate-from-hlmtable)
- [137: How do you handle a large data table with thousands of rows?](#137-how-do-you-handle-a-large-data-table-with-thousands-of-rows)
- [138: How do you design a dark theme that still meets contrast needs?](#138-how-do-you-design-a-dark-theme-that-still-meets-contrast-needs)
- [139: What should a team write down before it adopts Spartan?](#139-what-should-a-team-write-down-before-it-adopts-spartan)
- [140: How do you pin Spartan versions safely?](#140-how-do-you-pin-spartan-versions-safely)
- [141: What is the risk of editing copied helm code?](#141-what-is-the-risk-of-editing-copied-helm-code)
- [142: How does the healthcheck relate to copied code drift?](#142-how-does-the-healthcheck-relate-to-copied-code-drift)
- [143: What are the signal forms in the Spartan docs?](#143-what-are-the-signal-forms-in-the-spartan-docs)
- [144: How does Spartan keep brain and helm in sync during a breaking change?](#144-how-does-spartan-keep-brain-and-helm-in-sync-during-a-breaking-change)
- [145: How does the copy-in model affect bundle size?](#145-how-does-the-copy-in-model-affect-bundle-size)
- [146: How would you add Spartan to an existing Angular app with its own styles.css?](#146-how-would-you-add-spartan-to-an-existing-angular-app-with-its-own-stylescss)
- [147: How would you use a custom import alias in an Nx monorepo?](#147-how-would-you-use-a-custom-import-alias-in-an-nx-monorepo)
- [148: A build fails with "Cannot find module @spartan-ng/helm/button". What do you check?](#148-a-build-fails-with-cannot-find-module-spartan-nghelmbutton-what-do-you-check)
- [149: A team wants to move a large Angular Material app to Spartan. How do you plan it?](#149-a-team-wants-to-move-a-large-angular-material-app-to-spartan-how-do-you-plan-it)
- [150: How would you decide whether Spartan fits a project?](#150-how-would-you-decide-whether-spartan-fits-a-project)

---

# Easy Questions (1-50)

## 1: What is Spartan UI, and how is it different from a classic component library like Angular Material?

Spartan UI (spartan/ui) is an open source set of accessible Angular components styled with Tailwind CSS. Angular Material ships compiled components in an npm package that you import and theme. Spartan splits each component in two. The behavior comes from `@spartan-ng/brain`, an npm package. The styled code is copied into your repository by the CLI, so you can read and change every class.

## 2: What are the brain and helm layers in Spartan UI?

Brain is the headless layer, published as `@spartan-ng/brain` with one secondary entry point per component, such as `@spartan-ng/brain/dialog`. It holds the state, focus handling and ARIA wiring, and it uses `@angular/cdk` under the hood. Helm is the styled layer. The CLI copies helm code into your workspace, by default under `libs/ui`, and you import it from `@spartan-ng/helm/<name>`. Helm directives use the `hlm` prefix and brain directives use the `brn` prefix.

## 3: What does a helm component look like in a template?

A helm component is a directive or component with an `hlm` prefix. You import the component's imports array and use it in a template.

```ts
import { Component } from "@angular/core";
import { HlmButtonImports } from "@spartan-ng/helm/button";

@Component({
  selector: "app-save",
  imports: [HlmButtonImports],
  template: `<button hlmBtn variant="outline" size="sm">Save</button>`,
})
export class SaveComponent {}
```

## 4: What does "copy-in" mean for Spartan, and why does it matter?

Copy-in means the CLI writes the component's source files into your repository. The files are generated from templates shipped in the CLI package, and then they belong to your team. You can change the class strings, add a variant or delete a file you do not use. The trade-off is that updates do not arrive through `npm update`. You pull a newer version by running the generator again and reviewing the diff.

## 5: How do you install the Spartan CLI and set up an Angular CLI project?

Install the CLI as a dev dependency, then run the init generator. Init sets up the dependencies, the Tailwind preset and the theme.

```bash
pnpm add -D @spartan-ng/cli
ng g @spartan-ng/cli:init
```

On an Nx workspace, run `npx nx g @spartan-ng/cli:init` instead.

## 6: What does the init generator do?

The init generator adds the dependencies, imports the Spartan Tailwind preset into your styles entry point, and writes the theme. Its schema accepts a `theme` option with the values `neutral`, `stone`, `zinc`, `gray` or `slate`. It also takes an optional `project`, `stylesEntryPoint` and `prefix`. Passing `theme` makes the generator run without prompts.

```bash
ng g @spartan-ng/cli:init --theme=zinc
```

## 7: How do you add one component with the CLI?

Pass the component name to the `ui` generator. The CLI installs the brain entry point the component needs and copies the helm files into your workspace.

```bash
ng g @spartan-ng/cli:ui button
```

## 8: How do you add every Spartan component in one command?

Pass `all` as the name. The generator adds every primitive without prompting. This is useful for a demo app, but most teams add only the components they use so the codebase stays small.

```bash
ng g @spartan-ng/cli:ui all
```

## 9: What happens when you run the ui generator without a component name?

It opens an interactive picker where you choose the components to add. Some components depend on others, so the CLI also adds those dependent primitives. The package has an `add-dependent-primitive` module for that purpose.

## 10: What does the ui-theme generator do, and when do you run it?

The ui-theme generator writes the theme CSS variables and the Tailwind setup into your styles file. Its prompts ask for the application, the styles entry point, the base theme and the border radius. The docs say you need to run it only once per project. You can run it on Nx with `npx nx g @spartan-ng/cli:ui-theme`.

## 11: What does the info generator print?

The info generator prints a read-only summary of your Spartan setup. It covers the `components.json` config, the installed package versions, the styles file and the components that are installed. Add `--json` to get machine-readable output.

```bash
ng g @spartan-ng/cli:info --json
```

## 12: Why does Spartan require Tailwind CSS v4?

Spartan's styles are written with Tailwind v4 features, such as CSS-first theme variables with `@import` and `@theme`. The brain package lists `tailwindcss` 4.0.0 or later as a peer dependency. Tailwind v3 projects use a JavaScript config file and cannot load the preset as it ships.

## 13: Which lines does the styles file need for Tailwind and Spartan?

The docs use three Tailwind layer imports, followed by the Spartan preset import. The preset import must come before the rest of the stylesheet, because CSS only allows `@import` at the top.

```css
@layer theme, base, components, utilities;
@import "tailwindcss/theme.css" layer(theme);
@import "tailwindcss/preflight.css" layer(base);
@import "tailwindcss/utilities.css";
@import "@spartan-ng/brain/hlm-tailwind-preset.css";
```

## 14: What is hlm-tailwind-preset.css?

It is a CSS file at the root of the `@spartan-ng/brain` package. It sets up the Spartan Tailwind setup, including the `tw-animate-css` animations, and the CDK overlay styles. The docs say it already includes `tw-animate-css` and `@angular/cdk/overlay-prebuilt.css`, so you do not add those imports yourself.

## 15: Which elements does the hlmBtn directive attach to?

The selector is `button[hlmBtn], a[hlmBtn]`, so it works on both buttons and links. The directive is exported as `hlmBtn`, and it wraps the brain `BrnButton` behavior with its `disabled` input.

```html
<button hlmBtn>Button</button>
<a hlmBtn href="/docs">Link styled as a button</a>
```

## 16: What button variants does hlmBtn support?

The `variant` input accepts `default`, `outline`, `secondary`, `ghost`, `destructive` and `link`. The default is `default`. The variants come from a `class-variance-authority` definition in the generated `hlm-button.ts` file.

```html
<button hlmBtn variant="secondary">Secondary</button>
<button hlmBtn variant="destructive">Delete</button>
```

## 17: What sizes does hlmBtn support?

The `size` input accepts `default`, `xs`, `sm`, `lg`, `icon`, `icon-xs`, `icon-sm` and `icon-lg`. The icon sizes give a square button for an icon-only control. Pair an icon-only button with an `aria-label` so screen readers can name it.

```html
<button hlmBtn size="sm">Small</button>
<button hlmBtn size="icon" aria-label="Close menu">
  <ng-icon name="lucideX" />
</button>
```

## 18: How do you use an icon inside a Spartan button?

Put an `ng-icon` element inside the button. The helm button styles target `[&_ng-icon]`, so the icon gets `pointer-events-none` and `shrink-0` automatically. Icons come from the `@ng-icons` packages, and the dialog template uses `lucideX` as its close icon.

## 19: How do you open a dialog with the helm components?

Wrap the trigger and the content in `hlm-dialog`. The trigger button gets `hlmDialogTrigger`, and the content goes inside `hlm-dialog-content` under the `*hlmDialogPortal` structural directive. This example is from the dialog docs.

```html
<hlm-dialog>
  <button hlmDialogTrigger hlmBtn variant="outline">Open Dialog</button>
  <hlm-dialog-content *hlmDialogPortal="let ctx">
    <hlm-dialog-header>
      <h3 hlmDialogTitle>Edit profile</h3>
      <p hlmDialogDescription>Make changes to your profile here.</p>
    </hlm-dialog-header>
    <hlm-dialog-footer>
      <button hlmBtn variant="outline" hlmDialogClose>Cancel</button>
      <button hlmBtn type="submit">Save changes</button>
    </hlm-dialog-footer>
  </hlm-dialog-content>
</hlm-dialog>
```

## 20: Which imports does the dialog example need?

Import `HlmDialogImports` from `@spartan-ng/helm/dialog`. The docs example also uses `HlmButtonImports` for the buttons. Add any form or field components you place inside the dialog to the same imports array.

```ts
import { Component } from "@angular/core";
import { HlmButtonImports } from "@spartan-ng/helm/button";
import { HlmDialogImports } from "@spartan-ng/helm/dialog";

@Component({
  selector: "app-profile-dialog",
  imports: [HlmButtonImports, HlmDialogImports],
  templateUrl: "./profile-dialog.html",
})
export class ProfileDialogComponent {}
```

## 21: Which directives make up a helm dialog?

The generated selectors are `hlm-dialog`, `button[hlmDialogTrigger]`, `hlm-dialog-content`, `[hlmDialogPortal]`, `hlm-dialog-header`, `[hlmDialogTitle]`, `[hlmDialogDescription]`, `hlm-dialog-footer`, `button[hlmDialogClose]`, and `hlm-dialog-overlay`. The `[hlmDialogPortal]` attribute is a directive with no element form. The `hlm-dialog` element extends the brain `BrnDialog`, so the state, focus and dismissal logic come from brain.

## 22: Which directives make up a helm table?

The table set uses attribute selectors on native HTML elements. `div[hlmTableContainer]` wraps the table, `table[hlmTable]` is the table itself, and `thead[hlmTHead]`, `tbody[hlmTBody]`, `tfoot[hlmTFoot]`, `tr[hlmTr]`, `th[hlmTh]`, `td[hlmTd]` and `caption[hlmCaption]` style the rows and cells. Each one also has a longer alias, such as `hlmTableHead` for `th`.

```html
<div hlmTableContainer>
  <table hlmTable>
    <thead hlmTHead>
      <tr hlmTr>
        <th hlmTh>Name</th>
        <th hlmTh>Role</th>
      </tr>
    </thead>
    <tbody hlmTBody>
      <tr hlmTr>
        <td hlmTd>Ada</td>
        <td hlmTd>Admin</td>
      </tr>
    </tbody>
  </table>
</div>
```

## 23: What does hlmTableContainer do?

It is a wrapper `div` that adds the `spartan-table-container` class. The wrapper gives the table a scroll area when it is wider than its parent. Keep the table inside the container so the layout stays stable on small screens.

## 24: How does hlm-field group a form control?

`hlm-field` is the layout wrapper for one form control. It holds a `hlm-field-label`, the input, an optional `hlm-field-description` and an `hlm-field-error` for validation messages. The `hlm-field-group` and `fieldset[hlmFieldSet]` elements group several fields together.

```html
<hlm-field>
  <hlm-field-label>Email</hlm-field-label>
  <input hlmInput type="email" />
  <hlm-field-description>We will never share your email.</hlm-field-description>
</hlm-field>
```

## 25: How do hlmInput and hlmLabel style native form elements?

`hlmInput` is an attribute selector on native `input` elements, and `hlmLabel` styles label elements. Both only add classes. They do not add validation or two-way binding. Use Angular forms or your own signal state for the logic.

```html
<label hlmLabel for="name">Name</label> <input hlmInput id="name" type="text" />
```

## 26: What is the hlm helper, and where does it come from?

`hlm` is the class merge function used by helm components. It is an alias of `cn` from the `cn` package, and the generated `utils` library exports it. You import it from the helm utils entry point, which is the path the migration generator `migrate-hlm` moves code to.

```ts
import { hlm } from "@spartan-ng/helm/utils";

const classes = hlm("px-2 py-1", "px-4");
```

## 27: What does the classes() helper do in a helm directive?

`classes()` takes a function that returns class values, and it applies them to the host element with the Angular signal system. The classes are merged with `hlm`, so later Tailwind utilities override earlier ones. Use it in a directive constructor instead of a `[class]` binding, so it does not clash with classes that other bindings set.

```ts
import { Directive } from "@angular/core";
import { classes } from "@spartan-ng/helm/utils";

@Directive({
  selector: "p[appNote]",
  host: { "data-slot": "note" },
})
export class AppNote {
  constructor() {
    classes(() => "text-sm text-muted-foreground");
  }
}
```

## 28: Why does the CLI use the cn package instead of clsx plus tailwind-merge?

The `migrate-cn` generator replaces `clsx` and `tailwind-merge` with `cn`, and it moves the `classes()` logic into `@spartan-ng/brain/core`. The CLI pins `cn` at `^0.5.2`, and the code comment describes it as replacing `clsx` and `tailwind-merge`. Fewer runtime dependencies is the reason given in the code.

## 29: What is class-variance-authority, and where do helm components use it?

`class-variance-authority` (CVA) defines a set of class strings for named variants. The button uses `cva` to map `variant` and `size` to classes, and it exports a `VariantProps` type that the component inputs use. The result is a typed API for variants that you can extend in one place.

```ts
import { cva, type VariantProps } from "class-variance-authority";

export const badgeVariants = cva(
  "inline-flex items-center rounded-md px-2 text-xs",
  {
    variants: {
      tone: {
        neutral: "bg-secondary text-secondary-foreground",
        danger: "bg-destructive text-white",
      },
    },
    defaultVariants: { tone: "neutral" },
  },
);

export type BadgeVariants = VariantProps<typeof badgeVariants>;
```

## 30: What is components.json, and who creates it?

`components.json` stores the settings the CLI uses when it generates code. The `ui` generator creates it on the first run if it is missing. It asks for the components path, the import alias and the style. On Nx it also asks whether the libraries are buildable and whether they are generated as libraries or entry points.

## 31: Which fields can go in components.json?

The Angular CLI schema has `componentsPath`, `style` and `importAlias`. The Nx schema adds `buildable` and `generateAs`. The `componentsPath` default is `libs/ui`, `importAlias` defaults to `@spartan-ng/helm`, and `style` falls back to `vega` when it is missing.

```json
{
  "componentsPath": "libs/ui",
  "style": "vega",
  "importAlias": "@spartan-ng/helm"
}
```

## 32: Which style values can components.json use?

The CLI supports six styles: `nova`, `vega`, `lyra`, `maia`, `mira` and `luma`. The config code falls back to `vega` when the field is missing, and it writes `vega` into `components.json` on the next run if the field is absent. Each style has its own `style-<name>.css` file in the generator folder, and those files define the `.style-<name>` scoped helm classes.

## 33: What is importAlias, and what does it change?

`importAlias` is the path prefix that generated code uses to import shared helm utilities and entry points. The default is `@spartan-ng/helm`, so a button import is `@spartan-ng/helm/button`. Setting it to a company scope, such as `@acme/ui`, changes the import path in both the generated files and the TypeScript path mapping. The value must not end with a slash, and the config check enforces that.

## 34: What is the difference between the Angular CLI and Nx commands for Spartan?

Both use the same generators from `@spartan-ng/cli`. On Angular CLI you run `ng g @spartan-ng/cli:ui button`. On Nx you run `npx nx g @spartan-ng/cli:ui button`. Nx also asks whether each component goes in a buildable library or an entry point of an existing library, based on the `generateAs` setting in `components.json`.

## 35: Which Angular versions does Spartan support?

The brain peer dependencies allow `@angular/core` from 21.0.0 up to, but not including, 23.0.0. The CLI requires Angular 21 or later. Spartan's version page says it supports the two latest major Angular versions, and it lists Angular 22 as actively supported until May 2027 and Angular 21 as supported until November 2026.

## 36: How is dark mode turned on in Spartan?

Dark mode is a CSS class on the `<html>` element. Adding the class `dark` switches all Spartan CSS variables to their dark values, and no component changes are needed. Removing the class switches back to light mode.

```ts
document.documentElement.classList.add("dark");
document.documentElement.classList.remove("dark");
```

## 37: How are the theme colors defined in the styles file?

The theme writes CSS variables into two blocks. The `:root` block holds the light values and the `:root.dark` block holds the dark values. The variables use `oklch` colors, and the generator writes `color-scheme` for each block.

```css
:root {
  color-scheme: light;
  --primary: oklch(0.205 0 0);
  --primary-foreground: oklch(0.985 0 0);
}

:root.dark {
  color-scheme: dark;
  --primary: oklch(0.922 0 0);
  --primary-foreground: oklch(0.205 0 0);
}
```

## 38: How does a CSS variable such as --primary become a Tailwind class?

Spartan follows the shadcn naming pattern. A background variable has no `-background` suffix, so `--primary` maps to `bg-primary`, and its foreground pair `--primary-foreground` maps to `text-primary-foreground`. The mapping comes from the Tailwind theme, so you do not write any extra CSS to use the classes.

## 39: How do you add a custom color to the Spartan theme?

Define the variable in both `:root` and `.dark`, then register it in an `@theme inline` block so Tailwind makes utility classes for it. The docs give this three-step recipe.

```css
:root {
  --warning: oklch(0.84 0.16 84);
}

.dark {
  --warning: oklch(0.84 0.16 84);
}

@theme inline {
  --color-warning: var(--warning);
}
```

After that you can write `bg-warning text-warning-foreground` in a template.

## 40: What do the brn and hlm prefixes tell you?

The `brn` prefix marks a brain primitive. It carries the behavior and has no styling, such as `brnDialog` or `brn-dialog`. The `hlm` prefix marks a helm component, which is the styled layer you copy into your code, such as `hlmDialog` or `hlm-dialog`. A helm component usually wraps a brain component through `hostDirectives` or an `extends` clause.

## 41: What import path does a generated helm button use?

Generated code uses the `importAlias` path plus the component name. With the default alias, the button entry point is `@spartan-ng/helm/button`, and it exports `HlmButtonImports` for the standalone `imports` array. The raw brain behavior is in `@spartan-ng/brain/button`.

```ts
import { HlmButtonImports } from "@spartan-ng/helm/button";
import { BrnButton } from "@spartan-ng/brain/button";
```

## 42: How do you open a dialog from code with HlmDialogService?

Inject `HlmDialogService`, call `open` with a component, and subscribe to `closed$` for the result. The service is `providedIn: 'root'`. The `closed$` observable comes from `BrnDialogRef` and emits the result you pass to `close()`, or `undefined` when the dialog closes without one.

```ts
import { Component, inject } from "@angular/core";
import { HlmDialogService } from "@spartan-ng/helm/dialog";
import { SelectUserComponent } from "./select-user.component";

@Component({
  selector: "app-users",
  template: `<button hlmBtn (click)="pickUser()">Pick user</button>`,
})
export class UsersComponent {
  private readonly _dialog = inject(HlmDialogService);

  pickUser() {
    const ref = this._dialog.open(SelectUserComponent, {
      context: { users: ["Ada", "Grace"] },
    });
    ref.closed$.subscribe((user) => {
      if (user) console.log("Selected user:", user);
    });
  }
}
```

## 43: Which options does HlmDialogService.open accept?

Its options type extends the brain `BrnDialogOptions` and adds Spartan-specific fields. These are `contentClass` for extra classes on the content panel, `showCloseButton` (default `true`), `closeLabel` (default `Close`) and `context`, which is passed to the dynamic component. The service also adds the Spartan overlay class to `backdropClass`.

## 44: What does provideSpartanHlm() do?

It sets the CDK overlay default config to `usePopover: false`. The code comment says this stops CDK overlay components, such as sheets, dialogs and tooltips, from rendering above `position: fixed` elements such as `hlm-toaster`. Add it to the providers in `app.config.ts`.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideSpartanHlm } from "@spartan-ng/helm/utils";

export const appConfig: ApplicationConfig = {
  providers: [provideSpartanHlm()],
};
```

## 45: What is hlm-toaster for?

`hlm-toaster` is the host element for toast messages, and it is built on the Sonner component in brain. You place it once in the root component so the toasts have a fixed place on screen. It is one of the components that works best with `provideSpartanHlm()`, because overlay ordering affects toasts.

```html
<hlm-toaster /> <router-outlet />
```

## 46: Which elements make up a helm tabs component?

The selectors are `hlm-tabs` or `[hlmTabs]` for the root, `hlm-tabs-list` or `[hlmTabsList]` for the tab strip, `[hlmTabsTrigger]` for each tab, and `[hlmTabsContent]` for each panel. There is also `ng-template[hlmTabsContentLazy]` for panels that should render only when selected, and `hlm-paginated-tabs-list` as a separate tab list variant. Check the generated source for how it differs before you use it.

## 47: What does hlm-field-error do?

It renders the validation message inside an `hlm-field`. Place it next to the control and show it when the control has an error. Use it with a form library such as Angular Reactive Forms, and the brain forms helpers decide when the error state turns on.

```html
<hlm-field>
  <hlm-field-label>Email</hlm-field-label>
  <input hlmInput type="email" formControlName="email" />
  <hlm-field-error>Enter a valid email address.</hlm-field-error>
</hlm-field>
```

## 48: What does the ui generator add to package.json?

It adds the `@spartan-ng/brain` package and the runtime helpers that the copied helm files import. These include `cn`, which the CLI pins at `^0.5.2`, the `@ng-icons` package at `^32.2.0`, and `tw-animate-css` as a dev dependency at `^1.4.0`. The CLI skips any dependency that a pnpm catalog already manages.

## 49: Why does Spartan copy component source instead of importing it from node_modules?

Copying gives you full control. You can change the markup, the class strings and the variant set without forking a package, and your app does not depend on a styled package version. The cost is more code in your repository, and you have to merge upstream changes yourself. Behavior still comes from brain through npm, so the accessibility logic is updated by upgrading the package.

## 50: Where does the CLI put the generated files for a component?

The CLI writes each component into `<componentsPath>/<name>/src`. By default that is `libs/ui/button/src`, and the entry point is `libs/ui/button/src/index.ts`. The component files sit in `src/lib`, such as `libs/ui/button/src/lib/hlm-button.ts`, and the import alias maps `@spartan-ng/helm/button` to that entry point through the TypeScript path settings.

# Moderate Questions (51-100)

## 51: Why should a dynamic component passed to HlmDialogService.open not be wrapped in hlm-dialog-content?

The service already wraps the component in `HlmDialogContent`. Its `open` method passes your component as `$component` in the dialog context, and the content directive renders it. A second `hlm-dialog-content` would add a nested panel with duplicate close button and layout. The docs say to pass the component directly.

## 52: How do you hide the close button on a dialog that the service opens?

Set `showCloseButton` to `false` in the options. The content directive reads this value from the dialog context and falls back to `true` when it is not set. The close label defaults to `Close`, and you can change it with the `closeLabel` option.

```ts
this._dialog.open(ConfirmComponent, {
  showCloseButton: false,
  closeLabel: "Dismiss",
});
```

## 53: How do you add extra classes to a dialog panel opened by the service?

Pass `contentClass` in the options. The content directive adds it to the panel's `classes()` call, so Tailwind utilities for width or padding work. The docs use `sm:!max-w-[750px]` to widen the panel on small screens and up. The `!` prefix makes the utility important, so it beats the default `max-w` class.

```ts
this._dialog.open(UserPickerComponent, {
  contentClass: "sm:!max-w-[750px]",
});
```

## 54: How do you stop a dialog from closing when the user clicks outside it?

Set the `closeOnOutsidePointerEvents` input on the brain dialog to `false`. The input is defined on `BrnDialog` and transforms the value to a boolean, so the attribute form works too. For a dialog that must not close at all, the `disableClose` input is also defined on `BrnDialog`. Test both in your app, because outside clicks and Escape use different code paths.

```html
<hlm-dialog [closeOnOutsidePointerEvents]="false" [disableClose]="true">
  <!-- trigger and content -->
</hlm-dialog>
```

## 55: How do you give a dialog an accessible name and description?

The brain dialog exposes three ARIA inputs: `ariaLabel`, `ariaLabelledBy` and `ariaDescribedBy`. Use the `hlmDialogTitle` and `hlmDialogDescription` directives on the visible heading and text, then point `ariaLabelledBy` and `ariaDescribedBy` at their ids. If the dialog has no visible title, set `ariaLabel` on the dialog element instead. Check the generated title directive before you rely on it to set ids for you.

```html
<hlm-dialog ariaLabel="Delete project">
  <!-- trigger and content -->
</hlm-dialog>
```

## 56: When do you use an alert dialog instead of a dialog?

Use an alert dialog when the user must confirm or cancel a destructive action. Brain's dialog has a `role` input that accepts `dialog` or `alertdialog`, so screen readers announce it as an urgent prompt. The alert dialog package exports the `brnAlertDialog` directives for this, and Spartan also ships a helm alert-dialog template.

## 57: What is the difference between a sheet and a drawer in Spartan?

Both are panels that slide in from the edge of the screen. A sheet is a side panel. A drawer has a `brnDrawerHandle` element, which is the grab area for a drawer. The brain packages are separate, so you import `@spartan-ng/brain/sheet` or `@spartan-ng/brain/drawer` depending on the panel you need. Check each component's source before you rely on its exact open and close behavior.

## 58: How do you build a validated form with Spartan's field components?

Wrap each control in `hlm-field`, use Angular Reactive Forms for the state, and show `hlm-field-error` when the control is invalid and touched. The field components only handle layout and styling. The validation logic and the error state come from `@angular/forms`.

```ts
import { Component } from "@angular/core";
import { FormControl, ReactiveFormsModule, Validators } from "@angular/forms";
import { HlmButtonImports } from "@spartan-ng/helm/button";
import { HlmFieldImports } from "@spartan-ng/helm/field";
import { HlmInputImports } from "@spartan-ng/helm/input";

@Component({
  selector: "app-signup",
  imports: [
    ReactiveFormsModule,
    HlmButtonImports,
    HlmFieldImports,
    HlmInputImports,
  ],
  templateUrl: "./signup.html",
})
export class SignupComponent {
  readonly email = new FormControl("", {
    nonNullable: true,
    validators: [Validators.required, Validators.email],
  });
}
```

```html
<hlm-field>
  <hlm-field-label>Email</hlm-field-label>
  <input hlmInput type="email" [formControl]="email" />
  @if (email.touched && email.invalid) {
  <hlm-field-error>Enter a valid email address.</hlm-field-error>
  }
</hlm-field>
```

## 59: When does the field error show up, and who controls that?

The brain forms package has an `ErrorStateMatcher` class and a `ShowOnDirtyErrorStateMatcher` class. The `ShowOnDirtyErrorStateMatcher` shows the error once the user has changed the control, and the matcher decides that timing. You can change the timing by providing your own matcher. The forms package also has reactive and signal state trackers that feed the matcher.

## 60: How does the field link the label, description and error to the control?

The brain field package has a `BrnFieldControlDescribedBy` directive and a `BrnFieldA11yService`. Together they connect the control to the description and error elements, so the screen reader can read the message with the input. The exact attributes are set in the brain source, so check it there rather than writing ids by hand.

## 61: What does the migration migrate-input-id change?

It renames the `id` input on helm inputs to `inputId`, as the CLI README describes. Run the generator after you upgrade, then search for `id=` on helm inputs that the migration missed.

## 62: How do you build a data table with Spartan?

The docs build the table with `@tanstack/angular-table`, and the helm table directives style the markup. You define the columns with a typed helper, create the table with `injectTable`, and render each header and cell with `*flexRender`. The data table page is a documented example, not a component the CLI generates, so the table logic is yours.

## 63: How does the data table docs example enable sorting?

It adds `rowSortingFeature` to the `tableFeatures` list and passes `createSortedRowModel()` to the table. A header button calls `column.toggleSorting(...)` and checks `getIsSorted()` for the arrow state. Features that you do not list are left out of the bundle, so the table stays small.

```ts
import {
  createColumnHelper,
  injectTable,
  rowSortingFeature,
  tableFeatures,
} from "@tanstack/angular-table";

const features = tableFeatures({ rowSortingFeature });
```

## 64: How does the docs example implement pagination?

It adds `rowPaginationFeature` and calls `createPaginatedRowModel()`. Previous and next buttons call `previousPage()` and `nextPage()`, and each button is disabled with `getCanPreviousPage()` or `getCanNextPage()`. The page size control uses a helm select.

## 65: How does the data table handle row selection?

The docs example adds `rowSelectionFeature`. The header checkbox calls `toggleAllPageRowsSelected($event)` and each row checkbox calls `row().toggleSelected($event)`. The checkboxes are `hlm-checkbox` elements from the helm checkbox component.

## 66: How do you add a column visibility menu to the table?

Add `columnVisibilityFeature` to the features and render a dropdown built from the `hlmDropdownMenu` directives. Each menu item calls `column.toggleVisibility()`. The docs example uses `hlmDropdownMenuCheckbox` items for the checkmarks.

## 67: How do you add dark mode with a toggle in an Angular app?

Keep the choice in one signal, write it to `localStorage`, and toggle the `dark` class on `<html>`. The Spartan part is only the class. The storage and the system preference check are your code. The docs link an external guide for this pattern.

```ts
import { Injectable, effect, signal } from "@angular/core";

@Injectable({ providedIn: "root" })
export class ThemeService {
  readonly dark = signal(localStorage.getItem("theme") === "dark");

  constructor() {
    effect(() => {
      document.documentElement.classList.toggle("dark", this.dark());
      localStorage.setItem("theme", this.dark() ? "dark" : "light");
    });
  }
}
```

## 68: How do you change the base color or theme in an existing project?

Run the `ui-theme` generator again, or edit the `:root` and `.dark` blocks in your styles file. The init theme options are `neutral`, `stone`, `zinc`, `gray` and `slate`. Changing the variables updates every helm component that uses them, because the components only read CSS variables.

## 69: How do you change the corner radius across all components?

Edit the `--radius` variable in your theme. The `ui-theme` generator also asks for a border radius during setup. The helm style files use `--radius` and related variables such as `--radius-md`, so one change updates every component that reads them.

## 70: What does the ui-theme generator write into the styles file?

It inserts the Tailwind layer imports, the Spartan preset import, and the `:root` block for light values and the `:root.dark` block for dark values. It skips the `--font-sans` variable if the file already defines it, so an existing font setting survives. It works on the entry point it finds, or on the path you pass in `stylesEntryPoint`. When you pass a `prefix`, the selectors become `:root .prefix` and `:root.dark .prefix`, so the theme only applies inside an element that has that class. This is how you run two themes on one page.

## 71: How do you scope a Spartan theme to one part of the page?

Set the `prefix` option to a class name such as `theme-zinc`. Then put that class on a wrapper element, and the variables only apply inside it. The generator writes its selectors as `:root .theme-zinc` and `:root.dark .theme-zinc`.

```html
<section class="theme-zinc">
  <button hlmBtn>Uses the zinc theme</button>
</section>
```

## 72: What does the style setting in components.json change?

It picks the visual style set for the helm components. Each style is a separate CSS file in the CLI, such as `style-nova.css` or `style-vega.css`, and each file defines the `spartan-*` helper classes that the components use. The generator reads this value when it writes the components, so review the diff of any regenerated component before you commit it.

## 73: How do you use Spartan in an Nx workspace?

Run the same generators with the `npx nx g` prefix. Nx asks whether the component goes into a buildable library or an entry point, based on `buildable` and `generateAs` in `components.json`. The generated code then lives in a library or in an entry point of an existing library, as you chose.

```bash
npx nx g @spartan-ng/cli:init
npx nx g @spartan-ng/cli:ui button
```

## 74: What does the healthcheck generator do?

It scans your Spartan code for outdated patterns and reports the problems it finds. Its schema has an `autoFix` flag to apply the fixes and a `skipFormat` flag to skip the formatter. The generator's health checks cover items such as the dialog portal, the field and input ids and the menu imports.

```bash
ng g @spartan-ng/cli:healthcheck --autoFix
```

## 75: How do you run a Spartan migration generator after an upgrade?

Run the named migration with the generator prefix. The CLI has migrations such as `migrate-brain-imports`, which moves brain imports to secondary entry points, and `migrate-helm-imports`, which moves helm imports to the new structure. Run one migration at a time and commit between them, so you can review each change.

```bash
ng g @spartan-ng/cli:migrate-brain-imports
```

## 76: How do you get a newer version of a helm component you already copied?

Commit your current code first. Then run the `ui` generator for that component again and review the diff. The generator writes the template files into the component folder with the devkit tree, which replaces files that already exist. Merge your local edits back by hand, because the generator does not do a three-way merge.

```bash
git add -A && git commit -m "chore: snapshot before regenerating button"
ng g @spartan-ng/cli:ui button
git diff
```

## 77: How do you upgrade @spartan-ng/brain?

Update the exact version in `package.json`, read the release notes for breaking changes, and run any migration generators the release lists. Brain provides the behavior, so a brain upgrade changes the API that the copied helm code calls. Pin the version, since the helm files depend on the brain inputs and outputs.

## 78: How do you change the classes of a helm button without touching the variants?

Edit the base string passed to `cva`, which is the first argument, in the generated `hlm-button.ts`. Every variant gets those classes. Changing one variant means editing its entry in the `variants` object instead.

```ts
export const buttonVariants = cva(
  "inline-flex items-center justify-center rounded-md",
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground",
      },
    },
  },
);
```

## 79: How do you add a new button variant to the helm button?

Add a key to the `variant` object in the `cva` call and a matching class string. The `ButtonVariants` type is inferred from `cva`, so the new key appears in the `variant` input type without a separate edit. The class string must use CSS variables or Tailwind utilities you have defined.

```ts
variants: {
	variant: {
		// existing variants...
		success: 'bg-emerald-600 text-white hover:bg-emerald-700',
	},
},
```

## 80: How do you merge extra classes into a helm component?

Pass them with a `class` attribute, and `hlm` merges them with the component's classes. Tailwind conflicts resolve in favor of the later utility, so `class="px-6"` overrides the padding from the size. Use `hlm` directly when you write your own helm-style directive.

```html
<button hlmBtn class="w-full px-6">Continue</button>
```

## 81: How do you write your own helm-style directive that uses the classes() helper?

Import `classes` from the utils entry point and call it in the constructor. The function runs inside a reactive context, so inputs read inside it update the classes when they change. Keep the class string in one place so it is easy to find later.

```ts
import { Directive, input } from "@angular/core";
import { classes } from "@spartan-ng/helm/utils";

@Directive({
  selector: "span[appTag]",
  host: { "data-slot": "tag" },
})
export class AppTag {
  readonly tone = input<"neutral" | "danger">("neutral");

  constructor() {
    classes(() => [
      "inline-flex rounded-md px-2 text-xs",
      this.tone() === "danger" ? "bg-destructive text-white" : "bg-secondary",
    ]);
  }
}
```

## 82: How do you set default variant and size for all buttons in the app?

Use `provideBrnButtonConfig` from the generated button token file. The helm button reads the config through `injectBrnButtonConfig()`, and the token falls back to `default` for both variant and size. Put the provider in `app.config.ts`, and each button then starts with the defaults you set.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideBrnButtonConfig } from "@spartan-ng/helm/button";

export const appConfig: ApplicationConfig = {
  providers: [provideBrnButtonConfig({ variant: "outline", size: "sm" })],
};
```

## 83: How do you change a helm button's classes from code?

Call `setClass` on the `HlmButton` instance. The method stores the string in a signal that the constructor's `classes()` call reads. Get the instance with a template reference that uses `exportAs` `hlmBtn`.

```ts
import { Component } from "@angular/core";
import { HlmButton } from "@spartan-ng/helm/button";

@Component({
  selector: "app-toggle",
  template: `<button
    #btn="hlmBtn"
    hlmBtn
    (click)="btn.setClass('bg-destructive text-white')"
  >
    Mark
  </button>`,
  imports: [HlmButton],
})
export class ToggleComponent {}
```

## 84: How do you group related buttons together?

Use the `hlmButtonGroup` directive or the `hlm-button-group` element, and put the buttons inside. The helm button group also has `hlm-button-group-separator` and `hlm-button-group-text` for dividers and labels. Check the generated group styles for the spacing rules before you add custom CSS.

```html
<hlm-button-group>
  <button hlmBtn variant="outline">Day</button>
  <button hlmBtn variant="outline">Week</button>
  <button hlmBtn variant="outline">Month</button>
</hlm-button-group>
```

## 85: How do you lay out a multi-field form inside a dialog?

Use `hlm-field-group` to stack fields and `fieldset[hlmFieldSet]` with `legend[hlmFieldLegend]` for a labeled section. Each field uses `hlm-field`. Put the buttons in `hlm-dialog-footer` so they sit at the bottom of the content.

```html
<fieldset hlmFieldSet>
  <legend hlmFieldLegend>Profile</legend>
  <hlm-field-group>
    <hlm-field>
      <hlm-field-label>Name</hlm-field-label>
      <input hlmInput />
    </hlm-field>
  </hlm-field-group>
</fieldset>
```

## 86: How do you show a separator between field sections?

Use the `hlm-field-separator` element between two groups. It is a helm element in the field component, so you import it with the rest of the field imports. Prefer it over a manual `hr` so the spacing matches the field layout.

## 87: What does the helm combobox look like?

The combobox is built from `hlm-combobox`, `hlm-combobox-content`, `hlm-combobox-value` and `hlm-combobox-empty`, plus the `hlmComboboxList`, `hlmComboboxGroup` and `hlmComboboxLabel` attribute directives. Use `hlm-combobox-chips` and `hlm-combobox-multiple` for multi-select. The brain combobox supplies the open state, the filtering and the keyboard behavior, and the helm layer styles each part.

## 88: How does the helm select differ from a native select?

The helm select uses brain's select behavior and renders a styled listbox, so you get a custom panel. It has `hlm-select-group`, `hlm-select-label`, `hlm-select-placeholder` and `hlm-select-multiple` directives. A native `select` gives you the browser's own control, which works well on mobile without extra code.

## 89: How do you use the helm tabs in a page?

Put `hlm-tabs` around a `hlm-tabs-list` with one `hlmTabsTrigger` per tab, and one `hlmTabsContent` panel per tab. Use `ng-template[hlmTabsContentLazy]` when a panel is expensive, so it renders only when its tab is open. The tabs are styled by the helm layer, and the brain tabs handle the selection state.

## 90: How do you add a dropdown menu to a button?

Use the `hlmDropdownMenuTrigger` directive on a button, and wrap the items in `hlm-dropdown-menu`. The menu items use `hlmDropdownMenuItem`, and checkbox and radio items use `hlmDropdownMenuCheckbox` and `hlmDropdownMenuRadio`. Add `hlmDropdownMenuLabel`, `hlmDropdownMenuSeparator` and `hlmDropdownMenuShortcut` for structure.

## 91: How do you show toast messages in Spartan?

Place `<hlm-toaster />` once in your root template, and call the toast service from anywhere in the app. The toaster is built on the Sonner primitive from brain. Add `provideSpartanHlm()` so the toasts stay above the other overlays and fixed elements.

## 92: How do you render an avatar with a fallback?

Use the brain avatar directives. The `brnAvatar` directive or `brn-avatar` element is the container, and `brnAvatarFallback` is shown when there is no image. Style the image and fallback with Tailwind classes in your own template.

## 93: How do you build an accordion with Spartan?

Use the brain accordion directives, `brnAccordion`, `brnAccordionItem` and `brnAccordionHeader`, and wrap the helm styles around them. The brain accordion handles which item is open, and the header is the button that toggles it. Check the generated accordion files for the exact helm selectors before you use them.

## 94: How do you use a date picker with Spartan?

Use the helm date picker, which uses the brain calendar and date picker directives. For date-time values that need a time zone or locale, the `@spartan-ng/brain/date-time-luxon` entry point uses Luxon. Luxon is a peer dependency of the brain package, so you install it yourself.

## 95: How do you move a shadcn/ui project to Spartan?

Keep the Tailwind theme and the component naming, since Spartan uses the same CSS variable names and a similar variant API. Rewrite the markup into Angular templates and replace the React primitives with the brain directives. The copied code is a different framework, so plan a component-by-component port rather than a find and replace.

## 96: What is the trade-off between Spartan and Angular Material for a new app?

Spartan gives you the styled source and the Tailwind classes, so the design is easy to change. Material gives you a larger, long-running set of components and a theming system built around Material Design. Choose Spartan when your team wants to own the markup and already uses Tailwind. Choose Material when you want a standard look with less styling work.

## 97: How do you show an empty state with the helm empty components?

Use the `hlm-empty` element as the wrapper, and fill it with `hlm-empty-header`, `hlm-empty-media`, `hlmEmptyTitle` and `hlmEmptyDescription`. Put actions in `hlm-empty-content`. The `HlmEmptyImports` array from `@spartan-ng/helm/empty` contains all six components, so you import it once.

```ts
import { Component } from "@angular/core";
import { HlmButtonImports } from "@spartan-ng/helm/button";
import { HlmEmptyImports } from "@spartan-ng/helm/empty";

@Component({
  selector: "app-no-projects",
  imports: [HlmEmptyImports, HlmButtonImports],
  template: `
    <hlm-empty>
      <hlm-empty-header>
        <h3 hlmEmptyTitle>No projects yet</h3>
        <p hlmEmptyDescription>Create a project to get started.</p>
      </hlm-empty-header>
      <hlm-empty-content>
        <button hlmBtn>Create project</button>
      </hlm-empty-content>
    </hlm-empty>
  `,
})
export class NoProjectsComponent {}
```

## 98: Which components does the CLI list as available?

The README lists the primitives the `ui` generator can scaffold, including accordion, alert, button, dialog, field, table and tabs. The README also lists `icon`, but the template folders in the package have no icon directory, so icons come from `ng-icon` instead. Run `ng g @spartan-ng/cli:ui` with no name to see the current list.

## 99: What does hlmDialogOverlay do?

It is the directive for the backdrop behind a dialog, with the selector `[hlmDialogOverlay], hlm-dialog-overlay`. The `HlmDialogService` adds the exported overlay class to the backdrop of every dialog it opens. You rarely use it directly, but you can apply it to a custom dialog so the backdrop matches.

## 100: Why does a helm button show no styles after you add it?

The usual causes are a missing preset import, or a file outside the Tailwind source scan. Check that the styles entry point imports `@spartan-ng/brain/hlm-tailwind-preset.css` and that the theme blocks exist. In Tailwind v4, add an `@source` line that points at `libs/ui` when the generated folder is outside the automatic scan.

```css
@import "tailwindcss";
@source "../../libs/ui";
```

# Advanced Questions (101-150)

## 101: How does the helm button reuse the brain button behavior?

It uses Angular's `hostDirectives`. The `HlmButton` directive lists `BrnButton` as a host directive and forwards its `disabled` input. The host element gets the brain behavior and the helm classes at the same time, and you do not need to inject the brain directive yourself.

```ts
@Directive({
  selector: "button[hlmBtn], a[hlmBtn]",
  exportAs: "hlmBtn",
  hostDirectives: [{ directive: BrnButton, inputs: ["disabled"] }],
  host: { "data-slot": "button" },
})
export class HlmButton {}
```

## 102: Why does the button read its defaults from an injection token?

The token lets each app set its own default variant and size without editing the component. `injectBrnButtonConfig()` returns the provided value, or a built-in default when no provider is present. It is `optional: true`, so a component still renders in tests that do not provide the config.

## 103: How does classes() update the host without a [class] binding?

It calls the brain `brnClasses` helper inside an effect-like reactive context. When a signal the function reads changes, the helper adds and removes the returned classes on the host element. It leaves classes that other bindings set alone, so it does not fight with `[class]` or `class` attributes.

## 104: Where does the brain core entry point fit in?

`@spartan-ng/brain/core` holds shared helpers, including `brnClasses` and `cssClassesToArray`, which the dialog and other brain packages re-export. The `migrate-core` generator moves older imports from the legacy core library to this entry point. Import from `@spartan-ng/brain/core` in new code.

## 105: Why does Spartan split brain into secondary entry points?

Each component is its own entry point, such as `@spartan-ng/brain/dialog`, so a build only includes the components the app imports. The `migrate-brain-imports` generator moves older root imports to these entry points. Tree shaking then removes the code for components the app never uses.

## 106: Why do sheets and dialogs appear behind a fixed toaster in Angular 21?

The code comment in `provideSpartanHlm()` says that the Angular 21 CDK overlay `usePopover` behavior makes overlay components, such as sheets, dialogs and tooltips, render above `position: fixed` elements such as `hlm-toaster`. The helper sets `usePopover: false` in `OVERLAY_DEFAULT_CONFIG` to turn that behavior off. The comment does not explain the mechanism in detail, so check the CDK source if you need the exact cause.

## 107: How does the dialog handle focus?

The brain dialog is built on the CDK dialog, which traps focus inside the panel while it is open and returns focus when it closes. The inputs `autoFocus` and `restoreFocus` control the initial and return targets. Test the focus order in your own app, because the initial target depends on the first focusable element in the content.

## 108: How do you control where focus lands when a dialog opens?

Set `autoFocus` on the brain dialog. It accepts a boolean, a target value, or a selector string. Use `restoreFocus` to say where focus goes when the dialog closes, which is useful when the trigger is inside a list that re-renders.

## 109: How does the dialog set its ARIA role?

The brain dialog's `role` input accepts `dialog` or `alertdialog`, and the `ariaModal` input is a boolean. For a delete confirmation, set `role` to `alertdialog`, which tells assistive technology that the dialog needs an answer.

## 110: What label does the close button have, and why does it matter?

The content directive defaults `closeLabel` to `Close`. That text is the accessible name for the icon-only close button, so screen readers announce it. Change it to match the language of the page, for example by passing `closeLabel` in the service options.

## 111: How do you make an icon-only button accessible?

Give it an `aria-label` that names the action, because the icon has no text. The helm button's `size="icon"` variants exist for this case. Keep the `ng-icon` decorative, and the label carries the meaning.

```html
<button hlmBtn size="icon" aria-label="Delete item">
  <ng-icon name="lucideX" />
</button>
```

## 112: How does the field component wire up error messages for screen readers?

The brain field package provides `BrnFieldControlDescribedBy`, which links the control to the description and error ids, and `BrnFieldA11yService`, which tracks those ids. The directive links the field's description and error elements to the control by id. Confirm the rendered `aria-describedby` value in a test, because the exact attribute handling is in the brain source and not in the docs.

## 113: How would you test the ARIA roles of a Spartan dialog in unit tests?

Query by role rather than by class. The test should open the dialog and look for `getByRole('dialog')` or `getByRole('alertdialog')`, then check its accessible name. Because the dialog renders in a CDK overlay attached to `document.body`, query from the document, not from the fixture's native element.

```ts
import { screen } from "@testing-library/angular";

const dialog = screen.getByRole("dialog", { name: "Edit profile" });
```

## 114: What changes when a data table uses server-side data?

The docs example uses client-side row models, such as `createSortedRowModel()` and `createPaginatedRowModel()`. With server data, the sorting, filtering and paging run on the server, so you should not add the client row models for those features. Keep the request state in signals and reload the data when a sort or page signal changes. The TanStack remote-data example shows this pattern.

## 115: Why does the data table declare features with tableFeatures()?

`tableFeatures()` lists exactly which TanStack features the table uses. The docs say features you do not list are tree-shaken out of the bundle. This keeps the table small when you use only sorting and pagination, and it makes the table's capabilities visible in one place.

## 116: How do helm components fit a zoneless Angular app?

The helm components use signal inputs, `input()`, and the `classes()` helper reads signals, so the design fits a zoneless app. The brain components also keep their state in signals. Check any third-party table or chart code for zone assumptions, and test your own pages without zone.js before you switch.

## 117: How does the theme prefix affect nested themes?

With a prefix, the generator writes selectors such as `:root .theme-zinc` and `:root.dark .theme-zinc`. Nested elements inherit the variables from the closest element with the class, so a section can use a different palette from the rest of the page. Keep the prefix short, and put the class on a wrapper that the section owns.

## 118: How do you avoid a flash of the wrong theme on page load?

Set the `dark` class on `<html>` before Angular boots, for example in a small inline script in `index.html`. The script reads the saved choice or the system preference. If you render on the server, set the class in the server response as well. The Spartan docs link an external guide for this step.

## 119: What do you check when you upgrade Angular within the Spartan support window?

Check the peer ranges. The brain package requires Angular 21 up to, but not including, 23, and the CLI requires 21 or later. Run `ng update`, then the Spartan migrations for the release, then the test suite. The docs list Angular 21 as supported until November 2026, and that date has passed, so an app on Angular 21 should move to Angular 22 as soon as it can.

## 120: How do you upgrade a project from Angular 21 to Angular 22 with Spartan?

Upgrade Angular with `ng update` first, then update `@spartan-ng/brain` and `@spartan-ng/cli` to versions that accept Angular 22. Run the migration generators from the release notes in order, and commit after each one. Review the `components.json` file afterward, because its `style` and `importAlias` values control generated paths.

## 121: How do the migration generators keep upgrades safe?

Each one is a schematic that reads the workspace tree and rewrites matching code. For example, `migrate-brn-switch-changed-event` renames an output from `changed` to `checkedChange`. Because the changes are code edits, you review them in git. Run one migration, test the app, then run the next.

## 122: What is the difference between migrate-helm-imports and migrate-helm-libraries?

`migrate-helm-imports` changes import paths in your code to the new entry point structure. `migrate-helm-libraries` updates the helm libraries that the CLI generated, so their code matches the latest release. Run the imports migration first, then the libraries migration, so the code uses the new paths when it is updated.

## 123: What does migrate-brn-checkbox-changed-event change?

It renames the `changed` event on `brn-checkbox` to `checkedChange`. Any template that binds `(changed)` on the checkbox is updated to bind `(checkedChange)`. The same pattern applies to `brn-switch` through `migrate-brn-switch-changed-event`.

## 124: What does migrate-select change?

The README describes it as moving `brn-select` and `hlm-select` to `openChange` and active descendants. Existing code that listens to the old open event or reads the old active item is updated to the newer names. Check the select's behavior in your app after the migration, because keyboard focus changes can affect tests.

## 125: How do you run a healthcheck in CI?

Run the healthcheck generator without `--autoFix`, so it only reports problems and does not change files. Confirm in your own run that a failing check returns a non-zero exit code before you rely on it to fail the build.

```bash
ng g @spartan-ng/cli:healthcheck
```

## 126: What license do Spartan's packages use, and what does that allow?

The `@spartan-ng/brain` and `@spartan-ng/cli` packages both declare the MIT license in their `package.json`. MIT lets you use, copy, change and ship the code in commercial products, as long as you keep the license notice. Because the helm code is copied into your repository, that code becomes part of your project under your own license terms.

## 127: How does Spartan compare with shadcn/ui?

Both give you copied, editable component source styled with Tailwind, and both use the same kind of CSS variables, such as `--primary`. shadcn/ui is a React project built on Radix primitives. Spartan is an Angular project built on its own brain primitives, which use `@angular/cdk`. The code comments in Spartan describe the helm styles as shadcn-like, so the visual style is close, but the APIs and templates are different.

## 128: What does the data-slot attribute on helm components do?

Each helm directive sets a `data-slot` attribute on its host, such as `data-slot="button"` for `hlmBtn` and `data-slot="table"` for `table[hlmTable]`. The attribute gives you a stable hook for styling and testing that does not depend on class names. Target it from your own CSS or from a test query when you want to avoid class names.

```css
[data-slot="button"] {
  letter-spacing: 0.01em;
}
```

## 129: How are the helm style classes like spartan-button-variant-default defined?

They are defined in the CLI's `style-<name>.css` files, and each file wraps its rules in a `.style-<name>` selector. The rules use `@apply` with Tailwind utilities, so the class names resolve to real CSS when the build runs. Because the helm code uses class names rather than inline utilities, you can change a whole variant in one place.

## 130: What does hlmDialogOverlay need from the theme?

The overlay class is exported as `hlmDialogOverlayClass` from the dialog overlay file. `HlmDialogService` adds it to the backdrop of each dialog it opens. The CSS that styles the overlay is in the CLI style files, and those files use data attributes such as `data-open` and `data-closed` for animation, as the alert dialog overlay does.

## 131: How do Spartan dialogs animate on open and close?

The style files apply Tailwind animation utilities based on data attributes. For example, the alert dialog overlay uses `data-open:animate-in` and `data-closed:animate-out`, with fade and zoom classes. The brain dialog tracks a `phase` signal with the values `closed`, `closing` and `open`, which you can read to time your own effects.

## 132: How do you control where an overlay is positioned?

The brain dialog exposes `attachTo` and `attachPositions` inputs for connected positions, and `positionStrategy` and `scrollStrategy` for lower-level control. `scrollStrategy` accepts `close` or `reposition`. Use these only when the default centered dialog does not fit the layout, such as a panel anchored to a button.

## 133: How does a brain dialog report its state to the parent?

It exposes a `state` input that accepts `open` or `closed`, and a `stateChanged` output that emits the new state. The `closed` output emits the result value. A parent that needs the result can use `closed`, while a service-opened dialog can use `closed$` on the returned `BrnDialogRef`.

```html
<hlm-dialog (stateChanged)="onState($event)" (closed)="onClosed($event)">
  <!-- trigger and content -->
</hlm-dialog>
```

## 134: What is the difference between closed and closing$ on the dialog?

`closed` fires after the dialog has finished closing and carries the result. `closing$` is an observable on `BrnDialogRef` that fires when the close begins. Use `closing$` to start a cleanup step, and `closed` for the final result. Mixing the two up can leave a form state stale if you reset it too early.

## 135: What does the ErrorStateMatcher class do in brain forms?

It is the class that decides when a form control shows an error state. The brain forms package also exports `ShowOnDirtyErrorStateMatcher`, which is a variant that shows the error once the user has changed the control. Check the brain forms source for the exact rule of the base class before you rely on it.

## 136: Why does the table keep hlmTableContainer separate from hlmTable?

The container is the `div` that wraps the table, and the table is the element that holds the rows. Its class, `spartan-table-container`, is meant to give the table a scrollable area, so the table can scroll horizontally on small screens without breaking the page layout. Check the generated class rules in the style file to confirm the exact behavior. Put the container around any table that could be wider than its parent.

## 137: How do you handle a large data table with thousands of rows?

Render a window of rows rather than all of them, or paginate on the server. The docs example uses client-side pagination, which only renders one page of rows at a time. For a very large data set, use a virtual list or a virtualized table library, because the static table markup renders every row you pass in.

## 138: How do you design a dark theme that still meets contrast needs?

Pick the foreground and background pairs in both `:root` and `.dark`, and check each pair with a contrast tool against WCAG 2.2 targets. Spartan pairs each background variable with a foreground variable, such as `--primary` and `--primary-foreground`, so check every pair. Do not invert the palette automatically, because some colors lose contrast when inverted.

## 139: What should a team write down before it adopts Spartan?

It should record the pinned brain and CLI versions, the import alias and style in `components.json`, the Angular versions it supports, and the process for regenerating copied components. The team should also list the components it customizes, so a future regeneration knows what to merge. Without that record, a regeneration can silently replace local changes.

## 140: How do you pin Spartan versions safely?

Use exact versions for `@spartan-ng/brain` and `@spartan-ng/cli` in `package.json`, such as `1.11.3`, and not a caret range. Brain's API is what the helm code calls, so a minor upgrade can change a directive input. Upgrade in one commit, run the migrations, and test the app before you merge.

## 141: What is the risk of editing copied helm code?

Your edits are not updated by the CLI, so they can drift from the upstream code. When Spartan changes a helm component, you must merge those changes by hand, and a regeneration can overwrite local edits. Keep edits small and in one place per component, and note them in a changelog for the team.

## 142: How does the healthcheck relate to copied code drift?

The healthcheck looks for specific outdated patterns in your Spartan code, such as the checks named for the dialog portal, the input id and the menu. Its checks are a fixed list in the CLI source, not a diff against the upstream templates. Run it after an upgrade, and use the migration generators for the breaking changes it finds.

## 143: What are the signal forms in the Spartan docs?

Signal Forms are Angular's signal-based form API in `@angular/forms/signals`, and the Spartan docs cover them next to Reactive Forms. You keep the data in a signal, wrap it with `form()`, and bind each field with the `[formField]` directive instead of `formControlName`. Because `hlmInput` is a directive on a native `input`, it only adds styles and the form binding works as it does on any input. Custom controls must support the API themselves, so check each brain control you use before you move a form over.

## 144: How does Spartan keep brain and helm in sync during a breaking change?

The brain release ships with migration generators, and the CLI runs them against your code. A breaking change in brain, such as an output rename, gets a migration that rewrites the template bindings. The helm code is then regenerated or patched to match. This is why the upgrade order matters: update brain, then run the migrations, then regenerate.

## 145: How does the copy-in model affect bundle size?

The app only compiles the helm components you copied, and the brain entry points it imports. Unused helm components stay out of the build. Unused brain entry points are removed by tree shaking, because each component is its own secondary entry point.

## 146: How would you add Spartan to an existing Angular app with its own styles.css?

Run `ng g @spartan-ng/cli:init` and review the diff of `styles.css`, which the generator edits. Make sure the Tailwind layer imports come first and the preset import follows them. Keep your own global rules below the preset, and check that they do not override the Spartan variables.

```css
@layer theme, base, components, utilities;
@import "tailwindcss/theme.css" layer(theme);
@import "tailwindcss/preflight.css" layer(base);
@import "tailwindcss/utilities.css";
@import "@spartan-ng/brain/hlm-tailwind-preset.css";

/* your global rules go below */
```

## 147: How would you use a custom import alias in an Nx monorepo?

Set `importAlias` in `components.json` to your scope, such as `@acme/ui`, before you generate the first component. Then add the matching path mapping in `tsconfig.base.json`, so every app imports the shared helm code through that alias. Generate the components as buildable libraries, so other apps can depend on them through Nx.

## 148: A build fails with "Cannot find module @spartan-ng/helm/button". What do you check?

Check that the component was generated, and that the folder exists under `componentsPath`. Then check that the path mapping in `tsconfig` uses the same `importAlias` as `components.json`. A mismatch between the alias and the mapping is the usual cause, so align them and rebuild.

## 149: A team wants to move a large Angular Material app to Spartan. How do you plan it?

Start with a small screen, such as a settings page, and port its components to helm and brain one at a time. Map each Material component to a Spartan equivalent and note the gaps. Keep both libraries in the app while you port, and remove Material only after the last screen moves. Expect design work, because the theme and the look both change.

## 150: How would you decide whether Spartan fits a project?

Check the Angular version the project needs against Spartan's support window, which the docs list as Angular 22 for now. Check that the team accepts copied code and wants to own the markup, and that it uses Tailwind v4. Then check the gaps the docs show, such as the form and data table pages. Finally, build one real screen in a spike before you commit to it.
