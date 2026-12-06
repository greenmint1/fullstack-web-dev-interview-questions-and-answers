# TanStack Hotkeys Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 questions: 40 easy, 40 moderate and 40 advanced. TanStack Hotkeys is in beta, so the APIs may still change. The answers target `@tanstack/hotkeys` 0.45.0 (the framework-agnostic core) and `@tanstack/react-hotkeys` 0.33.0 (the React adapter), the latest versions on npm as of December 2026. Code examples use React and TypeScript when a hook is shown.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Hotkeys?](#1-what-is-tanstack-hotkeys)
- [2: Which packages make up TanStack Hotkeys?](#2-which-packages-make-up-tanstack-hotkeys)
- [3: How do you install the React adapter?](#3-how-do-you-install-the-react-adapter)
- [4: What does the useHotkey hook do?](#4-what-does-the-usehotkey-hook-do)
- [5: What are the parts of a useHotkey call?](#5-what-are-the-parts-of-a-usehotkey-call)
- [6: What is a hotkey string?](#6-what-is-a-hotkey-string)
- [7: What does Mod mean?](#7-what-does-mod-mean)
- [8: In what order should modifiers go in a hotkey string?](#8-in-what-order-should-modifiers-go-in-a-hotkey-string)
- [9: What does the callback receive?](#9-what-does-the-callback-receive)
- [10: Does useHotkey need a dependency array like useEffect?](#10-does-usehotkey-need-a-dependency-array-like-useeffect)
- [11: What does the enabled option do?](#11-what-does-the-enabled-option-do)
- [12: What is the target option?](#12-what-is-the-target-option)
- [13: What does preventDefault do?](#13-what-does-preventdefault-do)
- [14: What does stopPropagation do?](#14-what-does-stoppropagation-do)
- [15: What is the ignoreInputs option?](#15-what-is-the-ignoreinputs-option)
- [16: How do you register several shortcuts at once?](#16-how-do-you-register-several-shortcuts-at-once)
- [17: How do shared options work with useHotkeys?](#17-how-do-shared-options-work-with-usehotkeys)
- [18: How do you write a sequence?](#18-how-do-you-write-a-sequence)
- [19: What is the default time limit between sequence steps?](#19-what-is-the-default-time-limit-between-sequence-steps)
- [20: What does the requireReset option do?](#20-what-does-the-requirereset-option-do)
- [21: What is HotkeysProvider for?](#21-what-is-hotkeysprovider-for)
- [22: What is a scope?](#22-what-is-a-scope)
- [23: Does a letter shortcut fire while the user types in a search box?](#23-does-a-letter-shortcut-fire-while-the-user-types-in-a-search-box)
- [24: What is the conflictBehavior option?](#24-what-is-the-conflictbehavior-option)
- [25: What is the meta option for?](#25-what-is-the-meta-option-for)
- [26: What does the platform option do?](#26-what-does-the-platform-option-do)
- [27: How do you give a different key for Mac and Windows?](#27-how-do-you-give-a-different-key-for-mac-and-windows)
- [28: How do you turn off a shortcut on one platform?](#28-how-do-you-turn-off-a-shortcut-on-one-platform)
- [29: What are alternates?](#29-what-are-alternates)
- [30: What is the object form of a hotkey?](#30-what-is-the-object-form-of-a-hotkey)
- [31: What is the physical key form?](#31-what-is-the-physical-key-form)
- [32: What does formatForDisplay do?](#32-what-does-formatfordisplay-do)
- [33: Why use this library instead of a plain keydown listener?](#33-why-use-this-library-instead-of-a-plain-keydown-listener)
- [34: What does validateHotkey do?](#34-what-does-validatehotkey-do)
- [35: Which framework adapters exist?](#35-which-framework-adapters-exist)
- [36: How do you use the library in plain JavaScript?](#36-how-do-you-use-the-library-in-plain-javascript)
- [37: Is TanStack Hotkeys production ready?](#37-is-tanstack-hotkeys-production-ready)
- [38: Is the library safe to use with server-side rendering?](#38-is-the-library-safe-to-use-with-server-side-rendering)
- [39: What is a shortcut cheat sheet?](#39-what-is-a-shortcut-cheat-sheet)
- [40: When would you choose TanStack Hotkeys over a small custom listener?](#40-when-would-you-choose-tanstack-hotkeys-over-a-small-custom-listener)

### Moderate Questions (41-80)

- [41: What is getHotkeyManager?](#41-what-is-gethotkeymanager)
- [42: What does register return?](#42-what-does-register-return)
- [43: How do you remove a shortcut registered with the core API?](#43-how-do-you-remove-a-shortcut-registered-with-the-core-api)
- [44: How do you swap the callback without registering again?](#44-how-do-you-swap-the-callback-without-registering-again)
- [45: What does handle.trigger do?](#45-what-does-handletrigger-do)
- [46: What counts as a conflict between two registrations?](#46-what-counts-as-a-conflict-between-two-registrations)
- [47: What happens when conflictBehavior is set to error?](#47-what-happens-when-conflictbehavior-is-set-to-error)
- [48: How do you let users change a shortcut at runtime?](#48-how-do-you-let-users-change-a-shortcut-at-runtime)
- [49: How do you clear a user binding?](#49-how-do-you-clear-a-user-binding)
- [50: How do you store user bindings?](#50-how-do-you-store-user-bindings)
- [51: How do you check a new binding against the other bindings?](#51-how-do-you-check-a-new-binding-against-the-other-bindings)
- [52: How do you show a shortcut next to a button?](#52-how-do-you-show-a-shortcut-next-to-a-button)
- [53: How do you make shortcuts readable for screen readers?](#53-how-do-you-make-shortcuts-readable-for-screen-readers)
- [54: How do you build a help dialog from the registrations?](#54-how-do-you-build-a-help-dialog-from-the-registrations)
- [55: How does a dialog take over the keyboard?](#55-how-does-a-dialog-take-over-the-keyboard)
- [56: How does Mod behave on Mac and Windows?](#56-how-does-mod-behave-on-mac-and-windows)
- [57: How do you make a shortcut work only when a condition is true?](#57-how-do-you-make-a-shortcut-work-only-when-a-condition-is-true)
- [58: How do you make a shortcut work inside a text field?](#58-how-do-you-make-a-shortcut-work-inside-a-text-field)
- [59: What does ignoreDefaultPrevented do?](#59-what-does-ignoredefaultprevented-do)
- [60: What is eventType used for?](#60-what-is-eventtype-used-for)
- [61: What does the capture option do?](#61-what-does-the-capture-option-do)
- [62: How do you limit a shortcut to one element?](#62-how-do-you-limit-a-shortcut-to-one-element)
- [63: How do sequence timeouts work with the timeout option?](#63-how-do-sequence-timeouts-work-with-the-timeout-option)
- [64: How does target work for a sequence?](#64-how-does-target-work-for-a-sequence)
- [65: What is the difference between a chord and a sequence?](#65-what-is-the-difference-between-a-chord-and-a-sequence)
- [66: What does a key-state tracker do?](#66-what-does-a-key-state-tracker-do)
- [67: Why might a shortcut not fire?](#67-why-might-a-shortcut-not-fire)
- [68: How do you test a shortcut in a unit test?](#68-how-do-you-test-a-shortcut-in-a-unit-test)
- [69: What does parseHotkey do?](#69-what-does-parsehotkey-do)
- [70: What does normalizeHotkey do?](#70-what-does-normalizehotkey-do)
- [71: Why does keyboard layout matter for shortcuts?](#71-why-does-keyboard-layout-matter-for-shortcuts)
- [72: How does useKeyboardLayout help?](#72-how-does-usekeyboardlayout-help)
- [73: What is the AppHotkeys API for?](#73-what-is-the-apphotkeys-api-for)
- [74: How does a shortcut clean up when a component unmounts?](#74-how-does-a-shortcut-clean-up-when-a-component-unmounts)
- [75: How do you handle a shortcut that must run in many components?](#75-how-do-you-handle-a-shortcut-that-must-run-in-many-components)
- [76: How do you get the list of registered shortcuts in React?](#76-how-do-you-get-the-list-of-registered-shortcuts-in-react)
- [77: How does the hotkey recorder work?](#77-how-does-the-hotkey-recorder-work)
- [78: Why use typed hotkey strings?](#78-why-use-typed-hotkey-strings)
- [79: How do you show a hint when the user holds the Command or Option key?](#79-how-do-you-show-a-hint-when-the-user-holds-the-command-or-option-key)
- [80: What is one common mistake when adding shortcuts to a large app?](#80-what-is-one-common-mistake-when-adding-shortcuts-to-a-large-app)

### Advanced Questions (81-120)

- [81: Why is the core package separate from the React adapter?](#81-why-is-the-core-package-separate-from-the-react-adapter)
- [82: Why do the core and React adapter have different version numbers?](#82-why-do-the-core-and-react-adapter-have-different-version-numbers)
- [83: Why does a shared core matter when two copies of the package end up in one bundle?](#83-why-does-a-shared-core-matter-when-two-copies-of-the-package-end-up-in-one-bundle)
- [84: How does the React hook keep callbacks fresh?](#84-how-does-the-react-hook-keep-callbacks-fresh)
- [85: How do you keep server-rendered pages free of broken shortcuts?](#85-how-do-you-keep-server-rendered-pages-free-of-broken-shortcuts)
- [86: How does matching handle a shortcut that uses Shift?](#86-how-does-matching-handle-a-shortcut-that-uses-shift)
- [87: Why are physical codes useful for games and editors?](#87-why-are-physical-codes-useful-for-games-and-editors)
- [88: How does precedence work between nested scopes?](#88-how-does-precedence-work-between-nested-scopes)
- [89: How does sequence matching work internally?](#89-how-does-sequence-matching-work-internally)
- [90: What is the lifecycle of a registration handle?](#90-what-is-the-lifecycle-of-a-registration-handle)
- [91: Should you use the warn or error conflict behavior in production?](#91-should-you-use-the-warn-or-error-conflict-behavior-in-production)
- [92: How do you keep many shortcuts fast?](#92-how-do-you-keep-many-shortcuts-fast)
- [93: Why does preventDefault set to always matter?](#93-why-does-preventdefault-set-to-always-matter)
- [94: How does capture interact with stopPropagation?](#94-how-does-capture-interact-with-stoppropagation)
- [95: How do you avoid running a shortcut twice when two handlers see the same event?](#95-how-do-you-avoid-running-a-shortcut-twice-when-two-handlers-see-the-same-event)
- [96: How would you design a user rebinding feature?](#96-how-would-you-design-a-user-rebinding-feature)
- [97: How do you test rebinding without a real keyboard?](#97-how-do-you-test-rebinding-without-a-real-keyboard)
- [98: What does WCAG say about single-key shortcuts?](#98-what-does-wcag-say-about-single-key-shortcuts)
- [99: Why should shortcuts ignore IME composition?](#99-why-should-shortcuts-ignore-ime-composition)
- [100: Why do iframes need special care with shortcuts?](#100-why-do-iframes-need-special-care-with-shortcuts)
- [101: How would you add a save shortcut to a single-page app with a modal?](#101-how-would-you-add-a-save-shortcut-to-a-single-page-app-with-a-modal)
- [102: How do exclusive scopes work?](#102-how-do-exclusive-scopes-work)
- [103: What role does the devtools package play?](#103-what-role-does-the-devtools-package-play)
- [104: How do you move a legacy keydown listener to the library?](#104-how-do-you-move-a-legacy-keydown-listener-to-the-library)
- [105: How does the library decide which key a user meant with Mod?](#105-how-does-the-library-decide-which-key-a-user-meant-with-mod)
- [106: What is the trade-off between a string and an object hotkey?](#106-what-is-the-trade-off-between-a-string-and-an-object-hotkey)
- [107: How do you handle a per-platform binding that should be disabled on one platform?](#107-how-do-you-handle-a-per-platform-binding-that-should-be-disabled-on-one-platform)
- [108: Why do sequences need a timeout?](#108-why-do-sequences-need-a-timeout)
- [109: How would you add vim-style navigation?](#109-how-would-you-add-vim-style-navigation)
- [110: What does the hold-to-talk pattern need?](#110-what-does-the-hold-to-talk-pattern-need)
- [111: How do you keep the rebinding UI in sync with the code?](#111-how-do-you-keep-the-rebinding-ui-in-sync-with-the-code)
- [112: How does the type system help with hotkeys?](#112-how-does-the-type-system-help-with-hotkeys)
- [113: What is the difference between validateHotkey and assertValidHotkey?](#113-what-is-the-difference-between-validatehotkey-and-assertvalidhotkey)
- [114: How do you use findHotkeyConflicts in a settings screen?](#114-how-do-you-use-findhotkeyconflicts-in-a-settings-screen)
- [115: What does the recorder need to handle well?](#115-what-does-the-recorder-need-to-handle-well)
- [116: When should you use keyup or requireReset instead of the default?](#116-when-should-you-use-keyup-or-requirereset-instead-of-the-default)
- [117: What is the risk of putting global shortcuts on window?](#117-what-is-the-risk-of-putting-global-shortcuts-on-window)
- [118: Are keyboard shortcuts a security control?](#118-are-keyboard-shortcuts-a-security-control)
- [119: What does bundle size mean for a hotkeys library?](#119-what-does-bundle-size-mean-for-a-hotkeys-library)
- [120: When is TanStack Hotkeys the wrong choice?](#120-when-is-tanstack-hotkeys-the-wrong-choice)

---

# Easy Questions (1-40)

## 1: What is TanStack Hotkeys?

It is a type-safe library for keyboard shortcuts in web apps. You bind a key combination to a function, and the library calls that function when the user presses the keys. It is part of the TanStack family, so it follows the same style as TanStack Query and TanStack Router. It is still in beta.

## 2: Which packages make up TanStack Hotkeys?

The core package is `@tanstack/hotkeys`. It has no UI and does not depend on a framework. The React adapter is `@tanstack/react-hotkeys`, which wraps the core with hooks and a provider. The core also has an `./adapter` subpath export that other framework adapters use.

## 3: How do you install the React adapter?

Install the adapter with your package manager, for example `npm install @tanstack/react-hotkeys`. The adapter brings in the core package, so you do not need to install both by hand. It needs React 18 or newer as a peer dependency.

## 4: What does the useHotkey hook do?

It registers one keyboard shortcut for the life of the component. When the component mounts, the shortcut starts listening. When the component unmounts, the shortcut stops. You pass it a hotkey, a callback and an optional options object.

## 5: What are the parts of a useHotkey call?

The first argument is the hotkey, such as `'Mod+S'`. The second is the callback that runs on a match. The third is an optional options object. The hook returns nothing.

```tsx
import { useHotkey } from "@tanstack/react-hotkeys";

function Editor() {
  useHotkey("Mod+S", () => saveDocument());
  return <textarea />;
}
```

## 6: What is a hotkey string?

It is a text form of a key combination. Modifiers come first, joined with plus signs, and the main key comes last. Examples are `'Escape'`, `'Mod+S'` and `'Mod+Alt+Shift+K'`. The library checks the string when you pass it, so a typo is caught early.

## 7: What does Mod mean?

`Mod` is a shortcut for the main command key on each platform. It maps to Meta (the Command key) on macOS and to Control on Windows and Linux. You write `Mod+S` once, and the same code works on every platform.

## 8: In what order should modifiers go in a hotkey string?

Write them in this order: Mod or Control, then Alt, then Shift, then Meta. For example, write `'Mod+Alt+Shift+K'`, not `'Shift+Mod+K'`. Using the standard order keeps your strings easy to compare and read.

## 9: What does the callback receive?

The callback receives two arguments: the keyboard event and a context object. The context has `hotkey`, which is the string that matched, such as `'Mod+S'`. It also has `parsedChord.modifiers` and `kind`, which tells you whether the match was a chord or a sequence.

```tsx
useHotkey("Mod+S", (event, context) => {
  console.log(context.hotkey); // 'Mod+S'
});
```

## 10: Does useHotkey need a dependency array like useEffect?

No. The hook reads the callback and the options on every render. You do not need to list them in a dependency array, and the latest values are used when the shortcut fires.

## 11: What does the enabled option do?

It turns the shortcut on or off. It accepts a boolean or a function that returns a boolean. The default is `true`. Use it when a shortcut should only work in some states, such as when a dialog is open.

```tsx
useHotkey("Escape", closeDialog, { enabled: isOpen });
```

## 12: What is the target option?

It sets the element that the listener is attached to. The default is `document`, so the shortcut works anywhere on the page. You can pass a narrower element if the shortcut should only work inside one part of the screen.

## 13: What does preventDefault do?

When a shortcut matches, the library calls `preventDefault` on the event so the browser does not run its own action. The default is `true`. Setting it to `'always'` keeps blocking the browser action even when the shortcut is disabled.

## 14: What does stopPropagation do?

It stops the event from moving on to other listeners after the shortcut matches. The default is `true`. Turn it off if another part of the page also needs to see the same key press.

## 15: What is the ignoreInputs option?

It decides whether shortcuts fire while the user is typing in a field. The default is `'auto'`, which skips letter keys inside text fields and other interactive controls. Set it to `false` if the shortcut must fire even when focus is in an input.

## 16: How do you register several shortcuts at once?

Use the `useHotkeys` hook. You pass an array of objects, each with a `hotkey` and a `callback`, and an optional shared options object as the second argument.

```tsx
useHotkeys(
  [
    { hotkey: "Mod+S", callback: save },
    { hotkey: "Mod+Shift+S", callback: saveAs },
  ],
  { enabled: isEditing },
);
```

## 17: How do shared options work with useHotkeys?

The second argument applies to every item in the array. An option set on one item overrides the shared value for that item only. This keeps common settings in one place.

## 18: How do you write a sequence?

Pass an array of steps instead of a single string. For example, `['G', 'H']` means the user presses G and then H. Each step can be a string, an object or a mix of both.

```tsx
useHotkey(["G", "H"], () => goHome());
```

## 19: What is the default time limit between sequence steps?

The default is 1000 milliseconds. If the user waits longer than the timeout between steps, the sequence resets. You can change this with the `timeout` option on that hotkey.

## 20: What does the requireReset option do?

It applies to chords only and defaults to `false`. When it is on, the user has to release the keys before the shortcut can fire again. This stops a held key from firing the same action many times.

## 21: What is HotkeysProvider for?

It is a React provider that sets default options for every hotkey under it. The hook options still win over the provider values. Put it near the top of your app.

```tsx
<HotkeysProvider
  defaultOptions={{ hotkey: { requireReset: true, timeout: 1500 } }}
>
  <App />
</HotkeysProvider>
```

## 22: What is a scope?

A scope is a named area that groups shortcuts. When two active shortcuts overlap, the one in the nested, higher-precedence scope wins. Shortcuts in different scopes do not conflict with each other.

## 23: Does a letter shortcut fire while the user types in a search box?

By default, no. With `ignoreInputs` set to `'auto'`, letter shortcuts pause while focus is in a text field. You can change that per shortcut if the shortcut really must work inside the field.

## 24: What is the conflictBehavior option?

It tells the manager what to do when two registrations overlap on the same target, scope, event type and steps. The default is `'warn'`, which logs a warning. The other values are `'error'`, which throws, and `'allow'`.

## 25: What is the meta option for?

It holds information about a shortcut: `name`, `description` and `group`. The library uses this data for help dialogs, cheat sheets and devtools. You can show a list of shortcuts to the user without writing the list by hand.

## 26: What does the platform option do?

It overrides the platform that the library detects. The values are `'mac'`, `'windows'` and `'linux'`. It is mostly useful in tests, where you want to check Mac behavior on a Linux machine.

## 27: How do you give a different key for Mac and Windows?

Pass an object with a `default` key and a `mac` key. For example, `{ default: 'Mod+Y', mac: 'Mod+Shift+Z' }` uses `Mod+Y` everywhere except macOS, which uses `Mod+Shift+Z`.

```tsx
useHotkey({ default: "Mod+Y", mac: "Mod+Shift+Z" }, redo);
```

## 28: How do you turn off a shortcut on one platform?

Set that platform to `null`. For example, `{ default: 'Ctrl+R', mac: null }` keeps the shortcut on Windows and Linux, and no shortcut is registered on macOS.

## 29: What are alternates?

An alternate is a second key that triggers the same callback. You write `{ default: 'Space', alternates: ['K'] }`, and both Space and K call the function. Every alternate registered for the platform fires the callback.

## 30: What is the object form of a hotkey?

Instead of a string, you can pass an object with fields such as `key`, `mod` and `shift`. For example, `{ key: 'S', mod: true, shift: true }` means Mod+Shift+S. Use this form when strings are hard to build in code.

## 31: What is the physical key form?

You can match the key by its position on the keyboard instead of the character it types. The form `'[KeyW]'` matches the key in the W position, which stays the same on other keyboard layouts. Use it for game-style controls like WASD.

## 32: What does formatForDisplay do?

It turns a hotkey into text that a user can read. On macOS, `Mod+S` shows as a Command symbol and an S. On Windows and Linux, it shows as `Ctrl+S`. Use it to label buttons and menu items.

## 33: Why use this library instead of a plain keydown listener?

A plain listener has to handle many details yourself. You must map Command and Control, skip focused inputs, buttons and open dialogs, and ignore IME composition. The library handles these cases for you, so the code stays short.

## 34: What does validateHotkey do?

It checks a hotkey string or object and reports whether it is valid. Use it when a user types a shortcut in a settings page and you want to show an error before saving. The core package also exports `assertValidHotkey`, which throws instead of returning a result.

## 35: Which framework adapters exist?

The docs list adapters for React, Preact, Vue, Solid, Svelte, Angular, Lit, Alpine, Ember and Octane. The core is framework-agnostic, so you can also use it in plain JavaScript with no framework.

## 36: How do you use the library in plain JavaScript?

Import from the core package and use the singleton manager. Call `getHotkeyManager().register(hotkey, callback)`, and keep the returned handle so you can remove the shortcut later.

```js
import { getHotkeyManager } from "@tanstack/hotkeys";

const handle = getHotkeyManager().register("Mod+S", save);
handle.unregister();
```

## 37: Is TanStack Hotkeys production ready?

The README says the library is in beta and the team is still developing it. Pin the exact version in your project and read the changelog before you upgrade. Test your shortcuts after each upgrade.

## 38: Is the library safe to use with server-side rendering?

The README describes the design as SSR friendly. Shortcuts only start listening in the browser, when the component mounts. Keep your own code that touches `window` or `document` inside effects or browser-only checks.

## 39: What is a shortcut cheat sheet?

It is a list of the shortcuts an app supports, usually shown in a help dialog. TanStack Hotkeys can build this list from the `meta` data you attach to each shortcut. This keeps the help text in sync with the real bindings.

## 40: When would you choose TanStack Hotkeys over a small custom listener?

Choose it when the app has many shortcuts, needs scopes, needs cross-platform modifiers, or lets users change their bindings. A single shortcut on a small page can be handled with a short `keydown` listener. The library pays off as the number of shortcuts grows.

# Moderate Questions (41-80)

## 41: What is getHotkeyManager?

It returns the singleton `HotkeyManager` for the page. It is a shortcut for `HotkeyManager.getInstance()`. All registrations go through this one manager, so conflicts between them can be detected.

## 42: What does register return?

It returns a `HotkeyRegistrationHandle`. The handle lets you read `id` and `isActive`, change the callback, change the options, trigger the callback by hand and remove the registration. Keep the handle if you need any of these later.

## 43: How do you remove a shortcut registered with the core API?

Call `unregister()` on the handle that `register` returned. The shortcut stops firing right away. This is the core-package equivalent of cleanup in a React effect.

## 44: How do you swap the callback without registering again?

Set the `callback` property on the handle. The new function runs on the next match. This is useful when the callback changes often, and you do not want to remove and add the shortcut each time.

## 45: What does handle.trigger do?

It runs the callback by hand and returns a boolean. Use it for a button that should do the same thing as the shortcut. Keeping one code path for both the button and the key press avoids drift.

## 46: What counts as a conflict between two registrations?

A conflict happens when two registrations share the same target, scope, event type and steps. Registrations that differ in any of these do not conflict. The manager then applies the `conflictBehavior` option.

## 47: What happens when conflictBehavior is set to error?

The manager throws an error. It also removes any partial registrations from that same call before it rethrows. The app ends up with no half-registered shortcuts from the failed call.

## 48: How do you let users change a shortcut at runtime?

Store the user's chosen binding, such as `'Mod+Shift+P'`, and pass it to the hook. When the stored value changes, the hook uses the new value. If the value is empty, the shortcut is removed.

```tsx
function PrintShortcut({
  binding,
  onPrint,
}: {
  binding?: string;
  onPrint: () => void;
}) {
  useHotkey(binding, onPrint);
  return null;
}
```

## 49: How do you clear a user binding?

Pass a falsy value: `undefined`, `null` or an empty string. The library removes the registration in that case. Your settings page can use this to let a user turn a shortcut off.

## 50: How do you store user bindings?

Save them as plain strings in a settings store, such as the server or local storage. Validate each string with `validateHotkey` before you save it. Then load and apply them when the app starts.

## 51: How do you check a new binding against the other bindings?

Gather the current bindings, then use `findHotkeyConflicts` to look for overlaps with the new value. Show the conflict to the user in the settings page. Saving without this check can leave two actions on the same key.

## 52: How do you show a shortcut next to a button?

Use `formatForDisplay` to turn the hotkey into a label. The React adapter also has a `useFormatForDisplay` hook for the same job inside a component. Keep the label and the registered hotkey in one place so they cannot drift apart.

## 53: How do you make shortcuts readable for screen readers?

Use `formatForAria`. It returns a text form of the key combination that a screen reader can say clearly. The React adapter has a `useFormatForAria` hook for this.

## 54: How do you build a help dialog from the registrations?

Set the `meta` option on each shortcut, with `name`, `description` and `group`. Then read the list of registrations and group them for display. Each shortcut shows once, with the same text the code uses.

## 55: How does a dialog take over the keyboard?

Give the dialog its own scope, and register its shortcuts there. Shortcuts in the nested scope win over overlapping shortcuts in the page scope. Close the dialog to end its shortcuts.

## 56: How does Mod behave on Mac and Windows?

On macOS, `Mod` means Meta, the Command key. On Windows and Linux, it means Control. A single `Mod+S` registration matches Command+S on a Mac and Control+S on other systems.

## 57: How do you make a shortcut work only when a condition is true?

Pass a function to `enabled`, or pass a boolean that changes with state. The shortcut only fires when the value is `true`. This is simpler than adding a check inside the callback.

```tsx
useHotkey("Mod+Enter", submit, { enabled: () => form.isValid });
```

## 58: How do you make a shortcut work inside a text field?

Set `ignoreInputs` to `false`. Use this only for shortcuts that need to work while typing, such as a save key. Letter shortcuts inside a field are usually a bad idea because they block normal typing.

## 59: What does ignoreDefaultPrevented do?

When it is `true`, the library skips events that another listener has already marked as prevented. This stops two handlers from running on the same key press. The default is `false`.

## 60: What is eventType used for?

It sets which keyboard event starts a match. The default is `'keydown'`. Set it to `'keyup'` when the action should run after the key is released.

## 61: What does the capture option do?

It makes the listener run in the capture phase, before the event reaches the target element. The default is `false`. Use it when your shortcut must run before other handlers on the page.

## 62: How do you limit a shortcut to one element?

Pass the element to the `target` option. The shortcut fires only for key presses that happen inside that element. Make sure the element exists before the shortcut is registered, because a missing target leaves the registration inactive.

## 63: How do sequence timeouts work with the timeout option?

The `timeout` value is the largest allowed gap between two steps. If the user waits longer, the sequence resets and the next key starts over. Set a longer timeout for slow typists and a shorter one for quick commands.

## 64: How does target work for a sequence?

A sequence with a `target` only moves forward when the presses happen inside that element. Key presses elsewhere on the page do not advance it. This keeps a sequence inside a panel from firing from unrelated typing.

## 65: What is the difference between a chord and a sequence?

A chord is one key combination, such as `Mod+S`, pressed at once. A sequence is a list of steps pressed one after another, such as `['G', 'H']`. Chords use `requireReset` and sequences use `timeout`.

## 66: What does a key-state tracker do?

It keeps track of which keys are held down right now. The core package exports `KeyStateTracker` and `getKeyStateTracker`. Use it when you need to know whether a modifier is pressed outside a shortcut match.

## 67: Why might a shortcut not fire?

Check the common causes first. The `enabled` value may be `false`. The focus may be inside a text field with `ignoreInputs` on. The platform may not match a per-platform entry, or the shortcut may be in a scope that is not active.

## 68: How do you test a shortcut in a unit test?

Render the component, then dispatch a keyboard event on `document`. In the test, pass `platform: 'mac'` or `'windows'` so `Mod` resolves the way you expect. Then check that the callback ran.

```js
document.dispatchEvent(
  new KeyboardEvent("keydown", { key: "s", metaKey: true }),
);
```

## 69: What does parseHotkey do?

It turns a hotkey string into a structured object. The object separates the modifiers from the main key. Use it when your code needs to read or compare the parts of a hotkey.

## 70: What does normalizeHotkey do?

It converts a hotkey into one standard form. Two strings that mean the same key combination become the same value after normalizing. Normalize user input before you compare or store it.

## 71: Why does keyboard layout matter for shortcuts?

Some keys produce different characters on other layouts. A shortcut written with a character, such as `'S'`, follows the character. A physical key form, such as `'[KeyS]'`, follows the key position. Choose the form that matches what the user expects.

## 72: How does useKeyboardLayout help?

It gives you access to the current keyboard layout data. You can use it to show the right label for the key the user actually has. The core package also exports `loadKeyboardLayout` for the same purpose outside React.

## 73: What is the AppHotkeys API for?

It lets you declare the app's shortcuts in one place. The landing page says declared shortcuts can feed a cheat sheet and a settings page. Use it when many parts of the app need the same list.

## 74: How does a shortcut clean up when a component unmounts?

The React hook registers the shortcut while the component is mounted. When the component unmounts, the registration is removed. You do not write a cleanup function yourself.

## 75: How do you handle a shortcut that must run in many components?

Put the logic in one shared function, and call it from each component's `useHotkey`. Pick one component to own the registration if the same key would conflict. This keeps the behavior in one place.

## 76: How do you get the list of registered shortcuts in React?

Use the `useHotkeyRegistrations` hook from the React adapter. It gives you the current registrations, so you can show them in a debug panel or a help page. Check the API reference for the exact shape of the returned data.

## 77: How does the hotkey recorder work?

The recorder captures the key presses a user makes while it is active. It then validates the result and can check for conflicts before saving. The core exports `HotkeyRecorder`, and the React adapter has `useHotkeyRecorder`. Use it to build a "press the keys you want" field.

## 78: Why use typed hotkey strings?

The library types the hotkey argument, so the editor can suggest valid keys and flag invalid combinations. A typo in a key name becomes a compile error. This is one of the main reasons to use the library in TypeScript code.

## 79: How do you show a hint when the user holds the Command or Option key?

The landing page describes modifier hints. Holding Command or Option reveals the shortcuts for a button. The React adapter has a `useHotkeyHint` hook for this. Check the docs for the exact options, as they are not covered here.

## 80: What is one common mistake when adding shortcuts to a large app?

Teams often register the same key in two places without noticing. Two registrations on the same target, scope and steps count as a conflict. Keep the `conflictBehavior` default of `'warn'` so the warning shows up in development, keep the shortcut list in one file, and review it when you add a new feature.

# Advanced Questions (81-120)

## 81: Why is the core package separate from the React adapter?

The core holds the matching logic, the manager and the parsing, and it has no UI code. Each framework adapter only wraps the core with its own hooks or components. This lets one matching engine serve React, Vue, Svelte and the others, so fixes land in one place.

## 82: Why do the core and React adapter have different version numbers?

They are separate packages, and each one has its own release history. At the time of writing, the core is at 0.45.0 and the React adapter is at 0.33.0. The adapter pins a core version as a dependency, so check the adapter's dependency range when you upgrade.

## 83: Why does a shared core matter when two copies of the package end up in one bundle?

The core keeps one singleton manager, found with `HotkeyManager.getInstance()`. If your bundle contains two copies of the core, each copy has its own manager. Shortcuts registered in one copy will not see conflicts from the other. Deduplicate the package in your lock file and bundler setup.

## 84: How does the React hook keep callbacks fresh?

The hook reads the callback and options on every render. The registration always has the latest values, so you do not need a dependency array. This avoids the stale closure problem that people often hit with `useEffect` listeners.

## 85: How do you keep server-rendered pages free of broken shortcuts?

Shortcuts only register on mount in the browser, so the server does not run the listeners. Avoid reading `window` or `document` in render code. Put any browser-only setup inside effects, and keep the default `document` target for global shortcuts.

## 86: How does matching handle a shortcut that uses Shift?

Shift can change the character a key produces. On a US layout, Shift+1 produces an exclamation mark, and other layouts put different symbols on that key. Decide whether your shortcut is keyed to the character or to the physical position, then test it on the layouts your users run.

## 87: Why are physical codes useful for games and editors?

A physical code such as `'[KeyW]'` stays on the same key position across layouts. A game that uses WASD keeps working on AZERTY keyboards. A text-based key like `'W'` would move to another key on those layouts.

## 88: How does precedence work between nested scopes?

When two active shortcuts overlap, the one in the nested scope takes precedence. Registrations in sibling scopes do not conflict. Think of scopes as layers: the top layer that is active handles the key first.

## 89: How does sequence matching work internally?

The matcher keeps track of how many steps have matched so far. Each key press either advances the sequence, completes it, or resets it. A timer enforces the timeout between steps. The core exports `createSequenceMatcher`, which is the piece that does this work.

## 90: What is the lifecycle of a registration handle?

A handle starts active when the registration succeeds. It becomes inactive when you call `unregister`, or when the hotkey is invalid or the target is `null`. Check `isActive` before you assume the shortcut is live.

## 91: Should you use the warn or error conflict behavior in production?

Use `'warn'` in development so you see the problem and the app keeps running. Use `'error'` in test or CI builds so a conflict fails the build. Throwing in production can break a whole screen because of one duplicate key, so think about the user impact first.

## 92: How do you keep many shortcuts fast?

Register shortcuts once, not on every render. Use `useHotkeys` to group related shortcuts. Narrow the `target` for shortcuts that only matter in one part of the page, so events outside that element do not run the matcher.

## 93: Why does preventDefault set to always matter?

The default `preventDefault` only blocks the browser action while the shortcut is enabled. With `'always'`, the browser action stays blocked even when the shortcut is off. This matters for keys like Command+S, where you do not want the browser save dialog to open while your editor is busy.

## 94: How does capture interact with stopPropagation?

With `capture` set to `true`, your listener runs before the event reaches the target. If `stopPropagation` is also on, other handlers on the page never see the key. Use this pair carefully, because a third-party widget may stop working.

## 95: How do you avoid running a shortcut twice when two handlers see the same event?

Use `ignoreDefaultPrevented`. When another handler has already called `preventDefault`, your shortcut skips the event. Pick one owner for each key so the logic does not run twice.

## 96: How would you design a user rebinding feature?

Store bindings as strings per user. Validate each new string, then check it against all other bindings for conflicts. Apply the new value through the hook, and keep a reset-to-defaults path. Store per-platform defaults too, so a Mac user does not inherit a Control-based default.

## 97: How do you test rebinding without a real keyboard?

Dispatch synthetic `KeyboardEvent` objects on `document` in your test. Pass a fixed `platform` option so `Mod` resolves the same way on every CI runner. Cover the cases of a new binding, a cleared binding and a conflict.

## 98: What does WCAG say about single-key shortcuts?

WCAG 2.1.4, Character Key Shortcuts, asks that single letter or punctuation shortcuts can be turned off, remapped, or only active when a component has focus. Design your app so single-letter shortcuts meet one of these rules. A user-editable binding list helps you meet this rule.

## 99: Why should shortcuts ignore IME composition?

When a user types with an input method editor, the keys build up text before the final character is chosen. A shortcut that fires during that step can interrupt the typing. The landing page lists IME composition among the cases the library covers, so you do not need a custom check for it.

## 100: Why do iframes need special care with shortcuts?

Keyboard events do not cross from a parent page into an iframe. A shortcut on the parent does not see key presses made inside the frame. Register a shortcut inside the frame's own document when the user needs it there.

## 101: How would you add a save shortcut to a single-page app with a modal?

Register `Mod+S` on the page scope, so it works in the editor. Open the modal in its own scope with an `Escape` shortcut that closes it. Disable the save shortcut while the modal is open with the `enabled` option, so the user does not save twice.

## 102: How do exclusive scopes work?

The landing page describes an exclusive scope that owns the keyboard while a dialog is open. Other shortcuts stop firing until the dialog closes. Check the API reference for the exact option name, since it is not covered in this file.

## 103: What role does the devtools package play?

The landing page says devtools show registered shortcuts and let you watch them fire. Use them during development to find conflicts and dead shortcuts. They save time compared with adding console logs to each callback.

## 104: How do you move a legacy keydown listener to the library?

List every existing listener and its key, then replace them one at a time with `useHotkey` calls. Keep the old behavior for focus rules, such as skipping inputs, by checking the `ignoreInputs` default. Test each shortcut after each move.

## 105: How does the library decide which key a user meant with Mod?

It uses the platform, detected at runtime or set with the `platform` option. On macOS the match uses Meta, and elsewhere it uses Control. A shortcut written with `Mod` stays the same in your code, and the library does the translation.

## 106: What is the trade-off between a string and an object hotkey?

Strings are short and easy to read in code and in stored settings. Objects are clearer when a key is built from parts, and they are easier to edit in code. Pick one style for your project and use it everywhere.

## 107: How do you handle a per-platform binding that should be disabled on one platform?

Set that platform to `null`. The shortcut then has no registration on that platform. This is clearer than skipping the call with a condition, because the rule lives in the hotkey definition.

## 108: Why do sequences need a timeout?

Without a timeout, a single G pressed long ago could combine with a later H and fire an action by mistake. The timeout limits the gap, so a sequence only fires when the steps are close together. The default is 1000 milliseconds.

## 109: How would you add vim-style navigation?

Use sequences like `['G', 'G']` for jump-to-top. Set a `target` so the sequence only works in the list, not in a search box. Set `ignoreInputs` to its default so typing in fields does not trigger navigation.

```tsx
useHotkey(["G", "G"], scrollToTop, { ignoreInputs: "auto" });
```

Pass a `target` option that points at the list element when the sequence should only work there.

## 110: What does the hold-to-talk pattern need?

It needs a shortcut for key down and another for key up, which uses `eventType: 'keyup'`. Use `requireReset` when you want the action to fire once per press. Test it with a held key in the browser, not only in unit tests.

## 111: How do you keep the rebinding UI in sync with the code?

Read the registrations and the `meta` data from the manager, instead of keeping a second list. The settings page then shows the same shortcuts the app uses. This removes the risk of a help page that lists keys the code no longer handles.

## 112: How does the type system help with hotkeys?

The hook uses a generic type parameter, so TypeScript checks the hotkey string at the call site. A misspelled key or an invalid modifier order shows up as a type error. The callback context type also changes based on whether the hotkey is a chord or a sequence.

## 113: What is the difference between validateHotkey and assertValidHotkey?

`validateHotkey` returns a result you can inspect, so a settings form can show an error message. `assertValidHotkey` throws when the value is invalid. Use the first for user input and the second for hotkeys you write in code.

## 114: How do you use findHotkeyConflicts in a settings screen?

Pass the candidate binding and the current bindings, then show each conflict the function returns. Let the user pick another key or clear the other binding. Do this before you save, not after the shortcut has already been registered.

## 115: What does the recorder need to handle well?

It must reject keys the user should not bind, such as a bare Tab that breaks focus. It must also let the user cancel with Escape. Validate the recorded result with the same rules you use for typed strings.

## 116: When should you use keyup or requireReset instead of the default?

Use `keyup` when the action should happen after release, such as stopping a recording. Use `requireReset` when a held key must not repeat the action. The default keydown with no reset is right for most one-off commands.

## 117: What is the risk of putting global shortcuts on window?

A shortcut on `window` can run while the user is inside another app, a browser extension or an embedded widget. It can also clash with browser shortcuts. Keep global shortcuts few, and attach them to the narrowest target that still works.

## 118: Are keyboard shortcuts a security control?

No. A shortcut only runs code in the page. It does not decide who can perform an action, so the server must still check permissions. Treat shortcuts as a convenience for the user, not as a gate.

## 119: What does bundle size mean for a hotkeys library?

Import only the functions you use, so unused parts can be removed during the build. Keep the adapter and the core in your dependency graph as one version. Check the bundle size of your app after you add the library.

## 120: When is TanStack Hotkeys the wrong choice?

It is the wrong choice for a page with one or two shortcuts and no need for scopes, rebinding or cross-platform rules. A small `keydown` listener is easier to read in that case. Also consider the beta status, and whether your team can follow API changes until the library is stable.
