# Electron and Tauri Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about Tauri and how it compares with Electron: 50 easy, 50 moderate and 50 advanced. The answers target the Tauri 2 API (the 2.x line, stable since October 2024). Electron basics are in [electron.md](electron.md), so this file focuses on Tauri and the trade-offs between the two.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Tauri?](#1-what-is-tauri)
- [2: How does Tauri differ from Electron at a high level?](#2-how-does-tauri-differ-from-electron-at-a-high-level)
- [3: What language is the Tauri backend written in?](#3-what-language-is-the-tauri-backend-written-in)
- [4: Which webview does Tauri use on each operating system?](#4-which-webview-does-tauri-use-on-each-operating-system)
- [5: What is the src-tauri folder?](#5-what-is-the-src-tauri-folder)
- [6: What is tauri.conf.json used for?](#6-what-is-tauriconfjson-used-for)
- [7: What does the identifier field in tauri.conf.json do?](#7-what-does-the-identifier-field-in-tauriconfjson-do)
- [8: What is the frontendDist setting?](#8-what-is-the-frontenddist-setting)
- [9: What is devUrl and when is it used?](#9-what-is-devurl-and-when-is-it-used)
- [10: How do you start a Tauri app in development?](#10-how-do-you-start-a-tauri-app-in-development)
- [11: How do you create a new Tauri 2 project?](#11-how-do-you-create-a-new-tauri-2-project)
- [12: What is a Tauri command?](#12-what-is-a-tauri-command)
- [13: How do you call a Rust command from JavaScript?](#13-how-do-you-call-a-rust-command-from-javascript)
- [14: What does the invoke function return?](#14-what-does-the-invoke-function-return)
- [15: How do you register commands with the app?](#15-how-do-you-register-commands-with-the-app)
- [16: What is a capability in Tauri 2?](#16-what-is-a-capability-in-tauri-2)
- [17: Where do capability files live?](#17-where-do-capability-files-live)
- [18: What does the core:default permission cover?](#18-what-does-the-coredefault-permission-cover)
- [19: What is a permission in Tauri 2?](#19-what-is-a-permission-in-tauri-2)
- [20: What is the difference between a plugin and a command?](#20-what-is-the-difference-between-a-plugin-and-a-command)
- [21: How do you add a plugin in Tauri 2?](#21-how-do-you-add-a-plugin-in-tauri-2)
- [22: What is the opener plugin used for?](#22-what-is-the-opener-plugin-used-for)
- [23: How do you send an event from Rust to the frontend?](#23-how-do-you-send-an-event-from-rust-to-the-frontend)
- [24: How do you listen for an event in the frontend?](#24-how-do-you-listen-for-an-event-in-the-frontend)
- [25: What is Tauri state and how do you manage it?](#25-what-is-tauri-state-and-how-do-you-manage-it)
- [26: How do you get the current window in JavaScript?](#26-how-do-you-get-the-current-window-in-javascript)
- [27: What does withGlobalTauri do?](#27-what-does-withglobaltauri-do)
- [28: What is tauri::Builder?](#28-what-is-tauribuilder)
- [29: What is the setup hook?](#29-what-is-the-setup-hook)
- [30: How do you pass arguments to a command?](#30-how-do-you-pass-arguments-to-a-command)
- [31: Why are command argument names camelCase in JavaScript?](#31-why-are-command-argument-names-camelcase-in-javascript)
- [32: What happens when a command returns Result?](#32-what-happens-when-a-command-returns-result)
- [33: Do commands need to be async?](#33-do-commands-need-to-be-async)
- [34: What is the Tauri CLI?](#34-what-is-the-tauri-cli)
- [35: What does a production build produce?](#35-what-does-a-production-build-produce)
- [36: What is a bundle in Tauri?](#36-what-is-a-bundle-in-tauri)
- [37: Which platforms does Tauri 2 support?](#37-which-platforms-does-tauri-2-support)
- [38: What is mobile support in Tauri 2?](#38-what-is-mobile-support-in-tauri-2)
- [39: What is the Content Security Policy setting?](#39-what-is-the-content-security-policy-setting)
- [40: Can you use npm packages in the frontend?](#40-can-you-use-npm-packages-in-the-frontend)
- [41: What is the difference between the frontend and the Rust core?](#41-what-is-the-difference-between-the-frontend-and-the-rust-core)
- [42: How do you find the app data folder from JavaScript?](#42-how-do-you-find-the-app-data-folder-from-javascript)
- [43: How do you read a text file from the frontend?](#43-how-do-you-read-a-text-file-from-the-frontend)
- [44: What is a window label?](#44-what-is-a-window-label)
- [45: What is a WebviewWindow?](#45-what-is-a-webviewwindow)
- [46: How do you show a file picker?](#46-how-do-you-show-a-file-picker)
- [47: What is the version field in tauri.conf.json?](#47-what-is-the-version-field-in-tauriconfjson)
- [48: What does productName do?](#48-what-does-productname-do)
- [49: What do I need installed before I can build a Tauri app?](#49-what-do-i-need-installed-before-i-can-build-a-tauri-app)
- [50: What is a sidecar?](#50-what-is-a-sidecar)

### Moderate Questions (51-100)

- [51: How do you write a fs scope so the app reads only one folder?](#51-how-do-you-write-a-fs-scope-so-the-app-reads-only-one-folder)
- [52: What is the difference between a permission and a scope?](#52-what-is-the-difference-between-a-permission-and-a-scope)
- [53: What are permission sets?](#53-what-are-permission-sets)
- [54: How do you give a second window different permissions?](#54-how-do-you-give-a-second-window-different-permissions)
- [55: How do you open a URL in the default browser?](#55-how-do-you-open-a-url-in-the-default-browser)
- [56: How should long-running work report progress to the frontend?](#56-how-should-long-running-work-report-progress-to-the-frontend)
- [57: When do you pick events over channels?](#57-when-do-you-pick-events-over-channels)
- [58: How do you handle a Rust panic inside a command?](#58-how-do-you-handle-a-rust-panic-inside-a-command)
- [59: How do you define a custom error type for commands?](#59-how-do-you-define-a-custom-error-type-for-commands)
- [60: How do you share a database connection across commands?](#60-how-do-you-share-a-database-connection-across-commands)
- [61: What is the Tauri store plugin?](#61-what-is-the-tauri-store-plugin)
- [62: How do you save and read settings with the store plugin?](#62-how-do-you-save-and-read-settings-with-the-store-plugin)
- [63: What is the SQL plugin used for?](#63-what-is-the-sql-plugin-used-for)
- [64: What is the single instance plugin?](#64-what-is-the-single-instance-plugin)
- [65: How does autostart work?](#65-how-does-autostart-work)
- [66: How do you show a system notification?](#66-how-do-you-show-a-system-notification)
- [67: How do you register a global shortcut?](#67-how-do-you-register-a-global-shortcut)
- [68: What is the clipboard manager plugin?](#68-what-is-the-clipboard-manager-plugin)
- [69: What is the os plugin?](#69-what-is-the-os-plugin)
- [70: What is the process plugin?](#70-what-is-the-process-plugin)
- [71: How does the updater plugin work?](#71-how-does-the-updater-plugin-work)
- [72: Why does the updater need signing keys?](#72-why-does-the-updater-need-signing-keys)
- [73: What does the updater configuration look like?](#73-what-does-the-updater-configuration-look-like)
- [74: How do you check for an update from JavaScript?](#74-how-do-you-check-for-an-update-from-javascript)
- [75: How do you build the app with a specific Rust target?](#75-how-do-you-build-the-app-with-a-specific-rust-target)
- [76: What is a universal macOS build?](#76-what-is-a-universal-macos-build)
- [77: What are the common causes of a slow Tauri build?](#77-what-are-the-common-causes-of-a-slow-tauri-build)
- [78: How do you set the window title and size in config?](#78-how-do-you-set-the-window-title-and-size-in-config)
- [79: How do you create a window without a title bar?](#79-how-do-you-create-a-window-without-a-title-bar)
- [80: What is a custom titlebar and what is the drag region?](#80-what-is-a-custom-titlebar-and-what-is-the-drag-region)
- [81: How do you prevent the window from closing without confirmation?](#81-how-do-you-prevent-the-window-from-closing-without-confirmation)
- [82: How do you run code only in the Rust side when the app starts?](#82-how-do-you-run-code-only-in-the-rust-side-when-the-app-starts)
- [83: How does the frontend know a Rust background task finished?](#83-how-does-the-frontend-know-a-rust-background-task-finished)
- [84: How do you run blocking work in a command?](#84-how-do-you-run-blocking-work-in-a-command)
- [85: What is the Tauri IPC cost compared with a normal function call?](#85-what-is-the-tauri-ipc-cost-compared-with-a-normal-function-call)
- [86: How do you send binary data to a command?](#86-how-do-you-send-binary-data-to-a-command)
- [87: What is a Tauri webview file protocol and when is it used?](#87-what-is-a-tauri-webview-file-protocol-and-when-is-it-used)
- [88: How do you open a second window at runtime?](#88-how-do-you-open-a-second-window-at-runtime)
- [89: What is the difference between a window and a webview in Tauri?](#89-what-is-the-difference-between-a-window-and-a-webview-in-tauri)
- [90: How do you debug the frontend in a Tauri app?](#90-how-do-you-debug-the-frontend-in-a-tauri-app)
- [91: How do you debug the Rust side?](#91-how-do-you-debug-the-rust-side)
- [92: How do you write unit tests for commands?](#92-how-do-you-write-unit-tests-for-commands)
- [93: How do you test the frontend that calls Tauri?](#93-how-do-you-test-the-frontend-that-calls-tauri)
- [94: What does the tauri info command show?](#94-what-does-the-tauri-info-command-show)
- [95: How do you change the app icon?](#95-how-do-you-change-the-app-icon)
- [96: What is the difference between Cargo features and plugins?](#96-what-is-the-difference-between-cargo-features-and-plugins)
- [97: How do you add a system tray icon?](#97-how-do-you-add-a-system-tray-icon)
- [98: How do you handle a deep link such as myapp://open?](#98-how-do-you-handle-a-deep-link-such-as-myappopen)
- [99: How do you use an npm build tool with Tauri?](#99-how-do-you-use-an-npm-build-tool-with-tauri)
- [100: What is the most common mistake when a new Tauri command does not work?](#100-what-is-the-most-common-mistake-when-a-new-tauri-command-does-not-work)

### Advanced Questions (101-150)

- [101: How does Tauri's IPC work under the hood?](#101-how-does-tauris-ipc-work-under-the-hood)
- [102: Why does Tauri 2 check the origin of an IPC call?](#102-why-does-tauri-2-check-the-origin-of-an-ipc-call)
- [103: How do remote URLs get IPC access in Tauri 2?](#103-how-do-remote-urls-get-ipc-access-in-tauri-2)
- [104: What is the isolation pattern in Tauri?](#104-what-is-the-isolation-pattern-in-tauri)
- [105: How does Tauri's security model compare with Electron's?](#105-how-does-tauris-security-model-compare-with-electrons)
- [106: What does it mean that Electron exposes Node.js and Tauri does not?](#106-what-does-it-mean-that-electron-exposes-nodejs-and-tauri-does-not)
- [107: What are the trade-offs of Rust for the backend compared with Node.js?](#107-what-are-the-trade-offs-of-rust-for-the-backend-compared-with-nodejs)
- [108: How do you call a Node.js library from a Tauri app?](#108-how-do-you-call-a-nodejs-library-from-a-tauri-app)
- [109: How do sidecars get built and packaged?](#109-how-do-sidecars-get-built-and-packaged)
- [110: Why should a sidecar have a strict argument scope?](#110-why-should-a-sidecar-have-a-strict-argument-scope)
- [111: How does the shell plugin differ from the Rust std process API?](#111-how-does-the-shell-plugin-differ-from-the-rust-std-process-api)
- [112: How do you design a command API that stays safe?](#112-how-do-you-design-a-command-api-that-stays-safe)
- [113: How do you guard against path traversal in a file command?](#113-how-do-you-guard-against-path-traversal-in-a-file-command)
- [114: How does the Tauri updater compare with electron-updater or Squirrel?](#114-how-does-the-tauri-updater-compare-with-electron-updater-or-squirrel)
- [115: How do you design a release pipeline for Tauri?](#115-how-do-you-design-a-release-pipeline-for-tauri)
- [116: Why does macOS notarization matter for Tauri apps?](#116-why-does-macos-notarization-matter-for-tauri-apps)
- [117: What is the memory footprint difference between Tauri and Electron?](#117-what-is-the-memory-footprint-difference-between-tauri-and-electron)
- [118: Why can a Tauri app look different on Windows and Linux?](#118-why-can-a-tauri-app-look-different-on-windows-and-linux)
- [119: How do you handle the WebKitGTK version differences on Linux?](#119-how-do-you-handle-the-webkitgtk-version-differences-on-linux)
- [120: What is the cost of Chromium consistency in Electron?](#120-what-is-the-cost-of-chromium-consistency-in-electron)
- [121: How does Tauri handle a bug in the system webview?](#121-how-does-tauri-handle-a-bug-in-the-system-webview)
- [122: What is the trade-off of Tauri's Rust core for teams that only know JavaScript?](#122-what-is-the-trade-off-of-tauris-rust-core-for-teams-that-only-know-javascript)
- [123: How do you share types between the Rust commands and the TypeScript frontend?](#123-how-do-you-share-types-between-the-rust-commands-and-the-typescript-frontend)
- [124: How do you handle state that must survive an app restart?](#124-how-do-you-handle-state-that-must-survive-an-app-restart)
- [125: How do you design a multi-window app with shared state?](#125-how-do-you-design-a-multi-window-app-with-shared-state)
- [126: How do you run a database migration when the app updates?](#126-how-do-you-run-a-database-migration-when-the-app-updates)
- [127: What is a good way to organize a large Tauri Rust crate?](#127-what-is-a-good-way-to-organize-a-large-tauri-rust-crate)
- [128: How does the Tauri build differ between dev and release?](#128-how-does-the-tauri-build-differ-between-dev-and-release)
- [129: How do you reduce the size of a Tauri release build?](#129-how-do-you-reduce-the-size-of-a-tauri-release-build)
- [130: How do you profile a slow command?](#130-how-do-you-profile-a-slow-command)
- [131: How do you handle very large results from a command?](#131-how-do-you-handle-very-large-results-from-a-command)
- [132: How does Tauri handle multiple webviews in one window?](#132-how-does-tauri-handle-multiple-webviews-in-one-window)
- [133: How would you design an app that runs an AI model locally?](#133-how-would-you-design-an-app-that-runs-an-ai-model-locally)
- [134: What is the risk of using remote content inside a Tauri window?](#134-what-is-the-risk-of-using-remote-content-inside-a-tauri-window)
- [135: How do you handle offline first behavior?](#135-how-do-you-handle-offline-first-behavior)
- [136: How do you handle authentication in a Tauri app?](#136-how-do-you-handle-authentication-in-a-tauri-app)
- [137: What does Electron offer that Tauri does not do the same way?](#137-what-does-electron-offer-that-tauri-does-not-do-the-same-way)
- [138: What does Tauri offer that Electron does not do the same way?](#138-what-does-tauri-offer-that-electron-does-not-do-the-same-way)
- [139: How do you migrate an Electron app to Tauri?](#139-how-do-you-migrate-an-electron-app-to-tauri)
- [140: What parts of an Electron app are hardest to move to Tauri?](#140-what-parts-of-an-electron-app-are-hardest-to-move-to-tauri)
- [141: How do you keep a Tauri app and an Electron app in sync during a migration?](#141-how-do-you-keep-a-tauri-app-and-an-electron-app-in-sync-during-a-migration)
- [142: How do you measure whether moving to Tauri was worth it?](#142-how-do-you-measure-whether-moving-to-tauri-was-worth-it)
- [143: How do you handle a crash in the Tauri core?](#143-how-do-you-handle-a-crash-in-the-tauri-core)
- [144: How do you design an app that must work when the network is slow?](#144-how-do-you-design-an-app-that-must-work-when-the-network-is-slow)
- [145: What are the trade-offs of doing HTTP in Rust rather than in the frontend?](#145-what-are-the-trade-offs-of-doing-http-in-rust-rather-than-in-the-frontend)
- [146: How do you handle proxy and certificate settings in Tauri?](#146-how-do-you-handle-proxy-and-certificate-settings-in-tauri)
- [147: How would you evaluate Tauri against Electron for a new product?](#147-how-would-you-evaluate-tauri-against-electron-for-a-new-product)
- [148: What are the main risks of picking Tauri for a product that ships on many Linux distributions?](#148-what-are-the-main-risks-of-picking-tauri-for-a-product-that-ships-on-many-linux-distributions)
- [149: How do you keep the Tauri dependencies secure over time?](#149-how-do-you-keep-the-tauri-dependencies-secure-over-time)
- [150: What would you check before shipping a Tauri 2 app to production?](#150-what-would-you-check-before-shipping-a-tauri-2-app-to-production)

---

# Easy Questions (1-50)

## 1: What is Tauri?

Tauri is a framework for building desktop and mobile apps with a web frontend and a Rust backend. The frontend runs in the operating system's own webview, so the app does not ship a copy of Chromium. The Rust side handles system access, windows and anything that needs native code.

## 2: How does Tauri differ from Electron at a high level?

Electron bundles Chromium and Node.js in every app. Tauri uses the webview that the operating system already has and a Rust core process. As a result Tauri apps are usually much smaller, but the frontend can render slightly differently from one OS to another because each OS uses a different webview engine.

## 3: What language is the Tauri backend written in?

The backend is written in Rust. The default project template creates a Rust crate in a folder called src-tauri. You can write plugins and commands in Rust, and you call them from JavaScript or TypeScript in the frontend.

## 4: Which webview does Tauri use on each operating system?

Tauri uses WebView2 on Windows (Chromium based, from Microsoft Edge), WKWebView on macOS and iOS, and WebKitGTK on Linux. Android uses the system WebView. Because of this, you should test your frontend on every target OS.

## 5: What is the src-tauri folder?

It is the folder that holds the Rust project for the app. It contains Cargo.toml, the src folder with the Rust code, the icons, the capabilities folder and tauri.conf.json. The frontend lives in its own folder outside it.

## 6: What is tauri.conf.json used for?

It is the main configuration file for a Tauri app. It sets the app identifier, the product name and version, the frontend build paths, the windows, the security settings such as the Content Security Policy, and the bundle settings for installers.

## 7: What does the identifier field in tauri.conf.json do?

The identifier is a reverse domain style string, such as com.example.notes. The operating system uses it to tell apps apart and to choose where app data is stored. Change it before you publish, because changing it later makes the OS treat the app as a different app.

```json
{
  "productName": "Notes",
  "version": "1.0.0",
  "identifier": "com.example.notes"
}
```

## 8: What is the frontendDist setting?

The build.frontendDist setting tells Tauri where the built frontend files are, for example ../dist. In a release build Tauri packs these files into the app. The path is relative to the src-tauri folder.

## 9: What is devUrl and when is it used?

The build.devUrl setting is the address of the frontend dev server, such as http://localhost:5173. During development the window loads this URL, so hot module reload works. A production build ignores it and loads the files from frontendDist.

## 10: How do you start a Tauri app in development?

Run the dev script that the template added, which runs the frontend dev server and the Rust app together.

```bash
npm run tauri dev
```

The first run takes longer because Cargo compiles the Rust dependencies. Later runs are faster.

## 11: How do you create a new Tauri 2 project?

Run the scaffolding tool and choose a frontend template when asked. The tool creates the frontend, the src-tauri folder and the npm scripts.

```bash
npm create tauri-app@latest
```

## 12: What is a Tauri command?

A command is a Rust function that the frontend can call. You mark it with the tauri::command attribute. Commands are the main way the frontend asks the Rust core to do work, such as reading a file or talking to the OS.

```rust
#[tauri::command]
fn greet(name: &str) -> String {
    format!("Hello, {name}!")
}
```

## 13: How do you call a Rust command from JavaScript?

Import invoke from the core API package and pass the command name in snake_case, followed by an object with the arguments.

```js
import { invoke } from "@tauri-apps/api/core";

const message = await invoke("greet", { name: "Ada" });
console.log(message); // "Hello, Ada!"
```

## 14: What does the invoke function return?

It returns a Promise. The promise resolves with the value the Rust function returns. If the Rust function returns an error, the promise rejects with that error.

## 15: How do you register commands with the app?

List the commands in the invoke handler on the builder with tauri::generate_handler. A command that is not in the list cannot be called from the frontend.

```rust
tauri::Builder::default()
    .invoke_handler(tauri::generate_handler![greet])
    .run(tauri::generate_context!())
    .expect("error while running tauri application");
```

## 16: What is a capability in Tauri 2?

A capability is a JSON file that grants permissions to specific windows. Tauri 2 denies everything by default, so a window can only use a command or plugin that one of its capabilities allows. This is the main security control in Tauri 2.

## 17: Where do capability files live?

They live in src-tauri/capabilities. Tauri reads every JSON file in that folder when the app builds. A capability names the windows it applies to and lists the permissions for those windows.

## 18: What does the core:default permission cover?

It is a permission set that gives a window the basic core features, such as event listening, window basics and the app path APIs. Most apps include it. It does not allow file access, dialogs or shell commands, which need their own plugin permissions.

```json
{
  "$schema": "../gen/schemas/desktop-schema.json",
  "identifier": "main-capability",
  "windows": ["main"],
  "permissions": ["core:default"]
}
```

## 19: What is a permission in Tauri 2?

A permission is a named rule that allows one action, such as reading a text file or opening a URL. Plugins and the core define permissions. You list them in a capability to allow the action for a window.

## 20: What is the difference between a plugin and a command?

A command is a function that you write in your own app. A plugin is a reusable package with its own Rust crate, a JavaScript package and a set of permissions. You can use a plugin for features such as dialogs, file system access or the updater, and you can write your own plugins too.

## 21: How do you add a plugin in Tauri 2?

Use the Tauri CLI, which adds the Rust crate, the JavaScript package and the setup code for you. Then add the permission to a capability file.

```bash
npm run tauri add dialog
```

The Rust side then registers the plugin in the builder with a call such as .plugin(tauri_plugin_dialog::init()).

## 22: What is the opener plugin used for?

The opener plugin opens files and URLs with the default app of the OS, for example opening a link in the browser. In Tauri 2 this replaces the older shell open feature. It needs the opener permission in a capability before the frontend can use it.

## 23: How do you send an event from Rust to the frontend?

Import the Emitter trait in Rust and call emit on the app or on a window. The frontend receives it with the listen function from the event API.

```rust
use tauri::Emitter;

app.emit("download-progress", 42)?;
```

## 24: How do you listen for an event in the frontend?

Call listen with the event name. It returns a promise with a function that removes the listener.

```js
import { listen } from "@tauri-apps/api/event";

const unlisten = await listen("download-progress", (event) => {
  console.log("progress", event.payload);
});

// Later, stop listening.
unlisten();
```

## 25: What is Tauri state and how do you manage it?

State is data that lives for the life of the app and that commands can read or change. You register it with app.manage in the setup hook or on the builder. A command gets it by adding a parameter of type State.

```rust
use std::sync::Mutex;

struct Counter(Mutex<u32>);

tauri::Builder::default()
    .manage(Counter(Mutex::new(0)))
    .invoke_handler(tauri::generate_handler![increment]);

#[tauri::command]
fn increment(counter: tauri::State<'_, Counter>) -> u32 {
    let mut value = counter.0.lock().unwrap();
    *value += 1;
    *value
}
```

## 26: How do you get the current window in JavaScript?

Import getCurrentWindow from the window API. The function returns a handle to the window that runs the current page, and you can call methods such as setTitle or setFullscreen on it.

```js
import { getCurrentWindow } from "@tauri-apps/api/window";

const win = getCurrentWindow();
await win.setTitle("Notes: draft");
```

## 27: What does withGlobalTauri do?

When it is set to true in tauri.conf.json, Tauri adds a global window.**TAURI** object to the page. This lets you use the APIs without a bundler. Most projects leave it off and import the packages instead.

## 28: What is tauri::Builder?

It is the builder that sets up the Tauri app in Rust. You use it to register plugins, state, commands, the setup hook and the event handlers, then you call run to start the event loop.

## 29: What is the setup hook?

The setup hook is a closure that runs once after the app is created and before the windows are shown. You use it to read config, start background work or create windows. It receives the app handle.

```rust
tauri::Builder::default().setup(|app| {
    println!("app started: {}", app.package_info().name);
    Ok(())
});
```

## 30: How do you pass arguments to a command?

Put the arguments in the second parameter of invoke as an object. Each key is a parameter name in the Rust function.

```js
await invoke("save_note", { title: "Shopping", body: "Milk, eggs" });
```

```rust
#[tauri::command]
fn save_note(title: String, body: String) -> Result<(), String> {
    println!("saving {title}: {body}");
    Ok(())
}
```

## 31: Why are command argument names camelCase in JavaScript?

Tauri converts argument names automatically. A Rust parameter named note_title is passed from JavaScript as noteTitle. This keeps the JavaScript code in the usual camelCase style while Rust keeps snake_case.

## 32: What happens when a command returns Result?

If the Rust code returns Ok, the frontend promise resolves with the value. If it returns Err, the promise rejects with the error, which must be serializable. Using Result is the normal way to report failures from a command.

## 33: Do commands need to be async?

No. A simple command can be a normal function. Use an async command when the work can take time, such as an HTTP request or file I/O, so the call does not block the main thread.

## 34: What is the Tauri CLI?

The Tauri CLI is the command line tool that runs and builds Tauri apps. It provides commands such as tauri dev, tauri build, tauri add for plugins, and tauri info that prints details about your environment. The npm scripts usually call it through npm run tauri.

## 35: What does a production build produce?

A release build produces a native executable and installer packages for the target OS, such as an MSI or NSIS installer on Windows, a DMG or app bundle on macOS, and AppImage or deb packages on Linux. The output goes to src-tauri/target/release/bundle.

```bash
npm run tauri build
```

## 36: What is a bundle in Tauri?

A bundle is the packaged version of the app for one OS, such as a DMG or an MSI file. The bundle section of tauri.conf.json controls which formats are created and includes settings such as the icons and the app category.

## 37: Which platforms does Tauri 2 support?

Tauri 2 builds desktop apps for Windows, macOS and Linux. It also builds mobile apps for iOS and Android from the same project. Each target has its own system requirements and its own packaging rules.

## 38: What is mobile support in Tauri 2?

Tauri 2 can build iOS and Android apps from the same Rust and web code. You create the mobile project with a CLI command and then build with the same CLI. Mobile targets need their own toolchains, such as Xcode for iOS and the Android SDK and NDK for Android.

## 39: What is the Content Security Policy setting?

It is the app.security.csp field in tauri.conf.json. It restricts which scripts, styles and connections the page can use, which limits the damage of an XSS bug. A strict policy is recommended for any app that loads remote content.

```json
{
  "app": {
    "security": {
      "csp": "default-src 'self'; connect-src ipc: http://ipc.localhost"
    }
  }
}
```

## 40: Can you use npm packages in the frontend?

Yes. The frontend is a normal web project, so you can use React, Vue, Svelte, Solid or plain JavaScript, and install any npm package. Only the calls into Tauri go through the Tauri API packages.

## 41: What is the difference between the frontend and the Rust core?

The frontend is the webview that runs your HTML, CSS and JavaScript. The Rust core is the native process that runs the app, owns the windows and runs commands. The two talk to each other through IPC, which is a message channel that Tauri manages.

## 42: How do you find the app data folder from JavaScript?

Import appDataDir from the path API. It returns the folder where the app can store its data, and it depends on the identifier and the OS.

```js
import { appDataDir, join } from "@tauri-apps/api/path";

const dir = await appDataDir();
const file = await join(dir, "settings.json");
```

## 43: How do you read a text file from the frontend?

Install the fs plugin, add its read permission with a scope in a capability, and call readTextFile from the plugin package. Without the permission, the call fails.

```js
import { readTextFile, BaseDirectory } from "@tauri-apps/plugin-fs";

const text = await readTextFile("notes/today.txt", {
  baseDir: BaseDirectory.AppData,
});
```

## 44: What is a window label?

A window label is a unique string that identifies a window, such as main or settings. Capabilities use labels to say which windows get which permissions, and events can target a window by its label.

## 45: What is a WebviewWindow?

It is a window that contains a webview. In JavaScript you create one with the WebviewWindow class, and you pass a label, a URL or file, and options such as width and height. Each window can load a different page.

```js
import { WebviewWindow } from "@tauri-apps/api/webviewWindow";

const settings = new WebviewWindow("settings", {
  url: "settings.html",
  width: 480,
  height: 360,
});
```

## 46: How do you show a file picker?

Install the dialog plugin, allow its open permission, and call open from the dialog package. It returns the chosen path, or null if the user cancels.

```js
import { open } from "@tauri-apps/plugin-dialog";

const selected = await open({
  multiple: false,
  filters: [{ name: "Text", extensions: ["txt", "md"] }],
});
```

## 47: What is the version field in tauri.conf.json?

It is the version of your app shown to users and used by the updater. The Cargo.toml version and the package.json version should match it, so the release notes and the update checks are consistent.

## 48: What does productName do?

productName is the name that users see, such as in the title bar, the installer and the dock or taskbar. It does not need to match the identifier, and it can contain spaces.

## 49: What do I need installed before I can build a Tauri app?

You need Node.js for the frontend tooling, the Rust toolchain installed with rustup, and the native prerequisites for your OS. On Linux that includes the WebKitGTK development packages. On Windows you need the Microsoft C++ build tools and WebView2, which is normally already present.

## 50: What is a sidecar?

A sidecar is an external program that Tauri bundles with your app and runs as a child process, such as a Node.js binary or a small CLI tool. You list it under bundle.externalBin and start it with the shell plugin, which needs an explicit permission.

# Moderate Questions (51-100)

## 51: How do you write a fs scope so the app reads only one folder?

Give the permission an object with a scope list in the capability file. Scopes use path variables such as $APPDATA, and a path that is outside the scope is refused even if the permission name is allowed.

```json
{
  "identifier": "main-capability",
  "windows": ["main"],
  "permissions": [
    "core:default",
    {
      "identifier": "fs:allow-read-text-file",
      "allow": [{ "path": "$APPDATA/notes/**" }]
    }
  ]
}
```

## 52: What is the difference between a permission and a scope?

A permission says which action is allowed, such as reading text files. A scope says which resources that action can touch, such as only files under the app data folder. A permission with no scope may allow nothing, depending on the plugin, so always check the plugin docs.

## 53: What are permission sets?

A permission set is a named group of permissions that a plugin provides, such as fs:default or dialog:default. Using the set is shorter than listing each permission, but a set may allow more than you need. Many security reviews prefer listing the single permissions.

## 54: How do you give a second window different permissions?

Create a second capability file, list the second window label in its windows array, and give it only the permissions that window needs. The main window keeps its own capability. Windows that are not listed in any capability get no plugin access.

## 55: How do you open a URL in the default browser?

Use the opener plugin with its open function, and add the opener permission to the capability. Do not use window.open for external links in a Tauri app, because it may open the link inside the app window.

```js
import { openUrl } from "@tauri-apps/plugin-opener";

await openUrl("https://example.com");
```

## 56: How should long-running work report progress to the frontend?

Use a Channel instead of global events. The frontend creates a Channel, passes it to the command, and the Rust side sends messages through it. Channels are ordered and tied to one call, so they suit download progress and streaming output.

```js
import { invoke, Channel } from "@tauri-apps/api/core";

const onEvent = new Channel();
onEvent.onmessage = (msg) => console.log(msg);

await invoke("download", { url, onEvent });
```

```rust
#[tauri::command]
async fn download(url: String, on_event: tauri::ipc::Channel<u32>) -> Result<(), String> {
    for percent in [25, 50, 100] {
        on_event.send(percent).map_err(|e| e.to_string())?;
    }
    Ok(())
}
```

## 57: When do you pick events over channels?

Use events when many parts of the app need to hear the same message, such as a theme change that every window should react to. Use channels when one command streams data back to one caller. Channels avoid a global listener and keep the data tied to the call.

## 58: How do you handle a Rust panic inside a command?

A panic is a bug, and it can stop the work that caused it, so treat it as a failure you did not plan for. Return a Result instead of panicking, so the frontend gets a clear error it can show. Avoid unwrap on user input inside commands.

## 59: How do you define a custom error type for commands?

Implement serde Serialize for an error enum, or convert the error to a String. Tauri needs the error to be serializable so it can reach the frontend. A typed error makes the JavaScript side easier to handle.

```rust
#[derive(Debug, serde::Serialize)]
#[serde(tag = "kind", content = "message")]
enum AppError {
    NotFound(String),
    Io(String),
}

#[tauri::command]
fn load(path: String) -> Result<String, AppError> {
    Err(AppError::NotFound(path))
}
```

## 60: How do you share a database connection across commands?

Store the connection in Tauri state. Wrap it in a Mutex or use a pool that is already thread safe, then request it with State in each command. Opening a new connection for each call wastes time and can exhaust file handles.

## 61: What is the Tauri store plugin?

The store plugin saves small key value data to a JSON file on disk. It is a good fit for user settings and window positions. It is not a database, so do not use it for large or heavily queried data.

## 62: How do you save and read settings with the store plugin?

Open a store file with load, call set and save, and read with get. Each call is async, so you await the results.

```js
import { load } from "@tauri-apps/plugin-store";

const store = await load("settings.json", { autoSave: true });
await store.set("theme", "dark");
const theme = await store.get("theme");
```

## 63: What is the SQL plugin used for?

The SQL plugin gives the frontend access to SQLite, MySQL, or PostgreSQL through a Tauri command layer. Many teams prefer to run queries from Rust commands instead, because it keeps the database code and the secrets out of the webview.

## 64: What is the single instance plugin?

It stops a second copy of the app from starting. When the user opens the app again, the first instance gets a callback with the arguments, and it can bring its window to the front. This is useful for apps that should have one running copy.

## 65: How does autostart work?

The autostart plugin registers the app to start when the user logs in. It uses the right mechanism for each OS, such as a launch agent on macOS. You need the permission in the capability before the frontend can enable it.

## 66: How do you show a system notification?

Use the notification plugin. Ask the user for permission first with the permission check and request functions, then call sendNotification. On some systems the user can block notifications, so handle a denied answer.

## 67: How do you register a global shortcut?

Use the global shortcut plugin and register a key combination with a callback. The shortcut works even when the app is not focused, so pick combinations that do not clash with common OS shortcuts.

## 68: What is the clipboard manager plugin?

It reads and writes text and images to the system clipboard. Add its permission to the capability, then call readText, writeText or the image functions from the plugin package.

## 69: What is the os plugin?

The os plugin gives information about the platform, such as the OS type, the architecture, the version and the line ending. Use it to branch on platform only when you truly need to. Most UI code should be the same on every OS.

## 70: What is the process plugin?

The process plugin exits or restarts the app. Typical uses are an exit after an update is installed, or a restart after a settings change that needs a fresh start.

## 71: How does the updater plugin work?

The updater plugin checks a URL for a newer version, downloads the update, checks its signature, and installs it. The update must be signed with a key pair that you generate with the Tauri signer. The app holds the public key in its config, and the private key stays with your build pipeline.

## 72: Why does the updater need signing keys?

Signing stops someone from pushing a fake update that the app would install. Tauri checks the signature against the public key in tauri.conf.json before it runs the installer. If you lose the private key, you cannot ship updates to existing users.

## 73: What does the updater configuration look like?

The plugin config lives under plugins.updater in tauri.conf.json. It holds the public key and the endpoints that return the update manifest. The build step also needs the signing environment variables.

```json
{
  "bundle": {
    "createUpdaterArtifacts": true
  },
  "plugins": {
    "updater": {
      "pubkey": "YOUR_PUBLIC_KEY",
      "endpoints": [
        "https://releases.example.com/{{target}}/{{arch}}/{{current_version}}"
      ]
    }
  }
}
```

## 74: How do you check for an update from JavaScript?

Import check from the updater plugin. It returns null when no update is available, or an update object that you can download and install. Call relaunch from the process plugin after the install.

```js
import { check } from "@tauri-apps/plugin-updater";
import { relaunch } from "@tauri-apps/plugin-process";

const update = await check();
if (update) {
  await update.downloadAndInstall();
  await relaunch();
}
```

## 75: How do you build the app with a specific Rust target?

Pass the target to the build command. The target triple tells Cargo which platform to compile for. You need that Rust target installed with rustup first.

```bash
rustup target add aarch64-apple-darwin
npm run tauri build -- --target aarch64-apple-darwin
```

## 76: What is a universal macOS build?

A universal build packs both Intel and Apple Silicon code into one app bundle. You build it with the universal-apple-darwin target after installing both Rust targets. It makes a larger file but one download works on every Mac.

## 77: What are the common causes of a slow Tauri build?

The first Rust compile is slow because Cargo builds every dependency. Large dependency trees, debug builds and link time all add up. Keep the cache of the target folder, use incremental builds in development, and avoid pulling large crates that you do not use.

## 78: How do you set the window title and size in config?

Set them in the app.windows array in tauri.conf.json. Each object has a label, a title, a width, a height and other options such as resizable or decorations.

```json
{
  "app": {
    "windows": [
      {
        "label": "main",
        "title": "Notes",
        "width": 1000,
        "height": 700,
        "resizable": true
      }
    ]
  }
}
```

## 79: How do you create a window without a title bar?

Set decorations to false in the window config. Then add your own drag region in the page. Set data-tauri-drag-region on an element so the user can drag the window by it.

## 80: What is a custom titlebar and what is the drag region?

A custom titlebar replaces the native one, so the app draws its own buttons and title. The data-tauri-drag-region attribute marks an element that lets the user move the window. You still need to handle the minimize, maximize and close actions yourself.

## 81: How do you prevent the window from closing without confirmation?

Listen for the close requested event on the window and call preventDefault on it. Show a dialog, and close the window with destroy or close only after the user confirms.

```js
import { getCurrentWindow } from "@tauri-apps/api/window";

const win = getCurrentWindow();
await win.onCloseRequested(async (event) => {
  event.preventDefault();
  // Ask the user, then call win.destroy() if they agree.
});
```

## 82: How do you run code only in the Rust side when the app starts?

Use the setup hook. It runs once, and you can spawn background tasks with tauri::async_runtime::spawn. Keep the hook quick, because it runs before the window is shown.

## 83: How does the frontend know a Rust background task finished?

Emit an event from the task, using the app handle that you cloned into the task. The frontend listens for that event and updates the UI. Use a channel if the caller is waiting for one specific result.

## 84: How do you run blocking work in a command?

Use an async command and move the blocking code into tauri::async_runtime::spawn_blocking. This keeps the async runtime free for other tasks. CPU heavy work such as image processing fits this pattern well.

## 85: What is the Tauri IPC cost compared with a normal function call?

Each invoke sends a message between the webview and the Rust core, and the payload is serialized as JSON or a raw byte buffer. That costs more than an in-process call. Send fewer, larger messages instead of many tiny ones, and use raw bytes for binary data.

## 86: How do you send binary data to a command?

For raw bytes, return a tauri::ipc::Response from Rust, which the frontend gets as an ArrayBuffer. For input, a command can take a Vec of u8, but that is serialized as a JSON array and is slow for large data, so keep big payloads out of JSON.

## 87: What is a Tauri webview file protocol and when is it used?

Tauri serves the bundled frontend under a custom protocol, not from a file path. In production the page loads from a local origin that the app controls. This is why relative URLs and cross-origin requests behave differently from a normal web page.

## 88: How do you open a second window at runtime?

Create a WebviewWindow from JavaScript or call WebviewWindowBuilder in Rust. Give the new window a unique label and add it to a capability if it needs plugin access.

## 89: What is the difference between a window and a webview in Tauri?

A window is the native frame with the title bar and border. A webview is the rendering surface inside the window that shows the page. In Tauri 2 you can also add more than one webview to a window, which is an advanced option.

## 90: How do you debug the frontend in a Tauri app?

Debug builds include the developer tools, and you can open them from the window. Use console logs for quick checks and the browser tools for network and state. Release builds leave devtools out unless you enable the devtools feature on purpose.

## 91: How do you debug the Rust side?

Run the dev command, which builds a debug binary, and use println or the tracing crate for output. You can also attach a debugger such as lldb or the Rust Analyzer debug support to the process. Print messages show in the terminal where you ran the dev command.

## 92: How do you write unit tests for commands?

Move the command logic into plain Rust functions, test those functions with cargo test, and keep the command as a thin wrapper. Testing the wrapper needs the Tauri test utilities, which create a mock app. Testing plain functions is simpler and faster.

## 93: How do you test the frontend that calls Tauri?

Mock the Tauri API packages in your unit tests, or wrap the calls in a small module that tests can replace. End-to-end tests need a driver for the native webview, such as WebDriver, because the page runs outside a normal browser.

## 94: What does the tauri info command show?

It prints the versions of the OS, the Rust toolchain, Node.js, the Tauri crates and the JavaScript packages. It also reports missing system packages. Include its output when you report a build problem.

```bash
npm run tauri info
```

## 95: How do you change the app icon?

Generate a full set of icons from one square source image with the icon command, which writes the files into src-tauri/icons. Then the bundle settings point to those files. Keep the source image at least 1024 pixels wide.

```bash
npm run tauri icon ./app-icon.png
```

## 96: What is the difference between Cargo features and plugins?

A Cargo feature turns on optional code in a crate at compile time, such as an extra API. A plugin is a separate crate with its own permissions and setup. Tauri uses features for things such as devtools and tray icons, and plugins for larger capabilities.

## 97: How do you add a system tray icon?

Enable the tray feature in Cargo.toml, then build the tray icon in the setup hook with its menu and events. It needs the image and a menu. On Linux the tray behavior depends on the desktop environment.

## 98: How do you handle a deep link such as myapp://open?

Use the deep link plugin. Register the scheme in the config, then listen for the URLs that the OS sends to the app. On some systems the link starts a new instance, so the single instance plugin helps.

## 99: How do you use an npm build tool with Tauri?

Set the before dev and before build commands in tauri.conf.json, so the CLI starts or builds the frontend first. Use the same tool you use for the rest of the frontend, such as Vite, and point frontendDist at its output folder.

```json
{
  "build": {
    "beforeDevCommand": "npm run dev",
    "devUrl": "http://localhost:5173",
    "beforeBuildCommand": "npm run build",
    "frontendDist": "../dist"
  }
}
```

## 100: What is the most common mistake when a new Tauri command does not work?

The command is often missing from generate_handler, or the capability does not list the needed permission for that window. Check that the window label in the capability matches the real window label. Look at the console for the permission error that Tauri prints.

# Advanced Questions (101-150)

## 101: How does Tauri's IPC work under the hood?

The frontend calls the internal invoke function, which sends a message to the native side through the webview's message channel or a custom protocol. Tauri checks the caller's window and permissions, deserializes the arguments with serde, runs the command, and sends the result back. Each step is a point where a mistake can block a call, so the checks are strict.

## 102: Why does Tauri 2 check the origin of an IPC call?

Any script that runs in the webview could try to call a command. Tauri checks that the call comes from a window and a URL that a capability allows, so a remote page or an injected script cannot use commands it was never given. This is the reason capabilities list windows and remote URLs explicitly.

## 103: How do remote URLs get IPC access in Tauri 2?

Remote URLs need an entry in a capability's remote section, with the URL pattern and the permissions it may use. By default no remote page can call the core. Keep remote access narrow, and never give a broad permission set to a URL you do not control.

## 104: What is the isolation pattern in Tauri?

The isolation pattern adds a small sandboxed iframe between the frontend and the IPC layer. The isolation code is a separate script that checks and signs each message before Tauri accepts it. It protects against a compromised frontend script that tries to call a command with forged arguments.

```json
{
  "app": {
    "security": {
      "pattern": {
        "use": "isolation",
        "options": { "dir": "../isolation" }
      }
    }
  }
}
```

## 105: How does Tauri's security model compare with Electron's?

Electron depends on the developer keeping contextIsolation on, sandbox on, and nodeIntegration off, and any misconfigured window can reach Node.js. Tauri starts from deny by default, with commands and plugins that stay hidden until a capability grants them. Both still need a strict Content Security Policy, and both are only as safe as the code that handles user input.

## 106: What does it mean that Electron exposes Node.js and Tauri does not?

In Electron the main process runs Node.js, and a renderer that breaks out of its sandbox could reach Node APIs. In Tauri there is no Node runtime in the core, so the frontend has no direct file or process access. It can only use what the Rust side exposes through commands and plugins.

## 107: What are the trade-offs of Rust for the backend compared with Node.js?

Rust gives memory safety, strong types and good performance without a garbage collector, and it produces small native binaries. The cost is a steeper learning curve, slower compile times and a smaller set of ready-made libraries than npm. Teams that already write JavaScript may need time before they are productive in Rust.

## 108: How do you call a Node.js library from a Tauri app?

You have three options. Rewrite the logic in Rust, call a Rust crate that does the same job, or ship the Node.js code as a sidecar binary that the app starts as a child process. Each option adds work for packaging and testing, so pick the one that matches how much logic you need to move.

## 109: How do sidecars get built and packaged?

The sidecar must be compiled or packaged for each target, and its file name must include the target triple. Tauri expects the binary in the externalBin list with that suffix. The shell plugin then starts it with a permission scope that names the sidecar and its allowed arguments.

## 110: Why should a sidecar have a strict argument scope?

Without a scope, the frontend could start the sidecar with any argument, which can turn a small helper into a general command runner. A scope lists the allowed program and the argument patterns, so the frontend can only use the intended options.

## 111: How does the shell plugin differ from the Rust std process API?

The shell plugin is controlled by capabilities, so the frontend can only run programs that the scope allows. The std process API is only available in Rust code, which you control. Use the plugin only when the frontend must trigger a program, and keep the list of allowed programs short.

## 112: How do you design a command API that stays safe?

Accept only the data you need, validate every value in Rust, and return errors that do not reveal private paths. Avoid commands that take a raw path or query string from the frontend without checking it. Treat the frontend as untrusted input, even though you wrote it, because a script injected through a dependency can call any allowed command.

## 113: How do you guard against path traversal in a file command?

Canonicalize the requested path and check that it starts with the allowed base folder. Reject paths that contain parent folder segments before joining. The fs plugin scope does part of this work, but a custom command must do its own checks.

## 114: How does the Tauri updater compare with electron-updater or Squirrel?

Electron apps often use electron-updater or Squirrel, which know how to replace the running app on each OS. Tauri has its own updater plugin with signed update manifests, and it works with your own server or a hosted release feed. The signature rule is stricter in Tauri, which makes the update chain a clear part of your security design.

## 115: How do you design a release pipeline for Tauri?

Build on each target OS in CI, because you cannot cross compile every installer from one machine. Store the signing keys as secrets, sign the macOS build with an Apple Developer ID and notarize it, sign the Windows installer with a code signing certificate, and upload the update artifacts with their signatures. Run the build for each platform in a matrix job.

## 116: Why does macOS notarization matter for Tauri apps?

macOS blocks apps that are not signed and notarized by Apple when they come from the internet. Notarization sends the signed build to Apple for a check, then the app can run without a scary warning. Tauri can run the signing and notarization steps when you provide the Apple credentials as environment variables.

## 117: What is the memory footprint difference between Tauri and Electron?

Electron starts a full Chromium and Node.js runtime for each app, which uses more memory at idle. Tauri uses the system webview, which is shared with other apps, so the idle memory is usually lower. The exact numbers depend on the app, so measure your own app on each OS before you make claims.

## 118: Why can a Tauri app look different on Windows and Linux?

Each OS uses a different webview engine, and the engines differ in CSS support, font rendering and some JavaScript APIs. A layout that works in Chromium may need a fix on WebKitGTK. Use a CSS reset, check features with the Can I use data, and test on each target OS.

## 119: How do you handle the WebKitGTK version differences on Linux?

Linux distributions ship different WebKitGTK versions, so an app can behave differently on two machines. Pick a minimum version you support, test on a distribution that ships it, and avoid very new CSS or JavaScript features without checks. AppImage and deb packages both depend on the system WebKitGTK.

## 120: What is the cost of Chromium consistency in Electron?

Electron ships the same Chromium on every OS, so your UI behaves the same way everywhere. That consistency costs bundle size and memory, and you must update Electron to get new Chromium security fixes. Tauri gives you smaller builds but asks you to test across engines.

## 121: How does Tauri handle a bug in the system webview?

You cannot patch the webview in Tauri, so the fix depends on the OS vendor. You can add workarounds in the frontend, pin a minimum OS version in your release notes, or ask users to update the OS. Electron avoids this problem, because the bundled Chromium is yours to update.

## 122: What is the trade-off of Tauri's Rust core for teams that only know JavaScript?

The team needs Rust skills for the core, plugins and any native work. A common approach is to keep most logic in the frontend, use existing Tauri plugins for OS features, and write only small Rust commands. Hire or train one or two Rust developers to own the core.

## 123: How do you share types between the Rust commands and the TypeScript frontend?

Use a crate such as specta with tauri-specta to generate TypeScript types from the Rust structs and commands. Generated bindings stay in sync when the Rust code changes. Without that, teams write the types by hand and they drift apart.

## 124: How do you handle state that must survive an app restart?

Save it to disk, for example with the store plugin for settings or a file in the app data folder for larger data. Load it in the setup hook, then put it in Tauri state. Write changes in a debounced way so the disk is not hit on every keystroke.

## 125: How do you design a multi-window app with shared state?

Keep the source of truth in Rust state, and let each window request data through commands or receive changes through events. Avoid copying the full state into each window, because copies drift out of sync. A window that only shows data can listen for an event and update its view.

## 126: How do you run a database migration when the app updates?

Run migrations in the setup hook before the windows show, using a version number stored in the database. If a migration fails, show an error and stop the app from starting with a broken schema. Test the upgrade path from the previous released version.

## 127: What is a good way to organize a large Tauri Rust crate?

Keep commands thin and move business logic into modules that do not depend on Tauri types. Put each domain, such as files or settings, in its own module. This makes the logic testable with cargo test and easier to reuse.

## 128: How does the Tauri build differ between dev and release?

Dev builds run the frontend dev server, include debug symbols and enable devtools. Release builds embed the frontend files, optimize the Rust code and create installers. Some settings, such as the dev URL, are only used in dev, so check the release build before shipping.

## 129: How do you reduce the size of a Tauri release build?

Enable link time optimization and strip symbols in the release profile of Cargo.toml. Remove unused plugins and features, and check the frontend bundle for large libraries. Splitting the frontend bundle and lazy loading routes also helps.

```toml
[profile.release]
codegen-units = 1
lto = true
opt-level = "s"
strip = true
panic = "abort"
```

Note that panic set to abort ends the process on a panic, so only use it when you have tested that behavior.

## 130: How do you profile a slow command?

Time the function with std::time::Instant and log the result. For a deeper look use a sampling profiler such as cargo flamegraph or samply on the debug build. Measure the frontend side too, because the time spent in serialization and rendering can be bigger than the Rust work.

## 131: How do you handle very large results from a command?

Stream the results with a channel or write them to a file and return the path. Returning a huge JSON value blocks the frontend and uses memory on both sides. Paging is a common choice for lists.

## 132: How does Tauri handle multiple webviews in one window?

Tauri 2 has a multiwebview API that places more than one webview inside a single window, each with its own URL and label. Check the current docs for whether this feature is marked unstable in your version, because it can change between releases. It suits layouts such as a sidebar that loads a different page, but it adds complexity around focus and resizing.

## 133: How would you design an app that runs an AI model locally?

Put the model runtime in a Rust command or a sidecar process, and keep the model file in the app data folder or a bundled resource. Stream tokens back to the frontend through a channel. Keep the model out of the webview and limit the commands the UI can call.

## 134: What is the risk of using remote content inside a Tauri window?

A remote page that loads in the window may try to call commands if a capability grants it access. Keep remote URLs out of the main window, or give them no plugin access. Treat any remote site as untrusted, even if it is your own site.

## 135: How do you handle offline first behavior?

Store data locally with the SQL plugin, the store plugin or a file in the app data folder, then sync with the server when the network is back. Queue writes and retry with backoff. Show the sync status in the UI, so users know when data is not yet on the server.

## 136: How do you handle authentication in a Tauri app?

Use an OAuth flow with the system browser and a deep link or local redirect for the response. Store tokens in the OS keychain through a plugin or a Rust crate, not in plain files or in the webview's storage. Refresh tokens from Rust, so the frontend never sees the long lived secret.

## 137: What does Electron offer that Tauri does not do the same way?

Electron offers a single Chromium version, a large set of Node.js libraries, and built-in access to Node APIs in the main process. It also has a mature ecosystem of tools for packaging and auto updates. Tauri can do most of the same jobs, but some features need a plugin or a Rust crate.

## 138: What does Tauri offer that Electron does not do the same way?

Tauri offers smaller installers, lower idle memory, a capability system that denies by default, and Rust for the core. It also has a single codebase for desktop and mobile. Electron needs extra work for mobile, and it does not ship an official mobile target.

## 139: How do you migrate an Electron app to Tauri?

Start by listing the features that use Node APIs, the native modules and the IPC handlers. Move the UI as it is, because the frontend can stay the same. Then rewrite each main process handler as a Tauri command, replace native modules with Rust crates or sidecars, and rebuild the preload bridge as typed commands.

## 140: What parts of an Electron app are hardest to move to Tauri?

Native Node modules that bind to C++ code are the hardest, because they have no direct Rust equivalent. Apps that depend on a specific Chromium feature, such as a particular WebRTC or WebGL behavior, also need testing. Heavy use of Node streams and child process trees needs a redesign.

## 141: How do you keep a Tauri app and an Electron app in sync during a migration?

Share the frontend code and the API contract between them. Put the calls behind a small adapter that uses the Electron preload bridge or the Tauri invoke function. This lets you migrate window by window and roll back a single feature if the Tauri version has a bug.

## 142: How do you measure whether moving to Tauri was worth it?

Compare the installer size, idle memory, startup time, update success rate and crash reports on each OS. Include the developer time for the migration and the time to fix OS-specific rendering problems. A fair test uses the same features and the same data on both versions.

## 143: How do you handle a crash in the Tauri core?

Log the panic with a hook, write a crash report to the app data folder, and show a message when the app starts again. Consider a crash reporting service for production builds. A crash in the webview and a crash in the Rust core need separate reports.

## 144: How do you design an app that must work when the network is slow?

Load the UI from the bundled files, not from a remote server, so the window opens at once. Cache the data you need in Rust state or on disk and show it before any network call finishes. Use timeouts and retries in the Rust HTTP client, and report the status to the frontend.

## 145: What are the trade-offs of doing HTTP in Rust rather than in the frontend?

Rust HTTP calls avoid CORS rules, keep tokens out of the webview, and can use a shared connection pool. The cost is that the frontend must call a command for every request, which adds IPC overhead. Use Rust for calls that carry secrets or need the native network stack, and use the frontend for simple public reads.

## 146: How do you handle proxy and certificate settings in Tauri?

The network stack in the Rust core decides the proxy and certificate behavior, so a custom HTTP client in Rust can take proxy settings from the OS or from the user's config. A webview fetch uses the system webview's network behavior, which can differ. Test both paths when your app works behind a corporate proxy.

## 147: How would you evaluate Tauri against Electron for a new product?

Start with the team skills, the target OSes, the need for Node libraries, the required native features and the update strategy. Build a small prototype of the riskiest feature on each framework and measure the result. Choose the framework with the fewest serious risks, not the one with the best benchmark.

## 148: What are the main risks of picking Tauri for a product that ships on many Linux distributions?

The biggest risk is that WebKitGTK versions differ, so the UI and some web features behave differently on each distribution. Packaging also varies, since AppImage, deb and rpm each need their own testing. Plan for a minimum supported version, a smoke test on several distributions and clear release notes.

## 149: How do you keep the Tauri dependencies secure over time?

Run cargo audit and npm audit in CI, pin versions in the lock files, and update Tauri and plugins on a schedule. Watch the Tauri security advisories, because a fix in the core can require a release. Review new plugin permissions when you upgrade, since the default scope can change between versions.

## 150: What would you check before shipping a Tauri 2 app to production?

Review every capability file and remove permissions the windows do not use, set a strict Content Security Policy, and confirm that commands validate their input. Test the installers and the updater on each target OS with signed builds, and confirm the app works offline where it should. Finally check the crash reporting, the release notes and the rollback plan for a bad update.
