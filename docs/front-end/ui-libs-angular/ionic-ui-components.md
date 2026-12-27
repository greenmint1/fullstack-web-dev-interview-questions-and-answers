# Ionic UI Components Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions on the Ionic UI component library as used from Angular: 50 easy, 50 moderate and 50 advanced. It targets `@ionic/angular` 9.1.2, which wraps `@ionic/core` 9.1.2. The questions cover component inputs, events, methods, slots, CSS shadow parts and CSS variables, plus the overlay, list, form-like, picker, segment, tab, fab, grid, card and refresher components, theming and testing. Framework, CLI, routing and Capacitor topics are in the Ionic framework file.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the Ionic UI component library, and what is it built on?](#1-what-is-the-ionic-ui-component-library-and-what-is-it-built-on)
- [2: Which package and Angular versions does Ionic 9 UI support?](#2-which-package-and-angular-versions-does-ionic-9-ui-support)
- [3: How do you import Ionic components into an Angular standalone component?](#3-how-do-you-import-ionic-components-into-an-angular-standalone-component)
- [4: What is the difference between the mode property and the platform styles?](#4-what-is-the-difference-between-the-mode-property-and-the-platform-styles)
- [5: How do you set a color on an Ionic component?](#5-how-do-you-set-a-color-on-an-ionic-component)
- [6: What does the checked property on ion-toggle do, and what fires when the user changes it?](#6-what-does-the-checked-property-on-ion-toggle-do-and-what-fires-when-the-user-changes-it)
- [7: What does the value property on ion-radio-group control, and what is allow-empty-selection?](#7-what-does-the-value-property-on-ion-radio-group-control-and-what-is-allow-empty-selection)
- [8: What does the expand property do on ion-accordion-group?](#8-what-does-the-expand-property-do-on-ion-accordion-group)
- [9: How do you let more than one ion-accordion stay open at once?](#9-how-do-you-let-more-than-one-ion-accordion-stay-open-at-once)
- [10: What does the button property on ion-card do?](#10-what-does-the-button-property-on-ion-card-do)
- [11: What is the ion-card-header used for, and which sub-elements go inside it?](#11-what-is-the-ion-card-header-used-for-and-which-sub-elements-go-inside-it)
- [12: What does the fixed property on ion-grid change?](#12-what-does-the-fixed-property-on-ion-grid-change)
- [13: How do ion-row and ion-col split a layout into columns?](#13-how-do-ion-row-and-ion-col-split-a-layout-into-columns)
- [14: What do the push, pull and offset properties on ion-col do?](#14-what-do-the-push-pull-and-offset-properties-on-ion-col-do)
- [15: What does the inset property on ion-list do?](#15-what-does-the-inset-property-on-ion-list-do)
- [16: How does the lines property on ion-list and ion-item change the look of rows?](#16-how-does-the-lines-property-on-ion-list-and-ion-item-change-the-look-of-rows)
- [17: What does the sticky property on ion-item-divider do?](#17-what-does-the-sticky-property-on-ion-item-divider-do)
- [18: What is ion-note used for, and where do you put it?](#18-what-is-ion-note-used-for-and-where-do-you-put-it)
- [19: What do the type and buffer properties do on ion-progress-bar?](#19-what-do-the-type-and-buffer-properties-do-on-ion-progress-bar)
- [20: What does the outline property on ion-chip do?](#20-what-does-the-outline-property-on-ion-chip-do)
- [21: What is ion-breadcrumbs used for, and how do you add breadcrumb items?](#21-what-is-ion-breadcrumbs-used-for-and-how-do-you-add-breadcrumb-items)
- [22: What does max-items on ion-breadcrumbs do, and what is the ionCollapsedClick event?](#22-what-does-max-items-on-ion-breadcrumbs-do-and-what-is-the-ioncollapsedclick-event)
- [23: What do min, max and step do on ion-range?](#23-what-do-min-max-and-step-do-on-ion-range)
- [24: How do you create a range with two knobs?](#24-how-do-you-create-a-range-with-two-knobs)
- [25: What does the pin property on ion-range show?](#25-what-does-the-pin-property-on-ion-range-show)
- [26: What does the detail property on ion-item do?](#26-what-does-the-detail-property-on-ion-item-do)
- [27: What does the button property on ion-item change?](#27-what-does-the-button-property-on-ion-item-change)
- [28: What is the slot="start" and slot="end" on ion-item used for?](#28-what-is-the-slotstart-and-slotend-on-ion-item-used-for)
- [29: What does ion-avatar do, and how do you use it with an image?](#29-what-does-ion-avatar-do-and-how-do-you-use-it-with-an-image)
- [30: What does ion-badge show, and how is it different from ion-chip?](#30-what-does-ion-badge-show-and-how-is-it-different-from-ion-chip)
- [31: What is ion-reorder and what does it do inside ion-reorder-group?](#31-what-is-ion-reorder-and-what-does-it-do-inside-ion-reorder-group)
- [32: Why does ion-reorder-group not show handles until you set disabled to false?](#32-why-does-ion-reorder-group-not-show-handles-until-you-set-disabled-to-false)
- [33: What does the value property on ion-segment hold, and which event reports a change?](#33-what-does-the-value-property-on-ion-segment-hold-and-which-event-reports-a-change)
- [34: What does the layout property on ion-segment-button control?](#34-what-does-the-layout-property-on-ion-segment-button-control)
- [35: How do you select a tab with ion-tab-bar and ion-tab-button?](#35-how-do-you-select-a-tab-with-ion-tab-bar-and-ion-tab-button)
- [36: What does the selected property on ion-tab-button do?](#36-what-does-the-selected-property-on-ion-tab-button-do)
- [37: What does the edge property on ion-fab do?](#37-what-does-the-edge-property-on-ion-fab-do)
- [38: How do you build a speed dial with ion-fab, ion-fab-list and ion-fab-button?](#38-how-do-you-build-a-speed-dial-with-ion-fab-ion-fab-list-and-ion-fab-button)
- [39: What does the activated property on ion-fab and ion-fab-button do?](#39-what-does-the-activated-property-on-ion-fab-and-ion-fab-button-do)
- [40: How do you hide or show a floating action button with the show property?](#40-how-do-you-hide-or-show-a-floating-action-button-with-the-show-property)
- [41: What does the refresher content show during pull to refresh?](#41-what-does-the-refresher-content-show-during-pull-to-refresh)
- [42: What does the disabled property on ion-refresher do?](#42-what-does-the-disabled-property-on-ion-refresher-do)
- [43: What does ion-input-password-toggle do?](#43-what-does-ion-input-password-toggle-do)
- [44: What does the length property on ion-input-otp set?](#44-what-does-the-length-property-on-ion-input-otp-set)
- [45: When does the ionComplete event on ion-input-otp fire?](#45-when-does-the-ioncomplete-event-on-ion-input-otp-fire)
- [46: What does ion-datetime-button do, and how does it link to an ion-datetime?](#46-what-does-ion-datetime-button-do-and-how-does-it-link-to-an-ion-datetime)
- [47: What are the presentation values on ion-datetime?](#47-what-are-the-presentation-values-on-ion-datetime)
- [48: How do you use ion-datetime for a time-only input?](#48-how-do-you-use-ion-datetime-for-a-time-only-input)
- [49: What do the min and max properties do on ion-datetime?](#49-what-do-the-min-and-max-properties-do-on-ion-datetime)
- [50: What does the interface property on ion-select accept, and what is the default?](#50-what-does-the-interface-property-on-ion-select-accept-and-what-is-the-default)

### Moderate Questions (51-100)

- [51: How do you read and save the value of ion-datetime in an Angular component?](#51-how-do-you-read-and-save-the-value-of-ion-datetime-in-an-angular-component)
- [52: What is the highlightedDates property, and how do you style a specific day?](#52-what-is-the-highlighteddates-property-and-how-do-you-style-a-specific-day)
- [53: How do you disable some days in ion-datetime with isDateEnabled?](#53-how-do-you-disable-some-days-in-ion-datetime-with-isdateenabled)
- [54: When should you set preferWheel on ion-datetime?](#54-when-should-you-set-preferwheel-on-ion-datetime)
- [55: What do the show-default-buttons, show-clear-button and buttons slot do on ion-datetime?](#55-what-do-the-show-default-buttons-show-clear-button-and-buttons-slot-do-on-ion-datetime)
- [56: What do the cancel, confirm and reset methods on ion-datetime do?](#56-what-do-the-cancel-confirm-and-reset-methods-on-ion-datetime-do)
- [57: How do you allow multiple date selection with ion-datetime?](#57-how-do-you-allow-multiple-date-selection-with-ion-datetime)
- [58: How do you set the locale and the first day of the week on ion-datetime?](#58-how-do-you-set-the-locale-and-the-first-day-of-the-week-on-ion-datetime)
- [59: How do you style the ion-datetime calendar with CSS shadow parts?](#59-how-do-you-style-the-ion-datetime-calendar-with-css-shadow-parts)
- [60: Which CSS variables change the wheel highlight in ion-datetime?](#60-which-css-variables-change-the-wheel-highlight-in-ion-datetime)
- [61: How do you change the selected-date title on ion-datetime?](#61-how-do-you-change-the-selected-date-title-on-ion-datetime)
- [62: How do you set the range value on ion-range from the template with the value property?](#62-how-do-you-set-the-range-value-on-ion-range-from-the-template-with-the-value-property)
- [63: How do ticks and snaps work together on ion-range?](#63-how-do-ticks-and-snaps-work-together-on-ion-range)
- [64: How do you show a custom label in the ion-range pin?](#64-how-do-you-show-a-custom-label-in-the-ion-range-pin)
- [65: What do the start, end and label slots on ion-range hold?](#65-what-do-the-start-end-and-label-slots-on-ion-range-hold)
- [66: How do you change the look of the ion-range knob and track with CSS?](#66-how-do-you-change-the-look-of-the-ion-range-knob-and-track-with-css)
- [67: How do you build a picker with ion-picker and ion-picker-column?](#67-how-do-you-build-a-picker-with-ion-picker-and-ion-picker-column)
- [68: How do you read the selected value from an ion-picker-column?](#68-how-do-you-read-the-selected-value-from-an-ion-picker-column)
- [69: How do you disable one option in an ion-picker-column?](#69-how-do-you-disable-one-option-in-an-ion-picker-column)
- [70: What do the prefix and suffix slots on ion-picker-column do?](#70-what-do-the-prefix-and-suffix-slots-on-ion-picker-column-do)
- [71: How do the four ion-select interface values differ?](#71-how-do-the-four-ion-select-interface-values-differ)
- [72: How do you pass options such as a header to the ion-select interface?](#72-how-do-you-pass-options-such-as-a-header-to-the-ion-select-interface)
- [73: What does the ionChange event on ion-select report, and when does it fire?](#73-what-does-the-ionchange-event-on-ion-select-report-and-when-does-it-fire)
- [74: How do you use compare-with on ion-select when the values are objects?](#74-how-do-you-use-compare-with-on-ion-select-when-the-values-are-objects)
- [75: How do the label, label-placement and helper-text properties on ion-select work together?](#75-how-do-the-label-label-placement-and-helper-text-properties-on-ion-select-work-together)
- [76: How do you use ion-segment-view with ion-segment-content?](#76-how-do-you-use-ion-segment-view-with-ion-segment-content)
- [77: What does the ionSegmentViewScroll event give you, and when should you use it?](#77-what-does-the-ionsegmentviewscroll-event-give-you-and-when-should-you-use-it)
- [78: How do you turn off the swipe gesture on ion-segment-view?](#78-how-do-you-turn-off-the-swipe-gesture-on-ion-segment-view)
- [79: What does the scrollable property on ion-segment do?](#79-what-does-the-scrollable-property-on-ion-segment-do)
- [80: What does swipe-gesture on ion-segment do, and how does it differ from the one on ion-segment-view?](#80-what-does-swipe-gesture-on-ion-segment-do-and-how-does-it-differ-from-the-one-on-ion-segment-view)
- [81: Why is select-on-focus useful on ion-segment?](#81-why-is-select-on-focus-useful-on-ion-segment)
- [82: How do you style the active segment indicator with CSS variables?](#82-how-do-you-style-the-active-segment-indicator-with-css-variables)
- [83: What do the bottom and top slots on ion-tabs hold, and when would you use each?](#83-what-do-the-bottom-and-top-slots-on-ion-tabs-hold-and-when-would-you-use-each)
- [84: How do you listen for tab changes with ionTabsWillChange and ionTabsDidChange?](#84-how-do-you-listen-for-tab-changes-with-iontabswillchange-and-iontabsdidchange)
- [85: How do the getTab, getSelected and select methods on ion-tabs work?](#85-how-do-the-gettab-getselected-and-select-methods-on-ion-tabs-work)
- [86: What does translucent on ion-tab-bar do, and when should you leave it off?](#86-what-does-translucent-on-ion-tab-bar-do-and-when-should-you-leave-it-off)
- [87: How do you use the activated property to control a speed dial?](#87-how-do-you-use-the-activated-property-to-control-a-speed-dial)
- [88: How do you close an ion-fab from code, and what is the close method for?](#88-how-do-you-close-an-ion-fab-from-code-and-what-is-the-close-method-for)
- [89: How do you use the show property and the animated property on ion-fab-button together?](#89-how-do-you-use-the-show-property-and-the-animated-property-on-ion-fab-button-together)
- [90: How do pullMin, pullMax and pullFactor work on ion-refresher?](#90-how-do-pullmin-pullmax-and-pullfactor-work-on-ion-refresher)
- [91: What are the ionPull, ionStart and ionRefresh events on ion-refresher?](#91-what-are-the-ionpull-ionstart-and-ionrefresh-events-on-ion-refresher)
- [92: What does getProgress on ion-refresher return?](#92-what-does-getprogress-on-ion-refresher-return)
- [93: How do you handle a reorder with ionItemReorder on ion-reorder-group?](#93-how-do-you-handle-a-reorder-with-ionitemreorder-on-ion-reorder-group)
- [94: What does complete(false) do on the reorder event, and when do you use it?](#94-what-does-completefalse-do-on-the-reorder-event-and-when-do-you-use-it)
- [95: How do you open and close an ion-item-sliding row from code?](#95-how-do-you-open-and-close-an-ion-item-sliding-row-from-code)
- [96: What does the expandable property on ion-item-option do?](#96-what-does-the-expandable-property-on-ion-item-option-do)
- [97: How do you close all open sliding items in a list at once?](#97-how-do-you-close-all-open-sliding-items-in-a-list-at-once)
- [98: What does heading-level on ion-accordion-group do for accessibility?](#98-what-does-heading-level-on-ion-accordion-group-do-for-accessibility)
- [99: How do you control how many breadcrumbs stay visible before the ellipsis?](#99-how-do-you-control-how-many-breadcrumbs-stay-visible-before-the-ellipsis)
- [100: How do you submit a one-time code entered in ion-input-otp?](#100-how-do-you-submit-a-one-time-code-entered-in-ion-input-otp)

### Advanced Questions (101-150)

- [101: How does @ionic/angular wrap the @ionic/core web components for Angular?](#101-how-does-ionicangular-wrap-the-ioniccore-web-components-for-angular)
- [102: What styling routes does an Ionic component offer when its markup is in a shadow root?](#102-what-styling-routes-does-an-ionic-component-offer-when-its-markup-is-in-a-shadow-root)
- [103: How do you style one day in ion-datetime without touching the other days?](#103-how-do-you-style-one-day-in-ion-datetime-without-touching-the-other-days)
- [104: How do the dual-knob parts on ion-range differ from the single-knob parts?](#104-how-do-the-dual-knob-parts-on-ion-range-differ-from-the-single-knob-parts)
- [105: Why does changing presentation on ion-datetime change which parts exist?](#105-why-does-changing-presentation-on-ion-datetime-change-which-parts-exist)
- [106: How do locale and formatOptions change the text that ion-datetime shows?](#106-how-do-locale-and-formatoptions-change-the-text-that-ion-datetime-shows)
- [107: How would you build a date range picker from two ion-datetime elements?](#107-how-would-you-build-a-date-range-picker-from-two-ion-datetime-elements)
- [108: What time zone risks come with the ion-datetime value?](#108-what-time-zone-risks-come-with-the-ion-datetime-value)
- [109: How do you unit test that an ion-select change updates your state?](#109-how-do-you-unit-test-that-an-ion-select-change-updates-your-state)
- [110: How do you test the handler of ion-reorder-group without dragging?](#110-how-do-you-test-the-handler-of-ion-reorder-group-without-dragging)
- [111: How do you write an end-to-end test that picks a date in ion-datetime?](#111-how-do-you-write-an-end-to-end-test-that-picks-a-date-in-ion-datetime)
- [112: How do you make ion-segment and ion-segment-button usable from the keyboard?](#112-how-do-you-make-ion-segment-and-ion-segment-button-usable-from-the-keyboard)
- [113: What accessibility checks do you run on ion-range?](#113-what-accessibility-checks-do-you-run-on-ion-range)
- [114: How do you make ion-input-otp readable for screen reader users?](#114-how-do-you-make-ion-input-otp-readable-for-screen-reader-users)
- [115: How do you build a custom swipe action with ion-item-sliding?](#115-how-do-you-build-a-custom-swipe-action-with-ion-item-sliding)
- [116: When does an ion-item-sliding row fight a horizontal scroll on the same screen?](#116-when-does-an-ion-item-sliding-row-fight-a-horizontal-scroll-on-the-same-screen)
- [117: What makes an ion-reorder-group slow with hundreds of rows?](#117-what-makes-an-ion-reorder-group-slow-with-hundreds-of-rows)
- [118: What do ionReorderStart, ionReorderMove and ionReorderEnd tell you that ionItemReorder does not?](#118-what-do-ionreorderstart-ionreordermove-and-ionreorderend-tell-you-that-ionitemreorder-does-not)
- [119: How do you keep the ion-refresher from spinning forever when a request fails?](#119-how-do-you-keep-the-ion-refresher-from-spinning-forever-when-a-request-fails)
- [120: What is the difference between pullingIcon and refreshingSpinner on ion-refresher-content?](#120-what-is-the-difference-between-pullingicon-and-refreshingspinner-on-ion-refresher-content)
- [121: How do you place an ion-fab above a footer and the keyboard?](#121-how-do-you-place-an-ion-fab-above-a-footer-and-the-keyboard)
- [122: How do the ion-col breakpoint properties pick a layout at each width?](#122-how-do-the-ion-col-breakpoint-properties-pick-a-layout-at-each-width)
- [123: How do you avoid layout shift in an ion-grid while data loads?](#123-how-do-you-avoid-layout-shift-in-an-ion-grid-while-data-loads)
- [124: How would you wrap ion-datetime in a typed component that works with signals?](#124-how-would-you-wrap-ion-datetime-in-a-typed-component-that-works-with-signals)
- [125: Which event does each Ionic form control use when Angular forms update its value?](#125-which-event-does-each-ionic-form-control-use-when-angular-forms-update-its-value)
- [126: How do the Ionic color names reach a component through CSS variables?](#126-how-do-the-ionic-color-names-reach-a-component-through-css-variables)
- [127: How do you apply a theme to one page without changing the whole app?](#127-how-do-you-apply-a-theme-to-one-page-without-changing-the-whole-app)
- [128: How does the mode property change a shared control?](#128-how-does-the-mode-property-change-a-shared-control)
- [129: Why does a CSS rule sometimes not change an Ionic component?](#129-why-does-a-css-rule-sometimes-not-change-an-ionic-component)
- [130: How do you keep custom CSS from breaking the Ionic color variables?](#130-how-do-you-keep-custom-css-from-breaking-the-ionic-color-variables)
- [131: How do the lines and inset properties behave when a list sits inside an ion-card?](#131-how-do-the-lines-and-inset-properties-behave-when-a-list-sits-inside-an-ion-card)
- [132: How do the indicator parts and transition variables on ion-segment-button control the active indicator?](#132-how-do-the-indicator-parts-and-transition-variables-on-ion-segment-button-control-the-active-indicator)
- [133: How do you keep an ion-segment value in sync with a query parameter?](#133-how-do-you-keep-an-ion-segment-value-in-sync-with-a-query-parameter)
- [134: When would you use the expanded-icon and toggle-icon properties on ion-select?](#134-when-would-you-use-the-expanded-icon-and-toggle-icon-properties-on-ion-select)
- [135: How do you check which tab is selected in a test that covers ion-tabs routing?](#135-how-do-you-check-which-tab-is-selected-in-a-test-that-covers-ion-tabs-routing)
- [136: What does a long list of ion-item-sliding rows cost the page?](#136-what-does-a-long-list-of-ion-item-sliding-rows-cost-the-page)
- [137: How do you stop a pull to refresh and infinite scroll from loading the same page twice?](#137-how-do-you-stop-a-pull-to-refresh-and-infinite-scroll-from-loading-the-same-page-twice)
- [138: How do you let the user cancel a date change in an ion-datetime without saving it?](#138-how-do-you-let-the-user-cancel-a-date-change-in-an-ion-datetime-without-saving-it)
- [139: Why would you debounce ionInput on ion-range, and what does the debounce property do?](#139-why-would-you-debounce-ioninput-on-ion-range-and-what-does-the-debounce-property-do)
- [140: How do you choose between the alert interface and a custom modal form for a settings choice?](#140-how-do-you-choose-between-the-alert-interface-and-a-custom-modal-form-for-a-settings-choice)
- [141: How do you keep an ion-datetime range in step when the other field changes?](#141-how-do-you-keep-an-ion-datetime-range-in-step-when-the-other-field-changes)
- [142: When does the animated property on ion-accordion-group hurt performance?](#142-when-does-the-animated-property-on-ion-accordion-group-hurt-performance)
- [143: What do the outline and disabled properties do on ion-chip?](#143-what-do-the-outline-and-disabled-properties-do-on-ion-chip)
- [144: How do ion-input-otp's disabled and readonly properties differ?](#144-how-do-ion-input-otps-disabled-and-readonly-properties-differ)
- [145: What is the ion-range event flow from a drag to a form value?](#145-what-is-the-ion-range-event-flow-from-a-drag-to-a-form-value)
- [146: How does content-id on an ion-segment-button link to an ion-segment-content?](#146-how-does-content-id-on-an-ion-segment-button-link-to-an-ion-segment-content)
- [147: How does the pullMin property affect a refresher on a device with a native spinner?](#147-how-does-the-pullmin-property-affect-a-refresher-on-a-device-with-a-native-spinner)
- [148: How do the mode and layout choices affect a picker or a segment in a shared codebase?](#148-how-do-the-mode-and-layout-choices-affect-a-picker-or-a-segment-in-a-shared-codebase)
- [149: What does shadow DOM and CSS variable inheritance cost at render time?](#149-what-does-shadow-dom-and-css-variable-inheritance-cost-at-render-time)
- [150: How would you design an accessible settings screen with Ionic form controls?](#150-how-would-you-design-an-accessible-settings-screen-with-ionic-form-controls)

---

# Easy Questions (1-50)

## 1: What is the Ionic UI component library, and what is it built on?

The Ionic UI library is a set of components such as `ion-button`, `ion-list`, `ion-segment` and `ion-datetime`. The core components are written with Stencil and shipped as Web Components in the `@ionic/core` package. Each component is a custom element like `<ion-button>`, so it can run in any framework. The Angular package `@ionic/angular` wraps those elements so you can use them in Angular templates with typed inputs and outputs.

## 2: Which package and Angular versions does Ionic 9 UI support?

Install `@ionic/angular` and let it pull in `@ionic/core` as a dependency. The package has peer dependencies on `@angular/core`, `@angular/forms`, `@angular/router`, `rxjs` and `zone.js` at version 18.0.0 or higher. Check the peer dependency range in the version you install, because it changes between major releases.

```bash
npm install @ionic/angular@9.1.2 @ionic/core@9.1.2
```

## 3: How do you import Ionic components into an Angular standalone component?

Import each component class from `@ionic/angular` and list it in the `imports` array of the component. Standalone components are the default in Angular 19 and later, so you do not set `standalone: true`. The class names match the tag names in PascalCase, such as `IonDatetime` for `ion-datetime`.

```ts
import { Component } from "@angular/core";
import { IonButton, IonContent, IonToggle } from "@ionic/angular";

@Component({
  selector: "app-settings",
  imports: [IonContent, IonButton, IonToggle],
  template: `
    <ion-content>
      <ion-toggle>Notifications</ion-toggle>
      <ion-button>Save</ion-button>
    </ion-content>
  `,
})
export class SettingsPage {}
```

## 4: What is the difference between the mode property and the platform styles?

The `mode` property sets which visual style the component uses, either "ios" or "md" for Material Design. Ionic picks the mode from the platform when the app starts, so an `iPhone` gets the `iOS` style and an Android device gets the Material style. You can override it on any component to force one look, for example `mode="md"` on an `ion-segment` in an `iOS` app. Most components accept the `mode` property.

## 5: How do you set a color on an Ionic component?

Most Ionic components take a `color` property with a value that matches a named color in your theme, such as primary, secondary, success or danger. The color is applied through a CSS class, so the component reads its values from CSS variables. You can add your own color names in the global stylesheet and use them in the same way.

```html
<ion-toggle color="success" [checked]="true">Email alerts</ion-toggle>
<ion-progress-bar color="tertiary" [value]="0.4"></ion-progress-bar>
```

## 6: What does the checked property on ion-toggle do, and what fires when the user changes it?

The `checked` property sets whether the toggle is on or off. The `ionChange` event fires when the user changes the value, and its detail holds the new value. Changing the `checked` property in code does not fire `ionChange`, so the event only reflects user changes.

```ts
import { Component, signal } from "@angular/core";
import { IonToggle } from "@ionic/angular";

@Component({
  selector: "app-alerts",
  imports: [IonToggle],
  template: `
    <ion-toggle
      [checked]="enabled()"
      (ionChange)="enabled.set($event.detail.checked)"
    >
      Email alerts
    </ion-toggle>
  `,
})
export class AlertsComponent {
  enabled = signal(false);
}
```

## 7: What does the value property on ion-radio-group control, and what is allow-empty-selection?

The `value` property holds the value of the radio that is selected, and `ionChange` fires when the user picks a different radio. By default the group always keeps one radio selected once a value exists. Set `allow-empty-selection` to true if the user should be able to clear the choice, for example by clicking the selected radio again.

## 8: What does the expand property do on ion-accordion-group?

The `expand` property controls how each accordion looks when open. The default value is "compact", and "inset" gives the inset look. The group also supports the `animated` property, which is true by default. Each `ion-accordion` inside the group needs a value so the group can track which one is open.

```html
<ion-accordion-group expand="inset" [multiple]="true">
  <ion-accordion value="shipping">
    <ion-item slot="header"><ion-label>Shipping</ion-label></ion-item>
    <div slot="content">Free shipping on orders over 50.</div>
  </ion-accordion>
  <ion-accordion value="returns">
    <ion-item slot="header"><ion-label>Returns</ion-label></ion-item>
    <div slot="content">Returns are accepted within 30 days.</div>
  </ion-accordion>
</ion-accordion-group>
```

## 9: How do you let more than one ion-accordion stay open at once?

Set the `multiple` property on `ion-accordion-group`. By default only one accordion is open at a time, and opening a new one closes the old one. With multiple set, each accordion opens and closes on its own. The `value` property can then hold several accordion values.

## 10: What does the button property on ion-card do?

Setting button on `ion-card` makes the whole card clickable and gives it a hover and press effect. Use href to make the card a link, or leave it without href to handle the click with a (click) binding. The `type` property sets the button type, which is "button" by default.

```html
<ion-card button="true" (click)="openArticle()">
  <ion-card-header>
    <ion-card-title>Release notes</ion-card-title>
    <ion-card-subtitle>December 2026</ion-card-subtitle>
  </ion-card-header>
  <ion-card-content>See what changed in this release.</ion-card-content>
</ion-card>
```

## 11: What is the ion-card-header used for, and which sub-elements go inside it?

`ion-card-header` is the top section of a card. It holds `ion-card-title` and `ion-card-subtitle`, which set the text styles for the title and subtitle. The card body goes in `ion-card-content`. Using these elements keeps the spacing and type sizes consistent across cards.

## 12: What does the fixed property on ion-grid change?

The `fixed` property sets the grid width to fixed breakpoint widths instead of the full width of the container. When fixed is false, which is the default, the grid stretches to fill its parent. Set fixed when you want the layout to match the breakpoint widths on a wide screen.

## 13: How do ion-row and ion-col split a layout into columns?

`ion-grid` holds `ion-row` elements, and each `ion-row` holds `ion-col` elements. Without a size, the columns share the row evenly. Use the `size` property to set a width in twelfths, and add a breakpoint suffix such as `size-md` to change it for wider screens.

```html
<ion-grid>
  <ion-row>
    <ion-col size="12" size-md="6">Left panel</ion-col>
    <ion-col size="12" size-md="6">Right panel</ion-col>
  </ion-row>
</ion-grid>
```

## 14: What do the push, pull and offset properties on ion-col do?

The push and `pull` properties move a column to the right or left by a number of twelfths. The `offset` property adds empty space to the left of a column. Each one has the same breakpoint suffixes as size, such as `push-md` or `offset-lg`. These properties let you reorder columns at different screen sizes without changing the markup order.

## 15: What does the inset property on ion-list do?

The `inset` property gives the list rounded corners and a margin from the edges of the screen. It is false by default, so the list uses the full width of its container. Inset lists are common in `iOS`-style settings screens.

## 16: How does the lines property on ion-list and ion-item change the look of rows?

The `lines` property sets which divider lines appear between rows. Setting it on `ion-list` applies the same setting to every `ion-item` inside it. Setting lines on an individual `ion-item` overrides the list value for that row. Use "none" to remove all divider lines.

## 17: What does the sticky property on ion-item-divider do?

Setting sticky on `ion-item-divider` makes the divider stay at the top of the scroll area while the rows below it scroll past. It is false by default. Use it for section headings in a long list, such as grouping contacts by first letter.

## 18: What is ion-note used for, and where do you put it?

`ion-note` renders small, secondary text such as a timestamp, a hint or a count. You place it inside an `ion-item`, usually in the end slot, or directly inside the page. It takes the muted text style from the theme, so it reads as less important than `ion-label` text.

## 19: What do the type and buffer properties do on ion-progress-bar?

The `type` property sets whether the bar is "determinate" or "indeterminate", and "determinate" is the default. A determinate bar uses the `value` property, a number from 0 to 1, to show progress. The `buffer` property shows a second, lighter range for content that is loaded ahead of the value, and its default is 1.

```html
<ion-progress-bar
  [value]="uploaded() / total()"
  [buffer]="0.8"
></ion-progress-bar>
<ion-progress-bar type="indeterminate"></ion-progress-bar>
```

## 20: What does the outline property on ion-chip do?

The `outline` property draws a border around the chip instead of filling it with color. It is false by default. Use an outline chip for filter tags that are not selected, and a filled chip for the active state. The `disabled` property also works on chips to block interaction.

## 21: What is ion-breadcrumbs used for, and how do you add breadcrumb items?

`ion-breadcrumbs` shows the path to the current page as a row of links. Each item is an `ion-breadcrumb` inside the `ion-breadcrumbs` element, and the last item marks the current location. It is useful on web builds and in admin screens that have deep navigation.

## 22: What does max-items on ion-breadcrumbs do, and what is the ionCollapsedClick event?

The `max-items` property sets how many breadcrumbs show before the middle items collapse into an ellipsis. The `items-before-collapse` and `items-after-collapse` properties control how many items stay visible on each side of the ellipsis. The `ionCollapsedClick` event fires when the user clicks the ellipsis, so you can show the hidden items in a menu.

## 23: What do min, max and step do on ion-range?

The min and max properties set the lowest and highest value of the range, with defaults of 0 and 100. The `step` property sets how far the knob moves for each change, and its default is 1. The `value` property holds the current value, which is a number for a single knob.

```html
<ion-range
  [min]="0"
  [max]="10"
  [step]="1"
  [value]="volume()"
  (ionChange)="volume.set($event.detail.value)"
>
  <ion-label slot="start">Low</ion-label>
  <ion-label slot="end">High</ion-label>
</ion-range>
```

## 24: How do you create a range with two knobs?

Set the `dualKnobs` property to true on `ion-range`. The value then becomes an object with lower and upper properties instead of a single number. The default for dual knobs is still the min and max setting, so set the value to a sensible pair, for example `{ lower: 20, upper: 80 }`.

```ts
import { Component, signal } from "@angular/core";
import { IonRange } from "@ionic/angular";

@Component({
  selector: "app-price-filter",
  imports: [IonRange],
  template: `
    <ion-range
      [dualKnobs]="true"
      [value]="price()"
      (ionChange)="onChange($event.detail.value)"
    ></ion-range>
  `,
})
export class PriceFilterComponent {
  price = signal<{ lower: number; upper: number }>({ lower: 20, upper: 80 });

  onChange(value: number | { lower: number; upper: number }) {
    if (typeof value === "object") this.price.set(value);
  }
}
```

## 25: What does the pin property on ion-range show?

When pin is true, a bubble with the current value appears above the knob while the user drags it. The default is false. The `pinFormatter` property lets you change the text in the bubble, and its default rounds the value to a whole number.

## 26: What does the detail property on ion-item do?

Setting detail to true adds a chevron icon on the right side of the item. It tells the user that tapping the row opens another screen. The icon name comes from the `detail-icon` property, which defaults to `chevronForward`. Set detail to false when the row is a plain display row, such as a read-only value.

## 27: What does the button property on ion-item change?

Setting button on `ion-item` makes the row behave like a button. It gets a hover and press effect, and it becomes focusable with the keyboard. Use href with it to turn the row into a link, or handle the click with a (click) binding. Without button, the row is only a container for form controls and text.

## 28: What is the slot="start" and slot="end" on ion-item used for?

The `start` slot holds content on the left of the row, such as an icon or an avatar. The end slot holds content on the right, such as a toggle, a badge or a note. Text goes in `ion-label`, which takes the remaining space. Keeping the icon and control in named slots keeps the spacing right in both `iOS` and Material modes.

## 29: What does ion-avatar do, and how do you use it with an image?

`ion-avatar` is a round container that clips its content to a circle. Put an img element inside it to show a profile picture. It is usually placed in the `start` slot of an `ion-item`. Sizing comes from the avatar element itself, so set its size in CSS.

```html
<ion-item>
  <ion-avatar slot="start">
    <img alt="Profile photo of Ada" src="assets/ada.png" />
  </ion-avatar>
  <ion-label>Ada Lovelace</ion-label>
</ion-item>
```

## 30: What does ion-badge show, and how is it different from ion-chip?

`ion-badge` is a small label for a count or a status, such as 3 unread messages. It has no selected or disabled state and is not interactive. `ion-chip` is a pill that can be clicked, disabled and styled as an outline. Choose a badge for a read-only value and a chip for a tag the user can act on.

## 31: What is ion-reorder and what does it do inside ion-reorder-group?

`ion-reorder` is a handle that the user drags to move a row. You place it in the end slot of an `ion-item` inside an `ion-reorder-group`. The `ion-reorder` element has a single `icon` part you can restyle. Without `ion-reorder-group` around the items, the handle does nothing.

## 32: Why does ion-reorder-group not show handles until you set disabled to false?

The `disabled` property on `ion-reorder-group` defaults to true, and that hides the reorder handles and turns off dragging. You must set disabled to false to let the user reorder the list. A common mistake is to add `ion-reorder` elements and forget this property, so nothing moves.

```html
<ion-reorder-group [disabled]="false" (ionItemReorder)="onReorder($event)">
  @for (task of tasks(); track task.id) {
  <ion-item>
    <ion-label>{{ task.title }}</ion-label>
    <ion-reorder slot="end"></ion-reorder>
  </ion-item>
  }
</ion-reorder-group>
```

## 33: What does the value property on ion-segment hold, and which event reports a change?

The `value` property holds the value of the segment button that is active. The `ionChange` event fires when the user selects a different button, and its detail holds the new value. Each `ion-segment-button` has its own value, which must match the value the segment uses. The default value is empty until you set one.

## 34: What does the layout property on ion-segment-button control?

The `layout` property sets how the icon and text are placed inside the button. The default is "icon-top", which stacks the icon above the label. Other values place the icon beside the text or hide the text. Use the same layout on each button in a segment so the buttons line up.

## 35: How do you select a tab with ion-tab-bar and ion-tab-button?

`ion-tab-bar` holds `ion-tab-button` elements, and each button has a tab property that names the tab it opens. The `selected-tab` property on `ion-tab-bar` sets which tab is active. The `translucent` property gives the bar a blurred background when it is true. The tab names must match the tab values used by `ion-tabs`.

```html
<ion-tabs>
  <ion-tab-bar slot="bottom" selected-tab="home" [translucent]="true">
    <ion-tab-button tab="home"><ion-label>Home</ion-label></ion-tab-button>
    <ion-tab-button tab="search"><ion-label>Search</ion-label></ion-tab-button>
  </ion-tab-bar>
</ion-tabs>
```

## 36: What does the selected property on ion-tab-button do?

The `selected` property marks a tab button as the active one. When you use `ion-tabs` with routing, the tab bar sets this for you based on the current route. Setting it by hand is only needed when you build a tab bar without routing, and it should match the `selected-tab` value on `ion-tab-bar`.

## 37: What does the edge property on ion-fab do?

Setting edge to true moves the floating action button to the edge of the screen and removes the normal margin. Use it when the button sits at the edge of the page, such as on a bottom sheet or an overlay. The horizontal and `vertical` properties set where the button sits on the screen, such as the end side and the bottom.

## 38: How do you build a speed dial with ion-fab, ion-fab-list and ion-fab-button?

Put an `ion-fab-button` inside an `ion-fab`, then add one or more `ion-fab-list` elements with the actions. The `side` property on `ion-fab-list` sets which side the actions open toward, and "bottom" is the default. The actions show when the fab is activated.

```html
<ion-fab slot="fixed" vertical="bottom" horizontal="end">
  <ion-fab-button>
    <ion-icon name="add"></ion-icon>
  </ion-fab-button>
  <ion-fab-list side="top">
    <ion-fab-button color="light" (click)="newNote()"
      ><ion-icon name="document-text"></ion-icon
    ></ion-fab-button>
    <ion-fab-button color="light" (click)="newPhoto()"
      ><ion-icon name="image"></ion-icon
    ></ion-fab-button>
  </ion-fab-list>
</ion-fab>
```

## 39: What does the activated property on ion-fab and ion-fab-button do?

When activated is true, the fab button turns into a close icon and the `ion-fab-list` items become visible. It is false by default. You can use it to open the speed dial from code, or to bind it to a signal that tracks whether the menu is open.

## 40: How do you hide or show a floating action button with the show property?

The `show` property on `ion-fab-button` is false by default, and the button stays hidden until you set it to true. This lets you animate a fab in on a page without removing it from the DOM. The `animated` property controls the transition, and it is true by default.

## 41: What does the refresher content show during pull to refresh?

The `ion-refresher-content` element controls the icon and text shown while the user pulls down. Its `pullingIcon` and `pullingText` properties set what shows while the user is pulling. The `refreshingSpinner` and `refreshingText` properties set what shows while the refresh runs. Put `ion-refresher-content` inside `ion-refresher`, which sits at the top of `ion-content`.

## 42: What does the disabled property on ion-refresher do?

When disabled is true, the user cannot pull down to start a refresh. The `ionRefresh` event does not fire. Use it while a save or another refresh is already running, so a second pull does not start another request.

## 43: What does ion-input-password-toggle do?

`ion-input-password-toggle` adds a button that shows or hides the password text in a sibling `ion-input`. It takes the `showIcon` and `hideIcon` properties to set the two icon states. Place it in the end slot of the input, and set the input type to password so the toggle has something to switch.

## 44: What does the length property on ion-input-otp set?

The `length` property sets how many input boxes the code field shows. The default is 4. Each box holds one character, and the `value` property holds the full code as a string. Use it for one-time codes such as a six-digit SMS code.

```html
<ion-input-otp
  [length]="6"
  (ionComplete)="verify($event.detail.value)"
></ion-input-otp>
```

## 45: When does the ionComplete event on ion-input-otp fire?

The `ionComplete` event fires when the user has filled every box. Its detail holds the full value of the code as a string, or null. Use it to send the code to the server, instead of checking the length in the `ionChange` handler on every keystroke.

## 46: What does ion-datetime-button do, and how does it link to an ion-datetime?

`ion-datetime-button` is a button that shows the chosen date and time from an `ion-datetime`. Set its `datetime` property to the id of the `ion-datetime` element. It has two named slots, date-target and time-target, so you can choose which parts of the value show on the button. The `ion-datetime` itself can live in a modal or a popover.

```html
<ion-datetime-button datetime="visit-picker"></ion-datetime-button>
<ion-datetime id="visit-picker" presentation="date-time"></ion-datetime>
```

## 47: What are the presentation values on ion-datetime?

The `presentation` property sets which parts of the value the user picks. "date" shows a calendar for month, day and year. "time" shows a time picker, and "date-time" shows the date first and then the time. "time-date" reverses that order. The default is "date-time".

## 48: How do you use ion-datetime for a time-only input?

Set presentation to "time". The picker then shows hour and minute columns, and the value is an ISO 8601 string that holds the time. Use the `hourCycle` property if you need a 12-hour or 24-hour clock. The date part of the value is still stored, so keep that in mind when you read the value back.

```html
<ion-datetime
  presentation="time"
  hourCycle="h23"
  [value]="reminderTime()"
  (ionChange)="onTime($event.detail.value)"
></ion-datetime>
```

## 49: What do the min and max properties do on ion-datetime?

The min and max properties limit the dates the user can pick. They take ISO 8601 date strings, and any date outside the range is disabled in the calendar. Use them together with the `value` property to keep bookings inside a fixed window, such as the next 90 days.

## 50: What does the interface property on ion-select accept, and what is the default?

The `interface` property sets how the options open. The values are "alert", "action-sheet", "popover" and "modal", and the default is "alert". The popover and modal options suit long lists. Use the `interfaceOptions` property to pass extra settings to that interface, such as a header.

```html
<ion-select label="Country" interface="action-sheet" [value]="country()">
  <ion-select-option value="ca">Canada</ion-select-option>
  <ion-select-option value="de">Germany</ion-select-option>
</ion-select>
```

# Moderate Questions (51-100)

## 51: How do you read and save the value of ion-datetime in an Angular component?

Bind the `value` property to a signal and update the signal in the `ionChange` handler. The event detail holds the new value as an ISO 8601 string, or an array of strings when multiple is true. Use the detail value, because the event target may not have the value yet during the change.

```ts
import { Component, signal } from "@angular/core";
import { IonDatetime } from "@ionic/angular";

@Component({
  selector: "app-appointment",
  imports: [IonDatetime],
  template: `
    <ion-datetime
      [value]="appointment()"
      (ionChange)="appointment.set($event.detail.value)"
    ></ion-datetime>
  `,
})
export class AppointmentComponent {
  appointment = signal<string | null>(null);
}
```

## 52: What is the highlightedDates property, and how do you style a specific day?

The `highlightedDates` property colors specific calendar days. You pass either an array of objects with a date string and colors, or a function that receives a date and returns the colors. It only applies to the date, date-time and time-date presentations when `preferWheel` is false. Use the function form when the set of days comes from a rule instead of a fixed list.

## 53: How do you disable some days in ion-datetime with isDateEnabled?

Pass a function to `isDateEnabled`. It receives an ISO 8601 date string for each rendered calendar day and returns true to enable the day or false to disable it. The function runs for the previous, current and next month on each render, so keep it fast and avoid heavy work inside it.

```ts
import { Component } from "@angular/core";
import { IonDatetime } from "@ionic/angular";

@Component({
  selector: "app-booking",
  imports: [IonDatetime],
  template: `<ion-datetime
    [isDateEnabled]="isWorkingDay"
    presentation="date"
  ></ion-datetime>`,
})
export class BookingComponent {
  isWorkingDay = (iso: string): boolean => {
    const day = new Date(iso).getDay();
    return day !== 0 && day !== 6;
  };
}
```

## 54: When should you set preferWheel on ion-datetime?

By default, `ion-datetime` shows a calendar grid for the date part, and some presentations use a wheel picker where possible. Setting `preferWheel` to true makes the date and time parts render as wheels. The time, month, month-year and year presentations always use a wheel, whatever `preferWheel` is set to. Pick a mode based on how the form will be used on a phone.

## 55: What do the show-default-buttons, show-clear-button and buttons slot do on ion-datetime?

The `showDefaultButtons` property adds Cancel and Done buttons under the picker. The `showClearButton` property adds a Clear button, and its text comes from the `clearText` property. The `buttons` slot lets you place your own buttons, and you should set `showDefaultButtons` to false when you use it so the buttons do not repeat.

## 56: What do the cancel, confirm and reset methods on ion-datetime do?

The cancel and confirm methods are the same actions as the Cancel and Done buttons, and they close the overlay that holds the picker. The `reset` method sets the picker back to a start date, and it takes an optional date string. Call these methods from a template reference or with the element's id.

## 57: How do you allow multiple date selection with ion-datetime?

Set the `multiple` property to true. The value then becomes an array of ISO 8601 strings, one for each selected day. Use the `dayValues`, `monthValues` and `yearValues` properties with multiple to limit which options the picker shows. Read the array from the `ionChange` detail on each change.

## 58: How do you set the locale and the first day of the week on ion-datetime?

Set the `locale` property to a language tag such as "en-GB" or "de-DE". The `firstDayOfWeek` property sets the first column of the calendar, where 0 is Sunday. The month and weekday names follow the locale, so the calendar matches the user's expectations without extra strings.

```html
<ion-datetime
  locale="de-DE"
  [firstDayOfWeek]="1"
  [value]="start()"
></ion-datetime>
```

## 59: How do you style the ion-datetime calendar with CSS shadow parts?

Use the `::part()` selector to style the named parts of `ion-datetime`. The `calendar-day`, `calendar-day` today and `calendar-day` active parts style the day cells, and the `datetime-title` part styles the heading. Shadow parts are part of the component's public API, so they are safer to use than targeting the internal markup.

```scss
ion-datetime::part(calendar-day today) {
  border: 1px solid var(--ion-color-primary);
  border-radius: 50%;
}

ion-datetime::part(calendar-day active) {
  background: var(--ion-color-primary);
  color: #fff;
}
```

## 60: Which CSS variables change the wheel highlight in ion-datetime?

The wheel-highlight-background variable sets the fill behind the selected wheel row, and wheel-highlight-border-radius sets its corners. The wheel-fade-background-rgb variable sets the color that fades the rows at the top and bottom of each wheel. These variables are set on the element or in a parent selector, so they apply to every `ion-datetime` in that scope.

```scss
ion-datetime {
  --wheel-highlight-background: rgba(var(--ion-color-primary-rgb), 0.12);
  --wheel-highlight-border-radius: 12px;
}
```

## 61: How do you change the selected-date title on ion-datetime?

Set the `titleSelectedDatesFormatter` property to a function. It receives the selected dates and returns the text shown in the header, for example "3 days selected" for a multi-date picker. The `showDefaultTitle` property turns on a default title, and the title slot lets you write your own markup.

## 62: How do you set the range value on ion-range from the template with the value property?

For a single knob, bind value to a number. For dual knobs, bind value to an object with lower and upper. The `ionChange` event fires on user changes and passes the same type in its detail. Keep the template type and the component type the same, or the slider jumps to the wrong position.

## 63: How do ticks and snaps work together on ion-range?

Setting snaps to true makes the knob jump between values that are one step apart, rather than moving freely. The `ticks` property shows a mark for each step, and it only applies when snaps is true. Both are relevant for a discrete choice, such as picking a font size from 10 to 24.

```html
<ion-range
  [min]="10"
  [max]="24"
  [step]="2"
  [snaps]="true"
  [ticks]="true"
  [value]="fontSize()"
></ion-range>
```

## 64: How do you show a custom label in the ion-range pin?

Set pin to true and pass a function to `pinFormatter`. The function receives the number and returns the text to show in the pin bubble. The default formatter rounds the number to a whole value, so use a custom formatter when the value means something else, such as a price or a percentage.

```ts
import { Component } from "@angular/core";
import { IonRange } from "@ionic/angular";

@Component({
  selector: "app-discount",
  imports: [IonRange],
  template: `<ion-range
    [pin]="true"
    [pinFormatter]="percent"
    [min]="0"
    [max]="50"
    [step]="5"
  ></ion-range>`,
})
export class DiscountComponent {
  percent = (value: number): string => `${value}%`;
}
```

## 65: What do the start, end and label slots on ion-range hold?

The `start` slot holds content on the left of the track, such as a small icon. The end slot holds content on the right, such as a larger icon. The `label` slot holds the text that describes the slider. The `label-placement` property decides where the label appears, with values such as start, end, fixed and stacked.

## 66: How do you change the look of the ion-range knob and track with CSS?

Use the knob-size, knob-background and bar-height variables on `ion-range` to change the size and colors. You can also target the `knob` part with `::part(knob)`, which is useful when a variable does not reach the detail you need. Use the bar-background-active variable to change the filled part of the track.

```scss
ion-range {
  --knob-size: 28px;
  --bar-height: 6px;
  --bar-background-active: var(--ion-color-success);
}
```

## 67: How do you build a picker with ion-picker and ion-picker-column?

Put one or more `ion-picker-column` elements inside `ion-picker`. Each column holds `ion-picker-column-option` elements, and the `value` property on the column sets the selected option. The legacy picker controller was removed in Ionic 9, so you show the new picker in an `ion-modal` or a similar overlay.

```html
<ion-picker>
  <ion-picker-column
    [value]="size()"
    (ionChange)="size.set($event.detail.value)"
  >
    <ion-picker-column-option value="S">Small</ion-picker-column-option>
    <ion-picker-column-option value="M">Medium</ion-picker-column-option>
    <ion-picker-column-option value="L">Large</ion-picker-column-option>
  </ion-picker-column>
</ion-picker>
```

## 68: How do you read the selected value from an ion-picker-column?

The `ionChange` event on `ion-picker-column` fires when the user scrolls to a different option. Its detail value holds the value of the new option. The event does not fire when you set the `value` property in code, so update your own state from the detail and do not expect a second event.

## 69: How do you disable one option in an ion-picker-column?

Set the `disabled` property on the `ion-picker-column-option`. The user can see the option, but cannot scroll to it or select it. Use it for values that are not allowed at the moment, such as a time slot that is already booked.

## 70: What do the prefix and suffix slots on ion-picker-column do?

The prefix slot sits before the column's options and the suffix slot sits after them, in the same column. Use them for a unit label, such as "kg" after a weight column, or a short word before a number. They do not scroll with the options, so the label stays put.

## 71: How do the four ion-select interface values differ?

The alert interface opens a popup with radio or checkbox choices and is the default. The action-sheet interface opens a list from the bottom of the screen, which suits short choices on a phone. The popover interface opens next to the control, which fits tablets and the web. The modal interface opens a full overlay, which handles long lists and search.

## 72: How do you pass options such as a header to the ion-select interface?

Use the `interfaceOptions` property. It takes an object with the options for the chosen interface, such as header for an alert or a title for an action sheet. Note that `interfaceOptions` does not override the inputs or buttons of an alert, so set those through the alert itself if you need them.

```html
<ion-select
  label="Language"
  interface="alert"
  [interfaceOptions]="{ header: 'Choose a language' }"
>
  <ion-select-option value="en">English</ion-select-option>
  <ion-select-option value="fr">French</ion-select-option>
</ion-select>
```

## 73: What does the ionChange event on ion-select report, and when does it fire?

The `ionChange` event fires after the user confirms a new choice. Its detail value holds the value of the selected `ion-select-option`, or an array when multiple is true. The `ionCancel` event fires when the user closes the picker without a change, and `ionDismiss` fires after the interface closes.

## 74: How do you use compare-with on ion-select when the values are objects?

By default, `ion-select` matches options by strict equality, so two different objects with the same data do not match. Set `compare-with` to a function that receives two values and returns true when they are equal. You can also pass the name of a property, such as "id", to compare on that property.

```ts
import { Component, signal } from "@angular/core";
import { IonSelect, IonSelectOption } from "@ionic/angular";

type Team = { id: number; name: string };

@Component({
  selector: "app-team-picker",
  imports: [IonSelect, IonSelectOption],
  template: `
    <ion-select label="Team" [compareWith]="sameTeam" [value]="team()">
      @for (t of teams; track t.id) {
        <ion-select-option [value]="t">{{ t.name }}</ion-select-option>
      }
    </ion-select>
  `,
})
export class TeamPickerComponent {
  teams: Team[] = [
    { id: 1, name: "Core" },
    { id: 2, name: "Web" },
  ];
  team = signal<Team | null>(null);
  sameTeam = (a: Team, b: Team) => a?.id === b?.id;
}
```

## 75: How do the label, label-placement and helper-text properties on ion-select work together?

The `label` property sets the field name, and `label-placement` decides where it sits relative to the value. The `helper-text` property shows a hint under the control, and `error-text` replaces it with an error message when the control is invalid. The `placeholder` property shows text when no value is selected. Use all four together so the field reads the same on phones and on the web.

## 76: How do you use ion-segment-view with ion-segment-content?

`ion-segment-view` holds one `ion-segment-content` for each segment button. The segment and the view share state through the value of the `ion-segment`, and swiping the view changes the active segment. Put the view directly under the segment, so the two stay in step. Each content panel has its own markup and scroll position.

```html
<ion-segment [value]="tab()" (ionChange)="tab.set($event.detail.value)">
  <ion-segment-button value="open"
    ><ion-label>Open</ion-label></ion-segment-button
  >
  <ion-segment-button value="closed"
    ><ion-label>Closed</ion-label></ion-segment-button
  >
</ion-segment>
<ion-segment-view (ionSegmentViewScroll)="onScroll($event)">
  <ion-segment-content id="open">Open tickets</ion-segment-content>
  <ion-segment-content id="closed">Closed tickets</ion-segment-content>
</ion-segment-view>
```

## 77: What does the ionSegmentViewScroll event give you, and when should you use it?

The `ionSegmentViewScroll` event fires while the user drags the segment view from one content panel to the next. Its detail gives the scroll ratio between the panels, so you can move a highlight bar in step with the swipe. Use it for a custom indicator. For a simple tab change, listen to the segment's `ionChange` event instead.

## 78: How do you turn off the swipe gesture on ion-segment-view?

Set `swipe-gesture` to false on the `ion-segment-view`. The panels then change only when the user taps a segment button. The default is true. Turn it off when the panels hold a horizontal control, such as a carousel or a slider, and a swipe would change the segment by mistake.

## 79: What does the scrollable property on ion-segment do?

Setting scrollable to true lets the buttons overflow the segment, so the user can swipe to reach the hidden ones. It is false by default. When scrollable is true, dragging the indicator between buttons is turned off, so the swipe gesture does not fight with the scroll. Use it for long lists of filters.

## 80: What does swipe-gesture on ion-segment do, and how does it differ from the one on ion-segment-view?

On `ion-segment`, `swipe-gesture` lets the user swipe across the buttons to activate them, and it is true by default. On `ion-segment-view`, the same property lets the user swipe between the content panels. Each one is turned off on its own element, so you can keep the segment swipe and turn off the view swipe, or the other way round.

## 81: Why is select-on-focus useful on ion-segment?

With `select-on-focus` set to true, a button becomes selected as soon as it gets keyboard focus. The default is false, so the user must press Enter or Space to select it. The false setting is better when focus moves through the buttons quickly, and true is useful for a simple keyboard picker with few options.

## 82: How do you style the active segment indicator with CSS variables?

The indicator-color and indicator-height variables set the color and thickness of the line under the active button. The `indicator-background` variable sets the fill of the indicator background. Use the `--color-checked` variable to set the text color of the active button, which keeps the label readable when you change the indicator.

```scss
ion-segment {
  --indicator-color: var(--ion-color-tertiary);
  --indicator-height: 3px;
}

ion-segment-button {
  --color-checked: var(--ion-color-tertiary);
}
```

## 83: What do the bottom and top slots on ion-tabs hold, and when would you use each?

`ion-tabs` has a default slot for the router outlet, and the bottom and top slots sit around it. Put an `ion-tab-bar` in the `bottom` slot for the usual app navigation at the foot of the screen. The top slot suits a header bar that stays on every tab. Keep the tab bar inside `ion-tabs` so the tabs can read the selected tab from the route.

## 84: How do you listen for tab changes with ionTabsWillChange and ionTabsDidChange?

The `ionTabsWillChange` event fires before the active tab changes, and `ionTabsDidChange` fires after the switch is complete. Use the will event to save form data or stop a timer, and the did event to start work for the new tab. Both events are on `ion-tabs` and carry the tab name in their detail.

```html
<ion-tabs (ionTabsDidChange)="onTabChanged($event)">
  <ion-tab-bar slot="bottom">
    <ion-tab-button tab="inbox"><ion-label>Inbox</ion-label></ion-tab-button>
    <ion-tab-button tab="sent"><ion-label>Sent</ion-label></ion-tab-button>
  </ion-tab-bar>
</ion-tabs>
```

## 85: How do the getTab, getSelected and select methods on ion-tabs work?

The `getSelected` method returns the name of the active tab. The `getTab` method takes a tab name and returns the `ion-tab` element, so you can call its methods. The `select` method switches to a named tab from code, for example after a push notification. Call them on the `ion-tabs` element through a template reference.

## 86: What does translucent on ion-tab-bar do, and when should you leave it off?

Setting translucent to true makes the tab bar partly see-through with a blur behind it, and it is false by default. The effect looks good on `iOS` over image content. Leave it off on a tab bar that sits over busy text, because the content can show through and reduce readability.

## 87: How do you use the activated property to control a speed dial?

Bind activated on `ion-fab` to a signal. When it is true, the main button shows a close icon and the `ion-fab-list` items appear. Set it back to false when the user taps an action, so the list closes after the choice. Listen for the activated state changes if you need the speed dial to close on an outside tap.

```ts
import { Component, signal } from "@angular/core";
import { IonFab, IonFabButton, IonFabList, IonIcon } from "@ionic/angular";

@Component({
  selector: "app-speed-dial",
  imports: [IonFab, IonFabButton, IonFabList, IonIcon],
  template: `
    <ion-fab
      [activated]="open()"
      vertical="bottom"
      horizontal="end"
      slot="fixed"
    >
      <ion-fab-button (click)="open.set(!open())"
        ><ion-icon name="add"></ion-icon
      ></ion-fab-button>
      <ion-fab-list side="top">
        <ion-fab-button (click)="open.set(false)"
          ><ion-icon name="create"></ion-icon
        ></ion-fab-button>
      </ion-fab-list>
    </ion-fab>
  `,
})
export class SpeedDialComponent {
  open = signal(false);
}
```

## 88: How do you close an ion-fab from code, and what is the close method for?

Call the `close` method on the `ion-fab` element to collapse the speed dial. It has the same effect as setting activated to false, but it is handy when you have a template reference and no signal. Use it after an action runs, or when the user scrolls the page and the list should fold away.

## 89: How do you use the show property and the animated property on ion-fab-button together?

Set show to true when the page has data to act on, and it animates the button in. The `show` property is false by default, so a fab stays hidden until you set it. The `animated` property on the same button controls whether that transition plays, and it is true by default.

## 90: How do pullMin, pullMax and pullFactor work on ion-refresher?

The `pullMin` property sets the distance the user must pull before the refresher enters the refreshing state, and its default is 60. The `pullMax` property sets the furthest the user can pull, and its default is `pullMin` plus 60. The `pullFactor` property scales how far the content moves for each pixel of pull, with a default of 1.

## 91: What are the ionPull, ionStart and ionRefresh events on ion-refresher?

The `ionStart` event fires when the user begins to pull. The `ionPull` event fires while the user keeps pulling, and `ionPullStart` and `ionPullEnd` fire at the start and end of the pull. The `ionRefresh` event fires when the pull passes `pullMin` and the user releases. Call the `complete` method when your data has loaded, or the refresher keeps spinning.

```ts
import { Component, inject } from "@angular/core";
import {
  IonRefresher,
  IonRefresherContent,
  IonContent,
  IonList,
  IonItem,
  IonLabel,
} from "@ionic/angular";
import type { RefresherCustomEvent } from "@ionic/angular";
import { TicketsService } from "./tickets.service";

@Component({
  selector: "app-ticket-list",
  imports: [
    IonRefresher,
    IonRefresherContent,
    IonContent,
    IonList,
    IonItem,
    IonLabel,
  ],
  template: `
    <ion-content>
      <ion-refresher slot="fixed" (ionRefresh)="refresh($event)">
        <ion-refresher-content></ion-refresher-content>
      </ion-refresher>
    </ion-content>
  `,
})
export class TicketListComponent {
  private tickets = inject(TicketsService);

  async refresh(event: RefresherCustomEvent) {
    await this.tickets.reload();
    event.target.complete();
  }
}
```

## 92: What does getProgress on ion-refresher return?

The `getProgress` method returns a promise with a number from 0 to 1 that shows how far the user has pulled. A value of 1 means the pull has passed the `pullMin` distance. Use it to drive a custom indicator, such as a rotating icon that fills as the user pulls.

## 93: How do you handle a reorder with ionItemReorder on ion-reorder-group?

The `ionItemReorder` event fires when the user drops an item in a new place. The event detail has the from and to indexes and a `complete` method. Call event.detail.complete() to apply the move to the array, passing the reordered array instead of relying on the index math. Without a call to complete, the list stays in the wrong order.

```ts
import { Component, signal } from "@angular/core";
import type { ItemReorderCustomEvent } from "@ionic/angular";

@Component({
  selector: "app-task-order",
  template: `
    <ion-reorder-group [disabled]="false" (ionItemReorder)="onReorder($event)">
      @for (task of tasks(); track task.id) {
        <ion-item
          ><ion-label>{{ task.title }}</ion-label
          ><ion-reorder slot="end"></ion-reorder
        ></ion-item>
      }
    </ion-reorder-group>
  `,
})
export class TaskOrderComponent {
  tasks = signal([
    { id: 1, title: "Plan" },
    { id: 2, title: "Build" },
    { id: 3, title: "Ship" },
  ]);

  onReorder(event: ItemReorderCustomEvent) {
    this.tasks.update((items) => event.detail.complete(items));
  }
}
```

## 94: What does complete(false) do on the reorder event, and when do you use it?

When you call complete with no arguments or with true, the item stays where the user dropped it. Calling complete(false) makes the item bounce back to its original spot. Use false when the move is not allowed, such as a row that must stay at the top, or when the server rejects the change.

## 95: How do you open and close an ion-item-sliding row from code?

Get a template reference to the `ion-item-sliding` and call its `open` method with the side you want to reveal, or call close to shut it. The `closeOpened` method closes whichever row is open, and `getOpenAmount` returns how far it is open. These methods are async and return promises, so await them if you need the row closed before the next step.

## 96: What does the expandable property on ion-item-option do?

Setting expandable to true lets the user swipe the option past a threshold, and the option fills the whole row as a single action. The default is false. Use it for a single destructive action, such as delete, so the user does not have to tap a second button after swiping.

## 97: How do you close all open sliding items in a list at once?

Call the `closeSlidingItems` method on the `ion-list` element. It closes every `ion-item-sliding` inside that list. Call it when the user starts scrolling or taps outside the list, so a row does not stay open after the user moves on.

## 98: What does heading-level on ion-accordion-group do for accessibility?

The `headingLevel` property sets the heading level of each accordion header, such as 2 or 3, and exposes it to assistive technology. When the header is an `ion-item`, the heading wraps the button that opens the section. Screen reader users can then jump between sections with heading navigation, which a plain list of buttons does not allow.

## 99: How do you control how many breadcrumbs stay visible before the ellipsis?

Use the `itemsBeforeCollapse` and `itemsAfterCollapse` properties on `ion-breadcrumbs`. Their defaults are 1 each. When the number of items is more than `maxItems`, the items in the middle collapse into an ellipsis. Set these to keep the first and last few levels visible for a deep folder path.

## 100: How do you submit a one-time code entered in ion-input-otp?

Listen for the `ionComplete` event, which fires once every box has a value. Read the value from the event detail and send it to your verification method. Use `inputLabelFormatter` to set the accessible names of the boxes, and use the `separators` property to show a gap after the third box for a visual split.

```ts
import { Component, inject, signal } from "@angular/core";
import { IonInputOtp } from "@ionic/angular";
import type { InputOtpCustomEvent } from "@ionic/angular";
import { AuthService } from "./auth.service";

@Component({
  selector: "app-verify-code",
  imports: [IonInputOtp],
  template: `
    <ion-input-otp
      [length]="6"
      separators="3"
      (ionComplete)="verify($event)"
    ></ion-input-otp>
  `,
})
export class VerifyCodeComponent {
  private auth = inject(AuthService);
  status = signal<"idle" | "ok" | "failed">("idle");

  async verify(event: InputOtpCustomEvent) {
    const code = event.detail.value;
    if (!code) return;
    this.status.set((await this.auth.verifyCode(code)) ? "ok" : "failed");
  }
}
```

# Advanced Questions (101-150)

## 101: How does @ionic/angular wrap the @ionic/core web components for Angular?

The Angular package provides a directive or component class for each Ionic element, such as `IonDatetime` for `ion-datetime`. The class copies Angular inputs onto the element's properties and exposes the element's DOM events as Angular outputs through `proxyOutputs`. The proxy writes properties and calls element methods inside `runOutsideAngular`, so those writes do not start change detection by themselves. Bound template events still update the view as usual.

## 102: What styling routes does an Ionic component offer when its markup is in a shadow root?

A selector such as `ion-item` .inner cannot reach the internal markup, because the shadow root hides it. An Ionic component exposes three public routes instead: CSS variables that the component reads, named parts that you target with `::part()`, and slots that take your own markup. Use these three before you write any selector into the internals. The parts and variables are listed in the component's API docs.

## 103: How do you style one day in ion-datetime without touching the other days?

The `calendar-day` part names each day cell, and the modifiers `calendar-day` today and `calendar-day` active style the current day and the selected day. Use the `::part()` selector with the modifier words, separated by spaces, exactly as the docs list them. Target the part on the `ion-datetime` element, because the part does not exist outside it.

```scss
ion-datetime::part(calendar-day today) {
  border: 1px solid var(--ion-color-primary);
  border-radius: 50%;
}

ion-datetime::part(calendar-day active) {
  background: var(--ion-color-primary);
  color: #fff;
}
```

## 104: How do the dual-knob parts on ion-range differ from the single-knob parts?

A single knob uses the knob and bar parts. With `dualKnobs` set, the component renders two knobs, and the parts are named `knob-a` and `knob-b`, or `knob-lower` and `knob-upper`. The matching pin parts and the `bar-active` part follow the same naming. Style both knobs with one rule when they should match, because a rule that only targets `knob-a` leaves `knob-b` with the default look.

```scss
ion-range::part(knob-lower),
ion-range::part(knob-upper) {
  box-shadow: 0 0 0 4px rgba(0, 0, 0, 0.08);
}
```

## 105: Why does changing presentation on ion-datetime change which parts exist?

The presentation value decides which picker UI renders. A "date" or "date-time" presentation with the calendar uses the `calendar-day`, `calendar-header` and navigation parts, while the wheel presentations use the wheel and `wheel-item` parts instead. The time, month, month-year and year presentations always use wheels, so calendar styles do nothing there. Style each presentation you ship, because a rule for one set of parts has no effect on the other.

## 106: How do locale and formatOptions change the text that ion-datetime shows?

The `locale` property sets a language tag, such as "ar-EG" or "ja-JP", which controls month names, weekday names and numerals. The `formatOptions` property passes Intl options to the date formatting, so you can change how the month and weekday are written. The exact text depends on the Intl data in the user's browser or webview, so test the output on each target device.

## 107: How would you build a date range picker from two ion-datetime elements?

Bind the start and end values to signals, and set the min property on the end picker to the start value so the end picker cannot pick an earlier day. Use `isDateEnabled` when a rule disables some days, and use `highlightedDates` to color the days in the range. Keep the two values in signals, so a change to the start moves the minimum of the end picker without a reset.

```ts
import { Component, computed, signal } from "@angular/core";
import { IonDatetime } from "@ionic/angular";

@Component({
  selector: "app-date-range",
  imports: [IonDatetime],
  template: `
    <ion-datetime
      presentation="date"
      [value]="start()"
      (ionChange)="start.set($event.detail.value)"
    ></ion-datetime>
    <ion-datetime
      presentation="date"
      [min]="start()"
      [value]="end()"
      (ionChange)="end.set($event.detail.value)"
    ></ion-datetime>
  `,
})
export class DateRangeComponent {
  start = signal<string | null>(null);
  end = signal<string | null>(null);
  valid = computed(
    () => !this.start() || !this.end() || this.end()! >= this.start()!,
  );
}
```

## 108: What time zone risks come with the ion-datetime value?

The value is an ISO 8601 string, and the picker shows the date and time that the string holds, without converting it to a zone. A string with no offset can be read in a different zone on the server or a second device. Store the value the way the user chose it, and convert on the server only when an event must happen at one exact instant for everyone.

## 109: How do you unit test that an ion-select change updates your state?

Create the component in a TestBed, then dispatch a CustomEvent named `ionChange` on the `ion-select` with the detail set to the new value. The overlay is not opened, so the test does not need the real picker UI. Check the signal or form control that holds the value after the event.

```ts
import { TestBed } from "@angular/core/testing";
import { SelectTestComponent } from "./select-test.component";

it("stores the chosen country", () => {
  const fixture = TestBed.createComponent(SelectTestComponent);
  fixture.detectChanges();
  const select = fixture.nativeElement.querySelector("ion-select");
  select.dispatchEvent(
    new CustomEvent("ionChange", { detail: { value: "de" } }),
  );
  fixture.detectChanges();
  expect(fixture.componentInstance.country()).toBe("de");
});
```

## 110: How do you test the handler of ion-reorder-group without dragging?

Simulated pointer drags need a real layout, so unit tests should not try them. Dispatch an `ionItemReorder` event whose detail has a complete function that you spy on, and call your handler with it. Check that your handler passes the reordered array to complete. Cover the drag gesture itself in an end-to-end test on a browser.

## 111: How do you write an end-to-end test that picks a date in ion-datetime?

Use role-based locators for the parts the user sees, such as a button named Done, so the test does not depend on the internal markup. Playwright locators pierce open shadow roots, so the calendar buttons are reachable from the page. Wait for the value to appear in your app, rather than sleeping for a fixed time.

```ts
import { test, expect } from "@playwright/test";

test("saves the chosen visit date", async ({ page }) => {
  await page.goto("/visit");
  await page.getByRole("button", { name: "Done" }).click();
  await expect(page.getByTestId("visit-date")).not.toBeEmpty();
});
```

## 112: How do you make ion-segment and ion-segment-button usable from the keyboard?

Each `ion-segment-button` is a focusable control, so give it a text label with `ion-label`, because an icon alone gives no name to a screen reader. The `select-on-focus` property on `ion-segment` decides whether focus alone selects a button, and its default is false. Keep it false when focus moves quickly, and set it true only for a short list where focus should select.

## 113: What accessibility checks do you run on ion-range?

Give the slider a name with the `label` property or an `ion-label` in the `label` slot, so the control is not anonymous. Set min, max and step to the real units, because a range from 0 to 1 with a step of 0.01 is slow to use with a keyboard. Show the current value as text next to the slider, since the pin bubble only appears while the knob is pressed.

## 114: How do you make ion-input-otp readable for screen reader users?

The `inputLabelFormatter` callback sets the accessible name of each box. Its default gives "Input 1 of 4" or "PIN 1 of 4" when an aria-label is set, so replace it with a clear phrase for your code. Show the `errorText` or `helperText` property below the boxes, so the message comes after the boxes in reading order. Do not rely on color alone to show an error.

```ts
import { Component } from "@angular/core";
import { IonInputOtp } from "@ionic/angular";

@Component({
  selector: "app-pin",
  imports: [IonInputOtp],
  template: `<ion-input-otp
    [length]="6"
    [inputLabelFormatter]="label"
    errorText="Enter all six digits"
  ></ion-input-otp>`,
})
export class PinComponent {
  label = (index: number, length: number) => `Digit ${index + 1} of ${length}`;
}
```

## 115: How do you build a custom swipe action with ion-item-sliding?

Use the `open` method with the side you want to reveal, and listen to `ionDrag` while the user is dragging. The `getOpenAmount` method returns how far the row is open, which you can read from the event handler when you need the number. Keep the `ionDrag` handler cheap, because the event fires for each movement of the drag.

## 116: When does an ion-item-sliding row fight a horizontal scroll on the same screen?

Sliding and horizontal scrolling both respond to a sideways drag. A sliding list inside an `ion-segment-view`, which uses its own swipe to change panels, can start a panel change when the user meant to slide a row. Turn off the outer swipe with the `swipe-gesture` property on the `ion-segment-view` for that screen. You can also keep sliding rows out of horizontal scrollers.

```html
<ion-segment-view [swipeGesture]="false">
  <ion-segment-content id="inbox">
    <ion-list>
      <ion-item-sliding
        ><ion-item>Invoice 42</ion-item>
        <ion-item-options side="end"
          ><ion-item-option color="danger"
            >Delete</ion-item-option
          ></ion-item-options
        >
      </ion-item-sliding>
    </ion-list>
  </ion-segment-content>
</ion-segment-view>
```

## 117: What makes an ion-reorder-group slow with hundreds of rows?

Each `ion-item` and its `ion-reorder` handle is a live component, so a long list adds layout and paint work during each drag frame. Keep the row template small and avoid nested Angular components inside each row. Use Angular's @for with a track expression on a stable id, so the list does not rebuild its DOM after each reorder.

```html
@for (task of tasks(); track task.id) {
<ion-item>
  <ion-label>{{ task.title }}</ion-label>
  <ion-reorder slot="end"></ion-reorder>
</ion-item>
}
```

## 118: What do ionReorderStart, ionReorderMove and ionReorderEnd tell you that ionItemReorder does not?

The start, move and end events describe the drag while it happens, so they suit a live effect such as a shadow under the moving row. The `ionItemReorder` event carries the from and to indexes, and its `complete` method is the step that applies the move. A move is final only after complete runs, so do the state change in the `ionItemReorder` handler, not the move handler.

## 119: How do you keep the ion-refresher from spinning forever when a request fails?

Call complete in a finally block, so the refresher leaves the refreshing state on success and on error. The `ionRefresh` event fires whether the request will work or not. Show the error in your own UI, because the refresher only manages its spinner, and it does not report failures.

```ts
import { Component, inject, signal } from "@angular/core";
import type { RefresherCustomEvent } from "@ionic/angular";
import { TicketsService } from "./tickets.service";

@Component({
  selector: "app-ticket-list",
  template: `<ion-refresher slot="fixed" (ionRefresh)="refresh($event)"
    ><ion-refresher-content></ion-refresher-content
  ></ion-refresher>`,
})
export class TicketListComponent {
  private tickets = inject(TicketsService);
  error = signal<string | null>(null);

  async refresh(event: RefresherCustomEvent) {
    try {
      await this.tickets.reload();
      this.error.set(null);
    } catch {
      this.error.set("Could not refresh. Try again.");
    } finally {
      event.target.complete();
    }
  }
}
```

## 120: What is the difference between pullingIcon and refreshingSpinner on ion-refresher-content?

The `pullingIcon` and `pullingText` properties show the icon and text while the user drags down. The `refreshingSpinner` and `refreshingText` properties show the spinner and text while the refresh runs. The spinner value uses the same type as the spinner names in `ion-spinner`. Keep the two looks similar, so the switch at the end of the pull does not look like a jump.

## 121: How do you place an ion-fab above a footer and the keyboard?

Set slot="fixed" on the `ion-fab` so it stays outside the scrolling content, then set the vertical and `horizontal` properties for its anchor. Use the `edge` property when the button sits at the screen edge, because it removes the normal margin. Offset the button by the footer height with CSS, and test with the keyboard open, since the footer and the fab move when it appears.

```html
<ion-fab slot="fixed" vertical="bottom" horizontal="end" class="above-footer">
  <ion-fab-button><ion-icon name="add"></ion-icon></ion-fab-button>
</ion-fab>
```

## 122: How do the ion-col breakpoint properties pick a layout at each width?

Each `ion-col` property takes a breakpoint suffix, such as `size-md` or `offset-lg`, and the breakpoints are xs, sm, md, lg and xl. A value applies at its breakpoint and every larger one, so a column with size="12" `size-md`="6" stacks on a phone and sits two to a row on a tablet. Set the smallest screen value first, and add the larger ones only where the layout changes.

## 123: How do you avoid layout shift in an ion-grid while data loads?

Reserve each column's height before the data arrives, with a fixed height, a min-height or an `ion-skeleton-text` placeholder. Give images inside an `ion-col` a width and height, so the row does not grow when the image loads. The `fixed` property on `ion-grid` also keeps the width stable on wide screens.

## 124: How would you wrap ion-datetime in a typed component that works with signals?

Write a standalone component with an input for a Date or null, and an output that emits a Date. Convert between the ISO string and the Date object in that one component, so the rest of the app never reads the raw string. Keep the presentation, min and max as inputs, so the parent can change them without rebuilding the picker.

```ts
import { Component, input, output } from "@angular/core";
import { IonDatetime } from "@ionic/angular";

@Component({
  selector: "app-date-field",
  imports: [IonDatetime],
  template: `<ion-datetime
    [value]="iso()"
    [min]="minIso()"
    (ionChange)="onChange($event.detail.value)"
  ></ion-datetime>`,
})
export class DateFieldComponent {
  value = input<Date | null>(null);
  minIso = input<string | null>(null);
  changed = output<Date>();

  iso() {
    return this.value()?.toISOString() ?? null;
  }

  onChange(iso: string | string[] | null) {
    if (typeof iso === "string") this.changed.emit(new Date(iso));
  }
}
```

## 125: Which event does each Ionic form control use when Angular forms update its value?

Ionic's Angular package adds value accessors that listen to one event per control. `ion-toggle` and `ion-checkbox` use `ionChange`, and so do `ion-select`, `ion-radio-group`, `ion-segment` and `ion-datetime`. `ion-range`, `ion-input` (text and number), `ion-input-otp`, `ion-textarea` and `ion-searchbar` use `ionInput`, so the form value changes on every movement of the knob or keystroke. Choose the control by its event when you need to debounce or validate a value.

```ts
import { Component } from "@angular/core";
import { FormControl, ReactiveFormsModule } from "@angular/forms";
import { IonRange, IonToggle } from "@ionic/angular";

@Component({
  selector: "app-prefs",
  imports: [ReactiveFormsModule, IonRange, IonToggle],
  template: `
    <ion-toggle [formControl]="notify">Notify me</ion-toggle>
    <ion-range [formControl]="volume" [min]="0" [max]="10"></ion-range>
  `,
})
export class PrefsComponent {
  notify = new FormControl(true, { nonNullable: true });
  volume = new FormControl(5, { nonNullable: true });
}
```

## 126: How do the Ionic color names reach a component through CSS variables?

The global stylesheet defines each color name, such as primary or success, as CSS variables like `--ion-color-primary` and a matching `--ion-color-primary-rgb`. A component reads those variables for its fills and text. The `color` property on a component adds a class that selects the matching variables, so one change in the global stylesheet updates every component. Use the rgb variant when you need a transparent tint in your own CSS.

```scss
ion-range {
  --bar-background-active: var(--ion-color-success);
}

.soft-panel {
  background: rgba(var(--ion-color-primary-rgb), 0.08);
}
```

## 127: How do you apply a theme to one page without changing the whole app?

Add a class to the `ion-content` or a wrapper, and set the CSS variables under that class. Each component inherits variables from its ancestors, so the change reaches only the components inside that page. Setting variables on :root instead changes every page, including the menu and tab bar.

```scss
.checkout-theme {
  --ion-color-primary: #1b5e20;
  --ion-color-primary-rgb: 27, 94, 32;
}
```

```html
<ion-content class="checkout-theme">
  <ion-button expand="block">Pay now</ion-button>
</ion-content>
```

## 128: How does the mode property change a shared control?

Ionic chooses ios or md from the platform, so the same markup gets different spacing, indicators and fonts on each platform. The `mode` property on a single element overrides that choice. Use the override for one control that must match a fixed design, such as an `ion-segment` that uses the `iOS` indicator everywhere. Test every mode you ship, because a variable that works in one mode can have no effect in the other.

## 129: Why does a CSS rule sometimes not change an Ionic component?

The most common cause is the shadow DOM boundary. A selector such as `ion-item` .inner matches nothing, because .inner sits inside the shadow root. Use a documented part, such as `ion-item``::part(inner)`, or a documented CSS variable instead. A variable that the component does not read has no effect, so check the component's CSS variable list before you write a selector.

```scss
ion-item::part(inner) {
  padding-inline-start: 0;
}

ion-item {
  --padding-start: 0;
}
```

## 130: How do you keep custom CSS from breaking the Ionic color variables?

Build your own colors from the Ionic variables instead of hard-coded hex values, so a palette change reaches your styles too. A fixed color stays the same when the user switches themes, and it can lose contrast against the component background. Keep all overrides in one stylesheet, so the palette is easy to review.

## 131: How do the lines and inset properties behave when a list sits inside an ion-card?

The lines and `inset` properties belong to `ion-list`, and they control the dividers and the rounded edges of the rows inside it. An `ion-card` draws its own border and padding, so an inset list inside a card shows two frames. Keep one container for the frame, and set lines to "none" on the inner list so the rows do not draw a second set of dividers.

## 132: How do the indicator parts and transition variables on ion-segment-button control the active indicator?

The `indicator` part is the moving bar under the active button, and `indicator-background` is the surface behind it. The `--indicator-transition` variable sets the timing of the slide, and `--indicator-transform` sets the transform used for it. Override these in a scoped rule to make the indicator slower or to change its shape, and keep the transition short on low-end devices.

```scss
ion-segment-button::part(indicator) {
  border-radius: 999px;
}

ion-segment-button {
  --indicator-transition: transform 150ms ease-out;
}
```

## 133: How do you keep an ion-segment value in sync with a query parameter?

Read the query parameter when the component starts, and set it as the initial segment value. Write the parameter back with the router when `ionChange` fires, using `replaceUrl` so the back button is not filled with each change. Setting the value before the view is shown means the first paint uses the correct segment.

```ts
import { Component, inject, signal } from "@angular/core";
import { ActivatedRoute, Router } from "@angular/router";
import { IonSegment, IonSegmentButton, IonLabel } from "@ionic/angular";

@Component({
  selector: "app-orders",
  imports: [IonSegment, IonSegmentButton, IonLabel],
  template: `
    <ion-segment
      [value]="filter()"
      (ionChange)="setFilter($event.detail.value)"
    >
      <ion-segment-button value="all"
        ><ion-label>All</ion-label></ion-segment-button
      >
      <ion-segment-button value="open"
        ><ion-label>Open</ion-label></ion-segment-button
      >
    </ion-segment>
  `,
})
export class OrdersComponent {
  private route = inject(ActivatedRoute);
  private router = inject(Router);
  filter = signal(this.route.snapshot.queryParamMap.get("filter") ?? "all");

  setFilter(value: string) {
    this.filter.set(value);
    this.router.navigate([], {
      queryParams: { filter: value },
      replaceUrl: true,
    });
  }
}
```

## 134: When would you use the expanded-icon and toggle-icon properties on ion-select?

The `toggle-icon` property sets the icon at the end of the closed select, and `expanded-icon` sets the icon while the list is open. Use them to match the icon style of the rest of the form, for example a chevron in one app and a custom glyph in another. They change the look only, so keep the interface and the label as they are.

```html
<ion-select
  label="Plan"
  toggle-icon="chevronDown"
  expanded-icon="chevronUp"
  [value]="plan()"
>
  <ion-select-option value="basic">Basic</ion-select-option>
  <ion-select-option value="pro">Pro</ion-select-option>
</ion-select>
```

## 135: How do you check which tab is selected in a test that covers ion-tabs routing?

Navigate to the tab route in the test, then await the navigation promise before the assertion. Read the selected tab with the `getSelected` method on the `ion-tabs` element, which returns the tab name. Test the route and the tab name, and skip the visual state, since the tab bar updates after the change and the markup differs by mode.

## 136: What does a long list of ion-item-sliding rows cost the page?

Each sliding row sets up its own gesture, so a list with thousands of rows holds thousands of gesture listeners. Scrolling still works, but setup time and memory grow with the row count. Keep the sliding rows on screen with a virtual list, and call `closeSlidingItems` on the `ion-list` when the data changes, so no stale row stays open.

## 137: How do you stop a pull to refresh and infinite scroll from loading the same page twice?

Keep one loading flag in a service, and skip the next page request while the flag is set. Call complete on the `ion-refresher` and the `ion-infinite-scroll` element once each request ends, on success and on failure alike. Without the flag, a pull during an infinite scroll load starts a second request for the same rows.

## 138: How do you let the user cancel a date change in an ion-datetime without saving it?

Keep the picker value in a draft signal, and copy it into the real state only when the user taps Done. The `showDefaultButtons` property adds the Cancel and Done buttons, and the `cancel` method closes the picker without saving. The `ionChange` event fires while the user scrolls, so do not treat it as a final choice.

## 139: Why would you debounce ionInput on ion-range, and what does the debounce property do?

The `ionInput` event fires continuously while the knob moves, so a request on every event floods the server. The `debounce` property on `ion-range` sets the wait in milliseconds before `ionInput` fires, so the handler runs after the drag slows down. Send the request from `ionChange` instead when you only need the final value, since `ionChange` fires when the user releases the knob or uses the arrow keys.

```html
<ion-range
  [debounce]="300"
  (ionInput)="preview($event.detail.value)"
  (ionChange)="save($event.detail.value)"
></ion-range>
```

## 140: How do you choose between the alert interface and a custom modal form for a settings choice?

The alert interface suits two to five options the user picks once, and it matches the platform look with no extra code. A custom `ion-modal` form suits a choice that needs search, validation across several fields or several steps. Start with the alert, and move to a modal form when the list grows or the choice depends on other fields.

## 141: How do you keep an ion-datetime range in step when the other field changes?

Compute the min and max values from the other field, and bind them to the picker with min and max. When the start date moves past the end value, reset the end value in the same handler, so the picker does not show a date outside the new range. Use computed signals for the bounds, so the picker updates without a page reload.

```html
<ion-datetime
  presentation="date"
  [min]="start()"
  [value]="end()"
  (ionChange)="end.set($event.detail.value)"
></ion-datetime>
```

## 142: When does the animated property on ion-accordion-group hurt performance?

An accordion animates the height of its content when it opens and closes, so a long list inside it is measured and laid out on each toggle. On a low-end Android device with several hundred rows, the animation can stutter. Set animated to false for long content, or render the rows only after the section opens.

## 143: What do the outline and disabled properties do on ion-chip?

The `outline` property draws a border instead of a filled background, which suits filter tags that are not active. The `disabled` property stops the chip from being pressed and shows it dimmed. Use the same color on a group of chips so the set reads as one control.

```html
<ion-chip [outline]="!selected()" color="primary" [disabled]="locked()">
  <ion-label>Overdue</ion-label>
</ion-chip>
```

## 144: How do ion-input-otp's disabled and readonly properties differ?

The `disabled` property blocks focus and input, and the boxes look dimmed. The `readonly` property keeps the boxes focusable and shows the code, but the user cannot change it. Use disabled while a request runs, and readonly to show a code that was already accepted.

## 145: What is the ion-range event flow from a drag to a form value?

While the knob moves, `ionInput` fires with each new value, so use it for a live label. When the user releases the knob or uses the arrow keys, `ionChange` fires with the final value. Angular form bindings on `ion-range` use the `ionInput` event, so the form control value updates during the drag. Use `ionChange` on the element when you need to save only the final value.

## 146: How does content-id on an ion-segment-button link to an ion-segment-content?

The `content-id` property names the `ion-segment-content` that the button controls, so the two stay linked in an `ion-segment-view`. Keep each content id unique in the page, and match it to the button's value so you can find the right panel from either side. The link is what lets the view and the segment agree on the active panel.

```html
<ion-segment-button value="open" content-id="open-panel">
  <ion-label>Open</ion-label>
</ion-segment-button>
<ion-segment-view>
  <ion-segment-content id="open-panel">Open tickets</ion-segment-content>
</ion-segment-view>
```

## 147: How does the pullMin property affect a refresher on a device with a native spinner?

The `pullMin` property sets how far the user must pull before the refreshing state starts, and its default is 60. The docs note that `pullMin` does not apply when the refresher content uses a spinner for the native refresher, so tune the spinner's own pull behavior instead. Check the pull distance on a real phone, because the same value feels different at different screen densities.

## 148: How do the mode and layout choices affect a picker or a segment in a shared codebase?

Each mode draws the picker wheels, the segment indicator and the tab bar differently, so the same markup looks native on each platform. Check the spacing and touch targets in both modes, because a control that fits one design can be cramped in the other. Override the mode only for a control that must match a fixed design, and set layout on `ion-segment-button` when the icon and label must stack or sit side by side.

## 149: What does shadow DOM and CSS variable inheritance cost at render time?

Each Ionic component has its own shadow root, so the browser keeps a separate style scope for each one. CSS variables inherit down the tree, so a change to a variable on :root can force a style recalculation for every component. Set variables on the smallest element that needs them, and avoid changing a `root` variable during an animation.

## 150: How would you design an accessible settings screen with Ionic form controls?

Put the rows in an `ion-list` with the `inset` property, and give each control a visible `ion-label` so it has a name. Use `ion-toggle`, `ion-select` and `ion-range` with [`formControl`] bindings, and add `helperText` or `errorText` on each control that needs a hint. Test the form value and the save call in unit tests, and check the visual result on a device.
