# TanStack Config Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 interview questions and answers about TanStack Config: 40 easy, 40 moderate and 40 advanced. The answers target the four current sub-packages on npm (`@tanstack/vite-config` 0.7.1, `@tanstack/eslint-config` 0.5.0, `@tanstack/publish-config` 0.2.7 and `@tanstack/typedoc-config` 0.3.5) and note that the umbrella `@tanstack/config` package (0.22.2) is deprecated. Code examples use JavaScript and TypeScript.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is TanStack Config?](#1-what-is-tanstack-config)
- [2: Who is TanStack Config for?](#2-who-is-tanstack-config-for)
- [3: What problem does TanStack Config solve?](#3-what-problem-does-tanstack-config-solve)
- [4: What sub-packages make up the TanStack Config family?](#4-what-sub-packages-make-up-the-tanstack-config-family)
- [5: What does the umbrella package @tanstack/config export?](#5-what-does-the-umbrella-package-tanstackconfig-export)
- [6: Is the @tanstack/config package deprecated?](#6-is-the-tanstackconfig-package-deprecated)
- [7: Which sub-package gives you the shared ESLint rules?](#7-which-sub-package-gives-you-the-shared-eslint-rules)
- [8: What does tanstackConfig look like when you use it?](#8-what-does-tanstackconfig-look-like-when-you-use-it)
- [9: Which sub-package builds the library output?](#9-which-sub-package-builds-the-library-output)
- [10: What does tanstackViteConfig return?](#10-what-does-tanstackviteconfig-return)
- [11: What does the typedoc sub-package generate?](#11-what-does-the-typedoc-sub-package-generate)
- [12: What does the publish sub-package do?](#12-what-does-the-publish-sub-package-do)
- [13: How do you install the sub-packages?](#13-how-do-you-install-the-sub-packages)
- [14: What output formats does the Vite setup produce?](#14-what-output-formats-does-the-vite-setup-produce)
- [15: What does the outDir option control?](#15-what-does-the-outdir-option-control)
- [16: What does the entry option do in tanstackViteConfig?](#16-what-does-the-entry-option-do-in-tanstackviteconfig)
- [17: What is the srcDir option used for?](#17-what-is-the-srcdir-option-used-for)
- [18: Why does the Vite config use preserveModules?](#18-why-does-the-vite-config-use-preservemodules)
- [19: Does the Vite build minify the output?](#19-does-the-vite-build-minify-the-output)
- [20: What does the flat config format mean for ESLint?](#20-what-does-the-flat-config-format-mean-for-eslint)
- [21: How do you use tanstackConfig in a project with its own rules?](#21-how-do-you-use-tanstackconfig-in-a-project-with-its-own-rules)
- [22: Which files does tanstackConfig lint?](#22-which-files-does-tanstackconfig-lint)
- [23: Which folders does tanstackConfig ignore?](#23-which-folders-does-tanstackconfig-ignore)
- [24: What does the node prefer-node-protocol rule check?](#24-what-does-the-node-prefer-node-protocol-rule-check)
- [25: Why does the ESLint config need a tsconfig file?](#25-why-does-the-eslint-config-need-a-tsconfig-file)
- [26: What does generateReferenceDocs need as input?](#26-what-does-generatereferencedocs-need-as-input)
- [27: Which Typedoc plugins does the typedoc config use?](#27-which-typedoc-plugins-does-the-typedoc-config-use)
- [28: What does the DO NOT EDIT comment in the generated docs mean?](#28-what-does-the-do-not-edit-comment-in-the-generated-docs-mean)
- [29: What does the publish function need as input?](#29-what-does-the-publish-function-need-as-input)
- [30: Why is the first package in the publish packages list special?](#30-why-is-the-first-package-in-the-publish-packages-list-special)
- [31: What does branchConfigs do in publish?](#31-what-does-branchconfigs-do-in-publish)
- [32: What is a prerelease branch in the publish setup?](#32-what-is-a-prerelease-branch-in-the-publish-setup)
- [33: Which npm dist-tag does a release from main use?](#33-which-npm-dist-tag-does-a-release-from-main-use)
- [34: What tools must be installed to run the publish script?](#34-what-tools-must-be-installed-to-run-the-publish-script)
- [35: What does rootDir mean in publish?](#35-what-does-rootdir-mean-in-publish)
- [36: Which Node.js version does the config package require?](#36-which-nodejs-version-does-the-config-package-require)
- [37: Is TanStack Config a runtime dependency of the apps that use it?](#37-is-tanstack-config-a-runtime-dependency-of-the-apps-that-use-it)
- [38: Why does generateReferenceDocs take a gitBranch option?](#38-why-does-generatereferencedocs-take-a-gitbranch-option)
- [39: Which Vite version does the latest vite-config expect?](#39-which-vite-version-does-the-latest-vite-config-expect)
- [40: How do you import the umbrella package subpaths?](#40-how-do-you-import-the-umbrella-package-subpaths)

### Moderate Questions (41-80)

- [41: How do you add TanStack Config to an existing library?](#41-how-do-you-add-tanstack-config-to-an-existing-library)
- [42: How do you point the Vite build at several entry points?](#42-how-do-you-point-the-vite-build-at-several-entry-points)
- [43: How do you leave test files out of the type declarations?](#43-how-do-you-leave-test-files-out-of-the-type-declarations)
- [44: What do the externalDeps and bundledDeps options do?](#44-what-do-the-externaldeps-and-bundleddeps-options-do)
- [45: Why does the Vite build externalize dependencies by default?](#45-why-does-the-vite-build-externalize-dependencies-by-default)
- [46: What does the ensureImportFileExtension step do?](#46-what-does-the-ensureimportfileextension-step-do)
- [47: Why does the type generation stop the build on errors?](#47-why-does-the-type-generation-stop-the-build-on-errors)
- [48: What does the internalDeclarations option do?](#48-what-does-the-internaldeclarations-option-do)
- [49: What does the beforeWriteDeclarationFile option do?](#49-what-does-the-beforewritedeclarationfile-option-do)
- [50: What does the tsconfigPath option change?](#50-what-does-the-tsconfigpath-option-change)
- [51: Why does the declaration output keep path aliases as written?](#51-why-does-the-declaration-output-keep-path-aliases-as-written)
- [52: How do you add an extra Vite plugin to tanstackViteConfig?](#52-how-do-you-add-an-extra-vite-plugin-to-tanstackviteconfig)
- [53: How do you customize the shared ESLint rules?](#53-how-do-you-customize-the-shared-eslint-rules)
- [54: How does tanstackConfig handle Vue files?](#54-how-does-tanstackconfig-handle-vue-files)
- [55: How do you run ESLint with the shared config?](#55-how-do-you-run-eslint-with-the-shared-config)
- [56: How do you generate reference docs in a build script?](#56-how-do-you-generate-reference-docs-in-a-build-script)
- [57: What does the excludePrivate setting do in Typedoc?](#57-what-does-the-excludeprivate-setting-do-in-typedoc)
- [58: What do hideGenerator and readme none do in the Typedoc settings?](#58-what-do-hidegenerator-and-readme-none-do-in-the-typedoc-settings)
- [59: Why does the typedoc output folder get deleted on each run?](#59-why-does-the-typedoc-output-folder-get-deleted-on-each-run)
- [60: How do you generate docs for several packages in one repo?](#60-how-do-you-generate-docs-for-several-packages-in-one-repo)
- [61: How do you set up a beta channel with publish?](#61-how-do-you-set-up-a-beta-channel-with-publish)
- [62: What does previousVersion do in a branch config?](#62-what-does-previousversion-do-in-a-branch-config)
- [63: How does publish work out the next version?](#63-how-does-publish-work-out-the-next-version)
- [64: What does the manual tag option do?](#64-what-does-the-manual-tag-option-do)
- [65: Why should you run publish from a clean working tree?](#65-why-should-you-run-publish-from-a-clean-working-tree)
- [66: What does publish run for each changed package?](#66-what-does-publish-run-for-each-changed-package)
- [67: What does --no-git-checks do in the publish step?](#67-what-does---no-git-checks-do-in-the-publish-step)
- [68: How does publish create the GitHub release?](#68-how-does-publish-create-the-github-release)
- [69: What do you need to know about the publish changelog?](#69-what-do-you-need-to-know-about-the-publish-changelog)
- [70: How do you move from the umbrella package to the sub-packages?](#70-how-do-you-move-from-the-umbrella-package-to-the-sub-packages)
- [71: What should you check before you upgrade to vite-config 0.7?](#71-what-should-you-check-before-you-upgrade-to-vite-config-07)
- [72: What peer dependencies does the latest eslint-config need?](#72-what-peer-dependencies-does-the-latest-eslint-config-need)
- [73: What does the typedoc custom settings file add?](#73-what-does-the-typedoc-custom-settings-file-add)
- [74: Why do TanStack packages use the publint check?](#74-why-do-tanstack-packages-use-the-publint-check)
- [75: How do you check a built library before you publish it?](#75-how-do-you-check-a-built-library-before-you-publish-it)
- [76: How do you set outDir for a package in a monorepo?](#76-how-do-you-set-outdir-for-a-package-in-a-monorepo)
- [77: What does the cjs option change in the build?](#77-what-does-the-cjs-option-change-in-the-build)
- [78: Why does the ESLint config turn on type-aware parsing?](#78-why-does-the-eslint-config-turn-on-type-aware-parsing)
- [79: How do you fix a lint error for a file that the tsconfig does not include?](#79-how-do-you-fix-a-lint-error-for-a-file-that-the-tsconfig-does-not-include)
- [80: How do you test a publish script without releasing anything?](#80-how-do-you-test-a-publish-script-without-releasing-anything)

### Advanced Questions (81-120)

- [81: How does TanStack Config fit into the wider TanStack ecosystem?](#81-how-does-tanstack-config-fit-into-the-wider-tanstack-ecosystem)
- [82: How does TanStack Config compare with building the setup yourself?](#82-how-does-tanstack-config-compare-with-building-the-setup-yourself)
- [83: How does TanStack Config compare with a general bundler like tsup or unbuild?](#83-how-does-tanstack-config-compare-with-a-general-bundler-like-tsup-or-unbuild)
- [84: Why does the Vite config emit separate .d.ts and .d.cts files?](#84-why-does-the-vite-config-emit-separate-dts-and-dcts-files)
- [85: What is the dual package hazard?](#85-what-is-the-dual-package-hazard)
- [86: Why does the Vite config leave path aliases unchanged in declarations?](#86-why-does-the-vite-config-leave-path-aliases-unchanged-in-declarations)
- [87: Why does the Vite config set both rollupOptions and rolldownOptions?](#87-why-does-the-vite-config-set-both-rollupoptions-and-rolldownoptions)
- [88: What is the trade-off of the regex used to add file extensions?](#88-what-is-the-trade-off-of-the-regex-used-to-add-file-extensions)
- [89: How does externalizeDeps decide which imports to keep out of the bundle?](#89-how-does-externalizedeps-decide-which-imports-to-keep-out-of-the-bundle)
- [90: What is the risk of bundling a dependency on purpose?](#90-what-is-the-risk-of-bundling-a-dependency-on-purpose)
- [91: Why does a small ESLint config matter in a large repo?](#91-why-does-a-small-eslint-config-matter-in-a-large-repo)
- [92: Why is tanstackConfig a flat config array?](#92-why-is-tanstackconfig-a-flat-config-array)
- [93: Why does the shared config use the @stylistic plugin?](#93-why-does-the-shared-config-use-the-stylistic-plugin)
- [94: What does the typedoc cleanup step risk in a CI job?](#94-what-does-the-typedoc-cleanup-step-risk-in-a-ci-job)
- [95: How do you keep generated Typedoc pages in sync with the code?](#95-how-do-you-keep-generated-typedoc-pages-in-sync-with-the-code)
- [96: What is a good way to check the Typedoc output of a monorepo?](#96-what-is-a-good-way-to-check-the-typedoc-output-of-a-monorepo)
- [97: How does publish compute a version when the commits are mixed?](#97-how-does-publish-compute-a-version-when-the-commits-are-mixed)
- [98: What does the release commit contain?](#98-what-does-the-release-commit-contain)
- [99: What goes wrong if publish fails halfway through the npm loop?](#99-what-goes-wrong-if-publish-fails-halfway-through-the-npm-loop)
- [100: What does a partial publish mean for version numbers?](#100-what-does-a-partial-publish-mean-for-version-numbers)
- [101: How should you pass the GitHub token to the publish script?](#101-how-should-you-pass-the-github-token-to-the-publish-script)
- [102: What security risk comes with the add-everything commit step?](#102-what-security-risk-comes-with-the-add-everything-commit-step)
- [103: Why pin exact versions of the TanStack Config packages?](#103-why-pin-exact-versions-of-the-tanstack-config-packages)
- [104: What is the design trade-off of sub-packages instead of one package?](#104-what-is-the-design-trade-off-of-sub-packages-instead-of-one-package)
- [105: What is the design trade-off of an umbrella package?](#105-what-is-the-design-trade-off-of-an-umbrella-package)
- [106: What would you check before you upgrade the vite-config package in a library?](#106-what-would-you-check-before-you-upgrade-the-vite-config-package-in-a-library)
- [107: A consumer reports that the published declarations import from src. What do you check?](#107-a-consumer-reports-that-the-published-declarations-import-from-src-what-do-you-check)
- [108: A consumer on Node ESM gets a module not found error on a relative import. What do you check?](#108-a-consumer-on-node-esm-gets-a-module-not-found-error-on-a-relative-import-what-do-you-check)
- [109: Lint passes on your machine but fails in CI on a type-aware rule. What do you check?](#109-lint-passes-on-your-machine-but-fails-in-ci-on-a-type-aware-rule-what-do-you-check)
- [110: The published reference docs show an old function after a refactor. What happened?](#110-the-published-reference-docs-show-an-old-function-after-a-refactor-what-happened)
- [111: How do you check that the Vite build output is correct?](#111-how-do-you-check-that-the-vite-build-output-is-correct)
- [112: What is the performance cost of the Vite declaration setup?](#112-what-is-the-performance-cost-of-the-vite-declaration-setup)
- [113: Why do all changed packages in a release get one version number?](#113-why-do-all-changed-packages-in-a-release-get-one-version-number)
- [114: What can break when you use a branch name as a prerelease identifier?](#114-what-can-break-when-you-use-a-branch-name-as-a-prerelease-identifier)
- [115: When should you turn off the CommonJS output?](#115-when-should-you-turn-off-the-commonjs-output)
- [116: How do you handle a @internal member that the public types should not show?](#116-how-do-you-handle-a-internal-member-that-the-public-types-should-not-show)
- [117: What would you check before you upgrade eslint-config to 0.5?](#117-what-would-you-check-before-you-upgrade-eslint-config-to-05)
- [118: How would you explain TanStack Config to a new team member?](#118-how-would-you-explain-tanstack-config-to-a-new-team-member)
- [119: What would you improve if you maintained a setup based on TanStack Config?](#119-what-would-you-improve-if-you-maintained-a-setup-based-on-tanstack-config)
- [120: What is the main risk when you move a project to TanStack Config?](#120-what-is-the-main-risk-when-you-move-a-project-to-tanstack-config)

---

# Easy Questions (1-40)

## 1: What is TanStack Config?

TanStack Config is a set of shared tools that TanStack projects use to build, lint, document and publish their npm packages. It gives every package the same Vite build setup, the same ESLint rules, the same Typedoc settings and the same publish script. The project describes itself as an opinionated toolkit for building, versioning and publishing JavaScript and TypeScript packages.

## 2: Who is TanStack Config for?

It is for people who maintain npm packages, mostly library authors. You do not use it in an app that only consumes libraries. Teams that ship several packages from one repo get the most value, because they can share one set of rules and one release flow.

## 3: What problem does TanStack Config solve?

Each library needs the same boring setup: a build, type declarations, lint rules, docs and a release script. Without a shared config, every package drifts a little from the others. TanStack Config moves that setup into versioned packages, so a fix in one place reaches every project that updates.

## 4: What sub-packages make up the TanStack Config family?

There are four sub-packages on npm, each for one job:

- `@tanstack/vite-config` builds library output and type declarations.
- `@tanstack/eslint-config` holds the shared ESLint rules.
- `@tanstack/typedoc-config` generates Markdown API reference pages.
- `@tanstack/publish-config` versions, tags and publishes packages.

Each one can be installed and versioned on its own.

## 5: What does the umbrella package @tanstack/config export?

The umbrella package re-exports the four tools through subpaths: `@tanstack/config/vite`, `@tanstack/config/eslint`, `@tanstack/config/typedoc` and `@tanstack/config/publish`. Each subpath exposes the same function as its sub-package, for example `tanstackViteConfig` from `/vite`. It depends on the four sub-packages at pinned older versions.

## 6: Is the @tanstack/config package deprecated?

Yes. On npm, the latest version 0.22.2 is marked as deprecated with the message "Package no longer supported." New projects should install the four sub-packages directly. The sub-packages on npm are not deprecated.

## 7: Which sub-package gives you the shared ESLint rules?

`@tanstack/eslint-config` does. It exports one value, `tanstackConfig`, which is a flat config array for ESLint. You add it to `eslint.config.js` and ESLint applies its rules.

## 8: What does tanstackConfig look like when you use it?

It is an array of config objects, so you spread it into your own array:

```js
// eslint.config.js
import { tanstackConfig } from "@tanstack/eslint-config";

export default [...tanstackConfig];
```

Because it is a plain array, you can add your own objects after the spread to change rules.

## 9: Which sub-package builds the library output?

`@tanstack/vite-config` does. It exports `tanstackViteConfig`, which returns a Vite config for building a library. The build writes JavaScript for ESM and, by default, CommonJS, plus matching type declaration files.

## 10: What does tanstackViteConfig return?

It returns a Vite config object. The function calls `defineConfig` from Vite internally, so you export its result straight from `vite.config.ts`:

```ts
// vite.config.ts
import { tanstackViteConfig } from "@tanstack/vite-config";

export default tanstackViteConfig({
  entry: "./src/index.ts",
  srcDir: "./src",
});
```

## 11: What does the typedoc sub-package generate?

`@tanstack/typedoc-config` generates API reference pages in Markdown from your TypeScript doc comments. It exports `generateReferenceDocs`. It uses the `typedoc` and `typedoc-plugin-markdown` packages to do the work.

## 12: What does the publish sub-package do?

`@tanstack/publish-config` runs the release. It reads commits since the last git tag, works out the next version, commits the change, publishes each changed package to npm, pushes the commit and tag, and can create a GitHub release. It exports one function, `publish`.

## 13: How do you install the sub-packages?

Install only the ones you need as dev dependencies. Most packages use Vite and ESLint, so a typical setup is:

```bash
npm install -D @tanstack/vite-config @tanstack/eslint-config
```

Add `@tanstack/typedoc-config` if you publish reference docs, and `@tanstack/publish-config` for the release script.

## 14: What output formats does the Vite setup produce?

By default it produces ESM and CommonJS. ESM files go to `dist/esm` and CommonJS files go to `dist/cjs`, with `.d.ts` files for ESM and `.d.cts` files for CommonJS. You can turn CommonJS off with the `cjs: false` option.

## 15: What does the outDir option control?

It sets the folder where the build writes its files. The default is `dist`. The Vite build and the type declaration output both use this folder as their base.

## 16: What does the entry option do in tanstackViteConfig?

It is the file, or list of files, that Vite starts from, for example `./src/index.ts`. Every module reachable from the entry is included in the build. You set it on every call, because the function has no default for it.

## 17: What is the srcDir option used for?

It tells the type generator where your source code lives, for example `./src`. The declaration files are produced from this folder. It is required, so you always set it.

## 18: Why does the Vite config use preserveModules?

With `preserveModules` on, each source file becomes its own output file, and the folder layout stays the same. Consumers can import a single module, and tools that read the source structure keep working. It is set through both `rollupOptions` and `rolldownOptions` so it works with Vite 7 and Vite 8.

## 19: Does the Vite build minify the output?

No. The config sets `minify: false` and `sourcemap: true`. Libraries are usually consumed by an app bundler, which does its own minification, so the library output stays readable and maps back to source.

## 20: What does the flat config format mean for ESLint?

Flat config is the ESLint format where the config file exports an array of objects in one file, instead of the older `.eslintrc` files. ESLint 9 uses flat config by default. The `tanstackConfig` value is written in this format.

## 21: How do you use tanstackConfig in a project with its own rules?

Spread the shared array first, then add your own objects. Later entries win for the same rule:

```js
// eslint.config.js
import { tanstackConfig } from "@tanstack/eslint-config";

export default [
  ...tanstackConfig,
  {
    rules: {
      "no-console": "warn",
    },
  },
];
```

## 22: Which files does tanstackConfig lint?

It lints `.js`, `.ts` and `.tsx` files with the TypeScript parser. It also lints `.vue` files with `vue-eslint-parser`. Other file types are not covered by its rules.

## 23: Which folders does tanstackConfig ignore?

It ignores build and generated folders, including `dist`, `build`, `coverage`, `.nx`, `.svelte-kit` and `snap`. It also ignores the timestamped temporary Vite config files that Vite writes during a build.

## 24: What does the node prefer-node-protocol rule check?

The rule `node/prefer-node-protocol` is set to `error` in the shared config. It requires built-in modules to be imported with the `node:` prefix, for example `import { readFile } from 'node:fs/promises'`.

## 25: Why does the ESLint config need a tsconfig file?

The TypeScript rules use type information, so the parser reads your `tsconfig.json`. The config sets `parserOptions.project` to `true`, which means the parser finds the nearest tsconfig for each linted file. A file that no tsconfig includes will not get type-aware linting.

## 26: What does generateReferenceDocs need as input?

It takes an object with a `packages` array. Each entry has a `name`, the `entryPoints` to document, the `tsconfig` to use, and an `outputDir` where the Markdown goes. An optional `exclude` list and a top-level `gitBranch` are also supported.

## 27: Which Typedoc plugins does the typedoc config use?

It loads `typedoc-plugin-markdown` to write Markdown, and `typedoc-plugin-frontmatter` to add frontmatter to each page. It also loads a small custom settings file that adds an `id` and a `title` to each page's frontmatter.

## 28: What does the DO NOT EDIT comment in the generated docs mean?

The typedoc config adds a comment at the top of every generated page and at the index page. The comment says the page comes from the type comments in the source. The fix belongs in the source doc comments, because any edit to the generated file is overwritten the next time the docs run.

## 29: What does the publish function need as input?

It takes an options object. The required fields are `branchConfigs`, `packages` and `rootDir`. `packages` is a list of objects with a `name` and a `packageDir`. The optional fields are `branch`, `tag` and `ghToken`.

## 30: Why is the first package in the publish packages list special?

The docs say the first package is used as the versioner. The publish script reads its latest version and its commit history to decide the next version. Every changed package then gets that same new version number.

## 31: What does branchConfigs do in publish?

It maps each branch name to a settings object. The script looks up the current branch in this map. Each entry has a `prerelease` flag and an optional `previousVersion` flag. Only branches listed here can be released.

## 32: What is a prerelease branch in the publish setup?

A branch with `prerelease: true` publishes prerelease versions. The script calls `semver.inc` with the prerelease identifier set to the branch name, so a `beta` branch produces versions such as `1.2.0-beta.0`. A GitHub release for these is marked as a prerelease.

## 33: Which npm dist-tag does a release from main use?

The `latest` tag. The script checks whether the branch is `main` and uses `latest` in that case. Other branches use `previous` when `previousVersion` is set, and otherwise use the branch name as the tag.

## 34: What tools must be installed to run the publish script?

Git and pnpm are used on every run, because the script calls `git` and `pnpm publish`. The `gh` CLI is also needed when you pass a `ghToken`, because the GitHub release step runs `gh release create`.

## 35: What does rootDir mean in publish?

It is the path to the root of your repository. The script joins it with each package's `packageDir` to find where each package lives on disk.

## 36: Which Node.js version does the config package require?

The `@tanstack/config` package declares `engines.node` as `>=18`. Check the engines field of each sub-package before you pick a Node version for CI, since each one can declare its own requirements.

## 37: Is TanStack Config a runtime dependency of the apps that use it?

No. It is a development tool. Install it as a dev dependency. The code it builds goes into your library's `dist` folder, and the tools only run during development, lint, docs and release.

## 38: Why does generateReferenceDocs take a gitBranch option?

Typedoc builds links to your source code on GitHub. The `gitBranch` option sets which branch those links point to. If you leave it out, the code uses `main`.

## 39: Which Vite version does the latest vite-config expect?

Its peer dependency is `vite` version `^8.0.0`. The umbrella package still pins an older vite-config and uses Vite 7 as its own dev dependency, so check the versions in your lockfile when you mix the two.

## 40: How do you import the umbrella package subpaths?

Import from the subpath that matches the tool you need:

```ts
import { tanstackViteConfig } from "@tanstack/config/vite";
import { tanstackConfig } from "@tanstack/config/eslint";
```

This works, but the same functions come from the sub-packages with newer versions, so new projects should use the sub-packages.

# Moderate Questions (41-80)

## 41: How do you add TanStack Config to an existing library?

Install the sub-packages you need, then add one config file for each tool. A typical library gets a `vite.config.ts` that calls `tanstackViteConfig`, an `eslint.config.js` that spreads `tanstackConfig`, and a `build` script that runs Vite. Check that your `package.json` has the right `exports`, `types` and `files` fields, because the build output has to match them.

## 42: How do you point the Vite build at several entry points?

Pass an array to `entry`. Each file is built as its own entry, and `preserveModules` keeps the folder structure:

```ts
// vite.config.ts
import { tanstackViteConfig } from "@tanstack/vite-config";

export default tanstackViteConfig({
  entry: ["./src/index.ts", "./src/utils.ts"],
  srcDir: "./src",
});
```

## 43: How do you leave test files out of the type declarations?

Use the `exclude` option. It takes a list of paths that the declaration generator skips:

```ts
export default tanstackViteConfig({
  entry: "./src/index.ts",
  srcDir: "./src",
  exclude: ["./src/tests"],
});
```

The test files still need to pass the type check if they are in the tsconfig, so keep them out of the source folder that the build reads.

## 44: What do the externalDeps and bundledDeps options do?

`externalDeps` adds packages that should stay as imports in the output, in case the automatic detection misses them. `bundledDeps` lists packages that should be bundled into the output even though they appear in `dependencies`. Both accept strings or regular expressions.

## 45: Why does the Vite build externalize dependencies by default?

Library output should not bundle its dependencies, because the app that installs the library already has them in its own tree. The build uses `vite-plugin-externalize-deps` to mark dependencies as external. Bundling them again can cause two copies of the same code in one app.

## 46: What does the ensureImportFileExtension step do?

It rewrites relative imports in the declaration files so they end in `.js` for ESM, or `.cjs` for CommonJS. Node's ESM loader needs full file extensions in relative imports. For example, `import { foo } from './foo'` becomes `import { foo } from './foo.js'`.

## 47: Why does the type generation stop the build on errors?

The `afterDiagnostic` hook prints "Please fix the above type errors" and exits with code 1 when the type check reports any diagnostic. A library with broken types should not publish, so the build fails early.

## 48: What does the internalDeclarations option do?

It writes a second set of declarations into an `internal` folder, or into a folder you name. These declarations keep members marked `@internal`, which the normal output removes. Use it for packages in a monorepo where a sibling package needs those members through a custom export condition. Most libraries do not need it.

## 49: What does the beforeWriteDeclarationFile option do?

It is a hook that receives each declaration file path and its text. You can return changed text, and the build writes that instead. Use it when a generated declaration needs a small fix that the type generator cannot do itself.

## 50: What does the tsconfigPath option change?

It points the build and type generator at a tsconfig file other than `./tsconfig.json`. When you set it, the config uses the `vite-tsconfig-paths` plugin to resolve path aliases. When you leave it out, Vite's own `resolve.tsconfigPaths` handles the aliases.

## 51: Why does the declaration output keep path aliases as written?

The Vite config sets `pathsToAliases` to `false`. The code comment says that rewriting tsconfig `paths` into relative paths would point published declarations at source files that are not in the package. The import text in the `.d.ts` files stays as the author wrote it.

## 52: How do you add an extra Vite plugin to tanstackViteConfig?

Use `mergeConfig` from Vite. It merges your extra options into the returned config without losing the plugins that TanStack Config adds:

```ts
import { mergeConfig } from "vite";
import { tanstackViteConfig } from "@tanstack/vite-config";

export default mergeConfig(
  tanstackViteConfig({ entry: "./src/index.ts", srcDir: "./src" }),
  { build: { target: "es2022" } },
);
```

## 53: How do you customize the shared ESLint rules?

Spread the shared array and add an object after it. The later object can turn a rule off or change its level:

```js
// eslint.config.js
import { tanstackConfig } from "@tanstack/eslint-config";

export default [
  ...tanstackConfig,
  {
    rules: {
      "node/prefer-node-protocol": "warn",
    },
  },
];
```

## 54: How does tanstackConfig handle Vue files?

It adds a second config object for `**/*.vue` files. That object uses `vue-eslint-parser` and the same rule set as the TypeScript files. A project with no Vue files still loads the parser, so the Vue support costs a little setup time even when it is not used.

## 55: How do you run ESLint with the shared config?

Add a script that calls the ESLint CLI on your source folder. Because the config is a flat config file, the CLI reads `eslint.config.js` from the project root:

```json
{
  "scripts": {
    "lint": "eslint ./src"
  }
}
```

## 56: How do you generate reference docs in a build script?

Write a small Node script that calls `generateReferenceDocs`, then run it from a `docs` npm script. Because the function is async, `await` it in an ES module:

```js
// scripts/docs.js
import { generateReferenceDocs } from "@tanstack/typedoc-config";

await generateReferenceDocs({
  packages: [
    {
      name: "core",
      entryPoints: ["./src/index.ts"],
      tsconfig: "./tsconfig.json",
      outputDir: "./docs/reference/core",
    },
  ],
});
```

## 57: What does the excludePrivate setting do in Typedoc?

The shared Typedoc settings set `excludePrivate` to `true`. Members marked `private` in TypeScript are left out of the generated pages. Only the public API ends up in the reference docs.

## 58: What do hideGenerator and readme none do in the Typedoc settings?

`hideGenerator` removes the "generated by Typedoc" line from the pages. `readme: 'none'` stops Typedoc from copying your README into the output. Together they keep the generated pages clean.

## 59: Why does the typedoc output folder get deleted on each run?

Before it generates pages, the function removes `outputDir` with `rm` and then creates it again. Old pages from removed exports do not stay behind. Point `outputDir` only at a folder that holds generated docs, because anything inside it is deleted.

## 60: How do you generate docs for several packages in one repo?

Add one entry for each package to the `packages` array. Each entry has its own `entryPoints`, `tsconfig` and `outputDir`. The function runs the packages one after another, and each one gets a fresh output folder.

## 61: How do you set up a beta channel with publish?

Add a `beta` key to `branchConfigs` with `prerelease: true`. Then run the publish script from the `beta` branch:

```js
import { publish } from "@tanstack/publish-config";

await publish({
  rootDir: process.cwd(),
  branchConfigs: {
    main: { prerelease: false },
    beta: { prerelease: true },
  },
  packages: [{ name: "@acme/core", packageDir: "packages/core" }],
  ghToken: process.env.GH_TOKEN,
});
```

The package name here is an example. Use your own packages.

## 62: What does previousVersion do in a branch config?

It marks a branch as a maintenance line for an older major or minor version. When it is set, the script publishes to the npm tag `previous`, so a patch for an old line does not move `latest`. Use it for backports.

## 63: How does publish work out the next version?

It reads the commits since the last git tag and parses each message with `@commitlint/parse`. It maps the result to a patch, minor or major bump, then uses `semver.inc` on the latest tag. The conventional commit format matters, because the bump level comes from the commit type and any breaking change marker.

## 64: What does the manual tag option do?

The `tag` option forces the release version. It must start with `v`, for example `v2.0.0`, and the script parses it with `semver`. If the commits do not call for a release but a tag is set, the script makes a patch release.

## 65: Why should you run publish from a clean working tree?

The script runs `git add -A` and then commits everything it finds. Any unrelated change or local file in the tree goes into the release commit. Commit or stash your work first, and check `git status` before you run it.

## 66: What does publish run for each changed package?

It runs `pnpm publish` in the package folder with `--tag`, `--access=public` and `--no-git-checks`. The tag comes from the branch. The access flag makes scoped packages public on npm.

## 67: What does --no-git-checks do in the publish step?

It skips pnpm's own git checks before publishing. The script makes its own commit and tag, so it does not depend on pnpm's checks. That is one more reason to start from a clean tree, because the script does not check for unrelated changes before it commits.

## 68: How does publish create the GitHub release?

When a `ghToken` is given, the script runs `gh release create` with the new version as the tag and the generated changelog as the notes. The token is passed through the `GH_TOKEN` environment variable. The release is marked as a prerelease when the branch config sets `prerelease`.

## 69: What do you need to know about the publish changelog?

The script builds the changelog from the parsed commits since the last tag. It prints the changelog to the console before it publishes, and uses the same text as the release notes when it creates a GitHub release. Read it before you confirm a release, because it is the record of what went out.

## 70: How do you move from the umbrella package to the sub-packages?

Install the sub-packages, then change each import. The function names stay the same:

```diff
- import { tanstackViteConfig } from '@tanstack/config/vite'
+ import { tanstackViteConfig } from '@tanstack/vite-config'
```

Then remove `@tanstack/config` and run the build and lint again. Read the changelog of each sub-package first, because the sub-packages have moved past the versions the umbrella pins.

## 71: What should you check before you upgrade to vite-config 0.7?

The latest vite-config declares a peer dependency on Vite 8. Your project must use Vite 8, or the peer warning will show up in your install. Check your Vite version and the plugin versions that depend on it before you upgrade.

## 72: What peer dependencies does the latest eslint-config need?

It declares `eslint` as a peer with the range `^9.0.0 || ^10.0.0`. Use ESLint 9 or 10 with the latest version of the shared config. Older ESLint versions do not read flat config files by default.

## 73: What does the typedoc custom settings file add?

It is a small plugin that adds frontmatter fields to each generated page. The fields are `id` and `title`, and both use the name of the exported symbol. The file also adds the DO NOT EDIT comment to each page.

## 74: Why do TanStack packages use the publint check?

The TanStack Config repo runs `publint --strict` in its build test for the umbrella package. Publint checks the `exports`, `types` and `files` fields in `package.json` against the files in the package. A wrong `exports` entry breaks imports for some consumers, so the check catches it before release.

## 75: How do you check a built library before you publish it?

Run the build, then run `publint` on the package folder. Use the `--strict` flag, so warnings fail the check too. Run the check in CI on every pull request, so a bad `exports` field never reaches npm.

## 76: How do you set outDir for a package in a monorepo?

Pass `outDir` to `tanstackViteConfig`. Set it to a path relative to the package, such as `dist`, so each package writes its build inside its own folder. The declaration output follows the same `outDir` value.

## 77: What does the cjs option change in the build?

When `cjs` is `true`, which is the default, the build also writes CommonJS output and matching `.d.cts` declarations. Set `cjs: false` if every consumer uses ESM. Output is smaller and the package has one format to test.

## 78: Why does the ESLint config turn on type-aware parsing?

The parser reads the tsconfig, so lint results match what the compiler sees for each file. The cost is that linting takes longer, because the parser builds a type program for each project.

## 79: How do you fix a lint error for a file that the tsconfig does not include?

Add the file's folder to the `include` list in the tsconfig that covers it. The type-aware rules cannot check a file that no tsconfig includes. Adding the file to `include` is the fix, not turning off the rule.

## 80: How do you test a publish script without releasing anything?

The publish options do not include a dry run flag. Test the script in a throwaway copy of the repo with a private test package name, and point it at a local git remote. Run it there, then check the commit, the tag and the package output before you use the real repo.

# Advanced Questions (81-120)

## 81: How does TanStack Config fit into the wider TanStack ecosystem?

TanStack has many libraries, such as Query, Router and Table. Each one is a separate npm package with its own repo. TanStack Config gives them one shared build, lint, docs and release setup, so the packages look and behave alike. It is a maintenance tool, not a library that app code calls at runtime.

## 82: How does TanStack Config compare with building the setup yourself?

Building your own setup gives you full control, but you must keep the Vite, ESLint, Typedoc and release steps in sync by hand. TanStack Config gives one versioned set of defaults that many packages share. The trade-off is that you accept its defaults, such as `minify: false` and `preserveModules`, and its release flow, unless you extend the config.

## 83: How does TanStack Config compare with a general bundler like tsup or unbuild?

A bundler such as tsup or unbuild only builds code. TanStack Config builds the code, emits declarations with a check that stops the build on type errors, runs lint and docs, and publishes. It is a full maintenance kit, so the scope is wider but each part is more opinionated.

## 84: Why does the Vite config emit separate .d.ts and .d.cts files?

ESM and CommonJS consumers resolve types through different module rules. The ESM declarations are generated with the ESNext module setting, and the CommonJS declarations with Node16. The CommonJS ones are written as `.d.cts` files. Each consumer then sees types that match its module format.

## 85: What is the dual package hazard?

It happens when one app loads both the ESM and the CommonJS build of the same library. Each build holds its own copy of module state, so classes and singletons can differ between the two copies. Keeping `cjs` on is a choice that gives more compatibility, and it also raises this risk. Check that your consumers do not mix the two formats for stateful code.

## 86: Why does the Vite config leave path aliases unchanged in declarations?

Consumers cannot resolve your tsconfig path aliases, because only your repo has that file. If the declarations used an alias, the consumer's type check would fail. The config keeps the import text as written, and the source tree is not part of the published package.

## 87: Why does the Vite config set both rollupOptions and rolldownOptions?

The code sets both `rollupOptions` and `rolldownOptions`. Vite 7 reads the first and Vite 8 uses Rolldown and reads the second. Setting both keeps the same output whichever version the project runs, so the package can move to a new Vite without a second config.

## 88: What is the trade-off of the regex used to add file extensions?

The extension rewrite uses regular expressions, not a full parser. It handles normal `import` and `export from` statements and `import()` calls well. A very unusual import style could be missed, so check the published declarations for the code paths you care about. A full parse would be more exact but slower for every build.

## 89: How does externalizeDeps decide which imports to keep out of the bundle?

By default it works out which imports are dependencies of your package and keeps them external. The config passes `externalDeps` to the plugin's `include` option, which adds names, and `bundledDeps` to its `except` option, which keeps listed packages inside the bundle.

## 90: What is the risk of bundling a dependency on purpose?

A bundled copy does not share state with the copy the app already has. A bundled library that expects one shared instance, such as a store or a context, can break. Bundle only small helpers that you own, and keep shared runtime libraries external.

## 91: Why does a small ESLint config matter in a large repo?

Each rule runs on every linted file. The type-aware parser reads the project type program, which takes time on large repos. Splitting the repo into packages, each with its own tsconfig, keeps each lint run small. The shared config does not change that cost by itself.

## 92: Why is tanstackConfig a flat config array?

ESLint 9 made flat config the default, and the peer range for the shared config is `^9.0.0 || ^10.0.0`. An array lets a project spread the shared rules and add its own objects in a clear order. Later objects override earlier ones, which makes the override order easy to reason about.

## 93: Why does the shared config use the @stylistic plugin?

ESLint removed its core formatting rules in version 9. The `@stylistic` plugin is the maintained place for those rules, so the shared config loads it and applies its rules from the stylistic module. Your project then keeps formatting checks even after the core rules are gone.

## 94: What does the typedoc cleanup step risk in a CI job?

The `rm` call deletes the whole `outputDir` before it writes new pages. If the path is wrong, for example `./src`, the job deletes source code. Check the path in review, and keep generated docs in their own folder under version control or in build output only.

## 95: How do you keep generated Typedoc pages in sync with the code?

Run `generateReferenceDocs` as part of the docs build, then fail the CI job if the output changed and was not committed. This catches a commit that changed an exported type without updating the reference pages. The DO NOT EDIT comment tells readers where to make the fix.

## 96: What is a good way to check the Typedoc output of a monorepo?

Generate docs for one package at a time while you work on it. Keep the `packages` list in the script in sync with the packages that have public APIs. Remove packages that you no longer publish from the list, so the docs match what ships.

## 97: How does publish compute a version when the commits are mixed?

It maps each parsed commit to a release level of patch, minor or major, and the release uses one level for the whole run. Read the changelog output before you confirm, because a single unexpected commit can change the level and the version number.

## 98: What does the release commit contain?

The script runs `git add -A` and commits with a release message that includes the new version. Every change in the working tree goes into that commit. The commit and tag are pushed only after the npm publish step finishes.

## 99: What goes wrong if publish fails halfway through the npm loop?

The script commits before it publishes, and it publishes packages one at a time. If the second package fails, the first package is already on npm and the commit exists only on your machine. The fix is to correct the problem and publish the rest by hand, not to publish the same version again. npm does not allow a version number to be published twice.

## 100: What does a partial publish mean for version numbers?

Once a version is on npm, that number is used up. A retry must move to the next number, or the retry fails. When a release is partly done, the usual recovery is to publish the missing packages under a new version, or to accept the mismatch and write it down. Either way, the version that already reached npm stays as it is.

## 101: How should you pass the GitHub token to the publish script?

Pass it from an environment variable, such as `process.env.GH_TOKEN`, and never write it into the repo. The script forwards the token to `gh` through the `GH_TOKEN` environment variable of the child process. Keep the token scope as small as the release needs.

## 102: What security risk comes with the add-everything commit step?

A file such as `.env` or a local key file in the working tree gets committed and pushed with the release. Add the file to `.gitignore`, and run a secret scan in CI before the release job. Checking `git status` before the run is the simplest guard.

## 103: Why pin exact versions of the TanStack Config packages?

A new release of a shared tool can change the build output or the lint rules. Pinning the version in the lockfile, and upgrading on purpose, makes each change visible in one pull request. Floating ranges make a release differ from one machine to the next.

## 104: What is the design trade-off of sub-packages instead of one package?

Each tool has its own peer dependencies. The Vite config needs Vite 8, while the ESLint config accepts ESLint 9 or 10. Separate packages let each one move at its own pace, and a project installs only the tools it uses. The cost is more packages to keep in step, which the umbrella package was meant to hide.

## 105: What is the design trade-off of an umbrella package?

An umbrella package is easy to install, because one name brings all the tools. The cost is that it pins old versions of each sub-package, so it lags behind them. A project that uses both the umbrella and a sub-package can get two copies of the same tool at different versions.

## 106: What would you check before you upgrade the vite-config package in a library?

Check the peer dependency on Vite, and whether your Vite version is in range. Then run the build and inspect the `dist` folder for the expected `esm` and `cjs` files. Finally run `publint --strict` and a test install in a sample app, because a build can pass while the published exports are wrong.

## 107: A consumer reports that the published declarations import from src. What do you check?

Check the `entry` and `srcDir` options first, and confirm that the declaration files in `dist` come from the built output. Then look for imports in your source that point at a path that is not in the package. Keep alias paths out of exported types, or make the type reachable through a public export.

## 108: A consumer on Node ESM gets a module not found error on a relative import. What do you check?

Look at the published `.js` file for a relative import with no extension. The extension rewrite only touches the declaration files. The JavaScript output keeps the import text from your source. Add the explicit `.js` extension to relative imports in your source, rebuild, and run the published package in plain Node to confirm the fix.

## 109: Lint passes on your machine but fails in CI on a type-aware rule. What do you check?

Compare the tsconfig each run reads. A file that is included in one tsconfig and missing from another gets different lint results. Make sure CI installs the same versions from the lockfile, and that the working directory and tsconfig paths match your local setup.

## 110: The published reference docs show an old function after a refactor. What happened?

The docs were not generated after the change, or they were generated into a folder that the site does not read. Put `generateReferenceDocs` in the same build step as the site, so each build starts with fresh output. The fresh output starts from an empty folder because the function deletes it first.

## 111: How do you check that the Vite build output is correct?

Run the build, then inspect the `dist` folder for the expected `esm` and `cjs` files and the `.d.ts` and `.d.cts` declarations. Run `publint --strict` on the package folder. Then install the package into a small test project and import it from both ESM and CommonJS.

## 112: What is the performance cost of the Vite declaration setup?

The config runs the declaration plugin once for each output: ESM, CommonJS and the optional internal output. Each run does its own type emit, so a large library with `cjs` and `internalDeclarations` on takes longer to build. Turn off the outputs you do not need to keep the build fast.

## 113: Why do all changed packages in a release get one version number?

The publish script uses the version it computed from the first package, and it applies that version to each changed package. Packages in a monorepo move together, so consumers can match versions across the family. The cost is that a small change in one package gives every changed package the same new version number.

## 114: What can break when you use a branch name as a prerelease identifier?

The branch name becomes the prerelease identifier in the version string. A name with characters that the semver format does not allow, such as a slash in `feature/x`, can make `semver.inc` fail or create an unusual version. Use simple branch names for prerelease channels, such as `beta` or `next`.

## 115: When should you turn off the CommonJS output?

Turn it off when every consumer of the package uses ESM, for example a package that only ESM bundlers and ESM Node apps load. The build then produces one format, the package is smaller, and the dual package hazard goes away. Keep it on if older tools still load the package with `require`.

## 116: How do you handle a @internal member that the public types should not show?

Mark the member with `@internal` in its doc comment. The default declarations remove it, so consumers do not see it. If a sibling package in the monorepo needs the member, turn on `internalDeclarations` and point that sibling at the internal output through a custom export condition.

## 117: What would you check before you upgrade eslint-config to 0.5?

Check the peer range for ESLint, which is `^9.0.0 || ^10.0.0`. Then run lint on the whole repo, because a rule change can add new errors. Fix the new errors or add a documented override in your own config, so the upgrade is one clean pull request.

## 118: How would you explain TanStack Config to a new team member?

It is one shared set of tools for building, linting, documenting and publishing a TanStack-style npm package. Each tool is a separate package, and the umbrella package is deprecated. Start by reading the config file of one package in the repo, then run its build, lint and publish scripts on a branch to see each step.

## 119: What would you improve if you maintained a setup based on TanStack Config?

Pin the versions and upgrade on purpose. Set `tsconfig` and `srcDir` explicitly so nothing depends on a default. Add `publint --strict` and a test install to CI. Check `git status` before the publish script runs, since its commit step adds every change in the working tree.

## 120: What is the main risk when you move a project to TanStack Config?

The biggest risk is the publish step, because it commits, tags and publishes in one run. A wrong branch config or a dirty working tree can release the wrong version or the wrong files. Test the flow in a throwaway repo first, then run the real release from a clean `main` branch with the token passed in the environment.
