# Electron Interview Questions and Answers

_Last updated: December 8, 2026_

This file has 150 questions about Electron: 50 easy, 50 moderate and 50 advanced. The answers target Electron 45, the current stable major release, which ships Chromium 156 and Node.js 24. Code examples use JavaScript with CommonJS `require`, which is what most Electron starter projects use.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Electron?](#1-what-is-electron)
- [2: What are the three main parts of an Electron app?](#2-what-are-the-three-main-parts-of-an-electron-app)
- [3: What is the main process?](#3-what-is-the-main-process)
- [4: What is a renderer process?](#4-what-is-a-renderer-process)
- [5: What is a preload script?](#5-what-is-a-preload-script)
- [6: How does Electron know which file to start with?](#6-how-does-electron-know-which-file-to-start-with)
- [7: How do you create a new Electron project with Electron Forge?](#7-how-do-you-create-a-new-electron-project-with-electron-forge)
- [8: How do you start the app in development?](#8-how-do-you-start-the-app-in-development)
- [9: What does app.whenReady() do?](#9-what-does-appwhenready-do)
- [10: How do you create a window?](#10-how-do-you-create-a-window)
- [11: How do you load an HTML file into a window?](#11-how-do-you-load-an-html-file-into-a-window)
- [12: How do you load a development server into a window?](#12-how-do-you-load-a-development-server-into-a-window)
- [13: What happens when all windows close?](#13-what-happens-when-all-windows-close)
- [14: What is the activate event on macOS?](#14-what-is-the-activate-event-on-macos)
- [15: What does contextIsolation do?](#15-what-does-contextisolation-do)
- [16: What does nodeIntegration do, and why is it off by default?](#16-what-does-nodeintegration-do-and-why-is-it-off-by-default)
- [17: What is contextBridge.exposeInMainWorld?](#17-what-is-contextbridgeexposeinmainworld)
- [18: What is ipcRenderer.send used for?](#18-what-is-ipcrenderersend-used-for)
- [19: What is ipcMain.on?](#19-what-is-ipcmainon)
- [20: What does ipcRenderer.invoke return?](#20-what-does-ipcrendererinvoke-return)
- [21: How do you open the DevTools for a window?](#21-how-do-you-open-the-devtools-for-a-window)
- [22: What does app.getPath() return?](#22-what-does-appgetpath-return)
- [23: What is the difference between Electron and Chromium?](#23-what-is-the-difference-between-electron-and-chromium)
- [24: What is ASAR?](#24-what-is-asar)
- [25: What are the basic files in a small Electron project?](#25-what-are-the-basic-files-in-a-small-electron-project)
- [26: How do you check which operating system the app runs on?](#26-how-do-you-check-which-operating-system-the-app-runs-on)
- [27: What does app.isPackaged tell you?](#27-what-does-appispackaged-tell-you)
- [28: What is the difference between ready-to-show and did-finish-load?](#28-what-is-the-difference-between-ready-to-show-and-did-finish-load)
- [29: How do you build an application menu?](#29-how-do-you-build-an-application-menu)
- [30: What is a Tray?](#30-what-is-a-tray)
- [31: How do you show a file open dialog?](#31-how-do-you-show-a-file-open-dialog)
- [32: What does shell.openExternal do?](#32-what-does-shellopenexternal-do)
- [33: How do you show a native notification?](#33-how-do-you-show-a-native-notification)
- [34: What is globalShortcut?](#34-what-is-globalshortcut)
- [35: What is nativeTheme used for?](#35-what-is-nativetheme-used-for)
- [36: What is the screen module?](#36-what-is-the-screen-module)
- [37: What is the clipboard module?](#37-what-is-the-clipboard-module)
- [38: What does app.setAsDefaultProtocolClient do?](#38-what-does-appsetasdefaultprotocolclient-do)
- [39: What is requestSingleInstanceLock for?](#39-what-is-requestsingleinstancelock-for)
- [40: What is the second-instance event?](#40-what-is-the-second-instance-event)
- [41: What is a BrowserWindow in relation to a WebContents?](#41-what-is-a-browserwindow-in-relation-to-a-webcontents)
- [42: How do you use the Dock on macOS?](#42-how-do-you-use-the-dock-on-macos)
- [43: How do you start the app automatically at login?](#43-how-do-you-start-the-app-automatically-at-login)
- [44: What is webPreferences?](#44-what-is-webpreferences)
- [45: How do you set a Content Security Policy?](#45-how-do-you-set-a-content-security-policy)
- [46: What is process.versions.electron?](#46-what-is-processversionselectron)
- [47: What is the difference between app.getVersion() and process.versions.electron?](#47-what-is-the-difference-between-appgetversion-and-processversionselectron)
- [48: What does a webContents load event tell you?](#48-what-does-a-webcontents-load-event-tell-you)
- [49: How do you quit the app from code?](#49-how-do-you-quit-the-app-from-code)
- [50: How do you hide a window instead of closing it?](#50-how-do-you-hide-a-window-instead-of-closing-it)

### Moderate Questions (51-100)

- [51: How do you keep the IPC surface small?](#51-how-do-you-keep-the-ipc-surface-small)
- [52: How do you validate IPC input in the main process?](#52-how-do-you-validate-ipc-input-in-the-main-process)
- [53: How do you subscribe to events from the main process without leaking listeners?](#53-how-do-you-subscribe-to-events-from-the-main-process-without-leaking-listeners)
- [54: How do you let the renderer talk directly to a utility process?](#54-how-do-you-let-the-renderer-talk-directly-to-a-utility-process)
- [55: What is a utility process and when should you use it?](#55-what-is-a-utility-process-and-when-should-you-use-it)
- [56: How do you serve bundled app files with protocol.handle?](#56-how-do-you-serve-bundled-app-files-with-protocolhandle)
- [57: Why do you call registerSchemesAsPrivileged?](#57-why-do-you-call-registerschemesasprivileged)
- [58: What replaced protocol.registerFileProtocol?](#58-what-replaced-protocolregisterfileprotocol)
- [59: How do you control window.open and target="_blank" links?](#59-how-do-you-control-windowopen-and-target_blank-links)
- [60: How do you stop the page from navigating away from your app?](#60-how-do-you-stop-the-page-from-navigating-away-from-your-app)
- [61: How do you handle permission requests such as camera or notifications?](#61-how-do-you-handle-permission-requests-such-as-camera-or-notifications)
- [62: What is WebContentsView and how does it replace BrowserView?](#62-what-is-webcontentsview-and-how-does-it-replace-browserview)
- [63: How do you lay out several WebContentsView objects?](#63-how-do-you-lay-out-several-webcontentsview-objects)
- [64: How do you store a secret, such as a token, with safeStorage?](#64-how-do-you-store-a-secret-such-as-a-token-with-safestorage)
- [65: How does the built-in autoUpdater work?](#65-how-does-the-built-in-autoupdater-work)
- [66: What is electron-updater?](#66-what-is-electron-updater)
- [67: How do you package an app with electron-builder?](#67-how-do-you-package-an-app-with-electron-builder)
- [68: How do you package an app with Electron Forge?](#68-how-do-you-package-an-app-with-electron-forge)
- [69: What are Electron fuses?](#69-what-are-electron-fuses)
- [70: What is ASAR integrity?](#70-what-is-asar-integrity)
- [71: Why do you need code signing and notarization?](#71-why-do-you-need-code-signing-and-notarization)
- [72: How do you handle deep links on macOS and Windows?](#72-how-do-you-handle-deep-links-on-macos-and-windows)
- [73: How do you save and restore a window's size and position?](#73-how-do-you-save-and-restore-a-windows-size-and-position)
- [74: How do you debug the main process?](#74-how-do-you-debug-the-main-process)
- [75: What is crashReporter?](#75-what-is-crashreporter)
- [76: How do you test an Electron app end to end?](#76-how-do-you-test-an-electron-app-end-to-end)
- [77: What are native modules, and why do they need rebuilding for Electron?](#77-what-are-native-modules-and-why-do-they-need-rebuilding-for-electron)
- [78: How do you get the user's locale in the main process?](#78-how-do-you-get-the-users-locale-in-the-main-process)
- [79: What are the limits of contextBridge?](#79-what-are-the-limits-of-contextbridge)
- [80: Can the page pass a callback into the preload script?](#80-can-the-page-pass-a-callback-into-the-preload-script)
- [81: Why should the renderer not send arbitrary file paths to the main process?](#81-why-should-the-renderer-not-send-arbitrary-file-paths-to-the-main-process)
- [82: What is ipcRenderer.sendSync, and why avoid it?](#82-what-is-ipcrenderersendsync-and-why-avoid-it)
- [83: How do you make a custom title bar?](#83-how-do-you-make-a-custom-title-bar)
- [84: How do you print a page to PDF?](#84-how-do-you-print-a-page-to-pdf)
- [85: How do you block requests to certain URLs?](#85-how-do-you-block-requests-to-certain-urls)
- [86: How do you clear cache and stored data?](#86-how-do-you-clear-cache-and-stored-data)
- [87: What is a session partition?](#87-what-is-a-session-partition)
- [88: How do you know if the user is online?](#88-how-do-you-know-if-the-user-is-online)
- [89: How do you react to sleep and wake?](#89-how-do-you-react-to-sleep-and-wake)
- [90: How do you create an icon for a menu or a tray?](#90-how-do-you-create-an-icon-for-a-menu-or-a-tray)
- [91: How do you respond when a renderer process crashes?](#91-how-do-you-respond-when-a-renderer-process-crashes)
- [92: How do you handle a crashed child process such as a utility process?](#92-how-do-you-handle-a-crashed-child-process-such-as-a-utility-process)
- [93: What does app.disableHardwareAcceleration do?](#93-what-does-appdisablehardwareacceleration-do)
- [94: How do you make an HTTP request in the main process?](#94-how-do-you-make-an-http-request-in-the-main-process)
- [95: How do you control where a download is saved?](#95-how-do-you-control-where-a-download-is-saved)
- [96: How do you show a context menu on right click?](#96-how-do-you-show-a-context-menu-on-right-click)
- [97: How should you handle global shortcuts when the app quits?](#97-how-should-you-handle-global-shortcuts-when-the-app-quits)
- [98: How do multiple windows share state?](#98-how-do-multiple-windows-share-state)
- [99: How do you unit test IPC handler logic?](#99-how-do-you-unit-test-ipc-handler-logic)
- [100: Why do native modules sometimes fail after packaging?](#100-why-do-native-modules-sometimes-fail-after-packaging)

### Advanced Questions (101-150)

- [101: How does Electron's process model map to Chromium?](#101-how-does-electrons-process-model-map-to-chromium)
- [102: What does the sandbox restrict, and how does it affect preload scripts?](#102-what-does-the-sandbox-restrict-and-how-does-it-affect-preload-scripts)
- [103: Walk through the difference between XSS in a window with nodeIntegration and XSS in a hardened window.](#103-walk-through-the-difference-between-xss-in-a-window-with-nodeintegration-and-xss-in-a-hardened-window)
- [104: How do you design a least-privilege IPC API?](#104-how-do-you-design-a-least-privilege-ipc-api)
- [105: How does contextBridge work, and what are its pitfalls?](#105-how-does-contextbridge-work-and-what-are-its-pitfalls)
- [106: Which fuses matter most for security?](#106-which-fuses-matter-most-for-security)
- [107: How does ASAR integrity work, and what does it not protect?](#107-how-does-asar-integrity-work-and-what-does-it-not-protect)
- [108: How would you design a secure auto-update pipeline?](#108-how-would-you-design-a-secure-auto-update-pipeline)
- [109: What does the macOS signing and notarization pipeline look like in CI?](#109-what-does-the-macos-signing-and-notarization-pipeline-look-like-in-ci)
- [110: What are hardened runtime entitlements, and when do you need one?](#110-what-are-hardened-runtime-entitlements-and-when-do-you-need-one)
- [111: What should you know about signing Windows apps?](#111-what-should-you-know-about-signing-windows-apps)
- [112: How does a utility process help with reliability?](#112-how-does-a-utility-process-help-with-reliability)
- [113: Why use MessagePorts instead of relaying messages through the main process?](#113-why-use-messageports-instead-of-relaying-messages-through-the-main-process)
- [114: How do you move large data efficiently between processes?](#114-how-do-you-move-large-data-efficiently-between-processes)
- [115: How do you reduce startup time in an Electron app?](#115-how-do-you-reduce-startup-time-in-an-electron-app)
- [116: How do you prevent memory leaks with many windows or views?](#116-how-do-you-prevent-memory-leaks-with-many-windows-or-views)
- [117: How do sessions and partitions help a multi-account app?](#117-how-do-sessions-and-partitions-help-a-multi-account-app)
- [118: What are the security risks in a custom protocol handler?](#118-what-are-the-security-risks-in-a-custom-protocol-handler)
- [119: What changed for window.open children in Electron 45?](#119-what-changed-for-windowopen-children-in-electron-45)
- [120: How do you migrate from BrowserView to WebContentsView?](#120-how-do-you-migrate-from-browserview-to-webcontentsview)
- [121: What should you check when upgrading an app to Electron 45?](#121-what-should-you-check-when-upgrading-an-app-to-electron-45)
- [122: How do you migrate away from the synchronous safeStorage methods?](#122-how-do-you-migrate-away-from-the-synchronous-safestorage-methods)
- [123: How do you build native modules for several architectures in CI?](#123-how-do-you-build-native-modules-for-several-architectures-in-ci)
- [124: What can cause an Electron app to fail to start on Linux?](#124-what-can-cause-an-electron-app-to-fail-to-start-on-linux)
- [125: How do you debug a blank window that appears only on some Linux GPUs?](#125-how-do-you-debug-a-blank-window-that-appears-only-on-some-linux-gpus)
- [126: A packaged app takes ten seconds to start. How do you find out why?](#126-a-packaged-app-takes-ten-seconds-to-start-how-do-you-find-out-why)
- [127: Memory keeps growing after the user closes and reopens a window. What do you check?](#127-memory-keeps-growing-after-the-user-closes-and-reopens-a-window-what-do-you-check)
- [128: An IPC handler runs twice after a hot reload in development. Why?](#128-an-ipc-handler-runs-twice-after-a-hot-reload-in-development-why)
- [129: The app works in development but shows a blank page in the packaged build. What could cause it?](#129-the-app-works-in-development-but-shows-a-blank-page-in-the-packaged-build-what-could-cause-it)
- [130: Windows users cannot install the app without admin rights. How do you handle that?](#130-windows-users-cannot-install-the-app-without-admin-rights-how-do-you-handle-that)
- [131: A user clicks a deep link on macOS and the app is not running. What happens?](#131-a-user-clicks-a-deep-link-on-macos-and-the-app-is-not-running-what-happens)
- [132: Where should an app store large amounts of local data?](#132-where-should-an-app-store-large-amounts-of-local-data)
- [133: A third-party npm package in the renderer calls require('fs') and fails. What do you do?](#133-a-third-party-npm-package-in-the-renderer-calls-requirefs-and-fails-what-do-you-do)
- [134: An update breaks a feature for some users. How do you limit the damage?](#134-an-update-breaks-a-feature-for-some-users-how-do-you-limit-the-damage)
- [135: Screen sharing stopped working after the app moved to Electron 45. What changed?](#135-screen-sharing-stopped-working-after-the-app-moved-to-electron-45-what-changed)
- [136: A popup window opened by window.open no longer has window.opener. Is that a bug?](#136-a-popup-window-opened-by-windowopen-no-longer-has-windowopener-is-that-a-bug)
- [137: The app crashes on launch after a macOS update, and only on some Macs. Where do you start?](#137-the-app-crashes-on-launch-after-a-macos-update-and-only-on-some-macs-where-do-you-start)
- [138: How do you collect logs from the main process and the renderers in one place?](#138-how-do-you-collect-logs-from-the-main-process-and-the-renderers-in-one-place)
- [139: What are the accessibility basics for an Electron app?](#139-what-are-the-accessibility-basics-for-an-electron-app)
- [140: How do you translate native menus and dialogs?](#140-how-do-you-translate-native-menus-and-dialogs)
- [141: How do you stop the app from quitting when a document has unsaved changes?](#141-how-do-you-stop-the-app-from-quitting-when-a-document-has-unsaved-changes)
- [142: What is the risk with shell.openExternal, and how do you reduce it?](#142-what-is-the-risk-with-shellopenexternal-and-how-do-you-reduce-it)
- [143: Why is the webview tag a risk, and what should you use instead?](#143-why-is-the-webview-tag-a-risk-and-what-should-you-use-instead)
- [144: How should you structure the main process in a larger app?](#144-how-should-you-structure-the-main-process-in-a-larger-app)
- [145: What would you check in a security review of a shipped Electron app?](#145-what-would-you-check-in-a-security-review-of-a-shipped-electron-app)
- [146: When would you choose Electron over Tauri or a web app?](#146-when-would-you-choose-electron-over-tauri-or-a-web-app)
- [147: How would you set up a release pipeline for macOS, Windows and Linux?](#147-how-would-you-set-up-a-release-pipeline-for-macos-windows-and-linux)
- [148: How do you load a remote website inside the app safely?](#148-how-do-you-load-a-remote-website-inside-the-app-safely)
- [149: How do you support several user profiles in one app?](#149-how-do-you-support-several-user-profiles-in-one-app)
- [150: What is a good checklist before you ship an Electron app to production?](#150-what-is-a-good-checklist-before-you-ship-an-electron-app-to-production)

---

# Easy Questions (1-50)

## 1: What is Electron?

Electron is a framework for building desktop apps with web technologies. It combines Chromium, which draws the user interface, with Node.js, which gives your code access to the operating system. You write the UI in HTML, CSS and JavaScript, and you can use Node.js APIs for files, processes and network work.

## 2: What are the three main parts of an Electron app?

An Electron app has a main process, one or more renderer processes, and usually a preload script. The main process starts the app and owns the windows. Each renderer shows a web page in a window. The preload script runs inside a renderer before the page scripts and is the safe place to expose a small API to the page.

## 3: What is the main process?

The main process is the one Node.js process that starts when the app launches. It runs the entry file set in `package.json`, creates windows, and listens for app events such as `ready` and `window-all-closed`. It has full access to Node.js and the operating system, so keep it focused on tasks that need that access.

## 4: What is a renderer process?

A renderer process runs a web page with Chromium. Each window has its own renderer, so a crash in one page does not always stop the others. Renderers should behave like normal web pages, which means they should not get direct access to Node.js unless you have a very good reason.

## 5: What is a preload script?

A preload script is a JavaScript file that runs in a renderer before the page loads its own code. You set it with the `preload` option in `webPreferences`. It can read the browser APIs and Electron modules that you allow, and it is the usual place to call `contextBridge.exposeInMainWorld`.

```js
const win = new BrowserWindow({
  webPreferences: {
    preload: path.join(__dirname, "preload.js"),
  },
});
```

## 6: How does Electron know which file to start with?

Electron reads the `main` field in `package.json` and runs that file in the main process. If you set `"main": "src/main.js"`, Electron starts that file when you run `electron .` or open the packaged app. A missing or wrong `main` field is a common cause of an app that opens with no window and no error.

```json
{
  "name": "notes-app",
  "main": "src/main.js",
  "scripts": {
    "start": "electron ."
  }
}
```

## 7: How do you create a new Electron project with Electron Forge?

Run `npm init electron-app@latest`, and give the project a name and a template. Forge creates the project with a main process file, a preload file, a renderer HTML file and the scripts you need. You can then run `npm start` to open the app and `npm run make` to build installers.

```bash
npm init electron-app@latest notes-app
cd notes-app
npm start
```

## 8: How do you start the app in development?

With Electron Forge, use `npm start`, which opens the app and runs it from the project folder. Without Forge, install `electron` as a dev dependency and add a `start` script that runs `electron .`. The app runs from source files, so you do not need to package it for each change you test.

## 9: What does app.whenReady() do?

`app.whenReady()` returns a promise that resolves when Electron has finished starting up. Most APIs, such as creating windows, showing dialogs or using a `session`, must run after this point. Call it once at startup, and create your first window inside the `then` callback.

```js
const { app } = require("electron");

app.whenReady().then(() => {
  console.log("Electron is ready");
});
```

## 10: How do you create a window?

Create a `BrowserWindow` with an options object, such as `width` and `height`, and a `webPreferences` object for the preload script and the security flags. A window does not show any content until you load a page into it, so the next step is always a call to `loadFile` or `loadURL`.

```js
const { BrowserWindow } = require("electron");

const win = new BrowserWindow({
  width: 960,
  height: 640,
  webPreferences: {
    preload: path.join(__dirname, "preload.js"),
  },
});
```

## 11: How do you load an HTML file into a window?

Call `win.loadFile(path)` with the path to your HTML file. Build the path with `path.join(__dirname, 'index.html')`, so it works no matter which folder you start the app from. The method returns a promise that resolves when the file loads.

```js
win.loadFile(path.join(__dirname, "index.html"));
```

## 12: How do you load a development server into a window?

During development, many apps run a dev server such as Vite on a local port, and the window loads that address. Call `win.loadURL('http://localhost:5173')` in development and `win.loadFile` for the built files in production. Use `app.isPackaged` to choose between the two.

```js
if (app.isPackaged) {
  win.loadFile(path.join(__dirname, "dist", "index.html"));
} else {
  win.loadURL("http://localhost:5173");
}
```

## 13: What happens when all windows close?

The `window-all-closed` event fires when the last window closes. On Windows and Linux, most apps quit at that point. On macOS, the usual behavior is to keep the app running, because the menu bar and Dock stay active. A typical handler checks `process.platform` and calls `app.quit()` only when the platform is not `darwin`.

```js
app.on("window-all-closed", () => {
  if (process.platform !== "darwin") {
    app.quit();
  }
});
```

## 14: What is the activate event on macOS?

The `activate` event fires when the user clicks the app icon in the Dock and no window is open, or when the app is reopened. Many macOS apps create a new window in this handler, so the app feels like it is still running. Check `BrowserWindow.getAllWindows()` first, so you do not open a second window when one already exists.

```js
app.on("activate", () => {
  if (BrowserWindow.getAllWindows().length === 0) {
    createWindow();
  }
});
```

## 15: What does contextIsolation do?

Context isolation keeps the preload script and the page in separate JavaScript worlds. The page cannot change objects that the preload uses, so a malicious script cannot override built-in functions to steal data from your bridge. It is `true` by default in current Electron versions, and you should keep it that way.

## 16: What does nodeIntegration do, and why is it off by default?

With `nodeIntegration` on, scripts in the page can call `require` and reach Node.js modules such as `fs` and `child_process`. That is dangerous for any page that loads content you do not fully control, because a single script injection can run commands on the user's computer. Keep it off, and use a preload script with `contextBridge` to share only the functions the page needs.

## 17: What is contextBridge.exposeInMainWorld?

`contextBridge.exposeInMainWorld(name, api)` adds an object named `name` to the page's `window`. The `api` object is copied across the bridge, and its functions are proxied to the preload world. This is the safe way to give the page access to a few features without turning on Node.js in the page.

```js
// preload.js
const { contextBridge } = require("electron");

contextBridge.exposeInMainWorld("appInfo", {
  platform: process.platform,
});
```

```js
// renderer script in index.html
console.log(window.appInfo.platform);
```

## 18: What is ipcRenderer.send used for?

`ipcRenderer.send(channel, ...args)` sends a one-way message from a renderer or preload script to the main process. It does not wait for a reply, so it suits events such as a log line or a notice that the user clicked something. For a request that needs an answer, use `ipcRenderer.invoke` instead.

```js
// preload.js
const { ipcRenderer } = require("electron");

ipcRenderer.send("analytics:event", "opened-settings");
```

## 19: What is ipcMain.on?

`ipcMain.on(channel, listener)` listens for messages that a renderer sends with `ipcRenderer.send`. The listener gets an `event` object and the arguments. The `event.sender` property tells you which `webContents` sent the message, which is useful when you have several windows.

```js
const { ipcMain } = require("electron");

ipcMain.on("analytics:event", (event, name) => {
  console.log("Event from window", event.sender.id, name);
});
```

## 20: What does ipcRenderer.invoke return?

`ipcRenderer.invoke(channel, ...args)` returns a promise. The promise resolves with the value that the main process handler returns, and it rejects if the handler throws. Because of that, you can use `await` in the page and handle errors with `try` and `catch`, which is simpler than the older `send` and `on` reply pattern.

```js
async function loadNote() {
  try {
    const note = await window.api.getNote();
    console.log(note);
  } catch (error) {
    console.error("Could not load the note", error);
  }
}
```

## 21: How do you open the DevTools for a window?

Call `win.webContents.openDevTools()`. The DevTools are the same tools you know from Chrome, with the console, the element inspector and the network panel. During development, many apps open them automatically, and in production they are usually reached through a menu item or hidden behind a keyboard shortcut.

## 22: What does app.getPath() return?

`app.getPath(name)` returns the full path of a standard folder. Names such as `home`, `documents`, `downloads`, `temp` and `userData` map to the right location on each operating system. Use it instead of hard-coded paths, so the app works on Windows, macOS and Linux without changes.

```js
const { app } = require("electron");

console.log(app.getPath("documents"));
```

## 23: What is the difference between Electron and Chromium?

Chromium is the open source browser engine. Electron includes its own copy of Chromium, along with Node.js and a set of APIs for windows, menus, tray icons and the file system. The version of Chromium inside your app is fixed when you build the app, so you control when the browser engine updates.

## 24: What is ASAR?

ASAR is an archive format that packs your app files into one file named `app.asar`. Electron can read files from this archive as if they were on disk. It keeps the installed app tidy, but it is not encryption, so anyone can extract it and read the code.

## 25: What are the basic files in a small Electron project?

A small project usually has a `package.json`, a main process file such as `main.js`, a preload file such as `preload.js`, and an HTML file for the window such as `index.html`. The `package.json` names the main file and holds the start script. The other files are plain JavaScript and HTML that you can read and change.

```text
notes-app/
  package.json
  src/
    main.js
    preload.js
    index.html
```

## 26: How do you check which operating system the app runs on?

Read `process.platform` in the main process. It returns values such as `darwin` for macOS, `win32` for Windows and `linux` for Linux. Use it for small differences, such as menu layout or quit behavior, and keep platform-specific code in clearly named functions.

## 27: What does app.isPackaged tell you?

`app.isPackaged` is `true` when the app runs from a packaged build, and `false` when it runs with `electron .` during development. Developers use it to choose between a dev server URL and the built files, or to decide whether DevTools should open automatically.

## 28: What is the difference between ready-to-show and did-finish-load?

The `ready-to-show` event fires when the first frame of a window is ready to be painted, so it is the best moment to call `win.show()`. The `did-finish-load` event fires later, when the main frame has loaded. Showing the window on `ready-to-show` avoids a white flash when the window opens.

```js
const win = new BrowserWindow({ show: false });
win.once("ready-to-show", () => win.show());
win.loadFile("index.html");
```

## 29: How do you build an application menu?

Create a `Menu` with `Menu.buildFromTemplate` and pass it to `Menu.setApplicationMenu`. Each item can have a `label`, an `accelerator` for the keyboard shortcut, a `click` handler, or a built-in `role` such as `copy`, `paste` or `quit`. Roles give you the right behavior on each platform without extra code.

```js
const { Menu } = require("electron");

const template = [
  { role: "fileMenu" },
  { role: "editMenu" },
  {
    label: "View",
    submenu: [{ role: "reload" }, { role: "toggleDevTools" }],
  },
];

Menu.setApplicationMenu(Menu.buildFromTemplate(template));
```

## 30: What is a Tray?

A `Tray` is an icon in the system notification area (menu bar on macOS, system tray on Windows and Linux). Apps use it for background work, such as a sync tool that stays running after its window closes. You create it with a `nativeImage` or an icon path, and you can attach a context menu with `tray.setContextMenu`.

## 31: How do you show a file open dialog?

Call `dialog.showOpenDialog`. It returns a promise with the user's choice. Pass `properties` to control what can be selected, such as `openFile`, `openDirectory` or `multiSelections`. Show it from the main process, then send only the chosen paths to the page if the page needs them.

```js
const { dialog } = require("electron");

const result = await dialog.showOpenDialog({ properties: ["openFile"] });
if (!result.canceled) {
  console.log(result.filePaths);
}
```

## 32: What does shell.openExternal do?

`shell.openExternal(url)` opens a URL in the user's default browser or the app registered for that protocol, such as `mailto:`. It is useful for links that should not open inside your app. Only pass URLs that you have checked, because some protocols can start programs on the user's machine.

## 33: How do you show a native notification?

Use the `Notification` class from the `electron` module. Create it with a `title` and `body`, then call `show()`. On Linux, action buttons are supported as well. Notifications depend on the operating system settings, so the user may have them turned off.

```js
const { Notification } = require("electron");

new Notification({
  title: "Export finished",
  body: "Your file is ready.",
}).show();
```

## 34: What is globalShortcut?

`globalShortcut` registers keyboard shortcuts that work even when your app is not focused. You call `globalShortcut.register('CommandOrControl+Shift+K', callback)`. Global shortcuts can clash with shortcuts from other apps or the operating system, so keep them few and make them easy to change.

## 35: What is nativeTheme used for?

`nativeTheme` tells you whether the user prefers a light or dark appearance. It has a `shouldUseDarkColors` property and emits an `updated` event when the system setting changes. You can also set `nativeTheme.themeSource` to `'light'`, `'dark'` or `'system'` to override it for your app.

## 36: What is the screen module?

The `screen` module gives information about displays. You can get the list of displays with `screen.getAllDisplays()`, the display nearest a point with `screen.getDisplayNearestPoint`, and the mouse position with `screen.getCursorScreenPoint()`. It is useful when you want to place a window on the right monitor or restore it to a valid position.

## 37: What is the clipboard module?

The `clipboard` module reads and writes the system clipboard from the main process. You can call `clipboard.writeText('hello')` and `clipboard.readText()`, and it also supports images and HTML. In a sandboxed renderer, you normally ask the main process for clipboard access through IPC instead of using the module directly.

## 38: What does app.setAsDefaultProtocolClient do?

It registers your app as the handler for a custom URL scheme, such as `myapp://`. After you call `app.setAsDefaultProtocolClient('myapp')`, the operating system opens your app when the user follows a link with that scheme. On Windows and Linux, the link arrives as a command line argument. On macOS, it arrives in the `open-url` event.

## 39: What is requestSingleInstanceLock for?

`app.requestSingleInstanceLock()` returns `true` if this is the first copy of the app, and `false` if another copy already runs. When it returns `false`, you call `app.quit()`. This stops users from opening the app twice and having two copies fight over the same files.

```js
const gotLock = app.requestSingleInstanceLock();
if (!gotLock) {
  app.quit();
} else {
  app.on("second-instance", () => {
    // Focus the existing window here
  });
}
```

## 40: What is the second-instance event?

The `second-instance` event fires in the first app instance when a second copy starts. The event handler gets the command line arguments and the working directory of the second copy. Use it to focus the existing window, and to pass along a file path or a deep link that the second copy received.

## 41: What is a BrowserWindow in relation to a WebContents?

A `BrowserWindow` is the native window that the user sees, with a frame, title bar and size. Its `webContents` property is the object that controls the page inside that window, such as loading a URL, sending IPC messages or opening DevTools. In most apps, you call methods on `win` for window behavior and on `win.webContents` for page behavior.

## 42: How do you use the Dock on macOS?

The `app.dock` object exists only on macOS. You can set a bounce with `app.dock.bounce()`, show a badge with `app.dock.setBadge('3')`, and change the menu with `app.dock.setMenu`. Always check `process.platform === 'darwin'` before calling it, or the code will throw on other systems.

## 43: How do you start the app automatically at login?

Use `app.setLoginItemSettings({ openAtLogin: true })`. On macOS and Windows, this adds the app to the login items list. Call it again with `openAtLogin: false` to remove it. Some systems need extra steps, so test it on each platform you ship to.

## 44: What is webPreferences?

`webPreferences` is an options object you pass to `BrowserWindow` or `WebContentsView`. It controls how the page runs, including `preload`, `contextIsolation`, `sandbox`, `nodeIntegration`, `webSecurity` and `partition`. Most security settings live here, so review it for each window you create.

## 45: How do you set a Content Security Policy?

A Content Security Policy (CSP) tells the renderer which sources it may load scripts, styles and other resources from. You can add it as a `<meta http-equiv="Content-Security-Policy">` tag in your HTML or as a response header using `session.defaultSession.webRequest.onHeadersReceived`. A strict policy like `script-src 'self'` blocks inline scripts and most remote code.

```js
const { session } = require("electron");

session.defaultSession.webRequest.onHeadersReceived((details, callback) => {
  callback({
    responseHeaders: {
      ...details.responseHeaders,
      "Content-Security-Policy": ["default-src 'self'"],
    },
  });
});
```

## 46: What is process.versions.electron?

`process.versions` is an object with version numbers for the runtime. `process.versions.electron` gives the Electron version, `process.versions.chrome` gives the Chromium version, and `process.versions.node` gives the Node.js version. These values are useful for bug reports and for code that checks a feature is available.

## 47: What is the difference between app.getVersion() and process.versions.electron?

`app.getVersion()` returns the version of your application, which comes from `package.json` (`version`). `process.versions.electron` returns the version of the Electron runtime your app is built with. The two are unrelated: your app might be version 2.3.0 running on Electron 45.

## 48: What does a webContents load event tell you?

The `did-finish-load` event fires when the page's main frame has finished loading. The `dom-ready` event fires earlier, when the DOM is parsed. If you need to run code after the page is visible, `ready-to-show` on the window is usually a better signal.

## 49: How do you quit the app from code?

Call `app.quit()`. This sends the `before-quit` event, closes windows (each one gets a `close` event first), and then fires `will-quit`. If you call `app.exit()` instead, the app stops right away without those events, so unsaved data may be lost.

## 50: How do you hide a window instead of closing it?

Listen to the window's `close` event and call `event.preventDefault()`, then call `win.hide()`. This is common for tray apps, where the window should stay in memory and reopen fast. Use a flag so that a real quit, such as from the tray menu, is still allowed to close the window.

```js
let isQuitting = false;
app.on("before-quit", () => {
  isQuitting = true;
});

win.on("close", (event) => {
  if (!isQuitting) {
    event.preventDefault();
    win.hide();
  }
});
```

# Moderate Questions (51-100)

## 51: How do you keep the IPC surface small?

Expose only the channels the page really needs. Instead of a generic `ipcRenderer.invoke` wrapper that accepts any channel name, write named functions in the preload script, such as `saveNote` or `openProject`. This is an allowlist, so a compromised page cannot call channels you never meant to expose.

```js
// preload.js
contextBridge.exposeInMainWorld("api", {
  saveNote: (text) => ipcRenderer.invoke("notes:save", text),
  openProject: (id) => ipcRenderer.invoke("projects:open", id),
});
```

## 52: How do you validate IPC input in the main process?

Treat every value that comes from a renderer as untrusted, even if your own UI sends it. Check types, lengths and ranges before you use them. You can also check `event.senderFrame.url` to make sure the request came from your own page and not from a frame that loaded remote content.

```js
ipcMain.handle("notes:save", async (event, text) => {
  const origin = new URL(event.senderFrame.url).protocol;
  if (origin !== "app:") throw new Error("Untrusted sender");
  if (typeof text !== "string" || text.length > 100_000) {
    throw new Error("Invalid note");
  }
  // save the note
  return true;
});
```

## 53: How do you subscribe to events from the main process without leaking listeners?

`ipcRenderer.on` adds a listener and gives you no way to remove it from the page. Wrap it in a function that returns an unsubscribe callback. Keep the listener reference so `removeListener` can find it. Without this, every time a component mounts you add another listener, and the memory and the number of callbacks grow.

```js
// preload.js
contextBridge.exposeInMainWorld("events", {
  onProgress: (callback) => {
    const listener = (_event, value) => callback(value);
    ipcRenderer.on("download:progress", listener);
    return () => ipcRenderer.removeListener("download:progress", listener);
  },
});
```

## 54: How do you let the renderer talk directly to a utility process?

Create a `MessageChannelMain` in the main process. Send one port to the utility process with `child.postMessage`, and send the other port to the window with `win.webContents.postMessage`. After that, the two sides talk directly, and the main process does not have to relay each message.

```js
const path = require("node:path");
const { MessageChannelMain, utilityProcess } = require("electron");

const child = utilityProcess.fork(path.join(__dirname, "worker.js"));
const { port1, port2 } = new MessageChannelMain();

child.postMessage({ type: "connect" }, [port1]);
win.webContents.postMessage("connect-port", null, [port2]);
```

## 55: What is a utility process and when should you use it?

`utilityProcess.fork` starts a separate Node.js process that is not a renderer and has no window. Use it for CPU-heavy work, such as image processing or indexing, or for code that uses a native module and might crash. If it crashes, the main process and the windows keep running. You can listen to the `exit` event on the returned `UtilityProcess` and restart it.

```js
const { utilityProcess } = require("electron");

const child = utilityProcess.fork(path.join(__dirname, "indexer.js"), [], {
  serviceName: "indexer",
});

child.on("exit", (code) => {
  console.log("Indexer stopped with code", code);
});
```

## 56: How do you serve bundled app files with protocol.handle?

Register a custom scheme such as `app://` and answer its requests with `protocol.handle`. The handler gets a `Request` and returns a `Response`, so you can use `net.fetch` to read a file from disk. This is better than loading `file://` URLs, because the page gets a real origin and works with `fetch`, service workers and a Content Security Policy.

```js
const { app, protocol, net } = require("electron");
const path = require("node:path");
const { pathToFileURL } = require("node:url");

protocol.registerSchemesAsPrivileged([
  {
    scheme: "app",
    privileges: { standard: true, secure: true, supportFetchAPI: true },
  },
]);

app.whenReady().then(() => {
  const root = path.join(__dirname, "dist");

  protocol.handle("app", (request) => {
    const { pathname } = new URL(request.url);
    const relative =
      pathname === "/" ? "index.html" : decodeURIComponent(pathname);
    const file = path.normalize(path.join(root, relative));

    if (!file.startsWith(root + path.sep)) {
      return new Response("Forbidden", { status: 403 });
    }
    return net.fetch(pathToFileURL(file).toString());
  });
});
```

## 57: Why do you call registerSchemesAsPrivileged?

Custom schemes are not standard by default, so the browser will not treat them like `https://`. `protocol.registerSchemesAsPrivileged` marks a scheme as standard, secure and able to support `fetch`. You must call it before the `ready` event, and only once. Without it, things like cookies, `localStorage` and CORS requests may not work with your scheme.

## 58: What replaced protocol.registerFileProtocol?

The `register*Protocol` and `intercept*Protocol` methods are deprecated since Electron 25. The replacement is `protocol.handle(scheme, handler)`, which takes a function that returns a `Response`. Older code that calls `registerFileProtocol` still runs in many apps, but new code should use `protocol.handle`.

## 59: How do you control window.open and target="_blank" links?

Call `win.webContents.setWindowOpenHandler` and return an object with an `action`. Return `{ action: 'deny' }` to block the new window, or `{ action: 'allow' }` to let it open. Most apps deny by default and send trusted links to the user's browser with `shell.openExternal`.

```js
win.webContents.setWindowOpenHandler(({ url }) => {
  const { protocol } = new URL(url);
  if (protocol === "https:") {
    shell.openExternal(url);
  }
  return { action: "deny" };
});
```

## 60: How do you stop the page from navigating away from your app?

Listen to the `will-navigate` event on `webContents`. Call `event.preventDefault()` when the new URL is not one you expect. Parse the URL with `new URL(url)` and compare the origin. Do not use `startsWith` on the string, because values such as `https://app.example.com.evil.net` pass that check.

```js
win.webContents.on("will-navigate", (event, url) => {
  const { origin } = new URL(url);
  if (origin !== "app://bundle") {
    event.preventDefault();
  }
});
```

## 61: How do you handle permission requests such as camera or notifications?

By default, Electron approves permission requests unless you set a handler. Call `session.defaultSession.setPermissionRequestHandler` after the app is ready. In the handler, call `callback(true)` for permissions you need and `callback(false)` for the rest. In Electron 45, screen and window capture arrive as `display-capture`, so a handler that allows only `media` will break screen sharing.

```js
const allowed = new Set(["notifications", "display-capture"]);

session.defaultSession.setPermissionRequestHandler(
  (webContents, permission, callback) => {
    callback(allowed.has(permission));
  },
);
```

## 62: What is WebContentsView and how does it replace BrowserView?

`WebContentsView` is a view that shows a web page inside a window, and you can put several of them side by side. The `BrowserView` class is marked as deprecated in the Electron docs, and `WebContentsView` is the class to use for the same job. Each view has a `webContents` property, and you add it to the window's `contentView`.

## 63: How do you lay out several WebContentsView objects?

Use a `BaseWindow` as the frame and add each view to `win.contentView`. Views do not resize themselves, so you set their bounds with `setBounds` and update them when the window resizes.

```js
const { BaseWindow, WebContentsView } = require("electron");

const win = new BaseWindow({ width: 1200, height: 800 });
const sidebar = new WebContentsView();
const main = new WebContentsView();

win.contentView.addChildView(sidebar);
win.contentView.addChildView(main);

function layout() {
  const [width, height] = win.getContentSize();
  sidebar.setBounds({ x: 0, y: 0, width: 240, height });
  main.setBounds({ x: 240, y: 0, width: width - 240, height });
}

layout();
win.on("resize", layout);

sidebar.webContents.loadFile("sidebar.html");
main.webContents.loadURL("https://example.com");
```

## 64: How do you store a secret, such as a token, with safeStorage?

`safeStorage` encrypts data with a key the operating system protects, such as Keychain on macOS. Use the async methods, because the synchronous ones are deprecated in Electron 45 and will be removed in Electron 46. Store the encrypted bytes as a file in `userData`, and never keep the plain token in a regular settings file.

```js
const { safeStorage } = require("electron");

async function saveToken(token) {
  const available = await safeStorage.isAsyncEncryptionAvailable();
  if (!available) throw new Error("Secure storage is not available");

  const encrypted = await safeStorage.encryptStringAsync(token);
  return encrypted.toString("base64");
}

async function loadToken(base64) {
  const { result } = await safeStorage.decryptStringAsync(
    Buffer.from(base64, "base64"),
  );
  return result;
}
```

## 65: How does the built-in autoUpdater work?

`autoUpdater` is Electron's update module. You set a feed URL with `setFeedURL`, call `checkForUpdates`, and listen for events such as `update-available` and `update-downloaded`. When the update is downloaded, you call `quitAndInstall`. On macOS, the app must be code signed, and on Windows the update uses Squirrel. Linux has no built-in updater, so you should use the distribution's package manager.

```js
const { app, autoUpdater, dialog } = require("electron");

autoUpdater.setFeedURL({ url: "https://updates.example.com/releases" });

autoUpdater.on("update-downloaded", async () => {
  const { response } = await dialog.showMessageBox({
    message: "A new version is ready. Restart now?",
    buttons: ["Restart", "Later"],
  });
  if (response === 0) autoUpdater.quitAndInstall();
});

if (app.isPackaged) autoUpdater.checkForUpdates();
```

## 66: What is electron-updater?

`electron-updater` is a package from the electron-builder project. It checks update feeds that electron-builder creates, such as files on GitHub Releases or an S3 bucket, and it works on Linux too. Many teams prefer it over the raw `autoUpdater` module because the feed setup is simpler to automate in CI.

## 67: How do you package an app with electron-builder?

Add a `build` section to `package.json` or a separate config file. Set the `appId`, the `productName`, and one or more targets per platform, then run `electron-builder`. The tool reads the Electron files, creates the installers, and can sign and publish them.

```json
{
  "build": {
    "appId": "com.example.notes",
    "productName": "Notes",
    "files": ["src/**/*", "package.json"],
    "mac": { "target": "dmg" },
    "win": { "target": "nsis" },
    "linux": { "target": ["AppImage", "deb"] }
  }
}
```

```bash
npx electron-builder --mac --win --linux
```

## 68: How do you package an app with Electron Forge?

Forge uses a `forge.config.js` file. The `packagerConfig` option controls the packaging step, such as `asar: true` for archives and icons. The `makers` array lists the installers to build for each platform. Then `npm run make` creates them.

```js
module.exports = {
  packagerConfig: {
    asar: true,
    icon: "./assets/icon",
  },
  makers: [
    { name: "@electron-forge/maker-squirrel" },
    { name: "@electron-forge/maker-dmg" },
    { name: "@electron-forge/maker-deb" },
  ],
};
```

## 69: What are Electron fuses?

Fuses are switches in the Electron binary that turn some runtime features on or off. Examples include `RunAsNode`, which makes the binary behave like plain Node.js, and `OnlyLoadAppFromAsar`, which limits loading to the archive. You flip them at package time with the `@electron/fuses` package, before code signing, so they cannot be changed after the app ships.

```js
const { flipFuses, FuseVersion, FuseV1Options } = require("@electron/fuses");

flipFuses(require("electron"), {
  version: FuseVersion.V1,
  [FuseV1Options.RunAsNode]: false,
  [FuseV1Options.EnableCookieEncryption]: true,
  [FuseV1Options.EnableNodeOptionsEnvironmentVariable]: false,
  [FuseV1Options.EnableNodeCliInspectArguments]: false,
});
```

## 70: What is ASAR integrity?

ASAR integrity is a check that the app's `app.asar` file has not changed since the build. The build stores a hash of the archive header in the Electron binary, and the `EnableEmbeddedAsarIntegrityValidation` fuse tells Electron to check it at startup. It helps catch tampering with the app code, but it does not protect data in the user's profile.

## 71: Why do you need code signing and notarization?

On macOS, Gatekeeper blocks apps that are not signed with a Developer ID certificate, and it warns on apps that have not been notarized by Apple. Signing proves who built the app, and notarization means Apple has scanned it. Without both, users see warnings or cannot open the app. Windows has a similar concept called Authenticode signing, which helps SmartScreen trust the installer.

## 72: How do you handle deep links on macOS and Windows?

Call `app.setAsDefaultProtocolClient` for your scheme. On macOS, the link arrives in the `open-url` event, and the app must be running or the event is delivered at launch. On Windows and Linux, the link arrives as an argument in `process.argv` of a new instance, which is passed to the first instance through `second-instance`. Handle both paths in the same function.

```js
app.on("open-url", (event, url) => {
  event.preventDefault();
  handleDeepLink(url);
});

app.on("second-instance", (event, argv) => {
  const link = argv.find((arg) => arg.startsWith("myapp://"));
  if (link) handleDeepLink(link);
});
```

## 73: How do you save and restore a window's size and position?

Listen to `resize` and `move` events, debounce them, and write the bounds to a settings file in `userData`. On launch, read the file and pass the values to `BrowserWindow`. Check that the saved position is still on a connected display, because a monitor may have been unplugged since the last run.

```js
const { screen } = require("electron");

function isVisible(bounds) {
  return screen.getAllDisplays().some(({ workArea }) => {
    return (
      bounds.x >= workArea.x &&
      bounds.y >= workArea.y &&
      bounds.x < workArea.x + workArea.width &&
      bounds.y < workArea.y + workArea.height
    );
  });
}
```

## 74: How do you debug the main process?

Start Electron with the `--inspect` flag, for example `npx electron --inspect=5858 .`. Then attach a Node.js debugger, such as the one in VS Code or Chrome's `chrome://inspect` page. Renderers are debugged separately with DevTools, which you open with `webContents.openDevTools()` or a keyboard shortcut.

## 75: What is crashReporter?

`crashReporter` collects crash dumps from the main process, renderers and utility processes. You start it early with `crashReporter.start`, giving a `submitURL` for your crash server and an `uploadToServer` flag. Set `uploadToServer: false` in development, so you can still inspect crash dumps locally without sending them.

## 76: How do you test an Electron app end to end?

Playwright can launch an Electron app and control its windows. Use `_electron.launch` from the `playwright` package, pass the path to your app, and call `firstWindow` to get a page object. You can then click buttons, fill forms and check the DOM, the same way you would test a web page. Keep the tests on a built or dev version of the app, and mock network calls that you do not want to make.

```js
const { _electron: electron } = require("playwright");

async function run() {
  const app = await electron.launch({ args: ["."] });
  const window = await app.firstWindow();
  await window.click("#save");
  await app.close();
}
```

## 77: What are native modules, and why do they need rebuilding for Electron?

A native module is a Node.js addon written in C, C++ or Rust, with a `.node` binary file. Electron uses its own Node.js version and its own V8 engine, so a binary built for plain Node.js will not load. The module must be built against the Electron headers, which is what `@electron/rebuild` does. Prebuilt binaries that target Electron's ABI avoid this step for many packages.

## 78: How do you get the user's locale in the main process?

Call `app.getLocale()`. It returns a language tag such as `en-US` or `de`. The value reflects the locale the app runs with, so you can use it to pick translations on first launch. Some apps also read `app.getSystemLocale()` for the system setting when the app language is different.

## 79: What are the limits of contextBridge?

The bridge copies values, it does not share objects. Plain data such as strings, numbers, arrays and objects are copied. Functions are proxied, but the prototype chains and custom classes of objects are lost on the other side. DOM nodes and some host objects cannot be passed across the bridge at all, so expose plain data and functions only.

## 80: Can the page pass a callback into the preload script?

Yes. A function passed through `contextBridge` is proxied, so the preload can call it when an event happens. The page can pass a callback to the API, and the preload keeps a reference to it. Be careful with what the callback receives, because the values are copied, and be ready for the callback to stop working if the page reloads.

## 81: Why should the renderer not send arbitrary file paths to the main process?

If the renderer can pass any path, a bug in the page could read or overwrite any file the user can access. Instead, ask the user with a `dialog` in the main process and keep the chosen path there, or give the renderer an ID that maps to a path you control. Check every path against an allowed folder before you read or write it.

## 82: What is ipcRenderer.sendSync, and why avoid it?

`sendSync` blocks the renderer until the main process replies. While it waits, the page cannot paint or respond to input, so a slow handler freezes the UI. Use `invoke` instead, which returns a promise and leaves the page responsive.

## 83: How do you make a custom title bar?

Set `titleBarStyle: 'hidden'` in the `BrowserWindow` options, which removes the native title bar and keeps the window controls on macOS. Then mark the draggable parts of your header with the CSS property `-webkit-app-region: drag`, and mark buttons inside it with `no-drag`. On Windows and Linux, `titleBarOverlay` can keep the window controls visible over your content.

```css
.titlebar {
  -webkit-app-region: drag;
}

.titlebar button {
  -webkit-app-region: no-drag;
}
```

## 84: How do you print a page to PDF?

Call `win.webContents.printToPDF(options)`. It returns a promise with a `Buffer` that holds the PDF. You can set options such as `pageSize` and `landscape`. Write the buffer with `fs.promises.writeFile` after you ask the user where to save it.

```js
const fs = require("node:fs/promises");

async function exportReport() {
  const pdf = await win.webContents.printToPDF({
    landscape: false,
    pageSize: "A4",
  });
  await fs.writeFile("/tmp/report.pdf", pdf);
}
```

## 85: How do you block requests to certain URLs?

Use `session.defaultSession.webRequest.onBeforeRequest` with a URL filter. In the listener, call `callback({ cancel: true })` to block the request, or `callback({})` to let it through. This is a good place to block tracking domains or remote scripts that the app should never load.

```js
session.defaultSession.webRequest.onBeforeRequest(
  { urls: ["https://ads.example.net/*"] },
  (details, callback) => {
    callback({ cancel: true });
  },
);
```

## 86: How do you clear cache and stored data?

Use `session.defaultSession.clearCache()` to remove the HTTP cache. Use `session.defaultSession.clearStorageData()` to remove cookies, local storage, IndexedDB and similar data. Both return promises. Clearing data on logout is a common use, and it should run for every session that holds user data.

## 87: What is a session partition?

A partition is a named session with its own cookies, cache and storage. Set it in `webPreferences` with `partition: 'persist:account-1'`. Windows that use the same partition share data, and windows in different partitions do not. Use `persist:` to keep the data on disk between runs, and leave off the prefix for data that should disappear when the app closes.

```js
const win = new BrowserWindow({
  webPreferences: { partition: "persist:account-1" },
});
```

## 88: How do you know if the user is online?

In the renderer, read `navigator.onLine` and listen to the `online` and `offline` events on `window`. The value only tells you whether the network interface is up, not whether your server is reachable. For a real check, make a request to your API and handle the failure.

## 89: How do you react to sleep and wake?

Use `powerMonitor` from the main process. It emits `suspend` when the system is going to sleep and `resume` when it wakes up. Other useful events include `lock-screen` and `unlock-screen`. Use them to pause timers, close network connections, or refresh data after the machine wakes.

```js
const { powerMonitor } = require("electron");

powerMonitor.on("suspend", () => {
  console.log("System is going to sleep");
});

powerMonitor.on("resume", () => {
  console.log("System woke up");
});
```

## 90: How do you create an icon for a menu or a tray?

Use `nativeImage.createFromPath` with a file path, or `nativeImage.createFromDataURL` for an image in memory. Icons for the tray are usually small and may need a separate `@2x` version for high density displays. Check that the image is not empty before you pass it to `new Tray`, because an empty image shows nothing.

## 91: How do you respond when a renderer process crashes?

Listen to the `render-process-gone` event on `webContents`. The event gives a `details` object with a `reason`, such as `crashed`, `killed` or `oom`. Reload the window for recoverable reasons, and show a message to the user if the crash repeats, so the app does not enter a loop of reloads.

```js
win.webContents.on("render-process-gone", (event, details) => {
  console.error("Renderer gone:", details.reason);
  if (details.reason !== "clean-exit") {
    win.reload();
  }
});
```

## 92: How do you handle a crashed child process such as a utility process?

Listen to the app-level `child-process-gone` event. It fires for helper processes, such as GPU and utility processes, and the details include a `type` and a `reason`. Log the event, and restart the service that depends on the process if your app needs it.

## 93: What does app.disableHardwareAcceleration do?

It turns off GPU rendering for the whole app. Some systems have buggy GPU drivers that cause blank windows, flicker or crashes. Call it before the `ready` event, and only when you have a reason, because turning it off makes rendering slower on capable hardware.

## 94: How do you make an HTTP request in the main process?

Use `net.fetch` from the `electron` module. It uses Chromium's network stack, so it respects proxy settings and the cookies in a session you choose. It returns a promise like the browser's `fetch`. Use it instead of the Node.js `http` module when you need the same network behavior as the renderer.

```js
const { net } = require("electron");

async function getStatus() {
  const response = await net.fetch("https://api.example.com/status");
  return response.json();
}
```

## 95: How do you control where a download is saved?

Listen to the `will-download` event on the session. The event gives you a `DownloadItem`. Call `item.setSavePath(path)` to choose the destination, which skips the save dialog. Listen to the `updated` and `done` events on the item to show progress and the final state.

```js
session.defaultSession.on("will-download", (event, item) => {
  item.setSavePath(path.join(app.getPath("downloads"), item.getFilename()));

  item.on("done", (_event, state) => {
    console.log("Download finished with state", state);
  });
});
```

## 96: How do you show a context menu on right click?

Listen to the `context-menu` event on `webContents`. In the handler, build a `Menu` for the clicked element and call `popup`. The event gives you the `x` and `y` position, and you can add items based on what was clicked, such as copy and paste for text fields.

```js
win.webContents.on("context-menu", (event, params) => {
  const menu = Menu.buildFromTemplate([
    { role: "cut" },
    { role: "copy" },
    { role: "paste" },
  ]);
  menu.popup({ window: win, x: params.x, y: params.y });
});
```

## 97: How should you handle global shortcuts when the app quits?

Call `globalShortcut.unregisterAll()` in the `will-quit` handler. Shortcuts are registered at the operating system level, so they can stay active after the app exits if you do not clean them up. Also check the return value of `register`, because it returns `false` when the shortcut is already taken.

## 98: How do multiple windows share state?

Keep the state in the main process, and treat it as the single source of truth. When a window changes something, it sends an IPC message to the main process. The main process updates the state and sends the new value to every window with `webContents.send`. This avoids windows that show stale data.

## 99: How do you unit test IPC handler logic?

Move the logic out of the `ipcMain.handle` calls and into plain functions that take their input as arguments. Test those functions with a normal test runner, such as Node's built-in `node:test` runner or Vitest, without starting Electron. The handler becomes a thin wrapper that calls the function, which is easy to test and easy to read.

## 100: Why do native modules sometimes fail after packaging?

Files inside an ASAR archive can be read, but a native `.node` file must be loaded from disk, and the OS cannot load it from inside the archive. Tell electron-builder to unpack these files with the `asarUnpack` option, and make sure the path in your code points to the unpacked location. Forgetting this step is one of the most common packaging bugs.

```json
{
  "build": {
    "asarUnpack": ["node_modules/better-sqlite3/**/*"]
  }
}
```

# Advanced Questions (101-150)

## 101: How does Electron's process model map to Chromium?

Electron's main process plays the role of Chromium's browser process. It owns the windows, the app lifecycle and the access to the operating system. Each renderer is a Chromium renderer process, which runs the web page in a sandbox when enabled. Chromium also starts helper processes such as the GPU process and the network service, and Electron adds utility processes for your own background work. A crash or hang in one process usually stays contained, which is why you should keep heavy work out of the main process.

## 102: What does the sandbox restrict, and how does it affect preload scripts?

The sandbox limits what a renderer can do at the operating system level, such as opening files or starting processes. A sandboxed preload script does not get the full Node.js environment. It gets `electron`, `process` and `global`, and a small set of module shims. In Electron 45, the `events`, `timers` and `url` shims are gone, and so are the `Buffer`, `setImmediate` and `clearImmediate` globals. Code that used them in a preload will break after the upgrade, so move that logic to the main process or import the replacement from a bundled package.

## 103: Walk through the difference between XSS in a window with nodeIntegration and XSS in a hardened window.

With `nodeIntegration: true`, a cross-site scripting bug runs with full Node.js access, so the attacker can call `require('child_process')` and start any program. In a hardened window with `nodeIntegration: false`, `contextIsolation: true` and the sandbox on, the same bug only runs JavaScript in the page. The attacker can call the functions you exposed through `contextBridge`, so the damage depends on how safe that API is. That is why the attack surface of the bridge matters as much as the flags.

## 104: How do you design a least-privilege IPC API?

Start from the list of actions the UI really needs, and expose one named function per action. Each handler should validate its input, check the sender, and limit what it can touch, such as a single folder or one database table. Avoid passing raw `ipcRenderer` to the page and avoid generic channels that take a command string. Keep one source of truth for the allowed channel names, and use TypeScript types or a schema shared between the preload and the main process.

## 105: How does contextBridge work, and what are its pitfalls?

`contextBridge` copies values across the boundary and wraps functions in proxies, so calls from the page run the function in the isolated preload world. Every call crosses a process or world boundary, which costs time, so avoid chatty APIs that call the bridge thousands of times per second. Objects keep their data but lose their prototype, and some values such as errors may not look the same on the other side. Also, a function that the page passes in is still running page code, so do not trust its return values.

## 106: Which fuses matter most for security?

`RunAsNode` makes the binary act as plain Node.js when the environment variable `ELECTRON_RUN_AS_NODE` is set, so turning it off removes that trick. `EnableNodeOptionsEnvironmentVariable` and `EnableNodeCliInspectArguments` stop attackers from loading code through `NODE_OPTIONS` or `--inspect` flags. `OnlyLoadAppFromAsar` limits the app to the archive, and `EnableEmbeddedAsarIntegrityValidation` checks it at startup. `EnableCookieEncryption` encrypts cookies on disk. `GrantFileProtocolExtraPrivileges` should stay off unless you have a specific need, because it gives `file://` pages more rights.

## 107: How does ASAR integrity work, and what does it not protect?

At package time, the build hashes the header of `app.asar` and stores the value in the Electron binary. When the fuse is on, Electron checks the archive at startup and refuses to run if the hash does not match. This catches simple edits to the app code. It does not protect against an attacker who can modify the whole install, and it does not protect the user's data. Code signing is the defense that covers the binary itself, so use both.

## 108: How would you design a secure auto-update pipeline?

Build the release in CI from a clean state, sign every artifact, and publish it over HTTPS to a feed you control. The app should verify the signature that the OS checks, such as the macOS code signature or the Windows Authenticode signature, and the updater rejects anything unsigned. Keep the signing keys in a secret store with restricted access, not on a developer laptop. Roll out gradually to a percentage of users, watch crash rates, and keep the previous version available for a rollback.

## 109: What does the macOS signing and notarization pipeline look like in CI?

First, sign the app with a Developer ID Application certificate and enable the hardened runtime. Then submit the signed archive to Apple's notary service with credentials, such as an App Store Connect API key or an Apple ID with an app-specific password. After Apple accepts it, attach the ticket to the app, so it works offline. Electron Forge and electron-builder both have options for signing and notarizing, and the credentials go into CI secrets, never into the repository.

## 110: What are hardened runtime entitlements, and when do you need one?

The hardened runtime blocks some behaviors that attackers use, such as loading unsigned libraries or writing to executable memory. Entitlements are exceptions you grant in a plist file. Electron's default entitlements include `com.apple.security.cs.allow-jit`, because V8 creates machine code at runtime. Add other entitlements only when a feature needs them, such as the camera or microphone, and keep the list short because each one is a hole.

## 111: What should you know about signing Windows apps?

Windows uses Authenticode signatures. You sign the `.exe` and the installer with `signtool` or an equivalent tool, and you add a timestamp so the signature stays valid after the certificate expires. SmartScreen uses the reputation of the signed file, and that reputation builds over time as users run the app. Extended Validation certificates used to bypass that warning right away, but they no longer do, so new apps may still see SmartScreen prompts for a while.

## 112: How does a utility process help with reliability?

A utility process runs in its own operating system process. If it crashes or runs out of memory, the main process and the windows keep working, and you can start a new one. It also keeps CPU-heavy or blocking code away from the main event loop, which means menus and windows stay responsive. Use the `exit` event to log the failure and decide when to restart it, with a backoff so you do not create a restart loop.

## 113: Why use MessagePorts instead of relaying messages through the main process?

A `MessagePort` is a direct channel between two contexts. Once you send a port to a renderer and another to a utility process, the messages go straight between them. The main process does not need to copy and forward every message, which removes a bottleneck and reduces latency. Ports also act as a capability: a context that has no port cannot talk to the other side, so you control who can reach a service.

## 114: How do you move large data efficiently between processes?

Structured clone copies the data, which is expensive for big buffers. For `ArrayBuffer` values, pass them in the transfer list so ownership moves instead of being copied. For very large content, serve it through a custom protocol handler with `stream: true` in its privileges, so the page reads chunks as they arrive. Also keep the data small in messages: send an ID or a file path and fetch the rest when the page needs it.

## 115: How do you reduce startup time in an Electron app?

Create the first window as soon as possible, and show a simple splash or the window with `show: false` until `ready-to-show`. Delay work that the first screen does not need, such as indexing or update checks, until after the window shows. Keep the preload script small, and split the renderer bundle so that the first screen loads fewer files. Avoid synchronous file reads before `ready`, because they block the startup path.

## 116: How do you prevent memory leaks with many windows or views?

Close each window or view you no longer need, and remove a `WebContentsView` from its parent with `removeChildView` before you close it. Remove IPC listeners and timers on the page side when the page unloads. Keep references to windows in one place and set them to `null` after they close. Check with a heap snapshot in DevTools or the main process debugger after you open and close the same window many times.

## 117: How do sessions and partitions help a multi-account app?

Each partition has its own cookies, cache, local storage and permissions. Give each account its own `persist:` partition, and you avoid mixing one user's login with another's. Set the permission handler on each session, not only on the default one, so every partition gets the same rules. When an account is removed, clear that partition's data with `clearStorageData`.

## 118: What are the security risks in a custom protocol handler?

The handler runs with your app's rights, so path traversal is the main risk. A request such as `app://bundle/../../secret` can escape the folder if you join paths without checking. Normalize the path and confirm it still starts with the root folder. Also avoid giving the scheme `bypassCSP` unless you need it, and avoid returning file contents for paths that the page should never load.

## 119: What changed for window.open children in Electron 45?

A child window that has a different sandbox state than its parent now gets its own renderer process and no `window.opener` link. That is safer, because the parent cannot script the child, but code that relies on `window.opener` will fail. If you need communication between such windows, use a different channel, such as a MessagePort passed through the main process, and test the popup flow after upgrading.

## 120: How do you migrate from BrowserView to WebContentsView?

Create a `WebContentsView` for each embedded page, move the options from the `BrowserView` constructor into the `webPreferences` option, and add the view to `win.contentView` of a `BaseWindow`. Replace `setBrowserView` calls with `addChildView`, and replace `setBounds` logic so it runs on every window resize. Check the events and methods you used, because not every method has the same name. Then test focus, keyboard shortcuts and the loading behavior of each view.

## 121: What should you check when upgrading an app to Electron 45?

Check every preload script first, because sandboxed preloads lost the `events`, `timers` and `url` shims and the `Buffer`, `setImmediate` and `clearImmediate` globals. Check the permission handler, because screen capture arrives as `display-capture` and must be granted. Check windows that create workers, since those workers now need Node.js integration from the frame that creates them. Check any use of `contentTracing` output, which now uses Perfetto protobuf instead of JSON, and the synchronous `safeStorage` methods, which are deprecated.

## 122: How do you migrate away from the synchronous safeStorage methods?

Replace `isEncryptionAvailable` with `isAsyncEncryptionAvailable`, `encryptString` with `encryptStringAsync`, and `decryptString` with `decryptStringAsync`. The decrypt method returns an object with `result` and `shouldReEncrypt`, so read the `result` property. When `shouldReEncrypt` is `true`, encrypt the value again and save it. Do this before Electron 46, when the old methods are removed, and add a test that stores and loads a value on each platform.

## 123: How do you build native modules for several architectures in CI?

Build on the same architecture the app ships for, or use a matrix with one job per target, such as `arm64` and `x64` on macOS and Windows. Rebuild the native module against the Electron version in that job with `@electron/rebuild`. For a universal macOS build, check that every native `.node` file contains both architectures, or the app will crash on one of them. Keep the `asarUnpack` list up to date, because a missing unpacked binary is only found at runtime.

## 124: What can cause an Electron app to fail to start on Linux?

Chromium's sandbox needs either user namespaces or a setuid helper called `chrome-sandbox`. On some newer distributions, AppArmor blocks unprivileged user namespaces, and then the app fails at startup with a sandbox error. You can fix it by installing an AppArmor profile for the app, or by configuring the package to use the setuid helper with the right permissions. Disabling the sandbox works, but it weakens security, so do it only as a last resort and document it.

## 125: How do you debug a blank window that appears only on some Linux GPUs?

First, reproduce it with GPU features off, using `app.disableHardwareAcceleration()` before `ready`, or the Chromium flag `--disable-gpu`. If that fixes it, check the GPU driver and collect the output from `app.getGPUInfo('complete')` in a bug report. Also check the console for GPU process crashes, which are reported through `child-process-gone`. Keep the workaround narrow, such as only turning off acceleration on the affected driver, so that other users keep the faster rendering.

## 126: A packaged app takes ten seconds to start. How do you find out why?

Measure first. Log timestamps at the top of the main process, before `app.whenReady`, after window creation, and at `ready-to-show`. Check whether synchronous work such as reading big JSON files or running migrations sits on the startup path. Use the Chromium tracing output from `contentTracing` if the time is spent in the renderer, and compare the packaged build with the dev build, because ASAR and missing caches can change the timing.

## 127: Memory keeps growing after the user closes and reopens a window. What do you check?

Start with listeners, because each `ipcMain.on` or `ipcRenderer.on` call adds one that stays until removed. Check that timers and `setInterval` calls are cleared when the window closes, and that the main process does not keep references in an array or map. Look at the `WebContents` objects with a heap snapshot after several open and close cycles. If the number of renderers keeps growing, check that windows are closed rather than just hidden.

## 128: An IPC handler runs twice after a hot reload in development. Why?

`ipcMain.handle` throws if the same channel already has a handler, and a reload that re-runs your setup code can register it again. Call `ipcMain.removeHandler(channel)` before you register it, or keep the registration in a function that runs once. Using a single module that owns all the handlers makes this easier to track.

```js
function registerNoteHandlers() {
  ipcMain.removeHandler("notes:save");
  ipcMain.handle("notes:save", saveNote);
}
```

## 129: The app works in development but shows a blank page in the packaged build. What could cause it?

The most common cause is an absolute path in the HTML, such as `/assets/app.js`, which points to the root of the disk in a `file://` load. Use relative paths in the build, or serve the files from a custom protocol. Also check the Content Security Policy, which can block inline scripts in production, and check that the build actually copied the `dist` folder into the package. Open DevTools in the packaged app and read the console errors first.

## 130: Windows users cannot install the app without admin rights. How do you handle that?

Choose between a per-user and a per-machine install. A per-user install writes to the user's profile and does not need admin rights, so it suits most consumer apps. A per-machine install needs admin rights and is common for enterprise tools. Your installer configuration decides this, and you should also check how the auto-updater behaves in each mode, because updates may need the same level of access as the install.

## 131: A user clicks a deep link on macOS and the app is not running. What happens?

macOS launches the app and sends the URL in the `open-url` event. That event can fire before `ready`, so store the URL in a variable and handle it after the first window is created. If you handle it too early, the window may not exist yet. Test this case separately, because the flow is different from a link that opens an already running app.

## 132: Where should an app store large amounts of local data?

For structured data that grows over time, a local database in a utility process is a good choice. An embedded SQLite library, such as `better-sqlite3`, is a native module, so it needs rebuilding and unpacking, as covered earlier. The renderer's IndexedDB is simpler to use from the page, but it lives in one renderer's storage partition. Pick one owner for the data, so two processes do not write the same file at once.

## 133: A third-party npm package in the renderer calls require('fs') and fails. What do you do?

A sandboxed renderer does not allow Node.js modules, so the package will fail even with the right code. First, check whether the package has a browser build, which many do, and use it with your bundler. If the package needs file access, move that code to the main process or a utility process, and expose a small function through the preload script. Avoid turning on `nodeIntegration` to make the package work.

## 134: An update breaks a feature for some users. How do you limit the damage?

Roll the update out in stages, so only a small share of users gets it at first. Watch crash reports and error rates before you raise the share. If the release is bad, stop the rollout, publish a fixed version, and keep the old version available so that a rollback is possible. Tell users in the release notes how to recover, such as clearing a cache or reinstalling.

## 135: Screen sharing stopped working after the app moved to Electron 45. What changed?

Electron 45 sends screen and window capture requests to the permission handler as `display-capture`, not `media`. If your handler only allows `media` and denies the rest, the capture request is denied. Add `display-capture` to the allowed list in `session.setPermissionRequestHandler`. Then test the flow with a real screen and a real window, because the permission check is only part of the path.

## 136: A popup window opened by window.open no longer has window.opener. Is that a bug?

Usually it is the intended behavior. A child window that has a different sandbox state now gets its own process and no opener link, which stops the child from reaching into the parent. If your app depends on the opener, change the code to send messages through a MessagePort or through the main process. Update the popup flow to not rely on `window.opener` and test it with a real OAuth or payment popup.

## 137: The app crashes on launch after a macOS update, and only on some Macs. Where do you start?

Ask for the crash report from `~/Library/Logs/DiagnosticReports`, which shows the stack and the Electron version. Check whether the app's signature is still valid with `codesign --verify --deep --strict` on the installed app. Look for a native module that was built for another architecture, and check the entitlements, because a hardened runtime change in the OS can block code that worked before.

## 138: How do you collect logs from the main process and the renderers in one place?

Write logs in the main process to a file in `app.getPath('logs')` or `userData`, with a timestamp, a level and a process name. Let renderers send their log lines through a single IPC channel, such as `log:write`, and validate the input length before writing. Keep the logs free of tokens and personal data, and add a menu item that opens the log folder for support requests.

## 139: What are the accessibility basics for an Electron app?

Electron renderers are web pages, so the same rules apply: use semantic HTML, label buttons and inputs, and keep focus visible. Make sure all features work with the keyboard, and that dialogs trap focus until they close. Native menus and dialogs come from the operating system, so they usually work with screen readers. Test with VoiceOver on macOS and NVDA on Windows, because automated checks miss many problems.

## 140: How do you translate native menus and dialogs?

The menu labels are built in the main process, so you need the translation there as well as in the page. Read `app.getLocale()` on startup or a saved user choice, load the matching messages, and build the menu from them. When the language changes, rebuild the menu with `Menu.buildFromTemplate` and call `Menu.setApplicationMenu` again.

## 141: How do you stop the app from quitting when a document has unsaved changes?

Listen to the window's `close` event, and call `event.preventDefault()` if there are unsaved changes. Show a dialog asking the user to save, discard or cancel. If the user chooses to save, wait for the save to finish before you close the window. Be careful with `before-quit` and `close` together, because cancelling one may leave the other in a bad state, so track a flag that says the quit was confirmed.

## 142: What is the risk with shell.openExternal, and how do you reduce it?

`shell.openExternal` hands the URL to the operating system, and some protocols can run programs. If the page can choose the URL, a malicious page could open a dangerous file type or protocol. Parse the URL with `new URL()` and allow only `https:` and the protocols you need, such as `mailto:`. Reject anything else, and show the user the target address when the link is not one you control.

## 143: Why is the webview tag a risk, and what should you use instead?

The `<webview>` tag embeds another page into your page with its own process and its own options. It can be configured in ways that are easy to get wrong, and its options are set from the page's HTML, so a compromised page can change them. Prefer `WebContentsView`, which you create in the main process and control from there. You can then set its `webPreferences`, its session and its permissions without trusting the page.

## 144: How should you structure the main process in a larger app?

Keep the main process thin, and put the logic into services, such as a settings service, an updater service, a window manager and a file service. Each service owns its state and exposes a small API. The IPC layer maps channel names to service calls and validates input. This layering makes the code easier to test, and it keeps windows from holding business logic that should not depend on the UI.

## 145: What would you check in a security review of a shipped Electron app?

Check the window settings, including `contextIsolation`, `sandbox` and `nodeIntegration`, and check that no window loads remote content with more power than it needs. Review the preload APIs and each IPC handler for input validation and sender checks. Confirm the permission handler, the navigation rules, the window open handler and the Content Security Policy. Last, confirm the fuses, ASAR integrity, code signing, notarization and how the updater verifies new releases.

## 146: When would you choose Electron over Tauri or a web app?

Choose Electron when you need the full Chromium engine for consistent rendering, a large Node.js package ecosystem, or features that depend on Chromium behavior, such as a particular media stack. Choose Tauri when you want a smaller binary and can use the system web view, and you accept a Rust backend. A web app is simpler to ship and update, but it cannot use native menus, tray icons, or file access the same way. Pick based on the features you need and the team's skills.

## 147: How would you set up a release pipeline for macOS, Windows and Linux?

Use a CI matrix with one job per platform, where each job builds, signs and tests the app. Store signing keys and certificates in the CI secret store, and pass them to the job only for the release step. Run the packaging step on a clean checkout, upload the installers and their checksums as artifacts, and publish only after all platforms pass. Add a smoke test that starts the packaged app and checks that the first window loads.

## 148: How do you load a remote website inside the app safely?

Create a `WebContentsView` with its own session partition, and use a minimal or no preload script, so the page cannot reach your IPC API. Keep `contextIsolation` and the sandbox on, and do not set `nodeIntegration`. Restrict navigation to the origin you expect, deny new windows by default, and grant permissions only when the user needs them. If the page needs to talk to the app, add a narrow bridge with a short allowlist.

## 149: How do you support several user profiles in one app?

Give each profile its own session partition, such as `persist:profile-<id>`, and its own folder in `userData` for settings and files. Keep the list of profiles in the main process and check the profile ID in every IPC handler that touches data. When a profile is deleted, clear its session with `clearStorageData` and remove its folder. Test that switching profiles does not leak cookies, cache or open windows from one profile to another.

## 150: What is a good checklist before you ship an Electron app to production?

Confirm that the app runs on Electron 45 or the version you chose, and that the release notes list the breaking changes you checked. Check that `contextIsolation` and the sandbox are on, `nodeIntegration` is off, the CSP is set, and the permission handler and navigation rules are in place. Make sure the packaged app has fuses set, ASAR integrity on, and signed and notarized installers for each platform. Finally, test the auto-updater with an older build, check crash reporting, and run a smoke test on each target operating system.
