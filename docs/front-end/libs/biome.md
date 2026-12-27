# Biome Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about Biome: 50 easy, 50 moderate and 50 advanced. The answers target Biome 2.x, using the 2.6.10 release as the reference. Config examples use `biome.json` and the Biome CLI, which is the setup most projects use today.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Biome?](#1-what-is-biome)
- [2: Which languages does Biome support?](#2-which-languages-does-biome-support)
- [3: What are the main parts of the Biome toolchain?](#3-what-are-the-main-parts-of-the-biome-toolchain)
- [4: How do you install Biome in a project?](#4-how-do-you-install-biome-in-a-project)
- [5: What does biome init create?](#5-what-does-biome-init-create)
- [6: What does the $schema key in biome.json do?](#6-what-does-the-schema-key-in-biomejson-do)
- [7: What is the difference between biome.json and biome.jsonc?](#7-what-is-the-difference-between-biomejson-and-biomejsonc)
- [8: What does biome check do?](#8-what-does-biome-check-do)
- [9: What is the difference between biome format, biome lint and biome check?](#9-what-is-the-difference-between-biome-format-biome-lint-and-biome-check)
- [10: How do you format files with Biome?](#10-how-do-you-format-files-with-biome)
- [11: How do you apply lint fixes?](#11-how-do-you-apply-lint-fixes)
- [12: What does biome ci do?](#12-what-does-biome-ci-do)
- [13: What are the lint rule groups?](#13-what-are-the-lint-rule-groups)
- [14: What does the recommended setting mean for the linter?](#14-what-does-the-recommended-setting-mean-for-the-linter)
- [15: What are nursery rules?](#15-what-are-nursery-rules)
- [16: How do you turn off a single lint rule?](#16-how-do-you-turn-off-a-single-lint-rule)
- [17: What severity levels can a rule have?](#17-what-severity-levels-can-a-rule-have)
- [18: How do you set a whole rule group to one severity?](#18-how-do-you-set-a-whole-rule-group-to-one-severity)
- [19: How do you suppress a single lint diagnostic in code?](#19-how-do-you-suppress-a-single-lint-diagnostic-in-code)
- [20: Why does a biome-ignore comment need a reason?](#20-why-does-a-biome-ignore-comment-need-a-reason)
- [21: Where can you find the documentation for a lint rule?](#21-where-can-you-find-the-documentation-for-a-lint-rule)
- [22: What is the default indent style in Biome's formatter?](#22-what-is-the-default-indent-style-in-biomes-formatter)
- [23: How do you switch the formatter to tabs?](#23-how-do-you-switch-the-formatter-to-tabs)
- [24: What is the default line width?](#24-what-is-the-default-line-width)
- [25: How do you change JavaScript quotes to single quotes?](#25-how-do-you-change-javascript-quotes-to-single-quotes)
- [26: How do you make the formatter drop semicolons where it can?](#26-how-do-you-make-the-formatter-drop-semicolons-where-it-can)
- [27: What does formatter.lineEnding control?](#27-what-does-formatterlineending-control)
- [28: How do you turn off the formatter completely?](#28-how-do-you-turn-off-the-formatter-completely)
- [29: How do you turn off the linter completely?](#29-how-do-you-turn-off-the-linter-completely)
- [30: What does files.includes do?](#30-what-does-filesincludes-do)
- [31: What does vcs.enabled do?](#31-what-does-vcsenabled-do)
- [32: What does files.ignoreUnknown do?](#32-what-does-filesignoreunknown-do)
- [33: How do you run Biome on a few specific files?](#33-how-do-you-run-biome-on-a-few-specific-files)
- [34: How do you make VS Code format files with Biome?](#34-how-do-you-make-vs-code-format-files-with-biome)
- [35: What does the organize imports action do?](#35-what-does-the-organize-imports-action-do)
- [36: How do you check which Biome version is installed?](#36-how-do-you-check-which-biome-version-is-installed)
- [37: What does Biome do with a JSON file?](#37-what-does-biome-do-with-a-json-file)
- [38: Is Biome written in JavaScript?](#38-is-biome-written-in-javascript)
- [39: Does Biome replace Prettier?](#39-does-biome-replace-prettier)
- [40: What exit code does biome check return when it finds errors?](#40-what-exit-code-does-biome-check-return-when-it-finds-errors)
- [41: What does biome migrate do?](#41-what-does-biome-migrate-do)
- [42: Can Biome read an ESLint config?](#42-can-biome-read-an-eslint-config)
- [43: How do you run Biome with a specific config file?](#43-how-do-you-run-biome-with-a-specific-config-file)
- [44: What does the formatter do with comments?](#44-what-does-the-formatter-do-with-comments)
- [45: What is idempotent formatting?](#45-what-is-idempotent-formatting)
- [46: What is the main benefit of using one tool instead of several?](#46-what-is-the-main-benefit-of-using-one-tool-instead-of-several)
- [47: Where does Biome look for its config file?](#47-where-does-biome-look-for-its-config-file)
- [48: How do you make Biome skip a folder completely?](#48-how-do-you-make-biome-skip-a-folder-completely)
- [49: What is the difference between a rule that is "error" and one that is "warn" in CI?](#49-what-is-the-difference-between-a-rule-that-is-error-and-one-that-is-warn-in-ci)
- [50: What is the first command you would run in a new project that uses Biome?](#50-what-is-the-first-command-you-would-run-in-a-new-project-that-uses-biome)

### Moderate Questions (51-100)

- [51: What is the overrides key in biome.json?](#51-what-is-the-overrides-key-in-biomejson)
- [52: How do overrides differ from nested configs?](#52-how-do-overrides-differ-from-nested-configs)
- [53: What does the extends key do?](#53-what-does-the-extends-key-do)
- [54: What does extends "//" mean?](#54-what-does-extends--mean)
- [55: What does the root key do in a nested config?](#55-what-does-the-root-key-do-in-a-nested-config)
- [56: How do you set options for a lint rule that takes them?](#56-how-do-you-set-options-for-a-lint-rule-that-takes-them)
- [57: What is a linter domain?](#57-what-is-a-linter-domain)
- [58: How do you enable the React domain?](#58-how-do-you-enable-the-react-domain)
- [59: When does Biome enable a domain automatically?](#59-when-does-biome-enable-a-domain-automatically)
- [60: What does the useExhaustiveDependencies rule check?](#60-what-does-the-useexhaustivedependencies-rule-check)
- [61: What does useHookAtTopLevel catch?](#61-what-does-usehookattoplevel-catch)
- [62: What does the test domain do?](#62-what-does-the-test-domain-do)
- [63: What does the playwright domain add?](#63-what-does-the-playwright-domain-add)
- [64: What does the next domain do?](#64-what-does-the-next-domain-do)
- [65: What is the project domain and why can it be slow?](#65-what-is-the-project-domain-and-why-can-it-be-slow)
- [66: What does the types domain do?](#66-what-does-the-types-domain-do)
- [67: How do you migrate from Prettier to Biome?](#67-how-do-you-migrate-from-prettier-to-biome)
- [68: How do Prettier options map to Biome options?](#68-how-do-prettier-options-map-to-biome-options)
- [69: How do you use Biome with lint-staged?](#69-how-do-you-use-biome-with-lint-staged)
- [70: What scripts should a package.json have for Biome?](#70-what-scripts-should-a-packagejson-have-for-biome)
- [71: What does the --changed flag do?](#71-what-does-the---changed-flag-do)
- [72: What does the --since flag do?](#72-what-does-the---since-flag-do)
- [73: What does --error-on-warnings change?](#73-what-does---error-on-warnings-change)
- [74: How do you ignore a block of code for the formatter only?](#74-how-do-you-ignore-a-block-of-code-for-the-formatter-only)
- [75: How do you keep a whole file out of the formatter?](#75-how-do-you-keep-a-whole-file-out-of-the-formatter)
- [76: What does the --unsafe flag change?](#76-what-does-the---unsafe-flag-change)
- [77: What is the purpose of assist actions?](#77-what-is-the-purpose-of-assist-actions)
- [78: How do you enable import organizing in Biome 2.x?](#78-how-do-you-enable-import-organizing-in-biome-2x)
- [79: What does the files.maxSize key do?](#79-what-does-the-filesmaxsize-key-do)
- [80: How do you configure Biome for TypeScript files only?](#80-how-do-you-configure-biome-for-typescript-files-only)
- [81: What is javascript.formatter.trailingCommas?](#81-what-is-javascriptformattertrailingcommas)
- [82: What does javascript.formatter.arrowParentheses control?](#82-what-does-javascriptformatterarrowparentheses-control)
- [83: How do you set JSX quotes?](#83-how-do-you-set-jsx-quotes)
- [84: Where do CSS formatter settings live in biome.json?](#84-where-do-css-formatter-settings-live-in-biomejson)
- [85: How do you exclude generated code from linting?](#85-how-do-you-exclude-generated-code-from-linting)
- [86: What does plugins do in biome.json?](#86-what-does-plugins-do-in-biomejson)
- [87: What file types can Biome plugins use?](#87-what-file-types-can-biome-plugins-use)
- [88: What is GritQL?](#88-what-is-gritql)
- [89: How do you see which plugins are active for which files?](#89-how-do-you-see-which-plugins-are-active-for-which-files)
- [90: What does the --only=plugin flag do?](#90-what-does-the---onlyplugin-flag-do)
- [91: How do you give a team a shared Biome config?](#91-how-do-you-give-a-team-a-shared-biome-config)
- [92: How does a shared config resolve plugin paths?](#92-how-does-a-shared-config-resolve-plugin-paths)
- [93: What is the purpose of the vcs.root key?](#93-what-is-the-purpose-of-the-vcsroot-key)
- [94: How do you choose between files.includes and vcs.useIgnoreFile?](#94-how-do-you-choose-between-filesincludes-and-vcsuseignorefile)
- [95: What does the --no-errors-on-unmatched flag do?](#95-what-does-the---no-errors-on-unmatched-flag-do)
- [96: Why run the formatter and the linter in one command?](#96-why-run-the-formatter-and-the-linter-in-one-command)
- [97: What does linter.rules.all do?](#97-what-does-linterrulesall-do)
- [98: What does the --files-ignore-unknown flag do?](#98-what-does-the---files-ignore-unknown-flag-do)
- [99: What is the risk of running ESLint and Biome on the same files?](#99-what-is-the-risk-of-running-eslint-and-biome-on-the-same-files)
- [100: What happens when the root config and a nested config set the same rule?](#100-what-happens-when-the-root-config-and-a-nested-config-set-the-same-rule)

### Advanced Questions (101-150)

- [101: Why is Biome fast compared with ESLint and Prettier?](#101-why-is-biome-fast-compared-with-eslint-and-prettier)
- [102: What is a lossless syntax tree and why does Biome use one?](#102-what-is-a-lossless-syntax-tree-and-why-does-biome-use-one)
- [103: How does a lint rule report a problem?](#103-how-does-a-lint-rule-report-a-problem)
- [104: What is the difference between a safe fix and an unsafe fix?](#104-what-is-the-difference-between-a-safe-fix-and-an-unsafe-fix)
- [105: How does the project domain affect performance on a large repo?](#105-how-does-the-project-domain-affect-performance-on-a-large-repo)
- [106: How does the types domain differ from running tsc?](#106-how-does-the-types-domain-differ-from-running-tsc)
- [107: What does the biome-ignore audit look at?](#107-what-does-the-biome-ignore-audit-look-at)
- [108: Why is a blanket suppression a bad practice?](#108-why-is-a-blanket-suppression-a-bad-practice)
- [109: How would you roll out Biome to a large legacy codebase?](#109-how-would-you-roll-out-biome-to-a-large-legacy-codebase)
- [110: Why should a team pin the exact Biome version?](#110-why-should-a-team-pin-the-exact-biome-version)
- [111: How does Biome handle a monorepo with several packages?](#111-how-does-biome-handle-a-monorepo-with-several-packages)
- [112: How would you share one config across many repositories?](#112-how-would-you-share-one-config-across-many-repositories)
- [113: What is a GritQL plugin used for?](#113-what-is-a-gritql-plugin-used-for)
- [114: How is a JavaScript plugin different from a GritQL plugin?](#114-how-is-a-javascript-plugin-different-from-a-gritql-plugin)
- [115: Can ESLint plugins run inside Biome?](#115-can-eslint-plugins-run-inside-biome)
- [116: How close is Biome's formatter to Prettier's output?](#116-how-close-is-biomes-formatter-to-prettiers-output)
- [117: How do you diagnose a rule that does not fire?](#117-how-do-you-diagnose-a-rule-that-does-not-fire)
- [118: How do you debug a nested config that does not seem to apply?](#118-how-do-you-debug-a-nested-config-that-does-not-seem-to-apply)
- [119: How do you speed up Biome in a very large repository?](#119-how-do-you-speed-up-biome-in-a-very-large-repository)
- [120: What does files.maxSize protect against?](#120-what-does-filesmaxsize-protect-against)
- [121: How does Biome decide which files to read?](#121-how-does-biome-decide-which-files-to-read)
- [122: How do rule options interact with overrides?](#122-how-do-rule-options-interact-with-overrides)
- [123: What are the trade-offs of turning on all domains?](#123-what-are-the-trade-offs-of-turning-on-all-domains)
- [124: Why might the editor and the CLI report different results?](#124-why-might-the-editor-and-the-cli-report-different-results)
- [125: How do you handle a formatter rule that conflicts with team style?](#125-how-do-you-handle-a-formatter-rule-that-conflicts-with-team-style)
- [126: How does Biome handle Markdown or YAML files?](#126-how-does-biome-handle-markdown-or-yaml-files)
- [127: What is the safest way to apply unsafe lint fixes?](#127-what-is-the-safest-way-to-apply-unsafe-lint-fixes)
- [128: How would you write a lint rule for a banned import?](#128-how-would-you-write-a-lint-rule-for-a-banned-import)
- [129: How does Biome treat generated code in a pull request?](#129-how-does-biome-treat-generated-code-in-a-pull-request)
- [130: What changed in Biome 2.0 for file selection?](#130-what-changed-in-biome-20-for-file-selection)
- [131: What happens when a nursery rule graduates?](#131-what-happens-when-a-nursery-rule-graduates)
- [132: How do you handle breaking rule changes between releases?](#132-how-do-you-handle-breaking-rule-changes-between-releases)
- [133: Why does Biome not type check code?](#133-why-does-biome-not-type-check-code)
- [134: How does Biome compare with ESLint's plugin ecosystem?](#134-how-does-biome-compare-with-eslints-plugin-ecosystem)
- [135: What are the trade-offs of replacing ESLint and Prettier with Biome?](#135-what-are-the-trade-offs-of-replacing-eslint-and-prettier-with-biome)
- [136: How would you design a CI pipeline for Biome?](#136-how-would-you-design-a-ci-pipeline-for-biome)
- [137: How do you keep pre-commit hooks fast with Biome?](#137-how-do-you-keep-pre-commit-hooks-fast-with-biome)
- [138: What is the role of the assist key in a shared config?](#138-what-is-the-role-of-the-assist-key-in-a-shared-config)
- [139: How does Biome handle files with a BOM or unusual line endings?](#139-how-does-biome-handle-files-with-a-bom-or-unusual-line-endings)
- [140: How do you make Biome's output match in every editor?](#140-how-do-you-make-biomes-output-match-in-every-editor)
- [141: How would you handle a team member who keeps adding suppressions?](#141-how-would-you-handle-a-team-member-who-keeps-adding-suppressions)
- [142: How do you handle a noisy React hooks rule?](#142-how-do-you-handle-a-noisy-react-hooks-rule)
- [143: How does the Next.js domain help a Next.js project?](#143-how-does-the-nextjs-domain-help-a-nextjs-project)
- [144: How does the Turborepo domain help a monorepo?](#144-how-does-the-turborepo-domain-help-a-monorepo)
- [145: How would you migrate a Jest suite to Biome's test domain rules?](#145-how-would-you-migrate-a-jest-suite-to-biomes-test-domain-rules)
- [146: What should you do about ESLint rules with no Biome equivalent?](#146-what-should-you-do-about-eslint-rules-with-no-biome-equivalent)
- [147: How would you test a custom Biome rule before rolling it out?](#147-how-would-you-test-a-custom-biome-rule-before-rolling-it-out)
- [148: How do you keep a Biome config readable as it grows?](#148-how-do-you-keep-a-biome-config-readable-as-it-grows)
- [149: When would you keep ESLint next to Biome?](#149-when-would-you-keep-eslint-next-to-biome)
- [150: How would you introduce Biome in a 500,000-line repo?](#150-how-would-you-introduce-biome-in-a-500000-line-repo)

---

# Easy Questions (1-50)

## 1: What is Biome?

Biome is a toolchain for web projects. It has a code formatter, a linter, and a set of "assist" actions such as sorting imports. It is written in Rust and is meant to replace a combination of tools like ESLint and Prettier with one tool and one config file.

## 2: Which languages does Biome support?

Biome handles JavaScript, JSX, TypeScript, TSX, JSON, JSONC and CSS, and it has GraphQL support as well. Some languages, such as HTML, are newer and still experimental. Check the language docs for the version you use.

## 3: What are the main parts of the Biome toolchain?

The formatter rewrites code to a consistent style. The linter reports code that is likely wrong or hard to maintain, and it can fix some of those problems. Assist actions handle source changes like organizing imports and sorting keys. The `biome check` command runs all three together.

## 4: How do you install Biome in a project?

Install it as a dev dependency, and pin the exact version so every machine formats the same way:

```bash
npm install --save-dev --save-exact @biomejs/biome
npx biome init
```

## 5: What does biome init create?

It creates a `biome.json` file in the current folder. That file holds the formatter, linter, and file selection settings. You can also name the file `biome.jsonc` if you want to add comments.

## 6: What does the $schema key in biome.json do?

It points the editor at the JSON schema for the Biome version you use. The editor then gives autocomplete and warns about unknown keys.

```json
{
  "$schema": "https://biomejs.dev/schemas/2.6.10/schema.json"
}
```

## 7: What is the difference between biome.json and biome.jsonc?

Both files hold the same settings. The `.jsonc` form allows comments, which helps when you want to explain why a rule is turned off. Biome reads either one, but a project should only keep one of them at the root.

## 8: What does biome check do?

It runs the formatter, the linter, and the assist actions on the files you pass in, or on the whole project if you pass nothing. It is the command most teams put in their scripts and CI pipelines.

## 9: What is the difference between biome format, biome lint and biome check?

`biome format` only checks or writes formatting. `biome lint` only runs lint rules. `biome check` runs both and also applies assist actions like import sorting, so it is the single command to use in most projects.

## 10: How do you format files with Biome?

Use the `--write` flag to apply the changes. Without it, Biome only reports the files that would change.

```bash
npx biome format --write .
```

## 11: How do you apply lint fixes?

Pass `--write` to apply safe fixes. Safe fixes keep the code's behavior the same. Fixes that might change behavior are only applied when you also pass `--unsafe`.

```bash
npx biome lint --write .
npx biome lint --write --unsafe .
```

## 12: What does biome ci do?

It runs the checks in read-only mode and fails with a non-zero exit code when a file is not formatted or has a lint error. It never writes changes, so it is the right command for a CI job that should only verify the code.

## 13: What are the lint rule groups?

Rules are grouped by the kind of problem they find. The groups are `a11y` (accessibility), `complexity`, `correctness`, `nursery`, `performance`, `security`, `style` and `suspicious`. A rule's full name includes its group, for example `lint/suspicious/noConsole`.

## 14: What does the recommended setting mean for the linter?

When `linter.rules.recommended` is `true`, Biome enables the default set of rules that the team considers useful for most projects. It is on by default, and you can turn it off if you want to pick every rule yourself.

## 15: What are nursery rules?

Nursery rules are new or unstable rules that are still being tested. They can change between releases. They are not part of the recommended set, so you have to enable them on purpose.

## 16: How do you turn off a single lint rule?

Set the rule to `"off"` under its group in `linter.rules`:

```json
{
  "linter": {
    "rules": {
      "suspicious": {
        "noConsole": "off"
      }
    }
  }
}
```

## 17: What severity levels can a rule have?

A rule can be `"off"`, `"warn"` or `"error"`. A warning is reported but does not fail the command by default. An error fails the command and makes `biome ci` exit with a non-zero code.

## 18: How do you set a whole rule group to one severity?

Set the group key to a level instead of a rule object. For example, `"style": "warn"` makes every style rule report warnings. Rules you set individually still keep their own level.

## 19: How do you suppress a single lint diagnostic in code?

Put a `biome-ignore` comment on the line before the code, with the full rule name and a reason:

```js
// biome-ignore lint/suspicious/noConsole: needed for the CLI output
console.log("ready");
```

## 20: Why does a biome-ignore comment need a reason?

Biome requires a reason so that the next person reading the code knows why the rule was skipped. A suppression without a reason is reported as a problem. This helps keep suppressions from piling up without explanation.

## 21: Where can you find the documentation for a lint rule?

Each rule has its own page on the Biome website, under the linter rules section. The page lists the group, the default severity, and examples of code that the rule reports and accepts.

## 22: What is the default indent style in Biome's formatter?

Biome uses spaces by default. The indent width is 2 spaces. You can change either with `formatter.indentStyle` and `formatter.indentWidth`.

## 23: How do you switch the formatter to tabs?

Set `formatter.indentStyle` to `"tab"`:

```json
{
  "formatter": {
    "indentStyle": "tab"
  }
}
```

## 24: What is the default line width?

The default `formatter.lineWidth` is 80 characters. Biome wraps lines that go past it when the formatter can break them safely. You can change it with the same key.

## 25: How do you change JavaScript quotes to single quotes?

Set `javascript.formatter.quoteStyle` to `"single"`. JavaScript and TypeScript code is formatted with the setting, and JSX attribute quotes use their own key, `jsxQuoteStyle`.

## 26: How do you make the formatter drop semicolons where it can?

Set `javascript.formatter.semicolons` to `"asNeeded"`. The default is `"always"`, which adds a semicolon at every statement end.

## 27: What does formatter.lineEnding control?

It sets the line break style that the formatter writes. The default is `"lf"`. Teams with Windows users sometimes set it to `"crlf"`, but it is safer to let Git handle line endings.

## 28: How do you turn off the formatter completely?

Set `formatter.enabled` to `false`. Biome will still lint the code, and `biome check` will skip formatting.

## 29: How do you turn off the linter completely?

Set `linter.enabled` to `false`. The formatter keeps working, which is useful when a team only wants formatting for now.

## 30: What does files.includes do?

It limits which files Biome processes. Patterns that start with `!` exclude files, so a value like `["src/**", "!src/generated/**"]` checks the source folder and skips the generated code.

## 31: What does vcs.enabled do?

It tells Biome to use the version control client, which is usually Git. With `vcs.useIgnoreFile` set to `true`, Biome also skips files that match the `.gitignore` rules. The `vcs.clientKind` key sets which client Biome expects.

## 32: What does files.ignoreUnknown do?

When it is `true`, Biome skips files whose type it does not support instead of reporting an error. It is useful when you pass a folder that contains images or other files.

## 33: How do you run Biome on a few specific files?

Pass the paths after the command name. Biome checks only those files and ignores the rest of the project.

```bash
npx biome check src/app.js src/utils/format.ts
```

## 34: How do you make VS Code format files with Biome?

Install the official Biome extension, then set it as the default formatter in the editor settings. Turning on format on save makes the editor run the formatter every time a file is saved.

```json
{
  "editor.defaultFormatter": "biomejs.biome",
  "editor.formatOnSave": true
}
```

## 35: What does the organize imports action do?

It sorts and groups import statements. In Biome 2.x it is an assist action, so you turn it on under `assist.actions.source.organizeImports` instead of a formatter key.

## 36: How do you check which Biome version is installed?

Run the version command through npx, or check the package in node_modules:

```bash
npx biome --version
```

## 37: What does Biome do with a JSON file?

It formats JSON and JSONC files, and it runs lint rules on them too. The same `biome check` command handles JSON, so a project does not need a separate JSON formatter.

## 38: Is Biome written in JavaScript?

No. Biome is written in Rust and compiled to a native binary. The npm package installs that binary for the platform you use, so no JavaScript runtime is needed for the built-in rules.

## 39: Does Biome replace Prettier?

For most JavaScript, TypeScript, JSON and CSS code, Biome's formatter gives output close to Prettier's, so teams can switch with small differences. Some options and edge cases still differ, so a switch should include a review of the first formatting diff.

## 40: What exit code does biome check return when it finds errors?

It returns a non-zero exit code. Scripts and CI jobs use that code to fail. Warnings alone do not fail the command unless you ask Biome to treat warnings as errors.

## 41: What does biome migrate do?

It updates the config file after an upgrade. It renames keys that changed and rewrites settings to the new layout. Run it with `--write` to save the changes:

```bash
npx biome migrate --write
```

## 42: Can Biome read an ESLint config?

Yes. The `biome migrate eslint` command reads an ESLint config and maps the rules that have a Biome equivalent. Rules with no equivalent are reported so you can decide what to do with them.

## 43: How do you run Biome with a specific config file?

Use the `--config-path` option to point at a folder that holds the config file. This is useful in scripts that run Biome from a different folder than the project root.

## 44: What does the formatter do with comments?

It keeps them in place and moves them with the code they belong to. Biome's formatter is designed so that comments are not removed or changed when formatting.

## 45: What is idempotent formatting?

It means formatting a file a second time gives the same result as the first pass. Biome's formatter is idempotent, so running it twice does not keep changing the code. This is why a check that still fails right after a write usually means a file was skipped by the config or the ignore rules.

## 46: What is the main benefit of using one tool instead of several?

There is one config file, one install, one command to run, and one version to upgrade. The tools also agree on the output, so the formatter and linter do not fight each other over the same code.

## 47: Where does Biome look for its config file?

It looks in the current folder and up through its parent folders, and it uses the first `biome.json` or `biome.jsonc` it finds. A nested config can override parts of the root config.

## 48: How do you make Biome skip a folder completely?

Add it to `files.includes` with a `!` pattern, such as `"!dist/**"`. You can also rely on `.gitignore` when `vcs.useIgnoreFile` is turned on.

## 49: What is the difference between a rule that is "error" and one that is "warn" in CI?

In `biome ci` and `biome check`, errors make the command fail. Warnings print in the output but leave the exit code at zero. Teams often start new rules as warnings and move them to errors later.

## 50: What is the first command you would run in a new project that uses Biome?

It depends on the project state, but a common order is `npx biome init`, then `npx biome check .` to see the current state, then `npx biome check --write .` to apply the safe fixes. Reviewing the diff after the write is a good habit.

# Moderate Questions (51-100)

## 51: What is the overrides key in biome.json?

It is a list of blocks that apply different settings to a subset of files. Each block has an `includes` list of glob patterns, plus any formatter, linter or javascript settings that should apply only to those files.

```json
{
  "overrides": [
    {
      "includes": ["**/*.test.ts"],
      "linter": {
        "rules": {
          "suspicious": { "noExplicitAny": "off" }
        }
      }
    }
  ]
}
```

## 52: How do overrides differ from nested configs?

Overrides live in one config file and match files by pattern. A nested config is a separate `biome.json` in a subfolder, and Biome uses it for files in that folder. Nested configs suit monorepos where each package has its own rules.

## 53: What does the extends key do?

It loads one or more shared config files and merges them with the current file. The current file's values win when both set the same key. This lets a team keep one base config and override only what a project needs.

## 54: What does extends "//" mean?

In a nested config, `"//"` means the root config of the project. It tells Biome to start from the top-level settings and then apply the nested file's changes on top.

```json
{
  "root": false,
  "extends": "//"
}
```

## 55: What does the root key do in a nested config?

Setting `"root": false` tells Biome that the file is not the top-level config. Biome then does not treat the folder as a separate project root, and the nested file works together with the root config.

## 56: How do you set options for a lint rule that takes them?

Replace the rule's level string with an object that has a `level` and an `options` key. The options depend on the rule, so check its docs page first.

```json
{
  "linter": {
    "rules": {
      "complexity": {
        "noExcessiveCognitiveComplexity": {
          "level": "error",
          "options": { "maxAllowedComplexity": 15 }
        }
      }
    }
  }
}
```

## 57: What is a linter domain?

A domain is a set of rules tied to a library or framework, such as React, Next.js, Vue or Playwright. Domains group rules that only make sense for that library, so they are not applied to every project.

## 58: How do you enable the React domain?

Add it under `linter.domains`. The value `"recommended"` turns on the domain's default rules, `"all"` turns on every rule in the domain, and `"none"` turns them off.

```json
{
  "linter": {
    "domains": {
      "react": "recommended"
    }
  }
}
```

## 59: When does Biome enable a domain automatically?

When the project lists the matching package as a dependency, Biome turns on that domain's recommended rules. For example, a `react` dependency at version 16 or later enables the React domain. You can override this with `linter.domains`.

## 60: What does the useExhaustiveDependencies rule check?

It checks the dependency array of hooks like `useEffect` and `useCallback` in React. It reports values used inside the hook that are missing from the array, and values in the array that are not used. Missing dependencies are a common source of stale state bugs.

## 61: What does useHookAtTopLevel catch?

It reports React hooks that are called inside a condition, a loop, or a nested function. React requires hooks to run in the same order on every render, so this rule prevents hard-to-find bugs.

## 62: What does the test domain do?

It recognizes common test globals such as `describe`, `it` and `expect` from libraries like Jest, Mocha, Ava and Vitest. Rules in the domain are written to work across those libraries, so you do not need a separate domain per test runner.

## 63: What does the playwright domain add?

It holds best-practice rules for Playwright tests, and it recognizes the Playwright `test` and `expect` globals. It is enabled automatically when `@playwright/test` is a dependency.

## 64: What does the next domain do?

It holds Next.js rules, such as checks about how scripts and hooks are used, and a rule about preconnecting to Google Fonts. It is enabled automatically when Next.js 14 or later is a dependency.

## 65: What is the project domain and why can it be slow?

The project domain analyzes the whole project, not just one file. It can check things like unresolved imports and import cycles. Because it reads many files to answer those questions, it costs more time than file-level rules.

## 66: What does the types domain do?

It turns on project-level analysis that lets Biome infer types. Type-aware rules, such as the one that catches floating promises, use that inference. It is a Biome inference engine, so it is not the same as running the TypeScript compiler.

## 67: How do you migrate from Prettier to Biome?

Remove Prettier and its config, install Biome, and run the Prettier migration command, which reads Prettier options and writes the matching Biome formatter settings:

```bash
npx biome migrate prettier --write
```

Review the formatting diff after the migration, because a few options have no exact match.

## 68: How do Prettier options map to Biome options?

`printWidth` becomes `formatter.lineWidth`, `tabWidth` becomes `formatter.indentWidth`, `useTabs` becomes `formatter.indentStyle`, and `singleQuote` becomes `javascript.formatter.quoteStyle`. Options that have no Biome equivalent are skipped, so the formatting diff after the migration should be reviewed.

## 69: How do you use Biome with lint-staged?

Add a lint-staged entry that runs Biome on the staged files. Use `--write` so the fixes are applied before the commit, and use `--no-errors-on-unmatched` so commits do not fail when no supported files are staged.

```json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx,json,jsonc,css}": [
      "biome check --write --no-errors-on-unmatched --files-ignore-unknown=true"
    ]
  }
}
```

## 70: What scripts should a package.json have for Biome?

A common setup has a read-only check script for CI and a write script for local use:

```json
{
  "scripts": {
    "check": "biome ci .",
    "check:fix": "biome check --write ."
  }
}
```

## 71: What does the --changed flag do?

It limits the run to files that changed compared with the default branch. It depends on VCS integration, so `vcs.enabled` must be set. It is useful in a pull request job that should only check the lines the author touched.

## 72: What does the --since flag do?

It limits the run to files changed since a given Git reference, such as a branch name or a commit. It works the same way as `--changed` but lets you choose the starting point.

```bash
npx biome ci --since=main .
```

## 73: What does --error-on-warnings change?

It makes the command treat warnings as errors, so the exit code becomes non-zero when any warning appears. Teams use it to keep warnings from piling up in a branch that should be clean.

## 74: How do you ignore a block of code for the formatter only?

Use a `biome-ignore format` comment before the node. The formatter then leaves that code as written, but the linter still checks it.

```js
// biome-ignore format: this matrix is easier to read as written
const grid = [1, 0, 0, 0, 1, 0, 0, 0, 1];
```

## 75: How do you keep a whole file out of the formatter?

Add the file to `files.includes` with a `!` pattern, or use an override that sets `formatter.enabled` to `false` for that pattern. The linter keeps checking the file unless you turn it off too.

## 76: What does the --unsafe flag change?

By default, Biome applies only fixes it considers safe. `--unsafe` also applies fixes that may change how the code runs. Those fixes should be reviewed before they are committed.

## 77: What is the purpose of assist actions?

Assist actions are code changes that are not lint errors. They are things like organizing imports or sorting keys. They run through `biome check` and can be turned on or off under the `assist` key.

## 78: How do you enable import organizing in Biome 2.x?

Set `assist.actions.source.organizeImports` to `"on"`. In Biome 1.x this lived under `organizeImports`, so a config from an older version must be moved with `biome migrate`.

## 79: What does the files.maxSize key do?

It sets the largest file size Biome will read. Files above the limit are skipped. This protects the run from large generated bundles or data files.

## 80: How do you configure Biome for TypeScript files only?

Use `files.includes` to target TypeScript files, such as `"**/*.ts"` and `"**/*.tsx"`, or put TypeScript-only settings in an override. Biome formats and lints both JavaScript and TypeScript by default, so this is only needed for special cases.

## 81: What is javascript.formatter.trailingCommas?

It sets whether the formatter adds trailing commas in multi-line lists. The default in Biome 2.x is `"all"`, which adds them wherever the language allows.

## 82: What does javascript.formatter.arrowParentheses control?

It decides whether single-argument arrow functions get parentheses. The default is `"always"`, so `(x) => x` is kept. Setting it to `"asNeeded"` turns it into `x => x`.

## 83: How do you set JSX quotes?

Set `javascript.formatter.jsxQuoteStyle` to `"single"` or `"double"`. It only changes attribute quotes inside JSX, so string literals in normal code still follow `quoteStyle`.

## 84: Where do CSS formatter settings live in biome.json?

They live under the `css` key, which has its own formatter and linter sections. The layout follows the same pattern as the `javascript` key, so a team that knows one can read the other.

## 85: How do you exclude generated code from linting?

Add a `!` pattern in `files.includes` for the generated folder, such as `"!src/generated/**"`. Excluding generated files saves time and avoids noise from code that a team does not edit.

## 86: What does plugins do in biome.json?

It is a top-level list of plugin files that Biome runs in addition to its built-in rules. Each item is a path string, or an object with a `path` and an optional `includes` list that limits the files the plugin runs on.

```json
{
  "plugins": [
    "./no-console-log.grit",
    { "path": "./ts-only.grit", "includes": ["src/**/*.ts"] }
  ]
}
```

## 87: What file types can Biome plugins use?

GritQL plugins use `.grit` files. JavaScript plugins use `.js` or `.ts` files, and that format is still in Developer Preview.

## 88: What is GritQL?

GritQL is a query language for matching code patterns. Biome uses it to write custom lint rules without writing a JavaScript plugin. A GritQL rule describes the pattern to match and the message to show when it matches.

## 89: How do you see which plugins are active for which files?

Run `biome inspect plugins`. It lists the plugins that are enabled and the files each one targets. You can pass `--path` to check one file.

## 90: What does the --only=plugin flag do?

When you run `biome lint --only=plugin`, Biome runs only the plugins and skips the built-in rules. It is useful when you want to test a new custom rule without a wall of other output.

## 91: How do you give a team a shared Biome config?

Publish the config as a file in a shared package or repository, then have each project list it in `extends`. The project overrides only what it needs, so updates to the shared file reach every project.

## 92: How does a shared config resolve plugin paths?

By default, plugin paths in a shared config are resolved relative to the config that extends them. This keeps a shared plugin working when a project uses it from another folder.

## 93: What is the purpose of the vcs.root key?

It sets the folder where Biome looks for the version control metadata, such as `.gitignore`. It is needed when the Git repository root is not the same as the folder that holds `biome.json`.

## 94: How do you choose between files.includes and vcs.useIgnoreFile?

Use `vcs.useIgnoreFile` when `.gitignore` already lists the files to skip, since that avoids repeating the list. Use `files.includes` for rules that only Biome needs to know about, such as skipping a folder that Git tracks but the linter should not read.

## 95: What does the --no-errors-on-unmatched flag do?

It stops the command from failing when none of the paths it was given match a file Biome handles. Hook tools like lint-staged often pass a list that has no supported files, so this flag avoids a failure that has nothing to do with code quality.

## 96: Why run the formatter and the linter in one command?

Running both in one command means the output is checked once, and a file that is formatted and linted in the same pass does not need two separate tool runs. The tools also stay in sync because they share one parser.

## 97: What does linter.rules.all do?

Setting `all` to `true` turns on every rule Biome has, including the nursery rules. Most teams avoid it because it adds many rules that disagree with each other or with the project's style.

## 98: What does the --files-ignore-unknown flag do?

When it is set to `true`, Biome skips files whose type it does not support instead of failing. Hook scripts often pass every staged file, including images and Markdown, so the flag keeps the run clean.

```bash
npx biome check --write --files-ignore-unknown=true src
```

## 99: What is the risk of running ESLint and Biome on the same files?

Both tools may report the same problem, or they may disagree on how to fix it. Formatting rules in ESLint can also clash with Biome's formatter. Most teams either migrate fully or limit ESLint to the rules Biome does not cover.

## 100: What happens when the root config and a nested config set the same rule?

For files inside the nested folder, the nested config's value is the one that applies, because it sits closer to those files. Files outside that folder keep the root config's value. This is why a monorepo package can tighten or relax one rule without touching the rest of the repo.

# Advanced Questions (101-150)

## 101: Why is Biome fast compared with ESLint and Prettier?

Biome is a native binary written in Rust, so it avoids the cost of starting a JavaScript engine. It parses each file once and shares that syntax tree across the formatter, the linter and the assist actions. It also runs work across files in parallel, using the CPU cores on the machine.

## 102: What is a lossless syntax tree and why does Biome use one?

A lossless syntax tree keeps every character of the source, including whitespace, comments and punctuation. The formatter and the fixes need that detail to rewrite code without losing comments or changing spacing that was not touched. Trees that drop this information would make safe rewrites much harder.

## 103: How does a lint rule report a problem?

A rule visits nodes in the syntax tree and emits a diagnostic when a node matches its pattern. The diagnostic records the rule name, the exact span of code, a message, and, when possible, a fix. The reporter then prints the diagnostic with its location.

## 104: What is the difference between a safe fix and an unsafe fix?

A safe fix changes the code without changing what it does, so Biome applies it with `--write`. An unsafe fix may change behavior in edge cases, so Biome only applies it when `--unsafe` is passed. Each rule decides which category its fixes belong to.

## 105: How does the project domain affect performance on a large repo?

The project domain reads the whole module graph to check things such as imports and cycles. On a big repo that means many more files are parsed on every run. Teams that need speed often enable it only in a CI job, or limit the files it scans with `files.includes`.

## 106: How does the types domain differ from running tsc?

The types domain runs Biome's own inference over the project to support type-aware lint rules. It does not produce the same errors as the TypeScript compiler, and it does not replace `tsc --noEmit`. A project that needs full type checking should still run the compiler in its pipeline.

## 107: What does the biome-ignore audit look at?

Biome can report suppression comments that no longer suppress anything. These are stale comments left behind after a fix, and removing them keeps the code honest. A team can treat each stale suppression as a cleanup item in the review.

## 108: Why is a blanket suppression a bad practice?

A suppression with no rule name, or one that silences a whole group, hides future problems in the same spot. Each suppression should name the rule and give a reason. Reviewers should push back on suppressions that add no value, because they make the lint output less useful over time.

## 109: How would you roll out Biome to a large legacy codebase?

First pin the version and commit a formatting-only change, then add the formatter to the editor and CI. Next, enable the linter with rules as warnings and fix the high-value ones. Last, move the rules to errors one group at a time. A `.git-blame-ignore-revs` file can hide the big formatting commit from blame.

## 110: Why should a team pin the exact Biome version?

Formatting output can change between releases, and a change in the formatter can create a large diff across the repo. Pinning with `--save-exact` makes every developer and CI job produce the same output. Upgrades then become a deliberate commit that includes a `biome migrate` step.

## 111: How does Biome handle a monorepo with several packages?

Use a root `biome.json` for the shared settings, then add nested configs in packages that need different rules. Each nested file sets `"root": false` and uses `extends: "//"` to start from the root. Common rules stay in one place, and the packages only hold their own differences.

## 112: How would you share one config across many repositories?

Publish a config file in a shared package or repository and have each project extend it by path. Each project keeps a small `biome.json` that only adds its own changes. Teams should version the shared config and upgrade it on purpose, the same way they handle other shared tools.

## 113: What is a GritQL plugin used for?

It lets a team write a custom rule that matches a code pattern and reports a message. It is useful for team-specific bans, such as calls to an internal helper that is deprecated. GritQL plugins are declared in the `plugins` list and run with the linter.

## 114: How is a JavaScript plugin different from a GritQL plugin?

A GritQL plugin describes a pattern in a declarative query, so it is simple to read and to run. A JavaScript plugin runs code and can express more complex logic, but that format is still in Developer Preview and its API may change. Teams should prefer GritQL until they need something the query language cannot express.

## 115: Can ESLint plugins run inside Biome?

No. Biome has its own rule engine and plugin formats, so ESLint plugins do not run in it directly. Teams that depend on a specific ESLint plugin can keep ESLint for those files or write a Biome rule for the same check.

## 116: How close is Biome's formatter to Prettier's output?

Biome aims to match Prettier for the common JavaScript, TypeScript, JSON and CSS cases. The match is not exact in every edge case, so a migration should include a review of the diff. Pinning the version helps keep those differences stable.

## 117: How do you diagnose a rule that does not fire?

Check the rule's level first, then its group, then the domain setting. Next, check `files.includes` and the `overrides` blocks for the file, because an override can turn the rule off. Also check whether the rule is a nursery rule that needs an explicit opt-in.

## 118: How do you debug a nested config that does not seem to apply?

Check that the nested file sets `"root": false` and `extends` to `"//"` if it should inherit the root settings. Then check that the file is in the folder the nested config covers. Running the check on a single file, with that file's path passed explicitly, shows whether Biome reads it at all.

## 119: How do you speed up Biome in a very large repository?

Limit the paths with `files.includes` so generated and vendored code is skipped. Turn on `vcs.useIgnoreFile` so `.gitignore` entries are not checked. Use `--changed` or `--since` in pull request jobs. Keep the expensive domains to the places that need them.

## 120: What does files.maxSize protect against?

It stops Biome from reading a file that is too large to lint in a reasonable time. Generated bundles, minified files and large data files are common cases. Skipping them keeps the run fast and avoids noisy results on code no one edits by hand.

## 121: How does Biome decide which files to read?

It starts from the files you pass or from the project root. It then applies `files.includes`, the VCS ignore rules when enabled, and the size limit. A file that passes those filters is parsed, and unknown types are either reported or skipped based on `files.ignoreUnknown`.

## 122: How do rule options interact with overrides?

An override can set a rule to a different level or change its options for matched files. The override replaces the value from the root config for that file. Teams should keep overrides small and documented, since a long chain of overrides is hard to reason about.

## 123: What are the trade-offs of turning on all domains?

Each domain adds rules that may not apply to the project, which increases noise. Domains like project and types also add analysis time. Enabling only the domains the project depends on keeps the signal high and the run time reasonable.

## 124: Why might the editor and the CLI report different results?

The editor extension may use a different Biome binary than the one in the project, or it may read a different config file. A version mismatch can change rules and formatting. Pinning the binary in the project and checking the extension's settings usually resolves it.

## 125: How do you handle a formatter rule that conflicts with team style?

Pick one style and set it in `biome.json`, since the formatter has no per-developer style. If one file needs a different layout, use a `biome-ignore format` comment on that block. Avoid turning off the formatter for a whole folder unless the folder is generated code.

## 126: How does Biome handle Markdown or YAML files?

Support for those file types is newer than for JavaScript and JSON, and each has its own config key. Teams that rely on them should check the docs for the version they use. If a file type is not supported, `files.ignoreUnknown` lets the run skip it cleanly.

## 127: What is the safest way to apply unsafe lint fixes?

Run them on a branch, then review the diff file by file. Run the test suite after the fixes, because unsafe fixes can change behavior. Some teams apply them only to a small set of files at a time.

## 128: How would you write a lint rule for a banned import?

Use a GritQL plugin that matches the import statement and reports a message that points to the approved replacement. Scope it to the folders where the ban applies with the plugin's `includes` option. Add a test file that shows the rule fires and that the approved import passes.

## 129: How does Biome treat generated code in a pull request?

It treats generated files like any other file unless they are excluded. The usual approach is to exclude the generated folder in `files.includes`, so the pull request does not show lint noise from files that developers do not edit. Teams can also mark the generated folder in `.gitignore` when it should not be in Git at all.

## 130: What changed in Biome 2.0 for file selection?

Biome 2.0 replaced the older `ignore` and `include` style settings with `files.includes`, which uses `!` patterns for exclusions. Upgrading from 1.x means running `biome migrate` and then checking the new patterns. The migration keeps the intent but can change pattern order, so the results should be reviewed.

## 131: What happens when a nursery rule graduates?

It moves out of the nursery group into a stable group, and its default level may change. A project that enabled it explicitly might see new errors after an upgrade. Teams should read the release notes for each upgrade and pin the version to control when that happens.

## 132: How do you handle breaking rule changes between releases?

Pin the version, read the changelog before upgrading, and run the upgrade in its own branch. Use `biome migrate --write` for config changes, then run the check on the whole repo. If new errors appear, decide per rule whether to fix the code, change the level, or add an override.

## 133: Why does Biome not type check code?

Type checking needs the full TypeScript compiler, and Biome is a fast linter and formatter that focuses on code style and common mistakes. The types domain gives it some type-aware rules, but it does not replace `tsc`. A pipeline should run both.

## 134: How does Biome compare with ESLint's plugin ecosystem?

ESLint has a much larger library of community plugins, which covers many niche frameworks and company rules. Biome covers the most common rules and domains natively, and it is faster and simpler to configure. Teams with heavy reliance on niche plugins may keep ESLint for those checks.

## 135: What are the trade-offs of replacing ESLint and Prettier with Biome?

The gain is one tool, one config, and faster runs. The cost is that some ESLint plugins and Prettier options have no equivalent, and teams need to test formatting differences. A migration plan should list each ESLint rule that is in use and decide whether Biome covers it.

## 136: How would you design a CI pipeline for Biome?

Run `biome ci` on the whole repo for a required check, and run `biome check --changed` only in a fast pre-check if the repo is big. Pin the version in `package.json` and the lockfile. Report warnings in the job summary and make errors fail the job.

## 137: How do you keep pre-commit hooks fast with Biome?

Run lint-staged so only staged files are checked, and use `--write` so fixes go in the commit. Add `--files-ignore-unknown=true` so unsupported files do not stop the hook. Keep the heavy project-level checks out of the hook and leave them to CI.

## 138: What is the role of the assist key in a shared config?

It holds the assist actions a team wants on everywhere, such as organizing imports. Putting it in the shared config means every project sorts imports the same way. Projects that need a different order can override it.

## 139: How does Biome handle files with a BOM or unusual line endings?

The formatter normalizes line endings to the configured `lineEnding`, which defaults to `"lf"`. A file that was saved with another line ending will show a diff after the first format run. Teams should set the line ending once and let Git handle the conversion on checkout.

## 140: How do you make Biome's output match in every editor?

Use the same Biome version in `package.json`, point the editor extension at the project's binary, and keep format on save set to Biome. Checking in `biome.json` gives every editor the same settings. Mismatched versions are the most common cause of editor-only diffs.

## 141: How would you handle a team member who keeps adding suppressions?

Look at the suppressions in review and ask whether the rule is wrong for the project or the code is wrong. If the rule is wrong, change the config. If the code is wrong, fix it. Reviewing the count of suppressions over time shows whether the team is drifting.

## 142: How do you handle a noisy React hooks rule?

Check whether the rule can take options for custom hooks, so the project's own hook names are checked. If a specific hook is intentionally different, use an override or a narrow suppression with a reason. Keep the rule on, since dependency mistakes cause real bugs.

## 143: How does the Next.js domain help a Next.js project?

It adds checks specific to Next.js patterns, such as script and hook usage. It turns on automatically when Next.js is a dependency, so the project gets those checks without extra config. Teams can still turn specific rules off in `linter.rules`.

## 144: How does the Turborepo domain help a monorepo?

It checks for environment variables that a task uses without declaring them in the Turborepo config. Undeclared variables can make cache results wrong, so the check protects the build cache. It turns on when `turbo` is a dependency.

## 145: How would you migrate a Jest suite to Biome's test domain rules?

The test domain works across Jest, Vitest and other runners, so the same test files get the same checks. Enable the domain, then review the warnings for test patterns the team cares about. The migration of the tests themselves is separate from the linter change.

## 146: What should you do about ESLint rules with no Biome equivalent?

Make a list of them and rank them by how much the team depends on each one. For the most important ones, write a GritQL rule or accept the gap with a documented decision. For the rest, remove them from the config so the migration does not keep old debt.

## 147: How would you test a custom Biome rule before rolling it out?

Run the rule on a sample folder that has code that should be flagged and code that should pass. Use `biome inspect plugins` to confirm the plugin targets the right files. Turn it on as a warning in CI first, and move it to an error once the team has fixed the existing hits.

## 148: How do you keep a Biome config readable as it grows?

Keep the root config small and move folder-specific changes into overrides or nested configs. Add a short comment with each non-default setting, using `biome.jsonc` if needed. Review the config during upgrades, and remove settings that match the defaults.

## 149: When would you keep ESLint next to Biome?

When a required ESLint plugin has no Biome equivalent and writing a custom rule would cost more than the gain. Teams can keep ESLint for those files only and let Biome handle formatting and the rest of the linting. The setup should be documented, so the next person knows why both tools exist.

## 150: How would you introduce Biome in a 500,000-line repo?

Start with a version pin and a formatting-only commit, then add `biome ci` as a required job with warnings only. Move high-value rules to errors one group at a time, and use `--changed` in pull request checks to keep the feedback fast. Keep the migration in small steps so each change is easy to review and roll back.
