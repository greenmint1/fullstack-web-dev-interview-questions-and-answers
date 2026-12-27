# Nebular Interview Questions and Answers

_Last updated: December 27, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It targets Nebular 17.0.0 (@nebular/theme, @nebular/auth, @nebular/security and @nebular/eva-icons), which peers on Angular 21. Every component is an NgModule, so the examples import modules instead of standalone components.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Nebular, and what does it include?](#1-what-is-nebular-and-what-does-it-include)
- [2: Which packages do you install for Nebular 17.0.0?](#2-which-packages-do-you-install-for-nebular-1700)
- [3: Which Angular version does Nebular 17.0.0 target?](#3-which-angular-version-does-nebular-1700-target)
- [4: Are Nebular components standalone?](#4-are-nebular-components-standalone)
- [5: How do you turn on the theme system in an app?](#5-how-do-you-turn-on-the-theme-system-in-an-app)
- [6: What arguments does NbThemeModule.forRoot accept?](#6-what-arguments-does-nbthememoduleforroot-accept)
- [7: Which built-in themes does Nebular provide?](#7-which-built-in-themes-does-nebular-provide)
- [8: What is Eva Design in Nebular?](#8-what-is-eva-design-in-nebular)
- [9: How do you add the Eva icon pack?](#9-how-do-you-add-the-eva-icon-pack)
- [10: How do you render an icon with nb-icon?](#10-how-do-you-render-an-icon-with-nb-icon)
- [11: What is the basic structure of a Nebular page layout?](#11-what-is-the-basic-structure-of-a-nebular-page-layout)
- [12: Which inputs control nb-sidebar?](#12-which-inputs-control-nb-sidebar)
- [13: How do you open and close a sidebar from code?](#13-how-do-you-open-and-close-a-sidebar-from-code)
- [14: What does the nb-card component look like in markup?](#14-what-does-the-nb-card-component-look-like-in-markup)
- [15: How do you style a button with Nebular?](#15-how-do-you-style-a-button-with-nebular)
- [16: What are the status values that Nebular components accept?](#16-what-are-the-status-values-that-nebular-components-accept)
- [17: How do you build a tabbed page with Nebular?](#17-how-do-you-build-a-tabbed-page-with-nebular)
- [18: How do you add a Nebular text input?](#18-how-do-you-add-a-nebular-text-input)
- [19: How do you show a toast message?](#19-how-do-you-show-a-toast-message)
- [20: How do you open a dialog with Nebular?](#20-how-do-you-open-a-dialog-with-nebular)
- [21: How do you pass data into a dialog?](#21-how-do-you-pass-data-into-a-dialog)
- [22: How do you open a floating window with Nebular?](#22-how-do-you-open-a-floating-window-with-nebular)
- [23: How do you change the theme at runtime?](#23-how-do-you-change-the-theme-at-runtime)
- [24: What do you get from NbThemeService.getJsTheme()?](#24-what-do-you-get-from-nbthemeservicegetjstheme)
- [25: What does the nbSpinner directive do?](#25-what-does-the-nbspinner-directive-do)
- [26: How do you bind a checkbox or toggle to a form control in Nebular?](#26-how-do-you-bind-a-checkbox-or-toggle-to-a-form-control-in-nebular)
- [27: How do you build a group of radio buttons?](#27-how-do-you-build-a-group-of-radio-buttons)
- [28: How do you build a dropdown with nb-select?](#28-how-do-you-build-a-dropdown-with-nb-select)
- [29: How do you show an alert with Nebular?](#29-how-do-you-show-an-alert-with-nebular)
- [30: What is the difference between nb-badge and nb-tag?](#30-what-is-the-difference-between-nb-badge-and-nb-tag)
- [31: How do you show a user avatar with nb-user?](#31-how-do-you-show-a-user-avatar-with-nb-user)
- [32: How do you show progress with Nebular?](#32-how-do-you-show-progress-with-nebular)
- [33: How do you render a list with Nebular?](#33-how-do-you-render-a-list-with-nebular)
- [34: How do you build a navigation menu with nb-menu?](#34-how-do-you-build-a-navigation-menu-with-nb-menu)
- [35: How do you react when a user clicks a menu item?](#35-how-do-you-react-when-a-user-clicks-a-menu-item)
- [36: How do you add a tooltip to an element?](#36-how-do-you-add-a-tooltip-to-an-element)
- [37: What is nbPopover, and how is it different from a tooltip?](#37-what-is-nbpopover-and-how-is-it-different-from-a-tooltip)
- [38: How do you attach a context menu?](#38-how-do-you-attach-a-context-menu)
- [39: How do you build an accordion?](#39-how-do-you-build-an-accordion)
- [40: How do you build a multi-step form with nb-stepper?](#40-how-do-you-build-a-multi-step-form-with-nb-stepper)
- [41: Which module do you import for the datepicker?](#41-which-module-do-you-import-for-the-datepicker)
- [42: What is the nb-calendar component?](#42-what-is-the-nb-calendar-component)
- [43: How do you put prefix or suffix content in a form field?](#43-how-do-you-put-prefix-or-suffix-content-in-a-form-field)
- [44: How do you create a search box with nb-search?](#44-how-do-you-create-a-search-box-with-nb-search)
- [45: How do you build tabs that match router links?](#45-how-do-you-build-tabs-that-match-router-links)
- [46: What is nb-flip-card?](#46-what-is-nb-flip-card)
- [47: What is nb-reveal-card?](#47-what-is-nb-reveal-card)
- [48: How do you add buttons to a card action bar?](#48-how-do-you-add-buttons-to-a-card-action-bar)
- [49: What are nb-layout-column and nb-layout-footer used for?](#49-what-are-nb-layout-column-and-nb-layout-footer-used-for)
- [50: How do you show a grid of data rows with Nebular?](#50-how-do-you-show-a-grid-of-data-rows-with-nebular)

### Moderate Questions (51-100)

- [51: How do you switch between two themes such as default and dark?](#51-how-do-you-switch-between-two-themes-such-as-default-and-dark)
- [52: What is the difference between the prebuilt CSS themes and the SCSS theme setup?](#52-what-is-the-difference-between-the-prebuilt-css-themes-and-the-scss-theme-setup)
- [53: How do you register a custom theme based on the default theme?](#53-how-do-you-register-a-custom-theme-based-on-the-default-theme)
- [54: What are the keys you override in a custom Nebular theme?](#54-what-are-the-keys-you-override-in-a-custom-nebular-theme)
- [55: What does nb-theme() do in SCSS?](#55-what-does-nb-theme-do-in-scss)
- [56: What are CSS custom properties in Nebular themes?](#56-what-are-css-custom-properties-in-nebular-themes)
- [57: How do you use a Nebular theme variable in your own CSS?](#57-how-do-you-use-a-nebular-theme-variable-in-your-own-css)
- [58: How does NbThemeModule.forRoot register a JavaScript theme?](#58-how-does-nbthememoduleforroot-register-a-javascript-theme)
- [59: What is the NB_THEME_OPTIONS token used for?](#59-what-is-the-nb_theme_options-token-used-for)
- [60: How do you limit a style to one theme?](#60-how-do-you-limit-a-style-to-one-theme)
- [61: How do you make a Nebular app support right-to-left languages?](#61-how-do-you-make-a-nebular-app-support-right-to-left-languages)
- [62: What are media breakpoints in Nebular, and how do you customize them?](#62-what-are-media-breakpoints-in-nebular-and-how-do-you-customize-them)
- [63: How do you react to a breakpoint change in code?](#63-how-do-you-react-to-a-breakpoint-change-in-code)
- [64: What do the sidebar responsive and compactedBreakpoints inputs do together?](#64-what-do-the-sidebar-responsive-and-compactedbreakpoints-inputs-do-together)
- [65: How do you control the sidebar state with an input?](#65-how-do-you-control-the-sidebar-state-with-an-input)
- [66: How do you run a toast that shows only once?](#66-how-do-you-run-a-toast-that-shows-only-once)
- [67: How do you set a default configuration for every toast?](#67-how-do-you-set-a-default-configuration-for-every-toast)
- [68: How do you read the value that a dialog returns?](#68-how-do-you-read-the-value-that-a-dialog-returns)
- [69: How do you stop a dialog from closing when the user clicks the backdrop?](#69-how-do-you-stop-a-dialog-from-closing-when-the-user-clicks-the-backdrop)
- [70: How do you open a dialog from a template?](#70-how-do-you-open-a-dialog-from-a-template)
- [71: How do you open a window that the user can move and resize?](#71-how-do-you-open-a-window-that-the-user-can-move-and-resize)
- [72: How do you use the spinner service for many loading states?](#72-how-do-you-use-the-spinner-service-for-many-loading-states)
- [73: How do you add a custom status to a Nebular component?](#73-how-do-you-add-a-custom-status-to-a-nebular-component)
- [74: How do you bind a Nebular input to a reactive form?](#74-how-do-you-bind-a-nebular-input-to-a-reactive-form)
- [75: How do you handle the disabled state of a Nebular form control?](#75-how-do-you-handle-the-disabled-state-of-a-nebular-form-control)
- [76: Does Nebular have a flat table component?](#76-does-nebular-have-a-flat-table-component)
- [77: How do you define a column in a Nebular tree grid?](#77-how-do-you-define-a-column-in-a-nebular-tree-grid)
- [78: What is the nbTreeGridRowToggle directive?](#78-what-is-the-nbtreegridrowtoggle-directive)
- [79: How do you sort a tree grid?](#79-how-do-you-sort-a-tree-grid)
- [80: How do you filter a tree grid?](#80-how-do-you-filter-a-tree-grid)
- [81: How do you expand or collapse rows in code?](#81-how-do-you-expand-or-collapse-rows-in-code)
- [82: When should you pick the tree grid over another approach?](#82-when-should-you-pick-the-tree-grid-over-another-approach)
- [83: How do you build a chat window with Nebular?](#83-how-do-you-build-a-chat-window-with-nebular)
- [84: How do you add custom message types to a Nebular chat?](#84-how-do-you-add-custom-message-types-to-a-nebular-chat)
- [85: What is NbChatOptions for?](#85-what-is-nbchatoptions-for)
- [86: How do you use the datepicker with a form control?](#86-how-do-you-use-the-datepicker-with-a-form-control)
- [87: What is the difference between nb-datepicker and nb-rangepicker?](#87-what-is-the-difference-between-nb-datepicker-and-nb-rangepicker)
- [88: How do you use a custom date library with Nebular?](#88-how-do-you-use-a-custom-date-library-with-nebular)
- [89: What does NbAuthModule.forRoot do?](#89-what-does-nbauthmoduleforroot-do)
- [90: How do you set up password login with NbPasswordAuthStrategy?](#90-how-do-you-set-up-password-login-with-nbpasswordauthstrategy)
- [91: How do you protect a route in a Nebular app?](#91-how-do-you-protect-a-route-in-a-nebular-app)
- [92: What do NbAuthService.authenticate() and logout() do?](#92-what-do-nbauthserviceauthenticate-and-logout-do)
- [93: Where does Nebular store the token after login?](#93-where-does-nebular-store-the-token-after-login)
- [94: What is the difference between NbAuthSimpleToken and NbAuthJWTToken?](#94-what-is-the-difference-between-nbauthsimpletoken-and-nbauthjwttoken)
- [95: How do you attach the token to outgoing HTTP requests?](#95-how-do-you-attach-the-token-to-outgoing-http-requests)
- [96: What is nb-auth-block?](#96-what-is-nb-auth-block)
- [97: How do you check if a user is logged in and react to changes?](#97-how-do-you-check-if-a-user-is-logged-in-and-react-to-changes)
- [98: What is the difference between isAuthenticated() and isAuthenticatedOrRefresh()?](#98-what-is-the-difference-between-isauthenticated-and-isauthenticatedorrefresh)
- [99: How do you add role-based access checks with Nebular Security?](#99-how-do-you-add-role-based-access-checks-with-nebular-security)
- [100: How do you hide an element with the nbIsGranted directive?](#100-how-do-you-hide-an-element-with-the-nbisgranted-directive)

### Advanced Questions (101-150)

- [101: Which Angular versions does Nebular 17.0.0 support, and how do you confirm it?](#101-which-angular-versions-does-nebular-1700-support-and-how-do-you-confirm-it)
- [102: Is Nebular actively maintained in late 2026?](#102-is-nebular-actively-maintained-in-late-2026)
- [103: What is the status of ngx-admin, the starter built on Nebular?](#103-what-is-the-status-of-ngx-admin-the-starter-built-on-nebular)
- [104: How do you use Nebular in a standalone-component app?](#104-how-do-you-use-nebular-in-a-standalone-component-app)
- [105: Why do Nebular components show as NgModules when you use standalone Angular?](#105-why-do-nebular-components-show-as-ngmodules-when-you-use-standalone-angular)
- [106: Does Nebular work with zoneless change detection?](#106-does-nebular-work-with-zoneless-change-detection)
- [107: How do you bind Nebular inputs to signals?](#107-how-do-you-bind-nebular-inputs-to-signals)
- [108: How does Nebular use NB_WINDOW and NB_DOCUMENT?](#108-how-does-nebular-use-nb_window-and-nb_document)
- [109: How do you test a component that uses NbThemeModule?](#109-how-do-you-test-a-component-that-uses-nbthememodule)
- [110: How do you test a dialog opened with NbDialogService?](#110-how-do-you-test-a-dialog-opened-with-nbdialogservice)
- [111: What is the difference between the NbDialogService and NbWindowService overlays?](#111-what-is-the-difference-between-the-nbdialogservice-and-nbwindowservice-overlays)
- [112: What does NbOverlayService do under the hood?](#112-what-does-nboverlayservice-do-under-the-hood)
- [113: What are trigger strategies in Nebular?](#113-what-are-trigger-strategies-in-nebular)
- [114: How do focus and keyboard management work in Nebular overlays?](#114-how-do-focus-and-keyboard-management-work-in-nebular-overlays)
- [115: How do you make a Nebular dialog accessible?](#115-how-do-you-make-a-nebular-dialog-accessible)
- [116: How do you control scroll position in a Nebular layout?](#116-how-do-you-control-scroll-position-in-a-nebular-layout)
- [117: How does the bidirectional layout work internally?](#117-how-does-the-bidirectional-layout-work-internally)
- [118: What do the NB_DIALOG_CONFIG and NB_WINDOW_CONFIG tokens do?](#118-what-do-the-nb_dialog_config-and-nb_window_config-tokens-do)
- [119: How do you add a custom status with its own colors?](#119-how-do-you-add-a-custom-status-with-its-own-colors)
- [120: How do you build a fully custom theme on top of the cosmic theme?](#120-how-do-you-build-a-fully-custom-theme-on-top-of-the-cosmic-theme)
- [121: Is the Nebular ACL enough to secure an app?](#121-is-the-nebular-acl-enough-to-secure-an-app)
- [122: What are the security risks of the default token storage?](#122-what-are-the-security-risks-of-the-default-token-storage)
- [123: How do you restrict the auth interceptor to your own API?](#123-how-do-you-restrict-the-auth-interceptor-to-your-own-api)
- [124: How do you write a custom auth strategy?](#124-how-do-you-write-a-custom-auth-strategy)
- [125: How does the OAuth2 strategy differ from the password strategy?](#125-how-does-the-oauth2-strategy-differ-from-the-password-strategy)
- [126: You need to build an admin dashboard with a sidebar, a header and role-based menus. How do you structure it with Nebular?](#126-you-need-to-build-an-admin-dashboard-with-a-sidebar-a-header-and-role-based-menus-how-do-you-structure-it-with-nebular)
- [127: The product wants the user's theme choice to survive a reload. How do you do it?](#127-the-product-wants-the-users-theme-choice-to-survive-a-reload-how-do-you-do-it)
- [128: A user has a form with unsaved changes inside a dialog. How do you stop accidental closing?](#128-a-user-has-a-form-with-unsaved-changes-inside-a-dialog-how-do-you-stop-accidental-closing)
- [129: The design asks for a confirm-before-delete flow. How do you build it with Nebular?](#129-the-design-asks-for-a-confirm-before-delete-flow-how-do-you-build-it-with-nebular)
- [130: A save call can fail or succeed. How do you show the right feedback with Nebular?](#130-a-save-call-can-fail-or-succeed-how-do-you-show-the-right-feedback-with-nebular)
- [131: The app should show one global loading indicator during any HTTP call. How do you do it?](#131-the-app-should-show-one-global-loading-indicator-during-any-http-call-how-do-you-do-it)
- [132: The sidebar must stay collapsed after the user collapses it and returns. How do you keep that state?](#132-the-sidebar-must-stay-collapsed-after-the-user-collapses-it-and-returns-how-do-you-keep-that-state)
- [133: The API sets its session in an HttpOnly cookie instead of returning a token. What do you change in Nebular?](#133-the-api-sets-its-session-in-an-httponly-cookie-instead-of-returning-a-token-what-do-you-change-in-nebular)
- [134: The API returns 401 after the token expires. How should the Nebular auth flow handle it?](#134-the-api-returns-401-after-the-token-expires-how-should-the-nebular-auth-flow-handle-it)
- [135: After login, the user should return to the page they tried to open. How do you implement it?](#135-after-login-the-user-should-return-to-the-page-they-tried-to-open-how-do-you-implement-it)
- [136: A tabbed settings page loads each tab from its own route. How do you build it?](#136-a-tabbed-settings-page-loads-each-tab-from-its-own-route-how-do-you-build-it)
- [137: A list page has thousands of rows and the table is slow. What do you change?](#137-a-list-page-has-thousands-of-rows-and-the-table-is-slow-what-do-you-change)
- [138: The team wants a tag to show a draft state on several cards. How do you set it up?](#138-the-team-wants-a-tag-to-show-a-draft-state-on-several-cards-how-do-you-set-it-up)
- [139: You need to test that an Edit button is hidden for a read-only role. How do you test it?](#139-you-need-to-test-that-an-edit-button-is-hidden-for-a-read-only-role-how-do-you-test-it)
- [140: The app has to support Arabic, so the whole layout must mirror. What do you configure?](#140-the-app-has-to-support-arabic-so-the-whole-layout-must-mirror-what-do-you-configure)
- [141: A page has several toasts for the same error message. How do you stop the flood?](#141-a-page-has-several-toasts-for-the-same-error-message-how-do-you-stop-the-flood)
- [142: You are asked to add a confirmation step to a multi-step form. How do you use nb-stepper for it?](#142-you-are-asked-to-add-a-confirmation-step-to-a-multi-step-form-how-do-you-use-nb-stepper-for-it)
- [143: Two parts of the same page open a window with the same title. How do you keep the window state separate?](#143-two-parts-of-the-same-page-open-a-window-with-the-same-title-how-do-you-keep-the-window-state-separate)
- [144: You want to show a popover with a help text on hover, and a tooltip on a button. How do you pick the right one?](#144-you-want-to-show-a-popover-with-a-help-text-on-hover-and-a-tooltip-on-a-button-how-do-you-pick-the-right-one)
- [145: Should you choose Nebular or a larger Angular UI library for a new admin app?](#145-should-you-choose-nebular-or-a-larger-angular-ui-library-for-a-new-admin-app)
- [146: Your build is large. How do you reduce the Nebular bundle?](#146-your-build-is-large-how-do-you-reduce-the-nebular-bundle)
- [147: The team wants to move from ngx-admin's template to a plain Nebular app. What is the plan?](#147-the-team-wants-to-move-from-ngx-admins-template-to-a-plain-nebular-app-what-is-the-plan)
- [148: Your team sees a theme color that is wrong in dark mode only. How do you debug it?](#148-your-team-sees-a-theme-color-that-is-wrong-in-dark-mode-only-how-do-you-debug-it)
- [149: Your team plans a major upgrade of Angular and Nebular together. What order do you follow?](#149-your-team-plans-a-major-upgrade-of-angular-and-nebular-together-what-order-do-you-follow)
- [150: How do you test a Nebular login page without calling the real API?](#150-how-do-you-test-a-nebular-login-page-without-calling-the-real-api)

---

# Easy Questions (1-50)

## 1: What is Nebular, and what does it include?

Nebular is a customizable Angular UI library from Akveo. It is built on the Eva Design System specifications and ships in four npm packages. @nebular/theme holds the components, layout, theme system and services. @nebular/auth adds login, registration and token handling. @nebular/security adds role-based access control. @nebular/eva-icons adds the Eva icon pack.

## 2: Which packages do you install for Nebular 17.0.0?

Install the four packages at the same version, plus the icon set they depend on. The eva-icons package peers on @nebular/theme 17.0.0 and depends on the eva-icons package.

```bash
npm install @nebular/theme@17.0.0 @nebular/auth@17.0.0 @nebular/security@17.0.0 @nebular/eva-icons@17.0.0
```

## 3: Which Angular version does Nebular 17.0.0 target?

Nebular 17.0.0 targets Angular 21. The theme package peers on @angular/core, @angular/common, @angular/router, @angular/animations and @angular/cdk at ^21.0.0. The auth package also peers on @angular/forms at ^21.0.0. RxJS must be ^6.5.3 or ^7.4.0.

## 4: Are Nebular components standalone?

No. Nebular 17.0.0 ships NgModules. All 117 component declarations in the typings have the standalone flag set to false. You import a module such as `NbCardModule` or `NbLayoutModule` into your own NgModule or into a feature NgModule.

## 5: How do you turn on the theme system in an app?

Import `NbThemeModule.forRoot()` once in the root module, with the name of the theme you want. The default theme name is default.

```ts
import { NgModule } from "@angular/core";
import { NbThemeModule, NbLayoutModule } from "@nebular/theme";

@NgModule({
  imports: [NbThemeModule.forRoot({ name: "default" }), NbLayoutModule],
})
export class AppModule {}
```

## 6: What arguments does NbThemeModule.forRoot accept?

The method takes four optional arguments, in this order: the theme options object with a name, an array of custom JavaScript themes (`NbJSThemeOptions`[]), an array of media breakpoints (`NbMediaBreakpoint`[]) and a layout direction. Leave the last three out to get the built-in breakpoints and left-to-right layout.

## 7: Which built-in themes does Nebular provide?

Nebular has four themes: default, dark, cosmic and corporate. Each one is an SCSS file in the styles/themes folder of the package. The package also ships prebuilt CSS for each theme in styles/prebuilt.

## 8: What is Eva Design in Nebular?

Eva Design is the design system that Nebular follows. It sets the colors, sizes, spacing and states that Nebular uses for its components. The theme variables in the SCSS files map to Eva Design values, so a theme change updates every component at once.

## 9: How do you add the Eva icon pack?

Import `NbEvaIconsModule` in the root module. Then import `NbIconModule` in each feature module that shows icons. `NbEvaIconsModule` registers the icon set, and `NbIconModule` provides the `nb-icon` component.

```ts
import { NgModule } from "@angular/core";
import { NbEvaIconsModule } from "@nebular/eva-icons";
import { NbIconModule } from "@nebular/theme";

@NgModule({
  imports: [NbEvaIconsModule, NbIconModule],
})
export class HomeModule {}
```

## 10: How do you render an icon with nb-icon?

Use the `nb-icon` element with the icon input. The pack input is optional, and Eva icons are the default. The status input colors the icon with a Nebular status.

```html
<nb-icon icon="star-outline"></nb-icon>
<nb-icon icon="star-outline" status="primary"></nb-icon>
```

## 11: What is the basic structure of a Nebular page layout?

The layout is an `nb-layout` element. Inside it you place `nb-layout-header`, an optional `nb-sidebar`, and an `nb-layout-column` that holds the page content. An `nb-layout-footer` can go at the bottom.

```html
<nb-layout>
  <nb-layout-header>Header</nb-layout-header>
  <nb-sidebar tag="left">Menu</nb-sidebar>
  <nb-layout-column>
    <router-outlet></router-outlet>
  </nb-layout-column>
  <nb-layout-footer>Footer</nb-layout-footer>
</nb-layout>
```

## 12: Which inputs control nb-sidebar?

The sidebar takes the side with the left, right, start or end attribute. It takes fixed, containerFixed and responsive flags. The tag input names the sidebar so a service can control it. Two other inputs, `compactedBreakpoints` and collapsedBreakpoints, set the media breakpoints where it shrinks or hides.

## 13: How do you open and close a sidebar from code?

Inject `NbSidebarService` and call `toggle()`, `expand()`, `collapse()` or `compact()`. Each method has an `onToggle()`, `onExpand()`, `onCollapse()` or `onCompact()` observable that emits when the state changes.

```ts
import { Component, inject } from "@angular/core";
import { NbSidebarService } from "@nebular/theme";

@Component({
  selector: "app-toolbar",
  template: `<button (click)="toggleMenu()">Menu</button>`,
})
export class ToolbarComponent {
  private sidebar = inject(NbSidebarService);

  toggleMenu() {
    this.sidebar.toggle();
  }
}
```

## 14: What does the nb-card component look like in markup?

An `nb-card` has optional `nb-card-header`, `nb-card-body` and `nb-card-footer` children. The card itself takes size, status and accent inputs. The accent input adds a colored border or stripe.

```html
<nb-card status="primary">
  <nb-card-header>Orders</nb-card-header>
  <nb-card-body>Three new orders today.</nb-card-body>
  <nb-card-footer>View all</nb-card-footer>
</nb-card>
```

## 15: How do you style a button with Nebular?

Add the `nbButton` attribute to a button, a link or an input of type button or submit. Nebular applies the button styles. The hero input makes the button larger and more prominent.

```html
<button nbButton>Save</button> <button nbButton hero>Delete</button>
```

## 16: What are the status values that Nebular components accept?

The core statuses are basic, primary, success, warning, danger, info and control. The type is `NbComponentStatus`. Components accept a custom status string too, and `NbStatusService` can check whether a status is a core or custom one.

## 17: How do you build a tabbed page with Nebular?

Use `nb-tabset` with one `nb-tab` for each tab. Each tab takes a `tabTitle` input and an optional `tabIcon` input. The `nb-tab` element can also take `lazyLoad`, which delays rendering the tab until it is opened, and disabled, which blocks selection.

```html
<nb-tabset>
  <nb-tab tabTitle="Profile" [lazyLoad]="true"> Profile content </nb-tab>
  <nb-tab tabTitle="Billing" tabIcon="credit-card-outline">
    Billing content
  </nb-tab>
</nb-tabset>
```

## 18: How do you add a Nebular text input?

Apply the `nbInput` attribute to an input or textarea. The directive applies the Nebular field styles. Nebular also provides the `nbPrefix` and `nbSuffix` directives for content placed inside a form field.

```html
<input nbInput placeholder="Email" />
```

## 19: How do you show a toast message?

Inject `NbToastrService` and call show(message, title, config). The method returns an `NbToastRef`. The config is a partial `NbToastrConfig`, which sets the position, status, `duration` and whether a click closes the toast.

```ts
import { Component, inject } from "@angular/core";
import { NbToastrService } from "@nebular/theme";

@Component({
  selector: "app-save",
  template: `<button nbButton (click)="save()">Save</button>`,
})
export class SaveComponent {
  private toastr = inject(NbToastrService);

  save() {
    this.toastr.show("Your changes were saved.", "Saved", {
      status: "success",
      duration: 3000,
      destroyByClick: true,
    });
  }
}
```

## 20: How do you open a dialog with Nebular?

Inject `NbDialogService` and call open(content, config). The content is a component class or a TemplateRef. The method returns an `NbDialogRef`, and the dialog closes when the component calls `close()` on that reference.

```ts
import { Component, inject } from "@angular/core";
import { NbDialogService } from "@nebular/theme";
import { ConfirmDialogComponent } from "./confirm-dialog.component";

@Component({
  selector: "app-list",
  template: `<button nbButton (click)="confirm()">Remove</button>`,
})
export class ListComponent {
  private dialog = inject(NbDialogService);

  confirm() {
    this.dialog
      .open(ConfirmDialogComponent, { context: { title: "Remove item?" } })
      .onClose.subscribe((result) => console.log(result));
  }
}
```

## 21: How do you pass data into a dialog?

Set the context property in the dialog config. Nebular copies each key of the context object onto the matching property of the dialog component instance. The `NbDialogRef` returned by `open()` emits onClose when the dialog closes, and `close()` closes it from inside the component.

## 22: How do you open a floating window with Nebular?

Inject `NbWindowService` and call open(content, config). The config is a partial `NbWindowConfig` that sets the title, the `initialState`, the `hasBackdrop` flag and the `closeOnBackdropClick` flag. The method returns an `NbWindowRef`, which you use to close the window from code.

## 23: How do you change the theme at runtime?

Inject `NbThemeService` and call changeTheme(name). Read currentTheme to get the active name. Subscribe to `onThemeChange()` to react when the theme changes. Custom themes must be registered as `NbJSThemeOptions` in the module setup before you switch to them.

```ts
import { Component, inject } from "@angular/core";
import { NbThemeService } from "@nebular/theme";

@Component({
  selector: "app-theme-switch",
  template: `<button (click)="toggle()">Switch theme</button>`,
})
export class ThemeSwitchComponent {
  private themes = inject(NbThemeService);

  toggle() {
    this.themes.changeTheme(
      this.themes.currentTheme === "dark" ? "default" : "dark",
    );
  }
}
```

## 24: What do you get from NbThemeService.getJsTheme()?

`getJsTheme()` returns an observable of the active JavaScript theme object. The object holds the theme variables, such as colors and paddings, for the current theme. Use it when you need the color values in TypeScript code, such as for a chart.

## 25: What does the nbSpinner directive do?

`nbSpinner` is an attribute directive that puts a loading spinner over the element it sits on. The directive takes a boolean binding, and optional inputs `nbSpinnerMessage`, `nbSpinnerStatus` and `nbSpinnerSize` set the text, color and size. It is the simplest way to show loading state on a card or form.

```html
<nb-card
  [nbSpinner]="loading"
  nbSpinnerMessage="Loading orders"
  nbSpinnerStatus="primary"
>
  <nb-card-body>Orders list</nb-card-body>
</nb-card>
```

## 26: How do you bind a checkbox or toggle to a form control in Nebular?

Use `nb-checkbox` or `nb-toggle` with ngModel. Import FormsModule in the feature module, and `NbCheckboxModule` or `NbToggleModule` from @nebular/theme. Both components take checked, disabled and status inputs.

```ts
import { NgModule } from "@angular/core";
import { FormsModule } from "@angular/forms";
import { NbCheckboxModule, NbToggleModule } from "@nebular/theme";

@NgModule({
  imports: [FormsModule, NbCheckboxModule, NbToggleModule],
})
export class SettingsModule {}
```

```html
<nb-checkbox [(ngModel)]="agreed">I agree</nb-checkbox>
<nb-toggle [(ngModel)]="notifications" status="success"
  >Notifications</nb-toggle
>
```

## 27: How do you build a group of radio buttons?

Wrap `nb-radio` elements in an `nb-radio-group`. The group takes value, name, disabled and status inputs. Bind the group with ngModel, and each `nb-radio` gives its own value.

```html
<nb-radio-group [(ngModel)]="plan" name="plan">
  <nb-radio value="free">Free</nb-radio>
  <nb-radio value="pro">Pro</nb-radio>
</nb-radio-group>
```

## 28: How do you build a dropdown with nb-select?

Put `nb-option` elements inside an `nb-select`, and bind the selected value with ngModel. Use `nb-option-group` to group options under a heading. `nb-select` takes placeholder, size, status, appearance and hero inputs, and it has an optionsPanelClass input for styling the open panel.

```html
<nb-select placeholder="Pick a country" [(ngModel)]="country">
  <nb-option-group title="Europe">
    <nb-option value="de">Germany</nb-option>
    <nb-option value="fr">France</nb-option>
  </nb-option-group>
</nb-select>
```

## 29: How do you show an alert with Nebular?

Use the `nb-alert` component with a status. Its size, accent, outline and closable inputs change the look. Set closable to show a close button.

```html
<nb-alert status="warning" closable>Your trial ends in three days.</nb-alert>
```

## 30: What is the difference between nb-badge and nb-tag?

`nb-badge` is a small marker attached to another element. Its text, position, dotMode and status inputs control the marker. `nb-tag` is a standalone label that can be selected or removed. Its text, selected, removable, status, size and appearance inputs control it. Group several tags with `nb-tag-list`.

```html
<nb-tag-list>
  <nb-tag text="Angular" removable></nb-tag>
  <nb-tag text="Nebular" selected></nb-tag>
</nb-tag-list>
```

## 31: How do you show a user avatar with nb-user?

Use `nb-user` with the name input. Add title, picture, size and shape inputs. The showName, showTitle and showInitials flags choose which text appears. The `onlyPicture` flag hides the text, and badgeText, badgeStatus and badgePosition add a badge to the avatar.

```html
<nb-user
  name="Ada Lovelace"
  title="Engineer"
  picture="assets/ada.png"
  showName
  showTitle
></nb-user>
```

## 32: How do you show progress with Nebular?

Use `nb-progress-bar` with the value input, which takes a number from 0 to 100. The status and size inputs change the color and the bar height. Set `displayValue` to show the percentage text on the bar.

```html
<nb-progress-bar
  [value]="uploadPercent"
  status="success"
  displayValue
></nb-progress-bar>
```

## 33: How do you render a list with Nebular?

Use `nb-list` with `nb-list-item` children. The list is a plain layout component. For long lists, combine it with the `nbInfiniteList` and `nbListPageTracker` directives, which load more items when the user scrolls to the bottom.

## 34: How do you build a navigation menu with nb-menu?

Pass an array of `NbMenuItem` objects to the items input of `nb-menu`. Each item has a title, a link or url, an optional icon, and an expanded flag for child items. The tag input names the menu, so you can control it from a service.

```ts
import { Component } from "@angular/core";
import { NbMenuItem } from "@nebular/theme";

@Component({
  selector: "app-nav",
  template: `<nb-menu [items]="items"></nb-menu>`,
})
export class NavComponent {
  items: NbMenuItem[] = [
    { title: "Dashboard", icon: "home-outline", link: "/dashboard" },
    {
      title: "Users",
      icon: "people-outline",
      children: [{ title: "All users", link: "/users" }],
    },
  ];
}
```

## 35: How do you react when a user clicks a menu item?

Inject `NbMenuService` and subscribe to `onItemClick()`. The observable emits each time an item is clicked. Use it for analytics, or to close a mobile sidebar after navigation. `takeUntilDestroyed()` ends the subscription when the component is destroyed.

```ts
import { Component, DestroyRef, inject, OnInit } from "@angular/core";
import { takeUntilDestroyed } from "@angular/core/rxjs-interop";
import { NbMenuService } from "@nebular/theme";

@Component({ selector: "app-nav-tracker", template: "" })
export class NavTrackerComponent implements OnInit {
  private menu = inject(NbMenuService);
  private destroyRef = inject(DestroyRef);

  ngOnInit() {
    this.menu
      .onItemClick()
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe((event) => console.log("menu click", event));
  }
}
```

## 36: How do you add a tooltip to an element?

Add the `nbTooltip` attribute to the element and set its value to the text. The tooltip directive comes from `NbTooltipModule`. Use it for short hints, not for content that users must read.

```html
<button nbButton nbTooltip="Save changes">Save</button>
```

## 37: What is nbPopover, and how is it different from a tooltip?

`nbPopover` is a directive that opens a larger panel when the element is triggered. Tooltips are for short text. Popovers hold richer content, and you choose the trigger and placement. Import `NbPopoverModule` where you use it.

```html
<button nbButton [nbPopover]="helpText" nbPopoverPlacement="top">Help</button>
```

## 38: How do you attach a context menu?

Use the `nbContextMenu` directive and bind an array of `NbMenuItem` objects to it. The trigger input, bound through `nbContextMenuTrigger`, sets how the menu opens. The placement and adjustment inputs are `nbContextMenuPlacement` and `nbContextMenuAdjustment`. The directive comes from `NbContextMenuModule`.

```html
<div [nbContextMenu]="menuItems" nbContextMenuTrigger="click">Row actions</div>
```

## 39: How do you build an accordion?

Wrap `nb-accordion-item` elements in an `nb-accordion`. Each item has an `nb-accordion-item-header` and an `nb-accordion-item-body`. Only the body inside the open item is visible.

```html
<nb-accordion>
  <nb-accordion-item>
    <nb-accordion-item-header>Shipping</nb-accordion-item-header>
    <nb-accordion-item-body>Ships in two days.</nb-accordion-item-body>
  </nb-accordion-item>
</nb-accordion>
```

## 40: How do you build a multi-step form with nb-stepper?

Use `nb-stepper` with `nb-step` children. Each step takes a label and an optional `stepControl`, which is a form group that must be valid before the user moves on. Use the `nbStepperNext` and `nbStepperPrevious` directives on buttons to move between steps.

```html
<nb-stepper>
  <nb-step [stepControl]="accountForm" label="Account">
    <form [formGroup]="accountForm"></form>
    <button nbButton nbStepperNext>Next</button>
  </nb-step>
  <nb-step label="Done">
    <button nbButton nbStepperPrevious>Back</button>
  </nb-step>
</nb-stepper>
```

## 41: Which module do you import for the datepicker?

Import `NbDatepickerModule.forRoot()` once in the root module, and `NbDatepickerModule` in the feature module that shows the picker. The `nb-datepicker` and `nb-rangepicker` components are declared in this module. The forRoot call is the documented setup in the typings, so use it in the root module once.

## 42: What is the nb-calendar component?

`nb-calendar` is the inline calendar view that the datepicker uses inside. It shows a month grid, with `nb-calendar-day-cell`, `nb-calendar-month-cell` and `nb-calendar-year-cell` as its parts. Use it directly when you want an inline calendar rather than an input field with a popup.

## 43: How do you put prefix or suffix content in a form field?

Wrap the input in `nb-form-field`, then add the `nbPrefix` and `nbSuffix` directives to the elements placed before or after the input. This keeps the icon or unit text aligned with the field border.

```html
<nb-form-field>
  <nb-icon nbPrefix icon="search-outline"></nb-icon>
  <input nbInput placeholder="Search" />
</nb-form-field>
```

## 44: How do you create a search box with nb-search?

Use the `nb-search-field` component inside `nb-search`. The `nb-search` element is a search group that uses `NbSearchService` to share search state between components. Import `NbSearchModule` to use it.

## 45: How do you build tabs that match router links?

Use `nb-route-tabset` with a tabs input. Each tab item has a title and a route. The tabs highlight the active route based on the activeLinkOptions input, and fullWidth stretches them across the row.

```ts
import { Component } from "@angular/core";

@Component({
  selector: "app-account",
  template: `<nb-route-tabset [tabs]="tabs"></nb-route-tabset>`,
})
export class AccountComponent {
  tabs = [
    { title: "Profile", route: "./profile" },
    { title: "Security", route: "./security" },
  ];
}
```

## 46: What is nb-flip-card?

`nb-flip-card` shows two faces, a front and a back, with `nb-card-front` and `nb-card-back` children. A flip animation switches between them. Use it for short previews, such as a product card that shows details on the back.

## 47: What is nb-reveal-card?

`nb-reveal-card` is a card that shows a hidden part when the user triggers it. Use it for content that expands on demand, such as extra card details. Like `nb-flip-card`, it uses `nb-card-front` and `nb-card-back` for its two parts.

## 48: How do you add buttons to a card action bar?

Wrap the buttons in an `nb-actions` element, and wrap each button in an `nb-action` element. `nb-actions` lays out the actions in a row. Use it in an `nb-card-footer` or a table row for a consistent button area.

```html
<nb-actions size="small">
  <nb-action icon="edit-outline"></nb-action>
  <nb-action icon="trash-2-outline"></nb-action>
</nb-actions>
```

The `nb-actions` component takes size and fullWidth inputs. Each `nb-action` takes an icon, title, link, disabled and badge inputs.

## 49: What are nb-layout-column and nb-layout-footer used for?

`nb-layout-column` is the main content area of `nb-layout`. It holds the routed page content. `nb-layout-footer` sits at the bottom of the layout. Put the router outlet in the column and the footer text in the footer.

## 50: How do you show a grid of data rows with Nebular?

Nebular's grid is the tree grid. It is a table element with the `nbTreeGrid` attribute and a source input. Build the source with `NbTreeGridDataSourceBuilder`, which turns an array into rows. Flat data works too, because a row with no children is a normal row.

```ts
import { Component, inject } from "@angular/core";
import { NbTreeGridDataSourceBuilder, NbTreeGridModule } from "@nebular/theme";

@Component({
  selector: "app-orders",
  imports: [NbTreeGridModule],
  template: `<table nbTreeGrid [source]="dataSource"></table>`,
})
export class OrdersComponent {
  private builder = inject(NbTreeGridDataSourceBuilder);
  dataSource = this.builder.create([
    { id: 1, total: 40 },
    { id: 2, total: 75 },
  ]);
}
```

# Moderate Questions (51-100)

## 51: How do you switch between two themes such as default and dark?

Add both names to the enabled themes list in SCSS and install them with the `nb-install` mixin. The name you pass to `NbThemeModule.forRoot()` selects the theme at startup. Call `NbThemeService.changeTheme()` to switch to another enabled theme at runtime.

```scss
@use "@nebular/theme/styles/theming" as *;

$nb-enabled-themes: (default, dark);

@include nb-install() {
  @include nb-theme-global();
}
```

## 52: What is the difference between the prebuilt CSS themes and the SCSS theme setup?

The prebuilt files, such as @nebular/theme/styles/prebuilt/dark.css, are complete CSS for one theme and load with no build changes. The SCSS setup lets you compile only the themes you list, change the variables, and register your own theme. Use prebuilt CSS for a quick start and SCSS when you need brand colors or a smaller bundle.

## 53: How do you register a custom theme based on the default theme?

Call `nb-register-theme` with a map of overrides, a name and a parent name. The parent supplies every variable you do not override. Add the name to `$nb-enabled-themes` and install it.

```scss
@use "@nebular/theme/styles/theming" as *;

$brand: nb-register-theme(
  (
    color-primary-500: #0a7e8c,
  ),
  brand,
  default
);

$nb-enabled-themes: (default, brand);

@include nb-install() {
  @include nb-theme-global();
}
```

## 54: What are the keys you override in a custom Nebular theme?

Keys are Eva Design variable names such as color-primary-500, color-success-500 or color-basic-100. The default theme file in styles/themes/_default.scss lists them. Override a base palette value, and the dependent tokens such as color-primary-default pick up the change through their own references.

## 55: What does nb-theme() do in SCSS?

`nb-theme`($key) reads a theme variable from the theme being processed. Use it in your own component styles so that the same rule adapts to every installed theme. The mixin `nb-for-themes`($names...) limits a rule to a set of named themes.

```scss
@use "@nebular/theme/styles/theming" as *;

@include nb-install() {
  @include nb-theme-global();

  .promo {
    background: nb-theme(color-primary-500);
  }
}

@include nb-for-themes(dark) {
  .promo {
    border: 1px solid nb-theme(color-basic-600);
  }
}
```

## 56: What are CSS custom properties in Nebular themes?

When `$nb-enable-css-custom-properties` is true, Nebular writes the theme values as CSS custom properties. The default value is true in the theming variables file. Components can then read a theme value at runtime, and switching themes changes the property values without rebuilding the CSS. The prebuilt default.scss sets the flag to false.

## 57: How do you use a Nebular theme variable in your own CSS?

The property names come from the generated CSS, so open the compiled output or the prebuilt files in styles/prebuilt and search for the names you need. Keep `$nb-enable-css-custom-properties` set to true in the build that produces the theme. Then use the generated names with `var()` in your own styles so they follow the active theme.

## 58: How does NbThemeModule.forRoot register a JavaScript theme?

Pass an array of `NbJSThemeOptions` objects as the second argument. Each object has a name, an optional base theme name, and a variables object. The variables object is a nested map of theme values. Read the variables of a built-in theme with `getJsTheme()` to see the exact keys before you write your own.

```ts
import { NgModule } from "@angular/core";
import { NbThemeModule, NbJSThemeOptions } from "@nebular/theme";

const brandTheme: NbJSThemeOptions = {
  name: "brand",
  base: "default",
  variables: {},
};

@NgModule({
  imports: [NbThemeModule.forRoot({ name: "brand" }, [brandTheme])],
})
export class AppModule {}
```

## 59: What is the NB_THEME_OPTIONS token used for?

`NB_THEME_OPTIONS` is an InjectionToken that holds the `NbThemeOptions` object passed to `NbThemeModule.forRoot`. Tests can provide it to set a theme without importing the whole module. The related `NB_JS_THEMES` and `NB_BUILT_IN_JS_THEMES` tokens hold the JavaScript theme lists.

## 60: How do you limit a style to one theme?

Use `nb-for-theme` for one theme, `nb-for-themes` for a list, and `nb-except-theme` or `nb-except-for-themes` to exclude themes. These mixins are in the theming styles, so the output only includes the rules for the matching theme.

## 61: How do you make a Nebular app support right-to-left languages?

Set the layout direction to rtl in `NbThemeModule.forRoot`, using the fourth argument. Nebular then mirrors the layout. For parts of a template that need a fixed direction, use the `nbLtr` and `nbRtl` directives. `NbLayoutDirectionService` exposes the current direction at runtime.

```ts
NbThemeModule.forRoot(
  { name: "default" },
  [],
  undefined,
  NbLayoutDirection.RTL,
);
```

## 62: What are media breakpoints in Nebular, and how do you customize them?

Breakpoints are named widths that the layout and sidebar use to react to screen size. Each one has a name and a minimum width, such as xs at 0. Pass a custom list as the third argument of `NbThemeModule.forRoot`, as an array of objects with name and width. `NbMediaBreakpointsService.getBreakpoints()` returns the list in use.

```ts
NbThemeModule.forRoot(
  { name: "default" },
  [],
  [
    { name: "xs", width: 0 },
    { name: "md", width: 768 },
  ],
);
```

## 63: How do you react to a breakpoint change in code?

Inject `NbThemeService` and subscribe to `onMediaQueryChange()`. The observable emits the breakpoints that are now active when the screen moves from one size to another. The `NbMediaBreakpointsService.getByWidth()` method maps a width to its breakpoint.

```ts
import { Component, DestroyRef, inject, OnInit, signal } from "@angular/core";
import { takeUntilDestroyed } from "@angular/core/rxjs-interop";
import { NbThemeService } from "@nebular/theme";

@Component({
  selector: "app-responsive",
  template: `Active: {{ breakpoints() }}`,
})
export class ResponsiveComponent implements OnInit {
  private themes = inject(NbThemeService);
  private destroyRef = inject(DestroyRef);
  breakpoints = signal<string>("");

  ngOnInit() {
    this.themes
      .onMediaQueryChange()
      .pipe(takeUntilDestroyed(this.destroyRef))
      .subscribe((active) =>
        this.breakpoints.set(active.map((b) => b.name).join(", ")),
      );
  }
}
```

## 64: What do the sidebar responsive and compactedBreakpoints inputs do together?

responsive turns on the sidebar's reaction to screen size. `compactedBreakpoints` is the list of breakpoint names where the sidebar shrinks to compact mode, such as icons only. The sidebar switches state as the screen crosses those breakpoints, so you do not write a resize listener yourself.

```html
<nb-sidebar tag="left" responsive [compactedBreakpoints]="['xs', 'sm']">
  <nb-menu tag="main" [items]="menuItems"></nb-menu>
</nb-sidebar>
```

## 65: How do you control the sidebar state with an input?

The state input of `nb-sidebar` sets the initial state, such as expanded or collapsed. Bind it to a variable when the page needs to restore the user's choice, and listen to the sidebar service to write the new state back.

## 66: How do you run a toast that shows only once?

Set `preventDuplicates` to true in the config, and set `duplicatesBehaviour` to choose what happens with a repeated message. The limit option caps how many toasts are visible at once. These options belong to `NbToastrConfig`, so you pass them in the config object of `show()`.

```ts
this.toastr.show("Connection lost", "Network", {
  status: "danger",
  preventDuplicates: true,
  limit: 3,
});
```

## 67: How do you set a default configuration for every toast?

Pass a partial config to `NbToastrModule.forRoot()` in your root module. Every call to `show()` starts from those defaults, and the per-call config overrides only the fields it sets. The `NB_TOASTR_CONFIG` token holds the same global config for code that reads it directly.

```ts
import { NgModule } from "@angular/core";
import { NbToastrModule } from "@nebular/theme";

@NgModule({
  imports: [NbToastrModule.forRoot({ duration: 4000, destroyByClick: true })],
})
export class AppModule {}
```

## 68: How do you read the value that a dialog returns?

The dialog reports its result by calling `close(value)` on its `NbDialogRef`. The caller gets that value by subscribing to `onClose` on the reference that `open()` returned. A dialog closed with no value, such as by the Escape key, emits an empty result, so check the value before you act on it.

```ts
import { Component, inject } from "@angular/core";
import { NbDialogRef, NbDialogService } from "@nebular/theme";

@Component({
  selector: "app-rename-dialog",
  template: `<button nbButton (click)="ref.close('new-name')">Save</button>`,
})
export class RenameDialogComponent {
  ref = inject(NbDialogRef);
}

@Component({ selector: "app-files", template: "" })
export class FilesComponent {
  private dialog = inject(NbDialogService);

  rename() {
    this.dialog.open(RenameDialogComponent).onClose.subscribe((name) => {
      if (name) {
        console.log("renamed to", name);
      }
    });
  }
}
```

## 69: How do you stop a dialog from closing when the user clicks the backdrop?

Set `closeOnBackdropClick` to false and `closeOnEsc` to false in the dialog config. Set `hasBackdrop` to true so that a backdrop exists to click. Use this for forms with unsaved changes, and combine it with your own confirmation dialog.

```ts
this.dialog.open(EditUserComponent, {
  closeOnBackdropClick: false,
  closeOnEsc: false,
  context: { userId: 42 },
});
```

## 70: How do you open a dialog from a template?

Pass a TemplateRef to `NbDialogService.open()`. The template is rendered in the dialog overlay. Use the context property of the config to give the template its context values, which the template reads with let- variables.

```html
<ng-template #help let-data>
  <nb-card>
    <nb-card-header>{{ data.title }}</nb-card-header>
    <nb-card-body>Help text</nb-card-body>
  </nb-card>
</ng-template>
```

## 71: How do you open a window that the user can move and resize?

Use `NbWindowService.open()` with a config that sets title and `initialState`. Windows are floating panels that stay on screen, and each open window is an `NbWindowRef`. The window component is `nb-window`, and you can read the current state of the window with the state method on `NbWindowRef`.

## 72: How do you use the spinner service for many loading states?

Inject `NbSpinnerService`. Call `registerLoader()` with a promise to show the spinner until the promise resolves. Call `load()` to show the spinner, and `clear()` to hide it. Register several loaders when more than one request runs at once, so the spinner stays visible until the last one finishes.

## 73: How do you add a custom status to a Nebular component?

List the custom status in the `$nb-custom-statuses` theming variable and define its colors in the theme, then pass the status name as a string to the status input. Use `NbStatusService.isCustomStatus()` to check whether a name is a built-in status, and `getStatusClass()` to get the CSS class the component uses for it.

## 74: How do you bind a Nebular input to a reactive form?

Import ReactiveFormsModule with the Nebular modules. Put formControlName on an input with `nbInput`, and add an `nb-select` or `nb-checkbox` with the same binding. Show errors with an `nb-alert` next to the control, so the message follows the Nebular status styles.

```html
<form [formGroup]="form">
  <input nbInput formControlName="email" placeholder="Email" />
  <nb-checkbox formControlName="terms">I accept the terms</nb-checkbox>
</form>
```

## 75: How do you handle the disabled state of a Nebular form control?

Disable the form control in code, or use the disabled input on `nb-checkbox`, `nb-toggle`, `nb-radio-group` and `nb-select`. Both approaches stop user input. In reactive forms, prefer the control's `disable()` method so the form value and the view stay in sync.

## 76: Does Nebular have a flat table component?

Not as a finished component. The typings register a placeholder with the `nb-table-not-implemented` selector. For flat lists, use the tree grid with rows that have no children, or the Angular CDK or Angular Material table. Do not expect a `nb-table` element with built-in sorting and paging.

## 77: How do you define a column in a Nebular tree grid?

Give the column a name with `nbTreeGridColumnDef`, then add a header cell with the `nbTreeGridHeaderCell` directive and a body cell with the `nbTreeGridCell` directive. Each template has a matching definition directive, `nbTreeGridHeaderCellDef` and `nbTreeGridCellDef`. The row data is on the presentation node's data property.

```html
<ng-container nbTreeGridColumnDef="total">
  <th nbTreeGridHeaderCell *nbTreeGridHeaderCellDef>Total</th>
  <td nbTreeGridCell *nbTreeGridCellDef="let row">{{ row.data.total }}</td>
</ng-container>
```

## 78: What is the nbTreeGridRowToggle directive?

`nbTreeGridRowToggle` is an attribute directive that adds an expand and collapse control to a row. It is used on a cell in the first column of a row that has children. The control reads the row's expanded state, so the user can open and close branches of the tree.

## 79: How do you sort a tree grid?

Use the `nbSort` directive on the header row, and let `NbTreeGridSortService` do the work. The service exposes a sort method that takes a sort request and the current presentation nodes, then returns them in order. Use the sort service directly when you sort the data outside the template.

## 80: How do you filter a tree grid?

Use the `nbFilter` and `nbFilterInput` directives to connect an input to the grid's filtering. `NbTreeGridFilterService` applies the filter to the presentation nodes. Keep the filter logic in the service, so the grid and any custom code read the same filtered rows.

## 81: How do you expand or collapse rows in code?

Inject `NbTreeGridService` and call `expand()`, `collapse()` or `toggle()` with the presentation nodes and the row. Each method takes an optional options object. Use these methods when a button outside the grid should open a branch, such as a Expand all action.

## 82: When should you pick the tree grid over another approach?

Pick the tree grid when rows have parent and child relationships, such as folders with files or an org chart. It is also the only grid component that Nebular ships, so it is the default choice for tabular data inside a Nebular app. For a flat table with heavy styling needs, many teams use the Angular CDK or Angular Material table instead.

## 83: How do you build a chat window with Nebular?

Import `NbChatModule`, then use `nb-chat` as the container. Put `nb-chat-message` elements for each message inside it, and an `nb-chat-form` for the input. The `nb-chat-message-text`, `nb-chat-message-file`, `nb-chat-message-map` and `nb-chat-message-quote` components render different message types.

```html
<nb-chat title="Support">
  <nb-chat-message *ngFor="let m of messages"></nb-chat-message>
  <nb-chat-form></nb-chat-form>
</nb-chat>
```

## 84: How do you add custom message types to a Nebular chat?

Use the `nbCustomMessage` directive to provide your own template for a message type. The `NbChatCustomMessageService` registers the custom message types, so the chat knows which template to render for each one.

## 85: What is NbChatOptions for?

`NbChatOptions` is the configuration type for the chat component. Use it to set the chat's defaults in one place, so each chat in the app uses the same settings. Check the typings for the exact option names, since they can change between releases.

## 86: How do you use the datepicker with a form control?

Import `NbDatepickerModule` and bind the picker with ngModel or a reactive form control. The `NbDatepickerDirective` holds the picker value, and `NbDatepickerComponent` renders the popup calendar. The `NbDateAdapterService` and `NbDateTimeAdapterService` classes handle date conversion in custom code.

## 87: What is the difference between nb-datepicker and nb-rangepicker?

`nb-datepicker` picks one date. `nb-rangepicker` picks a start date and an end date, and shows the range in the calendar. Both use the same calendar view and the same date adapter. Choose the range picker for booking or reporting forms.

## 88: How do you use a custom date library with Nebular?

Provide your own date service through the `NB_DATE_ADAPTER` token, or extend `NbDateService` and provide that class. The default is `NbNativeDateService`, which works with the JavaScript Date object. Use a custom service when the app needs time zones or a non-Gregorian calendar, and check the typings for the methods you must implement.

## 89: What does NbAuthModule.forRoot do?

It registers the auth options, the strategies and the token services for the app. Pass an array of strategy tuples in the strategies property, and pass forms settings to control the login, register and reset pages. Import `NbAuthModule` in the root module, and add the routes that the auth pages need.

## 90: How do you set up password login with NbPasswordAuthStrategy?

Call `NbPasswordAuthStrategy.setup()` with a name and endpoints, then pass the returned tuple to `NbAuthModule.forRoot()`. The login, register and requestPass fields take a boolean or a strategy module object with the endpoint and method. The baseEndpoint field sets the shared root path. The token field picks the token class and the key in the response.

```ts
import { NgModule } from "@angular/core";
import { provideHttpClient } from "@angular/common/http";
import {
  NbAuthJWTToken,
  NbAuthModule,
  NbPasswordAuthStrategy,
} from "@nebular/auth";

@NgModule({
  imports: [
    NbAuthModule.forRoot({
      strategies: [
        NbPasswordAuthStrategy.setup({
          name: "email",
          baseEndpoint: "https://api.example.com/auth/",
          login: { endpoint: "login", method: "post" },
          register: { endpoint: "register", method: "post" },
          token: { class: NbAuthJWTToken, key: "accessToken" },
        }),
      ],
    }),
  ],
  providers: [provideHttpClient()],
})
export class AuthModule {}
```

## 91: How do you protect a route in a Nebular app?

Nebular ships the auth pages, but the route guard is your code. Write a functional CanActivateFn that calls `NbAuthService.isAuthenticated()`, and return a UrlTree for the login page when the result is false. Apply the guard to the protected route.

```ts
import { inject } from "@angular/core";
import { CanActivateFn, Router } from "@angular/router";
import { NbAuthService } from "@nebular/auth";
import { map } from "rxjs";

export const authGuard: CanActivateFn = () => {
  const auth = inject(NbAuthService);
  const router = inject(Router);
  return auth
    .isAuthenticated()
    .pipe(map((ok) => ok || router.parseUrl("/auth/login")));
};
```

## 92: What do NbAuthService.authenticate() and logout() do?

authenticate(strategyName, data) sends the login data to the strategy, which calls the login endpoint and stores the token when the login succeeds. The method returns an observable of `NbAuthResult`. Call `isSuccess()` on the result to check the outcome, and `getErrors()` to read the failure messages. logout(strategyName) calls the logout endpoint and clears the stored token.

```ts
import { Component, inject } from "@angular/core";
import { NbAuthService } from "@nebular/auth";

@Component({ selector: "app-signin", template: "" })
export class SigninComponent {
  private auth = inject(NbAuthService);

  signIn(email: string, password: string) {
    this.auth.authenticate("email", { email, password }).subscribe((result) => {
      if (result.isSuccess()) {
        console.log("signed in");
      }
    });
  }
}
```

## 93: Where does Nebular store the token after login?

`NbTokenService` saves the token through a token storage class. The default storage is `NbTokenLocalStorage`, which writes to the browser's localStorage. You can replace it by providing another `NbTokenStorage` implementation. The strategy's token option decides which token class wraps the value.

## 94: What is the difference between NbAuthSimpleToken and NbAuthJWTToken?

`NbAuthSimpleToken` stores the token value as the server sends it, with no parsing. `NbAuthJWTToken` parses the JSON Web Token payload, so you can read its claims from the token object. Use the JWT class when the backend returns a signed JWT that the client needs to inspect. `getCreatedAt()` returns the time the token was created, on both classes.

## 95: How do you attach the token to outgoing HTTP requests?

Register `NbAuthJWTInterceptor` as an HTTP interceptor. For a plain token header, use `NbAuthSimpleInterceptor` instead. The interceptor adds the Authorization header to requests that pass its filter. Change the header name with the `NB_AUTH_INTERCEPTOR_HEADER` token, and the request filter with `NB_AUTH_TOKEN_INTERCEPTOR_FILTER`.

```ts
import {
  HTTP_INTERCEPTORS,
  provideHttpClient,
  withInterceptorsFromDi,
} from "@angular/common/http";
import { NbAuthJWTInterceptor } from "@nebular/auth";

export const appProviders = [
  provideHttpClient(withInterceptorsFromDi()),
  { provide: HTTP_INTERCEPTORS, useClass: NbAuthJWTInterceptor, multi: true },
];
```

## 96: What is nb-auth-block?

`nb-auth-block` is a component that `NbAuthModule` declares and exports, and the built-in auth pages use it for their shared layout. Check the typings and the auth docs for its inputs before you use it in a custom auth page.

## 97: How do you check if a user is logged in and react to changes?

Use `NbAuthService.isAuthenticated()` for a one-time check, and `onAuthenticationChange()` to react to changes over time. The change observable emits a boolean when a login or logout happens. Subscribe to it in the layout component to show or hide the user menu.

## 98: What is the difference between isAuthenticated() and isAuthenticatedOrRefresh()?

`isAuthenticated()` returns true when a valid token exists. `isAuthenticatedOrRefresh()` checks the same thing, and when the token is no longer valid it calls the strategy's refresh endpoint to get a new token. The typings describe it as returning `isAuthenticated()` after a successful refresh, and false otherwise. Use the refresh variant in guards for apps with short-lived tokens.

## 99: How do you add role-based access checks with Nebular Security?

Import `NbSecurityModule.forRoot()`, then provide a `NbRoleProvider` that returns the current user's role. Register roles and their permissions with `NbAclService.register()` and `allow()`, or pass an accessControl object to `forRoot()`. `NbAccessChecker` then answers isGranted(permission, resource) for the current role.

```ts
import { NgModule } from "@angular/core";
import { NbRoleProvider, NbSecurityModule } from "@nebular/security";
import { AppRoleProvider } from "./app-role-provider";

@NgModule({
  imports: [NbSecurityModule.forRoot()],
  providers: [{ provide: NbRoleProvider, useClass: AppRoleProvider }],
})
export class AppModule {}
```

## 100: How do you hide an element with the nbIsGranted directive?

Use the *`nbIsGranted` structural directive with a [permission, resource] array. The directive renders the element only when `NbAccessChecker` grants that permission on that resource for the current role. Use it for buttons such as Edit or Delete that depend on the user's role.

```html
<button nbButton *nbIsGranted="['edit', 'profile']">Edit profile</button>
```

# Advanced Questions (101-150)

## 101: Which Angular versions does Nebular 17.0.0 support, and how do you confirm it?

Nebular 17.0.0 peers on Angular 21. The theme package declares @angular/core, @angular/common, @angular/router, @angular/animations and @angular/cdk at ^21.0.0. Confirm this in the peerDependencies field of each package before you install, and check that your app's Angular major matches. A mismatch shows up as an installation peer warning, and it can break at build time when the CDK versions differ.

## 102: Is Nebular actively maintained in late 2026?

The npm registry shows that @nebular/theme 17.0.0 was published on January 15, 2026, after 16.0.0 on October 1, 2025. The GitHub repository was last pushed on January 15, 2026. It has about 8,100 stars and about 940 open issues, which is a large backlog. Releases are periodic, not monthly, so check the open issues and the release notes before you adopt it for a new long-lived project.

## 103: What is the status of ngx-admin, the starter built on Nebular?

ngx-admin is a demo admin template from Akveo that uses Nebular. Its README says the repository is in a state of minimal maintenance, with the focus on keeping its Angular version current. It also says the maintainers are not actively reviewing or merging pull requests. The GitHub repository's last push was on September 25, 2024. Treat it as a reference app, not as a base you can expect fast updates for.

## 104: How do you use Nebular in a standalone-component app?

Nebular 17.0.0 components are NgModules and are not standalone. In a standalone component, add the NgModule to the component's imports array, such as `NbCardModule`. Register the theme and auth setup once in the application config with importProvidersFrom(`NbThemeModule.forRoot(...)`) and similar calls, since importProvidersFrom accepts ModuleWithProviders.

```ts
import { ApplicationConfig, importProvidersFrom } from "@angular/core";
import { NbThemeModule } from "@nebular/theme";

export const appConfig: ApplicationConfig = {
  providers: [importProvidersFrom(NbThemeModule.forRoot({ name: "default" }))],
};
```

## 105: Why do Nebular components show as NgModules when you use standalone Angular?

The typings declare every component with the standalone flag set to false. Angular therefore requires you to import the owning module, and a standalone component cannot import a single Nebular component directly. The module approach keeps the import list small in practice, since one module brings in its declarations and dependencies.

## 106: Does Nebular work with zoneless change detection?

The typings do not say. Nebular's own overlays, dialogs and toasts use Angular's change detection and some RxJS streams, so test every overlay and toast in a zoneless build before you commit. Check the release notes for an explicit zoneless statement, and keep your own components on OnPush with signals where you can.

## 107: How do you bind Nebular inputs to signals?

Nebular inputs use the classic decorator model, not the `input()` function. You bind them in the template, and Angular reads the signal value on each change detection cycle. Nebular does not subscribe to a signal passed as an object, so read the signal in the template.

```html
<nb-tag [text]="label()" [status]="statusSignal()"></nb-tag>
```

## 108: How does Nebular use NB_WINDOW and NB_DOCUMENT?

`NB_WINDOW` is an InjectionToken for the browser window, and `NB_DOCUMENT` is one for the document. Nebular uses these tokens so that services and components do not reach for the global window directly. Tests can provide a mock window through `NB_WINDOW`, and server-side rendering can provide a safe value. Check the typings before you rely on an SSR setup, since Nebular does not document an SSR guide in the typings.

## 109: How do you test a component that uses NbThemeModule?

Import `NbThemeModule.forRoot()` in the TestBed configuration with a simple theme name, or import only the Nebular modules the component uses. Provide `NB_WINDOW` with a stub if the code reads window properties. Avoid importing the full module in every test, since theme setup is heavier than the component itself.

```ts
import { TestBed } from "@angular/core/testing";
import { NbThemeModule } from "@nebular/theme";

TestBed.configureTestingModule({
  imports: [NbThemeModule.forRoot({ name: "default" })],
});
```

## 110: How do you test a dialog opened with NbDialogService?

Provide a spy for `NbDialogService` whose `open()` returns an object with an onClose observable. This tests the caller logic without rendering the overlay. The example uses Jasmine.

```ts
import { TestBed } from "@angular/core/testing";
import { of } from "rxjs";
import { NbDialogService } from "@nebular/theme";

const dialogSpy = jasmine.createSpyObj("NbDialogService", ["open"]);
dialogSpy.open.and.returnValue({ onClose: of(true) });

TestBed.configureTestingModule({
  providers: [{ provide: NbDialogService, useValue: dialogSpy }],
});
```

## 111: What is the difference between the NbDialogService and NbWindowService overlays?

`NbDialogService` opens a modal dialog. Its config includes a `hasBackdrop` option that puts a backdrop behind it. `NbWindowService` opens a floating window that stays on screen beside the page content, and its config has a `hasBackdrop` option too. Both use Nebular's overlay system. Choose a dialog for a decision and a window for a tool the user keeps open while they work.

## 112: What does NbOverlayService do under the hood?

`NbOverlayService` creates the overlay containers and the overlays for floating content. `NbPositionBuilderService` and `NbOverlayPositionBuilder` build the position strategies. `NbDialogService` and `NbWindowService` both take `NbOverlayService` as a constructor dependency. Use the overlay service directly only when you build a new floating component, and read the typings before you rely on its internal classes.

## 113: What are trigger strategies in Nebular?

Trigger strategies decide when a popover, tooltip or context menu opens. `NbClickTriggerStrategy` opens on click, `NbHoverTriggerStrategy` on hover, `NbFocusTriggerStrategy` on focus, and `NbHintTriggerStrategy` shows a short hint. `NbNoopTriggerStrategy` never opens by itself. `NbTriggerStrategyBuilderService` builds the right strategy from the trigger value.

## 114: How do focus and keyboard management work in Nebular overlays?

Nebular provides focus helpers, including `NbFocusTrap`, `NbFocusKeyManager` and `NbFocusMonitor`, with factory services to create them. A dialog or popover uses a focus trap to keep keyboard focus inside it while it is open. Arrow key handling in menus and lists uses the key manager. Use these helpers in custom overlays rather than writing your own focus logic.

## 115: How do you make a Nebular dialog accessible?

Give the dialog a visible title in its template, and move focus into it when it opens with `autoFocus`. Keep `closeOnEsc` set to true unless you have a reason to block the Escape key. Add a close button inside the dialog, so keyboard users do not depend on a backdrop click.

```ts
this.dialog.open(ConfirmDialogComponent, {
  autoFocus: true,
  closeOnEsc: true,
  closeOnBackdropClick: false,
});
```

## 116: How do you control scroll position in a Nebular layout?

The `nb-layout` element takes `restoreScrollTop` and `withScroll` inputs. `NbLayoutScrollService` manages the scroll position of the layout, and `NbRestoreScrollTopHelper` restores it when the user navigates back. Use these when a long page must return to the same position after a route change.

```html
<nb-layout restoreScrollTop>
  <nb-layout-column>
    <router-outlet></router-outlet>
  </nb-layout-column>
</nb-layout>
```

## 117: How does the bidirectional layout work internally?

`NbBidiModule` and the `NbDirectionality` service track the document direction. The `NbLtrDirective` and `NbRtlDirective` apply content that follows a fixed direction. The `NbLayoutDirectionService` is the service that reports the direction at runtime, and the `NB_LAYOUT_DIRECTION` token carries the value that the layout direction setting provides.

## 118: What do the NB_DIALOG_CONFIG and NB_WINDOW_CONFIG tokens do?

They hold default configs for dialogs and windows. Provide a value for them in the root module to change the defaults for every dialog or window in the app. A per-call config still overrides the defaults for that one open call.

```ts
import { NgModule } from "@angular/core";
import { NB_DIALOG_CONFIG } from "@nebular/theme";

@NgModule({
  providers: [
    {
      provide: NB_DIALOG_CONFIG,
      useValue: { hasBackdrop: true, closeOnEsc: true },
    },
  ],
})
export class AppModule {}
```

## 119: How do you add a custom status with its own colors?

List the status name in the `$nb-custom-statuses` SCSS variable, then define its color variables in your theme. The `NbStatusService.isCustomStatus()` method then recognizes the name, and `getStatusClass()` returns the matching CSS class. Use a custom status only when the core statuses cannot express the meaning, since too many custom statuses make the theme hard to maintain.

## 120: How do you build a fully custom theme on top of the cosmic theme?

Register your theme with `nb-register-theme` and set `cosmic` as the parent. The parent supplies every variable you do not override, so you change only the colors you need. Enable the theme in `$nb-enabled-themes` and install it with `nb-install`. Test each component in the custom theme, since a parent change can alter components you did not touch.

```scss
@use "@nebular/theme/styles/theming" as *;

$brand: nb-register-theme(
  (
    color-primary-500: #0a7e8c,
  ),
  brand,
  cosmic
);

$nb-enabled-themes: (cosmic, brand);

@include nb-install() {
  @include nb-theme-global();
}
```

## 121: Is the Nebular ACL enough to secure an app?

No. `NbAclService` and `nbIsGranted` run in the browser, so a user who edits the page can see the hidden controls. The server must check permissions for every request. Use Nebular Security to decide what the UI shows, and keep the real authorization in the API.

## 122: What are the security risks of the default token storage?

`NbTokenLocalStorage` writes the token to `localStorage`, which any script on the page can read. A single cross-site scripting bug can then leak the token. Reduce the risk with a strict Content Security Policy, short token lifetimes and refresh. The storage is swapped through the `NbTokenStorage` abstract class, which declares `get()`, `set()` and `clear()`.

```ts
import { NgModule } from "@angular/core";
import { NbTokenLocalStorage, NbTokenStorage } from "@nebular/auth";

@NgModule({
  providers: [{ provide: NbTokenStorage, useClass: NbTokenLocalStorage }],
})
export class AuthModule {}
```

## 123: How do you restrict the auth interceptor to your own API?

Set `NB_AUTH_TOKEN_INTERCEPTOR_FILTER` to a function that returns true only for requests to your API origin. Without a filter, the interceptor can send the token to third-party hosts. The filter receives the HttpRequest and returns a boolean.

```ts
import { NB_AUTH_TOKEN_INTERCEPTOR_FILTER } from "@nebular/auth";

const apiOnly = (req: { url: string }) =>
  req.url.startsWith("https://api.example.com/");

export const authProviders = [
  { provide: NB_AUTH_TOKEN_INTERCEPTOR_FILTER, useValue: apiOnly },
];
```

## 124: How do you write a custom auth strategy?

Extend `NbAuthStrategy` and implement its abstract methods: `authenticate`, `register`, `requestPassword`, `resetPassword`, `logout` and `refreshToken`. Each method returns an observable of `NbAuthResult`. Add a static `setup()` method that returns a tuple of the class and its options, the same shape that `NbPasswordAuthStrategy.setup()` returns. The stubs below throw until you replace them with real calls.

```ts
import { Observable, throwError } from "rxjs";
import {
  NbAuthResult,
  NbAuthStrategy,
  NbAuthStrategyOptions,
} from "@nebular/auth";

export class ApiKeyAuthStrategy extends NbAuthStrategy {
  static setup(
    options: NbAuthStrategyOptions,
  ): [typeof ApiKeyAuthStrategy, NbAuthStrategyOptions] {
    return [ApiKeyAuthStrategy, options];
  }

  authenticate(data?: any): Observable<NbAuthResult> {
    return throwError(() => new Error("authenticate is not implemented"));
  }
  register(data?: any): Observable<NbAuthResult> {
    return throwError(() => new Error("register is not implemented"));
  }
  requestPassword(data?: any): Observable<NbAuthResult> {
    return throwError(() => new Error("requestPassword is not implemented"));
  }
  resetPassword(data?: any): Observable<NbAuthResult> {
    return throwError(() => new Error("resetPassword is not implemented"));
  }
  logout(): Observable<NbAuthResult> {
    return throwError(() => new Error("logout is not implemented"));
  }
  refreshToken(data?: any): Observable<NbAuthResult> {
    return throwError(() => new Error("refreshToken is not implemented"));
  }
}
```

## 125: How does the OAuth2 strategy differ from the password strategy?

`NbOAuth2AuthStrategy` sends the user to an authorization server and receives a code or token back through a redirect. `NbPasswordAuthStrategy` posts the user's email and password to your own API. The OAuth2 options include `clientId`, `clientSecret`, `baseEndpoint` and `redirect`. Do not put a real client secret in browser code, since anyone can read it from the bundle. Prefer a public client setup, or a backend that holds the secret.

```ts
import { NgModule } from "@angular/core";
import { NbAuthModule, NbOAuth2AuthStrategy } from "@nebular/auth";

@NgModule({
  imports: [
    NbAuthModule.forRoot({
      strategies: [
        NbOAuth2AuthStrategy.setup({
          name: "provider",
          clientId: "public-client-id",
          baseEndpoint: "https://auth.example.com/",
        }),
      ],
    }),
  ],
})
export class AuthModule {}
```

## 126: You need to build an admin dashboard with a sidebar, a header and role-based menus. How do you structure it with Nebular?

Use `nb-layout` with an `nb-layout-header`, a left `nb-sidebar` with a tag, and an `nb-layout-column` for routed pages. Build the menu items in a service, then filter them by role before you bind them to `nb-menu`. Use `nbIsGranted` on the header buttons. Keep the real checks on the API, since the menu filter only changes what the user sees.

## 127: The product wants the user's theme choice to survive a reload. How do you do it?

Store the theme name in localStorage when the user picks it through `NbThemeService.changeTheme()`. On startup, read the saved value and pass it as the name in `NbThemeModule.forRoot()`, so the first paint uses the right theme. Guard the storage read so a missing or unknown value falls back to default.

## 128: A user has a form with unsaved changes inside a dialog. How do you stop accidental closing?

Set `closeOnBackdropClick` and `closeOnEsc` to false in the dialog config, so the only exits are the buttons you provide. Inside the dialog, a close button asks for confirmation when the form is dirty, and calls `close()` on the injected `NbDialogRef` only after the user confirms.

```ts
import { Component, inject } from "@angular/core";
import { NbDialogRef } from "@nebular/theme";

@Component({
  selector: "app-edit-dialog",
  template: `<button nbButton (click)="closeSafely()">Close</button>`,
})
export class EditDialogComponent {
  private ref = inject(NbDialogRef);
  dirty = false;

  closeSafely() {
    if (!this.dirty || confirm("Discard unsaved changes?")) {
      this.ref.close();
    }
  }
}
```

## 129: The design asks for a confirm-before-delete flow. How do you build it with Nebular?

Open a small confirmation component from `NbDialogService` with the item name in `context`. The component calls `close(true)` on the `NbDialogRef` when the user confirms, and `close(false)` for Cancel. The caller subscribes to `onClose` and calls the API only when the result is true.

```ts
import { Component, inject } from "@angular/core";
import { NbDialogRef, NbDialogService } from "@nebular/theme";

@Component({
  selector: "app-confirm",
  template: `<button nbButton (click)="ref.close(false)">Cancel</button>
    <button nbButton status="danger" (click)="ref.close(true)">Delete</button>`,
})
export class ConfirmComponent {
  ref = inject(NbDialogRef);
}

@Component({
  selector: "app-items",
  template: `<button nbButton (click)="remove('Invoice 42')">Delete</button>`,
})
export class ItemsComponent {
  private dialog = inject(NbDialogService);

  remove(name: string) {
    this.dialog
      .open(ConfirmComponent, { context: { name } })
      .onClose.subscribe((confirmed) => {
        if (confirmed) {
          // call the API here
        }
      });
  }
}
```

## 130: A save call can fail or succeed. How do you show the right feedback with Nebular?

Call `NbToastrService.show()` with the `success` status on success, and the `danger` status on failure. Use the error message from the API in the toast body. Set `preventDuplicates` when a user can retry quickly, so the same error does not stack up on screen.

```ts
import { Component, inject } from "@angular/core";
import { NbToastrService } from "@nebular/theme";

@Component({ selector: "app-save", template: "" })
export class SaveComponent {
  private toastr = inject(NbToastrService);

  onSaved() {
    this.toastr.show("Your changes were saved.", "Saved", {
      status: "success",
    });
  }

  onFailed(message: string) {
    this.toastr.show(message, "Save failed", {
      status: "danger",
      preventDuplicates: true,
    });
  }
}
```

## 131: The app should show one global loading indicator during any HTTP call. How do you do it?

Write a functional HTTP interceptor that counts the pending requests and calls `NbSpinnerService` when the count moves between zero and one. Calling `load()` once and `clear()` at the end keeps the spinner visible until every request finishes. Ignore requests that the page does not need to wait for, such as background polling.

```ts
import { HttpInterceptorFn } from "@angular/common/http";
import { inject } from "@angular/core";
import { NbSpinnerService } from "@nebular/theme";
import { finalize } from "rxjs";

let pending = 0;

export const loadingInterceptor: HttpInterceptorFn = (req, next) => {
  const spinner = inject(NbSpinnerService);
  if (pending++ === 0) {
    spinner.load();
  }
  return next(req).pipe(
    finalize(() => {
      if (--pending === 0) {
        spinner.clear();
      }
    }),
  );
};
```

## 132: The sidebar must stay collapsed after the user collapses it and returns. How do you keep that state?

Store the collapsed flag in localStorage when the sidebar service emits `onCollapse()` or `onExpand()`. When the layout starts, bind the saved value to the state input of `nb-sidebar`. Restore it before the sidebar renders, so the user does not see a flash of the expanded state.

## 133: The API sets its session in an HttpOnly cookie instead of returning a token. What do you change in Nebular?

Scripts cannot read an HttpOnly cookie, so the token storage and the token interceptor do not apply. Remove the `NbAuthJWTInterceptor` from the HTTP interceptors, and make `NbAuthService.isAuthenticated()` depend on a session check endpoint instead. Use a custom strategy for the login and logout calls, and send requests with `withCredentials` so the browser attaches the cookie.

```ts
import { HttpInterceptorFn } from "@angular/common/http";

export const credentialsInterceptor: HttpInterceptorFn = (req, next) =>
  next(req.clone({ withCredentials: true }));
```

## 134: The API returns 401 after the token expires. How should the Nebular auth flow handle it?

Use `isAuthenticatedOrRefresh()` in the route guard, so an expired token gets refreshed before the page loads. For a 401 during a request, write an interceptor that calls the strategy's refresh path, or sends the user to the login route with the current URL as returnUrl. Do not retry a failed login in a loop.

## 135: After login, the user should return to the page they tried to open. How do you implement it?

In the auth guard, put the attempted URL in a query parameter, such as returnUrl, when you redirect to the login route. After `NbAuthService.authenticate()` succeeds, read that parameter and navigate to it. Validate the value so it points only to a path inside your app.

## 136: A tabbed settings page loads each tab from its own route. How do you build it?

Use `nb-route-tabset` with a tabs input. Each tab has a title and a route, so the active tab follows the URL. Set fullWidth for a wide layout. The tab content is the router outlet, so each tab can be lazy loaded as its own route.

## 137: A list page has thousands of rows and the table is slow. What do you change?

Move the data into a tree grid source built with `NbTreeGridDataSourceBuilder`, and page the data on the server. For a long list of cards, use the `nbInfiniteList` directive with `nbListPageTracker` to load more items as the user scrolls. Avoid rendering rows that the user cannot see.

## 138: The team wants a tag to show a draft state on several cards. How do you set it up?

Use `nb-tag` with the status input for the visual style, and add a custom status such as draft in the theme. Register the custom status in `$nb-custom-statuses`, then pass the name to the tag. Keep the label text in the template so it can be translated.

## 139: You need to test that an Edit button is hidden for a read-only role. How do you test it?

Provide a fake `NbRoleProvider` in the test module that returns the read-only role. Render the component and check that the button with `*nbIsGranted` is not in the DOM. Add a second test with an editor role that expects the button. This checks the UI only, so keep a separate API test for the server rule.

```ts
import { TestBed } from "@angular/core/testing";
import { of } from "rxjs";
import { NbRoleProvider, NbSecurityModule } from "@nebular/security";
import { ProfileComponent } from "./profile.component";

TestBed.configureTestingModule({
  imports: [NbSecurityModule.forRoot(), ProfileComponent],
  providers: [
    { provide: NbRoleProvider, useValue: { getRole: () => of("reader") } },
  ],
});

const fixture = TestBed.createComponent(ProfileComponent);
fixture.detectChanges();
expect(fixture.nativeElement.querySelector("button")).toBeNull();
```

## 140: The app has to support Arabic, so the whole layout must mirror. What do you configure?

Pass `NbLayoutDirection.RTL` as the last argument of `NbThemeModule.forRoot()` when the language is Arabic. Use the `nbRtl` and `nbLtr` directives for the few parts that must keep their direction, such as code snippets or phone numbers. Test the sidebar side, since the sidebar moves to the other edge in RTL.

## 141: A page has several toasts for the same error message. How do you stop the flood?

Set `preventDuplicates` to true and choose a `duplicatesBehaviour` value in the toastr config. Set `limit` to cap how many toasts show at once. Give each toast a `duration`, so each one leaves on its own.

```ts
import { NgModule } from "@angular/core";
import { NbToastrModule } from "@nebular/theme";

@NgModule({
  imports: [
    NbToastrModule.forRoot({
      duration: 4000,
      preventDuplicates: true,
      limit: 3,
    }),
  ],
})
export class AppModule {}
```

## 142: You are asked to add a confirmation step to a multi-step form. How do you use nb-stepper for it?

Put a `stepControl` on each `nb-step` that holds the form group for that step, so the Next button stays disabled until the step is valid. Add a final step with a review summary, and submit the form from its button. Use `nbStepperNext` and `nbStepperPrevious` for navigation.

## 143: Two parts of the same page open a window with the same title. How do you keep the window state separate?

Each call to `NbWindowService.open()` returns its own `NbWindowRef`, so the two windows track their own state. Use the `state()` method on each reference to read or update it. Pass a different title and `initialState` for each window.

## 144: You want to show a popover with a help text on hover, and a tooltip on a button. How do you pick the right one?

Use `nbTooltip` for a short label that appears on hover. Use `nbPopover` for longer help text, and give it a click trigger so the user opens it on purpose. The trigger behavior comes from the trigger strategy classes, such as `NbClickTriggerStrategy` and `NbHoverTriggerStrategy`.

```html
<button nbButton nbTooltip="Save changes">Save</button>
<button nbButton [nbPopover]="helpText" nbPopoverTrigger="click">Help</button>
```

## 145: Should you choose Nebular or a larger Angular UI library for a new admin app?

Choose Nebular when you want the Eva Design look, the built-in auth and ACL modules, and a small set of components with a light theme system. Choose a library with a larger maintenance team, such as Angular Material, if you need many components, long-term updates and a bigger community. In 2026, check Nebular's open issue count and release cadence before you commit.

## 146: Your build is large. How do you reduce the Nebular bundle?

Import only the NgModules you use, instead of a large shared module. Compile only the themes you list in `$nb-enabled-themes`, since each enabled theme adds CSS. Lazy load the feature modules that use the datepicker, the chat or the tree grid. Measure the output with your bundler's report before and after.

## 147: The team wants to move from ngx-admin's template to a plain Nebular app. What is the plan?

Start from a fresh Angular 21 app and install the four Nebular packages at 17.0.0. Copy only the layout, the menu and the pages you need. Re-create the auth setup with `NbAuthModule.forRoot()`, and the security rules with `NbSecurityModule.forRoot()`. Since ngx-admin is in minimal maintenance, avoid copying its demo code wholesale.

## 148: Your team sees a theme color that is wrong in dark mode only. How do you debug it?

Check which theme the page uses at runtime with `NbThemeService.currentTheme`, then open the compiled CSS for the dark theme and find the variable. Fix the value in the theme SCSS, using `nb-for-theme` or `nb-except-theme` only when the rule must differ. Re-test with the theme changed through `changeTheme()`, not by reloading.

## 149: Your team plans a major upgrade of Angular and Nebular together. What order do you follow?

Check the peerDependencies of the target Nebular version first, since 17.0.0 needs Angular 21. Upgrade Angular in small steps, then install the matching Nebular version in the same branch. Run the test suite, then check the dialogs, toasts and sidebar by hand, because overlays and layout changes break first. Read the Nebular release notes for each version between the old and new one.

## 150: How do you test a Nebular login page without calling the real API?

Provide a spy for `NbAuthService` in the test module. Its `authenticate` method returns an observable of a result-like object, so the test can cover success and failure paths. The `isSuccess()` and `getErrors()` methods are what the component reads from the result. Check the typings for the exact `NbAuthResult` shape before you build a fake of it.

```ts
import { TestBed } from "@angular/core/testing";
import { of } from "rxjs";
import { NbAuthService } from "@nebular/auth";
import { LoginPageComponent } from "./login-page.component";

const authSpy = jasmine.createSpyObj("NbAuthService", ["authenticate"]);
authSpy.authenticate.and.returnValue(
  of({
    isSuccess: () => false,
    getErrors: () => ["Invalid email or password"],
  }),
);

TestBed.configureTestingModule({
  imports: [LoginPageComponent],
  providers: [{ provide: NbAuthService, useValue: authSpy }],
});
```
