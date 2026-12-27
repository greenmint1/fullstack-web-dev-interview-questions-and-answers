# React Native Performance Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions on React Native performance: 50 easy, 50 moderate and 50 advanced. The answers target React Native 0.88 with the New Architecture (Fabric, TurboModules, JSI and Bridgeless mode), Hermes as the JavaScript engine, and Expo where it is relevant. Where an answer depends on a version, it says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What usually makes a React Native app feel slow?](#1-what-usually-makes-a-react-native-app-feel-slow)
- [2: What is the JavaScript thread in React Native?](#2-what-is-the-javascript-thread-in-react-native)
- [3: What is the UI thread?](#3-what-is-the-ui-thread)
- [4: What is the Hermes engine?](#4-what-is-the-hermes-engine)
- [5: What is Hermes bytecode and why does it help startup?](#5-what-is-hermes-bytecode-and-why-does-it-help-startup)
- [6: How did the legacy architecture handle communication between JavaScript and native code?](#6-how-did-the-legacy-architecture-handle-communication-between-javascript-and-native-code)
- [7: What are the main parts of the New Architecture?](#7-what-are-the-main-parts-of-the-new-architecture)
- [8: What is Fabric?](#8-what-is-fabric)
- [9: What is JSI?](#9-what-is-jsi)
- [10: What is a TurboModule?](#10-what-is-a-turbomodule)
- [11: What is Bridgeless mode?](#11-what-is-bridgeless-mode)
- [12: How can you tell if an app uses the New Architecture?](#12-how-can-you-tell-if-an-app-uses-the-new-architecture)
- [13: What does Metro do?](#13-what-does-metro-do)
- [14: Why are development builds slower than release builds?](#14-why-are-development-builds-slower-than-release-builds)
- [15: What is the DEV global and how should you use it?](#15-what-is-the-dev-global-and-how-should-you-use-it)
- [16: Why should console.log calls be removed from release builds?](#16-why-should-consolelog-calls-be-removed-from-release-builds)
- [17: What does the Perf Monitor show?](#17-what-does-the-perf-monitor-show)
- [18: How do you open the dev menu?](#18-how-do-you-open-the-dev-menu)
- [19: What is a re-render in React?](#19-what-is-a-re-render-in-react)
- [20: What does React.memo do?](#20-what-does-reactmemo-do)
- [21: When are useMemo and useCallback worth using?](#21-when-are-usememo-and-usecallback-worth-using)
- [22: Why does the key prop matter for lists?](#22-why-does-the-key-prop-matter-for-lists)
- [23: What is the difference between ScrollView and FlatList?](#23-what-is-the-difference-between-scrollview-and-flatlist)
- [24: What is virtualization?](#24-what-is-virtualization)
- [25: What does getItemLayout do?](#25-what-does-getitemlayout-do)
- [26: What is initialNumToRender?](#26-what-is-initialnumtorender)
- [27: What are maxToRenderPerBatch and windowSize?](#27-what-are-maxtorenderperbatch-and-windowsize)
- [28: What is FlashList?](#28-what-is-flashlist)
- [29: When should you choose FlashList over FlatList?](#29-when-should-you-choose-flashlist-over-flatlist)
- [30: Why do images matter so much for performance?](#30-why-do-images-matter-so-much-for-performance)
- [31: Why should an Image always have a width and height?](#31-why-should-an-image-always-have-a-width-and-height)
- [32: How does caching help with remote images?](#32-how-does-caching-help-with-remote-images)
- [33: Are inline style objects a real performance problem?](#33-are-inline-style-objects-a-real-performance-problem)
- [34: Does StyleSheet.create make rendering faster?](#34-does-stylesheetcreate-make-rendering-faster)
- [35: What does useNativeDriver do in Animated?](#35-what-does-usenativedriver-do-in-animated)
- [36: What are the limits of the native driver?](#36-what-are-the-limits-of-the-native-driver)
- [37: How should text be structured for good performance?](#37-how-should-text-be-structured-for-good-performance)
- [38: Why use Pressable instead of TouchableOpacity?](#38-why-use-pressable-instead-of-touchableopacity)
- [39: Why is deep view nesting a problem?](#39-why-is-deep-view-nesting-a-problem)
- [40: What makes a React Native app slow to start?](#40-what-makes-a-react-native-app-slow-to-start)
- [41: What is inlineRequires?](#41-what-is-inlinerequires)
- [42: Which startup numbers should you measure?](#42-which-startup-numbers-should-you-measure)
- [43: Why does a screen feel fast in the simulator but slow on a real phone?](#43-why-does-a-screen-feel-fast-in-the-simulator-but-slow-on-a-real-phone)
- [44: What is the splash screen used for in performance work?](#44-what-is-the-splash-screen-used-for-in-performance-work)
- [45: What is a memory leak in a React Native app?](#45-what-is-a-memory-leak-in-a-react-native-app)
- [46: How do you avoid leaks in effects?](#46-how-do-you-avoid-leaks-in-effects)
- [47: What is Expo?](#47-what-is-expo)
- [48: What is Expo Go and what are its limits?](#48-what-is-expo-go-and-what-are-its-limits)
- [49: What is a development build in Expo?](#49-what-is-a-development-build-in-expo)
- [50: What does React Native DevTools replace?](#50-what-does-react-native-devtools-replace)

### Moderate Questions (51-100)

- [51: How do you tune a FlatList for a long feed?](#51-how-do-you-tune-a-flatlist-for-a-long-feed)
- [52: Why should renderItem be stable and memoized?](#52-why-should-renderitem-be-stable-and-memoized)
- [53: How do you migrate from FlatList to FlashList?](#53-how-do-you-migrate-from-flatlist-to-flashlist)
- [54: What is the React Compiler and what does it change?](#54-what-is-the-react-compiler-and-what-does-it-change)
- [55: How do you enable the React Compiler in a React Native project?](#55-how-do-you-enable-the-react-compiler-in-a-react-native-project)
- [56: What are the limits of the React Compiler?](#56-what-are-the-limits-of-the-react-compiler)
- [57: What is the difference between startTransition and useDeferredValue?](#57-what-is-the-difference-between-starttransition-and-usedeferredvalue)
- [58: Why does state placed too high cause slow screens?](#58-why-does-state-placed-too-high-cause-slow-screens)
- [59: How does context affect re-renders?](#59-how-does-context-affect-re-renders)
- [60: How do selectors help with state libraries?](#60-how-do-selectors-help-with-state-libraries)
- [61: What is Reanimated and why is it used for animations?](#61-what-is-reanimated-and-why-is-it-used-for-animations)
- [62: What is a worklet?](#62-what-is-a-worklet)
- [63: When should you use runOnJS?](#63-when-should-you-use-runonjs)
- [64: What is runOnUI?](#64-what-is-runonui)
- [65: Why do gesture callbacks often run on the UI thread?](#65-why-do-gesture-callbacks-often-run-on-the-ui-thread)
- [66: How does expo-image help with list performance?](#66-how-does-expo-image-help-with-list-performance)
- [67: What image sizes should you request from the server?](#67-what-image-sizes-should-you-request-from-the-server)
- [68: Why do shadows and blur effects cost performance?](#68-why-do-shadows-and-blur-effects-cost-performance)
- [69: How do you avoid blocking the JavaScript thread with heavy work?](#69-how-do-you-avoid-blocking-the-javascript-thread-with-heavy-work)
- [70: What is the difference between useEffect and useLayoutEffect for performance?](#70-what-is-the-difference-between-useeffect-and-uselayouteffect-for-performance)
- [71: How do you lazy load a screen with React Navigation?](#71-how-do-you-lazy-load-a-screen-with-react-navigation)
- [72: Why should you use a native stack navigator?](#72-why-should-you-use-a-native-stack-navigator)
- [73: What does freezing inactive screens do?](#73-what-does-freezing-inactive-screens-do)
- [74: How can you reduce bundle size in a React Native app?](#74-how-can-you-reduce-bundle-size-in-a-react-native-app)
- [75: Why do barrel files increase bundle size?](#75-why-do-barrel-files-increase-bundle-size)
- [76: How do you profile re-renders in React Native DevTools?](#76-how-do-you-profile-re-renders-in-react-native-devtools)
- [77: What does the Performance panel in React Native DevTools show?](#77-what-does-the-performance-panel-in-react-native-devtools-show)
- [78: How do you record a JavaScript CPU profile with Hermes?](#78-how-do-you-record-a-javascript-cpu-profile-with-hermes)
- [79: What is a heap snapshot and when do you take one?](#79-what-is-a-heap-snapshot-and-when-do-you-take-one)
- [80: How do you find a memory leak in practice?](#80-how-do-you-find-a-memory-leak-in-practice)
- [81: What are the most common memory leak causes in React Native apps?](#81-what-are-the-most-common-memory-leak-causes-in-react-native-apps)
- [82: Why is Android more likely to kill an app under memory pressure?](#82-why-is-android-more-likely-to-kill-an-app-under-memory-pressure)
- [83: What does ProGuard or R8 do for a release build?](#83-what-does-proguard-or-r8-do-for-a-release-build)
- [84: How do you check the release configuration on iOS?](#84-how-do-you-check-the-release-configuration-on-ios)
- [85: How do you know a bundle is using Hermes bytecode?](#85-how-do-you-know-a-bundle-is-using-hermes-bytecode)
- [86: What is Expo prebuild and how does it affect performance work?](#86-what-is-expo-prebuild-and-how-does-it-affect-performance-work)
- [87: What does EAS Build do for performance testing?](#87-what-does-eas-build-do-for-performance-testing)
- [88: What does EAS Update change for performance?](#88-what-does-eas-update-change-for-performance)
- [89: When should you use MMKV instead of AsyncStorage?](#89-when-should-you-use-mmkv-instead-of-asyncstorage)
- [90: When should you use SQLite instead of a key-value store?](#90-when-should-you-use-sqlite-instead-of-a-key-value-store)
- [91: How does a data fetching library improve performance?](#91-how-does-a-data-fetching-library-improve-performance)
- [92: How should you implement infinite scrolling efficiently?](#92-how-should-you-implement-infinite-scrolling-efficiently)
- [93: How do you debounce search input?](#93-how-do-you-debounce-search-input)
- [94: Why can a controlled TextInput make typing slow?](#94-why-can-a-controlled-textinput-make-typing-slow)
- [95: How do you measure how long a screen takes to render?](#95-how-do-you-measure-how-long-a-screen-takes-to-render)
- [96: When should you use a WebView?](#96-when-should-you-use-a-webview)
- [97: How do you keep video and maps from hurting list performance?](#97-how-do-you-keep-video-and-maps-from-hurting-list-performance)
- [98: What is removeClippedSubviews and when does it help?](#98-what-is-removeclippedsubviews-and-when-does-it-help)
- [99: How do you avoid slow navigation transitions?](#99-how-do-you-avoid-slow-navigation-transitions)
- [100: How would you approach a slow screen as a whole?](#100-how-would-you-approach-a-slow-screen-as-a-whole)

### Advanced Questions (101-150)

- [101: How does Fabric's render pipeline differ from the legacy renderer?](#101-how-does-fabrics-render-pipeline-differ-from-the-legacy-renderer)
- [102: What does synchronous commit mean in Fabric, and why does it matter?](#102-what-does-synchronous-commit-mean-in-fabric-and-why-does-it-matter)
- [103: How do you measure a view synchronously in Fabric?](#103-how-do-you-measure-a-view-synchronously-in-fabric)
- [104: What is codegen and why does it matter for performance?](#104-what-is-codegen-and-why-does-it-matter-for-performance)
- [105: How does a TurboModule get loaded?](#105-how-does-a-turbomodule-get-loaded)
- [106: What is the cost of a synchronous TurboModule method?](#106-what-is-the-cost-of-a-synchronous-turbomodule-method)
- [107: How does the interop layer help old native modules?](#107-how-does-the-interop-layer-help-old-native-modules)
- [108: What was expensive about the legacy bridge message queue?](#108-what-was-expensive-about-the-legacy-bridge-message-queue)
- [109: What is a JSI HostObject?](#109-what-is-a-jsi-hostobject)
- [110: How does JSI avoid copying data?](#110-how-does-jsi-avoid-copying-data)
- [111: What does Hermes do with bytecode at runtime?](#111-what-does-hermes-do-with-bytecode-at-runtime)
- [112: What affects Hermes garbage collection pauses?](#112-what-affects-hermes-garbage-collection-pauses)
- [113: What is a worklet runtime?](#113-what-is-a-worklet-runtime)
- [114: Why can an animation stutter when the JavaScript thread is idle?](#114-why-can-an-animation-stutter-when-the-javascript-thread-is-idle)
- [115: How does a frame get built on Android and iOS?](#115-how-does-a-frame-get-built-on-android-and-ios)
- [116: Why does a 120 Hz device make performance problems more visible?](#116-why-does-a-120-hz-device-make-performance-problems-more-visible)
- [117: How do layout passes cost time in Yoga?](#117-how-do-layout-passes-cost-time-in-yoga)
- [118: What is layout thrashing and how do you avoid it?](#118-what-is-layout-thrashing-and-how-do-you-avoid-it)
- [119: What is overdraw and why does it matter on Android?](#119-what-is-overdraw-and-why-does-it-matter-on-android)
- [120: How do you reduce work in a scroll handler?](#120-how-do-you-reduce-work-in-a-scroll-handler)
- [121: What happens when a list item triggers a state update during scroll?](#121-what-happens-when-a-list-item-triggers-a-state-update-during-scroll)
- [122: How do you investigate memory growth on Android?](#122-how-do-you-investigate-memory-growth-on-android)
- [123: How do you investigate memory growth on iOS?](#123-how-do-you-investigate-memory-growth-on-ios)
- [124: How do you keep a Reanimated animation from restarting on each render?](#124-how-do-you-keep-a-reanimated-animation-from-restarting-on-each-render)
- [125: What is the risk of performing an expensive operation in useAnimatedStyle?](#125-what-is-the-risk-of-performing-an-expensive-operation-in-useanimatedstyle)
- [126: How does Hermes affect app size?](#126-how-does-hermes-affect-app-size)
- [127: What is a RAM bundle and is it still useful?](#127-what-is-a-ram-bundle-and-is-it-still-useful)
- [128: How do you split code in React Native?](#128-how-do-you-split-code-in-react-native)
- [129: How would you design a performance budget for a React Native app?](#129-how-would-you-design-a-performance-budget-for-a-react-native-app)
- [130: How do you run performance tests in CI?](#130-how-do-you-run-performance-tests-in-ci)
- [131: What is Sentry or another performance monitoring tool good for?](#131-what-is-sentry-or-another-performance-monitoring-tool-good-for)
- [132: How do you handle large lists with complex items at scale?](#132-how-do-you-handle-large-lists-with-complex-items-at-scale)
- [133: What is the cost of many context providers at the root?](#133-what-is-the-cost-of-many-context-providers-at-the-root)
- [134: How do you debug a slow JavaScript thread that is only slow on Android?](#134-how-do-you-debug-a-slow-javascript-thread-that-is-only-slow-on-android)
- [135: What does the Hermes sampling profiler measure?](#135-what-does-the-hermes-sampling-profiler-measure)
- [136: How do you detect unnecessary re-renders automatically in development?](#136-how-do-you-detect-unnecessary-re-renders-automatically-in-development)
- [137: What is the role of native modules in performance?](#137-what-is-the-role-of-native-modules-in-performance)
- [138: How do you move heavy work off the JS thread?](#138-how-do-you-move-heavy-work-off-the-js-thread)
- [139: Why can an unbounded in-memory cache cause performance problems?](#139-why-can-an-unbounded-in-memory-cache-cause-performance-problems)
- [140: How do you choose between Reanimated and the built-in Animated API?](#140-how-do-you-choose-between-reanimated-and-the-built-in-animated-api)
- [141: What does Expo's development build do for native module performance testing?](#141-what-does-expos-development-build-do-for-native-module-performance-testing)
- [142: How should you handle a slow startup caused by a native SDK?](#142-how-should-you-handle-a-slow-startup-caused-by-a-native-sdk)
- [143: What is the trade-off between preloading data and lazy loading?](#143-what-is-the-trade-off-between-preloading-data-and-lazy-loading)
- [144: How do you handle images in a feed that scroll quickly on Android?](#144-how-do-you-handle-images-in-a-feed-that-scroll-quickly-on-android)
- [145: What is a common cause of jank when a modal opens?](#145-what-is-a-common-cause-of-jank-when-a-modal-opens)
- [146: How would you debug a feature that is slow only in production?](#146-how-would-you-debug-a-feature-that-is-slow-only-in-production)
- [147: What do you do when a fix for one slow screen makes another screen slower?](#147-what-do-you-do-when-a-fix-for-one-slow-screen-makes-another-screen-slower)
- [148: When is a JavaScript library the wrong choice for a performance problem?](#148-when-is-a-javascript-library-the-wrong-choice-for-a-performance-problem)
- [149: How do you explain the New Architecture to a product team?](#149-how-do-you-explain-the-new-architecture-to-a-product-team)
- [150: How would you lead a performance improvement effort for a large React Native app?](#150-how-would-you-lead-a-performance-improvement-effort-for-a-large-react-native-app)

---

# Easy Questions (1-50)

## 1: What usually makes a React Native app feel slow?

Most slow screens come from one of three places: the JavaScript thread that runs React and your app logic, the UI thread that draws native views and handles touches, or the work done when the two threads talk to each other. On a 60 Hz screen each frame has about 16 ms of budget. Find out which thread is busy before you change any code, because a fix for one thread does nothing for the other.

## 2: What is the JavaScript thread in React Native?

It is the thread where Hermes runs your JavaScript. React rendering, reconciliation, state updates, effects, and most event handlers run here. If a long loop or a big JSON parse blocks this thread, taps feel late and animations driven from JS stutter, even when the screen itself is simple.

## 3: What is the UI thread?

On iOS it is the main thread, and on Android it is the UI thread. It owns native views, applies layout results, dispatches touches, and draws each frame. It has to stay free so frames arrive on time. Native views are created and updated here, so blocking it freezes the whole screen.

## 4: What is the Hermes engine?

Hermes is the JavaScript engine that React Native uses by default. Meta built it for mobile apps. It starts quickly, uses less memory than many JavaScript engines on mobile, and can compile JavaScript to bytecode at build time. Hermes has been the default since React Native 0.70.

## 5: What is Hermes bytecode and why does it help startup?

When you make a release build, Hermes can compile your JavaScript bundle to bytecode, a binary format stored in the app. At launch the engine loads the bytecode directly instead of parsing the JavaScript source text. This shortens cold start, especially for large bundles.

## 6: How did the legacy architecture handle communication between JavaScript and native code?

The legacy architecture used an asynchronous bridge. JavaScript and native code sent JSON messages to each other in batches, and the bridge had to serialize every argument. Native modules were created eagerly at startup. The bridge added latency and startup cost, and the New Architecture replaces it.

## 7: What are the main parts of the New Architecture?

Fabric is the renderer. TurboModules are the native module system. JSI (JavaScript Interface) is a C++ API that lets JavaScript call native code and hold references to native objects without serialization. Codegen reads typed specs and generates the glue code for Fabric components and TurboModules.

## 8: What is Fabric?

Fabric is the New Architecture renderer. It builds a shadow tree in C++, which JavaScript and native code share. Because React can read layout from that tree synchronously, features like useLayoutEffect measurements and concurrent rendering (startTransition, useDeferredValue) work well. Since React Native 0.82 every app runs on the New Architecture.

## 9: What is JSI?

JSI is a C++ interface between JavaScript engines and native code. A JavaScript value can hold a host object, which is a C++ object, and call its methods directly and synchronously. Hermes implements JSI. Libraries such as react-native-mmkv use it to offer synchronous storage without a JSON bridge.

## 10: What is a TurboModule?

A TurboModule is a native module that the app loads lazily through JSI. It is created on first use, so unused modules cost nothing at startup. Its interface is described in a typed spec that codegen reads, and it can expose synchronous methods when a fast result is needed.

## 11: What is Bridgeless mode?

Bridgeless mode runs React Native without the old asynchronous bridge. It has been the default on the New Architecture since React Native 0.74. Older native modules still work through an interop layer, but new native code should be written as a TurboModule.

## 12: How can you tell if an app uses the New Architecture?

Since React Native 0.82 the legacy architecture cannot be turned on, so every current app runs the New Architecture. In older versions, check the newArchEnabled flag in android/gradle.properties and the RCT_NEW_ARCH_ENABLED value used by CocoaPods on iOS. At runtime, a non-null global.nativeFabricUIManager is another sign that Fabric is active.

## 13: What does Metro do?

Metro is the JavaScript bundler for React Native. It resolves modules, runs Babel transforms, and produces the bundle that the app loads. Its configuration, such as inlineRequires and the minifier, changes bundle size and startup time, so it is part of performance work.

## 14: Why are development builds slower than release builds?

Development builds include React's development mode checks, warnings, source maps, and unminified code. Release builds use production React, minified JavaScript, and Hermes bytecode. The difference can be several times in both startup and frame rate. Always measure performance in a release build.

## 15: What is the DEV global and how should you use it?

`__DEV__` is a global boolean. It is true in development builds and false in release builds. Use it to guard debug-only code. When the check is static, the minifier removes the guarded code from the release bundle.

```js
if (__DEV__) {
  console.log("Rendering the feed screen");
}
```

## 16: Why should console.log calls be removed from release builds?

A call to console.log can serialize its arguments and send them to the native side or to a debugger, which takes JS thread time. Large objects make this worse. You can strip logging at build time with the babel-plugin-transform-remove-console plugin.

```js
// babel.config.js
module.exports = {
  presets: ["module:@react-native/babel-preset"],
  env: {
    production: {
      plugins: [["transform-remove-console", { exclude: ["error", "warn"] }]],
    },
  },
};
```

## 17: What does the Perf Monitor show?

The Perf Monitor is an overlay you can turn on from the dev menu. It shows the JavaScript frame rate and the UI frame rate. If the UI frame rate drops while the JS frame rate stays high, the cost is in native layout or rendering. If the JS frame rate drops, the cost is in JavaScript work.

## 18: How do you open the dev menu?

On an iOS simulator press Cmd+D. On an Android emulator press Cmd+M on macOS, or Ctrl+M on Windows and Linux. On a physical device, shake it or open the menu from the development tools. The dev menu is available only in development builds.

## 19: What is a re-render in React?

A re-render happens when React calls your component function again to compute its output. It happens after a state or context change, when a parent re-renders, or when props change. A re-render is not the same as a native view update, because React first diffs the output and only applies what changed. Re-renders matter most in large lists and heavy screens.

## 20: What does React.memo do?

React.memo wraps a component and skips its re-render when the new props are shallowly equal to the previous props. It helps for list items and expensive leaf components. It does nothing if the props change on every render, so pair it with stable props.

```jsx
import { memo } from "react";
import { Text, View } from "react-native";

const PriceRow = memo(function PriceRow({ label, amount }) {
  return (
    <View>
      <Text>{label}</Text>
      <Text>{amount}</Text>
    </View>
  );
});
```

## 21: When are useMemo and useCallback worth using?

useMemo caches the result of an expensive calculation between renders. useCallback caches a function so its identity stays the same. They help when the cached value goes to a memoized child or into a dependency array, or when the calculation is really expensive. In other cases they add overhead without a gain.

## 22: Why does the key prop matter for lists?

React uses keys to match items across renders. Stable, unique keys let React reuse each item's component state and its native views. Using the array index as the key breaks this when items are inserted, removed, or reordered, because React then updates the wrong rows.

```jsx
<FlatList
  data={orders}
  keyExtractor={(item) => item.id}
  renderItem={({ item }) => <OrderRow order={item} />}
/>
```

## 23: What is the difference between ScrollView and FlatList?

ScrollView renders all of its children at once. That is fine for a short, fixed set of content, such as a settings screen. FlatList is virtualized, so it renders only the items near the visible area and recycles them while the user scrolls. Use FlatList for lists with more than a few dozen items.

## 24: What is virtualization?

Virtualization means rendering only the items that are visible or close to the visible area. Off-screen items are not mounted, which saves JavaScript work, memory, and native views. FlatList, SectionList and FlashList all virtualize their rows.

## 25: What does getItemLayout do?

getItemLayout tells FlatList the size and offset of each item when all items have the same height. FlatList can then skip measuring rows, which makes scrolling and scrollToIndex faster. The values must match what the rows actually render, or the scroll position will drift.

```jsx
const ROW_HEIGHT = 80;

<FlatList
  data={rows}
  renderItem={renderRow}
  getItemLayout={(_, index) => ({
    length: ROW_HEIGHT,
    offset: ROW_HEIGHT * index,
    index,
  })}
/>;
```

## 26: What is initialNumToRender?

It sets how many items FlatList renders in its first pass. The default is 10. A smaller number makes the first paint of a long list faster. A larger number fills the screen before the user scrolls, at the cost of more work up front. Set it to roughly the number of rows that fit on screen.

## 27: What are maxToRenderPerBatch and windowSize?

maxToRenderPerBatch limits how many items FlatList adds in each batch while scrolling, with a default of 10. windowSize sets the render window as a multiple of the visible height, with a default of 21, which means about ten screens above and below. A smaller windowSize uses less memory but can show blank space during a fast scroll.

## 28: What is FlashList?

FlashList is a list component from Shopify, installed from the @shopify/flash-list package. It recycles native views and cells as rows scroll out of view, similar to RecyclerView on Android or cell reuse on iOS. It usually scrolls more smoothly than FlatList on long or complex lists.

```jsx
import { FlashList } from "@shopify/flash-list";

<FlashList
  data={messages}
  renderItem={({ item }) => <Message item={item} />}
/>;
```

## 29: When should you choose FlashList over FlatList?

Choose FlashList when lists are long, rows are complex, or FlatList shows blank cells or dropped frames during scroll. FlatList unmounts rows that leave the window, while FlashList reuses them, which cuts mount and layout work. For small lists, FlatList is simpler and fast enough.

## 30: Why do images matter so much for performance?

Images take memory once they are decoded, and a large photo costs decode time on the first display. Loading a 4000 pixel image into a 100 pixel thumbnail wastes both. Request images at the size they are shown, use a cache, and show placeholders while they load.

## 31: Why should an Image always have a width and height?

Without a size, React Native cannot reserve space for the image before it loads. The layout then jumps when the image arrives, which causes visible shifts and extra layout passes. Set width and height, or set an aspectRatio when the width is fixed.

```jsx
<Image
  source={{ uri: product.imageUrl }}
  style={{ width: 120, aspectRatio: 1 }}
/>
```

## 32: How does caching help with remote images?

A cache avoids downloading and decoding the same image again. expo-image caches images in memory and on disk, and its cachePolicy prop controls where the cache lives. For lists, a cache keeps scrolling smooth because rows that come back into view show their image right away.

```jsx
import { Image } from "expo-image";

<Image
  source={{ uri: avatarUrl }}
  style={{ width: 48, height: 48 }}
  cachePolicy="memory-disk"
/>;
```

## 33: Are inline style objects a real performance problem?

The cost is usually small. An inline object creates a new reference on every render, which can defeat memoization in a child that compares style props. Keep static styles in StyleSheet.create or in a module-level constant, and pass only the values that change. Don't rewrite whole screens for this alone.

## 34: Does StyleSheet.create make rendering faster?

In current React Native the speed gain over plain objects is small. StyleSheet.create mainly validates styles in development builds and gives the code a consistent structure. Use it for clarity, but don't expect a large frame rate change from it.

## 35: What does useNativeDriver do in Animated?

With useNativeDriver set to true, Animated sends the animation config to the native side and the animation runs on the UI thread. It keeps running when the JavaScript thread is busy, such as during a network call or a big render. Only non-layout style props like transform and opacity are supported.

```jsx
Animated.timing(fade, {
  toValue: 1,
  duration: 300,
  useNativeDriver: true,
}).start();
```

## 36: What are the limits of the native driver?

It supports transform and opacity, but not layout props such as width, height, top or margin. Animating a layout prop forces the animation to run on the JavaScript thread, so it can stutter. Its values also cannot be read synchronously in JavaScript. For complex gesture-driven animation, Reanimated is usually a better fit.

## 37: How should text be structured for good performance?

Use one Text component with nested Text children for inline styling. React Native flattens nested Text into a single native text view, which is efficient. The costs come from many sibling Text components, or from wrapping every word in its own View inside a long list.

```jsx
<Text>
  Your order <Text style={{ fontWeight: "700" }}>#4821</Text> has shipped.
</Text>
```

## 38: Why use Pressable instead of TouchableOpacity?

Pressable is the core touch component. It exposes press state through a callback or style function, and it uses fewer wrapper views. Most new code uses Pressable. TouchableOpacity still works but is not where new features land.

```jsx
<Pressable
  onPress={save}
  style={({ pressed }) => [styles.button, pressed && styles.pressed]}
>
  <Text>Save</Text>
</Pressable>
```

## 39: Why is deep view nesting a problem?

Each View becomes a native view, and each one adds work to layout, measurement and drawing. Deep trees make layout passes longer and use more memory. Remove wrapper Views that don't add styling or behavior, and combine styles on a single container where possible.

## 40: What makes a React Native app slow to start?

Startup covers loading the JavaScript bundle, parsing or loading bytecode, running module-level code, creating native modules, and rendering the first screen. Large bundles and heavy work at import time slow each step. Hermes bytecode, inline requires, and lazy loading address the biggest parts.

## 41: What is inlineRequires?

inlineRequires is a Metro transform option that delays each require call until the module is first used, instead of running it at import time. Modules that are never used on the first screen don't run at startup. Enable it in metro.config.js.

```js
// metro.config.js
const { getDefaultConfig } = require("expo/metro-config");

const config = getDefaultConfig(__dirname);
config.transformer.getTransformOptions = async () => ({
  transform: { inlineRequires: true },
});

module.exports = config;
```

## 42: Which startup numbers should you measure?

Measure cold start (app process launch to first frame), warm start (app brought back from background), time to first meaningful screen, and time until the first screen is interactive. Measure on a real low-end device in a release build. Use the platform profilers, such as Perfetto on Android and Instruments on iOS, to see where time goes.

## 43: Why does a screen feel fast in the simulator but slow on a real phone?

Simulators run on desktop CPUs with plenty of memory and no thermal limits. Real phones, especially low-end Android devices, have slower CPUs, smaller memory budgets, and throttle under sustained load. Test performance on a representative low-end device, not on your development laptop.

## 44: What is the splash screen used for in performance work?

The splash screen covers the time before the first screen is ready. With Expo, expo-splash-screen keeps the splash visible until you call hideAsync. Hide it after fonts and critical data are ready. Hiding it too early shows a blank screen, and hiding it too late makes the app feel slow.

```jsx
import { useEffect, useState } from "react";
import * as SplashScreen from "expo-splash-screen";

SplashScreen.preventAutoHideAsync();

export default function App() {
  const [ready, setReady] = useState(false);
  useEffect(() => {
    loadFonts().then(() => setReady(true));
  }, []);
  useEffect(() => {
    if (ready) SplashScreen.hideAsync();
  }, [ready]);
  return ready ? <Root /> : null;
}
```

## 45: What is a memory leak in a React Native app?

A memory leak is memory that stays allocated but is never used again. A common case is an event listener, timer, or subscription that keeps running after its screen unmounts. Each leaked item holds on to its closure, which can hold large state. Over time the app slows down or the operating system kills it.

## 46: How do you avoid leaks in effects?

Return a cleanup function from useEffect. React calls it before the effect runs again and when the component unmounts. Use it to clear timers, remove listeners, and unsubscribe.

```jsx
useEffect(() => {
  const subscription = AppState.addEventListener("change", onAppStateChange);
  const timer = setInterval(refresh, 30000);

  return () => {
    subscription.remove();
    clearInterval(timer);
  };
}, []);
```

## 47: What is Expo?

Expo is a framework and toolset built on React Native. It includes the Expo CLI, a large set of native modules in the Expo SDK, Expo Router for file-based navigation, and EAS for cloud builds and updates. It lets you write native-quality apps without managing Xcode or Android Studio for most tasks.

## 48: What is Expo Go and what are its limits?

Expo Go is a prebuilt app that loads your project during development. It contains a fixed set of native modules. If your project needs its own native code, you need a development build. Performance numbers from Expo Go don't represent a release build, so measure in release builds.

## 49: What is a development build in Expo?

A development build is your own app binary, built with the expo-dev-client package. It includes your native dependencies and still gives you the Expo dev tools, such as fast refresh and the dev menu. Use it to test native modules such as react-native-mmkv or Reanimated in conditions close to production.

## 50: What does React Native DevTools replace?

React Native DevTools is the debugging tool built into current React Native releases. It replaces the older Flipper, Experimental debugger and Chrome-based Hermes debugging. It is based on a customized Chrome DevTools frontend, so it needs Google Chrome or Microsoft Edge installed. Connecting Chrome to the Hermes debugger through chrome://inspect is no longer supported on current versions.

# Moderate Questions (51-100)

## 51: How do you tune a FlatList for a long feed?

Start with keyExtractor and a memoized renderItem, then set getItemLayout if rows have a fixed height. Lower initialNumToRender to what fits on screen, and keep windowSize near its default unless you see blank areas. Measure with the Perf Monitor after each change, so you know which setting helped.

## 52: Why should renderItem be stable and memoized?

FlatList calls renderItem for every visible row. If renderItem is an inline function that creates new closures each render, rows re-render even when their data is unchanged. Define the row as a memoized component and pass only the item and a few stable callbacks to it.

```jsx
const Row = memo(function Row({ item, onPress }) {
  return (
    <Pressable onPress={() => onPress(item.id)}>
      <Text>{item.title}</Text>
    </Pressable>
  );
});

function Feed({ items }) {
  const onPress = useCallback((id) => openItem(id), []);
  return (
    <FlatList
      data={items}
      keyExtractor={(item) => item.id}
      renderItem={({ item }) => <Row item={item} onPress={onPress} />}
    />
  );
}
```

## 53: How do you migrate from FlatList to FlashList?

Replace the import and the component name, keep data, keyExtractor and renderItem, and remove the old getItemLayout. In FlashList v2, estimatedItemSize is no longer required, because the list measures its rows itself. Check for code that depends on specific FlatList internals, such as ref methods like scrollToIndex, which FlashList supports with its own API.

## 54: What is the React Compiler and what does it change?

The React Compiler is a build-time tool that analyzes components and automatically adds memoization where it is safe. It reduces the need for manual useMemo, useCallback and React.memo in many cases. It works on React components and hooks that follow the rules of React. You enable it through the Babel plugin or your framework's config.

## 55: How do you enable the React Compiler in a React Native project?

Install the compiler plugin and add it to the Babel config. In Expo projects it can also be turned on through the app config. The plugin must run before other transforms that change component code.

```js
// babel.config.js
module.exports = {
  presets: ["module:@react-native/babel-preset"],
  plugins: ["babel-plugin-react-compiler"],
};
```

## 56: What are the limits of the React Compiler?

It only optimizes code that follows React's rules, such as not mutating props or state during render. Code that breaks those rules is skipped or can behave differently. Keep the compiler's lint rules on, and still measure. It does not fix slow native layout, big images, or work that belongs in an effect.

## 57: What is the difference between startTransition and useDeferredValue?

startTransition marks a state update as non-urgent, so React can keep the UI responsive while it renders the new result. useDeferredValue gives you a delayed copy of a value, so a heavy part of the screen can update after a fast part. Use startTransition for filtering or tab switching, and useDeferredValue for a search input that drives a large list.

```jsx
const [query, setQuery] = useState("");
const deferredQuery = useDeferredValue(query);
const results = useMemo(
  () => filterItems(allItems, deferredQuery),
  [allItems, deferredQuery],
);
```

## 58: Why does state placed too high cause slow screens?

When a state value lives in a parent, every change re-renders the whole subtree below it, including components that don't use the value. Move state down to the component that needs it, or split the subtree so the stable parts are memoized. This is one of the most common causes of slow typing in forms.

## 59: How does context affect re-renders?

Every component that reads a context re-renders when its value changes, even if it only uses one field. A context that holds a large object changes often and fans out work. Split contexts by update frequency, or use a store library with selectors so each component subscribes only to the slice it reads.

## 60: How do selectors help with state libraries?

A selector picks a small part of the store, and the component only re-renders when that part changes. With Zustand you write useStore((s) => s.cartCount). With Redux Toolkit you use useSelector with a memoized selector. Selecting whole objects causes re-renders on unrelated updates.

```jsx
// Zustand
const cartCount = useCartStore((state) => state.items.length);
```

## 61: What is Reanimated and why is it used for animations?

Reanimated is a library for animations that run on the UI thread through worklets. Animation values are shared values, and their updates don't need to cross the JavaScript thread on every frame. It is the usual choice for gesture-driven and complex animations. Reanimated 4 is built on top of the react-native-worklets package and needs the New Architecture.

## 62: What is a worklet?

A worklet is a JavaScript function marked for execution on the UI thread. Reanimated compiles it with a Babel plugin, and the function runs in a separate runtime, so it doesn't wait for the JavaScript thread. You mark a function with the 'worklet' directive or by using it in Reanimated hooks.

```js
import {
  useSharedValue,
  useAnimatedStyle,
  withSpring,
} from "react-native-reanimated";

function Card() {
  const scale = useSharedValue(1);
  const style = useAnimatedStyle(() => ({
    transform: [{ scale: scale.value }],
  }));
  return <Animated.View style={style} />;
}
```

## 63: When should you use runOnJS?

Worklets run on the UI thread, so they can't call most JavaScript functions directly. runOnJS(fn)(args) schedules a call on the JavaScript thread. Use it sparingly, because each call crosses threads. Setting React state from a gesture callback on every frame is a common mistake.

## 64: What is runOnUI?

runOnUI runs a worklet on the UI thread from the JavaScript thread. It is useful when you need to start an animation or update a shared value from a normal event handler. It is the reverse of runOnJS.

## 65: Why do gesture callbacks often run on the UI thread?

React Native Gesture Handler processes touches on the native side and runs gesture callbacks as worklets when you use the Reanimated integration. Pan and pinch updates then move shared values without waiting for JavaScript. Keep gesture handlers light, and send only the final result to JavaScript.

## 66: How does expo-image help with list performance?

expo-image decodes and caches images natively, offers placeholders and transitions, and can recycle image views with a recyclingKey in lists. It also supports cache control through cachePolicy. Compared with the built-in Image in long lists, this usually means fewer decode spikes and less flicker when rows reappear.

## 67: What image sizes should you request from the server?

Ask for the size the screen needs, times the device pixel ratio. A 120 point wide image on a 3x screen needs about 360 pixels. A CDN or image service can resize on request. Don't download a 4000 pixel photo to show a small avatar.

## 68: Why do shadows and blur effects cost performance?

Shadows, blur views, and rounded corners with clipping force the native renderer to do extra compositing work. On Android, large elevation values and overlapping translucent views increase overdraw. Use them sparingly on list rows, and prefer a single background layer over many overlapping layers.

## 69: How do you avoid blocking the JavaScript thread with heavy work?

Move heavy computation out of render and out of event handlers. Do it in smaller chunks, schedule it after an interaction with InteractionManager.runAfterInteractions, or move it to native code or a worker library. Hermes runs JS on one thread, so you can't rely on background threads for plain JavaScript code.

```js
import { InteractionManager } from "react-native";

InteractionManager.runAfterInteractions(() => {
  buildSearchIndex(products);
});
```

## 70: What is the difference between useEffect and useLayoutEffect for performance?

useEffect runs after the screen is painted, so it doesn't block the first frame. useLayoutEffect runs before paint and can delay the frame if it does heavy work. Use useLayoutEffect only for measuring layout that must be correct before the first paint.

## 71: How do you lazy load a screen with React Navigation?

Wrap the screen component in React.lazy and Suspense, or use the navigator's lazy option. The screen code is then loaded and mounted only when needed. This reduces startup time when a navigator contains many screens. Show a small fallback while the screen loads.

```jsx
const SettingsScreen = lazy(() => import("./screens/SettingsScreen"));
```

## 72: Why should you use a native stack navigator?

createNativeStackNavigator uses the platform's own navigation controller, so transitions and back gestures run natively. The stack navigator in JavaScript is slower on older devices. The native option works well with react-native-screens, which can also detach inactive screens from the view tree.

## 73: What does freezing inactive screens do?

With react-native-screens, inactive screens in a stack can be detached from the native hierarchy. That reduces the number of views the device draws and the layout work it does. In React Navigation this is opt-in through the freezeOnBlur screen option, so turn it on for stacks with heavy screens that stay mounted in the background.

```jsx
<Stack.Navigator screenOptions={{ freezeOnBlur: true }}>
  <Stack.Screen name="Feed" component={Feed} />
</Stack.Navigator>
```

## 74: How can you reduce bundle size in a React Native app?

Remove unused dependencies, import only what you need from large packages, and load rarely used screens lazily. Use inlineRequires to defer module work. Check the output with a bundle analyzer, such as react-native-bundle-visualizer, to see which modules are largest.

## 75: Why do barrel files increase bundle size?

A barrel file (index.js that re-exports many modules) can pull in code you never use, depending on how the bundler handles side effects. Import from the specific file path when a library is large. Check whether the library supports tree shaking through its package.json sideEffects field.

## 76: How do you profile re-renders in React Native DevTools?

Open the Profiler panel, start a recording, perform the slow action, and stop it. The flame chart shows which components rendered and how long each took, and the "why did this render" details show which props or state changed. Components that render often with the same output are the first candidates for memo or moving state down.

## 77: What does the Performance panel in React Native DevTools show?

It records a timeline of JavaScript execution, frames, and user events in a profiling build. Long tasks on the JavaScript thread appear as blocks, and dropped frames are flagged. Use it to match a janky frame to the JavaScript code that ran during it.

## 78: How do you record a JavaScript CPU profile with Hermes?

Open React Native DevTools, go to the Profiler or Performance tab, and record while you run the slow flow. Hermes sampling profiling gives you the call stacks of JavaScript functions over time. Run the test in a profiling-enabled build, because a debug build distorts the numbers.

## 79: What is a heap snapshot and when do you take one?

A heap snapshot is a copy of the JavaScript heap at one moment, listing objects and what keeps them alive. Take one before and after navigating to a screen and back. If the object count keeps growing, something is holding references, which usually means a leak.

## 80: How do you find a memory leak in practice?

Repeat the same action, such as opening and closing a screen, a dozen times. Take heap snapshots and compare them, looking for objects whose count keeps rising, such as listeners or large arrays. Then check the component or effect that creates them and verify that its cleanup runs.

## 81: What are the most common memory leak causes in React Native apps?

Event listeners and subscriptions that are not removed, timers that keep running after unmount, WebSocket connections left open, and closures that capture large state. Module-level caches that grow without a limit also leak. Check each one for a matching cleanup in the same component or module.

## 82: Why is Android more likely to kill an app under memory pressure?

Android devices often have less RAM than iOS devices of the same era, and the system can reclaim memory from background apps. A large image cache, big native buffers, or a leaked Activity can push the app over its limit. The app is then killed, which looks like a crash or a cold start to the user.

## 83: What does ProGuard or R8 do for a release build?

R8 shrinks, optimizes and obfuscates Java and Kotlin code on Android. It removes unused classes and methods, which reduces the APK or AAB size and can shorten startup. Keep its rules for libraries that use reflection, and test the release build after enabling it.

## 84: How do you check the release configuration on iOS?

Build with the Release configuration in Xcode, which turns on optimizations and strips debug symbols. Archive the app for testing with a profile or an ad hoc distribution. Verify that `__DEV__` is false in that build, and that the JavaScript bundle is loaded from the app bundle, not from Metro.

## 85: How do you know a bundle is using Hermes bytecode?

The bytecode file is part of the app package, and the app loads it on launch. In development the bundle comes from Metro as source. If you compare the bundle size of a release build against the JavaScript source, the bytecode file is much smaller and loads faster. Confirm with the build log that the Hermes compiler step ran.

## 86: What is Expo prebuild and how does it affect performance work?

expo prebuild generates the native android and ios folders from your Expo config and config plugins. It is part of Continuous Native Generation. The native projects are created in the build step, so native settings like ProGuard or the iOS deployment target should be set through app config or config plugins.

## 87: What does EAS Build do for performance testing?

EAS Build creates release binaries in the cloud with consistent toolchains. You can build a production profile for profiling, and a preview profile for internal testing. Consistent builds make it easier to compare results between releases.

## 88: What does EAS Update change for performance?

EAS Update delivers JavaScript and asset changes to installed apps without a store release. It helps you ship performance fixes quickly. Changes to native code still need a new binary. Check that the runtime version matches before publishing, so an old binary doesn't load an incompatible bundle.

## 89: When should you use MMKV instead of AsyncStorage?

Use react-native-mmkv for frequent or synchronous reads and writes, such as user settings or small caches. It is built on JSI and runs without async bridge calls. AsyncStorage is asynchronous and is fine for infrequent, larger data. Measure both in your app before you switch.

```js
import { MMKV } from "react-native-mmkv";

const storage = new MMKV();
storage.set("theme", "dark");
const theme = storage.getString("theme");
```

## 90: When should you use SQLite instead of a key-value store?

Use SQLite when you need queries, joins, indexes, or large datasets, such as an offline list with search. With Expo, expo-sqlite is the usual choice. Index the columns used in filters, and run large writes inside a transaction to avoid many small disk operations.

## 91: How does a data fetching library improve performance?

Libraries such as TanStack Query cache responses, deduplicate identical requests, and return cached data while revalidating. The screen shows content immediately when the user returns to it. Set staleTime so cached data is reused instead of refetched on every mount.

## 92: How should you implement infinite scrolling efficiently?

Use onEndReached with a sensible onEndReachedThreshold, such as 0.5, and guard against duplicate requests while one is in flight. Append pages to the data array instead of replacing it, and keep keys stable. Avoid loading the next page before the user gets close to the end.

```jsx
<FlatList
  data={items}
  keyExtractor={(item) => item.id}
  renderItem={renderItem}
  onEndReached={() => {
    if (!loadingRef.current && hasMore) loadNextPage();
  }}
  onEndReachedThreshold={0.5}
/>
```

## 93: How do you debounce search input?

Wait a short time after the last keystroke before running the search. A debounce cuts the number of list updates and network calls. Combine it with useDeferredValue or a transition so typing stays responsive while results update.

```jsx
function useDebouncedValue(value, delay = 300) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);
  return debounced;
}
```

## 94: Why can a controlled TextInput make typing slow?

A controlled input updates React state on every keystroke. If the state change re-renders a large screen, each character costs a full render. Keep the input's state in a small component, and move the heavy list below it into a memoized component that doesn't depend on the text.

## 95: How do you measure how long a screen takes to render?

Use performance.now() around the state update that shows the content, or log the time from navigation start to the first useEffect after data arrives. Keep the measurement in a development or profiling build, and remove it before release. Compare the result with the platform profiler, which also counts native work.

```js
const start = performance.now();
// ...load and render the screen
useEffect(() => {
  console.log("First content in", Math.round(performance.now() - start), "ms");
}, []);
```

## 96: When should you use a WebView?

Use WebView for content that is already a web page, such as help articles or embedded checkouts. A WebView runs its own rendering engine and adds memory use. For native screens, build with native components instead. Limit the number of WebViews on screen at one time.

## 97: How do you keep video and maps from hurting list performance?

Don't put video players or map views inside list rows unless required. If you must, render a static thumbnail and mount the player only when the row is selected or visible. Maps and video are heavy native views, so each one adds memory and layout work.

## 98: What is removeClippedSubviews and when does it help?

removeClippedSubviews is a FlatList and ScrollView prop that detaches off-screen views from the native hierarchy. On Android it can help long lists with many complex rows. Test it carefully, because views that are detached can show visual glitches with animations and some native components.

## 99: How do you avoid slow navigation transitions?

Keep the screen you navigate to light at mount time. Load heavy data after the transition, for example with InteractionManager.runAfterInteractions or a loading state. Make sure the header and the first frame render without waiting for network calls.

## 100: How would you approach a slow screen as a whole?

First reproduce the slowness in a release build on a low-end device. Use the Perf Monitor to tell whether JS or UI is the bottleneck, then profile the matching thread. Fix the largest cost first, such as re-renders, a heavy list, or big images. Measure again, and keep a simple before and after number for the change.

# Advanced Questions (101-150)

## 101: How does Fabric's render pipeline differ from the legacy renderer?

In the legacy renderer, React produced a JSON-serialized list of UI operations that crossed the bridge, and layout ran on the native side later. Fabric builds a shadow tree in C++ that both JavaScript and native code can read. Layout and commit happen in C++ with a synchronous path when React needs it, so layout effects and measurements no longer require a bridge round trip.

## 102: What does synchronous commit mean in Fabric, and why does it matter?

Fabric can commit a React update to the native view tree on the same frame it was computed, instead of waiting for a queued bridge message. This allows useLayoutEffect measurements and native events to line up with the rendered state. The cost is that a slow commit blocks the frame, so keep commit-time work small.

## 103: How do you measure a view synchronously in Fabric?

Use the ref's measure methods inside a layout effect or an event handler. In the New Architecture the measurement reads the shadow tree directly. Older code used UIManager.measure with callbacks, which still works but is not needed for new code.

```jsx
const ref = useRef(null);
useLayoutEffect(() => {
  ref.current?.measure((x, y, width, height) => {
    setHeight(height);
  });
}, []);
```

## 104: What is codegen and why does it matter for performance?

Codegen reads a typed spec written in TypeScript or Flow and generates C++ and native glue code for TurboModules and Fabric components. Generated code avoids hand-written serialization and reflection, so calls are typed and fast. Mismatched specs cause build errors instead of runtime failures.

## 105: How does a TurboModule get loaded?

JavaScript requests it through TurboModuleRegistry.getEnforcing or get. The runtime creates the native object on first request and gives JavaScript a JSI host object. Modules that are never requested are never created, which reduces startup time compared with the legacy eager initialization.

## 106: What is the cost of a synchronous TurboModule method?

A synchronous method blocks the JavaScript thread until the native code returns. It is fast for short calls such as reading a cached value. A slow native call, such as file IO, blocks the JS thread and the frames that depend on it. Use async methods for anything that may take more than a few milliseconds.

## 107: How does the interop layer help old native modules?

Bridgeless mode lets legacy native modules run through an interop layer that wraps them as TurboModules. The wrappers handle the old method signatures and callbacks. This keeps old apps working, but the wrapper adds overhead, so migrating a hot module to a TurboModule gives a real gain.

## 108: What was expensive about the legacy bridge message queue?

Each call was serialized to JSON, queued, and dispatched in a batch on a timer. Large payloads, such as image data or long lists of props, added serialization time on both sides. Many small calls per frame caused latency spikes. The bridge also made synchronous reads impossible, so JavaScript waited for async callbacks.

## 109: What is a JSI HostObject?

A HostObject is a C++ class that exposes properties and methods to JavaScript through JSI. JavaScript sees it as a normal object, but its calls run in C++. A library can keep state in C++ and let JavaScript read or update it without copying the data across the boundary.

## 110: How does JSI avoid copying data?

JSI passes values as references to the JavaScript heap or as native objects, not as serialized JSON. Large binary data can be shared through an ArrayBuffer without a copy. This is why MMKV and similar libraries can read values synchronously in microseconds.

## 111: What does Hermes do with bytecode at runtime?

Hermes executes the precompiled bytecode with its interpreter, and it can compile functions on the fly when needed. Bytecode skips the parse step, which saves time on cold start. Hermes V1 is the default in current releases, and it changes the runtime internals used by the interpreter. Check the release notes when you upgrade, because engine changes can shift the performance profile.

## 112: What affects Hermes garbage collection pauses?

Heap size, the number of live objects, and the allocation rate determine how often the garbage collector runs and how long it pauses the JS thread. Creating many short-lived objects in a render loop increases pauses. Keep large data structures out of hot paths, and reuse arrays or objects where that is clear and safe.

## 113: What is a worklet runtime?

Reanimated creates a separate JavaScript runtime for worklets on the UI thread. Worklets run in that runtime and read shared values directly from native memory. Closures are copied into the worklet runtime, so captured values must be serializable and small. Capturing large objects or class instances in a worklet is a common cause of slow gestures.

## 114: Why can an animation stutter when the JavaScript thread is idle?

If the animation depends on a shared value that is updated from JavaScript, each update crosses threads. Some props may also be animated on the JavaScript thread if they can't run natively. Check whether the animation uses a worklet with useAnimatedStyle, and whether it touches layout props that force a native layout pass on each frame.

## 115: How does a frame get built on Android and iOS?

Android uses Choreographer to schedule the frame, and the UI thread runs layout and draw. iOS uses CADisplayLink to drive the main thread. In both cases the work for each frame must finish within the vsync interval, usually 16.7 ms at 60 Hz or 8.3 ms at 120 Hz. Missing that window shows up as a dropped frame.

## 116: Why does a 120 Hz device make performance problems more visible?

The frame budget drops to about 8.3 ms. Work that fit in 16 ms on a 60 Hz screen now causes dropped frames. High refresh rate devices expose slow renders in lists and animations that looked smooth before. Test on 120 Hz devices if your users have them.

## 117: How do layout passes cost time in Yoga?

Yoga computes flexbox layout in C++ and runs when a layout-affecting prop changes or when children are added. Each pass visits the subtree that changed, so a change at the top of a deep tree is expensive. Keep layout stable during animations, and avoid changing sizes on every scroll event.

## 118: What is layout thrashing and how do you avoid it?

Layout thrashing happens when code reads a layout value, then writes a style, then reads again, which forces repeated layout passes. In React Native, calling measure in a loop while updating state in each iteration has the same effect. Batch the reads, then do the writes once.

## 119: What is overdraw and why does it matter on Android?

Overdraw happens when the GPU draws the same pixel several times, for example when a translucent view sits on top of an opaque background. It costs fill rate and battery. Remove unnecessary background colors on containers, and avoid stacking translucent layers on large areas.

## 120: How do you reduce work in a scroll handler?

Use onScroll with scrollEventThrottle set to a value such as 16 for 60 frames per second, or read the position on the UI thread with Reanimated. Avoid calling setState on every scroll event, because each state update re-renders the screen. Store the position in a shared value or a ref when you only need it for an animation.

## 121: What happens when a list item triggers a state update during scroll?

The item re-renders while the list is also rendering new rows, which competes for the JS thread. Each update can drop a frame. Move the update into a memoized child, use a ref for values that don't affect the render, or defer the update until scrolling stops.

## 122: How do you investigate memory growth on Android?

Use Android Studio's memory profiler or Perfetto to track native memory, bitmaps, and Java heap use over time. Repeat the flow that leaks, then compare allocations. Separate JS heap growth, which shows in React Native DevTools, from native memory growth, which shows in the platform tools.

## 123: How do you investigate memory growth on iOS?

Use Xcode Instruments with the Allocations and Leaks templates. Repeat the flow and look for objects that grow without bound. Images held in decoded form are a common cause. Compare the JS heap in React Native DevTools with the native footprint in Instruments.

## 124: How do you keep a Reanimated animation from restarting on each render?

Keep the shared value and the animated style stable, and don't recreate worklets with new closures on every render. Define the shared value with useSharedValue, and change it in an event handler or effect. Recreating the animation config each render restarts the animation.

## 125: What is the risk of performing an expensive operation in useAnimatedStyle?

The function runs on the UI thread on every frame. A slow computation there drops frames directly, and a function that reads React state can't run on the UI thread at all. Keep style functions to simple math on shared values, and precompute anything else in JavaScript before the animation starts.

## 126: How does Hermes affect app size?

Bytecode files are often similar in size to the JavaScript source, and minification removes names and whitespace. The app size depends on the bundle, the native libraries, and the assets. Large native SDKs usually weigh more than the JavaScript bundle. Measure the final app with the store size report.

## 127: What is a RAM bundle and is it still useful?

A RAM bundle split the JavaScript into modules that load on demand, which reduced memory and startup time on Android in the past. Hermes bytecode and inlineRequires now cover most of the same needs, so you should measure before adopting old RAM bundle guides. Check the current docs for your version.

## 128: How do you split code in React Native?

Use dynamic import() with React.lazy for screens and heavy features, and confirm that your Metro setup loads them on demand. Keep feature modules independent so the first screen only loads what it needs. Check the result with the bundle analyzer and the startup profile.

## 129: How would you design a performance budget for a React Native app?

Pick targets such as cold start under two seconds on a reference low-end device, frame drops under a small percentage during scroll, and a bundle size limit. Record numbers for each release in CI or a dashboard. Fail the build when a budget is exceeded, so regressions show up early.

## 130: How do you run performance tests in CI?

Run a release build on a device farm or emulator, drive the screens with Maestro or Detox, and capture frame or startup numbers from the platform tools. Keep the environment stable, and compare results against a baseline from the same device. Treat the numbers as trends, since device variance is high.

## 131: What is Sentry or another performance monitoring tool good for?

It records real user timing data, such as cold start and screen load, across devices and OS versions. This shows which devices or regions are slow, which lab tests miss. Use it with release builds and sample traces to keep overhead low.

## 132: How do you handle large lists with complex items at scale?

Use FlashList or a virtualized list with memoized rows, keep row layouts simple, and load images at the right size. Avoid deep nesting and heavy shadows in rows. Paginate the data and keep only a window of items in memory, so the data array itself doesn't grow without limit.

## 133: What is the cost of many context providers at the root?

Each provider can add a level to the component tree, and any change to a provider's value re-renders its consumers. A root provider that changes often can cause large re-render waves. Split providers by how often they change, and keep fast-changing state local.

## 134: How do you debug a slow JavaScript thread that is only slow on Android?

Reproduce it in a release build on a low-end Android device, then capture a Perfetto trace and a Hermes CPU profile. Compare the JS time per frame with the UI time per frame. Look for work that scales with data size, such as sorting or mapping large arrays in render.

## 135: What does the Hermes sampling profiler measure?

It samples the JavaScript call stack at a set interval and records how often each function appears. It shows where CPU time goes, but it doesn't show native time. Use it together with the platform profiler to see the full cost of an operation.

## 136: How do you detect unnecessary re-renders automatically in development?

Use why-did-you-render or React DevTools' highlight updates feature to flag components that render with equal props. The results point to memo or state placement issues. Turn these tools off in production builds, because they add overhead.

## 137: What is the role of native modules in performance?

Native modules are the right place for heavy work such as image processing, crypto, or large file IO, because they can use native threads. The result is returned to JavaScript as a promise. Pass compact data, such as a file path or a typed array, instead of serializing big JSON.

## 138: How do you move heavy work off the JS thread?

Use a native module or a library that runs work on a native thread, such as an image processing or database library. Some libraries support worker-style APIs built on TurboModules or JSI. Plain JavaScript workers are not a standard option in React Native, so don't rely on them.

## 139: Why can an unbounded in-memory cache cause performance problems?

A cache that never evicts keeps every item, which grows memory and slows garbage collection. Set a size limit and use least recently used eviction. Store large binary data on disk rather than in the JavaScript heap.

## 140: How do you choose between Reanimated and the built-in Animated API?

Use Animated for simple, one-off animations where useNativeDriver covers the props you need. Use Reanimated for gesture-driven, interruptible, or layout animations that need to run on the UI thread. Reanimated requires the New Architecture and a Babel plugin, so account for that in the project setup.

## 141: What does Expo's development build do for native module performance testing?

It lets you test the same native module versions you ship, with your app config and config plugins applied. Expo Go uses a fixed set of modules, which can differ from your production build. Profiling in a development build is closer to production than Expo Go, but still measure in a release build.

## 142: How should you handle a slow startup caused by a native SDK?

Initialize large SDKs, such as analytics or crash reporting, after the first frame or in the background. Check whether the SDK starts threads or network calls at launch. Delay non-critical setup until after the first screen renders, and measure the effect with the startup trace.

## 143: What is the trade-off between preloading data and lazy loading?

Preloading gives faster navigation but costs startup time and memory. Lazy loading keeps startup small but can show a loading state on the first visit. Preload the data the first screen needs, and lazy load everything else. Decide per screen using real usage data.

## 144: How do you handle images in a feed that scroll quickly on Android?

Use expo-image or a similar cached image component with a placeholder and a recyclingKey. Request images at the displayed size, and avoid loading the full resolution. Watch native memory, because decoded bitmaps can fill memory fast when many large images load at once.

## 145: What is a common cause of jank when a modal opens?

The modal mounts a large tree at once, and the navigation transition runs during the same frame. Render the modal content after the transition with InteractionManager or a deferred state, and keep its first render light. Use the native modal presentation when available.

## 146: How would you debug a feature that is slow only in production?

Check for differences between development and production, such as `__DEV__` branches, console calls, and debug-only libraries. Reproduce with a production build that has profiling enabled. Compare the Hermes bytecode build with the source build, and check the data size, because production data is often much larger than test data.

## 147: What do you do when a fix for one slow screen makes another screen slower?

Shared components, providers, and stores are the usual cause. Measure both screens before and after the change, and look for a shared hook or context that now re-renders more. Split the shared piece so each screen gets only what it needs.

## 148: When is a JavaScript library the wrong choice for a performance problem?

When the work is native by nature, such as video decoding, image processing, or a database scan of large files. Moving that work to a native module or a platform API is often faster and more predictable. Use JavaScript for orchestration, not for pixel or byte processing.

## 149: How do you explain the New Architecture to a product team?

The New Architecture removes the asynchronous bridge, so JavaScript and native code can talk directly and synchronously when needed. Screens can render and measure with fewer round trips, and native modules load only when used. The benefit depends on the app, so the team should measure the same flows before and after the upgrade.

## 150: How would you lead a performance improvement effort for a large React Native app?

Start with a baseline: cold start, screen load times, frame drops, memory, and bundle size, measured on a low-end device in a release build. Fix the largest, most common costs first, such as lists, re-renders, and images. Add budgets and automated checks so regressions are caught in CI, and review the numbers with the team each release.
