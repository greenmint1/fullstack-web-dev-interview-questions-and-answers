# TanStack Devtools Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 questions: 40 easy, 40 moderate and 40 advanced. The answers target TanStack Devtools as published in December 2026, with `@tanstack/devtools` 0.17.0, `@tanstack/react-devtools` 0.10.15, `@tanstack/devtools-vite` 0.8.7 and `@tanstack/devtools-event-client` 0.5.1. The project is in alpha, so check the docs before you rely on any API.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Devtools?](#1-what-is-tanstack-devtools)
- [2: Which packages make up TanStack Devtools?](#2-which-packages-make-up-tanstack-devtools)
- [3: How do you add TanStack Devtools to a React app?](#3-how-do-you-add-tanstack-devtools-to-a-react-app)
- [4: Why should the packages be dev dependencies?](#4-why-should-the-packages-be-dev-dependencies)
- [5: Where should you mount TanStackDevtools?](#5-where-should-you-mount-tanstackdevtools)
- [6: What does the React adapter export?](#6-what-does-the-react-adapter-export)
- [7: Which props does TanStackDevtools accept?](#7-which-props-does-tanstackdevtools-accept)
- [8: What is a plugin in TanStack Devtools?](#8-what-is-a-plugin-in-tanstack-devtools)
- [9: Which fields does a React plugin need?](#9-which-fields-does-a-react-plugin-need)
- [10: What can the render field hold in React?](#10-what-can-the-render-field-hold-in-react)
- [11: What does the id field do?](#11-what-does-the-id-field-do)
- [12: What does defaultOpen do on a plugin?](#12-what-does-defaultopen-do-on-a-plugin)
- [13: What is the config prop for?](#13-what-is-the-config-prop-for)
- [14: Where does TanStack Devtools store its settings?](#14-where-does-tanstack-devtools-store-its-settings)
- [15: What does the defaultOpen config option do?](#15-what-does-the-defaultopen-config-option-do)
- [16: What does hideUntilHover do?](#16-what-does-hideuntilhover-do)
- [17: What are the two trigger modes?](#17-what-are-the-two-trigger-modes)
- [18: Which positions can a fixed trigger use?](#18-which-positions-can-a-fixed-trigger-use)
- [19: What are the default hotkeys?](#19-what-are-the-default-hotkeys)
- [20: Which themes does the panel support?](#20-which-themes-does-the-panel-support)
- [21: What does triggerHidden do?](#21-what-does-triggerhidden-do)
- [22: What does panelLocation control?](#22-what-does-panellocation-control)
- [23: How does requireUrlFlag work?](#23-how-does-requireurlflag-work)
- [24: What is eventBusConfig used for?](#24-what-is-eventbusconfig-used-for)
- [25: What is the default port for the server event bus?](#25-what-is-the-default-port-for-the-server-event-bus)
- [26: What does customTrigger do in the React adapter?](#26-what-does-customtrigger-do-in-the-react-adapter)
- [27: What is the EventClient class?](#27-what-is-the-eventclient-class)
- [28: How does EventClient name its events?](#28-how-does-eventclient-name-its-events)
- [29: What does the on method return?](#29-what-does-the-on-method-return)
- [30: What does getPluginId return?](#30-what-does-getpluginid-return)
- [31: What does the debug option do on EventClient?](#31-what-does-the-debug-option-do-on-eventclient)
- [32: What does the Vite plugin add?](#32-what-does-the-vite-plugin-add)
- [33: How do you add the Vite plugin?](#33-how-do-you-add-the-vite-plugin)
- [34: What does defineDevtoolsConfig do?](#34-what-does-definedevtoolsconfig-do)
- [35: What does injectSource do in the Vite plugin?](#35-what-does-injectsource-do-in-the-vite-plugin)
- [36: What does sourceAction control?](#36-what-does-sourceaction-control)
- [37: What does consolePiping do?](#37-what-does-consolepiping-do)
- [38: Can you use TanStack Devtools outside React?](#38-can-you-use-tanstack-devtools-outside-react)
- [39: What does the core package do that the adapter does not?](#39-what-does-the-core-package-do-that-the-adapter-does-not)
- [40: Is TanStack Devtools ready for production apps?](#40-is-tanstack-devtools-ready-for-production-apps)

### Moderate Questions (41-80)

- [41: How do you write a plugin that adds its own tab in React?](#41-how-do-you-write-a-plugin-that-adds-its-own-tab-in-react)
- [42: How do you open a plugin tab automatically on first load?](#42-how-do-you-open-a-plugin-tab-automatically-on-first-load)
- [43: How do you keep devtools hidden unless someone asks for them?](#43-how-do-you-keep-devtools-hidden-unless-someone-asks-for-them)
- [44: How do you keep devtools out of end-to-end test runs?](#44-how-do-you-keep-devtools-out-of-end-to-end-test-runs)
- [45: How do you keep devtools in a production build on purpose?](#45-how-do-you-keep-devtools-in-a-production-build-on-purpose)
- [46: Why should all devtools packages use matching versions?](#46-why-should-all-devtools-packages-use-matching-versions)
- [47: How do you replace the default trigger with your own button?](#47-how-do-you-replace-the-default-trigger-with-your-own-button)
- [48: How do you use the devtools when a modal dialog is open?](#48-how-do-you-use-the-devtools-when-a-modal-dialog-is-open)
- [49: What does copy-path do when you click an inspected element?](#49-what-does-copy-path-do-when-you-click-an-inspected-element)
- [50: How do you send source inspector clicks to your own endpoint?](#50-how-do-you-send-source-inspector-clicks-to-your-own-endpoint)
- [51: Why is openSourceUrl a function and not a string?](#51-why-is-opensourceurl-a-function-and-not-a-string)
- [52: How do you change the open hotkey?](#52-how-do-you-change-the-open-hotkey)
- [53: How do you pin the trigger to a corner?](#53-how-do-you-pin-the-trigger-to-a-corner)
- [54: What does triggerCorner do?](#54-what-does-triggercorner-do)
- [55: What is triggerEdge?](#55-what-is-triggeredge)
- [56: Why does a change to config have no effect after a reload?](#56-why-does-a-change-to-config-have-no-effect-after-a-reload)
- [57: How do you reset all devtools settings for one browser?](#57-how-do-you-reset-all-devtools-settings-for-one-browser)
- [58: How does the React adapter show plugin UI?](#58-how-does-the-react-adapter-show-plugin-ui)
- [59: Why does the React adapter use portals?](#59-why-does-the-react-adapter-use-portals)
- [60: What props does a render function receive?](#60-what-props-does-a-render-function-receive)
- [61: How can a plugin react to the panel being opened or closed?](#61-how-can-a-plugin-react-to-the-panel-being-opened-or-closed)
- [62: How do you make a plugin match the current theme?](#62-how-do-you-make-a-plugin-match-the-current-theme)
- [63: Can the plugin name be more than a string?](#63-can-the-plugin-name-be-more-than-a-string)
- [64: How do you type the events that a plugin emits?](#64-how-do-you-type-the-events-that-a-plugin-emits)
- [65: How would a data library send its state to devtools?](#65-how-would-a-data-library-send-its-state-to-devtools)
- [66: How do you listen to every event that belongs to your plugin?](#66-how-do-you-listen-to-every-event-that-belongs-to-your-plugin)
- [67: What is the difference between on and onAll?](#67-what-is-the-difference-between-on-and-onall)
- [68: What does withEventTarget do in on?](#68-what-does-witheventtarget-do-in-on)
- [69: What happens when you emit before the devtools have connected?](#69-what-happens-when-you-emit-before-the-devtools-have-connected)
- [70: What does enabled: false do on EventClient?](#70-what-does-enabled-false-do-on-eventclient)
- [71: What does reconnectEveryMs control?](#71-what-does-reconnecteveryms-control)
- [72: What happens to events after the client gives up on the bus?](#72-what-happens-to-events-after-the-client-gives-up-on-the-bus)
- [73: How does the browser client find the server event bus?](#73-how-does-the-browser-client-find-the-server-event-bus)
- [74: How do you move the server event bus to another port?](#74-how-do-you-move-the-server-event-bus-to-another-port)
- [75: What does enhancedLogs add to the console?](#75-what-does-enhancedlogs-add-to-the-console)
- [76: How do you limit console piping to errors only?](#76-how-do-you-limit-console-piping-to-errors-only)
- [77: What is the injectSource ignore option for?](#77-what-is-the-injectsource-ignore-option-for)
- [78: What does removeDevtoolsOnBuild do?](#78-what-does-removedevtoolsonbuild-do)
- [79: What is the Marketplace in TanStack Devtools?](#79-what-is-the-marketplace-in-tanstack-devtools)
- [80: How does a plugin event travel from the app to the panel?](#80-how-does-a-plugin-event-travel-from-the-app-to-the-panel)

### Advanced Questions (81-120)

- [81: How is the TanStack Devtools architecture split?](#81-how-is-the-tanstack-devtools-architecture-split)
- [82: Why is the shell written in Solid while many apps use React?](#82-why-is-the-shell-written-in-solid-while-many-apps-use-react)
- [83: How does the core store devtools state?](#83-how-does-the-core-store-devtools-state)
- [84: How does the layout tree work?](#84-how-does-the-layout-tree-work)
- [85: Why does the layout tree matter for the active plugins?](#85-why-does-the-layout-tree-matter-for-the-active-plugins)
- [86: How many plugin panes can be open at once?](#86-how-many-plugin-panes-can-be-open-at-once)
- [87: What happens when you pass an inline plugins array in React?](#87-what-happens-when-you-pass-an-inline-plugins-array-in-react)
- [88: Why is customTrigger kept out of local storage?](#88-why-is-customtrigger-kept-out-of-local-storage)
- [89: How does the React adapter clean up on unmount?](#89-how-does-the-react-adapter-clean-up-on-unmount)
- [90: How does StrictMode affect the React adapter?](#90-how-does-strictmode-affect-the-react-adapter)
- [91: Why does the React adapter keep separate state for containers and components?](#91-why-does-the-react-adapter-keep-separate-state-for-containers-and-components)
- [92: How does the event client wait for the bus?](#92-how-does-the-event-client-wait-for-the-bus)
- [93: Which global event names does the event client use?](#93-which-global-event-names-does-the-event-client-use)
- [94: How does the event client pick its event target?](#94-how-does-the-event-client-pick-its-event-target)
- [95: What transports does the client event bus support?](#95-what-transports-does-the-client-event-bus-support)
- [96: Why should devtools stay out of production bundles?](#96-why-should-devtools-stay-out-of-production-bundles)
- [97: What is the risk with openSourceUrl?](#97-what-is-the-risk-with-opensourceurl)
- [98: What does ide-warp depend on?](#98-what-does-ide-warp-depend-on)
- [99: How can console piping affect performance?](#99-how-can-console-piping-affect-performance)
- [100: How do you keep a plugin cheap to run?](#100-how-do-you-keep-a-plugin-cheap-to-run)
- [101: How do you test a plugin without the devtools shell?](#101-how-do-you-test-a-plugin-without-the-devtools-shell)
- [102: How do you test a devtools-aware app with Playwright?](#102-how-do-you-test-a-devtools-aware-app-with-playwright)
- [103: How would you show devtools on a staging site only?](#103-how-would-you-show-devtools-on-a-staging-site-only)
- [104: How do you use TanStack Devtools in a Next.js app?](#104-how-do-you-use-tanstack-devtools-in-a-nextjs-app)
- [105: What breaks when a dialog is open and the devtools are hidden behind it?](#105-what-breaks-when-a-dialog-is-open-and-the-devtools-are-hidden-behind-it)
- [106: How should a team pick which plugins to open by default?](#106-how-should-a-team-pick-which-plugins-to-open-by-default)
- [107: How would you expose app state to a plugin without a global store?](#107-how-would-you-expose-app-state-to-a-plugin-without-a-global-store)
- [108: How does TanStack Devtools differ from a browser extension?](#108-how-does-tanstack-devtools-differ-from-a-browser-extension)
- [109: When should you write a plugin instead of logging to the console?](#109-when-should-you-write-a-plugin-instead-of-logging-to-the-console)
- [110: How do you name plugin ids for a shared codebase?](#110-how-do-you-name-plugin-ids-for-a-shared-codebase)
- [111: What should you check when a plugin tab shows nothing?](#111-what-should-you-check-when-a-plugin-tab-shows-nothing)
- [112: What should you check when plugin events never arrive?](#112-what-should-you-check-when-plugin-events-never-arrive)
- [113: Why does the source inspector do nothing in some builds?](#113-why-does-the-source-inspector-do-nothing-in-some-builds)
- [114: How would you handle a plugin that breaks the shell?](#114-how-would-you-handle-a-plugin-that-breaks-the-shell)
- [115: What is the trade-off of a fixed trigger over a floating one?](#115-what-is-the-trade-off-of-a-fixed-trigger-over-a-floating-one)
- [116: How should a team think about alpha APIs?](#116-how-should-a-team-think-about-alpha-apis)
- [117: What should you check before adopting a plugin from the Marketplace?](#117-what-should-you-check-before-adopting-a-plugin-from-the-marketplace)
- [118: How do the Vite plugin and the React adapter share configuration?](#118-how-do-the-vite-plugin-and-the-react-adapter-share-configuration)
- [119: How would you design a plugin for an app with many routes?](#119-how-would-you-design-a-plugin-for-an-app-with-many-routes)
- [120: What should a senior developer say about TanStack Devtools in an interview?](#120-what-should-a-senior-developer-say-about-tanstack-devtools-in-an-interview)

---

# Easy Questions (1-40)

## 1: What is TanStack Devtools?

It is a shared devtools shell for TanStack libraries and for your own plugins. It gives you one floating trigger, one panel and one set of plugin tabs. Each library or app feature can add its own tab. The project is in alpha, so the API can still change.

## 2: Which packages make up TanStack Devtools?

The main ones are `@tanstack/devtools` (the core shell), `@tanstack/react-devtools` (the React adapter), `@tanstack/devtools-vite` (the Vite plugin), `@tanstack/devtools-event-client` (the client that plugins use to talk to the shell) and `@tanstack/devtools-event-bus` (the transport layer). Most apps only install the adapter and the Vite plugin.

## 3: How do you add TanStack Devtools to a React app?

Install the adapter and the Vite plugin as dev dependencies. Then render the component next to your app.

```tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { TanStackDevtools } from "@tanstack/react-devtools";
import App from "./App";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <App />
    <TanStackDevtools />
  </StrictMode>,
);
```

Install with `npm install -D @tanstack/react-devtools @tanstack/devtools-vite`.

## 4: Why should the packages be dev dependencies?

The Vite plugin removes the devtools code from production builds by default. A dev dependency keeps the install list clean, and it makes it clear that the package is for development work.

## 5: Where should you mount TanStackDevtools?

Mount it once, near the root of the app. It draws a trigger button and the panel into the page. Mounting it in several places gives you several triggers, so keep one instance.

## 6: What does the React adapter export?

It exports the `TanStackDevtools` component. It also exports the TypeScript types `TanStackDevtoolsReactPlugin` and `TanStackDevtoolsReactInit`.

## 7: Which props does TanStackDevtools accept?

It accepts `plugins`, `config` and `eventBusConfig`. `plugins` is an array of plugin objects. `config` sets the shell options. `eventBusConfig` sets the client event bus options.

## 8: What is a plugin in TanStack Devtools?

A plugin is an object that adds a tab to the devtools panel. The tab shows whatever the plugin renders. A library can ship its own plugin, and an app can write one for its own state.

## 9: Which fields does a React plugin need?

The required fields are `name` and `render`. `name` is the label on the tab. `render` is the UI. You can also set `id` and `defaultOpen`.

```tsx
<TanStackDevtools
  plugins={[
    {
      name: "Cart",
      render: <CartPanel />,
    },
  ]}
/>
```

## 10: What can the render field hold in React?

It can be a JSX element or a function. A function gets the mount element and the plugin props, and it returns a JSX element. Use an element when the plugin does not need those values.

## 11: What does the id field do?

It gives the plugin a unique id. The id is optional. If you leave it out, the core creates one from the name. Set your own id when you need a stable name for event prefixes or for debugging.

## 12: What does defaultOpen do on a plugin?

It opens that plugin tab when the devtools open for the first time and no other plugin is active. It defaults to false.

## 13: What is the config prop for?

It sets the starting options for the shell, such as the trigger position, the theme and the hotkeys. The values are saved to local storage after the first load. After that, the settings panel changes them.

## 14: Where does TanStack Devtools store its settings?

It uses two local storage keys: `tanstack_devtools_settings` for the saved settings and `tanstack_devtools_state` for the UI state, such as the active tab and the panel height.

## 15: What does the defaultOpen config option do?

It opens the devtools panel when the page loads. It is a shell option, so it is different from the plugin field with the same name. It defaults to false.

## 16: What does hideUntilHover do?

It hides the trigger button until the mouse moves over it. The default is false.

## 17: What are the two trigger modes?

`floating` is the default. The trigger can be dragged anywhere on the screen. `fixed` keeps the trigger at one of the positions set by the `position` option.

## 18: Which positions can a fixed trigger use?

The allowed values are `top-left`, `top-right`, `bottom-left`, `bottom-right`, `middle-left` and `middle-right`. The default is `bottom-right`.

## 19: What are the default hotkeys?

The open hotkey is `["Control", "~"]`. The source inspector hotkey is `["Shift", "Alt", "CtrlOrMeta"]`. You can change both with the `openHotkey` and `inspectHotkey` options.

## 20: Which themes does the panel support?

The panel supports `light` and `dark`. Set the `theme` option in the config to choose one.

## 21: What does triggerHidden do?

It hides the trigger button completely. The open hotkey still works, so the panel can still be opened.

## 22: What does panelLocation control?

It sets where the panel opens. The value is `top` or `bottom`.

## 23: How does requireUrlFlag work?

When `requireUrlFlag` is true, the devtools stay hidden unless the page URL includes the flag. The flag name comes from `urlFlag`, which defaults to `tanstack-devtools`. This is useful for staging sites.

## 24: What is eventBusConfig used for?

It configures the client side of the event bus. The options include `debug`, `connectToServerBus`, `host`, `port` and `protocol`. Most apps only change `debug` while they are working on a plugin.

## 25: What is the default port for the server event bus?

The default port is 4206. The Vite plugin starts the server event bus on that port during development, unless you change `eventBusConfig.port`.

## 26: What does customTrigger do in the React adapter?

It replaces the default trigger button with your own element. You can pass an element, or a function that receives the mount element and the props. The props include the current theme.

## 27: What is the EventClient class?

It comes from `@tanstack/devtools-event-client`. A plugin uses it to send events to the devtools and to listen for events from the devtools. You create one client per plugin and pass the plugin id to it.

```ts
import { EventClient } from "@tanstack/devtools-event-client";

const client = new EventClient<{ "cart-changed": { items: number } }>({
  pluginId: "cart",
});

client.emit("cart-changed", { items: 3 });
```

## 28: How does EventClient name its events?

It adds the plugin id before the event name. An event named `cart-changed` from the plugin `cart` is sent as `cart:cart-changed`.

## 29: What does the on method return?

It returns an unsubscribe function. Call that function when the plugin no longer needs the listener, for example when its component unmounts.

## 30: What does getPluginId return?

It returns the plugin id string that the client was created with.

## 31: What does the debug option do on EventClient?

When it is true, the client logs its internal steps to the console. The log lines start with the plugin id. The default is false.

## 32: What does the Vite plugin add?

It adds source inspection, console piping, enhanced console logs and a server event bus. It also removes the devtools code from production builds by default.

## 33: How do you add the Vite plugin?

Import `devtools` from `@tanstack/devtools-vite` and add `devtools()` to the `plugins` array in `vite.config.ts`.

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import { devtools } from "@tanstack/devtools-vite";

export default defineConfig({
  plugins: [devtools(), react()],
});
```

## 34: What does defineDevtoolsConfig do?

It is a helper for writing the Vite plugin options with type checking. It returns the object you pass to it, so it changes nothing at runtime.

## 35: What does injectSource do in the Vite plugin?

It adds source location data to JSX in development mode. The source inspector uses that data to find the file for a clicked element. It is on by default.

## 36: What does sourceAction control?

It sets what happens when you click an element in the source inspector. `ide-warp` opens the file in your editor through the Vite plugin. `copy-path` copies the file path to the clipboard. The default is `ide-warp`.

## 37: What does consolePiping do?

It sends console output from the browser to the dev server terminal. The `levels` option chooses which console levels are sent. By default, all five levels are sent: log, warn, error, info and debug.

## 38: Can you use TanStack Devtools outside React?

Yes. The core shell is built with Solid.js, and the overview page describes it as framework-agnostic. The React adapter is one of several ways to mount it. Use the adapter that matches your framework.

## 39: What does the core package do that the adapter does not?

The core package holds the shell logic: the trigger, the panel, the tabs, the settings and the plugin layout. The React adapter mounts that core and renders your React plugins into it.

## 40: Is TanStack Devtools ready for production apps?

The project is in alpha as of December 2026. Pin the package versions, keep all devtools packages on matching releases and read the release notes before you upgrade.

# Moderate Questions (41-80)

## 41: How do you write a plugin that adds its own tab in React?

Pass an object with `name` and `render` to the `plugins` prop. Put your panel component in `render`.

```tsx
function QueuePanel() {
  return <div>Queue: 4 jobs waiting</div>;
}

<TanStackDevtools plugins={[{ name: "Queue", render: <QueuePanel /> }]} />;
```

## 42: How do you open a plugin tab automatically on first load?

Set `defaultOpen: true` on that plugin. The core opens it when no other plugin is active yet. Use it for one plugin only, so the first view is clear.

## 43: How do you keep devtools hidden unless someone asks for them?

Set `requireUrlFlag: true` in the config. Then the devtools only appear when the URL contains the flag, such as `?tanstack-devtools`. You can change the flag name with `urlFlag`.

## 44: How do you keep devtools out of end-to-end test runs?

Set `hideInAutomation: true`. The core checks `navigator.webdriver`, which browsers set during automation with tools such as Playwright. When that flag is set, the devtools do not render, so test selectors do not match devtools elements.

## 45: How do you keep devtools in a production build on purpose?

Set `removeDevtoolsOnBuild: false` in the `devtools()` options of the Vite plugin. Remember that the shell and plugins then ship in your bundle, so think about the size and the data they expose.

## 46: Why should all devtools packages use matching versions?

The packages share an event protocol and a plugin lifecycle. A shell and a plugin built from different releases can fail quietly. The plugin may appear in the tab list but not show data. Update the packages together.

## 47: How do you replace the default trigger with your own button?

Pass `customTrigger` in the `config` prop. The React adapter takes an element or a function. The function gets the mount element and the props, which include the theme.

```tsx
<TanStackDevtools
  config={{
    customTrigger: (el, { theme }) => <button>Devtools ({theme})</button>,
  }}
/>
```

## 48: How do you use the devtools when a modal dialog is open?

Set `openAsModal: true`. The panel moves above a dialog opened with `dialog.showModal()`. The trigger is inert while the dialog is open, so open the panel with the hotkey.

## 49: What does copy-path do when you click an inspected element?

It copies the source file path to the clipboard. Use it when your editor is not reachable from the browser.

## 50: How do you send source inspector clicks to your own endpoint?

Set `openSourceUrl` to a function. The function receives the value of `data-tsd-source` and returns a URL or a path.

```ts
openSourceUrl: (source) => `/api/open-editor?at=${encodeURIComponent(source)}`;
```

## 51: Why is openSourceUrl a function and not a string?

Settings are saved to local storage, and saved settings win over the config on the next load. A string would keep the first value forever. Functions are dropped when settings are converted to JSON, so this option never gets saved.

## 52: How do you change the open hotkey?

Set `openHotkey` to an array of key names. The modifier names are `Alt`, `Control`, `Meta`, `Shift` and `CtrlOrMeta`. Other values are plain key names, such as `"~"`.

## 53: How do you pin the trigger to a corner?

Set `triggerMode: 'fixed'` and choose a `position`, such as `top-right`. A fixed trigger stays at that place and does not move when dragged.

## 54: What does triggerCorner do?

It records the corner a floating trigger is pinned to. When the page loads or resizes, the trigger moves back to that corner. Without it, the saved coordinates are clamped back into view.

## 55: What is triggerEdge?

It is set when a user drags the floating trigger off a screen edge to hide it. The trigger turns into a thin tab on that edge. Clicking the tab opens the panel, and dragging it pulls the trigger back out.

## 56: Why does a change to config have no effect after a reload?

The first load copies the config into local storage. Later loads read the saved values, so a new config value does not replace them. Clear the two `tanstack_devtools` keys in local storage, or change the setting in the settings panel.

## 57: How do you reset all devtools settings for one browser?

Remove the `tanstack_devtools_settings` and `tanstack_devtools_state` keys from local storage. Reload the page and the devtools start from the config again.

## 58: How does the React adapter show plugin UI?

It stores the mount elements that the core gives it. Then it uses `createPortal` to draw each plugin's React tree into those elements. Your plugin keeps React state and context from the app.

## 59: Why does the React adapter use portals?

A portal keeps the plugin in the React tree. It can read context and hooks from the app. The core still owns the DOM around it, so the tabs and the panel layout stay in the shell.

## 60: What props does a render function receive?

It receives the mount element and a props object of type `TanStackDevtoolsPluginProps`. The props have `theme`, which is `light` or `dark`, and `devtoolsOpen`, which is a boolean.

## 61: How can a plugin react to the panel being opened or closed?

Read `devtoolsOpen` from the props that the render function receives. Use it to pause expensive work while the panel is closed.

## 62: How do you make a plugin match the current theme?

Read `theme` from the render props and use it to pick the styles. The shell can switch between light and dark, so the plugin should not hard-code one palette.

## 63: Can the plugin name be more than a string?

Yes. In React, `name` can be a string or an element or function. The function gets the mount element for the tab label. Use a string in most cases.

## 64: How do you type the events that a plugin emits?

Pass a type map to the generic on `EventClient`. Each key is an event name and each value is the payload type. Then `emit` and `on` check the names and payloads at compile time.

```ts
type CacheEvents = {
  "entry-added": { key: string };
  "entry-removed": { key: string };
};

const client = new EventClient<CacheEvents>({ pluginId: "cache" });
```

## 65: How would a data library send its state to devtools?

It creates an `EventClient` with its own plugin id. It calls `emit` each time the state changes, with a small payload. The plugin then listens for those events and renders them.

## 66: How do you listen to every event that belongs to your plugin?

Use `onAllPluginEvents`. It calls your callback for events that match the plugin id of the client.

## 67: What is the difference between on and onAll?

`on` listens to one event name, such as `state`. `onAll` listens to every event on the shared channel, from every plugin. Use `on` for most work and `onAll` only for tools that record events.

## 68: What does withEventTarget do in on?

It also sends the event to an internal `EventTarget` owned by the client. Code in the same app can listen to that target without going through the devtools bus.

## 69: What happens when you emit before the devtools have connected?

The client queues the event. It starts a connect loop and retries until the bus answers. When the bus connects, the queued events are sent in order.

## 70: What does enabled: false do on EventClient?

Emit calls and listeners do nothing, and the methods return a no-op unsubscribe. Use it in tests or in builds where the plugin should stay silent.

## 71: What does reconnectEveryMs control?

It sets the time between connect attempts. The default is 300 milliseconds. The client tries up to five times, and then it gives up on the bus for that page load.

## 72: What happens to events after the client gives up on the bus?

The client stops sending them to the bus. It logs the failure when `debug` is on. Events are not held forever, so a late devtools shell does not get an old backlog.

## 73: How does the browser client find the server event bus?

It uses the `eventBusConfig` values from the React adapter. Its `host`, `port` and `protocol` options point at the server. The port defaults to 4206, the host to `localhost` and the protocol to `http`. The `connectToServerBus` option tells the client to use the server bus.

## 74: How do you move the server event bus to another port?

Pass `eventBusConfig` to the Vite plugin with a `port` value. Then pass the same port to the adapter's `eventBusConfig`, so the browser connects to the right place.

## 75: What does enhancedLogs add to the console?

It improves the logs that the devtools pipe to the terminal. The option is on by default, and you can turn it off with `enhancedLogs: { enabled: false }`.

## 76: How do you limit console piping to errors only?

Set `consolePiping: { levels: ['error'] }` in the `devtools()` options. Only the listed levels are sent to the dev server.

## 77: What is the injectSource ignore option for?

It takes a list of files to skip when source data is added to JSX. Use it for generated code or third-party components that you do not want to annotate.

## 78: What does removeDevtoolsOnBuild do?

When it is true, which is the default, the Vite plugin removes devtools code from the production build. Set it to false only when you want the devtools in production.

## 79: What is the Marketplace in TanStack Devtools?

The overview page describes a Marketplace where plugins can be shared and installed. Check the current docs for the exact steps, because the feature is new and may change.

## 80: How does a plugin event travel from the app to the panel?

The plugin calls `emit`, and the event name gets the plugin id added. The client sends the event to the shell through the global event target, or queues it until the bus is ready. The shell then calls the listeners that the panel registered.

# Advanced Questions (81-120)

## 81: How is the TanStack Devtools architecture split?

The core package runs the shell. It owns the trigger, the panel, the tabs, the settings and the layout. Plugins hook into the shell through a plugin list. The event bus carries messages between plugins and the shell. Adapters such as the React one mount the core and render framework UI into it.

## 82: Why is the shell written in Solid while many apps use React?

The overview page says the core shell is built with Solid.js. The shell does not need to match the framework of the app. The React adapter lets React plugins render inside that shell with portals, so a React app does not need to run its own copy of the shell UI.

## 83: How does the core store devtools state?

It keeps two parts: settings and UI state. Settings hold options such as the theme and the hotkeys. UI state holds the active tab, the panel height, the layout and whether the panel is open. Both parts are saved to local storage under their own keys.

## 84: How does the layout tree work?

The layout is a tree. A group node holds a list of plugin tabs and one active index. A split node divides space by rows or columns, with a size fraction for each child. The tree decides which plugin panes are visible.

## 85: Why does the layout tree matter for the active plugins?

The layout is the only record of which plugins are open. The list of active plugins is derived from it, so the two cannot get out of sync. Changing the layout changes what is open.

## 86: How many plugin panes can be open at once?

The source limits active plugins to three. The constant is `MAX_ACTIVE_PLUGINS`, and the overview page says the panel can run up to three panes. Design your plugins with that limit in mind.

## 87: What happens when you pass an inline plugins array in React?

The React adapter runs `useMemo` with `plugins` as the dependency. An inline array is a new array on every render, so the memo runs again. Then the effect calls `setConfig` again. Move the array to module scope or wrap it in `useMemo` in your component.

## 88: Why is customTrigger kept out of local storage?

The adapter removes `customTrigger` from the config before it creates the core. The trigger is a function or an element, which cannot be saved as JSON. The core then keeps the trigger only for the current page load.

## 89: How does the React adapter clean up on unmount?

The mount effect returns a cleanup function that calls `devtools.unmount()`. When the component is removed, the core releases its DOM and listeners.

## 90: How does StrictMode affect the React adapter?

In development, React runs effects twice. The adapter mounts, unmounts and mounts again. The cleanup function has to be safe to run that way, and the adapter's cleanup calls unmount, so the second mount starts clean.

## 91: Why does the React adapter keep separate state for containers and components?

Plugin containers and plugin components are stored in different maps. The core gives the adapter a container element first. The adapter then stores the React element for that container id. This keeps the DOM node and the React tree in sync when plugins are added or removed.

## 92: How does the event client wait for the bus?

When the client is not connected, it dispatches a `tanstack-connect` event. It does this at the start and then at each interval set by `reconnectEveryMs`. It stops after five attempts. A `tanstack-connect-success` event tells it that the bus is ready.

## 93: Which global event names does the event client use?

It uses `tanstack-dispatch-event` to send a plugin event to the bus. It listens on `tanstack-devtools-global` for events from every plugin. The connect flow uses `tanstack-connect` and `tanstack-connect-success`. Those names are internal, so write your plugin against the public methods.

## 94: How does the event client pick its event target?

It checks in this order: a global `__TANSTACK_EVENT_TARGET__` set by the server bus, then `window`, then a new `EventTarget`. If none is available, it uses a no-op target. That last case covers non-web runtimes.

## 95: What transports does the client event bus support?

The client code has connect paths for server-sent events and for WebSocket. The bus tries to reach the server bus at the host and port from the config. Read the event bus source for the current fallback order before you depend on it.

## 96: Why should devtools stay out of production bundles?

The devtools show app state, events and source paths. Some features, such as the source inspector, call endpoints that only exist in the dev server. Keeping them out of the bundle also keeps the bundle small and avoids exposing internal data.

## 97: What is the risk with openSourceUrl?

The endpoint you build opens files on the developer machine. It must only open files inside the project. Validate the `source` value on the server, and keep the endpoint available only in development.

## 98: What does ide-warp depend on?

It sends a request to the `__tsd/open-source` endpoint that the Vite plugin serves. The endpoint opens the file in the editor. If you use another bundler or a custom dev server, you must provide your own endpoint through `openSourceUrl`.

## 99: How can console piping affect performance?

Every piped message is sent from the browser to the dev server. A busy page with many logs can slow the dev server and fill the terminal. Limit `levels`, or turn piping off for noisy pages.

## 100: How do you keep a plugin cheap to run?

Emit small summaries instead of whole state trees. Skip emits while `devtoolsOpen` is false, if the data is only shown in the panel. Use one event per change, and avoid a new event on every render.

## 101: How do you test a plugin without the devtools shell?

Create the `EventClient` with `enabled: false` in tests. The emit calls then do nothing, and the listeners return no-op unsubscribe functions. You can test the rest of the plugin with plain unit tests.

## 102: How do you test a devtools-aware app with Playwright?

Keep `hideInAutomation` on. The devtools do not render when `navigator.webdriver` is set, so the page under test has no extra trigger or panel. Test the devtools behavior in a separate run if you need it.

## 103: How would you show devtools on a staging site only?

Set `requireUrlFlag: true` and pick a `urlFlag`. For the staging build, set `removeDevtoolsOnBuild: false` in the Vite plugin. Production builds keep the default, so the code is removed there.

## 104: How do you use TanStack Devtools in a Next.js app?

Mount the component from a client component. The React adapter file has a `'use client'` directive, so it can be imported from a client module. Keep the mount inside a component that runs on the client, not in a server component.

## 105: What breaks when a dialog is open and the devtools are hidden behind it?

The browser makes the rest of the page inert when a modal dialog is open. The devtools trigger then cannot be clicked. Turn on `openAsModal` and open the panel with the hotkey.

## 106: How should a team pick which plugins to open by default?

Use `defaultOpen` on at most one plugin. Pick the one that matters most during a normal debugging session. Users can open others from the tab list, and the three pane limit still applies.

## 107: How would you expose app state to a plugin without a global store?

Create a shared `EventClient` in the app module. Emit state changes from the store code, and let the plugin subscribe to them. The plugin never reads the store directly, so the app keeps control of what gets shared.

## 108: How does TanStack Devtools differ from a browser extension?

The devtools run inside the page. They work in any browser, on any machine, and in CI tests that load the app. A browser extension runs outside the page and needs installing on each browser. The in-page shell can use the app's own React tree and state.

## 109: When should you write a plugin instead of logging to the console?

Write a plugin when you need live state, a repeated view, or a control you use often. Logs are fine for a one-time check. A plugin gives you a tab that updates as the app runs.

## 110: How do you name plugin ids for a shared codebase?

Use a stable, lowercase id per feature, such as `checkout-cart`. Avoid ids that depend on runtime data. The id becomes part of every event name, so renaming it later breaks listeners.

## 111: What should you check when a plugin tab shows nothing?

Check that the `render` value returns an element or runs the mount code. Check the plugin id and the versions of the devtools packages. Turn on `debug` in `eventBusConfig` and in the plugin's `EventClient` to see the connect flow.

## 112: What should you check when plugin events never arrive?

Make sure the Vite plugin runs and the server bus started on port 4206 or your chosen port. Check that the adapter's `eventBusConfig` matches that host and port. Check that the plugin uses the same event name on both sides.

## 113: Why does the source inspector do nothing in some builds?

The `injectSource` step only runs in development mode. A production build has no source data, so the inspector has nothing to click. Use the dev server to test the inspector.

## 114: How would you handle a plugin that breaks the shell?

Wrap the plugin's own UI in a React error boundary, so a crash stays inside that tab. Keep the plugin code small and avoid heavy work in the render path. Remove the plugin from the `plugins` list to confirm that it is the cause.

## 115: What is the trade-off of a fixed trigger over a floating one?

A fixed trigger is easy to find, because it always sits in one place. It can cover page content in that corner. A floating trigger can be moved out of the way, but users may lose track of it after a drag.

## 116: How should a team think about alpha APIs?

Pin the exact versions in the lockfile. Read the release notes before each upgrade, and test the plugins after each change. Keep plugin code behind a small wrapper, so one API change touches one file.

## 117: What should you check before adopting a plugin from the Marketplace?

Check who maintains it, what data it reads and what it sends. Review the code, since a plugin runs inside your page. Prefer plugins from the TanStack team or from teams you already trust.

## 118: How do the Vite plugin and the React adapter share configuration?

They do not share one config object. The Vite plugin reads its own options, such as the bus port and the log levels. The React adapter reads the shell and bus options. Keep the port and host values the same on both sides.

## 119: How would you design a plugin for an app with many routes?

Subscribe to route changes through events, and keep the plugin view focused on the current route. Use a stable plugin id for the whole app, so the tab stays in the same place as the user moves around. Avoid one plugin instance per route.

## 120: What should a senior developer say about TanStack Devtools in an interview?

It is a shared, in-page devtools shell with a plugin API and an event bus. It is in alpha, so the answer should include the risks: version drift, API changes and production exposure. A strong answer also covers how plugins are tested and how the dev-only tools stay out of production builds.
