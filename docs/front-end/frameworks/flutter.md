# Flutter Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 Flutter interview questions: 50 easy, 50 moderate and 50 advanced. The answers target Flutter 3.50 and Dart 3.14, the current stable release. Code examples are written in Dart, since Dart is the only language Flutter apps are written in.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Flutter?](#1-what-is-flutter)
- [2: What is Dart and why does Flutter use it?](#2-what-is-dart-and-why-does-flutter-use-it)
- [3: What is a widget?](#3-what-is-a-widget)
- [4: What is the difference between StatelessWidget and StatefulWidget?](#4-what-is-the-difference-between-statelesswidget-and-statefulwidget)
- [5: What does the build method do?](#5-what-does-the-build-method-do)
- [6: What is hot reload and how is it different from hot restart?](#6-what-is-hot-reload-and-how-is-it-different-from-hot-restart)
- [7: What does the const keyword do for widgets?](#7-what-does-the-const-keyword-do-for-widgets)
- [8: What is BuildContext?](#8-what-is-buildcontext)
- [9: What is the difference between MaterialApp and CupertinoApp?](#9-what-is-the-difference-between-materialapp-and-cupertinoapp)
- [10: How do you put widgets in a column or a row?](#10-how-do-you-put-widgets-in-a-column-or-a-row)
- [11: What is the difference between Container and SizedBox?](#11-what-is-the-difference-between-container-and-sizedbox)
- [12: What does Expanded do inside a Row or Column?](#12-what-does-expanded-do-inside-a-row-or-column)
- [13: How do you add padding to a widget?](#13-how-do-you-add-padding-to-a-widget)
- [14: How do you move to another screen?](#14-how-do-you-move-to-another-screen)
- [15: What is a Scaffold?](#15-what-is-a-scaffold)
- [16: What is setState and when do you call it?](#16-what-is-setstate-and-when-do-you-call-it)
- [17: What is a Key in Flutter?](#17-what-is-a-key-in-flutter)
- [18: How do you build a long scrollable list?](#18-how-do-you-build-a-long-scrollable-list)
- [19: How do async and await work in Dart?](#19-how-do-async-and-await-work-in-dart)
- [20: What is the difference between a Future and a Stream?](#20-what-is-the-difference-between-a-future-and-a-stream)
- [21: What is null safety in Dart?](#21-what-is-null-safety-in-dart)
- [22: What is the difference between final and const in Dart?](#22-what-is-the-difference-between-final-and-const-in-dart)
- [23: What are named and optional parameters in Dart?](#23-what-are-named-and-optional-parameters-in-dart)
- [24: What is the pubspec.yaml file?](#24-what-is-the-pubspecyaml-file)
- [25: How do you add a package to a Flutter project?](#25-how-do-you-add-a-package-to-a-flutter-project)
- [26: What do main and runApp do?](#26-what-do-main-and-runapp-do)
- [27: How do you show an image from the assets folder or from the internet?](#27-how-do-you-show-an-image-from-the-assets-folder-or-from-the-internet)
- [28: How do you style text?](#28-how-do-you-style-text)
- [29: How do you read the app theme inside a widget?](#29-how-do-you-read-the-app-theme-inside-a-widget)
- [30: What is MediaQuery used for?](#30-what-is-mediaquery-used-for)
- [31: How do you handle a button tap?](#31-how-do-you-handle-a-button-tap)
- [32: How do you read text from a TextField?](#32-how-do-you-read-text-from-a-textfield)
- [33: What is the difference between dart:core and dart:async?](#33-what-is-the-difference-between-dartcore-and-dartasync)
- [34: What is the difference between a Future and then or await?](#34-what-is-the-difference-between-a-future-and-then-or-await)
- [35: What does flutter doctor do?](#35-what-does-flutter-doctor-do)
- [36: What is the difference between flutter run and flutter build?](#36-what-is-the-difference-between-flutter-run-and-flutter-build)
- [37: What is a Stack widget?](#37-what-is-a-stack-widget)
- [38: What is the difference between Center and Align?](#38-what-is-the-difference-between-center-and-align)
- [39: How do you lock the screen to portrait mode?](#39-how-do-you-lock-the-screen-to-portrait-mode)
- [40: What are initializing formal parameters in a Dart constructor?](#40-what-are-initializing-formal-parameters-in-a-dart-constructor)
- [41: What is the difference between var, dynamic and Object?](#41-what-is-the-difference-between-var-dynamic-and-object)
- [42: What is a mixin in Dart?](#42-what-is-a-mixin-in-dart)
- [43: How do you create lists and maps in Dart?](#43-how-do-you-create-lists-and-maps-in-dart)
- [44: How does string interpolation work in Dart?](#44-how-does-string-interpolation-work-in-dart)
- [45: What do the operators ?., ?? and ??= do?](#45-what-do-the-operators---and--do)
- [46: What does the cascade operator do?](#46-what-does-the-cascade-operator-do)
- [47: What is a GestureDetector?](#47-what-is-a-gesturedetector)
- [48: What is InkWell and how is it different from GestureDetector?](#48-what-is-inkwell-and-how-is-it-different-from-gesturedetector)
- [49: How do you show an icon?](#49-how-do-you-show-an-icon)
- [50: What is flutter analyze and analysis_options.yaml?](#50-what-is-flutter-analyze-and-analysis_optionsyaml)

### Moderate Questions (51-100)

- [51: What happens inside Flutter when setState is called?](#51-what-happens-inside-flutter-when-setstate-is-called)
- [52: What are the three trees in Flutter?](#52-what-are-the-three-trees-in-flutter)
- [53: What is an InheritedWidget and how does Theme use it?](#53-what-is-an-inheritedwidget-and-how-does-theme-use-it)
- [54: How does the provider package manage state?](#54-how-does-the-provider-package-manage-state)
- [55: What is Riverpod and how does ref.watch work?](#55-what-is-riverpod-and-how-does-refwatch-work)
- [56: What is the BLoC pattern and what is a Cubit?](#56-what-is-the-bloc-pattern-and-what-is-a-cubit)
- [57: When do you use ChangeNotifier and ValueNotifier?](#57-when-do-you-use-changenotifier-and-valuenotifier)
- [58: What is the difference between Navigator 1.0 and Navigator 2.0?](#58-what-is-the-difference-between-navigator-10-and-navigator-20)
- [59: How do you define named routes?](#59-how-do-you-define-named-routes)
- [60: How do you pass data to a route and get a result back?](#60-how-do-you-pass-data-to-a-route-and-get-a-result-back)
- [61: What are FutureBuilder and StreamBuilder?](#61-what-are-futurebuilder-and-streambuilder)
- [62: What is the problem with using BuildContext after an await?](#62-what-is-the-problem-with-using-buildcontext-after-an-await)
- [63: When do you use ValueKey, GlobalKey and UniqueKey?](#63-when-do-you-use-valuekey-globalkey-and-uniquekey)
- [64: How does ListView.builder keep long lists fast?](#64-how-does-listviewbuilder-keep-long-lists-fast)
- [65: What is a sliver and how do you use CustomScrollView?](#65-what-is-a-sliver-and-how-do-you-use-customscrollview)
- [66: How do you validate a form in Flutter?](#66-how-do-you-validate-a-form-in-flutter)
- [67: How do you call native code with a platform channel?](#67-how-do-you-call-native-code-with-a-platform-channel)
- [68: What is Pigeon and why use it?](#68-what-is-pigeon-and-why-use-it)
- [69: When do you use compute or Isolate.run?](#69-when-do-you-use-compute-or-isolaterun)
- [70: How do you run several async calls at the same time?](#70-how-do-you-run-several-async-calls-at-the-same-time)
- [71: How do you call an HTTP API and parse JSON?](#71-how-do-you-call-an-http-api-and-parse-json)
- [72: What are records in Dart 3?](#72-what-are-records-in-dart-3)
- [73: How does pattern matching work in Dart 3?](#73-how-does-pattern-matching-work-in-dart-3)
- [74: What are sealed classes and why use them for UI state?](#74-what-are-sealed-classes-and-why-use-them-for-ui-state)
- [75: What are extension methods in Dart?](#75-what-are-extension-methods-in-dart)
- [76: How do you store small key-value data on the device?](#76-how-do-you-store-small-key-value-data-on-the-device)
- [77: What are implicit animations?](#77-what-are-implicit-animations)
- [78: How do explicit animations work?](#78-how-do-explicit-animations-work)
- [79: What is a Hero animation?](#79-what-is-a-hero-animation)
- [80: How do you set up light and dark themes?](#80-how-do-you-set-up-light-and-dark-themes)
- [81: How do you build a layout that adapts to screen size?](#81-how-do-you-build-a-layout-that-adapts-to-screen-size)
- [82: How do you reduce memory used by large images?](#82-how-do-you-reduce-memory-used-by-large-images)
- [83: How do you write a unit test in Flutter?](#83-how-do-you-write-a-unit-test-in-flutter)
- [84: How do you test a widget?](#84-how-do-you-test-a-widget)
- [85: What is the integration_test package used for?](#85-what-is-the-integration_test-package-used-for)
- [86: What are golden tests?](#86-what-are-golden-tests)
- [87: How do you mock a dependency in a test?](#87-how-do-you-mock-a-dependency-in-a-test)
- [88: What is a service locator and how is get_it used?](#88-what-is-a-service-locator-and-how-is-get_it-used)
- [89: What are the build modes in Flutter?](#89-what-are-the-build-modes-in-flutter)
- [90: How do you avoid unnecessary rebuilds?](#90-how-do-you-avoid-unnecessary-rebuilds)
- [91: What is Impeller and why did Flutter add it?](#91-what-is-impeller-and-why-did-flutter-add-it)
- [92: What is shader compilation jank?](#92-what-is-shader-compilation-jank)
- [93: Why must controllers be disposed?](#93-why-must-controllers-be-disposed)
- [94: What are build flavors?](#94-what-are-build-flavors)
- [95: How do you pass build-time values into Dart code?](#95-how-do-you-pass-build-time-values-into-dart-code)
- [96: How do you handle deep links in Flutter?](#96-how-do-you-handle-deep-links-in-flutter)
- [97: How do push notifications work in Flutter?](#97-how-do-push-notifications-work-in-flutter)
- [98: How do you make a widget accessible to screen readers?](#98-how-do-you-make-a-widget-accessible-to-screen-readers)
- [99: How do you add multiple languages to a Flutter app?](#99-how-do-you-add-multiple-languages-to-a-flutter-app)
- [100: How do you catch and report errors that happen in the app?](#100-how-do-you-catch-and-report-errors-that-happen-in-the-app)

### Advanced Questions (101-150)

- [101: What are the phases of a frame in Flutter?](#101-what-are-the-phases-of-a-frame-in-flutter)
- [102: How does Impeller draw a frame?](#102-how-does-impeller-draw-a-frame)
- [103: How do layout constraints work?](#103-how-do-layout-constraints-work)
- [104: How does Flutter decide whether to reuse an element?](#104-how-does-flutter-decide-whether-to-reuse-an-element)
- [105: Why does a const widget skip rebuilding?](#105-why-does-a-const-widget-skip-rebuilding)
- [106: When would you write a custom RenderObject?](#106-when-would-you-write-a-custom-renderobject)
- [107: What do CustomPainter and RepaintBoundary do?](#107-what-do-custompainter-and-repaintboundary-do)
- [108: How do isolates share data?](#108-how-do-isolates-share-data)
- [109: How does Dart manage memory?](#109-how-does-dart-manage-memory)
- [110: What is the difference between the AOT and JIT compilers in Dart?](#110-what-is-the-difference-between-the-aot-and-jit-compilers-in-dart)
- [111: How does Flutter web render the UI?](#111-how-does-flutter-web-render-the-ui)
- [112: How do you build Flutter web to use WebAssembly?](#112-how-do-you-build-flutter-web-to-use-webassembly)
- [113: What does sound null safety guarantee?](#113-what-does-sound-null-safety-guarantee)
- [114: What are extension types in Dart?](#114-what-are-extension-types-in-dart)
- [115: What are class modifiers in Dart 3?](#115-what-are-class-modifiers-in-dart-3)
- [116: How would you structure a large Flutter app?](#116-how-would-you-structure-a-large-flutter-app)
- [117: What is the repository pattern in a Flutter app?](#117-what-is-the-repository-pattern-in-a-flutter-app)
- [118: Why should you depend on abstract classes instead of concrete ones?](#118-why-should-you-depend-on-abstract-classes-instead-of-concrete-ones)
- [119: How would you design offline support?](#119-how-would-you-design-offline-support)
- [120: How does flutter_secure_storage protect data?](#120-how-does-flutter_secure_storage-protect-data)
- [121: Can you keep an API key secret in a Flutter app?](#121-can-you-keep-an-api-key-secret-in-a-flutter-app)
- [122: What does obfuscation do in a Flutter build?](#122-what-does-obfuscation-do-in-a-flutter-build)
- [123: How do you reduce the size of a release app?](#123-how-do-you-reduce-the-size-of-a-release-app)
- [124: How can you speed up the first screen of a large app?](#124-how-can-you-speed-up-the-first-screen-of-a-large-app)
- [125: What are deferred components on Android?](#125-what-are-deferred-components-on-android)
- [126: What are platform views and when do you use them?](#126-what-are-platform-views-and-when-do-you-use-them)
- [127: What is dart:ffi used for?](#127-what-is-dartffi-used-for)
- [128: How do you build a plugin that supports many platforms?](#128-how-do-you-build-a-plugin-that-supports-many-platforms)
- [129: How do you run background work when the app is closed?](#129-how-do-you-run-background-work-when-the-app-is-closed)
- [130: What are the limits of hot reload?](#130-what-are-the-limits-of-hot-reload)
- [131: How would you set up CI for a Flutter project?](#131-how-would-you-set-up-ci-for-a-flutter-project)
- [132: How do you find the cause of jank in the UI?](#132-how-do-you-find-the-cause-of-jank-in-the-ui)
- [133: How do you find a memory leak in a Flutter app?](#133-how-do-you-find-a-memory-leak-in-a-flutter-app)
- [134: How do you make a long list with many items faster?](#134-how-do-you-make-a-long-list-with-many-items-faster)
- [135: How do you make an animation run at a steady frame rate?](#135-how-do-you-make-an-animation-run-at-a-steady-frame-rate)
- [136: How does the gesture arena decide which gesture wins?](#136-how-does-the-gesture-arena-decide-which-gesture-wins)
- [137: How do you make an app work with a keyboard and focus?](#137-how-do-you-make-an-app-work-with-a-keyboard-and-focus)
- [138: Why can intrinsic size widgets be slow?](#138-why-can-intrinsic-size-widgets-be-slow)
- [139: How does text layout work and why is it expensive?](#139-how-does-text-layout-work-and-why-is-it-expensive)
- [140: How do you keep state after the app is killed and restored?](#140-how-do-you-keep-state-after-the-app-is-killed-and-restored)
- [141: How do you react to app lifecycle changes?](#141-how-do-you-react-to-app-lifecycle-changes)
- [142: How would you design a custom page transition?](#142-how-would-you-design-a-custom-page-transition)
- [143: How would you design an offline-first chat app?](#143-how-would-you-design-an-offline-first-chat-app)
- [144: How would you track down dropped frames in a long list?](#144-how-would-you-track-down-dropped-frames-in-a-long-list)
- [145: How would you move a large app from setState to Riverpod?](#145-how-would-you-move-a-large-app-from-setstate-to-riverpod)
- [146: How do you refresh an expired auth token with Dio?](#146-how-do-you-refresh-an-expired-auth-token-with-dio)
- [147: How do you choose between Bloc and Riverpod for a large team?](#147-how-do-you-choose-between-bloc-and-riverpod-for-a-large-team)
- [148: What are the trade-offs of one Flutter codebase for web, mobile and desktop?](#148-what-are-the-trade-offs-of-one-flutter-codebase-for-web-mobile-and-desktop)
- [149: What does a good testing strategy look like for a Flutter app?](#149-what-does-a-good-testing-strategy-look-like-for-a-flutter-app)
- [150: How would you reduce cold start time for a large app?](#150-how-would-you-reduce-cold-start-time-for-a-large-app)

---

# Easy Questions (1-50)

## 1: What is Flutter?

Flutter is an open source UI toolkit from Google. You use it to build apps for mobile, web, desktop and embedded devices from one Dart codebase. Flutter draws every pixel itself through its rendering engine, so the look of the app is the same on each platform.

## 2: What is Dart and why does Flutter use it?

Dart is a client-optimized language from Google. Flutter uses it because Dart compiles ahead of time to native machine code for release builds, which gives fast startup and smooth frames. In debug mode, Dart runs with a just-in-time compiler, which is what makes hot reload possible.

## 3: What is a widget?

A widget is a description of a part of the user interface. In Flutter, almost everything is a widget: text, buttons, padding, layout rules and even the app itself. Widgets are immutable, so when something changes you build a new widget tree and Flutter updates the screen to match.

## 4: What is the difference between StatelessWidget and StatefulWidget?

A StatelessWidget has no internal state that changes over time. It only depends on its constructor arguments and the context. A StatefulWidget pairs with a State object that holds data which can change, and calling setState tells Flutter to rebuild that part of the UI.

```dart
class Counter extends StatefulWidget {
  const Counter({super.key});

  @override
  State<Counter> createState() => _CounterState();
}

class _CounterState extends State<Counter> {
  int _count = 0;

  @override
  Widget build(BuildContext context) {
    return TextButton(
      onPressed: () => setState(() => _count++),
      child: Text('Taps: $_count'),
    );
  }
}
```

## 5: What does the build method do?

The build method returns the widget tree that describes how a widget should look right now. Flutter calls it when the widget is first shown and again whenever it needs a refresh, such as after setState. The build method should be fast and free of side effects, because Flutter may call it many times.

## 6: What is hot reload and how is it different from hot restart?

Hot reload injects updated source code into the running Dart virtual machine and rebuilds the widget tree. It keeps the current state of the app, so you can see a change in about a second. Hot restart starts the app again from the beginning and resets all state, but it still skips the full native rebuild. Some changes, such as edits to global variables or main, need a hot restart or a full run.

## 7: What does the const keyword do for widgets?

When a widget is created with const, Flutter can reuse the same instance instead of building a new one. If a parent rebuilds, Flutter sees that the const widget is identical to the old one and skips rebuilding it. Use const for any widget whose arguments never change.

```dart
// This Text is built once and reused on every parent rebuild.
const Text('Welcome');
```

## 8: What is BuildContext?

BuildContext is a handle to a widget's location in the element tree. You use it to find things higher up the tree, such as the Theme, the MediaQuery data or a Navigator. It is passed into the build method, and it is valid only while the widget stays mounted.

## 9: What is the difference between MaterialApp and CupertinoApp?

MaterialApp gives you Material Design widgets, theming and navigation defaults. CupertinoApp gives you the iOS style widgets from the Cupertino library. You can use either one as the root of the app, depending on the look you want. Many teams use MaterialApp on all platforms because Material widgets work everywhere.

## 10: How do you put widgets in a column or a row?

The Column widget places its children from top to bottom, and the Row widget places them from left to right. Both take a children list and have mainAxisAlignment and crossAxisAlignment properties to control spacing and alignment.

```dart
Column(
  mainAxisAlignment: MainAxisAlignment.center,
  children: [
    Text('Title'),
    SizedBox(height: 8),
    Text('Subtitle'),
  ],
);
```

## 11: What is the difference between Container and SizedBox?

SizedBox is a simple box with a fixed width, height or both, and it is cheap to build. Container can do much more: padding, margin, decoration, alignment and transforms. If you only need a fixed size or spacing, use SizedBox because it does less work.

## 12: What does Expanded do inside a Row or Column?

Expanded makes its child fill the remaining space along the main axis of the parent Row or Column. If several children are wrapped in Expanded, they share the free space according to their flex value. Without Expanded, a long child can overflow the screen and show the yellow and black overflow warning.

## 13: How do you add padding to a widget?

You can wrap the widget in a Padding widget, or set the padding property on a Container. Padding only adds space inside the parent edge of the widget, while margin on a Container adds space outside it. Wrapping in Padding is the most direct way to add space when you do not need decoration.

```dart
Padding(
  padding: EdgeInsets.symmetric(horizontal: 16, vertical: 8),
  child: Text('Hello'),
);
```

## 14: How do you move to another screen?

You use the Navigator to push a new route onto the stack. The simplest way is Navigator.push with a MaterialPageRoute. To go back, call Navigator.pop, which removes the current route.

```dart
Navigator.of(context).push(
  MaterialPageRoute(builder: (context) => const DetailsScreen()),
);
```

## 15: What is a Scaffold?

Scaffold is a layout widget from the Material library that provides the basic screen structure. It has slots for an app bar, a body, a floating action button, a drawer, a bottom navigation bar and a snack bar. Most screens in a Material app use Scaffold as the outermost widget.

## 16: What is setState and when do you call it?

setState tells Flutter that the internal state of a State object has changed, so it should call build again. You pass a callback that changes the fields, and then Flutter rebuilds the widget. Call setState only when the change affects what is shown on screen, and never call it after the widget has been disposed.

## 17: What is a Key in Flutter?

A Key is an identifier that Flutter uses to match old widgets with new ones during a rebuild. Keys matter most in lists where items move, are added or are removed. Without keys, Flutter matches widgets by position and type, which can lead to wrong state being shown.

## 18: How do you build a long scrollable list?

Use ListView.builder. It creates only the items that are visible on screen and builds the rest as the user scrolls. Passing a plain list of children to ListView builds every item at once, which is slow for long lists.

```dart
ListView.builder(
  itemCount: items.length,
  itemBuilder: (context, index) => ListTile(title: Text(items[index])),
);
```

## 19: How do async and await work in Dart?

The async keyword marks a function that returns a Future. Inside it, await pauses that function until the Future completes, without blocking the UI thread. The code reads like normal sequential code, but it runs asynchronously.

```dart
Future<String> loadName() async {
  await Future.delayed(const Duration(seconds: 1));
  return 'Ada';
}
```

## 20: What is the difference between a Future and a Stream?

A Future produces a single value, or an error, once in the future. A Stream produces a sequence of values over time, such as user input events or messages from a socket. You listen to a Stream with listen or with the await for loop, and you use StreamBuilder to show its latest value in the UI.

## 21: What is null safety in Dart?

Null safety means a type cannot hold null unless you say it can. A type like String never holds null, while String? may hold null. The compiler checks these rules, so many null errors are caught before the app runs.

```dart
String name = 'Ada';      // cannot be null
String? nickname;         // may be null
print(nickname ?? 'none');
```

## 22: What is the difference between final and const in Dart?

Both make a variable that cannot be reassigned. final is checked at runtime, so its value can be computed when the code runs, such as from a function call or DateTime.now(). const must be known at compile time and produces one canonical value that is reused.

## 23: What are named and optional parameters in Dart?

Named parameters go inside curly braces and are passed by name, so the order does not matter. Optional positional parameters go inside square brackets. Mark a named parameter with required to make it mandatory.

```dart
void greet({required String name, String greeting = 'Hello'}) {
  print('$greeting, $name');
}

greet(name: 'Ada');
```

## 24: What is the pubspec.yaml file?

pubspec.yaml is the project manifest. It lists the app name, version, the Dart SDK constraint, the packages the app depends on, and the assets such as images and fonts that ship with the app. The pub tool reads this file to fetch and lock packages.

## 25: How do you add a package to a Flutter project?

Run flutter pub add with the package name, which updates pubspec.yaml and fetches the package. You can also edit pubspec.yaml by hand and then run flutter pub get. Packages are published on pub.dev.

```bash
flutter pub add http
```

## 26: What do main and runApp do?

main is the entry point of every Dart program. In a Flutter app, main calls runApp with the root widget, which is inflated and attached to the screen. Everything the user sees starts from that call.

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(const MaterialApp(home: Text('Hello')));
}
```

## 27: How do you show an image from the assets folder or from the internet?

For an image bundled with the app, declare it in pubspec.yaml under flutter assets and use Image.asset. For an image from a URL, use Image.network. Both widgets accept fit, width and height properties.

```dart
Image.asset('assets/logo.png', width: 120);
Image.network('https://example.com/photo.jpg', fit: BoxFit.cover);
```

## 28: How do you style text?

Pass a TextStyle to the style property of Text. You can set font size, weight, color, letter spacing and more. It is common to reuse the app text styles from the theme with Theme.of(context).textTheme instead of writing the same style many times.

```dart
Text(
  'Hello',
  style: TextStyle(fontSize: 20, fontWeight: FontWeight.bold, color: Colors.teal),
);
```

## 29: How do you read the app theme inside a widget?

Call Theme.of(context) to get the nearest ThemeData. From there you can read colors, text styles and other values. Using the theme keeps colors and text sizes consistent across screens.

```dart
final colors = Theme.of(context).colorScheme;
Container(color: colors.primaryContainer);
```

## 30: What is MediaQuery used for?

MediaQuery gives information about the device screen, such as its size, pixel ratio, text scale factor and padding for notches. You read it with MediaQuery.of(context) or the shorter MediaQuery.sizeOf(context) when you only need the size. Use it to adapt layouts to different screens.

## 31: How do you handle a button tap?

Use a button widget such as ElevatedButton, TextButton or IconButton and set its onPressed callback. When the user taps it, Flutter calls the function. Setting onPressed to null disables the button.

```dart
ElevatedButton(
  onPressed: () => print('Saved'),
  child: const Text('Save'),
);
```

## 32: How do you read text from a TextField?

Create a TextEditingController, pass it to the controller property of TextField, and read its text property when you need the value. Dispose the controller in the dispose method of the State object to free its resources.

```dart
final controller = TextEditingController();
TextField(controller: controller);
// later
print(controller.text);
```

## 33: What is the difference between dart:core and dart:async?

dart:core is imported automatically and holds the basic types such as int, String, List and Map. dart:async holds the asynchronous types such as Future, Stream, Completer and Timer, so you import it when you use those types. Other libraries like dart:io and dart:convert also need an explicit import.

## 34: What is the difference between a Future and then or await?

Future.then takes a callback that runs when the value is ready. await does the same job but reads like normal code and lets you use try and catch for errors. Most modern Dart code uses async and await, and then is used less often.

## 35: What does flutter doctor do?

flutter doctor checks your development setup and reports missing or broken parts, such as the Android SDK, Xcode, the connected devices or the CocoaPods install. It prints a list with check marks and warnings, so you can see what to fix before you build.

## 36: What is the difference between flutter run and flutter build?

flutter run builds the app in debug mode, installs it on a connected device or emulator and starts it with hot reload enabled. flutter build creates a release package for a target, such as an APK, an app bundle, an iOS archive or a web folder, and does not start the app.

## 37: What is a Stack widget?

Stack places its children on top of each other, so later children are drawn over earlier ones. Use it for overlays, badges and images with text on top. Positioned widgets inside a Stack let you place a child at exact offsets from the edges.

## 38: What is the difference between Center and Align?

Center puts its child in the middle of the available space. Align lets you choose any position with an alignment value, such as Alignment.topLeft or Alignment(0.5, -0.5). Use Center for the common case and Align for other spots.

## 39: How do you lock the screen to portrait mode?

Call SystemChrome.setPreferredOrientations in main before runApp. You pass a list of allowed orientations. Calling it with only portrait values locks the app to portrait.

```dart
void main() {
  WidgetsFlutterBinding.ensureInitialized();
  SystemChrome.setPreferredOrientations([DeviceOrientation.portraitUp]);
  runApp(const MyApp());
}
```

## 40: What are initializing formal parameters in a Dart constructor?

Writing this.name in a constructor parameter list assigns that parameter to the field of the same name. It removes the repeated assignment in the constructor body. It is a common style for simple data classes.

```dart
class User {
  User(this.name, this.age);

  final String name;
  final int age;
}
```

## 41: What is the difference between var, dynamic and Object?

var lets the compiler infer a type from the first value, and that type stays fixed. dynamic turns off static type checks, so errors show up at runtime. Object is the base type of all non-null values, and it still needs a cast before you use its specific members. Prefer var or an explicit type, and avoid dynamic when you can.

## 42: What is a mixin in Dart?

A mixin is a reusable set of methods and fields that you add to a class with the with keyword. It lets a class share behavior without extending another class. Flutter uses mixins in places such as SingleTickerProviderStateMixin for animations.

```dart
mixin Logger {
  void log(String message) => print('[log] $message');
}

class Service with Logger {}
```

## 43: How do you create lists and maps in Dart?

Use list literals with square brackets and map literals with curly braces that contain key and value pairs. Dart also has Set literals, which are curly braces without pairs. Type arguments are optional because Dart infers them from the values.

```dart
final names = ['Ada', 'Linus'];
final scores = {'Ada': 98, 'Linus': 91};
final tags = {'dart', 'flutter'};
```

## 44: How does string interpolation work in Dart?

You put $name in a string to insert a variable, or ${expression} to insert any expression. This is simpler than string concatenation and is used everywhere in Flutter code.

```dart
final total = 3;
print('You have ${total * 2} items');
```

## 45: What do the operators ?., ?? and ??= do?

?. calls a member only if the object is not null, and returns null otherwise. ?? returns the value on the left if it is not null, or the value on the right if it is. ??= assigns a value only when the variable is currently null.

```dart
String? city;
print(city?.toUpperCase());   // null
print(city ?? 'Unknown');     // Unknown
city ??= 'Tbilisi';
```

## 46: What does the cascade operator do?

The cascade operator .. calls several members on the same object and returns that object. It avoids repeating the variable name. It is often used when you build a list or configure a controller in one expression.

```dart
final paint = Paint()
  ..color = Colors.red
  ..strokeWidth = 4;
```

## 47: What is a GestureDetector?

GestureDetector is a widget that listens for gestures such as taps, long presses, drags and swipes on its child. It has no visual look of its own. Use it when you need gesture handling on a widget that does not have a built-in onTap.

```dart
GestureDetector(
  onTap: () => print('Tapped'),
  onLongPress: () => print('Held'),
  child: const Text('Tap me'),
);
```

## 48: What is InkWell and how is it different from GestureDetector?

InkWell is a Material widget that handles taps and shows a ripple effect when touched. GestureDetector handles gestures but shows no visual feedback. Use InkWell for tappable cards and list items in Material designs, and GestureDetector when you do not want the ripple.

## 49: How do you show an icon?

Use the Icon widget with an icon from Icons, such as Icons.favorite. You can set its size and color. Icons from the Material set work with no extra setup.

```dart
const Icon(Icons.favorite, color: Colors.red, size: 28);
```

## 50: What is flutter analyze and analysis_options.yaml?

flutter analyze runs the Dart static analyzer on the project and reports errors, warnings and lint issues. The rules come from analysis_options.yaml, which often includes the flutter_lints package. Running the analyzer in CI helps keep the code consistent.

```yaml
include: package:flutter_lints/flutter.yaml
```

# Moderate Questions (51-100)

## 51: What happens inside Flutter when setState is called?

setState runs the callback you pass, then marks the State object's element as dirty. Flutter schedules a frame, and during that frame it calls build on the dirty elements. Only the subtree below that State object is rebuilt, which is why keeping state close to the widgets that use it helps performance.

## 52: What are the three trees in Flutter?

Flutter keeps three trees. The widget tree is the cheap, immutable description you write. The element tree is the long-lived part that links widgets to their position and state. The render tree holds RenderObjects that do the layout and painting. When a widget rebuilds, Flutter compares it with the old widget in the element tree and updates only what changed.

## 53: What is an InheritedWidget and how does Theme use it?

An InheritedWidget passes data down the tree, and any descendant that reads it is rebuilt when the data changes. Theme, MediaQuery and Navigator all work this way. When you call Theme.of(context), your widget subscribes to the theme, so a theme change rebuilds it automatically.

## 54: How does the provider package manage state?

The provider package wraps InheritedWidget with a simpler API. You put a ChangeNotifierProvider above the widgets that need the data, then read the value with context.watch to rebuild on change or context.read to get it once inside a callback. The package is maintained by the Flutter team.

```dart
ChangeNotifierProvider(
  create: (_) => CartModel(),
  child: const MyApp(),
);

// in a widget
final count = context.watch<CartModel>().items.length;
```

## 55: What is Riverpod and how does ref.watch work?

Riverpod is a state management library by Remi Rousselet. You declare providers at the top level, then read them through a ref object. ref.watch rebuilds the widget when the provider changes. Riverpod providers do not depend on the widget tree, so they are easy to test and do not need a BuildContext to read.

```dart
final counterProvider = NotifierProvider<CounterNotifier, int>(CounterNotifier.new);

class CounterNotifier extends Notifier<int> {
  @override
  int build() => 0;

  void increment() => state++;
}

class Counter extends ConsumerWidget {
  const Counter({super.key});

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final count = ref.watch(counterProvider);
    return Text('$count');
  }
}
```

## 56: What is the BLoC pattern and what is a Cubit?

BLoC stands for Business Logic Component. A bloc receives events from the UI and emits new states, usually through the bloc package. A Cubit is a simpler version that exposes methods instead of events. Both separate business logic from widgets, and both work well with BlocBuilder and BlocProvider.

## 57: When do you use ChangeNotifier and ValueNotifier?

ChangeNotifier is a class that holds state and calls notifyListeners when something changes. ValueNotifier is a small version that wraps one value. You listen to a ValueNotifier with ValueListenableBuilder, which rebuilds only its own child when the value changes, so it is a good fit for one small piece of UI state.

```dart
final isOn = ValueNotifier<bool>(false);

ValueListenableBuilder<bool>(
  valueListenable: isOn,
  builder: (context, value, child) => Switch(
    value: value,
    onChanged: (v) => isOn.value = v,
  ),
);
```

## 58: What is the difference between Navigator 1.0 and Navigator 2.0?

Navigator 1.0 uses imperative calls such as push and pop. Navigator 2.0, also called the declarative Router API, lets you describe the stack from your app state, so it works better with deep links and web URLs. Most apps now use the go_router package, which is built on the Router API and is maintained by the Flutter team.

## 59: How do you define named routes?

Give MaterialApp a routes map from route names to builder functions, and use Navigator.pushNamed to open a route by name. For arguments or dynamic paths, use onGenerateRoute. Named routes make it easier to find where a screen is opened from, but they do not handle deep links on their own.

```dart
MaterialApp(
  initialRoute: '/',
  routes: {
    '/': (context) => const HomeScreen(),
    '/settings': (context) => const SettingsScreen(),
  },
);

Navigator.of(context).pushNamed('/settings');
```

## 60: How do you pass data to a route and get a result back?

Pass data through the constructor of the screen you open. To get a result back, await the Future returned by Navigator.push, and have the other screen call Navigator.pop with a value. The value comes back as the result of the await.

```dart
final name = await Navigator.of(context).push<String>(
  MaterialPageRoute(builder: (_) => const PickNameScreen()),
);

// inside PickNameScreen
Navigator.of(context).pop('Ada');
```

## 61: What are FutureBuilder and StreamBuilder?

FutureBuilder and StreamBuilder build UI from an async source. You give them a future or a stream and a builder function. The builder receives an AsyncSnapshot with the connection state, data and error, so you can show a spinner, the data or an error message.

```dart
FutureBuilder<String>(
  future: loadName(),
  builder: (context, snapshot) {
    if (snapshot.connectionState != ConnectionState.done) {
      return const CircularProgressIndicator();
    }
    if (snapshot.hasError) return const Text('Failed');
    return Text(snapshot.data ?? '');
  },
);
```

## 62: What is the problem with using BuildContext after an await?

After an await, the widget may have been removed from the tree, so its context is no longer valid. Using it can crash or show the wrong screen. Check the mounted property of the State object before you use the context again, and the use_build_context_synchronously lint rule will remind you.

```dart
await saveData();
if (!context.mounted) return;
Navigator.of(context).pop();
```

## 63: When do you use ValueKey, GlobalKey and UniqueKey?

ValueKey identifies a widget by a value, such as an item id, and is the usual choice in lists. GlobalKey gives access to a widget's State or element from anywhere in the app, for example to call FormState.validate. UniqueKey is always different, which forces Flutter to rebuild the widget from scratch. Use GlobalKey sparingly, because it is more expensive.

## 64: How does ListView.builder keep long lists fast?

ListView.builder builds an item only when it is close to the visible area, and it throws away items that scroll far off screen. The number of widgets in memory stays small. Set itemExtent or prototypeItem when all items have the same height, because Flutter can then skip some layout work.

## 65: What is a sliver and how do you use CustomScrollView?

A sliver is a piece of a scrollable area that knows how to lay itself out as the user scrolls. CustomScrollView takes a list of slivers, such as SliverAppBar, SliverList and SliverGrid, and scrolls them as one area. Use it when a screen needs a collapsing app bar or several kinds of lists in one scroll view.

```dart
CustomScrollView(
  slivers: [
    const SliverAppBar(title: Text('Feed'), floating: true),
    SliverList.builder(
      itemCount: 50,
      itemBuilder: (context, i) => ListTile(title: Text('Item $i')),
    ),
  ],
);
```

## 66: How do you validate a form in Flutter?

Wrap the inputs in a Form widget and give it a GlobalKey<FormState>. Each TextFormField has a validator function that returns an error message or null. Call formKey.currentState!.validate() on submit, and it runs every validator.

```dart
final formKey = GlobalKey<FormState>();

Form(
  key: formKey,
  child: TextFormField(
    validator: (value) =>
        (value == null || value.isEmpty) ? 'Required' : null,
  ),
);

// on submit
if (formKey.currentState!.validate()) {
  // save
}
```

## 67: How do you call native code with a platform channel?

Create a MethodChannel with a name, call invokeMethod with a method name and arguments, and handle the call on the native side in Kotlin, Swift or Objective-C. Values are sent through a standard message codec, which supports basic types, lists and maps. The call is asynchronous, so you await the result.

```dart
const channel = MethodChannel('app/battery');

Future<int> batteryLevel() async {
  return await channel.invokeMethod<int>('getBatteryLevel') ?? -1;
}
```

## 68: What is Pigeon and why use it?

Pigeon is a code generator from the Flutter team. You describe the messages in a Dart file, and Pigeon generates the Dart, Kotlin and Swift code for them. This gives you typed APIs and removes the risk of typos in method names and argument keys that come with raw MethodChannel calls.

## 69: When do you use compute or Isolate.run?

Dart runs one thread of code at a time per isolate, so long CPU work such as parsing a large JSON file can freeze the UI. Isolate.run runs a function in a new isolate and returns its result as a Future. compute does the same job in older code, and both avoid blocking the UI thread.

```dart
final items = await Isolate.run(() => jsonDecode(bigJsonString) as List);
```

## 70: How do you run several async calls at the same time?

Use Future.wait with a list of futures. It starts all of them and returns a list of results when every future completes. If one future fails, the combined future fails too, unless you set eagerError or handle the error.

```dart
final results = await Future.wait([
  fetchUser(),
  fetchPosts(),
]);
```

## 71: How do you call an HTTP API and parse JSON?

Use the http package or dio package to send the request, then decode the JSON body with jsonDecode from dart:convert. Turn the map into a model class with a fromJson factory constructor. Check the status code before you parse the body.

```dart
factory User.fromJson(Map<String, dynamic> json) {
  return User(name: json['name'] as String, id: json['id'] as int);
}

final response = await http.get(Uri.parse('https://api.example.com/users/1'));
if (response.statusCode == 200) {
  final user = User.fromJson(jsonDecode(response.body) as Map<String, dynamic>);
}
```

## 72: What are records in Dart 3?

A record groups several values into one value without a class. Positional fields are written in parentheses, and named fields go inside curly braces. Records are immutable and compare by value, which makes them useful for returning two or three values from a function.

```dart
(String, int) userInfo() => ('Ada', 36);

({String name, int age}) person() => (name: 'Ada', age: 36);

final (name, age) = userInfo();
final p = person();
print('${p.name} ${p.age}');
```

## 73: How does pattern matching work in Dart 3?

Patterns let you check the shape of a value and pull out its parts in one step. A switch expression returns a value from the first matching case. You can also use if case to match one pattern in an if statement.

```dart
String describe(Object value) => switch (value) {
      int n when n < 0 => 'negative',
      int n => 'number $n',
      String s => 'text of length ${s.length}',
      _ => 'something else',
    };
```

## 74: What are sealed classes and why use them for UI state?

A sealed class can only be extended in the same library, so the compiler knows every possible subclass. When you switch over a sealed type, the compiler checks that every case is covered. This is a clean way to model states such as loading, success and error.

```dart
sealed class LoadState {}
class Loading extends LoadState {}
class Loaded extends LoadState {
  Loaded(this.items);
  final List<String> items;
}
class Failed extends LoadState {
  Failed(this.message);
  final String message;
}

Widget view(LoadState s) => switch (s) {
      Loading() => const CircularProgressIndicator(),
      Loaded(:final items) => Text('${items.length} items'),
      Failed(:final message) => Text(message),
    };
```

## 75: What are extension methods in Dart?

An extension method adds new methods to an existing type, even one you do not own. You declare it with the extension keyword and call it like a normal method. This is useful for helpers such as formatting a DateTime or adding a method to BuildContext.

```dart
extension ContextTheme on BuildContext {
  ThemeData get theme => Theme.of(this);
}

// usage
final color = context.theme.colorScheme.primary;
```

## 76: How do you store small key-value data on the device?

Use the shared_preferences package for small settings such as a theme choice or a login flag. It stores data in NSUserDefaults on iOS and SharedPreferences on Android. It is not meant for large or sensitive data.

```dart
final prefs = await SharedPreferences.getInstance();
await prefs.setBool('darkMode', true);
final dark = prefs.getBool('darkMode') ?? false;
```

## 77: What are implicit animations?

Implicit animations change a property when its value changes, and Flutter animates the change for you. Widgets such as AnimatedContainer, AnimatedOpacity and AnimatedAlign do this. You set a new value in setState, and the widget animates from the old value to the new one over the given duration.

```dart
AnimatedContainer(
  duration: const Duration(milliseconds: 300),
  width: _expanded ? 200 : 100,
  height: 100,
  color: Colors.indigo,
);
```

## 78: How do explicit animations work?

Explicit animations use an AnimationController that you start, stop and reverse yourself. The controller needs a vsync, which you get from SingleTickerProviderStateMixin, so it runs only while the screen is visible. You connect the controller to the UI with widgets such as AnimatedBuilder or FadeTransition, and you call dispose on the controller when the widget is removed.

```dart
class _PulseState extends State<Pulse> with SingleTickerProviderStateMixin {
  late final AnimationController _controller = AnimationController(
    vsync: this,
    duration: const Duration(seconds: 1),
  )..repeat(reverse: true);

  @override
  void dispose() {
    _controller.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) =>
      FadeTransition(opacity: _controller, child: const FlutterLogo());
}
```

## 79: What is a Hero animation?

A Hero animation moves a widget from one route to another. Both routes give the widget the same tag, and Flutter animates it as the route changes. It is commonly used for an image that grows from a list item into a detail screen.

```dart
Hero(tag: 'photo-1', child: Image.asset('assets/photo1.jpg'));
```

## 80: How do you set up light and dark themes?

Create two ThemeData objects, usually with ColorScheme.fromSeed to build a full color set from one seed color. Pass them to MaterialApp as theme and darkTheme, and set themeMode to ThemeMode.system to follow the device setting. Material 3 is the default in current Flutter, so useMaterial3 does not need to be set.

```dart
MaterialApp(
  theme: ThemeData(
    colorScheme: ColorScheme.fromSeed(seedColor: Colors.teal),
  ),
  darkTheme: ThemeData(
    colorScheme: ColorScheme.fromSeed(
      seedColor: Colors.teal,
      brightness: Brightness.dark,
    ),
  ),
  themeMode: ThemeMode.system,
);
```

## 81: How do you build a layout that adapts to screen size?

Use LayoutBuilder to read the constraints the parent gives the widget, and pick a layout from its maxWidth. You can also use MediaQuery for the screen size. Choose breakpoints, such as a single column below 600 logical pixels and two columns above, and render a different widget tree for each.

```dart
LayoutBuilder(
  builder: (context, constraints) {
    if (constraints.maxWidth < 600) return const MobileView();
    return const WideView();
  },
);
```

## 82: How do you reduce memory used by large images?

Pass cacheWidth or cacheHeight to Image.network or Image.asset so Flutter decodes the image at the size it is shown. Without it, Flutter decodes the full-size bitmap in memory. Image widgets also keep a cache of decoded images, which you can tune through the ImageCache object.

```dart
Image.network(url, cacheWidth: 300);
```

## 83: How do you write a unit test in Flutter?

Add the test package and use test, group and expect from it. Unit tests run in plain Dart, without a device or a widget tree, so they are fast. Put them in the test folder and run them with flutter test.

```dart
import 'package:flutter_test/flutter_test.dart';

void main() {
  test('adds two numbers', () {
    expect(1 + 2, 3);
  });
}
```

## 84: How do you test a widget?

Use testWidgets from flutter_test. Inside the test, call tester.pumpWidget to build the widget, use finders such as find.text to locate parts of it, and call tap or enterText to act on them. Call tester.pump to advance one frame, or pumpAndSettle to wait until animations finish.

```dart
testWidgets('counter increments', (tester) async {
  await tester.pumpWidget(const MaterialApp(home: Counter()));
  expect(find.text('Taps: 0'), findsOneWidget);

  await tester.tap(find.byType(TextButton));
  await tester.pump();
  expect(find.text('Taps: 1'), findsOneWidget);
});
```

## 85: What is the integration_test package used for?

integration_test runs the app on a real device or an emulator and drives it the way a user would. It is the official replacement for the older flutter_driver approach. Use it for a few end-to-end flows, such as login, because these tests are slower than unit and widget tests.

## 86: What are golden tests?

A golden test takes a screenshot of a widget and compares it with a saved image file. You create the file with flutter test --update-goldens, and later runs fail if the pixels change. Use matchesGoldenFile in the test. They catch visual regressions but can break across platforms if fonts differ.

```dart
await expectLater(
  find.byType(ProfileCard),
  matchesGoldenFile('goldens/profile_card.png'),
);
```

## 87: How do you mock a dependency in a test?

Create a fake or a mock class that implements the interface of the real dependency, and pass it in through the constructor. The mocktail package lets you create mocks without code generation, and you use when and verify to set and check behavior. Keeping dependencies behind abstract classes makes this easy.

```dart
class MockUserRepo extends Mock implements UserRepo {}

final repo = MockUserRepo();
when(() => repo.fetchName()).thenAnswer((_) async => 'Ada');
```

## 88: What is a service locator and how is get_it used?

A service locator is a registry where you look up shared objects, such as repositories and API clients, by type. The get_it package is a popular one. You register instances once at startup, then call the locator anywhere to get them. It is simpler than passing every object through the widget tree, but it hides dependencies, so use it with care.

```dart
final getIt = GetIt.instance;

void setup() {
  getIt.registerLazySingleton<ApiClient>(() => ApiClient());
}

final api = getIt<ApiClient>();
```

## 89: What are the build modes in Flutter?

Debug mode uses the JIT compiler, enables assertions and supports hot reload, but it runs slower. Profile mode is close to release, with some debugging tools, so you can measure performance. Release mode uses AOT compilation, turns off debug features and gives the fastest app.

## 90: How do you avoid unnecessary rebuilds?

Use const constructors where you can, and keep state as low in the tree as possible so only the parts that change rebuild. Split big build methods into small widgets. Use the Flutter DevTools rebuild stats to find widgets that rebuild too often.

## 91: What is Impeller and why did Flutter add it?

Impeller is the rendering engine Flutter uses to draw frames. It was built to avoid shader compilation jank, which caused stutters the first time an animation ran on the older Skia engine. Impeller compiles its shaders ahead of time, and it uses Metal on iOS and Vulkan on Android. It is the default on iOS, and on Android it is the default on API 29 and newer, with older devices falling back to OpenGL.

## 92: What is shader compilation jank?

Shader compilation jank is a stutter that happens when the GPU needs a shader for the first time while the app is running. The app must compile it, which takes time and drops frames. Impeller avoids this problem by precompiling its shaders when the app is built.

## 93: Why must controllers be disposed?

Controllers such as AnimationController, TextEditingController and ScrollController hold native resources or listeners. If you do not call dispose, those resources stay in memory after the screen is gone, and listeners may still run. Call dispose in the dispose method of the State object.

```dart
@override
void dispose() {
  _scrollController.dispose();
  _textController.dispose();
  super.dispose();
}
```

## 94: What are build flavors?

Flavors let you build different versions of the same app, such as dev, staging and production, with different names, icons and package IDs. You configure them in the Android and iOS projects, then select one with the --flavor flag. Use the flavor value in Dart code to pick the right API URL.

```bash
flutter run --flavor dev -t lib/main_dev.dart
```

## 95: How do you pass build-time values into Dart code?

Use the --dart-define flag to set a compile-time constant, then read it with String.fromEnvironment or bool.fromEnvironment. The value is fixed when the app is built and does not change at run time. Do not put real secrets here, because the value still ends up inside the app.

```bash
flutter run --dart-define=API_URL=https://dev.example.com
```

```dart
const apiUrl = String.fromEnvironment('API_URL');
```

## 96: How do you handle deep links in Flutter?

Configure the app for Android App Links and iOS Universal Links, and then handle the incoming URL in the router. The go_router package reads the URL and maps it to a route, so a link like /products/42 opens the right screen. The app needs both the native setup and the router setup to work.

## 97: How do push notifications work in Flutter?

Most apps use Firebase Cloud Messaging through the firebase_messaging package. You ask for permission, get a device token, and listen for messages in the foreground and in the background. The native platforms still deliver the message, so the Dart code only handles what happens after the user opens it.

## 98: How do you make a widget accessible to screen readers?

Use the Semantics widget to give a label and a role to a custom widget, and set the tooltip property on icon buttons. Many standard widgets already provide semantics. Test with TalkBack on Android and VoiceOver on iOS, and check that the tap targets are large enough.

```dart
Semantics(
  label: 'Add to cart',
  button: true,
  child: const Icon(Icons.add_shopping_cart),
);
```

## 99: How do you add multiple languages to a Flutter app?

Add flutter_localizations and the intl package, and enable generate in pubspec.yaml. Put the text in ARB files, one per language, and Flutter generates a class with a getter for each string. Set supportedLocales and localizationsDelegates in MaterialApp so the right language is chosen.

```dart
Text(AppLocalizations.of(context)!.welcomeTitle);
```

## 100: How do you catch and report errors that happen in the app?

Set FlutterError.onError to handle errors thrown during framework work, and PlatformDispatcher.instance.onError for errors outside the framework. Many apps send these to a crash reporting service such as Firebase Crashlytics or Sentry. Wrapping runApp in runZonedGuarded also catches uncaught async errors.

```dart
void main() {
  FlutterError.onError = (details) {
    FlutterError.presentError(details);
    // send details to a crash reporter
  };
  runApp(const MyApp());
}
```

# Advanced Questions (101-150)

## 101: What are the phases of a frame in Flutter?

Each frame runs the build phase, where widgets and elements are rebuilt, then the layout phase, where render objects get their sizes, then the paint phase, where they record drawing commands, and finally the compositing phase, where the layers are sent to the GPU. Work from the build phase can trigger the other phases. Long work in any phase causes dropped frames.

## 102: How does Impeller draw a frame?

Impeller records draw commands into a display list and then encodes them into GPU commands. Its shaders are precompiled into a library when the engine is built, so there is no runtime compile step. On iOS it uses Metal, and on Android it uses Vulkan, with OpenGL ES as a fallback on older devices.

## 103: How do layout constraints work?

A parent gives its child a set of constraints, a minimum and maximum width and height. The child picks a size inside those limits and returns it. The parent then places the child. Constraints go down the tree, sizes go up, and the parent sets the position. This single pass keeps layout fast.

## 104: How does Flutter decide whether to reuse an element?

During an update, Flutter checks canUpdate on the old and new widgets. It returns true when the runtimeType and the key are the same. If they match, the element and its state are kept and only the configuration changes. If not, the old element is unmounted and a new one is created.

## 105: Why does a const widget skip rebuilding?

When a parent rebuilds, it creates new widget objects. If a new widget is identical to the old one, which is what a const constructor gives you, Flutter stops right there for that subtree. The identical check is cheap, so a deep const subtree costs almost nothing.

## 106: When would you write a custom RenderObject?

Write one when the built-in widgets cannot express the layout or painting you need, and you need full control over sizing, child positioning or hit testing. It is more work than composing widgets, so first check whether CustomPaint, CustomMultiChildLayout or a custom sliver is enough. A RenderObject must implement performLayout and paint correctly.

## 107: What do CustomPainter and RepaintBoundary do?

CustomPainter lets you draw with the Canvas API inside a CustomPaint widget. It repaints when shouldRepaint returns true. A RepaintBoundary creates a separate layer, so when the content inside it changes, only that layer is repainted and the rest of the screen stays cached. Put a boundary around animated parts of a large screen.

```dart
class RingPainter extends CustomPainter {
  RingPainter(this.progress);
  final double progress;

  @override
  void paint(Canvas canvas, Size size) {
    final paint = Paint()
      ..color = Colors.teal
      ..style = PaintingStyle.stroke
      ..strokeWidth = 8;
    canvas.drawArc(Offset.zero & size, -1.57, progress * 6.28, false, paint);
  }

  @override
  bool shouldRepaint(RingPainter old) => old.progress != progress;
}
```

## 108: How do isolates share data?

Each isolate has its own heap, and isolates do not share memory. They communicate by sending messages through ports. Sending a message copies the data, unless the value is one that can be transferred without copying, such as a TransferableTypedData. This design avoids locks and race conditions.

## 109: How does Dart manage memory?

Dart uses automatic garbage collection. Most objects are short-lived, so the collector focuses on young objects and moves survivors to an older area. Because the collector runs on each isolate's heap, a large allocation spike can cause pauses, which is one reason to avoid creating many objects in tight loops.

## 110: What is the difference between the AOT and JIT compilers in Dart?

JIT compiles code while the program runs, which allows hot reload and fast development builds. AOT compiles the whole program to native machine code before it runs, which gives fast startup and predictable speed. Flutter uses JIT in debug mode and AOT in profile and release mode.

## 111: How does Flutter web render the UI?

Flutter web draws the UI into a canvas element instead of using HTML widgets. The CanvasKit renderer runs Skia compiled to WebAssembly on the main thread. The Skwasm renderer is a newer option that runs Skia in WebAssembly with threads, which helps with heavy rendering. The renderer choice affects download size, text rendering and speed, so test on the browsers your users use.

## 112: How do you build Flutter web to use WebAssembly?

Build with the --wasm flag. The build output includes Dart code compiled to WebAssembly with the dart2wasm compiler, and it falls back to JavaScript on browsers that do not support the needed features. WebAssembly builds often start faster and run heavy code faster than the JavaScript build.

```bash
flutter build web --wasm
```

## 113: What does sound null safety guarantee?

Sound null safety means that if a non-nullable variable is typed as non-null, it can never hold null at run time, including in code that mixes with older libraries. Dart enforces this with compile-time checks and runtime checks at boundaries. This is why Dart 3 has no way to turn null safety off.

## 114: What are extension types in Dart?

An extension type wraps an existing type with a different static type and no extra memory cost at run time. For example, you can wrap an int as a UserId so the compiler stops you from mixing user ids and order ids. You define the representation type in the declaration.

```dart
extension type UserId(int value) {}

void loadUser(UserId id) {}

final id = UserId(42);
// loadUser(42);  // compile error, plain int is not a UserId
```

## 115: What are class modifiers in Dart 3?

Dart 3 added modifiers such as sealed, base, interface, final and mixin class. They control how a class can be used outside its library. For example, final prevents subclassing and implementing outside the library, base requires any subclass to also be base, final or sealed so the internal behavior stays intact, and interface lets others implement the class without inheriting its code. Packages use them to protect their internal design.

## 116: How would you structure a large Flutter app?

A common approach is to split the code into layers: presentation for widgets and view state, domain for business rules and models, and data for API clients, databases and repositories. Each layer depends only on the layer below it, through abstract interfaces. Group the code by feature, such as auth, cart and profile, so each feature can be changed on its own.

## 117: What is the repository pattern in a Flutter app?

A repository is a class that gives the rest of the app a single way to get data, hiding whether it comes from an API, a local database or a cache. The UI and business logic talk to the repository, not to the HTTP client. This makes the data source easy to swap and easy to fake in tests.

## 118: Why should you depend on abstract classes instead of concrete ones?

When a class depends on an abstract interface, you can pass a fake in tests and a real implementation in the app. This is the dependency inversion principle. It is useful for the network layer and for storage, because it lets you test the business rules without a real server.

## 119: How would you design offline support?

Store data locally in a database such as drift or sqflite, and read from the local store first so the screen works without a network. Keep a queue of pending changes and send them when the connection returns. Decide how to resolve conflicts, for example by timestamp or by a server version number, and show the user when data is pending.

## 120: How does flutter_secure_storage protect data?

It stores values in the platform secure storage: the Keychain on iOS and macOS, and the Android Keystore backed encrypted preferences on Android. It is the right place for tokens and passwords. shared_preferences is not encrypted, so it should not hold secrets.

## 121: Can you keep an API key secret in a Flutter app?

No. Anything shipped inside the app binary can be extracted with effort, including strings and --dart-define values. Keep private keys on a backend server, and have the app call your server with a short-lived token that the user gets after signing in. Public keys meant for the client, such as some map keys, are acceptable only when their limits are set on the provider side.

## 122: What does obfuscation do in a Flutter build?

The --obfuscate flag renames classes and methods in the release build so the code is harder to read. You must also pass --split-debug-info to store the symbols separately, which you need to read crash stack traces. Obfuscation is a small deterrent, not a security feature.

```bash
flutter build apk --obfuscate --split-debug-info=build/symbols
```

## 123: How do you reduce the size of a release app?

Build per ABI on Android with --split-per-abi so each device downloads only its own native code, or ship an app bundle so Google Play can split it. Icon tree shaking is on by default in release builds and removes unused Material icons. Remove unused packages and compress large assets.

## 124: How can you speed up the first screen of a large app?

Measure first with the startup timeline in DevTools. Avoid doing heavy work before runApp, defer loading of heavy features, and show the first frame quickly with a light splash screen. Deferred imports with deferred as delay loading a library until it is needed, which reduces the code loaded at startup.

```dart
import 'package:app/reports.dart' deferred as reports;

Future<void> openReports() async {
  await reports.loadLibrary();
  reports.showReports();
}
```

## 125: What are deferred components on Android?

Deferred components are feature modules that Google Play downloads after install. You define them in the Android project and load them from Dart with deferred imports. They help reduce the install size for apps with large features that many users never open.

## 126: What are platform views and when do you use them?

Platform views embed a native view, such as a map or a web view, inside the Flutter widget tree. AndroidView and UiKitView are the widgets for Android and iOS. They are costly, because the native view is composed with the Flutter layers, so use them only when no Flutter package does the job.

## 127: What is dart:ffi used for?

dart:ffi lets Dart code call functions in C libraries and read native memory without writing platform channel code. It is useful for calling a C or Rust library directly, such as an image codec or a database engine. You describe the native signatures with typed Dart declarations.

## 128: How do you build a plugin that supports many platforms?

Use the federated plugin layout. One package holds the public API, a platform interface package defines the abstract class, and one package per platform implements it. The app depends only on the main package, and the platform packages are added automatically. This lets teams maintain each platform separately.

## 129: How do you run background work when the app is closed?

Dart code does not run when the app is suspended, so background work uses the native schedulers. On Android this is WorkManager, and on iOS it is BGTaskScheduler, which you reach through a plugin such as workmanager. Background tasks are limited by the OS, so they are not guaranteed to run at an exact time.

## 130: What are the limits of hot reload?

Hot reload keeps the running state, so changes to the state's initial values, global variables, enums, or main may not show up until a hot restart. Changes to native code, plugins, pubspec assets or the app's main method need a full rebuild. When the app looks out of date after an edit, a hot restart usually fixes it.

## 131: How would you set up CI for a Flutter project?

Run flutter pub get, dart format --set-exit-if-changed, flutter analyze and flutter test on every pull request. Build the release artifacts on a macOS runner for iOS and on Linux for Android, and cache the pub and Gradle directories. Sign the builds with secrets stored in the CI provider, never in the repository.

```bash
flutter pub get
dart format --output=none --set-exit-if-changed .
flutter analyze
flutter test
```

## 132: How do you find the cause of jank in the UI?

Open the performance view in DevTools and look at the frame chart. The UI thread shows the Dart work, such as build and layout, and the raster thread shows the GPU work. If the UI thread is slow, reduce rebuilds or move heavy work to an isolate. If the raster thread is slow, look for expensive effects such as large clips, opacity layers and blur.

## 133: How do you find a memory leak in a Flutter app?

Use the memory view in DevTools to take heap snapshots before and after a navigation, then compare them. Look for State objects, controllers and streams that remain after their screen was closed. The usual causes are missing dispose calls, listeners that were never removed, and stream subscriptions that were not cancelled.

## 134: How do you make a long list with many items faster?

Give the list a known item size with itemExtent or prototypeItem, so Flutter does not measure every item. Keep the item widget light and use const where possible. Tune cacheExtent if you need items to be built a little before they appear, and use keys so that updates reuse the right items.

## 135: How do you make an animation run at a steady frame rate?

Drive the animation with a Ticker or AnimationController so it follows the display refresh rate, and avoid calling setState on every frame, which rebuilds the whole widget. Use AnimatedBuilder or a RepaintBoundary to limit the rebuild and repaint to the animated part. Flutter supports high refresh rate displays without extra code.

## 136: How does the gesture arena decide which gesture wins?

When a pointer goes down, every gesture recognizer that could claim it joins a gesture arena. Each recognizer decides whether it wins, for example a tap loses to a drag once the pointer moves far enough. The arena picks the winner when only one recognizer is left or when a recognizer accepts. This is why a parent scroll view and a child button can both respond sensibly.

## 137: How do you make an app work with a keyboard and focus?

Use FocusNode to control which widget has focus, and wrap a group of widgets in a Focus or FocusScope to set up traversal. Use Shortcuts and Actions to map key combinations to app commands, such as Ctrl+S to save. These widgets are how desktop and web apps support keyboard users.

## 138: Why can intrinsic size widgets be slow?

IntrinsicHeight and IntrinsicWidth ask a child for its natural size, which can cause the child subtree to be laid out several times. In a deep tree, this can add up fast. Prefer fixed sizes, flex layouts, or a custom layout when you can, and use intrinsic widgets only for small subtrees.

## 139: How does text layout work and why is it expensive?

Text is laid out by a TextPainter, which measures glyphs, breaks lines and applies the font. Each layout takes CPU time, and changing the text or the width forces a new layout. Keep long text out of frequently rebuilt widgets, and avoid rebuilding a large RichText on every frame.

## 140: How do you keep state after the app is killed and restored?

Use the RestorationMixin with restorable properties such as RestorableInt, or the restorationId property of routes. The framework saves the restored state to the OS and gives it back when the user returns. This is different from saving data to disk, because it only keeps the UI state.

## 141: How do you react to app lifecycle changes?

Use AppLifecycleListener in new code, or WidgetsBindingObserver with didChangeAppLifecycleState in older code. You can use these to pause timers when the app is in the background, save drafts before it closes, or refresh data when it returns to the foreground.

## 142: How would you design a custom page transition?

Use PageRouteBuilder with a transitionsBuilder function. Inside it, combine transitions such as SlideTransition and FadeTransition, driven by the animation the route gives you. Keep the duration short, because a slow transition makes the app feel laggy.

```dart
PageRouteBuilder(
  transitionDuration: const Duration(milliseconds: 250),
  pageBuilder: (context, animation, secondary) => const DetailsScreen(),
  transitionsBuilder: (context, animation, secondary, child) =>
      FadeTransition(opacity: animation, child: child),
);
```

## 143: How would you design an offline-first chat app?

Store messages in a local database first, so the screen renders from it right away. Keep a queue of outgoing messages with a client id and a pending state, then send them over a socket or HTTP when the network is available. When the server confirms a message, replace the pending copy with the saved one. Use a stream from the database to update the UI, and handle reconnection with backoff.

## 144: How would you track down dropped frames in a long list?

Start with DevTools, record a scroll, and check whether the UI or the raster thread is slow. If build is slow, look for rebuilds caused by a parent state, and move state down or use const items. If layout is slow, check for intrinsic widgets and unbounded children. If raster is slow, check for save layers, clipping and images that are decoded at full size.

## 145: How would you move a large app from setState to Riverpod?

Move one feature at a time, starting with the leaf screens that have simple state. Put the state in notifiers and providers, and keep the widget code the same at first, using ref.watch to get the values. Write tests for each notifier before you remove the old code. Keep both approaches working in the same app until the migration is finished, so releases are not blocked.

## 146: How do you refresh an expired auth token with Dio?

Add an interceptor that handles the 401 response. In the interceptor, call the refresh endpoint once, save the new token, and retry the failed request with it. Use a lock so that many requests that fail at the same time do not refresh the token more than once. If the refresh fails, sign the user out.

## 147: How do you choose between Bloc and Riverpod for a large team?

Bloc gives a strict event and state structure and is easy to review, which suits large teams that want clear rules. Riverpod is lighter, has compile-time safe dependencies and fewer boilerplate files, which suits teams that want flexibility. Either works well if the team agrees on the rules, so the choice matters less than keeping the code consistent.

## 148: What are the trade-offs of one Flutter codebase for web, mobile and desktop?

You share most of the UI, business logic and tests, which lowers cost and keeps the look the same. The trade-offs are larger downloads on the web, weaker search engine indexing for a canvas-based UI, and the need to handle platform differences such as file access, keyboard and mouse input, and native menus. Some apps use Flutter for most screens and native code for a few parts.

## 149: What does a good testing strategy look like for a Flutter app?

Write many fast unit tests for business logic, a fair number of widget tests for screens and components, and a few integration tests for the key user flows. Add golden tests for design-critical widgets, and run the full suite in CI on each pull request. Keep the tests independent of the network by using fakes at the repository layer.

## 150: How would you reduce cold start time for a large app?

Measure the startup first with the DevTools startup timeline and the time to first frame. Move any setup work that does not need to block the first screen into a later step, such as loading analytics or fetching remote config after the first frame. Lazy-load heavy features with deferred imports, keep the widget tree for the first screen small, and avoid large synchronous reads from disk in main.
