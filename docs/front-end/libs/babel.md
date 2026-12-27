# Babel Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers: 50 easy, 50 moderate, and 50 advanced. The answers target Babel 8 (`@babel/core` 8.0.0, released in June 2026), and they note where Babel 7 behavior is different or removed. Code examples use JavaScript and JSON.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Babel?](#1-what-is-babel)
- [2: What problem does Babel solve?](#2-what-problem-does-babel-solve)
- [3: What is the difference between transpiling and bundling?](#3-what-is-the-difference-between-transpiling-and-bundling)
- [4: What is the difference between a Babel plugin and a preset?](#4-what-is-the-difference-between-a-babel-plugin-and-a-preset)
- [5: How do you install Babel for a project?](#5-how-do-you-install-babel-for-a-project)
- [6: How do you run Babel from the command line?](#6-how-do-you-run-babel-from-the-command-line)
- [7: What is the babel.config.json file used for?](#7-what-is-the-babelconfigjson-file-used-for)
- [8: What is the difference between babel.config.json and .babelrc?](#8-what-is-the-difference-between-babelconfigjson-and-babelrc)
- [9: Where else can Babel configuration live?](#9-where-else-can-babel-configuration-live)
- [10: What does @babel/preset-env do?](#10-what-does-babelpreset-env-do)
- [11: What is the targets option?](#11-what-is-the-targets-option)
- [12: What is a .browserslistrc file?](#12-what-is-a-browserslistrc-file)
- [13: In what order do plugins and presets run?](#13-in-what-order-do-plugins-and-presets-run)
- [14: Why do presets run in reverse order?](#14-why-do-presets-run-in-reverse-order)
- [15: What is the difference between transformSync and transformAsync?](#15-what-is-the-difference-between-transformsync-and-transformasync)
- [16: What does the code property of the transform result contain?](#16-what-does-the-code-property-of-the-transform-result-contain)
- [17: How do you generate source maps with Babel?](#17-how-do-you-generate-source-maps-with-babel)
- [18: What is the sourceType option?](#18-what-is-the-sourcetype-option)
- [19: Does Babel check TypeScript types?](#19-does-babel-check-typescript-types)
- [20: How do you compile TypeScript with Babel?](#20-how-do-you-compile-typescript-with-babel)
- [21: How do you compile JSX with Babel?](#21-how-do-you-compile-jsx-with-babel)
- [22: What is the JSX runtime setting, and what is the default in Babel 8?](#22-what-is-the-jsx-runtime-setting-and-what-is-the-default-in-babel-8)
- [23: What does the Babel syntax tree look like?](#23-what-does-the-babel-syntax-tree-look-like)
- [24: What is the difference between @babel/parser and @babel/core?](#24-what-is-the-difference-between-babelparser-and-babelcore)
- [25: What is @babel/traverse used for?](#25-what-is-babeltraverse-used-for)
- [26: What is @babel/types used for?](#26-what-is-babeltypes-used-for)
- [27: What is @babel/generator?](#27-what-is-babelgenerator)
- [28: What does the ignore option do?](#28-what-does-the-ignore-option-do)
- [29: What does the only option do?](#29-what-does-the-only-option-do)
- [30: What do the include and exclude options do?](#30-what-do-the-include-and-exclude-options-do)
- [31: What are overrides and env blocks?](#31-what-are-overrides-and-env-blocks)
- [32: What is envName, and how is it set?](#32-what-is-envname-and-how-is-it-set)
- [33: What does the minified option do?](#33-what-does-the-minified-option-do)
- [34: What does the comments option do?](#34-what-does-the-comments-option-do)
- [35: What is babel-loader?](#35-what-is-babel-loader)
- [36: Does Babel change syntax that the target already supports?](#36-does-babel-change-syntax-that-the-target-already-supports)
- [37: What is the difference between a syntax transform and a polyfill?](#37-what-is-the-difference-between-a-syntax-transform-and-a-polyfill)
- [38: What is babel-plugin-polyfill-corejs3?](#38-what-is-babel-plugin-polyfill-corejs3)
- [39: What is @babel/plugin-transform-runtime?](#39-what-is-babelplugin-transform-runtime)
- [40: What is @babel/node?](#40-what-is-babelnode)
- [41: What is @babel/register?](#41-what-is-babelregister)
- [42: What does Babel do with import and export?](#42-what-does-babel-do-with-import-and-export)
- [43: What is the modules option in preset-env?](#43-what-is-the-modules-option-in-preset-env)
- [44: How do you write a simple Babel plugin?](#44-how-do-you-write-a-simple-babel-plugin)
- [45: What is the visitor object?](#45-what-is-the-visitor-object)
- [46: What is path.node?](#46-what-is-pathnode)
- [47: How do you replace a node in a plugin?](#47-how-do-you-replace-a-node-in-a-plugin)
- [48: How do you test a Babel plugin?](#48-how-do-you-test-a-babel-plugin)
- [49: How is Babel different from tsc for TypeScript?](#49-how-is-babel-different-from-tsc-for-typescript)
- [50: How do plugins cache their config?](#50-how-do-plugins-cache-their-config)

### Moderate Questions (51-100)

- [51: How do you set up Babel in a Node.js project?](#51-how-do-you-set-up-babel-in-a-nodejs-project)
- [52: How do you run Jest tests on code that uses Babel?](#52-how-do-you-run-jest-tests-on-code-that-uses-babel)
- [53: How do you set up Babel for a React project?](#53-how-do-you-set-up-babel-for-a-react-project)
- [54: How does Vite use Babel?](#54-how-does-vite-use-babel)
- [55: How do you use Babel with webpack?](#55-how-do-you-use-babel-with-webpack)
- [56: How do you use Babel with Rollup?](#56-how-do-you-use-babel-with-rollup)
- [57: How do you use Babel with ESLint?](#57-how-do-you-use-babel-with-eslint)
- [58: How do you enable decorators in Babel?](#58-how-do-you-enable-decorators-in-babel)
- [59: Do you still need a plugin for class fields?](#59-do-you-still-need-a-plugin-for-class-fields)
- [60: What is the transform-runtime helpers option?](#60-what-is-the-transform-runtime-helpers-option)
- [61: Why would you use transform-runtime?](#61-why-would-you-use-transform-runtime)
- [62: How do you add polyfills with Babel 8?](#62-how-do-you-add-polyfills-with-babel-8)
- [63: What is the method option in the polyfill plugin?](#63-what-is-the-method-option-in-the-polyfill-plugin)
- [64: What does the assumptions option do?](#64-what-does-the-assumptions-option-do)
- [65: How do you target only Node.js?](#65-how-do-you-target-only-nodejs)
- [66: What are Browserslist queries?](#66-what-are-browserslist-queries)
- [67: How do you stop Babel from compiling node_modules?](#67-how-do-you-stop-babel-from-compiling-node_modules)
- [68: How do you get better React debugging info with Babel?](#68-how-do-you-get-better-react-debugging-info-with-babel)
- [69: How do you import JSON in Babel 8 projects?](#69-how-do-you-import-json-in-babel-8-projects)
- [70: Why did the plugin package names change?](#70-why-did-the-plugin-package-names-change)
- [71: How do you move from Babel 7 to Babel 8?](#71-how-do-you-move-from-babel-7-to-babel-8)
- [72: What Node.js version does Babel 8 need?](#72-what-nodejs-version-does-babel-8-need)
- [73: Why are Babel 8 packages ESM only?](#73-why-are-babel-8-packages-esm-only)
- [74: How do you use Babel in the browser with @babel/standalone?](#74-how-do-you-use-babel-in-the-browser-with-babelstandalone)
- [75: How does the default target change affect builds in Babel 8?](#75-how-does-the-default-target-change-affect-builds-in-babel-8)
- [76: What does onlyRemoveTypeImports do?](#76-what-does-onlyremovetypeimports-do)
- [77: How do you handle class fields that only declare a type?](#77-how-do-you-handle-class-fields-that-only-declare-a-type)
- [78: Why does a TypeScript class field behave differently in Babel 8?](#78-why-does-a-typescript-class-field-behave-differently-in-babel-8)
- [79: How do you pass options to a plugin in a preset?](#79-how-do-you-pass-options-to-a-plugin-in-a-preset)
- [80: How do you see the final config that Babel uses for a file?](#80-how-do-you-see-the-final-config-that-babel-uses-for-a-file)
- [81: What does parserOpts do?](#81-what-does-parseropts-do)
- [82: What does the module-resolver plugin do?](#82-what-does-the-module-resolver-plugin-do)
- [83: How do you use path aliases in a Babel build?](#83-how-do-you-use-path-aliases-in-a-babel-build)
- [84: What is the difference between transform-runtime and polyfill-corejs3?](#84-what-is-the-difference-between-transform-runtime-and-polyfill-corejs3)
- [85: How do you compile a whole folder with the Babel CLI?](#85-how-do-you-compile-a-whole-folder-with-the-babel-cli)
- [86: How do you watch files with the Babel CLI?](#86-how-do-you-watch-files-with-the-babel-cli)
- [87: What does modules auto do in Babel 8?](#87-what-does-modules-auto-do-in-babel-8)
- [88: How do you combine Babel with esbuild or SWC?](#88-how-do-you-combine-babel-with-esbuild-or-swc)
- [89: What are the trade-offs of Babel compared with SWC and esbuild?](#89-what-are-the-trade-offs-of-babel-compared-with-swc-and-esbuild)
- [90: How do you build a library that ships both ESM and CommonJS?](#90-how-do-you-build-a-library-that-ships-both-esm-and-commonjs)
- [91: Why do plugin and preset order matter when two plugins change the same node?](#91-why-do-plugin-and-preset-order-matter-when-two-plugins-change-the-same-node)
- [92: How do you run a Node.js script that uses Babel features?](#92-how-do-you-run-a-nodejs-script-that-uses-babel-features)
- [93: How do you handle source maps in Node.js with Babel?](#93-how-do-you-handle-source-maps-in-nodejs-with-babel)
- [94: What does BABEL_ENV do?](#94-what-does-babel_env-do)
- [95: Why does the Babel output differ between development and production?](#95-why-does-the-babel-output-differ-between-development-and-production)
- [96: How do you speed up Babel in a large codebase?](#96-how-do-you-speed-up-babel-in-a-large-codebase)
- [97: How do you cache Babel output in webpack?](#97-how-do-you-cache-babel-output-in-webpack)
- [98: What is babel-jest used for?](#98-what-is-babel-jest-used-for)
- [99: How do you use Babel with React Native?](#99-how-do-you-use-babel-with-react-native)
- [100: What is the purpose of the babel.config.js file when a project has several packages?](#100-what-is-the-purpose-of-the-babelconfigjs-file-when-a-project-has-several-packages)

### Advanced Questions (101-150)

- [101: What are the main stages of a Babel compile?](#101-what-are-the-main-stages-of-a-babel-compile)
- [102: How does traversal visit nodes?](#102-how-does-traversal-visit-nodes)
- [103: Why does Babel use paths instead of plain nodes?](#103-why-does-babel-use-paths-instead-of-plain-nodes)
- [104: How do you create a unique identifier in a plugin?](#104-how-do-you-create-a-unique-identifier-in-a-plugin)
- [105: What is the difference between replaceWith and replaceWithMultiple?](#105-what-is-the-difference-between-replacewith-and-replacewithmultiple)
- [106: What are path.skip, path.stop, and path.remove?](#106-what-are-pathskip-pathstop-and-pathremove)
- [107: How do bindings work in Babel?](#107-how-do-bindings-work-in-babel)
- [108: Why use @babel/types builders instead of object literals?](#108-why-use-babeltypes-builders-instead-of-object-literals)
- [109: What is the pre and post hook in a plugin?](#109-what-is-the-pre-and-post-hook-in-a-plugin)
- [110: How do you share state between visitor calls in one file?](#110-how-do-you-share-state-between-visitor-calls-in-one-file)
- [111: What are assumptions, and what goes wrong when they are false?](#111-what-are-assumptions-and-what-goes-wrong-when-they-are-false)
- [112: How does preset-env decide which transforms to run?](#112-how-does-preset-env-decide-which-transforms-to-run)
- [113: How do you measure where Babel spends its time?](#113-how-do-you-measure-where-babel-spends-its-time)
- [114: What makes a Babel plugin idempotent, and why does it matter?](#114-what-makes-a-babel-plugin-idempotent-and-why-does-it-matter)
- [115: Why can a visitor run more than once on the same node?](#115-why-can-a-visitor-run-more-than-once-on-the-same-node)
- [116: How do source maps stay accurate across several plugins?](#116-how-do-source-maps-stay-accurate-across-several-plugins)
- [117: Why can sourceType change the output?](#117-why-can-sourcetype-change-the-output)
- [118: What does the caller API tell a plugin?](#118-what-does-the-caller-api-tell-a-plugin)
- [119: What is the risk of a babel.config.js file from an untrusted source?](#119-what-is-the-risk-of-a-babelconfigjs-file-from-an-untrusted-source)
- [120: When is a JSON config safer than a JavaScript config?](#120-when-is-a-json-config-safer-than-a-javascript-config)
- [121: What does rootMode do?](#121-what-does-rootmode-do)
- [122: What does babelrcRoots do in a monorepo?](#122-what-does-babelrcroots-do-in-a-monorepo)
- [123: How do you configure Babel for a monorepo?](#123-how-do-you-configure-babel-for-a-monorepo)
- [124: Why are Babel transforms per file?](#124-why-are-babel-transforms-per-file)
- [125: How do helper functions get duplicated across files?](#125-how-do-helper-functions-get-duplicated-across-files)
- [126: What does the errorRecovery option do?](#126-what-does-the-errorrecovery-option-do)
- [127: How do you add an import statement from a plugin?](#127-how-do-you-add-an-import-statement-from-a-plugin)
- [128: How do you avoid name clashes when a plugin inserts code?](#128-how-do-you-avoid-name-clashes-when-a-plugin-inserts-code)
- [129: Why do plugin visitors merge, and what does that mean for ordering?](#129-why-do-plugin-visitors-merge-and-what-does-that-mean-for-ordering)
- [130: What does jsxImportSource do?](#130-what-does-jsximportsource-do)
- [131: How would you design a custom preset?](#131-how-would-you-design-a-custom-preset)
- [132: How do you make a Babel build reproducible?](#132-how-do-you-make-a-babel-build-reproducible)
- [133: What are the trade-offs of global polyfills versus pure polyfills?](#133-what-are-the-trade-offs-of-global-polyfills-versus-pure-polyfills)
- [134: How does Babel handle decorator metadata?](#134-how-does-babel-handle-decorator-metadata)
- [135: A library build leaks helpers into the user's bundle. What do you check?](#135-a-library-build-leaks-helpers-into-the-users-bundle-what-do-you-check)
- [136: The Babel step is slow in CI. What do you try first?](#136-the-babel-step-is-slow-in-ci-what-do-you-try-first)
- [137: A Babel 8 upgrade fails with a plugin error. What is the likely cause?](#137-a-babel-8-upgrade-fails-with-a-plugin-error-what-is-the-likely-cause)
- [138: After an upgrade, some browsers fail on code that used to work. Why?](#138-after-an-upgrade-some-browsers-fail-on-code-that-used-to-work-why)
- [139: The bundle is too big. What do you check in the Babel config?](#139-the-bundle-is-too-big-what-do-you-check-in-the-babel-config)
- [140: A source map points to the wrong line after the build. How do you debug it?](#140-a-source-map-points-to-the-wrong-line-after-the-build-how-do-you-debug-it)
- [141: How can you use Babel for a codemod?](#141-how-can-you-use-babel-for-a-codemod)
- [142: How does the Babel AST differ from ESTree?](#142-how-does-the-babel-ast-differ-from-estree)
- [143: How does Babel handle import.meta and dynamic import in output?](#143-how-does-babel-handle-importmeta-and-dynamic-import-in-output)
- [144: What is the difference between a Babel plugin and a codemod?](#144-what-is-the-difference-between-a-babel-plugin-and-a-codemod)
- [145: How do you test that a plugin keeps source maps working?](#145-how-do-you-test-that-a-plugin-keeps-source-maps-working)
- [146: What is the risk of a plugin that reads data from other files?](#146-what-is-the-risk-of-a-plugin-that-reads-data-from-other-files)
- [147: How do you use api.caller to change output for one bundler?](#147-how-do-you-use-apicaller-to-change-output-for-one-bundler)
- [148: How do you load a Babel config in an ESM project?](#148-how-do-you-load-a-babel-config-in-an-esm-project)
- [149: Why doesn't Babel do tree shaking?](#149-why-doesnt-babel-do-tree-shaking)
- [150: When would you choose Babel over SWC or esbuild for a new project?](#150-when-would-you-choose-babel-over-swc-or-esbuild-for-a-new-project)

---

# Easy Questions (1-50)

## 1: What is Babel?

Babel is a JavaScript compiler. It reads modern JavaScript (and JSX or TypeScript when a plugin is set up for them), turns it into a syntax tree, changes that tree with plugins, and then prints the result as plain JavaScript that older environments can run.

The current major version is Babel 8, which was released in June 2026. The answers in this file target Babel 8.

## 2: What problem does Babel solve?

Browsers and Node.js versions do not all support the same language features at the same time. Babel lets developers write new syntax, such as arrow functions, optional chaining, or class fields, and then produces code that runs in the environments they need to support.

## 3: What is the difference between transpiling and bundling?

Transpiling converts code from one form to another, for example from newer JavaScript to older JavaScript. Bundling combines many modules into one or a few output files so a browser can load them with fewer requests. Babel transpiles each file, and a bundler such as webpack, Rollup, or Vite decides how the files are combined.

## 4: What is the difference between a Babel plugin and a preset?

A plugin does one job, such as converting arrow functions or stripping TypeScript types. A preset is a group of plugins (and sometimes other presets) that are used together. For example, `@babel/preset-env` bundles many plugins that transform newer syntax for a set of target environments.

## 5: How do you install Babel for a project?

Install the core package and the command line tool as development dependencies, then add the presets you need.

```bash
npm install --save-dev @babel/core @babel/cli @babel/preset-env
```

## 6: How do you run Babel from the command line?

Use the `babel` command that comes with `@babel/cli`. The first argument is the input file, and `--out-file` (or `-o`) sets where the output goes.

```bash
npx babel src/index.js --out-file dist/index.js
```

## 7: What is the babel.config.json file used for?

It holds the project-wide Babel configuration, such as the presets and plugins to use. Babel looks for it in the project root, and it applies to the files that the project compiles. It is loaded from the root only, so it does not depend on where a file sits in the folder tree.

```json
{
  "presets": ["@babel/preset-env"]
}
```

## 8: What is the difference between babel.config.json and .babelrc?

Both files hold Babel settings, but they behave differently. A `babel.config.json` file is project-wide and is loaded from the project root. A `.babelrc` file is file-relative: it applies to the files in the package it belongs to and in the folders below it, and Babel only reads it inside that package. Most projects should use `babel.config.json` (or `babel.config.js`) because it is simpler to reason about.

## 9: Where else can Babel configuration live?

Babel accepts `babel.config.js`, `babel.config.cjs`, `babel.config.mjs`, and `babel.config.json`. It can also read a `.babelrc` file, a `.babelrc.json` file, or a `babel` key inside `package.json`. Having more than one of these in the same place makes it harder to know which one wins, so keep one.

## 10: What does @babel/preset-env do?

It is the preset that transforms modern JavaScript into syntax that matches a set of target environments. You decide the targets, and the preset includes only the transforms those targets need. It is the most common preset in Babel projects.

```json
{
  "presets": [["@babel/preset-env", { "targets": "defaults" }]]
}
```

## 11: What is the targets option?

The `targets` option lists the environments your output must run in. It accepts a Browserslist query string such as `"defaults"` or `"last 2 versions"`, or an object with minimum versions such as `{ "chrome": "100", "node": "20" }`. Babel uses the targets to decide which transforms are needed.

## 12: What is a .browserslistrc file?

It is a plain text file that lists browser targets, one query per line. Tools like Babel, Autoprefixer, and bundlers read it so every tool uses the same target list.

```text
last 2 Chrome versions
not dead
```

## 13: In what order do plugins and presets run?

Plugins run before presets. Plugins within one list run in the order they are written, from first to last. Presets run in the reverse order, from last to first. All plugin visitors are merged and run during a single traversal of the syntax tree, so the order matters most when two plugins change the same node.

## 14: Why do presets run in reverse order?

Babel documents this order, and it is easy to get wrong when you add a second preset. The usual pattern is to put `@babel/preset-env` last in the list, because it then runs first and the other presets (such as the TypeScript or React presets) do their work on the syntax before it is converted. When the output is not what you expect, check the resolved order with `loadPartialConfigSync` instead of guessing.

## 15: What is the difference between transformSync and transformAsync?

Both functions come from `@babel/core` and compile a string of code with the same options. `transformSync` runs synchronously and returns the result right away. `transformAsync` returns a promise, and it is the better choice when your code runs plugins or config loaders that are asynchronous.

```js
const babel = require("@babel/core");

const result = babel.transformSync("const add = (a, b) => a + b;", {
  presets: ["@babel/preset-env"],
});

console.log(result.code);
```

## 16: What does the code property of the transform result contain?

It is the output string, which is the compiled JavaScript. The result object also has a `map` property when source maps are enabled, and an `ast` property when you ask for it with the `ast` option.

## 17: How do you generate source maps with Babel?

Set the `sourceMaps` option. It accepts `true` to write a separate map, `"inline"` to embed the map in the output, or `"both"` to do both. Source maps let browser dev tools and error stacks point back to the original source lines.

```js
const result = babel.transformSync(code, {
  filename: "src/index.js",
  sourceMaps: true,
  presets: ["@babel/preset-env"],
});
```

## 18: What is the sourceType option?

It tells the parser how to read the file. The values are `"script"`, `"module"`, `"commonjs"`, and `"unambiguous"`. Use `"module"` for files that use `import` and `export`, and `"unambiguous"` when a file might be either form and Babel should guess from its contents.

## 19: Does Babel check TypeScript types?

No. Babel removes type annotations and does not check that the types are correct. Run the TypeScript compiler with `tsc --noEmit` (or an editor type checker) to find type errors, and use Babel only to strip the types when you build.

## 20: How do you compile TypeScript with Babel?

Install `@babel/preset-typescript` and add it to the presets. Babel removes the type syntax and leaves regular JavaScript.

```json
{
  "presets": ["@babel/preset-env", "@babel/preset-typescript"]
}
```

## 21: How do you compile JSX with Babel?

Install `@babel/preset-react` and add it to the presets. The preset turns JSX elements into function calls that create elements.

```json
{
  "presets": ["@babel/preset-env", "@babel/preset-react"]
}
```

## 22: What is the JSX runtime setting, and what is the default in Babel 8?

The `runtime` option of the React preset chooses how JSX is compiled. The `"automatic"` runtime imports the helpers from `react/jsx-runtime` for you, so files no longer need `import React from "react"` just for JSX. In Babel 8 the default is `"automatic"`. Set `runtime: "classic"` if you need the older behavior that calls `React.createElement`.

## 23: What does the Babel syntax tree look like?

Babel parses the source into an abstract syntax tree (AST). Each node has a `type` (such as `Identifier` or `CallExpression`) and properties that describe its parts. Plugins read and change this tree, and then the generator prints it back to code.

## 24: What is the difference between @babel/parser and @babel/core?

`@babel/parser` only turns source text into an AST. `@babel/core` is the main entry point. It loads your config, runs the plugins and presets, calls the parser and the generator, and returns the final code. Most projects only use `@babel/core`, and the parser is used under the hood.

## 25: What is @babel/traverse used for?

It walks the syntax tree and calls the visitor functions that plugins register for each node type. It also keeps track of scopes and bindings, so a plugin can ask questions like where a variable was declared. Plugins rarely import it directly, because the visitor functions they receive already give them the needed paths.

## 26: What is @babel/types used for?

It has helper functions to check node types, such as `t.isIdentifier(node)`, and builder functions to create new nodes, such as `t.identifier("name")`. Plugins use it to build and check syntax tree nodes, and it is safer than writing node objects by hand.

## 27: What is @babel/generator?

It takes a syntax tree and prints it back as JavaScript code. Babel uses it at the end of each compile. It accepts options such as `compact`, `retainLines`, and `comments` through the `generatorOpts` option.

## 28: What does the ignore option do?

The `ignore` option takes a list of file patterns. Babel skips any file that matches, and it does not compile it at all. Use it to leave generated files or large vendor files untouched.

```json
{
  "ignore": ["./dist/**", "./src/generated/**"]
}
```

## 29: What does the only option do?

The `only` option is the opposite of `ignore`. When it is set, Babel compiles only the files that match one of its patterns, and it skips every other file.

## 30: What do the include and exclude options do?

These options control which files an entry in `overrides` applies to. `include` (or `test`) lists the patterns that must match, and `exclude` lists patterns that cancel the match. They do not stop Babel from processing a file. Use `ignore` or `only` for that.

## 31: What are overrides and env blocks?

The `overrides` option holds extra configuration that applies only to certain files. The `env` option holds configuration that applies only when the current environment name matches a key. Both let you keep one config file that behaves differently for tests, production builds, or specific folders.

```json
{
  "env": {
    "test": {
      "plugins": ["some-test-only-plugin"]
    }
  }
}
```

## 32: What is envName, and how is it set?

`envName` is the name of the active environment, and Babel uses it to pick the `env` block. If you do not set it, Babel uses the `BABEL_ENV` environment variable, then `NODE_ENV`, and then falls back to `"development"`.

```bash
BABEL_ENV=production npx babel src --out-dir dist
```

## 33: What does the minified option do?

It turns on compact output and other size reductions in the generator. It removes whitespace and some optional syntax. Babel does not rename variables or run a full minifier, so use a tool like Terser when you need real minification.

## 34: What does the comments option do?

It controls whether comments are kept in the output. It defaults to keeping them. Set it to `false` to remove comments, which can reduce the size of build output.

## 35: What is babel-loader?

It is the webpack loader that runs Babel on each file webpack processes. You install `babel-loader` next to `@babel/core` and add a rule that matches the file types you want to compile.

```js
module.exports = {
  module: {
    rules: [
      {
        test: /\.m?js$/,
        exclude: /node_modules/,
        use: "babel-loader",
      },
    ],
  },
};
```

## 36: Does Babel change syntax that the target already supports?

No. If the targets already support a feature, such as optional chaining, the matching plugin in `@babel/preset-env` is skipped and the code keeps the original syntax. This is why the target list has a large effect on the output size.

## 37: What is the difference between a syntax transform and a polyfill?

A syntax transform rewrites new syntax into older syntax, for example an arrow function into a regular function. A polyfill adds missing built-in objects or methods, such as `Promise` or `Array.prototype.at`, at runtime. Babel's syntax transforms do not add built-ins by themselves, so you need a polyfill approach too.

## 38: What is babel-plugin-polyfill-corejs3?

It is the plugin that adds core-js polyfills for built-in APIs. It replaces the older `useBuiltIns` and `corejs` options of `@babel/preset-env`, which were removed in Babel 8. Set its `version` option to the core-js version you use, and choose a `method` such as `usage-global`.

## 39: What is @babel/plugin-transform-runtime?

It replaces inline helper code, such as `_classCallCheck` or `_extends`, with imports from `@babel/runtime`. This avoids repeating the same helper in every file. It is useful in libraries and in large applications that include many files.

## 40: What is @babel/node?

It is a command that runs a Node.js file through Babel, so you can run files that use new syntax without a separate build step. It is useful in development and scripts. Use a real build for production.

```bash
npx babel-node src/server.js
```

## 41: What is @babel/register?

It hooks into Node.js's module loading and compiles each required file with Babel on the fly. It is convenient for tests and scripts, but for production apps a build step is usually better because it avoids compiling on every start.

## 42: What does Babel do with import and export?

With the default presets, Babel can turn ES modules into another module format, such as CommonJS. The `modules` option of `@babel/preset-env` controls this. In Babel 8, `modules: "auto"` assumes that the target supports ES modules, so the output keeps `import` and `export` unless you set the option to `"commonjs"`.

## 43: What is the modules option in preset-env?

It sets the module format of the output. The usual values are `"auto"`, `"commonjs"`, `"amd"`, `"umd"`, `"systemjs"`, and `false`. Use `false` when a bundler such as webpack or Rollup handles modules, because the bundler needs to see the original `import` statements.

## 44: How do you write a simple Babel plugin?

A plugin is a function that returns an object with a `visitor`. Each key in the visitor is a node type, and its value is a function that runs for each node of that type.

```js
module.exports = function renameFoo({ types: t }) {
  return {
    visitor: {
      Identifier(path) {
        if (path.node.name === "foo") {
          path.node.name = "bar";
        }
      },
    },
  };
};
```

## 45: What is the visitor object?

It is the map of node types to functions in a plugin. Babel calls the function for a node type each time it finds that type during the traversal. You can also use the `enter` and `exit` keys inside a node type to run code before and after its children.

## 46: What is path.node?

A path is a wrapper around a syntax tree node. It stores the node, its parent, and its position in the tree. `path.node` gives the raw node, and the path itself has methods to change the tree safely, such as `path.replaceWith`.

## 47: How do you replace a node in a plugin?

Call `path.replaceWith` with a new node. Build the new node with `@babel/types` so its shape is correct.

```js
module.exports = function ({ types: t }) {
  return {
    visitor: {
      Identifier(path) {
        if (path.node.name === "oldName") {
          path.replaceWith(t.identifier("newName"));
        }
      },
    },
  };
};
```

## 48: How do you test a Babel plugin?

Call `transformSync` with the plugin in the `plugins` array and an input string. Then compare the output with the output you expect. This is a fast way to test a plugin without a full build.

```js
const babel = require("@babel/core");
const renameFoo = require("./rename-foo");

const { code } = babel.transformSync("foo();", {
  plugins: [renameFoo],
  babelrc: false,
  configFile: false,
});

console.log(code); // bar();
```

## 49: How is Babel different from tsc for TypeScript?

The TypeScript compiler, `tsc`, parses and checks types, and it can emit JavaScript. Babel only removes the type syntax, and it does not check types. Babel is faster for large builds and fits into existing Babel pipelines, while `tsc` is the source of truth for type errors.

## 50: How do plugins cache their config?

A plugin factory function receives an `api` object with a `cache` helper. The plugin calls `api.cache.forever()` when its result never changes, or `api.cache.using(fn)` to tie the cached result to a value such as an environment variable. This tells Babel when it can reuse the plugin instead of building it again, which keeps repeated builds fast.

# Moderate Questions (51-100)

## 51: How do you set up Babel in a Node.js project?

Install `@babel/core`, `@babel/cli`, and the presets you need. Create a `babel.config.json` in the project root that lists those presets, and then add a build script that compiles your source folder into an output folder.

```json
{
  "scripts": {
    "build": "babel src --out-dir dist"
  }
}
```

## 52: How do you run Jest tests on code that uses Babel?

Jest uses `babel-jest` by default when it finds a Babel config, so the same `babel.config.json` is used for tests and for the build. Install `babel-jest` and `@babel/core` if they are missing. Make sure your preset-env targets include Node, because Jest runs your code in Node.

```json
{
  "presets": [["@babel/preset-env", { "targets": { "node": "current" } }]]
}
```

## 53: How do you set up Babel for a React project?

Add `@babel/preset-react` to the presets. In Babel 8 the automatic JSX runtime is the default, so you do not need to import React in every file just to write JSX.

## 54: How does Vite use Babel?

Vite compiles TypeScript and JSX with esbuild by default, so it does not run Babel for those files. If you need Babel transforms, such as a React Compiler step or a custom plugin, add a plugin such as `@vitejs/plugin-react` and configure its Babel options. Keep Babel work to the places that need it, because it is slower than esbuild.

## 55: How do you use Babel with webpack?

Install `babel-loader` and `@babel/core`, then add a rule in `module.rules` that matches your script files and uses `babel-loader`. Exclude `node_modules` in the rule unless you have packages that must be compiled. Babel reads the config file from the project root, so the rule does not need the presets.

## 56: How do you use Babel with Rollup?

Install `@rollup/plugin-babel` and add it to the `plugins` array of your Rollup config. Set `babelHelpers` to match how you use helpers, usually `"bundled"` for applications and `"runtime"` for libraries that depend on `@babel/runtime`.

## 57: How do you use Babel with ESLint?

Install `@babel/eslint-parser` and set it as the parser in your ESLint config. It lets ESLint read syntax that is not yet in the standard parser, such as some proposal features. The ESLint configuration needs ESLint 9 or later for the Babel 8 packages.

## 58: How do you enable decorators in Babel?

Install `@babel/plugin-proposal-decorators`, or use the current `@babel/plugin-transform-decorators` package, and set the `version` option. Babel 8 accepts `"legacy"` or `"2023-11"` for this option. The `"2023-11"` version matches the current TC39 proposal and does not need the old `decoratorsBeforeExport` option.

```json
{
  "plugins": [["@babel/plugin-transform-decorators", { "version": "2023-11" }]]
}
```

## 59: Do you still need a plugin for class fields?

Usually not. Current versions of `@babel/preset-env` include the class fields transform, and it runs only when the targets need it. Modern browsers and Node.js versions support class fields natively, so the output keeps them as they are.

## 60: What is the transform-runtime helpers option?

In Babel 7, the `helpers` option of `@babel/plugin-transform-runtime` was a boolean that controlled whether helper functions were imported from `@babel/runtime`. Babel 8 removed that option from the plugin, along with `corejs`, `useESModules`, and `runtime`. If you upgrade, remove those keys from your config, because Babel 8 no longer uses them.

## 61: Why would you use transform-runtime?

Without it, Babel adds the same helper code to every file that needs it, such as `_classCallCheck`. With it, each file imports the helper from `@babel/runtime`, so the bundle stays smaller. Libraries often use it, and applications can use it too.

## 62: How do you add polyfills with Babel 8?

The `useBuiltIns` and `corejs` options of `@babel/preset-env` were removed in Babel 8. Add `babel-plugin-polyfill-corejs3` as a plugin and set its `method` and `version` options. The `method` value `"usage-global"` adds polyfills that are used in your code, and `"entry-global"` adds them from an entry import.

```json
{
  "presets": ["@babel/preset-env"],
  "plugins": [
    [
      "babel-plugin-polyfill-corejs3",
      {
        "method": "usage-global",
        "version": "3.40"
      }
    ]
  ]
}
```

## 63: What is the method option in the polyfill plugin?

It chooses how polyfills are added. `"usage-global"` looks at the code and adds the polyfills it needs to the global scope. `"usage-pure"` adds polyfills without changing global objects, which is safer for libraries. `"entry-global"` replaces an import of `core-js` in your entry file with the polyfills your targets need.

## 64: What does the assumptions option do?

The `assumptions` option tells Babel that certain code patterns are safe to treat in a simpler way. This makes the output smaller and faster, but it is only correct if the assumption is true for your code. The option replaces the `loose` and `spec` options that were removed in Babel 8.

```json
{
  "assumptions": {
    "setPublicClassFields": true
  }
}
```

## 65: How do you target only Node.js?

Set the `targets` option to an object with the `node` key. Use `"current"` to compile for the Node.js version that runs the build.

```json
{
  "presets": [["@babel/preset-env", { "targets": { "node": "current" } }]]
}
```

## 66: What are Browserslist queries?

They are short strings that describe a set of browsers, for example `"defaults"`, `"last 2 versions"`, `"> 0.5%"`, and `"not dead"`. Babel, Autoprefixer, and bundlers all read them. You can put them in `.browserslistrc` or in the `targets` option as a string.

## 67: How do you stop Babel from compiling node_modules?

Add the folder to the `ignore` option, or to the `exclude` option of a bundler rule. Compiling dependencies is slow and often unnecessary, but some packages do ship untranspiled syntax, and in that case you can include only those packages.

## 68: How do you get better React debugging info with Babel?

Use `@babel/plugin-transform-react-jsx-development`. It adds source information to JSX elements, which helps React show file names and line numbers in development. The Babel 8 migration guide says to set `sourceSelf: true` with this plugin, and to remove the older `-source` and `-self` plugins when you use React 19.2 or later.

## 69: How do you import JSON in Babel 8 projects?

Use the import attributes syntax, `import data from "./data.json" with { type: "json" };`. Babel 8 expects this form, and the old `@babel/plugin-syntax-import-assertions` package is no longer needed.

## 70: Why did the plugin package names change?

Babel moved many packages from `@babel/plugin-proposal-*` to `@babel/plugin-transform-*`. For example, `@babel/plugin-proposal-optional-chaining` became `@babel/plugin-transform-optional-chaining`. The rename started in Babel 7.22, so you can update your config before you move to Babel 8.

## 71: How do you move from Babel 7 to Babel 8?

Start by reading the Babel 8 migration guide. Update to the latest Babel 7 release first, which already includes many Babel 8 behaviors behind options. Then move to Babel 8, update the `targets` and preset options that changed, replace removed packages, and run your tests. Check each plugin for a Babel 8 release, because Babel 7 plugins may not work with `@babel/core` 8.

## 72: What Node.js version does Babel 8 need?

Babel 8 packages need `^22.18.0` or `>=24.11.0`. This is the version that runs Babel itself. The output can still target older Node.js versions through the `targets` option.

## 73: Why are Babel 8 packages ESM only?

Babel 8 packages ship as ES modules, and they do not provide CommonJS builds. In a CommonJS file you need to load them with `import()` (dynamic import) instead of `require()`. If your project is CommonJS, consider moving the build script to an `.mjs` file or to a config file that uses ESM syntax.

## 74: How do you use Babel in the browser with @babel/standalone?

Add the `@babel/standalone` script to the page and mark your script with `type="text/babel"`. Use the `data-presets` attribute to choose presets, for example `data-presets="react"`. This is useful for demos and learning, but production apps should compile ahead of time.

```html
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
<script type="text/babel" data-presets="react">
  const App = () => <h1>Hello</h1>;
</script>
```

## 75: How does the default target change affect builds in Babel 8?

If you do not set `targets` and you have no `.browserslistrc` file, Babel 8 uses the Browserslist `defaults` query. Before, the default was all browsers. Your output will be smaller, but older browsers that are not in `defaults` may fail. Set the targets explicitly so the build does not change when the default changes.

## 76: What does onlyRemoveTypeImports do?

It is an option of `@babel/preset-typescript`. When it is `true`, Babel removes only the imports that are used as types, and it keeps the others. This matters when a module has side effects that you need at run time. In Babel 8 this option defaults to `true`.

## 77: How do you handle class fields that only declare a type?

Use the `declare` keyword on the field. The field is then removed from the output and does not create an instance property. Without `declare`, a field without an initializer is kept in the output with the value `undefined`, and this can override a property set in a base class.

```ts
class User {
  declare id: string;
  name: string = "";
}
```

## 78: Why does a TypeScript class field behave differently in Babel 8?

In Babel 8, uninitialized class fields are kept in the output, and they are set to `undefined` at run time. The `allowDeclareFields` option is now on by default. So if a field only describes a type, mark it with `declare` so it is removed and does not replace a value set by a parent class.

## 79: How do you pass options to a plugin in a preset?

Use the array form for the plugin entry. The first item is the plugin name, and the second is an object of options. Presets can accept options too, and the same form works there.

```json
{
  "plugins": [["module-resolver", { "root": ["./src"] }]]
}
```

## 80: How do you see the final config that Babel uses for a file?

Call `babel.loadPartialConfigSync` with the filename. It returns the merged options, the presets, and the plugins after `env`, `overrides`, and the config file lookup. This is the quickest way to see why a plugin is or is not running.

```js
const babel = require("@babel/core");

const partial = babel.loadPartialConfigSync({ filename: "src/app.js" });
console.log(partial.options.presets, partial.options.plugins);
```

## 81: What does parserOpts do?

It passes options to `@babel/parser`, such as the `plugins` array that turns on parsing for syntax that is not enabled by default. Use it when a file uses syntax that Babel cannot read yet, but keep this list short, because each parser plugin makes parsing slower.

## 82: What does the module-resolver plugin do?

It is a community plugin that rewrites import paths. It is often used to create path aliases, such as turning `@/components/Button` into a relative path. It is not part of Babel itself, so check that it supports the Babel version you use.

## 83: How do you use path aliases in a Babel build?

Add a path alias plugin, such as the community `babel-plugin-module-resolver`, and configure the aliases in its options. The build then rewrites the imports. Keep the same aliases in your editor and test runner config, because each tool resolves paths on its own.

## 84: What is the difference between transform-runtime and polyfill-corejs3?

`transform-runtime` moves helper functions, such as `_extends`, into imports from `@babel/runtime`. `babel-plugin-polyfill-corejs3` adds polyfills for built-in objects and methods, such as `Promise` or `Array.prototype.flat`. They solve different problems, and a project often uses both.

## 85: How do you compile a whole folder with the Babel CLI?

Use `--out-dir` to set the output folder. Add `--copy-files` to copy files that Babel does not compile, such as images or JSON files, into the output folder.

```bash
npx babel src --out-dir dist --copy-files
```

## 86: How do you watch files with the Babel CLI?

Add `--watch` to the command. Babel compiles the files once and then compiles each changed file again as it changes.

```bash
npx babel src --out-dir dist --watch
```

## 87: What does modules auto do in Babel 8?

It means the preset assumes the target supports ES modules, so the output keeps `import` and `export` statements. It is the right choice for bundlers and for modern Node.js builds. Use `modules: "commonjs"` when the output must be CommonJS.

## 88: How do you combine Babel with esbuild or SWC?

A common setup uses esbuild or SWC to bundle and to transform TypeScript and JSX quickly, and uses Babel only for the few plugins that those tools do not support. This keeps the build fast. Check the order of the steps, because two tools that change the same syntax can conflict.

## 89: What are the trade-offs of Babel compared with SWC and esbuild?

Babel has the largest plugin ecosystem and gives full control over the syntax tree in JavaScript. SWC and esbuild are much faster because they are written in Rust and Go, but their plugin systems are smaller. Choose Babel when you need a custom plugin or a library that only Babel supports, and choose a faster tool when build speed matters most.

## 90: How do you build a library that ships both ESM and CommonJS?

Babel 8 packages are ESM only, but your own library can still produce both formats. Run `@babel/cli` twice with different `modules` settings, or use a bundler such as Rollup that outputs both formats. Set the `exports` field in `package.json` so each consumer gets the right file.

## 91: Why do plugin and preset order matter when two plugins change the same node?

Babel merges all visitors and runs them in one traversal. If one plugin replaces a node and another plugin expects the original, the second plugin may see the new node or miss it. Put the plugin that must see the original code first in the list, and test the output after you add a new plugin.

## 92: How do you run a Node.js script that uses Babel features?

Use `@babel/node` (`babel-node`) for quick scripts, or compile the script with the CLI and run the output with `node`. For tests, use the test runner's Babel integration. Use `@babel/node` only in development, because it compiles on each run.

## 93: How do you handle source maps in Node.js with Babel?

Set `sourceMaps: "inline"` or write a separate `.map` file during the build. Then run Node.js with the `--enable-source-maps` flag so stack traces point to the original source. This makes errors easier to read in the original file.

```bash
node --enable-source-maps dist/index.js
```

## 94: What does BABEL_ENV do?

It sets the environment name that Babel uses to choose `env` blocks. If it is not set, Babel reads `NODE_ENV`, and then uses `"development"`. Setting it in your build scripts makes the output of production and test builds different in a predictable way.

## 95: Why does the Babel output differ between development and production?

Configuration in `env` blocks often changes between the two. For example, a development build might add React debugging plugins, while a production build removes them. Make sure the `BABEL_ENV` or `NODE_ENV` value is set in each build command, because Babel uses `"development"` when neither is set.

## 96: How do you speed up Babel in a large codebase?

Limit the files Babel reads with `include` or `only`, skip `node_modules`, and keep the targets as narrow as your users allow. Turn on caching in the bundler, for example the `cacheDirectory` option of `babel-loader`. Also check that Babel is not running twice on the same file.

## 97: How do you cache Babel output in webpack?

Set the `cacheDirectory` option of `babel-loader` to `true` or to a folder path. Babel then saves the results for unchanged files and reuses them on the next build. This is one of the simplest ways to cut rebuild time.

```js
{
  loader: "babel-loader",
  options: { cacheDirectory: true },
}
```

## 98: What is babel-jest used for?

It is the Jest transformer that runs Babel on test files and on the modules they import. Jest sets it up by default when it finds a Babel config. Use it when your tests need the same syntax support as your build, such as JSX or TypeScript.

## 99: How do you use Babel with React Native?

React Native uses Metro, its own bundler, and Metro applies a preset of Babel transforms that is made for React Native. Keep your custom Babel config compatible with that preset, and avoid adding presets that conflict with it. Check the React Native docs for the preset name for your version.

## 100: What is the purpose of the babel.config.js file when a project has several packages?

In a monorepo, a root `babel.config.js` (or JSON file) holds the shared settings for all packages. Each package can add its own `.babelrc` file when it needs different settings. Set `babelrcRoots` in the root config to allow those package files to load, and keep the shared settings in one place to avoid drift.

# Advanced Questions (101-150)

## 101: What are the main stages of a Babel compile?

Babel parses the source text into an AST, runs the plugin visitors over the AST in one or more traversals, and then generates the output code from the final AST. Source maps are built during generation. Each stage can be called on its own, for example with `parseSync` or `transformFromAstSync`.

## 102: How does traversal visit nodes?

Babel walks the tree depth first. For each node it calls the `enter` function of matching visitors, then walks the children, and then calls the `exit` function. A visitor can be a function for `enter` only, or an object with `enter` and `exit` keys.

## 103: Why does Babel use paths instead of plain nodes?

A node has no knowledge of its parent or its position. A path wraps the node and gives its parent, its container, its key, and its scope. Those links let a plugin move, replace, or remove nodes safely, which is hard to do with plain node objects.

## 104: How do you create a unique identifier in a plugin?

Use `path.scope.generateUidIdentifier("name")`. It returns an identifier that does not clash with any name already in the scope, and it also records the name so later calls do not reuse it. Use it for temporary variables that a plugin introduces.

## 105: What is the difference between replaceWith and replaceWithMultiple?

`replaceWith` swaps one node for one new node. `replaceWithMultiple` swaps one node for an array of nodes, which is useful when a single statement becomes several statements. Babel then requeues the new nodes so other visitors can process them.

## 106: What are path.skip, path.stop, and path.remove?

`path.skip()` stops the traversal from visiting the children of the current node. `path.stop()` ends the whole traversal. `path.remove()` deletes the node from the tree. Use `skip` when you handled the children yourself, and use `stop` only when no further work is needed.

## 107: How do bindings work in Babel?

The scope records every variable declared in it, along with its references and whether it is a constant. `path.scope.getBinding("name")` returns that information, and `binding.constant` tells you whether the value is ever reassigned. Plugins use bindings to decide if it is safe to inline or rename a variable.

## 108: Why use @babel/types builders instead of object literals?

The builders, such as `t.callExpression`, check that the arguments have the right shape and fill in the required fields. Hand-written objects can miss a field that the generator or other plugins need, and the error then shows up far away from the cause. The builders also make the code easier to read.

## 109: What is the pre and post hook in a plugin?

A plugin object can have a `pre(file)` function that runs before the traversal and a `post(file)` function that runs after it. The `file` argument gives access to the options and the metadata for the file. Use `pre` to set up state and `post` to clean up or to add data to the result.

## 110: How do you share state between visitor calls in one file?

Use the `state` argument that Babel passes to each visitor function. Plugins can store values on `this` inside the plugin, and the `state` object is created per file. Avoid module-level variables for per-file data, because they can leak between files when Babel runs in parallel.

## 111: What are assumptions, and what goes wrong when they are false?

Assumptions let Babel emit code that is smaller or faster but only valid for patterns the code follows. For example, a loose class property assumption may assign fields with `=` instead of `Object.defineProperty`, which breaks code that relies on setters. If the assumption is false for your code, the output changes behavior in ways that are hard to see. Enable only the assumptions you have checked.

## 112: How does preset-env decide which transforms to run?

It reads the target environments and compares them with a compatibility table. For each transform, it checks the version where the target first supports the feature, and it includes the transform only when the target is older. The table is based on the compat data that Babel keeps up to date.

## 113: How do you measure where Babel spends its time?

Run the build with `--cpu-prof` in Node.js and open the profile in a tool such as Chrome DevTools. Also check the number of files Babel processes and whether the cache is working. A large share of time in `node_modules` usually means the `ignore` or `include` rules need work.

## 114: What makes a Babel plugin idempotent, and why does it matter?

An idempotent plugin gives the same result when it runs twice on the same code. Babel can visit a node more than once, for example after a `requeue`, and a plugin that adds a wrapper each time creates duplicate code. Check whether the node already has the transform before you change it.

## 115: Why can a visitor run more than once on the same node?

Babel requeues nodes that a plugin replaces or moves so that other plugins can process them. A plugin that rewrites a node that another plugin already handled can cause a second run. Use `path.requeue()` or a marker on the node to control when it runs again.

## 116: How do source maps stay accurate across several plugins?

Each plugin that replaces nodes should keep the original location data, so the generator can map the output back to the source. Build new nodes from the old node's location with `t.inherits` or by copying `loc`. Plugins that drop location data make the source map point to the wrong line.

## 117: Why can sourceType change the output?

With `sourceType: "module"`, Babel uses strict mode and reads `import` and `export` as module syntax. With `"script"`, those keywords are errors, and some code that is valid only in sloppy mode can parse differently. `"unambiguous"` decides from the contents, which can be wrong for a file that has no import or export but is still an ES module.

## 118: What does the caller API tell a plugin?

`api.caller` gives the tool that started Babel and what it supports. Bundlers pass their name and whether they support static ES modules. A plugin can use this to change its output, for example by skipping a module transform when the bundler already handles modules.

## 119: What is the risk of a babel.config.js file from an untrusted source?

The JavaScript config file runs as code when Babel loads it, so a malicious file can run any code in your build. Treat config files like any other code. Use a JSON config for shared or generated settings when you can, and review changes to config files in pull requests.

## 120: When is a JSON config safer than a JavaScript config?

A JSON config holds only data, so Babel does not run any code when it loads it. Use JSON for simple settings. Use a JavaScript config when you need conditions based on the environment, or when a value must be computed.

## 121: What does rootMode do?

It controls how Babel finds the project root. `"root"` uses the root you pass in, which is the default. `"upward"` searches up the folder tree from the root until it finds a `babel.config.*` file, and it fails if it does not. `"upward-optional"` does the same search but does not fail when nothing is found.

## 122: What does babelrcRoots do in a monorepo?

It lists the packages in which Babel may load their `.babelrc` files. Babel only reads a `.babelrc` file from the package root, and only when that package is listed in `babelrcRoots`. This prevents a stray `.babelrc` file in one package from changing the build for the whole repository.

## 123: How do you configure Babel for a monorepo?

Put shared presets and plugins in a root `babel.config.json` and set `rootMode: "upward"` in tools that run from the package folders. Add `.babelrc` files only for packages that need different settings, and list them in `babelrcRoots`. Test the build from each package folder, because the root may differ between the way each tool starts Babel.

## 124: Why are Babel transforms per file?

Babel only sees one file at a time, so it cannot know how another file uses a value. This keeps builds fast and easy to cache. Cross-file work, such as tree shaking or removing unused exports, is the job of the bundler.

## 125: How do helper functions get duplicated across files?

Without `transform-runtime`, Babel inserts a helper such as `_defineProperty` at the top of each file that uses it. Each file then has its own copy, which increases the bundle size. `transform-runtime` replaces the inline copies with imports from `@babel/runtime`, so the bundler keeps one copy.

## 126: What does the errorRecovery option do?

It is a `@babel/parser` option that lets the parser keep going after some syntax errors and return a partial AST with the errors attached. Tools such as linters use it to report many errors in one pass. A build should normally fail on any error, so leave it off for compiles.

## 127: How do you add an import statement from a plugin?

Use `@babel/helper-module-imports`, which provides `addDefault` and `addNamed`. They add the import at the top of the file, reuse an existing import when there is one, and return an identifier you can use in the code. Adding the import by hand can create duplicate imports.

```js
const { addNamed } = require("@babel/helper-module-imports");

module.exports = function ({ types: t }) {
  return {
    visitor: {
      Program(path) {
        const helper = addNamed(path, "track", "analytics-lib");
        path.traverse({
          CallExpression(callPath) {
            if (callPath.node.callee.name === "logEvent") {
              callPath.node.callee = t.cloneNode(helper);
            }
          },
        });
      },
    },
  };
};
```

## 128: How do you avoid name clashes when a plugin inserts code?

Generate new names with `path.scope.generateUidIdentifier` and do not hard-code names such as `_helper`. Also check the scope before you add a declaration. A clash can silently change which variable a reference points to, and the bug is hard to find.

## 129: Why do plugin visitors merge, and what does that mean for ordering?

Babel merges the visitors of all plugins into one object and runs the traversal once. For a node type, the visitors run in plugin order. A later plugin sees the changes made by an earlier plugin, so the order of the list is part of the program's logic.

## 130: What does jsxImportSource do?

It sets the package that the automatic JSX runtime imports its helpers from. The default is `react`, which means Babel imports from `react/jsx-runtime`. Set it to another package, such as Preact or Emotion, when that package provides its own JSX runtime.

## 131: How would you design a custom preset?

A preset is a function that returns an object with `plugins` and optionally `presets`. Accept options from the user and pass them to the plugins, and keep the defaults in one place. Document which targets and assumptions the preset expects, and test the preset with `transformSync` on a set of sample files.

```js
module.exports = function (api, options = {}) {
  return {
    plugins: [["some-transform", { mode: options.mode ?? "strict" }]],
  };
};
```

## 132: How do you make a Babel build reproducible?

Pin the versions of `@babel/core`, the presets, and the plugins in a lockfile. Set `targets` explicitly so a change in the default targets does not change the output. Keep the config in the repository and avoid machine-specific values such as absolute paths in the output.

## 133: What are the trade-offs of global polyfills versus pure polyfills?

`usage-global` changes global objects, such as `Array.prototype`, and that works well for an application that owns the page. It can break a library that shares the page with other code. `usage-pure` imports the polyfill functions and does not change global objects, which is safer for libraries because it does not affect other code on the page.

## 134: How does Babel handle decorator metadata?

Babel's decorator plugins do not emit the `emitDecoratorMetadata` output that the TypeScript compiler adds. If your code depends on reflect metadata, add a community plugin for it, or use `tsc` to emit the code. Check that the plugin supports your Babel version before you rely on it.

## 135: A library build leaks helpers into the user's bundle. What do you check?

Look at the `transform-runtime` setting first. If helpers are inlined, the library ships a copy in every file. Next check the polyfill method, because `usage-global` changes global objects in the user's app. Use `@babel/runtime` and a pure polyfill method for libraries, and declare `@babel/runtime` as a dependency.

## 136: The Babel step is slow in CI. What do you try first?

Check whether the cache directory is kept between CI runs, and whether `node_modules` is ignored. Compile only the changed files if your tool supports it. Also check whether the same code is compiled twice, once by the test runner and once by the build.

## 137: A Babel 8 upgrade fails with a plugin error. What is the likely cause?

Most often a plugin is still on a Babel 7 release, or the config still uses a name that Babel 8 removed or renamed, such as a `plugin-proposal-*` name or a removed option. Check the plugin's changelog for a Babel 8 release, and then compare your config with the migration guide. Pin the fixed versions in the lockfile.

## 138: After an upgrade, some browsers fail on code that used to work. Why?

The default targets changed in Babel 8. If no `targets` and no `.browserslistrc` are set, the build now uses the Browserslist `defaults` query. Older browsers that you still support may fall out of that set, so set the targets to the browsers you need.

## 139: The bundle is too big. What do you check in the Babel config?

Check the targets first, because overly old targets add many transforms and polyfills. Then check whether polyfills are added globally for code that already uses modern built-ins. Check whether helpers are inlined in each file, and whether `comments` and `compact` are set for production output.

## 140: A source map points to the wrong line after the build. How do you debug it?

Run the Babel step alone and check the map from that step. Then run the bundler's step, because a minifier may add its own map. Look for plugins that build nodes without location data. Confirm that the final map is passed through to the browser or to Node.js with the right `sourceRoot` and paths.

## 141: How can you use Babel for a codemod?

Write a plugin that finds the old pattern and replaces it with the new one, then run it with `transformSync` or `transformFileSync` over the codebase. Babel regenerates the code, so blank lines and formatting can change. If the codemod must keep the original formatting, tools built on `recast`, such as `jscodeshift`, are a better fit. Review the diff after each run.

## 142: How does the Babel AST differ from ESTree?

Babel's AST uses its own node types for some syntax, such as `StringLiteral`, `ObjectProperty`, and `ClassMethod`, where ESTree uses `Literal`, `Property`, and `MethodDefinition`. The `estree` option of the parser produces ESTree shapes instead. Tools that expect ESTree, such as some linters, need that option or a converter.

## 143: How does Babel handle import.meta and dynamic import in output?

The parser reads `import.meta` and `import()` as their own syntax, and the output keeps them when the module format is ES modules. When you use the SystemJS module transform, `import()` needs its own transform, and the Babel 8 migration guide says to add `@babel/plugin-transform-dynamic-import` for that case.

## 144: What is the difference between a Babel plugin and a codemod?

A plugin runs on every build and changes the output. A codemod is a one-time change to the source files that you run and then delete. Both use the same traversal API, but a codemod should keep the source readable and should be reviewed before it is committed.

## 145: How do you test that a plugin keeps source maps working?

Run `transformSync` with `sourceMaps: true` and an input with known positions. Then use a source map consumer library to look up the output position of a known token. Assert that the original position is correct. This test catches plugins that drop location data.

## 146: What is the risk of a plugin that reads data from other files?

Babel processes one file at a time, and the order of files can change between builds. A plugin that reads a shared file must also tell the cache when that file changes, or it will reuse old output. Keep the input for the transform inside the config, or pass the data through a dependency that the cache knows about.

## 147: How do you use api.caller to change output for one bundler?

Read `api.caller((caller) => caller && caller.name)` in the plugin or preset factory, and then return different options for the bundler you need. Use `api.caller` with `api.cache` so the result is cached per caller. This is useful when a shared preset must behave differently in webpack and in Node.js.

## 148: How do you load a Babel config in an ESM project?

Name the file `babel.config.mjs` or `babel.config.js` with `"type": "module"` in `package.json`, and use `export default` in the file. Babel 8 packages are ESM only, so a CommonJS config file that calls `require` on them will not work. Load the file with the ESM syntax from the start.

```js
// babel.config.mjs
export default {
  presets: [["@babel/preset-env", { targets: "defaults" }]],
};
```

## 149: Why doesn't Babel do tree shaking?

Tree shaking needs to see the whole program, because it removes exports that no other module uses. Babel works on one file at a time, so it cannot know which exports are used. Bundlers such as Rollup and webpack do this work, and Babel's job is only to change the syntax.

## 150: When would you choose Babel over SWC or esbuild for a new project?

Choose Babel when you need a plugin that exists only for Babel, when your team already relies on a large Babel config, or when you need to inspect and change the syntax tree in JavaScript. Choose SWC or esbuild when build speed is the main problem and your transforms are standard. Many teams use a fast tool for most of the build and keep Babel for the few steps that need it.
