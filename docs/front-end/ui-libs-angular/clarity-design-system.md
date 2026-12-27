# Clarity Design System Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions and answers about the Clarity Design System: 50 easy, 50 moderate and 50 advanced. It targets @clr/angular and @clr/ui 19.0.0, which peer-depend on Angular 22, and @cds/core 6.17.0 for the web components. Check the version in the package you use, because Clarity has changed its release model and its Angular support over time.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the Clarity Design System, and which packages make it up?](#1-what-is-the-clarity-design-system-and-which-packages-make-it-up)
- [2: What is the difference between @clr/ui and @clr/angular?](#2-what-is-the-difference-between-clrui-and-clrangular)
- [3: How do you add Clarity's styles to an Angular project?](#3-how-do-you-add-claritys-styles-to-an-angular-project)
- [4: Which Angular version does @clr/angular 19.0.0 support?](#4-which-angular-version-does-clrangular-1900-support)
- [5: How do you import the datagrid in a standalone component?](#5-how-do-you-import-the-datagrid-in-a-standalone-component)
- [6: Why should you avoid importing from the @clr/angular root?](#6-why-should-you-avoid-importing-from-the-clrangular-root)
- [7: What is ClarityModule?](#7-what-is-claritymodule)
- [8: How do you register icons for clr-icon?](#8-how-do-you-register-icons-for-clr-icon)
- [9: How do you set light or dark theme in a Clarity app?](#9-how-do-you-set-light-or-dark-theme-in-a-clarity-app)
- [10: What is the clr-datagrid component?](#10-what-is-the-clr-datagrid-component)
- [11: What does clrDgField do on a clr-dg-column?](#11-what-does-clrdgfield-do-on-a-clr-dg-column)
- [12: How do you show rows in a datagrid?](#12-how-do-you-show-rows-in-a-datagrid)
- [13: How do you show a loading state in the datagrid?](#13-how-do-you-show-a-loading-state-in-the-datagrid)
- [14: What is clr-dg-placeholder for?](#14-what-is-clr-dg-placeholder-for)
- [15: How does single or multi selection work in the datagrid?](#15-how-does-single-or-multi-selection-work-in-the-datagrid)
- [16: What does clr-dg-page-size do?](#16-what-does-clr-dg-page-size-do)
- [17: How do you sort a datagrid column by default?](#17-how-do-you-sort-a-datagrid-column-by-default)
- [18: What is clrDgTotalItems for?](#18-what-is-clrdgtotalitems-for)
- [19: How do you build a wizard in Clarity Angular?](#19-how-do-you-build-a-wizard-in-clarity-angular)
- [20: How do you open and close a clr-modal?](#20-how-do-you-open-and-close-a-clr-modal)
- [21: What is the modal-body class used for?](#21-what-is-the-modal-body-class-used-for)
- [22: How do you build a text input with a label and helper text?](#22-how-do-you-build-a-text-input-with-a-label-and-helper-text)
- [23: What does clrIfError do?](#23-what-does-clriferror-do)
- [24: Which directive gives a textarea Clarity styling?](#24-which-directive-gives-a-textarea-clarity-styling)
- [25: How do you add a checkbox?](#25-how-do-you-add-a-checkbox)
- [26: What is a clrSelect element?](#26-what-is-a-clrselect-element)
- [27: What is the clrDate directive?](#27-what-is-the-clrdate-directive)
- [28: What is clrPassword used for?](#28-what-is-clrpassword-used-for)
- [29: What is clrRange?](#29-what-is-clrrange)
- [30: What are the Clarity Core web components?](#30-what-are-the-clarity-core-web-components)
- [31: How do you load one Clarity Core component?](#31-how-do-you-load-one-clarity-core-component)
- [32: How do you use cds-modal in an Angular template?](#32-how-do-you-use-cds-modal-in-an-angular-template)
- [33: What sizes does cds-modal accept?](#33-what-sizes-does-cds-modal-accept)
- [34: What does clr-vertical-nav do?](#34-what-does-clr-vertical-nav-do)
- [35: How do you add a link to a vertical navigation?](#35-how-do-you-add-a-link-to-a-vertical-navigation)
- [36: What is clr-tree?](#36-what-is-clr-tree)
- [37: What is a timeline in Clarity?](#37-what-is-a-timeline-in-clarity)
- [38: What is the clr-stepper component?](#38-what-is-the-clr-stepper-component)
- [39: What does clr-combobox do?](#39-what-does-clr-combobox-do)
- [40: What is the difference between clr-combobox and clrSelect?](#40-what-is-the-difference-between-clr-combobox-and-clrselect)
- [41: What are Clarity design tokens?](#41-what-are-clarity-design-tokens)
- [42: How do you change one Clarity colour?](#42-how-do-you-change-one-clarity-colour)
- [43: What is the clr-card component?](#43-what-is-the-clr-card-component)
- [44: What is clr-alert?](#44-what-is-clr-alert)
- [45: What is the Clarity button?](#45-what-is-the-clarity-button)
- [46: What is a clr-badge used for?](#46-what-is-a-clr-badge-used-for)
- [47: What is clr-breadcrumbs?](#47-what-is-clr-breadcrumbs)
- [48: What does clr-accordion do?](#48-what-does-clr-accordion-do)
- [49: What is the clr-tabs pattern?](#49-what-is-the-clr-tabs-pattern)
- [50: Which Clarity entry point gives you the datagrid, the wizard and the modal?](#50-which-clarity-entry-point-gives-you-the-datagrid-the-wizard-and-the-modal)

### Moderate Questions (51-100)

- [51: How do you load data from a server into a datagrid, one page at a time?](#51-how-do-you-load-data-from-a-server-into-a-datagrid-one-page-at-a-time)
- [52: What does the clrDgRefresh output do, and when does it fire?](#52-what-does-the-clrdgrefresh-output-do-and-when-does-it-fire)
- [53: What is clrDgSelectionType, and how does it replace clrDgRowSelection?](#53-what-is-clrdgselectiontype-and-how-does-it-replace-clrdgrowselection)
- [54: How do you keep a selection when the rows change, for example after a page change?](#54-how-do-you-keep-a-selection-when-the-rows-change-for-example-after-a-page-change)
- [55: How do you add a row action menu in a datagrid?](#55-how-do-you-add-a-row-action-menu-in-a-datagrid)
- [56: How do you show or hide columns that the user chooses?](#56-how-do-you-show-or-hide-columns-that-the-user-chooses)
- [57: How do you write a custom filter for a column?](#57-how-do-you-write-a-custom-filter-for-a-column)
- [58: How do you show extra details for one row?](#58-how-do-you-show-extra-details-for-one-row)
- [59: How do you build a tree grid in the datagrid?](#59-how-do-you-build-a-tree-grid-in-the-datagrid)
- [60: How do you handle very long lists in the datagrid?](#60-how-do-you-handle-very-long-lists-in-the-datagrid)
- [61: How do you make a wizard step block navigation until the form is valid?](#61-how-do-you-make-a-wizard-step-block-navigation-until-the-form-is-valid)
- [62: How do you run your own code before the wizard moves to the next page?](#62-how-do-you-run-your-own-code-before-the-wizard-moves-to-the-next-page)
- [63: How do you add a custom button to a wizard?](#63-how-do-you-add-a-custom-button-to-a-wizard)
- [64: How do you make a wizard step appear in a page, not a modal?](#64-how-do-you-make-a-wizard-step-appear-in-a-page-not-a-modal)
- [65: How do you use a clr-side-panel instead of a modal?](#65-how-do-you-use-a-clr-side-panel-instead-of-a-modal)
- [66: How do you stop a modal from closing when the user clicks outside it?](#66-how-do-you-stop-a-modal-from-closing-when-the-user-clicks-outside-it)
- [67: How do you give a modal an accessible name?](#67-how-do-you-give-a-modal-an-accessible-name)
- [68: How do you combine a form and a modal so the form submits and closes?](#68-how-do-you-combine-a-form-and-a-modal-so-the-form-submits-and-closes)
- [69: How do you build a multi-select combobox from an array?](#69-how-do-you-build-a-multi-select-combobox-from-an-array)
- [70: How do you let users type a value that is not in the list?](#70-how-do-you-let-users-type-a-value-that-is-not-in-the-list)
- [71: How do you compare two combobox values that are different objects with the same id?](#71-how-do-you-compare-two-combobox-values-that-are-different-objects-with-the-same-id)
- [72: How do you build a lazy tree that loads children on expand?](#72-how-do-you-build-a-lazy-tree-that-loads-children-on-expand)
- [73: How do you build a tree from a recursive data structure?](#73-how-do-you-build-a-tree-from-a-recursive-data-structure)
- [74: How do you make a vertical navigation collapsible and keep groups open?](#74-how-do-you-make-a-vertical-navigation-collapsible-and-keep-groups-open)
- [75: How do you mark the current link in a vertical nav?](#75-how-do-you-mark-the-current-link-in-a-vertical-nav)
- [76: What is the stepper, and how is it different from the wizard?](#76-what-is-the-stepper-and-how-is-it-different-from-the-wizard)
- [77: How do you open a specific stepper panel first?](#77-how-do-you-open-a-specific-stepper-panel-first)
- [78: How do you validate a stepper step before the next one opens?](#78-how-do-you-validate-a-stepper-step-before-the-next-one-opens)
- [79: What is clr-timeline good for, and how do you show the current step?](#79-what-is-clr-timeline-good-for-and-how-do-you-show-the-current-step)
- [80: How do you keep a timeline accessible to screen readers?](#80-how-do-you-keep-a-timeline-accessible-to-screen-readers)
- [81: How do you change the look of Clarity without rewriting components?](#81-how-do-you-change-the-look-of-clarity-without-rewriting-components)
- [82: What is the cds-theme attribute, and what values does it accept?](#82-what-is-the-cds-theme-attribute-and-what-values-does-it-accept)
- [83: How do you add a dark mode toggle to an Angular app?](#83-how-do-you-add-a-dark-mode-toggle-to-an-angular-app)
- [84: How do you use a Clarity Core component inside an Angular form?](#84-how-do-you-use-a-clarity-core-component-inside-an-angular-form)
- [85: Why might a Core component fail to render in an Angular app?](#85-why-might-a-core-component-fail-to-render-in-an-angular-app)
- [86: How do you test a component that uses clr-datagrid with Angular's TestBed?](#86-how-do-you-test-a-component-that-uses-clr-datagrid-with-angulars-testbed)
- [87: How do you test a modal opened with clrModalOpen?](#87-how-do-you-test-a-modal-opened-with-clrmodalopen)
- [88: How do you test the wizard's Next button when a page is invalid?](#88-how-do-you-test-the-wizards-next-button-when-a-page-is-invalid)
- [89: How do you handle ExpressionChangedAfterItHasBeenChecked errors with Clarity controls?](#89-how-do-you-handle-expressionchangedafterithasbeenchecked-errors-with-clarity-controls)
- [90: What is the best way to use Clarity with zoneless Angular?](#90-what-is-the-best-way-to-use-clarity-with-zoneless-angular)
- [91: How do you make Clarity forms accessible?](#91-how-do-you-make-clarity-forms-accessible)
- [92: How do you move focus to a Clarity element when it appears?](#92-how-do-you-move-focus-to-a-clarity-element-when-it-appears)
- [93: What does clrRovingTabindex do?](#93-what-does-clrrovingtabindex-do)
- [94: What does clrKeyFocus do?](#94-what-does-clrkeyfocus-do)
- [95: How do you keep the datagrid usable with a keyboard?](#95-how-do-you-keep-the-datagrid-usable-with-a-keyboard)
- [96: How do you show a confirmation before a destructive action in a Clarity app?](#96-how-do-you-show-a-confirmation-before-a-destructive-action-in-a-clarity-app)
- [97: What is clrLoading used for?](#97-what-is-clrloading-used-for)
- [98: How do you show a spinner for a long region on the page?](#98-how-do-you-show-a-spinner-for-a-long-region-on-the-page)
- [99: How do you show a progress bar in Clarity?](#99-how-do-you-show-a-progress-bar-in-clarity)
- [100: What is the trade-off between Clarity's Angular components and Clarity Core?](#100-what-is-the-trade-off-between-claritys-angular-components-and-clarity-core)

### Advanced Questions (101-150)

- [101: How is Clarity Angular split across npm packages, and why does that matter?](#101-how-is-clarity-angular-split-across-npm-packages-and-why-does-that-matter)
- [102: Why does @clr/angular 19 depend on @clr/ui at the exact same version?](#102-why-does-clrangular-19-depend-on-clrui-at-the-exact-same-version)
- [103: How do you upgrade Clarity Angular to a new major version?](#103-how-do-you-upgrade-clarity-angular-to-a-new-major-version)
- [104: What do the migration schematics change?](#104-what-do-the-migration-schematics-change)
- [105: How does the datagrid work when it has a million rows?](#105-how-does-the-datagrid-work-when-it-has-a-million-rows)
- [106: What does clrVirtualRowsTrackBy do, and why does it matter for speed?](#106-what-does-clrvirtualrowstrackby-do-and-why-does-it-matter-for-speed)
- [107: Why do custom cell templates slow down a large datagrid?](#107-why-do-custom-cell-templates-slow-down-a-large-datagrid)
- [108: How does Clarity use Angular's change detection internally?](#108-how-does-clarity-use-angulars-change-detection-internally)
- [109: Does Clarity Angular work with zoneless Angular?](#109-does-clarity-angular-work-with-zoneless-angular)
- [110: How do Clarity overlays, such as dropdowns and popovers, get positioned?](#110-how-do-clarity-overlays-such-as-dropdowns-and-popovers-get-positioned)
- [111: What is clrContext and clrContextRedact in the package?](#111-what-is-clrcontext-and-clrcontextredact-in-the-package)
- [112: How does Clarity handle focus inside a modal?](#112-how-does-clarity-handle-focus-inside-a-modal)
- [113: How does Clarity support keyboard navigation in its components?](#113-how-does-clarity-support-keyboard-navigation-in-its-components)
- [114: How accessible are Clarity's components out of the box?](#114-how-accessible-are-claritys-components-out-of-the-box)
- [115: What does a11y stylesheet partial contain, and how do you use it?](#115-what-does-a11y-stylesheet-partial-contain-and-how-do-you-use-it)
- [116: How do you support reduced motion in a Clarity app?](#116-how-do-you-support-reduced-motion-in-a-clarity-app)
- [117: What are the main differences between Clarity Core's web components and Angular's components?](#117-what-are-the-main-differences-between-clarity-cores-web-components-and-angulars-components)
- [118: How does Clarity Core use shadow DOM?](#118-how-does-clarity-core-use-shadow-dom)
- [119: How do you style inside a Core component's shadow DOM?](#119-how-do-you-style-inside-a-core-components-shadow-dom)
- [120: What is the cost of loading all of Clarity Core on one page?](#120-what-is-the-cost-of-loading-all-of-clarity-core-on-one-page)
- [121: Can you server-side render Clarity Core components?](#121-can-you-server-side-render-clarity-core-components)
- [122: Does Clarity Angular support SSR and hydration?](#122-does-clarity-angular-support-ssr-and-hydration)
- [123: What does a platformId guard look like in your own Clarity code?](#123-what-does-a-platformid-guard-look-like-in-your-own-clarity-code)
- [124: How do you find out whether an open source Clarity project is still maintained?](#124-how-do-you-find-out-whether-an-open-source-clarity-project-is-still-maintained)
- [125: What is the current maintenance status of Clarity after the Broadcom acquisition of VMware?](#125-what-is-the-current-maintenance-status-of-clarity-after-the-broadcom-acquisition-of-vmware)
- [126: How do you translate Clarity's built-in strings, such as the datagrid's pagination labels?](#126-how-do-you-translate-claritys-built-in-strings-such-as-the-datagrids-pagination-labels)
- [127: What is the risk of putting user input into a Clarity cell with innerHTML?](#127-what-is-the-risk-of-putting-user-input-into-a-clarity-cell-with-innerhtml)
- [128: Does a Clarity alert or modal sanitize the content you project into it?](#128-does-a-clarity-alert-or-modal-sanitize-the-content-you-project-into-it)
- [129: How do you protect a datagrid that shows sensitive fields?](#129-how-do-you-protect-a-datagrid-that-shows-sensitive-fields)
- [130: How do you handle a datagrid that fetches data from a server with slow pages?](#130-how-do-you-handle-a-datagrid-that-fetches-data-from-a-server-with-slow-pages)
- [131: How do you handle an error from the server in a datagrid?](#131-how-do-you-handle-an-error-from-the-server-in-a-datagrid)
- [132: How do you keep the wizard's state after the user leaves and comes back?](#132-how-do-you-keep-the-wizards-state-after-the-user-leaves-and-comes-back)
- [133: How do you link a wizard to the browser's URL?](#133-how-do-you-link-a-wizard-to-the-browsers-url)
- [134: How do you migrate an app from the root ClarityModule import to entry points?](#134-how-do-you-migrate-an-app-from-the-root-claritymodule-import-to-entry-points)
- [135: Why would an app built on Angular 21 fail to install @clr/angular 19?](#135-why-would-an-app-built-on-angular-21-fail-to-install-clrangular-19)
- [136: How do you check which Angular versions a Clarity release supports?](#136-how-do-you-check-which-angular-versions-a-clarity-release-supports)
- [137: How would you design a theme for a product that has its own brand colours?](#137-how-would-you-design-a-theme-for-a-product-that-has-its-own-brand-colours)
- [138: How do you check contrast after a custom theme?](#138-how-do-you-check-contrast-after-a-custom-theme)
- [139: Scenario: a datagrid is slow after a sort on 20,000 rows. What do you check?](#139-scenario-a-datagrid-is-slow-after-a-sort-on-20000-rows-what-do-you-check)
- [140: Scenario: a wizard's Next button stays disabled even after the form is valid. What do you check?](#140-scenario-a-wizards-next-button-stays-disabled-even-after-the-form-is-valid-what-do-you-check)
- [141: Scenario: a modal opens behind the page content on one screen only. What do you check?](#141-scenario-a-modal-opens-behind-the-page-content-on-one-screen-only-what-do-you-check)
- [142: Scenario: a combobox shows the wrong selected label after a server reload. What do you check?](#142-scenario-a-combobox-shows-the-wrong-selected-label-after-a-server-reload-what-do-you-check)
- [143: Scenario: you must give a new team the Clarity skills in two weeks. What should they learn first?](#143-scenario-you-must-give-a-new-team-the-clarity-skills-in-two-weeks-what-should-they-learn-first)
- [144: How do you write unit tests for a custom Clarity-based component with Jest or Vitest?](#144-how-do-you-write-unit-tests-for-a-custom-clarity-based-component-with-jest-or-vitest)
- [145: How do you test that a Clarity datagrid sorts rows?](#145-how-do-you-test-that-a-clarity-datagrid-sorts-rows)
- [146: How do you run end-to-end tests against Clarity components?](#146-how-do-you-run-end-to-end-tests-against-clarity-components)
- [147: What should you check before you upgrade Clarity in a production app?](#147-what-should-you-check-before-you-upgrade-clarity-in-a-production-app)
- [148: How do you decide between Clarity and another Angular UI library for a new product?](#148-how-do-you-decide-between-clarity-and-another-angular-ui-library-for-a-new-product)
- [149: What are the main risks of building on Clarity in the current maintenance climate?](#149-what-are-the-main-risks-of-building-on-clarity-in-the-current-maintenance-climate)
- [150: How would you design a team's use of Clarity so it stays maintainable?](#150-how-would-you-design-a-teams-use-of-clarity-so-it-stays-maintainable)

---

# Easy Questions (1-50)

## 1: What is the Clarity Design System, and which packages make it up?

Clarity is an open source design system from VMware, now maintained under Broadcom. It has three main npm packages. @clr/ui is the CSS library, @clr/angular holds the Angular components that use that CSS, and @cds/core is a set of framework-neutral web components with a `cds-` prefix.

## 2: What is the difference between @clr/ui and @clr/angular?

@clr/ui gives you the CSS classes and the stylesheet, such as `clr-ui.min.css`. @clr/angular gives you Angular components and directives, such as `clr-datagrid` and `clr-wizard`, and it depends on @clr/ui for its styles. You install both for an Angular app.

```bash
npm install @clr/ui@19.0.0 @clr/angular@19.0.0
```

## 3: How do you add Clarity's styles to an Angular project?

Add the minified stylesheet to the `styles` array in `angular.json`. You can also import it from your global stylesheet.

```json
{
  "projects": {
    "app": {
      "architect": {
        "build": {
          "options": {
            "styles": ["node_modules/@clr/ui/clr-ui.min.css", "src/styles.scss"]
          }
        }
      }
    }
  }
}
```

## 4: Which Angular version does @clr/angular 19.0.0 support?

Its peer dependencies require `@angular/core` ^22.0.0, along with matching `@angular/cdk`, `common`, `forms`, `platform-browser` and `router`. Older Clarity releases targeted older Angular versions, so check the peer range before you upgrade your app.

## 5: How do you import the datagrid in a standalone component?

Import the module from its entry point, not from the package root. The datagrid entry point is `@clr/angular/data/datagrid`.

```ts
import { Component } from "@angular/core";
import { ClrDatagridModule } from "@clr/angular/data/datagrid";

@Component({
  selector: "app-users",
  imports: [ClrDatagridModule],
  templateUrl: "./users.html",
})
export class UsersComponent {}
```

## 6: Why should you avoid importing from the @clr/angular root?

Since v19, importing from the root and using `ClarityModule` are deprecated. The root bundle pulls in more code than you need. Entry points like `@clr/angular/modal` or `@clr/angular/forms` let the build tree-shake the parts you never use.

## 7: What is ClarityModule?

`ClarityModule` is the older NgModule that imported every Clarity component at once. It is marked `@deprecated since v19` in the type definitions. New code should import the specific module it needs, such as `ClrModalModule`.

## 8: How do you register icons for clr-icon?

Call `ClarityIcons.addIcons` with the icon shapes you use, then add `ClrIcon` to the component imports. Shapes are exported from `@clr/angular/icon`.

```ts
import { Component } from "@angular/core";
import { ClarityIcons, ClrIcon, userIcon } from "@clr/angular/icon";

ClarityIcons.addIcons(userIcon);

@Component({
  selector: "app-profile",
  imports: [ClrIcon],
  template: `<clr-icon shape="user"></clr-icon>`,
})
export class ProfileComponent {}
```

## 9: How do you set light or dark theme in a Clarity app?

Set the `cds-theme` attribute on the `body` element. The documented values are `light` and `dark`. The stylesheets also define `compact`, `high-contrast` and `low-motion` selectors.

```html
<body cds-theme="dark">
  <app-root></app-root>
</body>
```

## 10: What is the clr-datagrid component?

It is a data table with sorting, filtering, selection, pagination, and optional tree and virtual scrolling. You declare columns with `clr-dg-column`, rows with `*clrDgItems`, and a pager with `clr-dg-pagination`.

## 11: What does clrDgField do on a clr-dg-column?

It names the object property the column reads. Sorting and string filtering use that field by default. You can use a template for custom cell output.

## 12: How do you show rows in a datagrid?

Use the `*clrDgItems` structural directive with a `let item of items` expression. Inside it, one `clr-dg-row` renders per item and sets `[clrDgItem]`.

```html
<clr-datagrid>
  <clr-dg-column [clrDgField]="'name'">Name</clr-dg-column>
  <clr-dg-column [clrDgField]="'email'">Email</clr-dg-column>

  <clr-dg-row *clrDgItems="let user of users" [clrDgItem]="user">
    <clr-dg-cell>{{ user.name }}</clr-dg-cell>
    <clr-dg-cell>{{ user.email }}</clr-dg-cell>
  </clr-dg-row>

  <clr-dg-footer>
    <clr-dg-pagination #pagination [clrDgPageSize]="10">
      {{ pagination.firstItem + 1 }} - {{ pagination.lastItem + 1 }} of {{
      pagination.totalItems }}
    </clr-dg-pagination>
  </clr-dg-footer>
</clr-datagrid>
```

## 13: How do you show a loading state in the datagrid?

Bind a boolean to `[clrDgLoading]` on `clr-datagrid`. Clarity shows a loading overlay while it is `true`. Pair it with `clrDgSkeletonLoading` if you want skeleton rows.

## 14: What is clr-dg-placeholder for?

It shows a message when there are no rows to display, or when a filter hides all of them. It sits inside `clr-datagrid` next to the rows.

## 15: How does single or multi selection work in the datagrid?

Bind an array to `[(clrDgSelected)]` and set `[clrDgSelectionType]` to a `SelectionType` value. Each row shows a checkbox, or a radio button for single selection. The selected items are written back to your array.

## 16: What does clr-dg-page-size do?

It renders a select that lets the user change how many rows a page holds. It works with the `clr-dg-pagination` component, which owns the page state.

## 17: How do you sort a datagrid column by default?

Give the column a sort order with `[clrDgSortBy]`. You can pass a field name or a `ClrDatagridComparatorInterface`. Clarity sorts the rows on the client when all data is loaded in memory.

## 18: What is clrDgTotalItems for?

It sets the total count when you page on the server. Clarity then renders "x of y" correctly, while only the current page of items is in memory.

## 19: How do you build a wizard in Clarity Angular?

Place a `clr-wizard` element with a template reference, then add one `clr-wizard-page` per step. Open it with `[clrWizardOpen]` and handle `(clrWizardOnFinish)` and `(clrWizardOnCancel)`.

```html
<clr-wizard
  #wizard
  [clrWizardOpen]="open"
  (clrWizardOnFinish)="save()"
  (clrWizardOnCancel)="open = false"
>
  <clr-wizard-page>
    <ng-template clrPageTitle>Account</ng-template>
    <p>Enter the account details.</p>
  </clr-wizard-page>
  <clr-wizard-page>
    <ng-template clrPageTitle>Review</ng-template>
    <p>Check the details and finish.</p>
  </clr-wizard-page>
</clr-wizard>
```

## 20: How do you open and close a clr-modal?

Bind a boolean with two-way binding to `[(clrModalOpen)]`. Setting it to `false` closes the modal. The modal emits `clrModalOpenChange` when it closes.

```html
<button (click)="open = true">Open</button>

<clr-modal [(clrModalOpen)]="open">
  <h3 class="modal-title">Delete item</h3>
  <div class="modal-body">
    <p>This cannot be undone.</p>
  </div>
</clr-modal>
```

## 21: What is the modal-body class used for?

It is a CSS class for the scrollable middle section of a modal. The `ClrModalBody` directive matches the `.modal-body` selector, so the body gets the right padding and scroll behaviour.

## 22: How do you build a text input with a label and helper text?

Wrap an `input` with `clrInput` in a `clr-input-container`. Put `clr-control-helper` and `clr-control-error` inside it.

```html
<clr-input-container>
  <label>Email</label>
  <input clrInput type="email" [(ngModel)]="email" />
  <clr-control-helper>We never share your email.</clr-control-helper>
  <clr-control-error>Enter a valid email address.</clr-control-error>
</clr-input-container>
```

## 23: What does clrIfError do?

It is a structural directive on `clr-control-error`. It shows its content only when the bound control is invalid. You can also write `*clrIfError="'required'"` to show a message for one error key.

## 24: Which directive gives a textarea Clarity styling?

Put `clrTextarea` on a `textarea` inside a `clr-textarea-container`. The container handles the label, helper and error layout.

## 25: How do you add a checkbox?

Use an `input type="checkbox"` with `clrCheckbox`, wrapped in `clr-checkbox-wrapper` and `clr-checkbox-container`. Clarity also has `clrToggle` for a switch style.

## 26: What is a clrSelect element?

It is the Clarity styling for a native `select` element, placed inside `clr-select-container`. It keeps the native behaviour and adds Clarity's arrow, label and validation layout.

## 27: What is the clrDate directive?

It is the Clarity date input. You place it on an input inside `clr-date-container`, and the datepicker opens in a popover. Range pickers use `clrStartDate` and `clrEndDate` in `clr-date-range-container`.

## 28: What is clrPassword used for?

It adds Clarity's password field layout and a show or hide button. Place it on an input inside `clr-password-container`.

## 29: What is clrRange?

It is the Clarity styling for a slider input of type `range`. Place it in `clr-range-container` and bind it to a form control.

## 30: What are the Clarity Core web components?

They are framework-neutral custom elements in the `@cds/core` package. Their tag names start with `cds-`, for example `cds-modal`, `cds-button`, `cds-tree` and `cds-tag`. They work in plain HTML, Angular, React and Vue.

## 31: How do you load one Clarity Core component?

Import its register file. Each component has a `register.js` file in its own folder, such as `modal`.

```ts
import "@cds/core/modal/register.js";
```

## 32: How do you use cds-modal in an Angular template?

Set the size as an HTML attribute. Use property binding for `closable`, and listen to the `closeChange` event. Add `CUSTOM_ELEMENTS_SCHEMA` to the component so Angular accepts the custom tags.

```ts
import { Component, CUSTOM_ELEMENTS_SCHEMA } from "@angular/core";
import "@cds/core/modal/register.js";

@Component({
  selector: "app-confirm",
  schemas: [CUSTOM_ELEMENTS_SCHEMA],
  template: `
    <cds-modal size="lg" [closable]="true" (closeChange)="onClose($event)">
      <p>Are you sure?</p>
    </cds-modal>
  `,
})
export class ConfirmComponent {
  onClose(event: CustomEvent) {
    console.log(event.detail);
  }
}
```

## 33: What sizes does cds-modal accept?

The `size` attribute accepts `default`, `sm`, `lg` or `xl`, as shown in the component's type definition. Check the default in the Clarity docs if you rely on it.

## 34: What does clr-vertical-nav do?

It is a side navigation panel that holds links and groups. You place `clrVerticalNavLink` on each link and `clr-vertical-nav-group` on expandable sections. It can be collapsible with `[clrVerticalNavCollapsible]`.

## 35: How do you add a link to a vertical navigation?

Put `clrVerticalNavLink` on an anchor or a `routerLink`, and add an icon with `clrVerticalNavIcon`.

```html
<clr-vertical-nav>
  <a clrVerticalNavLink routerLink="/home" routerLinkActive="active">
    <clr-icon clrVerticalNavIcon shape="home"></clr-icon>
    Home
  </a>
</clr-vertical-nav>
```

## 36: What is clr-tree?

It is a tree view component built from `clr-tree` and `clr-tree-node`. Each node can expand, be selected or be disabled. For big or dynamic trees, you can use the recursive directive `clrRecursiveFor`.

## 37: What is a timeline in Clarity?

It is a vertical list of dated or ordered events, built with `clr-timeline` and one `clr-timeline-step` per event. Each step can have a header, a title and a description.

## 38: What is the clr-stepper component?

It is a collapsible multi-step form. You put a `form` element with the `clrStepper` attribute around the steps. Each step is a `clr-stepper-panel` with a `clrStepButton` header and `clr-step-content` for its fields.

## 39: What does clr-combobox do?

It is a text input with a dropdown list of options. It can filter options as you type, and with `clrMulti` it lets the user pick several options. Options come from `clr-options` or from a `clrOptionItems` directive.

## 40: What is the difference between clr-combobox and clrSelect?

`clrSelect` styles a native select, which lists fixed options. `clr-combobox` is a custom control that filters options, supports multi select, and can add custom values with `clrEditable`. Use the combobox for long or searchable lists.

## 41: What are Clarity design tokens?

They are CSS custom properties that hold colours, spacing, radii and typography values. The `@clr/ui` package documents about 900 `--clr-*` properties in its `STYLES.md`, for example `--clr-accordion-border-radius`. The Core package also defines `--cds-alias-*` tokens.

## 42: How do you change one Clarity colour?

Override the matching `--clr-*` custom property on a parent element or on `:root`. The change cascades to every component that reads it.

```scss
:root {
  --clr-accordion-border-radius: 2px;
}
```

## 43: What is the clr-card component?

It is a container with `clr-card-header`, `clr-card-body`, and `clr-card-footer`. Use it for grouping related content. Optional parts include `clr-card-image` and `clr-card-divider`.

## 44: What is clr-alert?

It is a message banner for status, such as success, warning or danger. Wrap it in `clr-alerts` when you want a list of alerts. The `clr-alert-item` element holds one alert in a list.

## 45: What is the Clarity button?

In the CSS package, Clarity buttons are plain `button` elements with the `btn` class, and a variant class such as `btn-primary` sets the colour style. The `.btn` and `.btn-primary` classes are in `clr-ui.css`. Clarity Core has a separate `cds-button` element for the web component version.

## 46: What is a clr-badge used for?

It is a small label for counts or short status values. It comes from the `@clr/angular/emphasis/badge` entry point.

## 47: What is clr-breadcrumbs?

It shows the path to the current page. You place one `clr-breadcrumb-item` per level inside `clr-breadcrumbs`. Pair it with `routerLink` on each item.

## 48: What does clr-accordion do?

It shows a list of panels that expand and collapse. Each panel has `clr-accordion-panel`, `clr-accordion-title` and `clr-accordion-content`.

## 49: What is the clr-tabs pattern?

Clarity's layout tabs use the `clrTabLink` directive on a tab that navigates, and `clrTabAction` on a tab that runs an action, both from the layout tabs entry point. Each tab's content can be shown with the router or with the `*clrIfActive` directive.

## 50: Which Clarity entry point gives you the datagrid, the wizard and the modal?

They come from separate entry points, not one shared one. The datagrid uses `@clr/angular/data/datagrid`, the wizard uses `@clr/angular/wizard`, and the modal uses `@clr/angular/modal`. Import only what each component needs.

# Moderate Questions (51-100)

## 51: How do you load data from a server into a datagrid, one page at a time?

Set `clrDgTotalItems` to the server total and fetch only the current page when the pagination state changes. Read the page state from the `clr-dg-pagination` template variable, and listen for the datagrid refresh. Keep `*clrDgItems` bound to the current page only.

```ts
import { Component, inject, signal } from "@angular/core";
import {
  ClrDatagridModule,
  ClrDatagridStateInterface,
} from "@clr/angular/data/datagrid";
import { UserService } from "./user.service";

@Component({
  selector: "app-users-grid",
  imports: [ClrDatagridModule],
  templateUrl: "./users-grid.html",
})
export class UsersGridComponent {
  private readonly users = inject(UserService);
  readonly rows = signal<User[]>([]);
  readonly total = signal(0);
  readonly loading = signal(false);

  refresh(state: ClrDatagridStateInterface) {
    this.loading.set(true);
    this.users
      .page(state.page?.current ?? 1, state.page?.size ?? 10)
      .subscribe((res) => {
        this.rows.set(res.items);
        this.total.set(res.total);
        this.loading.set(false);
      });
  }
}
```

```html
<clr-datagrid (clrDgRefresh)="refresh($event)" [clrDgLoading]="loading()">
  <clr-dg-row *clrDgItems="let user of rows()" [clrDgItem]="user">
    <clr-dg-cell>{{ user.name }}</clr-dg-cell>
  </clr-dg-row>
  <clr-dg-footer>
    <clr-dg-pagination [clrDgTotalItems]="total()"></clr-dg-pagination>
  </clr-dg-footer>
</clr-datagrid>
```

## 52: What does the clrDgRefresh output do, and when does it fire?

It emits a `ClrDatagridStateInterface` object describing the current filters, sort, and page. It fires on the first render and each time the user sorts, filters or changes the page. Use it to fetch data for the server-side case.

## 53: What is clrDgSelectionType, and how does it replace clrDgRowSelection?

`clrDgSelectionType` is the current input that controls selection. Its values come from the `SelectionType` enum, such as multi or single. The older `clrDgRowSelection` input is marked deprecated in the type definitions, so new code should use `clrDgSelectionType` with `[(clrDgSelected)]`.

## 54: How do you keep a selection when the rows change, for example after a page change?

Set `clrDgPreserveSelection` on `clr-datagrid` so the grid keeps the selection across item changes. Check the datagrid docs for the exact rules. Keep your own array of selected items if the selection must survive a full data reload.

## 55: How do you add a row action menu in a datagrid?

Put `clr-dg-action-bar` above the grid for bulk actions. For per-row actions, use `clr-dg-column-actions` in the last column and `[clrDgColumnAction]` on each action item. The menu is a dropdown that Clarity positions for you.

## 56: How do you show or hide columns that the user chooses?

Mark each column with `clrDgHideableColumn`, and add `clr-dg-column-toggle` so the user can switch them on or off. Clarity does not store the choice for you, so save it yourself if it must survive a reload.

## 57: How do you write a custom filter for a column?

Use `clrDgFilter` on the column with a custom filter class. Your class implements `ClrDatagridFilterInterface`. `accepts` returns true for rows that match, `isActive` says whether the filter removes anything, and `changes` tells Clarity to run the filter again.

```ts
import { Subject } from "rxjs";
import { ClrDatagridFilterInterface } from "@clr/angular/data/datagrid";

export class ActiveFilter implements ClrDatagridFilterInterface<User> {
  readonly changes = new Subject<any>();

  isActive(): boolean {
    return true;
  }

  accepts(user: User): boolean {
    return user.active;
  }
}
```

```html
<clr-dg-column [clrDgFilter]="activeFilter">Active</clr-dg-column>
```

## 58: How do you show extra details for one row?

Use `clr-dg-row-detail` inside `clr-dg-row` and set `*clrIfDetail` on the detail template. The user opens the detail with a chevron button on the row. The row detail is a separate area under the row, not a new row in the data.

## 59: How do you build a tree grid in the datagrid?

Use `*clrDgTreeItems` with `clrDgTreeItemsOf` and `clrDgTreeItemsGetChildren` on the row set. Each row with children shows a `button[clrDgTreeToggleButton]`. Set `clrDgTreeExpandable` to control whether a row can expand.

## 60: How do you handle very long lists in the datagrid?

Use virtual scrolling. The datagrid exposes inputs such as `clrVirtualRowsOf`, `clrVirtualRowsItemSize`, and `clrVirtualRowsTemplate`, and the `ClrDatagridVirtualScrollDirective` draws only the rows in view. Set a stable `clrVirtualRowsTrackBy` function so Clarity reuses DOM rows when the data changes.

## 61: How do you make a wizard step block navigation until the form is valid?

Bind the page's `clrWizardPageNextDisabled` input to a boolean. When the boolean is true, the Next button is disabled for that page. Pass the form's validity to it, so the button tracks the form as the user types.

```html
<clr-wizard-page [clrWizardPageNextDisabled]="form.invalid">
  <ng-template clrPageTitle>Details</ng-template>
  <form [formGroup]="form"></form>
</clr-wizard-page>
```

## 62: How do you run your own code before the wizard moves to the next page?

Set `clrWizardPreventDefaultNext` on the wizard, or `clrWizardPagePreventDefaultNext` on one page. Clarity then stops the default move. Your handler, for example on `(clrWizardOnNext)`, decides when to call the next step. Call `wizard.forceNext()` to move on.

## 63: How do you add a custom button to a wizard?

The `clr-wizard-button` element is how a page supplies its own footer button, and it takes the `clrWizardButtonHidden` and `clrWizardButtonDisabled` inputs to control visibility and state. The package does not name a dedicated custom-click output, so check the Clarity wizard docs before you wire the click. Use `clrWizardOnNext`, `clrWizardOnPrevious`, `clrWizardOnFinish`, and `clrWizardOnCancel` for the standard flow.

## 64: How do you make a wizard step appear in a page, not a modal?

Set `clrWizardInPage` on the wizard. Clarity then renders the wizard inside the normal page flow. Use `clrWizardInPageFillContentArea` if the content should fill the available height.

## 65: How do you use a clr-side-panel instead of a modal?

Use `clr-side-panel` with `clrSidePanelOpen`. It slides in from the edge of the screen. The `clrSidePanelPosition`, `clrSidePanelSize` and `clrSidePanelPinnable` inputs control where it opens, how wide it is, and whether it can be pinned open.

## 66: How do you stop a modal from closing when the user clicks outside it?

Set `clrModalStaticBackdrop` to true. Clarity then ignores clicks on the backdrop. To block every close action, including the close button and the Escape key, use `clrModalPreventClose`. The modal title should be linked with `clrModalLabelledById` for screen readers.

## 67: How do you give a modal an accessible name?

Give the heading an `id`, then bind that id to `[clrModalLabelledById]`. Screen readers then read the heading when the modal opens.

## 68: How do you combine a form and a modal so the form submits and closes?

Keep the form state in a reactive form, and close the modal in the submit handler after a successful save. Use `[(clrModalOpen)]` for the open state, so the modal and your component agree.

## 69: How do you build a multi-select combobox from an array?

Add `clrMulti` to `clr-combobox`, bind the selected values with `[formControl]` or `ngModel`, and render the options with `*clrOptionItems`. The `clrOptionItemsField` input tells the combobox which property to show as the label.

```html
<clr-combobox [formControl]="roles" clrMulti>
  <clr-options>
    <clr-option
      *clrOptionItems="let role of roleOptions; field: 'name'"
      [clrValue]="role"
    >
      {{ role.name }}
    </clr-option>
  </clr-options>
</clr-combobox>
```

## 70: How do you let users type a value that is not in the list?

Set `clrEditable` on `clr-combobox`. Clarity then accepts free text. Use `clrEditableResolverFn` to turn the typed text into an object your model expects.

## 71: How do you compare two combobox values that are different objects with the same id?

Give the combobox a `clrComboboxIdentityFn`. It receives an item and returns a stable key, such as the id. The combobox uses the key to decide whether two items are the same, so the selection stays correct after a server reload.

## 72: How do you build a lazy tree that loads children on expand?

Set `clrLazy` on the `clr-tree-node` and fill its children in the expand handler. Bind `clrExpanded` to the node's state, so the tree and your model agree on which nodes are open.

## 73: How do you build a tree from a recursive data structure?

Use `*clrRecursiveFor="let node of nodes; getChildren: getChildren"` on `clr-tree-node`. Clarity calls `getChildren` for each node and renders the children with the same template, so you do not need to nest the markup yourself.

```html
<clr-tree>
  <clr-tree-node *clrRecursiveFor="let node of nodes; getChildren: getChildren">
    {{ node.name }}
  </clr-tree-node>
</clr-tree>
```

## 74: How do you make a vertical navigation collapsible and keep groups open?

Set `[clrVerticalNavCollapsible]="true"` on `clr-vertical-nav`, and bind `[clrVerticalNavGroupExpanded]` on each `clr-vertical-nav-group`. The collapsed state uses `clrVerticalNavCollapsed` on the nav itself. Bind these values to your own state if you want the layout to survive a reload.

## 75: How do you mark the current link in a vertical nav?

Use the `routerLinkActive` directive on the `clrVerticalNavLink` anchor. Clarity sets the active styling on the link, and the router sets the `aria-current` attribute for screen readers.

## 76: What is the stepper, and how is it different from the wizard?

The stepper is a form-level pattern made of collapsible panels on one page. The wizard is a modal or in-page flow with a stepnav and page buttons. Use the stepper when all the steps fit on one screen, and the wizard when you need a guided multi-page flow.

## 77: How do you open a specific stepper panel first?

Use `clrInitialStep` on the `clr-stepper` form, or open the panel with its `clrStepButton`. Keep the rest of the steps closed until the user reaches them.

## 78: How do you validate a stepper step before the next one opens?

Use an Angular form for the whole stepper. Disable the next step's `clrStepButton` until the step's form group is valid. The stepper form keeps the validity of each step, so the disabled state follows the input.

## 79: What is clr-timeline good for, and how do you show the current step?

It shows a sequence of events, such as an order history. Each `clr-timeline-step` has a `clrState` input that can mark the step as complete, current or pending. The state changes the icon and colour of the step marker.

## 80: How do you keep a timeline accessible to screen readers?

Use the semantic headings in `clr-timeline-step-title` and `clr-timeline-step-header`, and keep the date text in the page text, not only in an icon. Screen readers read the order of the steps as they appear in the DOM.

## 81: How do you change the look of Clarity without rewriting components?

Use the `--clr-*` design tokens for colours and spacing, and the `cds-theme` attribute for light, dark, compact and high-contrast modes. Put your overrides in a stylesheet after `clr-ui.min.css`, so they win by source order.

## 82: What is the cds-theme attribute, and what values does it accept?

It is a theme switch on an element, usually `body` or `html`. The stylesheets define rules for `light`, `dark`, `compact`, `high-contrast` and `low-motion`. You can combine values with spaces, because the selectors use the `~=` word match.

## 83: How do you add a dark mode toggle to an Angular app?

Store the choice in a signal, then bind it to the `cds-theme` attribute on `document.body`. Read the operating system's preference with `matchMedia('(prefers-color-scheme: dark)')` for the first load.

```ts
import { effect, Injectable, signal } from "@angular/core";

@Injectable({ providedIn: "root" })
export class ThemeService {
  readonly dark = signal(matchMedia("(prefers-color-scheme: dark)").matches);

  constructor() {
    effect(() => {
      document.body.setAttribute("cds-theme", this.dark() ? "dark" : "light");
    });
  }
}
```

## 84: How do you use a Clarity Core component inside an Angular form?

Core components are custom elements, so Angular form directives such as `formControl` do not bind to them directly. Read the value from the component's event, such as `(valueChange)`, and update your form control in that handler. Tell Angular to ignore the tag with `CUSTOM_ELEMENTS_SCHEMA`.

## 85: Why might a Core component fail to render in an Angular app?

The most common reason is that you did not import its register file. Each component is a custom element that only exists after its `register.js` import runs. Another cause is a missing `CUSTOM_ELEMENTS_SCHEMA` entry, which makes Angular report an unknown element.

## 86: How do you test a component that uses clr-datagrid with Angular's TestBed?

Import `ClrDatagridModule` into the test module, or into the standalone component under test, and provide any services it uses. Query the rendered rows with `fixture.nativeElement.querySelectorAll('clr-dg-row')` and check the count after `fixture.detectChanges()`.

## 87: How do you test a modal opened with clrModalOpen?

Set the open flag on the component, call `fixture.detectChanges()`, then query the `clr-modal` element. Clarity can render the modal outside the host element, so query `document` when `fixture.nativeElement` does not contain it.

## 88: How do you test the wizard's Next button when a page is invalid?

Set the form to invalid, call `detectChanges`, and check that the Next button has the `disabled` attribute. Then fill the form, detect changes again, and check that the button is enabled.

## 89: How do you handle ExpressionChangedAfterItHasBeenChecked errors with Clarity controls?

The error comes from a value that changes during change detection. Move the state update into the event handler, or into a signal that the template reads, not into `ngAfterViewInit`. Clarity's own overlays and datagrid can also update values during layout, so check the order of your bindings first.

## 90: What is the best way to use Clarity with zoneless Angular?

Use signals for the state that the template reads, and call `set` or `update` on the signal from event handlers and from your data calls. Clarity components use Angular's change detection, so signals work well with them. Test with `provideZonelessChangeDetection()` in the test bed.

## 91: How do you make Clarity forms accessible?

Use a visible `label` for every field, and bind the helper and error text with `clr-control-helper` and `clr-control-error`. Clarity links them to the input with `aria-describedby`, so screen readers read the message when the field is focused.

## 92: How do you move focus to a Clarity element when it appears?

Use the `clrFocusOnViewInit` directive on the element you want focused. Clarity sets focus when the element enters the view, which helps after a modal or panel opens.

## 93: What does clrRovingTabindex do?

It makes a group of items use one tab stop, and the arrow keys move focus between them. Use it for toolbars and lists where each item should not take a separate tab press.

## 94: What does clrKeyFocus do?

It handles keyboard focus within a container, so the arrow keys move between items. Pair it with `clrKeyFocusItem` on each focusable item. It is useful for custom menus.

## 95: How do you keep the datagrid usable with a keyboard?

Keep the default row and cell focus behaviour, and do not remove the focus outline in your CSS. Use `clrDgSingleActionableAriaLabel` and `clrDgSingleSelectionAriaLabel` to give the row controls accessible names.

## 96: How do you show a confirmation before a destructive action in a Clarity app?

Open a `clr-modal` with a clear title and two buttons, one cancel and one danger. Set `clrModalStaticBackdrop` so the user must choose. Focus the cancel button by default to reduce accidental deletes.

## 97: What is clrLoading used for?

It is a directive that shows a loading indicator on a button, such as a spinner, while an async action runs. Bind it to a boolean. The button stays in place and the spinner replaces its label.

## 98: How do you show a spinner for a long region on the page?

Use the `clr-spinner` element, which the package defines as a progress indicator, and place it over the region with your own positioning. Use `clrLoading` for buttons and `clrDgLoading` for the datagrid, so the built-in loading state matches each component.

## 99: How do you show a progress bar in Clarity?

Use the `clr-progress-bar` element, which the package defines for progress bars, with its value bound to a number. Use it for a known amount of work. Use a spinner when the length of the work is unknown.

## 100: What is the trade-off between Clarity's Angular components and Clarity Core?

The Angular components integrate with forms, routing and change detection, and they give the richest behaviour, such as the datagrid. Core gives you framework-neutral elements that work in any stack, but they need more wiring for forms and events. Pick Angular components for Angular-only apps, and Core for shared widgets across several frameworks.

# Advanced Questions (101-150)

## 101: How is Clarity Angular split across npm packages, and why does that matter?

@clr/angular is one npm package with many entry points, such as `@clr/angular/data/datagrid`, `@clr/angular/modal` and `@clr/angular/wizard`. Each entry point builds as its own ESM bundle under `fesm2022`. Build tools can then drop the components you do not import, which keeps bundles small. Importing the root bundle keeps everything, and that is why the root import is deprecated.

## 102: Why does @clr/angular 19 depend on @clr/ui at the exact same version?

The Angular package renders markup and class names that only match one version of the stylesheet. Pinning `@clr/ui` to `19.0.0` avoids mismatches, such as a class that a component adds but the CSS no longer has. Upgrade both packages in the same change.

## 103: How do you upgrade Clarity Angular to a new major version?

Run `ng update` on the packages, which applies the schematics shipped in the package's `schematics/ng-update` folder. The v19 migration folder contains API, markup, CSS and resource migrations. Then review the output, because some changes are marked as TODOs. Check the peer range for Angular before you run the update.

## 104: What do the migration schematics change?

The package includes migration folders for API changes, template markup, CSS classes, imports and icons. For example, the import migration moves code from the deprecated root import to the entry points. The TODO migration marks places that need manual review, such as renamed inputs with no safe automatic replacement.

## 105: How does the datagrid work when it has a million rows?

It does not render all rows at once with the default template. You pass the full array or a server page, and the datagrid shows the visible slice. For very large in-memory lists, use the virtual scroll directive, which renders only the rows in view and reuses DOM nodes. The main costs are the item count, the cell templates, and the number of sort and filter passes.

## 106: What does clrVirtualRowsTrackBy do, and why does it matter for speed?

It gives Clarity a function that returns a stable key for each item. When the array changes, Clarity keeps the DOM rows whose keys did not change, instead of destroying and rebuilding them. Without it, each data refresh can recreate every visible row.

```ts
trackById = (user: User) => user.id;
```

```html
<clr-datagrid [clrVirtualRowsTrackBy]="trackById">
  <clr-dg-row *clrDgItems="let user of users" [clrDgItem]="user">
    <clr-dg-cell>{{ user.name }}</clr-dg-cell>
  </clr-dg-row>
</clr-datagrid>
```

## 107: Why do custom cell templates slow down a large datagrid?

Each cell runs its template, and every binding in it is checked on each change detection pass. A heavy pipe, a method call in the template, or a nested component multiplies the work for every visible row. Compute the values in the component, or use a signal that the cell reads, so the template does little work.

## 108: How does Clarity use Angular's change detection internally?

Clarity components are normal Angular components and directives, so they follow the default change detection rules. The datagrid and overlays also read DOM measurements during layout, so updates can happen after a render. Using `OnPush` on your own components and signals for state keeps the number of checks down.

## 109: Does Clarity Angular work with zoneless Angular?

Clarity's components do not depend on zone.js directly, so they can run in zoneless apps when they receive updates through signals or `markForCheck`. The package does not document zoneless support as a tested mode. Test your screens with `provideZonelessChangeDetection()` and check the datagrid, the modal and the overlays, because they use timers and events.

## 110: How do Clarity overlays, such as dropdowns and popovers, get positioned?

Clarity uses an overlay and popover system from the `popover` and `emphasis` code. It attaches the panel to the document, measures the trigger, and places the panel with its own positioning logic. The `clrPopoverOrigin` and `clrPopoverContent` directives let you control the anchor and the content.

## 111: What is clrContext and clrContextRedact in the package?

They are directives in the package's selector list. The names suggest a context value that can be read by child elements, and a redaction marker for sensitive content. The package does not document their behaviour in the README, so read the source before you rely on them in production.

## 112: How does Clarity handle focus inside a modal?

Clarity uses the `cdkTrapFocus` directive from the Angular CDK to keep the keyboard focus inside the modal while it is open. When the modal closes, focus returns to the element that had it before. This is the main reason Clarity modals meet the WAI-ARIA dialog pattern.

## 113: How does Clarity support keyboard navigation in its components?

It has directives such as `clrRovingTabindex` for single-tab-stop groups, `clrKeyFocus` with `clrKeyFocusItem` for arrow key menus, and the `cdkTrapFocus` for dialogs. The datagrid, the menus and the combobox each add their own key handling. Test each one with the keyboard only, because the combination can differ from one control to the next.

## 114: How accessible are Clarity's components out of the box?

Clarity's documentation and the code include ARIA attributes for dialogs, labels, error messages and grids, and the CSS has an accessibility partial, `_a11y.scss`. It supports high-contrast and low-motion themes through the `cds-theme` attribute. Clarity is still your responsibility to verify. Run an automated checker and a manual screen reader pass on the screens you ship.

## 115: What does a11y stylesheet partial contain, and how do you use it?

It is a partial in the `@clr/ui` styles folder that holds accessibility rules. The package does not document each rule in the README, so read the file before you depend on a specific style. Import it through the main Clarity stylesheet, not by copying its rules. Check the output in the browser, because the focus styles can clash with your own.

## 116: How do you support reduced motion in a Clarity app?

Set `cds-theme="low-motion"` on the document element. The stylesheet then turns off the non-essential animations. Also respect the operating system setting with a `prefers-reduced-motion` media query in your own styles.

## 117: What are the main differences between Clarity Core's web components and Angular's components?

Core components are custom elements with their own shadow DOM, styles and events, such as `closeChange`. Angular components are Angular classes that render into the component tree and use Angular's inputs, outputs and forms. Core is the choice for a shared component library used by several frameworks. Angular components are the choice when you need deep Angular integration.

## 118: How does Clarity Core use shadow DOM?

Core components are custom elements built with Lit, and many of them attach a shadow root for their own styles. A shadow root stops page CSS from leaking in, but a global selector cannot reach inside it. Use the documented CSS custom properties to theme the component.

## 119: How do you style inside a Core component's shadow DOM?

Set the documented `--cds-*` or component custom properties on the element or a parent. You cannot target inner elements with a page-level selector. If the property you need is not documented, the only supported route is a new feature request, not a deep selector.

## 120: What is the cost of loading all of Clarity Core on one page?

Each `register.js` import defines custom elements, and each one ships its own code and styles. Import only the components you use, for example `@cds/core/modal/register.js`, so the browser parses fewer definitions. The shared dependencies, such as `lit`, `ramda` and `tslib`, load once.

## 121: Can you server-side render Clarity Core components?

Core components are custom elements that expect a browser DOM and their own lifecycle. Server rendering with Angular Universal or another SSR tool renders only the markup, and the custom elements run after hydration on the client. Test the first paint and the hydration step, because a component can flash or change layout when it upgrades.

## 122: Does Clarity Angular support SSR and hydration?

The Clarity Angular package can be imported in a server build, and some components check `platformId` before they use browser APIs. The wizard, for example, injects `PLATFORM_ID`. Overlays, measurements and the datagrid's layout code need the browser, so test every screen in an SSR build, and guard the browser-only code with `isPlatformBrowser`.

## 123: What does a platformId guard look like in your own Clarity code?

Use `isPlatformBrowser` before you touch `window`, `document`, or the layout of an element. This keeps the server render from failing on a browser-only call.

```ts
import { inject, PLATFORM_ID, Injectable } from "@angular/core";
import { isPlatformBrowser } from "@angular/common";

@Injectable({ providedIn: "root" })
export class ViewportService {
  private readonly isBrowser = isPlatformBrowser(inject(PLATFORM_ID));

  width(): number {
    return this.isBrowser ? window.innerWidth : 0;
  }
}
```

## 124: How do you find out whether an open source Clarity project is still maintained?

Check the repository's release history and the last commit date, and check the archive flag on the repository page. The original `vmware-archive/clarity` repository is archived, and development moved to `vmware-clarity/ng-clarity` for Angular and `vmware-clarity/core` for the web components. Check the npm `time` field too, because it shows the publish dates of each version.

## 125: What is the current maintenance status of Clarity after the Broadcom acquisition of VMware?

The public record is mixed. The original `vmware-archive/clarity` repository is archived. The Angular and Core work continues in newer `vmware-clarity` repositories, and npm shows new `@clr/angular` releases, including 19.0.0 and 18.6.0 published in December 2026. The support position after the Broadcom acquisition of VMware is less clear from public sources, so check the release dates and the open issues before you commit to Clarity for a long-lived product.

## 126: How do you translate Clarity's built-in strings, such as the datagrid's pagination labels?

Inject `ClrCommonStringsService` and call its `localize` method with the keys you want to change. The service holds the default English strings in its `keys` getter, and `localize` merges your overrides into them. Templates that read `keys` update when you call `localize`.

```ts
import { Component, inject, OnInit } from "@angular/core";
import { ClrCommonStringsService } from "@clr/angular/utils";

@Component({ selector: "app-root", template: "" })
export class AppComponent implements OnInit {
  private readonly strings = inject(ClrCommonStringsService);

  ngOnInit() {
    // Pass only the keys of the ClrCommonStrings interface that you want to change.
    this.strings.localize({});
  }
}
```

## 127: What is the risk of putting user input into a Clarity cell with innerHTML?

It opens a cross-site scripting hole. Angular sanitizes `[innerHTML]` by default, but a `bypassSecurityTrustHtml` call removes that protection. Keep user content as text with interpolation, and render only trusted markup that you wrote yourself.

## 128: Does a Clarity alert or modal sanitize the content you project into it?

Clarity does not sanitize the content you project. It is ordinary Angular content projection, so Angular's template rules apply. Bind text with interpolation, and do not pass raw HTML from an API into an alert, a tooltip or a modal body.

## 129: How do you protect a datagrid that shows sensitive fields?

Do not send fields the user cannot see from the server, because hiding a column in the browser does not remove the data from the page. Use `clrDgHideableColumn` only for layout choice. The package also has `clrContextRedact` and `clrContextIgnore` directives, but read their source before you rely on them for privacy.

## 130: How do you handle a datagrid that fetches data from a server with slow pages?

Keep the old rows on screen, set `[clrDgLoading]` while the request runs, and ignore out-of-order responses. Cancel the previous request with `switchMap` when the page or sort changes. Without this, a slow earlier response can overwrite a newer page.

```ts
import { Subject, switchMap } from 'rxjs';
import { ClrDatagridStateInterface } from '@clr/angular/data/datagrid';

readonly refresh$ = new Subject<ClrDatagridStateInterface>();

readonly rows$ = this.refresh$.pipe(
  switchMap(state => this.users.page(state.page?.current ?? 1, state.page?.size ?? 10)),
);
```

## 131: How do you handle an error from the server in a datagrid?

Catch the error in your data call, show a `clr-alert` above the grid with the message, and set the rows to an empty array. Keep `clr-dg-placeholder` for the case where the request worked and returned no rows, so the user sees the right message in each case.

## 132: How do you keep the wizard's state after the user leaves and comes back?

The wizard keeps its state only while it is mounted. Store the form values in a service or a signal, and rebuild the form from the saved values when the wizard opens. Save each step to the server after the user passes it, so a refresh does not lose the work.

## 133: How do you link a wizard to the browser's URL?

The wizard is a component, so it does not change the URL. Use the router for the step, such as `/onboarding/2`, and read the step from the route. Then set the wizard's open state or its current page from the route parameter.

## 134: How do you migrate an app from the root ClarityModule import to entry points?

Replace `ClarityModule` in each NgModule, or in each standalone component's `imports`, with the feature modules it needs. For example, `ClrDatagridModule` from `@clr/angular/data/datagrid` and `ClrModalModule` from `@clr/angular/modal`. Run the v19 migration schematic first, then check that every template still compiles.

## 135: Why would an app built on Angular 21 fail to install @clr/angular 19?

The 19.0.0 peer range asks for `@angular/core` ^22.0.0. npm then reports a peer conflict with Angular 21. Either upgrade Angular to 22, or pin an older Clarity release whose peer range matches your Angular version. Do not force the install in production, because a mismatched Angular can break the components at runtime.

## 136: How do you check which Angular versions a Clarity release supports?

Read the `peerDependencies` in its `package.json`, or run `npm view @clr/angular@19.0.0 peerDependencies`. The published range is the contract. Clarity's README gives install steps but does not replace this check.

## 137: How would you design a theme for a product that has its own brand colours?

Change the `--clr-*` design tokens on `:root`, and keep the Clarity layout and component rules. Set the brand colour for the primary action, the link colour and the focus ring first, then check the contrast of every pair with a tool. Add dark and high-contrast overrides at the same time, because the `cds-theme` modes are part of the design system.

## 138: How do you check contrast after a custom theme?

Compute the contrast ratio for each text and background pair with a checker, and aim for at least 4.5 to 1 for normal text and 3 to 1 for large text under WCAG AA. Then test the `high-contrast` theme, because a brand palette can pass in light mode and fail in that mode.

## 139: Scenario: a datagrid is slow after a sort on 20,000 rows. What do you check?

First check whether the sort runs on the client with all rows in memory. Then check the cell templates for method calls, pipes or nested components, and move that work into the component. Use `clrVirtualRowsTrackBy` to keep the DOM stable, and profile in the browser to find the slow step.

## 140: Scenario: a wizard's Next button stays disabled even after the form is valid. What do you check?

Check the binding of `clrWizardPageNextDisabled`. A common mistake is a value that is read once, not a live expression, so it never updates. Use a signal or a getter that returns the current form state, then confirm that the form's `valid` status changes when the user types.

## 141: Scenario: a modal opens behind the page content on one screen only. What do you check?

Check for a parent element with `transform`, `filter` or `position: fixed` that creates a new stacking context. Those can trap the modal's z-index inside the parent. Clarity places modals with its own overlay, so the usual fix is to move the modal call up to a top-level component, or to render it at the document level.

## 142: Scenario: a combobox shows the wrong selected label after a server reload. What do you check?

Check whether the objects in the selection and the options are the same instances. Two objects with the same id but different references can look different to the combobox. Set `clrComboboxIdentityFn` so the component compares items by id.

## 143: Scenario: you must give a new team the Clarity skills in two weeks. What should they learn first?

Start with the install and theming steps, then the form controls with `clrInput` and the error helpers, then the layout components such as the card and the vertical nav. After that, learn the datagrid with server-side paging, since most business apps depend on it. Leave the stepper and the timeline until they need them.

## 144: How do you write unit tests for a custom Clarity-based component with Jest or Vitest?

Use the Angular testing utilities, import the Clarity modules into the test, and mock the data services. Query the DOM with `data-testid` attributes you add yourself, because Clarity class names can change between versions. Call `fixture.detectChanges()` after each state change.

## 145: How do you test that a Clarity datagrid sorts rows?

Click the column header in the test, then check the order of the rendered cells. For server-side sorts, check that the `clrDgRefresh` output emits the sort state, and that your data service is called with that state.

## 146: How do you run end-to-end tests against Clarity components?

Use a browser test tool such as Playwright. Target the stable attributes, such as `data-testid`, and the ARIA roles, such as `dialog` for a modal and `grid` for the datagrid, instead of Clarity's generated classes. Wait for the loading state to clear before you assert on the rows.

## 147: What should you check before you upgrade Clarity in a production app?

Read the release notes for the target version, run the `ng update` migration, and compare the screens before and after. Check the peer range against your Angular version, run the unit and end-to-end tests, and check dark and high-contrast themes. Keep the upgrade in a separate change, so a regression is easy to find and revert.

## 148: How do you decide between Clarity and another Angular UI library for a new product?

Compare the components you need, such as the datagrid with server paging, the wizard and the combobox. Check the maintenance status and the Angular version support, the theming model and the accessibility notes. Clarity fits teams that want VMware-style enterprise UI with design tokens, while a library with a larger community may fit a team that needs many third-party examples.

## 149: What are the main risks of building on Clarity in the current maintenance climate?

The main risks are slower release cycles, a changing home for the code after the repository moves, and fewer community examples than the largest Angular libraries. The original repository is archived, so you should track the `vmware-clarity` repositories and the npm release dates. Keep your own wrappers around Clarity components, so a later move costs less.

## 150: How would you design a team's use of Clarity so it stays maintainable?

Pin the @clr/ui and @clr/angular versions together, and import each component from its entry point. Put the theme in one place with `--clr-*` tokens and the `cds-theme` modes, and wrap the components that the team uses most in thin, typed components of your own. Add the accessibility checks and the upgrade steps to the team's review process, so the next migration is a planned task, not an emergency.
