# Angular CDK Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions about the Angular Component Dev Kit (CDK): 50 easy, 50 moderate and 50 advanced. The answers target `@angular/cdk` 22.3.x, which declares peer dependencies on Angular 22 and Angular 23. Angular Material components are covered in a separate file.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the Angular CDK?](#1-what-is-the-angular-cdk)
- [2: How is the CDK related to Angular Material?](#2-how-is-the-cdk-related-to-angular-material)
- [3: How do you add the CDK to an Angular project?](#3-how-do-you-add-the-cdk-to-an-angular-project)
- [4: Which Angular versions does @angular/cdk 22 support?](#4-which-angular-versions-does-angularcdk-22-support)
- [5: How do you import from the CDK?](#5-how-do-you-import-from-the-cdk)
- [6: Does the CDK still export NgModules?](#6-does-the-cdk-still-export-ngmodules)
- [7: What does the a11y entry point provide?](#7-what-does-the-a11y-entry-point-provide)
- [8: What does cdkTrapFocus do?](#8-what-does-cdktrapfocus-do)
- [9: How do you announce a message to screen reader users with LiveAnnouncer?](#9-how-do-you-announce-a-message-to-screen-reader-users-with-liveannouncer)
- [10: What does the cdkAriaLive directive do?](#10-what-does-the-cdkarialive-directive-do)
- [11: What does cdkMonitorElementFocus do?](#11-what-does-cdkmonitorelementfocus-do)
- [12: What is the Clipboard service?](#12-what-is-the-clipboard-service)
- [13: How do you copy text with the cdkCopyToClipboard directive?](#13-how-do-you-copy-text-with-the-cdkcopytoclipboard-directive)
- [14: What is the Directionality service and the dir directive for?](#14-what-is-the-directionality-service-and-the-dir-directive-for)
- [15: What does the platform entry point provide?](#15-what-does-the-platform-entry-point-provide)
- [16: What is BreakpointObserver?](#16-what-is-breakpointobserver)
- [17: What does the portal entry point do?](#17-what-does-the-portal-entry-point-do)
- [18: What is the overlay entry point?](#18-what-is-the-overlay-entry-point)
- [19: How do you open an overlay with the Overlay service?](#19-how-do-you-open-an-overlay-with-the-overlay-service)
- [20: What is cdkOverlayOrigin?](#20-what-is-cdkoverlayorigin)
- [21: What is cdkConnectedOverlay?](#21-what-is-cdkconnectedoverlay)
- [22: What does moveItemInArray do?](#22-what-does-moveiteminarray-do)
- [23: What is the table entry point?](#23-what-is-the-table-entry-point)
- [24: What is the tree entry point?](#24-what-is-the-tree-entry-point)
- [25: What does the stepper entry point provide?](#25-what-does-the-stepper-entry-point-provide)
- [26: What is the menu entry point?](#26-what-is-the-menu-entry-point)
- [27: How do you open a menu with cdkMenuTriggerFor?](#27-how-do-you-open-a-menu-with-cdkmenutriggerfor)
- [28: What is a menu bar in the CDK?](#28-what-is-a-menu-bar-in-the-cdk)
- [29: What is the listbox entry point?](#29-what-is-the-listbox-entry-point)
- [30: How do you allow multiple selections in a CDK listbox?](#30-how-do-you-allow-multiple-selections-in-a-cdk-listbox)
- [31: What is the accordion entry point?](#31-what-is-the-accordion-entry-point)
- [32: What does cdkVirtualScroll do?](#32-what-does-cdkvirtualscroll-do)
- [33: How do you set up a fixed-size virtual list?](#33-how-do-you-set-up-a-fixed-size-virtual-list)
- [34: What is the difference between *cdkVirtualFor and @for?](#34-what-is-the-difference-between-cdkvirtualfor-and-for)
- [35: What is the scrolling entry point beyond virtual scroll?](#35-what-is-the-scrolling-entry-point-beyond-virtual-scroll)
- [36: What does cdkScrollable do?](#36-what-does-cdkscrollable-do)
- [37: What is the drag-drop entry point?](#37-what-is-the-drag-drop-entry-point)
- [38: How do you make a sortable list with cdkDropList?](#38-how-do-you-make-a-sortable-list-with-cdkdroplist)
- [39: What does cdkDragHandle do?](#39-what-does-cdkdraghandle-do)
- [40: What is cdkDragPreview and cdkDragPlaceholder?](#40-what-is-cdkdragpreview-and-cdkdragplaceholder)
- [41: How does cdkDragData carry data between lists?](#41-how-does-cdkdragdata-carry-data-between-lists)
- [42: What does cdkDropListGroup do?](#42-what-does-cdkdroplistgroup-do)
- [43: What does transferArrayItem do?](#43-what-does-transferarrayitem-do)
- [44: What is the keycodes entry point?](#44-what-is-the-keycodes-entry-point)
- [45: What does the coercion entry point do?](#45-what-does-the-coercion-entry-point-do)
- [46: How do you include the CDK prebuilt CSS?](#46-how-do-you-include-the-cdk-prebuilt-css)
- [47: Does the CDK ship a theme?](#47-does-the-cdk-ship-a-theme)
- [48: What is the text-field entry point?](#48-what-is-the-text-field-entry-point)
- [49: What does cdkObserveContent do?](#49-what-does-cdkobservecontent-do)
- [50: What does the private entry point contain, and should you import it?](#50-what-does-the-private-entry-point-contain-and-should-you-import-it)

### Moderate Questions (51-100)

- [51: How do you open a dialog with the CDK Dialog service?](#51-how-do-you-open-a-dialog-with-the-cdk-dialog-service)
- [52: How do you pass data into a CDK dialog?](#52-how-do-you-pass-data-into-a-cdk-dialog)
- [53: How do you close a CDK dialog and return a value?](#53-how-do-you-close-a-cdk-dialog-and-return-a-value)
- [54: What dialog options control closing behavior?](#54-what-dialog-options-control-closing-behavior)
- [55: What is a DialogRef, and what does it expose?](#55-what-is-a-dialogref-and-what-does-it-expose)
- [56: How do you build a basic overlay with a global position?](#56-how-do-you-build-a-basic-overlay-with-a-global-position)
- [57: How do you position an overlay next to a trigger with FlexibleConnectedPositionStrategy?](#57-how-do-you-position-an-overlay-next-to-a-trigger-with-flexibleconnectedpositionstrategy)
- [58: Why do you need to dispose of an OverlayRef?](#58-why-do-you-need-to-dispose-of-an-overlayref)
- [59: What scroll strategies can an overlay use?](#59-what-scroll-strategies-can-an-overlay-use)
- [60: How do you use a portal to move content to another part of the DOM?](#60-how-do-you-use-a-portal-to-move-content-to-another-part-of-the-dom)
- [61: How do you create a sortable list with drag-drop and a signal?](#61-how-do-you-create-a-sortable-list-with-drag-drop-and-a-signal)
- [62: How do you move items between two drop lists?](#62-how-do-you-move-items-between-two-drop-lists)
- [63: How do you limit a drag to one axis or to a boundary?](#63-how-do-you-limit-a-drag-to-one-axis-or-to-a-boundary)
- [64: How do you control which drop lists accept an item?](#64-how-do-you-control-which-drop-lists-accept-an-item)
- [65: How do you build a data table with cdk-table?](#65-how-do-you-build-a-data-table-with-cdk-table)
- [66: What is a DataSource in the CDK table?](#66-what-is-a-datasource-in-the-cdk-table)
- [67: How do you show a message when a cdk-table has no rows?](#67-how-do-you-show-a-message-when-a-cdk-table-has-no-rows)
- [68: What is multiTemplateDataRows in cdk-table?](#68-what-is-multitemplatedatarows-in-cdk-table)
- [69: How do you build a flat tree with FlatTreeControl?](#69-how-do-you-build-a-flat-tree-with-flattreecontrol)
- [70: How do you build a nested tree with NestedTreeControl?](#70-how-do-you-build-a-nested-tree-with-nestedtreecontrol)
- [71: How do you build a multi-step form with cdkStepper?](#71-how-do-you-build-a-multi-step-form-with-cdkstepper)
- [72: How do you add a context menu with cdkContextMenuTriggerFor?](#72-how-do-you-add-a-context-menu-with-cdkcontextmenutriggerfor)
- [73: How do you build a horizontal menu bar?](#73-how-do-you-build-a-horizontal-menu-bar)
- [74: How do you bind a CDK listbox to a reactive form control?](#74-how-do-you-bind-a-cdk-listbox-to-a-reactive-form-control)
- [75: How do you handle arrow-key navigation in a custom list with ListKeyManager?](#75-how-do-you-handle-arrow-key-navigation-in-a-custom-list-with-listkeymanager)
- [76: How do you trap focus in a custom panel without cdkTrapFocus?](#76-how-do-you-trap-focus-in-a-custom-panel-without-cdktrapfocus)
- [77: How do you track how an element received focus with FocusMonitor?](#77-how-do-you-track-how-an-element-received-focus-with-focusmonitor)
- [78: How do you announce an error without moving focus?](#78-how-do-you-announce-an-error-without-moving-focus)
- [79: How do you read the current breakpoint in a component?](#79-how-do-you-read-the-current-breakpoint-in-a-component)
- [80: How do you match a custom media query with BreakpointObserver?](#80-how-do-you-match-a-custom-media-query-with-breakpointobserver)
- [81: What does ViewportRuler give you?](#81-what-does-viewportruler-give-you)
- [82: How do you support right-to-left layouts with the CDK?](#82-how-do-you-support-right-to-left-layouts-with-the-cdk)
- [83: How do you guard CDK code for server-side rendering?](#83-how-do-you-guard-cdk-code-for-server-side-rendering)
- [84: What do itemSize, minBufferPx and maxBufferPx control in the virtual scroll viewport?](#84-what-do-itemsize-minbufferpx-and-maxbufferpx-control-in-the-virtual-scroll-viewport)
- [85: How do you jump to an item in a virtual list?](#85-how-do-you-jump-to-an-item-in-a-virtual-list)
- [86: How do you build a horizontal virtual list?](#86-how-do-you-build-a-horizontal-virtual-list)
- [87: How do you limit the size of an autosized textarea?](#87-how-do-you-limit-the-size-of-an-autosized-textarea)
- [88: What do you do when Clipboard.copy returns false?](#88-what-do-you-do-when-clipboardcopy-returns-false)
- [89: How do you use the cdkCopyToClipboardAttempts input?](#89-how-do-you-use-the-cdkcopytoclipboardattempts-input)
- [90: How does SelectionModel work?](#90-how-does-selectionmodel-work)
- [91: When would you use the activedescendant pattern in cdkListbox?](#91-when-would-you-use-the-activedescendant-pattern-in-cdklistbox)
- [92: How do you write a unit test that uses a CDK harness?](#92-how-do-you-write-a-unit-test-that-uses-a-cdk-harness)
- [93: How do you write a custom harness for your own component?](#93-how-do-you-write-a-custom-harness-for-your-own-component)
- [94: How do you test a dialog opened with the CDK Dialog service?](#94-how-do-you-test-a-dialog-opened-with-the-cdk-dialog-service)
- [95: What does forceStabilize do in a harness environment?](#95-what-does-forcestabilize-do-in-a-harness-environment)
- [96: How do you set a stepper to start on a specific step?](#96-how-do-you-set-a-stepper-to-start-on-a-specific-step)
- [97: How do you add a custom drag preview that follows the pointer?](#97-how-do-you-add-a-custom-drag-preview-that-follows-the-pointer)
- [98: How do you make only part of an item draggable?](#98-how-do-you-make-only-part-of-an-item-draggable)
- [99: How do you turn dragging off for one item or for a whole list?](#99-how-do-you-turn-dragging-off-for-one-item-or-for-a-whole-list)
- [100: How do you turn off auto-scroll in a drop list, or change its speed?](#100-how-do-you-turn-off-auto-scroll-in-a-drop-list-or-change-its-speed)

### Advanced Questions (101-150)

- [101: How does the overlay system create and place its DOM?](#101-how-does-the-overlay-system-create-and-place-its-dom)
- [102: What does OverlayContainer do, and when would you swap it?](#102-what-does-overlaycontainer-do-and-when-would-you-swap-it)
- [103: How do you show an overlay above a native fullscreen element?](#103-how-do-you-show-an-overlay-above-a-native-fullscreen-element)
- [104: How does the CDK handle change detection for drag and drop?](#104-how-does-the-cdk-handle-change-detection-for-drag-and-drop)
- [105: Does the CDK work in a zoneless application?](#105-does-the-cdk-work-in-a-zoneless-application)
- [106: What changed in CDK 22 that breaks upgrades?](#106-what-changed-in-cdk-22-that-breaks-upgrades)
- [107: How does ng update help with CDK upgrades?](#107-how-does-ng-update-help-with-cdk-upgrades)
- [108: Should a new headless component use Angular Aria or the CDK?](#108-should-a-new-headless-component-use-angular-aria-or-the-cdk)
- [109: How do you make an overlay work with server-side rendering?](#109-how-do-you-make-an-overlay-work-with-server-side-rendering)
- [110: What are the hydration concerns for CDK components?](#110-what-are-the-hydration-concerns-for-cdk-components)
- [111: How does cdk-table improve performance on large data?](#111-how-does-cdk-table-improve-performance-on-large-data)
- [112: How do you choose between FixedSizeVirtualScrollStrategy and a custom strategy?](#112-how-do-you-choose-between-fixedsizevirtualscrollstrategy-and-a-custom-strategy)
- [113: How does the CDK handle passive event listeners?](#113-how-does-the-cdk-handle-passive-event-listeners)
- [114: What are the trade-offs between reposition and block scroll strategies?](#114-what-are-the-trade-offs-between-reposition-and-block-scroll-strategies)
- [115: How does FlexibleConnectedPositionStrategy pick a position?](#115-how-does-flexibleconnectedpositionstrategy-pick-a-position)
- [116: How does focus management in a dialog work?](#116-how-does-focus-management-in-a-dialog-work)
- [117: Why is drag-drop not keyboard accessible by default?](#117-why-is-drag-drop-not-keyboard-accessible-by-default)
- [118: What is the difference between roving tabindex and aria-activedescendant in the CDK listbox?](#118-what-is-the-difference-between-roving-tabindex-and-aria-activedescendant-in-the-cdk-listbox)
- [119: How does the CDK menu keep track of nested menus?](#119-how-does-the-cdk-menu-keep-track-of-nested-menus)
- [120: How does the tree key manager handle keyboard navigation?](#120-how-does-the-tree-key-manager-handle-keyboard-navigation)
- [121: What are the trade-offs between FlatTreeControl and NestedTreeControl?](#121-what-are-the-trade-offs-between-flattreecontrol-and-nestedtreecontrol)
- [122: How do sticky columns work in cdk-table?](#122-how-do-sticky-columns-work-in-cdk-table)
- [123: How does the CDK respond to scroll in nested containers?](#123-how-does-the-cdk-respond-to-scroll-in-nested-containers)
- [124: How do nested dialogs find their parent?](#124-how-do-nested-dialogs-find-their-parent)
- [125: How would you design a wizard with validation on the CDK stepper?](#125-how-would-you-design-a-wizard-with-validation-on-the-cdk-stepper)
- [126: How would you build a command palette with the CDK?](#126-how-would-you-build-a-command-palette-with-the-cdk)
- [127: How would you build a Kanban board with drag-drop?](#127-how-would-you-build-a-kanban-board-with-drag-drop)
- [128: How would you virtualize a chat list with messages of different heights?](#128-how-would-you-virtualize-a-chat-list-with-messages-of-different-heights)
- [129: How would you make an accessible modal dialog with the CDK?](#129-how-would-you-make-an-accessible-modal-dialog-with-the-cdk)
- [130: How would you build a tooltip that opens on hover and closes on Escape?](#130-how-would-you-build-a-tooltip-that-opens-on-hover-and-closes-on-escape)
- [131: How do you avoid memory leaks with CDK overlays and subscriptions?](#131-how-do-you-avoid-memory-leaks-with-cdk-overlays-and-subscriptions)
- [132: How do you test drag-drop logic without a browser?](#132-how-do-you-test-drag-drop-logic-without-a-browser)
- [133: How do you show content in a popup window with a portal?](#133-how-do-you-show-content-in-a-popup-window-with-a-portal)
- [134: How do you manage several overlays so Escape closes only the top one?](#134-how-do-you-manage-several-overlays-so-escape-closes-only-the-top-one)
- [135: What does the observers entry point add?](#135-what-does-the-observers-entry-point-add)
- [136: What does the layout entry point's MediaMatcher do?](#136-what-does-the-layout-entry-points-mediamatcher-do)
- [137: How do you migrate from NgModule imports to standalone CDK imports?](#137-how-do-you-migrate-from-ngmodule-imports-to-standalone-cdk-imports)
- [138: When would you choose cdk-table over a native table or a grid library?](#138-when-would-you-choose-cdk-table-over-a-native-table-or-a-grid-library)
- [139: When is the CDK virtual scroll better than pagination?](#139-when-is-the-cdk-virtual-scroll-better-than-pagination)
- [140: What security issues matter when you use the Clipboard service?](#140-what-security-issues-matter-when-you-use-the-clipboard-service)
- [141: What security concerns apply to overlays and dialogs?](#141-what-security-concerns-apply-to-overlays-and-dialogs)
- [142: What are the accessibility responsibilities that the CDK does not take over?](#142-what-are-the-accessibility-responsibilities-that-the-cdk-does-not-take-over)
- [143: How do you upgrade the CDK in a monorepo that uses Material too?](#143-how-do-you-upgrade-the-cdk-in-a-monorepo-that-uses-material-too)
- [144: What does the migration.json file do during ng update?](#144-what-does-the-migrationjson-file-do-during-ng-update)
- [145: How do CDK overlays handle a transformed ancestor?](#145-how-do-cdk-overlays-handle-a-transformed-ancestor)
- [146: Which CDK entry points ship prebuilt CSS, and why does that matter?](#146-which-cdk-entry-points-ship-prebuilt-css-and-why-does-that-matter)
- [147: How does tree-shaking work with CDK secondary entry points?](#147-how-does-tree-shaking-work-with-cdk-secondary-entry-points)
- [148: How do you connect a CDK data source to signals?](#148-how-do-you-connect-a-cdk-data-source-to-signals)
- [149: Is the Angular CDK still maintained, and how often does it release?](#149-is-the-angular-cdk-still-maintained-and-how-often-does-it-release)
- [150: How would you design a headless component library on top of the CDK?](#150-how-would-you-design-a-headless-component-library-on-top-of-the-cdk)

---

# Easy Questions (1-50)

## 1: What is the Angular CDK?

The Angular CDK is a set of behavior-only building blocks that Angular Material and other component libraries are built on. It covers overlays, portals, focus management, drag and drop, tables, trees, steppers, menus, listboxes, scrolling and more. It ships no colors, fonts or theme, so you style the output yourself. The package is published as `@angular/cdk` and is licensed under MIT.

## 2: How is the CDK related to Angular Material?

Angular Material is the styled component library built on top of the CDK. Material uses CDK pieces such as the overlay for menus and dialogs, and the table and drag-drop modules for its own components. You can use the CDK without Material, and you can use it next to Material. The CDK source lives in the Angular Material repository, so issues for both packages go to the same place.

## 3: How do you add the CDK to an Angular project?

Run `ng add` to install the package and run its `ng-add` schematic. You can also install it with npm directly.

```bash
ng add @angular/cdk
# or
npm install @angular/cdk@22
```

## 4: Which Angular versions does @angular/cdk 22 support?

The peer dependencies of `@angular/cdk` 22.x are `^22.0.0 || ^23.0.0` for `@angular/core`, `@angular/common`, `@angular/forms` and `@angular/platform-browser`. It also needs `rxjs` 6.5.3 or later, and 7.4 or later in the 7.x line. The package depends on `parse5` and `tslib` at runtime.

## 5: How do you import from the CDK?

Each feature is a secondary entry point with its own path, such as `@angular/cdk/overlay`, `@angular/cdk/a11y` or `@angular/cdk/drag-drop`. Import the symbols you need from that path. Entry points let bundlers drop the features you do not use.

```ts
import { Overlay } from "@angular/cdk/overlay";
import { CdkTrapFocus, LiveAnnouncer } from "@angular/cdk/a11y";
```

## 6: Does the CDK still export NgModules?

Yes. Most entry points export an NgModule, such as `OverlayModule`, `DragDropModule`, `TableModule` and `MenuModule`, next to the standalone directives. Current standalone code can import the directives directly. Older code and some third-party libraries still import the modules. Both styles work in Angular 22.

```ts
import { Component } from "@angular/core";
import { CdkTableModule } from "@angular/cdk/table";

@Component({
  selector: "app-legacy-table",
  imports: [CdkTableModule],
  templateUrl: "./legacy-table.html",
})
export class LegacyTable {}
```

## 7: What does the a11y entry point provide?

The `@angular/cdk/a11y` entry point holds the accessibility helpers. It includes `FocusTrap` and the `cdkTrapFocus` directive, `FocusMonitor`, `LiveAnnouncer`, the `cdkAriaLive` directive, `InteractivityChecker` and key managers such as `ListKeyManager`. It also contains `AriaDescriber` for linking a description to an element with `aria-describedby`.

## 8: What does cdkTrapFocus do?

The `cdkTrapFocus` directive keeps keyboard focus inside its host element. Tab and Shift+Tab cycle through the focusable children. The `enabled` input turns trapping on or off. The `autoCapture` input moves focus into the trap when it is created. Dialogs and drawers use this pattern so that keyboard users cannot tab into the page behind them.

```html
<div
  cdkTrapFocus
  [cdkTrapFocusAutoCapture]="true"
  role="dialog"
  aria-modal="true"
>
  <input placeholder="Search" />
  <button type="button">Close</button>
</div>
```

## 9: How do you announce a message to screen reader users with LiveAnnouncer?

Inject `LiveAnnouncer` and call `announce()` with the message. The service writes the text into a visually hidden live region, so screen readers read it without the focus moving. The method returns a promise that resolves after the message is read into the region. You can pass a politeness level as the second argument.

```ts
import { Component, inject } from "@angular/core";
import { LiveAnnouncer } from "@angular/cdk/a11y";

@Component({
  selector: "app-save",
  template: '<button (click)="save()">Save</button>',
})
export class Save {
  private announcer = inject(LiveAnnouncer);

  async save() {
    // ...save logic...
    await this.announcer.announce("Changes saved", "polite");
  }
}
```

## 10: What does the cdkAriaLive directive do?

`cdkAriaLive` is a directive version of `LiveAnnouncer`. You put it on an element, and the element's text content is announced when it changes. The `cdkAriaLive` input sets the politeness, which is `'polite'`, `'assertive'` or `'off'`. The `cdkAriaLiveDuration` input sets how long the message stays in the live region before it is cleared.

```html
<p [cdkAriaLive]="'assertive'">{{ errorMessage() }}</p>
```

## 11: What does cdkMonitorElementFocus do?

The `cdkMonitorElementFocus` directive reports how an element got focus. The `cdkFocusChange` output emits an origin value: `'mouse'`, `'keyboard'`, `'touch'`, `'program'`, or `null` when focus leaves. Styling libraries use this to show a focus ring only for keyboard users. The `FocusMonitor` service does the same job from code.

```html
<button cdkMonitorElementFocus (cdkFocusChange)="origin.set($event)">
  Open
</button>
```

## 12: What is the Clipboard service?

`Clipboard` copies text to the system clipboard. Its `copy(text)` method returns `true` when the browser accepted the copy and `false` otherwise. The service is in the `@angular/cdk/clipboard` entry point. It copies through the `document.execCommand('copy')` path. Use the return value to show success or failure to the user.

```ts
import { Component, inject } from "@angular/core";
import { Clipboard } from "@angular/cdk/clipboard";

@Component({
  selector: "app-share",
  template: '<button (click)="copyLink()">Copy link</button>',
})
export class Share {
  private clipboard = inject(Clipboard);

  copyLink() {
    const ok = this.clipboard.copy("https://example.com/invite/123");
    console.log(ok ? "Copied" : "Copy failed");
  }
}
```

## 13: How do you copy text with the cdkCopyToClipboard directive?

Put `cdkCopyToClipboard` on any element and bind the text to copy. The `copied` output fires after a successful copy. The `cdkCopyToClipboardAttempts` input sets how many times the directive retries the copy before it gives up.

```html
<button [cdkCopyToClipboard]="code" (cdkCopyToClipboardCopied)="onCopied()">
  Copy code
</button>
```

## 14: What is the Directionality service and the dir directive for?

`Directionality` reports the current text direction, `'ltr'` or `'rtl'`, from the nearest `dir` attribute or the document. The `dir` directive, exported from the `bidi` entry point, sets the direction for a part of the page and provides a `Directionality` for its children. CDK components such as the virtual scroll viewport and drag-drop read the value so they can work in right-to-left layouts.

```html
<section dir="rtl">
  <p>This section reads right to left.</p>
</section>
```

## 15: What does the platform entry point provide?

The `Platform` service in `@angular/cdk/platform` reports the browser environment. It exposes flags such as `isBrowser`, `IOS`, `ANDROID`, `FIREFOX` and `SAFARI`. Use it to guard code that touches the DOM, such as on the server during server-side rendering. Other CDK services also use it internally.

```ts
import { inject } from "@angular/core";
import { Platform } from "@angular/cdk/platform";

const platform = inject(Platform);
if (platform.isBrowser) {
  // safe to use window or document here
}
```

## 16: What is BreakpointObserver?

`BreakpointObserver` lives in `@angular/cdk/layout`. It watches media queries and emits when they match or stop matching. You pass it a query string or one of the predefined `Breakpoints` values such as `Breakpoints.Handset`. It returns an observable, so you can convert it to a signal with `toSignal`.

```ts
import { Component, inject } from "@angular/core";
import { toSignal } from "@angular/core/rxjs-interop";
import { BreakpointObserver, Breakpoints } from "@angular/cdk/layout";
import { map } from "rxjs";

@Component({ selector: "app-shell", template: "" })
export class Shell {
  isHandset = toSignal(
    inject(BreakpointObserver)
      .observe(Breakpoints.Handset)
      .pipe(map((s) => s.matches)),
    { initialValue: false },
  );
}
```

## 17: What does the portal entry point do?

The portal entry point, `@angular/cdk/portal`, moves a piece of UI to another place in the DOM. A `ComponentPortal` attaches a component, a `TemplatePortal` attaches an `ng-template`, and a `DomPortal` attaches a raw DOM node. A `PortalOutlet` is the place where the content is inserted. The `cdkPortal` and `cdkPortalOutlet` directives are the template versions of these classes.

## 18: What is the overlay entry point?

`@angular/cdk/overlay` creates floating layers on top of the page. The `Overlay` service creates an `OverlayRef`, which you use to attach a portal, detach it and dispose of the overlay. The service also sets up positioning and scroll behavior. Dialogs, menus, tooltips and select panels are built on it. Overlays are added to a container at the end of the `body`, so they are not clipped by ancestor `overflow` styles.

## 19: How do you open an overlay with the Overlay service?

Call `overlay.create()` with an `OverlayConfig`, then attach a `ComponentPortal` or `TemplatePortal`. Call `dispose()` when you are done. This is the lowest-level way to show a floating panel.

```ts
import { Component, inject, ViewContainerRef } from "@angular/core";
import { Overlay } from "@angular/cdk/overlay";
import { ComponentPortal } from "@angular/cdk/portal";
import { Tip } from "./tip";

@Component({
  selector: "app-help",
  template: '<button (click)="show()">Help</button>',
})
export class Help {
  private overlay = inject(Overlay);
  private vcr = inject(ViewContainerRef);

  show() {
    const ref = this.overlay.create({
      hasBackdrop: true,
      positionStrategy: this.overlay
        .position()
        .global()
        .centerHorizontally()
        .centerVertically(),
    });
    ref.backdropClick().subscribe(() => ref.dispose());
    ref.attach(new ComponentPortal(Tip, this.vcr));
  }
}
```

## 20: What is cdkOverlayOrigin?

`cdkOverlayOrigin` marks the element that a connected overlay is anchored to. You put it on a trigger element and reference it from `cdkConnectedOverlay` with a template variable. The overlay positions itself relative to that element. The directive is exported as `cdkOverlayOrigin`, and the older `overlay-origin` selector is still accepted.

```html
<button #trigger="cdkOverlayOrigin" cdkOverlayOrigin>Open menu</button>
```

## 21: What is cdkConnectedOverlay?

`cdkConnectedOverlay` is a structural directive that renders a template in an overlay next to an origin element. Its `origin` input points to the anchor, and `positions` lists the preferred placements in order. Its `cdkConnectedOverlayOpen` input controls whether the overlay is shown. Use it for dropdowns, popovers and autocomplete panels.

```html
<button
  cdkOverlayOrigin
  #trigger="cdkOverlayOrigin"
  (click)="open.set(!open())"
>
  Menu
</button>

<ng-template
  cdkConnectedOverlay
  [cdkConnectedOverlayOrigin]="trigger"
  [cdkConnectedOverlayOpen]="open()"
  (overlayOutsideClick)="open.set(false)"
>
  <div class="panel">Item one</div>
</ng-template>
```

## 22: What does moveItemInArray do?

`moveItemInArray(array, fromIndex, toIndex)` moves one item inside an array. It changes the array in place and returns nothing. Drag-drop uses it inside the `cdkDropListDropped` handler to reorder a list. Use a new array reference if you rely on change detection with `OnPush`, or use signals and set a new value.

```ts
import { moveItemInArray } from '@angular/cdk/drag-drop';

onDrop(event: CdkDragDrop<string[]>) {
  moveItemInArray(this.tasks, event.previousIndex, event.currentIndex);
}
```

## 23: What is the table entry point?

`@angular/cdk/table` provides headless table primitives. You define columns with `cdkColumnDef` and cell templates with `*cdkCellDef` and `*cdkHeaderCellDef`. You then declare the header and row templates with `cdkHeaderRowDef` and `cdkRowDef`, and bind a `dataSource`. The table adds the rows and cells with the `cdk-table` element, and you style everything yourself. The `cdk-text-column` element covers simple text columns.

## 24: What is the tree entry point?

`@angular/cdk/tree` provides a headless tree. The `cdk-tree` element renders data as nodes, and `cdkTreeNodeDef` defines how each node looks. Two tree control types decide the data shape. `FlatTreeControl` works with a flat list that carries a level for each node. `NestedTreeControl` works with nested objects through a children accessor. Both support expand and collapse through `cdkTreeNodeToggle`.

## 25: What does the stepper entry point provide?

`@angular/cdk/stepper` provides a headless wizard. The `cdkStepper` directive manages the current step, and `cdk-step` marks each step. `cdkStepLabel` and `cdkStepHeader` let you render step headers, and `cdkStepperNext` and `cdkStepperPrevious` are buttons that move between steps. Set `linear` on the stepper to block skipping ahead.

## 26: What is the menu entry point?

`@angular/cdk/menu` provides headless menus that follow the WAI-ARIA menu pattern. The main directives are `cdkMenu`, `cdkMenuBar`, `cdkMenuItem`, `cdkMenuItemCheckbox`, `cdkMenuItemRadio`, `cdkMenuGroup` and `cdkMenuTriggerFor`. The CDK handles keyboard navigation, roles, focus and opening and closing the submenu overlays. You supply the visuals.

## 27: How do you open a menu with cdkMenuTriggerFor?

Put `cdkMenuTriggerFor` on a button and point it at a template that holds a `cdkMenu`. The template is rendered in an overlay when the trigger is activated. The `cdkMenuOpened` and `cdkMenuClosed` outputs tell you when it changes state.

```html
<button [cdkMenuTriggerFor]="fileMenu">File</button>

<ng-template #fileMenu>
  <div cdkMenu class="menu">
    <button cdkMenuItem (cdkMenuItemTriggered)="save()">Save</button>
    <button cdkMenuItem (cdkMenuItemTriggered)="close()">Close</button>
  </div>
</ng-template>
```

## 28: What is a menu bar in the CDK?

A `cdkMenuBar` is a horizontal row of top-level menu items. It behaves like a desktop menu bar: arrow keys move between the top-level items, and Enter or Space opens the submenu of the focused item. Put `cdkMenuItem` elements inside it, and add `cdkMenuTriggerFor` on items that open a submenu.

## 29: What is the listbox entry point?

`@angular/cdk/listbox` provides a headless listbox. The `cdkListbox` directive is the container and `cdkOption` marks each choice. The listbox handles arrow-key navigation, typeahead, selection and disabled options. It also implements `ControlValueAccessor`, so `formControl` and `ngModel` work with it.

## 30: How do you allow multiple selections in a CDK listbox?

Set the `cdkListboxMultiple` input to `true`. Clicking an option toggles it, and the `cdkListboxValueChange` output reports the new selection. Use `cdkListboxValue` to set the value from code, or bind the listbox to a form control.

```html
<ul cdkListbox [cdkListboxMultiple]="true" [formControl]="colors">
  @for (color of palette; track color) {
  <li [cdkOption]="color">{{ color }}</li>
  }
</ul>
```

## 31: What is the accordion entry point?

`@angular/cdk/accordion` provides the `cdk-accordion` container and `cdkAccordionItem` items. The accordion manages the open and closed state of its items and the expand and collapse keyboard behavior. The CDK accordion is headless, so the look comes from your CSS. It also has a test harness for checking expansion state in unit tests.

## 32: What does cdkVirtualScroll do?

The `cdk-virtual-scroll-viewport` element renders only the rows that are visible, plus a small buffer. You use it with the `*cdkVirtualFor` structural directive. It is useful for very long lists, where rendering every item would slow the page. The viewport needs a fixed height, and it also needs an `itemSize` value that tells it how tall each row is.

## 33: How do you set up a fixed-size virtual list?

Put `cdk-virtual-scroll-viewport` on a scrollable container with a height. Set the `itemSize` attribute to the row height in pixels. Put `*cdkVirtualFor` on the rows. The `minBufferPx` and `maxBufferPx` inputs tune how much content is rendered outside the viewport.

```ts
import { Component } from "@angular/core";
import {
  CdkVirtualScrollViewport,
  CdkVirtualForOf,
  CdkFixedSizeVirtualScroll,
} from "@angular/cdk/scrolling";

@Component({
  selector: "app-big-list",
  imports: [
    CdkVirtualScrollViewport,
    CdkVirtualForOf,
    CdkFixedSizeVirtualScroll,
  ],
  template: `
    <cdk-virtual-scroll-viewport itemSize="48" class="viewport">
      <div *cdkVirtualFor="let row of rows" class="row">{{ row }}</div>
    </cdk-virtual-scroll-viewport>
  `,
  styles: `
    .viewport {
      height: 400px;
    }
  `,
})
export class BigList {
  rows = Array.from({ length: 100000 }, (_, i) => `Row ${i + 1}`);
}
```

## 34: What is the difference between *cdkVirtualFor and @for?

The Angular `@for` block renders every item in the collection. `*cdkVirtualFor` renders only the items that are in view, plus a buffer, and it adds and removes DOM nodes as you scroll. `*cdkVirtualFor` needs a `cdk-virtual-scroll-viewport` parent. Use `@for` for short lists, and use the virtual version when the list has thousands of rows.

## 35: What is the scrolling entry point beyond virtual scroll?

The scrolling entry point also has `ScrollDispatcher`, which reports scroll events from the window and from any `cdkScrollable` element. It also has `ViewportRuler`, which reads the viewport size and scroll position. These services are used by overlays to reposition and close panels when the page scrolls.

## 36: What does cdkScrollable do?

`cdkScrollable` marks an element as a scroll container. `ScrollDispatcher` then reports the scroll events from that element, so overlays attached to content inside it can follow the scroll. Mark a container with `cdkScrollable` when it scrolls and contains anchored overlays.

```html
<div cdkScrollable class="panel-body">
  <!-- content with overlays anchored inside -->
</div>
```

## 37: What is the drag-drop entry point?

`@angular/cdk/drag-drop` adds drag and drop behavior to any element. `cdkDrag` makes an element draggable, and `cdkDropList` is the container that accepts drops. The module also has `moveItemInArray` and `transferArrayItem` helpers, and it handles the placeholder, the preview and the animation during the drag. It uses pointer events, so it works with mouse and touch input.

## 38: How do you make a sortable list with cdkDropList?

Put `cdkDropList` on the container and `cdkDrag` on each item. Listen to the `cdkDropListDropped` output and call `moveItemInArray` with the previous and current indexes.

```ts
import { Component, signal } from "@angular/core";
import {
  CdkDrag,
  CdkDropList,
  CdkDragDrop,
  moveItemInArray,
} from "@angular/cdk/drag-drop";

@Component({
  selector: "app-sortable",
  imports: [CdkDropList, CdkDrag],
  template: `
    <ul cdkDropList (cdkDropListDropped)="drop($event)">
      @for (item of items(); track item) {
        <li cdkDrag>{{ item }}</li>
      }
    </ul>
  `,
})
export class Sortable {
  items = signal(["Design", "Build", "Test"]);

  drop(event: CdkDragDrop<string[]>) {
    const list = [...this.items()];
    moveItemInArray(list, event.previousIndex, event.currentIndex);
    this.items.set(list);
  }
}
```

## 39: What does cdkDragHandle do?

`cdkDragHandle` limits dragging to a specific child element. Without it, the whole `cdkDrag` element starts a drag when pressed. Put the handle on an icon or a grip element, and the rest of the row stays clickable. Nested drag handles are matched to the closest `cdkDrag` ancestor.

```html
<li cdkDrag>
  <span cdkDragHandle class="grip">::</span>
  <span>{{ item }}</span>
</li>
```

## 40: What is cdkDragPreview and cdkDragPlaceholder?

`cdkDragPreview` is an `ng-template` that replaces the element shown under the pointer while dragging. `cdkDragPlaceholder` is an `ng-template` that replaces the spot left in the list. Both are optional, and the CDK creates default copies if you do not provide them. Use them to change the look of a dragged item.

```html
<li cdkDrag>
  {{ item }}
  <div *cdkDragPreview class="drag-preview">{{ item }}</div>
  <div *cdkDragPlaceholder class="drag-placeholder"></div>
</li>
```

## 41: How does cdkDragData carry data between lists?

The `cdkDragData` input on `cdkDrag` attaches a value to the dragged item. The drop event exposes it as `event.item.data`. This is how you know which object moved when items are dragged between lists. The `data` input on `cdkDropList` works the same way for the list.

```html
<li cdkDrag [cdkDragData]="task">{{ task.title }}</li>
```

## 42: What does cdkDropListGroup do?

`cdkDropListGroup` groups several drop lists together. Drag operations can move items between all the lists in the group without you wiring each `cdkDropListConnectedTo` by hand. It is useful for boards with many columns. Place the group directive on the element that wraps all the lists.

```html
<div cdkDropListGroup class="board">
  <ul cdkDropList class="column">
    ...
  </ul>
  <ul cdkDropList class="column">
    ...
  </ul>
</div>
```

## 43: What does transferArrayItem do?

`transferArrayItem(fromArray, toArray, fromIndex, toIndex)` moves an item from one array to another. It changes both arrays in place. Use it in the `cdkDropListDropped` handler when the previous and current containers differ. Check `event.previousContainer === event.container` to choose between `moveItemInArray` and `transferArrayItem`.

```ts
drop(event: CdkDragDrop<Task[]>) {
  if (event.previousContainer === event.container) {
    moveItemInArray(event.container.data, event.previousIndex, event.currentIndex);
  } else {
    transferArrayItem(
      event.previousContainer.data,
      event.container.data,
      event.previousIndex,
      event.currentIndex,
    );
  }
}
```

## 44: What is the keycodes entry point?

`@angular/cdk/keycodes` exports named constants for key codes, such as `ENTER`, `ESCAPE`, `TAB`, `UP_ARROW` and `DOWN_ARROW`. It also exports `hasModifierKey`, which checks whether Alt, Control, Meta or Shift is held on a keyboard event. The constants are numeric key codes, so newer code should prefer `KeyboardEvent.key` where possible.

```ts
import { ESCAPE, hasModifierKey } from '@angular/cdk/keycodes';

onKeydown(event: KeyboardEvent) {
  if (event.keyCode === ESCAPE && !hasModifierKey(event)) {
    this.close();
  }
}
```

## 45: What does the coercion entry point do?

`@angular/cdk/coercion` converts input values to the types a component expects. `coerceBooleanProperty` turns an attribute such as `disabled=""` into `true`. `coerceNumberProperty` parses numbers, `coerceArray` wraps a single value in an array, and `coerceCssPixelValue` adds `px` to numbers. Use them in setters so that attribute-style inputs work.

```ts
import { coerceBooleanProperty } from "@angular/cdk/coercion";

@Component({ selector: "app-chip", template: "" })
export class Chip {
  private _disabled = false;
  set disabled(value: unknown) {
    this._disabled = coerceBooleanProperty(value);
  }
  get disabled() {
    return this._disabled;
  }
}
```

## 46: How do you include the CDK prebuilt CSS?

Some entry points ship a prebuilt stylesheet. The package has `a11y-prebuilt.css`, `overlay-prebuilt.css` and `text-field-prebuilt.css`. You include them in `angular.json` or import them in your global styles, for example `@import '@angular/cdk/overlay-prebuilt.css';`. The overlay stylesheet sets the base positioning and backdrop styles that overlays need. The a11y stylesheet hides content that must be visible only to screen readers.

## 47: Does the CDK ship a theme?

No. The CDK has no color palette, typography or component theme. The prebuilt files only hold the structural CSS that behavior needs, such as overlay positioning and the visually hidden class. Visual theming belongs to Angular Material or to your own styles.

## 48: What is the text-field entry point?

`@angular/cdk/text-field` has directives for text inputs. `cdkTextareaAutosize` grows a `textarea` to fit its content, and `cdkAutofill` reports when the browser fills a form field automatically. The `cdkAutosizeMinRows` and `cdkAutosizeMaxRows` inputs set the height limits. The `TextFieldModule` NgModule exports these directives for older code.

```html
<textarea
  cdkTextareaAutosize
  cdkAutosizeMinRows="2"
  cdkAutosizeMaxRows="8"
></textarea>
```

## 49: What does cdkObserveContent do?

`cdkObserveContent` reports when the content of an element changes. It uses `MutationObserver` under the hood and emits on the `cdkObserveContent` output when text or child nodes change. Use it for a textarea that needs to react to changes, or for elements whose height depends on their content. Set `cdkObserveContentDisabled` to stop watching.

```html
<div (cdkObserveContent)="onContentChange()">{{ text }}</div>
```

## 50: What does the private entry point contain, and should you import it?

The `@angular/cdk/private` entry point holds helpers that the Material and CDK packages use internally. It has no stability promise, so its exports can change in any minor release. Avoid importing it in application code. Use the public entry points, such as `@angular/cdk/coercion` or `@angular/cdk/platform`, for stable APIs.

# Moderate Questions (51-100)

## 51: How do you open a dialog with the CDK Dialog service?

Inject `Dialog` from `@angular/cdk/dialog` and call `open()` with a component or a template. The method returns a `DialogRef`. The dialog is rendered in an overlay, and you control it through that ref. Unlike Material's `MatDialog`, the CDK `Dialog` does not add any styling.

```ts
import { Component, inject } from "@angular/core";
import { Dialog } from "@angular/cdk/dialog";
import { ConfirmDialog } from "./confirm-dialog";

@Component({
  selector: "app-delete",
  template: '<button (click)="confirm()">Delete</button>',
})
export class Delete {
  private dialog = inject(Dialog);

  confirm() {
    const ref = this.dialog.open<boolean>(ConfirmDialog, {
      ariaLabel: "Confirm delete",
    });
    ref.closed.subscribe((result) => {
      if (result) console.log("deleted");
    });
  }
}
```

## 52: How do you pass data into a CDK dialog?

Pass the data in the `data` property of the config. The dialog component reads it with `inject(DIALOG_DATA)`. The type parameter of `open()` sets the type of `data`, so the component gets typed input.

```ts
import { Component, inject } from "@angular/core";
import { DIALOG_DATA } from "@angular/cdk/dialog";

export interface ConfirmData {
  title: string;
}

@Component({
  selector: "app-confirm-dialog",
  template: "<h2>{{ data.title }}</h2>",
})
export class ConfirmDialog {
  readonly data = inject<ConfirmData>(DIALOG_DATA);
}

// caller
this.dialog.open(ConfirmDialog, { data: { title: "Delete this file?" } });
```

## 53: How do you close a CDK dialog and return a value?

Call `close(result)` on the `DialogRef`. Inside the dialog component, inject the ref with `inject(DialogRef)` and call `close()`. The caller gets the value from the `closed` observable. If the dialog closes without a value, the observable emits `undefined`.

```ts
import { Component, inject } from "@angular/core";
import { DialogRef } from "@angular/cdk/dialog";

@Component({
  selector: "app-confirm-dialog",
  template: `<button (click)="ref.close(true)">Yes</button
    ><button (click)="ref.close(false)">No</button>`,
})
export class ConfirmDialog {
  readonly ref = inject<DialogRef<boolean>>(DialogRef);
}
```

## 54: What dialog options control closing behavior?

The `DialogConfig` has several options that change how a dialog closes. `disableClose` stops the dialog from closing on Escape or a backdrop click. `hasBackdrop` controls the dim layer behind the dialog. `backdropClick` is an observable on the `DialogRef` that emits when the user clicks the backdrop. `restoreFocus` returns focus to the element that opened the dialog when it closes.

```ts
const ref = this.dialog.open(SettingsDialog, {
  disableClose: true,
  restoreFocus: true,
  ariaLabel: "Settings",
});
ref.backdropClick.subscribe(() => console.log("backdrop clicked"));
```

## 55: What is a DialogRef, and what does it expose?

A `DialogRef` is the handle for one open dialog. It has `close(result?)`, the `closed` observable, and the `backdropClick` observable. It also has the `keydownEvents` and `outsidePointerEvents` observables. Each `open()` call returns its own ref, so you can keep several dialogs open at once.

## 56: How do you build a basic overlay with a global position?

Create an overlay with `Overlay.create()` and a `GlobalPositionStrategy`. The position builder places the overlay at a fixed spot on the viewport. Use the global strategy for modals and full-screen panels. Use the connected strategy for panels anchored to a trigger.

```ts
const overlayRef = this.overlay.create({
  hasBackdrop: true,
  positionStrategy: this.overlay
    .position()
    .global()
    .centerHorizontally()
    .top("80px"),
  scrollStrategy: this.overlay.scrollStrategies.block(),
});
overlayRef.attach(new ComponentPortal(SearchPanel, this.vcr));
```

## 57: How do you position an overlay next to a trigger with FlexibleConnectedPositionStrategy?

Call `overlay.position().flexibleConnectedTo(element)` and then `withPositions()` with a list of `ConnectionPositionPair` objects. The first pair is used when it fits, and the others are fallbacks. Each pair has an origin and an overlay anchor, such as `originX: 'start'`, `originY: 'bottom'`, `overlayX: 'start'`, `overlayY: 'top'`.

```ts
const strategy = this.overlay
  .position()
  .flexibleConnectedTo(this.trigger)
  .withPositions([
    { originX: "start", originY: "bottom", overlayX: "start", overlayY: "top" },
    { originX: "start", originY: "top", overlayX: "start", overlayY: "bottom" },
  ]);
```

## 58: Why do you need to dispose of an OverlayRef?

An `OverlayRef` keeps a DOM node, subscriptions and a scroll strategy alive until you call `dispose()`. Calling `detach()` only removes the portal content. `dispose()` also removes the overlay pane and releases everything else. Dispose the overlay in `ngOnDestroy` or with `DestroyRef`, or the panel stays in the page after the parent component is gone.

```ts
import { DestroyRef, inject } from '@angular/core';

private destroyRef = inject(DestroyRef);
private ref = this.overlay.create();

constructor() {
  this.destroyRef.onDestroy(() => this.ref.dispose());
}
```

## 59: What scroll strategies can an overlay use?

`ScrollStrategyOptions`, available as `overlay.scrollStrategies`, has four factory methods. `reposition()` moves the overlay with the page. `block()` stops the page from scrolling while the overlay is open. `close()` closes the overlay when the page scrolls. `noop()` does nothing. Pick `block()` for modals and `reposition()` for tooltips and menus.

```ts
const ref = this.overlay.create({
  scrollStrategy: this.overlay.scrollStrategies.reposition(),
});
```

## 60: How do you use a portal to move content to another part of the DOM?

Use `cdkPortal` on an `ng-template` to create a `TemplatePortal`, and `cdkPortalOutlet` where you want the content to appear. Portals keep the Angular component tree and the change detection of the template, but the DOM node lives elsewhere. This is useful for a toolbar that a child component fills in.

```html
<!-- parent -->
<header><ng-template [cdkPortalOutlet]="toolbarPortal"></ng-template></header>

<!-- child -->
<ng-template cdkPortal>
  <button>Save</button>
</ng-template>
```

## 61: How do you create a sortable list with drag-drop and a signal?

Store the list in a signal. In the `cdkDropListDropped` handler, copy the array, call `moveItemInArray`, and set the new array. Copying keeps the update explicit, and it works with `OnPush` and zoneless change detection.

```ts
import { ChangeDetectionStrategy, Component, signal } from "@angular/core";
import {
  CdkDrag,
  CdkDropList,
  CdkDragDrop,
  moveItemInArray,
} from "@angular/cdk/drag-drop";

@Component({
  selector: "app-todo",
  imports: [CdkDropList, CdkDrag],
  changeDetection: ChangeDetectionStrategy.OnPush,
  template: `
    <ul cdkDropList (cdkDropListDropped)="onDrop($event)">
      @for (todo of todos(); track todo.id) {
        <li cdkDrag>{{ todo.title }}</li>
      }
    </ul>
  `,
})
export class Todo {
  todos = signal([
    { id: 1, title: "Write spec" },
    { id: 2, title: "Review PR" },
  ]);

  onDrop(event: CdkDragDrop<unknown>) {
    const next = [...this.todos()];
    moveItemInArray(next, event.previousIndex, event.currentIndex);
    this.todos.set(next);
  }
}
```

## 62: How do you move items between two drop lists?

Give the source list an `id`, and point the target at it with `cdkDropListConnectedTo`. Both lists must list each other if you want items to move both ways. In the drop handler, check the previous and current containers and call `transferArrayItem` when they differ.

```html
<ul
  cdkDropList
  id="todo"
  [cdkDropListConnectedTo]="['done']"
  [cdkDropListData]="todo"
  (cdkDropListDropped)="drop($event)"
>
  ...
</ul>
<ul
  cdkDropList
  id="done"
  [cdkDropListConnectedTo]="['todo']"
  [cdkDropListData]="done"
  (cdkDropListDropped)="drop($event)"
>
  ...
</ul>
```

## 63: How do you limit a drag to one axis or to a boundary?

`cdkDragLockAxis` on `cdkDrag` locks movement to `'x'` or `'y'`. `cdkDragBoundary` takes a CSS selector for an ancestor element, and the item cannot leave that element. Use the lock for sliders and the boundary for draggable cards inside a canvas.

```html
<div class="canvas">
  <div cdkDrag cdkDragBoundary=".canvas" cdkDragLockAxis="x">Card</div>
</div>
```

## 64: How do you control which drop lists accept an item?

Set `cdkDropListEnterPredicate` on the target list. It is a function that receives the `CdkDrag` and the `CdkDropList` and returns `true` to allow the drop. Use it for rules such as "only high-priority tasks can go in this column". The `cdkDropListDisabled` input turns a list off completely.

```ts
readonly canEnter = (drag: CdkDrag<Task>, drop: CdkDropList) => drag.data.priority === 'high';
```

```html
<ul cdkDropList [cdkDropListEnterPredicate]="canEnter">
  ...
</ul>
```

## 65: How do you build a data table with cdk-table?

Bind a `dataSource` to `cdk-table`. Define each column with a `cdkColumnDef`, and give it header and cell templates. Then add a `cdkHeaderRowDef` and a `cdkRowDef` that list the column names. The table renders the rows, and you own the markup and styling.

```ts
import { Component } from "@angular/core";
import { CdkTableModule } from "@angular/cdk/table";

interface User {
  name: string;
  role: string;
}

@Component({
  selector: "app-users",
  imports: [CdkTableModule],
  template: `
    <table cdk-table [dataSource]="users">
      <ng-container cdkColumnDef="name">
        <th cdk-header-cell *cdkHeaderCellDef>Name</th>
        <td cdk-cell *cdkCellDef="let row">{{ row.name }}</td>
      </ng-container>
      <ng-container cdkColumnDef="role">
        <th cdk-header-cell *cdkHeaderCellDef>Role</th>
        <td cdk-cell *cdkCellDef="let row">{{ row.role }}</td>
      </ng-container>
      <tr cdk-header-row *cdkHeaderRowDef="columns"></tr>
      <tr cdk-row *cdkRowDef="let row; columns: columns"></tr>
    </table>
  `,
})
export class Users {
  columns = ["name", "role"];
  users: User[] = [
    { name: "Ana", role: "Admin" },
    { name: "Ben", role: "Editor" },
  ];
}
```

## 66: What is a DataSource in the CDK table?

A `DataSource` gives the table its rows. It has a `connect()` method that returns an observable of the data array, and a `disconnect()` method for cleanup. A plain array also works as `dataSource`, because the table wraps it in an `ArrayDataSource`. Write a custom data source when rows come from a server or need paging.

```ts
import { DataSource } from "@angular/cdk/collections";
import { Observable, of } from "rxjs";

export class ServerSource extends DataSource<User> {
  connect(): Observable<User[]> {
    return of([{ name: "Ana", role: "Admin" }]);
  }
  disconnect() {}
}
```

## 67: How do you show a message when a cdk-table has no rows?

Add an `ng-template` with the `cdkNoDataRow` directive and put it inside the table. The table renders it only when the data source is empty. Put a `td` with a `colspan` inside it so the message spans the full width.

```html
<tr *cdkNoDataRow>
  <td colspan="2">No users found</td>
</tr>
```

## 68: What is multiTemplateDataRows in cdk-table?

Set `multiTemplateDataRows` on the table when each data item needs more than one row, such as a main row and an expandable detail row. Then give each `cdkRowDef` a `when` function. The table picks the row template for each item. Without the flag, the table uses one row template per item.

```html
<table cdk-table [dataSource]="items" [multiTemplateDataRows]="true">
  ...
  <tr cdk-row *cdkRowDef="let row; columns: columns"></tr>
  <tr cdk-row *cdkRowDef="let row; columns: ['detail']; when: isExpanded"></tr>
</table>
```

## 69: How do you build a flat tree with FlatTreeControl?

Create a `FlatTreeControl` with a level function and an expandable function. Bind a `cdk-tree` element to a data source, and define the node with `cdkTreeNodeDef`. Put `cdkTreeNodePadding` on the node to indent it by level, and `cdkTreeNodeToggle` on the button that expands it. The data is a flat array, where each node has a level.

```ts
import { FlatTreeControl } from '@angular/cdk/tree';

interface FileNode { name: string; level: number; expandable: boolean; }

readonly control = new FlatTreeControl<FileNode>(
  (node) => node.level,
  (node) => node.expandable,
);
```

## 70: How do you build a nested tree with NestedTreeControl?

Create a `NestedTreeControl` with a children accessor. The accessor returns the child array for a node. The tree renders the children inside the parent node with `cdkNestedTreeNode`. Use it when the data is already nested, which is common for JSON from an API.

```ts
import { NestedTreeControl } from '@angular/cdk/tree';

interface Node { name: string; children?: Node[]; }

readonly control = new NestedTreeControl<Node>((node) => node.children);
```

## 71: How do you build a multi-step form with cdkStepper?

Put `cdkStepper` on a wrapper and add a `cdk-step` for each step. Put the form for each step inside its `cdk-step`. Add `cdkStepperNext` and `cdkStepperPrevious` buttons. Set `linear` to stop users from jumping ahead, and check that the step is valid with the `stepControl` input when you need that behavior.

```html
<div cdkStepper [linear]="true">
  <cdk-step [stepControl]="nameForm" label="Name">
    <form [formGroup]="nameForm">...</form>
    <button cdkStepperNext>Next</button>
  </cdk-step>
  <cdk-step label="Confirm">
    <button cdkStepperPrevious>Back</button>
  </cdk-step>
</div>
```

## 72: How do you add a context menu with cdkContextMenuTriggerFor?

Put `cdkContextMenuTriggerFor` on the element that should open the menu on a right click or the context menu key. Point it at an `ng-template` with a `cdkMenu`. The menu is placed at the pointer position.

```html
<div [cdkContextMenuTriggerFor]="rowMenu" class="row">Row item</div>

<ng-template #rowMenu>
  <div cdkMenu class="menu">
    <button cdkMenuItem>Rename</button>
    <button cdkMenuItem>Delete</button>
  </div>
</ng-template>
```

## 73: How do you build a horizontal menu bar?

Put `cdkMenuBar` on the container, and add a `cdkMenuItem` for each top-level entry. Use `cdkMenuTriggerFor` on an item to attach a submenu. The menu bar keeps the arrow-key behavior from the ARIA menubar pattern, so users move across the top items with Left and Right.

```html
<div cdkMenuBar>
  <button cdkMenuItem [cdkMenuTriggerFor]="file">File</button>
  <button cdkMenuItem [cdkMenuTriggerFor]="edit">Edit</button>
</div>
```

## 74: How do you bind a CDK listbox to a reactive form control?

`cdkListbox` implements `ControlValueAccessor`, so `formControl` works directly. The control value is the selected option value, or an array when `cdkListboxMultiple` is set. Bind each option's value with `[cdkOption]`.

```ts
import { Component } from "@angular/core";
import { FormControl, ReactiveFormsModule } from "@angular/forms";
import { CdkListbox, CdkOption } from "@angular/cdk/listbox";

@Component({
  selector: "app-size",
  imports: [CdkListbox, CdkOption, ReactiveFormsModule],
  template: `
    <ul cdkListbox [formControl]="size">
      @for (s of sizes; track s) {
        <li [cdkOption]="s">{{ s }}</li>
      }
    </ul>
  `,
})
export class Size {
  sizes = ["S", "M", "L"];
  size = new FormControl<string | null>("M");
}
```

## 75: How do you handle arrow-key navigation in a custom list with ListKeyManager?

Create a `ListKeyManager` from a `QueryList` of items, and call `onKeydown()` from the `keydown` event. Use `withWrap()` so the focus loops from the last item to the first. Call `setActiveItem()` to move focus when the user clicks an item. The key manager tracks the active index for you.

```ts
import {
  AfterViewInit,
  Component,
  QueryList,
  ViewChildren,
} from "@angular/core";
import { ListKeyManager, ListKeyManagerOption } from "@angular/cdk/a11y";

class NavItem implements ListKeyManagerOption {
  constructor(public el: HTMLElement) {}
  disabled = false;
  focus() {
    this.el.focus();
  }
}

@Component({
  selector: "app-nav",
  template: `
    <ul (keydown)="keys.onKeydown($event)">
      @for (item of items; track item) {
        <li tabindex="-1" #entry>{{ item }}</li>
      }
    </ul>
  `,
})
export class Nav implements AfterViewInit {
  items = ["Home", "Docs", "Blog"];
  @ViewChildren("entry") entries!: QueryList<{ nativeElement: HTMLElement }>;
  keys!: ListKeyManager<NavItem>;

  ngAfterViewInit() {
    const navItems = this.entries.map((e) => new NavItem(e.nativeElement));
    this.keys = new ListKeyManager(navItems).withWrap();
  }
}
```

## 76: How do you trap focus in a custom panel without cdkTrapFocus?

Inject `FocusTrapFactory` and call `create()` with the host element. Call `focusInitialElementWhenReady()` to move focus into the panel, and `destroy()` when the panel closes. Since version 22, the `FocusTrap` constructor needs an injector, so create the trap through the factory and do not call `new FocusTrap()` yourself.

```ts
import {
  Component,
  ElementRef,
  inject,
  OnDestroy,
  AfterViewInit,
  viewChild,
} from "@angular/core";
import { FocusTrap, FocusTrapFactory } from "@angular/cdk/a11y";

@Component({
  selector: "app-panel",
  template: `<div #panel role="dialog" aria-modal="true">
    <button>OK</button>
  </div>`,
})
export class Panel implements AfterViewInit, OnDestroy {
  private factory = inject(FocusTrapFactory);
  private panel = viewChild.required<ElementRef<HTMLElement>>("panel");
  private trap?: FocusTrap;

  ngAfterViewInit() {
    this.trap = this.factory.create(this.panel().nativeElement);
    this.trap.focusInitialElementWhenReady();
  }

  ngOnDestroy() {
    this.trap?.destroy();
  }
}
```

## 77: How do you track how an element received focus with FocusMonitor?

Inject `FocusMonitor` and call `monitor(element)`. It returns an observable of the focus origin. Call `stopMonitoring(element)` when you are done. Unlike `cdkMonitorElementFocus`, this works on any element you hold a reference to, and it can also watch a whole subtree with `monitor(element, true)`.

```ts
import { FocusMonitor } from "@angular/cdk/a11y";

const origin$ = inject(FocusMonitor).monitor(this.button.nativeElement);
origin$.subscribe((origin) => (this.showRing = origin === "keyboard"));
```

## 78: How do you announce an error without moving focus?

Put the error text in a live region with `cdkAriaLive` set to `'assertive'`, or call `LiveAnnouncer.announce()` with `'assertive'`. Keep focus on the field the user is working in. Screen readers announce the error while the focus stays where it is.

```ts
this.announcer.announce("Email is required", "assertive");
```

## 79: How do you read the current breakpoint in a component?

Call `BreakpointObserver.observe()` with one or more queries. The result emits a `BreakpointState` with a `matches` flag and a `breakpoints` map. The `Breakpoints` constants cover the common device sizes, such as `Breakpoints.Handset`, `Breakpoints.Tablet` and `Breakpoints.TabletLandscape`. Convert the stream to a signal when a template needs it.

```ts
import { BreakpointObserver, Breakpoints } from "@angular/cdk/layout";
import { toSignal } from "@angular/core/rxjs-interop";
import { map } from "rxjs";

const observer = inject(BreakpointObserver);
const isWide = toSignal(
  observer
    .observe([Breakpoints.Handset, Breakpoints.Tablet])
    .pipe(map((s) => s.matches)),
  { initialValue: false },
);
```

## 80: How do you match a custom media query with BreakpointObserver?

Pass any media query string to `observe()`. The observer evaluates it with `matchMedia` and emits when the result changes. Use the query form when the breakpoints in `Breakpoints` do not match your design.

```ts
inject(BreakpointObserver)
  .observe("(min-width: 900px) and (prefers-reduced-motion: no-preference)")
  .subscribe((state) => (this.animate = state.matches));
```

## 81: What does ViewportRuler give you?

`ViewportRuler` reads the size and scroll position of the viewport. Its `getViewportSize()` method returns the current width and height, and `getViewportScrollPosition()` returns the scroll offset. Its `change()` method returns an observable that emits when the window resizes or scrolls. Overlays use it to decide where a panel fits. Use it when you need the viewport size outside a component template.

## 82: How do you support right-to-left layouts with the CDK?

Read the `Directionality` service, which exposes the current `value` as `'ltr'` or `'rtl'`, and its `change` observable. The `dir` attribute on a parent element sets the direction for its children. The virtual scroll viewport, overlays and drag-drop read the same service, so they follow the page direction without extra code.

```ts
import { Directionality } from "@angular/cdk/bidi";

const dir = inject(Directionality);
console.log(dir.value); // 'ltr' or 'rtl'
dir.change.subscribe((value) => this.onDirectionChange(value));
```

## 83: How do you guard CDK code for server-side rendering?

Inject `Platform` and check `isBrowser` before you touch `window`, `document` or `ResizeObserver`. Overlays, focus traps, drag-drop and the clipboard need a browser, so create them in `afterNextRender` or after an `isBrowser` check, not in a field initializer that runs on the server.

```ts
import { afterNextRender, inject } from '@angular/core';
import { Platform } from '@angular/cdk/platform';

constructor() {
  if (inject(Platform).isBrowser) {
    afterNextRender(() => this.setUpDrag());
  }
}
```

## 84: What do itemSize, minBufferPx and maxBufferPx control in the virtual scroll viewport?

`itemSize` is the height in pixels of one row, used to compute how many rows fit. `minBufferPx` is the amount of content, in pixels, the viewport keeps rendered before the visible area. `maxBufferPx` is the amount of content the viewport aims to render when it refreshes its range after a scroll. Raise the buffer values if you see blank space during fast scrolls, and lower them to save DOM nodes.

```html
<cdk-virtual-scroll-viewport
  itemSize="40"
  [minBufferPx]="400"
  [maxBufferPx]="600"
  class="viewport"
>
  <div *cdkVirtualFor="let item of items" class="row">{{ item }}</div>
</cdk-virtual-scroll-viewport>
```

## 85: How do you jump to an item in a virtual list?

Get the viewport with a template reference or `viewChild` and call `scrollToIndex(index, behavior)`. The `scrolledIndexChange` output emits the index of the first visible item as the user scrolls. Use the pair to build a jump-to-row feature or to save the scroll position.

```ts
import { viewChild } from '@angular/core';
import { CdkVirtualScrollViewport } from '@angular/cdk/scrolling';

viewport = viewChild.required(CdkVirtualScrollViewport);

jumpTo(index: number) {
  this.viewport().scrollToIndex(index, 'smooth');
}
```

## 86: How do you build a horizontal virtual list?

Set the `orientation` property of the viewport to `'horizontal'`. The viewport then uses the width for its size and scrolls on the x axis. The `itemSize` value is now a width in pixels. Give the viewport a fixed width, and make each item the size you set in `itemSize`.

```html
<cdk-virtual-scroll-viewport
  orientation="horizontal"
  itemSize="120"
  class="strip"
>
  <div *cdkVirtualFor="let photo of photos" class="thumb">{{ photo.name }}</div>
</cdk-virtual-scroll-viewport>
```

## 87: How do you limit the size of an autosized textarea?

Set `cdkAutosizeMinRows` and `cdkAutosizeMaxRows` on a `textarea` with `cdkTextareaAutosize`. The textarea grows as the user types, from the minimum number of rows up to the maximum. After the maximum, it scrolls.

```html
<textarea
  cdkTextareaAutosize
  cdkAutosizeMinRows="3"
  cdkAutosizeMaxRows="10"
  [(ngModel)]="notes"
></textarea>
```

## 88: What do you do when Clipboard.copy returns false?

`copy()` returns `false` when the browser refuses the copy, for example when the document does not have focus. Show a fallback to the user, such as a text box with the value selected, so they can copy it by hand. Do not assume the copy worked without reading the return value.

```ts
copy(value: string) {
  if (!this.clipboard.copy(value)) {
    this.showManualCopy.set(true);
  }
}
```

## 89: How do you use the cdkCopyToClipboardAttempts input?

`cdkCopyToClipboardAttempts` sets how many times the directive tries the copy before it gives up. Use a higher count when the copy can fail for a short time, such as when the document does not have focus. The `copied` output fires after the copy succeeds, so you can show a message only in that case.

```html
<button
  [cdkCopyToClipboard]="token"
  [cdkCopyToClipboardAttempts]="3"
  (cdkCopyToClipboardCopied)="showToast()"
>
  Copy token
</button>
```

## 90: How does SelectionModel work?

`SelectionModel` from `@angular/cdk/collections` tracks selected values. Create it with `new SelectionModel<T>(multiple)`. Call `select()`, `deselect()`, `toggle()` and `clear()` to change the set, and `isSelected()` to read it. The `changed` observable emits what was added and removed.

```ts
import { SelectionModel } from "@angular/cdk/collections";

const selection = new SelectionModel<number>(true);
selection.select(1, 2);
selection.isSelected(2); // true
selection.changed.subscribe((change) =>
  console.log(change.added, change.removed),
);
```

## 91: When would you use the activedescendant pattern in cdkListbox?

`cdkListboxUseActiveDescendant` keeps DOM focus on the listbox and moves a visual highlight with `aria-activedescendant`. The default uses roving tabindex, which moves real focus between options. Use active descendant for comboboxes, where the text input must keep focus while the user arrows through the options.

```html
<ul cdkListbox [cdkListboxUseActiveDescendant]="true" class="suggestions">
  @for (s of suggestions; track s) {
  <li [cdkOption]="s">{{ s }}</li>
  }
</ul>
```

## 92: How do you write a unit test that uses a CDK harness?

Import `TestbedHarnessEnvironment` from `@angular/cdk/testing/testbed`. Create the loader with `TestbedHarnessEnvironment.loader(fixture)` or `documentRootLoader(fixture)` for overlays, which render outside the fixture. Ask the loader for a harness, then call its methods. The harness waits for the app to be stable before it reads or changes the DOM.

```ts
import { TestbedHarnessEnvironment } from "@angular/cdk/testing/testbed";

const loader = TestbedHarnessEnvironment.loader(fixture);
const counter = await loader.getHarness(CounterHarness);
await counter.clickIncrement();
expect(await counter.getValue()).toBe("1");
```

## 93: How do you write a custom harness for your own component?

Extend `ComponentHarness`, set a static `hostSelector` that matches the component's element, and add methods that use `locatorFor()` to find children. The `locatorFor` call returns a function that finds an element or harness inside the host. Keep harnesses free of details about the implementation, so tests keep working when markup changes.

```ts
import { ComponentHarness } from "@angular/cdk/testing";

export class CounterHarness extends ComponentHarness {
  static hostSelector = "app-counter";
  private increment = this.locatorFor("button.inc");
  private value = this.locatorFor(".value");

  async clickIncrement() {
    await (await this.increment()).click();
  }

  async getValue() {
    return (await this.value()).text();
  }
}
```

## 94: How do you test a dialog opened with the CDK Dialog service?

The dialog renders outside the fixture root, so query it from the document. Create a loader with `TestbedHarnessEnvironment.documentRootLoader(fixture)` and use `getHarness()` on your dialog harness. Close the dialog through a button or the Escape key in the test, and check that the `closed` result is what you expect.

```ts
const documentLoader = TestbedHarnessEnvironment.documentRootLoader(fixture);
const confirm = await documentLoader.getHarness(ConfirmDialogHarness);
await confirm.confirm();
```

## 95: What does forceStabilize do in a harness environment?

`forceStabilize()` runs change detection and waits for pending tasks so that the DOM matches the component state. Harness methods call it for you, but you may need it in a test that changes state directly on a component. Use it after you set a signal or call a method that does not go through a harness.

```ts
fixture.componentInstance.count.set(5);
await TestbedHarnessEnvironment.loader(fixture).forceStabilize();
```

## 96: How do you set a stepper to start on a specific step?

Set the `selectedIndex` input on `cdkStepper`. The `selectionChange` output fires when the user moves to another step, and `selectedIndexChange` lets you keep the index in a signal or form state. This is how you restore progress after a page reload.

```html
<div
  cdkStepper
  [selectedIndex]="savedStep()"
  (selectedIndexChange)="savedStep.set($event)"
>
  ...
</div>
```

## 97: How do you add a custom drag preview that follows the pointer?

Use `*cdkDragPreview` with a template that shows the dragged content, and set `cdkDragPreviewContainer` to `'parent'` if the preview must stay inside a container for positioning. The preview is a copy of the element by default. Use a custom template when the item is large or has content that should not be copied.

```html
<div cdkDrag cdkDragPreviewContainer="parent" class="card">
  {{ card.title }}
  <div *cdkDragPreview class="card-ghost">{{ card.title }}</div>
</div>
```

## 98: How do you make only part of an item draggable?

Put `cdkDragHandle` on the child element that users press. Only that element starts a drag, and the rest of the `cdkDrag` element behaves normally. Use it on a grip icon in a list or on a header bar in a floating window.

```html
<div cdkDrag class="window">
  <header cdkDragHandle>Window title</header>
  <div class="content">Body text is not draggable.</div>
</div>
```

## 99: How do you turn dragging off for one item or for a whole list?

Use `[cdkDragDisabled]="true"` on a `cdkDrag` to stop one item from moving. Use `[cdkDropListDisabled]="true"` on a `cdkDropList` to stop the whole list from accepting or starting drags. Binding these inputs to a signal lets a read-only mode switch off drag without removing the directives.

```html
<ul cdkDropList [cdkDropListDisabled]="locked()">
  @for (item of items(); track item.id) {
  <li cdkDrag [cdkDragDisabled]="item.pinned">{{ item.name }}</li>
  }
</ul>
```

## 100: How do you turn off auto-scroll in a drop list, or change its speed?

Set `cdkDropListAutoScrollDisabled` to `true` to stop the list from scrolling while an item is dragged near its edge. Use `cdkDropListAutoScrollStep` to change how many pixels the list scrolls each frame. Turn auto-scroll off if the list sits inside a container that already scrolls, to avoid two containers fighting for the same drag.

```html
<div class="scroller">
  <ul cdkDropList [cdkDropListAutoScrollStep]="4">
    ...
  </ul>
</div>
```

# Advanced Questions (101-150)

## 101: How does the overlay system create and place its DOM?

`Overlay.create()` builds an `OverlayRef` with a pane element and a host element inside a shared overlay container. The container is appended to the document body, so overlays sit outside ancestor `overflow` and stacking contexts. The `PositionStrategy` writes CSS positions to the pane, and the `ScrollStrategy` reacts to scroll events. `OverlayKeyboardDispatcher` routes Escape to the top-most overlay, and `OverlayOutsideClickDispatcher` routes outside clicks, so nested overlays close in order.

## 102: What does OverlayContainer do, and when would you swap it?

`OverlayContainer` owns the DOM element that holds every overlay pane. The default container is a `div` appended to `body`. `FullscreenOverlayContainer` is the variant that moves the container into the fullscreen element, so overlays still show when an element is in fullscreen mode. You can provide a custom container when the default location breaks your layout, but keep the same contract: one container element that the overlays attach to.

## 103: How do you show an overlay above a native fullscreen element?

Provide `FullscreenOverlayContainer` in the app or the component that opens the overlays. Without it, the overlay container is attached to `body`, and the browser hides everything outside the fullscreen element. The fullscreen container listens for fullscreen changes and moves itself into the active element.

```ts
import { Component } from "@angular/core";
import {
  FullscreenOverlayContainer,
  OverlayContainer,
} from "@angular/cdk/overlay";

@Component({
  selector: "app-player",
  providers: [
    { provide: OverlayContainer, useClass: FullscreenOverlayContainer },
  ],
  template: "<video controls></video>",
})
export class Player {}
```

## 104: How does the CDK handle change detection for drag and drop?

`CdkDrag` and `CdkDropList` track the pointer and move the preview with style updates, and `DragDropRegistry` shares that pointer state across drag sources. Your template only needs to update when your own state changes, so keep the drop results in signals or in `OnPush` state that you replace on each change.

## 105: Does the CDK work in a zoneless application?

Angular CDK 22 supports zoneless applications, and the overlay, dialog, menu and drag-drop features are used in them. Check each feature in your own app with tests, because code that relies on zone-triggered refresh, such as a `setTimeout` that updates state without a signal, must move to signals or to `ChangeDetectorRef`.

## 106: What changed in CDK 22 that breaks upgrades?

The main code-level change is that `FocusTrap` and `ConfigurableFocusTrap` constructors take an `Injector` parameter. If your code calls `new FocusTrap(...)` directly, pass an injector or switch to `FocusTrapFactory`. The 22.0 release also removed `ArrowViewState`, which is absent from the 22.3.5 typings. Check the release notes for the version you move to, and run `ng update @angular/cdk` first.

## 107: How does ng update help with CDK upgrades?

The package ships an `ng-update` schematic, and its `migration.json` lists a `migration-v22` entry that updates the CDK to v22. `ng update @angular/cdk` runs the migrations that apply to your version, so you do not have to find every renamed symbol yourself. Read the release notes for changes the schematic does not cover.

## 108: Should a new headless component use Angular Aria or the CDK?

Angular Aria, `@angular/aria`, is the newer package of headless directives for WAI-ARIA patterns such as Tabs, Accordion, Menu, Listbox, Combobox and Tree. It covers keyboard handling, ARIA attributes and focus for those patterns. The CDK has lower-level building blocks, including overlay, portal, drag-drop, virtual scroll and table, that Aria does not cover. For a new pattern that Aria provides, start from Aria. For layout, data or overlay work, use the CDK, and use both where a component needs both.

## 109: How do you make an overlay work with server-side rendering?

Create overlays only in the browser. Inject `Platform` and check `isBrowser`, or call `overlay.create()` from an event handler, which runs only after hydration. Do not call `document` or `window` in field initializers, and do not open an overlay during the server render. Test the page with the SSR build so you catch the places that touch the DOM too early.

## 110: What are the hydration concerns for CDK components?

CDK components that render on the server must produce the same DOM as the client. Overlays are attached to the body after the first render, so a dialog that opens on load can mismatch. Open overlays after `afterNextRender` or from a user action. Keep the static template the same on both sides, and avoid reading viewport size during the server render.

## 111: How does cdk-table improve performance on large data?

`recycleRows` on `cdk-table` reuses row DOM nodes instead of destroying and creating them when the data changes. The `trackBy` input tells the table which row is which, so a row that has the same identity is not rebuilt. Combine these with a virtual scroll viewport for very large tables. Recycling works best when the row templates are the same for every row, so `multiTemplateDataRows` with many different row shapes can reduce the benefit.

## 112: How do you choose between FixedSizeVirtualScrollStrategy and a custom strategy?

`FixedSizeVirtualScrollStrategy` is what `cdk-virtual-scroll-viewport[itemSize]` uses. It assumes every row has the same height, so it can compute offsets with a simple multiplication. Rows with varying heights need a custom `VirtualScrollStrategy` that measures each item, or a different list design such as a paged list. Use the fixed strategy whenever the design allows it, because it is fast and predictable.

## 113: How does the CDK handle passive event listeners?

The CDK uses `normalizePassiveListenerOptions` and `supportsPassiveEventListeners` to add touch and wheel listeners in a way that avoids scroll-blocking warnings in browsers. Passive listeners let the browser scroll without waiting for the handler. The drag module relies on this for smooth touch dragging, so do not replace its listeners with `{ passive: false }` in your own code unless you need to call `preventDefault()`.

## 114: What are the trade-offs between reposition and block scroll strategies?

`reposition()` keeps the overlay attached to its origin while the page scrolls, which suits menus and tooltips. The cost is a position update on every scroll event. `block()` stops the page from scrolling, which suits modals. `close()` is simpler, and it closes the overlay as soon as the page moves. Choose by user expectation, and avoid `reposition()` for overlays with heavy content, because each scroll recalculates their position.

## 115: How does FlexibleConnectedPositionStrategy pick a position?

It tries each `ConnectionPositionPair` in order and uses the first one where the overlay fits in the viewport. If none fits, it uses the best fallback. The `positionChanges` observable emits a `ConnectedOverlayPositionChange` when the chosen position changes, so you can change the arrow direction or the styles. Set `push()` on the strategy to move the overlay inside the viewport when no pair fits exactly.

```ts
const strategy = this.overlay
  .position()
  .flexibleConnectedTo(this.origin)
  .withPositions(this.positions)
  .withPush(true);

strategy.positionChanges.subscribe((change) => {
  this.placement.set(
    change.connectionPair.overlayY === "bottom" ? "above" : "below",
  );
});
```

## 116: How does focus management in a dialog work?

`Dialog` puts a `cdkTrapFocus`-style trap on the dialog container, so Tab stays inside it. When the dialog opens, focus moves to the first focusable element, or to the container. When the dialog closes, `restoreFocus` returns focus to the element that had it before. The `ariaModal` setting marks the dialog to assistive technology. Review the initial focus target for dialogs with forms, because the first field is often a poor choice for a destructive confirmation.

## 117: Why is drag-drop not keyboard accessible by default?

The CDK drag module works with pointer and touch input. It does not ship a keyboard mode that lets a user pick up an item with a key, move it and drop it. If your list must be operable by keyboard, add keyboard commands yourself, such as Alt+Arrow to move an item one position, and call `moveItemInArray` from them. Announce each move with `LiveAnnouncer`, so the change is clear to screen reader users.

```ts
@HostListener('keydown', ['$event'])
onKey(event: KeyboardEvent) {
  if (event.altKey && event.key === 'ArrowUp') {
    moveItemInArray(this.items, this.index, this.index - 1);
    this.index--;
    this.announcer.announce(`Moved to position ${this.index + 1}`);
  }
}
```

## 118: What is the difference between roving tabindex and aria-activedescendant in the CDK listbox?

Roving tabindex gives one option a `tabindex` of `0` and the rest `-1`, and it moves real DOM focus with arrow keys. `aria-activedescendant` keeps focus on the listbox and points the assistive technology at the active option by id. Roving tabindex suits a standalone list, and active descendant suits a combobox, where the text input must keep focus. The CDK supports both through `cdkListboxUseActiveDescendant`.

## 119: How does the CDK menu keep track of nested menus?

The menu module keeps a `MenuStack` of open menus, provided with `MENU_STACK` or `PARENT_OR_NEW_MENU_STACK_PROVIDER`. When a user opens a submenu, the stack records the parent. `MenuTracker` helps the stack track which item is active. Put your own menu components in a stack only when you need the same behavior as the CDK menus.

## 120: How does the tree key manager handle keyboard navigation?

`TreeKeyManager` maps arrow keys to tree operations. Right opens a closed node or moves to the first child, Left closes a node or moves to its parent, and Up and Down move through the visible nodes. The CDK tree uses it for keyboard navigation automatically. `NOOP_TREE_KEY_MANAGER_FACTORY_PROVIDER` swaps in a key manager that does nothing, which you can use when a tree is only for display.

## 121: What are the trade-offs between FlatTreeControl and NestedTreeControl?

`FlatTreeControl` works with a flat list where each node has a level. It makes indentation, filtering and virtual scrolling simple, because the visible rows are an array. `NestedTreeControl` works with nested data and renders children inside their parent node. It fits data that already comes nested, but filtering and virtual scrolling need more work. Use the flat form for large or filterable trees.

## 122: How do sticky columns work in cdk-table?

Set `sticky` on a `cdkColumnDef` to pin the column to the start edge of the table, or `stickyEnd` to pin it to the end edge. The table then applies sticky positioning and updates the offsets when the widths change. Sticky positioning needs the table to scroll inside a container with a fixed width, and each column needs a width that the browser can measure.

```html
<ng-container cdkColumnDef="name" sticky>
  <th cdk-header-cell *cdkHeaderCellDef>Name</th>
  <td cdk-cell *cdkCellDef="let row">{{ row.name }}</td>
</ng-container>
```

## 123: How does the CDK respond to scroll in nested containers?

`ScrollDispatcher` listens for scroll events on the window and on every element marked with `cdkScrollable`. Overlays subscribe to it, so an overlay attached to a control inside a scrolled panel follows that panel. If a scrolling element is not marked with `cdkScrollable`, the overlay may not reposition, and a menu can appear in the wrong place. Mark each scrolling container that holds overlay origins.

## 124: How do nested dialogs find their parent?

The `Dialog` service keeps a reference to a parent dialog when one is open above it, so a dialog opened from inside another dialog is tracked as its child. `DialogConfig` has a `viewContainerRef` option that decides where the dialog sits in Angular's logical component tree, which affects what it can inject.

## 125: How would you design a wizard with validation on the CDK stepper?

Use `cdkStepper` with `linear` set, so the user cannot skip steps. Give each `cdk-step` a `stepControl` that points to its form group. The next button is blocked until that form is valid. Store the step index in a signal, so a refresh restores progress through `selectedIndex`. Use the validity of each form, not the index, to decide whether a step is complete.

```html
<div
  cdkStepper
  [linear]="true"
  [selectedIndex]="step()"
  (selectedIndexChange)="step.set($event)"
>
  <cdk-step [stepControl]="accountForm" label="Account">
    <form [formGroup]="accountForm">...</form>
    <button cdkStepperNext [disabled]="accountForm.invalid">Next</button>
  </cdk-step>
</div>
```

## 126: How would you build a command palette with the CDK?

Open the palette in an overlay with `Overlay.create()` and a `GlobalPositionStrategy`, and attach a `ComponentPortal` for the palette. Put `cdkTrapFocus` on the panel so Tab stays inside it. Put a search input at the top and a `cdkListbox` with `cdkOption` items under it, using active descendant, so the input keeps focus while the user arrows through the results. Close the overlay on Escape and on backdrop click, and dispose it when the palette closes.

```ts
openPalette() {
  this.ref = this.overlay.create({
    hasBackdrop: true,
    positionStrategy: this.overlay.position().global().top('15vh').centerHorizontally(),
  });
  this.ref.backdropClick().subscribe(() => this.closePalette());
  this.ref.attach(new ComponentPortal(Palette, this.vcr));
}

closePalette() {
  this.ref?.dispose();
}
```

## 127: How would you build a Kanban board with drag-drop?

Wrap the columns in a `cdkDropListGroup` so cards move between them. Give each column a `cdkDropList` with `cdkDropListData` set to that column's array. In the drop handler, use `moveItemInArray` for the same column and `transferArrayItem` for a different one, then update the card's status. Use `cdkDropListEnterPredicate` to block moves that break a rule, such as a column with a work-in-progress limit.

```ts
drop(event: CdkDragDrop<Card[]>) {
  if (event.previousContainer === event.container) {
    moveItemInArray(event.container.data, event.previousIndex, event.currentIndex);
  } else {
    transferArrayItem(event.previousContainer.data, event.container.data, event.previousIndex, event.currentIndex);
    event.container.data[event.currentIndex].status = event.container.id;
  }
}
```

## 128: How would you virtualize a chat list with messages of different heights?

`FixedSizeVirtualScrollStrategy` needs a single row height, so it does not fit a chat with mixed message sizes. Use a custom `VirtualScrollStrategy` that keeps a cache of measured heights and computes offsets from it, or use a windowing library that handles variable sizes. Keep the viewport scroll at the bottom when new messages arrive, and call `scrollToIndex` when the user jumps to a message. Measure after each render, because estimates drift when the text wraps.

## 129: How would you make an accessible modal dialog with the CDK?

Open it with `Dialog.open()`, and set `ariaLabel` or `ariaLabelledBy` in the config, so the dialog has an accessible name. Keep `disableClose` off, so Escape closes it. Set `restoreFocus` to `true` so focus returns to the button that opened it. Give the first focusable element, usually the heading or the first field, the initial focus. Test with a screen reader and with keyboard only, and confirm that Tab does not leave the dialog.

```ts
const ref = this.dialog.open(EditProfile, {
  ariaLabelledBy: "profile-title",
  restoreFocus: true,
});
```

## 130: How would you build a tooltip that opens on hover and closes on Escape?

Use a `FlexibleConnectedPositionStrategy` anchored to the trigger, and attach a small `ComponentPortal` on `mouseenter` after a short delay. Close it on `mouseleave`, and also on Escape. Escape handling can come from the keyboard dispatcher that the overlay already uses, or from a `keydown` listener on the trigger. Mark the tooltip with `role="tooltip"` and link it to the trigger with `aria-describedby`, using `AriaDescriber` from the a11y entry point.

## 131: How do you avoid memory leaks with CDK overlays and subscriptions?

Dispose every `OverlayRef` you create, and unsubscribe from `backdropClick()`, `detachments()` and `keydownEvents()`. Use `takeUntilDestroyed()` or `DestroyRef.onDestroy` in components. If an overlay is created in a service, dispose it when its owner is destroyed, or the pane stays in the DOM. Check with a test that counts the `.cdk-overlay-pane` elements after the component is removed.

```ts
import { takeUntilDestroyed } from '@angular/core/rxjs-interop';

private destroyRef = inject(DestroyRef);

open() {
  const ref = this.overlay.create();
  ref.backdropClick().pipe(takeUntilDestroyed(this.destroyRef)).subscribe(() => ref.dispose());
  this.destroyRef.onDestroy(() => ref.dispose());
}
```

## 132: How do you test drag-drop logic without a browser?

Keep the order logic in plain functions and test them with unit tests. `moveItemInArray` and `transferArrayItem` mutate arrays, so a test can call them directly and check the result. The pointer interaction is best tested in an end-to-end browser test that drags with real mouse events. A unit test of the `cdkDropListDropped` handler covers most of the business logic.

```ts
const items = ["a", "b", "c"];
moveItemInArray(items, 0, 2);
expect(items).toEqual(["b", "c", "a"]);
```

## 133: How do you show content in a popup window with a portal?

Wrap the content in a `DomPortal` and attach it to a `DomPortalOutlet` that points at an element in the popup window's document. Detach the portal when the popup closes, so the outlet does not hold a node from a closed window.

## 134: How do you manage several overlays so Escape closes only the top one?

The keyboard dispatcher gives the Escape key to the most recent overlay. You do not need to handle the order yourself for overlays created with `Overlay.create()`, as long as each overlay has `keydownEvents()` wired up or uses the default config. Check that a custom overlay that calls `stopPropagation` on Escape does not block its parent from closing.

## 135: What does the observers entry point add?

`@angular/cdk/observers` provides `ContentObserver`, which watches DOM content changes through a `MutationObserver`, and `MutationObserverFactory`, which creates those observers. The `cdkObserveContent` directive uses the service. Use the service when your code needs to start and stop watching for a list of elements, and use the directive when a template needs to react to content changes.

## 136: What does the layout entry point's MediaMatcher do?

`MediaMatcher` wraps the browser's `matchMedia` call. `BreakpointObserver` uses it internally. Use `MediaMatcher` directly when you need a single query result and do not want the observable API.

## 137: How do you migrate from NgModule imports to standalone CDK imports?

Replace each module import with the directives it exports. For example, `CdkTableModule` exports `CdkTable`, `CdkColumnDef`, `CdkHeaderRowDef` and the cell directives, so list those in the component `imports` array. Keep the module when a library still expects it, because both styles work. Remove the module import only after the template compiles without it, and run the tests.

```ts
// before
imports: [CdkTableModule];

// after
imports: [
  CdkTable,
  CdkColumnDef,
  CdkHeaderCellDef,
  CdkCellDef,
  CdkHeaderRowDef,
  CdkRowDef,
  CdkHeaderCell,
  CdkCell,
  CdkHeaderRow,
  CdkRow,
];
```

## 138: When would you choose cdk-table over a native table or a grid library?

Choose `cdk-table` when you need full control of markup and styles, with headless behavior such as column definitions, sticky columns, row templates and the data source contract. A native `table` is simpler when the data is small and static. A grid library gives you sorting, filtering, editing and grouping out of the box, at the cost of a larger API surface and its own styling. For a design system, `cdk-table` plus your own styles is a common middle ground.

## 139: When is the CDK virtual scroll better than pagination?

Virtual scroll keeps the whole list in one scrolling area, which suits feeds, logs and large lookup lists where users scroll. Pagination suits data that users browse by page, or data that comes from a server in pages. Virtual scroll needs a fixed height and row sizes, and it can make find-in-page harder. Pagination adds a load step for each page, but the DOM stays small in both cases.

## 140: What security issues matter when you use the Clipboard service?

`copy()` writes plain text, so it does not run scripts from the copied string, and a copied value is not HTML. Still, avoid copying secrets such as tokens to the clipboard without a clear user action, because other apps can read the clipboard. Make the copy happen on a user click, and show the copied value on screen so users know what they put on the clipboard.

## 141: What security concerns apply to overlays and dialogs?

Overlays are plain DOM elements, so they do not add a security boundary. Use `Dialog` and `Overlay` to show content, and sanitize any HTML you pass into the template, as you would anywhere else in Angular. Make sure a dialog that asks for a decision cannot be dismissed without an answer when that matters, by setting `disableClose`. Avoid showing overlays that imitate native browser prompts.

## 142: What are the accessibility responsibilities that the CDK does not take over?

The CDK provides focus traps, live announcements and roving focus, but it does not check contrast, label every control or write meaningful text. You still give each dialog a name, each icon button an accessible label, and each menu item text that makes sense out of context. Test with screen readers and keyboard-only navigation, because the CDK cannot tell whether your labels are useful.

## 143: How do you upgrade the CDK in a monorepo that uses Material too?

Upgrade `@angular/cdk` and `@angular/material` to the same major version, since Material depends on the CDK's internals. Run `ng update @angular/cdk @angular/material` so both schematics run in one pass. Build the whole workspace, run the tests, and check overlays, dialogs and tables, because those are the shared parts most likely to change.

## 144: What does the migration.json file do during ng update?

`migration.json` lists the schematic migrations that run when you update the package. Each entry names a schematic and the version it targets, and `ng update` runs the ones that apply to your upgrade. A migration can rename symbols or change calls. Review the diff after the update, because a migration may not cover every custom use.

## 145: How do CDK overlays handle a transformed ancestor?

An overlay attaches to the overlay container on `body`, so a `transform` on an ancestor does not clip it. Positioning still uses the origin's on-screen position, so the overlay lines up with the trigger. Some scroll containers need `cdkScrollable` so the overlay follows the scroll. Test the positions after you add a transform or a zoom to the page, because the math depends on the viewport.

## 146: Which CDK entry points ship prebuilt CSS, and why does that matter?

The `a11y`, `overlay` and `text-field` entry points have prebuilt CSS files in the package. The overlay styles set the base positioning and the pane styles that the overlay needs to work. If you skip them, overlays can appear in the wrong place or without a backdrop. Include only the files for the entry points you use, and check that your global styles do not override the overlay pane.

## 147: How does tree-shaking work with CDK secondary entry points?

Each entry point is a separate bundle with its own exports, so an import from `@angular/cdk/clipboard` does not pull in the table or the drag-drop code. This keeps bundle sizes small when you use one feature. Avoid importing from the `private` entry point or a root barrel, because those pull in more code and may change without notice.

## 148: How do you connect a CDK data source to signals?

Use `toObservable` to turn a signal into an observable for a custom `DataSource`. Use `toSignal` for the opposite direction, when a template needs a data stream as a signal. Keep the table's `dataSource` input stable, and push new arrays through an observable so the table updates its rows. In a zoneless app, this pattern avoids manual change detection calls.

```ts
import { Signal } from "@angular/core";
import { DataSource } from "@angular/cdk/collections";
import { toObservable } from "@angular/core/rxjs-interop";
import { Observable } from "rxjs";

export class SignalSource<T> extends DataSource<T> {
  constructor(private rows: Signal<T[]>) {
    super();
  }
  connect(): Observable<T[]> {
    return toObservable(this.rows);
  }
  disconnect() {}
}
```

## 149: Is the Angular CDK still maintained, and how often does it release?

Yes. The CDK is part of the Angular Components repository and ships with a version that matches Angular. The 22.x line has regular patch releases, and the package peer dependencies cover Angular 22 and 23. It is not in maintenance mode. Check the changelog for each release, and pin a major version that matches your Angular major version.

## 150: How would you design a headless component library on top of the CDK?

Pick the entry points that match each pattern. Use overlay and portal for floating panels, a11y for focus traps and announcements, and the listbox, menu or tree modules for keyboard behavior, and style the result yourself. Expose inputs and outputs that match the CDK, such as `cdkDropListDropped`, so users learn one set of names. Keep the public API small, test each component with a harness, and document which CDK entry points you depend on so upgrades stay predictable.
