# SCSS and Sass Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about SCSS and Sass: 50 easy, 50 moderate and 50 advanced. The answers target Dart Sass 1.102, the latest release I could find when writing this file, and they teach the module system first, with `@use`, `@forward` and the built-in `sass:` modules. Where a feature is deprecated, the answer says so and names the replacement.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Sass?](#1-what-is-sass)
- [2: What is the difference between Sass and SCSS?](#2-what-is-the-difference-between-sass-and-scss)
- [3: How do you install Dart Sass in a Node.js project?](#3-how-do-you-install-dart-sass-in-a-nodejs-project)
- [4: How do you compile a Sass file from the command line?](#4-how-do-you-compile-a-sass-file-from-the-command-line)
- [5: How do you declare a variable in Sass?](#5-how-do-you-declare-a-variable-in-sass)
- [6: What does the !default flag do?](#6-what-does-the-default-flag-do)
- [7: What does the !global flag do?](#7-what-does-the-global-flag-do)
- [8: How does nesting work in SCSS?](#8-how-does-nesting-work-in-scss)
- [9: What does the ampersand mean in a nested selector?](#9-what-does-the-ampersand-mean-in-a-nested-selector)
- [10: How do you add a suffix to the parent selector?](#10-how-do-you-add-a-suffix-to-the-parent-selector)
- [11: What is interpolation in Sass?](#11-what-is-interpolation-in-sass)
- [12: What is a partial in Sass?](#12-what-is-a-partial-in-sass)
- [13: What does the use rule do?](#13-what-does-the-use-rule-do)
- [14: How do you change the namespace of a module loaded with use?](#14-how-do-you-change-the-namespace-of-a-module-loaded-with-use)
- [15: Which built-in Sass modules are there?](#15-which-built-in-sass-modules-are-there)
- [16: Why is the import rule being replaced by use?](#16-why-is-the-import-rule-being-replaced-by-use)
- [17: How do you define and include a mixin?](#17-how-do-you-define-and-include-a-mixin)
- [18: How do you pass arguments to a mixin?](#18-how-do-you-pass-arguments-to-a-mixin)
- [19: What are keyword arguments?](#19-what-are-keyword-arguments)
- [20: What is a content block in a mixin?](#20-what-is-a-content-block-in-a-mixin)
- [21: How do you write a function in Sass?](#21-how-do-you-write-a-function-in-sass)
- [22: What is the difference between a mixin and a function?](#22-what-is-the-difference-between-a-mixin-and-a-function)
- [23: How do the if and else rules work?](#23-how-do-the-if-and-else-rules-work)
- [24: How does the each rule work?](#24-how-does-the-each-rule-work)
- [25: How do the for and while rules differ?](#25-how-do-the-for-and-while-rules-differ)
- [26: What is a Sass map and how do you write one?](#26-what-is-a-sass-map-and-how-do-you-write-one)
- [27: What is a Sass list and how is it different from a map?](#27-what-is-a-sass-list-and-how-is-it-different-from-a-map)
- [28: What is a placeholder selector?](#28-what-is-a-placeholder-selector)
- [29: What does the extend rule do?](#29-what-does-the-extend-rule-do)
- [30: How does Sass handle math operators?](#30-how-does-sass-handle-math-operators)
- [31: How do you change the lightness of a color in Sass?](#31-how-do-you-change-the-lightness-of-a-color-in-sass)
- [32: What do the debug, warn and error rules do?](#32-what-do-the-debug-warn-and-error-rules-do)
- [33: What is the difference between the two comment styles in Sass?](#33-what-is-the-difference-between-the-two-comment-styles-in-sass)
- [34: What is a source map?](#34-what-is-a-source-map)
- [35: How do you compile Sass while you work on it?](#35-how-do-you-compile-sass-while-you-work-on-it)
- [36: What output styles does the Sass compiler support?](#36-what-output-styles-does-the-sass-compiler-support)
- [37: How do nested media queries work?](#37-how-do-nested-media-queries-work)
- [38: What does the at-root rule do?](#38-what-does-the-at-root-rule-do)
- [39: Can you nest properties in Sass?](#39-can-you-nest-properties-in-sass)
- [40: How do you use a Sass variable inside a CSS custom property?](#40-how-do-you-use-a-sass-variable-inside-a-css-custom-property)
- [41: Are null and false the only falsy values in Sass?](#41-are-null-and-false-the-only-falsy-values-in-sass)
- [42: What is the difference between quoted and unquoted strings?](#42-what-is-the-difference-between-quoted-and-unquoted-strings)
- [43: What does the through keyword mean compared with to in a for loop?](#43-what-does-the-through-keyword-mean-compared-with-to-in-a-for-loop)
- [44: How do you use a media query with a variable?](#44-how-do-you-use-a-media-query-with-a-variable)
- [45: Does the use rule load a file more than once?](#45-does-the-use-rule-load-a-file-more-than-once)
- [46: How do variable scopes work in Sass?](#46-how-do-variable-scopes-work-in-sass)
- [47: What does the extend rule do to selectors that are nested in media queries?](#47-what-does-the-extend-rule-do-to-selectors-that-are-nested-in-media-queries)
- [48: What happens when you put the same mixin in two places?](#48-what-happens-when-you-put-the-same-mixin-in-two-places)
- [49: How do you write a CSS comment that describes a mixin for other developers?](#49-how-do-you-write-a-css-comment-that-describes-a-mixin-for-other-developers)
- [50: Why would a team choose Sass over plain CSS?](#50-why-would-a-team-choose-sass-over-plain-css)

### Moderate Questions (51-100)

- [51: What does the forward rule do?](#51-what-does-the-forward-rule-do)
- [52: How do the show and hide keywords work with forward?](#52-how-do-the-show-and-hide-keywords-work-with-forward)
- [53: How do you add a prefix to forwarded members?](#53-how-do-you-add-a-prefix-to-forwarded-members)
- [54: How do you configure a module that you load with use?](#54-how-do-you-configure-a-module-that-you-load-with-use)
- [55: What happens if you configure a module that was already loaded?](#55-what-happens-if-you-configure-a-module-that-was-already-loaded)
- [56: What are private members in a module?](#56-what-are-private-members-in-a-module)
- [57: How do rest arguments work?](#57-how-do-rest-arguments-work)
- [58: How do you inspect the type or value of something at compile time?](#58-how-do-you-inspect-the-type-or-value-of-something-at-compile-time)
- [59: How do you read and update a map?](#59-how-do-you-read-and-update-a-map)
- [60: How do you check which keys a map has?](#60-how-do-you-check-which-keys-a-map-has)
- [61: How do you read items from a list?](#61-how-do-you-read-items-from-a-list)
- [62: How do you add an item to a list and join two lists?](#62-how-do-you-add-an-item-to-a-list-and-join-two-lists)
- [63: What is the difference between a comma list and a space list?](#63-what-is-the-difference-between-a-comma-list-and-a-space-list)
- [64: How do you convert a number to a percentage or work with units?](#64-how-do-you-convert-a-number-to-a-percentage-or-work-with-units)
- [65: How do you round a number in Sass?](#65-how-do-you-round-a-number-in-sass)
- [66: How do you get the larger or smaller of two values?](#66-how-do-you-get-the-larger-or-smaller-of-two-values)
- [67: How do you read one channel of a color?](#67-how-do-you-read-one-channel-of-a-color)
- [68: How do you mix two colors?](#68-how-do-you-mix-two-colors)
- [69: What is the difference between color.adjust, color.change and color.scale?](#69-what-is-the-difference-between-coloradjust-colorchange-and-colorscale)
- [70: How do you move from import to use with an existing project?](#70-how-do-you-move-from-import-to-use-with-an-existing-project)
- [71: What is the difference between using import and use for scope?](#71-what-is-the-difference-between-using-import-and-use-for-scope)
- [72: What does loadPaths do?](#72-what-does-loadpaths-do)
- [73: How do you use Sass with Vite?](#73-how-do-you-use-sass-with-vite)
- [74: How do you use Sass with webpack?](#74-how-do-you-use-sass-with-webpack)
- [75: How would you build a theme with maps?](#75-how-would-you-build-a-theme-with-maps)
- [76: What are the common pitfalls of using extend?](#76-what-are-the-common-pitfalls-of-using-extend)
- [77: When should you use a placeholder instead of a class for shared styles?](#77-when-should-you-use-a-placeholder-instead-of-a-class-for-shared-styles)
- [78: How do you lint Sass files?](#78-how-do-you-lint-sass-files)
- [79: What is the 7-1 folder pattern?](#79-what-is-the-7-1-folder-pattern)
- [80: How do you build a design token file?](#80-how-do-you-build-a-design-token-file)
- [81: When should you use a Sass variable and when should you use a CSS custom property?](#81-when-should-you-use-a-sass-variable-and-when-should-you-use-a-css-custom-property)
- [82: How do Sass and CSS cascade layers work together?](#82-how-do-sass-and-css-cascade-layers-work-together)
- [83: How do you compile a Sass file from Node.js?](#83-how-do-you-compile-a-sass-file-from-nodejs)
- [84: How do you compile Sass text that is not in a file?](#84-how-do-you-compile-sass-text-that-is-not-in-a-file)
- [85: How do you generate a source map with the JavaScript API?](#85-how-do-you-generate-a-source-map-with-the-javascript-api)
- [86: How do you debug a rule that produces the wrong CSS?](#86-how-do-you-debug-a-rule-that-produces-the-wrong-css)
- [87: Should production builds use compressed output?](#87-should-production-builds-use-compressed-output)
- [88: In what order should Sass, PostCSS and minification run?](#88-in-what-order-should-sass-postcss-and-minification-run)
- [89: What effect does extend have on file size and specificity?](#89-what-effect-does-extend-have-on-file-size-and-specificity)
- [90: How do you generate utility classes from a map?](#90-how-do-you-generate-utility-classes-from-a-map)
- [91: Why does deep nesting cause problems?](#91-why-does-deep-nesting-cause-problems)
- [92: How do you write a function that returns a value from a map with a fallback?](#92-how-do-you-write-a-function-that-returns-a-value-from-a-map-with-a-fallback)
- [93: What does meta.load-css do?](#93-what-does-metaload-css-do)
- [94: How do you get a function as a value and call it later?](#94-how-do-you-get-a-function-as-a-value-and-call-it-later)
- [95: Why does Sass raise an error when I mix units?](#95-why-does-sass-raise-an-error-when-i-mix-units)
- [96: Why must the use rule come before other rules?](#96-why-must-the-use-rule-come-before-other-rules)
- [97: How do you avoid name clashes when two modules define the same mixin?](#97-how-do-you-avoid-name-clashes-when-two-modules-define-the-same-mixin)
- [98: How do you write a responsive font size with Sass math?](#98-how-do-you-write-a-responsive-font-size-with-sass-math)
- [99: Do quoted and unquoted strings compare equal in Sass?](#99-do-quoted-and-unquoted-strings-compare-equal-in-sass)
- [100: What are the most common Sass mistakes you see in a team project?](#100-what-are-the-most-common-sass-mistakes-you-see-in-a-team-project)

### Advanced Questions (101-150)

- [101: How does the Sass compiler turn source into CSS?](#101-how-does-the-sass-compiler-turn-source-into-css)
- [102: How does the module system decide what to evaluate?](#102-how-does-the-module-system-decide-what-to-evaluate)
- [103: How does the configuration of a module work internally?](#103-how-does-the-configuration-of-a-module-work-internally)
- [104: What is the legacy JavaScript API?](#104-what-is-the-legacy-javascript-api)
- [105: How do you move from the legacy API to the modern API?](#105-how-do-you-move-from-the-legacy-api-to-the-modern-api)
- [106: What is the deprecation plan for global built-in functions?](#106-what-is-the-deprecation-plan-for-global-built-in-functions)
- [107: What is the deprecation plan for the import rule?](#107-what-is-the-deprecation-plan-for-the-import-rule)
- [108: How do you silence or fail on deprecation warnings?](#108-how-do-you-silence-or-fail-on-deprecation-warnings)
- [109: Why do import and global built-in deprecations need separate handling?](#109-why-do-import-and-global-built-in-deprecations-need-separate-handling)
- [110: What is the status of LibSass and node-sass?](#110-what-is-the-status-of-libsass-and-node-sass)
- [111: What is the sass-embedded package?](#111-what-is-the-sass-embedded-package)
- [112: How do you define a custom Sass function in the JavaScript API?](#112-how-do-you-define-a-custom-sass-function-in-the-javascript-api)
- [113: What is an importer and when do you need one?](#113-what-is-an-importer-and-when-do-you-need-one)
- [114: How do you customize the warnings the compiler prints?](#114-how-do-you-customize-the-warnings-the-compiler-prints)
- [115: What is the quietDeps option?](#115-what-is-the-quietdeps-option)
- [116: How does @extend affect compile time?](#116-how-does-extend-affect-compile-time)
- [117: How do mixins and placeholders differ in output size?](#117-how-do-mixins-and-placeholders-differ-in-output-size)
- [118: How does nesting affect specificity?](#118-how-does-nesting-affect-specificity)
- [119: Does extend change the specificity of the extended selector?](#119-does-extend-change-the-specificity-of-the-extended-selector)
- [120: What security risks does Sass input have?](#120-what-security-risks-does-sass-input-have)
- [121: How should you limit file access in a build that uses Sass?](#121-how-should-you-limit-file-access-in-a-build-that-uses-sass)
- [122: Why were the global color functions deprecated?](#122-why-were-the-global-color-functions-deprecated)
- [123: Why was the slash division operator deprecated?](#123-why-was-the-slash-division-operator-deprecated)
- [124: How do you expose a design system through a Sass library?](#124-how-do-you-expose-a-design-system-through-a-sass-library)
- [125: How do you keep module boundaries clean in a large Sass codebase?](#125-how-do-you-keep-module-boundaries-clean-in-a-large-sass-codebase)
- [126: How do you find out why the CSS output is so large?](#126-how-do-you-find-out-why-the-css-output-is-so-large)
- [127: What causes selector explosion, and how do you prevent it?](#127-what-causes-selector-explosion-and-how-do-you-prevent-it)
- [128: How would you migrate a project with two hundred Sass files from import to use?](#128-how-would-you-migrate-a-project-with-two-hundred-sass-files-from-import-to-use)
- [129: What is a good way to check that a refactor did not change the CSS?](#129-what-is-a-good-way-to-check-that-a-refactor-did-not-change-the-css)
- [130: How does module resolution work across a monorepo?](#130-how-does-module-resolution-work-across-a-monorepo)
- [131: How do Sass and CSS Modules work together in a React app?](#131-how-do-sass-and-css-modules-work-together-in-a-react-app)
- [132: How do you read a Sass error message?](#132-how-do-you-read-a-sass-error-message)
- [133: Why is compiled Sass output deterministic, and when is it not?](#133-why-is-compiled-sass-output-deterministic-and-when-is-it-not)
- [134: How many decimal places does Sass write in numbers?](#134-how-many-decimal-places-does-sass-write-in-numbers)
- [135: What are the pitfalls of using the global flag inside a mixin?](#135-what-are-the-pitfalls-of-using-the-global-flag-inside-a-mixin)
- [136: How do cyclic module dependencies cause errors?](#136-how-do-cyclic-module-dependencies-cause-errors)
- [137: How do you design nested maps for fast and clear lookups?](#137-how-do-you-design-nested-maps-for-fast-and-clear-lookups)
- [138: What do meta.module-variables and meta.module-functions do?](#138-what-do-metamodule-variables-and-metamodule-functions-do)
- [139: How does Sass namespacing differ from CSS scope?](#139-how-does-sass-namespacing-differ-from-css-scope)
- [140: Does Sass output work in older browsers?](#140-does-sass-output-work-in-older-browsers)
- [141: What should you watch for when moving from node-sass to the sass package?](#141-what-should-you-watch-for-when-moving-from-node-sass-to-the-sass-package)
- [142: What changes are coming in future Dart Sass major versions?](#142-what-changes-are-coming-in-future-dart-sass-major-versions)
- [143: How would you structure a Sass codebase for a design system used by several apps?](#143-how-would-you-structure-a-sass-codebase-for-a-design-system-used-by-several-apps)
- [144: How do you keep Sass compile times low in a large build?](#144-how-do-you-keep-sass-compile-times-low-in-a-large-build)
- [145: What is the difference between compile and compileAsync in the JavaScript API?](#145-what-is-the-difference-between-compile-and-compileasync-in-the-javascript-api)
- [146: How do you handle deprecation warnings from a library you do not control?](#146-how-do-you-handle-deprecation-warnings-from-a-library-you-do-not-control)
- [147: How do you expose a configurable library in Sass?](#147-how-do-you-expose-a-configurable-library-in-sass)
- [148: What is the risk of using Sass math with values from a CMS or an API?](#148-what-is-the-risk-of-using-sass-math-with-values-from-a-cms-or-an-api)
- [149: When would you choose CSS custom properties over Sass for theming in 2026?](#149-when-would-you-choose-css-custom-properties-over-sass-for-theming-in-2026)
- [150: How would you decide whether to adopt Sass for a new project?](#150-how-would-you-decide-whether-to-adopt-sass-for-a-new-project)

---

# Easy Questions (1-50)

## 1: What is Sass?

Sass is a CSS preprocessor. You write styles in a richer language with variables, nesting, mixins, functions and modules, and the Sass compiler turns that code into plain CSS that browsers can read. The reference implementation today is Dart Sass. Sass has no runtime in the browser, so the output is always ordinary CSS.

## 2: What is the difference between Sass and SCSS?

Sass is the original indented syntax. It uses indentation instead of braces and semicolons, and it uses the `.sass` file extension. SCSS is the newer syntax that is a superset of CSS, so any valid CSS file is also valid SCSS. Most teams use SCSS with the `.scss` extension because the syntax looks like CSS.

```scss
// SCSS
$brand: #0a5c36;

.button {
  background: $brand;
}
```

## 3: How do you install Dart Sass in a Node.js project?

Install the `sass` package from npm as a development dependency. It contains the Dart Sass compiler, the command line tool and the JavaScript API.

```bash
npm install --save-dev sass
```

## 4: How do you compile a Sass file from the command line?

Pass the input file and the output file to the `sass` command. You can also run it through `npx` so you do not need a global install.

```bash
npx sass src/styles/main.scss dist/main.css
```

## 5: How do you declare a variable in Sass?

Declare a variable with a dollar sign, a name and a value. You read it by using the same name elsewhere in the file. Variables can hold any value type, including numbers, colors, strings, lists and maps.

```scss
$font-stack: "Inter", sans-serif;
$gutter: 16px;

body {
  font-family: $font-stack;
  padding: $gutter;
}
```

## 6: What does the !default flag do?

The `!default` flag assigns a value only when the variable has no value yet. It is the usual way to write settings that a user can override before the file that defines the default is loaded. Without a value already set, the default is used.

```scss
// _settings.scss
$radius: 4px !default;

// main.scss, which runs before the settings file
$radius: 8px;
```

## 7: What does the !global flag do?

The `!global` flag changes a variable that was declared outside a local block, such as a mixin, function or rule. Without it, assigning to a variable inside a block creates a new local variable. Use it sparingly, because it makes the code harder to follow.

```scss
$count: 1;

.box {
  $count: 2 !global;
}
// $count is now 2 everywhere
```

## 8: How does nesting work in SCSS?

Nesting lets you put a selector inside another selector block. The compiler joins the selectors so that the nested rule applies only inside the parent. It is useful for grouping related rules, but deep nesting makes the output selectors long and hard to override.

```scss
.nav {
  ul {
    margin: 0;
  }
  a {
    color: inherit;
  }
}
// .nav ul { margin: 0; }
// .nav a { color: inherit; }
```

## 9: What does the ampersand mean in a nested selector?

The ampersand stands for the full parent selector. You use it for pseudo-classes, modifiers and states that should attach to the parent itself rather than to a descendant.

```scss
.button {
  &:hover {
    opacity: 0.9;
  }
  &.is-active {
    font-weight: bold;
  }
}
// .button:hover and .button.is-active
```

## 10: How do you add a suffix to the parent selector?

Put text right after the ampersand to build a selector that combines the parent name with a suffix. This is a common way to write BEM style class names without repeating the block name.

```scss
.card {
  &__title {
    font-size: 1.25rem;
  }
  &--large {
    padding: 2rem;
  }
}
// .card__title and .card--large
```

## 11: What is interpolation in Sass?

Interpolation inserts the value of an expression into a selector, property name, media query, URL or string. You write the expression inside `#{ }`. It is the way to use a variable in places where a plain variable reference is not allowed.

```scss
$side: left;

.menu {
  margin-#{$side}: 0;
  content: "Hello #{$side}";
}
```

## 12: What is a partial in Sass?

A partial is a Sass file whose name starts with an underscore, for example `_colors.scss`. The compiler does not turn a partial into its own CSS file. You load it from another file with the `use` rule, and you can leave off the underscore and the extension in the path.

## 13: What does the use rule do?

The `@use` rule loads another Sass file or a built-in module and makes its members available to the current file. Each loaded file is evaluated only once, even if several files load it. Members are accessed through a namespace, which is the file name by default.

```scss
@use "colors";

.alert {
  color: colors.$danger;
}
```

## 14: How do you change the namespace of a module loaded with use?

Add the `as` keyword followed by a new name. You can also write `as *` to remove the namespace, but that is only a good idea for small files, because it can hide where a name came from.

```scss
@use "sass:math" as m;
@use "colors" as palette;

.thing {
  width: m.div(100px, 4);
  color: palette.$danger;
}
```

## 15: Which built-in Sass modules are there?

Dart Sass has six built-in modules, all loaded with a `sass:` prefix. They are `sass:color`, `sass:list`, `sass:map`, `sass:math`, `sass:meta` and `sass:string`. Each module is loaded with `@use` and called through its namespace, for example `math.div` or `map.get`.

## 16: Why is the import rule being replaced by use?

The `@import` rule loads a file into one shared global scope, so every variable, mixin and function from every import ends up in the same place and can clash. It also loads the same file again each time it appears. Dart Sass deprecated `@import` starting in version 1.80.0, and the team plans to remove it in a future major version, so new code should use `@use` and `@forward`.

## 17: How do you define and include a mixin?

A mixin is a reusable block of declarations. You define it with the `@mixin` rule and insert it into a rule with the `@include` rule. The mixin output is copied to the place where it is included.

```scss
@mixin truncate {
  overflow: hidden;
  white-space: nowrap;
  text-overflow: ellipsis;
}

.title {
  @include truncate;
}
```

## 18: How do you pass arguments to a mixin?

List the parameter names in parentheses after the mixin name. You can give a parameter a default value, and the caller can then leave it out. Arguments are passed by position unless the caller names them.

```scss
@mixin rounded($radius, $clip: false) {
  border-radius: $radius;
  @if $clip {
    overflow: hidden;
  }
}

.avatar {
  @include rounded(50%, true);
}
```

## 19: What are keyword arguments?

A keyword argument is a call argument written as `name: value`, so the order does not matter. Keyword arguments make calls easier to read when a mixin or function has several optional parameters.

```scss
.badge {
  @include rounded($radius: 999px);
}
```

## 20: What is a content block in a mixin?

A mixin can accept a block of styles from the caller, called a content block. The mixin places the block where it contains the `@content` rule. This is useful for wrapping styles, such as a media query around any rule.

```scss
@mixin on-tablet {
  @media (min-width: 768px) {
    @content;
  }
}

.nav {
  @include on-tablet {
    display: flex;
  }
}
```

## 21: How do you write a function in Sass?

A function is defined with `@function`, takes arguments, and must return a value with the `@return` rule. Functions compute values and cannot output CSS rules. You call them inside declarations, such as a property value.

```scss
@use "sass:math";

@function rem($px, $base: 16px) {
  @return math.div($px, $base) * 1rem;
}

h1 {
  font-size: rem(32px);
}
```

## 22: What is the difference between a mixin and a function?

A mixin outputs CSS declarations or rules, and you add it with `@include`. A function returns a value, and you call it inside an expression. If you need to produce a color, a number or a string, use a function. If you need to produce a block of CSS, use a mixin.

## 23: How do the if and else rules work?

The `@if` rule runs its block only when the condition is truthy, and `@else if` and `@else` add more branches. Only `false` and `null` are falsy in Sass. Everything else, including `0` and an empty string, is truthy.

```scss
@mixin status($level) {
  @if $level == "error" {
    color: red;
  } @else if $level == "warn" {
    color: orange;
  } @else {
    color: green;
  }
}
```

## 24: How does the each rule work?

The `@each` rule loops over the items in a list or a map. For a map, you name two variables, the key and the value. It is often used to generate classes from a list of names.

```scss
$sizes: small, medium, large;

@each $size in $sizes {
  .text-#{$size} {
    font-size: 1rem;
  }
}
```

## 25: How do the for and while rules differ?

The `@for` rule counts from one number to another. Use `through` to include the last number and `to` to stop just before it. The `@while` rule repeats its block as long as the condition stays true, so you must change the variable inside the loop to avoid an endless loop.

```scss
@for $i from 1 through 3 {
  .mt-#{$i} {
    margin-top: $i * 4px;
  }
}
```

## 26: What is a Sass map and how do you write one?

A map is a set of key and value pairs written in parentheses. Keys and values can be any Sass value, and the pairs are separated by commas. Maps are useful for groups of related settings, such as breakpoints or color palettes.

```scss
$breakpoints: (
  small: 480px,
  medium: 768px,
  large: 1024px,
);
```

## 27: What is a Sass list and how is it different from a map?

A list is an ordered series of values separated by commas or spaces. A map is a list of key and value pairs, so the order of its keys is kept but you look values up by key. Lists are good for things such as a set of font families or a set of sizes.

```scss
$margins: 4px 8px 12px;
$families: "Helvetica", "Arial", sans-serif;
```

## 28: What is a placeholder selector?

A placeholder selector starts with a percent sign, such as `%message-base`. It has no CSS output on its own, so it only appears in the final CSS when something extends it. Use it to share styles without creating a class that people might use in their HTML.

```scss
%message-base {
  padding: 1rem;
  border-radius: 4px;
}

.message-success {
  @extend %message-base;
  background: #e6f6ec;
}
```

## 29: What does the extend rule do?

The `@extend` rule makes one selector share the styles of another selector. The compiler adds the extending selector to the rule of the selector it extends, instead of copying the declarations. This keeps the CSS smaller, but it can change how selectors match in the output.

```scss
.btn {
  padding: 0.5rem 1rem;
}

.btn-primary {
  @extend .btn;
  background: blue;
}
```

## 30: How does Sass handle math operators?

Sass supports addition, subtraction, multiplication, division and modulo, and it keeps units in the calculation. Mixed units can cause an error when they cannot be combined, for example adding pixels to percentages. The slash character for division is deprecated in favor of the `math.div` function, because a slash between two numbers can also be part of a CSS shorthand.

```scss
@use "sass:math";

.box {
  width: 200px * 2;
  height: math.div(300px, 3);
}
```

## 31: How do you change the lightness of a color in Sass?

Use the `color.adjust` function from the `sass:color` module. It adds or subtracts an amount from a channel, such as lightness, and leaves the other channels alone. Global color functions such as `lighten` and `darken` are deprecated, so new code should use the module.

```scss
@use "sass:color";

$brand: #3366cc;

.button {
  background: $brand;
  &:hover {
    background: color.adjust($brand, $lightness: -10%);
  }
}
```

## 32: What do the debug, warn and error rules do?

The `@debug` rule prints a value to the terminal, which helps while you work on a file. The `@warn` rule prints a warning and lets the compile continue. The `@error` rule stops the compile with a message, and it is used to reject bad arguments in mixins and functions.

```scss
@mixin size($value) {
  @if $value < 0 {
    @error "Size cannot be negative, got #{$value}";
  }
  width: $value;
}
```

## 33: What is the difference between the two comment styles in Sass?

A double slash starts a comment that runs to the end of the line, and the compiler removes it from the output. A slash star comment is kept in the expanded output, and an exclamation mark after the opening slash star keeps it even in compressed output. Use the exclamation form for license headers.

```scss
// This comment is removed from the CSS.
/* This comment stays in expanded output. */
/*! This comment stays in every output style. */
```

## 34: What is a source map?

A source map is a separate file that links each line of the generated CSS back to the line in the Sass file that produced it. Browser developer tools use it to show the original Sass code. The compiler writes one when you ask for it with the `--source-map` flag, and the flag is the usual way to turn it on for a build.

## 35: How do you compile Sass while you work on it?

Use the `--watch` flag. The compiler then stays running and rebuilds the CSS each time a file changes. This is handy during development, but most projects use their build tool's Sass integration instead.

```bash
npx sass --watch src/styles:dist/css
```

## 36: What output styles does the Sass compiler support?

The compiler supports two common output styles. The `expanded` style is the default and puts each declaration on its own line. The `compressed` style removes spaces and line breaks, which makes the file smaller for production.

```bash
npx sass --style=compressed src/main.scss dist/main.css
```

## 37: How do nested media queries work?

When you put a media query inside a rule, Sass moves it to the top level of the output and repeats the selector inside it. You can nest several media queries and Sass combines the conditions with `and`. This keeps related code together in the source.

```scss
.card {
  padding: 1rem;
  @media (min-width: 768px) {
    padding: 2rem;
  }
}
```

## 38: What does the at-root rule do?

The `@at-root` rule moves a selector, or a block of selectors, out of its parent so that it is written at the top level of the output. It is often used with the ampersand to write a selector that is not nested under its parent.

```scss
.card {
  @at-root .theme-dark & {
    background: #111;
  }
}
// .theme-dark .card { background: #111; }
```

## 39: Can you nest properties in Sass?

Yes. A property such as `font` can have a block of sub-properties, such as `font-family` and `font-size`. The compiler joins the property name with each sub-property name. This is handy for groups of properties that share a prefix.

```scss
.title {
  font: {
    family: "Georgia", serif;
    size: 1.5rem;
    weight: bold;
  }
}
```

## 40: How do you use a Sass variable inside a CSS custom property?

A custom property value is not parsed by Sass, so you use interpolation to insert the Sass value. The custom property name itself is a plain CSS name.

```scss
$gap: 12px;

:root {
  --gap: #{$gap};
}
```

## 41: Are null and false the only falsy values in Sass?

Yes. The `@if` rule and the `and`, `or` and `not` operators treat only `null` and `false` as false. Zero, an empty string and an empty list are all truthy. This surprises developers who know JavaScript, where `0` and `""` are falsy.

## 42: What is the difference between quoted and unquoted strings?

A quoted string keeps its quotes in the output, and an unquoted string does not. When you add two strings with the plus operator, the result takes the quote style of the left-hand string. The `string.unquote` and `string.quote` functions convert between the two forms.

```scss
@use "sass:string";

.label::before {
  content: string.quote("Hi");
}
```

## 43: What does the through keyword mean compared with to in a for loop?

`through` includes the end number in the loop, so `from 1 through 3` runs three times. `to` stops before the end number, so `from 1 to 3` runs two times. Pick the one that matches what the code means.

## 44: How do you use a media query with a variable?

Put the variable inside parentheses in the media query and use interpolation if the query is built from several parts. A plain variable works for a value, and `#{ }` works when you need the whole query text from a variable.

```scss
$tablet: 768px;

@media (min-width: $tablet) {
  .nav {
    display: flex;
  }
}
```

## 45: Does the use rule load a file more than once?

No. Sass evaluates each module once, even if several files load it with `@use`. The module's CSS is emitted only once. This is one of the main differences from the old `@import` rule, which could repeat the same CSS each time.

## 46: How do variable scopes work in Sass?

A variable declared at the top level of a file is global to that file. A variable declared inside a block, such as a rule, mixin or function, is local to that block. A local variable hides an outer variable with the same name, which is why `!global` exists.

```scss
$color: red;

.box {
  $color: blue;
  color: $color;
}
// .box { color: blue; }
```

## 47: What does the extend rule do to selectors that are nested in media queries?

When a selector is extended inside a media query, Sass only adds the extending selector inside that same media query. The extend can only find selectors that exist in the same media context, so a rule outside the query will not gain the styles. This is a common source of bugs.

## 48: What happens when you put the same mixin in two places?

The mixin's declarations are copied into each place it is included, so the output repeats them. This is useful for small snippets, but a large mixin used many times can make the CSS much bigger. A placeholder with `@extend` can avoid that repetition.

## 49: How do you write a CSS comment that describes a mixin for other developers?

Use a slash star comment above the mixin, or double slash comments for short notes. Document the arguments and their default values there. Comments are removed from the output if you use double slashes, so they are safe for internal notes.

## 50: Why would a team choose Sass over plain CSS?

Sass gives a team variables, functions, modules and mixins, so repeated values and patterns live in one place. It also lets the team organize large stylesheets into partials. Modern CSS now has custom properties and nesting, so many teams use both, with Sass handling build-time logic and CSS handling runtime values.

# Moderate Questions (51-100)

## 51: What does the forward rule do?

The `@forward` rule loads a module and makes its members available to any file that loads the file with the forward rule. It is used in library entry points, so the library can be split into many small files while users see one clean API. A file that uses `@forward` does not get the members for itself unless it also uses `@use`.

```scss
// lib/_index.scss
@forward "buttons";
@forward "cards";
```

## 52: How do the show and hide keywords work with forward?

`show` forwards only the names you list, and `hide` forwards everything except the names you list. Names can be mixins, functions or variables, and variables are written with their dollar sign.

```scss
@forward "src/list" hide list-reset, $horizontal-list-gap;
@forward "library" show border, $border-color;
```

## 53: How do you add a prefix to forwarded members?

Add `as` with a prefix followed by an asterisk. Every forwarded member gets the prefix, which avoids clashes when two libraries use the same names. The prefix is only added to the public name, so the module itself does not change.

```scss
@forward "library" as btn-*;
// the mixin "border" is now available as btn-border
```

## 54: How do you configure a module that you load with use?

Add the `with` keyword followed by a map of variable names and values in parentheses. The module must declare those variables with `!default`, because a configured value only replaces a default. You can only configure a module before it is loaded for the first time.

```scss
// _library.scss
$black: #000 !default;
$border-radius: 0.25rem !default;

// main.scss
@use "library" with (
  $black: #222,
  $border-radius: 0.1rem
);
```

## 55: What happens if you configure a module that was already loaded?

Sass raises an error, because the module has already been evaluated with its values. The fix is to move the `@use ... with` rule to the first file that loads the module, before any other file loads it. This is one reason to keep configuration in an entry file.

## 56: What are private members in a module?

A member whose name starts with a hyphen or an underscore is private to its module. Other files cannot load it with a namespace or forward it. Use private names for helpers that are only meant for the module itself.

```scss
// _math-helpers.scss
@use "sass:math";

@function -clamp-unit($value) {
  @return math.div($value, 1px);
}
```

## 57: How do rest arguments work?

A parameter with three dots after its name collects all extra arguments into a list. The caller can also pass a list with three dots after it, which spreads the list into separate arguments. Rest arguments are handy for wrapper mixins that forward whatever the caller gives them.

```scss
@mixin shadow($shadows...) {
  box-shadow: $shadows;
}

.card {
  @include shadow(0 1px 2px red, 0 4px 8px blue);
}

$values:
  0 1px 2px red,
  0 4px 8px blue;
.panel {
  @include shadow($values...);
}
```

## 58: How do you inspect the type or value of something at compile time?

Use the `meta.type-of` function to get the type name as a string, and `meta.inspect` to get the value as text. These are useful for debugging or for writing functions that check their input.

```scss
@use "sass:meta";

@debug meta.type-of(10px); // number
@debug meta.inspect(
  (
    a: 1,
    b: 2,
  )
); // (a: 1, b: 2)
```

## 59: How do you read and update a map?

Use functions from the `sass:map` module. `map.get` returns the value for a key, or `null` when the key is missing. `map.set` and `map.merge` return a new map, because Sass values do not change in place.

```scss
@use "sass:map";

$theme: (
  primary: #0a5c36,
  text: #222,
);
$dark: map.merge(
  $theme,
  (
    text: #eee,
  )
);

.title {
  color: map.get($dark, text);
}
```

## 60: How do you check which keys a map has?

Use `map.has-key` to test for one key, and `map.keys` or `map.values` to get all keys or values as a list. `map.remove` returns a new map without the given keys.

```scss
@use "sass:map";

$sizes: (
  sm: 4px,
  md: 8px,
);

@debug map.has-key($sizes, sm); // true
@debug map.keys($sizes); // sm, md
```

## 61: How do you read items from a list?

Use `list.nth` to get the item at a position. Positions start at one, not zero, and negative numbers count from the end. `list.length` returns how many items the list has.

```scss
@use "sass:list";

$stack: "Inter", "Arial", sans-serif;

.body {
  font-family: list.nth($stack, 1);
}
```

## 62: How do you add an item to a list and join two lists?

Use `list.append` to add an item at the end, and choose the separator with its `$separator` argument. Use `list.join` to combine two lists. Both functions return a new list.

```scss
@use "sass:list";

$base: 1px 2px;
$more: list.append($base, 3px, $separator: space);
$all: list.join($more, 4px);
```

## 63: What is the difference between a comma list and a space list?

A comma list separates items with commas, as in a font family list. A space list separates items with spaces, as in a shorthand like margin. A list in parentheses can be either. The `list.separator` function returns which one a list uses.

## 64: How do you convert a number to a percentage or work with units?

Use `math.percentage` to turn a unitless ratio into a percentage, and `math.unit` to read the unit as a string. The `math.div` function divides numbers and keeps the units, so the result is correct for mixed-unit inputs.

```scss
@use "sass:math";

$columns: 3;
.col {
  width: math.percentage(math.div(1, $columns)); // 33.3333%
}
```

## 65: How do you round a number in Sass?

The `math` module has `math.round`, `math.ceil`, `math.floor` and `math.abs`. They work on numbers and keep the unit, so `math.round(4.6px)` returns `5px`.

```scss
@use "sass:math";

.label {
  font-size: math.round(14.6px); // 15px
  margin: math.abs(-4px); // 4px
}
```

## 66: How do you get the larger or smaller of two values?

Use `math.max` and `math.min`. They work on numbers with the same units, and they are useful for clamping a value that comes from a variable. For values that the browser must compute at runtime, CSS `min()` and `max()` are often the better choice.

```scss
@use "sass:math";

$gutter: 24px;
.wrap {
  padding: math.max($gutter, 16px);
}
```

## 67: How do you read one channel of a color?

Use `color.channel` with the channel name and the color space. For the RGB space, the names are `red`, `green` and `blue`. The function returns a plain number, so you can use it in math.

```scss
@use "sass:color";

$brand: #3366cc;
@debug color.channel($brand, "red", $space: rgb); // 51
```

## 68: How do you mix two colors?

Use `color.mix`. It blends the colors by weight, and the default weight is an even split. The result is a new color, so the original variables stay the same.

```scss
@use "sass:color";

$primary: #0a5c36;
$paper: #ffffff;

.tint {
  background: color.mix($primary, $paper, 20%);
}
```

## 69: What is the difference between color.adjust, color.change and color.scale?

`color.change` sets a channel to an exact value. `color.adjust` adds or subtracts an amount from a channel. `color.scale` moves a channel a percentage of the way toward its maximum or minimum, so the result depends on how far the channel already is. Pick the one that matches the meaning of the change you want.

```scss
@use "sass:color";

$base: #3366cc;
$a: color.change($base, $alpha: 0.5);
$b: color.adjust($base, $lightness: 10%);
$c: color.scale($base, $lightness: 30%);
```

## 70: How do you move from import to use with an existing project?

Start by changing the entry file to use the module system. Convert each `@import` to `@use`, add namespaces to the calls, and move shared variables into a file that other files load with `@use`. The Sass team provides a migrator tool that does most of this work, which you run with the `sass-migrator` command.

## 71: What is the difference between using import and use for scope?

With `@import`, everything from the imported file joins the importing file's scope, so names can collide without warning. With `@use`, members stay in a namespace, and only the file that loads the module can see them with that name. `@use` also loads each module once.

## 72: What does loadPaths do?

The `loadPaths` option tells the compiler which folders to search when it resolves a path in a `@use` or `@forward` rule. This is how a project loads a shared library without a long relative path. It replaces the older `includePaths` option in the JavaScript API.

```js
import * as sass from "sass";

const result = sass.compile("src/main.scss", {
  loadPaths: ["node_modules", "src/shared"],
});
```

## 73: How do you use Sass with Vite?

Install the `sass` package, and Vite compiles `.scss` and `.sass` files on its own. You import the file from your JavaScript, or link it from HTML, and Vite passes it through the Dart Sass compiler. No extra loader is needed.

```bash
npm install --save-dev sass
```

```js
import "./styles/main.scss";
```

## 74: How do you use Sass with webpack?

Install `sass`, `sass-loader` and `css-loader`, then add a rule for `.scss` files that runs `sass-loader` first. The loader calls Dart Sass and passes the resulting CSS on to the next loader. The order of the loaders matters, because they run from the last one to the first.

## 75: How would you build a theme with maps?

Store the colors or sizes for each theme in a map, and write one function or mixin that reads from the active map. Each theme can then be generated by looping over the map. This keeps the design tokens in one place and avoids copying values.

```scss
@use "sass:map";

$themes: (
  light: (
    bg: #fff,
    text: #111,
  ),
  dark: (
    bg: #111,
    text: #eee,
  ),
);

@each $name, $tokens in $themes {
  .theme-#{$name} {
    background: map.get($tokens, bg);
    color: map.get($tokens, text);
  }
}
```

## 76: What are the common pitfalls of using extend?

`@extend` can make the output selectors match more elements than you expect, because every selector that matches the extended one gets the new selector too. It also cannot cross media query boundaries, and it can produce long selector lists in large projects. Use it for small, clear relationships, and use a mixin when the styles need to stay local.

## 77: When should you use a placeholder instead of a class for shared styles?

Use a placeholder when the shared styles are a building block that should never be used alone in HTML. A class can be used directly, which is sometimes what you want, but then changing it can affect unrelated markup. Placeholders keep the shared rules internal to the stylesheet.

## 78: How do you lint Sass files?

Use Stylelint with an SCSS-aware configuration, such as `stylelint-config-standard-scss`, along with the Sass parser it needs. Stylelint checks the source for mistakes and style rules before the build, so problems show up in the editor and in continuous integration.

## 79: What is the 7-1 folder pattern?

The 7-1 pattern splits a Sass codebase into seven folders of partials, such as base, components, layout and utilities, plus one main entry file. The entry file loads the folders with `@use` in a fixed order. The layout is a convention, so teams can adapt it, but the main idea is to keep each partial focused on one job.

## 80: How do you build a design token file?

Put the tokens in a settings partial with `!default`, so the values can be overridden by the entry file. Group related tokens in maps, such as colors, spacing and type sizes, and read them from one place. This keeps design decisions in one file.

```scss
// _tokens.scss
$spacing: (
  sm: 0.5rem,
  md: 1rem,
  lg: 2rem,
) !default;
```

## 81: When should you use a Sass variable and when should you use a CSS custom property?

Use a Sass variable for values that the compiler needs, such as values used in math, color functions or loops. Use a CSS custom property for values that must change at runtime, such as a theme switch in the browser or a value that a media query updates. Many projects use both, with Sass writing the custom property from its variables.

## 82: How do Sass and CSS cascade layers work together?

Sass does not change how the `@layer` rule works, so you can write it inside a Sass file the same way you write it in CSS. Each layer name in the output is plain text. The layer order is decided by where the layers first appear in the final CSS, so the import order of your modules affects it.

```scss
@layer base, components;

@layer base {
  body {
    margin: 0;
  }
}
```

## 83: How do you compile a Sass file from Node.js?

Import the `sass` package and call `sass.compile` with the file path. The function returns an object, and the `css` property holds the output string. The call blocks until the compile is done, so it suits build scripts.

```js
import * as sass from "sass";

const result = sass.compile("src/styles/main.scss", {
  style: "compressed",
});

console.log(result.css);
```

## 84: How do you compile Sass text that is not in a file?

Use `sass.compileString` and pass the source as a string. You can give a `url` option so that relative imports are resolved from a known location. This is handy for tests or for styles that a tool builds in memory.

```js
import * as sass from "sass";

const { css } = sass.compileString(`
  $color: #c00;
  p { color: $color; }
`);
```

## 85: How do you generate a source map with the JavaScript API?

Set the `sourceMap` option to `true`, and the result contains a `sourceMap` object. Write that object to a file and link it from the CSS, or let your build tool handle it. The source map is what lets browser developer tools show your Sass lines.

```js
import * as sass from "sass";

const result = sass.compile("src/main.scss", { sourceMap: true });
// result.sourceMap holds the map object
```

## 86: How do you debug a rule that produces the wrong CSS?

Start by compiling the file and reading the output, then add `@debug` lines to the Sass to print the values at each step. Use a source map in the browser developer tools to find the original line that produced a bad declaration. Check for a missing `!default` or a variable that another file overrode.

## 87: Should production builds use compressed output?

Yes, in most projects. The compressed style removes whitespace and comments that are not marked as important, which makes the CSS smaller to download. Keep the expanded style during development, because it is easier to read and to match against the source.

## 88: In what order should Sass, PostCSS and minification run?

Compile Sass first, because the output is plain CSS. Then run PostCSS plugins such as Autoprefixer on that CSS, and minify last. Running Autoprefixer before Sass would not see the final CSS, so the order matters.

## 89: What effect does extend have on file size and specificity?

Extend usually makes the CSS smaller, because the declarations are written once and the selectors are grouped. It does not change the specificity of the extended rule, but the extended selectors become part of the same rule, so an override may stop working as expected. Check the output after each change to a shared selector.

## 90: How do you generate utility classes from a map?

Loop over a map with `@each`, and create one class per key. Use interpolation to build the class name and the value. This is a common way to produce spacing or color utilities from one set of tokens.

```scss
$spacers: (
  0: 0,
  1: 0.25rem,
  2: 0.5rem,
);

@each $key, $value in $spacers {
  .m-#{$key} {
    margin: $value;
  }
}
```

## 91: Why does deep nesting cause problems?

Each level of nesting adds to the selector, so a rule nested four levels deep can have a long selector with high specificity. These selectors are hard to override and slow to read. Keep nesting to two or three levels, and use a class name when you need a deeper rule.

## 92: How do you write a function that returns a value from a map with a fallback?

Check the key with `map.has-key` before you read it, and raise an error when it is missing. `map.get` would return `null` for a missing key, which can quietly produce an empty declaration. An explicit error makes a typo in a token name easy to find.

```scss
@use "sass:map";

@function token($theme, $name) {
  @if map.has-key($theme, $name) {
    @return map.get($theme, $name);
  }
  @error "Unknown token: #{$name}";
}
```

## 93: What does meta.load-css do?

`meta.load-css` is a mixin that loads a module and includes its CSS in the output at the place where you include it. It can pass configuration through its `with` argument. It is useful when a file needs to output the CSS of a module dynamically, such as a theme that is generated per entry point.

```scss
@use "sass:meta";

@include meta.load-css("theme", $with: ("primary": #0a5c36));
```

## 94: How do you get a function as a value and call it later?

Use `meta.get-function` to get a function by name, and `meta.call` to call it with arguments. This lets one mixin accept a function, such as a function that picks a color for a state.

```scss
@use "sass:color";
@use "sass:meta";

@function dark($c) {
  @return color.scale($c, $lightness: -20%);
}

$picker: meta.get-function("dark");
```

## 95: Why does Sass raise an error when I mix units?

Sass only adds or subtracts numbers that have compatible units, such as `px` and `px`, or `px` and an absolute length like `cm`. Adding `px` to `%` is an error, because the result has no meaning in Sass. Use `math.compatible` to test units, or write a calc expression when the browser should compute the value.

## 96: Why must the use rule come before other rules?

The `@use` and `@forward` rules must appear before any other rule in the file, except for `@charset` and comments. Sass needs to know the modules before it evaluates the rest of the file. Putting a style rule first causes a compile error.

## 97: How do you avoid name clashes when two modules define the same mixin?

Load each module with its own namespace, so the calls are written as `buttons.base()` and `cards.base()`. The namespaces make the source of each name clear. You can also use `as` to choose a short name for each namespace.

## 98: How do you write a responsive font size with Sass math?

Use `math.div` to compute a step between two sizes, then use the step in a formula with a viewport unit. Sass cannot read the viewport, so the result is a plain CSS calc expression. Check the output, because Sass only evaluates parts it can compute.

## 99: Do quoted and unquoted strings compare equal in Sass?

Yes. The string `"primary"` and the unquoted `primary` are equal in comparisons and as map keys, so `map.get` finds the key either way. The quotes only affect the output text. Be aware of this when the same key is written in different styles.

## 100: What are the most common Sass mistakes you see in a team project?

The usual mistakes are using `@import` in new files, writing the slash division operator instead of `math.div`, relying on global color functions, nesting too deeply, and letting `@extend` cross module boundaries without checking the output. Each one has a simple fix. A linter and a short review checklist catch most of them.

# Advanced Questions (101-150)

## 101: How does the Sass compiler turn source into CSS?

The compiler runs in stages. It parses the file into a syntax tree, evaluates it with the current variables, functions, mixins and modules, and then serializes the result as CSS. Evaluation is where variables, control flow and mixins are resolved, so by the time the output is written, no Sass constructs are left.

## 102: How does the module system decide what to evaluate?

Each file is identified by its canonical URL, and the compiler evaluates it at most once per compile. The graph of `@use` and `@forward` rules is walked in order, so a module's members exist before the file that uses them is evaluated. A cycle in the graph is an error, because a module would need its own output before it was ready.

## 103: How does the configuration of a module work internally?

A `with` clause passes a map of values to the module before it runs, and the module's `!default` declarations take those values. Once a module is loaded, its configuration is fixed for the rest of the compile. A second load with different values raises an error, which is why the first load decides the configuration.

## 104: What is the legacy JavaScript API?

The legacy API is the `render` function and the callback style that Sass offered before the modern `compile` functions. It is still in older build tools, and its deprecation started in Dart Sass 1.45.0. Warnings for it began in 1.79.0, and the team has said it will be removed in Dart Sass 2.0.0.

## 105: How do you move from the legacy API to the modern API?

Replace `sass.render` with `sass.compile` for files, or `sass.compileAsync` when you need async importers and functions. The options change too: `includePaths` becomes `loadPaths`, and custom functions and importers use the modern object shapes. The Sass migration guide lists each option, and it is best to test the output against the old output before you switch.

## 106: What is the deprecation plan for global built-in functions?

Dart Sass 1.80.0 began warning about the global versions of functions that now live in `sass:` modules, such as `darken` or `map-get`. The team plans to remove them in Dart Sass 3.0.0. Until then, the module versions are the supported way to write new code, and the module system migrator can convert existing calls.

## 107: What is the deprecation plan for the import rule?

Dart Sass 1.80.0 deprecated `@import`. The team plans to remove it in Dart Sass 3.0.0, and it says the removal will not come until at least two years after the 1.80.0 deprecation. New code should use `@use` and `@forward`, and old code can keep working during the transition.

## 108: How do you silence or fail on deprecation warnings?

The command line tool accepts `--silence-deprecation` with a name, and the JavaScript API accepts a `silenceDeprecations` list. The `fatalDeprecations` option, or `--fatal-deprecation` on the command line, turns a deprecation into an error. Teams use fatal mode in continuous integration to stop new uses of old features.

```js
import * as sass from "sass";

sass.compile("src/main.scss", {
  silenceDeprecations: ["global-builtin"],
  fatalDeprecations: ["import"],
});
```

## 109: Why do import and global built-in deprecations need separate handling?

They are tracked as separate deprecations, so silencing one does not silence the other. A project that is still using `@import` in some files and global functions in others must list both names while it migrates. Silencing them both by mistake can hide a new problem, so keep the list short and remove names as the code changes.

## 110: What is the status of LibSass and node-sass?

LibSass and the packages built on it, including node-sass, were deprecated in October 2020. Sass announced in 2025 that LibSass has reached end of life. New projects should use the `sass` package, which is Dart Sass, and old projects should move off node-sass.

## 111: What is the sass-embedded package?

`sass-embedded` is an npm package that runs the Dart Sass compiler in a separate host process and talks to it over a protocol. It is an alternative to the `sass` package with the same language and output. Teams with large builds sometimes use it for speed, but they should measure the result in their own pipeline.

## 112: How do you define a custom Sass function in the JavaScript API?

Pass a `functions` option, where each key is a function signature and each value is a callback. The callback receives Sass values and must return a Sass value, so you use the value classes from the `sass` package. Custom functions run in JavaScript, so keep them small and deterministic.

```js
import * as sass from "sass";

sass.compile("src/main.scss", {
  functions: {
    "double($n)": (args) =>
      new sass.SassNumber(args[0].assertNumber().value * 2),
  },
});
```

## 113: What is an importer and when do you need one?

An importer is an object you pass in the `importers` option. It tells the compiler how to find a file for a `@use` or `@forward` URL, for example when the files come from a virtual file system or from a custom package resolver. Plain `loadPaths` covers most projects, so importers are for special cases.

## 114: How do you customize the warnings the compiler prints?

Pass a `logger` option with methods for warnings and debug messages. You can send messages to your own logger, filter them, or collect them for a report. This is the place to handle warnings that come from third-party packages.

## 115: What is the quietDeps option?

The `quietDeps` option hides deprecation warnings that come from files inside dependencies, such as packages in `node_modules`. Your own files still print their warnings. It helps a team that does not control a library still see its own problems without flooding the build output.

## 116: How does @extend affect compile time?

The compiler has to find every selector that matches an extended selector and rewrite the lists. In a large stylesheet with many extends and long selector lists, this work grows quickly. Placeholders and mixins can reduce the amount of matching, and you can measure the cost by timing the compile before and after a change.

## 117: How do mixins and placeholders differ in output size?

A mixin copies its declarations into every place it is included, so output grows with each use. A placeholder with `@extend` writes the declarations once and adds selectors to a shared rule, which often gives a smaller file. Neither is always better, so measure the compressed output size for a real page.

## 118: How does nesting affect specificity?

Each level of nesting adds selector parts, which increases specificity and makes the rule harder to override. A rule such as `.a .b .c .d` has more specificity than a single class, even when the styles are simple. Flatter selectors, such as a single class per component, keep overrides easy.

## 119: Does extend change the specificity of the extended selector?

No. The extending selector takes the styles, but the specificity of each output selector is the same as the selector you wrote in the source. The problem is that the extended rule can now match more elements, so a later override can apply in places it did not before.

## 120: What security risks does Sass input have?

If you compile Sass from user input, the user can use `@use` and `@import` to load files from your file system within the load paths. Interpolation also lets user text become CSS, which can break layouts or load external resources in `url()` values. Do not compile untrusted Sass, and escape user values before they go into a stylesheet.

## 121: How should you limit file access in a build that uses Sass?

Set `loadPaths` to a short list of folders you control, and do not add the whole project or home folder. Keep user-generated files out of the paths that the compiler can read. Review the load path list when you add a dependency that brings its own Sass files.

## 122: Why were the global color functions deprecated?

The global functions such as `darken` and `mix` were written before the color spaces were well defined, so they could give results that do not match the browser. The module versions, such as `color.adjust` and `color.mix`, use clearer rules and support more color spaces. Migrate by replacing each global call with the module call and checking the color output.

## 123: Why was the slash division operator deprecated?

A slash between two numbers is also valid in CSS shorthands, such as `font: 12px/1.5`, so Sass cannot always tell whether the author meant a division. The `math.div` function is explicit, and it avoids this ambiguity. The migration is mechanical, but it needs a review because a change in one place can affect the CSS in another.

## 124: How do you expose a design system through a Sass library?

Make an entry file that uses `@forward` for each public partial, and use `show` or `hide` to limit the public API. Keep the private helpers behind names that start with a hyphen or underscore. Document the configuration variables and their defaults, so consumers can override them with `@use ... with`.

## 125: How do you keep module boundaries clean in a large Sass codebase?

Give each module one job, such as tokens, mixins or components, and load modules through `@use` rather than sharing global names. Limit what each file forwards, and avoid `@extend` across module boundaries. Linting rules and a short review checklist keep the boundaries stable as the team grows.

## 126: How do you find out why the CSS output is so large?

Compile in expanded style and count the rules for each selector, looking for repeated blocks. Mixins that are included in loops are a common cause, because each include copies the declarations. Source maps help you trace a large block back to the line that produced it.

## 127: What causes selector explosion, and how do you prevent it?

Selector explosion happens when nested rules and multiple selector lists multiply together, so a single source rule produces many output selectors. It is often caused by nesting a list of selectors inside another list. Keep lists short, nest less, and split complex rules into separate classes.

## 128: How would you migrate a project with two hundred Sass files from import to use?

Run the migrator first, then review its output file by file, and compare the compiled CSS before and after the change. Silence the import deprecation while the migration is in progress, and turn it into an error once a file is done so it cannot come back. Finish with the built-in function names, which can use the same approach.

## 129: What is a good way to check that a refactor did not change the CSS?

Compile the code before and after the change, then diff the compressed output. Small differences in order can be normal, so normalize the output before comparing. Visual regression tests catch problems that a text diff cannot, such as a changed cascade order.

## 130: How does module resolution work across a monorepo?

Each `@use` path is resolved against the file that contains it, then against the load paths in order. Two packages that install different copies of the same library are two separate modules, so their CSS is emitted twice. Keeping one copy of each shared library, and listing the load paths in a fixed order, avoids duplicate output.

## 131: How do Sass and CSS Modules work together in a React app?

Sass compiles the `.module.scss` files into plain CSS, and the bundler renames the class names so they are unique to each component. The JavaScript then imports the class names as an object. Sass variables and mixins stay in the build, so the runtime sees only the hashed class names.

## 132: How do you read a Sass error message?

The message names the file, the line and the column where the problem started, and it often shows the call stack for mixins and functions. Start at the first line of the stack, because the root cause is usually there. Use `@debug` to print the values around that line to check your assumptions.

## 133: Why is compiled Sass output deterministic, and when is it not?

Given the same input and the same compiler version, the output is the same, and the order of rules follows the source order. Output can change when a dependency changes, when a load path resolves to a different file, or when the code uses `math.random`. Random values make builds hard to cache and to test.

## 134: How many decimal places does Sass write in numbers?

Dart Sass writes numbers with up to ten digits after the decimal point, and it rounds the rest. This rounding is why a calculation may look slightly different in the output from the value you expected. Use `math.round` when you need a fixed number of digits.

## 135: What are the pitfalls of using the global flag inside a mixin?

A mixin that sets a global variable changes state that other code may read, so the result depends on the order in which mixins run. It also makes the mixin hard to test, because the output depends on earlier calls. Return a value from a function instead, or pass the value as an argument.

## 136: How do cyclic module dependencies cause errors?

If module A uses module B and module B uses module A, the compiler cannot finish evaluating either one first. Sass reports an error that names the files in the cycle. Break the cycle by moving the shared pieces into a third module that both files load.

## 137: How do you design nested maps for fast and clear lookups?

Keep nested maps shallow, with at most two or three levels, and read them through a function that hides the path. Sass lookups are simple key searches, so the cost is small, but a deep path is hard to read and change. A function such as `token("color", "primary")` gives one place to change the lookup rule.

## 138: What do meta.module-variables and meta.module-functions do?

They return the variables or the functions that a loaded module makes available, as a map or a list of names. They are useful for tools that inspect a library, such as documentation generators. Application code rarely needs them.

## 139: How does Sass namespacing differ from CSS scope?

A Sass namespace exists only at compile time. It keeps names separate in the source, and the output CSS still uses plain class names that any stylesheet can match. CSS has its own scoping features, such as the `@scope` rule, which limit where selectors apply in the browser.

## 140: Does Sass output work in older browsers?

Sass output is plain CSS, so it works wherever the CSS features it uses work. Sass flattens nested selectors into normal selectors, so it does not need native nesting support. Features such as custom properties and some color functions still depend on the browser, so check your target list.

## 141: What should you watch for when moving from node-sass to the sass package?

Most code compiles the same way, but the output can change in small places, such as color rounding or edge cases in math. Replace the package and the imports, run the build, and compare the compiled CSS with a diff. Remove node-sass from the lock file and dependencies, and do not keep both packages in one project.

## 142: What changes are coming in future Dart Sass major versions?

The team has announced plans for Dart Sass 2.0.0, which removes the legacy JavaScript API, and for Dart Sass 3.0.0, which is the planned removal of `@import` and the global built-in functions. The exact dates depend on the release schedule. Check the Sass breaking changes page for the current status before you plan a migration.

## 143: How would you structure a Sass codebase for a design system used by several apps?

Put the tokens, mixins and base styles in a library package, with one entry file that forwards each public module. Each app loads the library with `@use` and sets its settings with `with`. Components live in the library too, so every app gets the same output and a change is made in one place.

## 144: How do you keep Sass compile times low in a large build?

Load each module once, avoid giant entry files that import everything, and reduce the amount of `@extend` and loop output. Use the faster compiler options that your build tool supports, and cache the results between runs when the tool allows it. Measure before and after, because the slowest part is often a few large files.

## 145: What is the difference between compile and compileAsync in the JavaScript API?

`compile` runs synchronously, so it blocks until the output is ready and works with synchronous custom functions and importers. `compileAsync` returns a promise and is needed when a custom importer or function returns a promise. Use the async form in a server or a build tool that already runs asynchronously.

## 146: How do you handle deprecation warnings from a library you do not control?

Use `quietDeps` to hide the warnings from the library, so your build output stays readable. Report the issue to the library maintainer and keep track of it in your project, so you know when to remove the workaround. Do not hide your own project's warnings.

## 147: How do you expose a configurable library in Sass?

Declare each setting as a variable with `!default` in a settings partial, and document its name and value. Consumers override the values with `@use ... with`, and the library uses them in its mixins and functions. Keep the number of settings small so the API is easy to learn.

## 148: What is the risk of using Sass math with values from a CMS or an API?

Values from outside a project can have units or formats that Sass does not expect, which causes compile errors or odd output. Validate the value in a function, check its unit with `math.unit`, and fall back to a safe default. Never trust a value that a user wrote as a stylesheet fragment.

## 149: When would you choose CSS custom properties over Sass for theming in 2026?

Choose custom properties when the theme must change in the browser, such as a dark mode toggle or a user setting, because the browser can update them without a rebuild. Keep Sass for values that the build can compute, such as scales and color mixes. Many production systems write the custom properties from Sass tokens.

## 150: How would you decide whether to adopt Sass for a new project?

Start with the team's needs: if the project needs variables for build-time values, shared modules, or a design token system, Sass helps. If the team only needs a few variables and nesting, native CSS with custom properties may be enough. Use the `sass` package, write new code with `@use` and `@forward`, and set up a linter and a fatal deprecation check from the start.
