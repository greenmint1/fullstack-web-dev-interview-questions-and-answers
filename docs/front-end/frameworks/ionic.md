# Ionic Interview Questions and Answers

_Last updated: December 8, 2026_

150 Ionic interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced.

The answers target Ionic Framework 9 (the 9.0.x patch line) and Capacitor 8. Code examples use Angular with standalone components, and React where the API differs. Older APIs such as Cordova, IonicModule and the `ion-virtual-scroll` element are marked as legacy or removed.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Ionic?](#1-what-is-ionic)
- [2: What are the main parts of the Ionic ecosystem?](#2-what-are-the-main-parts-of-the-ionic-ecosystem)
- [3: What is Capacitor and how does it relate to Ionic?](#3-what-is-capacitor-and-how-does-it-relate-to-ionic)
- [4: What is Cordova and how does it compare to Capacitor?](#4-what-is-cordova-and-how-does-it-compare-to-capacitor)
- [5: Which front-end frameworks can you use with Ionic?](#5-which-front-end-frameworks-can-you-use-with-ionic)
- [6: Which version of Ionic should a new project use?](#6-which-version-of-ionic-should-a-new-project-use)
- [7: How do you install the Ionic CLI and create a new app?](#7-how-do-you-install-the-ionic-cli-and-create-a-new-app)
- [8: What are the main files in a new Ionic project?](#8-what-are-the-main-files-in-a-new-ionic-project)
- [9: What is an Ionic component?](#9-what-is-an-ionic-component)
- [10: Why does every Ionic app need an ion-app element?](#10-why-does-every-ionic-app-need-an-ion-app-element)
- [11: What does ion-content do?](#11-what-does-ion-content-do)
- [12: What are ion-header, ion-toolbar and ion-title used for?](#12-what-are-ion-header-ion-toolbar-and-ion-title-used-for)
- [13: What are the fill, size and color options on ion-button?](#13-what-are-the-fill-size-and-color-options-on-ion-button)
- [14: How do you show a list of items in Ionic?](#14-how-do-you-show-a-list-of-items-in-ionic)
- [15: What is ion-label and why is it used inside ion-item?](#15-what-is-ion-label-and-why-is-it-used-inside-ion-item)
- [16: How do you collect text input in an Ionic form?](#16-how-do-you-collect-text-input-in-an-ionic-form)
- [17: What is ion-tabs used for?](#17-what-is-ion-tabs-used-for)
- [18: What is ion-menu and how do you open it?](#18-what-is-ion-menu-and-how-do-you-open-it)
- [19: What is a modal in Ionic?](#19-what-is-a-modal-in-ionic)
- [20: What is a toast in Ionic?](#20-what-is-a-toast-in-ionic)
- [21: How do you show an alert with buttons?](#21-how-do-you-show-an-alert-with-buttons)
- [22: What is a loading overlay and how do you show one?](#22-what-is-a-loading-overlay-and-how-do-you-show-one)
- [23: What is pull to refresh and how do you add it?](#23-what-is-pull-to-refresh-and-how-do-you-add-it)
- [24: What is infinite scroll in Ionic?](#24-what-is-infinite-scroll-in-ionic)
- [25: What is ion-router-outlet?](#25-what-is-ion-router-outlet)
- [26: How do you define routes in an Angular Ionic app?](#26-how-do-you-define-routes-in-an-angular-ionic-app)
- [27: How do you move between pages in code?](#27-how-do-you-move-between-pages-in-code)
- [28: What does the back button do in an Ionic app?](#28-what-does-the-back-button-do-in-an-ionic-app)
- [29: How do you add a Capacitor plugin to an Ionic project?](#29-how-do-you-add-a-capacitor-plugin-to-an-ionic-project)
- [30: What does npx cap sync do?](#30-what-does-npx-cap-sync-do)
- [31: How do you add the Android and iOS platforms to a project?](#31-how-do-you-add-the-android-and-ios-platforms-to-a-project)
- [32: What is capacitor.config.ts?](#32-what-is-capacitorconfigts)
- [33: What is the webDir setting?](#33-what-is-the-webdir-setting)
- [34: Which import path do you use for Ionic components in Angular?](#34-which-import-path-do-you-use-for-ionic-components-in-angular)
- [35: How do you change the primary color of an Ionic app?](#35-how-do-you-change-the-primary-color-of-an-ionic-app)
- [36: What are the most common Ionic CSS variables?](#36-what-are-the-most-common-ionic-css-variables)
- [37: How do you add a custom color name to Ionic?](#37-how-do-you-add-a-custom-color-name-to-ionic)
- [38: What does the mode property do?](#38-what-does-the-mode-property-do)
- [39: How do you check which platform the app is running on?](#39-how-do-you-check-which-platform-the-app-is-running-on)
- [40: What is ion-icon and how do you use it?](#40-what-is-ion-icon-and-how-do-you-use-it)
- [41: How do you handle a click on an Ionic button in Angular?](#41-how-do-you-handle-a-click-on-an-ionic-button-in-angular)
- [42: What is ion-searchbar?](#42-what-is-ion-searchbar)
- [43: What is ion-segment used for?](#43-what-is-ion-segment-used-for)
- [44: How do you use ion-select?](#44-how-do-you-use-ion-select)
- [45: What are ion-toggle and ion-checkbox?](#45-what-are-ion-toggle-and-ion-checkbox)
- [46: What is ion-grid used for?](#46-what-is-ion-grid-used-for)
- [47: What is a safe area in Ionic?](#47-what-is-a-safe-area-in-ionic)
- [48: What is ion-skeleton-text used for?](#48-what-is-ion-skeleton-text-used-for)
- [49: How do you run an Ionic app in the browser during development?](#49-how-do-you-run-an-ionic-app-in-the-browser-during-development)
- [50: What is the difference between a PWA and a Capacitor app built with Ionic?](#50-what-is-the-difference-between-a-pwa-and-a-capacitor-app-built-with-ionic)

### Moderate Questions (51-100)

- [51: How does live reload work when you run an app on a device?](#51-how-does-live-reload-work-when-you-run-an-app-on-a-device)
- [52: What is the difference between ionic serve and running on a device?](#52-what-is-the-difference-between-ionic-serve-and-running-on-a-device)
- [53: Why should server.url only be used for development?](#53-why-should-serverurl-only-be-used-for-development)
- [54: How do you take a photo with the Camera plugin?](#54-how-do-you-take-a-photo-with-the-camera-plugin)
- [55: How do you store small values with the Preferences plugin?](#55-how-do-you-store-small-values-with-the-preferences-plugin)
- [56: How do you check if the app is running as a native app?](#56-how-do-you-check-if-the-app-is-running-as-a-native-app)
- [57: How do you configure a Capacitor plugin in capacitor.config.ts?](#57-how-do-you-configure-a-capacitor-plugin-in-capacitorconfigts)
- [58: How does Angular routing work with ion-router-outlet?](#58-how-does-angular-routing-work-with-ion-router-outlet)
- [59: How do you build nested tab routes in Angular?](#59-how-do-you-build-nested-tab-routes-in-angular)
- [60: What is the difference between ion-router-outlet and a plain router-outlet?](#60-what-is-the-difference-between-ion-router-outlet-and-a-plain-router-outlet)
- [61: How do you protect a route in an Ionic app?](#61-how-do-you-protect-a-route-in-an-ionic-app)
- [62: What does ionViewWillEnter do and when should you load data in it?](#62-what-does-ionviewwillenter-do-and-when-should-you-load-data-in-it)
- [63: How is ionViewWillEnter different from ngOnInit?](#63-how-is-ionviewwillenter-different-from-ngoninit)
- [64: What do ionViewDidEnter, ionViewWillLeave and ionViewDidLeave do?](#64-what-do-ionviewdidenter-ionviewwillleave-and-ionviewdidleave-do)
- [65: Why should you clean up subscriptions in ionViewWillLeave?](#65-why-should-you-clean-up-subscriptions-in-ionviewwillleave)
- [66: How do you open a modal and get data back from it?](#66-how-do-you-open-a-modal-and-get-data-back-from-it)
- [67: How do you make a bottom sheet modal with breakpoints?](#67-how-do-you-make-a-bottom-sheet-modal-with-breakpoints)
- [68: How do you use an action sheet?](#68-how-do-you-use-an-action-sheet)
- [69: How do you open a popover from a button click?](#69-how-do-you-open-a-popover-from-a-button-click)
- [70: What should you pass to the injector option of an overlay controller?](#70-what-should-you-pass-to-the-injector-option-of-an-overlay-controller)
- [71: How do you use the React hooks for overlays?](#71-how-do-you-use-the-react-hooks-for-overlays)
- [72: How do you add pull to refresh in Angular and finish it correctly?](#72-how-do-you-add-pull-to-refresh-in-angular-and-finish-it-correctly)
- [73: How do you add infinite scroll to a list?](#73-how-do-you-add-infinite-scroll-to-a-list)
- [74: How do you render a long list without slowing the page down?](#74-how-do-you-render-a-long-list-without-slowing-the-page-down)
- [75: How do you combine a CDK virtual list with pull to refresh or infinite scroll?](#75-how-do-you-combine-a-cdk-virtual-list-with-pull-to-refresh-or-infinite-scroll)
- [76: How do you set up dark mode palettes in an Ionic app?](#76-how-do-you-set-up-dark-mode-palettes-in-an-ionic-app)
- [77: How do you toggle dark mode at runtime?](#77-how-do-you-toggle-dark-mode-at-runtime)
- [78: How do you customize the theme in a clean way?](#78-how-do-you-customize-the-theme-in-a-clean-way)
- [79: Why does a CSS rule sometimes not change an Ionic component?](#79-why-does-a-css-rule-sometimes-not-change-an-ionic-component)
- [80: How do you set up a menu with ion-menu?](#80-how-do-you-set-up-a-menu-with-ion-menu)
- [81: How do you react to the software keyboard on a device?](#81-how-do-you-react-to-the-software-keyboard-on-a-device)
- [82: How do you handle the Android hardware back button?](#82-how-do-you-handle-the-android-hardware-back-button)
- [83: How do you check if the device is online?](#83-how-do-you-check-if-the-device-is-online)
- [84: How do you debug an Ionic app running on a device?](#84-how-do-you-debug-an-ionic-app-running-on-a-device)
- [85: Why might an API call work in the browser but fail on a device?](#85-why-might-an-api-call-work-in-the-browser-but-fail-on-a-device)
- [86: How do you store a login token safely in a Capacitor app?](#86-how-do-you-store-a-login-token-safely-in-a-capacitor-app)
- [87: What is the Ionic Angular HTTP setup for a standalone app?](#87-what-is-the-ionic-angular-http-setup-for-a-standalone-app)
- [88: How do you set up routing in Ionic React?](#88-how-do-you-set-up-routing-in-ionic-react)
- [89: What does setupIonicReact do?](#89-what-does-setupionicreact-do)
- [90: How do you set up routing in Ionic Vue?](#90-how-do-you-set-up-routing-in-ionic-vue)
- [91: How do you read a route parameter in an Angular Ionic page?](#91-how-do-you-read-a-route-parameter-in-an-angular-ionic-page)
- [92: How do you keep state in a tab when the user switches tabs?](#92-how-do-you-keep-state-in-a-tab-when-the-user-switches-tabs)
- [93: How do you show a modal as a card on iOS and a full page on Android?](#93-how-do-you-show-a-modal-as-a-card-on-ios-and-a-full-page-on-android)
- [94: What is the handleBehavior option on ion-modal?](#94-what-is-the-handlebehavior-option-on-ion-modal)
- [95: How do you use ion-datetime in a form?](#95-how-do-you-use-ion-datetime-in-a-form)
- [96: How do you validate an ion-input in a reactive form?](#96-how-do-you-validate-an-ion-input-in-a-reactive-form)
- [97: How do you show a loading spinner while a save request runs?](#97-how-do-you-show-a-loading-spinner-while-a-save-request-runs)
- [98: How do you handle errors from a native plugin call?](#98-how-do-you-handle-errors-from-a-native-plugin-call)
- [99: How do you test a page that uses modalController?](#99-how-do-you-test-a-page-that-uses-modalcontroller)
- [100: How do you use the Ionic CLI to build and sync a Capacitor app?](#100-how-do-you-use-the-ionic-cli-to-build-and-sync-a-capacitor-app)

### Advanced Questions (101-150)

- [101: How do Ionic components work under the hood?](#101-how-do-ionic-components-work-under-the-hood)
- [102: What do the Angular proxy components in @ionic/angular do?](#102-what-do-the-angular-proxy-components-in-ionicangular-do)
- [103: What changes in Ionic 9 when Angular runs zoneless?](#103-what-changes-in-ionic-9-when-angular-runs-zoneless)
- [104: How do you keep Zone.js in an Ionic 9 Angular app?](#104-how-do-you-keep-zonejs-in-an-ionic-9-angular-app)
- [105: Why does the Angular 22 app shell need eager change detection?](#105-why-does-the-angular-22-app-shell-need-eager-change-detection)
- [106: Why do Ionic 9 imports fail after changing moduleResolution?](#106-why-do-ionic-9-imports-fail-after-changing-moduleresolution)
- [107: What route changes are needed when moving an Ionic React app to version 9?](#107-what-route-changes-are-needed-when-moving-an-ionic-react-app-to-version-9)
- [108: Why was the old picker removed in Ionic 9, and what replaces it?](#108-why-was-the-old-picker-removed-in-ionic-9-and-what-replaces-it)
- [109: Why is ion-img deprecated, and what should you use instead?](#109-why-is-ion-img-deprecated-and-what-should-you-use-instead)
- [110: What changed in ion-nav and routing in Ionic 9?](#110-what-changed-in-ion-nav-and-routing-in-ionic-9)
- [111: What does the ion-searchbar and ion-input autocorrect change break?](#111-what-does-the-ion-searchbar-and-ion-input-autocorrect-change-break)
- [112: What is the risk of styling Ionic internals, and how do you avoid it?](#112-what-is-the-risk-of-styling-ionic-internals-and-how-do-you-avoid-it)
- [113: What is the Capacitor plugin architecture?](#113-what-is-the-capacitor-plugin-architecture)
- [114: How do you write a custom Capacitor plugin?](#114-how-do-you-write-a-custom-capacitor-plugin)
- [115: What is the difference between copy, update and sync in Capacitor?](#115-what-is-the-difference-between-copy-update-and-sync-in-capacitor)
- [116: What does the --deployment flag on sync do?](#116-what-does-the---deployment-flag-on-sync-do)
- [117: Which Capacitor hooks let you run code during sync?](#117-which-capacitor-hooks-let-you-run-code-during-sync)
- [118: How does Capacitor's live reload differ from a production build?](#118-how-does-capacitors-live-reload-differ-from-a-production-build)
- [119: How does the page stack affect memory in an Ionic app?](#119-how-does-the-page-stack-affect-memory-in-an-ionic-app)
- [120: How do you make page transitions feel fast on a low-end Android device?](#120-how-do-you-make-page-transitions-feel-fast-on-a-low-end-android-device)
- [121: What are the security risks of a live reload URL in a release build?](#121-what-are-the-security-risks-of-a-live-reload-url-in-a-release-build)
- [122: What is cleartext traffic, and why do you turn it off in production?](#122-what-is-cleartext-traffic-and-why-do-you-turn-it-off-in-production)
- [123: How do you handle deep links in a Capacitor app?](#123-how-do-you-handle-deep-links-in-a-capacitor-app)
- [124: What happened to Ionic Appflow, and what should teams do?](#124-what-happened-to-ionic-appflow-and-what-should-teams-do)
- [125: What is the difference between live updates and store releases?](#125-what-is-the-difference-between-live-updates-and-store-releases)
- [126: How does the theming model work with CSS variables and palettes?](#126-how-does-the-theming-model-work-with-css-variables-and-palettes)
- [127: How would you support light, dark and a brand theme in one app?](#127-how-would-you-support-light-dark-and-a-brand-theme-in-one-app)
- [128: How does the mode setting affect a shared codebase?](#128-how-does-the-mode-setting-affect-a-shared-codebase)
- [129: How does the overlay system decide where to put a modal?](#129-how-does-the-overlay-system-decide-where-to-put-a-modal)
- [130: How do you pass typed data into an overlay from Angular?](#130-how-do-you-pass-typed-data-into-an-overlay-from-angular)
- [131: What is a good pattern for a page that needs fresh data every time it is shown?](#131-what-is-a-good-pattern-for-a-page-that-needs-fresh-data-every-time-it-is-shown)
- [132: How do you handle a page that must not re-run setup when it returns?](#132-how-do-you-handle-a-page-that-must-not-re-run-setup-when-it-returns)
- [133: How do you preserve scroll position when the user returns to a list?](#133-how-do-you-preserve-scroll-position-when-the-user-returns-to-a-list)
- [134: What is the difference between a PWA setup and a Capacitor setup for the same Ionic app?](#134-what-is-the-difference-between-a-pwa-setup-and-a-capacitor-setup-for-the-same-ionic-app)
- [135: How do you design a service layer that works on the web and on a device?](#135-how-do-you-design-a-service-layer-that-works-on-the-web-and-on-a-device)
- [136: How do you choose between Capacitor plugins and a community plugin?](#136-how-do-you-choose-between-capacitor-plugins-and-a-community-plugin)
- [137: How do you upgrade from Ionic 8 to Ionic 9 in a real project?](#137-how-do-you-upgrade-from-ionic-8-to-ionic-9-in-a-real-project)
- [138: What version requirements come with Ionic 9 for Angular apps?](#138-what-version-requirements-come-with-ionic-9-for-angular-apps)
- [139: What is the current Capacitor version line, and what does the support policy mean for an upgrade?](#139-what-is-the-current-capacitor-version-line-and-what-does-the-support-policy-mean-for-an-upgrade)
- [140: How do you keep the native projects in source control?](#140-how-do-you-keep-the-native-projects-in-source-control)
- [141: How do you structure a release pipeline for an Ionic app?](#141-how-do-you-structure-a-release-pipeline-for-an-ionic-app)
- [142: Why might two team members get different iOS builds from the same repo?](#142-why-might-two-team-members-get-different-ios-builds-from-the-same-repo)
- [143: How do you use a scenario-based approach to debug a blank screen on a device?](#143-how-do-you-use-a-scenario-based-approach-to-debug-a-blank-screen-on-a-device)
- [144: How would you structure routes for an app with a login flow and tabs?](#144-how-would-you-structure-routes-for-an-app-with-a-login-flow-and-tabs)
- [145: How do you handle a slow API in a list that uses pull to refresh and infinite scroll together?](#145-how-do-you-handle-a-slow-api-in-a-list-that-uses-pull-to-refresh-and-infinite-scroll-together)
- [146: What are the trade-offs of using the CDK virtual scroll in an Ionic list?](#146-what-are-the-trade-offs-of-using-the-cdk-virtual-scroll-in-an-ionic-list)
- [147: How do you test an Ionic app end to end?](#147-how-do-you-test-an-ionic-app-end-to-end)
- [148: How does an Ionic app handle the Android back button when a modal is open?](#148-how-does-an-ionic-app-handle-the-android-back-button-when-a-modal-is-open)
- [149: What is the performance cost of shadow DOM and CSS variables in Ionic?](#149-what-is-the-performance-cost-of-shadow-dom-and-css-variables-in-ionic)
- [150: How would you design an offline-first Ionic app with Capacitor?](#150-how-would-you-design-an-offline-first-ionic-app-with-capacitor)

---

# Easy Questions (1-50)

## 1: What is Ionic?

Ionic is an open source UI toolkit for building mobile and desktop style apps with web technologies. You write the app in HTML, CSS and JavaScript or TypeScript, and you get a set of ready-made components like buttons, lists, tabs and modals. The same code runs in a browser, as a PWA, or inside a native shell built with Capacitor.

## 2: What are the main parts of the Ionic ecosystem?

Ionic has a few pieces that people often mix up. Ionic Framework is the UI library (`ion-*` components). The Ionic CLI creates, serves and builds projects. Capacitor is the native runtime that wraps your web app and gives access to device APIs. Appflow was the hosted service for native builds and live updates, and it is covered in the advanced questions.

## 3: What is Capacitor and how does it relate to Ionic?

Capacitor is a cross-platform native runtime made by the Ionic team. It loads your built web app into a native WebView on iOS and Android, and it lets you call native features through plugins such as Camera or Preferences. Ionic Framework handles the UI, and Capacitor handles the native shell. Most new Ionic projects use Capacitor for native builds.

## 4: What is Cordova and how does it compare to Capacitor?

Apache Cordova is the older native bridge that Ionic used before Capacitor existed. It is a legacy option now. Capacitor plugins are the recommended way to reach native APIs in new projects. You will still meet Cordova plugins in older codebases, so it helps to know that both systems solve the same problem.

## 5: Which front-end frameworks can you use with Ionic?

Ionic Framework has official bindings for Angular (`@ionic/angular`), React (`@ionic/react`) and Vue (`@ionic/vue`). The core `ion-*` components are web components, so they can also be used with plain JavaScript or other frameworks, but the official bindings give you router integration, typed events and overlay helpers.

## 6: Which version of Ionic should a new project use?

A new project should use Ionic Framework 9, which is the current major line. Ionic 9 supports Angular 18 through 22, React 18 and later, and Vue 3.5 and later. It also makes zoneless change detection the default for Angular 21 and later. Older Ionic 8 projects can keep working, but Ionic 9 is where new features and fixes land.

## 7: How do you install the Ionic CLI and create a new app?

Install the CLI globally with npm, then run `ionic start` with a name, a starter template and a framework type. The `blank` template is the smallest starting point.

```bash
npm install -g @ionic/cli
ionic start my-app blank --type=angular
cd my-app
ionic serve
```

Use `--type=react` for a React app.

## 8: What are the main files in a new Ionic project?

A new Angular Ionic project has an `src` folder with the app code, a global stylesheet for theme variables, and an `ionic.config.json` file that tells the CLI which project type you are using. The `capacitor.config.ts` file in the root holds the native app settings. The `src/app` folder usually contains the routes and the root component.

## 9: What is an Ionic component?

Ionic components are custom elements with a tag name that starts with `ion-`, such as `ion-button`, `ion-list` or `ion-modal`. They are built with Stencil, and they work in any framework that can use web components. Each component handles its own styling for iOS and Material Design, so you usually write the markup and let Ionic handle the look.

## 10: Why does every Ionic app need an ion-app element?

`ion-app` is the root wrapper for the whole app. It sets up the layout, the safe area handling and the overlay host that modals, alerts and toasts are attached to. In Angular, you put it in the root component template. In React, `IonApp` wraps everything, and the router goes inside it.

```html
<ion-app>
  <ion-router-outlet></ion-router-outlet>
</ion-app>
```

## 11: What does ion-content do?

`ion-content` is the scrollable area of a page. It handles the scrolling, the padding for the header and footer, and the native-feeling scroll behavior on each platform. Most page content goes inside it, and it sits between `ion-header` and `ion-footer`.

## 12: What are ion-header, ion-toolbar and ion-title used for?

These three components build the top bar of a page. `ion-header` is the container, `ion-toolbar` is a row inside it, and `ion-title` shows the text. You can add `ion-buttons` inside a toolbar for back buttons and actions.

```html
<ion-header>
  <ion-toolbar>
    <ion-buttons slot="start">
      <ion-back-button defaultHref="/home"></ion-back-button>
    </ion-buttons>
    <ion-title>Settings</ion-title>
  </ion-toolbar>
</ion-header>
```

## 13: What are the fill, size and color options on ion-button?

`ion-button` supports a few visual props. `fill` can be `solid`, `outline` or `clear`. `size` can be `small`, `default` or `large`. `color` takes a theme color name like `primary`, `success` or `danger`. The `expand` prop can be `block` or `full` to stretch the button across the width.

```html
<ion-button fill="outline" color="primary" expand="block">Save</ion-button>
```

## 14: How do you show a list of items in Ionic?

Use `ion-list` as the container and `ion-item` for each row. Put the text inside the item, and use slots like `slot="start"` or `slot="end"` for icons and extra info. In Angular, loop with `@for` from the built-in control flow.

```html
<ion-list>
  @for (task of tasks; track task.id) {
  <ion-item>
    <ion-label>{{ task.title }}</ion-label>
  </ion-item>
  }
</ion-list>
```

## 15: What is ion-label and why is it used inside ion-item?

`ion-label` is the text part of an `ion-item`. It handles the typography and text wrapping for the row. Using `ion-label` also lets Ionic set the right alignment and sizing, and it links the text to form controls inside the item.

## 16: How do you collect text input in an Ionic form?

Use `ion-input` inside an `ion-item`. Set a `label` and a `labelPlacement` value such as `floating` or `stacked`. In Angular, you can bind it with `ngModel` or a reactive form control, because the Ionic Angular package wires up the value accessor for you.

```html
<ion-item>
  <ion-input
    label="Email"
    labelPlacement="floating"
    type="email"
    formControlName="email"
  ></ion-input>
</ion-item>
```

## 17: What is ion-tabs used for?

`ion-tabs` builds a tabbed layout with a bottom bar, made of `ion-tab-bar` and `ion-tab-button` elements. Each tab usually has its own route, and each tab keeps its own navigation stack. Switching tabs does not reset the page you were on inside another tab.

## 18: What is ion-menu and how do you open it?

`ion-menu` is a side drawer. It needs a `contentId` that points to the main content element, and it can be opened with `menuController`. The menu takes care of the overlay and the gesture to swipe it open on most devices.

```ts
import { inject } from "@angular/core";
import { MenuController } from "@ionic/angular";

export class HomePage {
  private menu = inject(MenuController);

  openMenu() {
    this.menu.open("main-menu");
  }
}
```

## 19: What is a modal in Ionic?

A modal is an overlay that shows content on top of the current page. You can create one with `modalController` in code, or use the `ion-modal` element in a template. A modal can be a full page, a card or a bottom sheet with breakpoints.

## 20: What is a toast in Ionic?

A toast is a short message that appears for a few seconds, usually at the bottom of the screen. You create one with `toastController`, pass a message and duration, then call `present()`.

```ts
import { ToastController } from "@ionic/angular";

const toast = await this.toastController.create({
  message: "Saved",
  duration: 2000,
  position: "bottom",
});
await toast.present();
```

## 21: How do you show an alert with buttons?

Use `alertController` for alerts that need a title, a message and buttons. Each button can have a `role` such as `cancel`, and you can read the chosen role when the alert closes.

```ts
const alert = await this.alertController.create({
  header: "Delete item",
  message: "This cannot be undone.",
  buttons: ["Cancel", { text: "Delete", role: "destructive" }],
});
await alert.present();
const { role } = await alert.onDidDismiss();
```

## 22: What is a loading overlay and how do you show one?

A loading overlay is a spinner that blocks the screen while a task runs, such as a save request. Create it with `loadingController`, present it, and dismiss it when the task finishes. Always dismiss it in a `finally` block so a failed request does not leave the spinner on screen.

## 23: What is pull to refresh and how do you add it?

Pull to refresh lets the user drag the top of a list to reload the data. Add an `ion-refresher` inside `ion-content`, listen to the `ionRefresh` event, and call `complete()` on the event target when the data is ready.

```html
<ion-refresher slot="fixed" (ionRefresh)="reload($event)">
  <ion-refresher-content></ion-refresher-content>
</ion-refresher>
```

## 24: What is infinite scroll in Ionic?

`ion-infinite-scroll` loads more items when the user scrolls near the bottom of the list. It fires the `ionInfinite` event. Your handler adds the next batch of data and calls `complete()` on the event target. Set `disabled` when there are no more items.

## 25: What is ion-router-outlet?

`ion-router-outlet` is the place where Ionic renders the current page. It works like Angular's `router-outlet`, but it also keeps a stack of pages, so back navigation and page transitions behave like a native app. The root template of an Angular Ionic app usually contains one.

## 26: How do you define routes in an Angular Ionic app?

Routes use the normal Angular router. For lazy loading, use `loadComponent` with a dynamic import of the page component. Since Ionic 9 can use standalone components, each page is usually a standalone class with its own imports.

```ts
import { Routes } from "@angular/router";

export const routes: Routes = [
  {
    path: "home",
    loadComponent: () => import("./home/home.page").then((m) => m.HomePage),
  },
  {
    path: "settings",
    loadComponent: () =>
      import("./settings/settings.page").then((m) => m.SettingsPage),
  },
  { path: "", redirectTo: "home", pathMatch: "full" },
];
```

## 27: How do you move between pages in code?

In Angular you can use the `Router` service or Ionic's `NavController`. `NavController` has methods like `navigateForward`, `navigateBack` and `navigateRoot`, and it sets the right page transition for each one. Use `navigateForward` when you push a new page, `navigateBack` to go back, and `navigateRoot` to reset the stack, such as after logout.

```ts
import { inject } from "@angular/core";
import { NavController } from "@ionic/angular";

const nav = inject(NavController);
nav.navigateForward("/settings");
nav.navigateRoot("/login");
```

## 28: What does the back button do in an Ionic app?

`ion-back-button` goes back to the previous page in the stack, and it shows the right label and icon for the platform. If there is no previous page, you can set `defaultHref` so the button still has a target. On Android, the hardware back button is also handled by Ionic and goes back in the stack.

## 29: How do you add a Capacitor plugin to an Ionic project?

Install the plugin package from npm, then run `npx cap sync` so the native projects pick up the native code. Plugins are ES modules, so you import the object you need and call its methods.

```bash
npm install @capacitor/camera
npx cap sync
```

## 30: What does npx cap sync do?

`npx cap sync` runs `copy` and then `update`. `copy` puts the built web assets from `webDir` into the native projects. `update` refreshes the native dependencies, such as the plugin code for Android and the CocoaPods install on iOS. Run it after you install a plugin, change the native config, or do a new web build.

## 31: How do you add the Android and iOS platforms to a project?

Use `npx cap add android` and `npx cap add ios`. Each command creates a native project folder, `android` or `ios`, in the root of your app. Build the web app first, then add the platform, so the native project has the web assets when it opens.

```bash
ionic build
npx cap add android
npx cap add ios
```

## 32: What is capacitor.config.ts?

`capacitor.config.ts` is the config file for the Capacitor app. It sets the `appId` (the bundle or application ID), the `appName` shown to users, and the `webDir` where the built web app lives. It also holds the `server` and `plugins` settings.

```ts
import type { CapacitorConfig } from "@capacitor/cli";

const config: CapacitorConfig = {
  appId: "com.example.tasks",
  appName: "Tasks",
  webDir: "www",
};

export default config;
```

## 33: What is the webDir setting?

`webDir` tells Capacitor which folder holds the built web app. It must contain an `index.html` file at its root. The value has to match the output folder of your build. For Angular Ionic apps, the Ionic CLI sets this up when you add Capacitor, so you usually only check it after a framework upgrade.

## 34: Which import path do you use for Ionic components in Angular?

In Ionic 9, standalone Ionic components are imported from `@ionic/angular`. Older Ionic 8 apps used `@ionic/angular/standalone` for standalone components. The migration guide for Ionic 9 says to move standalone imports to the `@ionic/angular` path and to use `@ionic/angular/lazy` for lazy-loaded imports.

```ts
import { Component } from "@angular/core";
import { IonContent, IonHeader, IonTitle, IonToolbar } from "@ionic/angular";

@Component({
  selector: "app-home",
  imports: [IonHeader, IonToolbar, IonTitle, IonContent],
  template: `
    <ion-header
      ><ion-toolbar><ion-title>Home</ion-title></ion-toolbar></ion-header
    >
    <ion-content></ion-content>
  `,
})
export class HomePage {}
```

## 35: How do you change the primary color of an Ionic app?

Ionic reads its colors from CSS variables. Override the `--ion-color-primary` variable on `:root` in your global stylesheet, and set the contrast color next to it. The variables are used by every component that has `color="primary"`.

```css
:root {
  --ion-color-primary: #3880ff;
  --ion-color-primary-rgb: 56, 128, 255;
  --ion-color-primary-contrast: #ffffff;
  --ion-color-primary-contrast-rgb: 255, 255, 255;
  --ion-color-primary-shade: #3171e0;
  --ion-color-primary-tint: #4c8dff;
}
```

## 36: What are the most common Ionic CSS variables?

Ionic exposes variables for the color palette, such as `--ion-color-primary` and `--ion-color-success`, and for the page look, such as `--ion-background-color` and `--ion-text-color`. Component-level variables, like `--ion-item-background`, let you change one part of a component. Set them on `:root` for the whole app, or on a more specific selector for one platform or one component.

## 37: How do you add a custom color name to Ionic?

Define a class that sets `--ion-color-base` and the contrast variables. Then Ionic components can use the class name as their `color` value. Ionic docs use this pattern for custom brand colors.

```css
.ion-color-brand {
  --ion-color-base: #7b2cbf;
  --ion-color-base-rgb: 123, 44, 191;
  --ion-color-contrast: #ffffff;
  --ion-color-contrast-rgb: 255, 255, 255;
  --ion-color-shade: #6c2aa9;
  --ion-color-tint: #8945c7;
}
```

```html
<ion-button color="brand">Upgrade</ion-button>
```

## 38: What does the mode property do?

`mode` decides which platform look a component uses, either `ios` or `md` (Material Design). Ionic picks the mode from the device by default. You can force it for the whole app in the Ionic config, or set it on one element, though a global setting is more common.

## 39: How do you check which platform the app is running on?

Inject the `Platform` service from `@ionic/angular` and call `is('ios')`, `is('android')` or `is('mobile')`. It is useful for small layout differences. Keep most of the UI logic the same across platforms, and use platform checks only where the look or behavior really needs to differ.

## 40: What is ion-icon and how do you use it?

`ion-icon` shows an icon from the Ionicons library. Set the `name` attribute to an icon name, or bind a registered icon. Icons can sit in a slot such as `slot="start"` inside a button or an item.

```html
<ion-button>
  <ion-icon slot="start" name="home-outline"></ion-icon>
  Home
</ion-button>
```

## 41: How do you handle a click on an Ionic button in Angular?

Use the normal Angular `(click)` binding. Ionic buttons are real elements, so events work the same way as in any Angular template. Ionic also fires its own events on some components, such as `ionChange` on `ion-select`, and you bind those with the `(ionChange)` syntax.

```html
<ion-button (click)="save()">Save</ion-button>
```

## 42: What is ion-searchbar?

`ion-searchbar` is a search input styled for each platform. It fires `ionInput` as the user types, and `ionClear` when the clear button is pressed. Combine it with a debounce on your data source to avoid firing a request on every key press.

```html
<ion-searchbar
  (ionInput)="onSearch($event)"
  placeholder="Search tasks"
></ion-searchbar>
```

## 43: What is ion-segment used for?

`ion-segment` shows a row of options where one is active at a time, like a small tab switcher inside a page. It has `ion-segment-button` children and emits an `ionChange` event with the selected `value`. It is a good fit for filters such as All, Open and Done.

## 44: How do you use ion-select?

`ion-select` opens a list of choices as an overlay, and each choice is an `ion-select-option`. Bind the selected value with `value` or a form control, and listen to `ionChange` for changes. In Ionic 9, `ionChange` only fires when the value actually changes.

```html
<ion-select label="Priority" labelPlacement="floating" [(ngModel)]="priority">
  <ion-select-option value="low">Low</ion-select-option>
  <ion-select-option value="high">High</ion-select-option>
</ion-select>
```

## 45: What are ion-toggle and ion-checkbox?

Both are form controls that hold a true or false value. `ion-toggle` looks like a switch and is used for settings. `ion-checkbox` is a box you tick, and it is used for lists of choices or agreements. Both work with `ngModel` and reactive forms.

## 46: What is ion-grid used for?

`ion-grid` is a layout system with rows and columns. You put `ion-row` elements in the grid, and `ion-col` elements in the rows. Columns share the width of the row, and you set widths with the `size` attribute, plus breakpoint attributes like `size-md`.

```html
<ion-grid>
  <ion-row>
    <ion-col size="12" size-md="6">Left</ion-col>
    <ion-col size="12" size-md="6">Right</ion-col>
  </ion-row>
</ion-grid>
```

## 47: What is a safe area in Ionic?

A safe area is the part of the screen that is not covered by the notch, the status bar or the home indicator. Ionic sets CSS variables such as `--ion-safe-area-top` and `--ion-safe-area-bottom` from the device values. Use these variables when you place your own fixed elements at the top or bottom of the screen.

```css
.bottom-bar {
  padding-bottom: var(--ion-safe-area-bottom, 0px);
}
```

## 48: What is ion-skeleton-text used for?

`ion-skeleton-text` shows a gray placeholder while content loads. It keeps the layout stable so the page does not jump when the data arrives. Use it inside an `ion-item` or a card while your request is pending.

```html
<ion-item>
  <ion-skeleton-text [animated]="true" style="width: 60%"></ion-skeleton-text>
</ion-item>
```

## 49: How do you run an Ionic app in the browser during development?

Run `ionic serve` from the project folder. The CLI starts a dev server, builds the app, and opens it in your browser with live reload. It is the fastest way to work on the UI, but it does not run native plugins, so native features need a device or emulator.

```bash
ionic serve
```

## 50: What is the difference between a PWA and a Capacitor app built with Ionic?

Both use the same Ionic UI and web code. A PWA runs in the browser and can be installed, but it has limited native access and depends on the browser. A Capacitor app is packaged as a real iOS or Android app, can be sent to the app stores, and can use native plugins like Camera or Push. Your app can ship as both, with the same code and small platform checks.

# Moderate Questions (51-100)

## 51: How does live reload work when you run an app on a device?

The CLI starts a dev server on your machine, and the native app loads the web code from that server instead of from the bundled files. When you save a file, the app reloads. Use `ionic capacitor run android -l --external` for Android. The `-l` flag turns on live reload, and `--external` makes the dev server reachable from other devices on your network.

```bash
ionic capacitor run android -l --external
ionic capacitor run ios -l --external
```

## 52: What is the difference between ionic serve and running on a device?

`ionic serve` runs the app in a desktop browser, which is fast and good for layout work. It does not run the native shell, so Capacitor plugins that need a device will fail or be unavailable. Running on a device or emulator tests the real WebView, the safe areas, the keyboard, the back button and the native plugins. Test on both before a release.

## 53: Why should server.url only be used for development?

`server.url` tells Capacitor to load the app from a URL instead of the bundled `webDir` files. It is what live reload uses. If it stays in the config for a release build, the app loads code from that address at runtime, which means it can break offline and can run code you did not ship in the store build. Capacitor's own docs say it is not meant for production, and `cleartext: true` should also stay out of production builds.

## 54: How do you take a photo with the Camera plugin?

Import `Camera` and the enums from `@capacitor/camera`, then call `Camera.getPhoto`. Pick `resultType` to get a file URI or base64 data, and `source` to let the user choose between the camera and the gallery. The call needs the right permission strings in the native project, and the user can deny it.

```ts
import { Camera, CameraResultType, CameraSource } from "@capacitor/camera";

async function takePhoto() {
  const photo = await Camera.getPhoto({
    quality: 90,
    allowEditing: false,
    resultType: CameraResultType.Uri,
    source: CameraSource.Prompt,
  });
  return photo.webPath;
}
```

## 55: How do you store small values with the Preferences plugin?

`@capacitor/preferences` is a key-value store on the device. Use `Preferences.set` and `Preferences.get`, and both are async. It is good for settings, like a theme choice, or a flag that the onboarding screen was shown. It is not encrypted, so do not put secrets such as access tokens in it.

```ts
import { Preferences } from "@capacitor/preferences";

await Preferences.set({ key: "theme", value: "dark" });
const { value } = await Preferences.get({ key: "theme" });
```

## 56: How do you check if the app is running as a native app?

Call `Capacitor.isNativePlatform()` from `@capacitor/core`. It returns `true` on iOS and Android and `false` in a browser. Use it to skip plugin calls that do not work on the web, or to show a web-only fallback. Ionic 9 native platform detection needs Capacitor 7 or later, since older versions report `web`.

## 57: How do you configure a Capacitor plugin in capacitor.config.ts?

Add a key under `plugins` with the plugin name, and put its options inside. Capacitor reads the values at startup. Use the name the plugin documents, and check that the setting exists in its docs for your version.

```ts
const config: CapacitorConfig = {
  appId: "com.example.tasks",
  appName: "Tasks",
  webDir: "www",
  plugins: {
    SystemBars: {
      hidden: false,
    },
  },
};
```

## 58: How does Angular routing work with ion-router-outlet?

`ion-router-outlet` is used in place of `router-outlet` in the root template. It renders the matched page, and it keeps pages in a stack so back navigation shows the old page again. Routes are standard Angular routes, and the transitions between pages come from Ionic.

```html
<ion-app>
  <ion-router-outlet></ion-router-outlet>
</ion-app>
```

## 59: How do you build nested tab routes in Angular?

Make the tabs page a route with child routes, then put an `ion-router-outlet` inside the tabs page. Each child route is one tab, and the tab bar uses `routerLink` to move between them.

```ts
export const routes: Routes = [
  {
    path: "tabs",
    loadComponent: () => import("./tabs/tabs.page").then((m) => m.TabsPage),
    children: [
      {
        path: "home",
        loadComponent: () => import("./home/home.page").then((m) => m.HomePage),
      },
      {
        path: "profile",
        loadComponent: () =>
          import("./profile/profile.page").then((m) => m.ProfilePage),
      },
      { path: "", redirectTo: "home", pathMatch: "full" },
    ],
  },
];
```

## 60: What is the difference between ion-router-outlet and a plain router-outlet?

A plain `router-outlet` only swaps the component. `ion-router-outlet` also keeps a page stack, runs the platform transitions, and keeps each tab's pages alive. Use `ion-router-outlet` for any app with page navigation or tabs, so you get native back behavior.

## 61: How do you protect a route in an Ionic app?

Use a functional guard from Angular, such as `CanActivateFn`, and attach it with `canActivate` on the route. The guard returns `true`, a `UrlTree` to redirect, or an observable or promise of either. Ionic does not add its own guard system, so the Angular router features work as normal.

```ts
import { inject } from "@angular/core";
import { CanActivateFn, Router } from "@angular/router";
import { AuthService } from "./auth.service";

export const authGuard: CanActivateFn = () => {
  const auth = inject(AuthService);
  const router = inject(Router);
  return auth.isLoggedIn() || router.createUrlTree(["/login"]);
};
```

## 62: What does ionViewWillEnter do and when should you load data in it?

`ionViewWillEnter` is an Ionic lifecycle event. It fires every time the routed page is about to animate into view, including when the user comes back to it from another page. It runs after `ngOnInit` on the first visit, and it runs again on every return visit. It is the usual place to refresh data that might have changed while the page was hidden.

## 63: How is ionViewWillEnter different from ngOnInit?

`ngOnInit` runs once, when Angular creates the page component. Ionic keeps the page in the stack after navigation, so `ngOnInit` does not run again when the user comes back. `ionViewWillEnter` fires on each visit. Use `ngOnInit` for setup that only needs to happen once, and use the Ionic enter event for data that must stay fresh.

## 64: What do ionViewDidEnter, ionViewWillLeave and ionViewDidLeave do?

`ionViewDidEnter` fires after the enter transition finishes, so it is a good place for work that could make the animation stutter, such as starting a heavy render. `ionViewWillLeave` fires before the page starts to leave, and it is a good place to pause timers or save drafts. `ionViewDidLeave` fires after the page has fully left the screen.

## 65: Why should you clean up subscriptions in ionViewWillLeave?

An Ionic page can stay mounted in the stack after the user navigates away, so `ngOnDestroy` may not run when you expect. If a page keeps a polling timer or a socket open, it keeps using resources in the background. Stop those in `ionViewWillLeave`, and start them again in `ionViewWillEnter`.

## 66: How do you open a modal and get data back from it?

Create the modal with `modalController`, pass the component and any `componentProps`, and call `present()`. Inside the modal, close it with `modalController.dismiss(data, role)`. The caller reads the result from `onDidDismiss()`.

```ts
const modal = await this.modalController.create({
  component: EditTaskModal,
  componentProps: { task: this.task },
});
await modal.present();

const { data, role } = await modal.onDidDismiss();
if (role === "confirm") {
  this.task = data;
}
```

## 67: How do you make a bottom sheet modal with breakpoints?

Set `breakpoints` to a list of heights from 0 to 1, and set `initialBreakpoint` to the one the sheet opens at. The user can drag the sheet between those heights. This is useful for filters, quick forms and map details.

```ts
const sheet = await this.modalController.create({
  component: FilterSheet,
  breakpoints: [0, 0.5, 1],
  initialBreakpoint: 0.5,
});
await sheet.present();
```

## 68: How do you use an action sheet?

Use `actionSheetController.create` with a `header` and a list of `buttons`. Each button can have a `text`, a `role` such as `destructive` or `cancel`, and a `handler`. Present it and wait for the result. Action sheets are good for a short list of choices such as share, edit or delete.

## 69: How do you open a popover from a button click?

Use `popoverController.create` and pass the click event as `event`. Ionic positions the popover next to the element that fired the event. Present it, then read the result with `onDidDismiss()` if you need a value back.

```ts
const pop = await this.popoverController.create({
  component: MoreMenu,
  event: ev,
  translucent: true,
});
await pop.present();
```

## 70: What should you pass to the injector option of an overlay controller?

When an overlay component uses services that come from a route or from a component, pass `injector: this.injector` to `create()`. Without it, the overlay runs in the root injector and cannot reach providers that belong to the page. This matters most for components that depend on page-scoped services.

## 71: How do you use the React hooks for overlays?

In `@ionic/react`, `useIonModal`, `useIonPopover`, `useIonAlert`, `useIonToast` and `useIonLoading` are hooks that return the open and close functions. They fit React's rendering model, so the overlay state lives in your component. Ionic 9 types `componentProps` against the component, so a wrong prop shows as a compile error.

```tsx
import { useIonToast } from "@ionic/react";

export function SaveButton() {
  const [present] = useIonToast();
  return (
    <button onClick={() => present({ message: "Saved", duration: 2000 })}>
      Save
    </button>
  );
}
```

## 72: How do you add pull to refresh in Angular and finish it correctly?

Bind `(ionRefresh)` on `ion-refresher`, load the data, and then call `complete()` on the event target in a `finally` block. If you skip `complete()`, the spinner keeps spinning. The refresher event gives you the element as `event.target`.

```ts
async reload(event: RefresherCustomEvent) {
  try {
    await this.loadTasks();
  } finally {
    event.target.complete();
  }
}
```

`RefresherCustomEvent` is exported from `@ionic/angular`.

## 73: How do you add infinite scroll to a list?

Bind `(ionInfinite)` on `ion-infinite-scroll`, load the next page, and call `complete()` on the event target. Bind `[disabled]` to a flag, so the event stops firing once the last page is loaded.

```html
<ion-infinite-scroll (ionInfinite)="loadMore($event)" [disabled]="done">
  <ion-infinite-scroll-content></ion-infinite-scroll-content>
</ion-infinite-scroll>
```

## 74: How do you render a long list without slowing the page down?

`ion-virtual-scroll` was removed in Ionic 7, so do not use it in new code. Use the Angular CDK virtual scroller from `@angular/cdk/scrolling` instead. It renders only the rows on screen, and the items need a fixed size. Wrap the list in a `cdk-virtual-scroll-viewport` and use `*cdkVirtualFor`.

```html
<ion-content>
  <cdk-virtual-scroll-viewport
    class="ion-content-scroll-host"
    [itemSize]="56"
    style="height: 100%"
  >
    <ion-item *cdkVirtualFor="let task of tasks">{{ task.title }}</ion-item>
  </cdk-virtual-scroll-viewport>
</ion-content>
```

## 75: How do you combine a CDK virtual list with pull to refresh or infinite scroll?

The CDK viewport and Ionic's scroll features both want to own the scroll area. Add the `ion-content-scroll-host` class to the viewport, and set `[scrollY]="false"` on `ion-content` so the outer content does not scroll. Then the refresher and infinite scroll attach to the right host. Test each feature on a device, since the scroll behavior can differ by platform.

## 76: How do you set up dark mode palettes in an Ionic app?

Import one of the palette files in your global stylesheet. `dark.system.css` follows the device setting. `dark.class.css` only turns on when an element has the `ion-palette-dark` class. `dark.always.css` forces dark mode all the time. Use one of them, not two, or the styles will fight each other.

```css
/* src/global.css */
@import "@ionic/angular/css/palettes/dark.system.css";
```

For React, the same file lives under `@ionic/react/css/palettes/`.

## 77: How do you toggle dark mode at runtime?

Use the class-based palette, then add or remove `ion-palette-dark` on the `html` element. The class must be on `html` for the palette to apply. Save the user's choice with `Preferences` or `localStorage` so it survives a restart.

```ts
export function setDarkMode(isDark: boolean) {
  document.documentElement.classList.toggle("ion-palette-dark", isDark);
}
```

## 78: How do you customize the theme in a clean way?

Keep all theme values in one stylesheet, such as `src/theme/variables.css`, and import it from the global styles. Set the palette colors on `:root`, then use platform selectors such as `:root.ios` or `:root.md` for values that should differ by platform. This keeps the theme in one place, and it is easy to add a second theme later.

```css
:root {
  --ion-background-color: #f7f7fb;
}

:root.ios {
  --ion-item-background: #ffffff;
}

:root.md {
  --ion-item-background: #fafafa;
}
```

## 79: Why does a CSS rule sometimes not change an Ionic component?

Ionic sets its component styles with CSS variables and its own selectors, and some of those rules have more specificity than a plain class. If your rule loses, make it more specific, for example by scoping it to `:root.ios` or to the component's own class. For a component-level value, check the list of CSS custom properties in its docs first, because overriding a variable is cleaner than overriding a selector.

## 80: How do you set up a menu with ion-menu?

Put an `ion-menu` next to your main content and give it a `contentId`, plus a `menuId` if you have more than one menu. Give the main `ion-content` the same id. Then open or close the menu with `menuController`, or let the user swipe it open.

```html
<ion-menu contentId="main-content" menuId="main-menu">
  <ion-content>
    <ion-list>
      <ion-item routerLink="/home">Home</ion-item>
    </ion-list>
  </ion-content>
</ion-menu>

<ion-router-outlet id="main-content"></ion-router-outlet>
```

## 81: How do you react to the software keyboard on a device?

Use the Keyboard plugin from `@capacitor/keyboard`. It emits `keyboardWillShow` and `keyboardWillHide` events with the keyboard height, so you can move a bottom button above the keyboard. Ionic also handles the scroll for inputs, so start with the built-in behavior before adding custom code.

```ts
import { Keyboard } from "@capacitor/keyboard";

Keyboard.addListener("keyboardWillShow", (info) => {
  console.log("Keyboard height", info.keyboardHeight);
});
```

## 82: How do you handle the Android hardware back button?

Ionic already handles the back button for its router stack. For custom behavior, such as closing a modal first, use `Platform.backButton.subscribeWithPriority` with a priority number. Higher priority handlers run first. Return early when you handled the press, so the default back action does not also run.

```ts
import { Platform } from "@ionic/angular";

this.platform.backButton.subscribeWithPriority(10, () => {
  if (this.isModalOpen) {
    this.closeModal();
  }
});
```

## 83: How do you check if the device is online?

Use the Network plugin from `@capacitor/network`. Call `Network.getStatus()` for the current state, and listen to `networkStatusChange` for changes. The browser's `navigator.onLine` also works in the web layer, but the plugin gives more reliable results on a device.

```ts
import { Network } from "@capacitor/network";

const status = await Network.getStatus();
console.log(status.connected);
```

## 84: How do you debug an Ionic app running on a device?

For Android, open `chrome://inspect` in desktop Chrome, then pick your device's WebView. For iOS, enable Web Inspector in the Safari settings on the device, then open the Develop menu on your Mac and pick the device. Both give you the console, network calls and DOM, so you can debug the real WebView.

## 85: Why might an API call work in the browser but fail on a device?

The device runs the app from a different origin, such as `capacitor://localhost` on iOS or `https://localhost` on Android, so the server may block the request with CORS. Plain `http` URLs are blocked on Android and iOS by default, which breaks calls to a local dev API. The release build also does not have `server.url`, so a relative URL may point nowhere. Check the browser console on a device to find the exact error.

## 86: How do you store a login token safely in a Capacitor app?

Do not use `Preferences` for secrets, because it is plain storage on the device. Use a secure storage plugin that wraps the iOS Keychain and the Android Keystore. Keep the token short-lived, refresh it with a server call, and clear it on logout. Also avoid writing tokens to logs.

## 87: What is the Ionic Angular HTTP setup for a standalone app?

Provide `HttpClient` in `app.config.ts` with `provideHttpClient`, then inject it into a service. This is the standard Angular setup, and it works the same in an Ionic app. Add interceptors with `withInterceptors` to attach auth headers in one place.

```ts
import { ApplicationConfig } from "@angular/core";
import { provideHttpClient, withInterceptors } from "@angular/common/http";
import { authInterceptor } from "./auth.interceptor";

export const appConfig: ApplicationConfig = {
  providers: [provideHttpClient(withInterceptors([authInterceptor]))],
};
```

## 88: How do you set up routing in Ionic React?

Wrap the app in `IonReactRouter` inside `IonApp`, and place an `IonRouterOutlet` where the pages render. Each `Route` gets an `element` prop with the page. Ionic 9 removed the old `component` and `render` props on routes, so use `element`.

```tsx
import { IonApp, IonRouterOutlet } from "@ionic/react";
import { IonReactRouter } from "@ionic/react-router";
import { Route, Navigate } from "react-router-dom";
import HomePage from "./pages/HomePage";

export default function App() {
  return (
    <IonApp>
      <IonReactRouter>
        <IonRouterOutlet>
          <Route path="/home" element={<HomePage />} />
          <Route path="/" element={<Navigate to="/home" replace />} />
        </IonRouterOutlet>
      </IonReactRouter>
    </IonApp>
  );
}
```

## 89: What does setupIonicReact do?

`setupIonicReact` sets global options for the React bindings before the app renders, such as the default `mode` or the animation settings. Call it once at the top of your entry file. It is the React equivalent of the Angular app config. Ionic 8 and 9 both use it.

```tsx
import { setupIonicReact } from "@ionic/react";

setupIonicReact({ mode: "md" });
```

## 90: How do you set up routing in Ionic Vue?

Use `@ionic/vue-router` and create the router with `createRouter` from `vue-router`. Put an `IonRouterOutlet` in the root component, and register the Ionic plugin on the app. Ionic 9 requires Vue Router 5, since Vue Router 4 is no longer supported.

## 91: How do you read a route parameter in an Angular Ionic page?

Use `ActivatedRoute` and read `paramMap`, or use the `input` binding with `withComponentInputBinding()` in the router setup. With the second option, a route like `task/:id` gives the page an `id` input. Both work in Ionic the same way as in any Angular app.

```ts
import { inject } from "@angular/core";
import { ActivatedRoute } from "@angular/router";

const route = inject(ActivatedRoute);
const id = route.snapshot.paramMap.get("id");
```

## 92: How do you keep state in a tab when the user switches tabs?

Each tab in an Ionic tab layout keeps its own page stack, so the page state stays while the user switches tabs. Inside a tab, keep the data in a service or store, not in the component, if other tabs need it. If you want to reset a tab to its first page, call `navigateRoot` for that tab's route.

## 93: How do you show a modal as a card on iOS and a full page on Android?

Set `presentingElement` on the modal to the element of the page that opens it. On iOS this produces the card style, where the page behind scales back. On Android, the modal opens with the platform's default animation. The `presentingElement` value is a DOM element, so get it from a template reference or a query on the page, not from a string.

## 94: What is the handleBehavior option on ion-modal?

`handleBehavior` controls how a modal handles the keyboard focus and the tab key on desktop. In Ionic 9 the default is `cycle`, which keeps focus inside the modal. Use it when your modal has form fields and you want the Tab key to move through them without leaving the overlay.

## 95: How do you use ion-datetime in a form?

`ion-datetime` is a date and time picker. Set `presentation` to `date`, `time` or `date-time`, bind `value` with an ISO string, and read the change from `ionChange`.

```html
<ion-datetime
  presentation="date"
  [value]="dueDate"
  (ionChange)="onDateChange($event)"
></ion-datetime>
```

## 96: How do you validate an ion-input in a reactive form?

Use `Validators` on the control, then show a note when the field is invalid and was touched. Ionic adds the classes `ion-valid`, `ion-invalid`, `ion-touched` and `ion-dirty` to form controls, so you can style the error state with plain CSS.

```css
ion-input.ion-invalid.ion-touched {
  --highlight-color-invalid: var(--ion-color-danger);
}
```

```html
@if (email.invalid && email.touched) {
<ion-note color="danger">Enter a valid email.</ion-note>
}
```

## 97: How do you show a loading spinner while a save request runs?

Create the overlay, present it, and dismiss it in a `finally` block. Use `loadingController.create` with a `message` and a `spinner` type. The spinner blocks taps while the request runs, which stops double submits.

```ts
const loading = await this.loadingController.create({ message: "Saving" });
await loading.present();
try {
  await this.api.save(this.task);
} finally {
  await loading.dismiss();
}
```

## 98: How do you handle errors from a native plugin call?

Wrap the plugin call in `try` and `catch`. Plugins can reject when the user denies a permission, when the device does not have the feature, or when the native code fails. Check the error and show a clear message or fall back to a web path, instead of letting the app crash silently.

## 99: How do you test a page that uses modalController?

Provide a mock for `ModalController` in the test module, so the test does not open a real overlay. Check that `create` was called with the right component and props, and that `present` was called. Ionic components can run in the test setup as normal Angular components.

```ts
const modalSpy = jasmine.createSpyObj("ModalController", ["create"]);
modalSpy.create.and.resolveTo({
  present: () => Promise.resolve(),
  onDidDismiss: () => Promise.resolve({}),
});

TestBed.configureTestingModule({
  imports: [TasksPage],
  providers: [{ provide: ModalController, useValue: modalSpy }],
});
```

## 100: How do you use the Ionic CLI to build and sync a Capacitor app?

Run the web build first, then sync the native projects. The Ionic CLI has an `ionic capacitor build` command that wraps these steps for you. Use the plain commands when you want full control over each step.

```bash
ionic build
npx cap sync
npx cap open android
```

# Advanced Questions (101-150)

## 101: How do Ionic components work under the hood?

Ionic Framework's `ion-*` components are web components built with Stencil. Each one is a custom element with its own shadow DOM, which keeps its styles from leaking out. The framework bindings wrap these elements so you can use them in Angular, React or Vue templates. Because the components are standard custom elements, you style them through CSS variables and documented `::part()` selectors rather than by reaching into their internals.

## 102: What do the Angular proxy components in @ionic/angular do?

The Angular package wraps each web component in an Angular component or directive, such as `IonButton`. The wrapper sets inputs as element properties, and it turns the custom DOM events into Angular outputs, so `(ionChange)` works in a template. It also runs the overlay controllers through Angular's injection system. This is why the standalone components are imported by class, for example `imports: [IonButton]`.

## 103: What changes in Ionic 9 when Angular runs zoneless?

Angular 21 makes zoneless change detection the default, and Ionic 9 supports that mode. Without Zone.js, state changes from async callbacks do not trigger a re-render on their own. Update state with signals, which notify Angular directly, or call `ChangeDetectorRef.markForCheck()` in code paths that bypass signals. Test the pages that use older event callbacks, since those are the most likely to miss an update.

## 104: How do you keep Zone.js in an Ionic 9 Angular app?

Add `provideZoneChangeDetection()` to the providers in a standalone app, and make sure `zone.js` is still in the polyfills list in `angular.json`. In an NgModule app, pass it through `applicationProviders` on `bootstrapModule()`, since it cannot go in a module's `providers` array. Keep Zone.js only when a library needs it, because zoneless mode is smaller and faster.

```ts
import { ApplicationConfig, provideZoneChangeDetection } from "@angular/core";

export const appConfig: ApplicationConfig = {
  providers: [provideZoneChangeDetection()],
};
```

## 105: Why does the Angular 22 app shell need eager change detection?

In Angular 22, components default to `OnPush`. The components between the application root and `ion-router-outlet` or `ion-tabs` must update eagerly, or route changes can be missed. Set `ChangeDetectionStrategy.Eager` on the root component, as the Ionic docs show. This keeps the shell in sync with the page stack while the rest of the app can use `OnPush` for speed.

```ts
@Component({
  selector: "app-root",
  changeDetection: ChangeDetectionStrategy.Eager,
  template: "<ion-app><ion-router-outlet></ion-router-outlet></ion-app>",
  imports: [IonApp, IonRouterOutlet],
})
export class AppComponent {}
```

## 106: Why do Ionic 9 imports fail after changing moduleResolution?

Ionic 9 uses an `exports` map in `@ionic/core`, and subpath imports like `@ionic/angular/lazy` depend on that map. The classic `node` module resolution does not read `exports`, so those imports can fail to resolve. Set `"moduleResolution": "bundler"` in `tsconfig.json`. Apps generated by `ng new` on Angular 17 and later already use this setting, so the problem usually shows up in older projects.

## 107: What route changes are needed when moving an Ionic React app to version 9?

Ionic 9 needs React 18 or later and React Router 6. Route props changed: `component` and `render` become `element`, and `<Redirect>` becomes `<Navigate>`. The `exact` prop is removed, and regex path matching is gone. `RouteComponentProps`, `useHistory` and `IonRedirect` are also removed, so code should use `useParams`, `useNavigate`, `useLocation` and `useIonRouter` instead. The `history` prop is removed from the routers too, and `IonReactMemoryRouter` uses `initialEntries`.

## 108: Why was the old picker removed in Ionic 9, and what replaces it?

The legacy picker used `ion-picker-legacy` and `pickerController`, and both are removed in Ionic 9. The replacement is `ion-picker` with `ion-picker-column`, shown inside an `ion-modal`. This gives you one overlay model for all pickers. The React `useIonPicker` hook and the picker types are removed as well, so picker code has to move to the modal-based approach.

## 109: Why is ion-img deprecated, and what should you use instead?

`ion-img` is deprecated in Ionic 9 and will be removed in Ionic 10. The native `img` element now handles lazy loading well, so Ionic recommends it. Use `<img loading="lazy" decoding="async">` with a fixed width and height, so the layout does not shift as images load. This also removes a custom element from the image path.

## 110: What changed in ion-nav and routing in Ionic 9?

`ion-nav` no longer works with `ion-router`. The methods `setRouteId()` and `getRouteId()` and the `updateURL` option are removed. For URL-based routing, use `ion-router-outlet` with a router from your framework. This is a common migration issue for apps that mixed `ion-nav` with URL routes.

## 111: What does the ion-searchbar and ion-input autocorrect change break?

In Ionic 9, `autocorrect` on `ion-searchbar` and `ion-input` is a boolean. Code that passed a string value such as `autocorrect="off"` does not match the new type. Remove the attribute to keep autocorrect off, or bind `[autocorrect]="true"` when you want it on. This is a small change, but it can cause confusing bugs in forms after an upgrade.

## 112: What is the risk of styling Ionic internals, and how do you avoid it?

Ionic's internal DOM is not a public API, so its class names and wrapper elements can change between releases. Ionic 9 renamed some wrappers in `ion-select` and `ion-textarea`, and removed the `part="inner"` on select. If your CSS targets those internals, it can break silently after an upgrade. Use the documented CSS variables and documented `::part()` names, and check the breaking changes list before each major upgrade.

## 113: What is the Capacitor plugin architecture?

A Capacitor plugin has three parts: a JavaScript API, a native implementation for each platform, and a web fallback. The JavaScript side calls `registerPlugin`, and Capacitor's bridge sends each method call to the native code and returns the result as a promise. On the web, the plugin uses its web implementation, which is why `Capacitor.isNativePlatform()` is important for feature checks.

## 114: How do you write a custom Capacitor plugin?

Define an interface for the methods, then call `registerPlugin` with the plugin name to get the JavaScript proxy. Write the native code for iOS and Android, and a web class that implements the same interface for the browser. Most teams build the plugin with the Capacitor plugin template so the native project layout and the registration code are set up for them.

```ts
import { registerPlugin } from "@capacitor/core";

export interface DeviceInfoPlugin {
  getModel(): Promise<{ model: string }>;
}

export const DeviceInfo = registerPlugin<DeviceInfoPlugin>("DeviceInfo", {
  web: () => import("./web").then((m) => new m.DeviceInfoWeb()),
});
```

## 115: What is the difference between copy, update and sync in Capacitor?

`copy` moves the built web assets from `webDir` into each native project. `update` refreshes the native side, which means the plugin registration and the native dependencies. `sync` runs `copy` and `update` together. Use `copy` when only web files changed, which is faster, and use `sync` after you add or change a plugin.

## 116: What does the --deployment flag on sync do?

`npx cap sync` with `--deployment` keeps `Podfile.lock` and runs `pod install` with the `--deployment` option. This makes CocoaPods use the exact versions in the lock file, which is what you want on a CI machine that builds releases. Without it, the lock file can be updated during the sync, so builds can differ between machines.

## 117: Which Capacitor hooks let you run code during sync?

Capacitor fires `capacitor:sync:before` before a sync and `capacitor:sync:after` after it. You can hook them from a script that runs with the CLI, for example to set an environment value or patch a generated file. Keep these scripts small and idempotent, because they run on every sync, not only on the first one.

## 118: How does Capacitor's live reload differ from a production build?

Live reload points the native WebView at a dev server, using `server.url` or the `--livereload-url` option. The app reloads when the source changes, and it may allow cleartext traffic. A production build bundles the files from `webDir` into the app and does not contact a server for the UI. Keep the two configurations separate, so a dev URL never reaches a store build.

## 119: How does the page stack affect memory in an Ionic app?

`ion-router-outlet` keeps visited pages mounted, so the stack can grow when users go deep into a flow. Each page holds its DOM, its subscriptions and its images. Release subscriptions in `ionViewWillLeave`, keep heavy work out of `ionViewWillEnter`, and use `ion-img` or a native `img` with lazy loading for big image lists. Long flows can also be reset with `navigateRoot`.

## 120: How do you make page transitions feel fast on a low-end Android device?

Keep the first render small and move non-visual work after the animation with `ionViewDidEnter`. Use lazy-loaded routes so the first bundle is small. Use the CDK virtual scroller for long lists, and avoid large shadows or blur effects on many elements at once. Measure on a real low-end device, since the emulator on a fast laptop hides the problem.

## 121: What are the security risks of a live reload URL in a release build?

If `server.url` stays in the config, the native app loads its UI from that address at runtime. Anyone who can change the dev server or its DNS can change the code the app runs, and the app can also be broken when that server is off. Remove `server` from the config for release builds, and check the final native project before you submit the build.

## 122: What is cleartext traffic, and why do you turn it off in production?

Cleartext means plain `http` traffic. Android blocks it by default for newer targets, and Capacitor's `server.cleartext` option allows it for live reload. In production, all network calls should use HTTPS, so a network attacker cannot read or change the data. If a backend needs plain HTTP in a special case, limit it to that domain.

## 123: How do you handle deep links in a Capacitor app?

Listen to the App plugin's `appUrlOpen` event. It gives you the URL that opened the app, and you can parse the path and send the user to the right route with the router. Configure the app's URL scheme or universal link settings in the native projects, since the JavaScript side only receives the event.

```ts
import { inject } from "@angular/core";
import { Router } from "@angular/router";
import { App } from "@capacitor/app";

const router = inject(Router);

App.addListener("appUrlOpen", (event) => {
  const url = new URL(event.url);
  router.navigateByUrl(url.pathname);
});
```

## 124: What happened to Ionic Appflow, and what should teams do?

Ionic Appflow was the hosted service for native builds and live updates. Ionic stopped new sales in February 2025, and it says all Appflow services will be sunset on December 31, 2027. Teams need to move their native builds and live updates to another service before that date. Plan the move early, and test the release process on the new tool before the old one stops working.

## 125: What is the difference between live updates and store releases?

A live update changes the web layer of the app without a store review, because the JavaScript and assets are downloaded and loaded at runtime. A store release changes the native layer, or anything that needs a new native build. Live updates must stay inside the rules of the app stores, so they cannot change the core purpose of the app. Use them for fixes and content, and use store releases for new native features.

## 126: How does the theming model work with CSS variables and palettes?

Ionic builds each component's look from CSS variables. The palette variables, such as `--ion-color-primary`, feed the color of every component that uses that color name. Palette files, such as the dark palette, set a whole group of these variables at once. Because everything goes through variables, you can switch the theme at runtime by changing a class or a data attribute, without rebuilding the app.

## 127: How would you support light, dark and a brand theme in one app?

Set the default brand colors on `:root`, then import the dark palette as a class-based file so it only applies when `ion-palette-dark` is on `html`. Put any brand variant under its own class, such as `.theme-brand`, and toggle the class on `html`. Save the choice in `Preferences`, and apply it before the first render to avoid a flash of the wrong theme.

## 128: How does the mode setting affect a shared codebase?

`mode` sets the look of each component, so the same markup renders with iOS or Material styles. For a shared codebase, keep the markup platform-neutral, then let Ionic apply the platform look. Add platform-specific CSS only where the design needs it, using `:root.ios` or `:root.md` selectors. This keeps the code short and avoids two separate UI codebases.

## 129: How does the overlay system decide where to put a modal?

Overlay controllers add the overlay element to the app's root DOM, outside the page's own tree, so it sits above the page stack. That is why the overlay still works when the page underneath changes. When an overlay needs page-level services, pass the page's `injector`, since the root injector would not have them.

## 130: How do you pass typed data into an overlay from Angular?

Declare the inputs on the overlay component, then pass them through `componentProps`. Ionic copies the values onto the component when it is created. For typed data, define an interface for the props and use it in the `create` call, so the compiler catches misspelled names.

```ts
interface EditTaskProps {
  task: Task;
}

const modal = await this.modalController.create({
  component: EditTaskModal,
  componentProps: { task } satisfies EditTaskProps,
});
```

## 131: What is a good pattern for a page that needs fresh data every time it is shown?

Load the data in `ionViewWillEnter`, keep it in a signal or a service, and show a skeleton while the request runs. Keep the previous data on screen until the new data arrives, so the page does not flash empty. Cancel the request if the user leaves the page before it finishes, using the `unsubscribe` or an abort signal.

## 132: How do you handle a page that must not re-run setup when it returns?

Put one-time setup, such as creating a socket or a store subscription, in `ngOnInit`. Put the cleanup in `ngOnDestroy`, or in `ionViewWillLeave` if the page is kept in the stack. Only refresh the data in `ionViewWillEnter`. This split keeps the expensive work in one place and runs the cheap refresh every time.

## 133: How do you preserve scroll position when the user returns to a list?

Ionic keeps the page mounted in the stack, so the scroll position usually stays. If the list is rebuilt, save the position in `ionViewWillLeave` by reading the `ion-content` `getScrollElement()` value, then restore it in `ionViewDidEnter`. Test this on the real device, since iOS and Android handle the overlay transitions differently.

## 134: What is the difference between a PWA setup and a Capacitor setup for the same Ionic app?

The web build can run as a PWA with a service worker and a web manifest. The Capacitor build runs the same files inside a native WebView, and it gets its offline behavior from the bundled files in `webDir`, not from a service worker. For a shared codebase, keep the Capacitor plugin calls behind `Capacitor.isNativePlatform()`, and keep the web fallbacks in the same service.

## 135: How do you design a service layer that works on the web and on a device?

Put every native call behind an interface, such as a `StorageService` or a `CameraService`. Provide the native implementation in the Capacitor build and a web fallback, such as `localStorage` or a file input, in the browser build. Components only depend on the interface, so the page code is the same on both targets and can be tested with a fake.

## 136: How do you choose between Capacitor plugins and a community plugin?

Use an official `@capacitor/*` plugin first, since Ionic maintains it and it follows Capacitor's release cycle. Check that the plugin supports your Capacitor major version before you add it. For a feature with no official plugin, check the maintenance status, the last release and the native code before you depend on it, because a stale native plugin can block a store update.

## 137: How do you upgrade from Ionic 8 to Ionic 9 in a real project?

Commit or stash all changes first, since the migration tool will not write to a dirty working tree unless you pass `--force`. Run `npx @ionic/migrate`, which fixes many of the breaking changes automatically. Then check the Ionic 9 upgrade guide for the rest, such as the import paths, the zoneless default, the removed picker and the React route changes. Finish by running the tests and a device build.

## 138: What version requirements come with Ionic 9 for Angular apps?

Ionic 9 supports Angular 18 through 22, and it drops Angular 16 and 17. Angular 21 needs TypeScript 5.9 or later, and Angular 22 needs TypeScript 6.0 or later along with a newer Node.js. Ionic 9 itself needs TypeScript 5.4 or later. If your app is on an older Angular version, upgrade Angular before you move to Ionic 9.

## 139: What is the current Capacitor version line, and what does the support policy mean for an upgrade?

Capacitor 8 is the active major line, and the latest 8.x release is the one to use for new work. Under the support policy, Capacitor 7 was in extended support only until December 8, 2026, so a project still on Capacitor 7 should move to 8 now. Capacitor 9 has been discussed in Ionic's posts, but it is not the stable line. Check the support policy page for the exact dates before you plan the work.

## 140: How do you keep the native projects in source control?

Commit the `android` and `ios` folders, since they hold the native config, signing settings and plugin code. Ignore the generated build outputs, such as `android/app/build` and the Xcode `DerivedData` folder, and the `node_modules` folder. Run `npx cap sync` after a pull, because the web assets and the native dependencies can change in the same commit.

## 141: How do you structure a release pipeline for an Ionic app?

Build the web app with `ionic build` in CI, run `npx cap sync` with `--deployment` so the CocoaPods versions match the lock file, then build the native binary with Gradle or Xcode. Sign the build with the stored credentials, not files in the repo. Run tests on the web build and a smoke test on a device farm before you upload to the store.

## 142: Why might two team members get different iOS builds from the same repo?

The Podfile can change during a sync, and the CocoaPods versions can drift if `Podfile.lock` is not committed or not respected. Use `npx cap sync` with `--deployment` in CI so the lock file is honored. Also pin the Xcode and Node.js versions in the team setup, since those affect the generated project and the bundle output.

## 143: How do you use a scenario-based approach to debug a blank screen on a device?

First check that `webDir` points to the folder that contains `index.html`, and that `npx cap sync` ran after the last build. Then open the WebView inspector and read the console for errors, such as a failed script load or a route that does not match. If the page works in the browser but not on the device, look for absolute URLs, CSP rules and cleartext traffic, since those differ in the native WebView.

## 144: How would you structure routes for an app with a login flow and tabs?

Put the login and onboarding routes outside the tabs, and put the tabs behind a guard. The guard sends an unauthenticated user to `/login`, and the login page navigates to the tabs with `navigateRoot` so the back button cannot return to login. Use lazy loaded routes for each tab, so the first load only pays for the screen the user sees.

## 145: How do you handle a slow API in a list that uses pull to refresh and infinite scroll together?

Keep one request in flight at a time with a flag or a signal. The refresher and the infinite scroll should both check the flag before they start a request, and they should always call `complete()`. When a refresh starts, reset the paging state, so infinite scroll loads from the first page again. Show a skeleton for the first load and keep the old items for the refresh.

## 146: What are the trade-offs of using the CDK virtual scroll in an Ionic list?

The CDK viewport renders only the visible rows, so long lists stay fast. The cost is that the items need a fixed height, because the viewport uses `itemSize` to calculate the scroll area. Rows also have to be the same height, so variable-height content, such as wrapped text, needs a different approach. For short lists, a plain `ion-list` with `@for` is simpler and good enough.

## 147: How do you test an Ionic app end to end?

Use Playwright or Cypress against the web build for the UI flows, since both run in a browser and are fast. Use a device test tool, such as Appium or a device farm, for flows that need native plugins, such as the camera or the keychain. Keep the native tests few, and keep most logic in unit tests with the native calls faked.

## 148: How does an Ionic app handle the Android back button when a modal is open?

The modal's backdrop and the hardware back button are separate paths. Ionic dismisses the topmost overlay when back is pressed, which is the expected behavior. If a page has a custom back handler, give it a higher priority with `subscribeWithPriority`, and check the overlay state before you navigate. Test this with a modal open and with a page stack three levels deep.

## 149: What is the performance cost of shadow DOM and CSS variables in Ionic?

Shadow DOM isolates the component styles, which keeps the CSS small and predictable. CSS variables cross the shadow boundary, so theme changes update every component without a rebuild. The cost is that many variable changes at once can cause a style recalculation. Change the theme once at startup or on a user action, not on every frame.

## 150: How would you design an offline-first Ionic app with Capacitor?

Store the data on the device in a local database, such as SQLite through a Capacitor plugin, and treat the server as a sync target. Writes go to the local store first, and a queue sends them when the Network plugin reports a connection. Use `Preferences` only for small settings, and use secure storage for tokens. Handle conflicts with timestamps or version numbers, and show the user when data is pending sync.
