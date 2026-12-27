# ES Modules and Module Systems Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions on JavaScript module systems: 50 easy, 50 moderate and 50 advanced. The answers target modern Node.js (20.19 and 22.12 or later, where `require()` can load ES modules) and current browsers. Older systems such as AMD and UMD are covered only where you are likely to still meet them in real code.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is an ES module?](#1-what-is-an-es-module)
- [2: What is the difference between CommonJS and ES modules?](#2-what-is-the-difference-between-commonjs-and-es-modules)
- [3: How do you export a value from an ES module?](#3-how-do-you-export-a-value-from-an-es-module)
- [4: How do you import a named export?](#4-how-do-you-import-a-named-export)
- [5: What is a default export?](#5-what-is-a-default-export)
- [6: Can a module have both default and named exports?](#6-can-a-module-have-both-default-and-named-exports)
- [7: What is the file extension rule for ES modules in Node.js?](#7-what-is-the-file-extension-rule-for-es-modules-in-nodejs)
- [8: What does "type": "module" in package.json do?](#8-what-does-type-module-in-packagejson-do)
- [9: Do you need the file extension in an import path?](#9-do-you-need-the-file-extension-in-an-import-path)
- [10: What is the difference between a relative and a bare import specifier?](#10-what-is-the-difference-between-a-relative-and-a-bare-import-specifier)
- [11: What does the node: prefix do in an import?](#11-what-does-the-node-prefix-do-in-an-import)
- [12: What is import hoisting?](#12-what-is-import-hoisting)
- [13: Is an import a copy of the value or a link to it?](#13-is-an-import-a-copy-of-the-value-or-a-link-to-it)
- [14: What is the import namespace object?](#14-what-is-the-import-namespace-object)
- [15: What is export * from?](#15-what-is-export--from)
- [16: What does import.meta contain?](#16-what-does-importmeta-contain)
- [17: How do you get the folder of the current file in an ES module?](#17-how-do-you-get-the-folder-of-the-current-file-in-an-es-module)
- [18: What globals do not exist in ES modules?](#18-what-globals-do-not-exist-in-es-modules)
- [19: How do you use top-level await?](#19-how-do-you-use-top-level-await)
- [20: Is top-level await allowed in CommonJS?](#20-is-top-level-await-allowed-in-commonjs)
- [21: How does a browser load a module script?](#21-how-does-a-browser-load-a-module-script)
- [22: What is the difference between a module script and a classic script?](#22-what-is-the-difference-between-a-module-script-and-a-classic-script)
- [23: How does Node.js know whether to load a .js file as CJS or ESM?](#23-how-does-nodejs-know-whether-to-load-a-js-file-as-cjs-or-esm)
- [24: What is dynamic import?](#24-what-is-dynamic-import)
- [25: What does dynamic import return?](#25-what-does-dynamic-import-return)
- [26: What does the type attribute do in an import?](#26-what-does-the-type-attribute-do-in-an-import)
- [27: Why does importing a JSON file fail without an attribute?](#27-why-does-importing-a-json-file-fail-without-an-attribute)
- [28: How do you load a JSON file in Node.js ES modules?](#28-how-do-you-load-a-json-file-in-nodejs-es-modules)
- [29: Can you use a named import from a JSON module?](#29-can-you-use-a-named-import-from-a-json-module)
- [30: What is an import map?](#30-what-is-an-import-map)
- [31: Where must an import map be placed?](#31-where-must-an-import-map-be-placed)
- [32: What does "type": "commonjs" mean in package.json?](#32-what-does-type-commonjs-mean-in-packagejson)
- [33: How do you use require in an ES module?](#33-how-do-you-use-require-in-an-es-module)
- [34: What is module.exports in CommonJS?](#34-what-is-moduleexports-in-commonjs)
- [35: Does require() cache modules?](#35-does-require-cache-modules)
- [36: What does the exports field in package.json do?](#36-what-does-the-exports-field-in-packagejson-do)
- [37: What is the main field in package.json?](#37-what-is-the-main-field-in-packagejson)
- [38: Why would you use the "import" and "require" conditions in exports?](#38-why-would-you-use-the-import-and-require-conditions-in-exports)
- [39: What is an ES module namespace object's default property?](#39-what-is-an-es-module-namespace-objects-default-property)
- [40: How does Node.js import a CommonJS module from an ES module?](#40-how-does-nodejs-import-a-commonjs-module-from-an-es-module)
- [41: Can you import an ES module from a CommonJS file?](#41-can-you-import-an-es-module-from-a-commonjs-file)
- [42: What is the difference between import() and require()?](#42-what-is-the-difference-between-import-and-require)
- [43: What is a side-effect import?](#43-what-is-a-side-effect-import)
- [44: What does the "sideEffects" flag in package.json do?](#44-what-does-the-sideeffects-flag-in-packagejson-do)
- [45: What is tree shaking?](#45-what-is-tree-shaking)
- [46: Why does a named import from a CommonJS module sometimes fail in a bundler?](#46-why-does-a-named-import-from-a-commonjs-module-sometimes-fail-in-a-bundler)
- [47: What is a bundler?](#47-what-is-a-bundler)
- [48: What is code splitting?](#48-what-is-code-splitting)
- [49: What is the difference between a live binding and a cloned value in a module?](#49-what-is-the-difference-between-a-live-binding-and-a-cloned-value-in-a-module)
- [50: How do you check whether a file is an ES module in Node.js?](#50-how-do-you-check-whether-a-file-is-an-es-module-in-nodejs)

### Moderate Questions (51-100)

- [51: How do you run a file as an ES module in Node.js without changing package.json?](#51-how-do-you-run-a-file-as-an-es-module-in-nodejs-without-changing-packagejson)
- [52: What error do you get when you mix require and import in one file?](#52-what-error-do-you-get-when-you-mix-require-and-import-in-one-file)
- [53: How do you set up a single package.json for both CJS and ESM output?](#53-how-do-you-set-up-a-single-packagejson-for-both-cjs-and-esm-output)
- [54: What is a dual package hazard?](#54-what-is-a-dual-package-hazard)
- [55: What are circular dependencies in ES modules?](#55-what-are-circular-dependencies-in-es-modules)
- [56: What happens when you read an export during a circular import?](#56-what-happens-when-you-read-an-export-during-a-circular-import)
- [57: How do you avoid problems with circular dependencies?](#57-how-do-you-avoid-problems-with-circular-dependencies)
- [58: How do you find circular dependencies in a project?](#58-how-do-you-find-circular-dependencies-in-a-project)
- [59: What is the difference between import and export from?](#59-what-is-the-difference-between-import-and-export-from)
- [60: How do you rename a default import?](#60-how-do-you-rename-a-default-import)
- [61: How do you export a class as the default export and also as a named export?](#61-how-do-you-export-a-class-as-the-default-export-and-also-as-a-named-export)
- [62: What does import { default as x } from 'y' mean?](#62-what-does-import--default-as-x--from-y-mean)
- [63: What is a barrel file and what is the risk?](#63-what-is-a-barrel-file-and-what-is-the-risk)
- [64: How does a bundler handle import.meta.url?](#64-how-does-a-bundler-handle-importmetaurl)
- [65: How do you load a worker with a module URL?](#65-how-do-you-load-a-worker-with-a-module-url)
- [66: What are import maps used for besides bare specifiers?](#66-what-are-import-maps-used-for-besides-bare-specifiers)
- [67: What is the difference between a trailing slash in import map keys?](#67-what-is-the-difference-between-a-trailing-slash-in-import-map-keys)
- [68: How do you write a module that works in both browsers and Node.js?](#68-how-do-you-write-a-module-that-works-in-both-browsers-and-nodejs)
- [69: What are exports conditions?](#69-what-are-exports-conditions)
- [70: What does the imports field in package.json do?](#70-what-does-the-imports-field-in-packagejson-do)
- [71: Does exports stop deep imports?](#71-does-exports-stop-deep-imports)
- [72: How do you opt out of an exports restriction for one path?](#72-how-do-you-opt-out-of-an-exports-restriction-for-one-path)
- [73: What happens if a file has a syntax error in one module of a large import chain?](#73-what-happens-if-a-file-has-a-syntax-error-in-one-module-of-a-large-import-chain)
- [74: What is the difference between static and dynamic import for tree shaking?](#74-what-is-the-difference-between-static-and-dynamic-import-for-tree-shaking)
- [75: How do you import a module only when the user asks for it?](#75-how-do-you-import-a-module-only-when-the-user-asks-for-it)
- [76: How do you name chunks for dynamic imports in webpack?](#76-how-do-you-name-chunks-for-dynamic-imports-in-webpack)
- [77: What is preloading and how does it relate to modules?](#77-what-is-preloading-and-how-does-it-relate-to-modules)
- [78: What is the difference between modulepreload and preload?](#78-what-is-the-difference-between-modulepreload-and-preload)
- [79: Why does a module script run only once even when it is imported from two places?](#79-why-does-a-module-script-run-only-once-even-when-it-is-imported-from-two-places)
- [80: What is the effect of a query string on a module URL?](#80-what-is-the-effect-of-a-query-string-on-a-module-url)
- [81: What is an import assertion and how is it different from an import attribute?](#81-what-is-an-import-assertion-and-how-is-it-different-from-an-import-attribute)
- [82: How do you import CSS in a module without a bundler?](#82-how-do-you-import-css-in-a-module-without-a-bundler)
- [83: How do you handle a module that exports a function as the default export and is used in a test?](#83-how-do-you-handle-a-module-that-exports-a-function-as-the-default-export-and-is-used-in-a-test)
- [84: How do you mock an ES module in a test?](#84-how-do-you-mock-an-es-module-in-a-test)
- [85: What is a Node.js loader hook?](#85-what-is-a-nodejs-loader-hook)
- [86: What is the Node.js ESM resolution algorithm used for?](#86-what-is-the-nodejs-esm-resolution-algorithm-used-for)
- [87: Why does Node.js need full file extensions in ESM but not in CommonJS?](#87-why-does-nodejs-need-full-file-extensions-in-esm-but-not-in-commonjs)
- [88: How do you import a directory index in ESM?](#88-how-do-you-import-a-directory-index-in-esm)
- [89: What is the difference between a module and a script for this in top-level code?](#89-what-is-the-difference-between-a-module-and-a-script-for-this-in-top-level-code)
- [90: How do you export a value that changes over time?](#90-how-do-you-export-a-value-that-changes-over-time)
- [91: How do you export a getter or a function to read a changing value?](#91-how-do-you-export-a-getter-or-a-function-to-read-a-changing-value)
- [92: Why does an import of a module with side effects run only once?](#92-why-does-an-import-of-a-module-with-side-effects-run-only-once)
- [93: How do you write a plugin system with dynamic imports?](#93-how-do-you-write-a-plugin-system-with-dynamic-imports)
- [94: What is a template literal import path and why be careful with it?](#94-what-is-a-template-literal-import-path-and-why-be-careful-with-it)
- [95: What is the difference between a default export and a named export for refactoring?](#95-what-is-the-difference-between-a-default-export-and-a-named-export-for-refactoring)
- [96: How do you use a TypeScript path alias with ESM in Node.js?](#96-how-do-you-use-a-typescript-path-alias-with-esm-in-nodejs)
- [97: Why does a module import of JSON in the browser need fetch in some setups?](#97-why-does-a-module-import-of-json-in-the-browser-need-fetch-in-some-setups)
- [98: What is the purpose of the nomodule attribute?](#98-what-is-the-purpose-of-the-nomodule-attribute)
- [99: How do you load a module from a data URL?](#99-how-do-you-load-a-module-from-a-data-url)
- [100: Summarize how ES modules differ from AMD and UMD.](#100-summarize-how-es-modules-differ-from-amd-and-umd)

### Advanced Questions (101-150)

- [101: How does the ES module loading process work in phases?](#101-how-does-the-es-module-loading-process-work-in-phases)
- [102: What does the linking phase do?](#102-what-does-the-linking-phase-do)
- [103: What is the module map and how is it different from require.cache?](#103-what-is-the-module-map-and-how-is-it-different-from-requirecache)
- [104: Why can't you reload an ES module by importing it again?](#104-why-cant-you-reload-an-es-module-by-importing-it-again)
- [105: How does evaluation order work with async modules?](#105-how-does-evaluation-order-work-with-async-modules)
- [106: What is the risk of a slow top-level await in a shared module?](#106-what-is-the-risk-of-a-slow-top-level-await-in-a-shared-module)
- [107: How does Node.js handle require(esm)?](#107-how-does-nodejs-handle-requireesm)
- [108: Why does require(esm) fail for some modules?](#108-why-does-requireesm-fail-for-some-modules)
- [109: What is the difference between the module namespace object and the module record?](#109-what-is-the-difference-between-the-module-namespace-object-and-the-module-record)
- [110: Why are module namespace objects sealed?](#110-why-are-module-namespace-objects-sealed)
- [111: How do Node.js ESM and CommonJS share a module instance?](#111-how-do-nodejs-esm-and-commonjs-share-a-module-instance)
- [112: How does a package export a singleton safely across CJS and ESM?](#112-how-does-a-package-export-a-singleton-safely-across-cjs-and-esm)
- [113: What is a dependency graph cycle and why can it cause memory issues?](#113-what-is-a-dependency-graph-cycle-and-why-can-it-cause-memory-issues)
- [114: How do bundlers decide that a module has side effects?](#114-how-do-bundlers-decide-that-a-module-has-side-effects)
- [115: What is scope hoisting in a bundler?](#115-what-is-scope-hoisting-in-a-bundler)
- [116: How do bundlers treat re-export chains?](#116-how-do-bundlers-treat-re-export-chains)
- [117: Why does tree shaking sometimes fail on a library that uses classes?](#117-why-does-tree-shaking-sometimes-fail-on-a-library-that-uses-classes)
- [118: What is the purpose of the import attributes proposal beyond JSON?](#118-what-is-the-purpose-of-the-import-attributes-proposal-beyond-json)
- [119: Why must a host reject an unknown import attribute?](#119-why-must-a-host-reject-an-unknown-import-attribute)
- [120: How do source phase imports fit into the module system?](#120-how-do-source-phase-imports-fit-into-the-module-system)
- [121: What is the difference between an import map and a bundler alias?](#121-what-is-the-difference-between-an-import-map-and-a-bundler-alias)
- [122: How do you handle version conflicts for two copies of the same library in one app?](#122-how-do-you-handle-version-conflicts-for-two-copies-of-the-same-library-in-one-app)
- [123: What is the cost of dynamic imports in terms of network requests?](#123-what-is-the-cost-of-dynamic-imports-in-terms-of-network-requests)
- [124: How does the browser handle a failed dynamic import?](#124-how-does-the-browser-handle-a-failed-dynamic-import)
- [125: How do you detect a stale chunk after a deploy?](#125-how-do-you-detect-a-stale-chunk-after-a-deploy)
- [126: How do you design a library so that tree shaking works for consumers?](#126-how-do-you-design-a-library-so-that-tree-shaking-works-for-consumers)
- [127: Why is a default export of an object literal hard to tree shake?](#127-why-is-a-default-export-of-an-object-literal-hard-to-tree-shake)
- [128: What is the cost of exporting a mutable object from a module?](#128-what-is-the-cost-of-exporting-a-mutable-object-from-a-module)
- [129: How do you structure a large app to avoid import cycles?](#129-how-do-you-structure-a-large-app-to-avoid-import-cycles)
- [130: What does the import/no-cycle rule check?](#130-what-does-the-importno-cycle-rule-check)
- [131: How do you handle environment-specific modules?](#131-how-do-you-handle-environment-specific-modules)
- [132: How does Node.js choose between the import and require conditions?](#132-how-does-nodejs-choose-between-the-import-and-require-conditions)
- [133: What is the effect of the "development" and "production" conditions?](#133-what-is-the-effect-of-the-development-and-production-conditions)
- [134: What is a subpath pattern in exports?](#134-what-is-a-subpath-pattern-in-exports)
- [135: How do you ship TypeScript types with an ESM package?](#135-how-do-you-ship-typescript-types-with-an-esm-package)
- [136: What is the risk of a package that supports both ESM and CJS with different default exports?](#136-what-is-the-risk-of-a-package-that-supports-both-esm-and-cjs-with-different-default-exports)
- [137: How does the Node.js module.register API affect startup performance?](#137-how-does-the-nodejs-moduleregister-api-affect-startup-performance)
- [138: What is the role of --experimental-default-type in Node.js?](#138-what-is-the-role-of---experimental-default-type-in-nodejs)
- [139: How does Node.js handle ESM errors that happen during evaluation?](#139-how-does-nodejs-handle-esm-errors-that-happen-during-evaluation)
- [140: Why does an import of a module that throws in evaluation fail again on a second import?](#140-why-does-an-import-of-a-module-that-throws-in-evaluation-fail-again-on-a-second-import)
- [141: What is the difference between load errors and evaluation errors?](#141-what-is-the-difference-between-load-errors-and-evaluation-errors)
- [142: How do you write a module that exposes a stable public API across major versions?](#142-how-do-you-write-a-module-that-exposes-a-stable-public-api-across-major-versions)
- [143: What is the difference between a default export and module.exports = for a CJS wrapper?](#143-what-is-the-difference-between-a-default-export-and-moduleexports--for-a-cjs-wrapper)
- [144: How do you test that a package works in both module systems?](#144-how-do-you-test-that-a-package-works-in-both-module-systems)
- [145: What is the security concern with import() and user-controlled specifiers?](#145-what-is-the-security-concern-with-import-and-user-controlled-specifiers)
- [146: How do you protect against prototype pollution when you merge imported config objects?](#146-how-do-you-protect-against-prototype-pollution-when-you-merge-imported-config-objects)
- [147: How do you lazy load a heavy library in a way that keeps the bundle small?](#147-how-do-you-lazy-load-a-heavy-library-in-a-way-that-keeps-the-bundle-small)
- [148: How do you design an ESM package that can be used from a CDN without a build step?](#148-how-do-you-design-an-esm-package-that-can-be-used-from-a-cdn-without-a-build-step)
- [149: How would you migrate a CommonJS app to ES modules in a large codebase?](#149-how-would-you-migrate-a-commonjs-app-to-es-modules-in-a-large-codebase)
- [150: How would you debug a module graph that loads the wrong version of a package?](#150-how-would-you-debug-a-module-graph-that-loads-the-wrong-version-of-a-package)

---

# Easy Questions (1-50)

## 1: What is an ES module?

An ES module is a file that uses the `import` and `export` keywords to share code with other files. It is part of the ECMAScript standard, so browsers and Node.js both support it. Modules run in strict mode by default and have their own scope, so top-level variables do not leak into the global object.

## 2: What is the difference between CommonJS and ES modules?

CommonJS uses `require()` and `module.exports`. It loads modules synchronously and is the default in Node.js for files ending in `.js` when the package is not marked as a module. ES modules use `import` and `export`. Their imports are static, so tools can read them before the code runs, and they are loaded asynchronously in browsers.

```js
// CommonJS
const path = require("node:path");
module.exports = { join: path.join };

// ES module
import path from "node:path";
export const join = path.join;
```

## 3: How do you export a value from an ES module?

Use the `export` keyword before a declaration, or use an export list at the end of the file.

```js
export const PI = 3.14159;
export function area(r) {
  return PI * r * r;
}

// Same thing with an export list
const version = "1.0.0";
export { version };
```

## 4: How do you import a named export?

Put the names you want inside curly braces. You can rename them with `as`.

```js
import { area, PI as pi } from "./circle.js";

console.log(area(2), pi);
```

## 5: What is a default export?

A module can have one default export. The importing file chooses the name, so it does not have to match the name used in the exporting file.

```js
// logger.js
export default function log(message) {
  console.log(message);
}

// app.js
import write from "./logger.js";
write("started");
```

## 6: Can a module have both default and named exports?

Yes. A module can have one default export and any number of named exports.

```js
// api.js
export default class Client {}
export const timeout = 5000;

// app.js
import Client, { timeout } from "./api.js";
```

## 7: What is the file extension rule for ES modules in Node.js?

Node.js treats a `.mjs` file as an ES module and a `.cjs` file as CommonJS. A `.js` file is an ES module only when the nearest `package.json` has `"type": "module"`. Otherwise it is CommonJS.

## 8: What does "type": "module" in package.json do?

It tells Node.js that every `.js` file in that package should be treated as an ES module. Files that need CommonJS should then use the `.cjs` extension.

```json
{
  "name": "my-app",
  "type": "module"
}
```

## 9: Do you need the file extension in an import path?

In browsers and in Node.js ES modules, yes. The import path must be an exact URL or file path, so `import './utils.js'` works but `import './utils'` fails. Bare specifiers like `'lodash-es'` are resolved through `node_modules` and do not need an extension.

## 10: What is the difference between a relative and a bare import specifier?

A relative specifier starts with `./` or `../` and points to a file next to the current file. A bare specifier, such as `'react'` or `'node:fs'`, is a package name. Node.js and bundlers look it up in `node_modules` or in the import map.

## 11: What does the node: prefix do in an import?

The `node:` prefix makes it clear that you want a built-in Node.js module and not an npm package with the same name. It also works with `require()`.

```js
import { readFile } from "node:fs/promises";
```

## 12: What is import hoisting?

Import declarations are processed before any other code in the module runs, even if they appear lower in the file. Imports are not conditional and cannot be placed inside a block or function. Use dynamic `import()` when you need a conditional load.

## 13: Is an import a copy of the value or a link to it?

It is a live binding. The importing file sees the current value of the export. If the exporting module changes that variable, the importer sees the new value. The importer cannot assign to the binding itself.

```js
// counter.js
export let count = 0;
export function increment() {
  count += 1;
}

// main.js
import { count, increment } from "./counter.js";
increment();
console.log(count); // 1
```

## 14: What is the import namespace object?

With `import * as name from './file.js'`, you get an object with all the named exports of that module. It is read-only and has a null prototype.

```js
import * as math from "./math.js";
console.log(math.add(2, 3));
```

## 15: What is export * from?

It re-exports every named export of another module, but not its default export. It is useful for building a public entry point, often called a barrel file.

```js
// index.js
export * from "./user.js";
export * from "./order.js";
export { default } from "./client.js";
```

## 16: What does import.meta contain?

`import.meta` is an object that holds information about the current module. In Node.js it has `import.meta.url` and, in newer versions, `import.meta.filename` and `import.meta.dirname`. In browsers it has `import.meta.url` and can be extended by the host.

```js
import { fileURLToPath } from "node:url";

console.log(import.meta.url);
console.log(fileURLToPath(import.meta.url));
```

## 17: How do you get the folder of the current file in an ES module?

Older Node.js versions use `fileURLToPath` and `path.dirname`. Node.js 20.11 and later also expose `import.meta.dirname` and `import.meta.filename`.

```js
import path from "node:path";
import { fileURLToPath } from "node:url";

const __dirname = path.dirname(fileURLToPath(import.meta.url));
```

## 18: What globals do not exist in ES modules?

`require`, `module`, `exports`, `__filename` and `__dirname` are not defined in ES modules. Use `import`, `export` and `import.meta` instead.

## 19: How do you use top-level await?

You can write `await` directly at the top level of an ES module. The module waits until the awaited promise settles before the modules that depend on it run.

```js
// config.js
const response = await fetch("https://example.com/config.json");
export const config = await response.json();
```

## 20: Is top-level await allowed in CommonJS?

No. The `await` keyword is only valid at the top level of an ES module. In CommonJS you need to wrap the code in an async function.

## 21: How does a browser load a module script?

Add `<script type="module" src="app.js"></script>`. Module scripts are deferred by default, so they run after the HTML is parsed. They also run in strict mode and use CORS for cross-origin files.

## 22: What is the difference between a module script and a classic script?

A classic script runs as soon as it is loaded and shares the global scope with other scripts. A module script is deferred, runs once even when it is included twice, has its own scope, and supports `import` and `export`.

## 23: How does Node.js know whether to load a .js file as CJS or ESM?

It checks the `type` field of the nearest `package.json`. If the field is missing or set to `commonjs`, the file is CommonJS. If it is set to `module`, the file is an ES module. Node.js also has a fallback that detects ESM syntax in some cases, but you should not depend on it.

## 24: What is dynamic import?

`import()` is a function-like expression that loads a module at runtime and returns a promise. It can be used anywhere, including inside `if` blocks and functions. It is the way to load code on demand.

```js
button.addEventListener("click", async () => {
  const { renderChart } = await import("./chart.js");
  renderChart();
});
```

## 25: What does dynamic import return?

It returns a promise that resolves to the module namespace object. The default export is on the `default` property.

```js
const module = await import("./utils.js");
console.log(module.default);
console.log(module.helper);
```

## 26: What does the type attribute do in an import?

Import attributes, written with `with`, tell the host how to treat the imported file. The main use today is loading JSON, which needs `type: 'json'`.

```js
import config from "./config.json" with { type: "json" };
```

## 27: Why does importing a JSON file fail without an attribute?

Browsers and Node.js refuse to treat a JSON file as a module unless the import says what type it is. This stops a server from sending JSON with a JavaScript MIME type and running it. Without the `with { type: 'json' }` attribute, the import throws.

## 28: How do you load a JSON file in Node.js ES modules?

Use an import attribute. Node.js 22 and later support `with`. Older code used `assert`, which was removed in Node.js 22, so switch to `with`.

```js
import pkg from "./package.json" with { type: "json" };
console.log(pkg.version);
```

## 29: Can you use a named import from a JSON module?

No. A JSON module only has a default export that holds the parsed value. Destructure it after the import if you need one field.

```js
import settings from "./settings.json" with { type: "json" };
const { theme } = settings;
```

## 30: What is an import map?

An import map is a JSON object that tells the browser how to rewrite module specifiers. It lets you use bare names such as `'lodash-es'` in browser code without a bundler. It is written in a `<script type="importmap">` tag.

```html
<script type="importmap">
  {
    "imports": {
      "lodash-es": "/vendor/lodash-es/lodash.js"
    }
  }
</script>
<script type="module">
  import { chunk } from "lodash-es";
  console.log(chunk([1, 2, 3, 4], 2));
</script>
```

## 31: Where must an import map be placed?

It must appear before any module script that uses it. It must also be inline. An import map that is loaded from an external file is not supported, and only the first import map on the page is used.

## 32: What does "type": "commonjs" mean in package.json?

It sets the default module system for `.js` files in that package to CommonJS. This is also the default when the field is missing.

## 33: How do you use require in an ES module?

You can use `createRequire` from the `node:module` built-in. It returns a `require` function that resolves paths relative to the current file. This is useful when you need to load a CommonJS-only package.

```js
import { createRequire } from "node:module";

const require = createRequire(import.meta.url);
const legacy = require("./legacy-lib.cjs");
```

## 34: What is module.exports in CommonJS?

`module.exports` is the object that `require()` returns when another file loads the module. You can replace it with any value, such as a function or a class. The `exports` shorthand refers to the original object, so reassigning `exports` alone does not change the result.

## 35: Does require() cache modules?

Yes. The first `require()` of a file runs it and stores the result in `require.cache`. Later calls return the same object. ES modules are cached in a similar way, keyed by their resolved URL.

## 36: What does the exports field in package.json do?

The `exports` field defines the entry points a package exposes to other code. Anything not listed in `exports` cannot be imported from outside the package. It can also choose different files for `import` and `require`.

```json
{
  "name": "my-lib",
  "exports": {
    ".": {
      "import": "./dist/index.js",
      "require": "./dist/index.cjs"
    },
    "./utils": "./dist/utils.js"
  }
}
```

## 37: What is the main field in package.json?

`main` is the older way to point to the entry file of a package. It works for CommonJS and for many tools. If `exports` is present, Node.js uses `exports` and ignores `main` for resolution.

## 38: Why would you use the "import" and "require" conditions in exports?

They let a package serve an ES module build to `import` callers and a CommonJS build to `require` callers. This avoids loading two copies of the same code when the package is used in both systems. Some packages are still dual-package hazards, so test both paths.

## 39: What is an ES module namespace object's default property?

For a module with a default export, the namespace has a `default` property with that value. When you import a CommonJS module from ESM in Node.js, the whole `module.exports` value becomes the `default` export.

## 40: How does Node.js import a CommonJS module from an ES module?

It runs the CommonJS file and makes `module.exports` the default export. Node.js also tries to detect named exports with static analysis, so `import { name } from './file.cjs'` can work. Detection only works for simple patterns, so it is not always reliable.

## 41: Can you import an ES module from a CommonJS file?

Not with `require()` in older Node.js versions. Node.js 20.19 and 22.12 and later allow `require()` of synchronous ES modules without a flag. Before that, you needed `import()`, which is asynchronous and returns a promise.

```js
// In a CommonJS file
async function main() {
  const { default: chalk } = await import("chalk");
  console.log(chalk.green("ready"));
}
main();
```

## 42: What is the difference between import() and require()?

`require()` is synchronous, works only in CommonJS by default, and returns the exports object directly. `import()` is asynchronous, works in both CommonJS and ES modules, and returns a promise for the namespace object.

## 43: What is a side-effect import?

It is an import without any bindings, such as `import './polyfill.js';`. It runs the module for its effects and imports nothing. Bundlers and tree shaking treat these carefully, because the code may change global state.

## 44: What does the "sideEffects" flag in package.json do?

It tells bundlers which files have no side effects, so they can drop unused exports. Setting `"sideEffects": false` says the whole package is safe to prune. Files that do have side effects, such as global CSS, must be listed.

```json
{
  "name": "ui-kit",
  "sideEffects": ["*.css"]
}
```

## 45: What is tree shaking?

Tree shaking removes exports that a program never uses from the final bundle. It works best with ES modules because `import` and `export` are static, so the bundler knows what is used before running the code. CommonJS is harder to shake because `require()` can be called anywhere.

## 46: Why does a named import from a CommonJS module sometimes fail in a bundler?

The bundler cannot always see which properties `module.exports` has. If the library builds its exports dynamically, the bundler may include all of it or none of it. Using a library that ships an ES module build avoids this.

## 47: What is a bundler?

A bundler such as Vite, webpack, Rollup or esbuild takes your modules and their dependencies and combines them into one or more output files. It also handles things like CSS, images and code splitting. Browsers can load ES modules directly, but bundlers still reduce the number of requests and optimize the output.

## 48: What is code splitting?

Code splitting breaks the app into chunks that load on demand. A dynamic `import()` call tells the bundler to put the target module in its own chunk. The browser downloads that chunk only when the code runs.

## 49: What is the difference between a live binding and a cloned value in a module?

A live binding changes when the exporting module changes the variable. A cloned value is a snapshot taken at import time. ES modules use live bindings, so the importer always sees the current value.

## 50: How do you check whether a file is an ES module in Node.js?

Look at the file extension first. A `.mjs` file is always an ES module and a `.cjs` file is always CommonJS. For a `.js` file, read the `type` field of the nearest `package.json`. If you are still not sure, run the file. The error message, such as `require is not defined in ES module scope`, tells you which system Node.js used.

# Moderate Questions (51-100)

## 51: How do you run a file as an ES module in Node.js without changing package.json?

Rename the file to `.mjs`. Node.js always loads `.mjs` files as ES modules, so the rest of the package can stay CommonJS. The same works in reverse with `.cjs`.

## 52: What error do you get when you mix require and import in one file?

In an ES module, `require is not defined in ES module scope` appears when you call `require()` directly. In CommonJS, `Cannot use import statement outside a module` appears when you use `import`. Check the `type` field and the extension to fix either one.

## 53: How do you set up a single package.json for both CJS and ESM output?

Build two outputs, for example `dist/index.js` as ESM and `dist/index.cjs` as CommonJS. Point the `import` and `require` conditions in `exports` at the right file. Add type declaration files for both if the package is written in TypeScript.

## 54: What is a dual package hazard?

It happens when a package is loaded twice, once as CommonJS and once as ESM. Each copy has its own module state, so a class or singleton can exist twice. This breaks `instanceof` checks and shared caches. A common fix is to keep the state in one place and keep the two builds thin wrappers around it.

## 55: What are circular dependencies in ES modules?

A circular dependency happens when module A imports module B and module B imports module A, directly or through other modules. ES modules handle this by creating bindings before running the code. The value can still be in the temporal dead zone when read too early.

## 56: What happens when you read an export during a circular import?

If the binding is a `let`, `const` or `class` that has not run yet, reading it throws a `ReferenceError` because of the temporal dead zone. If it is a function declaration, it is already available because functions are hoisted.

```js
// a.js
import { b } from "./b.js";
export const a = "A";
console.log(b);

// b.js
import { a } from "./a.js";
export const b = "B";
console.log(a); // ReferenceError: Cannot access 'a' before initialization
```

## 57: How do you avoid problems with circular dependencies?

Move the shared code into a third module that both sides import. Use functions instead of top-level values when you need late binding. Use dynamic `import()` inside a function to break the cycle at runtime. Tools such as `madge` can find cycles in a project.

## 58: How do you find circular dependencies in a project?

Run a tool such as `madge --circular src/`. It reads the import graph and prints each cycle. Add it to CI so new cycles fail the build.

## 59: What is the difference between import and export from?

`export { name } from './file.js'` re-exports a binding without creating a local variable. `import { name } from './file.js'` brings the binding into the current module, where you can use it. Re-exporting is useful when you build a public API from smaller files.

## 60: How do you rename a default import?

You can name it anything when you import it, because default exports do not have a fixed name. Use a name that is clear in your code.

```js
import Button from "./components/button.js";
import LinkButton from "./components/link-button.js";
```

## 61: How do you export a class as the default export and also as a named export?

Declare the class once, then export it both ways. Both names refer to the same class object.

```js
export class Store {}
export default Store;
```

## 62: What does import { default as x } from 'y' mean?

It is the same as `import x from 'y'`. The `default` name is the default export, and `as x` gives it a local name. You rarely need the long form, but it appears in generated code.

## 63: What is a barrel file and what is the risk?

A barrel file, such as `index.js`, re-exports many modules from one folder. It makes imports shorter. The risk is that bundlers may load every re-exported module even when your code uses one name, which can slow builds and hurt tree shaking. Many bundlers handle this well now, but it is still worth checking.

## 64: How does a bundler handle import.meta.url?

Bundlers such as Vite and webpack rewrite `new URL('./file.png', import.meta.url)` so that the asset path works after the build. Some bundlers replace `import.meta.url` with a known value. Check the bundler docs before you rely on the exact output.

## 65: How do you load a worker with a module URL?

Use `new Worker(new URL('./worker.js', import.meta.url), { type: 'module' })`. The `type: 'module'` option lets the worker use `import` statements.

```js
const worker = new Worker(new URL("./worker.js", import.meta.url), {
  type: "module",
});
```

## 66: What are import maps used for besides bare specifiers?

You can map a name to a versioned URL, which lets you swap a library version without changing app code. You can also use the `scopes` key to change how one folder resolves a specifier. This is common in micro-frontend setups.

```html
<script type="importmap">
  {
    "imports": {
      "react": "https://cdn.example.com/react@18/index.js"
    },
    "scopes": {
      "/legacy/": {
        "react": "https://cdn.example.com/react@16/index.js"
      }
    }
  }
</script>
```

## 67: What is the difference between a trailing slash in import map keys?

A key that ends with `/` maps a prefix. For example, `"lib/": "/vendor/lib/"` makes `lib/utils.js` resolve to `/vendor/lib/utils.js`. A key without a trailing slash matches only that exact specifier.

## 68: How do you write a module that works in both browsers and Node.js?

Avoid Node-only built-ins in code that runs in the browser. Use `import.meta.url` for paths and `fetch` for network access, both of which exist in both places. Put Node-only code behind a separate entry point and select it with `exports` conditions such as `node` and `browser`.

## 69: What are exports conditions?

Conditions are keys inside an `exports` entry, such as `import`, `require`, `node`, `browser`, `development` and `default`. Node.js uses the first condition that matches, in the order written. Put `default` last.

```json
{
  "exports": {
    ".": {
      "node": "./dist/node.js",
      "browser": "./dist/browser.js",
      "default": "./dist/index.js"
    }
  }
}
```

## 70: What does the imports field in package.json do?

The `imports` field defines internal aliases that start with `#`, which only the package itself can use. This replaces many uses of path aliases in build tools.

```json
{
  "imports": {
    "#utils/*": "./src/utils/*.js"
  }
}
```

```js
import { formatDate } from "#utils/date.js";
```

## 71: Does exports stop deep imports?

Yes. If a package defines `exports`, Node.js only allows the paths listed there. An import such as `pkg/internal/file.js` fails unless that path is exported. This protects the package's internals.

## 72: How do you opt out of an exports restriction for one path?

You cannot do it from the consumer side in Node.js. You can add the path to the package's own `exports`, or use a bundler alias that points to the file. Changing the package is the clean fix.

## 73: What happens if a file has a syntax error in one module of a large import chain?

The whole module graph fails to load. Node.js and browsers report the error for the file that has the problem. Nothing in that chain runs, including modules that did not have errors.

## 74: What is the difference between static and dynamic import for tree shaking?

Static imports are known before the code runs, so bundlers can remove unused exports. Dynamic imports load a whole module when the code runs. Bundlers still shake the target module, but they cannot drop the module itself unless nothing imports it.

## 75: How do you import a module only when the user asks for it?

Wrap the import in an event handler and use `import()`. The browser downloads the module when the handler runs, which keeps the first page load small.

```js
document.querySelector("#export").addEventListener("click", async () => {
  const { exportToPdf } = await import("./export-pdf.js");
  await exportToPdf(document.body);
});
```

## 76: How do you name chunks for dynamic imports in webpack?

Use a magic comment inside the call. Webpack reads the comment and names the output file.

```js
const page = await import(/* webpackChunkName: "reports" */ "./reports.js");
```

## 77: What is preloading and how does it relate to modules?

Preloading tells the browser to fetch a module before it is needed. You can use `<link rel="modulepreload" href="chart.js">` for this. It downloads and parses the module but does not run it.

## 78: What is the difference between modulepreload and preload?

`modulepreload` is for JavaScript modules. It also fetches the module's dependencies and stores them for later use. `preload` is a general resource hint, and it does not understand module graphs.

## 79: Why does a module script run only once even when it is imported from two places?

The module map caches each module by its resolved URL. The first load creates the module record, and later imports reuse it. Two different URLs for the same file, such as one with a query string, create two modules.

## 80: What is the effect of a query string on a module URL?

`./data.js?v=2` and `./data.js` are different URLs, so the browser loads them as two modules. Versioning with query strings is one way to bust the cache, but the module graph then holds both copies.

## 81: What is an import assertion and how is it different from an import attribute?

An import assertion was an earlier syntax that used `assert { type: 'json' }`. It was replaced by `with { type: 'json' }`. Node.js 22 removed `assert`, so update older code to `with`.

## 82: How do you import CSS in a module without a bundler?

Use an import attribute with `type: 'css'` and a constructable stylesheet. In the browser, that returns a `CSSStyleSheet` object you can attach to a document or shadow root. Support depends on the browser version, so check current compatibility before you use it.

```js
import sheet from "./theme.css" with { type: "css" };
document.adoptedStyleSheets = [sheet];
```

## 83: How do you handle a module that exports a function as the default export and is used in a test?

Import the default and call it directly. Make sure the test runner supports ES modules, or set `"type": "module"` in the package. Mocking tools for ESM often need a loader hook or a dependency injection pattern.

## 84: How do you mock an ES module in a test?

Jest needs `--experimental-vm-modules` for native ESM, and many teams use Vitest because it handles ESM natively. Vitest uses `vi.mock('./api.js', () => ({ fetchUser: vi.fn() }))`. Node.js built-in test runner supports loader hooks for more complex setups.

## 85: What is a Node.js loader hook?

A loader hook is a function you register with `module.register()` that changes how modules are resolved or loaded. Hooks can rewrite specifiers, load files from another source or transform code. They run off the main thread in recent Node.js versions.

```js
// hooks.js
export async function resolve(specifier, context, nextResolve) {
  if (specifier === "virtual:config") {
    return {
      url: "data:text/javascript,export default {}",
      shortCircuit: true,
    };
  }
  return nextResolve(specifier, context);
}
```

```js
// register.js
import { register } from "node:module";
register("./hooks.js", import.meta.url);
```

## 86: What is the Node.js ESM resolution algorithm used for?

It decides which file a specifier points to. For relative and absolute paths, Node.js requires an exact file name. For bare specifiers, it walks up `node_modules` folders and then reads the `exports` field. Knowing this helps debug "module not found" errors.

## 87: Why does Node.js need full file extensions in ESM but not in CommonJS?

CommonJS tries several extensions and an `index.js` file when you omit the extension. ESM follows the browser model, where the URL is exact, so the extension must be included. This makes resolution faster and consistent across environments.

## 88: How do you import a directory index in ESM?

You import the index file by name, such as `./utils/index.js`. The shorthand `./utils` does not work in ESM Node.js code. Bundlers often allow it, which can hide the problem until you run the code without a bundler.

## 89: What is the difference between a module and a script for this in top-level code?

In a module, top-level `this` is `undefined`. In a classic browser script, it is the global object (`window`). In CommonJS, top-level `this` is `module.exports`. Avoid depending on top-level `this`.

## 90: How do you export a value that changes over time?

Use `export let`. The importer sees the current value through a live binding. Exporting an object and mutating its properties is another option, but that is a different pattern.

## 91: How do you export a getter or a function to read a changing value?

Export a function that returns the current value. This is clearer than relying on live bindings, and it keeps the state change inside one module.

```js
let status = "idle";
export function getStatus() {
  return status;
}
export function setStatus(next) {
  status = next;
}
```

## 92: Why does an import of a module with side effects run only once?

Modules are evaluated once and then cached. The side effect happens at the first evaluation. Later imports only get the cached namespace, so do not put one-time setup in code that should run on every import.

## 93: How do you write a plugin system with dynamic imports?

Read a list of plugin names from config, then call `import()` on each one with a fixed base path. Validate the names first so that user input cannot pick an arbitrary file. Check that each plugin exports the shape you expect before you call it.

```js
const allowed = new Set(["csv", "xml"]);

export async function loadParser(name) {
  if (!allowed.has(name)) {
    throw new Error(`Unknown parser: ${name}`);
  }
  const mod = await import(`./parsers/${name}.js`);
  return mod.default;
}
```

## 94: What is a template literal import path and why be careful with it?

A dynamic import can use a template string, such as `import(\`./pages/${name}.js\`)`. Bundlers turn this into a set of possible files at build time. If the name comes from user input, it can reach files you did not intend to expose, so always check it against an allow list.

## 95: What is the difference between a default export and a named export for refactoring?

A named export is safer to refactor. Renaming it in the editor updates every import, and a missing import is an error at build time. A default export can be imported under any name, so renames are harder to track.

## 96: How do you use a TypeScript path alias with ESM in Node.js?

Node.js does not read `tsconfig.json` paths. Use the `imports` field in package.json with `#` prefixes, or use a build step that rewrites the paths. A tool like `tsx` also reads path aliases in development.

## 97: Why does a module import of JSON in the browser need fetch in some setups?

If the server does not send the right content type, or your environment does not support JSON import attributes, use `fetch` and `response.json()` instead. This works in all modern browsers and in Node.js 18 and later.

## 98: What is the purpose of the nomodule attribute?

`<script nomodule>` tells browsers that do not support ES modules to run that script. Older setups used it to load a separate legacy bundle. Most projects no longer need it, since all current browsers support modules.

## 99: How do you load a module from a data URL?

Use `import('data:text/javascript,export default 42')`. Browsers and Node.js allow data URLs for modules. Note that some environments block them for security reasons.

## 100: Summarize how ES modules differ from AMD and UMD.

AMD uses `define()` and loads modules asynchronously, which was useful for the browser before bundlers. UMD wraps a module so it works as a global, an AMD module or a CommonJS module. ES modules are the standard syntax, they are static, and they work in browsers and Node.js without a wrapper. AMD and UMD appear mostly in older libraries.

# Advanced Questions (101-150)

## 101: How does the ES module loading process work in phases?

The host loads the module source, parses it into a module record, links it by resolving all imports, and then evaluates it. Linking creates the bindings for all imports and exports before any code runs. Evaluation runs the modules in dependency order, and each module runs only once.

## 102: What does the linking phase do?

Linking connects the import names of each module to the export bindings of its dependencies. This is why a missing named export is an error before any code runs. It is also why hoisted function declarations work in circular graphs.

## 103: What is the module map and how is it different from require.cache?

The module map is a per-realm cache keyed by the resolved URL. It stores module records in a loading state, a linked state or an evaluated state. `require.cache` is the equivalent for CommonJS and is keyed by the resolved file path. Deleting an entry from `require.cache` lets you reload a CommonJS module, but there is no simple equivalent for ESM.

## 104: Why can't you reload an ES module by importing it again?

The module map returns the existing record, so the module does not run again. Cache-busting with a query string creates a new module, but the old one stays in memory. For hot reloading, bundlers and dev servers add their own mechanism.

## 105: How does evaluation order work with async modules?

If a module uses top-level await, its dependents wait for it. Siblings can run in parallel as long as they do not depend on the waiting module. The graph is evaluated in an order that respects dependencies, not in the order of import statements alone.

## 106: What is the risk of a slow top-level await in a shared module?

Every module that imports it waits, so one slow network call can delay the whole app. Avoid top-level await for remote calls in shared modules. Move the work into a function that the app calls at the right time, or put a timeout around it.

## 107: How does Node.js handle require(esm)?

When CommonJS calls `require()` on an ES module, Node.js loads the graph synchronously and returns the namespace object. This works only if the graph has no top-level await. If the module uses top-level await, `require()` throws `ERR_REQUIRE_ASYNC_MODULE`.

## 108: Why does require(esm) fail for some modules?

Common reasons are top-level await in the graph, a module that is still loading in a cycle, or an error during evaluation. Use `import()` in those cases, since it is async and always works.

## 109: What is the difference between the module namespace object and the module record?

The namespace object is the value JavaScript code sees, with the exports as read-only properties. The module record is an internal structure the engine keeps for linking and evaluation. Your code never reads the record directly.

## 110: Why are module namespace objects sealed?

The spec requires that you cannot add, delete or change exports from outside. This keeps the export list stable, so engines can optimize property lookup and tools can rely on the shape. Assigning to a property of a namespace object throws in strict mode.

## 111: How do Node.js ESM and CommonJS share a module instance?

They do not share a single cache. A CommonJS `require()` and an ESM `import` of the same file can produce two separate instances, unless the module is loaded through the same path and the runtime supports it. This is the root cause of many dual-package hazard bugs.

## 112: How does a package export a singleton safely across CJS and ESM?

Store the singleton on `globalThis` with a versioned symbol key, then have both builds read from there. Another approach is to make the ESM build a thin wrapper that calls the CJS build, so only one copy of the state exists. Test both entry points in CI.

```js
const key = Symbol.for("my-lib.registry.v1");
globalThis[key] ??= new Map();
export const registry = globalThis[key];
```

## 113: What is a dependency graph cycle and why can it cause memory issues?

Cycles themselves do not leak memory, because the module map keeps each module once. The problem is that cycles make module initialization order hard to reason about, and a value can be captured before it is ready. That can leave objects in a partial state that stays in use for the life of the process.

## 114: How do bundlers decide that a module has side effects?

They read the `sideEffects` field, and then analyze the code. Without a flag, they check whether top-level statements can change global state, such as assigning to `window` or calling functions that are not marked pure. Calls such as `/*#__PURE__*/` annotations tell bundlers that a call can be dropped if its result is unused.

```js
export const config = /*#__PURE__*/ createConfig({ debug: false });
```

## 115: What is scope hoisting in a bundler?

Scope hoisting merges many modules into one function scope. This removes wrapper functions and lets the minifier rename variables across modules. The result is smaller and faster to run. Bundlers can only do this safely when the import graph is static.

## 116: How do bundlers treat re-export chains?

A barrel file that re-exports dozens of modules adds more links to the graph. Good bundlers follow the chain and keep only the used exports. Older bundlers may still include all the modules, so measure bundle size after you add a barrel.

## 117: Why does tree shaking sometimes fail on a library that uses classes?

Class declarations can have static blocks and side effects in computed keys, so a bundler may keep the whole class. Using pure annotations, or splitting the class into functions, can help. Check the output with a bundle analyzer rather than guessing.

## 118: What is the purpose of the import attributes proposal beyond JSON?

The attributes mechanism lets hosts require extra information for a module. JSON and CSS are the two built-in types in browsers and Node.js. Hosts can define new types, but a host that does not know a type must reject the import, so the attribute acts as a guard.

## 119: Why must a host reject an unknown import attribute?

If a host ignored the attribute, a module could be loaded as JavaScript when the author meant a different type. That would break the security model. The spec requires an error when the attribute value is not supported.

## 120: How do source phase imports fit into the module system?

The source phase import proposal lets code get a module source object, such as a WebAssembly module, before instantiating it. It is still a proposal and depends on the host. Check the current status before using it in production.

## 121: What is the difference between an import map and a bundler alias?

An import map is read by the browser at runtime and applies to every module on the page. A bundler alias is applied at build time and is removed from the output. Import maps let you change resolution without a rebuild, but they add a request per map entry and need inline JSON.

## 122: How do you handle version conflicts for two copies of the same library in one app?

Find the duplicate with `npm ls` and use overrides or resolutions in package.json to pin one version. If both copies must stay, isolate one behind a separate entry point. Duplicates cause bugs when the library holds state or checks `instanceof`.

## 123: What is the cost of dynamic imports in terms of network requests?

Each `import()` can cause a separate request for the chunk and each dependency. The browser can run these in parallel, but too many small chunks add latency. Group related modules into one chunk, and use `modulepreload` for chunks you know you will need soon.

## 124: How does the browser handle a failed dynamic import?

The promise from `import()` rejects with a `TypeError` when the network request fails or the module cannot be parsed. Catch the error and show a fallback. Some browsers also cache the failure, so a retry may need a cache-busting URL.

```js
async function loadChart() {
  try {
    return await import("./chart.js");
  } catch (error) {
    console.error("Chart failed to load", error);
    return null;
  }
}
```

## 125: How do you detect a stale chunk after a deploy?

Old clients may request a chunk name that no longer exists on the server. The import rejects with a network error. Catch that rejection and reload the page or ask the user to refresh. Using content hashes in chunk names makes the problem visible and easy to handle.

## 126: How do you design a library so that tree shaking works for consumers?

Use named exports, avoid side effects at module top level, mark the `sideEffects` field, and keep one function per file where practical. Ship an ES module build alongside any CommonJS build. Check the result by bundling a small app that imports one function and reading the output.

## 127: Why is a default export of an object literal hard to tree shake?

The bundler sees one object with many properties. If any part of the object is used, it may keep all of it, depending on the bundler. Named exports for each function let the bundler drop unused ones more reliably.

## 128: What is the cost of exporting a mutable object from a module?

Any file can change it, so the bundler and the reader cannot assume its value stays the same. It also makes testing harder, because tests share the same state across runs. Freeze the object or export functions that read it.

## 129: How do you structure a large app to avoid import cycles?

Use layers. Lower layers, such as utilities and types, import nothing from above. Higher layers, such as features and pages, import the lower ones. Enforce this with a lint rule such as `eslint-plugin-import` with `import/no-cycle`, or a dependency rule in the build tool.

## 130: What does the import/no-cycle rule check?

It walks the import graph and reports any path that leads back to the same file. Set a depth limit if the default is too slow for a large project. Fix the reported cycles, or disable the rule only for a known and documented case.

## 131: How do you handle environment-specific modules?

Use `exports` conditions, import maps for the browser, or a build-time alias. Keep the shared interface in one file and point each environment to its own implementation. Avoid `if (typeof window)` checks spread across the code, since they hide the dependency.

## 132: How does Node.js choose between the import and require conditions?

The condition depends on how the package is loaded. An `import` statement or `import()` uses the `import` condition. A `require()` call uses `require`. Both use the `node` and `default` conditions if they are listed. The first matching key in the object wins.

## 133: What is the effect of the "development" and "production" conditions?

Bundlers and some runtimes can pick builds based on these conditions. A React package, for example, can ship a larger development build with warnings and a smaller production build. Set `NODE_ENV` or the bundler mode so that the right condition is selected.

## 134: What is a subpath pattern in exports?

A pattern such as `"./features/*": "./dist/features/*.js"` maps many paths at once. The `*` matches the part of the path that the consumer types. It lets a package expose a whole folder without listing every file.

```json
{
  "exports": {
    "./features/*": "./dist/features/*.js"
  }
}
```

## 135: How do you ship TypeScript types with an ESM package?

Add a `types` condition inside each `exports` entry, listed first. TypeScript reads the conditions in order, so the types must come before the JavaScript file.

```json
{
  "exports": {
    ".": {
      "types": "./dist/index.d.ts",
      "import": "./dist/index.js",
      "require": "./dist/index.cjs"
    }
  }
}
```

## 136: What is the risk of a package that supports both ESM and CJS with different default exports?

Consumers see different shapes depending on the entry they load. A default export in ESM may be the `module.exports` object in CJS. Keep the public API the same in both builds, and add named exports so both sides can use the same names.

## 137: How does the Node.js module.register API affect startup performance?

Loader hooks add work for each module resolution and load. Keep hooks small, cache results, and avoid network calls. Measure startup time before and after you add a hook, since every import passes through it.

## 138: What is the role of --experimental-default-type in Node.js?

It sets the default module type for `.js` files that do not have a `package.json` with a `type` field. Flags like this are a way to test a future default, but they can change. Do not rely on them in shared code.

## 139: How does Node.js handle ESM errors that happen during evaluation?

The module is marked as errored, and any later import of that module throws the same error again. This is different from CommonJS, where a failed `require()` can be retried after the cache entry is removed.

## 140: Why does an import of a module that throws in evaluation fail again on a second import?

The module record keeps the error state. The second import gets the stored error instead of running the code again. To retry, you need a new URL, such as a query string, or you need to restart the process.

## 141: What is the difference between load errors and evaluation errors?

A load error happens when the file cannot be fetched or parsed. An evaluation error happens when the top-level code throws. Both stop the graph, but load errors happen earlier, before any code runs.

## 142: How do you write a module that exposes a stable public API across major versions?

Export a single entry point, add deprecation wrappers for old names, and avoid changing the shape of default exports. Use `exports` to hide internals. Publish breaking changes as a new major version and keep the old one working for a while.

## 143: What is the difference between a default export and module.exports = for a CJS wrapper?

`module.exports = fn` makes the whole value the default export when an ESM file imports it. `exports.fn = fn` creates a named export that Node.js can detect. For an ESM-friendly CJS package, put the named exports on `exports`, and avoid replacing `module.exports` when possible.

## 144: How do you test that a package works in both module systems?

Write one test script that loads the package with `require()` and another that uses `import`. Run both in CI against the built output, not the source. Check that the objects are the same instance when you need a singleton.

```js
// test-esm.mjs
import { version } from "my-lib";
console.log(version);
```

```js
// test-cjs.cjs
const { version } = require("my-lib");
console.log(version);
```

## 145: What is the security concern with import() and user-controlled specifiers?

A user can make the server or browser load any module that the resolver can reach. In Node.js, that can load code from the file system. Never pass raw input to `import()`. Use an allow list of names, as shown in the plugin answer above.

## 146: How do you protect against prototype pollution when you merge imported config objects?

Do not merge into plain objects with untrusted keys. Skip `__proto__`, `constructor` and `prototype`, or use `Object.create(null)` as the target. Freeze the config after loading so later code cannot change it.

## 147: How do you lazy load a heavy library in a way that keeps the bundle small?

Import the library inside the function that uses it, and make sure the library itself supports tree shaking. Import only the functions you need, rather than the whole package. Check the bundle size with an analyzer after each change.

```js
async function formatCurrency(value) {
  const { formatCurrency: format } = await import("./money-format.js");
  return format(value);
}
```

## 148: How do you design an ESM package that can be used from a CDN without a build step?

Ship a single file that has no bare imports, or add an import map that the consumer copies. Keep dependencies bundled or point them at fixed URLs. Test the file in a browser with a plain `<script type="module">` tag.

## 149: How would you migrate a CommonJS app to ES modules in a large codebase?

Start with leaf modules that have no dependencies. Add `"type": "module"` only when the whole package is ready, or use `.mjs` for new files. Replace `require()` with `import`, update `__dirname` uses, run the tests after each batch, and keep CommonJS entry points until consumers are moved.

## 150: How would you debug a module graph that loads the wrong version of a package?

Print the resolved path of the module with `import.meta.resolve` in ESM or `require.resolve` in CJS. Check the `exports` conditions for the entry point that was chosen. Use `npm ls` to find duplicate installs, then compare the module URLs in the browser devtools or Node.js error stack.

```js
console.log(import.meta.resolve("my-lib"));
```
