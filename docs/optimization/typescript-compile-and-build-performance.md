# TypeScript Compile and Build Performance Interview Questions and Answers

_Last updated: December 7, 2026_

This file has 150 questions about making TypeScript compile and build faster: 50 easy, 50 moderate and 50 advanced. The answers target TypeScript 5.x and the `tsc` compiler, with notes on the native Go port (TypeScript 7, previewed as `tsgo`), transpilers such as esbuild and SWC, and Node.js type stripping. Code examples use JSON for config and JavaScript or TypeScript where code is needed.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: Why does TypeScript compile time matter for a web team?](#1-why-does-typescript-compile-time-matter-for-a-web-team)
- [2: What does the tsc compiler do, step by step?](#2-what-does-the-tsc-compiler-do-step-by-step)
- [3: What is the difference between type checking and transpiling?](#3-what-is-the-difference-between-type-checking-and-transpiling)
- [4: How do you measure where the time goes in a tsc run?](#4-how-do-you-measure-where-the-time-goes-in-a-tsc-run)
- [5: What does skipLibCheck do, and when should you turn it on?](#5-what-does-skiplibcheck-do-and-when-should-you-turn-it-on)
- [6: What does the include option do, and why should you narrow it?](#6-what-does-the-include-option-do-and-why-should-you-narrow-it)
- [7: What does the incremental option do?](#7-what-does-the-incremental-option-do)
- [8: Where should the tsbuildinfo file live?](#8-where-should-the-tsbuildinfo-file-live)
- [9: What is the types option in tsconfig?](#9-what-is-the-types-option-in-tsconfig)
- [10: Does isolatedModules make tsc faster?](#10-does-isolatedmodules-make-tsc-faster)
- [11: What does noEmit do, and when is it useful?](#11-what-does-noemit-do-and-when-is-it-useful)
- [12: What is watch mode, and why is it faster than repeated runs?](#12-what-is-watch-mode-and-why-is-it-faster-than-repeated-runs)
- [13: How does the lib option affect compile time?](#13-how-does-the-lib-option-affect-compile-time)
- [14: Does the target option change how long tsc takes?](#14-does-the-target-option-change-how-long-tsc-takes)
- [15: How can you find out which files tsc is reading?](#15-how-can-you-find-out-which-files-tsc-is-reading)
- [16: What does tsc -b do?](#16-what-does-tsc--b-do)
- [17: What does the composite option require?](#17-what-does-the-composite-option-require)
- [18: Why does declaration emit take extra time?](#18-why-does-declaration-emit-take-extra-time)
- [19: What is type stripping in Node.js?](#19-what-is-type-stripping-in-nodejs)
- [20: Why is ts-node slow, and what do people use instead?](#20-why-is-ts-node-slow-and-what-do-people-use-instead)
- [21: How do you give tsc more memory on a large project?](#21-how-do-you-give-tsc-more-memory-on-a-large-project)
- [22: Why keep the bundler build and the type check as separate steps?](#22-why-keep-the-bundler-build-and-the-type-check-as-separate-steps)
- [23: What is esbuild, and why is it fast?](#23-what-is-esbuild-and-why-is-it-fast)
- [24: What does maxNodeModuleJsDepth control?](#24-what-does-maxnodemodulejsdepth-control)
- [25: What is the first thing to do when tsc feels slow?](#25-what-is-the-first-thing-to-do-when-tsc-feels-slow)
- [26: What does the files option do compared with include?](#26-what-does-the-files-option-do-compared-with-include)
- [27: What is the difference between the build output folder and source folder for tsc speed?](#27-what-is-the-difference-between-the-build-output-folder-and-source-folder-for-tsc-speed)
- [28: Should you run tsc in every editor save or only in CI?](#28-should-you-run-tsc-in-every-editor-save-or-only-in-ci)
- [29: What is a .tsbuildinfo file, and can you delete it?](#29-what-is-a-tsbuildinfo-file-and-can-you-delete-it)
- [30: What is the difference between tsc and the TypeScript language service?](#30-what-is-the-difference-between-tsc-and-the-typescript-language-service)
- [31: How does the exclude option help build speed?](#31-how-does-the-exclude-option-help-build-speed)
- [32: What is the paths option, and does it affect build speed?](#32-what-is-the-paths-option-and-does-it-affect-build-speed)
- [33: What is a tsconfig extends chain?](#33-what-is-a-tsconfig-extends-chain)
- [34: Why does moduleResolution matter for speed?](#34-why-does-moduleresolution-matter-for-speed)
- [35: Can you skip type checking entirely in a dev server?](#35-can-you-skip-type-checking-entirely-in-a-dev-server)
- [36: What does skipDefaultLibCheck do?](#36-what-does-skipdefaultlibcheck-do)
- [37: What is the typical effect of turning on incremental in CI?](#37-what-is-the-typical-effect-of-turning-on-incremental-in-ci)
- [38: What does a clean build mean for tsc -b?](#38-what-does-a-clean-build-mean-for-tsc--b)
- [39: What is the difference between declaration and declarationMap?](#39-what-is-the-difference-between-declaration-and-declarationmap)
- [40: What is the Node.js built-in test runner's relation to TypeScript speed?](#40-what-is-the-nodejs-built-in-test-runners-relation-to-typescript-speed)
- [41: Why does a large number of small files slow down the build?](#41-why-does-a-large-number-of-small-files-slow-down-the-build)
- [42: What is the typical cost of comments and JSDoc in tsc?](#42-what-is-the-typical-cost-of-comments-and-jsdoc-in-tsc)
- [43: How does the build cache of a bundler differ from tsc incremental?](#43-how-does-the-build-cache-of-a-bundler-differ-from-tsc-incremental)
- [44: What is the effect of a large generated file in the program?](#44-what-is-the-effect-of-a-large-generated-file-in-the-program)
- [45: What is the use of the --diagnostics flag?](#45-what-is-the-use-of-the---diagnostics-flag)
- [46: Why should you pin the TypeScript version for CI builds?](#46-why-should-you-pin-the-typescript-version-for-ci-builds)
- [47: What is a typical quick win for a monorepo build?](#47-what-is-a-typical-quick-win-for-a-monorepo-build)
- [48: How does the tsc command handle a missing output folder?](#48-how-does-the-tsc-command-handle-a-missing-output-folder)
- [49: What does forceConsistentCasingInFileNames do?](#49-what-does-forceconsistentcasinginfilenames-do)
- [50: What is the simplest way to keep builds fast over time?](#50-what-is-the-simplest-way-to-keep-builds-fast-over-time)

### Moderate Questions (51-100)

- [51: How do you set up project references in a monorepo?](#51-how-do-you-set-up-project-references-in-a-monorepo)
- [52: Why does a referenced package need its own declaration output?](#52-why-does-a-referenced-package-need-its-own-declaration-output)
- [53: How does tsc -b differ from plain incremental?](#53-how-does-tsc--b-differ-from-plain-incremental)
- [54: Why keep a separate tsconfig for the production build?](#54-why-keep-a-separate-tsconfig-for-the-production-build)
- [55: When should a project emit JavaScript with tsc and when should it use a bundler?](#55-when-should-a-project-emit-javascript-with-tsc-and-when-should-it-use-a-bundler)
- [56: How do isolatedModules and esbuild work together?](#56-how-do-isolatedmodules-and-esbuild-work-together)
- [57: What does verbatimModuleSyntax change for transpilers?](#57-what-does-verbatimmodulesyntax-change-for-transpilers)
- [58: How does import type help the build?](#58-how-does-import-type-help-the-build)
- [59: Why are const enums a problem for fast transpilers?](#59-why-are-const-enums-a-problem-for-fast-transpilers)
- [60: How do barrel files affect build cost?](#60-how-do-barrel-files-affect-build-cost)
- [61: How do path aliases work with bundlers and tsc?](#61-how-do-path-aliases-work-with-bundlers-and-tsc)
- [62: How do you run a Vite app with type checking?](#62-how-do-you-run-a-vite-app-with-type-checking)
- [63: How do you keep webpack builds fast with TypeScript?](#63-how-do-you-keep-webpack-builds-fast-with-typescript)
- [64: What are the trade-offs of SWC and Babel for TypeScript?](#64-what-are-the-trade-offs-of-swc-and-babel-for-typescript)
- [65: What does transpileOnly mean in ts-loader?](#65-what-does-transpileonly-mean-in-ts-loader)
- [66: Do Vitest and Jest type check your test files?](#66-do-vitest-and-jest-type-check-your-test-files)
- [67: Why can typed linting make a TypeScript build slow?](#67-why-can-typed-linting-make-a-typescript-build-slow)
- [68: How do you cache tsbuildinfo in CI?](#68-how-do-you-cache-tsbuildinfo-in-ci)
- [69: When is declaration output worth its cost?](#69-when-is-declaration-output-worth-its-cost)
- [70: What makes a type slow for the compiler?](#70-what-makes-a-type-slow-for-the-compiler)
- [71: Why are interfaces often faster than type aliases for object shapes?](#71-why-are-interfaces-often-faster-than-type-aliases-for-object-shapes)
- [72: What does the error "union type that is too complex to represent" mean?](#72-what-does-the-error-union-type-that-is-too-complex-to-represent-mean)
- [73: What does "Type instantiation is excessively deep" tell you?](#73-what-does-type-instantiation-is-excessively-deep-tell-you)
- [74: How do large generated string unions affect checks?](#74-how-do-large-generated-string-unions-affect-checks)
- [75: Why does an explicit return type on exported functions help?](#75-why-does-an-explicit-return-type-on-exported-functions-help)
- [76: How do explicit types on exports cut declaration emit time?](#76-how-do-explicit-types-on-exports-cut-declaration-emit-time)
- [77: Why can Record with a huge key set be slow?](#77-why-can-record-with-a-huge-key-set-be-slow)
- [78: How do schema libraries like Zod affect type check time?](#78-how-do-schema-libraries-like-zod-affect-type-check-time)
- [79: Why does type-level test code slow the build?](#79-why-does-type-level-test-code-slow-the-build)
- [80: How do you generate a trace for a slow type check?](#80-how-do-you-generate-a-trace-for-a-slow-type-check)
- [81: How do you read a trace file?](#81-how-do-you-read-a-trace-file)
- [82: What does --generateCpuProfile give you?](#82-what-does---generatecpuprofile-give-you)
- [83: How do you check whether tsc is running out of memory?](#83-how-do-you-check-whether-tsc-is-running-out-of-memory)
- [84: What does assumeChangesOnlyAffectDirectDependencies do?](#84-what-does-assumechangesonlyaffectdirectdependencies-do)
- [85: How do you see which projects a tsc -b run rebuilds?](#85-how-do-you-see-which-projects-a-tsc--b-run-rebuilds)
- [86: Should skipLibCheck be on for apps and for libraries?](#86-should-skiplibcheck-be-on-for-apps-and-for-libraries)
- [87: What does disableSourceOfProjectReferenceRedirect do in the editor?](#87-what-does-disablesourceofprojectreferenceredirect-do-in-the-editor)
- [88: How do large files slow down the editor?](#88-how-do-large-files-slow-down-the-editor)
- [89: Can an editor plugin slow the TypeScript server?](#89-can-an-editor-plugin-slow-the-typescript-server)
- [90: What does erasableSyntaxOnly check?](#90-what-does-erasablesyntaxonly-check)
- [91: Why do enums need special care with Node type stripping?](#91-why-do-enums-need-special-care-with-node-type-stripping)
- [92: How do import paths work with Node type stripping?](#92-how-do-import-paths-work-with-node-type-stripping)
- [93: How do you compare build speed fairly between tools?](#93-how-do-you-compare-build-speed-fairly-between-tools)
- [94: When do project references make a monorepo slower?](#94-when-do-project-references-make-a-monorepo-slower)
- [95: How do type-only imports affect the bundle size?](#95-how-do-type-only-imports-affect-the-bundle-size)
- [96: What is the cost of source maps in a build?](#96-what-is-the-cost-of-source-maps-in-a-build)
- [97: Should declarationMap and sourceMap be on in dev?](#97-should-declarationmap-and-sourcemap-be-on-in-dev)
- [98: Does removeComments speed up the build?](#98-does-removecomments-speed-up-the-build)
- [99: Does strict mode make tsc slower?](#99-does-strict-mode-make-tsc-slower)
- [100: How would you diagnose a build that became slow after an upgrade?](#100-how-would-you-diagnose-a-build-that-became-slow-after-an-upgrade)

### Advanced Questions (101-150)

- [101: How does the compiler avoid rechecking the same type many times?](#101-how-does-the-compiler-avoid-rechecking-the-same-type-many-times)
- [102: What do the Types and Instantiations numbers in --extendedDiagnostics mean?](#102-what-do-the-types-and-instantiations-numbers-in---extendeddiagnostics-mean)
- [103: What is the difference between program creation time and check time?](#103-what-is-the-difference-between-program-creation-time-and-check-time)
- [104: How does watch mode reuse the program between edits?](#104-how-does-watch-mode-reuse-the-program-between-edits)
- [105: Why does module resolution have a cache?](#105-why-does-module-resolution-have-a-cache)
- [106: How do project references change the incremental build graph?](#106-how-do-project-references-change-the-incremental-build-graph)
- [107: How does tsc -b decide that a project is up to date?](#107-how-does-tsc--b-decide-that-a-project-is-up-to-date)
- [108: Why does changing one widely imported type rebuild so much?](#108-why-does-changing-one-widely-imported-type-rebuild-so-much)
- [109: How would you design shared types to keep rebuilds small?](#109-how-would-you-design-shared-types-to-keep-rebuilds-small)
- [110: What is the risk of assumeChangesOnlyAffectDirectDependencies?](#110-what-is-the-risk-of-assumechangesonlyaffectdirectdependencies)
- [111: What does the native Go port of TypeScript change?](#111-what-does-the-native-go-port-of-typescript-change)
- [112: How do you try the native compiler today?](#112-how-do-you-try-the-native-compiler-today)
- [113: Does the native compiler support the same API as the JavaScript one?](#113-does-the-native-compiler-support-the-same-api-as-the-javascript-one)
- [114: What should you check before moving a large repo to the native compiler?](#114-what-should-you-check-before-moving-a-large-repo-to-the-native-compiler)
- [115: When would the native compiler not speed up a build much?](#115-when-would-the-native-compiler-not-speed-up-a-build-much)
- [116: Why does esbuild not support emitDecoratorMetadata?](#116-why-does-esbuild-not-support-emitdecoratormetadata)
- [117: How does SWC handle decorators and metadata?](#117-how-does-swc-handle-decorators-and-metadata)
- [118: What does isolatedDeclarations do for build speed?](#118-what-does-isolateddeclarations-do-for-build-speed)
- [119: How would you design a build pipeline with fast emit and separate checks?](#119-how-would-you-design-a-build-pipeline-with-fast-emit-and-separate-checks)
- [120: How do library bundlers handle declaration files?](#120-how-do-library-bundlers-handle-declaration-files)
- [121: How do barrel files affect tree shaking?](#121-how-do-barrel-files-affect-tree-shaking)
- [122: Why does sideEffects in package.json matter for builds?](#122-why-does-sideeffects-in-packagejson-matter-for-builds)
- [123: How do module format and target choices affect compile cost?](#123-how-do-module-format-and-target-choices-affect-compile-cost)
- [124: How do you design a CI cache key for TypeScript builds?](#124-how-do-you-design-a-ci-cache-key-for-typescript-builds)
- [125: How do task runners help TypeScript builds scale?](#125-how-do-task-runners-help-typescript-builds-scale)
- [126: How do you find a memory leak in a long tsc watch session?](#126-how-do-you-find-a-memory-leak-in-a-long-tsc-watch-session)
- [127: How do you protect type-level performance from regressions?](#127-how-do-you-protect-type-level-performance-from-regressions)
- [128: What does expectTypeOf cost in a test suite?](#128-what-does-expecttypeof-cost-in-a-test-suite)
- [129: How do you use @typescript/analyze-trace in a regression hunt?](#129-how-do-you-use-typescriptanalyze-trace-in-a-regression-hunt)
- [130: What editor setting helps when the TypeScript server uses too much memory?](#130-what-editor-setting-helps-when-the-typescript-server-uses-too-much-memory)
- [131: What does disableReferencedProjectLoad do in a large monorepo?](#131-what-does-disablereferencedprojectload-do-in-a-large-monorepo)
- [132: Why do circular imports slow down checks?](#132-why-do-circular-imports-slow-down-checks)
- [133: What is the solution-style tsconfig pattern?](#133-what-is-the-solution-style-tsconfig-pattern)
- [134: What are the trade-offs of paths aliases with project references?](#134-what-are-the-trade-offs-of-paths-aliases-with-project-references)
- [135: How does the number of files scale the build?](#135-how-does-the-number-of-files-scale-the-build)
- [136: What causes a generic type to explode in size?](#136-what-causes-a-generic-type-to-explode-in-size)
- [137: Why are template literal types a performance risk?](#137-why-are-template-literal-types-a-performance-risk)
- [138: Why can recursive JSON or DeepPartial types be slow?](#138-why-can-recursive-json-or-deeppartial-types-be-slow)
- [139: How do you keep declaration output from bloating?](#139-how-do-you-keep-declaration-output-from-bloating)
- [140: Why can a large switch over a string union slow the check?](#140-why-can-a-large-switch-over-a-string-union-slow-the-check)
- [141: What does a slow full build with a fast incremental build tell you?](#141-what-does-a-slow-full-build-with-a-fast-incremental-build-tell-you)
- [142: Scenario: a monorepo full build took 12 minutes. How do you bring it down?](#142-scenario-a-monorepo-full-build-took-12-minutes-how-do-you-bring-it-down)
- [143: Scenario: the editor freezes on one generated file. What do you do?](#143-scenario-the-editor-freezes-on-one-generated-file-what-do-you-do)
- [144: Scenario: CI type checks slowed after adding a schema library. What now?](#144-scenario-ci-type-checks-slowed-after-adding-a-schema-library-what-now)
- [145: Scenario: should a Node.js service run .ts files directly with type stripping in production?](#145-scenario-should-a-nodejs-service-run-ts-files-directly-with-type-stripping-in-production)
- [146: Scenario: how do you choose between tsc, esbuild, SWC and the native compiler for a library?](#146-scenario-how-do-you-choose-between-tsc-esbuild-swc-and-the-native-compiler-for-a-library)
- [147: Scenario: how do you set a performance budget for TypeScript builds?](#147-scenario-how-do-you-set-a-performance-budget-for-typescript-builds)
- [148: Scenario: a dependency upgrade made every build slower. What is your plan?](#148-scenario-a-dependency-upgrade-made-every-build-slower-what-is-your-plan)
- [149: Scenario: the team wants the fastest possible local feedback. What setup do you recommend?](#149-scenario-the-team-wants-the-fastest-possible-local-feedback-what-setup-do-you-recommend)
- [150: What is your first 30-minute plan for a slow TypeScript build on an old codebase?](#150-what-is-your-first-30-minute-plan-for-a-slow-typescript-build-on-an-old-codebase)

---

# Easy Questions (1-50)

## 1: Why does TypeScript compile time matter for a web team?

Slow type checks and builds make every edit, test run and CI job wait longer. A large codebase can take minutes for a full check, which slows down local feedback and costs CI minutes. Fast builds also make it cheaper to keep developers in a tight edit and test loop.

## 2: What does the tsc compiler do, step by step?

For each program, `tsc` parses source files into syntax trees, binds symbols, checks types, and then emits JavaScript and optional declaration files. Parsing and binding are quick. Checking is usually the biggest cost in a large codebase, and emitting depends on the target and on whether source maps or declarations are on.

## 3: What is the difference between type checking and transpiling?

Type checking reads the code and reports type errors, but it does not have to produce output. Transpiling only removes type annotations and converts syntax to a target format, with no type analysis. Tools like esbuild and SWC transpile very quickly because they skip the checking step.

## 4: How do you measure where the time goes in a tsc run?

Run `tsc` with the `--extendedDiagnostics` flag. It prints timing for each phase, memory use, and counts of files, types and instantiations. Wrap the command with `time` to get the wall clock total.

```bash
npx tsc -p tsconfig.json --extendedDiagnostics
time npx tsc -p tsconfig.json --noEmit
```

## 5: What does skipLibCheck do, and when should you turn it on?

`skipLibCheck` tells the compiler to skip type checking of all `.d.ts` declaration files. Most of the time those files come from `node_modules` and are already correct, so the check is wasted work. The trade-off is that real errors inside declaration files are hidden, including mistakes in your own `.d.ts` files.

```json
{
  "compilerOptions": {
    "skipLibCheck": true
  }
}
```

## 6: What does the include option do, and why should you narrow it?

`include` sets the glob patterns for files the project pulls in. If it matches build output, generated folders or large fixtures, `tsc` checks them too and wastes time. A tight `include` plus an `exclude` for test fixtures and build folders keeps the file list small.

## 7: What does the incremental option do?

With `incremental` set to true, `tsc` saves a `.tsbuildinfo` file after each run. The next run reads that file and skips work for files that have not changed. This can cut repeat runs from minutes to seconds in a large project.

```json
{
  "compilerOptions": {
    "incremental": true,
    "tsBuildInfoFile": "./.cache/tsconfig.tsbuildinfo"
  }
}
```

## 8: Where should the tsbuildinfo file live?

Put it in a cache folder such as `.cache/` or `node_modules/.cache/`, and add that folder to `.gitignore`. Committing it causes merge conflicts and does not help anyone else, because the file depends on the local compiler version and file paths.

## 9: What is the types option in tsconfig?

By default, `tsc` includes every package under `node_modules/@types` in the program. The `types` option lists only the packages you need, for example `["node"]`. This cuts the number of files the compiler reads and keeps the set of global types predictable.

```json
{
  "compilerOptions": {
    "types": ["node"]
  }
}
```

## 10: Does isolatedModules make tsc faster?

No, the flag does not make `tsc` run faster by itself. It makes the compiler report code that cannot be transpiled one file at a time, such as re-exporting a type without the `type` keyword. Its real value is that it lets fast transpilers like esbuild or SWC handle your code safely.

## 11: What does noEmit do, and when is it useful?

`noEmit` runs the type checker but writes no output files. It is useful in a CI job or editor check when a bundler such as Vite or esbuild already produces the JavaScript. The check still reports every type error.

```bash
npx tsc --noEmit -p tsconfig.json
```

## 12: What is watch mode, and why is it faster than repeated runs?

Running `tsc --watch` keeps the program in memory and reruns only the parts affected by a file change. A fresh run has to read and check everything again. Watch mode is the common choice for local development when the editor is not enough.

## 13: How does the lib option affect compile time?

The `lib` option decides which built-in type declaration files get loaded, such as the DOM typings or specific ECMAScript versions. The DOM typings are large, so a Node.js server that does not need them can drop `dom` from the list. Fewer declaration files means less parsing and checking.

```json
{
  "compilerOptions": {
    "lib": ["ES2022"]
  }
}
```

## 14: Does the target option change how long tsc takes?

The target mostly affects the emitted syntax and the default `lib` list. Lower targets mean more code is rewritten during emit, which adds some work. The effect on checking time is usually small, so the bigger wins come from `include`, `types` and `skipLibCheck`.

## 15: How can you find out which files tsc is reading?

Use `--listFiles` to print every file in the program, or `--explainFiles` to show why each file was included. Both are useful when a project is slow and you suspect a stray file or a large dependency is being pulled in.

```bash
npx tsc -p tsconfig.json --explainFiles | head -50
```

## 16: What does tsc -b do?

The `-b` flag runs `tsc` in build mode. It reads project references, builds the referenced projects in dependency order, and skips projects that are already up to date. It is the standard way to build a monorepo that is split into several TypeScript projects.

## 17: What does the composite option require?

`composite` marks a project as one that can be referenced by other projects. It turns on `declaration` and requires that every input file is matched by `include` or `files`. Referenced projects then build separately, so a change in one package does not force a full check of the whole repo.

## 18: Why does declaration emit take extra time?

With `declaration` enabled, `tsc` writes a `.d.ts` file for each source file. The compiler has to work out the exported types for every file, which adds time. Turn it on only for code that other packages consume, not for internal app code.

## 19: What is type stripping in Node.js?

Type stripping lets Node.js run `.ts` files by removing the type annotations before execution. Node does not check the types, so it is fast and needs no build step. It is on by default in recent Node.js versions, and the code must use syntax that can be erased without changing runtime behavior.

## 20: Why is ts-node slow, and what do people use instead?

`ts-node` type checks each file by default, which makes start-up slow. Setting `transpileOnly` in the `ts-node` options skips the checks, and tools like `tsx`, which use esbuild, start faster still. Run a separate `tsc --noEmit` in CI to keep type safety.

```json
{
  "ts-node": {
    "transpileOnly": true
  }
}
```

## 21: How do you give tsc more memory on a large project?

Set `NODE_OPTIONS` with a larger old space size, for example `--max-old-space-size=8192`. This helps when `tsc` runs out of heap on a very large project. Raising the limit is a fix for the symptom, so also check `include` and the number of files pulled in.

```bash
NODE_OPTIONS=--max-old-space-size=8192 npx tsc -p tsconfig.json
```

## 22: Why keep the bundler build and the type check as separate steps?

A bundler like Vite or esbuild only needs to turn source into JavaScript, which it does quickly. A type checker walks the whole program and is slower. Running them as two steps lets the bundle start fast, and the type check runs in parallel in CI or in a separate editor process.

## 23: What is esbuild, and why is it fast?

esbuild is a bundler and transpiler written in Go. It parses and emits code in parallel across CPU cores and does not check types. That makes it far faster than `tsc` for producing JavaScript, but it means you still need `tsc --noEmit` for type safety.

## 24: What does maxNodeModuleJsDepth control?

It sets how deep the compiler goes into JavaScript files inside `node_modules` when `allowJs` is on. The default is 0, which skips them. Raising it makes the compiler read more of the dependency tree, which can slow down the check a lot.

## 25: What is the first thing to do when tsc feels slow?

Measure first with `--extendedDiagnostics`, then turn on `incremental`, narrow `include`, set `types` and `lib`, and check whether `skipLibCheck` is on. These changes are cheap to make and often give the biggest win. Deeper fixes, like project references or slow types, come after the numbers show where the time goes.

## 26: What does the files option do compared with include?

`files` lists exact file paths, and the compiler reads only those files plus whatever they import. `include` uses glob patterns and adds every match. An explicit `files` list is handy for small scripts or test setups, but in a large project it is easy to miss files, so `include` is more common.

## 27: What is the difference between the build output folder and source folder for tsc speed?

The compiler reads and checks files under the source folders you list. If build output such as `dist/` ends up in `include`, the compiler reads generated `.d.ts` files it should not read. Keep `outDir` out of `include` and add it to `exclude`.

## 28: Should you run tsc in every editor save or only in CI?

Editors use the TypeScript language service, which checks files on demand, so you do not need to run a full `tsc` on each save. A full `tsc --noEmit` belongs in CI or a pre-push check. Running it constantly on large projects slows machines down without much benefit.

## 29: What is a .tsbuildinfo file, and can you delete it?

It is a cache file that stores what the compiler learned about the last build, such as file hashes and types. You can delete it at any time, and the next build will be a full build. Deleting it is a good first step when an incremental build seems stale.

## 30: What is the difference between tsc and the TypeScript language service?

`tsc` is a command line tool that compiles a whole project once. The language service runs inside editors such as VS Code and answers questions for one file at a time, like autocomplete and hover types. Editor slowness often comes from the language service, which is why settings like excluding folders in the editor also matter.

## 31: How does the exclude option help build speed?

`exclude` removes matched files from the program, but only from the initial file list. Files that are imported by other files are still read. Use `exclude` for folders that should never be part of the project, such as test fixtures or generated code.

## 32: What is the paths option, and does it affect build speed?

`paths` maps import names to file locations so the compiler can resolve them. It is a resolution setting, and it does not make the build faster. Used badly, it can make resolution work harder, so keep the list short.

## 33: What is a tsconfig extends chain?

A tsconfig can use `extends` to inherit settings from a base file. Shared base configs keep settings consistent across packages. The compiler merges the chain, so a complex chain is harder to reason about when a build is slow.

## 34: Why does moduleResolution matter for speed?

The module resolution strategy decides how the compiler finds files for each import. A strategy that walks many folders for every import adds lookup time in a big project. Modern projects usually use `bundler` or `nodenext`, which match how the runtime or bundler resolves modules.

## 35: Can you skip type checking entirely in a dev server?

Yes, most dev servers such as Vite transpile TypeScript without checking types. That is why dev start-up is fast. The cost is that type errors show up later, in the editor or in CI, so the type check still needs to run somewhere.

## 36: What does skipDefaultLibCheck do?

It skips type checking of the default library declaration files, such as the built-in lib typings. It is narrower than `skipLibCheck`, which skips all declaration files. Use it when you only want to skip the built-in typings and still check your own `.d.ts` files.

## 37: What is the typical effect of turning on incremental in CI?

In CI, a fresh checkout has no `.tsbuildinfo` file, so the first run is a full build. Caching the cache folder between CI runs lets later builds reuse it. Without a cache, `incremental` adds a little overhead and does not help.

## 38: What does a clean build mean for tsc -b?

`tsc -b --clean` removes the outputs of the referenced projects. A forced build with `--force` rebuilds everything even if the outputs look current. Use these when a build is stuck or when you need to confirm a clean state, not as a normal step.

## 39: What is the difference between declaration and declarationMap?

`declaration` writes `.d.ts` files, and `declarationMap` writes maps that connect those files back to the source for editors. The map files add extra output and work during emit. Turn on `declarationMap` only when the package needs it for go-to-definition in consumers.

## 40: What is the Node.js built-in test runner's relation to TypeScript speed?

The built-in test runner can run TypeScript test files through type stripping, which skips the compile step during the test run. This is faster to start than a full compile. Type errors still need a separate `tsc --noEmit` check.

## 41: Why does a large number of small files slow down the build?

Each file has overhead for reading, parsing, binding and tracking dependencies. Thousands of tiny files cost more than fewer medium-sized files with the same code. Splitting code is still fine, but very fine splits add cost in large projects.

## 42: What is the typical cost of comments and JSDoc in tsc?

Comments are parsed but they have little effect on checking time. JSDoc types matter more when `checkJs` is on, because the compiler then checks JavaScript files with JSDoc annotations. Most of the cost comes from the amount of code, not from the text of comments.

## 43: How does the build cache of a bundler differ from tsc incremental?

A bundler cache, such as the one in Vite or webpack, stores transformed modules so that unchanged modules are not rebuilt. The `tsc` incremental file stores type checking results. They are separate caches, and each one speeds up a different step.

## 44: What is the effect of a large generated file in the program?

A generated file with huge type declarations or many literal types can take a long time to check. Generated code such as GraphQL types or route maps may grow with the project. Exclude generated output that is not used, or split large generated files into smaller modules.

## 45: What is the use of the --diagnostics flag?

`--diagnostics` prints a short summary of timing and counts, which is less detailed than `--extendedDiagnostics`. It is a quick check after a change. For a deep look at one slow phase, use the extended version or a trace.

## 46: Why should you pin the TypeScript version for CI builds?

Each TypeScript release can change checking speed and results. Pinning the version in `package.json` makes builds repeatable and makes it easy to compare timing before and after an upgrade. Floating versions can make a slow build look like a code problem when it is a compiler change.

## 47: What is a typical quick win for a monorepo build?

Run builds only for packages that changed, using the monorepo tool or a task runner, and use `tsc -b` for packages with references. Caching build outputs between CI runs avoids repeat work. Checking everything on every commit is the slow default that most teams move away from.

## 48: How does the tsc command handle a missing output folder?

`tsc` creates the output folder when it emits files. A missing folder does not slow the check. If a build fails because an output is missing, the cause is usually a wrong `outDir` or a project reference, not performance.

## 49: What does forceConsistentCasingInFileNames do?

It makes the compiler report an error when the same file is imported with different letter casing. It helps keep builds correct on case-sensitive systems, but it does not change speed in a meaningful way. It is a correctness setting, not a performance one.

## 50: What is the simplest way to keep builds fast over time?

Measure build time in CI, keep an eye on the number of files and the size of the `.tsbuildinfo` cache, and review the timing after big dependency upgrades. Small regressions are easy to fix when they show up early. Waiting until the build takes ten minutes makes the fix much harder.

# Moderate Questions (51-100)

## 51: How do you set up project references in a monorepo?

Create one tsconfig per package with `composite` on, then add a root tsconfig that lists each package under `references`. Running `tsc -b` at the root builds the packages in dependency order. Each package must import the others by their package name, and the consuming package lists the dependency in its own `references`.

```json
{
  "files": [],
  "references": [{ "path": "./packages/core" }, { "path": "./packages/app" }]
}
```

## 52: Why does a referenced package need its own declaration output?

When package `app` imports package `core`, the compiler reads the `.d.ts` output of `core` instead of re-checking its source. That is how the check stays fast. If `core` has no declaration output, the consumer has to read its source again, which removes most of the benefit.

## 53: How does tsc -b differ from plain incremental?

Plain `incremental` caches work inside one project. `tsc -b` adds a graph across projects, so it knows which projects depend on which and skips any project whose inputs have not changed. Use `incremental` for a single project and `tsc -b` when the repo has several projects linked by references.

## 54: Why keep a separate tsconfig for the production build?

A `tsconfig.build.json` can extend the main config and exclude test files, stories and scripts. The build then emits only what ships, which is faster and produces cleaner output. The main config still covers tests and editor support, so the type check remains broad.

```json
{
  "extends": "./tsconfig.json",
  "exclude": ["**/*.test.ts", "**/*.stories.ts", "scripts"]
}
```

## 55: When should a project emit JavaScript with tsc and when should it use a bundler?

Use `tsc` to emit when the output is a plain Node.js library or a set of files that run as they are. Use a bundler when the app ships to a browser, needs code splitting, or needs fast emit. A common setup is a bundler for output and `tsc --noEmit` for the type check.

## 56: How do isolatedModules and esbuild work together?

esbuild compiles each file alone, so it cannot know whether an imported name is a type or a value. `isolatedModules` makes the compiler flag code that esbuild cannot handle safely, such as re-exporting a type without `export type`. Turning it on lets you use esbuild without silent output errors.

```json
{
  "compilerOptions": {
    "isolatedModules": true
  }
}
```

## 57: What does verbatimModuleSyntax change for transpilers?

`verbatimModuleSyntax` makes imports and exports stay exactly as written. A name imported without `type` stays in the output, and a type-only import must use `import type`. The result is that the output matches the source, which transpilers can produce without type information.

## 58: How does import type help the build?

`import type` tells the compiler and the transpiler that the import is erased. Without it, a transpiler may keep an import that only exists for types, which pulls in a module at runtime and can slow startup or bundle size. Type-only imports make the emitted graph smaller.

## 59: Why are const enums a problem for fast transpilers?

A `const enum` is inlined by the type checker, so the value is known only with full type information. esbuild and SWC do not do that, so they either fail or emit a regular enum. Plain union types or regular objects avoid the problem and keep transpilation simple.

## 60: How do barrel files affect build cost?

A barrel file is an `index.ts` that re-exports many modules. Importing one name from a barrel can make the bundler and the compiler load the whole folder. Keep barrels small, or import from the specific file in hot paths, so less code is read during the build.

## 61: How do path aliases work with bundlers and tsc?

`tsc` reads `paths` only for type checking, so the bundler needs its own alias setting to resolve the same names at build time. Many teams use a plugin that reads `tsconfig` paths so the two stay in sync. A mismatch shows up as a runtime error, not a slow build, so keep one source of truth.

## 62: How do you run a Vite app with type checking?

Vite transpiles with esbuild and does not check types, so the build script usually runs the type check first. A common setup is a `build` script that runs `tsc --noEmit` and then `vite build`. The check can run in parallel with a second script in CI if the pipeline allows it.

```json
{
  "scripts": {
    "typecheck": "tsc --noEmit",
    "build": "npm run typecheck && vite build"
  }
}
```

## 63: How do you keep webpack builds fast with TypeScript?

Use `ts-loader` with `transpileOnly: true`, or use `babel-loader` or `swc-loader`, so webpack does not wait for type checks. Then run the checker in a separate process with `fork-ts-checker-webpack-plugin`. The main build finishes quickly, and type errors still show up.

## 64: What are the trade-offs of SWC and Babel for TypeScript?

SWC is written in Rust and is usually faster than Babel for transpiling. Babel has a larger plugin ecosystem and supports more custom transforms. Both skip type checking, so either way you still need `tsc --noEmit`. Pick based on the plugins you need and on measured build times.

## 65: What does transpileOnly mean in ts-loader?

It tells `ts-loader` to compile each file without type checking, which speeds up the webpack build a lot. Type errors are then not reported by webpack. Pair it with a separate checker so errors are still found during development and in CI.

## 66: Do Vitest and Jest type check your test files?

Vitest uses esbuild and does not check types when it runs tests. Jest with `ts-jest` checks types by default, which can make test runs slow. Switching `ts-jest` to a transpile-only mode speeds up the test run, and the type check moves to CI.

## 67: Why can typed linting make a TypeScript build slow?

Rules from typescript-eslint that need type information, enabled with `parserOptions.project`, build a full type program for the lint run. That program is separate from `tsc` and can double the time spent on checks. Enable only the typed rules you need, and run them in a separate CI step.

## 68: How do you cache tsbuildinfo in CI?

Cache the folder that holds the `.tsbuildinfo` file between runs, keyed on the lockfile and the TypeScript version. Include the tsconfig files in the key if they change often. A warm cache lets the check start from the last result instead of from scratch.

## 69: When is declaration output worth its cost?

Declaration output is worth it for libraries and for internal packages in a monorepo, where consumers need types without reading the source. For an app that is not published, the output adds time and gives no benefit. Turn it on per package, not for the whole repo.

## 70: What makes a type slow for the compiler?

Deeply nested conditional types, large unions, and recursive generics make the compiler do a lot of work to resolve each use. The cost grows with how many times a type must be instantiated, not only with how long the type looks. Simpler types with named interfaces usually check faster.

## 71: Why are interfaces often faster than type aliases for object shapes?

The compiler caches an interface by name, so it resolves it once and reuses the result. An intersection of object types is built again each time it is used, which costs more work in large programs. For object shapes that are extended, `interface` with `extends` usually checks faster.

```typescript
interface Base {
  id: string;
}

interface User extends Base {
  name: string;
}
```

## 72: What does the error "union type that is too complex to represent" mean?

The compiler has a limit on how many members a union can have during an expression. Hitting it usually means a generic or mapped type is building a huge union, such as from a large key set. Fix it by narrowing the type, using a named interface, or splitting the union.

## 73: What does "Type instantiation is excessively deep" tell you?

It means the compiler stopped after many nested instantiations of a generic type. This often comes from recursive types that never reach a base case, or from a type that expands across a deep tree. Add a base case, cap the recursion depth, or replace the type with a simpler one.

## 74: How do large generated string unions affect checks?

A generated union of thousands of string literals, such as from a route list or an API code list, makes every check of that union slower. Use a string enum or a plain `string` where the union is not needed for safety. If the union must stay, keep it in one module so it is parsed once.

## 75: Why does an explicit return type on exported functions help?

Without an explicit return type, the compiler infers the type from the body, which costs work for every consumer. An explicit type gives the compiler a fixed answer and shrinks the declaration output. It also makes the public API stable, which helps incremental builds.

## 76: How do explicit types on exports cut declaration emit time?

When a function has no annotation, declaration emit must write out the full inferred type, which can get large for complex code. Annotating the exported type tells the emitter what to write, so the `.d.ts` stays short. The check is also quicker because the compiler does not need to infer the shape again for each consumer.

## 77: Why can Record with a huge key set be slow?

`Record<K, V>` and other mapped types create one property for every member of `K`. If `K` is a union of thousands of keys, each use builds a large object type. Replace big key unions with an interface or an index signature when the exact keys do not matter for safety.

## 78: How do schema libraries like Zod affect type check time?

Libraries that infer TypeScript types from runtime schemas build complex types through chained generics. A big schema file can add a lot of check time, especially when schemas nest or are combined. Split large schemas across files, add explicit types at module boundaries, and measure the check time before and after.

## 79: Why does type-level test code slow the build?

Type tests with helpers like `expectTypeOf` or type-level assertions force the compiler to resolve complex types on every run. A large test file of type assertions can cost as much as the rest of the project. Keep type tests in a separate package or project so they can be skipped when nothing changed.

## 80: How do you generate a trace for a slow type check?

Run `tsc` with `--generateTrace` and an output folder. The compiler writes trace files that record each phase and expensive check. Use this when `--extendedDiagnostics` shows a slow check phase but not the file or type causing it.

```bash
npx tsc -p tsconfig.json --noEmit --generateTrace ./trace
```

## 81: How do you read a trace file?

Open the trace with `@typescript/analyze-trace`, which summarizes time per file and per type, or open the file in a Chromium trace viewer. Look for long check events and the files that appear at the top. The top entries point to the code worth fixing.

```bash
npx @typescript/analyze-trace ./trace
```

## 82: What does --generateCpuProfile give you?

It writes a CPU profile of the compiler run that you can open in Chrome DevTools or a similar profiler. It shows which functions use the most time, which helps when the trace does not point to one type. It adds a small overhead to the run, so measure the normal build without it.

```bash
npx tsc -p tsconfig.json --generateCpuProfile ./profile.cpuprofile
```

## 83: How do you check whether tsc is running out of memory?

Watch for a long pause near the end of the run and an error mentioning the heap. Run with `--extendedDiagnostics` to see the memory used, and raise the old space limit with `NODE_OPTIONS` to test whether memory is the limit. If it passes, look at the number of files and the number of instantiations to find the cause.

## 84: What does assumeChangesOnlyAffectDirectDependencies do?

It tells the watch mode and incremental builds to recheck only the files that directly import a changed file, not the whole chain of files that depend on them. That speeds up the edit loop a lot. The cost is that a type change deep in the chain can leave an error unreported until a full build runs.

## 85: How do you see which projects a tsc -b run rebuilds?

Add `--verbose` to `tsc -b`. It prints each project it checks and whether it is up to date or was rebuilt. Use it when a change seems to rebuild too much, because an unexpected rebuild usually points to a shared file or a wrong reference.

```bash
npx tsc -b --verbose
```

## 86: Should skipLibCheck be on for apps and for libraries?

Apps usually turn it on, because they consume third-party typings and rarely write their own `.d.ts` files. Libraries are more careful, since their own declarations are part of the public API and bugs there reach users. Many library authors still turn it on for speed and run a separate check of their declarations.

## 87: What does disableSourceOfProjectReferenceRedirect do in the editor?

It tells the editor to use the `.d.ts` output of a referenced project instead of its source. Editors load less code, so navigation and autocomplete feel faster in a large monorepo. The trade-off is that go-to-definition jumps to the declaration, not the source.

## 88: How do large files slow down the editor?

The language service keeps each open file in memory and rechecks it on every edit. A single file with thousands of lines or huge generated types makes each keystroke slower. Split large files, move generated data to JSON or a separate package, and keep generated code out of the open editor tabs.

## 89: Can an editor plugin slow the TypeScript server?

Yes, some plugins hook into the language service and run extra work on every edit. A slow plugin can make autocomplete and diagnostics lag even when `tsc` is fast. Disable plugins one by one to find the one that causes the delay.

## 90: What does erasableSyntaxOnly check?

It makes the compiler report syntax that cannot be removed by simple type stripping, such as enums, namespaces with runtime code, and parameter properties. Type stripping in Node.js needs code like this, so the flag lets you run `.ts` files directly without a transform. It is a build-speed setting for code that runs without a compile step.

## 91: Why do enums need special care with Node type stripping?

Enums produce runtime code, so simple type stripping cannot erase them. Node.js refuses to run them under type stripping. Use a plain object with `as const` and a union type instead, which stays valid under both type stripping and `erasableSyntaxOnly`.

```typescript
const Status = {
  Open: "open",
  Closed: "closed",
} as const;

type Status = (typeof Status)[keyof typeof Status];
```

## 92: How do import paths work with Node type stripping?

Node.js needs the exact file extension in relative imports, so `./util.ts` or `./util.js` must match a file on disk. Writing `./util` fails at runtime. The `allowImportingTsExtensions` option lets the compiler accept `.ts` in import paths, which pairs with a transpile-only or no-emit setup.

## 93: How do you compare build speed fairly between tools?

Run each tool on the same machine, with the same cache state, several times, and use the median. Run a cold build and a warm build separately, since they answer different questions. Report the command and the version so the numbers can be repeated.

## 94: When do project references make a monorepo slower?

Long chains of references mean each step waits for the one before it, and small changes can rebuild many projects. Too many tiny packages add overhead for each one. A task runner with caching, such as Nx or Turborepo, can often do the same job with less setup.

## 95: How do type-only imports affect the bundle size?

Imports that exist only for types are erased when written with `import type`. A bundler then never loads the module at runtime, so the output can be smaller. This matters for code split bundles and for libraries that ship to browsers.

## 96: What is the cost of source maps in a build?

Source maps add a separate output file and extra work during emit. In production they help debugging but are not needed by users. Set `sourceMap` or `inlineSourceMap` on for development builds and disable or upload them separately for production to save time.

## 97: Should declarationMap and sourceMap be on in dev?

Usually not. Dev builds care about speed, and maps add emit work on every change. Turn them on in a debug config or for a library build that needs go-to-source behavior. Keep them off by default in the main build script.

## 98: Does removeComments speed up the build?

It makes the output smaller, but the saving in build time is small. Comments are still read and parsed. Use `removeComments` when the output size matters, and do not expect a big drop in build time from it.

## 99: Does strict mode make tsc slower?

Strict flags such as `strictNullChecks` add checks, so there is some extra work. In practice the cost is small compared with the code itself, and most slowdowns come from large generics or many files. Keep strict mode on and fix slow types instead of turning checks off.

## 100: How would you diagnose a build that became slow after an upgrade?

Compare `--extendedDiagnostics` before and after the upgrade with the same tsconfig and cache state. If the check phase grew, generate a trace on both versions and compare the slowest files. Then check the upgrade notes for changes to defaults, pin the old version if needed, and fix the slow types in a follow-up.

# Advanced Questions (101-150)

## 101: How does the compiler avoid rechecking the same type many times?

The checker caches results for types, signatures and symbols as it goes. Interfaces and named types get identities that can be reused, so a second check of the same type is a lookup. Anything that creates a fresh type object each time, such as a long anonymous intersection in a hot path, defeats that cache.

## 102: What do the Types and Instantiations numbers in --extendedDiagnostics mean?

`Types` counts the type objects the compiler created, and `Instantiations` counts how many times a generic type was filled in with concrete arguments. A large jump in instantiations usually points to a generic helper used at many call sites. Compare these numbers before and after a change to see whether a type change made the checker do more work.

## 103: What is the difference between program creation time and check time?

Program creation covers reading files, resolving modules and building symbol tables. Check time covers the type analysis of each file. A large program creation time often points to too many files or slow module resolution, while a large check time points to heavy types. The fixes for each are different, so measure both.

## 104: How does watch mode reuse the program between edits?

In watch mode the compiler keeps the last program and builds a new one that reuses the unchanged source files and their symbol tables. Only changed files and their dependents are reparsed and rechecked. This reuse is why watch mode feels fast, and why changes to widely imported modules still cost a lot.

## 105: Why does module resolution have a cache?

Every import needs a lookup through `node_modules` and the configured paths. The compiler caches the result per directory and per module name so repeated imports of the same package cost almost nothing. Odd setups that make the cache miss, such as dynamic path generation, can slow a large build.

## 106: How do project references change the incremental build graph?

Each referenced project becomes a node, and `tsc -b` uses the graph to decide what to build and in what order. A project is rebuilt when its own inputs or the outputs of a reference change. A badly placed shared file can make many projects rebuild at once, so keep shared code in a small, stable package.

## 107: How does tsc -b decide that a project is up to date?

It compares the timestamps of the inputs with the timestamps of the outputs and the saved build info. A project is stale when an input is newer than its output or when a reference changed. Clock skew in CI or a file copied with new timestamps can trigger full rebuilds, so keep timestamps stable in caches.

## 108: Why does changing one widely imported type rebuild so much?

Every file that imports the type depends on it, and the dependency graph is followed transitively. A change to a type that sits near the top of the graph invalidates most of the program. Moving stable types into a leaf module that changes rarely keeps the rebuild small.

## 109: How would you design shared types to keep rebuilds small?

Put the types that change rarely in their own package with no heavy imports, and keep frequently changed logic in other packages. Avoid exporting large generated types from shared barrels, because one edit in the barrel touches every consumer. A small public surface gives the compiler less to recheck.

## 110: What is the risk of assumeChangesOnlyAffectDirectDependencies?

The flag speeds up rebuilds by skipping the transitive recheck, so a changed type can leave stale errors in files that only import indirectly. Those errors appear on the next full build, often in CI, which is a bad time to find them. Use it for the local edit loop, and keep a full check in CI without it.

## 111: What does the native Go port of TypeScript change?

The Go port, which is TypeScript 7, rewrites the compiler and language service in Go instead of JavaScript. It can use several CPU cores for checking and uses less memory, so large projects build much faster. Type checking rules are meant to match the JavaScript compiler, so most code should behave the same.

## 112: How do you try the native compiler today?

Install the preview package `@typescript/native-preview` from npm, which provides the `tsgo` command. Run it on the same project and compare the output and timing with `tsc`. Check the current release notes for supported flags and editor support, since the preview may differ from the final release.

```bash
npm install -D @typescript/native-preview
npx tsgo -p tsconfig.json --noEmit
```

## 113: Does the native compiler support the same API as the JavaScript one?

Not every API is the same. Tools that use the JavaScript compiler API, such as some lint rules and code generators, may need changes or may not work yet. Check which APIs your tools depend on before switching, and keep a fallback to `tsc` for those tools until they support the new API.

## 114: What should you check before moving a large repo to the native compiler?

Confirm that the build passes with the same errors, compare the timing and memory, and check every plugin and script that imports `typescript` directly. Also test the editor experience, since the language service is a separate piece to verify. Move CI first on a branch so the team can compare results before the switch.

## 115: When would the native compiler not speed up a build much?

If most of the time goes to bundling, asset processing, or running tests, a faster checker only saves part of the total. Heavy generic types also slow the checker in a way that is partly tied to the algorithm, so a rewrite helps less than fixing the types. Measure the whole pipeline before deciding.

## 116: Why does esbuild not support emitDecoratorMetadata?

Decorator metadata needs type information to know the types of constructor parameters and properties. esbuild works file by file without type analysis, so it cannot produce that metadata. Projects that rely on it need `tsc`, SWC with the right option, or a framework build that handles it.

## 117: How does SWC handle decorators and metadata?

SWC can emit decorator metadata when configured, but it works from syntax and not from full type information. Some metadata shapes differ from what `tsc` produces. Test the decorated classes after switching, especially in dependency injection code that depends on the metadata.

## 118: What does isolatedDeclarations do for build speed?

`isolatedDeclarations` requires every exported value to have an explicit type annotation, so declaration output can be made from one file at a time. A transpiler or a parallel tool can then write `.d.ts` files without a full check. The cost is more annotations in exported code, which many teams already write.

## 119: How would you design a build pipeline with fast emit and separate checks?

Use esbuild, SWC or the bundler for the JavaScript output, and run `tsc --noEmit` or the native compiler in a parallel job. Declaration output, if needed, comes from a library build step that uses `isolatedDeclarations` or `tsc` only for the public packages. Each step has its own cache and failure signal, so a slow step is easy to spot.

## 120: How do library bundlers handle declaration files?

Many library bundlers generate the JavaScript with esbuild or Rollup and then build declarations with `tsc` or a plugin that rolls the `.d.ts` files up. Rolling up declarations adds time, so generate them only at publish time. Check the package output with a tool such as `@arethetypeswrong/cli` to catch type export mistakes.

## 121: How do barrel files affect tree shaking?

Bundlers remove unused exports, but they can keep modules with side effects that a barrel pulls in. A barrel re-exporting many modules makes it harder for the bundler to prove that a module is unused. Set `sideEffects` correctly in `package.json` and avoid barrels in hot paths so the bundle stays small.

```json
{
  "sideEffects": false
}
```

## 122: Why does sideEffects in package.json matter for builds?

It tells the bundler which files can be dropped when none of their exports are used. Without it, the bundler must keep more code, which makes the output larger and the build slower. Set it to `false` only when the package has no code that must run on import, or list the files that do.

## 123: How do module format and target choices affect compile cost?

Emitting ESM is usually cheaper than emitting CommonJS with interop helpers, because the output needs fewer wrapper functions. The `module` and `moduleResolution` settings also change how much work the resolver does. Pick the format your runtime uses and avoid mixed output that needs many compatibility layers.

## 124: How do you design a CI cache key for TypeScript builds?

Key the cache on the lockfile hash, the TypeScript version, and the hash of the tsconfig files. Restore the `.tsbuildinfo` files and the bundler cache together, and fall back to a partial key when the exact one misses. A key that changes on every commit gives no reuse, and one that never changes can keep stale results.

## 125: How do task runners help TypeScript builds scale?

Tools like Nx and Turborepo read the input and output of each task, then skip tasks whose inputs did not change, and they can run tasks in parallel across the graph. For TypeScript this means declaring the `tsc` inputs and outputs so the cache is correct. Without declared inputs, a cached result can hide a real error.

## 126: How do you find a memory leak in a long tsc watch session?

Run the watch process with a heap profile, for example `node --heap-prof`, and let it run through several edit cycles, then stop it with Ctrl+C so the profile is written. Compare the profile with a fresh start to see which objects keep growing. Often the cause is a plugin or a custom host that keeps old programs alive.

```bash
node --heap-prof node_modules/typescript/bin/tsc --watch -p tsconfig.json
```

## 127: How do you protect type-level performance from regressions?

Keep a benchmark of the slowest type tests and run it in CI with `--extendedDiagnostics` or a trace, saving the numbers each run. Fail the job or post a warning when the check time grows past an agreed threshold. Type test tools such as `tsd` check types, but they do not measure time, so pair them with timing.

## 128: What does expectTypeOf cost in a test suite?

Each `expectTypeOf` call asks the compiler to resolve two types and compare them. A few hundred of them in one file can add a visible share to the check time. Keep type assertions in focused files, and avoid putting heavy generic helpers inside large test loops.

## 129: How do you use @typescript/analyze-trace in a regression hunt?

Generate a trace for the old and new versions, then run the analyzer on both. Compare the longest files and the slowest type checks to find the change that caused the slowdown. This is faster than guessing from the build time of the whole repo.

## 130: What editor setting helps when the TypeScript server uses too much memory?

VS Code has a setting that caps the memory of the TypeScript server, so it restarts instead of growing without limit. Restarting the server is a fix for the symptom, so also check open large files and plugins. Logs from the server help when the cause is not obvious.

## 131: What does disableReferencedProjectLoad do in a large monorepo?

It stops the editor from loading the source of referenced projects that are not open. Autocomplete and navigation use their declaration output, which loads less code into memory. It helps very large repos, but it can make some cross-package features return less information.

## 132: Why do circular imports slow down checks?

A cycle forces the compiler to resolve types across modules that depend on each other, which can lead to more instantiations and more invalidation during incremental builds. Cycles also make the dependency graph bigger in practice. Break cycles by moving shared types into a separate module.

## 133: What is the solution-style tsconfig pattern?

The root tsconfig has `files: []` and only lists `references`, so `tsc -b` acts as an entry point without checking any files itself. Each package keeps its own tsconfig with `composite`. The pattern keeps the root fast to read and lets editors open a package with the right settings.

## 134: What are the trade-offs of paths aliases with project references?

Paths aliases can point at source files that bypass the reference graph, so a change in the source of another package may not trigger the right rebuild. The safer route is to import through the package name, which resolves to the declaration output of the referenced project. Use paths for local aliases that do not cross package boundaries.

## 135: How does the number of files scale the build?

Program creation and binding grow with the number of files, and check time grows with the size and shape of the types each file uses. A project can double in files and not double in build time if most files are simple, but a few heavy files can dominate. Track both the file count and the slowest files over time.

## 136: What causes a generic type to explode in size?

A generic that uses a union of unions, a recursive template literal type, or a mapped type over a generated key set can grow exponentially with each use. The result looks small in the source but expands to a huge type at check time. Limit the input size or cap the recursion depth.

## 137: Why are template literal types a performance risk?

A template literal type that combines two unions creates the cross product of both, so `"a" | "b"` times ten keys gives every combination. Several of these in one type can produce thousands of members. Use plain `string` for the outer type and check the shape with a narrower helper where safety matters.

## 138: Why can recursive JSON or DeepPartial types be slow?

Recursive types are expanded each time they are used, and a deep structure can trigger many instantiations. A `DeepPartial` applied to a large config object walks every level. Limit the depth, apply the type to a smaller shape, or write an explicit interface for the config.

## 139: How do you keep declaration output from bloating?

When an exported value has an inferred type that is huge, the declaration emit copies the whole expansion into the `.d.ts`. Name the type with a type alias or interface and annotate the export with it. The output gets shorter, and consumers check less code.

## 140: Why can a large switch over a string union slow the check?

Each case narrows the type, and the compiler checks the narrowing for each branch. A switch with hundreds of cases over a large union repeats that work. For lookups, a typed object map is cheaper and keeps the check simple.

## 141: What does a slow full build with a fast incremental build tell you?

It usually means the cache is not being reused, not that the checker is slow. Check whether the cache folder is restored in CI, whether the tsconfig changes every run, and whether timestamps or paths differ between machines. Fixing the cache key often gives more speed than any type change.

## 142: Scenario: a monorepo full build took 12 minutes. How do you bring it down?

Start with `--extendedDiagnostics` on the slowest package and a trace to find the heavy files. Add project references with `composite` so unchanged packages are skipped, narrow `include` and `types`, and move the type check out of the bundle step. Then add a CI cache for the `.tsbuildinfo` files and run only the affected packages on pull requests.

## 143: Scenario: the editor freezes on one generated file. What do you do?

Check the file size and the number of types it creates, then move it out of the editor's open set or exclude it from the project if it is not edited by hand. If the file must stay in the program, split it into smaller modules or replace large literal unions with simpler types. Look at the server log to confirm the file is the cause.

## 144: Scenario: CI type checks slowed after adding a schema library. What now?

Generate a trace and look for the schema files at the top of the list. Add explicit types at the module edges so the compiler does not infer large shapes everywhere, and split very large schema files. Compare the check time before and after each change to confirm the fix works.

## 145: Scenario: should a Node.js service run .ts files directly with type stripping in production?

Type stripping removes the build step, which helps development and simple tools, but it does not check types and it does not reduce runtime work for a large service. Keep a `tsc --noEmit` check in CI and make sure the code uses only erasable syntax. For production, many teams still prefer a build step because it can bundle, minify and check the output.

## 146: Scenario: how do you choose between tsc, esbuild, SWC and the native compiler for a library?

Use `tsc` or the native compiler for the type check and declaration output, and esbuild or SWC for the JavaScript. Choose based on the decorators, the output format and the plugins you need, then measure the full library build time. Keep the tool choice in one config so the team can change it later without rewriting the project.

## 147: Scenario: how do you set a performance budget for TypeScript builds?

Record the `--extendedDiagnostics` output or the total build time on the main branch, then compare each pull request against that baseline. Set a threshold, such as a 10 percent increase, and make the job warn or fail above it. Store the numbers over time so a slow drift is visible before it becomes a problem.

## 148: Scenario: a dependency upgrade made every build slower. What is your plan?

Confirm the slowdown with the same tsconfig and cache, then check the release notes for changed defaults or stricter checks. Compare traces from the old and new versions to find the slow files. Pin the old version as a short-term fix, then either fix the types the new version dislikes or open an issue with a minimal reproduction.

## 149: Scenario: the team wants the fastest possible local feedback. What setup do you recommend?

Use the editor's language service for the immediate feedback, `incremental` with watch mode for a full check in the background, and a transpile-only dev server for running the app. Keep the full `tsc --noEmit` in CI and before merging. This gives quick feedback in the editor and a complete check before code is shared.

## 150: What is your first 30-minute plan for a slow TypeScript build on an old codebase?

Measure the baseline with `--extendedDiagnostics` and a trace, then turn on `incremental`, set `types`, `lib` and `include`, and enable `skipLibCheck` if it is not on. Move the bundle step to a transpiler and keep `tsc --noEmit` in a separate job. Record the new numbers, and schedule the deeper work on slow types and project references for the next sprint.
