# Capacitor Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Capacitor 8, the major version released in December 2025. The focus is the Capacitor runtime itself, including plugins, native projects, the CLI, configuration, live updates and custom plugins, not Ionic UI components.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Capacitor?](#1-what-is-capacitor)
- [2: How is Capacitor different from Cordova?](#2-how-is-capacitor-different-from-cordova)
- [3: Do you need Ionic Framework to use Capacitor?](#3-do-you-need-ionic-framework-to-use-capacitor)
- [4: What does the web app run inside on a device?](#4-what-does-the-web-app-run-inside-on-a-device)
- [5: What are the ios and android folders?](#5-what-are-the-ios-and-android-folders)
- [6: What is webDir in the Capacitor config?](#6-what-is-webdir-in-the-capacitor-config)
- [7: What does npx cap sync do?](#7-what-does-npx-cap-sync-do)
- [8: What is the difference between npx cap copy and npx cap sync?](#8-what-is-the-difference-between-npx-cap-copy-and-npx-cap-sync)
- [9: How do you open the native projects in their IDEs?](#9-how-do-you-open-the-native-projects-in-their-ides)
- [10: What does npx cap run do?](#10-what-does-npx-cap-run-do)
- [11: What is the Capacitor config file?](#11-what-is-the-capacitor-config-file)
- [12: What is the appId?](#12-what-is-the-appid)
- [13: What is the appName?](#13-what-is-the-appname)
- [14: How do you check if the app runs in a native shell?](#14-how-do-you-check-if-the-app-runs-in-a-native-shell)
- [15: How do you get the current platform name?](#15-how-do-you-get-the-current-platform-name)
- [16: What is a Capacitor plugin?](#16-what-is-a-capacitor-plugin)
- [17: Name some official Capacitor plugins.](#17-name-some-official-capacitor-plugins)
- [18: How do you install a plugin?](#18-how-do-you-install-a-plugin)
- [19: How do you call a plugin method?](#19-how-do-you-call-a-plugin-method)
- [20: What is the legacy Capacitor.Plugins object?](#20-what-is-the-legacy-capacitorplugins-object)
- [21: What does the Preferences plugin do?](#21-what-does-the-preferences-plugin-do)
- [22: Is Preferences a safe place to store passwords or tokens?](#22-is-preferences-a-safe-place-to-store-passwords-or-tokens)
- [23: What is the App plugin used for?](#23-what-is-the-app-plugin-used-for)
- [24: What package is the Capacitor CLI?](#24-what-package-is-the-capacitor-cli)
- [25: How do you create a new Capacitor app?](#25-how-do-you-create-a-new-capacitor-app)
- [26: How do you add the iOS and Android platforms to a project?](#26-how-do-you-add-the-ios-and-android-platforms-to-a-project)
- [27: Which platforms does Capacitor support?](#27-which-platforms-does-capacitor-support)
- [28: Why should a plugin have a web implementation?](#28-why-should-a-plugin-have-a-web-implementation)
- [29: Where are the iOS permission usage strings set?](#29-where-are-the-ios-permission-usage-strings-set)
- [30: Where are the Android permissions declared?](#30-where-are-the-android-permissions-declared)
- [31: How do you check and request a plugin permission?](#31-how-do-you-check-and-request-a-plugin-permission)
- [32: What is the Capacitor bridge?](#32-what-is-the-capacitor-bridge)
- [33: Are Capacitor plugin calls synchronous?](#33-are-capacitor-plugin-calls-synchronous)
- [34: How do you listen for events from a plugin?](#34-how-do-you-listen-for-events-from-a-plugin)
- [35: What does npx cap doctor do?](#35-what-does-npx-cap-doctor-do)
- [36: What is the server option in the config for?](#36-what-is-the-server-option-in-the-config-for)
- [37: How do you debug the web code running on a device?](#37-how-do-you-debug-the-web-code-running-on-a-device)
- [38: Can you use capacitor.config.json instead of a TypeScript file?](#38-can-you-use-capacitorconfigjson-instead-of-a-typescript-file)
- [39: Do all Capacitor packages need the same major version?](#39-do-all-capacitor-packages-need-the-same-major-version)
- [40: What does npx cap update do?](#40-what-does-npx-cap-update-do)
- [41: Can you run a Capacitor app without a build step?](#41-can-you-run-a-capacitor-app-without-a-build-step)
- [42: What is the Splash Screen plugin for?](#42-what-is-the-splash-screen-plugin-for)
- [43: What does Capacitor.convertFileSrc do?](#43-what-does-capacitorconvertfilesrc-do)
- [44: What is the Cordova compatibility layer?](#44-what-is-the-cordova-compatibility-layer)
- [45: What is CapacitorHttp?](#45-what-is-capacitorhttp)
- [46: What is hot reload in a Capacitor app?](#46-what-is-hot-reload-in-a-capacitor-app)
- [47: How do you get the device info?](#47-how-do-you-get-the-device-info)
- [48: What is the Haptics plugin?](#48-what-is-the-haptics-plugin)
- [49: What is the Share plugin used for?](#49-what-is-the-share-plugin-used-for)
- [50: Why should you commit the ios and android folders?](#50-why-should-you-commit-the-ios-and-android-folders)

### Moderate Questions (51-100)

- [51: How do you write a custom plugin?](#51-how-do-you-write-a-custom-plugin)
- [52: What does the TypeScript interface of a plugin look like?](#52-what-does-the-typescript-interface-of-a-plugin-look-like)
- [53: How do you register a plugin on the JavaScript side?](#53-how-do-you-register-a-plugin-on-the-javascript-side)
- [54: How do you write the web implementation of a plugin?](#54-how-do-you-write-the-web-implementation-of-a-plugin)
- [55: How do you write the Android side of a plugin in Kotlin?](#55-how-do-you-write-the-android-side-of-a-plugin-in-kotlin)
- [56: How do you write the iOS side of a plugin in Swift?](#56-how-do-you-write-the-ios-side-of-a-plugin-in-swift)
- [57: What is the difference between resolve and reject in PluginCall?](#57-what-is-the-difference-between-resolve-and-reject-in-plugincall)
- [58: How do you send events from native code to JavaScript?](#58-how-do-you-send-events-from-native-code-to-javascript)
- [59: What does CAPBridgedPlugin do in Swift?](#59-what-does-capbridgedplugin-do-in-swift)
- [60: How do plugins get registered in the native projects?](#60-how-do-plugins-get-registered-in-the-native-projects)
- [61: What is Swift Package Manager support in Capacitor 8?](#61-what-is-swift-package-manager-support-in-capacitor-8)
- [62: What changed for Android in Capacitor 8?](#62-what-changed-for-android-in-capacitor-8)
- [63: What is the iOS minimum version in Capacitor 8?](#63-what-is-the-ios-minimum-version-in-capacitor-8)
- [64: What is the plugin migration tool for?](#64-what-is-the-plugin-migration-tool-for)
- [65: What is the Capacitor assets tool?](#65-what-is-the-capacitor-assets-tool)
- [66: How do you change the app icon and splash screen without the tool?](#66-how-do-you-change-the-app-icon-and-splash-screen-without-the-tool)
- [67: How do you set up signing for a release build?](#67-how-do-you-set-up-signing-for-a-release-build)
- [68: Why do you use the Capacitor config for plugin settings?](#68-why-do-you-use-the-capacitor-config-for-plugin-settings)
- [69: What is server.allowNavigation for?](#69-what-is-serverallownavigation-for)
- [70: What are androidScheme and iosScheme?](#70-what-are-androidscheme-and-iosscheme)
- [71: How does the app handle deep links?](#71-how-does-the-app-handle-deep-links)
- [72: How do you handle the Android back button?](#72-how-do-you-handle-the-android-back-button)
- [73: How do you store files on the device?](#73-how-do-you-store-files-on-the-device)
- [74: What is the difference between Preferences and IndexedDB in a Capacitor app?](#74-what-is-the-difference-between-preferences-and-indexeddb-in-a-capacitor-app)
- [75: How do you get the current location?](#75-how-do-you-get-the-current-location)
- [76: How do you set up push notifications?](#76-how-do-you-set-up-push-notifications)
- [77: What does the Network plugin provide?](#77-what-does-the-network-plugin-provide)
- [78: How do you run code only on iOS or only on Android?](#78-how-do-you-run-code-only-on-ios-or-only-on-android)
- [79: What does Capacitor.isPluginAvailable do?](#79-what-does-capacitorispluginavailable-do)
- [80: What is the Keyboard plugin used for?](#80-what-is-the-keyboard-plugin-used-for)
- [81: What is the Status Bar plugin for?](#81-what-is-the-status-bar-plugin-for)
- [82: How do you open a web page in an in-app browser?](#82-how-do-you-open-a-web-page-in-an-in-app-browser)
- [83: What does the Camera plugin do when the user picks a photo?](#83-what-does-the-camera-plugin-do-when-the-user-picks-a-photo)
- [84: Why is Base64 slow for large files?](#84-why-is-base64-slow-for-large-files)
- [85: How do you test code that calls a Capacitor plugin?](#85-how-do-you-test-code-that-calls-a-capacitor-plugin)
- [86: How do you debug native logs?](#86-how-do-you-debug-native-logs)
- [87: What is the Capacitor Gradle setup for Android?](#87-what-is-the-capacitor-gradle-setup-for-android)
- [88: What is the Podfile in a Capacitor iOS project?](#88-what-is-the-podfile-in-a-capacitor-ios-project)
- [89: How do you update a Capacitor version in a project?](#89-how-do-you-update-a-capacitor-version-in-a-project)
- [90: What is a common cause of "plugin not found" errors?](#90-what-is-a-common-cause-of-plugin-not-found-errors)
- [91: How do you run the app on a device from the command line?](#91-how-do-you-run-the-app-on-a-device-from-the-command-line)
- [92: What does the Filesystem Directory enum contain?](#92-what-does-the-filesystem-directory-enum-contain)
- [93: How do you handle plugin errors in a clean way?](#93-how-do-you-handle-plugin-errors-in-a-clean-way)
- [94: What is the Capacitor loading order for a web view?](#94-what-is-the-capacitor-loading-order-for-a-web-view)
- [95: Can you call a plugin before the bridge is ready?](#95-can-you-call-a-plugin-before-the-bridge-is-ready)
- [96: How do you show a native alert dialog?](#96-how-do-you-show-a-native-alert-dialog)
- [97: What is the Haptics vibration pattern API?](#97-what-is-the-haptics-vibration-pattern-api)
- [98: How do you keep a Capacitor app from loading an outdated web bundle?](#98-how-do-you-keep-a-capacitor-app-from-loading-an-outdated-web-bundle)
- [99: Why might a web page not load in the Android emulator?](#99-why-might-a-web-page-not-load-in-the-android-emulator)
- [100: What is the Capacitor app lifecycle hook for pausing work?](#100-what-is-the-capacitor-app-lifecycle-hook-for-pausing-work)

### Advanced Questions (101-150)

- [101: How does the bridge move data between JavaScript and native code?](#101-how-does-the-bridge-move-data-between-javascript-and-native-code)
- [102: Which thread does a native plugin method run on?](#102-which-thread-does-a-native-plugin-method-run-on)
- [103: How does Capacitor find the plugins at runtime?](#103-how-does-capacitor-find-the-plugins-at-runtime)
- [104: What does the bridge expose to the web content?](#104-what-does-the-bridge-expose-to-the-web-content)
- [105: Why should you avoid server.url in production?](#105-why-should-you-avoid-serverurl-in-production)
- [106: How do you apply a Content Security Policy to a Capacitor app?](#106-how-do-you-apply-a-content-security-policy-to-a-capacitor-app)
- [107: How does Android treat plain HTTP traffic?](#107-how-does-android-treat-plain-http-traffic)
- [108: What does iOS App Transport Security require?](#108-what-does-ios-app-transport-security-require)
- [109: How do you run long background work in a Capacitor app?](#109-how-do-you-run-long-background-work-in-a-capacitor-app)
- [110: What is a foreground service type on Android 14 and later?](#110-what-is-a-foreground-service-type-on-android-14-and-later)
- [111: How do you reject a plugin call with an error code on Android?](#111-how-do-you-reject-a-plugin-call-with-an-error-code-on-android)
- [112: How do you keep a plugin call open for a later result?](#112-how-do-you-keep-a-plugin-call-open-for-a-later-result)
- [113: How do you test a native plugin?](#113-how-do-you-test-a-native-plugin)
- [114: How should a published plugin declare its Capacitor dependency?](#114-how-should-a-published-plugin-declare-its-capacitor-dependency)
- [115: What is capacitor-swift-pm for?](#115-what-is-capacitor-swift-pm-for)
- [116: How do you migrate a Cordova app to Capacitor?](#116-how-do-you-migrate-a-cordova-app-to-capacitor)
- [117: How do you handle two copies of the same plugin in one project?](#117-how-do-you-handle-two-copies-of-the-same-plugin-in-one-project)
- [118: How do you set up CI for iOS and Android builds?](#118-how-do-you-set-up-ci-for-ios-and-android-builds)
- [119: What happens in App Store Connect and Play Console after a build?](#119-what-happens-in-app-store-connect-and-play-console-after-a-build)
- [120: What does the Android minimum SDK of 24 mean for an app?](#120-what-does-the-android-minimum-sdk-of-24-mean-for-an-app)
- [121: What is edge-to-edge display in Android?](#121-what-is-edge-to-edge-display-in-android)
- [122: How do you measure the startup time of a Capacitor app?](#122-how-do-you-measure-the-startup-time-of-a-capacitor-app)
- [123: What are the trade-offs of Capacitor compared to React Native?](#123-what-are-the-trade-offs-of-capacitor-compared-to-react-native)
- [124: How do live updates work in general?](#124-how-do-live-updates-work-in-general)
- [125: What should you check before you push a live update?](#125-what-should-you-check-before-you-push-a-live-update)
- [126: Why might a live update break a Capacitor app?](#126-why-might-a-live-update-break-a-capacitor-app)
- [127: What is the Capawesome Live Update plugin?](#127-what-is-the-capawesome-live-update-plugin)
- [128: What is the status of the official live updates package?](#128-what-is-the-status-of-the-official-live-updates-package)
- [129: How do you roll out a web update to only part of your users?](#129-how-do-you-roll-out-a-web-update-to-only-part-of-your-users)
- [130: How do you verify a live update bundle?](#130-how-do-you-verify-a-live-update-bundle)
- [131: How do you design an offline-first Capacitor app?](#131-how-do-you-design-an-offline-first-capacitor-app)
- [132: What are the storage risks in a Capacitor app on iOS?](#132-what-are-the-storage-risks-in-a-capacitor-app-on-ios)
- [133: How do you handle a native task that takes a long time to return a value?](#133-how-do-you-handle-a-native-task-that-takes-a-long-time-to-return-a-value)
- [134: How do you design the error codes of a custom plugin?](#134-how-do-you-design-the-error-codes-of-a-custom-plugin)
- [135: How do you keep a plugin API backward compatible?](#135-how-do-you-keep-a-plugin-api-backward-compatible)
- [136: How do you release a breaking change in a plugin you publish?](#136-how-do-you-release-a-breaking-change-in-a-plugin-you-publish)
- [137: How do you run a Capacitor app in a monorepo?](#137-how-do-you-run-a-capacitor-app-in-a-monorepo)
- [138: How do you check the native app version from JavaScript?](#138-how-do-you-check-the-native-app-version-from-javascript)
- [139: How do you add an Android foreground service for a Capacitor feature?](#139-how-do-you-add-an-android-foreground-service-for-a-capacitor-feature)
- [140: What does the Java version change mean for a Capacitor 8 Android project?](#140-what-does-the-java-version-change-mean-for-a-capacitor-8-android-project)
- [141: Why do Capacitor 8 Gradle files need equals signs for properties?](#141-why-do-capacitor-8-gradle-files-need-equals-signs-for-properties)
- [142: How do you enable iOS universal links for a Capacitor app?](#142-how-do-you-enable-ios-universal-links-for-a-capacitor-app)
- [143: How do you enable Android App Links?](#143-how-do-you-enable-android-app-links)
- [144: What does iOS require for privacy manifests?](#144-what-does-ios-require-for-privacy-manifests)
- [145: What does the Google Play data safety form cover?](#145-what-does-the-google-play-data-safety-form-cover)
- [146: How do you debug a camera that works in the browser but fails on iOS?](#146-how-do-you-debug-a-camera-that-works-in-the-browser-but-fails-on-ios)
- [147: What is a good way to track a native crash and a web error together?](#147-what-is-a-good-way-to-track-a-native-crash-and-a-web-error-together)
- [148: When would you choose a native plugin over a web-only solution?](#148-when-would-you-choose-a-native-plugin-over-a-web-only-solution)
- [149: How do you handle upgrades of Capacitor in a team with many apps?](#149-how-do-you-handle-upgrades-of-capacitor-in-a-team-with-many-apps)
- [150: Scenario: a Capacitor app shows the wrong text after a live update, but the native build is fine. How do you find the cause?](#150-scenario-a-capacitor-app-shows-the-wrong-text-after-a-live-update-but-the-native-build-is-fine-how-do-you-find-the-cause)

---

# Easy Questions (1-50)

## 1: What is Capacitor?

Capacitor is an open source native runtime from Ionic. It wraps a web app (HTML, CSS and JavaScript) in a native iOS or Android shell, and it gives the web code access to device features through plugins. The same web build can also run in a normal browser or as a PWA.

## 2: How is Capacitor different from Cordova?

Cordova is the older tool that Capacitor was built to replace. Capacitor keeps the native iOS and Android projects as normal, editable projects that you open in Xcode and Android Studio. Its plugins are installed from npm and use the current native APIs. Many older Cordova plugins still work through a compatibility layer, but not all of them.

## 3: Do you need Ionic Framework to use Capacitor?

No. Capacitor works with any web app. You can use React, Vue, Angular, Svelte, or plain HTML and JavaScript. Ionic Framework is only a UI component library that runs on top of the same web app.

## 4: What does the web app run inside on a device?

The web code runs in the native web view of the platform. On iOS that is WKWebView. On Android it is the Android System WebView. Capacitor connects the web view to native code through a bridge.

## 5: What are the ios and android folders?

They are the native projects that Capacitor creates when you run `npx cap add ios` or `npx cap add android`. They hold the Xcode project, the Gradle project, native config, icons, signing settings and any native plugin code. You should commit them to version control.

## 6: What is webDir in the Capacitor config?

`webDir` is the folder that holds the built web assets, for example `dist`, `build` or `www`. Capacitor copies the files from this folder into the native projects. The value is set in the Capacitor config file.

## 7: What does npx cap sync do?

It copies the built web assets into the native projects and updates the native dependencies for the installed plugins. Run it after you build the web app, and again after you install or update a plugin.

## 8: What is the difference between npx cap copy and npx cap sync?

`npx cap copy` only copies the web assets into the native projects. `npx cap sync` does the copy and also updates the native plugin dependencies. Use `sync` after you change plugins.

## 9: How do you open the native projects in their IDEs?

Run `npx cap open ios` to open the iOS project in Xcode, and `npx cap open android` to open the Android project in Android Studio. You can also open the `ios` and `android` folders directly in those tools.

## 10: What does npx cap run do?

It builds the native app and runs it on a connected device or an emulator or simulator. It needs the native tools for that platform, such as Xcode for iOS or the Android SDK for Android.

## 11: What is the Capacitor config file?

It is a file, usually `capacitor.config.ts`, that holds the app settings Capacitor needs. The main settings are `appId`, `appName`, `webDir`, and optional blocks for `server` and `plugins`.

```ts
import type { CapacitorConfig } from "@capacitor/cli";

const config: CapacitorConfig = {
  appId: "com.example.notes",
  appName: "Notes",
  webDir: "dist",
};

export default config;
```

## 12: What is the appId?

The `appId` is a reverse domain identifier for the app, such as `com.example.notes`. Capacitor uses it as the bundle identifier on iOS and as the `applicationId` on Android. Once an app is in a store, you should not change it.

## 13: What is the appName?

The `appName` is the display name of the app. Capacitor writes it into the native projects when you add a platform or sync.

## 14: How do you check if the app runs in a native shell?

Use `Capacitor.isNativePlatform()` from `@capacitor/core`. It returns `true` on iOS and Android and `false` in a browser.

```ts
import { Capacitor } from "@capacitor/core";

if (Capacitor.isNativePlatform()) {
  console.log("Running inside the native app");
}
```

## 15: How do you get the current platform name?

Call `Capacitor.getPlatform()`. It returns `'web'`, `'ios'` or `'android'`.

## 16: What is a Capacitor plugin?

A plugin is a package that exposes a device feature to the web code. It has a JavaScript API for the web side and a native implementation in Swift for iOS and in Kotlin or Java for Android. Some plugins also have a web implementation for the browser.

## 17: Name some official Capacitor plugins.

Common official plugins include Camera, Filesystem, Preferences, Geolocation, Haptics, Share, Browser, App, Network, Device, Keyboard, Splash Screen and Push Notifications. Each one is a separate npm package under the `@capacitor` scope.

## 18: How do you install a plugin?

Install it from npm, then sync the native projects. The sync step adds the native code to the iOS and Android projects.

```bash
npm install @capacitor/camera
npx cap sync
```

## 19: How do you call a plugin method?

Import the plugin object and call its methods. The methods return promises, so use `await` or `.then()`.

```ts
import { Camera, CameraResultType, CameraSource } from "@capacitor/camera";

const photo = await Camera.getPhoto({
  quality: 90,
  resultType: CameraResultType.Uri,
  source: CameraSource.Prompt,
});

console.log(photo.webPath);
```

## 20: What is the legacy Capacitor.Plugins object?

Older code used `Capacitor.Plugins.Camera` to reach plugins through a global object. This is legacy. Import the plugin from its package instead, so that your code is typed and tree-shakable.

## 21: What does the Preferences plugin do?

`@capacitor/preferences` is a simple key-value store. It saves small strings, such as settings or a flag that says the onboarding is done. Use `Preferences.set()` and `Preferences.get()` to write and read values.

```ts
import { Preferences } from "@capacitor/preferences";

await Preferences.set({ key: "theme", value: "dark" });
const { value } = await Preferences.get({ key: "theme" });
```

## 22: Is Preferences a safe place to store passwords or tokens?

No. The values are not encrypted by the plugin. For secrets, use the iOS Keychain and the Android Keystore through a secure storage plugin or your own native plugin.

## 23: What is the App plugin used for?

`@capacitor/app` gives access to app-level events. Examples are app state changes (foreground and background), opening the app from a URL, and the Android hardware back button.

```ts
import { App } from "@capacitor/app";

App.addListener("appStateChange", ({ isActive }) => {
  console.log("App active:", isActive);
});
```

## 24: What package is the Capacitor CLI?

The CLI is the `@capacitor/cli` package. It is installed as a dev dependency and it provides the `npx cap` commands, such as `add`, `sync`, `copy`, `open`, `run` and `doctor`.

## 25: How do you create a new Capacitor app?

Run the official initializer with npm. It asks for the app name, the app ID and the web directory, then sets up the Capacitor config and the packages you need.

```bash
npm init @capacitor/app@latest
```

## 26: How do you add the iOS and Android platforms to a project?

Build the web app first, then run the add commands. Capacitor creates the native project folders from the current config.

```bash
npx cap add ios
npx cap add android
```

## 27: Which platforms does Capacitor support?

Capacitor supports iOS and Android as native targets. It also runs the same code as a web app or PWA in a browser. Electron support comes from the community and is not part of the core project.

## 28: Why should a plugin have a web implementation?

Without one, calling the plugin in a browser fails. A web implementation gives a fallback, such as using the File API or the Notifications API, so the same code can run in both places. If there is no fallback, the plugin should throw a clear "unimplemented" error.

## 29: Where are the iOS permission usage strings set?

They are set in the `Info.plist` file of the iOS project. Each key explains to the user why the app needs a permission. For the camera, the key is `NSCameraUsageDescription`. iOS will crash the app if a permission is used without its key.

## 30: Where are the Android permissions declared?

They are declared in `AndroidManifest.xml` with `<uses-permission>` entries. Some plugins add their own entries when you sync, and the app also needs a runtime request for dangerous permissions.

## 31: How do you check and request a plugin permission?

Many plugins expose `checkPermissions()` and `requestPermissions()`. Call the check first, then request the permission only if it is not granted yet.

```ts
import { Geolocation } from "@capacitor/geolocation";

const status = await Geolocation.checkPermissions();
if (status.location !== "granted") {
  await Geolocation.requestPermissions();
}
```

## 32: What is the Capacitor bridge?

The bridge is the channel between the web view and the native code. A plugin call from JavaScript is turned into a message, sent to the native side, run there, and the result is sent back. The data passes as JSON-like values, so you should keep the payloads small.

## 33: Are Capacitor plugin calls synchronous?

No. Plugin methods return promises because the native side runs on its own thread. Always handle errors with `try` and `catch`, or with a `.catch()` call.

## 34: How do you listen for events from a plugin?

Call `addListener()` on the plugin with an event name and a callback. It returns a handle that you can remove later with `remove()`.

```ts
import { Network } from "@capacitor/network";

const handle = await Network.addListener("networkStatusChange", (status) => {
  console.log("Connected:", status.connected);
});

// later
await handle.remove();
```

## 35: What does npx cap doctor do?

It checks your setup. It looks at the Capacitor config, the installed versions, and the native tools on your machine, then reports problems. Run it when a build fails for no clear reason.

## 36: What is the server option in the config for?

The `server` block changes where the web view loads its content. `server.url` points the app to a running dev server, which is useful for live reload during development. Remove it before you build for a store, or the app will load the remote URL.

## 37: How do you debug the web code running on a device?

On iOS, use Safari's Develop menu to inspect the web view on a connected device. On Android, open `chrome://inspect` in desktop Chrome and pick the app's web view. Both tools give you the console, the network panel and breakpoints.

## 38: Can you use capacitor.config.json instead of a TypeScript file?

Yes. Capacitor reads a JSON config as well as a TypeScript config. The TypeScript file is useful when you want types and comments, while the JSON file is simpler for small apps.

## 39: Do all Capacitor packages need the same major version?

Yes. The core, the CLI, the iOS and Android packages and the official plugins should use the same major version. A mismatch can cause build errors or missing native methods.

## 40: What does npx cap update do?

It updates the native platform files to match the installed Capacitor version. It refreshes the native dependencies and some project files. Run it after you upgrade the Capacitor packages.

## 41: Can you run a Capacitor app without a build step?

Not in a native build. Capacitor copies files from `webDir`, so the web code must be built first. You can point `server.url` to a dev server if you do not want to rebuild after each change.

## 42: What is the Splash Screen plugin for?

`@capacitor/splash-screen` controls the launch screen that shows while the web view loads. You can hide it when the app is ready, or set how long it shows in the config.

```ts
import { SplashScreen } from "@capacitor/splash-screen";

await SplashScreen.hide();
```

## 43: What does Capacitor.convertFileSrc do?

It turns a native file path into a URL that the web view can load, for example to show a photo stored on the device in an `img` tag. Use it when a plugin returns a local file path.

## 44: What is the Cordova compatibility layer?

Capacitor can run many Cordova plugins. The plugin code is loaded through the Capacitor bridge so that existing Cordova plugins still work. It is a migration path. You should still prefer native Capacitor plugins when they exist.

## 45: What is CapacitorHttp?

CapacitorHttp is a built-in option that sends HTTP requests from the native side. You turn it on in the config. When it is on, requests made with `fetch` or `XMLHttpRequest` are routed through native code, which helps with CORS problems.

```ts
const config: CapacitorConfig = {
  appId: "com.example.notes",
  appName: "Notes",
  webDir: "dist",
  plugins: {
    CapacitorHttp: { enabled: true },
  },
};
```

## 46: What is hot reload in a Capacitor app?

Hot reload means the web view reloads when you save a file. You get it by pointing `server.url` at the dev server, or by using the Ionic CLI live reload command, which sets this up for you. Both need the device and the computer on the same network.

## 47: How do you get the device info?

Use the Device plugin. `Device.getInfo()` returns the platform, the operating system version, and whether the app runs on a virtual device. The values are read from the native side.

```ts
import { Device } from "@capacitor/device";

const info = await Device.getInfo();
console.log(info.platform, info.osVersion);
```

## 48: What is the Haptics plugin?

`@capacitor/haptics` triggers vibration feedback, for example after a button press. It has simple methods such as `impact()` and `notification()`. Some devices do not support every style, so the call can do nothing on them.

## 49: What is the Share plugin used for?

`@capacitor/share` opens the native share sheet on the device. You pass the text, the URL or the title, and the user picks the app to share to. It works the same way on iOS and Android.

## 50: Why should you commit the ios and android folders?

They hold settings that cannot be made from the web code alone. Examples are signing settings, icons, permission strings, Gradle and CocoaPods or SPM files, and custom native plugin code. If you leave them out, a fresh clone cannot build the native app without extra steps.

# Moderate Questions (51-100)

## 51: How do you write a custom plugin?

Use the plugin scaffold from the CLI. Then you write three parts: a TypeScript interface with the methods, a web implementation that extends `WebPlugin`, and the native code for iOS and Android. Each native method receives a call object that you resolve or reject.

```bash
npm init @capacitor/plugin@latest
```

## 52: What does the TypeScript interface of a plugin look like?

It declares the method names, their options and their return types. The `registerPlugin` call uses this interface, so your app gets type checking and autocomplete.

```ts
export interface EchoPlugin {
  echo(options: { value: string }): Promise<{ value: string }>;
}
```

## 53: How do you register a plugin on the JavaScript side?

Call `registerPlugin` from `@capacitor/core`. Pass the name the native side uses, and a `web` loader that creates the web implementation. The returned object is what the app imports.

```ts
import { registerPlugin } from "@capacitor/core";
import type { EchoPlugin } from "./definitions";

export const Echo = registerPlugin<EchoPlugin>("Echo", {
  web: () => import("./web").then((m) => new m.EchoWeb()),
});
```

## 54: How do you write the web implementation of a plugin?

Create a class that extends `WebPlugin` and implements the interface. Use `this.unimplemented()` for methods that have no browser equivalent, so the caller gets a clear error.

```ts
import { WebPlugin } from "@capacitor/core";
import type { EchoPlugin } from "./definitions";

export class EchoWeb extends WebPlugin implements EchoPlugin {
  async echo(options: { value: string }): Promise<{ value: string }> {
    console.log("echo in browser", options);
    return options;
  }
}
```

## 55: How do you write the Android side of a plugin in Kotlin?

Annotate the class with `@CapacitorPlugin` and extend `Plugin`. Mark each method with `@PluginMethod` and read the arguments from the `PluginCall`.

```kotlin
@CapacitorPlugin(name = "Echo")
class EchoPlugin : Plugin() {
    @PluginMethod
    fun echo(call: PluginCall) {
        val value = call.getString("value")
        val ret = JSObject()
        ret.put("value", value)
        call.resolve(ret)
    }
}
```

## 56: How do you write the iOS side of a plugin in Swift?

Create a class that extends `CAPPlugin` and conforms to `CAPBridgedPlugin`. List the methods in `pluginMethods`, then write each method as an `@objc` function that takes a `CAPPluginCall`.

```swift
import Capacitor

@objc(EchoPlugin)
public class EchoPlugin: CAPPlugin, CAPBridgedPlugin {
    public let identifier = "EchoPlugin"
    public let jsName = "Echo"
    public let pluginMethods: [CAPPluginMethod] = [
        CAPPluginMethod(name: "echo", returnType: CAPPluginReturnPromise)
    ]

    @objc func echo(_ call: CAPPluginCall) {
        let value = call.getString("value") ?? ""
        call.resolve(["value": value])
    }
}
```

## 57: What is the difference between resolve and reject in PluginCall?

`resolve` finishes the call with a successful result, and the JavaScript promise resolves. `reject` ends the call with an error message, and the promise rejects. Call one of them exactly once per call.

## 58: How do you send events from native code to JavaScript?

Call `notifyListeners` with the event name and the data. The JavaScript side listens with `addListener` using the same name. This is how a native sensor or a push token reaches the web code.

## 59: What does CAPBridgedPlugin do in Swift?

It tells the bridge what the plugin is called in JavaScript and which methods it has. Capacitor reads `pluginMethods` to connect JavaScript calls to the Swift functions. Older plugins used an Objective-C macro for the same job, and that style is legacy.

## 60: How do plugins get registered in the native projects?

When you run `npx cap sync`, Capacitor finds the plugins in `node_modules` and writes a list that the native app loads at startup. Plugins in the app's own package are included the same way. Older projects registered local plugins by hand in `MainActivity`, which is no longer needed.

## 61: What is Swift Package Manager support in Capacitor 8?

Capacitor 8 uses Swift Package Manager as the default dependency manager for new iOS projects. Plugins that ship native iOS code need a `Package.swift` file to work with it. Older plugins that only have a CocoaPods podspec may not be found in a new project.

## 62: What changed for Android in Capacitor 8?

The compile and target SDK moved to 36 and the minimum SDK moved from 23 to 24. The Kotlin version defaults to 2.2. The `kotlinOptions` block is replaced by `compilerOptions`. Apps that build with older settings need these changes before they build again.

## 63: What is the iOS minimum version in Capacitor 8?

The iOS deployment target is 15.0 in the Capacitor 8 templates, up from 14.0. Your app's target and any custom pods or packages must support it, or the build fails.

## 64: What is the plugin migration tool for?

It is an npm package that updates a plugin project from Capacitor 7 to Capacitor 8. It changes the build files and the dependency versions for you. You still need to read the changelog for any manual steps.

```bash
npx @capacitor/plugin-migration-v7-to-v8@latest
```

## 65: What is the Capacitor assets tool?

`@capacitor/assets` generates app icons and splash screens for iOS and Android from a few source images. It writes them into the native projects, so you do not have to make each size by hand.

```bash
npx @capacitor/assets generate
```

## 66: How do you change the app icon and splash screen without the tool?

You replace the image files in the native projects directly. On iOS you update the asset catalog in Xcode. On Android you update the mipmap and drawable folders. The tool is simpler and avoids missed sizes.

## 67: How do you set up signing for a release build?

On iOS, you choose a team and a provisioning profile in Xcode, then archive the app. On Android, you create a keystore, add the signing settings to the Gradle build, and build a signed bundle. Keep the keystore safe, because the same key must sign every update.

## 68: Why do you use the Capacitor config for plugin settings?

The `plugins` block in the config sets default values for plugins, such as the splash screen timing or the push options. It keeps settings in one place and syncs them to the native projects. Some values are only read at startup.

```ts
const config: CapacitorConfig = {
  appId: "com.example.notes",
  appName: "Notes",
  webDir: "dist",
  plugins: {
    SplashScreen: { launchShowDuration: 0 },
  },
};
```

## 69: What is server.allowNavigation for?

It lists the external hosts the web view may open inside the app. Any other navigation to an outside host is opened in the system browser. This keeps the app from loading untrusted pages in its own view.

```ts
const config: CapacitorConfig = {
  appId: "com.example.notes",
  appName: "Notes",
  webDir: "dist",
  server: {
    allowNavigation: ["auth.example.com"],
  },
};
```

## 70: What are androidScheme and iosScheme?

They set the custom URL scheme that the app's own files are served from. The defaults are `https` on Android and `capacitor` on iOS. Changing them can affect cookies, local storage and CORS rules, so change them only with a reason.

## 71: How does the app handle deep links?

Listen to the `appUrlOpen` event from the App plugin. It fires when a universal link or a custom scheme opens the app, and the event gives you the URL. You then route the app to the matching screen.

```ts
import { App } from "@capacitor/app";

App.addListener("appUrlOpen", (event) => {
  console.log("Opened with", event.url);
});
```

## 72: How do you handle the Android back button?

Listen to the `backButton` event from the App plugin. If your app has its own history, go back in that history. If not, call `App.exitApp()` to close the app. Without a listener, the default behavior goes back in the web view.

```ts
import { App } from "@capacitor/app";

App.addListener("backButton", ({ canGoBack }) => {
  if (canGoBack) {
    window.history.back();
  } else {
    App.exitApp();
  }
});
```

## 73: How do you store files on the device?

Use the Filesystem plugin. Pick a `Directory` value, such as `Data`, `Documents` or `Cache`, and write or read the file with a relative path. The `Cache` directory can be cleared by the OS, so use it only for data you can rebuild.

```ts
import { Directory, Encoding, Filesystem } from "@capacitor/filesystem";

await Filesystem.writeFile({
  path: "notes/today.txt",
  data: "Hello",
  directory: Directory.Data,
  encoding: Encoding.UTF8,
  recursive: true,
});
```

## 74: What is the difference between Preferences and IndexedDB in a Capacitor app?

Preferences is a small key-value store that the native side manages, so it survives cache clears on most setups. IndexedDB lives inside the web view and holds larger, structured data. For settings and flags, use Preferences. For a big local database, use IndexedDB or a native SQLite plugin.

## 75: How do you get the current location?

Use the Geolocation plugin. Check the permission, request it if needed, then call `getCurrentPosition()`. The result has the latitude, longitude and accuracy.

```ts
import { Geolocation } from "@capacitor/geolocation";

const position = await Geolocation.getCurrentPosition();
console.log(position.coords.latitude, position.coords.longitude);
```

## 76: How do you set up push notifications?

Use the Push Notifications plugin. Request the permission, call `register()`, and listen for the `registration` event, which gives you a device token. Send that token to your server. Native setup also needs the push capability in Xcode and the Firebase config files on Android.

```ts
import { PushNotifications } from "@capacitor/push-notifications";

await PushNotifications.requestPermissions();
await PushNotifications.register();

PushNotifications.addListener("registration", (token) => {
  console.log("Push token:", token.value);
});
```

## 77: What does the Network plugin provide?

`@capacitor/network` reports whether the device is online and what the connection type is, such as wifi or cellular. You can read the current status with `getStatus()` and listen for changes with `addListener()`. It is useful for showing an offline message or pausing sync.

## 78: How do you run code only on iOS or only on Android?

Check `Capacitor.getPlatform()`, then run the matching branch. For one-off feature checks, `Capacitor.isPluginAvailable()` tells you if a plugin exists on the current platform. Keep platform checks in one place so the rest of the code stays simple.

```ts
import { Capacitor } from "@capacitor/core";

if (Capacitor.getPlatform() === "ios") {
  console.log("iOS only code");
}
```

## 79: What does Capacitor.isPluginAvailable do?

It returns `true` when a plugin with the given name is registered in the current runtime. You can call it before using a native-only plugin inside the browser. It checks the name, not whether the feature works on that device.

## 80: What is the Keyboard plugin used for?

`@capacitor/keyboard` reports when the on-screen keyboard shows and hides, and how tall it is. You can use the height to move a footer above the keyboard. On iOS you can also set the accessory bar and the scroll behavior in the config.

## 81: What is the Status Bar plugin for?

`@capacitor/status-bar` sets the style and the background color of the status bar, for example light text on a dark header. Set the style at startup and again when the theme changes. It has no effect in a browser.

## 82: How do you open a web page in an in-app browser?

Use the Browser plugin. Call `Browser.open()` with a URL. On iOS it uses the system in-app browser sheet, and on Android it uses a Custom Tab. The user can close it and return to your app.

```ts
import { Browser } from "@capacitor/browser";

await Browser.open({ url: "https://example.com/help" });
```

## 83: What does the Camera plugin do when the user picks a photo?

It opens the camera or the photo library based on the `source` option. With `CameraResultType.Uri`, the result gives a path you can show with `Capacitor.convertFileSrc()`. With `Base64`, you get the image as a string, which is bigger in memory and slower to send.

## 84: Why is Base64 slow for large files?

Base64 makes the data about a third bigger and the encoding takes time on the JavaScript side. It also crosses the bridge as one big string. For large files, use file paths or the Filesystem plugin and read the data only when needed.

## 85: How do you test code that calls a Capacitor plugin?

Mock the plugin module in your unit test runner, for example with Jest or Vitest. Test the logic around the call, such as what happens on a denied permission. Test the real native behavior on a device or simulator, because a browser mock cannot prove the native code works.

## 86: How do you debug native logs?

On iOS, use the Xcode console when you run the app from Xcode. On Android, use Logcat in Android Studio, and filter by your app ID or by the Capacitor tag. The web side logs appear in Safari or Chrome inspector.

## 87: What is the Capacitor Gradle setup for Android?

The Android project uses Gradle. The app module depends on Capacitor's Android library, and each Capacitor plugin adds its own Gradle module during sync. You change versions in the Gradle files, and the Capacitor setup reads the variables in `variables.gradle`.

## 88: What is the Podfile in a Capacitor iOS project?

The Podfile is the CocoaPods file that lists the iOS native dependencies. In Capacitor 8 new projects use Swift Package Manager instead, so a Podfile is not always present. Check which dependency manager your project uses before you add a native library.

## 89: How do you update a Capacitor version in a project?

Update all `@capacitor/*` packages to the same version with npm. Then run the upgrade tool or follow the official upgrade guide for that version. Build the web app, run `npx cap sync`, and test on both platforms.

## 90: What is a common cause of "plugin not found" errors?

The usual cause is that the web code was not synced after the plugin was installed. Run `npx cap sync` again. Other causes are a plugin that does not support the installed Capacitor version or a plugin that is missing from the native build.

## 91: How do you run the app on a device from the command line?

Use `npx cap run ios` or `npx cap run android`. Add the `--target` option to pick a specific device or simulator. You need the native tools and a signing setup for physical devices.

## 92: What does the Filesystem Directory enum contain?

It has values such as `Documents`, `Data`, `Cache`, `External` and `ExternalStorage`. Each value maps to a place on the device with its own rules for backup and clearing. Pick the one that fits how long the data should live.

## 93: How do you handle plugin errors in a clean way?

Wrap calls in `try` and `catch`. Check the error code and message from the plugin. Show the user a clear message, and log the details for your team. Do not hide errors, because a silent failure is harder to fix later.

## 94: What is the Capacitor loading order for a web view?

The native shell starts the web view and loads the built files from `webDir`, or the URL from `server.url`. The splash screen shows until your code calls `SplashScreen.hide()`. The bridge then becomes ready, and plugin calls can run.

## 95: Can you call a plugin before the bridge is ready?

Plugin calls are async, so they wait for the bridge in most cases. Still, do not run native calls in top level code that runs before the app starts. Put the startup logic in your app's main entry point, after the framework has mounted.

## 96: How do you show a native alert dialog?

Use the Dialog plugin, `@capacitor/dialog`, which shows native alert, confirm and prompt boxes. It returns a result for the button the user taps. Using native dialogs keeps the look close to the platform's own style.

## 97: What is the Haptics vibration pattern API?

The Haptics plugin has `impact()` with a style such as `Light`, `Medium` or `Heavy`, `notification()` with a type such as `Success`, and `vibrate()` with a duration. Use `impact()` for taps and `notification()` for results. Test the feel on a real device.

## 98: How do you keep a Capacitor app from loading an outdated web bundle?

Use cache busting in the build, such as hashed file names, and sync after every build. If you use live updates, check the version before you load a new bundle. A bundle that is older than the native app can break plugin calls.

## 99: Why might a web page not load in the Android emulator?

The emulator may not reach your dev server at `localhost`. Use the special host address for the emulator, which is `10.0.2.2` on the standard Android emulator, or use `adb reverse`. Also check that `server.cleartext` is set when you use plain HTTP.

## 100: What is the Capacitor app lifecycle hook for pausing work?

The App plugin's `pause` and `resume` events, or the `appStateChange` event, tell you when the app goes to the background or comes back. Save unsaved state on pause, and refresh data on resume. Do not rely on timers running while the app is in the background.

# Advanced Questions (101-150)

## 101: How does the bridge move data between JavaScript and native code?

Each plugin call is turned into a message with a method name and a JSON-like payload. The message crosses the bridge, native code runs, and the result comes back as another message. Every value is copied, so large payloads cost time and memory on both sides.

## 102: Which thread does a native plugin method run on?

Capacitor does not force a thread for your method. Work that does not touch the UI can run on a background queue. Any UI change, such as presenting a view controller or changing a view, must run on the main thread, so wrap it in `DispatchQueue.main.async` on iOS or `runOnUiThread` on Android.

## 103: How does Capacitor find the plugins at runtime?

During `npx cap sync` the CLI writes a list of the installed plugins for each native project. The native app reads that list at startup and creates each plugin object. If a plugin is missing from the list, the JavaScript call fails with a "not implemented" style error.

## 104: What does the bridge expose to the web content?

Only the plugins that are registered in the app are reachable from JavaScript. Any page loaded in the web view can try to call the bridge, so you should load only trusted content. Limit navigation with `server.allowNavigation` and keep `server.url` out of production builds.

## 105: Why should you avoid server.url in production?

It makes the app depend on a live server. The app cannot start offline, and the store review sees a shell that loads its real code from elsewhere. It also lets the remote site run code with bridge access, which is a larger attack surface than the bundled assets.

## 106: How do you apply a Content Security Policy to a Capacitor app?

Add a `Content-Security-Policy` meta tag to the built `index.html` or set it on the server that hosts the bundle for a web target. Allow the local origin, your API hosts and the scheme that Capacitor uses for local files. Test every plugin call after you add the policy, because a strict policy can block the bridge.

## 107: How does Android treat plain HTTP traffic?

From Android 9 (API 28) onward, cleartext HTTP is blocked by default for apps. You can allow it for development with `server.cleartext` in the config, which sets the network security settings. In production, use HTTPS everywhere and keep the cleartext setting off.

## 108: What does iOS App Transport Security require?

It requires HTTPS for network requests by default. You can add exceptions in `Info.plist`, but the App Store review can question broad exceptions such as allowing arbitrary loads. Prefer exceptions for specific domains with a reason you can explain.

## 109: How do you run long background work in a Capacitor app?

Capacitor does not run JavaScript for long in the background. On iOS, use the background task APIs and the background modes that match your feature, such as audio or location. On Android, use WorkManager or a foreground service with the correct service type. A background runner plugin can wrap these, but you still need to respect each platform's limits.

## 110: What is a foreground service type on Android 14 and later?

Android 14 requires a foreground service to declare a type, such as location or media playback, in the manifest. The app also needs the matching permission. Without the type, the service fails to start. Check the current platform rules for each type before you ship.

## 111: How do you reject a plugin call with an error code on Android?

Call `reject` with a message, a code and an optional exception. The JavaScript side gets the error with the same code, so it can react in a clear way.

```kotlin
@PluginMethod
fun scan(call: PluginCall) {
    call.reject("Scanner is busy", "BUSY", null)
}
```

## 112: How do you keep a plugin call open for a later result?

Call `call.setKeepAlive(true)` on the `PluginCall` or the Swift equivalent. The call stays open, so you can resolve it later, for example after the user finishes a native picker. Without this flag, the call is released after the first return. Always resolve or reject it, or the promise never ends.

## 113: How do you test a native plugin?

Test the Swift code with XCTest and the Kotlin code with JUnit, using a fake `PluginCall` or a small harness that records resolve and reject calls. Then run an instrumented test on a device or emulator for the real platform APIs. The web side is tested with a normal JavaScript test runner.

## 114: How should a published plugin declare its Capacitor dependency?

Put `@capacitor/core` in `peerDependencies` with a range such as `>=8.0.0`, so the app's own version is used. Keep the `@capacitor/cli`, `@capacitor/android` and `@capacitor/ios` packages in `devDependencies` at the matching major. This stops the plugin from pulling in a second copy of core.

## 115: What is capacitor-swift-pm for?

It is a helper package for plugins that ship native iOS code through Swift Package Manager. The plugin depends on it so that it can be built with the Capacitor iOS package. Capacitor 8 plugins that use SPM set the version of this helper to match the Capacitor major.

## 116: How do you migrate a Cordova app to Capacitor?

Create a Capacitor project and copy the built web assets into it. Move the settings from `config.xml` into `capacitor.config.ts` and the native platform files. Replace each Cordova plugin with a Capacitor plugin where one exists, and test each feature on both platforms. Keep the old app running until the new one matches it.

## 117: How do you handle two copies of the same plugin in one project?

Duplicate copies can cause two native classes with the same name, or two JavaScript objects that fight over events. Find them with `npm ls <package>`, then fix the versions so only one copy remains. Run `npx cap sync` and clean the native build afterward.

## 118: How do you set up CI for iOS and Android builds?

Run the web build, then `npx cap sync`, then the native build tools for each platform. Store signing material in the CI secrets store, not in the repo. Use a macOS runner for iOS builds and a Linux or macOS runner for Android. Fastlane is a common choice for the signing and upload steps.

## 119: What happens in App Store Connect and Play Console after a build?

App Store Connect processes the uploaded build, then you send it to TestFlight or review. Google Play Console takes the bundle into a testing track first, such as internal testing, and then a production track. Use the staged test tracks to catch problems before all users get the build.

## 120: What does the Android minimum SDK of 24 mean for an app?

Devices on Android 6 and earlier cannot install the app. That cuts off a small group of old devices, and it lets the app use newer APIs without checks. Check your analytics before you rely on it, because the cut can affect markets with older phones.

## 121: What is edge-to-edge display in Android?

Edge-to-edge means the app draws under the status bar and the navigation bar. Apps that target newer Android versions are moved to this mode by default. The web content must use safe area values, such as `env(safe-area-inset-top)` in CSS, so text is not hidden behind system bars.

## 122: How do you measure the startup time of a Capacitor app?

Measure from the native launch to the first usable screen. Use Xcode Instruments on iOS and the Android Studio profiler on Android. In the web code, keep the initial bundle small, lazy load routes, and hide the splash screen only after the first view is ready.

## 123: What are the trade-offs of Capacitor compared to React Native?

Capacitor reuses a web app and runs its UI in the native web view, so teams with web skills can ship quickly. React Native renders native UI components, which can feel more native and can handle heavy animation more easily. Choose based on the team's skills, the UI needs and the device features the app depends on.

## 124: How do live updates work in general?

The app downloads a new web bundle from a server, checks it, stores it on the device, and loads it on the next start or right away. The native binary does not change, so the update covers web code and assets only. If the new bundle fails to load, the app falls back to the last good bundle.

## 125: What should you check before you push a live update?

Check that the update works with the native binary that is installed on the devices. A new JavaScript call to a native method that is not in the store build will fail. Also check the signing, roll it out to a small group first, and keep a rollback path ready.

## 126: Why might a live update break a Capacitor app?

A web bundle can call a native method that the installed binary does not have. The JavaScript side then fails at runtime, often only on some devices. Pin each bundle to the native version it was built for, and block bundles that need a newer binary.

## 127: What is the Capawesome Live Update plugin?

It is a third-party Capacitor plugin for shipping web bundle updates outside the app stores. Its 8.x line targets Capacitor 8. It is not part of Capacitor core, so you should check its own docs for the current setup and its cloud or self-hosting options.

## 128: What is the status of the official live updates package?

Ionic published `@capacitor/live-updates`, but at the time of this check it was still on the 0.x line, and its changelog stopped at 0.4.0. Community reports say it does not work with the newest Capacitor major. Check its compatibility before you choose it, and plan for a third-party option if it is not supported.

## 129: How do you roll out a web update to only part of your users?

Give each device a channel or group, and let the update server return a bundle for that group. Start with a small percentage, watch crash and error rates, then raise the percentage. Keep the previous bundle available so you can roll back fast.

## 130: How do you verify a live update bundle?

Sign the bundle with a private key during the build. Ship the matching public key in the native app, then check the signature before the bundle is loaded. Also check a hash of the files and download only over HTTPS, so a changed or spoofed bundle is rejected.

## 131: How do you design an offline-first Capacitor app?

Store the data on the device first, then sync with the server when the network is back. Queue writes locally with a timestamp or an ID so they can be sent in order and not twice. Use the Network plugin to know when to sync, and show the user what is pending.

## 132: What are the storage risks in a Capacitor app on iOS?

Storage inside the web view, such as localStorage and IndexedDB, is subject to the browser rules of the system. Some data can be cleared under storage pressure or other policies. Keep critical data in Preferences or the Filesystem plugin, and treat web storage as a cache.

## 133: How do you handle a native task that takes a long time to return a value?

Keep the call open with `setKeepAlive` and resolve it when the task finishes. Alternatively, return right away and send the result with `notifyListeners` when it is ready. The second way is easier to test when the task can fail in several places.

## 134: How do you design the error codes of a custom plugin?

Pick a small set of stable codes, such as `PERMISSION_DENIED`, `NOT_AVAILABLE` and `BUSY`. Send the same codes on both platforms, and document them with the plugin's API. Changing a code later breaks every app that checks for it, so treat them as part of the public API.

## 135: How do you keep a plugin API backward compatible?

Add new options as optional fields, and do not remove or rename existing methods. Mark old methods as deprecated in the docs and keep them working for a while. Use a major version bump for changes that cannot be made compatible.

## 136: How do you release a breaking change in a plugin you publish?

Bump the major version and write a migration guide that lists each change, with before and after code. Update the peer dependency range to the new Capacitor major. Test the plugin with a sample app on each supported Capacitor version.

## 137: How do you run a Capacitor app in a monorepo?

Keep the shared web code in its own package, and give the app folder its own `capacitor.config.ts` with a `webDir` that points at the built output. Build the shared package first, then run the app build and `npx cap sync` from the app folder. Keep one version of each Capacitor package for the whole repo.

## 138: How do you check the native app version from JavaScript?

Call `App.getInfo()` from `@capacitor/app`. It returns the app name, ID, version and build number from the installed binary. Compare the native version with the bundle's expected version to decide if the bundle is safe to load.

```ts
import { App } from "@capacitor/app";

const info = await App.getInfo();
console.log(info.version, info.build);
```

## 139: How do you add an Android foreground service for a Capacitor feature?

Write a native service class and declare it in `AndroidManifest.xml` with the foreground service type. Request the permission the type needs at runtime. Start the service from the plugin method, and show the user a notification while it runs, as the platform requires.

## 140: What does the Java version change mean for a Capacitor 8 Android project?

Capacitor 8 recommends Java 21 and supports Java 17 and later. Using an older Java version can cause Gradle or Kotlin build errors. Set the Java version in the Android project and in your CI runner so they match.

## 141: Why do Capacitor 8 Gradle files need equals signs for properties?

Capacitor 8 requires Gradle property assignments to use the equals sign, such as `property = value`. Any older Gradle file that leaves out the `=` must be updated before it builds. The migration tool makes this change for you in most cases.

## 142: How do you enable iOS universal links for a Capacitor app?

Add the Associated Domains entitlement in Xcode with your domain, then host an `apple-app-site-association` file on that domain over HTTPS. Listen for `appUrlOpen` in the web code to route the link. Test the setup with a link that is opened from Notes or Mail, not from the app itself.

## 143: How do you enable Android App Links?

Add an intent filter with `autoVerify` for your HTTPS host in `AndroidManifest.xml`. Host an `assetlinks.json` file on that domain with the app's package name and signing certificate fingerprint. Handle the incoming URL with the `appUrlOpen` event in the web code.

## 144: What does iOS require for privacy manifests?

Apple requires a privacy manifest file, `PrivacyInfo.xcprivacy`, that lists the required-reason APIs and the data the app collects. Plugins that use those APIs should ship their own manifest, and the app must include the combined result. Missing entries can delay an App Store review.

## 145: What does the Google Play data safety form cover?

It asks what data the app collects, shares and why, and whether it is encrypted in transit. The answers must match what the app and its plugins actually do. Capacitor does not fill it in for you, so review each plugin's data use before you submit.

## 146: How do you debug a camera that works in the browser but fails on iOS?

Check that the `NSCameraUsageDescription` key exists in the iOS `Info.plist`, that the plugin is installed, and that `npx cap sync` has run after the install. Then read the Xcode console for the native error and test on a real device, because the simulator camera behaves differently. Finally, confirm that the permission is requested before the call.

## 147: What is a good way to track a native crash and a web error together?

Use a crash reporting SDK that has both a native and a JavaScript side, so one dashboard shows both. Attach the app version, the bundle version and the platform to each report. This makes it easier to tell whether a crash came from the web code, a plugin or the native shell.

## 148: When would you choose a native plugin over a web-only solution?

Choose a native plugin when the browser API is missing, limited or unreliable on iOS or Android. Examples are background work, secure storage, file system access beyond the browser sandbox and native UI. Keep the web solution when it works well enough, since native code adds build and review work.

## 149: How do you handle upgrades of Capacitor in a team with many apps?

Pin the Capacitor version in each app and upgrade them in one planned batch. Run the migration tool, check the changelog, and test each app on both platforms. Keep a short internal checklist, so each app gets the same steps and nothing is missed.

## 150: Scenario: a Capacitor app shows the wrong text after a live update, but the native build is fine. How do you find the cause?

Check which bundle version the device runs, since the update may not have applied or may have been rolled back. Compare the web build from that version with the code you expect, including the hashed file names. Confirm that the update server sent the right channel, and look at the web inspector logs on the device. Roll back the bundle if the cause is not clear, then fix the build and publish again.
