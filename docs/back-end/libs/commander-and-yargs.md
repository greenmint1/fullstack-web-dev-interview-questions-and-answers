# Commander and Yargs (CLI Tools) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers: 50 easy, 50 moderate and 50 advanced. It covers the Commander and Yargs libraries, plus the parts of Node.js you need to build a command line tool in general, such as `util.parseArgs`, `util.styleText`, exit codes and the `bin` field. The library answers target Commander 14.x and Yargs 18.x, and the notes mention where Commander 15 changes things.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a command line tool, and how is it different from a GUI app?](#1-what-is-a-command-line-tool-and-how-is-it-different-from-a-gui-app)
- [2: What is Commander?](#2-what-is-commander)
- [3: What is Yargs?](#3-what-is-yargs)
- [4: How do you install Commander and Yargs?](#4-how-do-you-install-commander-and-yargs)
- [5: What is process.argv?](#5-what-is-processargv)
- [6: What does hideBin do in yargs/helpers?](#6-what-does-hidebin-do-in-yargshelpers)
- [7: How do you create a basic Commander program?](#7-how-do-you-create-a-basic-commander-program)
- [8: What do name, description and version do in Commander?](#8-what-do-name-description-and-version-do-in-commander)
- [9: What is the difference between a command and an option?](#9-what-is-the-difference-between-a-command-and-an-option)
- [10: What is the difference between a flag and an option that takes a value?](#10-what-is-the-difference-between-a-flag-and-an-option-that-takes-a-value)
- [11: How do you define a boolean flag in Commander?](#11-how-do-you-define-a-boolean-flag-in-commander)
- [12: How do you define an option that takes a value in Commander?](#12-how-do-you-define-an-option-that-takes-a-value-in-commander)
- [13: How do you read parsed options in Commander?](#13-how-do-you-read-parsed-options-in-commander)
- [14: How do you define a positional argument in Commander?](#14-how-do-you-define-a-positional-argument-in-commander)
- [15: What is the difference between required and optional arguments in Commander?](#15-what-is-the-difference-between-required-and-optional-arguments-in-commander)
- [16: What is a variadic argument?](#16-what-is-a-variadic-argument)
- [17: How do you add a subcommand in Commander?](#17-how-do-you-add-a-subcommand-in-commander)
- [18: What arguments does an action callback receive?](#18-what-arguments-does-an-action-callback-receive)
- [19: How do you define a command with a positional argument in Yargs?](#19-how-do-you-define-a-command-with-a-positional-argument-in-yargs)
- [20: How do you define an option in Yargs?](#20-how-do-you-define-an-option-in-yargs)
- [21: How do you run Yargs and get the parsed arguments?](#21-how-do-you-run-yargs-and-get-the-parsed-arguments)
- [22: Does Commander generate help output automatically?](#22-does-commander-generate-help-output-automatically)
- [23: Does Yargs generate help output automatically?](#23-does-yargs-generate-help-output-automatically)
- [24: What does parse read by default in Commander?](#24-what-does-parse-read-by-default-in-commander)
- [25: What does the double dash separator mean?](#25-what-does-the-double-dash-separator-mean)
- [26: How do you change or add to the help text?](#26-how-do-you-change-or-add-to-the-help-text)
- [27: What happens when you pass an unknown option in Commander?](#27-what-happens-when-you-pass-an-unknown-option-in-commander)
- [28: What happens when you pass an unknown option in Yargs?](#28-what-happens-when-you-pass-an-unknown-option-in-yargs)
- [29: What exit code does a Commander error use?](#29-what-exit-code-does-a-commander-error-use)
- [30: What is process.exitCode, and how is it different from process.exit?](#30-what-is-processexitcode-and-how-is-it-different-from-processexit)
- [31: How do you print to standard output and standard error?](#31-how-do-you-print-to-standard-output-and-standard-error)
- [32: What is a shebang line, and why does a CLI need one?](#32-what-is-a-shebang-line-and-why-does-a-cli-need-one)
- [33: What does the bin field in package.json do?](#33-what-does-the-bin-field-in-packagejson-do)
- [34: How do you test a CLI on your machine before you publish it?](#34-how-do-you-test-a-cli-on-your-machine-before-you-publish-it)
- [35: Where should a CLI's runtime libraries go in package.json?](#35-where-should-a-clis-runtime-libraries-go-in-packagejson)
- [36: How do you limit an option to a list of allowed values?](#36-how-do-you-limit-an-option-to-a-list-of-allowed-values)
- [37: What is coercion in Yargs?](#37-what-is-coercion-in-yargs)
- [38: How do you make an option required in Yargs?](#38-how-do-you-make-an-option-required-in-yargs)
- [39: How do you make an option required in Commander?](#39-how-do-you-make-an-option-required-in-commander)
- [40: How do you read piped input on standard input?](#40-how-do-you-read-piped-input-on-standard-input)
- [41: How do you check whether the output goes to a terminal?](#41-how-do-you-check-whether-the-output-goes-to-a-terminal)
- [42: What happens when a user presses Ctrl+C in a Node.js CLI?](#42-what-happens-when-a-user-presses-ctrlc-in-a-nodejs-cli)
- [43: What does util.styleText do?](#43-what-does-utilstyletext-do)
- [44: Where do environment variables fit into a CLI?](#44-where-do-environment-variables-fit-into-a-cli)
- [45: What is util.parseArgs?](#45-what-is-utilparseargs)
- [46: How do you write a CLI in ESM?](#46-how-do-you-write-a-cli-in-esm)
- [47: What does import.meta.dirname give you?](#47-what-does-importmetadirname-give-you)
- [48: What does npx do with a CLI package?](#48-what-does-npx-do-with-a-cli-package)
- [49: What does the files field in package.json do?](#49-what-does-the-files-field-in-packagejson-do)
- [50: How can you check what a package will publish before you publish it?](#50-how-can-you-check-what-a-package-will-publish-before-you-publish-it)

### Moderate Questions (51-100)

- [51: What is the difference between parse and parseAsync in Commander?](#51-what-is-the-difference-between-parse-and-parseasync-in-commander)
- [52: Why does an async action need parseAsync in Commander?](#52-why-does-an-async-action-need-parseasync-in-commander)
- [53: How do you handle errors from an async action in Commander?](#53-how-do-you-handle-errors-from-an-async-action-in-commander)
- [54: How do you use exitOverride in Commander, and why would you?](#54-how-do-you-use-exitoverride-in-commander-and-why-would-you)
- [55: How do you capture or redirect Commander's output?](#55-how-do-you-capture-or-redirect-commanders-output)
- [56: What are command hooks in Commander?](#56-what-are-command-hooks-in-commander)
- [57: What are global options in Commander, and how do you read them from a subcommand?](#57-what-are-global-options-in-commander-and-how-do-you-read-them-from-a-subcommand)
- [58: What does enablePositionalOptions do in Commander?](#58-what-does-enablepositionaloptions-do-in-commander)
- [59: What does passThroughOptions do in Commander?](#59-what-does-passthroughoptions-do-in-commander)
- [60: How do you add a subcommand defined in its own file in Commander?](#60-how-do-you-add-a-subcommand-defined-in-its-own-file-in-commander)
- [61: What is the difference between a required and an optional option value in Commander?](#61-what-is-the-difference-between-a-required-and-an-optional-option-value-in-commander)
- [62: How do you implement a custom parser for an option in Commander?](#62-how-do-you-implement-a-custom-parser-for-an-option-in-commander)
- [63: How do you make two options conflict with each other in Commander?](#63-how-do-you-make-two-options-conflict-with-each-other-in-commander)
- [64: How do you read an environment variable as an option default in Commander?](#64-how-do-you-read-an-environment-variable-as-an-option-default-in-commander)
- [65: How do you hide an option or a command from help output in Commander?](#65-how-do-you-hide-an-option-or-a-command-from-help-output-in-commander)
- [66: How do you set up Yargs commands with a shared builder function?](#66-how-do-you-set-up-yargs-commands-with-a-shared-builder-function)
- [67: What is demandCommand in Yargs?](#67-what-is-demandcommand-in-yargs)
- [68: What do strict, strictCommands and strictOptions do in Yargs?](#68-what-do-strict-strictcommands-and-strictoptions-do-in-yargs)
- [69: How do check and implies work in Yargs?](#69-how-do-check-and-implies-work-in-yargs)
- [70: How do you add a global middleware in Yargs?](#70-how-do-you-add-a-global-middleware-in-yargs)
- [71: How does Yargs handle a failure, and how do you customize it?](#71-how-does-yargs-handle-a-failure-and-how-do-you-customize-it)
- [72: What is the difference between the Yargs parse call and the argv property?](#72-what-is-the-difference-between-the-yargs-parse-call-and-the-argv-property)
- [73: How do you set up shell completion in Yargs?](#73-how-do-you-set-up-shell-completion-in-yargs)
- [74: What is the config option in Yargs?](#74-what-is-the-config-option-in-yargs)
- [75: How does Yargs read environment variables?](#75-how-does-yargs-read-environment-variables)
- [76: How do you write a CLI so that it can be unit tested?](#76-how-do-you-write-a-cli-so-that-it-can-be-unit-tested)
- [77: How do you test a CLI end to end?](#77-how-do-you-test-a-cli-end-to-end)
- [78: How do you test that a command prints an error and exits with code 1?](#78-how-do-you-test-that-a-command-prints-an-error-and-exits-with-code-1)
- [79: How do you test prompts or interactive input?](#79-how-do-you-test-prompts-or-interactive-input)
- [80: How do you prompt the user for input in Node.js?](#80-how-do-you-prompt-the-user-for-input-in-nodejs)
- [81: How do you handle a prompt when stdin is not a terminal?](#81-how-do-you-handle-a-prompt-when-stdin-is-not-a-terminal)
- [82: How do you stop a long running task when the user presses Ctrl+C?](#82-how-do-you-stop-a-long-running-task-when-the-user-presses-ctrlc)
- [83: What is the exit code convention for SIGINT?](#83-what-is-the-exit-code-convention-for-sigint)
- [84: How do you write output to a pipe safely?](#84-how-do-you-write-output-to-a-pipe-safely)
- [85: What is a good way to show a progress indicator in a CLI?](#85-what-is-a-good-way-to-show-a-progress-indicator-in-a-cli)
- [86: How do you disable colors in a CLI?](#86-how-do-you-disable-colors-in-a-cli)
- [87: How does styleText decide whether to add color?](#87-how-does-styletext-decide-whether-to-add-color)
- [88: How do you choose the right exit code for a CLI?](#88-how-do-you-choose-the-right-exit-code-for-a-cli)
- [89: What is the difference between a usage error and a runtime error in a CLI?](#89-what-is-the-difference-between-a-usage-error-and-a-runtime-error-in-a-cli)
- [90: How does Commander handle the version flag?](#90-how-does-commander-handle-the-version-flag)
- [91: How do you set up a Yargs version flag?](#91-how-do-you-set-up-a-yargs-version-flag)
- [92: How do you handle a file path argument safely?](#92-how-do-you-handle-a-file-path-argument-safely)
- [93: What is a shell injection risk in a CLI?](#93-what-is-a-shell-injection-risk-in-a-cli)
- [94: How do you show a warning without stopping the program?](#94-how-do-you-show-a-warning-without-stopping-the-program)
- [95: How do you structure the options of a Commander program that has many commands?](#95-how-do-you-structure-the-options-of-a-commander-program-that-has-many-commands)
- [96: What is the Commander Option class, and why use it instead of a string?](#96-what-is-the-commander-option-class-and-why-use-it-instead-of-a-string)
- [97: What is the Commander Argument class?](#97-what-is-the-commander-argument-class)
- [98: How do you make a Commander program read a config file and merge it with flags?](#98-how-do-you-make-a-commander-program-read-a-config-file-and-merge-it-with-flags)
- [99: What does Commander do if the subcommand name is misspelled?](#99-what-does-commander-do-if-the-subcommand-name-is-misspelled)
- [100: How do you make a Yargs CLI show the help text when it gets no arguments?](#100-how-do-you-make-a-yargs-cli-show-the-help-text-when-it-gets-no-arguments)

### Advanced Questions (101-150)

- [101: How does a Commander 15 upgrade differ from a Commander 14 setup?](#101-how-does-a-commander-15-upgrade-differ-from-a-commander-14-setup)
- [102: Why might a CLI on Commander 14 still need to support older Node.js versions?](#102-why-might-a-cli-on-commander-14-still-need-to-support-older-nodejs-versions)
- [103: What should the engines field of a CLI package contain?](#103-what-should-the-engines-field-of-a-cli-package-contain)
- [104: What is the difference between a CommonJS and an ESM CLI when both must be supported?](#104-what-is-the-difference-between-a-commonjs-and-an-esm-cli-when-both-must-be-supported)
- [105: How does require(esm) affect a CommonJS CLI in newer Node.js versions?](#105-how-does-requireesm-affect-a-commonjs-cli-in-newer-nodejs-versions)
- [106: What changed in Yargs 18 for projects that upgrade from Yargs 17?](#106-what-changed-in-yargs-18-for-projects-that-upgrade-from-yargs-17)
- [107: Why did the Yargs singleton style cause problems?](#107-why-did-the-yargs-singleton-style-cause-problems)
- [108: What does util.parseArgs tokens mode give you?](#108-what-does-utilparseargs-tokens-mode-give-you)
- [109: What does strict mode do in util.parseArgs?](#109-what-does-strict-mode-do-in-utilparseargs)
- [110: How do you handle negative boolean options in util.parseArgs?](#110-how-do-you-handle-negative-boolean-options-in-utilparseargs)
- [111: What happens to an unhandled promise rejection in a Node.js CLI?](#111-what-happens-to-an-unhandled-promise-rejection-in-a-nodejs-cli)
- [112: How should a CLI handle an uncaught exception?](#112-how-should-a-cli-handle-an-uncaught-exception)
- [113: Why is process.exit unsafe after writing a lot of output to a pipe?](#113-why-is-processexit-unsafe-after-writing-a-lot-of-output-to-a-pipe)
- [114: How do you run cleanup code on every exit path?](#114-how-do-you-run-cleanup-code-on-every-exit-path)
- [115: How do signals behave differently on Windows?](#115-how-do-signals-behave-differently-on-windows)
- [116: How do you stop a CLI from hanging when it waits for a child process?](#116-how-do-you-stop-a-cli-from-hanging-when-it-waits-for-a-child-process)
- [117: How do you read single key presses in an interactive CLI?](#117-how-do-you-read-single-key-presses-in-an-interactive-cli)
- [118: How do you keep startup time low in a CLI with many commands?](#118-how-do-you-keep-startup-time-low-in-a-cli-with-many-commands)
- [119: How do you bundle a CLI for distribution?](#119-how-do-you-bundle-a-cli-for-distribution)
- [120: What are the risks of compiling a CLI into a single binary?](#120-what-are-the-risks-of-compiling-a-cli-into-a-single-binary)
- [121: How do you publish a CLI with provenance from CI?](#121-how-do-you-publish-a-cli-with-provenance-from-ci)
- [122: Why should a CLI never print secrets to the terminal?](#122-why-should-a-cli-never-print-secrets-to-the-terminal)
- [123: How do you version and release a CLI?](#123-how-do-you-version-and-release-a-cli)
- [124: What is a good contract for machine readable CLI output?](#124-what-is-a-good-contract-for-machine-readable-cli-output)
- [125: How do you test a CLI that depends on the current working directory?](#125-how-do-you-test-a-cli-that-depends-on-the-current-working-directory)
- [126: How does Commander's CommanderError help with testing and embedding?](#126-how-does-commanders-commandererror-help-with-testing-and-embedding)
- [127: How do you embed a Commander program inside another CLI?](#127-how-do-you-embed-a-commander-program-inside-another-cli)
- [128: What does Commander's createCommand do?](#128-what-does-commanders-createcommand-do)
- [129: How do you get type safe options in TypeScript with Commander?](#129-how-do-you-get-type-safe-options-in-typescript-with-commander)
- [130: What is the risk of a shared mutable default in a Commander option?](#130-what-is-the-risk-of-a-shared-mutable-default-in-a-commander-option)
- [131: How do you handle very large stdin input without running out of memory?](#131-how-do-you-handle-very-large-stdin-input-without-running-out-of-memory)
- [132: How do you handle Yargs commands that share an option name with the parent?](#132-how-do-you-handle-yargs-commands-that-share-an-option-name-with-the-parent)
- [133: What does Yargs do with array options and positional arguments?](#133-what-does-yargs-do-with-array-options-and-positional-arguments)
- [134: How do you add a default command in Yargs?](#134-how-do-you-add-a-default-command-in-yargs)
- [135: What is the middleware applyBeforeValidation option in Yargs?](#135-what-is-the-middleware-applybeforevalidation-option-in-yargs)
- [136: What is the risk of calling process.exit inside a library function used by a CLI?](#136-what-is-the-risk-of-calling-processexit-inside-a-library-function-used-by-a-cli)
- [137: How do you handle SIGTERM gracefully in a long running CLI command?](#137-how-do-you-handle-sigterm-gracefully-in-a-long-running-cli-command)
- [138: What is the exit code 143?](#138-what-is-the-exit-code-143)
- [139: How do you debug a CLI that behaves differently when it runs through npx?](#139-how-do-you-debug-a-cli-that-behaves-differently-when-it-runs-through-npx)
- [140: What is a common cause of a CLI that works in development but fails after publish?](#140-what-is-a-common-cause-of-a-cli-that-works-in-development-but-fails-after-publish)
- [141: How does the bin shim on Windows differ from Unix?](#141-how-does-the-bin-shim-on-windows-differ-from-unix)
- [142: How should a CLI handle file encoding and line endings?](#142-how-should-a-cli-handle-file-encoding-and-line-endings)
- [143: How do you keep a CLI's dependency tree small?](#143-how-do-you-keep-a-clis-dependency-tree-small)
- [144: How do you run a CLI command in a script and capture its exit code and output in Node.js?](#144-how-do-you-run-a-cli-command-in-a-script-and-capture-its-exit-code-and-output-in-nodejs)
- [145: What does the node:test runner add for CLI testing?](#145-what-does-the-nodetest-runner-add-for-cli-testing)
- [146: How do you test that a CLI does not leave a stray file or process behind?](#146-how-do-you-test-that-a-cli-does-not-leave-a-stray-file-or-process-behind)
- [147: What is the risk of relying on a global npm install for a CLI?](#147-what-is-the-risk-of-relying-on-a-global-npm-install-for-a-cli)
- [148: How do you design a CLI that must work in CI and on a developer laptop?](#148-how-do-you-design-a-cli-that-must-work-in-ci-and-on-a-developer-laptop)
- [149: What is a good way to handle a breaking change in a CLI flag?](#149-what-is-a-good-way-to-handle-a-breaking-change-in-a-cli-flag)
- [150: How would you pick between Commander, Yargs and util.parseArgs for a new CLI?](#150-how-would-you-pick-between-commander-yargs-and-utilparseargs-for-a-new-cli)

---

# Easy Questions (1-50)

## 1: What is a command line tool, and how is it different from a GUI app?

A command line tool, or CLI, is a program you run from a terminal by typing a command and its arguments. It takes input from arguments, environment variables and standard input, and writes results to standard output and standard error. A GUI app is driven by windows, buttons and menus. CLIs are easy to script, chain together and run in CI pipelines, which is why many developer tools are CLIs.

## 2: What is Commander?

Commander is an npm package for building CLI programs in Node.js. It parses arguments, defines options and subcommands, generates help text, and reports errors for bad input. You describe the program with a chain of method calls, and Commander handles the parsing. It is one of the most used CLI libraries in the Node.js ecosystem.

## 3: What is Yargs?

Yargs is an npm package that parses command line arguments and builds CLIs with commands, options, validation and help output. It has a different style from Commander. You configure one object by chaining methods such as `command`, `option` and `demandCommand`, and you run it with `parse` or `parseAsync`. Yargs is also widely used, and it has strong validation features like `strict`, `check` and `implies`.

## 4: How do you install Commander and Yargs?

Install them as regular dependencies with npm. Commander 14 is the version this file targets.

```bash
npm install commander@14
npm install yargs@18
```

If you install Commander without a version number, you get the latest release. Check the version in your `package.json` before you read the API docs, because the two majors differ in module format and Node.js support.

## 5: What is process.argv?

`process.argv` is an array of strings that Node.js creates when the program starts. The first item is the path to the Node.js executable, the second item is the path to the script, and the rest are the arguments the user typed.

```js
// node cli.js build --watch
console.log(process.argv);
// [ '/usr/local/bin/node', '/home/me/cli.js', 'build', '--watch' ]
```

Most CLI libraries skip the first two items for you. Commander and Yargs both need the list without them.

## 6: What does hideBin do in yargs/helpers?

`hideBin` is a helper that removes the first two items from `process.argv` and returns only the user arguments. Yargs needs this because it expects the argument list to start with the first user argument.

```js
import { hideBin } from "yargs/helpers";

console.log(hideBin(process.argv)); // [ 'build', '--watch' ]
```

## 7: How do you create a basic Commander program?

Create a `Command` object, describe it, define arguments and options, add an action, and then call `parse`. The `parse` call reads `process.argv` by default.

```js
#!/usr/bin/env node
import { Command } from "commander";

const program = new Command();

program
  .name("greet")
  .description("Print a greeting")
  .version("1.0.0")
  .argument("<name>", "person to greet")
  .option("-l, --loud", "print in capital letters")
  .action((name, options) => {
    const message = `Hello, ${name}`;
    console.log(options.loud ? message.toUpperCase() : message);
  });

program.parse();
```

## 8: What do name, description and version do in Commander?

`name` sets the program name shown in the help output and in error messages. `description` adds a short line about the program to the help text. `version` adds a `-V, --version` option that prints the version string and exits. You can pass custom flags as a second argument, for example `.version('1.0.0', '-v, --version')`.

## 9: What is the difference between a command and an option?

A command is a word that selects a piece of behavior, such as `git commit` or `npm install`. An option is a named setting that changes how the command runs, such as `--force` or `-p 3000`. Commands can have their own options and arguments. Options usually start with one or two dashes.

## 10: What is the difference between a flag and an option that takes a value?

A flag is a switch that is either on or off, such as `--verbose`. It does not take a value. An option with a value needs a value after it, such as `--port 3000` or `--port=3000`. In Commander, you write the difference in the option string, so `-v, --verbose` is a flag and `-p, --port <number>` takes a value.

## 11: How do you define a boolean flag in Commander?

Pass a flag string to `.option()` and read the result from `opts()`. If the user passes the flag, the value is `true`. If not, the property is `undefined`.

```js
program.option("-v, --verbose", "print extra output");

program.parse();
console.log(program.opts().verbose); // true when --verbose is passed
```

## 12: How do you define an option that takes a value in Commander?

Put the value placeholder in the flag string. Angle brackets mean the value is required, and square brackets mean it is optional.

```js
program
  .option("-p, --port <number>", "port to listen on", "3000")
  .option("-c, --config [file]", "config file, optional");
```

The third argument is the default value. Commander stores the value as a string unless you pass a custom parser.

## 13: How do you read parsed options in Commander?

Call `program.opts()` after `parse` or `parseAsync`. It returns an object with one property for each option, using the long flag name converted to camelCase. For example, `--dry-run` becomes `dryRun`. Inside an action, the options object is also passed as an argument.

## 14: How do you define a positional argument in Commander?

Use `.argument()` before `.action()`. The first argument is the name in angle or square brackets, and the second argument is a description. The value is passed to the action callback in the same order you declared it.

```js
program
  .argument("<source>", "file to copy")
  .argument("<target>", "where to copy it")
  .action((source, target) => {
    console.log(`copy ${source} to ${target}`);
  });
```

## 15: What is the difference between required and optional arguments in Commander?

A required argument is written in angle brackets, such as `<file>`. If the user does not pass it, Commander prints an error and exits with a non-zero code. An optional argument is written in square brackets, such as `[file]`, and the action receives `undefined` when it is missing.

## 16: What is a variadic argument?

A variadic argument accepts one or more values and collects them into an array. Add three dots after the name, such as `<files...>`. Only the last argument can be variadic.

```js
program.argument("<files...>", "files to process").action((files) => {
  console.log(files); // [ 'a.txt', 'b.txt' ]
});
```

## 17: How do you add a subcommand in Commander?

Call `.command()` with the subcommand name and its arguments, then chain `.action()` on the returned object. Commander returns the new subcommand, so you can add options and arguments to it.

```js
const program = new Command();

program
  .command("clone <repo>")
  .description("clone a repository")
  .option("--depth <n>", "shallow clone depth")
  .action((repo, options) => {
    console.log(`cloning ${repo}`, options.depth ?? "full history");
  });

program.parse();
```

## 18: What arguments does an action callback receive?

Commander passes the declared positional arguments first, then an object with the command options, then the command object itself. If the command has no positional arguments, the first parameter is the options object.

```js
program
  .command("serve [port]")
  .option("--host <host>", "host name", "localhost")
  .action((port, options, command) => {
    console.log(port, options.host, command.name());
  });
```

## 19: How do you define a command with a positional argument in Yargs?

Pass a command string with the positional in it to `.command()`. The string can be `serve [port]` for an optional argument or `serve <port>` for a required one. The handler receives the parsed arguments as one object.

```js
import yargs from "yargs";
import { hideBin } from "yargs/helpers";

yargs(hideBin(process.argv))
  .command(
    "serve [port]",
    "start the server",
    (y) => {
      return y.positional("port", { type: "number", default: 3000 });
    },
    (argv) => {
      console.log(`listening on ${argv.port}`);
    },
  )
  .parse();
```

## 20: How do you define an option in Yargs?

Call `.option()` with a name and a settings object. The settings can include `alias`, `type`, `default`, `describe`, `demandOption` and `choices`. Yargs uses the type to convert the value, so `type: 'number'` gives you a number.

```js
yargs(hideBin(process.argv))
  .option("port", {
    alias: "p",
    type: "number",
    default: 3000,
    describe: "port to listen on",
  })
  .parse();
```

## 21: How do you run Yargs and get the parsed arguments?

Create a yargs instance with the argument list, set up commands and options, and then call `parse()` or `parseAsync()`. Use `parseAsync` when any command handler is async, so that Yargs waits for the promise to finish.

```js
import yargs from "yargs";
import { hideBin } from "yargs/helpers";

const argv = await yargs(hideBin(process.argv))
  .option("name", { type: "string", default: "world" })
  .parseAsync();

console.log(`hello ${argv.name}`);
```

## 22: Does Commander generate help output automatically?

Yes. Commander adds a `-h, --help` option to every command, and it prints a usage line, the description, the arguments, the options and the subcommands. You can see it by running `node cli.js --help`. The help text uses the names, descriptions and defaults you set when you defined the options.

## 23: Does Yargs generate help output automatically?

Yes. Yargs adds `--help` by default and builds the output from your commands, positionals, options and descriptions. You can add more text with `.epilogue()` at the end of the output, and you can group options with `.group()`. Yargs also uses the `describe` text you give each option.

## 24: What does parse read by default in Commander?

`program.parse()` reads `process.argv`, and it assumes the first two items are the Node.js executable and the script path. If you run the code in a test or with a custom list, pass the list as the first argument and set `from` to `'user'`.

```js
program.parse(["node", "cli.js", "--verbose"], { from: "node" });
program.parse(["--verbose"], { from: "user" });
```

## 25: What does the double dash separator mean?

A double dash `--` tells the parser that everything after it is a positional argument, even if it looks like an option. This is useful when you pass arguments to another program, such as `npm test -- --watch`. Both Commander and Yargs follow this convention, and it is a common pattern across Unix tools.

## 26: How do you change or add to the help text?

In Commander, call `.addHelpText('after', text)` to add a block after the default help, or `'before'` to add one before it. You can also use `.helpOption()` to change the help flags, and `.hideHelp()` on a command to remove it from the list. The text can be a string or a function that returns a string.

```js
program.addHelpText(
  "after",
  `
Example:
  $ greet Ada --loud
`,
);
```

## 27: What happens when you pass an unknown option in Commander?

Commander stops with an error such as `error: unknown option '--foo'` and exits with code 1. This is the default for commands. If you want to accept unknown options and pass them through, call `.allowUnknownOption()`. Commander's default makes typos show up quickly, which is usually what you want.

## 28: What happens when you pass an unknown option in Yargs?

By default Yargs accepts unknown options and puts them in the parsed result, so a typo does not stop the program. To reject them, call `.strict()`. Yargs then prints an error that lists the unknown arguments and exits.

```js
yargs(hideBin(process.argv))
  .option("verbose", { type: "boolean" })
  .strict()
  .parse();
```

## 29: What exit code does a Commander error use?

Commander uses exit code 1 for usage errors such as an unknown option or a missing required argument. Internally Commander creates a `CommanderError` with an `exitCode` and a `code` property, and its default handler calls `process.exit` with that code. A successful run exits with code 0. Scripts check this value to decide whether a step failed.

## 30: What is process.exitCode, and how is it different from process.exit?

`process.exitCode` sets the code the process will exit with once the event loop is empty, so pending work can still finish. `process.exit(code)` stops the process right away, even if output is still waiting in a buffer. Setting `process.exitCode = 1` is safer for most CLIs.

```js
if (!found) {
  console.error("file not found");
  process.exitCode = 1;
}
```

## 31: How do you print to standard output and standard error?

Write normal results to standard output, and write errors, warnings and progress messages to standard error. This keeps the output usable in pipes. `console.log` writes to stdout, and `console.error` writes to stderr. If you need the raw stream, use `process.stdout.write` or `process.stderr.write`.

## 32: What is a shebang line, and why does a CLI need one?

A shebang is the first line of a script that starts with `#!`. For a Node.js CLI, the line is `#!/usr/bin/env node`. When the file is run directly, the operating system uses this line to find the interpreter. The file must also be executable, and npm sets that up when it installs the package.

## 33: What does the bin field in package.json do?

The `bin` field maps command names to files in your package. When someone installs the package globally, or runs it with `npx`, npm creates a link in their path. The string form, such as `"bin": "./cli.js"`, uses the package name as the command name. The object form lets you use a different command name.

```json
{
  "name": "greet-cli",
  "bin": {
    "greet": "./bin/cli.js"
  }
}
```

## 34: How do you test a CLI on your machine before you publish it?

Run `npm link` in the package folder. npm creates a global link to the package, so you can run the command name from any directory. Run `npm unlink` when you are done. You can also run `npx ./` in the package folder to run the bin without installing it globally.

## 35: Where should a CLI's runtime libraries go in package.json?

Put libraries the program needs at run time in `dependencies`. Put test tools, linters and build tools in `devDependencies`. Consumers install the runtime dependencies when they install your CLI, so a library in `devDependencies` will be missing for them.

## 36: How do you limit an option to a list of allowed values?

In Commander, create an `Option` object and call `.choices()`. Commander rejects any other value and lists the allowed ones in the error message. In Yargs, use the `choices` setting on the option.

```js
import { Command, Option } from "commander";

const program = new Command();

program.addOption(
  new Option("--level <level>", "log level")
    .choices(["debug", "info", "warn"])
    .default("info"),
);
```

## 37: What is coercion in Yargs?

Coercion is a function that changes the parsed value before the handler sees it. You set it with the `coerce` option. It is useful for turning a string such as `"a,b,c"` into an array, or for checking that a value is valid. If the function throws an error, Yargs reports it as a bad argument.

```js
yargs(hideBin(process.argv))
  .option("tags", {
    type: "string",
    coerce: (value) => value.split(","),
  })
  .parse();
```

## 38: How do you make an option required in Yargs?

Use the `demandOption` setting. You can set it to `true`, which uses the default message, or to a string, which is printed as the error message. Yargs shows the message and exits if the option is missing.

```js
yargs(hideBin(process.argv))
  .option("token", {
    type: "string",
    demandOption: "A token is required. Pass --token.",
  })
  .parse();
```

## 39: How do you make an option required in Commander?

Use `.requiredOption()` instead of `.option()`. The option has to be present, or Commander shows an error and exits with code 1. The method takes the same arguments as `.option()`.

```js
program.requiredOption("-t, --token <value>", "API token");
```

## 40: How do you read piped input on standard input?

Read `process.stdin` as an async iterable. This works for small and large input, because it reads the data in chunks as it arrives.

```js
async function readStdin() {
  const chunks = [];
  for await (const chunk of process.stdin) {
    chunks.push(chunk);
  }
  return Buffer.concat(chunks).toString("utf8");
}

const input = await readStdin();
console.log(`read ${input.length} characters`);
```

## 41: How do you check whether the output goes to a terminal?

Check `process.stdout.isTTY`. It is `true` when stdout is a terminal, and `undefined` or `false` when the output is piped or redirected. CLIs often use this to turn colors or progress bars on and off.

```js
if (process.stdout.isTTY) {
  console.log("interactive output");
} else {
  console.log("plain output for scripts");
}
```

## 42: What happens when a user presses Ctrl+C in a Node.js CLI?

Ctrl+C sends the SIGINT signal to the process. By default Node.js exits when it gets this signal. You can listen for it with `process.on('SIGINT', handler)` to clean up files or stop a server first. Once you add a handler, the default exit no longer happens, so your handler should call `process.exit` or finish its work.

## 43: What does util.styleText do?

`styleText` is in the built-in `node:util` module. It wraps a string in terminal color or style codes, such as bold or red. It takes a format name or an array of formats, and it returns the styled string. It was added in Node.js 20.12 and 21.7, and it is stable in the newer lines.

```js
import { styleText } from "node:util";

console.log(styleText("green", "build passed"));
console.log(styleText(["bold", "red"], "build failed"));
```

## 44: Where do environment variables fit into a CLI?

Environment variables hold settings that change between machines or runs, such as an API token or a default region. A CLI reads them from `process.env`. Commander and Yargs can also read them for you, so a value can come from a flag first and then from an environment variable.

```js
const token = process.env.GREET_TOKEN;
if (!token) {
  console.error("GREET_TOKEN is not set");
  process.exitCode = 1;
}
```

## 45: What is util.parseArgs?

`util.parseArgs` is a built-in function in `node:util` that parses a list of arguments without any third-party package. It has been available since Node.js 18.3, and it is stable from Node.js 20. It does not offer subcommands, help generation or many validation features, so it fits small scripts best.

```js
import { parseArgs } from "node:util";

const { values, positionals } = parseArgs({
  args: process.argv.slice(2),
  options: {
    verbose: { type: "boolean", short: "v" },
    out: { type: "string", short: "o" },
  },
  allowPositionals: true,
});

console.log(values.verbose, values.out, positionals);
```

## 46: How do you write a CLI in ESM?

Set `"type": "module"` in `package.json`, or use the `.mjs` file extension. Then use `import` statements for the libraries and your own files. Commander 14 supports both `import` and `require`, while Commander 15 is ESM only. Yargs 18 is ESM first.

```json
{
  "name": "greet-cli",
  "type": "module",
  "bin": { "greet": "./bin/cli.js" }
}
```

## 47: What does import.meta.dirname give you?

`import.meta.dirname` is the folder that contains the current ES module file, as an absolute path. It was added in Node.js 20.11 and 21.2. It replaces the older pattern of using `fileURLToPath` on `import.meta.url`. It is useful for loading a file that sits next to the CLI.

```js
import { readFileSync } from "node:fs";
import { join } from "node:path";

const template = readFileSync(
  join(import.meta.dirname, "template.txt"),
  "utf8",
);
```

## 48: What does npx do with a CLI package?

`npx` runs a command from an npm package. If the package is not installed locally, `npx` downloads it to a cache and runs the bin. Users use it to try a CLI without installing it globally, for example `npx create-something@latest`. The `@latest` tag asks for the newest version.

## 49: What does the files field in package.json do?

The `files` field lists the files and folders that go into the npm tarball when you publish. If you leave it out, npm includes most of the package folder and uses `.npmignore` or `.gitignore` to filter it. Listing your bin folder, your source and your README in `files` keeps the package small and predictable.

```json
{
  "files": ["bin", "src", "README.md"]
}
```

## 50: How can you check what a package will publish before you publish it?

Run `npm pack --dry-run`. npm prints the list of files that would go into the tarball, along with their sizes, but it does not create the file or upload anything. Run this before `npm publish` to catch a missing bin file or a file that should not be shipped, such as a `.env` file.

# Moderate Questions (51-100)

## 51: What is the difference between parse and parseAsync in Commander?

`parse` runs the command synchronously and returns right away. `parseAsync` returns a promise, and it waits for async action handlers, hooks and `async` functions to finish before it resolves. If any action is async, use `parseAsync`, otherwise the handler may still be running when the process exits.

```js
program.command("fetch <url>").action(async (url) => {
  const res = await fetch(url);
  console.log(res.status);
});

await program.parseAsync(process.argv);
```

## 52: Why does an async action need parseAsync in Commander?

When you call `parse`, Commander does not wait for the promise that your action returns. The process can then reach its end while the request is still running, and any error inside the promise becomes an unhandled rejection. `parseAsync` returns that promise to you, so you can `await` it and catch errors in one place.

## 53: How do you handle errors from an async action in Commander?

Wrap the action body in `try` and `catch`, print a useful message, and set `process.exitCode`. You can also catch the error at the call site of `parseAsync`. Commander's own usage errors are different: they are reported and exit with code 1 without reaching your code.

```js
try {
  await program.parseAsync(process.argv);
} catch (error) {
  console.error(error.message);
  process.exitCode = 1;
}
```

## 54: How do you use exitOverride in Commander, and why would you?

`exitOverride()` changes Commander so that it throws a `CommanderError` instead of calling `process.exit`. This is useful in tests, because you can check the error and the exit code without stopping the test process. Help and version output still prints, so use `configureOutput` if you want to capture it.

```js
program.exitOverride();

try {
  program.parse(["node", "cli.js", "--unknown"], { from: "node" });
} catch (error) {
  console.log(error.code); // 'commander.unknownOption'
  console.log(error.exitCode); // 1
}
```

## 55: How do you capture or redirect Commander's output?

Call `configureOutput()` with a `writeOut` function for help and normal output, and a `writeErr` function for errors. Pass each function a string. This lets you send the text to a test buffer or a logger instead of the terminal.

```js
const lines = [];
program.configureOutput({
  writeOut: (str) => lines.push(str),
  writeErr: (str) => lines.push(str),
});
```

## 56: What are command hooks in Commander?

Hooks are functions that run before or after an action. You register them with `.hook()`. The `preAction` hook runs before any action handler, and `postAction` runs after it succeeds. Hooks are handy for shared setup, such as loading a config file or checking a login, without copying that code into every command.

```js
program.hook("preAction", (thisCommand, actionCommand) => {
  console.log(`running ${actionCommand.name()}`);
});
```

## 57: What are global options in Commander, and how do you read them from a subcommand?

A global option is defined on the parent program, and users can place it before or after the subcommand name. By default Commander reads options from the subcommand that was called. Call `optsWithGlobals()` on the subcommand to get the values from every level merged together. The subcommand's own value wins when both levels set the same name.

```js
program.option("--verbose", "print extra output");

program.command("sync").action((options, command) => {
  console.log(command.optsWithGlobals().verbose);
});
```

## 58: What does enablePositionalOptions do in Commander?

By default Commander lets a parent option appear after a subcommand name, which can confuse a subcommand that has the same option name. `enablePositionalOptions()` makes parent options work only before the subcommand name. Use it when a parent and a child both define an option that could clash.

## 59: What does passThroughOptions do in Commander?

`passThroughOptions()` stops Commander from parsing options after the first positional argument. Everything after it is passed through as-is. This is useful for a wrapper CLI that runs another tool and forwards its flags, for example a command that runs `node` with the user's extra arguments.

## 60: How do you add a subcommand defined in its own file in Commander?

Create a `Command` object in another module, export it, and add it with `addCommand()`. This keeps each command in its own file. Pass `{ hidden: true }` as the second argument if the command should not appear in help output.

```js
// commands/build.js
import { Command } from "commander";

export const build = new Command("build")
  .description("build the project")
  .action(() => console.log("building"));
```

```js
// cli.js
import { Command } from "commander";
import { build } from "./commands/build.js";

const program = new Command("tool");
program.addCommand(build);
await program.parseAsync(process.argv);
```

## 61: What is the difference between a required and an optional option value in Commander?

In `--port <n>`, the value is required, so Commander reports an error if the user writes `--port` with nothing after it. In `--port [n]`, the value is optional, and the option can appear with no value. In that case, the value is `true` when no value is given, and you can handle it in your code.

## 62: How do you implement a custom parser for an option in Commander?

Pass a function as the third argument of `.option()`, or call `.argParser()` on an `Option`. The parser receives the raw string and the previous value. Use it to turn a string into a number or to collect repeated flags into an array.

```js
function collect(value, previous) {
  return previous.concat([value]);
}

program.option("-i, --include <pattern>", "pattern to include", collect, []);
```

## 63: How do you make two options conflict with each other in Commander?

Use `.conflicts()` on an `Option` object to list the options that cannot be used together. Commander reports an error when the user passes both. Use `.implies()` when one option should set another option's value, such as `--json` setting `--quiet`.

```js
import { Command, Option } from "commander";

const program = new Command();

program
  .addOption(new Option("--json").conflicts("table"))
  .addOption(new Option("--table").conflicts("json"));
```

## 64: How do you read an environment variable as an option default in Commander?

Call `.env()` on an `Option`. Commander reads the environment variable when the user does not pass the flag. A value passed on the command line still wins. Commander 13 added this method, so it is available in version 14.

```js
import { Command, Option } from "commander";

const program = new Command();

program.addOption(
  new Option("--token <value>", "API token").env("GREET_TOKEN"),
);
```

## 65: How do you hide an option or a command from help output in Commander?

Call `.hideHelp()` on an `Option` or on a command. The item still works, but it does not appear in the help text. This is useful for internal flags or for commands that are being phased out.

```js
program.addOption(new Option("--debug-cache").hideHelp());
```

## 66: How do you set up Yargs commands with a shared builder function?

Use a builder function as the third argument to `.command()`. The builder receives the yargs instance for that command, and you can add its options and positionals there. Yargs runs the builder only when that command is chosen, so the options of other commands do not clutter the help.

```js
yargs(hideBin(process.argv))
  .command(
    "deploy <env>",
    "deploy the app",
    (y) =>
      y
        .positional("env", { choices: ["dev", "prod"] })
        .option("dry-run", { type: "boolean", default: false }),
    async (argv) => {
      console.log(argv.env, argv.dryRun);
    },
  )
  .parseAsync();
```

## 67: What is demandCommand in Yargs?

`demandCommand(min, max, minMsg, maxMsg)` requires the user to pass at least `min` commands. Without it, running the program with no command just shows nothing or the help. Use it when the CLI makes no sense without a subcommand, and pass a message so the user knows what to do.

```js
yargs(hideBin(process.argv))
  .command(
    "list",
    "list items",
    () => {},
    () => {},
  )
  .demandCommand(1, "pick a command: list")
  .parse();
```

## 68: What do strict, strictCommands and strictOptions do in Yargs?

`strict()` turns on both `strictCommands` and `strictOptions`. Strict commands reject an unknown command name. Strict options reject an unknown option. Use `strict()` in most real CLIs, because it catches typos. Each of the two can be turned on separately if you want only one of them.

## 69: How do check and implies work in Yargs?

`check(fn)` runs a function on the parsed arguments. If the function returns `false` or throws an error, Yargs shows the message and exits. `implies(x, y)` says that if `x` is set, then `y` must also be set. Both help you enforce rules that span more than one option.

```js
yargs(hideBin(process.argv))
  .option("from", { type: "string" })
  .option("to", { type: "string" })
  .check((argv) => {
    if (argv.from && argv.from === argv.to) {
      throw new Error("from and to must be different");
    }
    return true;
  })
  .parse();
```

## 70: How do you add a global middleware in Yargs?

Call `.middleware(fn)`. The function receives the parsed arguments before the command handler runs, so you can load configuration, check credentials or set defaults. It can be async. Yargs waits for it when you use `parseAsync`.

```js
yargs(hideBin(process.argv))
  .middleware(async (argv) => {
    argv.config = await loadConfig(argv.configPath);
  })
  .option("config-path", { type: "string", default: "cli.json" })
  .parseAsync();
```

## 71: How does Yargs handle a failure, and how do you customize it?

When validation fails, Yargs prints the error and the help text, then exits with a non-zero code. You can change this with `.fail(fn)`, which receives the message, the error object and the Yargs instance. Use it to print a shorter message or to log the error. Call `.exitProcess(false)` if you want Yargs to return instead of exiting, which is useful in tests.

```js
yargs(hideBin(process.argv))
  .fail((msg, err, instance) => {
    console.error(msg ?? err.message);
    process.exitCode = 1;
  })
  .strict()
  .parse();
```

## 72: What is the difference between the Yargs parse call and the argv property?

Older Yargs examples read the `argv` property, such as `yargs(...).argv`, and some used a global singleton instance. Current code creates an instance with `yargs(args)`, adds its commands and options, and then calls `parse()` or `parseAsync()`. The singleton style has been removed in Yargs 18. Use the explicit form with an argument list, because the code is clearer and easier to test.

## 73: How do you set up shell completion in Yargs?

Call `.completion()` to add a hidden `completion` command. Users run it once and add the output to their shell profile. You can add custom completions with `.completion('completion', fn)`, where the function returns a list of suggestions. Completion depends on the shell, so test it in bash or zsh before you document it.

## 74: What is the config option in Yargs?

`.config()` loads options from a JSON file or from a function. If the user passes `--config`, Yargs reads that file, and any values in the file become defaults that a command-line flag can override. Use `.config('settings', fn)` to name the option and provide your own loader, such as one that reads YAML.

## 75: How does Yargs read environment variables?

Call `.env('PREFIX')` to allow options to be set from environment variables that start with the prefix. Yargs turns an option such as `port` into `PREFIX_PORT`. Command-line flags still override environment values. Call `.env(false)` to turn the feature off for a specific instance.

```js
yargs(hideBin(process.argv))
  .env("GREET")
  .option("loud", { type: "boolean", default: false })
  .parse();
// GREET_LOUD=true node cli.js
```

## 76: How do you write a CLI so that it can be unit tested?

Keep the parsing setup in a function that accepts an argument list and returns the parser or the result, and keep the work in separate functions. Tests can then call the function with an array of arguments. Avoid reading `process.argv` or calling `process.exit` inside the command logic, because those make tests harder.

```js
export function createProgram() {
  const program = new Command();
  program.exitOverride();
  // add commands here
  return program;
}
```

## 77: How do you test a CLI end to end?

Run the real bin file as a child process, and check its output and exit code. Use `execFile` or `spawnSync` from `node:child_process`. Use the `node:test` runner for a small test setup. End-to-end tests catch problems with the shebang, the bin field and the module loading that unit tests miss.

```js
import { spawnSync } from "node:child_process";
import { test } from "node:test";
import assert from "node:assert/strict";

test("prints the version", () => {
  const result = spawnSync("node", ["bin/cli.js", "--version"], {
    encoding: "utf8",
  });
  assert.equal(result.status, 0);
  assert.match(result.stdout, /\d+\.\d+\.\d+/);
});
```

## 78: How do you test that a command prints an error and exits with code 1?

Run the CLI with bad input in a child process and check the exit status and stderr. In-process tests with `exitOverride()` also work for Commander, but a child process test covers the real exit path too.

```js
const result = spawnSync("node", ["bin/cli.js", "--nope"], {
  encoding: "utf8",
});
assert.equal(result.status, 1);
assert.match(result.stderr, /unknown option/);
```

## 79: How do you test prompts or interactive input?

Pass input through standard input in the child process test. Set the `input` option of `spawnSync`, and write the answers as lines. For functions that read `process.stdin` through `readline`, you can also inject a fake input stream. Keep the prompt code in a function that accepts streams, so tests can replace them.

```js
const result = spawnSync("node", ["bin/cli.js", "init"], {
  input: "my-project\n",
  encoding: "utf8",
});
```

## 80: How do you prompt the user for input in Node.js?

Use `readline/promises` from the built-in `node:readline/promises` module. Create an interface on `process.stdin` and `process.stdout`, then `await rl.question()`. Close the interface when you are done. For larger prompt sets with lists and checkboxes, use a maintained prompt package such as `@inquirer/prompts`, and check its current docs before you install it.

```js
import { createInterface } from "node:readline/promises";

const rl = createInterface({ input: process.stdin, output: process.stdout });
const name = await rl.question("Project name: ");
rl.close();
console.log(`creating ${name}`);
```

## 81: How do you handle a prompt when stdin is not a terminal?

Check `process.stdin.isTTY` before you prompt. If it is not a terminal, a prompt can hang because no one will answer it. Use a flag such as `--yes` or read the value from an option instead, and fail with a clear message when the value is missing.

```js
if (!process.stdin.isTTY && !options.name) {
  console.error("name is required when input is not a terminal");
  process.exitCode = 1;
  return;
}
```

## 82: How do you stop a long running task when the user presses Ctrl+C?

Use an `AbortController`, pass its `signal` to the async work, and call `abort()` from a SIGINT handler. Functions such as `fetch`, `setTimeout` from `node:timers/promises` and many Node.js APIs accept a signal and stop when it fires.

```js
import { setTimeout as sleep } from "node:timers/promises";

const controller = new AbortController();
process.on("SIGINT", () => controller.abort());

try {
  await sleep(10_000, undefined, { signal: controller.signal });
} catch (error) {
  console.error("cancelled");
  process.exitCode = 130;
}
```

## 83: What is the exit code convention for SIGINT?

When a process stops because of SIGINT, the usual shell exit code is 130. That number is 128 plus 2, the signal number. Some CLIs use 130 after cleanup so scripts can tell an interrupted run from a failed run. It is a convention, so document what your tool returns.

## 84: How do you write output to a pipe safely?

If the reader of the pipe closes early, for example when a user runs `cli | head`, writing to stdout can raise an `EPIPE` error. Listen for an `error` event on `process.stdout` and exit quietly when the code is `EPIPE`. This avoids a noisy stack trace for a normal pipeline.

```js
process.stdout.on("error", (error) => {
  if (error.code === "EPIPE") {
    process.exit(0);
  }
  throw error;
});
```

## 85: What is a good way to show a progress indicator in a CLI?

Write a line that starts with a carriage return, so each update replaces the previous line. Only do this when stdout is a terminal, because a pipe would get every update as a new line. Clear the line at the end. Many projects use a small spinner package, but a simple timer with `process.stdout.write` works for many tools.

```js
if (process.stdout.isTTY) {
  process.stdout.write(`\rprocessing ${count} files`);
}
```

## 86: How do you disable colors in a CLI?

`styleText` respects the `NO_COLOR`, `NODE_DISABLE_COLORS` and `FORCE_COLOR` environment variables, and it checks whether the stream is a terminal. The `NO_COLOR` convention is a standard that many tools follow. Your own color code should check the same things, and it should give users a flag such as `--no-color`.

## 87: How does styleText decide whether to add color?

By default `styleText` checks the `stream` option, which is `process.stdout`, and it adds color only when that stream supports it. Set `validateStream` to `false` to always return the styled string. Pass a different stream, such as `process.stderr`, when the text goes to standard error.

```js
import { styleText } from "node:util";

const warning = styleText("yellow", "disk almost full", {
  stream: process.stderr,
});
console.error(warning);
```

## 88: How do you choose the right exit code for a CLI?

Use `0` for success, `1` for a general failure, and a non-zero code for a specific failure when scripts need to tell cases apart. Many tools also use `2` for a usage error, which is the convention in several Unix tools. Document your codes in the README so that scripts can depend on them.

## 89: What is the difference between a usage error and a runtime error in a CLI?

A usage error means the user gave wrong input, such as an unknown flag or a missing argument. A runtime error means the input was valid, but the work failed, such as a network timeout or a missing file. Print usage errors with the help hint, and print runtime errors with the cause. Use different exit codes when you can, so scripts can react to each one.

## 90: How does Commander handle the version flag?

`.version()` adds the `-V, --version` option by default. When the user passes it, Commander prints the version string and exits with code 0. You can read the version from `package.json` at run time, so the number stays in one place. In an ESM file you can use `import` with the JSON import attribute, or read the file with `fs`.

```js
import { readFileSync } from "node:fs";

const pkg = JSON.parse(
  readFileSync(new URL("../package.json", import.meta.url), "utf8"),
);

program.version(pkg.version);
```

## 91: How do you set up a Yargs version flag?

Call `.version()` with no arguments to use the version from the nearest `package.json`. Pass a string to set the value yourself. Use `.alias('v', 'version')` if you want a short flag, and keep in mind that `-v` is also a common choice for verbose mode, so pick one meaning and document it.

## 92: How do you handle a file path argument safely?

Resolve the path against the current working directory with `path.resolve`, and check that the file exists with `fs.stat` or `fs.access`. Print a clear error when the file is missing. Do not build shell commands from the path string, because that opens the door to command injection. Use `execFile` with an argument array instead of `exec` with a string.

```js
import { resolve } from "node:path";
import { access } from "node:fs/promises";

const file = resolve(process.cwd(), input);
await access(file); // throws ENOENT if the file does not exist
```

## 93: What is a shell injection risk in a CLI?

If a CLI joins user input into a string and passes it to a shell, a value such as `; rm -rf ~` can run extra commands. Use `execFile` or `spawn` with separate arguments, which do not go through a shell by default. Avoid `shell: true` unless you have a strong reason, and validate values that come from users.

```js
import { execFile } from "node:child_process";

execFile("git", ["clone", repoUrl], (error, stdout) => {
  if (error) console.error(error.message);
  else console.log(stdout);
});
```

## 94: How do you show a warning without stopping the program?

Write the warning to standard error with `console.warn` or `console.error`, and keep going. Use `process.exitCode` only if the warning should change the result. Warnings in standard error do not break pipes that read standard output.

## 95: How do you structure the options of a Commander program that has many commands?

Group the options by where they belong. Put shared options on the program with `.option()`, and read them with `optsWithGlobals()`. Keep command-specific options on each command. For large CLIs, put each command in its own module and attach it with `addCommand()`, so that every file is small and easy to review.

## 96: What is the Commander Option class, and why use it instead of a string?

An `Option` object lets you set more rules than a flag string can, such as `choices`, `default`, `env`, `conflicts`, `implies`, `preset` and `hideHelp`. You create it with `new Option(flags, description)`, then add it with `addOption()`. Use it when the option needs anything beyond a simple flag and a default value.

```js
import { Command, Option } from "commander";

const program = new Command();

program.addOption(
  new Option("--format <type>", "output format")
    .choices(["json", "table"])
    .default("table"),
);
```

## 97: What is the Commander Argument class?

`Argument` is the object form of `.argument()`. You can use it to set `choices`, a default value, a custom parser, or whether the argument is required. Create it with `new Argument(name, description)` and add it with `addArgument()`. A plain string works for simple cases.

## 98: How do you make a Commander program read a config file and merge it with flags?

Load the file in a `preAction` hook or before `parseAsync`. Then merge the values with the options, so the command-line flag wins. In Commander, read `opts()` after the parse and fill in only the values the user did not set. Keep the merge order in one place so the behavior is easy to explain.

```js
const fileConfig = JSON.parse(await readFile("cli.json", "utf8"));
const options = program.opts();
const port = options.port ?? fileConfig.port ?? 3000;
```

## 99: What does Commander do if the subcommand name is misspelled?

Commander suggests a close match when it finds one, such as `Did you mean build?`. This behavior is on by default for typos in commands, and you can turn it off with `showSuggestionAfterError(false)`. Suggestions help users, so keep them on for most tools.

## 100: How do you make a Yargs CLI show the help text when it gets no arguments?

Yargs does not print help automatically when a command is missing. Add `.demandCommand(1, 'pick a command')` and call `.showHelpOnFail(true)`, so a missing command prints the usage text along with the message. If you want help for a run with no arguments at all, check `process.argv.length` and call `yargs.showHelp()` yourself. Test both cases, because the output differs between a missing command and a bad option.

# Advanced Questions (101-150)

## 101: How does a Commander 15 upgrade differ from a Commander 14 setup?

Commander 15 is ESM only, requires Node.js 22.12 or newer for `require(esm)` support, and removes the deprecated `commander/esm.mjs` export. A lone `--no-*` option now sets its default to `true`, and defining both `--x` and `--no-x` no longer sets a default implicitly. Projects that use CommonJS `require` should either stay on Commander 14 or move to ESM. Check the release notes before you upgrade a CLI that other people depend on.

## 102: Why might a CLI on Commander 14 still need to support older Node.js versions?

Commander 14 requires Node.js 20 or newer. A CLI published to npm runs on the user's machine, so the `engines` field tells npm and users which versions you support. Commander 14 gives you a wider range than Commander 15, which needs Node.js 22.12 or newer. If your users are on older LTS lines, pinning the library version is safer than relying on a range.

## 103: What should the engines field of a CLI package contain?

The `engines` field declares the Node.js versions the package supports, for example `"node": ">=20"`. npm warns when the user's version does not match, and it can refuse to install when `engine-strict` is set. Keep the range aligned with the libraries you use, because Yargs 18 requires Node.js `^20.19.0 || ^22.12.0 || >=23`, which is narrower than a plain `>=20`.

```json
{
  "engines": {
    "node": "^20.19.0 || ^22.12.0 || >=23"
  }
}
```

## 104: What is the difference between a CommonJS and an ESM CLI when both must be supported?

A dual package ships both formats and uses the `exports` field to pick the right file for `import` and `require`. This adds build work and a second copy of the code to test. Many CLIs avoid this by shipping only ESM, and they document the minimum Node.js version. Commander 15 took that route, so the library itself no longer offers a CommonJS build.

## 105: How does require(esm) affect a CommonJS CLI in newer Node.js versions?

Node.js 20.19 and 22.12 enabled `require` of synchronous ES modules by default. A CommonJS CLI can now load an ESM-only library with `require` when the library does not use top-level await. This makes migration easier, but a library that uses top-level await still cannot be loaded with `require`. Test the load path on the lowest Node.js version you support.

## 106: What changed in Yargs 18 for projects that upgrade from Yargs 17?

Yargs 18 is ESM first, and it requires Node.js `^20.19.0 || ^22.12.0 || >=23`. The singleton style, which uses `yargs.foo` or `yargs().argv` without an instance, has been removed. Command names are no longer derived from modules passed to `command`, so you must write the name in the command string. Read the 18.0.0 release notes for the exact list before you upgrade.

## 107: Why did the Yargs singleton style cause problems?

The singleton style used one shared yargs object for the whole process. Any code that changed it affected every other place that used it, so tests interfered with each other and large apps were hard to reason about. Creating a new instance with `yargs(args)` gives each call its own settings, which makes behavior predictable and testable.

## 108: What does util.parseArgs tokens mode give you?

With `tokens: true`, `parseArgs` returns a list of tokens in the order they appeared. Each token says whether it is an option, a positional, or the `--` terminator, and it includes the raw argument text. You can use this to write a parser that keeps order, handles repeated flags in a custom way, or reports the exact position of an error.

```js
import { parseArgs } from "node:util";

const { tokens } = parseArgs({
  args: ["--out", "a.txt", "input.txt"],
  options: { out: { type: "string" } },
  allowPositionals: true,
  tokens: true,
});

console.log(tokens);
```

## 109: What does strict mode do in util.parseArgs?

When `strict` is `true`, which is the default, `parseArgs` throws an error for an unknown option or for a value that does not match the declared `type`. With `strict: false`, it accepts unknown options and keeps them as values. Keep `strict` on for user-facing tools, because it gives a clear error instead of silently ignoring a typo.

## 110: How do you handle negative boolean options in util.parseArgs?

Set `allowNegative: true` in the config. Then a boolean option named `color` also accepts `--no-color`, and the value is `false`. This option was added in Node.js 22.4 and 20.16, so check your minimum version before you depend on it.

## 111: What happens to an unhandled promise rejection in a Node.js CLI?

Since Node.js 15, an unhandled promise rejection stops the process and prints the error with exit code 1. In a CLI this looks like a crash, which is confusing for users. Handle errors in your top-level `async` function, and add a `process.on('unhandledRejection')` handler only as a last-resort logger that sets `process.exitCode` and exits.

## 112: How should a CLI handle an uncaught exception?

Do not try to keep running after an uncaught exception, because the program state can be wrong. A good pattern is to log a short message, clean up what you can, and exit with code 1. Use `process.on('uncaughtException')` for that cleanup, and keep the handler small, since code that runs there cannot rely on the rest of the program working.

## 113: Why is process.exit unsafe after writing a lot of output to a pipe?

`process.exit` ends the process at once. Output that Node.js has queued for a pipe may not have been written, so the reader can see a cut off result. Set `process.exitCode` and return from your main function, so Node.js can flush the streams before it exits. Use `process.exit` only for fast failures that have written nothing important.

## 114: How do you run cleanup code on every exit path?

Use `try` and `finally` in the main function, so the cleanup runs after a normal return, an error or an abort. For code that must run when the process exits, use `process.on('exit')`, but only synchronous code works there, because the event loop has stopped. Close files, release locks and remove temporary folders in `finally`, and keep the `exit` handler for final logging only.

## 115: How do signals behave differently on Windows?

Windows does not send POSIX signals in the same way. `SIGINT` from Ctrl+C is supported, and Node.js also emits `SIGBREAK` for Ctrl+Break. `SIGTERM` sent by another process forces termination, and the handlers do not run. Test graceful shutdown on Windows separately, and do not rely on `SIGTERM` handlers for data safety there.

## 116: How do you stop a CLI from hanging when it waits for a child process?

Pass a timeout or an `AbortSignal` to the child process call, for example with `AbortSignal.timeout`. When the signal fires, the child is killed, and the promise rejects. Without a limit, a child that never exits will keep your CLI waiting forever, and users cannot tell whether the tool is stuck.

```js
import { execFile } from "node:child_process";
import { promisify } from "node:util";

const run = promisify(execFile);
await run("git", ["status"], { signal: AbortSignal.timeout(5000) });
```

## 117: How do you read single key presses in an interactive CLI?

Put the terminal into raw mode with `process.stdin.setRawMode(true)`, which only works when stdin is a TTY. Use `readline.emitKeypressEvents(process.stdin)` and listen for `keypress` events. Restore the mode when the program ends, including on Ctrl+C, or the user's terminal will stay in a broken state.

```js
import readline from "node:readline";

if (process.stdin.isTTY) {
  readline.emitKeypressEvents(process.stdin);
  process.stdin.setRawMode(true);
  process.stdin.on("keypress", (str, key) => {
    if (key.ctrl && key.name === "c") {
      process.stdin.setRawMode(false);
      process.exit(130);
    }
    console.log("key", key.name);
  });
}
```

## 118: How do you keep startup time low in a CLI with many commands?

Load each command module only when that command runs, with a dynamic `import()` inside the action. Commander and Yargs both need their setup to describe the commands, so keep the descriptions and options light and move heavy libraries into the action. Measure with `time node cli.js --help` and `node --cpu-prof` before you optimize.

```js
program.command("report").action(async (options) => {
  const { buildReport } = await import("./commands/report.js");
  await buildReport(options);
});
```

## 119: How do you bundle a CLI for distribution?

A bundler such as esbuild can combine your code and dependencies into one file, which reduces file reads at startup. Mark the output as ESM, keep the shebang at the top of the output, and exclude native modules from the bundle. After the build, run the bundled file directly to confirm the shebang and the imports still work.

```bash
npx esbuild src/cli.js --bundle --platform=node --format=esm --outfile=dist/cli.js
head -1 dist/cli.js
```

## 120: What are the risks of compiling a CLI into a single binary?

Single-binary tools package Node.js and your code into one executable, which is easy for users. The trade-offs are a larger download, slower updates for the bundled runtime, and the need to build one binary per platform. Node.js single executable applications are still marked experimental in the docs, so check their status before you depend on them in production.

## 121: How do you publish a CLI with provenance from CI?

Use a CI workflow with the `id-token: write` permission and publish with `npm publish --provenance`. npm then records where the package was built, and users can check that the tarball came from your repo. npm also supports trusted publishing, which avoids a long-lived npm token in CI. Check the npm docs for the current setup steps, because the details change.

## 122: Why should a CLI never print secrets to the terminal?

Terminal output can end up in logs, screenshots, shell history and CI job output. If a CLI prints an API token, the token is exposed to anyone who can read those places. Print only the last few characters, or a masked value, and read secrets from environment variables or a secret store. Do not pass tokens as plain flags when another method is available, because flags show up in `ps` output and shell history.

## 123: How do you version and release a CLI?

Follow semver for the package version, and treat the output format and the flags as the public API. A removed flag or a changed JSON field is a breaking change. Tools such as Changesets collect a short note for each change and produce the changelog and version bump on release. Test the new version with the previous version's scripts before you publish.

## 124: What is a good contract for machine readable CLI output?

Offer a `--json` flag that prints one JSON document to stdout and nothing else. Send progress and logs to stderr, so scripts can parse stdout. Keep field names stable across releases, and add new fields rather than renaming them. Document the exit codes next to the output format.

```js
program.option("--json", "print results as JSON").action((options) => {
  const result = { status: "ok", count: 3 };
  if (options.json) {
    console.log(JSON.stringify(result));
  } else {
    console.log(`${result.count} items processed`);
  }
});
```

## 125: How do you test a CLI that depends on the current working directory?

Create a temporary folder with `fs.mkdtemp`, write the fixture files there, and run the CLI with `cwd` set to that folder in `spawnSync`. This avoids depending on the repo layout and keeps tests independent. Remove the folder in an `after` hook, and do not write into the project folder during tests.

```js
import { mkdtempSync, writeFileSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";
import { spawnSync } from "node:child_process";

const dir = mkdtempSync(join(tmpdir(), "cli-test-"));
writeFileSync(join(dir, "input.txt"), "hello");
const result = spawnSync("node", ["/path/to/bin/cli.js", "input.txt"], {
  cwd: dir,
  encoding: "utf8",
});
```

## 126: How does Commander's CommanderError help with testing and embedding?

`CommanderError` carries a `code` string, such as `commander.unknownOption` or `commander.missingArgument`, and an `exitCode`. When you call `exitOverride()`, Commander throws this error instead of exiting. An embedding app can then catch it, show its own message, and decide what to do. Matching on `code` is safer than matching on the message text, because messages can change between releases.

## 127: How do you embed a Commander program inside another CLI?

Create the subcommand with `new Command(name)` and add it to the parent with `addCommand()`. Call `copyInheritedSettings()` if the child should use the parent's output and error settings. Avoid calling `parse` on the child, because that parses the full `process.argv`, and the parent should own parsing.

## 128: What does Commander's createCommand do?

`createCommand()` creates a new command that inherits the settings of the program that created it. This is the method you use when a command factory needs to make many similar commands, such as one per resource, without repeating the setup. The result is the same as `new Command()` plus a copy of the parent's settings.

## 129: How do you get type safe options in TypeScript with Commander?

Use `@commander-js/extra-typings`, which infers the option and argument types from the chain of calls. Without it, `opts()` returns a loose type. The package is a separate install, so check its current version and compatibility with Commander 14 before you add it.

## 130: What is the risk of a shared mutable default in a Commander option?

If the default is an array or object, every parse can share the same object, and one run can change the value seen by the next. In tests this shows up as state that leaks from one case into another. Create a new object inside the parser, or copy the default when you read it, so each run starts clean.

## 131: How do you handle very large stdin input without running out of memory?

Avoid joining all chunks into one string when the input can be huge. Process each chunk as it arrives, or use `readline` on `process.stdin` to read line by line. Streaming keeps memory flat, and the CLI can start writing output before the input ends.

```js
import { createInterface } from "node:readline";

const rl = createInterface({ input: process.stdin, crlfDelay: Infinity });
let count = 0;
for await (const line of rl) {
  if (line.trim()) count++;
}
console.log(count);
```

## 132: How do you handle Yargs commands that share an option name with the parent?

A command option and a global option can use the same name, and the value comes from the command level by default. Set `.parserConfiguration()` options or rename one of them to avoid the clash. Test the case where the flag appears before and after the command name, because the result can differ.

## 133: What does Yargs do with array options and positional arguments?

An `array` option consumes every value that follows it until it meets another flag. So `--files a.txt b.txt cmd` can put `cmd` into `files` if you are not careful. Put the positional before the array flag, use `--` before the positionals, or set `nargs` to limit how many values one flag takes.

```js
yargs(hideBin(process.argv))
  .option("files", { type: "string", array: true })
  .parse();
```

## 134: How do you add a default command in Yargs?

Use the `$0` name in `.command()`, such as `.command('$0 [file]', ...)`. The handler runs when the user gives no subcommand. This is useful for CLIs where one action is the main use case, and other commands are extras.

```js
yargs(hideBin(process.argv))
  .command(
    "$0 [file]",
    "process a file (default)",
    (y) => y.positional("file", { type: "string" }),
    (argv) => {
      console.log("processing", argv.file ?? "stdin");
    },
  )
  .command(
    "version-info",
    "show details",
    () => {},
    () => {},
  )
  .parseAsync();
```

## 135: What is the middleware applyBeforeValidation option in Yargs?

By default, middleware runs after the parser but before the command handler, and it can change values that the validation checks see. Setting `applyBeforeValidation: true` makes the middleware run before the validation, so it can fill in values that must be present. Choose the setting based on whether the validation needs the derived value.

```js
yargs(hideBin(process.argv))
  .middleware((argv) => {
    if (!argv.token) argv.token = process.env.TOKEN;
  }, true)
  .option("token", { type: "string", demandOption: true })
  .parseAsync();
```

## 136: What is the risk of calling process.exit inside a library function used by a CLI?

A library that calls `process.exit` stops the whole process, which breaks the caller's cleanup and tests. Return an error or throw a typed error instead, and let the CLI entry point choose the exit code. This keeps the library reusable and makes its failure paths easy to test.

## 137: How do you handle SIGTERM gracefully in a long running CLI command?

Register a handler with `process.once('SIGTERM', ...)`, stop accepting new work, wait for in-flight tasks with a deadline, and then exit. Use a second timer to force exit if the cleanup takes too long. This matters for CLIs that run in containers, because the platform sends SIGTERM and then SIGKILL after a grace period.

```js
let stopping = false;
process.once("SIGTERM", () => {
  stopping = true;
  setTimeout(() => process.exit(143), 5000).unref();
});
```

## 138: What is the exit code 143?

143 is 128 plus 15, the number of SIGTERM. A process that stops because of SIGTERM often reports this code to its parent shell. Some tools use it after a clean shutdown. As with 130 for SIGINT, use it as a documented convention, not as a rule the OS enforces.

## 139: How do you debug a CLI that behaves differently when it runs through npx?

Print `process.argv`, `process.cwd()` and `process.execPath` at startup while debugging. Check whether `npx` runs a cached copy of an older version, and use `npx pkg@latest` to pin the version. Also check that the `bin` path in `package.json` exists in the published tarball with `npm pack --dry-run`.

## 140: What is a common cause of a CLI that works in development but fails after publish?

The most common causes are a missing file in the `files` field, a `bin` path that points to a file that was not built, or a dependency that was left in `devDependencies`. The package then works on your machine because the dev dependencies and extra files are present. Test the published package by installing its tarball into an empty folder.

```bash
npm pack
mkdir /tmp/check && cd /tmp/check && npm init -y
npm install /path/to/your-package-1.0.0.tgz
npx your-command --help
```

## 141: How does the bin shim on Windows differ from Unix?

On Windows, npm creates `.cmd` and PowerShell shim files that call Node.js with the script path. The shebang line is not used by Windows itself. Paths in your CLI must work with both separators, so use `path.join` and `path.resolve` instead of string concatenation.

## 142: How should a CLI handle file encoding and line endings?

Read text as UTF-8 explicitly, and write `\n` line endings unless the user asks for another style. When you read input from a Windows user, `\r\n` can leave a stray carriage return at the end of each line. Trim the line, or split on `/\r?\n/`, before you parse it.

## 143: How do you keep a CLI's dependency tree small?

Use the built-in modules when they do the job, such as `util.parseArgs`, `util.styleText`, `fs` and `readline`. Each runtime dependency adds install time, startup cost and a supply chain risk. Review new packages before you add them, and check that the lock file changes only for the package you meant to add.

## 144: How do you run a CLI command in a script and capture its exit code and output in Node.js?

Use `spawnSync` for simple tasks, or `spawn` with event handlers for long output. Check `result.status` for the exit code and `result.signal` for a signal. A `null` status with a signal means the process was killed, so handle that case separately from a normal failure.

```js
import { spawnSync } from "node:child_process";

const result = spawnSync("node", ["bin/cli.js", "build"], { encoding: "utf8" });
if (result.signal) {
  console.error(`killed by ${result.signal}`);
} else {
  console.log(result.status, result.stdout.trim());
}
```

## 145: What does the node:test runner add for CLI testing?

`node:test` is built into Node.js, so you do not need a separate test package for basic tests. It runs test files, supports `describe`, `it`, `before` and `after`, and reports results in TAP or spec format. For CLIs, pair it with `spawnSync` so the tests exercise the real bin file and check the exit code and output.

## 146: How do you test that a CLI does not leave a stray file or process behind?

Snapshot the state before and after the run. Compare the file list in a temporary folder, and check that the child process has exited when `spawn` resolves. Leaked child processes can keep a CI job running after the tests pass, so kill them in `afterEach` when a test fails.

## 147: What is the risk of relying on a global npm install for a CLI?

A global install is shared by every project on the machine, so versions can conflict. Users may also run an old copy of the command. For tools that teams use in projects, consider a local dev dependency and a script in `package.json`, and let `npx` run the version pinned in the lock file.

```json
{
  "scripts": {
    "lint:cli": "my-tool check"
  },
  "devDependencies": {
    "my-tool": "^1.4.0"
  }
}
```

## 148: How do you design a CLI that must work in CI and on a developer laptop?

Detect non-interactive runs with `process.stdin.isTTY`, and turn off prompts and colors there. Accept all values as flags or environment variables, so the same command works in a script. Use clear exit codes so CI can fail the job, and print a summary that fits in a log.

## 149: What is a good way to handle a breaking change in a CLI flag?

Keep the old flag working for at least one minor release, print a deprecation warning to stderr that names the replacement, and document the change in the changelog. In Commander, `.addOption(new Option('--old').hideHelp())` keeps the flag accepted while removing it from help. Remove the old flag in the next major version.

```js
program
  .addOption(new Option("--out <file>", "output file"))
  .addOption(new Option("--output <file>").hideHelp())
  .hook("preAction", (thisCommand) => {
    if (thisCommand.opts().output) {
      console.error("warning: --output is deprecated, use --out");
    }
  });
```

## 150: How would you pick between Commander, Yargs and util.parseArgs for a new CLI?

Use `util.parseArgs` for a small script with a few flags and no subcommands, since it has no dependency. Use Commander when you want a clean chain of subcommands, a small API and good help output, and you target Node.js 20 or newer. Use Yargs when you need strong validation rules such as `strict`, `check` and `implies`, or middleware that runs across commands. Choose the one your team can maintain, test the minimum Node.js version you support, and pin the major version in `package.json`.
