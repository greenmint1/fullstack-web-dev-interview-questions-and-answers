# Cross-Browser Compatibility and Polyfills Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers cover the main browser engines (Blink, Gecko and WebKit), the Baseline feature status, browserslist, Babel's preset-env with core-js 3, CSS feature queries, and how to test on real devices.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What does cross-browser compatibility mean?](#1-what-does-cross-browser-compatibility-mean)
- [2: Why do browsers behave differently?](#2-why-do-browsers-behave-differently)
- [3: Which browser engines are the main ones?](#3-which-browser-engines-are-the-main-ones)
- [4: What is a polyfill?](#4-what-is-a-polyfill)
- [5: What is a transpiler?](#5-what-is-a-transpiler)
- [6: What is the difference between a polyfill and a transpiler?](#6-what-is-the-difference-between-a-polyfill-and-a-transpiler)
- [7: What is a shim?](#7-what-is-a-shim)
- [8: What is Baseline?](#8-what-is-baseline)
- [9: What does "newly available" mean in Baseline?](#9-what-does-newly-available-mean-in-baseline)
- [10: What is browserslist?](#10-what-is-browserslist)
- [11: Where do you put a browserslist config?](#11-where-do-you-put-a-browserslist-config)
- [12: What does the "defaults" query mean in browserslist?](#12-what-does-the-defaults-query-mean-in-browserslist)
- [13: What is feature detection?](#13-what-is-feature-detection)
- [14: How do you feature detect a JavaScript API?](#14-how-do-you-feature-detect-a-javascript-api)
- [15: What is an @supports rule?](#15-what-is-an-supports-rule)
- [16: How do you check for a CSS selector with @supports?](#16-how-do-you-check-for-a-css-selector-with-supports)
- [17: How do you check CSS support in JavaScript?](#17-how-do-you-check-css-support-in-javascript)
- [18: What is progressive enhancement?](#18-what-is-progressive-enhancement)
- [19: What is graceful degradation?](#19-what-is-graceful-degradation)
- [20: What is a vendor prefix?](#20-what-is-a-vendor-prefix)
- [21: What is Autoprefixer?](#21-what-is-autoprefixer)
- [22: How do you set up Autoprefixer?](#22-how-do-you-set-up-autoprefixer)
- [23: What is core-js?](#23-what-is-core-js)
- [24: What is Babel?](#24-what-is-babel)
- [25: What is @babel/preset-env?](#25-what-is-babelpreset-env)
- [26: How do you configure @babel/preset-env?](#26-how-do-you-configure-babelpreset-env)
- [27: What does the useBuiltIns option do?](#27-what-does-the-usebuiltins-option-do)
- [28: What does the corejs option do?](#28-what-does-the-corejs-option-do)
- [29: Why should you test on real devices?](#29-why-should-you-test-on-real-devices)
- [30: What is the difference between a device emulator and a real device?](#30-what-is-the-difference-between-a-device-emulator-and-a-real-device)
- [31: What is Can I Use?](#31-what-is-can-i-use)
- [32: What is MDN browser-compat-data?](#32-what-is-mdn-browser-compat-data)
- [33: Why should you not rely on the user agent string to find features?](#33-why-should-you-not-rely-on-the-user-agent-string-to-find-features)
- [34: Which engine does Safari use?](#34-which-engine-does-safari-use)
- [35: How do you serve modern code only to modern browsers?](#35-how-do-you-serve-modern-code-only-to-modern-browsers)
- [36: What is a quirks mode?](#36-what-is-a-quirks-mode)
- [37: What is normalize.css or a CSS reset?](#37-what-is-normalizecss-or-a-css-reset)
- [38: What is the 100vh problem on mobile Safari?](#38-what-is-the-100vh-problem-on-mobile-safari)
- [39: What does dvh mean?](#39-what-does-dvh-mean)
- [40: Why do you write the fallback declaration before the modern one?](#40-why-do-you-write-the-fallback-declaration-before-the-modern-one)
- [41: What is a polyfill for the fetch API?](#41-what-is-a-polyfill-for-the-fetch-api)
- [42: How do you check whether a browser supports the Intersection Observer API?](#42-how-do-you-check-whether-a-browser-supports-the-intersection-observer-api)
- [43: What is a browser-specific bug?](#43-what-is-a-browser-specific-bug)
- [44: What is the difference between Chrome and Chromium?](#44-what-is-the-difference-between-chrome-and-chromium)
- [45: What does the update-browserslist-db command do?](#45-what-does-the-update-browserslist-db-command-do)
- [46: Why should you not ship every polyfill to every user?](#46-why-should-you-not-ship-every-polyfill-to-every-user)
- [47: What is the passive option for event listeners?](#47-what-is-the-passive-option-for-event-listeners)
- [48: How do you check whether a browser supports the passive option?](#48-how-do-you-check-whether-a-browser-supports-the-passive-option)
- [49: What is a feature that Safari lacked for a long time but is now supported?](#49-what-is-a-feature-that-safari-lacked-for-a-long-time-but-is-now-supported)
- [50: What is the difference between a polyfill and a fallback?](#50-what-is-the-difference-between-a-polyfill-and-a-fallback)

### Moderate Questions (51-100)

- [51: How do targets change the output of @babel/preset-env?](#51-how-do-targets-change-the-output-of-babelpreset-env)
- [52: What does useBuiltIns usage add to the output?](#52-what-does-usebuiltins-usage-add-to-the-output)
- [53: How does useBuiltIns entry differ from usage?](#53-how-does-usebuiltins-entry-differ-from-usage)
- [54: Why does usage sometimes miss a polyfill?](#54-why-does-usage-sometimes-miss-a-polyfill)
- [55: What is @babel/plugin-transform-runtime?](#55-what-is-babelplugin-transform-runtime)
- [56: Why should a library avoid global polyfills?](#56-why-should-a-library-avoid-global-polyfills)
- [57: What does the bugfixes option in preset-env do?](#57-what-does-the-bugfixes-option-in-preset-env-do)
- [58: What does modules false do in preset-env?](#58-what-does-modules-false-do-in-preset-env)
- [59: How do you load a polyfill only when it is needed?](#59-how-do-you-load-a-polyfill-only-when-it-is-needed)
- [60: Why is loading polyfill.io from a public CDN risky?](#60-why-is-loading-polyfillio-from-a-public-cdn-risky)
- [61: What is Subresource Integrity?](#61-what-is-subresource-integrity)
- [62: What are the risks of patching built-in prototypes?](#62-what-are-the-risks-of-patching-built-in-prototypes)
- [63: How does Autoprefixer use browserslist?](#63-how-does-autoprefixer-use-browserslist)
- [64: How do you write a flex fallback with @supports for grid?](#64-how-do-you-write-a-flex-fallback-with-supports-for-grid)
- [65: Why is feature detection better than browser sniffing?](#65-why-is-feature-detection-better-than-browser-sniffing)
- [66: When should you use @supports instead of JavaScript detection?](#66-when-should-you-use-supports-instead-of-javascript-detection)
- [67: How do you handle a feature that exists but does not work correctly?](#67-how-do-you-handle-a-feature-that-exists-but-does-not-work-correctly)
- [68: How do you feature detect a Date format that some Safari versions fail to parse?](#68-how-do-you-feature-detect-a-date-format-that-some-safari-versions-fail-to-parse)
- [69: What is a common iOS Safari quirk with fixed-position elements?](#69-what-is-a-common-ios-safari-quirk-with-fixed-position-elements)
- [70: How does Safari handle audio and video autoplay?](#70-how-does-safari-handle-audio-and-video-autoplay)
- [71: How do you handle the 100vh problem in CSS?](#71-how-do-you-handle-the-100vh-problem-in-css)
- [72: Why does Safari's Intelligent Tracking Prevention matter for app state?](#72-why-does-safaris-intelligent-tracking-prevention-matter-for-app-state)
- [73: How do you test a CSS feature in every target browser?](#73-how-do-you-test-a-css-feature-in-every-target-browser)
- [74: How do you run tests in Firefox and Safari with Playwright?](#74-how-do-you-run-tests-in-firefox-and-safari-with-playwright)
- [75: Is Playwright WebKit the same as Safari?](#75-is-playwright-webkit-the-same-as-safari)
- [76: What are cloud device labs?](#76-what-are-cloud-device-labs)
- [77: How do you choose which browsers and devices to test?](#77-how-do-you-choose-which-browsers-and-devices-to-test)
- [78: How do you see which browsers your build targets?](#78-how-do-you-see-which-browsers-your-build-targets)
- [79: What is eslint-plugin-compat?](#79-what-is-eslint-plugin-compat)
- [80: How do you choose the esbuild target?](#80-how-do-you-choose-the-esbuild-target)
- [81: What is the trade-off of a narrow browser target?](#81-what-is-the-trade-off-of-a-narrow-browser-target)
- [82: What is the trade-off of a wide browser target?](#82-what-is-the-trade-off-of-a-wide-browser-target)
- [83: Why should you check your analytics for browser versions?](#83-why-should-you-check-your-analytics-for-browser-versions)
- [84: How do you track errors by browser in production?](#84-how-do-you-track-errors-by-browser-in-production)
- [85: Why does the same CSS render differently in Firefox and Chrome?](#85-why-does-the-same-css-render-differently-in-firefox-and-chrome)
- [86: How do you fix a Safari bug with flex items shrinking too much?](#86-how-do-you-fix-a-safari-bug-with-flex-items-shrinking-too-much)
- [87: What does the color-mix fallback look like?](#87-what-does-the-color-mix-fallback-look-like)
- [88: How do you handle a missing Intl feature?](#88-how-do-you-handle-a-missing-intl-feature)
- [89: What is the difference between checking the feature and checking the result?](#89-what-is-the-difference-between-checking-the-feature-and-checking-the-result)
- [90: How does differential serving work?](#90-how-does-differential-serving-work)
- [91: What is the risk of user agent based serving?](#91-what-is-the-risk-of-user-agent-based-serving)
- [92: How do you measure the cost of polyfills?](#92-how-do-you-measure-the-cost-of-polyfills)
- [93: Why should you not rely on a polyfill to fix a missing CSS feature?](#93-why-should-you-not-rely-on-a-polyfill-to-fix-a-missing-css-feature)
- [94: What is the role of the lang attribute for cross-browser text?](#94-what-is-the-role-of-the-lang-attribute-for-cross-browser-text)
- [95: What does a CSS @property rule do in cross-browser work?](#95-what-does-a-css-property-rule-do-in-cross-browser-work)
- [96: How do you check whether a browser supports the Web Animations API?](#96-how-do-you-check-whether-a-browser-supports-the-web-animations-api)
- [97: Why do some scripts fail only in older Android WebView?](#97-why-do-some-scripts-fail-only-in-older-android-webview)
- [98: How do you handle a user on an unsupported browser?](#98-how-do-you-handle-a-user-on-an-unsupported-browser)
- [99: Why is the reset of default form styles a cross-browser issue?](#99-why-is-the-reset-of-default-form-styles-a-cross-browser-issue)
- [100: What is the difference between a cross-browser bug and a cross-device bug?](#100-what-is-the-difference-between-a-cross-browser-bug-and-a-cross-device-bug)

### Advanced Questions (101-150)

- [101: How does useBuiltIns usage decide which polyfills to add?](#101-how-does-usebuiltins-usage-decide-which-polyfills-to-add)
- [102: What are the limits of static polyfill detection?](#102-what-are-the-limits-of-static-polyfill-detection)
- [103: Why can a polyfill behave differently from the native API?](#103-why-can-a-polyfill-behave-differently-from-the-native-api)
- [104: Why can a polyfill be slower than the native version?](#104-why-can-a-polyfill-be-slower-than-the-native-version)
- [105: What does core-js-compat do?](#105-what-does-core-js-compat-do)
- [106: How do you find out which polyfills end up in your bundle?](#106-how-do-you-find-out-which-polyfills-end-up-in-your-bundle)
- [107: How does regenerator affect bundle size for async code?](#107-how-does-regenerator-affect-bundle-size-for-async-code)
- [108: What is the danger of loose mode in Babel?](#108-what-is-the-danger-of-loose-mode-in-babel)
- [109: How does the order of Babel plugins matter?](#109-how-does-the-order-of-babel-plugins-matter)
- [110: How does Browserslist choose a version for last N versions?](#110-how-does-browserslist-choose-a-version-for-last-n-versions)
- [111: How should you choose a target based on Baseline?](#111-how-should-you-choose-a-target-based-on-baseline)
- [112: What does the web-features package provide?](#112-what-does-the-web-features-package-provide)
- [113: What does the @supports selector function check for complex selectors?](#113-what-does-the-supports-selector-function-check-for-complex-selectors)
- [114: What happens when a custom property is invalid at computed-value time?](#114-what-happens-when-a-custom-property-is-invalid-at-computed-value-time)
- [115: How does CSS error recovery make fallback declarations work?](#115-how-does-css-error-recovery-make-fallback-declarations-work)
- [116: How do you write a fallback for a newer CSS value?](#116-how-do-you-write-a-fallback-for-a-newer-css-value)
- [117: What is the main risk of relying on Autoprefixer's data?](#117-what-is-the-main-risk-of-relying-on-autoprefixers-data)
- [118: Why does every iOS browser use WebKit, and what does that mean?](#118-why-does-every-ios-browser-use-webkit-and-what-does-that-mean)
- [119: How does WebKit's storage policy affect progressive web apps?](#119-how-does-webkits-storage-policy-affect-progressive-web-apps)
- [120: How does a Content Security Policy interact with polyfills?](#120-how-does-a-content-security-policy-interact-with-polyfills)
- [121: Why must polyfills run before the code that depends on them?](#121-why-must-polyfills-run-before-the-code-that-depends-on-them)
- [122: How do you structure a polyfill loader in a React app?](#122-how-do-you-structure-a-polyfill-loader-in-a-react-app)
- [123: How do you polyfill Array.prototype.at correctly?](#123-how-do-you-polyfill-arrayprototypeat-correctly)
- [124: Why is a polyfill for Proxy hard to write?](#124-why-is-a-polyfill-for-proxy-hard-to-write)
- [125: What is the difference between a polyfill and a ponyfill?](#125-what-is-the-difference-between-a-polyfill-and-a-ponyfill)
- [126: What should you consider before adding a large polyfill like Intl or Temporal?](#126-what-should-you-consider-before-adding-a-large-polyfill-like-intl-or-temporal)
- [127: How do you test feature detection and fallback paths?](#127-how-do-you-test-feature-detection-and-fallback-paths)
- [128: How do you write a visual regression test across browsers?](#128-how-do-you-write-a-visual-regression-test-across-browsers)
- [129: How do passive touch listeners change in Chrome and Safari?](#129-how-do-passive-touch-listeners-change-in-chrome-and-safari)
- [130: What are the trade-offs between svh, lvh and dvh?](#130-what-are-the-trade-offs-between-svh-lvh-and-dvh)
- [131: How does the Interop project help cross-browser work?](#131-how-does-the-interop-project-help-cross-browser-work)
- [132: What are web-platform-tests?](#132-what-are-web-platform-tests)
- [133: How do you reproduce a Safari bug from an iPhone?](#133-how-do-you-reproduce-a-safari-bug-from-an-iphone)
- [134: How do you reproduce a Firefox Android bug?](#134-how-do-you-reproduce-a-firefox-android-bug)
- [135: What is a good pattern for a feature flag tied to browser support?](#135-what-is-a-good-pattern-for-a-feature-flag-tied-to-browser-support)
- [136: Why should you avoid testing feature detection with the user agent in unit tests?](#136-why-should-you-avoid-testing-feature-detection-with-the-user-agent-in-unit-tests)
- [137: What is the role of Subresource Integrity in a polyfill CDN?](#137-what-is-the-role-of-subresource-integrity-in-a-polyfill-cdn)
- [138: How do you handle a bug that only appears in one browser version?](#138-how-do-you-handle-a-bug-that-only-appears-in-one-browser-version)
- [139: Why is removing a workaround as important as adding one?](#139-why-is-removing-a-workaround-as-important-as-adding-one)
- [140: How do you plan the removal of IE11 support from an old codebase?](#140-how-do-you-plan-the-removal-of-ie11-support-from-an-old-codebase)
- [141: How does a large polyfill affect the critical rendering path?](#141-how-does-a-large-polyfill-affect-the-critical-rendering-path)
- [142: What is a pitfall of mixing transpiled and native code in one bundle?](#142-what-is-a-pitfall-of-mixing-transpiled-and-native-code-in-one-bundle)
- [143: How do you find duplicate core-js versions in a project?](#143-how-do-you-find-duplicate-core-js-versions-in-a-project)
- [144: How does a polyfill interact with service worker caching?](#144-how-does-a-polyfill-interact-with-service-worker-caching)
- [145: What is a common Safari issue with IndexedDB?](#145-what-is-a-common-safari-issue-with-indexeddb)
- [146: How do you handle the Safari Date issue in a server-rendered app?](#146-how-do-you-handle-the-safari-date-issue-in-a-server-rendered-app)
- [147: How do you debug a layout issue that only shows in one browser?](#147-how-do-you-debug-a-layout-issue-that-only-shows-in-one-browser)
- [148: How do you run a cross-browser smoke test before release?](#148-how-do-you-run-a-cross-browser-smoke-test-before-release)
- [149: What are the trade-offs of differential loading in a large app?](#149-what-are-the-trade-offs-of-differential-loading-in-a-large-app)
- [150: How would you design a cross-browser policy for a new product?](#150-how-would-you-design-a-cross-browser-policy-for-a-new-product)

---

# Easy Questions (1-50)

## 1: What does cross-browser compatibility mean?

It means a website or web app works and looks right in the browsers your users run. Those browsers can differ in which JavaScript APIs, CSS properties and HTML features they support, and in how they handle the same feature. Cross-browser work is about finding those gaps and deciding how to handle them.

## 2: Why do browsers behave differently?

Each browser is built on a rendering and JavaScript engine that moves at its own pace. Standards bodies write the specs, but a feature can ship in one browser months or years before another, or be implemented with small differences. Older devices and operating systems also keep older engine versions for a long time.

## 3: Which browser engines are the main ones?

Blink powers Chrome, Edge, Opera and Samsung Internet. Gecko powers Firefox. WebKit powers Safari. On iOS, every browser, including Chrome and Firefox, must use WebKit under the hood, so iOS behavior often differs from desktop Chrome.

## 4: What is a polyfill?

A polyfill is a piece of code that adds a missing browser feature using JavaScript. For example, if a browser does not have `Array.prototype.at`, a polyfill defines that method so your code can call it. The polyfill only runs when the feature is missing, so modern browsers keep their native version.

## 5: What is a transpiler?

A transpiler converts source code from one syntax to another, usually from newer JavaScript to an older form that older engines can parse. Babel and TypeScript's compiler are common examples. Transpiling changes syntax, such as turning arrow functions into regular functions or optional chaining into longer checks.

## 6: What is the difference between a polyfill and a transpiler?

A transpiler rewrites syntax, while a polyfill adds missing built-in APIs at runtime. Syntax such as `class` fields or `?.` cannot be added by a polyfill, so it needs transpiling. Built-ins such as `Promise`, `Object.entries` or `structuredClone` cannot be expressed as syntax, so they need polyfills.

## 7: What is a shim?

A shim is similar to a polyfill, but the term usually means code that makes an API behave a certain way, often with a different or simpler implementation. A polyfill aims to match the spec exactly. Many people use the two words for the same thing.

## 8: What is Baseline?

Baseline is a set of web platform features that work across the major browsers. A feature is "newly available" when it works in all of Chrome, Edge, Firefox and Safari. After it has been newly available for 30 months, it is "widely available". MDN and web.dev show Baseline status on feature pages.

## 9: What does "newly available" mean in Baseline?

A feature is newly available once all the major browser engines support it with the same behavior. The status is a signal that the feature is safe to use in new projects. Teams often pick a Baseline target, such as "widely available", to decide which features they can use without a fallback.

## 10: What is browserslist?

Browserslist is a shared config tool. You write a list of queries, such as "last 2 versions" or "not dead", and tools like Babel, Autoprefixer, esbuild and PostCSS read that list to decide which browsers to support. Keeping one list means every tool in the build agrees on the targets.

## 11: Where do you put a browserslist config?

You can add a `browserslist` key to `package.json`, or create a `.browserslistrc` file in the project root. Both formats accept one query per line or a list of queries. You can also use environment names, such as `production` and `development`, to set different targets for each build mode.

```json
{
  "browserslist": {
    "production": ["> 0.5%", "last 2 versions", "not dead"],
    "development": ["last 1 chrome version"]
  }
}
```

## 12: What does the "defaults" query mean in browserslist?

The `defaults` query is the default target list used when you do not set one. It is equal to `> 0.5%, last 2 versions, Firefox ESR, not dead`. It is a reasonable starting point, but many teams write their own list so the targets are explicit.

## 13: What is feature detection?

Feature detection checks at runtime whether a browser supports a feature before your code uses it. You test for the feature itself, not the browser name. If the check fails, you run a fallback path or load a polyfill. This is more reliable than checking the browser version.

## 14: How do you feature detect a JavaScript API?

Check whether the global or property exists before you call it. Use `typeof` for globals that might not be defined at all, because `typeof` does not throw for undeclared names.

```js
if ("IntersectionObserver" in window) {
  const observer = new IntersectionObserver(onIntersect);
  observer.observe(element);
} else {
  // Fallback: load the image right away
  loadImage(element);
}

if (typeof structuredClone === "function") {
  copy = structuredClone(data);
}
```

## 15: What is an @supports rule?

`@supports` is a CSS feature query. It applies a block of styles only when the browser supports a given declaration. It lets you use a newer CSS feature and keep a fallback for browsers that lack it.

```css
.gallery {
  display: flex;
  flex-wrap: wrap;
}

@supports (display: grid) {
  .gallery {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
  }
}
```

## 16: How do you check for a CSS selector with @supports?

Use the `selector()` function inside `@supports`. It checks whether the browser parses a selector. This is useful for newer selectors such as `:has()`.

```css
@supports selector(:has(img)) {
  .card:has(img) {
    padding: 0;
  }
}
```

## 17: How do you check CSS support in JavaScript?

Use `CSS.supports()`. It accepts a property and value, or a single condition string, and returns a boolean. You can use it to pick a code path or add a class to the page.

```js
const hasGrid = CSS.supports("display", "grid");
const hasHas = CSS.supports("selector(:has(a))");

document.documentElement.classList.toggle("no-grid", !hasGrid);
```

## 18: What is progressive enhancement?

Progressive enhancement starts with a basic version that works everywhere, such as plain HTML and a working form. You then add richer features, such as CSS layout or JavaScript behavior, for browsers that can handle them. The base experience does not depend on the newest features.

## 19: What is graceful degradation?

Graceful degradation starts with the full experience and adds fallbacks for older browsers when a feature is missing. It is the reverse of progressive enhancement. Both approaches aim to keep the page usable, but progressive enhancement is usually easier to maintain because the base is built first.

## 20: What is a vendor prefix?

A vendor prefix is a browser-specific name for an experimental or non-standard CSS property or value, such as `-webkit-`, `-moz-` or `-ms-`. Browsers used them while features were still being standardized. Most prefixes are no longer needed for modern browsers, but some still matter for older Safari versions.

## 21: What is Autoprefixer?

Autoprefixer is a PostCSS plugin that adds vendor prefixes to your CSS based on the browserslist config. It reads your CSS and adds or removes prefixes so you do not need to write them by hand. It also removes old prefixes that are no longer needed for your targets.

## 22: How do you set up Autoprefixer?

Install it with PostCSS and add it to the PostCSS config. It reads the browserslist config automatically, so you do not need extra options in most projects.

```js
// postcss.config.js
export default {
  plugins: {
    autoprefixer: {},
  },
};
```

## 23: What is core-js?

core-js is a JavaScript library that provides polyfills for many ECMAScript built-ins, such as `Promise`, `Array.prototype.flat`, `Object.fromEntries` and `Map`. It also includes proposal and web API polyfills. Babel uses it to add missing built-ins to your output.

## 24: What is Babel?

Babel is a JavaScript compiler. It parses your code, applies plugins to transform it, and prints the output. It is most often used to convert modern syntax to older syntax and to add polyfills for missing built-ins.

## 25: What is @babel/preset-env?

`@babel/preset-env` is a Babel preset that picks the set of syntax transforms and polyfills needed for your target browsers. You give it a list of targets, usually from browserslist, and it transforms only what those targets need.

## 26: How do you configure @babel/preset-env?

Add it to your Babel config and set `targets` or let it read browserslist. Set `corejs` to the core-js version you have installed, and set `useBuiltIns` to control how polyfills are added.

```js
// babel.config.js
export default {
  presets: [
    [
      "@babel/preset-env",
      {
        targets: "> 0.5%, last 2 versions, not dead",
        useBuiltIns: "usage",
        corejs: "3.39",
      },
    ],
  ],
};
```

## 27: What does the useBuiltIns option do?

`useBuiltIns` controls how Babel adds core-js polyfills. The value `false` adds none. The value `usage` adds only the polyfills that your code references. The value `entry` replaces an import of `core-js` with the specific polyfills your targets need. The `usage` value is the most common choice.

## 28: What does the corejs option do?

The `corejs` option tells Babel which core-js version to use, and it must match the version installed in your project. If you leave it out when `useBuiltIns` is set, Babel falls back to the older core-js 2 data, and you miss the newer polyfills. Set the major and minor version, such as `3.39`, so Babel uses the right list.

## 29: Why should you test on real devices?

Emulators and desktop browser windows do not match real phones. Real devices show touch behavior, the on-screen keyboard, font rendering, memory limits, power saving modes and the real browser version a user has. Many bugs, such as layout jumps on mobile, only show up on actual hardware.

## 30: What is the difference between a device emulator and a real device?

An emulator, such as the Chrome DevTools device mode, changes the viewport size and user agent, but it still runs on your desktop engine. A real device runs the actual engine, OS and hardware. Emulators are fast for layout checks, but they do not catch engine-specific or hardware-specific bugs.

## 31: What is Can I Use?

Can I Use is a website that lists browser support for HTML, CSS and JavaScript features, by browser and version. It shows partial support, flags and known bugs for each feature. Many tools, including Autoprefixer and browserslist, use the same underlying data.

## 32: What is MDN browser-compat-data?

MDN browser-compat-data is an open dataset that stores browser support for Web APIs, CSS, HTML and JavaScript. It is published on npm as `@mdn/browser-compat-data`. Teams use it in scripts and lint rules to check whether a feature is safe for their targets.

## 33: Why should you not rely on the user agent string to find features?

The user agent string is easy to fake, and it often lies about the real engine or version. Browsers also add tokens for compatibility, so parsing the string is fragile. Feature detection checks what the browser can do, which is more reliable.

## 34: Which engine does Safari use?

Safari uses WebKit. On macOS, iOS and iPadOS, the WebKit engine is used for Safari and for every third-party browser on iOS. This means a bug in WebKit can affect Chrome on iPhone too.

## 35: How do you serve modern code only to modern browsers?

Use `<script type="module">` for modern code and `<script nomodule>` for older fallback code. Browsers that understand modules run the first script and ignore the second. Browsers without module support ignore `type="module"` and run the `nomodule` script instead.

```html
<script type="module" src="/app.modern.js"></script>
<script nomodule src="/app.legacy.js"></script>
```

## 36: What is a quirks mode?

Quirks mode is a compatibility mode where browsers use older, non-standard layout rules. It is triggered when a page has no doctype or an old doctype. Modern pages should start with `<!DOCTYPE html>`, which turns on standards mode and makes layout more predictable.

## 37: What is normalize.css or a CSS reset?

Both are stylesheets that reduce differences between browsers. A CSS reset removes default styles, such as margins on headings, so every element starts from the same baseline. Normalize.css keeps useful defaults but fixes inconsistencies across browsers. Teams often use one of them as a starting point.

## 38: What is the 100vh problem on mobile Safari?

On iOS, `100vh` refers to the largest possible viewport, which includes the area behind the address bar and toolbars. A full-height element can therefore be taller than the visible area. Modern CSS offers viewport units such as `dvh`, `svh` and `lvh` to solve this.

## 39: What does dvh mean?

`dvh` means dynamic viewport height. It changes as the browser toolbars show and hide. `svh` is the small viewport height, and `lvh` is the large viewport height. Use `svh` for something that must always fit, and `dvh` for something that should follow the visible area.

```css
.hero {
  min-height: 100vh; /* fallback for older browsers */
  min-height: 100dvh;
}
```

## 40: Why do you write the fallback declaration before the modern one?

Browsers that do not understand the second value drop it and keep the first. This is a common pattern for newer units and functions. The cascade then uses the last valid declaration, so modern browsers use the newer value.

## 41: What is a polyfill for the fetch API?

The fetch API is native in all major browsers today, so most projects do not need a polyfill. Older projects sometimes used a polyfill such as `whatwg-fetch`. Check your browserslist targets first, because the polyfill might not be needed at all.

## 42: How do you check whether a browser supports the Intersection Observer API?

Test whether the global `IntersectionObserver` exists. If it does not, load a polyfill or use a simpler fallback, such as loading all images immediately. The API is native in all Baseline browsers today, so the fallback is mainly for old versions.

## 43: What is a browser-specific bug?

A browser-specific bug is a difference in behavior that appears only in one engine or version, such as a layout change in Safari or an input issue in Firefox. These bugs are often documented in engine bug trackers and in Can I Use notes. You find them by testing on each target browser.

## 44: What is the difference between Chrome and Chromium?

Chromium is the open source browser project. Chrome is Google's branded browser built on Chromium. Edge, Opera and Brave are also built on Chromium, so they share its engine, although each one can add its own features and settings.

## 45: What does the update-browserslist-db command do?

It updates the browser support data that browserslist uses. Without the update, the list of current browser versions can get out of date, so "last 2 versions" may not match what your users run. Run it with `npx update-browserslist-db@latest`.

## 46: Why should you not ship every polyfill to every user?

Each polyfill adds bytes that must be downloaded and parsed. Modern users do not need most of them, so the extra code slows down the page on phones and slow networks. Load polyfills only for browsers that need them, or use targets that match your audience.

## 47: What is the passive option for event listeners?

The `passive` option tells the browser that a listener will not call `preventDefault()`. This allows the browser to scroll without waiting for your code. Chrome, Edge, Firefox and Safari all support it, and it is useful for touch and wheel events.

```js
document.addEventListener("touchmove", onTouchMove, { passive: true });
```

## 48: How do you check whether a browser supports the passive option?

Read the `passive` property from an options object with a getter. If the browser reads the getter, it supports the option. This is a common way to decide whether to pass an options object or a boolean.

```js
let supportsPassive = false;
const options = {
  get passive() {
    supportsPassive = true;
    return false;
  },
};
window.addEventListener("test", null, options);
window.removeEventListener("test", null, options);
```

## 49: What is a feature that Safari lacked for a long time but is now supported?

Flexbox `gap` is one example. Safari added support for `gap` in flex containers in version 14.1, so older Safari versions ignore it. A common fallback is to use margins on the children or to check support with `@supports`. Check Can I Use for the exact version that matters for your audience.

## 50: What is the difference between a polyfill and a fallback?

A polyfill adds the missing API so your code runs the same way in every browser. A fallback is a different code path or a simpler experience used when the feature is missing. Use a polyfill when the behavior matters, and a fallback when a simpler result is acceptable.

# Moderate Questions (51-100)

## 51: How do targets change the output of @babel/preset-env?

The targets decide which syntax transforms run. If your targets already support optional chaining and classes, Babel leaves them alone. If you add an old browser to the list, Babel adds more transforms and polyfills, which makes the output larger. Narrowing the targets is one of the easiest ways to reduce bundle size.

## 52: What does useBuiltIns usage add to the output?

With `useBuiltIns: 'usage'`, Babel scans your code for built-ins it can see, such as `Promise` or `Array.prototype.flat`. It then adds only the core-js imports needed for those references and your targets. You do not need to import core-js yourself.

## 53: How does useBuiltIns entry differ from usage?

With `entry`, you add a single `import 'core-js/stable'` line at the top of your app, and Babel replaces it with every polyfill your targets need. This is simple, but it can add polyfills you never use. With `usage`, Babel adds polyfills per file, which gives a smaller bundle but depends on the code it can detect.

## 54: Why does usage sometimes miss a polyfill?

Babel can only detect built-ins that appear as static names in your code. If you read a method with a computed name, call it through a variable, or use a library that uses a built-in at runtime, Babel cannot see it. In those cases, you may need the `entry` import or a manual import of the polyfill.

## 55: What is @babel/plugin-transform-runtime?

It is a Babel plugin that replaces helper code, such as the code for classes or async functions, with imports from `@babel/runtime`. This avoids copying the same helper into every file. It can also import core-js polyfills as modules instead of changing global objects, which is useful for libraries.

## 56: Why should a library avoid global polyfills?

A global polyfill changes built-ins such as `Array.prototype` for everyone who loads the page, including other libraries and the app itself. That can cause conflicts. A library should use `transform-runtime` with `corejs` set, so its polyfills are imported as modules and do not change the global scope.

## 57: What does the bugfixes option in preset-env do?

The `bugfixes` option, when enabled, uses newer transforms for cases where older browsers had bugs that Babel previously ignored. It can change the output for some targets, so test your build after turning it on. It is a useful option when your targets include browsers with known engine bugs.

## 58: What does modules false do in preset-env?

It tells Babel to leave ES module syntax alone. Bundlers such as webpack, Rollup and Vite need the `import` and `export` statements to do tree shaking. When you set `modules: false`, Babel keeps them, and the bundler converts them to its own format.

## 59: How do you load a polyfill only when it is needed?

Check for the feature and load the polyfill with a dynamic `import()` only if the check fails. The rest of the app does not wait for the polyfill. This is a good approach for large polyfills, such as one for `Intl` or a DOM API.

```js
async function ensureIntersectionObserver() {
  if ("IntersectionObserver" in window) {
    return;
  }
  await import("intersection-observer");
}

await ensureIntersectionObserver();
initLazyImages();
```

## 60: Why is loading polyfill.io from a public CDN risky?

In June 2024, the polyfill.io domain changed hands and began serving malicious code to sites that loaded it from its CDN. Many sites were affected, and the code redirected visitors to scam pages. The lesson is that a third-party script can change at any time, so bundle the polyfills you need, or use a CDN you control with Subresource Integrity.

## 61: What is Subresource Integrity?

Subresource Integrity, or SRI, lets you add an `integrity` attribute to a script or stylesheet tag. The browser checks the file against the hash you provide and refuses to run it if the hash does not match. It protects against a changed file on a CDN. You must update the hash whenever you change the file, or the browser will refuse to run it.

```html
<script
  src="https://cdn.example.com/polyfill.min.js"
  integrity="sha384-REPLACE_WITH_REAL_HASH"
  crossorigin="anonymous"
></script>
```

## 62: What are the risks of patching built-in prototypes?

Adding a method to `Array.prototype` or `String.prototype` changes every array or string in the page. If a library adds an enumerable property, `for...in` loops can pick it up. Two libraries may also add the same method with different behavior. Polyfills should define methods as non-enumerable and should only add methods that are missing.

## 63: How does Autoprefixer use browserslist?

Autoprefixer reads the browserslist targets for your project and checks Can I Use data to find which prefixes those browsers need. It then adds only those prefixes. If you change the targets, the prefixes change too. You can run `npx browserslist` to see which browsers Autoprefixer will use.

## 64: How do you write a flex fallback with @supports for grid?

Write the flex layout first as the base. Then add a `@supports` block for grid, and reset the properties that flex used, so the modern layout does not inherit values from the old one. Browsers without grid support ignore the block and keep the flex layout.

```css
.cards {
  display: flex;
  flex-wrap: wrap;
  gap: 1rem;
}

.cards > * {
  flex: 1 1 260px;
}

@supports (display: grid) {
  .cards {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
  }

  .cards > * {
    flex: none;
  }
}
```

## 65: Why is feature detection better than browser sniffing?

Browser sniffing guesses features from the browser name and version. It breaks when a browser adds a feature in a new version, or when a browser's version string does not match its features. Feature detection asks the browser directly, so it stays correct as browsers change.

## 66: When should you use @supports instead of JavaScript detection?

Use `@supports` when the difference is only in styling. It keeps the logic in CSS and does not need JavaScript to run. Use JavaScript detection when the choice changes what code runs, such as whether to load a polyfill or create a component.

## 67: How do you handle a feature that exists but does not work correctly?

Test the behavior rather than the presence of the API. For example, create a small object, call the method, and check the result. This catches APIs that exist but return wrong values or throw in some engines. Keep these tests small and cache the result so they do not run more than once.

## 68: How do you feature detect a Date format that some Safari versions fail to parse?

Parse a known string and check the result, then fall back to a parser you control. Safari has had problems parsing non-ISO date strings, such as `2026-12-09 10:00`, in some versions. An ISO 8601 string with a `T` separator is the safest format for `new Date()` in all engines.

```js
const iso = "2026-12-09T10:00:00Z";
const parsed = new Date(iso);
console.log(Number.isNaN(parsed.getTime())); // false in every engine
```

## 69: What is a common iOS Safari quirk with fixed-position elements?

When the on-screen keyboard opens, iOS Safari can resize the layout viewport or scroll the page, which moves fixed-position elements such as a bottom bar. Developers often work around this with the `visualViewport` API or by keeping inputs away from fixed elements. Test any input near the bottom of the screen on a real iPhone.

## 70: How does Safari handle audio and video autoplay?

Safari, like other browsers, blocks autoplay with sound until the user interacts with the page. Muted autoplay is allowed in most cases. On iOS, inline playback also needs the `playsinline` attribute for video to stay on the page. Always test media on a real device.

```html
<video src="/intro.mp4" muted autoplay playsinline></video>
```

## 71: How do you handle the 100vh problem in CSS?

Use the `dvh`, `svh` or `lvh` viewport units with a `100vh` fallback first. This keeps older browsers working and lets modern browsers size the element to the visible area. Test the element when the toolbar shows and hides.

## 72: Why does Safari's Intelligent Tracking Prevention matter for app state?

Safari's Intelligent Tracking Prevention can delete script-writable storage, such as `localStorage`, after seven days without user interaction on a site. A feature that depends on long-lived storage can lose data for those users. Store important data on the server, and treat local storage as a cache.

## 73: How do you test a CSS feature in every target browser?

Use a cross-browser test runner, such as Playwright, to load the page in Chromium, Firefox and WebKit, then compare screenshots or check computed styles. Add the same tests to your CI so each browser runs on each change. Real device checks are still needed for touch and keyboard behavior.

## 74: How do you run tests in Firefox and Safari with Playwright?

Install the browser builds with Playwright, then add each browser as a project in its config. The `webkit` project uses the WebKit engine, which is close to Safari but is not the same as Safari on macOS or iOS. Use it for early warnings and check the real browser before release.

```js
// playwright.config.js
import { defineConfig, devices } from "@playwright/test";

export default defineConfig({
  projects: [
    { name: "chromium", use: { ...devices["Desktop Chrome"] } },
    { name: "firefox", use: { ...devices["Desktop Firefox"] } },
    { name: "webkit", use: { ...devices["Desktop Safari"] } },
  ],
});
```

## 75: Is Playwright WebKit the same as Safari?

No. Playwright ships a WebKit build that is close to the Safari engine, but it is not the same build as the Safari app. It can miss issues that only happen in the Safari app, such as some settings, extensions or iOS-specific behavior. Use it as a fast check, not as the final proof.

## 76: What are cloud device labs?

Cloud device labs, such as BrowserStack, Sauce Labs and LambdaTest, run your site on real browsers and devices in the cloud. You can open a remote session from your browser to test layouts and touch behavior without owning every phone. They are useful for old OS versions, but they are slower than local testing.

## 77: How do you choose which browsers and devices to test?

Use analytics from your own site, such as the browser and OS breakdown, to find the top combinations your users run. Add the browsers that your browserslist config claims to support. Test the top devices on real hardware, and use cloud labs for the rest.

## 78: How do you see which browsers your build targets?

Run `npx browserslist` in the project folder. It prints the list of browser versions your config selects. Use it in CI or when you change the config, so you can see when a change adds or removes a browser.

```bash
npx browserslist "> 0.5%, last 2 versions, not dead"
```

## 79: What is eslint-plugin-compat?

eslint-plugin-compat is an ESLint plugin that reads your browserslist targets and warns when your code uses a Web API that some target does not support. It is based on the MDN compatibility data. Use it in CI to catch new API use before it reaches users.

## 80: How do you choose the esbuild target?

Set the `target` option to the browsers or the engine versions you need. esbuild does not add polyfills, so it only changes syntax. It is useful for fast builds, but you still need core-js or another tool for missing built-ins.

```js
import { build } from "esbuild";

await build({
  entryPoints: ["src/index.js"],
  bundle: true,
  target: ["chrome110", "firefox115", "safari16"],
  outfile: "dist/app.js",
});
```

## 81: What is the trade-off of a narrow browser target?

A narrow target, such as only the last two versions of each browser, means smaller bundles and simpler code. It also means users on older devices may see a broken page. Choose the target based on your audience data, and make the broken case visible in analytics.

## 82: What is the trade-off of a wide browser target?

A wide target supports older browsers, but it adds more transforms, more polyfills and bigger bundles. Your code may also need more fallbacks. A wide target makes sense for public sites with many users on old devices, and for products that must work in locked-down corporate browsers.

## 83: Why should you check your analytics for browser versions?

Real user data shows which browsers and versions your users actually run. It can differ a lot from the global data in browserslist. Tools such as Google Analytics or a real user monitoring service can show browser and error rates per version, which helps you decide what to support.

## 84: How do you track errors by browser in production?

Send the browser name, version and engine with each error report. Group the reports by browser to find problems that only happen in one engine. Error tools such as Sentry can add this data automatically, and you should sanitize any personal data first.

## 85: Why does the same CSS render differently in Firefox and Chrome?

Each engine has its own layout and text rendering code. Small differences in font metrics, default styles, rounding, and how they handle subpixel layout can move elements by a pixel or more. Use the same fonts and test real layouts, rather than assuming identical output.

## 86: How do you fix a Safari bug with flex items shrinking too much?

Set `min-width: 0` on a flex item that holds text or images, so it can shrink below its content size. Flex items default to `min-width: auto`, so they will not shrink below the width of their content. A long word or image can then push the layout past its container. Setting `min-width: 0` is a common fix.

```css
.sidebar {
  flex: 0 0 240px;
  min-width: 0;
}
```

## 87: What does the color-mix fallback look like?

Declare a plain color first, then a `color-mix()` value after it. Browsers without `color-mix()` drop the second line and keep the first. You can also wrap the newer value in `@supports` so the fallback is explicit.

```css
.badge {
  background: #e0e0e0;
  background: color-mix(in oklch, #2563eb 20%, white);
}
```

## 88: How do you handle a missing Intl feature?

Check the feature by formatting a sample value with the option you need and looking at the output. If a locale or option is missing, use a simpler format, or load a polyfill for the missing part only. Many Intl features are native in all Baseline browsers, so check the target list first.

## 89: What is the difference between checking the feature and checking the result?

Checking the feature asks whether an API exists. Checking the result runs a small example and asks whether the output is correct. The second check catches cases where an API exists but behaves differently, which is common with date and number formatting.

## 90: How does differential serving work?

Differential serving sends modern code to modern browsers and older, larger code to old browsers. The browser chooses which file to run based on module support or a server check. It cuts the size of the modern bundle, but it doubles the number of builds to test.

## 91: What is the risk of user agent based serving?

Serving code by user agent is fragile. The string can be faked, and new browsers may not match the rules you wrote. It also makes caching and CDN rules harder. Use module support, feature checks or a list of targets from the build instead.

## 92: How do you measure the cost of polyfills?

Use a bundle analyzer to see which modules add size, and use the browser performance panel to check parse and execution time. Compare the page with and without the polyfills on a slow phone. Lighthouse can also show how much time scripts take on the main thread.

## 93: Why should you not rely on a polyfill to fix a missing CSS feature?

A JavaScript polyfill cannot change how the browser lays out or paints the page. Layout features need a CSS fallback or a simpler design. Use `@supports` for layout and style features.

## 94: What is the role of the lang attribute for cross-browser text?

The `lang` attribute tells the browser the language of the content. Browsers use it to pick fonts, hyphenation, quote styles and spell checks. Without it, the browser may choose a font that does not fit the language, which looks different across browsers.

## 95: What does a CSS @property rule do in cross-browser work?

The `@property` rule lets you register a custom property with a type and an initial value, so it can animate. Browsers without support ignore the rule and treat the property as a plain custom property. Design the page so it still looks right when the animation does not run.

## 96: How do you check whether a browser supports the Web Animations API?

Test for `Element.prototype.animate`. If it exists, you can use the API directly. If not, you can use CSS transitions or keyframe animations as a fallback. Most Baseline browsers support the API today, so the fallback is mainly for old versions.

```js
if (typeof element.animate === "function") {
  element.animate([{ opacity: 0 }, { opacity: 1 }], { duration: 300 });
} else {
  element.classList.add("fade-in");
}
```

## 97: Why do some scripts fail only in older Android WebView?

Android WebView is a browser component that apps embed, and its version can lag behind Chrome. An app may use an older WebView for months, so new JavaScript syntax or APIs can fail there. Check the WebView version in your analytics and keep a transpiled build for it.

## 98: How do you handle a user on an unsupported browser?

Detect the missing features at startup, and show a short message that explains the supported browsers. Keep the page readable so the user can still read the content. Avoid a blank page, because the user gets no hint about why the app stopped working.

## 99: Why is the reset of default form styles a cross-browser issue?

Each browser draws form controls with its own default styles, and those styles differ in size, border and focus rings. Safari on iOS and Chrome on Android can also use native pickers. Use a consistent reset or custom styles, and test the form on each target.

## 100: What is the difference between a cross-browser bug and a cross-device bug?

A cross-browser bug comes from a difference in the engine or its version. A cross-device bug comes from differences in hardware, screen size, input type or OS. A bug on a touch laptop can be a device issue even when the browser is the same. Test both to find the real cause.

# Advanced Questions (101-150)

## 101: How does useBuiltIns usage decide which polyfills to add?

Babel walks the syntax tree and collects references to global names and well-known methods, such as `Promise`, `Array.prototype.flat` or `Object.entries`. It then maps those references to core-js modules and filters them with your targets. Each file gets its own imports, so polyfills are only added where the code uses them.

## 102: What are the limits of static polyfill detection?

Static detection cannot see built-ins that are reached through a variable, a computed property, a dynamic `import()`, or a third-party package that Babel does not transform. It also cannot know about runtime values. In those cases, add the polyfill explicitly, or use `entry` for the affected parts.

## 103: Why can a polyfill behave differently from the native API?

Polyfills try to match the spec, but some details are hard to copy, such as internal slots, property descriptors, the order of side effects, and error messages. Some native behavior depends on the engine, such as garbage collection timing. Core-js is very thorough, but a polyfill is still a model of the real method.

## 104: Why can a polyfill be slower than the native version?

A polyfill runs in JavaScript, so it cannot use the optimized native code the engine has. It may also follow the spec step by step, which adds overhead. For hot code paths, such as sorting large arrays, the native method can be much faster. Prefer native APIs when the target allows them.

## 105: What does core-js-compat do?

`core-js-compat` is a package that provides data about which core-js modules are needed for a given set of browsers and versions. Tools such as Babel and bundlers use it to decide which polyfills to include. You can also query it in a build script to see how much each target costs.

## 106: How do you find out which polyfills end up in your bundle?

Run the build with a bundle analyzer, such as `rollup-plugin-visualizer` or `webpack-bundle-analyzer`, and search for `core-js` modules. You can also run Babel with `--verbose` or read the build output for the import list. Compare the result between two targets to see the cost of each browser you add.

## 107: How does regenerator affect bundle size for async code?

If your targets do not support async functions, Babel converts them to generator-based code and adds the regenerator runtime. That adds size and can slow down the code. If your targets support async functions, Babel leaves them alone, so the runtime is not needed. Raising the target list can remove the runtime entirely.

## 108: What is the danger of loose mode in Babel?

Loose mode makes some transforms simpler and faster, but it does not follow the spec in all cases. For example, spreading an iterable or copying class properties can behave differently. Loose mode can produce bugs that only show up in a specific browser, so use it only after you have tested the output.

## 109: How does the order of Babel plugins matter?

Babel runs plugins in order, and presets run in reverse order. If two transforms overlap, the first one to run can change the code before the second one sees it. Most of the time the preset handles this, but custom plugins can break the output if they run too early or too late.

## 110: How does Browserslist choose a version for last N versions?

The `last 2 versions` query picks the last two released versions for each browser in the browserslist data. The result changes over time as browsers release new versions. This makes builds less stable across dates, so many teams prefer explicit versions or Baseline targets for production.

## 111: How should you choose a target based on Baseline?

Start with the Baseline level your product needs. "Widely available" gives you features that have been safe across all browsers for about two and a half years. Use the `baseline-browser-mapping` package or the `web-features` package to map those features to browser versions, then set your targets from that list.

## 112: What does the web-features package provide?

The `web-features` package is a data set that lists web platform features with their Baseline status and their browser support. It is maintained by the web platform team and is used by linting and reporting tools. Use it when you need a machine-readable source for Baseline status in a build script.

## 113: What does the @supports selector function check for complex selectors?

It checks whether the browser can parse the full selector. For example, `@supports selector(:is(a, b))` tests the `:is()` pseudo-class. The check works on the whole selector, so a browser that supports only part of it returns false for the whole selector.

## 114: What happens when a custom property is invalid at computed-value time?

If a `var()` call points to a custom property that is not valid for the property it is used in, the browser treats the declaration as invalid at computed-value time. It then uses the inherited value, or the initial value if the property does not inherit. This is a common source of confusion when a fallback is missing.

## 115: How does CSS error recovery make fallback declarations work?

CSS parsers drop any declaration or rule that they do not understand, and then continue with the next one. This is why an older browser ignores a newer value while keeping the earlier one. A block of `@supports` rules is also dropped as a whole when the condition is false.

## 116: How do you write a fallback for a newer CSS value?

Set the property with a plain value first, then repeat it with the newer value. Browsers that do not understand the newer value drop that declaration and keep the first one. Use `@supports` when the fallback needs more than one property.

```css
.button {
  background: #2563eb;
  background: light-dark(#2563eb, #60a5fa);
}
```

## 117: What is the main risk of relying on Autoprefixer's data?

Autoprefixer relies on the Can I Use data it bundles, so a prefix that is needed for a new browser version may not be added until the data is updated. It can also add prefixes that the real target never needs when the browser list is broad. Run `npx update-browserslist-db@latest` and review generated CSS for critical properties.

## 118: Why does every iOS browser use WebKit, and what does that mean?

Apple requires third-party browsers on iOS to use the WebKit engine. Chrome and Firefox on iPhone are WebKit with different interface code. Bugs and missing features in WebKit affect all of them, and a fix in Chrome for desktop does not fix it on iOS.

## 119: How does WebKit's storage policy affect progressive web apps?

WebKit applies storage limits and cleanup rules, such as the Intelligent Tracking Prevention deletion policy, to script-writable storage. Installed web apps have different rules from browser tabs, and they can still lose data in some cases. Store durable data on the server, and treat client storage as a cache.

## 120: How does a Content Security Policy interact with polyfills?

A strict CSP blocks inline scripts and `eval`-like behavior. Some polyfill loaders or transpiled helpers use inline code, which the policy blocks. Use a nonce or a hash for inline scripts, and avoid `unsafe-eval` if the polyfill does not need it. Test the polyfill path with the production CSP.

```html
<meta
  http-equiv="Content-Security-Policy"
  content="script-src 'self' 'nonce-r4nd0m'"
/>
```

## 121: Why must polyfills run before the code that depends on them?

Your code runs as soon as the script is evaluated, so a polyfill loaded later may come too late. Module scripts are deferred by default, and dynamic imports are async, so you must await them before the code that uses the API. Otherwise the first call can throw.

## 122: How do you structure a polyfill loader in a React app?

Put the feature checks in one module that runs before the app starts. Load the polyfills with `await import()`, then render the app. This keeps the checks in one place and stops the app from rendering until the environment is ready.

```js
// main.jsx
async function boot() {
  if (!("IntersectionObserver" in window)) {
    await import("intersection-observer");
  }
  const { createRoot } = await import("react-dom/client");
  const { App } = await import("./App.jsx");
  createRoot(document.getElementById("root")).render(<App />);
}

boot();
```

## 123: How do you polyfill Array.prototype.at correctly?

Define the method with `Object.defineProperty` so it is non-enumerable, writable and configurable, like the native method. Handle negative indexes and convert the index to an integer first. Only define it when it is missing, so the native version is kept.

```js
if (!Array.prototype.at) {
  Object.defineProperty(Array.prototype, "at", {
    value: function at(index) {
      const length = this.length;
      let i = Math.trunc(Number(index)) || 0;
      if (i < 0) i += length;
      return i < 0 || i >= length ? undefined : this[i];
    },
    writable: true,
    configurable: true,
  });
}
```

## 124: Why is a polyfill for Proxy hard to write?

A proxy must intercept property access, so it needs a native hook into the language. A library can only fake a proxy with getters and setters on known properties, and it cannot trap all operations, such as `in`, `delete` and iteration in every case. Most code that needs Proxy must accept a fallback or drop the feature.

## 125: What is the difference between a polyfill and a ponyfill?

A polyfill changes the global environment by adding the missing API. A ponyfill is a module that exports its own version of the API and leaves the globals alone. Ponyfills avoid global side effects, which makes them safer in libraries, but the app must import them explicitly.

## 126: What should you consider before adding a large polyfill like Intl or Temporal?

Check how many users need it, the size after compression, and the parse time on low-end devices. Load it only when the check fails, and cache it with a long-lived file name. Consider whether a smaller library or a native fallback covers your use case.

## 127: How do you test feature detection and fallback paths?

Force the missing case in tests by removing the feature before the code runs. For example, delete `window.IntersectionObserver` in a Jest or Vitest setup file, or run a Playwright test with a script that removes the global. Without this, the fallback code stays untested.

## 128: How do you write a visual regression test across browsers?

Add the same screenshot test to each Playwright project, store the images per browser, and compare them on each change. Set a small pixel threshold to handle font and anti-aliasing differences. Review failures in each browser, because a diff in WebKit may not show in Chromium.

## 129: How do passive touch listeners change in Chrome and Safari?

Chrome treats touchstart and touchmove listeners on window, document and body as passive by default. This means you cannot block scrolling there unless you pass `passive: false`. Safari has its own rules for touch events, so test scroll locking on iOS rather than relying on the desktop behavior.

## 130: What are the trade-offs between svh, lvh and dvh?

`svh` is the smallest visible viewport, so content always fits even when the toolbar is shown. `lvh` is the largest, so content can be hidden under the toolbar. `dvh` follows the toolbar as it moves, which can cause layout shifts. Choose based on whether the element must fit, must fill, or must follow the visible area.

## 131: How does the Interop project help cross-browser work?

Interop is a joint project of browser vendors and the web community. Each year it picks a set of focus areas and tracks the pass rate for each browser engine in web-platform-tests. A higher pass rate means less risk of engine-specific bugs for those features. Teams use the Interop scores to decide when a feature is safe.

## 132: What are web-platform-tests?

Web platform tests, or WPT, is a shared test suite for web standards that all major browser vendors contribute to. It covers HTML, CSS, DOM, fetch and many other specs. Browser vendors run it in their own CI, so it is the best source for the expected behavior of a standard.

## 133: How do you reproduce a Safari bug from an iPhone?

Connect the iPhone to a Mac with USB, enable Web Inspector on iOS, and open Safari's Develop menu on the Mac. You can then inspect the page, read the console and change the DOM from the Mac. This works for most iOS bugs, but it needs a real device and a Mac.

## 134: How do you reproduce a Firefox Android bug?

Enable USB debugging on the Android device, connect it to a desktop, and use Firefox's remote debugging feature to inspect the page on the phone. Chrome on Android has a similar flow with chrome://inspect. The desktop tools make it easier to see the console and network activity for a bug.

## 135: What is a good pattern for a feature flag tied to browser support?

Compute a single capability object at startup from feature checks, then use it throughout the app. Avoid repeating checks in many places, because each check can differ in test and production. Log the capability object with error reports, so you can see which paths users run.

```js
export const capabilities = Object.freeze({
  intersectionObserver: "IntersectionObserver" in window,
  structuredClone: typeof structuredClone === "function",
  cssGrid: CSS.supports("display", "grid"),
});
```

## 136: Why should you avoid testing feature detection with the user agent in unit tests?

The user agent in a test environment, such as jsdom, does not reflect a real browser. Tests that use the user agent may pass while the real feature is missing. Stub the feature itself, and run the real logic in a browser test for the important paths.

## 137: What is the role of Subresource Integrity in a polyfill CDN?

SRI checks that a CDN file matches a hash you control, so a swapped file is blocked. It does not stop a CDN from serving a new version under the same URL with a valid hash, since you must update the hash yourself. Pinning the version in the URL and verifying the hash is the safest use.

## 138: How do you handle a bug that only appears in one browser version?

Reproduce it with the exact version, then check the browser's bug tracker or the Can I Use notes for a known issue. Write the smallest fix that works in that version, and add a test that fails on the old version. Remove the workaround when the supported version range no longer needs it.

## 139: Why is removing a workaround as important as adding one?

Old workarounds add code, slow down the page and can break newer browsers. They also hide the real support status. Track each workaround with a comment and a version check, then remove it when the browser range moves past the bug.

## 140: How do you plan the removal of IE11 support from an old codebase?

Measure IE11 traffic, list the features that IE11 cannot run, and add an explicit browserslist entry that drops it. Then find the transpiled and polyfilled code that exists only for IE11, and remove it in small steps with tests. Microsoft ended IE support in June 2022, so most sites can drop it.

## 141: How does a large polyfill affect the critical rendering path?

A script in the head that blocks parsing delays the first render. Load polyfills with `defer` or as modules, and only block rendering for code that must run first. Measure the effect with the performance panel, and compare the first contentful paint with and without the polyfill.

## 142: What is a pitfall of mixing transpiled and native code in one bundle?

Transpiled code may use helpers that check for globals in a different way from the native code. Two copies of a polyfill can also conflict, for example when one library loads its own copy of core-js. Check the bundle for duplicate polyfills and use a single core-js version.

## 143: How do you find duplicate core-js versions in a project?

Run `npm ls core-js` to list every installed version and the package that depends on it. Duplicates add size and can lead to subtle bugs. Use `overrides` in `package.json` or update the dependency that pins the old version.

```json
{
  "overrides": {
    "core-js": "^3.39.0"
  }
}
```

## 144: How does a polyfill interact with service worker caching?

A cached polyfill can keep an old version active after you update the code, which can break behavior if the new bundle expects a different polyfill. Version the polyfill file name, and use a cache strategy that updates the service worker when the build changes. Test the update path in each browser.

## 145: What is a common Safari issue with IndexedDB?

Older Safari versions had bugs in IndexedDB, such as failed transactions and unreliable storage in some private modes. Safari also applies storage limits that can delete data. Wrap IndexedDB calls with error handling, test in private browsing, and keep a server copy of important data.

## 146: How do you handle the Safari Date issue in a server-rendered app?

Render dates on the server with a fixed format, and parse them with ISO 8601 strings on the client. Do not rely on the browser's default `Date` parsing for user input. Use a date library or your own parser for user formats, and test the output in Safari.

## 147: How do you debug a layout issue that only shows in one browser?

Compare the computed styles and box model in the browser where it fails and the browser where it works. Check for differences in default styles, flex and grid behavior, and fonts. Reduce the page to the smallest example, then search the browser bug tracker for the property involved.

## 148: How do you run a cross-browser smoke test before release?

Pick a short list of critical flows, such as sign-in, checkout and search. Run them in each target browser with Playwright, then run a short manual check on a real iPhone and an Android phone. Block the release if any critical flow fails in a supported browser.

## 149: What are the trade-offs of differential loading in a large app?

Differential loading reduces size for modern users and keeps old browsers working. The cost is two builds, two sets of tests, and more time in CI. Many teams now drop the legacy build when their browser target moves to Baseline, which removes that cost.

## 150: How would you design a cross-browser policy for a new product?

Set a browser target based on user analytics and Baseline status, and write it in the browserslist config. Use native features by default, add feature checks for the rest, and load polyfills only where needed. Test critical flows on the target browsers and on real phones, and review the target list every few months.
