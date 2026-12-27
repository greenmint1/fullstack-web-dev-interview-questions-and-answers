# NG Bootstrap Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 interview questions and answers about NG Bootstrap (`@ng-bootstrap/ng-bootstrap`): 50 easy, 50 moderate and 50 advanced. The answers target version 21.0.0, which requires Angular 22 and Bootstrap 5 CSS. The questions cover every widget in the package, the configuration services, positioning, theming, animations, accessibility and a comparison with ngx-bootstrap.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is NG Bootstrap, and how does it differ from Bootstrap's own JavaScript plugins?](#1-what-is-ng-bootstrap-and-how-does-it-differ-from-bootstraps-own-javascript-plugins)
- [2: Which Angular and Bootstrap versions does NG Bootstrap 21 support?](#2-which-angular-and-bootstrap-versions-does-ng-bootstrap-21-support)
- [3: How do you install NG Bootstrap in an Angular CLI project?](#3-how-do-you-install-ng-bootstrap-in-an-angular-cli-project)
- [4: Why does NG Bootstrap need Bootstrap CSS, and how do you add it manually?](#4-why-does-ng-bootstrap-need-bootstrap-css-and-how-do-you-add-it-manually)
- [5: What are the peer dependencies of NG Bootstrap, and why does Popper matter?](#5-what-are-the-peer-dependencies-of-ng-bootstrap-and-why-does-popper-matter)
- [6: Are NG Bootstrap components standalone, or do you still need NgModules?](#6-are-ng-bootstrap-components-standalone-or-do-you-still-need-ngmodules)
- [7: How do you import only one widget from NG Bootstrap?](#7-how-do-you-import-only-one-widget-from-ng-bootstrap)
- [8: How do you create a basic alert with ngb-alert?](#8-how-do-you-create-a-basic-alert-with-ngb-alert)
- [9: How do you make an alert dismissible and react when the user closes it?](#9-how-do-you-make-an-alert-dismissible-and-react-when-the-user-closes-it)
- [10: How does NgbConfig control animations for all widgets?](#10-how-does-ngbconfig-control-animations-for-all-widgets)
- [11: What is the difference between NgbConfig and a widget config service such as NgbModalConfig?](#11-what-is-the-difference-between-ngbconfig-and-a-widget-config-service-such-as-ngbmodalconfig)
- [12: How do you open a modal with NgbModal?](#12-how-do-you-open-a-modal-with-ngbmodal)
- [13: What does NgbModalRef.result return, and when does it resolve or reject?](#13-what-does-ngbmodalrefresult-return-and-when-does-it-resolve-or-reject)
- [14: How do you close a modal from inside its content component?](#14-how-do-you-close-a-modal-from-inside-its-content-component)
- [15: What is NgbActiveModal, and where does it come from?](#15-what-is-ngbactivemodal-and-where-does-it-come-from)
- [16: What are ModalDismissReasons, and which values does the enum have?](#16-what-are-modaldismissreasons-and-which-values-does-the-enum-have)
- [17: How do you pass data into a modal component?](#17-how-do-you-pass-data-into-a-modal-component)
- [18: How do you add a tooltip to an element with ngbTooltip?](#18-how-do-you-add-a-tooltip-to-an-element-with-ngbtooltip)
- [19: How do you set the placement of a tooltip?](#19-how-do-you-set-the-placement-of-a-tooltip)
- [20: How do you create a popover with a title?](#20-how-do-you-create-a-popover-with-a-title)
- [21: How do you build a basic dropdown?](#21-how-do-you-build-a-basic-dropdown)
- [22: How do you disable an item in a dropdown?](#22-how-do-you-disable-an-item-in-a-dropdown)
- [23: How do you build a set of tabs with ngbNav?](#23-how-do-you-build-a-set-of-tabs-with-ngbnav)
- [24: How do you show the active tab's content?](#24-how-do-you-show-the-active-tabs-content)
- [25: How do you create a basic accordion?](#25-how-do-you-create-a-basic-accordion)
- [26: How do you let several accordion panels stay open at the same time?](#26-how-do-you-let-several-accordion-panels-stay-open-at-the-same-time)
- [27: How do you show a toast with ngb-toast?](#27-how-do-you-show-a-toast-with-ngb-toast)
- [28: How do you control the toast delay and whether it hides itself?](#28-how-do-you-control-the-toast-delay-and-whether-it-hides-itself)
- [29: How do you add pagination with ngb-pagination?](#29-how-do-you-add-pagination-with-ngb-pagination)
- [30: How do you keep the current page in sync with ngb-pagination?](#30-how-do-you-keep-the-current-page-in-sync-with-ngb-pagination)
- [31: How do you build a star rating with ngb-rating?](#31-how-do-you-build-a-star-rating-with-ngb-rating)
- [32: How do you show a progress bar with ngb-progressbar?](#32-how-do-you-show-a-progress-bar-with-ngb-progressbar)
- [33: How do you build a carousel with ngb-carousel?](#33-how-do-you-build-a-carousel-with-ngb-carousel)
- [34: How do you add a date input that opens a calendar?](#34-how-do-you-add-a-date-input-that-opens-a-calendar)
- [35: What is NgbDateStruct, and why does the datepicker not use Date?](#35-what-is-ngbdatestruct-and-why-does-the-datepicker-not-use-date)
- [36: How do you show a calendar inline, without a popup?](#36-how-do-you-show-a-calendar-inline-without-a-popup)
- [37: How do you limit which dates a user can pick?](#37-how-do-you-limit-which-dates-a-user-can-pick)
- [38: How do you build a basic typeahead with ngbTypeahead?](#38-how-do-you-build-a-basic-typeahead-with-ngbtypeahead)
- [39: How do you open an offcanvas panel?](#39-how-do-you-open-an-offcanvas-panel)
- [40: Which sides can an offcanvas panel open from?](#40-which-sides-can-an-offcanvas-panel-open-from)
- [41: How do you add a time picker with ngb-timepicker?](#41-how-do-you-add-a-time-picker-with-ngb-timepicker)
- [42: How do you highlight the matching text in a result list?](#42-how-do-you-highlight-the-matching-text-in-a-result-list)
- [43: How do you show and hide content with ngbCollapse?](#43-how-do-you-show-and-hide-content-with-ngbcollapse)
- [44: What does container="body" do on a tooltip, popover or dropdown?](#44-what-does-containerbody-do-on-a-tooltip-popover-or-dropdown)
- [45: How do you show the tabs vertically instead of in a row?](#45-how-do-you-show-the-tabs-vertically-instead-of-in-a-row)
- [46: How do you make a rating read-only and change how many stars it shows?](#46-how-do-you-make-a-rating-read-only-and-change-how-many-stars-it-shows)
- [47: How do you turn a tooltip off without removing it from the template?](#47-how-do-you-turn-a-tooltip-off-without-removing-it-from-the-template)
- [48: What is the difference between ngbDatepicker on an input and ngb-datepicker?](#48-what-is-the-difference-between-ngbdatepicker-on-an-input-and-ngb-datepicker)
- [49: How do you make a progress bar striped and animated?](#49-how-do-you-make-a-progress-bar-striped-and-animated)
- [50: How do you show or hide a toast from code?](#50-how-do-you-show-or-hide-a-toast-from-code)

### Moderate Questions (51-100)

- [51: How do you open a modal from an ng-template and pass it data?](#51-how-do-you-open-a-modal-from-an-ng-template-and-pass-it-data)
- [52: How do you stop a modal from closing when the user tries to leave it?](#52-how-do-you-stop-a-modal-from-closing-when-the-user-tries-to-leave-it)
- [53: How do you stop a modal from closing on a backdrop click or Escape?](#53-how-do-you-stop-a-modal-from-closing-on-a-backdrop-click-or-escape)
- [54: How do you control the width and screen size of a modal?](#54-how-do-you-control-the-width-and-screen-size-of-a-modal)
- [55: How do you center a modal vertically and make long content scroll?](#55-how-do-you-center-a-modal-vertically-and-make-long-content-scroll)
- [56: How do you change the options of a modal after it has opened?](#56-how-do-you-change-the-options-of-a-modal-after-it-has-opened)
- [57: How do you give modal content access to services from a different injector?](#57-how-do-you-give-modal-content-access-to-services-from-a-different-injector)
- [58: How do you close every open modal at once?](#58-how-do-you-close-every-open-modal-at-once)
- [59: How do you track which modals are open right now?](#59-how-do-you-track-which-modals-are-open-right-now)
- [60: How do you lazy load the content of a tab only when the user opens it?](#60-how-do-you-lazy-load-the-content-of-a-tab-only-when-the-user-opens-it)
- [61: How do you make ngbNav tabs accessible?](#61-how-do-you-make-ngbnav-tabs-accessible)
- [62: How do you run code when a tab is shown or hidden?](#62-how-do-you-run-code-when-a-tab-is-shown-or-hidden)
- [63: How do you start an accordion panel as collapsed or disabled?](#63-how-do-you-start-an-accordion-panel-as-collapsed-or-disabled)
- [64: How do you open or close an accordion panel from code?](#64-how-do-you-open-or-close-an-accordion-panel-from-code)
- [65: How do you customize how each day cell looks in the datepicker?](#65-how-do-you-customize-how-each-day-cell-looks-in-the-datepicker)
- [66: How do you disable specific dates, such as weekends, in the datepicker?](#66-how-do-you-disable-specific-dates-such-as-weekends-in-the-datepicker)
- [67: How do you change the first day of the week in the datepicker?](#67-how-do-you-change-the-first-day-of-the-week-in-the-datepicker)
- [68: How do you translate the month and weekday names in the datepicker?](#68-how-do-you-translate-the-month-and-weekday-names-in-the-datepicker)
- [69: How do you use a non-Gregorian calendar, such as Hebrew, in the datepicker?](#69-how-do-you-use-a-non-gregorian-calendar-such-as-hebrew-in-the-datepicker)
- [70: How do you bind the datepicker to your own date type instead of NgbDateStruct?](#70-how-do-you-bind-the-datepicker-to-your-own-date-type-instead-of-ngbdatestruct)
- [71: How do you parse what the user types into the datepicker input?](#71-how-do-you-parse-what-the-user-types-into-the-datepicker-input)
- [72: How do you use native Date objects with the datepicker?](#72-how-do-you-use-native-date-objects-with-the-datepicker)
- [73: How do you show a custom layout for each typeahead result?](#73-how-do-you-show-a-custom-layout-for-each-typeahead-result)
- [74: How do you control the text in the input and in each result for typeahead?](#74-how-do-you-control-the-text-in-the-input-and-in-each-result-for-typeahead)
- [75: How do you run code when the user picks a typeahead result?](#75-how-do-you-run-code-when-the-user-picks-a-typeahead-result)
- [76: How do you debounce typeahead requests and drop stale responses?](#76-how-do-you-debounce-typeahead-requests-and-drop-stale-responses)
- [77: What do showHint, focusFirst and selectOnExact change in a typeahead?](#77-what-do-showhint-focusfirst-and-selectonexact-change-in-a-typeahead)
- [78: How do you bind a typeahead to a reactive form control?](#78-how-do-you-bind-a-typeahead-to-a-reactive-form-control)
- [79: How do you open a dropdown from code and react when it opens or closes?](#79-how-do-you-open-a-dropdown-from-code-and-react-when-it-opens-or-closes)
- [80: How do you keep a dropdown open while the user clicks inside it?](#80-how-do-you-keep-a-dropdown-open-while-the-user-clicks-inside-it)
- [81: How do you pass data into a popover template?](#81-how-do-you-pass-data-into-a-popover-template)
- [82: How do you control the delay before a tooltip opens or closes?](#82-how-do-you-control-the-delay-before-a-tooltip-opens-or-closes)
- [83: How do you make a popover open on click and close on an outside click?](#83-how-do-you-make-a-popover-open-on-click-and-close-on-an-outside-click)
- [84: How do you pass context to a tooltip's template?](#84-how-do-you-pass-context-to-a-tooltips-template)
- [85: How do you highlight the menu item for the section the user is reading?](#85-how-do-you-highlight-the-menu-item-for-the-section-the-user-is-reading)
- [86: How do you customize the header of a toast?](#86-how-do-you-customize-the-header-of-a-toast)
- [87: How do you draw your own page buttons in ngb-pagination?](#87-how-do-you-draw-your-own-page-buttons-in-ngb-pagination)
- [88: How do you show the first and last page buttons in pagination?](#88-how-do-you-show-the-first-and-last-page-buttons-in-pagination)
- [89: How do you close an offcanvas panel from a button inside it?](#89-how-do-you-close-an-offcanvas-panel-from-a-button-inside-it)
- [90: How do you control a carousel from code?](#90-how-do-you-control-a-carousel-from-code)
- [91: How do you bind a timepicker to a Date instead of an NgbTimeStruct?](#91-how-do-you-bind-a-timepicker-to-a-date-instead-of-an-ngbtimestruct)
- [92: How do you replace the star icon in ngb-rating?](#92-how-do-you-replace-the-star-icon-in-ngb-rating)
- [93: How do you show several progress segments in one bar?](#93-how-do-you-show-several-progress-segments-in-one-bar)
- [94: How do you collapse content sideways instead of up and down?](#94-how-do-you-collapse-content-sideways-instead-of-up-and-down)
- [95: How do you set default tooltip behavior for the whole app?](#95-how-do-you-set-default-tooltip-behavior-for-the-whole-app)
- [96: How do you add your own CSS classes to a modal?](#96-how-do-you-add-your-own-css-classes-to-a-modal)
- [97: How do you turn off animations in unit tests?](#97-how-do-you-turn-off-animations-in-unit-tests)
- [98: How do you unit test a component that opens an NgbModal?](#98-how-do-you-unit-test-a-component-that-opens-an-ngbmodal)
- [99: How do you change where a popover or tooltip is placed with Popper options?](#99-how-do-you-change-where-a-popover-or-tooltip-is-placed-with-popper-options)
- [100: How does ng-bootstrap manage focus when a modal opens and closes?](#100-how-does-ng-bootstrap-manage-focus-when-a-modal-opens-and-closes)

### Advanced Questions (101-150)

- [101: How does NG Bootstrap position tooltips, popovers and dropdowns?](#101-how-does-ng-bootstrap-position-tooltips-popovers-and-dropdowns)
- [102: Why might a popover end up in the wrong place after the page scrolls?](#102-why-might-a-popover-end-up-in-the-wrong-place-after-the-page-scrolls)
- [103: How does the modal stack handle several modals open at the same time?](#103-how-does-the-modal-stack-handle-several-modals-open-at-the-same-time)
- [104: How does the modal stop the page behind it from scrolling?](#104-how-does-the-modal-stop-the-page-behind-it-from-scrolling)
- [105: Why does NG Bootstrap not depend on Angular CDK for overlays or focus trapping?](#105-why-does-ng-bootstrap-not-depend-on-angular-cdk-for-overlays-or-focus-trapping)
- [106: How does NG Bootstrap announce changes to screen reader users?](#106-how-does-ng-bootstrap-announce-changes-to-screen-reader-users)
- [107: Which ARIA attributes can you set on a modal?](#107-which-aria-attributes-can-you-set-on-a-modal)
- [108: How do you make an accordion accessible?](#108-how-do-you-make-an-accordion-accessible)
- [109: How do you move from NgModule imports to standalone imports for NG Bootstrap?](#109-how-do-you-move-from-ngmodule-imports-to-standalone-imports-for-ng-bootstrap)
- [110: When does the dropdown use static display instead of dynamic display?](#110-when-does-the-dropdown-use-static-display-instead-of-dynamic-display)
- [111: What changed for accordions in version 21.0.0?](#111-what-changed-for-accordions-in-version-2100)
- [112: What did the dropdown change for zoneless apps in 21.0.0?](#112-what-did-the-dropdown-change-for-zoneless-apps-in-2100)
- [113: How do you upgrade NG Bootstrap from version 20 to version 21?](#113-how-do-you-upgrade-ng-bootstrap-from-version-20-to-version-21)
- [114: How do you read the NG Bootstrap compatibility table?](#114-how-do-you-read-the-ng-bootstrap-compatibility-table)
- [115: How do you theme the widgets with Bootstrap's Sass variables?](#115-how-do-you-theme-the-widgets-with-bootstraps-sass-variables)
- [116: How do you change a widget's look without using ::ng-deep?](#116-how-do-you-change-a-widgets-look-without-using-ng-deep)
- [117: Does NG Bootstrap work with Bootstrap's color modes and dark mode?](#117-does-ng-bootstrap-work-with-bootstraps-color-modes-and-dark-mode)
- [118: How do the animation inputs and NgbConfig.animation work together?](#118-how-do-the-animation-inputs-and-ngbconfiganimation-work-together)
- [119: How does ngbCollapse animate height changes?](#119-how-does-ngbcollapse-animate-height-changes)
- [120: How do you lazy load NG Bootstrap widgets in an Angular app?](#120-how-do-you-lazy-load-ng-bootstrap-widgets-in-an-angular-app)
- [121: Why does importing from the widget sub-path matter for bundle size?](#121-why-does-importing-from-the-widget-sub-path-matter-for-bundle-size)
- [122: How do you bind ngbDatepicker to a signal?](#122-how-do-you-bind-ngbdatepicker-to-a-signal)
- [123: How do you test typeahead results that use debounceTime?](#123-how-do-you-test-typeahead-results-that-use-debouncetime)
- [124: How does the datepicker handle keyboard navigation?](#124-how-does-the-datepicker-handle-keyboard-navigation)
- [125: How do you avoid leaking subscriptions when you use modal refs?](#125-how-do-you-avoid-leaking-subscriptions-when-you-use-modal-refs)
- [126: When would you pick NG Bootstrap over Angular Material or the Angular CDK for popups and dialogs?](#126-when-would-you-pick-ng-bootstrap-over-angular-material-or-the-angular-cdk-for-popups-and-dialogs)
- [127: How does NG Bootstrap compare with ngx-bootstrap?](#127-how-does-ng-bootstrap-compare-with-ngx-bootstrap)
- [128: What does NG Bootstrap give you for tables?](#128-what-does-ng-bootstrap-give-you-for-tables)
- [129: How does ngbScrollSpy decide which section is active?](#129-how-does-ngbscrollspy-decide-which-section-is-active)
- [130: How do you use scrollspy in a panel that scrolls by itself, not the page?](#130-how-do-you-use-scrollspy-in-a-panel-that-scrolls-by-itself-not-the-page)
- [131: What should you check before you render NG Bootstrap popups on the server?](#131-what-should-you-check-before-you-render-ng-bootstrap-popups-on-the-server)
- [132: How do you open a modal only after the page has rendered on the client?](#132-how-do-you-open-a-modal-only-after-the-page-has-rendered-on-the-client)
- [133: What happens if Bootstrap's CSS is missing from the app?](#133-what-happens-if-bootstraps-css-is-missing-from-the-app)
- [134: How do you keep many tooltips in a large list fast?](#134-how-do-you-keep-many-tooltips-in-a-large-list-fast)
- [135: A popover appears in the wrong place. What do you check?](#135-a-popover-appears-in-the-wrong-place-what-do-you-check)
- [136: How do you anchor a popover to a different element than the one that triggers it?](#136-how-do-you-anchor-a-popover-to-a-different-element-than-the-one-that-triggers-it)
- [137: How do you change the element a modal is appended to?](#137-how-do-you-change-the-element-a-modal-is-appended-to)
- [138: How do you build a confirm dialog service that returns a Promise?](#138-how-do-you-build-a-confirm-dialog-service-that-returns-a-promise)
- [139: How do you build a server-side paginated table with ngb-pagination?](#139-how-do-you-build-a-server-side-paginated-table-with-ngb-pagination)
- [140: How do you build a wizard with tabs where later steps stay locked?](#140-how-do-you-build-a-wizard-with-tabs-where-later-steps-stay-locked)
- [141: How do you build a toast service that stacks messages?](#141-how-do-you-build-a-toast-service-that-stacks-messages)
- [142: How do you build an FAQ accordion where answers load only when opened?](#142-how-do-you-build-an-faq-accordion-where-answers-load-only-when-opened)
- [143: How do you build a date range picker with two datepickers?](#143-how-do-you-build-a-date-range-picker-with-two-datepickers)
- [144: How do you build a mobile menu with an offcanvas panel and a Bootstrap navbar?](#144-how-do-you-build-a-mobile-menu-with-an-offcanvas-panel-and-a-bootstrap-navbar)
- [145: How do you show upload progress and an error in one card?](#145-how-do-you-show-upload-progress-and-an-error-in-one-card)
- [146: What should you check for XSS when user text appears in popups, toasts or typeahead results?](#146-what-should-you-check-for-xss-when-user-text-appears-in-popups-toasts-or-typeahead-results)
- [147: How do you keep a typeahead fast when the source list is large?](#147-how-do-you-keep-a-typeahead-fast-when-the-source-list-is-large)
- [148: Why can a datepicker with heavy callbacks feel slow?](#148-why-can-a-datepicker-with-heavy-callbacks-feel-slow)
- [149: How do you catch visual regressions after you upgrade Bootstrap CSS?](#149-how-do-you-catch-visual-regressions-after-you-upgrade-bootstrap-css)
- [150: How do you keep accessibility when you restyle NG Bootstrap widgets?](#150-how-do-you-keep-accessibility-when-you-restyle-ng-bootstrap-widgets)

---

# Easy Questions (1-50)

## 1: What is NG Bootstrap, and how does it differ from Bootstrap's own JavaScript plugins?

NG Bootstrap is a set of Angular components that reproduce Bootstrap 5 widgets such as modals, dropdowns, tabs and tooltips. It uses only Bootstrap's CSS for the look, and Angular templates, inputs, outputs and services for the behavior. Bootstrap's JavaScript plugins do the same job with the DOM and jQuery-free classes, but they are not aware of Angular change detection, routing or dependency injection. NG Bootstrap has no jQuery dependency and no Bootstrap JavaScript runtime.

## 2: Which Angular and Bootstrap versions does NG Bootstrap 21 support?

NG Bootstrap 21.0.0 declares peer dependencies on `@angular/common`, `@angular/core`, `@angular/forms` and `@angular/localize` at `^22.0.0`. It also needs `@popperjs/core` at `^2.11.8` and `rxjs` at `^6.5.3 || ^7.4.0`. Bootstrap is not a peer dependency because it does not ship a separate package for its CSS, so the project's README lists Bootstrap CSS 5.3.8 as the version the release was tested against.

## 3: How do you install NG Bootstrap in an Angular CLI project?

The recommended path is the schematic, which installs the package and wires up the styles in one step.

```bash
ng add @ng-bootstrap/ng-bootstrap
```

If you have several projects in the workspace, pass `--project myProject` to target one of them. The schematic adds Bootstrap's Sass import to `styles.scss` (or `styles.sass`), or adds `bootstrap.css` to `angular.json` when the styles file is plain CSS.

## 4: Why does NG Bootstrap need Bootstrap CSS, and how do you add it manually?

NG Bootstrap renders markup that uses Bootstrap's class names, such as `modal`, `dropdown-menu`, `nav-tabs` and `popover`. Without Bootstrap's CSS the components still work, but they have no layout or visual styling. You can import the Sass source in your global stylesheet:

```scss
// src/styles.scss
@import "bootstrap/scss/bootstrap";
```

Or load the compiled file by adding `node_modules/bootstrap/dist/css/bootstrap.min.css` to the `styles` array in `angular.json`.

## 5: What are the peer dependencies of NG Bootstrap, and why does Popper matter?

The peer dependencies are the Angular packages (`common`, `core`, `forms`, `localize`), `rxjs`, and `@popperjs/core`. Popper computes where floating elements go. Tooltips, popovers, dropdowns and the typeahead popup all use it to place themselves next to their anchor and flip when there is no room. Because Popper is a peer dependency, your app must install it at the version NG Bootstrap expects.

## 6: Are NG Bootstrap components standalone, or do you still need NgModules?

Most of the components and directives are standalone. You can import them directly into a component's `imports` array, for example `NgbDropdown` or `NgbAccordionDirective`. Each widget also has an NgModule wrapper such as `NgbModalModule` or `NgbDatepickerModule`, which is useful in older apps that still declare components in modules. New code should import the standalone classes.

```ts
import { Component } from "@angular/core";
import { NgbAlert } from "@ng-bootstrap/ng-bootstrap/alert";

@Component({
  selector: "app-notice",
  imports: [NgbAlert],
  template: `<ngb-alert type="info">Saved.</ngb-alert>`,
})
export class NoticeComponent {}
```

## 7: How do you import only one widget from NG Bootstrap?

The package has a separate entry point for each widget. Import from the sub-path that matches the widget, which keeps the bundle small and makes the source of each symbol clear.

```ts
import {
  NgbModal,
  ModalDismissReasons,
} from "@ng-bootstrap/ng-bootstrap/modal";
import { NgbDatepicker } from "@ng-bootstrap/ng-bootstrap/datepicker";
import { NgbTooltip } from "@ng-bootstrap/ng-bootstrap/tooltip";
```

The root entry point `@ng-bootstrap/ng-bootstrap` re-exports everything, but importing from it is less tree-shake friendly.

## 8: How do you create a basic alert with ngb-alert?

`ngb-alert` is a component. Set `type` to a Bootstrap contextual color such as `success`, `info`, `warning` or `danger`, and put the message in the content projection slot.

```html
<ngb-alert type="success">Your profile was saved.</ngb-alert>
```

The `type` input maps to Bootstrap's `alert-*` classes, so any color in your Bootstrap theme works.

## 9: How do you make an alert dismissible and react when the user closes it?

Set the `dismissible` input to `true`. When the user clicks the close button, the alert runs its fade-out transition and then emits `closed`. The alert does not remove the element on its own, so bind an `@if` to your own state and set it to `false` in the `closed` handler.

```html
@if (showAlert) {
<ngb-alert type="warning" [dismissible]="true" (closed)="showAlert = false">
  Your trial ends in 3 days.
</ngb-alert>
}
```

## 10: How does NgbConfig control animations for all widgets?

`NgbConfig` is a root-provided service with one property, `animation`, which defaults to `true`. Each widget reads this value unless you set its own `animation` input. Set it once at startup to turn off animations everywhere, for example in end-to-end tests or for users who prefer reduced motion.

```ts
import { inject, provideAppInitializer } from "@angular/core";
import { NgbConfig } from "@ng-bootstrap/ng-bootstrap/config";

export const appConfig = {
  providers: [
    provideAppInitializer(() => {
      inject(NgbConfig).animation = false;
    }),
  ],
};
```

## 11: What is the difference between NgbConfig and a widget config service such as NgbModalConfig?

`NgbConfig` only holds the global `animation` flag. Each widget also has its own config service, such as `NgbModalConfig`, `NgbTooltipConfig` or `NgbDropdownConfig`, which holds default values for that widget's inputs. A widget config value is the fallback used when you do not bind the input. You change defaults for one widget by writing to its config service, and you change the animation flag for all widgets by writing to `NgbConfig`.

## 12: How do you open a modal with NgbModal?

Inject `NgbModal` and call `open()` with a component class or a `TemplateRef`. It returns an `NgbModalRef` that gives you the component instance and the result promise.

```ts
import { Component, inject } from "@angular/core";
import { NgbModal } from "@ng-bootstrap/ng-bootstrap/modal";
import { ConfirmDialogComponent } from "./confirm-dialog.component";

@Component({
  selector: "app-delete-button",
  template: `<button type="button" (click)="confirm()">Delete</button>`,
})
export class DeleteButtonComponent {
  private modal = inject(NgbModal);

  confirm(): void {
    const ref = this.modal.open(ConfirmDialogComponent, { size: "sm" });
    ref.result.then(
      () => console.log("confirmed"),
      () => console.log("dismissed"),
    );
  }
}
```

## 13: What does NgbModalRef.result return, and when does it resolve or reject?

`result` is a promise. It resolves with the value passed to `close(value)` and rejects with the reason passed to `dismiss(reason)`. Pressing Escape or clicking the backdrop dismisses the modal, so the promise rejects with `ModalDismissReasons.ESC` or `ModalDismissReasons.BACKDROP_CLICK`. If you only care about the success path, you still need a rejection handler, otherwise the rejection shows up as an unhandled promise error.

## 14: How do you close a modal from inside its content component?

Inject `NgbActiveModal` in the content component. It has three methods: `close(result)` resolves the promise, `dismiss(reason)` rejects it, and `update(options)` changes window options while the modal is open.

```ts
import { Component, inject } from "@angular/core";
import { NgbActiveModal } from "@ng-bootstrap/ng-bootstrap/modal";

@Component({
  selector: "app-confirm-dialog",
  template: `
    <div class="modal-body">Delete this item?</div>
    <div class="modal-footer">
      <button
        type="button"
        class="btn btn-secondary"
        (click)="active.dismiss('cancel')"
      >
        No
      </button>
      <button type="button" class="btn btn-danger" (click)="active.close(true)">
        Yes
      </button>
    </div>
  `,
})
export class ConfirmDialogComponent {
  readonly active = inject(NgbActiveModal);
}
```

## 15: What is NgbActiveModal, and where does it come from?

`NgbActiveModal` is a small handle that `NgbModal` creates for each open modal. It is not provided in the root injector. The modal service makes it available to the content component's injector, so you can inject it in the component that `NgbModal.open()` creates. If you open a plain `TemplateRef`, you can get the same methods through the template context, because the modal passes the active modal as the implicit context.

## 16: What are ModalDismissReasons, and which values does the enum have?

`ModalDismissReasons` is an enum with two members: `BACKDROP_CLICK` (value `0`) and `ESC` (value `1`). The modal passes one of them as the rejection reason when the user dismisses the dialog by clicking the backdrop or pressing Escape. Compare the rejection reason with these values to decide what to do, and handle any other reason as a custom dismissal you passed in yourself.

```ts
ref.result.catch((reason) => {
  if (reason === ModalDismissReasons.ESC) {
    console.log("closed with Escape");
  }
});
```

## 17: How do you pass data into a modal component?

Set the inputs of the component instance through `componentInstance` right after you open it. The modal creates the component, so the instance is available on the returned reference before the user sees anything useful.

```ts
const ref = this.modal.open(UserEditComponent, { size: "lg" });
ref.componentInstance.userId = 42;
ref.componentInstance.title = "Edit user";
```

Use this pattern for plain properties. For data that changes later, call a method on the component, or pass the data through a service.

## 18: How do you add a tooltip to an element with ngbTooltip?

Add the `ngbTooltip` directive to any element and pass the text, or a `TemplateRef`, as its value. The tooltip opens on hover and focus by default.

```html
<button
  type="button"
  class="btn btn-outline-primary"
  ngbTooltip="Saves the current draft"
>
  Save draft
</button>
```

For longer content, use an `<ng-template #tip>` and bind `[ngbTooltip]="tip"`.

## 19: How do you set the placement of a tooltip?

Use the `placement` input. It accepts a single value or an array of values, tried in order. The default is `'auto'`, which lets Popper pick a side that has room.

```html
<span ngbTooltip="Shown above or below" [placement]="['top', 'bottom']"
  >Hover me</span
>
```

Other values include `'top-start'`, `'bottom-end'`, `'start'` and `'end'`. Popper flips to the next placement in the array when the first one does not fit in the viewport.

## 20: How do you create a popover with a title?

Use the `ngbPopover` directive. Set the body content with the `ngbPopover` input and the header with `popoverTitle`.

```html
<button
  type="button"
  class="btn btn-secondary"
  ngbPopover="Your password must be at least 12 characters."
  popoverTitle="Password rules"
  placement="end"
>
  Show rules
</button>
```

## 21: How do you build a basic dropdown?

Wrap the trigger and the menu in an element with `ngbDropdown`. Mark the button with `ngbDropdownToggle`, and the menu with `ngbDropdownMenu`. Put items inside the menu with `ngbDropdownItem`.

```html
<div ngbDropdown>
  <button type="button" class="btn btn-outline-primary" ngbDropdownToggle>
    Actions
  </button>
  <div ngbDropdownMenu>
    <button type="button" ngbDropdownItem (click)="edit()">Edit</button>
    <button type="button" ngbDropdownItem (click)="remove()">Delete</button>
  </div>
</div>
```

The `ngbDropdownItem` directive adds Bootstrap's `dropdown-item` class, so the items look right without extra CSS.

## 22: How do you disable an item in a dropdown?

Set the `disabled` input on `ngbDropdownItem`. The directive adds the Bootstrap `disabled` class, and the browser blocks clicks on a disabled button. For link items, use an `<a>` element with `ngbDropdownItem` and `disabled`, and check that your link does not navigate on click.

```html
<button type="button" ngbDropdownItem [disabled]="!canArchive">Archive</button>
```

## 23: How do you build a set of tabs with ngbNav?

Put the `ngbNav` directive on a `<ul>` with Bootstrap's `nav-tabs` class. Each tab is an `<li>` with `ngbNavItem` and an anchor with `ngbNavLink`. The content of each tab goes into an `<ng-template ngbNavContent>` inside the same `<li>`.

```html
<ul ngbNav #nav="ngbNav" [(activeId)]="active" class="nav-tabs">
  <li [ngbNavItem]="1">
    <a ngbNavLink>Profile</a>
    <ng-template ngbNavContent><p>Profile form</p></ng-template>
  </li>
  <li [ngbNavItem]="2">
    <a ngbNavLink>Security</a>
    <ng-template ngbNavContent><p>Password form</p></ng-template>
  </li>
</ul>
```

## 24: How do you show the active tab's content?

Place an element with the `ngbNavOutlet` directive where the content should appear, and pass it the `ngbNav` reference. The outlet renders the content of whichever item is active.

```html
<div [ngbNavOutlet]="nav" class="mt-3"></div>
```

Keep `[(activeId)]` bound to a property so you can change the tab from code. Call `nav.select(2)` to switch tabs programmatically.

## 25: How do you create a basic accordion?

Put `ngbAccordion` on a wrapper, add one `ngbAccordionItem` per panel with a unique id, and inside each item add a header with a `button[ngbAccordionButton]` and a collapse region with `ngbAccordionCollapse`. The body goes in a child with `ngbAccordionBody`, which uses an `<ng-template>` for its content.

```html
<div ngbAccordion>
  <div ngbAccordionItem="shipping" [collapsed]="false">
    <h2 ngbAccordionHeader>
      <button type="button" ngbAccordionButton>Shipping</button>
    </h2>
    <div ngbAccordionCollapse>
      <div ngbAccordionBody>
        <ng-template>Ships in 2 business days.</ng-template>
      </div>
    </div>
  </div>
</div>
```

## 26: How do you let several accordion panels stay open at the same time?

The `closeOthers` input defaults to `false`, so panels are independent. Set `closeOthers` to `true` on the `ngbAccordion` directive if you want opening one panel to close the others. You can also expand or collapse a panel from code with `expand(itemId)`, `collapse(itemId)`, `toggle(itemId)`, `expandAll()` and `collapseAll()`.

```html
<div ngbAccordion [closeOthers]="true">
  <!-- items go here -->
</div>
```

## 27: How do you show a toast with ngb-toast?

Put an `ngb-toast` element in your template, give it a `header` text, and put the message in the content area. The toast is visible as long as it is in the DOM, so most apps wrap it in an `@if` or in a `*ngFor` over a list of messages.

```html
@if (showToast) {
<ngb-toast header="Saved" (hidden)="showToast = false">
  Your changes are live.
</ngb-toast>
}
```

The `hidden` output fires after the toast has gone away, so it is the right place to clear your state.

## 28: How do you control the toast delay and whether it hides itself?

Set `autohide` and `delay` on `ngb-toast`. `autohide` defaults to `true`, and `delay` is the time in milliseconds before the toast hides. The default `delay` is `5000`. You can change the defaults for every toast with `NgbToastConfig`.

```html
<ngb-toast [autohide]="true" [delay]="8000" header="Upload complete">
  photo.png is uploaded.
</ngb-toast>
```

Set `autohide` to `false` for toasts that must stay until the user closes them.

## 29: How do you add pagination with ngb-pagination?

Add the `ngb-pagination` element and give it the total number of items with `collectionSize`. The `collectionSize` input is required. The component works out the number of pages from `pageSize`, which defaults to 10.

```html
<ngb-pagination
  [collectionSize]="totalItems"
  [pageSize]="20"
  [(page)]="currentPage"
/>
```

## 30: How do you keep the current page in sync with ngb-pagination?

Bind `page` two ways with `[(page)]`, the same as any model input. The component emits `pageChange` when the user picks a page, and the bound property updates with the new value. Pages start at `1`.

```ts
import { Component, signal } from "@angular/core";
import { NgbPagination } from "@ng-bootstrap/ng-bootstrap/pagination";

@Component({
  selector: "app-orders",
  imports: [NgbPagination],
  template: `<ngb-pagination [collectionSize]="total" [(page)]="page" />`,
})
export class OrdersComponent {
  readonly total = 240;
  page = 1;
}
```

## 31: How do you build a star rating with ngb-rating?

Use the `ngb-rating` element with a `[(rate)]` binding. The `max` input sets how many stars there are. Set `readonly` to show the value without letting the user change it, and `resettable` to let a click on the current star clear the rating.

```html
<ngb-rating [(rate)]="stars" [max]="5" [resettable]="true" />
```

The component emits `rateChange` whenever the user picks a value, and `hover` and `leave` when the pointer moves across the stars.

## 32: How do you show a progress bar with ngb-progressbar?

Use `ngb-progressbar` and bind `value`, which is required. The `max` input defaults to 100, so a `value` of 40 shows 40 percent. The `type` input takes a Bootstrap contextual color, and `showValue` prints the number inside the bar.

```html
<ngb-progressbar type="success" [value]="uploadPercent" [showValue]="true" />
```

## 33: How do you build a carousel with ngb-carousel?

Put one `ng-template ngbSlide` inside an `ngb-carousel` element for each slide. Give each slide an `id` so you can select it from code. The carousel draws the navigation arrows and indicators for you.

```html
<ngb-carousel [interval]="4000" [wrap]="true">
  <ng-template ngbSlide id="first">
    <img src="/assets/one.jpg" alt="First product" />
  </ng-template>
  <ng-template ngbSlide id="second">
    <img src="/assets/two.jpg" alt="Second product" />
  </ng-template>
</ngb-carousel>
```

The `interval` input is the time in milliseconds between slides. Set it to `0` to turn off automatic sliding.

## 34: How do you add a date input that opens a calendar?

Put `ngbDatepicker` on a plain `<input>`, and bind it with `ngModel` or a form control. The input opens a calendar popup when the user focuses it or clicks the calendar button you add yourself. The model value is an `NgbDateStruct`, not a `Date`.

```ts
import { Component } from "@angular/core";
import { FormsModule } from "@angular/forms";
import {
  NgbDateStruct,
  NgbInputDatepicker,
} from "@ng-bootstrap/ng-bootstrap/datepicker";

@Component({
  selector: "app-booking",
  imports: [FormsModule, NgbInputDatepicker],
  template: `<input
    class="form-control"
    ngbDatepicker
    #d="ngbDatepicker"
    [(ngModel)]="date"
  />`,
})
export class BookingComponent {
  date: NgbDateStruct | null = null;
}
```

## 35: What is NgbDateStruct, and why does the datepicker not use Date?

`NgbDateStruct` is a plain object with `year`, `month` and `day` fields, where `month` runs from 1 to 12. The datepicker uses it because a calendar date has no time zone or time of day, and a JavaScript `Date` carries both. The package also has `NgbDate`, a class with helper methods, and it converts between your own date type and the struct through a `NgbDateAdapter`. The default adapter is `NgbDateStructAdapter`.

```ts
const today: NgbDateStruct = { year: 2026, month: 12, day: 27 };
```

## 36: How do you show a calendar inline, without a popup?

Use the `ngb-datepicker` element. It renders the calendar in place, and it is good for layouts where the calendar is always visible, such as a sidebar filter.

```html
<ngb-datepicker [(ngModel)]="selected" />
```

Bind it with `ngModel` only when your component imports `FormsModule`. To react to each selection, subscribe to the `dateSelect$` observable on the `NgbDatepicker` instance, which emits the picked `NgbDateStruct`.

## 37: How do you limit which dates a user can pick?

Set `minDate` and `maxDate` on the datepicker. Both take an `NgbDateStruct`. Dates outside the range are shown as disabled and cannot be selected.

```html
<input
  class="form-control"
  ngbDatepicker
  [minDate]="{ year: 2026, month: 1, day: 1 }"
  [maxDate]="{ year: 2026, month: 12, day: 31 }"
  [(ngModel)]="bookingDate"
/>
```

For rules that do not fit a range, such as weekends only, use `markDisabled`, which is covered in a later question.

## 38: How do you build a basic typeahead with ngbTypeahead?

Put the `ngbTypeahead` directive on an `<input>` and pass it a search function. The function receives an observable of the text the user types, and returns an observable of matching results. The results show in a popup under the input.

```ts
import { Component } from "@angular/core";
import { FormsModule } from "@angular/forms";
import { NgbTypeahead } from "@ng-bootstrap/ng-bootstrap/typeahead";
import { Observable, debounceTime, distinctUntilChanged, map } from "rxjs";

const COUNTRIES = ["Georgia", "Germany", "Ghana", "Greece"];

@Component({
  selector: "app-country",
  imports: [FormsModule, NgbTypeahead],
  template: `<input
    class="form-control"
    [(ngModel)]="country"
    [ngbTypeahead]="search"
  />`,
})
export class CountryComponent {
  country = "";

  search = (text$: Observable<string>) =>
    text$.pipe(
      debounceTime(200),
      distinctUntilChanged(),
      map((term) =>
        term.length < 2
          ? []
          : COUNTRIES.filter((c) =>
              c.toLowerCase().includes(term.toLowerCase()),
            ),
      ),
    );
}
```

## 39: How do you open an offcanvas panel?

Inject `NgbOffcanvas` and call `open()` with a component or a template. It returns an `NgbOffcanvasRef`, and the panel slides in from the edge you choose.

```ts
import { Component, inject } from "@angular/core";
import { NgbOffcanvas } from "@ng-bootstrap/ng-bootstrap/offcanvas";
import { CartPanelComponent } from "./cart-panel.component";

@Component({
  selector: "app-cart-button",
  template: `<button type="button" (click)="openCart()">Cart</button>`,
})
export class CartButtonComponent {
  private offcanvas = inject(NgbOffcanvas);

  openCart(): void {
    this.offcanvas.open(CartPanelComponent, { position: "end" });
  }
}
```

## 40: Which sides can an offcanvas panel open from?

The `position` option accepts `'start'`, `'end'`, `'top'` or `'bottom'`. Use `'start'` for a left-side menu in left-to-right layouts and `'end'` for a right-side cart or filter panel. The same values work on `NgbOffcanvasConfig.position` if you want them as the default for every panel.

## 41: How do you add a time picker with ngb-timepicker?

Bind `ngb-timepicker` to a `NgbTimeStruct` with `[(ngModel)]`. The timepicker shows hour and minute spinners by default. Set `seconds` to show seconds, `meridian` to switch between 12-hour and 24-hour display, and `hourStep` or `minuteStep` to change how far each arrow moves.

```html
<ngb-timepicker [(ngModel)]="time" [seconds]="false" [minuteStep]="15" />
```

## 42: How do you highlight the matching text in a result list?

Use the `ngb-highlight` component. It takes the full text as `result` and the search string as `term`, and wraps each match in a `<span>` with the `ngb-highlight` mark. Both inputs are required. Use it in your own result template, for example inside a typeahead's `resultTemplate`.

```html
<ngb-highlight [result]="country" [term]="query" />
```

## 43: How do you show and hide content with ngbCollapse?

Put the `ngbCollapse` directive on the element to hide, and bind a boolean. When the boolean is `true`, the element collapses. The directive emits `ngbCollapseChange` when the value changes, so `[(ngbCollapse)]` works as a two-way binding.

```html
<button type="button" class="btn btn-link" (click)="isCollapsed = !isCollapsed">
  Details
</button>
<div [ngbCollapse]="isCollapsed">
  <p>Order number, placed date and shipping address.</p>
</div>
```

## 44: What does container="body" do on a tooltip, popover or dropdown?

It moves the floating element to the end of `<body>` while it is open. This helps when a parent with `overflow: hidden` or its own stacking context would otherwise clip it. The tooltip and popover take a string `container` input, and the source notes that only `"body"` is supported. The dropdown takes `'body'` or `null`. Leave it unset for elements that sit in normal flow.

```html
<button type="button" ngbTooltip="Clipped without container" container="body">
  Hover
</button>
```

## 45: How do you show the tabs vertically instead of in a row?

Set the `orientation` input of `ngbNav` to `'vertical'`. The default is `'horizontal'`. Bootstrap's vertical layout is then a grid row with the tab list on the left and the content on the right, so you usually wrap the nav and the outlet in a Bootstrap `row` and `col` layout.

```html
<div class="row">
  <div class="col-3">
    <ul
      ngbNav
      #nav="ngbNav"
      orientation="vertical"
      [(activeId)]="active"
      class="nav-pills"
    >
      <!-- items -->
    </ul>
  </div>
  <div class="col-9" [ngbNavOutlet]="nav"></div>
</div>
```

## 46: How do you make a rating read-only and change how many stars it shows?

Set `[readonly]="true"` to display a value without letting users change it. The `max` input sets the number of stars, and its default is `10`.

```html
<ngb-rating [rate]="product.rating" [max]="5" [readonly]="true" />
```

## 47: How do you turn a tooltip off without removing it from the template?

Set the `disableTooltip` input to `true`. The directive stays in place and the hover or focus triggers still fire, but no tooltip opens. This is useful when a feature is switched off with a flag and you do not want to change the markup.

```html
<button
  type="button"
  ngbTooltip="Export is off for your plan"
  [disableTooltip]="canExport"
>
  Export
</button>
```

## 48: What is the difference between ngbDatepicker on an input and ngb-datepicker?

The attribute `ngbDatepicker` on an `<input>` creates a popup calendar. The calendar opens when the input is focused or when you call `open()` on the datepicker reference, and it closes when the user picks a date. The element `ngb-datepicker` renders the calendar where it sits in the page, with no input and no popup. Use the input form for forms, and the element form for dashboards or filters that always show the calendar.

## 49: How do you make a progress bar striped and animated?

Set `striped` and `animated` on `ngb-progressbar`. Both default to `false`. Animated bars need `striped` to be visible, because Bootstrap animates the stripe pattern.

```html
<ngb-progressbar [value]="60" [striped]="true" [animated]="true" type="info" />
```

## 50: How do you show or hide a toast from code?

Get a reference to the toast with a template variable and call `show()` or `hide()`. Both return an observable that emits when the transition is done. This lets you chain work after the toast has finished hiding.

```ts
import { Component } from "@angular/core";
import { NgbToast } from "@ng-bootstrap/ng-bootstrap/toast";

@Component({
  selector: "app-status",
  imports: [NgbToast],
  template: `
    <ngb-toast #toast header="Sync">Syncing your files.</ngb-toast>
    <button type="button" (click)="toast.show()">Show</button>
  `,
})
export class StatusComponent {}
```

# Moderate Questions (51-100)

## 51: How do you open a modal from an ng-template and pass it data?

Declare the template in your component with a template reference variable, then pass that variable to `NgbModal.open()`. The template receives the active modal and any context you pass as implicit variables, so you can close it from inside the template.

```html
<ng-template #details let-modal let-id="id">
  <div class="modal-header">
    <h4 class="modal-title">Order {{ id }}</h4>
  </div>
  <div class="modal-body">Order details go here.</div>
  <div class="modal-footer">
    <button
      type="button"
      class="btn btn-outline-secondary"
      (click)="modal.close()"
    >
      Close
    </button>
  </div>
</ng-template>
<button type="button" class="btn btn-primary" (click)="open(details)">
  Show
</button>
```

```ts
open(content: TemplateRef<unknown>): void {
  this.modal.open(content, { size: 'lg' });
}
```

Pass the id through the second argument of `open()`, the template context, when the template needs it.

## 52: How do you stop a modal from closing when the user tries to leave it?

Use the `beforeDismiss` option. It runs before a dismissal from the backdrop, the Escape key, or `dismiss()`. Return `false` to cancel the dismissal, or a promise that resolves to `false`. Returning `true` lets the modal close.

```ts
this.modal.open(EditFormComponent, {
  beforeDismiss: () => !this.hasUnsavedChanges,
});
```

`beforeDismiss` does not run for `close()`, so a successful save still closes the modal. Use it for "discard changes?" checks.

## 53: How do you stop a modal from closing on a backdrop click or Escape?

Set `backdrop` to `'static'` and `keyboard` to `false`. A static backdrop still shows the dimmed overlay, but a click on it does nothing. Turning off `keyboard` stops the Escape key from closing the modal.

```ts
this.modal.open(RequiredAcceptComponent, {
  backdrop: "static",
  keyboard: false,
});
```

Give the user a button inside the modal to close it, so they are never stuck.

## 54: How do you control the width and screen size of a modal?

Use the `size` option for a fixed width, with the values `'sm'`, `'lg'` or `'xl'`, or any other string that matches a Bootstrap `modal-*` size class you define. Use `fullscreen` to make the window fill the screen, either at all sizes, or only below a breakpoint such as `'md'`.

```ts
this.modal.open(ReportComponent, { size: "xl", fullscreen: "md" });
```

With `fullscreen: 'md'`, the modal fills the screen below the `md` breakpoint and uses the `size` above it.

## 55: How do you center a modal vertically and make long content scroll?

Set `centered` to `true` to center the dialog vertically in the viewport. Set `scrollable` to `true` to keep the header and footer fixed while the body scrolls. Both map to Bootstrap's `modal-dialog-centered` and `modal-dialog-scrollable` classes.

```ts
this.modal.open(TermsComponent, { centered: true, scrollable: true });
```

## 56: How do you change the options of a modal after it has opened?

Call `update()` on the `NgbModalRef`. Only a subset of options can change while the modal is open: `ariaLabelledBy`, `ariaDescribedBy`, `centered`, `fullscreen`, `backdropClass`, `size`, `windowClass` and `modalDialogClass`. Use it to change the size of a modal after the user chooses a larger view, for example.

```ts
const ref = this.modal.open(PreviewComponent, { size: "sm" });
ref.update({ size: "xl", centered: true });
```

## 57: How do you give modal content access to services from a different injector?

Pass an `injector` option to `open()`. The modal creates the content component with that injector, so the component can resolve providers from it. Use this when you want a child injector with extra values for one dialog.

```ts
import { Injector, inject } from "@angular/core";

const childInjector = Injector.create({
  providers: [{ provide: DIALOG_CONTEXT, useValue: { userId: 7 } }],
  parent: inject(Injector),
});

this.modal.open(UserDialogComponent, { injector: childInjector });
```

`DIALOG_CONTEXT` is an `InjectionToken` you define yourself.

## 58: How do you close every open modal at once?

Call `dismissAll(reason)` on `NgbModal`. It rejects the result promise of each open modal with the reason you pass. Use `hasOpenModals()` to check whether any modal is still open before you navigate, so you do not leave a dialog stranded on the page.

```ts
this.modal.dismissAll("route-change");
console.log(this.modal.hasOpenModals()); // false
```

## 59: How do you track which modals are open right now?

Subscribe to `NgbModal.activeInstances`. It is an `EventEmitter` that emits the current array of `NgbModalRef` objects each time a modal opens or closes. Use it to lock the page when a modal is open, or to show a count in a header.

```ts
this.modal.activeInstances.subscribe((refs) => {
  this.hasDialogs = refs.length > 0;
});
```

## 60: How do you lazy load the content of a tab only when the user opens it?

Set `destroyOnHide` to `true` on the `ngbNav` directive, or on a single `ngbNavItem`. With `destroyOnHide` on, a tab's content is removed when another tab becomes active. Without it, a tab's content stays alive after it has been shown once.

```html
<ul
  ngbNav
  #nav="ngbNav"
  [destroyOnHide]="true"
  [(activeId)]="active"
  class="nav-tabs"
>
  <!-- items -->
</ul>
```

Use this for expensive tabs, such as charts or large tables. Note that the tab's form state is lost when it is destroyed.

## 61: How do you make ngbNav tabs accessible?

Set `roles` to `'tablist'` on the `ngbNav` directive, which turns on the ARIA tab roles for the list. Give each tab a visible label, and use `aria-label` on the `<ul>` so screen readers can name the group. The `keyboard` input controls the built-in key handling for the tabs, so check it when you test with a keyboard.

```html
<ul
  ngbNav
  #nav="ngbNav"
  [roles]="'tablist'"
  aria-label="Account settings"
  class="nav-tabs"
>
  <!-- items -->
</ul>
```

## 62: How do you run code when a tab is shown or hidden?

Use the outputs on `ngbNav`. `navChange` fires when the active tab changes. Each `ngbNavItem` also emits `shown` and `hidden` when its own pane becomes visible or hidden.

```html
<ul
  ngbNav
  #nav="ngbNav"
  (navChange)="onTabChange($event)"
  [(activeId)]="active"
  class="nav-tabs"
>
  <!-- items -->
</ul>
```

Use the item-level `shown` and `hidden` for setup and teardown that belongs to one tab, such as starting a chart animation.

## 63: How do you start an accordion panel as collapsed or disabled?

Set the `collapsed` and `disabled` inputs on the `ngbAccordionItem`. `collapsed` defaults to `true`, so panels start closed unless you set it to `false`. A disabled item cannot be opened by the user, which is useful for steps that are not ready yet.

```html
<div ngbAccordionItem="billing" [disabled]="!hasPlan">
  <!-- header and collapse -->
</div>
```

## 64: How do you open or close an accordion panel from code?

Get the `NgbAccordionDirective` through a template reference, then call `expand(itemId)`, `collapse(itemId)` or `toggle(itemId)` with the id you gave the item. `expandAll()` and `collapseAll()` work on every item at once.

```html
<div ngbAccordion #acc="ngbAccordion">
  <div ngbAccordionItem="shipping"><!-- ... --></div>
</div>
<button type="button" (click)="acc.expand('shipping')">Open shipping</button>
```

Listen to the `show`, `shown`, `hide` and `hidden` outputs on `ngbAccordion` to react to any panel changing state.

## 65: How do you customize how each day cell looks in the datepicker?

Pass an `ng-template` to the `dayTemplate` input. The template context has the `date` (an `NgbDate`, also available as the implicit value), the flags `disabled`, `focused`, `selected` and `today`, and `data`, which holds whatever `dayTemplateData` returns for that date. Keep the template small, because it runs for every visible day.

```html
<ng-template #dayTpl let-date let-disabled="disabled" let-data="data">
  <span [class.text-danger]="data?.holiday" [class.text-muted]="disabled">
    {{ date.day }}
  </span>
</ng-template>
<ngb-datepicker [dayTemplate]="dayTpl" [dayTemplateData]="holidayData" />
```

`dayTemplateData` is a function that takes the date and returns the data for it, for example `readonly holidayData = (date: NgbDateStruct) => ({ holiday: isHoliday(date) });`.

## 66: How do you disable specific dates, such as weekends, in the datepicker?

Set the `markDisabled` input to a function that takes the date and the month, and returns `true` for dates that must be disabled. The function runs for every visible date, so it should be cheap.

```ts
readonly isWeekend = (date: NgbDateStruct, current?: { month: number }) => {
  const day = new Date(date.year, date.month - 1, date.day).getDay();
  return day === 0 || day === 6;
};
```

```html
<ngb-datepicker [markDisabled]="isWeekend" />
```

## 67: How do you change the first day of the week in the datepicker?

Set `firstDayOfWeek` to a number from 1 (Monday) to 7 (Sunday). The default calendar uses ISO 8601, where the week starts on Monday. Set it when your product has a fixed convention, such as a Sunday-first week for US users.

```html
<ngb-datepicker [firstDayOfWeek]="7" />
```

## 68: How do you translate the month and weekday names in the datepicker?

Provide your own class that extends `NgbDatepickerI18n`, and provide it at the component or root level. `NgbDatepickerI18n` is an abstract class with methods for weekday names, month names and the header text. The package's default implementation is `NgbDatepickerI18nDefault`.

```ts
import { Injectable } from "@angular/core";
import {
  NgbDatepickerI18n,
  NgbDateStruct,
} from "@ng-bootstrap/ng-bootstrap/datepicker";

const MONTHS = [
  "Jan",
  "Feb",
  "Mar",
  "Apr",
  "May",
  "Jun",
  "Jul",
  "Aug",
  "Sep",
  "Oct",
  "Nov",
  "Dec",
];

@Injectable()
export class CustomI18n extends NgbDatepickerI18n {
  getMonthShortName(month: number): string {
    return MONTHS[month - 1];
  }
  // Implement the other abstract methods (weekday names, full month name, labels).
}
```

Provide it with `{ provide: NgbDatepickerI18n, useClass: CustomI18n }`. Implement every abstract method, or the compiler will complain.

## 69: How do you use a non-Gregorian calendar, such as Hebrew, in the datepicker?

Provide a different `NgbCalendar` implementation. The package ships `NgbCalendarGregorian` (the default), `NgbCalendarHebrew`, `NgbCalendarPersian`, `NgbCalendarIslamicCivil`, `NgbCalendarIslamicUmalqura`, `NgbCalendarBuddhist` and `NgbCalendarEthiopian`. Pair the calendar with a matching `NgbDatepickerI18n`, because the month and weekday names must come from the same system.

```ts
import {
  NgbCalendar,
  NgbCalendarHebrew,
  NgbDatepickerI18n,
} from "@ng-bootstrap/ng-bootstrap/datepicker";

providers: [
  { provide: NgbCalendar, useClass: NgbCalendarHebrew },
  { provide: NgbDatepickerI18n, useClass: NgbDatepickerI18nHebrew },
];
```

## 70: How do you bind the datepicker to your own date type instead of NgbDateStruct?

Implement a class that extends `NgbDateAdapter<D>`, where `D` is your type, and provide it. The adapter has two methods: `fromModel(value: D)` converts your value to an `NgbDateStruct` for display, and `toModel(date: NgbDateStruct)` converts a picked date back. This lets a form bind to an ISO string, a `Temporal` value, or any other shape.

```ts
import { Injectable } from "@angular/core";
import {
  NgbDateAdapter,
  NgbDateStruct,
} from "@ng-bootstrap/ng-bootstrap/datepicker";

@Injectable()
export class IsoDateAdapter extends NgbDateAdapter<string> {
  fromModel(value: string | null): NgbDateStruct | null {
    if (!value) return null;
    const [year, month, day] = value.split("-").map(Number);
    return { year, month, day };
  }

  toModel(date: NgbDateStruct | null): string | null {
    if (!date) return null;
    return `${date.year}-${String(date.month).padStart(2, "0")}-${String(date.day).padStart(2, "0")}`;
  }
}
```

## 71: How do you parse what the user types into the datepicker input?

Implement `NgbDateParserFormatter` with two methods. `parse(text)` turns the typed string into an `NgbDateStruct`, or returns `null` when the text is not a date. `format(date)` turns a picked date back into the string shown in the input. Provide your own formatter when your users type dates in a format the default one does not handle, such as `dd.mm.yyyy`.

```ts
import { Injectable } from "@angular/core";
import {
  NgbDateParserFormatter,
  NgbDateStruct,
} from "@ng-bootstrap/ng-bootstrap/datepicker";

@Injectable()
export class DotDateFormatter extends NgbDateParserFormatter {
  parse(value: string): NgbDateStruct | null {
    const m = /^(\d{1,2})\.(\d{1,2})\.(\d{4})$/.exec(value.trim());
    return m ? { day: +m[1], month: +m[2], year: +m[3] } : null;
  }

  format(date: NgbDateStruct | null): string {
    if (!date) return "";
    return `${String(date.day).padStart(2, "0")}.${String(date.month).padStart(2, "0")}.${date.year}`;
  }
}
```

## 72: How do you use native Date objects with the datepicker?

Provide `NgbDateNativeAdapter` as the `NgbDateAdapter`. With it, the form value is a `Date`, which the adapter converts to and from `NgbDateStruct` in local time. If your data stores dates in UTC, use `NgbDateNativeUTCAdapter` instead, so a date does not shift by a day in some time zones.

```ts
providers: [{ provide: NgbDateAdapter, useClass: NgbDateNativeAdapter }];
```

```ts
startDate: Date | null = new Date(2026, 11, 27);
```

## 73: How do you show a custom layout for each typeahead result?

Pass an `ng-template` to the `resultTemplate` input. The template receives the result as `let-result` and the search term as `let-term`. Use `ngb-highlight` inside it to mark the matching text.

```html
<ng-template #resultTpl let-r="result" let-t="term">
  <strong><ngb-highlight [result]="r.name" [term]="t" /></strong>
  <small class="text-muted"> {{ r.city }}</small>
</ng-template>
<input
  class="form-control"
  [ngbTypeahead]="search"
  [resultTemplate]="resultTpl"
  [(ngModel)]="picked"
/>
```

## 74: How do you control the text in the input and in each result for typeahead?

Use two functions. `inputFormatter` turns the selected item into the text shown in the input after selection. `resultFormatter` turns each item into the text of a result row, and it is used when you do not provide a `resultTemplate`. Both take the item and return a string.

```ts
readonly toInput = (c: Country) => c.name;
readonly toRow = (c: Country) => `${c.name} (${c.code})`;
```

```html
<input
  class="form-control"
  [ngbTypeahead]="search"
  [inputFormatter]="toInput"
  [resultFormatter]="toRow"
/>
```

## 75: How do you run code when the user picks a typeahead result?

Listen to the `selectItem` output. It emits an `NgbTypeaheadSelectItemEvent` with the chosen item, so you can store the object instead of the string, or start a follow-up request.

```html
<input
  class="form-control"
  [ngbTypeahead]="search"
  (selectItem)="onPick($event.item)"
/>
```

The `editable` input decides whether the model can hold text the user typed without picking it. When `editable` is `true`, typed text can become the model value. Set it to `false` to restrict the model to items picked from the popup.

## 76: How do you debounce typeahead requests and drop stale responses?

Build the search function with RxJS operators. `debounceTime` waits for a pause in typing, `distinctUntilChanged` skips repeated text, and `switchMap` cancels the earlier request when a new term arrives. Without `switchMap`, a slow response for an old term can overwrite the newer results.

```ts
import { HttpClient } from "@angular/common/http";
import { inject } from "@angular/core";
import {
  Observable,
  catchError,
  debounceTime,
  distinctUntilChanged,
  map,
  of,
  switchMap,
} from "rxjs";

export class CitySearchComponent {
  private http = inject(HttpClient);

  search = (text$: Observable<string>) =>
    text$.pipe(
      debounceTime(250),
      distinctUntilChanged(),
      switchMap((term) =>
        term.length < 2
          ? of([])
          : this.http
              .get<string[]>("/api/cities", { params: { q: term } })
              .pipe(catchError(() => of([]))),
      ),
    );
}
```

## 77: What do showHint, focusFirst and selectOnExact change in a typeahead?

`focusFirst` (default `true`) highlights the first result as soon as the list opens, so Enter picks it. `showHint` shows the best match as faded text after the caret, which the user accepts with the Tab key. `selectOnExact` selects a result automatically when the typed text matches one item exactly. Turn them on or off to match how your users expect a search box to behave.

```html
<input
  class="form-control"
  [ngbTypeahead]="search"
  [showHint]="true"
  [focusFirst]="false"
/>
```

## 78: How do you bind a typeahead to a reactive form control?

Put `ngbTypeahead` on an input inside a `[formControl]` or `formControlName` binding. The control holds whatever the typeahead writes, so the control's type should match what your formatters return. Use `inputFormatter` when the control holds an object and the input should show a string.

```ts
import { Component } from "@angular/core";
import { FormControl, ReactiveFormsModule } from "@angular/forms";
import { NgbTypeahead } from "@ng-bootstrap/ng-bootstrap/typeahead";
import { Observable, debounceTime, distinctUntilChanged, map } from "rxjs";

interface City {
  id: number;
  name: string;
}

const CITIES: City[] = [
  { id: 1, name: "Tbilisi" },
  { id: 2, name: "Batumi" },
];

@Component({
  selector: "app-city-field",
  imports: [ReactiveFormsModule, NgbTypeahead],
  template: `
    <input
      class="form-control"
      [formControl]="city"
      [ngbTypeahead]="search"
      [inputFormatter]="show"
      [resultFormatter]="show"
    />
  `,
})
export class CityFieldComponent {
  readonly city = new FormControl<City | string | null>(null);
  readonly show = (c: City | string) => (typeof c === "string" ? c : c.name);

  readonly search = (text$: Observable<string>) =>
    text$.pipe(
      debounceTime(200),
      distinctUntilChanged(),
      map((term) =>
        CITIES.filter((c) =>
          c.name.toLowerCase().startsWith(term.toLowerCase()),
        ),
      ),
    );
}
```

## 79: How do you open a dropdown from code and react when it opens or closes?

Use a template reference to the `ngbDropdown` directive and call `open()`, `close()`, `toggle()` or `isOpen()`. Listen to the `openChange` output to be notified when the state changes, including changes made by the user. The `open` input binds the state from your component, so you can drive it with a property.

```html
<div ngbDropdown #menu="ngbDropdown" (openChange)="onOpenChange($event)">
  <button type="button" ngbDropdownToggle>Menu</button>
  <div ngbDropdownMenu>
    <button type="button" ngbDropdownItem>Profile</button>
  </div>
</div>
<button type="button" (click)="menu.open()">Open menu</button>
```

## 80: How do you keep a dropdown open while the user clicks inside it?

The `autoClose` input decides which clicks close the dropdown. It takes `true` (the default, closes on clicks inside and outside), `false` (no automatic closing from clicks or Escape, so only your code closes it), `'inside'` (closes on clicks inside the dropdown, not outside), or `'outside'` (closes on clicks outside, not inside). Use `'outside'` for a filter panel with checkboxes, so ticking a box does not close the panel.

```html
<div ngbDropdown [autoClose]="'outside'">
  <button type="button" ngbDropdownToggle>Filters</button>
  <div ngbDropdownMenu>
    <label class="dropdown-item"><input type="checkbox" /> In stock</label>
  </div>
</div>
```

## 81: How do you pass data into a popover template?

Use `popoverContext` with an `ng-template`. The template receives the object as its implicit context, so `let-data` reads the value. The `popoverContext` input is the default context, and you can pass a different context when you call `open(context)` on the popover reference.

```html
<ng-template #info let-user>
  <strong>{{ user.name }}</strong><br />
  <small>{{ user.email }}</small>
</ng-template>
<span [ngbPopover]="info" [popoverContext]="{ $implicit: user }"
  >{{ user.name }}</span
>
```

## 82: How do you control the delay before a tooltip opens or closes?

Set `openDelay` and `closeDelay` on the `ngbTooltip` directive. Both take milliseconds. A short open delay stops tooltips from flashing when the pointer moves quickly across a toolbar, and a small close delay lets the user move onto the tooltip content.

```html
<button type="button" ngbTooltip="Undo" [openDelay]="300" [closeDelay]="100">
  Undo
</button>
```

## 83: How do you make a popover open on click and close on an outside click?

The popover's default trigger is already `'click'`, but setting `triggers="click"` makes the choice explicit in the markup. Keep `autoClose` at its default, so a click outside the popover closes it. Use `autoClose` with `'inside'` or `'outside'` if you need only one kind of close. Tooltips default to `'hover focus'` instead, so set `triggers` on a tooltip if you want click behavior.

```html
<button
  type="button"
  class="btn btn-outline-secondary"
  ngbPopover="Details appear here."
  triggers="click"
  autoClose="outside"
  placement="bottom"
>
  Details
</button>
```

## 84: How do you pass context to a tooltip's template?

Use `tooltipContext` with an `ng-template`, the same way as `popoverContext`. The tooltip gives the context to the template, so the template can read fields without a separate service. Use the template form when the tooltip needs more than a line of text.

```html
<ng-template #tip let-stock="stock">
  {{ stock.count }} left in {{ stock.warehouse }}
</ng-template>
<span [ngbTooltip]="tip" [tooltipContext]="{ stock: item.stock }">
  {{ item.sku }}
</span>
```

## 85: How do you highlight the menu item for the section the user is reading?

Use the scrollspy directives. Put `ngbScrollSpy` on the scrolling container, `ngbScrollSpyMenu` on the list of links, `ngbScrollSpyItem` on each link with a `fragment`, and `ngbScrollSpyFragment` on each section. The directive uses an `IntersectionObserver` to mark the section in view as active.

```html
<nav ngbScrollSpyMenu>
  <a ngbScrollSpyItem fragment="intro">Intro</a>
  <a ngbScrollSpyItem fragment="setup">Setup</a>
</nav>
<main ngbScrollSpy>
  <section ngbScrollSpyFragment="intro">...</section>
  <section ngbScrollSpyFragment="setup">...</section>
</main>
```

Set `threshold` and `rootMargin` on `ngbScrollSpy` if the default visibility rule makes the wrong section active.

## 86: How do you customize the header of a toast?

Use the `header` input for plain text, or add an `ng-template` with `ngbToastHeader` for a custom header. The `contentHeaderTpl` query on the toast uses the header template you provide. The header template replaces the default title line and keeps the close button.

```html
<ngb-toast>
  <ng-template ngbToastHeader>
    <img src="/assets/logo.png" width="16" class="me-2" alt="" />
    <strong class="me-auto">Build finished</strong>
    <small>just now</small>
  </ng-template>
  Your deploy is live.
</ngb-toast>
```

## 87: How do you draw your own page buttons in ngb-pagination?

Put `ng-template` directives with the pagination template names inside the `ngb-pagination` element. Use `ngbPaginationPrevious` and `ngbPaginationNext` to replace the arrow labels, and `ngbPaginationNumber`, `ngbPaginationEllipsis`, `ngbPaginationFirst`, `ngbPaginationLast` and `ngbPaginationPages` for the other parts of the bar. Only the names are listed here, so check the typings and the demo for the context each template receives.

```html
<ngb-pagination [collectionSize]="total" [(page)]="page">
  <ng-template ngbPaginationPrevious>Back</ng-template>
  <ng-template ngbPaginationNext>Forward</ng-template>
</ngb-pagination>
```

## 88: How do you show the first and last page buttons in pagination?

Set `boundaryLinks` to `true` to show the first and last page buttons. The `directionLinks` input controls the previous and next buttons. `directionLinks` defaults to `true` and `boundaryLinks` defaults to `false`, so the previous and next buttons show by default. These two inputs control the shape of the bar without changing the templates.

```html
<ngb-pagination
  [collectionSize]="total"
  [(page)]="page"
  [boundaryLinks]="true"
  [directionLinks]="false"
/>
```

## 89: How do you close an offcanvas panel from a button inside it?

Inject `NgbActiveOffcanvas` in the panel component. It has `close(result)` to resolve the offcanvas result promise and `dismiss(reason)` to reject it. The `NgbOffcanvas.open()` call returns an `NgbOffcanvasRef`. Its `result` promise resolves with the value passed to `close()`, and rejects with the value passed to `dismiss()`.

```ts
import { Component, inject } from "@angular/core";
import { NgbActiveOffcanvas } from "@ng-bootstrap/ng-bootstrap/offcanvas";

@Component({
  selector: "app-filters-panel",
  template: `
    <div class="offcanvas-header">
      <h5>Filters</h5>
      <button
        type="button"
        class="btn-close"
        (click)="active.dismiss()"
      ></button>
    </div>
    <button
      type="button"
      class="btn btn-primary"
      (click)="active.close('apply')"
    >
      Apply
    </button>
  `,
})
export class FiltersPanelComponent {
  readonly active = inject(NgbActiveOffcanvas);
}
```

## 90: How do you control a carousel from code?

Get a reference to the `ngb-carousel` with a template variable or `viewChild`, then call `select(id)`, `next()` or `prev()`. Bind `[activeId]` to a string property if you want the current slide to live in your component. The `interval` input sets the automatic timer, and `pauseOnHover` and `pauseOnFocus` stop it while the user is interacting.

```ts
import { Component } from "@angular/core";
import { NgbCarousel } from "@ng-bootstrap/ng-bootstrap/carousel";

@Component({
  selector: "app-hero",
  template: `
    <ngb-carousel #carousel [interval]="5000" [pauseOnHover]="true">
      <ng-template ngbSlide id="a"><img src="/a.jpg" alt="A" /></ng-template>
      <ng-template ngbSlide id="b"><img src="/b.jpg" alt="B" /></ng-template>
    </ngb-carousel>
    <button type="button" (click)="carousel.select('b')">Show B</button>
  `,
  imports: [NgbCarousel],
})
export class HeroComponent {}
```

## 91: How do you bind a timepicker to a Date instead of an NgbTimeStruct?

Provide a class that extends `NgbTimeAdapter<T>` and implement `fromModel` and `toModel`. The adapter converts your value to and from the `NgbTimeStruct` the timepicker uses internally. Provide it at the component or route level, the same way as the date adapter.

```ts
import { Injectable } from "@angular/core";
import {
  NgbTimeAdapter,
  NgbTimeStruct,
} from "@ng-bootstrap/ng-bootstrap/timepicker";

@Injectable()
export class HhmmTimeAdapter extends NgbTimeAdapter<string> {
  fromModel(value: string | null): NgbTimeStruct | null {
    if (!value) return null;
    const [hour, minute] = value.split(":").map(Number);
    return { hour, minute, second: 0 };
  }

  toModel(time: NgbTimeStruct | null): string | null {
    if (!time) return null;
    return `${String(time.hour).padStart(2, "0")}:${String(time.minute).padStart(2, "0")}`;
  }
}
```

## 92: How do you replace the star icon in ngb-rating?

Pass an `ng-template` to the `starTemplate` input. The template context has `fill`, a number from 0 to 100 for the star's fill percentage, so you can render a custom glyph or image. Keep the template simple, because the rating renders one copy for each star.

```html
<ng-template #heart let-fill="fill">
  <span [class.text-danger]="fill === 100">{{ fill === 100 ? '♥' : '♡' }}</span>
</ng-template>
<ngb-rating [(rate)]="likes" [starTemplate]="heart" />
```

## 93: How do you show several progress segments in one bar?

Use `ngb-progressbar-stacked` as the wrapper and put one `ngb-progressbar` inside it for each segment. Each segment has its own `value`, `type` and `striped` setting. The wrapper puts the segments into one track.

```html
<ngb-progressbar-stacked>
  <ngb-progressbar type="success" [value]="40" [showValue]="true" />
  <ngb-progressbar type="warning" [value]="25" />
  <ngb-progressbar type="danger" [value]="10" />
</ngb-progressbar-stacked>
```

## 94: How do you collapse content sideways instead of up and down?

Set `horizontal` to `true` on `ngbCollapse`. The element then animates its width instead of its height, which suits a side panel or a sidebar that folds away.

```html
<div class="d-flex">
  <aside [ngbCollapse]="sidebarHidden" [horizontal]="true" class="bg-light">
    <nav class="p-3">Menu</nav>
  </aside>
</div>
```

## 95: How do you set default tooltip behavior for the whole app?

Write to `NgbTooltipConfig` in your app's startup code. The config service has the same properties as the tooltip inputs, including `placement`, `triggers`, `container`, `openDelay`, `closeDelay`, `tooltipClass` and `autoClose`. Each tooltip reads the config value unless its own input is set.

```ts
import { inject, provideAppInitializer } from "@angular/core";
import { NgbTooltipConfig } from "@ng-bootstrap/ng-bootstrap/tooltip";

export const appConfig = {
  providers: [
    provideAppInitializer(() => {
      const config = inject(NgbTooltipConfig);
      config.placement = "top";
      config.container = "body";
      config.openDelay = 200;
    }),
  ],
};
```

## 96: How do you add your own CSS classes to a modal?

Use `windowClass` for the outer `modal` element, `modalDialogClass` for the `modal-dialog` element, and `backdropClass` for the backdrop. These are useful for themes or for targeting a modal in end-to-end tests.

```ts
this.modal.open(ReportComponent, {
  windowClass: "report-modal",
  modalDialogClass: "report-dialog",
  backdropClass: "report-backdrop",
});
```

```scss
.report-modal .modal-content {
  border-radius: 0.5rem;
}
```

## 97: How do you turn off animations in unit tests?

Set `NgbConfig.animation` to `false` in the test setup, before the component under test is created. Every widget reads that global value unless its own `animation` input is set. Without this, tests wait on CSS transitions and can time out or see the element still in the DOM.

```ts
import { TestBed } from "@angular/core/testing";
import { NgbConfig } from "@ng-bootstrap/ng-bootstrap/config";

beforeEach(() => {
  TestBed.inject(NgbConfig).animation = false;
});
```

## 98: How do you unit test a component that opens an NgbModal?

Provide a spy in place of `NgbModal`, and check the call and the returned promise. This tests your logic without rendering the modal. Use a real modal only in end-to-end tests.

```ts
import { TestBed } from "@angular/core/testing";
import { NgbModal, NgbModalRef } from "@ng-bootstrap/ng-bootstrap/modal";

const modalRef = { result: Promise.resolve(true) } as unknown as NgbModalRef;
const modalSpy = { open: vi.fn().mockReturnValue(modalRef) };

TestBed.configureTestingModule({
  providers: [{ provide: NgbModal, useValue: modalSpy }],
});
```

Then assert that `modalSpy.open` was called with the component and the options you expect. Use `vi.fn()` or `jasmine.createSpy()` depending on your test runner.

## 99: How do you change where a popover or tooltip is placed with Popper options?

Pass a function to `popperOptions`. It receives the current Popper options and returns the options you want, so you can change offsets, flip behavior or the fallback placement. Use it for fine-tuning; the `placement` input covers the common cases.

```ts
readonly tooltipOptions = (options: Partial<Options>) => ({
  ...options,
  modifiers: [...(options.modifiers ?? []), { name: 'offset', options: { offset: [0, 12] } }],
});
```

```html
<button type="button" ngbTooltip="More space" [popperOptions]="tooltipOptions">
  Hover
</button>
```

Import the `Options` type with `import type { Options } from '@popperjs/core';`, which is the peer dependency NG Bootstrap uses for positioning.

## 100: How does ng-bootstrap manage focus when a modal opens and closes?

When the modal window opens, it looks for an element with the `ngbAutofocus` attribute inside the dialog and focuses it. If there is none, it focuses the first focusable element in the dialog, and if that is missing too, the dialog itself. When the modal closes, the code restores focus to the element that had it before the modal opened. Check the result with a keyboard in your own tests, because the target depends on your markup.

```html
<ng-template #form let-modal>
  <div class="modal-body">
    <input class="form-control" ngbAutofocus placeholder="Name" />
  </div>
</ng-template>
```

# Advanced Questions (101-150)

## 101: How does NG Bootstrap position tooltips, popovers and dropdowns?

Tooltips, popovers, dropdowns and the typeahead popup all use Popper, which is listed as a peer dependency. Each widget computes its preferred placement from the `placement` input, which can be an array of placements tried in order. Popper checks the viewport, flips to the next option when the first one does not fit, and keeps the floating element next to its anchor when the page scrolls. You can change Popper's behavior for one widget with `popperOptions`, a function that receives the default options and returns the options to use.

## 102: Why might a popover end up in the wrong place after the page scrolls?

Popper listens for scroll and resize events and recalculates the position while the popup is open, so a popup normally follows its anchor. Problems appear when the anchor sits inside a transformed parent, because a CSS `transform` creates a new containing block and changes how absolute positions are measured. Check the ancestors of the anchor for `transform` or `position` rules when a popup lands in the wrong place. Use `positionTarget` if the popup should attach to a different element than the one the directive sits on.

## 103: How does the modal stack handle several modals open at the same time?

`NgbModal` keeps a stack of open modals. Each one gets its own window and backdrop, and the newest modal sits on top. The service emits the stack through `activeInstances`, and `hasOpenModals()` returns `true` while the stack is not empty. Dismissing one modal rejects only that modal's result promise. Plan for nested flows by opening the second modal from the first one's `result` or `closed` promise, not while the first is still animating.

## 104: How does the modal stop the page behind it from scrolling?

The package has an internal `ScrollBar` helper, injected with Angular's `DOCUMENT` token, that the modal uses to hide the page scrollbar while a dialog is open. The helper is part of the package's utilities and is not exported as public API, so you do not call it yourself. Your app gets this behavior by opening modals with `NgbModal` and not with a hand-made overlay.

## 105: Why does NG Bootstrap not depend on Angular CDK for overlays or focus trapping?

The package lists only three runtime needs: Angular itself, Bootstrap's CSS, and Popper for positioning. Its own utilities include a focus trap, live region helpers and a scrollbar helper, so the modal and the toast do not need `@angular/cdk`. The trade-off is that you get Bootstrap's markup and classes, not Material's overlay system. Choose the CDK when you need overlays with custom styling engines or when your app already uses it heavily, and choose NG Bootstrap when the design system is Bootstrap.

## 106: How does NG Bootstrap announce changes to screen reader users?

Toasts are live regions. The `NgbToast` constructor takes an `aria-live` attribute, and its default is `'polite'`, so screen readers announce new content after the user finishes their current action. Set the attribute to `'assertive'` only for errors that must interrupt the user. The `NgbToastOptions` interface and `NgbToastConfig` both expose the `ariaLive` value, so you can set a default for the app. Other widgets, such as the modal window, use `role`, `aria-labelledby` and `aria-describedby` inputs instead.

## 107: Which ARIA attributes can you set on a modal?

The modal window takes `role` with the values `'dialog'` or `'alertdialog'`, which fits a confirmation that needs an answer. Pass `ariaLabelledBy` with the id of the heading and `ariaDescribedBy` with the id of the main text, so a screen reader reads the title and the message when the dialog opens.

```ts
this.modal.open(DeleteConfirmComponent, {
  role: "alertdialog",
  ariaLabelledBy: "delete-title",
  ariaDescribedBy: "delete-body",
});
```

```html
<h4 id="delete-title" class="modal-title">Delete project?</h4>
<p id="delete-body">This cannot be undone.</p>
```

## 108: How do you make an accordion accessible?

The accordion directives add the ARIA roles and state for you. The header gets `role="heading"`, the toggle button gets `aria-controls` and `aria-expanded`, and the collapse region is linked to its button. Keep each header a real `<h2>` or `<h3>` element around the button, so the heading structure stays correct for screen reader users. Use the item `disabled` input for locked panels, which blocks the toggle, instead of hiding the header.

## 109: How do you move from NgModule imports to standalone imports for NG Bootstrap?

Replace each module import with the standalone classes you use. The NgModule wrappers only group declarations, and `NgbModal` is a service you inject, not something the template imports. Your template only needs the directives it uses. For a component that uses a dropdown and a tab set, import `NgbDropdown`, `NgbDropdownToggle`, `NgbDropdownMenu`, `NgbDropdownItem`, `NgbNav`, `NgbNavItem`, `NgbNavLink` and `NgbNavOutlet` in the `imports` array. Migrate one component at a time and run your tests after each change.

```ts
import {
  NgbDropdown,
  NgbDropdownToggle,
  NgbDropdownMenu,
  NgbDropdownItem,
} from "@ng-bootstrap/ng-bootstrap/dropdown";

@Component({
  selector: "app-menu",
  imports: [NgbDropdown, NgbDropdownToggle, NgbDropdownMenu, NgbDropdownItem],
  template: `...`,
})
export class MenuComponent {}
```

## 110: When does the dropdown use static display instead of dynamic display?

The `display` input accepts `'dynamic'` or `'static'`. In dynamic mode, Popper positions the menu. In static mode, the menu is part of the normal Bootstrap navbar layout and Popper is not used to place it. The directive chooses `'static'` by default when it sits inside an element with the `navbar` class, and `'dynamic'` everywhere else. Set `display` yourself only if a dropdown inside a navbar must use dynamic positioning, for example to escape a narrow container.

## 111: What changed for accordions in version 21.0.0?

The 21.0.0 release changed the change detection strategy of the accordion from `Eager` to `OnPush`. Accordion items now update only when their inputs change or when an event happens inside them, which makes large accordions cheaper to render. The change is listed as breaking, so review any code that mutates an item's state object in place and expects the view to update without a new reference or an event. Replace in-place mutations with new values, or call `markForCheck()` from the component that owns the state.

## 112: What did the dropdown change for zoneless apps in 21.0.0?

The 21.0.0 release notes list one bug fix for the dropdown: the `open` method did not work as expected in zoneless applications. If you worked around it in an earlier version, for example by forcing change detection after calling `open()`, test whether the workaround is still needed after you upgrade. Test the open and close paths in a zoneless build.

## 113: How do you upgrade NG Bootstrap from version 20 to version 21?

Upgrade Angular first, because NG Bootstrap 21.0.0 requires `@angular/*` version 22 and `@angular/localize` at the same major. Then install `@ng-bootstrap/ng-bootstrap@21` and check the peer dependency warnings from the package manager. Review the breaking change for the accordion and the dropdown fix, and run your component tests, since OnPush can hide missed change detection. Bootstrap CSS is not a package dependency, so keep your Bootstrap version aligned with the table in the README.

## 114: How do you read the NG Bootstrap compatibility table?

Each row maps an NG Bootstrap major version to a supported Angular range, a tested Bootstrap CSS version and a Popper version. For example, the 21.x line requires Angular `^22.0.0`, was tested with Bootstrap CSS 5.3.8, and uses Popper `^2.11.8`. The table is documentation, not a lock file, so the package manager does not enforce Bootstrap. Pin the Bootstrap version in your own `package.json` and test a Bootstrap upgrade before you ship it.

## 115: How do you theme the widgets with Bootstrap's Sass variables?

Set your variables before you import Bootstrap's Sass. The NG Bootstrap widgets read the same Bootstrap classes, so colors, radii and spacing change for the whole app. Import Bootstrap's source in your global stylesheet after your overrides.

```scss
// src/styles.scss
$primary: #0d6efd;
$border-radius: 0.5rem;

@import "bootstrap/scss/bootstrap";
```

Do not edit Bootstrap's files in `node_modules`. Bootstrap's own documentation recommends overriding variables before the import.

## 116: How do you change a widget's look without using ::ng-deep?

Target the Bootstrap classes that the widget renders, from a global stylesheet, or use the `windowClass`, `popoverClass`, `tooltipClass` and `dropdownClass` inputs to add your own class to the element. Those inputs give you a hook that is stable across template changes, and a global rule that targets the class is easier to review than an encapsulated override. Where Bootstrap exposes a value as a CSS custom property, you can set it in the same rule.

```ts
this.modal.open(ReportComponent, { windowClass: "report-window" });
```

```scss
.report-window .modal-content {
  border-radius: 0.5rem;
}
```

## 117: Does NG Bootstrap work with Bootstrap's color modes and dark mode?

The widgets render Bootstrap classes and do not hard-code colors, so Bootstrap 5.3 color modes apply to them. Set `data-bs-theme="dark"` on the `<html>` element, or on a container, and check each widget you use, because some elements depend on your own CSS. Test the datepicker and the typeahead popup in dark mode, since they are the most custom-styled parts of the package.

## 118: How do the animation inputs and NgbConfig.animation work together?

Each widget reads its own `animation` input first. If you did not set it, the widget reads its config service, and then the global `NgbConfig.animation` value, which defaults to `true`. Animations work through CSS classes such as Bootstrap's `fade` and `show`, and ng-bootstrap runs a transition helper that waits for the CSS transition to end before it removes an element or emits `hidden`. Turn animations off for tests and for users who prefer reduced motion.

```ts
import { inject, provideAppInitializer } from "@angular/core";
import { NgbConfig } from "@ng-bootstrap/ng-bootstrap/config";

provideAppInitializer(() => {
  inject(NgbConfig).animation = !window.matchMedia(
    "(prefers-reduced-motion: reduce)",
  ).matches;
});
```

## 119: How does ngbCollapse animate height changes?

The collapse directive uses the package's `ngbCollapsingTransition` helper, which runs a CSS height transition and clears the inline style when it finishes. The `horizontal` input animates width instead. Set the `animation` input to `false` on the directive when the region must change instantly.

## 120: How do you lazy load NG Bootstrap widgets in an Angular app?

NG Bootstrap entry points are separate files, so the build can split them with the routes that use them. Put the widget imports in the component file of a lazy route, and the widget code moves into that route's chunk. For example, an admin area with a datepicker and a typeahead loads those widgets only when the admin route is opened. Check the bundle with your build's stats report, because a widget imported from the root entry point pulls in more code than one imported from its own sub-path.

## 121: Why does importing from the widget sub-path matter for bundle size?

The package's `exports` map gives each widget its own file. Importing `@ng-bootstrap/ng-bootstrap/modal` brings the modal code, and it does not bring the datepicker or the typeahead. The root entry point re-exports everything, so a bundler that cannot remove unused re-exports may include more code. Use sub-path imports in every file, and let the build's tree shaking remove what is left.

## 122: How do you bind ngbDatepicker to a signal?

The datepicker uses `ControlValueAccessor` through `ngModel` and reactive forms, so a signal is connected through the model input and an output. Read the signal in the template and write the picked date back with `ngModelChange`. The model value is still an `NgbDateStruct`, so the signal holds that type.

```ts
import { Component, signal } from "@angular/core";
import { FormsModule } from "@angular/forms";
import {
  NgbDateStruct,
  NgbInputDatepicker,
} from "@ng-bootstrap/ng-bootstrap/datepicker";

@Component({
  selector: "app-start-date",
  imports: [FormsModule, NgbInputDatepicker],
  template: `
    <input
      class="form-control"
      ngbDatepicker
      [ngModel]="startDate()"
      (ngModelChange)="startDate.set($event)"
    />
  `,
})
export class StartDateComponent {
  readonly startDate = signal<NgbDateStruct | null>(null);
}
```

## 123: How do you test typeahead results that use debounceTime?

Use `fakeAsync` and `tick`, or a virtual scheduler, so the debounce delay does not slow the test down. Type into the input, advance the clock past the debounce, and then check the popup results after `fixture.detectChanges()`. Mock the search service so that the test controls the result and does not depend on the network.

```ts
it("shows matches after the debounce", fakeAsync(() => {
  const input: HTMLInputElement = fixture.nativeElement.querySelector("input");
  input.value = "Ti";
  input.dispatchEvent(new Event("input"));
  tick(200);
  fixture.detectChanges();
  expect(document.querySelectorAll(".dropdown-item").length).toBe(1);
}));
```

## 124: How does the datepicker handle keyboard navigation?

The datepicker uses an internal `NgbDatepickerKeyboardService` to move focus between days with the arrow keys. Because the keyboard path depends on the day cell markup, a custom `dayTemplate` can break it. Keep the day content inside the cell that the component renders, and test Tab and arrow keys after you change the template.

## 125: How do you avoid leaking subscriptions when you use modal refs?

The `closed`, `dismissed`, `hidden` and `shown` observables on `NgbModalRef` are the way to react to a modal's lifecycle. Subscribe with `takeUntilDestroyed()` in a component, so the subscription ends when the component is destroyed. Do not keep a modal reference in a long-lived service without clearing it, because the reference holds the component instance.

```ts
import { Component, DestroyRef, inject } from "@angular/core";
import { takeUntilDestroyed } from "@angular/core/rxjs-interop";
import { NgbModal } from "@ng-bootstrap/ng-bootstrap/modal";

export class ReportButtonComponent {
  private modal = inject(NgbModal);
  private destroyRef = inject(DestroyRef);
  lastReport: unknown;

  open(): void {
    const ref = this.modal.open(ReportComponent);
    ref.closed.pipe(takeUntilDestroyed(this.destroyRef)).subscribe((value) => {
      this.lastReport = value;
    });
  }
}
```

## 126: When would you pick NG Bootstrap over Angular Material or the Angular CDK for popups and dialogs?

Pick NG Bootstrap when your design system is Bootstrap 5 and your team already writes Bootstrap markup. The widgets reuse Bootstrap's classes, so they match the rest of the site without a second theme. Angular Material and the CDK give you lower-level overlay and focus tools and their own visual system, which suits apps that do not use Bootstrap. Mixing both in one app is possible, but the two sets of styles and focus handling will then need careful checks.

## 127: How does NG Bootstrap compare with ngx-bootstrap?

Both libraries are Angular-native ports of Bootstrap widgets, and both avoid jQuery. NG Bootstrap depends only on Angular, Bootstrap CSS and Popper, and it uses standalone imports and per-widget entry points. ngx-bootstrap is a different project from a different maintainer with its own package name, release line and API, so code written for one does not port to the other by changing imports. Compare the two on the Angular version each one supports, the APIs you need, and the maintenance activity before you choose.

## 128: What does NG Bootstrap give you for tables?

NG Bootstrap does not ship a table or data grid component. It gives you the Bootstrap `table` classes through your own markup, plus the pieces around a table, such as `ngb-pagination` for paging and the `ngbTypeahead` input or the datepicker for filters. Build sorting and filtering in your component, and keep the data in a signal or a service so the table and the controls read the same state.

```html
<table class="table table-striped">
  <thead>
    <tr>
      <th scope="col" (click)="sort('name')">Name</th>
    </tr>
  </thead>
  <tbody>
    @for (row of pageRows(); track row.id) {
    <tr>
      <td>{{ row.name }}</td>
    </tr>
    }
  </tbody>
</table>
<ngb-pagination
  [collectionSize]="rows().length"
  [(page)]="page"
  [pageSize]="pageSize"
/>
```

## 129: How does ngbScrollSpy decide which section is active?

The scrollspy uses the browser's `IntersectionObserver` to watch each `ngbScrollSpyFragment`. When a section crosses the observed area, the directive marks the matching `ngbScrollSpyItem` as active and emits `activeChange`. The `threshold` input sets how much of a section must be visible, and `rootMargin` shrinks or grows the observed area, which decides which section counts as the current one. Tune both values with real content, because a tall section and a short one need different thresholds.

## 130: How do you use scrollspy in a panel that scrolls by itself, not the page?

Put the `ngbScrollSpy` directive on the scrolling element, not on the page body, so the observer uses that element as its root. Keep the fragments inside the same element. Set `rootMargin` if the top of the panel covers part of the first section, so the first link activates at the right time.

```html
<nav ngbScrollSpyMenu>
  <a ngbScrollSpyItem fragment="one">One</a>
  <a ngbScrollSpyItem fragment="two">Two</a>
</nav>
<div
  class="overflow-auto"
  style="height: 60vh"
  ngbScrollSpy
  rootMargin="-20px 0px -60% 0px"
>
  <section ngbScrollSpyFragment="one">...</section>
  <section ngbScrollSpyFragment="two">...</section>
</div>
```

## 131: What should you check before you render NG Bootstrap popups on the server?

Popups measure the DOM with Popper and read `document`, so they must run in the browser. Server rendering is safe for the static markup of a tooltip or a dropdown, but opening a modal, a toast or an offcanvas from code in a constructor or `ngOnInit` can fail on the server. Open these widgets from a user action, or after the view is rendered with `afterNextRender`, and check your server build for `document is not defined` errors.

## 132: How do you open a modal only after the page has rendered on the client?

Use `afterNextRender` from `@angular/core` in a component, and open the modal inside its callback. The callback runs once the DOM exists in the browser and not during server rendering. Use it for a welcome dialog or a cookie banner that should show after the first paint.

```ts
import { Component, afterNextRender, inject } from "@angular/core";
import { NgbModal } from "@ng-bootstrap/ng-bootstrap/modal";

@Component({ selector: "app-home", template: `<h1>Home</h1>` })
export class HomeComponent {
  private modal = inject(NgbModal);

  constructor() {
    afterNextRender(() => {
      this.modal.open(WelcomeComponent);
    });
  }
}
```

## 133: What happens if Bootstrap's CSS is missing from the app?

The widgets still render their markup, but the layout, the hidden state of the modal and the offcanvas, and the positioning of the dropdown menu depend on Bootstrap's classes. A modal without its CSS can appear inline in the page instead of over it, and a dropdown menu shows open all the time. Check the styles in the built app first when a widget looks broken, because the component code is usually fine.

## 134: How do you keep many tooltips in a large list fast?

Each `ngbTooltip` directive creates its own popup logic, so a list of thousands of rows with a tooltip on each one adds a lot of work. Use one shared tooltip that moves between rows, or show the full text in a details panel. If you keep per-row tooltips, render only the visible rows with a virtual scroller and keep the tooltip text in a template, so the directive does not need a new string for each row.

## 135: A popover appears in the wrong place. What do you check?

Work through the common causes in order. First, check whether an ancestor has `overflow: hidden` or a CSS `transform`, which clip or move the popup. Second, try `container="body"` to take the popup out of that ancestor. Third, check the `placement` value, and use an array such as `['top', 'bottom']` so Popper has a fallback. Last, use `popperOptions` to add an offset or to change the flip behavior, and test the result in a narrow viewport.

## 136: How do you anchor a popover to a different element than the one that triggers it?

Use the `positionTarget` input. It takes a CSS selector string or an `HTMLElement`, and the popover is positioned against that element. The trigger can still be the element the directive sits on, so a text link can open a popover that attaches to the whole card around it.

```html
<div class="card" #card>
  <a href="#" [ngbPopover]="details" [positionTarget]="card" triggers="click"
    >More</a
  >
</div>
<ng-template #details>Shipping details for this order.</ng-template>
```

## 137: How do you change the element a modal is appended to?

Set the `container` option to a selector string or an `HTMLElement`. The default is the `body`, which keeps the modal above the page layout. Change it only when the modal must live inside a specific element, such as a shadow root or an iframe.

```ts
this.modal.open(PreviewComponent, {
  container: document.getElementById("preview-host")!,
});
```

## 138: How do you build a confirm dialog service that returns a Promise?

Wrap `NgbModal.open()` in a service method that returns `Promise<boolean>`. Resolve `true` when the dialog closes with a value, and resolve `false` when the user dismisses it. Keep the dialog component small and close it with `NgbActiveModal`.

```ts
import { Injectable, inject } from "@angular/core";
import { NgbModal } from "@ng-bootstrap/ng-bootstrap/modal";
import { ConfirmDialogComponent } from "./confirm-dialog.component";

@Injectable({ providedIn: "root" })
export class ConfirmService {
  private modal = inject(NgbModal);

  confirm(message: string): Promise<boolean> {
    const ref = this.modal.open(ConfirmDialogComponent, { centered: true });
    ref.componentInstance.message = message;
    return ref.result.then(
      () => true,
      () => false,
    );
  }
}
```

## 139: How do you build a server-side paginated table with ngb-pagination?

Keep `page` and `pageSize` in your component, and load one page of data when `pageChange` fires. Set `collectionSize` to the total row count that the server returns, not to the length of the current page. Pagination only renders the controls; the data request is yours.

```ts
import { Component, inject, signal } from "@angular/core";
import { NgbPagination } from "@ng-bootstrap/ng-bootstrap/pagination";

@Component({
  selector: "app-orders-table",
  imports: [NgbPagination],
  template: `
    <ngb-pagination
      [collectionSize]="total()"
      [pageSize]="pageSize"
      [page]="page()"
      (pageChange)="load($event)"
    />
  `,
})
export class OrdersTableComponent {
  readonly pageSize = 20;
  readonly page = signal(1);
  readonly total = signal(0);
  load(page: number): void {
    this.page.set(page);
    // call your API here and set total from the response
  }
}
```

## 140: How do you build a wizard with tabs where later steps stay locked?

Use `ngbNav` and set the `disabled` input on each `ngbNavItem` that is not ready. Bind `[(activeId)]` to the current step, and move the id forward only after the step's form is valid. Disabled items cannot be selected by the user, so the wizard order stays in your control.

```html
<ul ngbNav #nav="ngbNav" [(activeId)]="step" class="nav-pills">
  <li [ngbNavItem]="1">
    <a ngbNavLink>Details</a><ng-template ngbNavContent>...</ng-template>
  </li>
  <li [ngbNavItem]="2" [disabled]="!detailsValid">
    <a ngbNavLink>Payment</a><ng-template ngbNavContent>...</ng-template>
  </li>
</ul>
<div [ngbNavOutlet]="nav" class="mt-3"></div>
```

## 141: How do you build a toast service that stacks messages?

Keep an array of messages in a service, and render each message with an `ngb-toast` inside a `@for` loop. Remove the message from the array in the `hidden` handler, so the list stays in sync with the toasts on screen. For errors, set `aria-live` to `assertive` on that toast, because the default `polite` waits for the user to pause.

```html
<div class="toast-container position-fixed bottom-0 end-0 p-3">
  @for (t of toasts.list(); track t.id) {
  <ngb-toast
    [header]="t.title"
    [autohide]="t.kind !== 'error'"
    [delay]="5000"
    [attr.aria-live]="t.kind === 'error' ? 'assertive' : null"
    (hidden)="toasts.remove(t.id)"
  >
    {{ t.body }}
  </ngb-toast>
  }
</div>
```

## 142: How do you build an FAQ accordion where answers load only when opened?

Put the answer inside the `ngbAccordionBody` template, and set `destroyOnHide` on each `ngbAccordionItem` so the content is removed when the panel closes. Load the answer data when the panel opens, with the item's `shown` output on the accordion. Keep the question text in the header, so the list is readable without opening every panel.

```html
<div ngbAccordion>
  @for (faq of faqs; track faq.id) {
  <div [ngbAccordionItem]="faq.id" [destroyOnHide]="true">
    <h2 ngbAccordionHeader>
      <button type="button" ngbAccordionButton>{{ faq.question }}</button>
    </h2>
    <div ngbAccordionCollapse>
      <div ngbAccordionBody><ng-template>{{ faq.answer }}</ng-template></div>
    </div>
  </div>
  }
</div>
```

## 143: How do you build a date range picker with two datepickers?

Use two `input[ngbDatepicker]` fields and bind each one's limits to the other's value. The start field sets `maxDate` to the end date, and the end field sets `minDate` to the start date, so the user cannot pick an impossible range. Keep both models as `NgbDateStruct` values, and compare them with a small helper before you send the request.

```html
<input class="form-control" ngbDatepicker [(ngModel)]="from" [maxDate]="to" />
<input class="form-control" ngbDatepicker [(ngModel)]="to" [minDate]="from" />
```

## 144: How do you build a mobile menu with an offcanvas panel and a Bootstrap navbar?

Keep the Bootstrap navbar for wide screens and open an offcanvas panel for the menu on small screens. Use the `start` position, so the panel slides in from the left edge. Open it from the navbar toggler button, and dismiss it from the close button inside the panel.

```ts
openMenu(): void {
  this.offcanvas.open(MenuPanelComponent, { position: 'start', ariaLabelledBy: 'menu-title' });
}
```

```html
<button
  type="button"
  class="navbar-toggler d-lg-none"
  (click)="openMenu()"
  aria-label="Open menu"
>
  <span class="navbar-toggler-icon"></span>
</button>
```

## 145: How do you show upload progress and an error in one card?

Bind `ngb-progressbar` to the upload percentage, and show an `ngb-alert` with `type="danger"` and `dismissible` when the upload fails. Keep the error in component state, so the alert shows until the user closes it or starts a new upload. Pair the progress bar with an `aria-label` so screen readers can name it.

```html
<ngb-progressbar
  [value]="progress()"
  [striped]="true"
  [animated]="uploading()"
  [ariaLabel]="'Upload progress'"
/>
@if (error()) {
<ngb-alert type="danger" [dismissible]="true" (closed)="error.set(null)"
  >{{ error() }}</ngb-alert
>
}
```

## 146: What should you check for XSS when user text appears in popups, toasts or typeahead results?

Pass user text through Angular interpolation or a property binding, which Angular escapes. Do not pass user HTML to a template string or to `[innerHTML]` without sanitizing it first. The same rule applies to `popoverTitle`, `header` on a toast and the formatter functions, because they all render text in the page. If a result needs bold text, use `ngb-highlight` with the term, which builds the markup from the parts instead of from a raw HTML string.

## 147: How do you keep a typeahead fast when the source list is large?

Limit the number of results your search returns, for example with `slice(0, 20)` after filtering, so the popup renders a short list. Keep `debounceTime` in place and use `distinctUntilChanged` so the same term is not searched twice. Make `resultFormatter` and any `resultTemplate` cheap, because they run for every visible row on each change.

```ts
search = (text$: Observable<string>) =>
  text$.pipe(
    debounceTime(150),
    distinctUntilChanged(),
    map((term) =>
      this.countries
        .filter((c) => c.name.toLowerCase().includes(term.toLowerCase()))
        .slice(0, 20),
    ),
  );
```

## 148: Why can a datepicker with heavy callbacks feel slow?

The datepicker calls `markDisabled` and any `dayTemplate` function for every visible day, and it calls them again when the user moves to another month. Those callbacks run inside change detection, so an expensive lookup in each call multiplies the cost. Precompute the disabled dates or the holiday set once in a `Set` of date strings, and make the callback a constant-time check.

```ts
private readonly blocked = new Set(['2026-12-25', '2027-01-01']);

readonly isBlocked = (date: NgbDateStruct) =>
  this.blocked.has(`${date.year}-${String(date.month).padStart(2, '0')}-${String(date.day).padStart(2, '0')}`);
```

## 149: How do you catch visual regressions after you upgrade Bootstrap CSS?

Write screenshot tests for the pages that use the widgets, such as the modal, dropdown, datepicker and navbar. Run them before and after the Bootstrap version change, and review any difference in spacing, color or focus ring. Bootstrap changes class details between majors, so a class that worked in one version can lose its styling in the next.

## 150: How do you keep accessibility when you restyle NG Bootstrap widgets?

Keep the ARIA attributes that the widgets set, and do not remove focus outlines without a replacement. Check that the text contrast of your custom colors meets the WCAG level your product targets, including the states of tabs, dropdown items and datepicker days. Test every restyled widget with the keyboard alone and with a screen reader, because a visual change can hide a focus state or a selected state without any error in the console.
