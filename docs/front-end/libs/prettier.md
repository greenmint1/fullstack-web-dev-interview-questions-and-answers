# Prettier Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about Prettier: 50 easy, 50 moderate and 50 advanced. The answers target Prettier 3.10, the current major line, and use its options, CLI flags and Node.js API. Options that were added in later 3.x releases, such as `objectWrap` and `experimentalTernaries`, are marked where they appear.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Prettier?](#1-what-is-prettier)
- [2: How do you install Prettier in a Node.js project?](#2-how-do-you-install-prettier-in-a-nodejs-project)
- [3: How do you format files with Prettier from the command line?](#3-how-do-you-format-files-with-prettier-from-the-command-line)
- [4: What does the --check flag do?](#4-what-does-the---check-flag-do)
- [5: What does the --list-different flag do?](#5-what-does-the---list-different-flag-do)
- [6: What is the difference between --check and --list-different?](#6-what-is-the-difference-between---check-and---list-different)
- [7: Which configuration files does Prettier read?](#7-which-configuration-files-does-prettier-read)
- [8: How do you set options in a .prettierrc file?](#8-how-do-you-set-options-in-a-prettierrc-file)
- [9: Where can you put the Prettier config inside package.json?](#9-where-can-you-put-the-prettier-config-inside-packagejson)
- [10: What is the printWidth option and what is its default?](#10-what-is-the-printwidth-option-and-what-is-its-default)
- [11: What is the tabWidth option and what is its default?](#11-what-is-the-tabwidth-option-and-what-is-its-default)
- [12: What does the useTabs option do?](#12-what-does-the-usetabs-option-do)
- [13: What does the semi option control?](#13-what-does-the-semi-option-control)
- [14: What does the singleQuote option control?](#14-what-does-the-singlequote-option-control)
- [15: What does the jsxSingleQuote option control?](#15-what-does-the-jsxsinglequote-option-control)
- [16: What is the trailingComma option and what is its default in Prettier 3?](#16-what-is-the-trailingcomma-option-and-what-is-its-default-in-prettier-3)
- [17: What does the bracketSpacing option do?](#17-what-does-the-bracketspacing-option-do)
- [18: What does the bracketSameLine option do?](#18-what-does-the-bracketsameline-option-do)
- [19: What does the arrowParens option control?](#19-what-does-the-arrowparens-option-control)
- [20: What is the endOfLine option and what is its default?](#20-what-is-the-endofline-option-and-what-is-its-default)
- [21: What does the quoteProps option control?](#21-what-does-the-quoteprops-option-control)
- [22: What does the proseWrap option control in Markdown?](#22-what-does-the-prosewrap-option-control-in-markdown)
- [23: What is the objectWrap option and when was it added?](#23-what-is-the-objectwrap-option-and-when-was-it-added)
- [24: What does the experimentalTernaries option do?](#24-what-does-the-experimentalternaries-option-do)
- [25: What does the experimentalOperatorPosition option do?](#25-what-does-the-experimentaloperatorposition-option-do)
- [26: What is the arrowParens default in Prettier 2 and 3?](#26-what-is-the-arrowparens-default-in-prettier-2-and-3)
- [27: What does the .prettierignore file do?](#27-what-does-the-prettierignore-file-do)
- [28: Which folders does Prettier ignore by default?](#28-which-folders-does-prettier-ignore-by-default)
- [29: What does the --ignore-unknown flag do?](#29-what-does-the---ignore-unknown-flag-do)
- [30: How do you ignore one statement or one object in JavaScript?](#30-how-do-you-ignore-one-statement-or-one-object-in-javascript)
- [31: How do you ignore a block of Markdown?](#31-how-do-you-ignore-a-block-of-markdown)
- [32: How do you ignore a JSX element?](#32-how-do-you-ignore-a-jsx-element)
- [33: What is the @format pragma?](#33-what-is-the-format-pragma)
- [34: What does the requirePragma option do?](#34-what-does-the-requirepragma-option-do)
- [35: What does the insertPragma option do?](#35-what-does-the-insertpragma-option-do)
- [36: How do you run Prettier from an npm script?](#36-how-do-you-run-prettier-from-an-npm-script)
- [37: Does Prettier fix lint errors such as unused variables?](#37-does-prettier-fix-lint-errors-such-as-unused-variables)
- [38: What is the difference between Prettier and ESLint?](#38-what-is-the-difference-between-prettier-and-eslint)
- [39: Why do teams use eslint-config-prettier?](#39-why-do-teams-use-eslint-config-prettier)
- [40: How do you set up Prettier in VS Code?](#40-how-do-you-set-up-prettier-in-vs-code)
- [41: Which file types does Prettier support out of the box?](#41-which-file-types-does-prettier-support-out-of-the-box)
- [42: How does Prettier choose a parser for a file?](#42-how-does-prettier-choose-a-parser-for-a-file)
- [43: What does the --stdin-filepath flag do?](#43-what-does-the---stdin-filepath-flag-do)
- [44: What is the difference between a config file and CLI flags?](#44-what-is-the-difference-between-a-config-file-and-cli-flags)
- [45: Does Prettier read the .editorconfig file?](#45-does-prettier-read-the-editorconfig-file)
- [46: How do you check Prettier's version and the options it understands?](#46-how-do-you-check-prettiers-version-and-the-options-it-understands)
- [47: What does the --write flag print to the terminal?](#47-what-does-the---write-flag-print-to-the-terminal)
- [48: Can Prettier format a file that contains syntax errors?](#48-can-prettier-format-a-file-that-contains-syntax-errors)
- [49: Is Prettier output stable when you run it twice?](#49-is-prettier-output-stable-when-you-run-it-twice)
- [50: What should you commit to the repository when adding Prettier?](#50-what-should-you-commit-to-the-repository-when-adding-prettier)

### Moderate Questions (51-100)

- [51: How do you apply different Prettier options to different files?](#51-how-do-you-apply-different-prettier-options-to-different-files)
- [52: How does the excludeFiles key work in overrides?](#52-how-does-the-excludefiles-key-work-in-overrides)
- [53: Why might a glob in overrides not match the files you expect?](#53-why-might-a-glob-in-overrides-not-match-the-files-you-expect)
- [54: What does the --config-precedence option control?](#54-what-does-the---config-precedence-option-control)
- [55: What does the --no-config flag do?](#55-what-does-the---no-config-flag-do)
- [56: How does Prettier resolve config files in a monorepo?](#56-how-does-prettier-resolve-config-files-in-a-monorepo)
- [57: How do you share one Prettier config between several repositories?](#57-how-do-you-share-one-prettier-config-between-several-repositories)
- [58: Can a Prettier config be written in TypeScript or JavaScript?](#58-can-a-prettier-config-be-written-in-typescript-or-javascript)
- [59: What is the difference between a JSON config and a JavaScript config?](#59-what-is-the-difference-between-a-json-config-and-a-javascript-config)
- [60: How do you use Prettier with Git pre-commit hooks?](#60-how-do-you-use-prettier-with-git-pre-commit-hooks)
- [61: Why run Prettier on only the staged files?](#61-why-run-prettier-on-only-the-staged-files)
- [62: How do you run a Prettier check in GitHub Actions?](#62-how-do-you-run-a-prettier-check-in-github-actions)
- [63: What is the --cache flag and what does it store?](#63-what-is-the---cache-flag-and-what-does-it-store)
- [64: What is the --cache-strategy option?](#64-what-is-the---cache-strategy-option)
- [65: How do you use the Prettier Node.js API to format a string?](#65-how-do-you-use-the-prettier-nodejs-api-to-format-a-string)
- [66: What does prettier.resolveConfig do?](#66-what-does-prettierresolveconfig-do)
- [67: How do you check a file with the Node.js API?](#67-how-do-you-check-a-file-with-the-nodejs-api)
- [68: What does prettier.getFileInfo return?](#68-what-does-prettiergetfileinfo-return)
- [69: How do you clear the Prettier config cache in a long-running process?](#69-how-do-you-clear-the-prettier-config-cache-in-a-long-running-process)
- [70: How do you add a plugin to Prettier?](#70-how-do-you-add-a-plugin-to-prettier)
- [71: What does prettier-plugin-tailwindcss do?](#71-what-does-prettier-plugin-tailwindcss-do)
- [72: Why are imports sorted by a plugin instead of by Prettier itself?](#72-why-are-imports-sorted-by-a-plugin-instead-of-by-prettier-itself)
- [73: How do you format a TypeScript file with Prettier?](#73-how-do-you-format-a-typescript-file-with-prettier)
- [74: How does Prettier handle Vue single file components?](#74-how-does-prettier-handle-vue-single-file-components)
- [75: How do you format Markdown code blocks?](#75-how-do-you-format-markdown-code-blocks)
- [76: What does the embeddedLanguageFormatting option control?](#76-what-does-the-embeddedlanguageformatting-option-control)
- [77: How does Prettier format CSS-in-JS template literals?](#77-how-does-prettier-format-css-in-js-template-literals)
- [78: How do you make Prettier leave CSS in a specific rule unchanged?](#78-how-do-you-make-prettier-leave-css-in-a-specific-rule-unchanged)
- [79: What is the htmlWhitespaceSensitivity option?](#79-what-is-the-htmlwhitespacesensitivity-option)
- [80: Why does Prettier change the output of a YAML file in unexpected ways?](#80-why-does-prettier-change-the-output-of-a-yaml-file-in-unexpected-ways)
- [81: How do you format JSON files that contain comments?](#81-how-do-you-format-json-files-that-contain-comments)
- [82: Why does Prettier format package.json differently from other JSON files?](#82-why-does-prettier-format-packagejson-differently-from-other-json-files)
- [83: How do you format a GraphQL schema or query?](#83-how-do-you-format-a-graphql-schema-or-query)
- [84: How do you enable Prettier for a monorepo with several packages?](#84-how-do-you-enable-prettier-for-a-monorepo-with-several-packages)
- [85: What is the difference between --write and --check in a monorepo workflow?](#85-what-is-the-difference-between---write-and---check-in-a-monorepo-workflow)
- [86: Why do formatting changes show up as big diffs in Git?](#86-why-do-formatting-changes-show-up-as-big-diffs-in-git)
- [87: How do you stop line-ending differences between Windows and macOS?](#87-how-do-you-stop-line-ending-differences-between-windows-and-macos)
- [88: What is the .git-blame-ignore-revs file?](#88-what-is-the-git-blame-ignore-revs-file)
- [89: How do you run Prettier only on changed files in CI?](#89-how-do-you-run-prettier-only-on-changed-files-in-ci)
- [90: Why does Prettier sometimes produce a long single line for an object you wrote on several lines?](#90-why-does-prettier-sometimes-produce-a-long-single-line-for-an-object-you-wrote-on-several-lines)
- [91: How does the trailingComma option affect Git diffs?](#91-how-does-the-trailingcomma-option-affect-git-diffs)
- [92: What does the quoteProps option do when a key needs quotes?](#92-what-does-the-quoteprops-option-do-when-a-key-needs-quotes)
- [93: Can Prettier format Svelte or Astro files?](#93-can-prettier-format-svelte-or-astro-files)
- [94: What is the difference between the Prettier CLI and the Prettier API?](#94-what-is-the-difference-between-the-prettier-cli-and-the-prettier-api)
- [95: How do you format a string in a shell script without writing a file?](#95-how-do-you-format-a-string-in-a-shell-script-without-writing-a-file)
- [96: How do you use Prettier with lint-staged and ESLint together?](#96-how-do-you-use-prettier-with-lint-staged-and-eslint-together)
- [97: What happens if two Prettier configs in one repo conflict?](#97-what-happens-if-two-prettier-configs-in-one-repo-conflict)
- [98: How do you find out which config Prettier uses for a specific file?](#98-how-do-you-find-out-which-config-prettier-uses-for-a-specific-file)
- [99: How do you handle a file that Prettier formats differently in your editor and the CLI?](#99-how-do-you-handle-a-file-that-prettier-formats-differently-in-your-editor-and-the-cli)
- [100: How do you migrate a large legacy codebase to Prettier without a huge diff?](#100-how-do-you-migrate-a-large-legacy-codebase-to-prettier-without-a-huge-diff)

### Advanced Questions (101-150)

- [101: How does Prettier turn source code into formatted output?](#101-how-does-prettier-turn-source-code-into-formatted-output)
- [102: What is the intermediate document that Prettier builds?](#102-what-is-the-intermediate-document-that-prettier-builds)
- [103: How does the group and line mechanism decide where to break?](#103-how-does-the-group-and-line-mechanism-decide-where-to-break)
- [104: What is the difference between line, softline and hardline?](#104-what-is-the-difference-between-line-softline-and-hardline)
- [105: What does the fill builder do?](#105-what-does-the-fill-builder-do)
- [106: What is conditionalGroup and where does Prettier use it?](#106-what-is-conditionalgroup-and-where-does-prettier-use-it)
- [107: What does ifBreak do?](#107-what-does-ifbreak-do)
- [108: How does Prettier attach comments to nodes?](#108-how-does-prettier-attach-comments-to-nodes)
- [109: What is lineSuffix and why does a trailing comment stay at the end of a line?](#109-what-is-linesuffix-and-why-does-a-trailing-comment-stay-at-the-end-of-a-line)
- [110: What is the role of the printWidth value in the doc printer?](#110-what-is-the-role-of-the-printwidth-value-in-the-doc-printer)
- [111: How does Prettier decide the width of wide characters?](#111-how-does-prettier-decide-the-width-of-wide-characters)
- [112: How does Prettier format a file that contains a range that is only partly selected?](#112-how-does-prettier-format-a-file-that-contains-a-range-that-is-only-partly-selected)
- [113: How does the printer handle blank lines between statements?](#113-how-does-the-printer-handle-blank-lines-between-statements)
- [114: What does objectWrap preserve actually check in the source?](#114-what-does-objectwrap-preserve-actually-check-in-the-source)
- [115: Why is the output of Prettier not guaranteed to stay the same across minor versions?](#115-why-is-the-output-of-prettier-not-guaranteed-to-stay-the-same-across-minor-versions)
- [116: How do you handle an upgrade that changes a lot of files?](#116-how-do-you-handle-an-upgrade-that-changes-a-lot-of-files)
- [117: How does Prettier format template literals that contain code?](#117-how-does-prettier-format-template-literals-that-contain-code)
- [118: Can Prettier format an HTML template in a JavaScript file?](#118-can-prettier-format-an-html-template-in-a-javascript-file)
- [119: How does the --debug-check flag help?](#119-how-does-the---debug-check-flag-help)
- [120: What is the playground and how does it help debug formatting?](#120-what-is-the-playground-and-how-does-it-help-debug-formatting)
- [121: How do you write a small Prettier plugin?](#121-how-do-you-write-a-small-prettier-plugin)
- [122: Why does a plugin need locStart and locEnd?](#122-why-does-a-plugin-need-locstart-and-locend)
- [123: How does Prettier find the config file for a file in a worktree or a sparse checkout?](#123-how-does-prettier-find-the-config-file-for-a-file-in-a-worktree-or-a-sparse-checkout)
- [124: What security concerns come with a Prettier config?](#124-what-security-concerns-come-with-a-prettier-config)
- [125: How does Prettier treat code that uses the proto key in an object?](#125-how-does-prettier-treat-code-that-uses-the-proto-key-in-an-object)
- [126: How do you keep formatting consistent across a polyglot repository with Java, Go and JavaScript?](#126-how-do-you-keep-formatting-consistent-across-a-polyglot-repository-with-java-go-and-javascript)
- [127: How does Prettier handle very large files?](#127-how-does-prettier-handle-very-large-files)
- [128: How does the cache-strategy content option help with large repositories?](#128-how-does-the-cache-strategy-content-option-help-with-large-repositories)
- [129: What is the difference between prettier.format and the CLI for generated code?](#129-what-is-the-difference-between-prettierformat-and-the-cli-for-generated-code)
- [130: How should a code generator handle Prettier options?](#130-how-should-a-code-generator-handle-prettier-options)
- [131: Why can running Prettier on one file produce different results than running it on the folder?](#131-why-can-running-prettier-on-one-file-produce-different-results-than-running-it-on-the-folder)
- [132: How does requirePragma interact with overrides?](#132-how-does-requirepragma-interact-with-overrides)
- [133: How do you keep Prettier and ESLint from conflicting on JSX and TypeScript rules?](#133-how-do-you-keep-prettier-and-eslint-from-conflicting-on-jsx-and-typescript-rules)
- [134: How do you add Prettier to a project that already has a custom code style guide?](#134-how-do-you-add-prettier-to-a-project-that-already-has-a-custom-code-style-guide)
- [135: What are the trade-offs of an opinionated formatter?](#135-what-are-the-trade-offs-of-an-opinionated-formatter)
- [136: Why does Prettier not offer an option for every formatting choice?](#136-why-does-prettier-not-offer-an-option-for-every-formatting-choice)
- [137: How does the experimentalTernaries option change ternary formatting?](#137-how-does-the-experimentalternaries-option-change-ternary-formatting)
- [138: What is the performance cost of the ternary and object options?](#138-what-is-the-performance-cost-of-the-ternary-and-object-options)
- [139: How do you make Prettier skip a whole file and keep the rest of the project formatted?](#139-how-do-you-make-prettier-skip-a-whole-file-and-keep-the-rest-of-the-project-formatted)
- [140: What is the risk of relying on prettier-ignore for a large block of code?](#140-what-is-the-risk-of-relying-on-prettier-ignore-for-a-large-block-of-code)
- [141: How do you test a custom Prettier config in CI?](#141-how-do-you-test-a-custom-prettier-config-in-ci)
- [142: How do you find out which Prettier version a project uses in a monorepo?](#142-how-do-you-find-out-which-prettier-version-a-project-uses-in-a-monorepo)
- [143: How does Prettier decide whether a file has a pragma?](#143-how-does-prettier-decide-whether-a-file-has-a-pragma)
- [144: How does Prettier handle files with a byte order mark and mixed line endings?](#144-how-does-prettier-handle-files-with-a-byte-order-mark-and-mixed-line-endings)
- [145: What happens when a Prettier plugin and the core printer both handle the same language?](#145-what-happens-when-a-prettier-plugin-and-the-core-printer-both-handle-the-same-language)
- [146: How do you make Prettier format a file with an unknown extension?](#146-how-do-you-make-prettier-format-a-file-with-an-unknown-extension)
- [147: What does the Prettier team mean by idempotence in its tests?](#147-what-does-the-prettier-team-mean-by-idempotence-in-its-tests)
- [148: How do you measure the effect of a Prettier change on a large repository?](#148-how-do-you-measure-the-effect-of-a-prettier-change-on-a-large-repository)
- [149: When should you turn off Prettier for a project?](#149-when-should-you-turn-off-prettier-for-a-project)
- [150: How would you design a formatting workflow for a team of 50 developers?](#150-how-would-you-design-a-formatting-workflow-for-a-team-of-50-developers)

---

# Easy Questions (1-50)

## 1: What is Prettier?

Prettier is an opinionated code formatter. It reads your source code, throws away most of the original layout, and prints the code again with its own consistent style. It supports JavaScript, JSX, TypeScript, JSON, CSS, SCSS, Less, HTML, Vue, Angular, GraphQL, Markdown and YAML. Because it makes the layout decisions for you, teams stop arguing about spacing and line breaks in code review.

## 2: How do you install Prettier in a Node.js project?

Install it as a dev dependency. Pinning the exact version keeps formatting the same for everyone on the team, because output can change between releases.

```bash
npm install --save-dev --save-exact prettier
```

After that, run it with `npx prettier` or through an npm script.

## 3: How do you format files with Prettier from the command line?

Use `--write` to rewrite files in place. Pass a path, a glob, or a dot to format everything Prettier understands in the current folder.

```bash
npx prettier --write .
npx prettier --write "src/**/*.{js,jsx,ts,tsx,css,md}"
```

## 4: What does the --check flag do?

`--check` reads the files, reports the ones that are not formatted, and exits with code 1 if any file needs changes. It does not write anything. This is the usual form for CI pipelines, because it fails the build without changing the code.

```bash
npx prettier --check .
```

## 5: What does the --list-different flag do?

`--list-different` (short form `-l`) prints the path of each file whose formatting differs from what Prettier would produce. It also exits with code 1 when at least one file differs. The output is shorter than `--check` because it only lists the file names.

## 6: What is the difference between --check and --list-different?

Both detect unformatted files and both exit with code 1. The difference is the output. `--check` prints a human message such as "Code style issues found" and a list of files, while `--list-different` prints only the file paths. Scripts that need a plain list of files often prefer `-l`.

## 7: Which configuration files does Prettier read?

Prettier looks for a configuration file in the folder of the file being formatted and then in each parent folder. The names it checks include `.prettierrc` (JSON or YAML), `.prettierrc.json`, `.prettierrc.yaml`, `.prettierrc.yml`, `.prettierrc.json5`, `.prettierrc.toml`, `.prettierrc.js`, `.prettierrc.ts`, `prettier.config.js`, `prettier.config.cjs`, `prettier.config.mjs` and the `prettier` key in `package.json`.

## 8: How do you set options in a .prettierrc file?

Write a JSON object with the option names as keys. Only list the options you want to change, because everything else uses the default.

```json
{
  "semi": false,
  "singleQuote": true,
  "printWidth": 100,
  "trailingComma": "es5"
}
```

## 9: Where can you put the Prettier config inside package.json?

Add a `prettier` key at the top level. This keeps the project to one fewer file, and it works well for small projects.

```json
{
  "name": "my-app",
  "prettier": {
    "semi": false,
    "singleQuote": true
  }
}
```

## 10: What is the printWidth option and what is its default?

`printWidth` is the line length Prettier aims for before it breaks a line. The default is 80. It is a target rather than a hard limit, because Prettier cannot split some things, such as a long string literal or a long URL in a comment.

## 11: What is the tabWidth option and what is its default?

`tabWidth` sets how many spaces one indentation level uses. The default is 2. It is also used when `useTabs` is off to decide how wide each indent step is.

## 12: What does the useTabs option do?

When `useTabs` is `true`, Prettier indents with tab characters instead of spaces. The default is `false`. The width of each tab is still controlled by `tabWidth` for the line-length calculation.

## 13: What does the semi option control?

`semi` decides whether Prettier adds a semicolon at the end of each statement. The default is `true`. Setting it to `false` removes the semicolons, and Prettier then adds a leading semicolon only where a line starts with a character that would otherwise change the meaning, such as `(` or `[`.

## 14: What does the singleQuote option control?

`singleQuote` makes Prettier use single quotes for string literals in JavaScript and TypeScript. The default is `false`, which means double quotes. Prettier still picks the quote that needs fewer escapes if the string contains quote characters.

## 15: What does the jsxSingleQuote option control?

`jsxSingleQuote` uses single quotes in JSX attributes only, so `<div className='box'>` instead of `<div className="box">`. The default is `false`. It does not change the quotes of normal JavaScript strings, which `singleQuote` controls.

## 16: What is the trailingComma option and what is its default in Prettier 3?

`trailingComma` controls commas after the last item in multi-line arrays, objects, function parameters and similar lists. Prettier 3 changed the default to `"all"`, which adds the comma everywhere the syntax allows it. The other values are `"es5"`, which adds commas only where ES5 allows them (arrays and objects, not function parameters), and `"none"`.

## 17: What does the bracketSpacing option do?

`bracketSpacing` puts a space inside the curly braces of object literals, so `{ a: 1 }` instead of `{a: 1}`. The default is `true`. Setting it to `false` removes those spaces.

## 18: What does the bracketSameLine option do?

When a JSX element or HTML tag breaks over several lines, `bracketSameLine` keeps the closing `>` on the last attribute line instead of moving it to its own line. The default is `false`. It is often turned on by teams that prefer shorter JSX blocks.

## 19: What does the arrowParens option control?

`arrowParens` decides whether a single parameter in an arrow function gets parentheses. The default is `"always"`, which produces `(x) => x`. The value `"avoid"` produces `x => x`.

## 20: What is the endOfLine option and what is its default?

`endOfLine` sets which line ending Prettier writes. The default is `"lf"`, which is the Unix style. The other values are `"crlf"` for Windows, `"cr"` for old Mac systems, and `"auto"`, which keeps the line endings already present in the file.

## 21: What does the quoteProps option control?

`quoteProps` decides when object keys are wrapped in quotes. The default is `"as-needed"`, which removes quotes when every key can be written without them. The value `"consistent"` quotes all keys in an object if any key needs quotes, and `"preserve"` leaves the keys as the author wrote them.

## 22: What does the proseWrap option control in Markdown?

`proseWrap` controls how Prettier wraps long lines of text in Markdown and YAML. The default is `"preserve"`, which keeps each line break the author wrote. The value `"always"` wraps text at `printWidth`, and `"never"` joins each paragraph onto a single line.

## 23: What is the objectWrap option and when was it added?

`objectWrap` was added in Prettier 3.5. It decides whether an object literal stays expanded on multiple lines. The default is `"preserve"`, which keeps an object expanded if there is a line break between the opening brace and the first key in the source. The value `"collapse"` puts the object on one line when it fits within `printWidth`.

## 24: What does the experimentalTernaries option do?

`experimentalTernaries` turns on an alternative layout for ternary expressions. It is off by default, so the standard layout is used. It is an opt-in preview, and its output may change in later releases. You can turn it on in the config file or with the `--experimental-ternaries` flag.

## 25: What does the experimentalOperatorPosition option do?

It controls where Prettier places a binary operator when an expression breaks across lines. The default is `"end"`, which puts the operator at the end of the first line. The value `"start"` puts it at the beginning of the next line. It is one of the newer options, so check the options page of the version you install before relying on it.

## 26: What is the arrowParens default in Prettier 2 and 3?

Prettier 2.0 changed the default of `arrowParens` from `"avoid"` to `"always"`. Prettier 3 kept that default. Code formatted with Prettier 1.x may show `x => x`, and running Prettier 3 on it adds the parentheses.

## 27: What does the .prettierignore file do?

`.prettierignore` lists files and folders that Prettier should skip. It uses the same syntax as `.gitignore`, and it lives in the project root. Use it for generated files, build output, minified bundles and fixtures that should keep their exact layout.

```text
dist
coverage
public/vendor
*.min.js
```

## 28: Which folders does Prettier ignore by default?

Prettier skips `node_modules`, `.git`, `.svn`, and `.hg` by default. Pass `--with-node-modules` if you really need it to format files inside `node_modules`, which is rarely a good idea.

## 29: What does the --ignore-unknown flag do?

`--ignore-unknown` (short form `-u`) skips files whose type Prettier does not recognize, instead of failing with an error. It is useful when you pass a broad glob such as `prettier --check -u .` and the folder also contains binary files or files with unsupported extensions.

## 30: How do you ignore one statement or one object in JavaScript?

Put a `// prettier-ignore` comment on the line before the node. Prettier then prints that node exactly as written. It applies only to the next node in the syntax tree, not to a range of code.

```js
// prettier-ignore
const matrix = [
  1, 0, 0,
  0, 1, 0,
  0, 0, 1,
];
```

## 31: How do you ignore a block of Markdown?

Wrap the block with `<!-- prettier-ignore-start -->` and `<!-- prettier-ignore-end -->`. Put blank lines around the comments. Everything between them is left alone. This is the range form of ignoring, and it is supported for Markdown.

## 32: How do you ignore a JSX element?

Put a JSX comment on the line before the element, written as `{/* prettier-ignore */}`. The next JSX node keeps its original formatting.

```jsx
<div>
  {/* prettier-ignore */}
  <img src="logo.png"   alt="Logo"    />
</div>
```

## 33: What is the @format pragma?

`@format` is a comment that marks a file as formatted. It is placed in the first docblock comment of a file, for example `/** @format */`. Combined with the `requirePragma` option, it tells Prettier to format only the files that contain it, which helps when a team adopts Prettier one folder at a time.

## 34: What does the requirePragma option do?

When `requirePragma` is `true`, Prettier formats only files that start with a `@format` or `@prettier` pragma in their first comment. The default is `false`. This allows a gradual rollout, because existing files stay untouched until someone adds the pragma.

## 35: What does the insertPragma option do?

`insertPragma` adds the `@format` pragma to every file that Prettier formats. The default is `false`. Some teams turn it on together with `requirePragma` so that the formatted files are easy to find with a search.

## 36: How do you run Prettier from an npm script?

Add a script to package.json. Keep one script that writes and one that only checks, so a developer can fix the files and CI can fail the build.

```json
{
  "scripts": {
    "format": "prettier --write .",
    "format:check": "prettier --check ."
  }
}
```

## 37: Does Prettier fix lint errors such as unused variables?

No. Prettier only changes layout and punctuation, such as spaces, quotes, commas, semicolons and line breaks. It does not change the meaning of code, rename variables, remove unused imports or fix bugs. Use a linter like ESLint for those checks.

## 38: What is the difference between Prettier and ESLint?

ESLint finds problems in code. It reports unused variables, possible bugs and style rules, and some rules can fix them. Prettier only decides how the code looks. Many projects run both: ESLint for code quality and Prettier for formatting.

## 39: Why do teams use eslint-config-prettier?

Some ESLint rules, such as `quotes` or `indent`, conflict with what Prettier prints. `eslint-config-prettier` turns those rules off so that ESLint does not fight with Prettier. It only disables rules and adds no rules of its own.

## 40: How do you set up Prettier in VS Code?

Install the official Prettier extension, which has the ID `esbenp.prettier-vscode`. Then set it as the default formatter and turn on format on save in `settings.json`.

```json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true
}
```

## 41: Which file types does Prettier support out of the box?

Prettier supports JavaScript (including JSX and Flow), TypeScript, JSON, CSS, SCSS, Less, GraphQL, Markdown, MDX, HTML, Vue, Angular templates, Handlebars (through the Glimmer parser), and YAML. Other languages need a plugin. The `prettier --support-info` command prints the full list for the installed version.

## 42: How does Prettier choose a parser for a file?

Prettier picks the parser from the file extension. A `.ts` file uses the TypeScript parser, a `.json` file uses the JSON parser, and a `.md` file uses the Markdown parser. You can override the choice with the `parser` option or the `--parser` flag, which is useful for files with unusual extensions.

## 43: What does the --stdin-filepath flag do?

It tells Prettier which file a piped input belongs to, so Prettier can apply the right parser and config. Editors use it when they send unsaved text to Prettier.

```bash
cat src/app.ts | npx prettier --stdin-filepath src/app.ts
```

## 44: What is the difference between a config file and CLI flags?

Config files store settings for the project, so every developer and the CI run use the same values. CLI flags override the config for a single run. For example, `npx prettier --print-width 120 src/index.js` changes the width only for that command.

## 45: Does Prettier read the .editorconfig file?

Yes. By default Prettier reads `.editorconfig` for `indent_style`, `indent_size`, `tab_width`, `max_line_length` and `end_of_line`. Prettier options in the config file take priority over `.editorconfig` when they conflict. Use `--no-editorconfig` to ignore those settings.

## 46: How do you check Prettier's version and the options it understands?

Run `npx prettier --version` to see the installed version. Run `npx prettier --help` to list the CLI flags. The official options page at prettier.io lists every option, its default and the allowed values for the latest release.

## 47: What does the --write flag print to the terminal?

When Prettier writes files, it prints a line for each file it processed, along with the time it took. Use `--log-level silent` to hide that output in scripts, or `--log-level warn` to show only warnings and errors.

## 48: Can Prettier format a file that contains syntax errors?

No. Prettier needs a valid syntax tree to print the code, so it stops with a syntax error and leaves the file unchanged. Fix the syntax error first, then run Prettier again.

## 49: Is Prettier output stable when you run it twice?

Yes. Prettier is designed to be idempotent, which means formatting an already formatted file gives the same result. The Prettier team tests this for supported languages. If you see changes on a second run, it is usually a bug worth reporting.

## 50: What should you commit to the repository when adding Prettier?

Commit the `package.json` change with the exact version, the config file (for example `.prettierrc`), the `.prettierignore` file, and a commit that formats the existing code. Keeping the formatting commit separate makes the history easier to read. Add the commit hash to `.git-blame-ignore-revs` so `git blame` skips it.

# Moderate Questions (51-100)

## 51: How do you apply different Prettier options to different files?

Use the `overrides` array in the config file. Each entry has a `files` pattern and an `options` object. Later entries win over earlier ones, and the override applies only to matching files.

```json
{
  "semi": true,
  "overrides": [
    {
      "files": "*.test.js",
      "options": { "semi": false }
    },
    {
      "files": ["*.md", "*.yml"],
      "options": { "tabWidth": 4 }
    }
  ]
}
```

## 52: How does the excludeFiles key work in overrides?

Each override can also have an `excludeFiles` key. It takes the same kind of glob as `files`, and matching files are skipped for that override. Use it when a broad pattern should apply to most files except a few, such as `files: "*.js"` with `excludeFiles: "legacy/**"`.

## 53: Why might a glob in overrides not match the files you expect?

Patterns are matched relative to the config file, not to the current working directory. A config in the repo root with `"files": "src/*.js"` matches `src/app.js` but not `packages/ui/src/app.js`. Use `**/*.js` if you want the pattern to match at any depth.

## 54: What does the --config-precedence option control?

It decides which wins when a CLI flag and a config file disagree. The value `"cli-override"`, which is the default, lets CLI flags win. The value `"file-override"` lets the config file win. The value `"prefer-file"` uses the config file if one exists and falls back to CLI flags only when no file is found.

## 55: What does the --no-config flag do?

`--no-config` tells Prettier to ignore all configuration files and use only the defaults plus any CLI flags. It helps when you need to check whether a formatting difference comes from the project config.

## 56: How does Prettier resolve config files in a monorepo?

Prettier searches from the folder of each file upward, and it uses the first config file it finds. A nested `.prettierrc` in `packages/ui` overrides the root config for files inside that package. Put shared settings in the root config and only the differences in the nested ones, or use a shared config package.

## 57: How do you share one Prettier config between several repositories?

Publish the config as an npm package, or put it in a shared module, and reference it from the project config. Prettier accepts a `prettier` key that points to a package name in package.json, such as `"prettier": "@company/prettier-config"`, and Prettier loads the options from that package.

## 58: Can a Prettier config be written in TypeScript or JavaScript?

Yes. You can use `prettier.config.js`, `prettier.config.mjs`, `prettier.config.cjs` or `.prettierrc.ts` files. This is useful when the options depend on code, such as an environment variable. Keep in mind that Prettier executes that file, so only use config files from projects you trust.

## 59: What is the difference between a JSON config and a JavaScript config?

A JSON config only holds static values and it is easy for tools to read. A JavaScript config can compute values and use `require` or `import`, but it runs code every time Prettier loads the config. Most projects use JSON or YAML because the settings do not need code.

## 60: How do you use Prettier with Git pre-commit hooks?

Use `husky` to run a Git hook and `lint-staged` to pass only the staged files to Prettier. This keeps commits fast, because only the changed files are formatted.

```json
{
  "lint-staged": {
    "*.{js,jsx,ts,tsx,json,css,md}": "prettier --write"
  }
}
```

## 61: Why run Prettier on only the staged files?

Running Prettier on the whole repository in a hook can take a long time on large projects, and it can modify files the developer did not touch. Running `lint-staged` limits the change to the files in the commit. The CI pipeline still runs `prettier --check` on the full repository to catch anything that slipped through.

## 62: How do you run a Prettier check in GitHub Actions?

Install dependencies, then run `prettier --check` as a step. The step fails when a file is not formatted, which blocks the merge. The example below uses `npm ci` so the exact lockfile version is used.

```yaml
name: format
on: [pull_request]
jobs:
  prettier:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - run: npm ci
      - run: npx prettier --check .
```

## 63: What is the --cache flag and what does it store?

`--cache` stores information about files that were already checked, so later runs skip files that have not changed. The cache file is placed in `node_modules/.cache/prettier/` by default, and `--cache-location` sets another path. It speeds up large repositories on repeated runs.

## 64: What is the --cache-strategy option?

`--cache-strategy` controls how Prettier decides that a file changed. The value `"metadata"` compares file modification times and sizes, which is fast. The value `"content"` compares file contents, which is slower but avoids false cache hits when a file is rewritten without changes.

## 65: How do you use the Prettier Node.js API to format a string?

Import Prettier and call `format`. In Prettier 3 the function is asynchronous and returns a Promise, so use `await` or `.then`. Pass the parser name so Prettier knows which language the string is written in.

```js
import * as prettier from "prettier";

const source = "const answer = {a:1,b:2}";
const formatted = await prettier.format(source, {
  parser: "babel",
  semi: false,
  singleQuote: true,
});

console.log(formatted);
```

## 66: What does prettier.resolveConfig do?

`prettier.resolveConfig(filePath)` returns the options that apply to a file, after it reads the config files, overrides and `.editorconfig`. It returns `null` if no config is found. Tools such as editor plugins use it so that they format a file the same way the CLI does.

## 67: How do you check a file with the Node.js API?

Use `prettier.check(source, options)`. It returns `true` when the source is already formatted and `false` otherwise. Pass `filepath` so Prettier chooses the right parser and config.

```js
import * as prettier from "prettier";
import { readFile } from "node:fs/promises";

const file = "src/app.ts";
const source = await readFile(file, "utf8");
const isFormatted = await prettier.check(source, { filepath: file });
```

## 68: What does prettier.getFileInfo return?

`prettier.getFileInfo(filePath, options)` returns an object with the `ignored` and `inferredParser` fields. It tells you whether Prettier will skip the file and which parser it will use for it. Tools use it to decide whether to format a file at all.

## 69: How do you clear the Prettier config cache in a long-running process?

Call `prettier.clearConfigCache()`. Prettier caches config lookups so it does not read the same file again for each call. A watcher or editor server that changes config files at runtime needs to clear that cache so the new settings are used.

## 70: How do you add a plugin to Prettier?

List the plugin in the `plugins` option. In the config file it is an array of package names or paths. Since Prettier 3, plugins are not loaded from `node_modules` just because they are installed, so the explicit list is required.

```json
{
  "plugins": ["prettier-plugin-tailwindcss"]
}
```

## 71: What does prettier-plugin-tailwindcss do?

It sorts Tailwind CSS class names in the `class` and `className` attributes into the recommended order. Helper functions such as `clsx` can be listed in its `tailwindFunctions` option so their string arguments are sorted too. Because the plugin changes the order of class names, run it once on the whole project after installing it.

## 72: Why are imports sorted by a plugin instead of by Prettier itself?

Prettier does not sort or group imports. Sorting changes the meaning of some code when side effects matter, so the core project keeps that out of scope. Teams that want sorted imports add a plugin such as `@trivago/prettier-plugin-sort-imports` or `prettier-plugin-organize-imports`.

## 73: How do you format a TypeScript file with Prettier?

Prettier formats `.ts` and `.tsx` files without extra setup because the TypeScript parser is built in. Make sure the file extension is correct, because Prettier uses it to choose the parser. If you use a `.mts` or `.cts` file, Prettier also picks the right parser from its extension.

## 74: How does Prettier handle Vue single file components?

Prettier formats the `<template>`, `<script>` and `<style>` blocks of a `.vue` file. The `<script>` block uses the same parser as the file's `lang` attribute. The option `vueIndentScriptAndStyle` controls whether the contents of `<script>` and `<style>` are indented one level.

## 75: How do you format Markdown code blocks?

Prettier formats fenced code blocks in Markdown when it knows the language, such as `js`, `ts`, `json` or `css`. Blocks with an unknown language are left as written. Set `embeddedLanguageFormatting` to `"off"` to stop Prettier from formatting code inside Markdown and other embedded code.

## 76: What does the embeddedLanguageFormatting option control?

It decides whether Prettier formats code embedded inside another language. For example, CSS inside a styled-components template literal, GraphQL inside a `gql` tag, or Markdown code fences. The default is `"auto"`. The value `"off"` leaves embedded code as written, and it is useful when the embedded code uses a syntax Prettier does not parse well.

## 77: How does Prettier format CSS-in-JS template literals?

Prettier detects tagged template literals such as `css`, `styled.div` and `createGlobalStyle` and formats their contents with the CSS parser. Placeholders like `${props => props.color}` are kept in place. If the template contains syntax that the CSS parser cannot read, Prettier leaves it alone.

## 78: How do you make Prettier leave CSS in a specific rule unchanged?

Put a `/* prettier-ignore */` comment on the line before the rule. Prettier prints the next node exactly as written, so this works for a single rule or declaration.

```css
/* prettier-ignore */
.grid {
  grid-template-areas:
    "header header"
    "main   sidebar";
}
```

## 79: What is the htmlWhitespaceSensitivity option?

It controls how Prettier treats whitespace around inline HTML elements, such as `<span>` inside a paragraph. The default is `"css"`, which follows the CSS `display` value of each element. The value `"strict"` treats all whitespace as meaningful, and `"ignore"` treats it as insignificant.

## 80: Why does Prettier change the output of a YAML file in unexpected ways?

YAML has many valid ways to write the same data, and Prettier rewrites some of them to one style, such as the quotes around strings and the indentation of lists. Comments are kept, but a file that depends on a specific layout may change. Use `prettier-ignore` before a key, or exclude the file in `.prettierignore`, when the layout matters.

## 81: How do you format JSON files that contain comments?

Prettier parses `.json` files with the `json` parser, which accepts comments. Files such as `tsconfig.json` and `jsconfig.json`, which use JSON with comments, work without extra setup. For strict output that matches `JSON.stringify`, use the `json-stringify` parser, which Prettier uses for `package.json` by default.

## 82: Why does Prettier format package.json differently from other JSON files?

Prettier uses the `json-stringify` parser for `package.json`, `package-lock.json` and `composer.json`. That parser prints the file in the same format that `npm` writes, which keeps npm changes small. Other JSON files use the `json` parser, which keeps some layout choices that the author made.

## 83: How do you format a GraphQL schema or query?

Prettier formats `.graphql` and `.gql` files with the GraphQL parser. It also formats GraphQL inside a `gql` or `graphql` tagged template literal in JavaScript when `embeddedLanguageFormatting` is `"auto"`. No extra plugin is needed for this.

## 84: How do you enable Prettier for a monorepo with several packages?

Keep one config at the root, and run Prettier from the root with a glob that covers all packages. Add nested configs only for packages that need different rules. Run the check in CI from the root so every package is covered by the same command.

```bash
npx prettier --check "packages/*/src/**/*.{js,ts,tsx,json,md}"
```

## 85: What is the difference between --write and --check in a monorepo workflow?

`--write` changes files and is meant for developers who want to fix the formatting. `--check` only reports the problems and is meant for CI, where changing files would hide the problem. Many teams expose both as npm scripts so the same options are used everywhere.

## 86: Why do formatting changes show up as big diffs in Git?

Usually the cause is a mix of line endings, a change in Prettier version, or a format-on-save run over unrelated files. Fix the line endings with `endOfLine`, pin the Prettier version, and format only the files the change touches. Keeping the formatting commit separate also makes review easier.

## 87: How do you stop line-ending differences between Windows and macOS?

Set `endOfLine` to `"lf"` in the config and add a `.gitattributes` file with `* text=auto eol=lf`. Git then stores LF and each developer's checkout uses LF. Without this, Prettier can rewrite the same file with different line endings on each machine.

## 88: What is the .git-blame-ignore-revs file?

It lists commit hashes that `git blame` should skip. After a large formatting commit, you add its hash to this file, and then run `git config blame.ignoreRevsFile .git-blame-ignore-revs`. The blame output then shows the last real change to each line.

## 89: How do you run Prettier only on changed files in CI?

Get the list of changed files from Git, then pass them to Prettier. Use `--ignore-unknown` so files such as images are skipped. If the list is empty, skip the Prettier step so the command does not run without any file arguments.

```bash
git diff --name-only origin/main...HEAD -- '*.js' '*.ts' '*.md' \
  | xargs npx prettier --check --ignore-unknown
```

## 90: Why does Prettier sometimes produce a long single line for an object you wrote on several lines?

With the default `objectWrap` value of `"preserve"`, Prettier keeps an object expanded only if you put a line break after the opening brace. If the first key is on the same line as the brace, the object can collapse when it fits in `printWidth`. Add a line break after the opening brace to keep it expanded.

## 91: How does the trailingComma option affect Git diffs?

With `"all"`, adding an item to the end of a multi-line list changes only one new line, because the comma after the previous last item is already there. Without a trailing comma, the previous last line also changes. Prettier 3 uses `"all"` by default, which keeps diffs small.

## 92: What does the quoteProps option do when a key needs quotes?

With `"as-needed"`, Prettier adds quotes only to keys that need them, such as `"Content-Type"`. It can also remove quotes from keys that do not need them. With `"consistent"`, all keys in the object get quotes once one key needs them.

## 93: Can Prettier format Svelte or Astro files?

Not in the core package. Those languages are supported through community plugins such as `prettier-plugin-svelte` and `prettier-plugin-astro`. Install the plugin and list it in the `plugins` option so Prettier knows how to parse the file.

## 94: What is the difference between the Prettier CLI and the Prettier API?

The CLI reads files, finds configs and writes results, and it is what developers run from a terminal. The API gives your own code the same formatting functions, such as `format`, `check` and `resolveConfig`. Build tools and editors often use the API, while scripts and CI usually call the CLI.

## 95: How do you format a string in a shell script without writing a file?

Pipe the text to the CLI with `--stdin-filepath` so Prettier picks the right parser from the name you give. The output goes to standard output and the original file is not changed. Editors and code generators use this pattern.

```bash
printf '%s' '{"b":1,"a":2}' | npx prettier --stdin-filepath data.json
```

## 96: How do you use Prettier with lint-staged and ESLint together?

Run ESLint first to catch problems, and then run Prettier to format the same files. Put the commands in an array in `lint-staged` so they run in order on the staged files. Both tools should be configured not to conflict, which `eslint-config-prettier` handles.

```json
{
  "lint-staged": {
    "*.{js,ts,tsx}": ["eslint --fix", "prettier --write"]
  }
}
```

## 97: What happens if two Prettier configs in one repo conflict?

Prettier does not merge configs. It uses the closest config file to the source file and ignores the others. If you expected a value from the root config to apply, check for a nested config file in that folder or in a parent folder that is closer to the file.

## 98: How do you find out which config Prettier uses for a specific file?

Run `npx prettier --find-config-path src/app.js` to print the path of the config file. Run `npx prettier --file-info src/app.js` to see the parser and whether the file is ignored. Use `--no-config` to compare the output with the defaults.

## 99: How do you handle a file that Prettier formats differently in your editor and the CLI?

Make sure the editor uses the project's installed Prettier version, not a bundled copy. Check that the editor reads the same config file and `.editorconfig` settings. If the difference remains, run `prettier --stdin-filepath` on the same file to see which output is correct.

## 100: How do you migrate a large legacy codebase to Prettier without a huge diff?

Add Prettier and a config, then format the code in one separate commit with `prettier --write .`. Add that commit to `.git-blame-ignore-revs`. Add `.prettierignore` for generated files. Later changes then show only real edits in `git blame`, and reviewers can skip the formatting commit.

# Advanced Questions (101-150)

## 101: How does Prettier turn source code into formatted output?

Prettier runs in three stages. A parser turns the source text into an abstract syntax tree. A printer walks that tree and builds an intermediate document made of layout commands, such as groups, indents and optional line breaks. A final step measures that document against `printWidth` and writes the text. Because the layout is decided from the tree and not from the original spacing, two inputs with the same tree produce the same output.

## 102: What is the intermediate document that Prettier builds?

It is a tree of doc builders from the `prettier/doc` module, such as `group`, `indent`, `line`, `softline`, `hardline`, `ifBreak`, `fill` and `conditionalGroup`. A `group` tries to print its contents on one line, and if they do not fit in the remaining width, it switches to break mode. Printers describe the layout once, and the doc printer makes the final line-break decisions.

## 103: How does the group and line mechanism decide where to break?

When Prettier reaches a `group`, it checks whether the group fits on the rest of the current line. If it fits, every `line` inside it prints as a space. If it does not fit, every direct `line` in that group becomes a newline. A nested group is checked again on its own, so inner parts can stay on one line even when the outer group breaks.

## 104: What is the difference between line, softline and hardline?

`line` prints a space when its group is flat and a newline when the group breaks. `softline` prints nothing when flat and a newline when broken. `hardline` always prints a newline and forces the enclosing groups to break. Use `hardline` for statements that must stay on separate lines, such as the body of a block.

## 105: What does the fill builder do?

`fill` takes a list of parts separated by line breaks and fills each line with as many parts as fit before moving to the next one. Prettier uses it for text such as Markdown paragraphs, JSX text and binary expression chains where the content should wrap naturally instead of breaking at every separator.

## 106: What is conditionalGroup and where does Prettier use it?

`conditionalGroup` takes a list of alternative layouts and prints the first one that fits. Prettier uses it for "hugging" the last argument of a function call, so `foo(a, () => { ... })` keeps the callback on the same line, and it falls back to the fully expanded form when the hugged version does not fit.

## 107: What does ifBreak do?

`ifBreak(breakContents, flatContents)` prints one doc when the nearest enclosing group breaks and another when it stays flat. It is the mechanism behind trailing commas. For example, Prettier prints a comma after the last item only when the list is broken across lines.

## 108: How does Prettier attach comments to nodes?

Comments are collected during parsing and then attached to the nearest preceding, following or enclosing node. The attachment step uses rules per language, and the printer uses the attached comments to print them in the right place. Some comments get special handling, such as a comment that sits between an `if` and its `else`. When a comment lands in an odd place, the fix usually lives in the comment-handling rules of the printer.

## 109: What is lineSuffix and why does a trailing comment stay at the end of a line?

`lineSuffix` holds text that should be printed at the end of the current line, after the rest of the content. Prettier uses it for trailing line comments, so a comment written after a statement stays at the end of that statement even when the printer adds code after it. `lineSuffixBoundary` forces any pending suffix to flush before the next token.

## 110: What is the role of the printWidth value in the doc printer?

The doc printer keeps a count of the columns already used on the current line and checks each group against `printWidth`. A group that would exceed the width is broken. Strings and comments are not split, so a long literal can still go past `printWidth`. Width is measured with the display width of characters, so wide CJK characters and emoji count as two columns.

## 111: How does Prettier decide the width of wide characters?

It uses the string width of each character, which accounts for East Asian wide characters and combining marks, instead of counting code units. This keeps the alignment of tables and comments right when text contains CJK or emoji. A strictly character-count based approach would overflow the line for those languages.

## 112: How does Prettier format a file that contains a range that is only partly selected?

The `rangeStart` and `rangeEnd` options limit formatting to a byte range of the file. Prettier formats the nodes that overlap that range and leaves the rest unchanged. Editors use this for "format selection". Range formatting can be less accurate at the edges of the selection, so it is not a substitute for formatting the whole file in CI.

## 113: How does the printer handle blank lines between statements?

The printer does not copy blank lines blindly. It checks whether the original source had a blank line between two adjacent nodes and keeps at most one. This is why Prettier keeps the grouping that authors use to separate sections, while still removing extra blank lines.

## 114: What does objectWrap preserve actually check in the source?

With `objectWrap: "preserve"`, Prettier inspects the original text between the opening brace of an object and its first key. If there is a newline there, the object stays expanded. So the result depends on how the author wrote the code, and the same object can come out expanded or collapsed depending on that one newline.

## 115: Why is the output of Prettier not guaranteed to stay the same across minor versions?

Prettier changes its printer when it fixes bugs or improves layouts, and those changes can produce a different output for the same input. Formatting fixes and default changes can land in minor releases, so the project publishes a changelog that lists them. Teams should pin the exact version with `--save-exact` and upgrade in a dedicated commit that formats the code again.

## 116: How do you handle an upgrade that changes a lot of files?

Upgrade Prettier in its own branch, run `prettier --write .`, and read the changelog to see which rules changed. Review the diff for unexpected changes, then merge the change as its own commit. This keeps the feature work free from formatting noise and makes the cause of any regression clear.

## 117: How does Prettier format template literals that contain code?

Prettier formats embedded code in template literals when it recognizes the tag or the context, such as `css`, `html`, `markdown` and `graphql`. The embedded code is printed by the matching printer, and the `${}` expressions are kept as separate doc parts. If the embedded code is not valid for that language, Prettier prints the template literal as it is.

## 118: Can Prettier format an HTML template in a JavaScript file?

Prettier supports `html` tagged templates from lit and similar libraries when embedded formatting is on. It formats the markup with the HTML printer and keeps the `${}` placeholders. The result depends on the template being valid HTML, so keep placeholders in attribute or text positions that HTML can parse.

## 119: How does the --debug-check flag help?

`--debug-check` runs the formatter and checks that the output parses and that formatting it again produces the same result. It catches cases where the printer changes the meaning of code or where the output is not stable. Maintainers use it when they test new rules, and it is useful when you suspect a formatting bug.

## 120: What is the playground and how does it help debug formatting?

The Prettier playground on the official site lets you paste code, pick a parser and see the output next to the options. It is useful for checking a single input against different option values before you change a project config. It does not show the internal doc tree, so use it for comparing output and not for debugging a printer.

## 121: How do you write a small Prettier plugin?

A plugin exports a `parsers`, `printers`, `languages` or `options` object. For a new file type you provide a parser that returns an AST and a printer with a `print` function. Many plugins reuse the built-in estree printer and only add a parser, which keeps the work small.

```js
// my-prettier-plugin.js
export const languages = [
  { name: "Example", parsers: ["example"], extensions: [".ex"] },
];

export const parsers = {
  example: {
    parse(text) {
      return { type: "Program", body: text.trim().split("\n") };
    },
    astFormat: "example-ast",
    locStart: () => 0,
    locEnd: (node) => node.body.length,
  },
};

export const printers = {
  "example-ast": {
    print(path, options, print) {
      return path.node.body.join("\n") + "\n";
    },
  },
};
```

## 122: Why does a plugin need locStart and locEnd?

Prettier uses these functions to find the source position of each node. It needs them for comment attachment, range formatting and the `prettier-ignore` logic. A plugin that returns wrong positions can produce misplaced comments or cut code in the wrong place.

## 123: How does Prettier find the config file for a file in a worktree or a sparse checkout?

Prettier searches up the directory tree from the file, so a worktree behaves like a normal clone as long as the config files are committed. A config that is untracked or ignored by Git exists only on one machine, so it can change the output there and nowhere else. Recent versions also stop the EditorConfig lookup at a Git worktree boundary.

## 124: What security concerns come with a Prettier config?

JavaScript and TypeScript configs run as code whenever Prettier loads them, and a plugin runs code in the same process. Opening an untrusted repository and running Prettier from an editor can therefore run that code. Prefer JSON config for shared repositories, and review the plugin list in the config before trusting it.

## 125: How does Prettier treat code that uses the proto key in an object?

Prettier prints the key as written in the source. It does not rewrite it or change its meaning. The quoteProps rules apply to the key like any other property name.

## 126: How do you keep formatting consistent across a polyglot repository with Java, Go and JavaScript?

Prettier only formats the languages it supports, so the other languages need their own formatter such as `gofmt` or `google-java-format`. Keep the Prettier config for the JavaScript and web files, and let each language's formatter handle its own files. A single pre-commit hook can call each formatter for the files it owns.

## 127: How does Prettier handle very large files?

Prettier parses the whole file into memory and then builds the doc tree, so memory and time grow with file size. For generated files, the usual fix is to add them to `.prettierignore`. For large source files, use the cache, format only changed files in CI, and split the code into smaller modules when that is practical.

## 128: How does the cache-strategy content option help with large repositories?

The metadata strategy avoids reading file contents when the modification time and size match, which is fast. The content strategy hashes the file contents, so a file that was rewritten by a checkout tool with a new timestamp but the same text still counts as unchanged. This avoids unnecessary formatting work after a branch switch.

## 129: What is the difference between prettier.format and the CLI for generated code?

The CLI reads the config, applies overrides, respects `.prettierignore` and writes files. `prettier.format` only formats the string you pass and applies the options you give it. A code generator should either call the API with an explicit options object or run the CLI on its output, so the generated file matches the team's style.

## 130: How should a code generator handle Prettier options?

Call `prettier.resolveConfig` with the path of the output file, then pass the result to `prettier.format`. This reuses the project's options, including overrides. Pass the parser explicitly if the generated file has no extension.

```js
import * as prettier from "prettier";
import { writeFile } from "node:fs/promises";

export async function writeFormatted(path, source) {
  const options = (await prettier.resolveConfig(path)) ?? {};
  const formatted = await prettier.format(source, {
    ...options,
    filepath: path,
  });
  await writeFile(path, formatted, "utf8");
}
```

## 131: Why can running Prettier on one file produce different results than running it on the folder?

The config lookup depends on the file's location, so the output should match. A difference usually comes from `.prettierignore` skipping the file in one run, from an override with a glob that matches only in the folder run, or from a CLI flag that was given only in one command. Run the same command with `--find-config-path` and `--file-info` to see which config and parser apply.

## 132: How does requirePragma interact with overrides?

`requirePragma` is checked after the config is resolved, so an override can enable it for some files only. Files that do not have the pragma are then left alone. Combine it with `insertPragma` in a separate override when you want new files to get the pragma automatically.

## 133: How do you keep Prettier and ESLint from conflicting on JSX and TypeScript rules?

Use `eslint-config-prettier` as the last item in the ESLint config so it turns off the stylistic rules that Prettier owns. Keep ESLint on the rules that find problems, such as `no-unused-vars`. If a rule is needed and it conflicts, turn it off for that file only and document the reason.

## 134: How do you add Prettier to a project that already has a custom code style guide?

Write the config to match the existing style where Prettier allows an option, then format the code once in a separate commit. For rules Prettier does not allow, such as the order of class members, use a linter or a plugin. Accept that some code will change, and treat the first formatting run as a planned migration.

## 135: What are the trade-offs of an opinionated formatter?

The output is consistent and needs no debate, and the number of style options stays small. The cost is that some layouts that a team likes are not available, and a few formats look odd in edge cases. Prettier accepts those trade-offs so that the output is the same for everyone, and most teams find that worth more than the loss of control.

## 136: Why does Prettier not offer an option for every formatting choice?

The project wants to keep the number of options small so that output is predictable. Each option doubles the number of styles that the code and tests must handle. New options are added when there is a clear need across many projects, such as `objectWrap` or `experimentalTernaries`.

## 137: How does the experimentalTernaries option change ternary formatting?

It uses a different layout for chained ternaries and for ternaries that break across lines. The aim is to make the condition, consequent and alternate easier to scan, and the output is designed to look like the "curious ternary" proposal from the Prettier team. It is still experimental, so its output may change, and it is off by default.

## 138: What is the performance cost of the ternary and object options?

Prettier does not publish benchmarks for these options, so measure before you assume a cost. In general the doc printer checks each group, so the work grows with the file size and the depth of nesting. For a slow generated file, the practical fix is to exclude it rather than to tune options.

## 139: How do you make Prettier skip a whole file and keep the rest of the project formatted?

Add the file to `.prettierignore`. That is the most visible choice for other developers, and it is what the CLI reads. A `// prettier-ignore` comment only covers the single node after it, so it is not a way to skip a whole file.

## 140: What is the risk of relying on prettier-ignore for a large block of code?

Each `prettier-ignore` hides a block from future formatting, so the block can drift from the team style over time. It can also hide real problems, such as misaligned arrays that look intentional. Keep these blocks small, add a comment that explains why the layout matters, and review them when the code changes.

## 141: How do you test a custom Prettier config in CI?

Write a small test that formats a set of fixture files with `prettier.format` and compares the result with expected output. Run the same test with `prettier.check` in CI to catch config changes early. Keep the fixtures in the repository so a Prettier upgrade that changes output shows up in review.

## 142: How do you find out which Prettier version a project uses in a monorepo?

Run `npx prettier --version` from each package folder, or check the `prettier` dependency in each package.json. Tools that run Prettier through npm scripts use the version installed in the package they run from. Pin one version in the root and let packages inherit it, so the output matches across the repository.

## 143: How does Prettier decide whether a file has a pragma?

Prettier checks the first comment at the top of the file for `@format` or `@prettier`. The comment should be a block comment, such as `/** @format */`, placed before any code. Pragmas placed later in the file, or in a line comment, are not seen by `requirePragma`.

## 144: How does Prettier handle files with a byte order mark and mixed line endings?

For line endings, `endOfLine: "auto"` keeps the endings found in the file, while `"lf"` rewrites every line to LF. Mixed endings in the source are a sign of a broken Git setting, so fix that with `.gitattributes` instead of relying on the formatter to hide it.

## 145: What happens when a Prettier plugin and the core printer both handle the same language?

Prettier uses the plugin's parser and printer for the language that the plugin declares. Two plugins that declare the same file extension compete for the same files, and the result is hard to predict. Give each language one owner, and list plugins explicitly in the config so it is clear which one is used.

## 146: How do you make Prettier format a file with an unknown extension?

Use the `parser` option through an override, for example `{ "files": "*.tmpl", "options": { "parser": "html" } }`. This tells Prettier which parser to use for files that the extension lookup does not recognize. Plugins can also register the extension through their `languages` field.

## 147: What does the Prettier team mean by idempotence in its tests?

A file formatted once should not change on the second pass. The team checks this on large sets of real-world code and on fixture files, so changes to the printer do not break the stability of the output. A failing idempotence test usually means a comment or a blank line was moved in a way that is not stable.

## 148: How do you measure the effect of a Prettier change on a large repository?

Format a copy of the repository in a separate branch and count the changed lines with `git diff --stat`. Run `prettier --check` before and after the change to see which files are affected. Review a sample of the changed files by hand, and only then merge the formatting commit.

```bash
npx prettier --write .
git diff --stat
```

## 149: When should you turn off Prettier for a project?

Turn it off when the project's style needs layout that Prettier cannot produce, or when the team's tooling cannot run it reliably, such as in a language that Prettier does not parse. In most cases it is better to keep Prettier and move the exceptions into `.prettierignore` or `prettier-ignore` comments, because removing it changes every file again.

## 150: How would you design a formatting workflow for a team of 50 developers?

Pin Prettier to an exact version in the root package.json and share one config package. Run `prettier --write` through `lint-staged` on commit, and run `prettier --check` in CI on the full repository with the cache enabled. Use `.prettierignore` for generated files, upgrade Prettier in dedicated commits, and record the formatting commits in `.git-blame-ignore-revs` so history stays readable.
