# Foundation for Sites Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 interview questions and answers about Foundation for Sites: 50 easy, 50 moderate and 50 advanced. The answers target foundation-sites 6.9.0, the latest stable release on npm. Foundation is framework-agnostic and depends on jQuery, so the Angular examples use Angular 22 with TypeScript and wrap the plugins in directives.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Foundation for Sites, and what does it include?](#1-what-is-foundation-for-sites-and-what-does-it-include)
- [2: Is Foundation for Sites an Angular library?](#2-is-foundation-for-sites-an-angular-library)
- [3: Which version should a new project use, and how current is it?](#3-which-version-should-a-new-project-use-and-how-current-is-it)
- [4: How do you install Foundation for Sites in an Angular project?](#4-how-do-you-install-foundation-for-sites-in-an-angular-project)
- [5: Which peer dependencies does foundation-sites 6.9.0 declare?](#5-which-peer-dependencies-does-foundation-sites-690-declare)
- [6: What is the XY grid, and which grid does Foundation use by default?](#6-what-is-the-xy-grid-and-which-grid-does-foundation-use-by-default)
- [7: Which classes make up a basic Foundation grid?](#7-which-classes-make-up-a-basic-foundation-grid)
- [8: What are the default breakpoints in Foundation for Sites?](#8-what-are-the-default-breakpoints-in-foundation-for-sites)
- [9: What do the small-, medium- and large- prefixes mean in grid classes?](#9-what-do-the-small--medium--and-large--prefixes-mean-in-grid-classes)
- [10: What do grid-margin-x and grid-padding-x do?](#10-what-do-grid-margin-x-and-grid-padding-x-do)
- [11: How do you make a column take half the width at medium screens and up?](#11-how-do-you-make-a-column-take-half-the-width-at-medium-screens-and-up)
- [12: What is the grid-container class for?](#12-what-is-the-grid-container-class-for)
- [13: How do the hide-for and show-for classes work?](#13-how-do-the-hide-for-and-show-for-classes-work)
- [14: What does the button class do, and what does button-group add?](#14-what-does-the-button-class-do-and-what-does-button-group-add)
- [15: How do you make a callout with a colour?](#15-how-do-you-make-a-callout-with-a-colour)
- [16: What is the top-bar component used for?](#16-what-is-the-top-bar-component-used-for)
- [17: What are the float classes, and when do you use them?](#17-what-are-the-float-classes-and-when-do-you-use-them)
- [18: What is flex mode, and how do you switch it on?](#18-what-is-flex-mode-and-how-do-you-switch-it-on)
- [19: What does Foundation's JavaScript do when a page loads?](#19-what-does-foundations-javascript-do-when-a-page-loads)
- [20: What does the data-toggler attribute do?](#20-what-does-the-data-toggler-attribute-do)
- [21: How do you open a Reveal modal with a button?](#21-how-do-you-open-a-reveal-modal-with-a-button)
- [22: What markup does an off-canvas menu need?](#22-what-markup-does-an-off-canvas-menu-need)
- [23: What is the Foundation settings file, and why is it imported first?](#23-what-is-the-foundation-settings-file-and-why-is-it-imported-first)
- [24: What does the rem-calc function do?](#24-what-does-the-rem-calc-function-do)
- [25: Where do you set the theme colours, and what is the default primary colour?](#25-where-do-you-set-the-theme-colours-and-what-is-the-default-primary-colour)
- [26: What is Motion UI, and how does Foundation use it?](#26-what-is-motion-ui-and-how-does-foundation-use-it)
- [27: Why does Foundation need jQuery?](#27-why-does-foundation-need-jquery)
- [28: What does the foundation-everything mixin do?](#28-what-does-the-foundation-everything-mixin-do)
- [29: What are the prototype utility classes?](#29-what-are-the-prototype-utility-classes)
- [30: What does the Sticky plugin do?](#30-what-does-the-sticky-plugin-do)
- [31: What does the Equalizer plugin do?](#31-what-does-the-equalizer-plugin-do)
- [32: What is the Orbit plugin?](#32-what-is-the-orbit-plugin)
- [33: What is the Abide plugin used for?](#33-what-is-the-abide-plugin-used-for)
- [34: What is the Dropdown plugin?](#34-what-is-the-dropdown-plugin)
- [35: What is the Interchange plugin?](#35-what-is-the-interchange-plugin)
- [36: What is the Magellan plugin?](#36-what-is-the-magellan-plugin)
- [37: What is the Tabs component?](#37-what-is-the-tabs-component)
- [38: What is the Accordion component?](#38-what-is-the-accordion-component)
- [39: What is the difference between data-open and data-toggle?](#39-what-is-the-difference-between-data-open-and-data-toggle)
- [40: What is the grid-x class used for?](#40-what-is-the-grid-x-class-used-for)
- [41: What form classes does Foundation provide?](#41-what-form-classes-does-foundation-provide)
- [42: What does Foundation's typography look like by default?](#42-what-does-foundations-typography-look-like-by-default)
- [43: What is the media object component?](#43-what-is-the-media-object-component)
- [44: What is the thumbnail component?](#44-what-is-the-thumbnail-component)
- [45: What are the badge and label components?](#45-what-are-the-badge-and-label-components)
- [46: What does the switch component do?](#46-what-does-the-switch-component-do)
- [47: What is the breadcrumbs component?](#47-what-is-the-breadcrumbs-component)
- [48: What is the menu component?](#48-what-is-the-menu-component)
- [49: What is the pagination component?](#49-what-is-the-pagination-component)
- [50: What is the progress bar, and what is the meter?](#50-what-is-the-progress-bar-and-what-is-the-meter)

### Moderate Questions (51-100)

- [51: Why should you not call $(document).foundation() in an Angular app?](#51-why-should-you-not-call-documentfoundation-in-an-angular-app)
- [52: How do you wrap the Reveal plugin in an Angular directive, with correct init and destroy?](#52-how-do-you-wrap-the-reveal-plugin-in-an-angular-directive-with-correct-init-and-destroy)
- [53: Which Reveal options control closing behaviour?](#53-which-reveal-options-control-closing-behaviour)
- [54: How do you open and close a Reveal modal from an Angular component?](#54-how-do-you-open-and-close-a-reveal-modal-from-an-angular-component)
- [55: How do you listen for Reveal's open and close events in Angular?](#55-how-do-you-listen-for-reveals-open-and-close-events-in-angular)
- [56: How do you animate a Reveal modal with Motion UI?](#56-how-do-you-animate-a-reveal-modal-with-motion-ui)
- [57: What do deepLink and updateHistory do in Reveal, and what should an Angular app watch for?](#57-what-do-deeplink-and-updatehistory-do-in-reveal-and-what-should-an-angular-app-watch-for)
- [58: How do the position and alignment options work for Dropdown?](#58-how-do-the-position-and-alignment-options-work-for-dropdown)
- [59: How do you make a Dropdown open on hover?](#59-how-do-you-make-a-dropdown-open-on-hover)
- [60: How do you build an off-canvas menu in an Angular app?](#60-how-do-you-build-an-off-canvas-menu-in-an-angular-app)
- [61: Which Off-canvas options control its behaviour?](#61-which-off-canvas-options-control-its-behaviour)
- [62: How do you open or close an Off-canvas from code?](#62-how-do-you-open-or-close-an-off-canvas-from-code)
- [63: What do multiExpand and allowAllClosed do in Accordion?](#63-what-do-multiexpand-and-allowallclosed-do-in-accordion)
- [64: How do you use deep linking with an Accordion?](#64-how-do-you-use-deep-linking-with-an-accordion)
- [65: How do you switch Tabs programmatically in Foundation?](#65-how-do-you-switch-tabs-programmatically-in-foundation)
- [66: What are the main Tabs options?](#66-what-are-the-main-tabs-options)
- [67: When should you use Foundation Tabs in an Angular app, and when should you use Angular's own tab components?](#67-when-should-you-use-foundation-tabs-in-an-angular-app-and-when-should-you-use-angulars-own-tab-components)
- [68: What are the main Sticky options?](#68-what-are-the-main-sticky-options)
- [69: How do you set up a Sticky element inside an Angular layout?](#69-how-do-you-set-up-a-sticky-element-inside-an-angular-layout)
- [70: What do the Equalizer options do?](#70-what-do-the-equalizer-options-do)
- [71: What are the Magellan options, and what are they for?](#71-what-are-the-magellan-options-and-what-are-they-for)
- [72: Which Orbit options control playback and navigation?](#72-which-orbit-options-control-playback-and-navigation)
- [73: How does Orbit use Motion UI for its transitions?](#73-how-does-orbit-use-motion-ui-for-its-transitions)
- [74: How do you write a custom Abide validator?](#74-how-do-you-write-a-custom-abide-validator)
- [75: What are the trade-offs of using Abide in an Angular app with reactive forms?](#75-what-are-the-trade-offs-of-using-abide-in-an-angular-app-with-reactive-forms)
- [76: How do you render a list of Foundation cells with Angular's @for loop?](#76-how-do-you-render-a-list-of-foundation-cells-with-angulars-for-loop)
- [77: How do you read the current Foundation breakpoint in TypeScript?](#77-how-do-you-read-the-current-foundation-breakpoint-in-typescript)
- [78: How do you change the breakpoints?](#78-how-do-you-change-the-breakpoints)
- [79: How do you write a media query with the Foundation breakpoint mixin?](#79-how-do-you-write-a-media-query-with-the-foundation-breakpoint-mixin)
- [80: What are the trade-offs between the XY grid and the flex grid?](#80-what-are-the-trade-offs-between-the-xy-grid-and-the-flex-grid)
- [81: How do you nest a grid inside a cell?](#81-how-do-you-nest-a-grid-inside-a-cell)
- [82: How do you offset a cell in the XY grid?](#82-how-do-you-offset-a-cell-in-the-xy-grid)
- [83: How do you add a custom colour to the palette?](#83-how-do-you-add-a-custom-colour-to-the-palette)
- [84: How do you include only some components in your Sass build?](#84-how-do-you-include-only-some-components-in-your-sass-build)
- [85: How do you build only CSS from Foundation, without the JavaScript?](#85-how-do-you-build-only-css-from-foundation-without-the-javascript)
- [86: How do you add Foundation's Sass to an Angular project?](#86-how-do-you-add-foundations-sass-to-an-angular-project)
- [87: Why should Foundation's CSS live in global styles, not in component styles?](#87-why-should-foundations-css-live-in-global-styles-not-in-component-styles)
- [88: What does Angular need to load jQuery, and why does the CLI warn about it?](#88-what-does-angular-need-to-load-jquery-and-why-does-the-cli-warn-about-it)
- [89: How do you avoid two jQuery copies in an Angular app?](#89-how-do-you-avoid-two-jquery-copies-in-an-angular-app)
- [90: How do you get the plugin instance attached to an element?](#90-how-do-you-get-the-plugin-instance-attached-to-an-element)
- [91: What happens if you call a plugin method that does not exist through the jQuery bridge?](#91-what-happens-if-you-call-a-plugin-method-that-does-not-exist-through-the-jquery-bridge)
- [92: How do you remove Foundation's event handlers in an Angular directive?](#92-how-do-you-remove-foundations-event-handlers-in-an-angular-directive)
- [93: How do you test a Foundation directive in Angular?](#93-how-do-you-test-a-foundation-directive-in-angular)
- [94: What does Reveal do with focus when it closes?](#94-what-does-reveal-do-with-focus-when-it-closes)
- [95: How does Foundation Tabs support keyboard users?](#95-how-does-foundation-tabs-support-keyboard-users)
- [96: What accessibility options does Orbit provide?](#96-what-accessibility-options-does-orbit-provide)
- [97: How do the Off-canvas trapFocus and autoFocus options help accessibility?](#97-how-do-the-off-canvas-trapfocus-and-autofocus-options-help-accessibility)
- [98: What do the Dropdown trapFocus and autoFocus options do?](#98-what-do-the-dropdown-trapfocus-and-autofocus-options-do)
- [99: Does Foundation respect the prefers-reduced-motion setting?](#99-does-foundation-respect-the-prefers-reduced-motion-setting)
- [100: What is the main trade-off of using jQuery-based Foundation plugins in an Angular app?](#100-what-is-the-main-trade-off-of-using-jquery-based-foundation-plugins-in-an-angular-app)

### Advanced Questions (101-150)

- [101: How does the Foundation plugin base class start an instance?](#101-how-does-the-foundation-plugin-base-class-start-an-instance)
- [102: What does destroy() do, and why does it set the instance's properties to null?](#102-what-does-destroy-do-and-why-does-it-set-the-instances-properties-to-null)
- [103: What does the destroy hook of Reveal do?](#103-what-does-the-destroy-hook-of-reveal-do)
- [104: Why does Reveal move its element, and how does that affect an Angular component?](#104-why-does-reveal-move-its-element-and-how-does-that-affect-an-angular-component)
- [105: Which Foundation plugins attach handlers outside their own element?](#105-which-foundation-plugins-attach-handlers-outside-their-own-element)
- [106: How does Foundation behave during Angular SSR and hydration?](#106-how-does-foundation-behave-during-angular-ssr-and-hydration)
- [107: Why should you start Foundation plugins after hydration, not during it?](#107-why-should-you-start-foundation-plugins-after-hydration-not-during-it)
- [108: How do you avoid duplicate plugin instances in an Angular app?](#108-how-do-you-avoid-duplicate-plugin-instances-in-an-angular-app)
- [109: What is the cost of $(document).foundation(), and how do you limit it?](#109-what-is-the-cost-of-documentfoundation-and-how-do-you-limit-it)
- [110: What are the performance risks of Sticky, Equalizer and Orbit on long pages?](#110-what-are-the-performance-risks-of-sticky-equalizer-and-orbit-on-long-pages)
- [111: How do you reduce the size of the Foundation CSS?](#111-how-do-you-reduce-the-size-of-the-foundation-css)
- [112: How do Foundation's responsive plugins learn about breakpoint changes?](#112-how-do-foundations-responsive-plugins-learn-about-breakpoint-changes)
- [113: How does Foundation interact with Angular's zoneless change detection?](#113-how-does-foundation-interact-with-angulars-zoneless-change-detection)
- [114: What are the security risks of Foundation's data attributes?](#114-what-are-the-security-risks-of-foundations-data-attributes)
- [115: Which jQuery versions are unsafe, and what does foundation-sites declare?](#115-which-jquery-versions-are-unsafe-and-what-does-foundation-sites-declare)
- [116: What does Foundation's Sass compile step require, and what happens with the current Dart Sass?](#116-what-does-foundations-sass-compile-step-require-and-what-happens-with-the-current-dart-sass)
- [117: How do you close an open Reveal or Off-canvas when the Angular router navigates?](#117-how-do-you-close-an-open-reveal-or-off-canvas-when-the-angular-router-navigates)
- [118: How should you manage focus when an Angular route changes inside an open Off-canvas?](#118-how-should-you-manage-focus-when-an-angular-route-changes-inside-an-open-off-canvas)
- [119: How do you announce Abide errors to screen reader users?](#119-how-do-you-announce-abide-errors-to-screen-reader-users)
- [120: How do you upgrade foundation-sites within the 6.x line safely?](#120-how-do-you-upgrade-foundation-sites-within-the-6x-line-safely)
- [121: What is the status of Foundation 7, and how should a team plan for a major upgrade?](#121-what-is-the-status-of-foundation-7-and-how-should-a-team-plan-for-a-major-upgrade)
- [122: How would you move a Foundation Reveal modal to an Angular Material dialog?](#122-how-would-you-move-a-foundation-reveal-modal-to-an-angular-material-dialog)
- [123: How would you move Foundation Off-canvas and Accordion to Angular Material?](#123-how-would-you-move-foundation-off-canvas-and-accordion-to-angular-material)
- [124: What do you keep when you remove the JavaScript and keep only the CSS?](#124-what-do-you-keep-when-you-remove-the-javascript-and-keep-only-the-css)
- [125: How would you design the front end of a marketing site with Foundation in Angular 22?](#125-how-would-you-design-the-front-end-of-a-marketing-site-with-foundation-in-angular-22)
- [126: How does Foundation read the breakpoints at runtime, and why must the CSS and JavaScript match?](#126-how-does-foundation-read-the-breakpoints-at-runtime-and-why-must-the-css-and-javascript-match)
- [127: How do you run Foundation's CSS next to another CSS framework?](#127-how-do-you-run-foundations-css-next-to-another-css-framework)
- [128: What does the error "is not an available method" mean when you use the jQuery bridge?](#128-what-does-the-error-is-not-an-available-method-mean-when-you-use-the-jquery-bridge)
- [129: An Off-canvas menu stays open after a route change on a phone. What do you check?](#129-an-off-canvas-menu-stays-open-after-a-route-change-on-a-phone-what-do-you-check)
- [130: Equalizer shows uneven heights after the data loads asynchronously. How do you fix it?](#130-equalizer-shows-uneven-heights-after-the-data-loads-asynchronously-how-do-you-fix-it)
- [131: A Sticky header does not stick in an Angular layout. What do you check?](#131-a-sticky-header-does-not-stick-in-an-angular-layout-what-do-you-check)
- [132: An Orbit carousel does not auto-play inside a tab or a hidden panel. Why?](#132-an-orbit-carousel-does-not-auto-play-inside-a-tab-or-a-hidden-panel-why)
- [133: Abide ignores fields that Angular adds later with @if. How do you fix it?](#133-abide-ignores-fields-that-angular-adds-later-with-if-how-do-you-fix-it)
- [134: Foundation Tabs deep linking breaks when the Angular router changes the URL. What causes it?](#134-foundation-tabs-deep-linking-breaks-when-the-angular-router-changes-the-url-what-causes-it)
- [135: What accessibility checks should you run on a page that uses Foundation plugins?](#135-what-accessibility-checks-should-you-run-on-a-page-that-uses-foundation-plugins)
- [136: Is the default secondary colour in Foundation's palette accessible on white?](#136-is-the-default-secondary-colour-in-foundations-palette-accessible-on-white)
- [137: How do you add a dark theme to a Foundation site?](#137-how-do-you-add-a-dark-theme-to-a-foundation-site)
- [138: How do you show one Reveal modal for many items in an Angular list?](#138-how-do-you-show-one-reveal-modal-for-many-items-in-an-angular-list)
- [139: Why do ids matter for Foundation plugins in a repeated template?](#139-why-do-ids-matter-for-foundation-plugins-in-a-repeated-template)
- [140: How does Foundation's CSS handle the closed state of a Reveal before the JavaScript runs?](#140-how-does-foundations-css-handle-the-closed-state-of-a-reveal-before-the-javascript-runs)
- [141: Which parts of Foundation depend on the browser's layout engine, and why does that matter for SSR?](#141-which-parts-of-foundation-depend-on-the-browsers-layout-engine-and-why-does-that-matter-for-ssr)
- [142: Foundation targets IE11, but Angular 22 does not. How do you handle the mismatch?](#142-foundation-targets-ie11-but-angular-22-does-not-how-do-you-handle-the-mismatch)
- [143: How do bundlers pick the right Foundation entry point?](#143-how-do-bundlers-pick-the-right-foundation-entry-point)
- [144: What does the motion-ui peer dependency mean for a lockfile?](#144-what-does-the-motion-ui-peer-dependency-mean-for-a-lockfile)
- [145: What licence does Foundation for Sites use, and what do you need to keep?](#145-what-licence-does-foundation-for-sites-use-and-what-do-you-need-to-keep)
- [146: How do you change one component's colour without changing the whole palette?](#146-how-do-you-change-one-components-colour-without-changing-the-whole-palette)
- [147: What should you do with a legacy Foundation app that uses NgModule?](#147-what-should-you-do-with-a-legacy-foundation-app-that-uses-ngmodule)
- [148: How would you add a Foundation Reveal to a page that Angular renders on the server?](#148-how-would-you-add-a-foundation-reveal-to-a-page-that-angular-renders-on-the-server)
- [149: How would you decide between keeping Foundation and replacing it in an Angular 22 project?](#149-how-would-you-decide-between-keeping-foundation-and-replacing-it-in-an-angular-22-project)
- [150: Walk through a plan to remove Foundation's jQuery dependency from an Angular 22 app.](#150-walk-through-a-plan-to-remove-foundations-jquery-dependency-from-an-angular-22-app)

---

# Easy Questions (1-50)

## 1: What is Foundation for Sites, and what does it include?

Foundation for Sites, published on npm as `foundation-sites`, is a responsive front-end framework. It ships Sass, CSS and JavaScript. The CSS covers a responsive grid, typography, forms, and components such as buttons, callouts, menus, tabs and accordions. The JavaScript adds plugins such as Reveal (modals), Off-canvas, Dropdown and Orbit (carousel). It does not know about Angular, so you connect it to an Angular app yourself.

## 2: Is Foundation for Sites an Angular library?

No. It has no official Angular bindings, no Angular CLI schematics and no components. It is a framework-agnostic CSS and jQuery plugin set. You can use its CSS in any Angular app as-is. To use its JavaScript plugins, you create your own Angular directives that create and destroy the plugin instances.

## 3: Which version should a new project use, and how current is it?

Use foundation-sites 6.9.0. The npm registry shows it as the most recent publish, dated September 27, 2024, so it is more than two years old as of December 2026. The project's GitHub release notes describe Yeti 7.0.0 alpha pre-releases as the successor to Foundation for Sites, and say that 6.x keeps getting bug fixes. Treat it as a slow-moving library: it works, but you should expect few new features and check any new browser or Angular behaviour yourself.

## 4: How do you install Foundation for Sites in an Angular project?

Install the package with npm, or with yarn if your project uses it. Pin the version so the build does not change under you.

```bash
npm install foundation-sites@6.9.0 jquery
```

Install `jquery` too, because the JavaScript plugins import it.

## 5: Which peer dependencies does foundation-sites 6.9.0 declare?

It declares three peer dependencies: `jquery` (>=3.6.0), `motion-ui` (any version, "latest") and `what-input` (>=5.2.10). The peer range starts at jQuery 3.6.0, which avoids the known cross-site scripting issues of older jQuery releases. The package's own JavaScript source does not import `what-input`, so confirm that you need it before you add it.

## 6: What is the XY grid, and which grid does Foundation use by default?

The XY grid is the default grid in Foundation for Sites. It is controlled by the `$xy-grid` Sass setting, which is `true` by default. The docs say it is the grid that `foundation-everything` generates unless `$flex` or `$xy-grid` is set to false. The flex grid is the other option, and it is controlled by the `$global-flexbox` setting.

## 7: Which classes make up a basic Foundation grid?

A grid needs a container, a row and cells. The container gets `grid-container`, the row gets `grid-x`, and each column gets `cell`. Add a size class such as `small-12` or `medium-6` to set the width.

```html
<div class="grid-container">
  <div class="grid-x grid-margin-x">
    <div class="cell small-12 medium-6">Left column</div>
    <div class="cell small-12 medium-6">Right column</div>
  </div>
</div>
```

## 8: What are the default breakpoints in Foundation for Sites?

Foundation defines five named breakpoints in the `$breakpoints` Sass map. The default values are `small` at 0, `medium` at 640px, `large` at 1024px, `xlarge` at 1200px and `xxlarge` at 1440px. You can change or add entries in your settings file before you import Foundation.

## 9: What do the small-, medium- and large- prefixes mean in grid classes?

Foundation is mobile first. A class such as `medium-6` applies at the `medium` breakpoint and every size above it, until a larger prefix overrides it. The `small-` class applies at all sizes, because the small breakpoint starts at 0. So `small-12 medium-6` means full width on phones and half width from 640px up.

## 10: What do grid-margin-x and grid-padding-x do?

Both classes add horizontal gutters between the cells of an XY grid. The gutter sizes are set in the `$grid-margin-gutters` and `$grid-padding-gutters` Sass maps, and the `-x` suffix limits the gutter to the horizontal axis. Pick one of the two classes for a given layout, so the spacing stays consistent. Check the grid docs for the exact spacing model before you mix them with nested grids.

## 11: How do you make a column take half the width at medium screens and up?

Add `cell` to the element and set `medium-6` on it. Below the medium breakpoint, the cell uses its default width, which is full width in a row unless you add a small size class.

```html
<div class="grid-x">
  <div class="cell medium-6">Half width from 640px up</div>
  <div class="cell medium-6">Half width from 640px up</div>
</div>
```

## 12: What is the grid-container class for?

It is the page-level wrapper. It sets a maximum width and centers the content, and it adds side padding. The maximum width comes from the `$grid-container-max` setting, which is set to `$global-width`. That value is `rem-calc(1200)`, which is 75rem at the default 16px base. Put one `grid-container` around each section, and put rows and cells inside it.

## 13: How do the hide-for and show-for classes work?

The `hide-for-<size>` and `show-for-<size>` classes show or hide an element at a breakpoint. For example, `hide-for-small-only` hides an element only at the small breakpoint, and `show-for-medium` shows an element at medium and up. Foundation generates these classes for each breakpoint name, so the names must match the `$breakpoints` map.

## 14: What does the button class do, and what does button-group add?

The `button` class styles an element as a button. Colour variants such as `primary` and `secondary` come from the `$foundation-palette` map. The `button-group` class puts several buttons side by side with shared borders. Add the `stacked` or `expanded` modifiers on the group to change the layout.

```html
<div class="button-group">
  <button class="button primary" type="button">Save</button>
  <button class="button secondary" type="button">Cancel</button>
</div>
```

## 15: How do you make a callout with a colour?

Use the `callout` class, then add a palette name such as `primary`, `success` or `alert`. Callouts are styled boxes for notes and warnings. The palette names come from the `$foundation-palette` Sass map, which is the same map that colours buttons.

```html
<div class="callout primary">Your changes are saved.</div>
```

## 16: What is the top-bar component used for?

The top bar is a horizontal navigation component. It is built from the `top-bar` class, and its Sass lives in its own component file. The package also ships a `menu-icon` style for the menu toggle on small screens. In an Angular app, put `routerLink` on the links, so the bar does not reload the page. Check the top-bar docs for the JavaScript that collapses the menu, since that behaviour comes from a separate plugin.

## 17: What are the float classes, and when do you use them?

The float classes are `float-left`, `float-right` and `float-center`. They set the `float` property on an element. Use them for simple wrapping of text around images. For page layout, use the grid or flex classes instead.

## 18: What is flex mode, and how do you switch it on?

Flex mode uses the CSS flexbox layout instead of the XY grid. It is controlled by the `$global-flexbox` Sass setting, which is `true` by default in the settings file. When you include the Foundation mixin in your own Sass, you can pass `$flex: true` to `foundation-everything` to get the flex grid classes. Flex mode needs browsers with flexbox support, which all current browsers have.

## 19: What does Foundation's JavaScript do when a page loads?

Foundation has no automatic start-up in an Angular app. In a plain HTML page, you call `$(document).foundation();` once after the DOM loads. That method scans the document for elements with `data-` plugin attributes, such as `data-reveal` or `data-tabs`, and starts each plugin it finds. In Angular, you do not want this global scan, because Angular renders the DOM over time, so you create each plugin from a directive instead.

## 20: What does the data-toggler attribute do?

`data-toggler` makes an element show or hide when a control with a matching `data-toggle` value is clicked. The value of `data-toggle` is the `id` of the target. You can add `data-animate` with Motion UI class names, such as `fade-in fade-out`, to animate the change. The Toggler plugin is a small alternative to a full modal when you only need to show or hide content.

## 21: How do you open a Reveal modal with a button?

Give the modal container the classes `reveal` and the attribute `data-reveal`, and give it a unique `id`. Add `data-open="<id>"` to any button or link that should open it. Foundation finds the trigger by that id and opens the modal on click. Include a `data-close` element inside the modal so users can close it.

```html
<button class="button" type="button" data-open="signIn">Sign in</button>

<div class="reveal" id="signIn" data-reveal>
  <p>Sign-in form</p>
  <button
    class="close-button"
    data-close
    aria-label="Close modal"
    type="button"
  >
    &times;
  </button>
</div>
```

## 22: What markup does an off-canvas menu need?

An off-canvas menu needs two containers. The menu gets the classes `off-canvas` and `position-left` (or `position-right`), plus the attribute `data-off-canvas` and an `id`. The page content goes inside an element with the class `off-canvas-content` and the attribute `data-off-canvas-content`. A button with `data-toggle="<id>"` opens and closes the menu.

## 23: What is the Foundation settings file, and why is it imported first?

The settings file is a Sass partial that holds default values such as `$breakpoints`, `$global-width` and the `$foundation-palette` map. Foundation reads these variables when it compiles. You override a value by setting it in your own settings file, which you import before the Foundation import. The Foundation docs show the same pattern, with `!default` on the override.

```scss
// _settings.scss
$global-width: 75rem;
$button-background: #0a5c36 !default;
```

```scss
// main.scss
@import "settings";
@import "foundation";
@include foundation-everything;
```

## 24: What does the rem-calc function do?

`rem-calc` is a Sass function that converts pixel values to rem units. Its base is `$global-font-size`, which is 100%, and the code treats 100% as 16px. For example, `rem-calc(1200)` gives `75rem`, and that is how the default `$global-width` is set. You can pass a second argument to set a different base.

## 25: Where do you set the theme colours, and what is the default primary colour?

Set colours in the `$foundation-palette` Sass map in the settings file. The map must have a key named `primary`, or the Sass build stops with an error. The default primary colour is `#1779ba`. Components such as buttons, badges and labels read the palette through their own maps, such as `$button-palette`, which default to `$foundation-palette`.

## 26: What is Motion UI, and how does Foundation use it?

Motion UI is a separate, standalone library of CSS transition classes, such as `fade-in`, `slide-in-down` and `slide-out-up`. Foundation does not bundle it in the core package. Plugins such as Reveal, Orbit and Toggler call the Motion UI helpers when you set an animation option or the `data-animate` attribute. Motion UI is a declared peer dependency, so install it next to Foundation.

## 27: Why does Foundation need jQuery?

Foundation's JavaScript is written with jQuery. The core file imports `$` from `jquery`, and every plugin uses it to find elements, bind events and read `data-` attributes. The package declares jQuery as a peer dependency at version 3.6.0 or later. You cannot use the JavaScript plugins without jQuery, but the CSS works without it.

## 28: What does the foundation-everything mixin do?

It is a Sass mixin that outputs all of Foundation's CSS for the current settings. It includes the global styles, forms, typography, the grid, and each component class. You call it once in your main stylesheet, after importing the settings and `foundation`. It takes flags such as `$flex`, `$prototype` and `$xy-grid` to control which parts are generated.

```scss
@import "settings";
@import "foundation";
@include foundation-everything($flex: false);
```

## 29: What are the prototype utility classes?

Prototype classes are small utility classes for text, borders, shadows, rounded corners, arrows and separators. Foundation generates them only when you pass `$prototype: true` to `foundation-everything`, or include the prototype mixin yourself. Their responsive versions follow the `$global-prototype-breakpoints` setting. They are useful for quick tweaks, but they do not replace the components.

## 30: What does the Sticky plugin do?

Sticky keeps an element fixed to the top or bottom of the viewport as the user scrolls, within a container. It is started with the `data-sticky` attribute, and its parent needs `data-sticky-container`. Sticky applies its own classes and inline styles while it is active. You control when it starts with the `stickyOn` option, which defaults to `medium`.

## 31: What does the Equalizer plugin do?

Equalizer makes a group of elements the same height. You put `data-equalizer` on the group container, and `data-equalizer-watch` on each child. It sets every child to the tallest height in the group. It is useful for card rows. The `data-equalize-on` attribute sets the breakpoint at which it runs, such as `medium`.

## 32: What is the Orbit plugin?

Orbit is Foundation's carousel, also called a slider or slideshow. You add `data-orbit` to the container and `data-slide` to each slide. Orbit adds navigation buttons and bullets by default, and it can auto-play. It supports swipe gestures and keyboard navigation. Orbit uses Motion UI classes for its slide transitions when the `useMUI` option is true.

## 33: What is the Abide plugin used for?

Abide validates HTML forms. You add `data-abide` to the form, and Foundation checks each input against the built-in patterns for its type, such as email and URL. When a field fails, Abide adds the `is-invalid-input` class to the input and shows the message elements that match its `.form-error` selector. By default, `validateOn` is `fieldChange`, so a field is checked when its value changes. Set `validateOnBlur` to also check on blur.

## 34: What is the Dropdown plugin?

Dropdown shows a floating pane of content next to a trigger button. The pane has the class `dropdown-pane` and the attribute `data-dropdown`, and the button has `data-toggle` set to the pane's id. Dropdown positions the pane, and it closes when you click outside it. Its options include `position`, `alignment`, `hover` and `closeOnClick`.

## 35: What is the Interchange plugin?

Interchange swaps the source of an image or other element depending on the breakpoint. You put a `data-interchange` attribute on the element, and its value is a list of `[path, media_query]` pairs, such as `[assets/img/small.jpg, small], [assets/img/large.jpg, large]`. The media query names come from the `$breakpoints` map. This lets you load a smaller image on phones.

## 36: What is the Magellan plugin?

Magellan is a one-page navigation plugin. It highlights a link in a menu while the user scrolls past the matching section. You add `data-magellan` to the menu container, and `data-magellan-target` with a unique value to each section. The links point at the section ids. Magellan has options for the active class, the threshold, the offset and the scroll animation duration.

## 37: What is the Tabs component?

Tabs switches between panels of content without loading a new page. The tab list has the attribute `data-tabs` and an `id`. Each tab link is an anchor or a link with `data-tabs-target`, and the panels sit inside an element with `data-tabs-content` set to the tab list's id. Foundation handles the click and keyboard events, and sets the ARIA `role` attributes.

## 38: What is the Accordion component?

Accordion shows a stack of sections, where each section opens and closes when its title is clicked. You add `data-accordion` to the list and `data-accordion-item` to each item. Each item has a title with the class `accordion-title` and content with the class `accordion-content`. By default only one item is open at a time, and the `multiExpand` option changes that.

## 39: What is the difference between data-open and data-toggle?

Both attributes are set on a trigger, and both hold the id of the target element. `data-open` is the attribute the Reveal modal reads, and it opens the modal. `data-toggle` is used by Dropdown, Off-canvas and Toggler triggers, and it switches the target between open and closed. Use `data-open` for modals, and `data-toggle` for the rest.

## 40: What is the grid-x class used for?

It turns an element into a flex or XY row container, so its children become cells in one line. It is set on the row, not on the column. Add `grid-x` on the row element and `cell` on each child. The row also takes alignment classes such as `align-middle`, which sets vertical alignment of the cells.

## 41: What form classes does Foundation provide?

Foundation styles the native form controls directly, so a plain `input` or `select` already looks right. It adds `label` for the field name, `help-text` for the hint under an input, `input-group` to join an input with a prefix or suffix, and `is-invalid-input` for errors. The `fieldset` and `switch` classes style grouped and toggle controls.

```html
<label
  >Email
  <input
    type="email"
    placeholder="you@example.com"
    aria-describedby="email-help"
  />
</label>
<p class="help-text" id="email-help">We never share your address.</p>
```

## 42: What does Foundation's typography look like by default?

Foundation sets a base font size, line height and heading scale in its settings. It styles the `h1` to `h6` elements, paragraphs, lists and the `lead` class for intro text. You change the heading sizes with the `$header-styles` setting and the base size with `$global-font-size`. The typography helper classes are in the `typography/_helpers.scss` partial.

## 43: What is the media object component?

A media object is a layout with an image or icon on one side and text on the other. You add `media-object` to the wrapper, `media-object-section` to each part, and `media-object-section` with `main-section` for the text. It stacks on small screens and sits side by side on larger ones. It is a common pattern for comments and list items.

## 44: What is the thumbnail component?

Thumbnail gives an image a border, a padding and a hover state. It is applied with the `thumbnail` class on the image or on its container. Thumbnail is a simple visual wrapper and has no JavaScript. Use it for gallery items and avatars.

## 45: What are the badge and label components?

Badges and labels are small inline tags. A `badge` shows a count or short status in a rounded shape. A `label` is a small coloured tag for categories or status text. Both take a palette name as a modifier, such as `primary` or `success`, and both read their colours from palette maps such as `$badge-palette` and `$label-palette`.

## 46: What does the switch component do?

The switch is a styled checkbox or radio that looks like a toggle. You add the `switch` class to a wrapper, then a native input with the `switch-input` class, then a `label` with the `switch-paddle` class. The `switch-active` class marks the text shown in the on state. Give the input an accessible name, because the paddle is a styled label.

```html
<div class="switch">
  <input
    class="switch-input"
    id="notifications"
    type="checkbox"
    aria-label="Enable notifications"
  />
  <label class="switch-paddle" for="notifications"></label>
</div>
```

## 47: What is the breadcrumbs component?

Breadcrumbs show the page's place in the site hierarchy as a row of links. You add the `breadcrumbs` class to a list, and each item is an `li` with a link. The last item is the current page and usually has no link. In an Angular app, use `routerLink` on each link, and render the trail from the route data.

## 48: What is the menu component?

The menu class styles a list of links as a horizontal menu bar. The `expanded` modifier makes the items share the full width, as in the Magellan docs example. Nested menus use nested lists with the `nested` class, and the Dropdown Menu and Drilldown Menu plugins handle submenus.

## 49: What is the pagination component?

Pagination shows a row of page numbers for a list of results. You add the `pagination` class to a list, and each page is an `li` with a link. The current page gets the `current` class, and the disabled edges get `disabled`. Foundation only styles the markup, so the page links come from your app or your Angular router.

## 50: What is the progress bar, and what is the meter?

The progress bar is a bar that shows how far a task has come. Its class is `progress`, and it contains a `progress-meter` element whose width you set inline, for example as a percentage. Foundation also has a `meter` component, in `forms/_meter.scss`, for a value inside a known range. Give the progress bar an accessible name, because the visual bar alone does not tell a screen reader the value.

# Moderate Questions (51-100)

## 51: Why should you not call $(document).foundation() in an Angular app?

That call scans the whole document once and starts every plugin whose `data-` attribute it finds. Angular renders its templates over time, and it adds and removes nodes as the route changes. A one-time scan runs before many of those elements exist, and it has no way to clean up the plugins when Angular removes their nodes. Create each plugin from a directive instead, so Angular decides when it starts and stops.

## 52: How do you wrap the Reveal plugin in an Angular directive, with correct init and destroy?

Create the plugin in `afterNextRender`, which runs only in the browser and after the view is in the DOM. Remove the jQuery event handlers and call `destroy()` in `ngOnDestroy`. The typings declare `export =`, so the default import works when `esModuleInterop` is on. You also need `@types/jquery` for the `$` import. The typings do not declare `destroy()`, so the example adds it to the instance type.

```ts
import {
  Directive,
  ElementRef,
  OnDestroy,
  afterNextRender,
  inject,
  input,
  output,
} from "@angular/core";
import $ from "jquery";
import Foundation from "foundation-sites";

// The typings declare open(), close() and toggle() but not destroy(),
// which the JavaScript base class provides, so add it to the type.
type RevealInstance = InstanceType<typeof Foundation.Reveal> & {
  destroy(): void;
};
type RevealOptions = ConstructorParameters<typeof Foundation.Reveal>[1];

@Directive({ selector: "[appReveal]", exportAs: "appReveal" })
export class RevealDirective implements OnDestroy {
  readonly options = input<RevealOptions>({});
  readonly opened = output<void>();
  readonly closed = output<void>();

  private readonly host: ElementRef<HTMLElement> = inject(ElementRef);
  private reveal: RevealInstance | null = null;

  constructor() {
    afterNextRender(() => {
      const $el = $(this.host.nativeElement);
      this.reveal = new Foundation.Reveal($el, this.options());
      $el.on("open.zf.reveal", () => this.opened.emit());
      $el.on("closed.zf.reveal", () => this.closed.emit());
    });
  }

  open(): void {
    this.reveal?.open();
  }

  close(): void {
    this.reveal?.close();
  }

  ngOnDestroy(): void {
    $(this.host.nativeElement).off(".zf.reveal");
    this.reveal?.destroy();
    this.reveal = null;
  }
}
```

## 53: Which Reveal options control closing behaviour?

Reveal has several options for closing. `closeOnClick` (true by default) closes the modal when the user clicks the overlay. `closeOnEsc` (true by default) closes it on the Escape key. `overlay` (true by default) draws the dark background, and `resetOnClose` clears the contents when the modal closes. Set `multipleOpened` to `false`, the default, so opening one modal closes the others.

## 54: How do you open and close a Reveal modal from an Angular component?

Export the directive with `exportAs`, then read it with a template reference variable. Call its `open()` and `close()` methods from a button click or from your component code. This keeps the Foundation instance inside the directive, so Angular owns the call sites.

```ts
import { Component } from "@angular/core";
import { RevealDirective } from "./reveal.directive";

@Component({
  selector: "app-sign-in-page",
  imports: [RevealDirective],
  template: `
    <button class="button" type="button" (click)="dialog.open()">
      Sign in
    </button>
    <div class="reveal" appReveal #dialog="appReveal">
      <p>Sign-in form goes here.</p>
      <button class="close-button" type="button" (click)="dialog.close()">
        &times;
      </button>
    </div>
  `,
})
export class SignInPageComponent {}
```

## 55: How do you listen for Reveal's open and close events in Angular?

Reveal triggers namespaced jQuery events on the modal element. `open.zf.reveal` fires when the modal opens, and `closed.zf.reveal` fires after it finishes closing. The directive in the earlier answer converts them into Angular outputs. Use the outputs in the template, and do not bind the jQuery events in the component.

```html
<div class="reveal" appReveal (opened)="onOpened()" (closed)="onClosed()">
  <p>Content</p>
</div>
```

## 56: How do you animate a Reveal modal with Motion UI?

Set the `animationIn` and `animationOut` options to Motion UI class names. Reveal adds the in class, waits for the animation to finish, and then sets the element visible. Motion UI is a separate package, so it has to be loaded in your styles for the classes to exist. Without the classes, Reveal falls back to a simple show and hide.

```ts
const options = {
  animationIn: "slide-in-down",
  animationOut: "slide-out-up",
};
```

## 57: What do deepLink and updateHistory do in Reveal, and what should an Angular app watch for?

With `deepLink` on, Reveal opens the modal when the page URL hash matches its id. With `updateHistory` on, it writes the open modal's id to the hash. Both options change `location.hash` directly, outside the Angular router. That can conflict with router navigation and with hash-based routes, so leave both off in a routed Angular app, unless you handle the hash yourself.

## 58: How do the position and alignment options work for Dropdown?

`position` sets the side of the trigger where the pane opens, with values such as `top`, `bottom`, `left` and `right`. `alignment` sets how the pane lines up on that side, such as `left`, `right` or `center`. The default for both is `auto`, which lets Dropdown pick the side that fits the viewport. Offsets come from `vOffset` and `hOffset`.

## 59: How do you make a Dropdown open on hover?

Set the `hover` option to `true`, which lets the pane open when the pointer enters the trigger. The `hoverDelay` option sets the delay in milliseconds before it opens, and the default is 250. Set `hoverPane` to `true` if the pane should stay open while the pointer is over the pane itself. Hover menus are harder to use with a keyboard, so add a click option for touch and keyboard users.

## 60: How do you build an off-canvas menu in an Angular app?

Put the menu, with the classes `off-canvas position-left` and the attribute `data-off-canvas`, in the layout component that holds the router outlet. Wrap the page content in an element with `data-off-canvas-content`. The button that opens the menu uses `data-toggle` with the menu's id. Keep the menu markup in one layout component, so the router only swaps the page content.

```html
<div class="off-canvas-wrapper">
  <div class="off-canvas position-left" id="site-menu" data-off-canvas>
    <ul class="vertical menu">
      <li><a routerLink="/">Home</a></li>
      <li><a routerLink="/docs">Docs</a></li>
    </ul>
  </div>
  <div class="off-canvas-content" data-off-canvas-content>
    <button class="button" type="button" data-toggle="site-menu">Menu</button>
    <router-outlet />
  </div>
</div>
```

## 61: Which Off-canvas options control its behaviour?

Several options set how the menu opens. `transitionTime` sets the slide time, `revealOn` sets the breakpoint where it stays open, and `closeOnClick` closes it when a link inside is clicked. `contentOverlay` shows a dark layer over the content, and `trapFocus` keeps keyboard focus inside the open menu. `autoFocus` moves focus into the menu when it opens.

## 62: How do you open or close an Off-canvas from code?

Get the plugin instance from the element's `zfPlugin` data, or keep the instance you created. Call `open()`, `close()` or `toggle()` on it. The Foundation jQuery method also accepts the method name, so `$('#site-menu').foundation('close')` works. Use the instance method when you need a return value, and the jQuery form when you only need the call.

## 63: What do multiExpand and allowAllClosed do in Accordion?

`multiExpand` lets several accordion items stay open at once. Its default is `false`, so opening one item closes the others. `allowAllClosed` controls whether the last open item can be closed, so the accordion can end with no open item. Set `slideSpeed` to change the animation time in milliseconds.

## 64: How do you use deep linking with an Accordion?

Set `deepLink` to `true` on the accordion. Foundation then opens the item whose id matches the hash in the URL, and scrolls to it. The related options `deepLinkSmudge` and `deepLinkSmudgeDelay` control the scroll behaviour after a deep link opens. In an Angular app, the hash can clash with router paths, so test this with your route setup.

## 65: How do you switch Tabs programmatically in Foundation?

Call the `selectTab` method on the tabs instance and pass the target panel element. The jQuery form is `$('[data-tabs]').eq(0).foundation('selectTab', $panel)`, which the docs show. The method changes the active tab and the visible panel. In an Angular app, prefer the instance you get from a directive over selecting elements by a global selector.

## 66: What are the main Tabs options?

Several options change the tab behaviour. `autoFocus` moves focus to the selected tab, and `wrapOnKeys` lets the arrow keys wrap from the last tab to the first. `matchHeight` makes all panels the same height, and `activeCollapse` lets the active tab close when clicked again. `linkClass` and `panelClass` set the classes on the links and panels.

## 67: When should you use Foundation Tabs in an Angular app, and when should you use Angular's own tab components?

Use Foundation Tabs when you need the Foundation markup and styling in static or server-rendered content, and the tabs do not need routing. Use Angular Material's MatTabs, or your own tabs built with `@if` and signals, when the tab state must follow the router, use Angular's change detection or be tested with Angular's test tools. Mixing both on one page is hard to keep consistent, so choose one approach for each feature.

## 68: What are the main Sticky options?

`stickTo` sets whether the element sticks to the `top` or `bottom` of the viewport. `stickyOn` sets the breakpoint at which Sticky starts, and it defaults to `medium`. `marginTop` and `marginBottom` add space when the element is stuck, and `anchor`, `topAnchor` and `btmAnchor` set the element that starts and ends the sticky range. `dynamicHeight` lets the container grow with the element.

## 69: How do you set up a Sticky element inside an Angular layout?

Put `data-sticky-container` on a parent element that wraps the sticky element and the content around it. Put `data-sticky` on the element that should stick. Sticky reads the container's bounds to work out when to stop. Keep the container in the layout component, so route changes do not remove it while the sticky element is still in use.

## 70: What do the Equalizer options do?

`equalizeOn` sets the breakpoint name at which the equalizer runs, and its default is an empty string, so set it in markup with `data-equalize-on` or in the options. `equalizeByRow` makes the equalizer match heights row by row, and its default is `false`. `equalizeOnStack` decides whether the equalizer also runs when cells stack vertically, and its default is `false`.

## 71: What are the Magellan options, and what are they for?

`threshold` sets how far from the top of a section the link becomes active. `offset` adds space above the target when Magellan scrolls to it. `animationDuration` and `animationEasing` set the scroll animation. `deepLinking` and `updateHistory` change the URL hash, and they have the same router caveat as Reveal's hash options.

## 72: Which Orbit options control playback and navigation?

`autoPlay` starts the slideshow on load, and `timerDelay` sets the time between slides in milliseconds, with a default of 5000. `pauseOnHover` stops playback while the pointer is over the carousel. `infiniteWrap` lets the carousel loop from the last slide to the first. `bullets`, `navButtons` and `swipe` turn on the bullet dots, the arrow buttons and touch gestures.

## 73: How does Orbit use Motion UI for its transitions?

Orbit sets its slide animations with the `animInFromRight`, `animOutToRight`, `animInFromLeft` and `animOutToLeft` options. The default values are Motion UI class names, such as `slide-in-right`. The `useMUI` option turns Motion UI on for the transitions. Set `useMUI` to `false` if you do not load Motion UI, and the slides change without animation.

## 74: How do you write a custom Abide validator?

Add a function to the `validators` option, and give the element a `data-validator` attribute that names it. Abide calls the function with the input element, a flag for whether the input is required, and the parent element. The function returns `true` when the value is valid. Use this for rules that the built-in patterns do not cover.

```ts
import Foundation from "foundation-sites";

const abideOptions = {
  validators: {
    evenNumber: ($el: JQuery<HTMLElement>, required: boolean): boolean => {
      const value = Number($el.val());
      return !required && $el.val() === "" ? true : value % 2 === 0;
    },
  },
};
```

```html
<input type="number" data-validator="evenNumber" required />
```

## 75: What are the trade-offs of using Abide in an Angular app with reactive forms?

Abide reads and writes the DOM directly. It adds classes such as `is-invalid-input` to inputs, and it expects the form markup to stay as it was rendered. Angular reactive forms keep the validation state in code, and they update the DOM through bindings. Running both on one form causes conflicts, so choose one: use reactive forms for Angular apps, and use Abide only for static forms where the page is not an Angular view.

## 76: How do you render a list of Foundation cells with Angular's @for loop?

Put the grid classes on the element that Angular repeats, and give each repeated element a `cell` class. Use the `track` expression so Angular reuses the DOM when the list changes. The grid classes are plain CSS, so they work with any template structure.

```html
<div class="grid-x grid-margin-x">
  @for (card of cards(); track card.id) {
  <div class="cell small-12 medium-4">
    <h3>{{ card.title }}</h3>
  </div>
  }
</div>
```

## 77: How do you read the current Foundation breakpoint in TypeScript?

Use the `Foundation.MediaQuery` utility. Its `atLeast(size)`, `only(size)`, `upTo(size)` and `is(size)` methods compare the viewport with a named breakpoint. For example, `Foundation.MediaQuery.atLeast('medium')` returns `true` at 640px and wider. The values are read when you call them, so you need your own resize listener to react to changes.

```ts
import Foundation from "foundation-sites";

const isWide = Foundation.MediaQuery.atLeast("large");
const isSmall = Foundation.MediaQuery.is("small");
```

## 78: How do you change the breakpoints?

Override the `$breakpoints` map in your settings file, before you import Foundation. The map keys are the breakpoint names, and the values are the minimum widths. Which names get the grid and visibility classes is set by the `$breakpoint-classes` list, which defaults to `small medium large`, so add a name there too if you want its classes. Then rebuild the CSS, because the classes are generated at compile time.

```scss
// _settings.scss
$breakpoints: (
  small: 0,
  medium: 600px,
  large: 960px,
  xlarge: 1280px,
);
```

## 79: How do you write a media query with the Foundation breakpoint mixin?

Use `@include breakpoint(<name>)` for a minimum width, `breakpoint(<name> down)` for a maximum width, and `breakpoint(<name> only)` for a single range. The mixin reads the `$breakpoints` map, so the query follows your settings. This is the same mixin the docs use for the media query examples.

```scss
.hero {
  padding: 1rem;

  @include breakpoint(medium) {
    padding: 2rem;
  }

  @include breakpoint(medium only) {
    text-align: center;
  }
}
```

## 80: What are the trade-offs between the XY grid and the flex grid?

The XY grid is the default and supports the widest range of browsers, as the Foundation docs state. It lets you set a size for each breakpoint on a cell, and you can nest rows inside cells. The flex grid uses the CSS flexbox model, which gives you better control of vertical alignment and of items that have unequal heights. Choose the flex grid only when your targets all support flexbox, and set `$global-flexbox` in your settings to switch.

## 81: How do you nest a grid inside a cell?

Put a `grid-x` row inside a `cell`, and then add `cell` children to the inner row. Foundation's XY grid supports nesting, so the inner row uses the same gutter classes as the outer row. Keep the nesting shallow, because each level adds padding and margin that can shift the alignment.

```html
<div class="grid-x">
  <div class="cell medium-8">
    <div class="grid-x grid-margin-x">
      <div class="cell medium-6">Nested left</div>
      <div class="cell medium-6">Nested right</div>
    </div>
  </div>
  <div class="cell medium-4">Sidebar</div>
</div>
```

## 82: How do you offset a cell in the XY grid?

Use an offset class such as `medium-offset-2` on the cell, where the number is how many columns to leave empty before it. The offset classes are generated for each breakpoint and each column count. The offset is a left margin or padding that matches the grid's gutter, so the cell stays aligned with the rest of the row.

```html
<div class="grid-x">
  <div class="cell medium-8 medium-offset-2">
    Centred block, 8 of 12 columns
  </div>
</div>
```

## 83: How do you add a custom colour to the palette?

Merge your colour into `$foundation-palette` with `map-merge`, before the Foundation import. Components that read the palette pick up the new key, and the class modifier uses the key name. Use a key name that does not clash with the existing ones, such as `brand`. Then add the key to any component palette map that you want to use it in.

```scss
// _settings.scss
$foundation-palette: map-merge(
  $foundation-palette,
  (
    brand: #0a5c36,
  )
);
```

## 84: How do you include only some components in your Sass build?

Import the settings and the `foundation` partial, but do not call `foundation-everything`. Then include only the mixins you need, such as `foundation-button` or `foundation-callout`. Each component file in `scss/components` defines a mixin with the `foundation-` prefix. This gives a smaller CSS file, but you must include the global styles and forms mixins yourself if you need them.

```scss
@import "settings";
@import "foundation";

@include foundation-global-styles;
@include foundation-button;
@include foundation-callout;
```

## 85: How do you build only CSS from Foundation, without the JavaScript?

Compile a single Sass file with the Sass compiler. The file imports the settings and Foundation, then includes `foundation-everything`. You do not need jQuery or Motion UI for this step, because the CSS build does not read the JavaScript. Run the compiler from the command line and write the output to your assets folder.

```bash
npx sass --load-path=node_modules/foundation-sites/scss main.scss dist/main.css
```

```scss
// main.scss
@import "settings";
@import "foundation";
@include foundation-everything;
```

## 86: How do you add Foundation's Sass to an Angular project?

Add the Foundation Sass to the global styles, and give the Angular CLI the load path. In `angular.json`, set `stylePreprocessorOptions.includePaths` to the `scss` folder of the package. Then import your main Sass file from `src/styles.scss`. Keep the import in one global file, not in each component.

```json
{
  "projects": {
    "app": {
      "targets": {
        "build": {
          "options": {
            "styles": ["src/styles.scss"],
            "stylePreprocessorOptions": {
              "includePaths": ["node_modules/foundation-sites/scss"]
            }
          }
        }
      }
    }
  }
}
```

Workspaces created before Angular 8 used the key `architect` for the same block.

## 87: Why should Foundation's CSS live in global styles, not in component styles?

Foundation's classes, such as `grid-x`, `button` and `reveal`, are meant to apply across the whole page. The global styles also set `body` and form defaults, and a component stylesheet cannot reach those. Angular's default emulated encapsulation adds generated attributes to the selectors in a component's stylesheet, so a Foundation rule placed there only matches that component's own elements. Keep Foundation in `styles.scss`, and keep only your own component rules in the component.

## 88: What does Angular need to load jQuery, and why does the CLI warn about it?

Install `jquery` and `@types/jquery`, then add `jquery` to the `allowedCommonJsDependencies` list in `angular.json`. jQuery is a CommonJS module, so the Angular build warns when it is bundled without that list. The option tells the build that the dependency is expected. Foundation imports `$` from `jquery`, so the bundle gets one jQuery instance.

```json
{
  "build": {
    "options": {
      "allowedCommonJsDependencies": ["jquery"]
    }
  }
}
```

## 89: How do you avoid two jQuery copies in an Angular app?

Install one version of jQuery, and make sure every import resolves to the same package. Foundation imports `$` from `jquery`, and your code should do the same. Avoid loading jQuery through a `<script>` tag in `index.html`, because that creates a second global copy. Check the bundle with `npm ls jquery` after each install.

## 90: How do you get the plugin instance attached to an element?

Foundation stores the instance on the element's jQuery data under the key `zfPlugin`. Read it with `$(element).data('zfPlugin')`. Then you can call the methods on it, such as `open()` for Reveal. This is how the jQuery `.foundation(method)` bridge finds the instance too. Prefer keeping your own reference in the directive, and use the data lookup only in code that does not own the instance.

```ts
import $ from "jquery";

const reveal = $("#signIn").data("zfPlugin");
reveal?.open();
```

## 91: What happens if you call a plugin method that does not exist through the jQuery bridge?

Foundation throws a `ReferenceError`. The bridge checks that the element has a `zfPlugin` instance and that the instance has the method. If either is missing, it throws with a message that names the method. Calling a method on an element that has no plugin also fails in the same way. Check for the instance in your code before you call the bridge, or wrap the call in a try block.

## 92: How do you remove Foundation's event handlers in an Angular directive?

Foundation's events use namespaces, such as `open.zf.reveal`. Remove them with `.off('.zf.reveal')` on the same element, and the plugin's own `destroy()` removes its internal handlers. Always do this in `ngOnDestroy`. If you skip it, the handlers keep references to a component that Angular has already removed.

```ts
ngOnDestroy(): void {
  $(this.host.nativeElement).off('.zf.reveal');
  this.reveal?.destroy();
}
```

## 93: How do you test a Foundation directive in Angular?

Use a test runner with a real DOM. jQuery and Foundation read layout, use timers and attach handlers to `window`, so a DOM stub often misses behaviour. Run the test in a browser, with Karma or Vitest's browser mode. Foundation's own tests run in headless Chrome through mocha-headless-chrome, which is a good model for a browser-based setup. Assert on the outputs, such as `opened`, and on the Foundation instance, and check the DOM after `destroy()` runs.

## 94: What does Reveal do with focus when it closes?

Reveal records the element that had focus when it opened, and it sets that element as its active anchor. When the modal closes, Reveal calls `focus()` on that element. This returns the keyboard user to the trigger. Give the close button an `aria-label`, as the Reveal docs example does, so screen readers can announce it.

## 95: How does Foundation Tabs support keyboard users?

Tabs binds a `keydown` handler to the tab titles, and it maps the arrow keys to next and previous tab actions. The `wrapOnKeys` option lets the arrow keys loop from the last tab to the first. `autoFocus` moves focus to the selected tab. The plugin also sets the `tablist` and `presentation` roles on the markup, and it sets `aria-hidden` on the panels that are not selected, so screen readers announce the structure.

## 96: What accessibility options does Orbit provide?

Orbit has an `accessible` option, which is `true` by default. It adds the ARIA and keyboard support for the slides. `pauseOnHover` stops the timer while the pointer is over the carousel, and you should also stop the auto-play for users who need more time to read. For a slideshow that moves on its own, add a control that pauses it.

## 97: How do the Off-canvas trapFocus and autoFocus options help accessibility?

`trapFocus` keeps keyboard focus inside the open menu, so Tab does not move to the page behind it. `autoFocus` moves focus into the menu when it opens. Off-canvas also has a `closeOnClick` option that closes the menu after a link is used. Test the menu with the keyboard and a screen reader, because the markup you write also affects what the menu announces.

## 98: What do the Dropdown trapFocus and autoFocus options do?

`trapFocus` keeps Tab and Shift+Tab inside the pane while it is open, and it is `false` by default. `autoFocus` moves focus to the first focusable element inside the pane when it opens, and it is also `false` by default. Turn both on for menus that hold forms or actions, so keyboard users can reach the content without losing their place.

## 99: Does Foundation respect the prefers-reduced-motion setting?

No. The JavaScript and Sass in the 6.9.0 package do not read `prefers-reduced-motion`, so Motion UI animations and Reveal transitions play for everyone. Add your own CSS rule that disables transitions under that media query. In Angular, you can also set the `animationIn` and `animationOut` options from a check on `matchMedia`.

```css
@media (prefers-reduced-motion: reduce) {
  .reveal,
  .off-canvas {
    transition: none !important;
  }
}
```

## 100: What is the main trade-off of using jQuery-based Foundation plugins in an Angular app?

The plugins change the DOM directly, outside Angular's templates and change detection. That makes them hard to test, and it can conflict with `@if` and `@for` blocks that re-render the same nodes. Angular-native components, such as Angular Material's dialog, tabs and sidenav, are built on Angular's rendering, so they fit the framework better. Use Foundation for its CSS and for simple, static parts of the page, and use Angular components where state and routing matter.

# Advanced Questions (101-150)

## 101: How does the Foundation plugin base class start an instance?

Every plugin extends a base class, `Plugin`. Its constructor calls the subclass's `_setup(element, options)` method, which merges the options. Reveal's `_setup`, for example, calls its own `_init()` at the end. The base class then creates a unique id with `GetYoDigits`, sets a `data-<plugin>` attribute with that id, stores the instance under the `zfPlugin` data key, and triggers `init.zf.<plugin>`. Subclasses only write `_setup`, `_init`, `_events` and `_destroy`, so the lifecycle is the same for every plugin.

## 102: What does destroy() do, and why does it set the instance's properties to null?

`destroy()` calls the subclass's `_destroy()` to undo the plugin's work. It then removes the `data-<plugin>` attribute and the `zfPlugin` data, triggers `destroyed.zf.<plugin>`, and sets each own property of the instance to `null`. The null step releases references to DOM nodes and callbacks, so the garbage collector can free them. After `destroy()`, calling a method on the same instance fails, so keep a single reference and clear it.

## 103: What does the destroy hook of Reveal do?

It moves the modal element back out of the overlay and into the `appendTo` target, then removes the overlay. It turns off the element's handlers, removes the `.zf` handlers on the trigger, and removes the `.zf.reveal:<id>` listeners on `window`. If no other modal is visible, it also removes the `is-reveal-open` class from `html`. Skipping `destroy()` leaves the scroll lock and the window listeners in place.

## 104: Why does Reveal move its element, and how does that affect an Angular component?

Reveal detaches the modal and appends it to the `appendTo` selector, which defaults to `body`. It does this so the overlay sits above the page. Angular, however, expects to own the nodes it rendered in the component's view. If Angular removes the component while the modal is in `body`, the node can be left behind, and Angular's view bookkeeping no longer matches the DOM. Give `appendTo` a stable container that Angular does not render, such as a `div` in `index.html`, and destroy the plugin before the component goes away.

## 105: Which Foundation plugins attach handlers outside their own element?

Several do. Dropdown binds a click handler on `body` for `click.zf.dropdown` so it can close when the user clicks elsewhere. Reveal binds `resize` and other handlers on `window`, with names that include the modal id. Off-canvas and Sticky also listen to window events. The handlers stay until the plugin's `destroy()` runs, so an instance that is never destroyed keeps its handlers after the component is gone.

## 106: How does Foundation behave during Angular SSR and hydration?

The server renders the Angular template to static HTML, and it has no `window` or `document`. jQuery and Foundation touch those globals when they load, so an import of them in server code can fail. Start plugins only in the browser, for example in `afterNextRender`, which Angular runs only on the client after the first render. Until the client starts the plugins, the server HTML shows the markup without its behaviour, such as a Reveal that is hidden, a Tabs panel that does not switch or an Orbit that does not move.

## 107: Why should you start Foundation plugins after hydration, not during it?

Hydration reuses the server's DOM and checks it against the Angular view. If a plugin changes the DOM before hydration finishes, for example by adding a `data-reveal` uuid or by moving a modal to `body`, Angular can see a different structure than the one it expects. Start each plugin in `afterNextRender`, so the plugin only changes nodes after Angular has attached to them. Check the hydration errors in the console after each change to a directive.

## 108: How do you avoid duplicate plugin instances in an Angular app?

A plugin instance is stored under `zfPlugin`, so a second constructor call on the same element makes a second instance with its own listeners. This happens when a directive runs twice, or when `$(document).foundation()` also starts the same element. Guard the directive with a check for an existing instance, for example `if ($el.data('zfPlugin')) return;`, and use one start point per element. Remove the global `$(document).foundation()` call when you use directives.

## 109: What is the cost of $(document).foundation(), and how do you limit it?

It scans every element in the document that has a Foundation `data-` attribute, and it starts each plugin it finds. On a large page that means many DOM queries and many instances at once. Call `$(element).foundation()` on a single container instead, so only that subtree is scanned. In an Angular app, create each plugin from its own directive, so the cost is limited to the elements that are rendered.

## 110: What are the performance risks of Sticky, Equalizer and Orbit on long pages?

Sticky listens to the scroll event and recalculates its position on each change, so many sticky elements add work on every scroll frame. Equalizer measures every child's height, and it runs again when the window resizes, so a large grid causes layout reads. Orbit runs timers and transitions. To limit the cost, keep the number of sticky elements low, put Equalizer on small groups, and destroy any Orbit or Sticky instance when its route is left.

## 111: How do you reduce the size of the Foundation CSS?

Turn off the parts you do not use in the `foundation-everything` mixin. The `$flex` flag removes the flex or XY grid, the `$prototype` flag removes the utility classes, and `$xy-grid` removes the XY grid. You can also remove components from the settings by including only the mixins you use, as covered in the Sass questions. Check the output size after each change, because the global styles and forms are included by default.

## 112: How do Foundation's responsive plugins learn about breakpoint changes?

The MediaQuery utility listens to the window `resize` event through Foundation's trigger system. When the active breakpoint changes, it triggers `changed.zf.mediaquery` on `window`, with the new size and the previous size. Plugins that depend on the breakpoint, such as Off-canvas with its `revealOn` setting, follow the same event. Your own code can subscribe to it too, but remove the handler in `ngOnDestroy`, so it does not run after the component is gone.

## 113: How does Foundation interact with Angular's zoneless change detection?

Foundation's handlers are jQuery event handlers, so they run in the browser outside Angular's knowledge. In a zoneless app, Angular does not run change detection after a jQuery event, so state changed in the handler does not show up unless a signal changes or the view is marked for check. Use `output()` events and signals to pass state from the handler into Angular. Avoid writing to component fields inside a jQuery callback without a signal or a `markForCheck()` call.

## 114: What are the security risks of Foundation's data attributes?

Foundation reads its options from `data-` attributes, and some of those attributes load resources. Interchange loads the image path from the attribute value, and other plugins read ids and selectors from the markup. If the markup comes from user content, an attacker can point an Interchange image at an arbitrary URL or inject a selector. Angular's sanitizer does not check attributes that jQuery sets, so keep user content out of Foundation's attributes, and validate any values that come from a database.

## 115: Which jQuery versions are unsafe, and what does foundation-sites declare?

jQuery versions before 3.5.0 have known cross-site scripting issues in their HTML handling. foundation-sites 6.9.0 declares a peer range of `>=3.6.0`, which is above that fix. The peer range is a minimum, not a lock, so the installed version can still be older if your package manager resolves another one. Pin jQuery in your lockfile and run `npm audit` after each install.

## 116: What does Foundation's Sass compile step require, and what happens with the current Dart Sass?

Foundation's Sass uses `@import`. The Dart Sass compiler still accepts `@import`, but it reports it as deprecated, and it plans to remove it in a later release. The migration to `@use` and `@forward` needs namespaced module references, such as `foundation.button`, and that changes how your settings are written. Until you migrate, pin the Sass compiler version, so warnings do not turn into errors.

## 117: How do you close an open Reveal or Off-canvas when the Angular router navigates?

Subscribe to the router's `NavigationStart` or `NavigationEnd` event in the layout component. Call `close()` on the instances that are open, through the directive's exported methods. Without this step, a modal stays open over the new page, and the `is-reveal-open` class keeps the page from scrolling. Close the instance before destroying the component, so Reveal can restore scrolling and focus.

```ts
import { Component, inject } from "@angular/core";
import { Router, NavigationStart } from "@angular/router";
import { filter } from "rxjs";

@Component({ selector: "app-shell", template: "" })
export class ShellComponent {
  private readonly router = inject(Router);

  constructor() {
    this.router.events
      .pipe(filter((e) => e instanceof NavigationStart))
      .subscribe(() => this.closeOpenModals());
  }

  private closeOpenModals(): void {
    // Call close() on each open directive instance kept in a list.
  }
}
```

## 118: How should you manage focus when an Angular route changes inside an open Off-canvas?

Close the menu, then move focus to the page heading or the main element of the new route. Reveal returns focus to its trigger when it closes, and that trigger may no longer exist after navigation. Set focus in the route's component with a `tabindex="-1"` heading, after the navigation finishes. This keeps the keyboard position logical for screen reader users.

## 119: How do you announce Abide errors to screen reader users?

Abide adds the `is-invalid-input` class and shows the messages that match `.form-error`. A screen reader does not announce a class change, so the error text can go unnoticed. Give the message elements `role="alert"`, or put them in a live region with `aria-live="polite"`, and link each input to its message with `aria-describedby`. Test the form with a screen reader, because Abide's markup alone does not do this.

## 120: How do you upgrade foundation-sites within the 6.x line safely?

Pin the exact version, read the release notes for each minor release, and compare the compiled CSS before and after the upgrade. Foundation's own test suite has `test:sass` for the Sass output and `test:javascript:units` for the plugins in headless Chrome, and you can use the same approach in your app. Upgrade Motion UI and jQuery in the same change, because the plugins depend on both. Keep a screenshot test for each page that uses a plugin.

## 121: What is the status of Foundation 7, and how should a team plan for a major upgrade?

The project's GitHub releases show Yeti 7.0.0 alpha pre-releases, and the release notes call Yeti the successor to Foundation for Sites. The stable line on npm is still 6.9.0, from September 2024. A team should not assume a stable Foundation 7 exists, so plan for 6.x as the supported line and track the alpha releases. Before a major upgrade, list the plugins and Sass settings the app uses, because a major release can change option names and markup.

## 122: How would you move a Foundation Reveal modal to an Angular Material dialog?

Replace the markup and the directive with a service that opens a `MatDialog` with the modal content as a component. Move the trigger logic from `data-open` to a click handler that calls `dialog.open(...)`. Move the close button to `mat-dialog-close`, and map the animation settings to the dialog's transition options. Remove the Foundation Reveal directive and its `destroy()` call, because the dialog manages its own overlay and focus.

## 123: How would you move Foundation Off-canvas and Accordion to Angular Material?

Use `MatSidenav` in a `mat-drawer-container` for the off-canvas menu, with the `mode` set to `over` or `side` depending on the layout. Use `MatExpansionPanel` inside a `mat-accordion` for the accordion, and set `multi` on the accordion to allow more than one open panel. Remove the `data-off-canvas` and `data-accordion` attributes and their directives. Test the keyboard and focus behaviour again, because the Material components handle focus differently.

## 124: What do you keep when you remove the JavaScript and keep only the CSS?

Keep the grid, typography, forms, buttons, callouts, menus, labels and badges, because they are pure CSS. Foundation's CSS hides the closed states of some plugins, such as the modal and the off-canvas, so check those rules before you remove the scripts. Remove Reveal, Off-canvas, Dropdown, Tabs, Accordion, Orbit and Sticky, and replace their behaviour with Angular components. Test each page after the change, because a missing script can leave a hidden element that is never shown.

## 125: How would you design the front end of a marketing site with Foundation in Angular 22?

Use Foundation's CSS in `styles.scss` with a pinned Sass build, and include only the components the site uses. Render the pages on the server, and start Sticky, Orbit and Reveal in `afterNextRender` through directives that destroy their instances. Use Angular's reactive forms for sign-up forms, and keep Abide out of them. Close open modals on every route change, and test the keyboard flow and the screen reader output for each plugin.

## 126: How does Foundation read the breakpoints at runtime, and why must the CSS and JavaScript match?

The compiled CSS includes a `.foundation-mq` rule. Its `font-family` value is a serialized copy of the `$breakpoints` map. The MediaQuery utility reads that computed value in the browser, so the JavaScript learns the breakpoints from the CSS. If the CSS comes from one build with custom breakpoints and the JavaScript comes from a stock build, the plugins use the wrong widths. Build both from the same settings file.

## 127: How do you run Foundation's CSS next to another CSS framework?

Class names overlap, such as `button`, `cell`, `callout`, `label` and `menu`, and both frameworks set styles for them. The normalize and global styles also reset `body` and form elements, which can clash with another framework's base layer. Pick one framework for the base styles, and scope the second one to a section with a wrapper, or drop the second one for the parts that overlap. Test each page after the change, because the cascade order decides the winner.

## 128: What does the error "is not an available method" mean when you use the jQuery bridge?

The bridge threw a `ReferenceError`, because the element either has no `zfPlugin` instance or the instance has no method with that name. A common cause is calling `open` on a Reveal before the directive has started it, which happens if the code runs during server rendering or before `afterNextRender`. Another cause is a typo in the method name. Check the instance with `$(el).data('zfPlugin')`, and call the method only after the plugin has started.

## 129: An Off-canvas menu stays open after a route change on a phone. What do you check?

Check whether the layout component closes the menu on navigation, as the router events approach shows. Check that the `close()` call runs on the same instance that is open, and that a second instance was not created for the same element. Check that `closeOnClick` is set if links inside the menu should close it. Finally, check that the `data-off-canvas-content` wrapper still exists, because a re-rendered wrapper loses the classes that Off-canvas expects.

## 130: Equalizer shows uneven heights after the data loads asynchronously. How do you fix it?

Equalizer measures the children when it starts. If the children change size later, for example because an image loads or a list gets new items, the heights are stale. Start the equalizer after the data is in the DOM, using `afterNextRender` in a directive, or recreate the instance after the update by calling `destroy()` and then creating a new one. Equalizer also runs on resize, so a window resize fixes the heights too.

## 131: A Sticky header does not stick in an Angular layout. What do you check?

Check that the sticky element sits inside a `data-sticky-container` parent, and that the parent contains the whole page area the element should stay in. Check that no ancestor has an `overflow` setting that clips the element. Check the `stickyOn` breakpoint, because Sticky does nothing below it. Finally, check the `marginTop` value, because a large value can push the element out of view.

## 132: An Orbit carousel does not auto-play inside a tab or a hidden panel. Why?

Orbit starts its timer when it initializes, and it measures slide sizes from the DOM. If the carousel is in a hidden tab or a `display: none` panel, the size is zero, and the slide positions are wrong. Initialize Orbit after the panel is visible, for example when the tab is selected. Also check `pauseOnHover`, since a pointer that stays over the carousel stops the timer.

## 133: Abide ignores fields that Angular adds later with @if. How do you fix it?

Abide reads the form's inputs when it starts, so inputs added later are not part of its check. Recreate the Abide instance after the new fields render, by calling `destroy()` and then creating a new one in `afterNextRender`. A simpler fix for Angular apps is to use reactive forms for the dynamic part, because the fields and their validators live in code, and Angular updates them in place.

## 134: Foundation Tabs deep linking breaks when the Angular router changes the URL. What causes it?

Tabs with `deepLink` read and write the `location.hash`, and the Angular router also writes the URL when it navigates. Two systems that set the same part of the URL can select the wrong tab or reset the hash after a route change. Turn off `deepLink` and `updateHistory` for tabs in a routed app, and select the tab from a route parameter instead. Keep one owner for the URL.

## 135: What accessibility checks should you run on a page that uses Foundation plugins?

Run a keyboard-only pass for each plugin. Open a Reveal with Enter or Space, then check that focus moves into the modal, that Escape closes it, and that focus returns to the trigger. Open the Off-canvas and Dropdown with the keyboard, and check that Tab stays inside them when trapping is on. Use a screen reader for the Tabs and Accordion, and check that the names and roles are announced. Check the colour contrast of the palette colours, because some default grey values are close to the minimum.

## 136: Is the default secondary colour in Foundation's palette accessible on white?

The default `secondary` value is `#767676`. On a white background, that grey has a contrast ratio of about 4.54 to 1, which passes the WCAG AA threshold of 4.5 to 1 for normal text. It passes only just, so a grey background or a smaller text size can fail. Check the actual pairs in your design with a contrast tool, and change the value in `$foundation-palette` if a pair fails.

## 137: How do you add a dark theme to a Foundation site?

Foundation ships one light theme, and it does not include a dark mode. The practical choices are to compile a second CSS build with dark values in the palette and the global colours, and switch between the two stylesheets, or to write your own CSS overrides under a `data-theme="dark"` attribute on `html`. Test every plugin in the dark theme, because the Reveal overlay and the Dropdown panel use their own colours.

## 138: How do you show one Reveal modal for many items in an Angular list?

Use one shared `Reveal` directive instance for the whole list, and pass the selected item into the modal from the component. Each row calls a method that sets the selected item and then calls `open()`. This avoids a unique id and a Foundation instance for every row, and it keeps the modal's content in Angular's data flow. Use `ngTemplateOutlet` or a signal to render the content.

```ts
import { Component, signal, viewChild } from "@angular/core";
import { RevealDirective } from "./reveal.directive";

interface Item {
  id: number;
  title: string;
}

@Component({
  selector: "app-item-list",
  imports: [RevealDirective],
  template: `
    @for (item of items; track item.id) {
      <button class="button" type="button" (click)="show(item)">
        {{ item.title }}
      </button>
    }
    <div class="reveal" appReveal>
      <h2>{{ selected()?.title }}</h2>
      <button class="close-button" type="button" (click)="reveal().close()">
        &times;
      </button>
    </div>
  `,
})
export class ItemListComponent {
  readonly items: Item[] = [
    { id: 1, title: "First" },
    { id: 2, title: "Second" },
  ];
  readonly selected = signal<Item | null>(null);
  readonly reveal = viewChild.required(RevealDirective);

  show(item: Item): void {
    this.selected.set(item);
    this.reveal().open();
  }
}
```

## 139: Why do ids matter for Foundation plugins in a repeated template?

Reveal, Dropdown, Off-canvas and Tabs find their partners by id. A repeated template that gives each row the same id causes the trigger and the target to match the wrong element. The first match wins, so the other rows open the wrong modal. Give each repeated element a unique id, or use the directive approach, which does not need ids at all.

## 140: How does Foundation's CSS handle the closed state of a Reveal before the JavaScript runs?

The `.reveal` class hides the modal by default in the compiled CSS, so the closed state does not depend on JavaScript. The JavaScript adds the open state and the overlay when you open it. Server-rendered pages therefore show the modal closed, and the trigger does nothing until the scripts start. Make sure a fallback link or a plain form exists for users who do not get the scripts.

## 141: Which parts of Foundation depend on the browser's layout engine, and why does that matter for SSR?

Sticky, Equalizer, Orbit, Off-canvas and Dropdown measure the DOM, such as element heights and offsets. On the server, there is no layout, so their measurements are meaningless. Run those plugins only in the browser, and render the static markup on the server with the classes that give the correct default layout. Test the first paint on a slow connection, because the layout can shift when the plugins start.

## 142: Foundation targets IE11, but Angular 22 does not. How do you handle the mismatch?

The Foundation compatibility docs list older browsers, including IE11 for the XY grid. Angular dropped IE11 support in version 13, so an Angular 22 app cannot run there in any case. Set the browser list in your project to the browsers the app supports, and treat Foundation's older support as a bonus, not a requirement. Test the flex grid on the browsers your users use.

## 143: How do bundlers pick the right Foundation entry point?

The package declares a `main` field for the UMD build, a `module` field for the ES module build, and `typings` for the types. Bundlers that read the `module` field pick the ES module build, which is the one tree-shaking can work on. The `esnext` field points to a build for modern tooling. Check the bundle output after an upgrade, because the entry changes which plugin code is included.

## 144: What does the motion-ui peer dependency mean for a lockfile?

The package declares `motion-ui` as a peer with the version `latest`, which does not pin a version. npm 7 and later install peer dependencies automatically, so the version you get depends on when you install. Pin `motion-ui` in your own `package.json`, and commit the lockfile, so every build uses the same version. Pinning makes the animations in Reveal and Orbit predictable.

## 145: What licence does Foundation for Sites use, and what do you need to keep?

The package is licensed under the MIT licence, as its `package.json` and header comment say. You can use, copy and modify it in commercial projects. The MIT licence requires you to keep the copyright notice and the licence text in copies of substantial portions of the software. jQuery and Motion UI are separate packages with their own licences, so check them as well.

## 146: How do you change one component's colour without changing the whole palette?

Set the component's own Sass variable before the Foundation import. The docs show the pattern with `$button-background`, which other button variables read. This changes only the buttons, and the palette stays the same for callouts, badges and labels. Check the component's variables in its settings section, because the names differ by component.

```scss
// _settings.scss
$button-background: #0a5c36 !default;
```

## 147: What should you do with a legacy Foundation app that uses NgModule?

Keep the NgModule until you can move the directives into standalone components, then replace each module import with the component's `imports` array. Foundation's own code does not depend on Angular, so the directives can move without changes to the plugins. Use `declarations` and `exports` for the directives in the old module, and then remove the module once every consumer imports the directive directly. This is the legacy path, and new code should use standalone directives.

## 148: How would you add a Foundation Reveal to a page that Angular renders on the server?

Render the modal markup on the server, with the `reveal` class and the content, so it is in the HTML. Start the directive in `afterNextRender` so the Foundation instance is created only in the browser. Until then, the modal is hidden by the CSS, and the trigger does nothing. Test with JavaScript turned off, and decide what the user should see for a dialog that the page cannot open.

## 149: How would you decide between keeping Foundation and replacing it in an Angular 22 project?

Keep Foundation if the team already uses its grid and components, the design follows its markup, and the app has few stateful plugins. Replace it if most of the work is Reveal, Tabs, Dropdown and Off-canvas, because those need the most directive code and the most cleanup. Replacing it with Angular Material or another Angular-native library keeps state and routing in Angular's model. Either way, pin the version, and check the status of the library before a major upgrade.

## 150: Walk through a plan to remove Foundation's jQuery dependency from an Angular 22 app.

Start by listing every plugin the app starts, with its element and its options. Replace the plugins one at a time with Angular components, and remove each plugin's directive when its last use is gone. Keep the CSS until every component is replaced, because the classes still style the page. When no plugin remains, remove `jquery`, `@types/jquery` and the `allowedCommonJsDependencies` entry, then check the bundle size and the tests.
