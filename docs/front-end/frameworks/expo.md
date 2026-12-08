# Expo (React Native) Interview Questions and Answers

_Last updated: December 8, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Expo SDK 58, the latest stable release (October 15, 2026), which uses React Native 0.88. Where a feature changed in recent SDKs, the answer says which SDK made the change.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Expo?](#1-what-is-expo)
- [2: How is Expo different from using the React Native CLI on its own?](#2-how-is-expo-different-from-using-the-react-native-cli-on-its-own)
- [3: What is Expo Go?](#3-what-is-expo-go)
- [4: What are the limits of Expo Go?](#4-what-are-the-limits-of-expo-go)
- [5: What is a development build?](#5-what-is-a-development-build)
- [6: How do you create a new Expo project?](#6-how-do-you-create-a-new-expo-project)
- [7: What does npx expo start do?](#7-what-does-npx-expo-start-do)
- [8: What is Metro?](#8-what-is-metro)
- [9: What is Fast Refresh?](#9-what-is-fast-refresh)
- [10: What is app.json used for?](#10-what-is-appjson-used-for)
- [11: What is the difference between app.json and app.config.js?](#11-what-is-the-difference-between-appjson-and-appconfigjs)
- [12: What is the scheme property in Expo?](#12-what-is-the-scheme-property-in-expo)
- [13: What is Expo Router?](#13-what-is-expo-router)
- [14: How does file-based routing work in Expo Router?](#14-how-does-file-based-routing-work-in-expo-router)
- [15: What is the _layout.tsx file for?](#15-what-is-the-_layouttsx-file-for)
- [16: How do dynamic routes work in Expo Router?](#16-how-do-dynamic-routes-work-in-expo-router)
- [17: How do you navigate between screens in Expo Router?](#17-how-do-you-navigate-between-screens-in-expo-router)
- [18: What is a route group in Expo Router?](#18-what-is-a-route-group-in-expo-router)
- [19: What does +not-found.tsx do?](#19-what-does-not-foundtsx-do)
- [20: What is the Stack component?](#20-what-is-the-stack-component)
- [21: What is the Tabs component?](#21-what-is-the-tabs-component)
- [22: What does the Redirect component do?](#22-what-does-the-redirect-component-do)
- [23: What is the difference between useLocalSearchParams and useGlobalSearchParams?](#23-what-is-the-difference-between-uselocalsearchparams-and-useglobalsearchparams)
- [24: What is expo-image?](#24-what-is-expo-image)
- [25: How do you add a package to an Expo project?](#25-how-do-you-add-a-package-to-an-expo-project)
- [26: What is an Expo SDK version?](#26-what-is-an-expo-sdk-version)
- [27: What is Expo SDK 58 based on?](#27-what-is-expo-sdk-58-based-on)
- [28: How do you know which Expo SDK your project uses?](#28-how-do-you-know-which-expo-sdk-your-project-uses)
- [29: What is expo-status-bar used for?](#29-what-is-expo-status-bar-used-for)
- [30: What is expo-constants used for?](#30-what-is-expo-constants-used-for)
- [31: What are EXPO_PUBLIC_ environment variables?](#31-what-are-expo_public_-environment-variables)
- [32: What is expo-linking?](#32-what-is-expo-linking)
- [33: How do you set the app icon and splash screen in Expo?](#33-how-do-you-set-the-app-icon-and-splash-screen-in-expo)
- [34: What is expo-font used for?](#34-what-is-expo-font-used-for)
- [35: What is the Expo CLI?](#35-what-is-the-expo-cli)
- [36: What does npx expo run:ios do?](#36-what-does-npx-expo-runios-do)
- [37: What is Continuous Native Generation?](#37-what-is-continuous-native-generation)
- [38: What does npx expo prebuild do?](#38-what-does-npx-expo-prebuild-do)
- [39: What is the bundle identifier and the Android package name?](#39-what-is-the-bundle-identifier-and-the-android-package-name)
- [40: What does npx expo-doctor do?](#40-what-does-npx-expo-doctor-do)
- [41: What is the difference between a simulator and a device when testing with Expo?](#41-what-is-the-difference-between-a-simulator-and-a-device-when-testing-with-expo)
- [42: What is EAS?](#42-what-is-eas)
- [43: How do you install the EAS CLI?](#43-how-do-you-install-the-eas-cli)
- [44: What is the difference between eas build and eas submit?](#44-what-is-the-difference-between-eas-build-and-eas-submit)
- [45: What is eas.json?](#45-what-is-easjson)
- [46: What is the difference between iOS and Android configuration in Expo?](#46-what-is-the-difference-between-ios-and-android-configuration-in-expo)
- [47: What is expo-secure-store used for?](#47-what-is-expo-secure-store-used-for)
- [48: Why should you not store large data in expo-secure-store?](#48-why-should-you-not-store-large-data-in-expo-secure-store)
- [49: What is the typical folder layout of an Expo Router project?](#49-what-is-the-typical-folder-layout-of-an-expo-router-project)
- [50: What does the expo install command check that npm install does not?](#50-what-does-the-expo-install-command-check-that-npm-install-does-not)

### Moderate Questions (51-100)

- [51: How do you build a Stack navigator with a header title and a custom back button?](#51-how-do-you-build-a-stack-navigator-with-a-header-title-and-a-custom-back-button)
- [52: How do you protect part of the app behind a login with Expo Router?](#52-how-do-you-protect-part-of-the-app-behind-a-login-with-expo-router)
- [53: What are typed routes in Expo Router and how do you turn them on?](#53-what-are-typed-routes-in-expo-router-and-how-do-you-turn-them-on)
- [54: How do you read a search param in Expo Router and pass one from a link?](#54-how-do-you-read-a-search-param-in-expo-router-and-pass-one-from-a-link)
- [55: What are the main ways to share data between screens in Expo Router?](#55-what-are-the-main-ways-to-share-data-between-screens-in-expo-router)
- [56: How do you use the Expo Router API routes?](#56-how-do-you-use-the-expo-router-api-routes)
- [57: Are Expo Router API routes a replacement for a full backend?](#57-are-expo-router-api-routes-a-replacement-for-a-full-backend)
- [58: How do you fetch data from a server in an Expo app?](#58-how-do-you-fetch-data-from-a-server-in-an-expo-app)
- [59: What is expo-sqlite and how do you use it with a provider?](#59-what-is-expo-sqlite-and-how-do-you-use-it-with-a-provider)
- [60: How do you query data with expo-sqlite?](#60-how-do-you-query-data-with-expo-sqlite)
- [61: How do you run several database writes as one unit in expo-sqlite?](#61-how-do-you-run-several-database-writes-as-one-unit-in-expo-sqlite)
- [62: When would you pick expo-sqlite over AsyncStorage?](#62-when-would-you-pick-expo-sqlite-over-asyncstorage)
- [63: How do you send a local notification with expo-notifications?](#63-how-do-you-send-a-local-notification-with-expo-notifications)
- [64: How do you get an Expo push token?](#64-how-do-you-get-an-expo-push-token)
- [65: Why do push notifications not work in Expo Go on Android?](#65-why-do-push-notifications-not-work-in-expo-go-on-android)
- [66: What does setNotificationHandler do?](#66-what-does-setnotificationhandler-do)
- [67: How do you handle a tap on a notification?](#67-how-do-you-handle-a-tap-on-a-notification)
- [68: What is the difference between addNotificationReceivedListener and addNotificationResponseReceivedListener?](#68-what-is-the-difference-between-addnotificationreceivedlistener-and-addnotificationresponsereceivedlistener)
- [69: What is expo-camera used for, and how do you request its permission?](#69-what-is-expo-camera-used-for-and-how-do-you-request-its-permission)
- [70: How do you add a permission message on iOS for the camera?](#70-how-do-you-add-a-permission-message-on-ios-for-the-camera)
- [71: How do you get the device location with expo-location?](#71-how-do-you-get-the-device-location-with-expo-location)
- [72: What is the difference between foreground and background location permission?](#72-what-is-the-difference-between-foreground-and-background-location-permission)
- [73: How do you show an image from a remote URL with a placeholder in expo-image?](#73-how-do-you-show-an-image-from-a-remote-url-with-a-placeholder-in-expo-image)
- [74: What does cachePolicy do in expo-image?](#74-what-does-cachepolicy-do-in-expo-image)
- [75: How do you use expo-file-system to read or write a file?](#75-how-do-you-use-expo-file-system-to-read-or-write-a-file)
- [76: How do build profiles work in eas.json?](#76-how-do-build-profiles-work-in-easjson)
- [77: What is the difference between distribution internal and store?](#77-what-is-the-difference-between-distribution-internal-and-store)
- [78: What is EAS Update and what can it ship?](#78-what-is-eas-update-and-what-can-it-ship)
- [79: What is an update channel and a branch in EAS Update?](#79-what-is-an-update-channel-and-a-branch-in-eas-update)
- [80: How do you publish an update with EAS Update?](#80-how-do-you-publish-an-update-with-eas-update)
- [81: What is runtimeVersion in Expo Updates and why does it matter?](#81-what-is-runtimeversion-in-expo-updates-and-why-does-it-matter)
- [82: What runtime version policies does Expo support?](#82-what-runtime-version-policies-does-expo-support)
- [83: How do you check for and apply an update inside the app?](#83-how-do-you-check-for-and-apply-an-update-inside-the-app)
- [84: What is a config plugin?](#84-what-is-a-config-plugin)
- [85: How do you add a custom config plugin to an Expo project?](#85-how-do-you-add-a-custom-config-plugin-to-an-expo-project)
- [86: What does a clean prebuild change, and when should you run it?](#86-what-does-a-clean-prebuild-change-and-when-should-you-run-it)
- [87: Why do native changes in the ios or android folder get lost?](#87-why-do-native-changes-in-the-ios-or-android-folder-get-lost)
- [88: How do you set environment-specific values for different builds?](#88-how-do-you-set-environment-specific-values-for-different-builds)
- [89: How do you keep secrets out of an Expo app?](#89-how-do-you-keep-secrets-out-of-an-expo-app)
- [90: What is expo-av and what should you use now?](#90-what-is-expo-av-and-what-should-you-use-now)
- [91: How do you run unit tests in an Expo project?](#91-how-do-you-run-unit-tests-in-an-expo-project)
- [92: How do you test an Expo Router screen?](#92-how-do-you-test-an-expo-router-screen)
- [93: How do you lint an Expo project?](#93-how-do-you-lint-an-expo-project)
- [94: What does expo-doctor check that a build error would not show early?](#94-what-does-expo-doctor-check-that-a-build-error-would-not-show-early)
- [95: How do you use different Metro config in an Expo project?](#95-how-do-you-use-different-metro-config-in-an-expo-project)
- [96: How do you use Expo in a monorepo?](#96-how-do-you-use-expo-in-a-monorepo)
- [97: How do you handle deep links in an Expo Router app?](#97-how-do-you-handle-deep-links-in-an-expo-router-app)
- [98: What is the difference between a custom scheme and a universal link?](#98-what-is-the-difference-between-a-custom-scheme-and-a-universal-link)
- [99: How do you set up OAuth login with Expo?](#99-how-do-you-set-up-oauth-login-with-expo)
- [100: What is the main trade-off between EAS Update and a new store build?](#100-what-is-the-main-trade-off-between-eas-update-and-a-new-store-build)

### Advanced Questions (101-150)

- [101: What is the New Architecture in Expo apps?](#101-what-is-the-new-architecture-in-expo-apps)
- [102: What is Fabric and what does it change for Expo developers?](#102-what-is-fabric-and-what-does-it-change-for-expo-developers)
- [103: What are TurboModules and how do they differ from the old native modules?](#103-what-are-turbomodules-and-how-do-they-differ-from-the-old-native-modules)
- [104: What is Hermes V1 and why does it matter for Expo?](#104-what-is-hermes-v1-and-why-does-it-matter-for-expo)
- [105: How does the React Compiler work and how do you enable it in Expo?](#105-how-does-the-react-compiler-work-and-how-do-you-enable-it-in-expo)
- [106: What are the main trade-offs of the React Compiler in a React Native app?](#106-what-are-the-main-trade-offs-of-the-react-compiler-in-a-react-native-app)
- [107: What is the difference between Expo Go, a development build and a production build in terms of the JavaScript engine and native code?](#107-what-is-the-difference-between-expo-go-a-development-build-and-a-production-build-in-terms-of-the-javascript-engine-and-native-code)
- [108: How does Expo Updates store and load the JavaScript bundle?](#108-how-does-expo-updates-store-and-load-the-javascript-bundle)
- [109: How do you roll back a bad EAS Update?](#109-how-do-you-roll-back-a-bad-eas-update)
- [110: How do you move a build from one update channel to another?](#110-how-do-you-move-a-build-from-one-update-channel-to-another)
- [111: What is a fingerprint in the runtime version policy?](#111-what-is-a-fingerprint-in-the-runtime-version-policy)
- [112: How do you measure app startup time in an Expo app?](#112-how-do-you-measure-app-startup-time-in-an-expo-app)
- [113: How do you find out why a list is slow in React Native?](#113-how-do-you-find-out-why-a-list-is-slow-in-react-native)
- [114: How does expo-image cache images, and when does memory caching cause problems?](#114-how-does-expo-image-cache-images-and-when-does-memory-caching-cause-problems)
- [115: What is the cost of a development build compared to a release build?](#115-what-is-the-cost-of-a-development-build-compared-to-a-release-build)
- [116: How does Expo handle the Hermes bytecode diff for updates?](#116-how-does-expo-handle-the-hermes-bytecode-diff-for-updates)
- [117: How do you reduce the app size in an Expo project?](#117-how-do-you-reduce-the-app-size-in-an-expo-project)
- [118: What does the Expo CLI export command produce?](#118-what-does-the-expo-cli-export-command-produce)
- [119: How does Expo Router's server output differ from a static web export?](#119-how-does-expo-routers-server-output-differ-from-a-static-web-export)
- [120: What are data loaders in Expo Router?](#120-what-are-data-loaders-in-expo-router)
- [121: What is middleware in Expo Router and when would you use it?](#121-what-is-middleware-in-expo-router-and-when-would-you-use-it)
- [122: What are DOM components in Expo?](#122-what-are-dom-components-in-expo)
- [123: What are the limits of props passed to a DOM component?](#123-what-are-the-limits-of-props-passed-to-a-dom-component)
- [124: How do you configure the WebView for a DOM component?](#124-how-do-you-configure-the-webview-for-a-dom-component)
- [125: How do you write a native module with the Expo Modules API?](#125-how-do-you-write-a-native-module-with-the-expo-modules-api)
- [126: How does the iOS scene-based life cycle affect an Expo app?](#126-how-does-the-ios-scene-based-life-cycle-affect-an-expo-app)
- [127: What changed with the Strict TypeScript API in React Native 0.87 and 0.88?](#127-what-changed-with-the-strict-typescript-api-in-react-native-087-and-088)
- [128: How do you upgrade an Expo app to a new SDK safely?](#128-how-do-you-upgrade-an-expo-app-to-a-new-sdk-safely)
- [129: What happens to native code if a package with a config plugin is removed?](#129-what-happens-to-native-code-if-a-package-with-a-config-plugin-is-removed)
- [130: What is the risk of having both app.json and app.config.js with the same keys?](#130-what-is-the-risk-of-having-both-appjson-and-appconfigjs-with-the-same-keys)
- [131: How does Expo Observe help with production issues?](#131-how-does-expo-observe-help-with-production-issues)
- [132: How do you handle an error boundary in an Expo Router app?](#132-how-do-you-handle-an-error-boundary-in-an-expo-router-app)
- [133: How do you reduce the risk of a broken update reaching all users?](#133-how-do-you-reduce-the-risk-of-a-broken-update-reaching-all-users)
- [134: What are the security risks of storing auth tokens in AsyncStorage?](#134-what-are-the-security-risks-of-storing-auth-tokens-in-asyncstorage)
- [135: How do you handle a deep link that carries a token safely?](#135-how-do-you-handle-a-deep-link-that-carries-a-token-safely)
- [136: What is the difference between a monorepo with Expo and a single app package?](#136-what-is-the-difference-between-a-monorepo-with-expo-and-a-single-app-package)
- [137: How does Metro resolve packages in a monorepo?](#137-how-does-metro-resolve-packages-in-a-monorepo)
- [138: How do you pick between Expo Modules and a community native module?](#138-how-do-you-pick-between-expo-modules-and-a-community-native-module)
- [139: How do you test native code in an Expo app?](#139-how-do-you-test-native-code-in-an-expo-app)
- [140: How does CI for Expo apps usually work with EAS?](#140-how-does-ci-for-expo-apps-usually-work-with-eas)
- [141: How do you handle credentials for iOS and Android builds with EAS?](#141-how-do-you-handle-credentials-for-ios-and-android-builds-with-eas)
- [142: What is the risk of losing the Android keystore?](#142-what-is-the-risk-of-losing-the-android-keystore)
- [143: How do you make a build number go up automatically in EAS?](#143-how-do-you-make-a-build-number-go-up-automatically-in-eas)
- [144: How do you debug a crash that happens only in a release build?](#144-how-do-you-debug-a-crash-that-happens-only-in-a-release-build)
- [145: What is the trade-off of enabling the React Compiler in a large app?](#145-what-is-the-trade-off-of-enabling-the-react-compiler-in-a-large-app)
- [146: How do you decide between Expo Router and React Navigation directly?](#146-how-do-you-decide-between-expo-router-and-react-navigation-directly)
- [147: How do you keep an Expo app's startup fast as it grows?](#147-how-do-you-keep-an-expo-apps-startup-fast-as-it-grows)
- [148: How do you handle offline data in an Expo app?](#148-how-do-you-handle-offline-data-in-an-expo-app)
- [149: What are the main things to check before submitting an Expo app to the stores?](#149-what-are-the-main-things-to-check-before-submitting-an-expo-app-to-the-stores)
- [150: How would you design a release process for an Expo app with frequent fixes?](#150-how-would-you-design-a-release-process-for-an-expo-app-with-frequent-fixes)

---

# Easy Questions (1-50)

## 1: What is Expo?

Expo is a framework and set of tools built on top of React Native. It gives you a project setup, a development server, a set of ready-made native libraries (camera, location, notifications and more), a router, and cloud services for building and shipping apps. You still write React Native components, but Expo takes care of most of the native setup.

## 2: How is Expo different from using the React Native CLI on its own?

With the bare React Native CLI, you manage the `ios` and `android` folders, Xcode and Android Studio setup, and every native library yourself. Expo starts you with a managed project and a CLI (`npx expo`) that handles most of that work. You can still generate the native folders when you need them, so you are not locked into a fixed setup.

## 3: What is Expo Go?

Expo Go is a free app from the App Store and Google Play. It loads your JavaScript from the Expo dev server, so you can open a project on a real device by scanning a QR code. It is the fastest way to try an idea, but it only includes the native code that ships inside the Expo Go app itself.

## 4: What are the limits of Expo Go?

Expo Go can only run the native modules that are already built into it. If you add a library with its own native code that is not in Expo Go, the app will not work there. Some things like push notification behavior, custom fonts through config plugins, and your own bundle identifier also need a real build. For those, you use a development build.

## 5: What is a development build?

A development build is your own version of the app, built with `expo-dev-client` and the native libraries your project uses. You install it once on a device or simulator, then load your JavaScript into it from the dev server, the same way you do with Expo Go. It behaves like Expo Go, but it can include any native module you need.

```bash
npx expo install expo-dev-client
eas build --profile development --platform ios
```

## 6: How do you create a new Expo project?

You run `create-expo-app` with a name. The template prompt lets you pick a starting template, and the default template uses Expo Router.

```bash
npx create-expo-app@latest my-app
cd my-app
npx expo start
```

## 7: What does npx expo start do?

It starts the Metro development server and shows a QR code and a menu in the terminal. From there you can open the app in Expo Go, a development build, an iOS simulator or an Android emulator. Pressing keys in the terminal lets you reload, open the dev menu, or switch platforms.

## 8: What is Metro?

Metro is the JavaScript bundler that React Native uses. It reads your source files, resolves imports, transforms the code and serves the bundle to the app. Expo runs Metro for you, and you can change its behavior in a `metro.config.js` file if you need to, for example to add asset types or support monorepo packages.

## 9: What is Fast Refresh?

Fast Refresh updates the running app when you save a file, and it keeps the component state when it can. If you edit a component's markup or styles, you see the change at once without losing what you typed into a form. It works in Expo Go and in development builds, but it does not replace a full reload after you change native code or config.

## 10: What is app.json used for?

`app.json` holds the configuration for your app. Everything goes under an `expo` key: the app name, slug, version, icon, splash screen, orientation, URL scheme, iOS bundle identifier, Android package name and plugins. The Expo CLI reads this file when it starts or builds the app.

```json
{
  "expo": {
    "name": "My App",
    "slug": "my-app",
    "version": "1.0.0",
    "scheme": "myapp",
    "ios": { "bundleIdentifier": "com.example.myapp" },
    "android": { "package": "com.example.myapp" }
  }
}
```

## 11: What is the difference between app.json and app.config.js?

Both files describe the same config. `app.json` is static JSON, while `app.config.js` (or `app.config.ts`) is code that exports a function or object, so it can read environment variables and compute values. If you use `app.config.js`, it takes priority over `app.json`, so the two should not both define the same settings.

```js
// app.config.js
export default ({ config }) => ({
  ...config,
  name: process.env.APP_ENV === "production" ? "My App" : "My App (Dev)",
});
```

## 12: What is the scheme property in Expo?

The `scheme` property sets the custom URL scheme for your app, such as `myapp://`. Expo uses it for deep links and for the OAuth redirect flow in some libraries. Because it is read when the native app is built, changing it needs a new development or store build. Expo Go uses its own scheme, so your custom scheme does not work there.

## 13: What is Expo Router?

Expo Router is the file-based router for Expo apps. Each file in the `app` folder becomes a route, so `app/index.tsx` is the home screen and `app/settings.tsx` is the `/settings` route. It is built on React Navigation, and it also supports web URLs, deep links and typed routes.

## 14: How does file-based routing work in Expo Router?

The folder structure inside `app` decides the URL paths. A file `app/profile/index.tsx` maps to `/profile`, and `app/profile/edit.tsx` maps to `/profile/edit`. You do not write a route table yourself. Expo Router builds the navigation tree from the files when the app starts.

## 15: What is the _layout.tsx file for?

A `_layout.tsx` file defines the navigator for the routes in its folder. You use `Stack`, `Tabs` or `Drawer` inside it to decide how the screens are shown. A root layout at `app/_layout.tsx` wraps every route in the app, so it is the place for providers and global setup.

```tsx
// app/_layout.tsx
import { Stack } from "expo-router";

export default function RootLayout() {
  return <Stack />;
}
```

## 16: How do dynamic routes work in Expo Router?

A file name in square brackets becomes a dynamic segment. For example, `app/users/[id].tsx` matches `/users/42` and `/users/abc`, and the value is available as a param. You read it with `useLocalSearchParams`.

```tsx
// app/users/[id].tsx
import { Text } from "react-native";
import { useLocalSearchParams } from "expo-router";

export default function UserScreen() {
  const { id } = useLocalSearchParams<{ id: string }>();
  return <Text>User {id}</Text>;
}
```

## 17: How do you navigate between screens in Expo Router?

The simplest way is the `Link` component, which renders a pressable element that goes to an href. For code-driven navigation, you call `router.push`, `router.replace` or `router.back` from the `router` object. `push` adds a screen to the stack, and `replace` swaps the current screen.

```tsx
import { Link, router } from 'expo-router';

<Link href="/users/42">Open user 42</Link>
<Button onPress={() => router.push('/settings')} title="Settings" />
```

## 18: What is a route group in Expo Router?

A folder name wrapped in parentheses, such as `(tabs)` or `(auth)`, groups routes without adding a segment to the URL. `app/(tabs)/home.tsx` is still `/home`. Groups are useful for giving a set of screens their own layout, like a tab bar for the main screens and a plain stack for the login flow.

## 19: What does +not-found.tsx do?

The `+not-found.tsx` file is the fallback screen Expo Router shows when no route matches the URL. You can place it in the root `app` folder or inside a group to show a different fallback for part of the app. It is the same idea as a 404 page on a website.

## 20: What is the Stack component?

`Stack` is a navigator that shows screens on top of each other, with a header and a back gesture on iOS. It is the default navigator for most Expo Router apps. You can set titles and header options per screen with `Stack.Screen`.

```tsx
import { Stack } from "expo-router";

export default function Layout() {
  return (
    <Stack>
      <Stack.Screen name="index" options={{ title: "Home" }} />
      <Stack.Screen name="settings" options={{ title: "Settings" }} />
    </Stack>
  );
}
```

## 21: What is the Tabs component?

`Tabs` is a navigator that shows a bottom tab bar, where each tab is a route. You use it in a layout file, often inside a `(tabs)` group, and each screen inside the group becomes one tab. You can set the tab icon and label with `Tabs.Screen` options.

## 22: What does the Redirect component do?

`Redirect` sends the user to another route when it renders. A common use is checking if the user is logged in and redirecting to a login screen if not. You can also use `router.replace` in an effect, but `Redirect` is simpler for a plain conditional jump.

```tsx
import { Redirect } from "expo-router";

export default function Index() {
  const isLoggedIn = false;
  if (!isLoggedIn) return <Redirect href="/login" />;
  return null;
}
```

## 23: What is the difference between useLocalSearchParams and useGlobalSearchParams?

`useLocalSearchParams` returns the params for the current route only. `useGlobalSearchParams` returns the params for the whole URL, including the params of routes that are still mounted in the navigation tree. Most screens need the local version, so it is the usual choice.

## 24: What is expo-image?

`expo-image` is an image component from Expo that is faster and more capable than React Native's `Image`. It has memory and disk caching, placeholders, transitions, and support for formats like SVG, WebP, AVIF and animated images. You import `Image` from the package and pass a `source` and a `contentFit`.

```tsx
import { Image } from "expo-image";

<Image
  source="https://example.com/photo.jpg"
  contentFit="cover"
  style={{ width: 200, height: 120 }}
/>;
```

## 25: How do you add a package to an Expo project?

Use `npx expo install <package>` instead of `npm install`. The command checks the package version against your Expo SDK and installs the version that works with it. Plain `npm install` can pull a version that does not match your SDK and break the build.

```bash
npx expo install expo-camera expo-location
```

## 26: What is an Expo SDK version?

An SDK version is a numbered release of the Expo platform, such as SDK 58. Each SDK pins a React Native version and a set of Expo package versions that work together. Your `expo` package version sets which SDK you are on, and `npx expo install` picks package versions that match it.

## 27: What is Expo SDK 58 based on?

SDK 58 was released on October 15, 2026. It uses React Native 0.88, which includes the changes from 0.87, and it makes the Strict TypeScript API the default. Its Expo Router release makes data loaders, server rendering, middleware and native tabs stable.

## 28: How do you know which Expo SDK your project uses?

Check the `expo` entry in `package.json`. The major version of that package is the SDK version, so `"expo": "~58.0.0"` means SDK 58. You can also run `npx expo --version`, which prints the CLI version, or check the upgrade notes when you move to a new SDK.

## 29: What is expo-status-bar used for?

`expo-status-bar` controls the color and style of the device status bar, which is the strip with the time and battery icons. You render `<StatusBar style="auto" />` once, often in the root layout, and it follows the light or dark theme. It replaces the old `StatusBar` props that React Native used to handle on each screen.

## 30: What is expo-constants used for?

`expo-constants` gives you read-only information about the app at runtime. The most used field is `Constants.expoConfig`, which holds the values from `app.json` or `app.config.js`. It also has device and install details, and it is the place where `extra` values from your config are read.

```js
import Constants from "expo-constants";

const appName = Constants.expoConfig?.name;
const apiUrl = Constants.expoConfig?.extra?.apiUrl;
```

## 31: What are EXPO_PUBLIC_ environment variables?

Any variable whose name starts with `EXPO_PUBLIC_` is available in your JavaScript code through `process.env`. Expo replaces the values when it bundles the app, so they are not secret. You put them in a `.env` file or set them in your shell, and you should never put private keys behind this prefix.

```js
// .env: EXPO_PUBLIC_API_URL=https://api.example.com
const url = process.env.EXPO_PUBLIC_API_URL;
```

## 32: What is expo-linking?

`expo-linking` helps you work with URLs in your app. It can build a URL for your app with `Linking.createURL`, open a URL in the browser or another app, and read the URL that opened the app. Expo Router uses the same scheme and route system, so you rarely need it for simple navigation.

## 33: How do you set the app icon and splash screen in Expo?

Set `icon` in `app.json` to a square PNG, usually 1024 by 1024 pixels. For the splash screen, use the `expo-splash-screen` config plugin, which takes an image, a background color and a resize mode. Expo generates the native icon and splash files when you build the app or run prebuild.

```json
{
  "expo": {
    "icon": "./assets/icon.png",
    "plugins": [
      [
        "expo-splash-screen",
        { "image": "./assets/splash.png", "backgroundColor": "#ffffff" }
      ]
    ]
  }
}
```

## 34: What is expo-font used for?

`expo-font` loads custom font files at runtime. You call `useFonts` with a map of font names to files, and it returns a loaded flag. You can also add fonts with a config plugin so they are part of the native build. Until the fonts load, you usually keep the splash screen visible.

## 35: What is the Expo CLI?

The Expo CLI is the command-line tool that comes with the `expo` package. It runs `npx expo start`, `npx expo run:ios`, `npx expo prebuild`, `npx expo install` and many other commands. You run it through `npx expo <command>` so the version in your project is always used.

## 36: What does npx expo run:ios do?

It builds the native iOS app on your Mac and installs it in the iOS Simulator, then starts the dev server. It needs Xcode and macOS. `npx expo run:android` does the same for an Android emulator and needs Android Studio and Java.

```bash
npx expo run:ios
npx expo run:android
```

## 37: What is Continuous Native Generation?

Continuous Native Generation, or CNG, means the `ios` and `android` folders are generated from `app.json` and config plugins instead of being kept in source control. You run `npx expo prebuild` to create them, and you can delete and regenerate them when you change native settings. It keeps native config in one place.

## 38: What does npx expo prebuild do?

It creates the `ios` and `android` native projects from your `app.json` and config plugins. If you run it again, it updates the generated files, and `--clean` deletes and recreates them. Once the native folders exist, the project behaves like a bare React Native app for the native parts.

```bash
npx expo prebuild --clean
```

## 39: What is the bundle identifier and the Android package name?

The bundle identifier (`ios.bundleIdentifier`) and the Android package name (`android.package`) are the unique IDs of your app in the App Store and Google Play. They use reverse domain notation, such as `com.example.myapp`. Once an app is published, changing them means publishing a new app.

## 40: What does npx expo-doctor do?

`npx expo-doctor` checks your project for common problems. It looks at package versions against your SDK, config issues, and dependencies that may cause build errors. It is a good first step when something breaks after an upgrade.

## 41: What is the difference between a simulator and a device when testing with Expo?

A simulator or emulator runs on your computer and is good for quick checks. A real device is better for testing camera, notifications, touch gestures and performance. Expo Go and development builds work on both. Push notifications and some native features only work on a real device.

## 42: What is EAS?

EAS, or Expo Application Services, is the set of cloud services from Expo. It includes EAS Build to build native apps in the cloud, EAS Submit to send builds to the App Store and Google Play, and EAS Update to ship JavaScript changes over the air. You use the `eas-cli` tool to work with them.

## 43: How do you install the EAS CLI?

Install it with npm, then log in with your Expo account. After that, you can run `eas build`, `eas submit` and `eas update` from your project folder.

```bash
npm install -g eas-cli
eas login
eas build:configure
```

## 44: What is the difference between eas build and eas submit?

`eas build` creates the installable app file for a platform in the cloud, an `.ipa` for iOS or an `.aab` or `.apk` for Android. `eas submit` takes a finished build and uploads it to App Store Connect or Google Play. You can run them one after the other, or submit a build you made earlier.

```bash
eas build --platform android --profile production
eas submit --platform android --latest
```

## 45: What is eas.json?

`eas.json` holds the build and submit settings for EAS. Each build profile, such as `development`, `preview` or `production`, sets things like the distribution type, whether it is a development client, and which update channel it uses. You can create it with `eas build:configure`.

## 46: What is the difference between iOS and Android configuration in Expo?

Most settings are shared in the `expo` object of `app.json`. Platform-specific values go under `expo.ios` or `expo.android`, such as the bundle identifier, the Android package name, and permissions. Expo merges the shared and platform values for each build.

## 47: What is expo-secure-store used for?

`expo-secure-store` saves small pieces of data in the device's secure storage, like the iOS Keychain or the Android Keystore. It is the right place for tokens and secrets. You call `setItemAsync`, `getItemAsync` and `deleteItemAsync`, and every value must be a string.

```js
import * as SecureStore from "expo-secure-store";

await SecureStore.setItemAsync("authToken", token);
const savedToken = await SecureStore.getItemAsync("authToken");
```

## 48: Why should you not store large data in expo-secure-store?

Secure storage is meant for small values like tokens and keys. It is slower than a database, and it has size limits that depend on the platform. For larger data, use `expo-sqlite` or a file, and keep only the key in secure storage.

## 49: What is the typical folder layout of an Expo Router project?

The `app` folder holds the routes, with `_layout.tsx` files for navigators. Shared components usually go in `components`, and helpers go in `lib` or `utils`. Static files like images and fonts go in `assets`. Config files such as `app.json`, `eas.json`, `package.json` and `tsconfig.json` sit in the project root.

## 50: What does the expo install command check that npm install does not?

`npx expo install` looks up the version of each package that works with your SDK and writes it to `package.json`. It also warns about packages that need a config plugin. A plain `npm install` installs the latest version it finds, which may be too new or too old for your SDK.

# Moderate Questions (51-100)

## 51: How do you build a Stack navigator with a header title and a custom back button?

Put the options on each `Stack.Screen`, or set defaults on the `Stack` itself with `screenOptions`. The header can be hidden per screen with `headerShown: false`. For a custom back button, pass a `headerLeft` function in the options.

```tsx
import { Stack, router } from "expo-router";
import { Pressable, Text } from "react-native";

export default function Layout() {
  return (
    <Stack
      screenOptions={{
        headerLeft: () => (
          <Pressable onPress={() => router.back()}>
            <Text>Back</Text>
          </Pressable>
        ),
      }}
    />
  );
}
```

## 52: How do you protect part of the app behind a login with Expo Router?

Put the protected screens in a group, such as `(app)`, and check the session in that group's layout. If there is no session, return a `Redirect` to the login route. This keeps the check in one place instead of on every screen.

```tsx
// app/(app)/_layout.tsx
import { Redirect, Stack } from "expo-router";

export default function AppLayout() {
  const session = null; // read this from your auth state
  if (!session) return <Redirect href="/login" />;
  return <Stack />;
}
```

## 53: What are typed routes in Expo Router and how do you turn them on?

Typed routes give you autocomplete and type checks for `href` values and route params. You enable them with the `typedRoutes` experiment in `app.json`, and Expo generates types under `.expo`. A wrong path, like a typo in `/settigns`, then shows as a TypeScript error.

```json
{
  "expo": {
    "experiments": {
      "typedRoutes": true
    }
  }
}
```

## 54: How do you read a search param in Expo Router and pass one from a link?

Pass the values as a query string in `href` or as an object with `pathname` and `params`. Inside the target screen, read them with `useLocalSearchParams`. Values come in as strings, so convert numbers yourself.

```tsx
import { Link } from "expo-router";
import { useLocalSearchParams } from "expo-router";

<Link href={{ pathname: "/product", params: { id: "7" } }}>Product</Link>;

export default function Product() {
  const { id } = useLocalSearchParams<{ id: string }>();
  return null;
}
```

## 55: What are the main ways to share data between screens in Expo Router?

You can pass small values through params, which are good for IDs and simple state. For shared app state, use a context provider in the root layout, or a store like Zustand or Jotai. Passing big objects through params is a bad idea, because params are part of the URL and do not survive a reload well.

## 56: How do you use the Expo Router API routes?

Create a file with the `+api.ts` suffix inside the `app` folder, then export functions named after HTTP methods. The route `app/hello+api.ts` handles `/hello`, and each exported `GET` or `POST` function receives a standard `Request`. The API routes need a server output, which is the default in SDK 58.

```ts
// app/hello+api.ts
export async function POST(request: Request) {
  const body = await request.json();
  return Response.json({ received: body });
}
```

## 57: Are Expo Router API routes a replacement for a full backend?

No. They are good for small endpoints, webhooks and server-side helpers that sit next to the app, and they run on the same server as your web output. For a large API with a lot of business logic, a separate backend or serverless functions are still the better choice.

## 58: How do you fetch data from a server in an Expo app?

You can call `fetch` in an effect or with a library such as TanStack Query. TanStack Query handles caching, loading and error states, and retries. It is a common pattern in Expo apps because it keeps the data code out of your screens.

```tsx
import { useQuery } from "@tanstack/react-query";

function useProducts() {
  return useQuery({
    queryKey: ["products"],
    queryFn: () =>
      fetch(`${process.env.EXPO_PUBLIC_API_URL}/products`).then((r) =>
        r.json(),
      ),
  });
}
```

## 59: What is expo-sqlite and how do you use it with a provider?

`expo-sqlite` gives you a local SQLite database on the device. The `SQLiteProvider` component opens the database and runs your setup in `onInit`, and the `useSQLiteContext` hook gives child components the database object. Running the setup in `onInit` keeps your table creation in one place.

```tsx
import { SQLiteProvider, useSQLiteContext } from "expo-sqlite";

export default function Root({ children }) {
  return (
    <SQLiteProvider
      databaseName="app.db"
      onInit={async (db) => {
        await db.execAsync(
          "CREATE TABLE IF NOT EXISTS notes (id INTEGER PRIMARY KEY, text TEXT)",
        );
      }}
    >
      {children}
    </SQLiteProvider>
  );
}
```

## 60: How do you query data with expo-sqlite?

Use `getAllAsync` for many rows, `getFirstAsync` for one row or `null`, and `runAsync` for inserts, updates and deletes. Pass values as parameters with `?` placeholders, never by building the SQL string yourself. That protects you from SQL injection.

```js
const db = useSQLiteContext();
const rows = await db.getAllAsync("SELECT * FROM notes WHERE text LIKE ?", [
  `%${term}%`,
]);
await db.runAsync("INSERT INTO notes (text) VALUES (?)", [text]);
```

## 61: How do you run several database writes as one unit in expo-sqlite?

Use `withTransactionAsync`. The callback runs inside a transaction, so if one write fails, the earlier writes are rolled back. Keep the transaction short, because a long one blocks other writes.

```js
await db.withTransactionAsync(async () => {
  await db.runAsync(
    "UPDATE accounts SET balance = balance - ? WHERE id = ?",
    [50, 1],
  );
  await db.runAsync(
    "UPDATE accounts SET balance = balance + ? WHERE id = ?",
    [50, 2],
  );
});
```

## 62: When would you pick expo-sqlite over AsyncStorage?

`AsyncStorage` is a key-value store that fits settings and small blobs. `expo-sqlite` fits data with relations, lists you filter or sort, or any data you query often. For a lot of records, SQLite is faster and easier to manage than loading one big JSON string.

## 63: How do you send a local notification with expo-notifications?

Ask for permission first, then call `scheduleNotificationAsync` with the content and a trigger. A trigger of `null` shows the notification right away. Use a time-based trigger, such as `TIME_INTERVAL` with a number of seconds, to show it later.

```js
import * as Notifications from "expo-notifications";

await Notifications.requestPermissionsAsync();
await Notifications.scheduleNotificationAsync({
  content: { title: "Reminder", body: "Time to stretch" },
  trigger: {
    type: Notifications.SchedulableTriggerInputTypes.TIME_INTERVAL,
    seconds: 60,
  },
});
```

## 64: How do you get an Expo push token?

Call `getExpoPushTokenAsync` after permissions are granted. It returns a token that you save on your server, and your server sends pushes to that token through the Expo push service. The `projectId` option is used when it is not in your config, and EAS projects usually have it set already.

```js
const { data: token } = await Notifications.getExpoPushTokenAsync({
  projectId: "your-eas-project-id",
});
```

## 65: Why do push notifications not work in Expo Go on Android?

Android push support was removed from Expo Go in SDK 53, so push needs a development build or a store build. Also, push tokens depend on the project ID and the build type. Test push on a real device with a development build.

## 66: What does setNotificationHandler do?

It decides what happens when a notification arrives while the app is open. The `handleNotification` function returns a behavior object, and fields like `shouldShowBanner` and `shouldPlaySound` control how the notice looks. Without it, notifications in the foreground may not show.

```js
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowBanner: true,
    shouldShowList: true,
    shouldPlaySound: false,
    shouldSetBadge: false,
  }),
});
```

## 67: How do you handle a tap on a notification?

Add a listener with `addNotificationResponseReceivedListener`. It runs when the user taps a notification, even when the app was closed and then opened. You can read the data from the response and navigate to the right screen with `router.push`.

## 68: What is the difference between addNotificationReceivedListener and addNotificationResponseReceivedListener?

The received listener runs when a notification arrives, while the app is open or in the background. The response listener runs when the user taps the notification. Use the first to update data in the app, and the second to move the user to the right screen.

## 69: What is expo-camera used for, and how do you request its permission?

`expo-camera` shows a live camera view and can take photos or scan codes. It uses `CameraView` for the preview and `useCameraPermissions` to read and request access. Ask for permission before you render the camera, and show a clear message if the user says no.

```tsx
import { CameraView, useCameraPermissions } from "expo-camera";

export default function Scanner() {
  const [permission, requestPermission] = useCameraPermissions();
  if (!permission?.granted) {
    return <Button onPress={requestPermission} title="Allow camera" />;
  }
  return <CameraView style={{ flex: 1 }} facing="back" />;
}
```

## 70: How do you add a permission message on iOS for the camera?

iOS asks for a usage description string before it lets the app use the camera. The `expo-camera` config plugin accepts a `cameraPermission` value that it writes into the native Info.plist. Without this text, the app can crash or be rejected by Apple.

```json
{
  "expo": {
    "plugins": [
      [
        "expo-camera",
        {
          "cameraPermission": "Allow the app to use your camera to scan codes."
        }
      ]
    ]
  }
}
```

## 71: How do you get the device location with expo-location?

Request foreground permission with `requestForegroundPermissionsAsync`, then call `getCurrentPositionAsync`. Check the returned status before you call the location function, because the call fails when the user denies access.

```js
import * as Location from "expo-location";

const { status } = await Location.requestForegroundPermissionsAsync();
if (status === "granted") {
  const { coords } = await Location.getCurrentPositionAsync({});
  console.log(coords.latitude, coords.longitude);
}
```

## 72: What is the difference between foreground and background location permission?

Foreground permission lets the app read the location while it is on screen. Background permission lets it read the location while closed or in the background, and it needs a separate request. Background access also needs a clear reason in the app, because stores review it closely.

## 73: How do you show an image from a remote URL with a placeholder in expo-image?

Pass the URL as `source` and a blurhash or a local image as `placeholder`. The placeholder shows while the image downloads. You can also set `transition` to fade the image in once it loads.

```tsx
import { Image } from "expo-image";

<Image
  source={{ uri: "https://example.com/photo.jpg" }}
  placeholder={{ blurhash: "LEHV6nWB2yk8pyo0adR*.7kCMdnj" }}
  transition={300}
  style={{ width: 300, height: 200 }}
/>;
```

## 74: What does cachePolicy do in expo-image?

`cachePolicy` controls where downloaded images are stored, such as `memory`, `disk` or `memory-disk`. The default caches to both, so images load quickly the next time. Use `none` for images that change often or should never be saved to disk.

## 75: How do you use expo-file-system to read or write a file?

The current API gives you `File` and `Paths` objects, and writes happen through methods on those objects. In SDK 58, `File.write()` is async, and `File.writeSync()` gives the old synchronous behavior. Use the async call in most code, and check the SDK docs for the exact method names before you copy older examples.

## 76: How do build profiles work in eas.json?

Each profile under `build` is a named set of build options. `developmentClient` makes a dev build, `distribution` sets `internal` or `store`, and `channel` links the build to an update channel. Profiles can extend another profile with `extends`, which keeps shared settings in one place.

```json
{
  "build": {
    "base": { "node": "22" },
    "development": {
      "extends": "base",
      "developmentClient": true,
      "distribution": "internal"
    },
    "production": {
      "extends": "base",
      "distribution": "store",
      "channel": "production"
    }
  }
}
```

## 77: What is the difference between distribution internal and store?

`internal` builds give you a shareable install link or file, which is good for testers and QA. `store` builds are meant for App Store Connect and Google Play, and their install links are not shareable. Use `store` for release builds and `internal` for everything you hand to testers.

## 78: What is EAS Update and what can it ship?

EAS Update delivers new JavaScript and asset changes to apps that already exist on users' phones, without a store review. It cannot change native code, native modules, permissions or the SDK version. Those changes need a new store build.

## 79: What is an update channel and a branch in EAS Update?

A branch holds a series of published updates, such as `main` or `staging`. A channel links builds to a branch, so a build with the `production` channel gets updates from the branch that channel points to. You can move a channel to another branch without rebuilding the app.

## 80: How do you publish an update with EAS Update?

Install `expo-updates`, run `eas update:configure` once, and then publish with `eas update`. Give it a branch or channel and a message. Each publish creates a new update that the installed apps download the next time they check.

```bash
npx expo install expo-updates
eas update:configure
eas update --branch production --message "Fix login button"
```

## 81: What is runtimeVersion in Expo Updates and why does it matter?

The runtime version says which native code an update works with. The app only downloads an update whose runtime version matches its own build. If you change native code and forget to change the runtime version, an update can crash the app.

## 82: What runtime version policies does Expo support?

The policies are `appVersion`, `nativeVersion`, `sdkVersion` and `fingerprint`. `appVersion` uses the app version string, and `fingerprint` hashes the native parts of the project, so a native change gives a new runtime version without you changing a number by hand. Many teams pick `fingerprint` because it changes on its own when native code changes.

```json
{
  "expo": {
    "runtimeVersion": { "policy": "fingerprint" }
  }
}
```

## 83: How do you check for and apply an update inside the app?

By default, `expo-updates` checks on launch. You can also call `Updates.checkForUpdateAsync` to see if one exists, then `Updates.fetchUpdateAsync`, and finally `Updates.reloadAsync` to load it. Use this flow when you want the user to see the update right away.

```js
import * as Updates from "expo-updates";

const check = await Updates.checkForUpdateAsync();
if (check.isAvailable) {
  await Updates.fetchUpdateAsync();
  await Updates.reloadAsync();
}
```

## 84: What is a config plugin?

A config plugin is a function that changes the native project config during prebuild or a build. It can edit the iOS Info.plist, the Android manifest, Gradle files or Xcode project settings. Plugins let you keep native changes in `app.json` instead of editing the `ios` and `android` folders by hand.

## 85: How do you add a custom config plugin to an Expo project?

Create a plugin file that uses helpers from `@expo/config-plugins`, such as `withInfoPlist`, and list it in the `plugins` array with its path. Expo runs it during prebuild or a build. Keep the plugin small and test it with a clean prebuild.

```js
// plugins/withLocationText.js
const { withInfoPlist } = require("@expo/config-plugins");

module.exports = (config) =>
  withInfoPlist(config, (mod) => {
    mod.modResults.NSLocationWhenInUseUsageDescription =
      "We use your location to show nearby stores.";
    return mod;
  });
```

## 86: What does a clean prebuild change, and when should you run it?

`npx expo prebuild --clean` deletes the generated `ios` and `android` folders and creates them again from `app.json` and plugins. Run it after you change plugins, the bundle identifier or other native settings. It can remove manual native edits, so commit or back up any changes first.

## 87: Why do native changes in the ios or android folder get lost?

Those folders are generated when you use CNG, so a prebuild with `--clean` rewrites them. Any edit you made by hand is removed unless a config plugin reapplies it. For a change that should survive, write a config plugin instead of editing the generated file.

## 88: How do you set environment-specific values for different builds?

Use `app.config.js` to read a variable like `APP_ENV`, then set the name, bundle identifier and API URL based on it. In `eas.json`, set `env` on each build profile to pass that variable into the build. This lets you build a staging and a production app from the same code.

```js
// app.config.js
export default ({ config }) => {
  const isProd = process.env.APP_ENV === "production";
  return {
    ...config,
    name: isProd ? "My App" : "My App Staging",
    ios: {
      ...config.ios,
      bundleIdentifier: isProd ? "com.example.app" : "com.example.app.staging",
    },
  };
};
```

## 89: How do you keep secrets out of an Expo app?

Anything in the JavaScript bundle can be read by anyone who downloads the app, including `EXPO_PUBLIC_` values. Keep real secrets on a server, and let the app call your server with a user token. Use EAS secrets for values your build needs, and store user tokens with `expo-secure-store`.

## 90: What is expo-av and what should you use now?

`expo-av` was the old package for audio and video. It is deprecated, and the newer packages are `expo-audio` for sound and `expo-video` for video playback. New code should use those packages, and older code can move to them with the docs guide.

## 91: How do you run unit tests in an Expo project?

Install `jest-expo` and `@testing-library/react-native`, and set the Jest preset to `jest-expo`. The preset mocks the native parts that Expo provides, so you can test screens and hooks in Node. Run them with `npx jest` or `npm test`.

```js
// jest.config.js
module.exports = {
  preset: "jest-expo",
};
```

## 92: How do you test an Expo Router screen?

Render the screen component in a test and mock the router hooks you use, such as `useLocalSearchParams`. You can also mock `expo-router` with `jest.mock` when the screen calls `router.push`. Test the behavior the user sees, like the text on the screen, and avoid checking internal state.

## 93: How do you lint an Expo project?

Run `npx expo lint`, which runs ESLint with Expo's default settings. You can add your own rules in an ESLint config file. Keep lint in your CI pipeline so bad code is caught before a build.

## 94: What does expo-doctor check that a build error would not show early?

It catches mismatched package versions, missing config plugins, and settings that break a build. Running it before a build saves time, because some of these problems only show up after a long cloud build. Fix its warnings before you tag a release.

## 95: How do you use different Metro config in an Expo project?

Create `metro.config.js` in the project root and extend the default config with `getDefaultConfig` from `expo/metro-config`. You can then add asset extensions, resolve monorepo packages or change transformers. Restart the dev server after you change it.

```js
// metro.config.js
const { getDefaultConfig } = require("expo/metro-config");

const config = getDefaultConfig(__dirname);
config.resolver.assetExts.push("db");

module.exports = config;
```

## 96: How do you use Expo in a monorepo?

Set the workspace root in `metro.config.js` so Metro can see the packages next to your app, and keep shared packages in the workspace. Use `npx expo install` in the app folder so versions match. Expo has guides for npm, Yarn and pnpm workspaces, and it is best to follow the one that matches your package manager.

## 97: How do you handle deep links in an Expo Router app?

Expo Router maps each route to a URL path, so a link like `myapp://users/42` opens the user screen if the scheme is `myapp`. On the web, the same paths work with your domain. To test a link, open it from the simulator's Safari or Chrome, or from a message on a device, and check that it lands on the right screen.

## 98: What is the difference between a custom scheme and a universal link?

A custom scheme like `myapp://` only works with your app. A universal link, which is an iOS feature, or an Android app link uses a normal `https` URL on your domain, and the OS opens your app for it. Universal links need a domain verification file on your server.

## 99: How do you set up OAuth login with Expo?

Use `expo-auth-session` for the redirect flow, and `expo-web-browser` to open the login page. The redirect comes back through your app scheme, so you need a scheme set in `app.json`. Most providers also need a client ID for each platform, and you should check the provider docs for the redirect URL format.

## 100: What is the main trade-off between EAS Update and a new store build?

EAS Update is fast and skips store review for JavaScript fixes, so users get changes in minutes. A new store build is needed for any native change, and it takes review time. The risk is that an update can break users on an old runtime, so use runtime versions and staged rollouts to limit the damage.

# Advanced Questions (101-150)

## 101: What is the New Architecture in Expo apps?

The New Architecture replaces the old asynchronous bridge with the JavaScript Interface (JSI), Fabric for rendering, and TurboModules for native modules. JavaScript can call native code synchronously and the UI tree is updated in one pass. Expo apps run on it by default in recent SDKs, so most new code uses it without extra setup.

## 102: What is Fabric and what does it change for Expo developers?

Fabric is the rendering system of the New Architecture. It builds the shadow tree on the JavaScript side and commits it to the native UI in one step, which makes layout and updates more predictable. For you as a developer, the component API is the same, but custom native views must be written for Fabric.

## 103: What are TurboModules and how do they differ from the old native modules?

TurboModules are native modules that load lazily and can be called synchronously through JSI. The old bridge serialized every call as JSON and loaded all modules at startup. Expo Modules use the same idea, so the code you write in Swift or Kotlin works with the New Architecture without extra bridge code.

## 104: What is Hermes V1 and why does it matter for Expo?

Hermes is the JavaScript engine React Native uses, and Expo turns it on by default. It compiles your JavaScript to bytecode ahead of time, which helps startup time and memory use. EAS Update can also send bytecode diffs between releases instead of the full bundle, which keeps update downloads small.

## 105: How does the React Compiler work and how do you enable it in Expo?

The React Compiler looks at your components and adds memoization where it is safe, which reduces re-renders that you would otherwise handle with `useMemo` and `useCallback`. In Expo, you enable it in `app.json` with `experiments.reactCompiler`. You should still profile the app, because the compiler does not fix slow lists or large state updates on its own.

```json
{
  "expo": {
    "experiments": {
      "reactCompiler": true
    }
  }
}
```

## 106: What are the main trade-offs of the React Compiler in a React Native app?

The compiler can reduce manual memoization code and improve re-render counts. It can also expose rule violations in your components, such as mutating props or reading refs during render, which break at runtime. Fix those rule issues first, and measure the result with the React DevTools profiler before you keep the setting.

## 107: What is the difference between Expo Go, a development build and a production build in terms of the JavaScript engine and native code?

Expo Go and development builds both run Hermes with the dev server and extra checks, so they are slower than a release build. A production build has the JavaScript bundled inside the app, with minified code and no dev server. Native code in Expo Go is fixed, while a development build and a production build contain the native modules your project uses.

## 108: How does Expo Updates store and load the JavaScript bundle?

On a build, `expo-updates` embeds a bundle with the app. When an update arrives, it downloads the new bundle and assets to local storage, keeps the old one as a fallback, and switches on the next launch or reload. If the new bundle crashes at startup, the library can roll back to the embedded or previous update.

## 109: How do you roll back a bad EAS Update?

Republish the previous update to the branch, or point the channel at a branch with a known good update. Installed apps get the rollback on their next check. Because the rollback is also an update, it reaches users without a store build, so keep your last good update ready.

## 110: How do you move a build from one update channel to another?

You can edit the `channel` in the build profile, or point the channel at a different branch with the EAS CLI. Existing builds only follow the channel they were built with, so a build made with `production` will not pick up updates from `staging`. Plan channel changes around your release schedule.

## 111: What is a fingerprint in the runtime version policy?

A fingerprint is a hash of the native parts of the project, such as native dependencies, config plugins and native files. If any of those change, the hash changes, and so does the runtime version. This prevents an update from reaching a build with different native code, which is the most common cause of update crashes.

## 112: How do you measure app startup time in an Expo app?

Measure the time from the launch event to the first screen rendered, using the Performance API or a `console.time` pair around your root render during development. In release builds, use the platform profilers, such as Xcode Instruments and Android Studio's profiler. Compare numbers between builds, because Expo Go and development builds are slower than release builds.

## 113: How do you find out why a list is slow in React Native?

Start with `FlatList` or `FlashList`, since they only render visible rows. Then check that row components are memoized, that the `keyExtractor` is stable, and that the item data does not change on every render. Use React DevTools and the Hermes profiler to see which components update too often.

## 114: How does expo-image cache images, and when does memory caching cause problems?

`expo-image` keeps decoded images in memory and encoded files on disk, keyed by URL. Large lists with many large images can use a lot of memory, which slows the app or triggers an out-of-memory crash on low-end phones. Resize images on the server, use the right `contentFit`, and pick a `cachePolicy` that fits the data.

## 115: What is the cost of a development build compared to a release build?

A development build contains the dev client, the dev menu and extra checks, so it is larger and slower. It also connects to the dev server, which makes it unsuitable for performance tests. Measure performance and size only on a release build made with `distribution: store` or a release profile.

## 116: How does Expo handle the Hermes bytecode diff for updates?

Hermes can compile the JavaScript bundle to bytecode, and Expo can send only the bytecode difference between two versions. This shrinks the size of an update download. It works when the old and new versions share a runtime version, because the diff needs a known base.

## 117: How do you reduce the app size in an Expo project?

Remove unused packages and check the bundle with the Expo export output. Use `expo-image` with resized assets, compress images, and load big libraries lazily. On Android, enabling R8 shrinks the code, and SDK 58 turns it on in release builds by default.

## 118: What does the Expo CLI export command produce?

`npx expo export` bundles the JavaScript and assets into a `dist` folder for production. The output is used for web hosting, EAS Update, or a static export. You can inspect the bundle size with the export output to find large dependencies.

```bash
npx expo export --platform ios
```

## 119: How does Expo Router's server output differ from a static web export?

Server output renders pages on the server for each request, so you can use API routes, middleware and data loaders. A static export builds HTML files ahead of time and does not run server code, so it is cheaper to host but cannot run API routes. Pick the output based on whether the web app needs server logic.

## 120: What are data loaders in Expo Router?

Data loaders are functions that load data for a route before the screen renders, and they run on the server when the output is server. The data is passed to the screen, so the first render has the content, which helps SEO and avoids loading spinners. Use them for reads, and use API routes for writes.

## 121: What is middleware in Expo Router and when would you use it?

Middleware runs before a request reaches a route, so you can check auth, add headers or redirect a request. It is useful for sending visitors who are not logged in to a sign-in page, before any screen code runs. Keep middleware fast, because it runs for every request it matches.

## 122: What are DOM components in Expo?

DOM components let you write a React web component and use it inside a native screen. You add `'use dom'` at the top of the file, and Expo renders the component in a WebView with the props you pass. This is useful for rich text editors, charts or web-only libraries that you do not want to rewrite for native.

## 123: What are the limits of props passed to a DOM component?

Props cross an asynchronous bridge, so they must be serializable, such as strings, numbers, booleans, arrays and plain objects. Functions are only allowed as top-level props and must be async. Nested functions and class instances cannot be passed, so you need to design the props as plain data.

## 124: How do you configure the WebView for a DOM component?

Pass the `dom` prop with options for the WebView, such as `dom={{ scrollEnabled: false }}`. Add the `dom` type from `expo/dom` to the component props so TypeScript accepts it. In SDK 56 and later, `@expo/dom-webview` is used by default, and you can switch to `react-native-webview` with `useExpoDOMWebView: false`.

## 125: How do you write a native module with the Expo Modules API?

Create a module class in Swift or Kotlin, and in its `definition` use `Name` to give it a JavaScript name, then `Function` or `AsyncFunction` for the methods. In JavaScript, load it with `requireNativeModule` and call the methods. The module API also covers events and views, so you can build a native view with the same tools.

```js
import { requireNativeModule } from "expo-modules-core";

const MyModule = requireNativeModule("MyModule");
const greeting = MyModule.hello("Ana");
```

## 126: How does the iOS scene-based life cycle affect an Expo app?

Starting in SDK 58, iOS uses the scene-based life cycle, so app delegate callbacks for foreground and background move to scene delegate methods. If you wrote a config plugin or native code that hooks into the app delegate, check it after the upgrade. Most JavaScript code is not affected.

## 127: What changed with the Strict TypeScript API in React Native 0.87 and 0.88?

It became the default, and deep imports such as `react-native/Libraries/*` now show up as type errors. Several old APIs were removed, including `InteractionManager` and the `Touchable` root export. Migrate to the public exports and the newer components before you upgrade, and run the TypeScript check after each change.

## 128: How do you upgrade an Expo app to a new SDK safely?

Read the upgrade notes for each SDK between your version and the target, then update the `expo` package with `npx expo install expo@latest --fix`. Run `npx expo-doctor` and fix what it reports, then rebuild the native projects with `npx expo prebuild --clean` if you keep native folders. Test on both platforms before you publish.

## 129: What happens to native code if a package with a config plugin is removed?

The plugin no longer runs during prebuild, so the native change it made is missing from the next generated project. The app can then crash or fail review, for example if a permission string is gone. Remove the plugin from `app.json` at the same time as the package, and check the generated native files.

## 130: What is the risk of having both app.json and app.config.js with the same keys?

`app.config.js` receives the `app.json` values as its `config` argument, then returns the final config. Values you return override the ones from JSON, so a duplicate key can silently change the app. Keep one source for each setting and read the output with `npx expo config` to see the final result.

## 131: How does Expo Observe help with production issues?

EAS Observe collects errors and performance data from the app, and it can record native crashes alongside JavaScript errors. From SDK 57, native crash capture needs version 57.0.21 or later. It lets you connect a crash to the update or build that caused it, which helps with fast rollbacks.

## 132: How do you handle an error boundary in an Expo Router app?

Expo Router lets you export an `ErrorBoundary` from a route file, so an error in that screen shows a fallback and the rest of the app keeps running. The boundary also receives a retry function. Pair it with error reporting so you see the crash in your logs.

## 133: How do you reduce the risk of a broken update reaching all users?

Use a staged rollout or a separate channel for a small group first. Keep the runtime version strict, so an update only reaches builds it was tested on. Watch crash and error reports for the first hour, and be ready to republish the last good update.

## 134: What are the security risks of storing auth tokens in AsyncStorage?

AsyncStorage stores values in plain files on the device, which can be read on a rooted phone or from a backup. A token there can be copied and used by someone else. Store tokens in `expo-secure-store`, keep their lifetime short, and refresh them on the server.

## 135: How do you handle a deep link that carries a token safely?

Do not trust the token in the URL as a login. Exchange it on the server for a session, then remove it from the screen state and the navigation history. Check the expected path and parameters before you use them, because any app or web page can open a link to your app.

## 136: What is the difference between a monorepo with Expo and a single app package?

A monorepo keeps the app and shared packages, such as UI components or API clients, in one repository. Expo needs the Metro workspace setup so it can find packages outside the app folder. A single package is simpler, but shared code is harder to reuse across apps or a web project.

## 137: How does Metro resolve packages in a monorepo?

Metro looks in the app folder and walks up to the workspace root, reading the `node_modules` folders it finds. Setting the watch folders and the node modules paths in `metro.config.js` tells Metro about the shared packages. Without that setup, a package can fail to resolve even though it is installed.

## 138: How do you pick between Expo Modules and a community native module?

Check first whether Expo has a package for the feature, since those are tested with each SDK. If you need custom native code, the Expo Modules API gives you a consistent setup and works with the New Architecture. A community module is fine when it is maintained, supports the New Architecture, and works with Expo's prebuild.

## 139: How do you test native code in an Expo app?

Write unit tests for the Swift or Kotlin code with the platform's test tools, such as XCTest and JUnit. Test the JavaScript side with `jest-expo` and mock the native module. Then run a development build on a simulator or device to check the full path.

## 140: How does CI for Expo apps usually work with EAS?

A CI job installs dependencies, runs lint and tests, then calls `eas build` for a build profile, and optionally `eas submit`. For JavaScript fixes, the job calls `eas update` on a branch. Keep the build and update steps behind a manual approval or a release tag for production.

## 141: How do you handle credentials for iOS and Android builds with EAS?

EAS can create and store the signing credentials for you, including the iOS distribution certificate, provisioning profile and the Android keystore. You can also upload your own with `eas credentials`. Store the keys in EAS rather than in the repo, and keep a backup of the Android keystore, because losing it blocks future updates to the app.

## 142: What is the risk of losing the Android keystore?

Google Play requires every update to be signed with the same key. If you lose it and did not enable app signing by Google Play, you cannot ship an update to the same app. Keep a copy in a secure vault and check the Play Console app signing setting before you launch.

## 143: How do you make a build number go up automatically in EAS?

Set `autoIncrement` on the production build profile. EAS then bumps the build number on each store build, so you do not need to edit the version in `app.json` for every upload. The version string is still yours to manage.

```json
{
  "build": {
    "production": {
      "distribution": "store",
      "autoIncrement": true
    }
  }
}
```

## 144: How do you debug a crash that happens only in a release build?

Build the release variant with source maps and symbolication, then use the crash reporter to get the stack trace. Check the dev menu's error log in a development build first, since it is closer to the release setup. Reproduce the crash on the same build number and runtime version.

## 145: What is the trade-off of enabling the React Compiler in a large app?

The compiler can reduce manual memoization across a large codebase, but a big app has more code that breaks the rules it expects. Roll it out to a few folders first, and watch for new bugs in components that depend on render order or refs. Measure the change before you turn it on everywhere.

## 146: How do you decide between Expo Router and React Navigation directly?

Expo Router is built on React Navigation and adds file routes, typed links, deep links and web support. Using React Navigation directly gives you more control and works in a bare project, but you write the navigator and link setup yourself. For a new Expo app, Expo Router is the usual choice.

## 147: How do you keep an Expo app's startup fast as it grows?

Keep the root layout small, and load heavy screens and modules lazily. Avoid running big data loads or database migrations on the first render, and move them to a loader or an effect after the first screen shows. Remove unused imports, because they add to the bundle that Hermes must parse.

## 148: How do you handle offline data in an Expo app?

Store data in `expo-sqlite`, mark local changes with a sync status, and send them to the server when the network returns. Use a library like TanStack Query with persistence for cached reads. Plan for conflicts, because the same record can change on two devices while one is offline.

## 149: What are the main things to check before submitting an Expo app to the stores?

Check the bundle identifier and package name, the app icon and splash screen, the permission strings in the native files, and the privacy details the stores ask for. Test a release build on real devices, confirm the update channel and runtime version, and run `eas submit` with the right track. Keep a rollback plan in case the review or first release fails.

## 150: How would you design a release process for an Expo app with frequent fixes?

Use separate branches for staging and production, with `eas build` for native releases and `eas update` for JavaScript fixes. Set runtime versions with the fingerprint policy, so updates only reach compatible builds. Add error reporting and a staged rollout, and keep a tested rollback to the last good update.
