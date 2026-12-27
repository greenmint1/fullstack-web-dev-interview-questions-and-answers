# TanStack CLI Interview Questions and Answers

_Last updated: December 6, 2026_

This file has 120 interview questions and answers about the TanStack CLI: 40 easy, 40 moderate and 40 advanced. The answers target `@tanstack/cli` 0.72.x (npm `latest` is 0.72.16 as of December 2026), which installs the `tanstack` command. The package is pre-1.0, so check `--help` after an upgrade.

## Table of Contents

- [Easy Questions (1-40)](#easy-questions-1-40)
- [Moderate Questions (41-80)](#moderate-questions-41-80)
- [Advanced Questions (81-120)](#advanced-questions-81-120)

### Easy Questions (1-40)

- [1: What is the TanStack CLI?](#1-what-is-the-tanstack-cli)
- [2: What is the npm package name and the command name?](#2-what-is-the-npm-package-name-and-the-command-name)
- [3: How do you create a new app with the CLI?](#3-how-do-you-create-a-new-app-with-the-cli)
- [4: What does the create command build by default?](#4-what-does-the-create-command-build-by-default)
- [5: What does the router-only flag do?](#5-what-does-the-router-only-flag-do)
- [6: What does the blank flag do?](#6-what-does-the-blank-flag-do)
- [7: What does the yes flag do?](#7-what-does-the-yes-flag-do)
- [8: What is the target directory flag for?](#8-what-is-the-target-directory-flag-for)
- [9: What happens if the target folder is not empty?](#9-what-happens-if-the-target-folder-is-not-empty)
- [10: Which frameworks can the CLI create?](#10-which-frameworks-can-the-cli-create)
- [11: Which build tools can you choose?](#11-which-build-tools-can-you-choose)
- [12: How do you choose a package manager?](#12-how-do-you-choose-a-package-manager)
- [13: How do you skip installing dependencies?](#13-how-do-you-skip-installing-dependencies)
- [14: How do you control git setup for a new project?](#14-how-do-you-control-git-setup-for-a-new-project)
- [15: How do you pass add-ons when you create an app?](#15-how-do-you-pass-add-ons-when-you-create-an-app)
- [16: How do you see which add-ons are available?](#16-how-do-you-see-which-add-ons-are-available)
- [17: How do you read the details of one add-on?](#17-how-do-you-read-the-details-of-one-add-on)
- [18: What does the json flag do?](#18-what-does-the-json-flag-do)
- [19: What is the add command?](#19-what-is-the-add-command)
- [20: What does the forced flag do on the add command?](#20-what-does-the-forced-flag-do-on-the-add-command)
- [21: What do the examples flags do?](#21-what-do-the-examples-flags-do)
- [22: What does the libraries command do?](#22-what-does-the-libraries-command-do)
- [23: What does the doc command do?](#23-what-does-the-doc-command-do)
- [24: What does the search-docs command do?](#24-what-does-the-search-docs-command-do)
- [25: What does the ecosystem command do?](#25-what-does-the-ecosystem-command-do)
- [26: What is the telemetry command?](#26-what-is-the-telemetry-command)
- [27: What data does the CLI send in telemetry?](#27-what-data-does-the-cli-send-in-telemetry)
- [28: How do you turn telemetry off?](#28-how-do-you-turn-telemetry-off)
- [29: What does the clean-demos command do?](#29-what-does-the-clean-demos-command-do)
- [30: What does the pin-versions command do?](#30-what-does-the-pin-versions-command-do)
- [31: What is the difference between a starter and an add-on?](#31-what-is-the-difference-between-a-starter-and-an-add-on)
- [32: What does the template flag accept?](#32-what-does-the-template-flag-accept)
- [33: What does the template-id flag do?](#33-what-does-the-template-id-flag-do)
- [34: What is the deprecated starter flag?](#34-what-is-the-deprecated-starter-flag)
- [35: What is create-tsrouter-app now?](#35-what-is-create-tsrouter-app-now)
- [36: What is the dev command for?](#36-what-is-the-dev-command-for)
- [37: What does the dev-watch option do?](#37-what-does-the-dev-watch-option-do)
- [38: What does the intent flag do?](#38-what-does-the-intent-flag-do)
- [39: Does the CLI have an MCP server command?](#39-does-the-cli-have-an-mcp-server-command)
- [40: How do TanStack Start and TanStack Router differ in the CLI?](#40-how-do-tanstack-start-and-tanstack-router-differ-in-the-cli)

### Moderate Questions (41-80)

- [41: How do you create a router-only app without prompts?](#41-how-do-you-create-a-router-only-app-without-prompts)
- [42: How do you build a React app with Rsbuild in one command?](#42-how-do-you-build-a-react-app-with-rsbuild-in-one-command)
- [43: How do you create an app with add-ons already installed?](#43-how-do-you-create-an-app-with-add-ons-already-installed)
- [44: How do you add an add-on to a project that already exists?](#44-how-do-you-add-an-add-on-to-a-project-that-already-exists)
- [45: How do you pass options to an add-on?](#45-how-do-you-pass-options-to-an-add-on)
- [46: Why do you run --addon-details with --json in a script?](#46-why-do-you-run---addon-details-with---json-in-a-script)
- [47: How do you find TanStack libraries from a script?](#47-how-do-you-find-tanstack-libraries-from-a-script)
- [48: How do you search the docs for a topic like loaders?](#48-how-do-you-search-the-docs-for-a-topic-like-loaders)
- [49: How do you read one docs page from the terminal?](#49-how-do-you-read-one-docs-page-from-the-terminal)
- [50: When would you use search-docs and doc together?](#50-when-would-you-use-search-docs-and-doc-together)
- [51: How do you limit the number of search results?](#51-how-do-you-limit-the-number-of-search-results)
- [52: How do you list partners for one category?](#52-how-do-you-list-partners-for-one-category)
- [53: How do you remove demo files before you ship a project?](#53-how-do-you-remove-demo-files-before-you-ship-a-project)
- [54: How do you check telemetry status in CI?](#54-how-do-you-check-telemetry-status-in-ci)
- [55: How do you choose a linter or formatter toolchain?](#55-how-do-you-choose-a-linter-or-formatter-toolchain)
- [56: How do you choose a deployment target?](#56-how-do-you-choose-a-deployment-target)
- [57: What is a good set of flags for a CI pipeline?](#57-what-is-a-good-set-of-flags-for-a-ci-pipeline)
- [58: Why does the CLI refuse some project names?](#58-why-does-the-cli-refuse-some-project-names)
- [59: How do you use a template from a remote URL?](#59-how-do-you-use-a-template-from-a-remote-url)
- [60: What does the deprecated tailwind flag mean now?](#60-what-does-the-deprecated-tailwind-flag-mean-now)
- [61: How do you move from the starter flag to the template flag?](#61-how-do-you-move-from-the-starter-flag-to-the-template-flag)
- [62: How do you use the starter init command in new code?](#62-how-do-you-use-the-starter-init-command-in-new-code)
- [63: What does the add-on init command do?](#63-what-does-the-add-on-init-command-do)
- [64: What does add-on compile do?](#64-what-does-add-on-compile-do)
- [65: What does add-on dev do?](#65-what-does-add-on-dev-do)
- [66: What does template init do?](#66-what-does-template-init-do)
- [67: What fields does add-on info.json have?](#67-what-fields-does-add-on-infojson-have)
- [68: What do the modes field and the phase field do?](#68-what-do-the-modes-field-and-the-phase-field-do)
- [69: What does the priority field do?](#69-what-does-the-priority-field-do)
- [70: What do dependsOn and conflicts do?](#70-what-do-dependson-and-conflicts-do)
- [71: What are integrations in add-on metadata?](#71-what-are-integrations-in-add-on-metadata)
- [72: What does a provider integration do?](#72-what-does-a-provider-integration-do)
- [73: What does a devtools integration do?](#73-what-does-a-devtools-integration-do)
- [74: What does a vite-plugin integration do?](#74-what-does-a-vite-plugin-integration-do)
- [75: How do you give an add-on a select option?](#75-how-do-you-give-an-add-on-a-select-option)
- [76: What do the EJS template variables give you?](#76-what-do-the-ejs-template-variables-give-you)
- [77: How do file names control the output?](#77-how-do-file-names-control-the-output)
- [78: What does the append suffix do?](#78-what-does-the-append-suffix-do)
- [79: What does the force flag do on add, and when is it needed?](#79-what-does-the-force-flag-do-on-add-and-when-is-it-needed)
- [80: Why do add-ons and starters use metadata instead of code in starters?](#80-why-do-add-ons-and-starters-use-metadata-instead-of-code-in-starters)

### Advanced Questions (81-120)

- [81: How does the CLI decide between Start and router-only output?](#81-how-does-the-cli-decide-between-start-and-router-only-output)
- [82: Why is the CLI split from the create engine?](#82-why-is-the-cli-split-from-the-create-engine)
- [83: How is the framework code laid out in the engine?](#83-how-is-the-framework-code-laid-out-in-the-engine)
- [84: How does the engine turn a template file into project output?](#84-how-does-the-engine-turn-a-template-file-into-project-output)
- [85: How do templates build import paths between files?](#85-how-do-templates-build-import-paths-between-files)
- [86: How do templates produce install and run commands for the right package manager?](#86-how-do-templates-produce-install-and-run-commands-for-the-right-package-manager)
- [87: What does finalizeAddOns do?](#87-what-does-finalizeaddons-do)
- [88: Why do add-on options get defaults filled in before rendering?](#88-why-do-add-on-options-get-defaults-filled-in-before-rendering)
- [89: Why does the engine run toolchains before add-ons?](#89-why-does-the-engine-run-toolchains-before-add-ons)
- [90: How are routes and integrations gathered before rendering?](#90-how-are-routes-and-integrations-gathered-before-rendering)
- [91: What does dev-watch depend on?](#91-what-does-dev-watch-depend-on)
- [92: What does the add-on dev command keep up to date?](#92-what-does-the-add-on-dev-command-keep-up-to-date)
- [93: How do you test the CLI itself?](#93-how-do-you-test-the-cli-itself)
- [94: How do you lint the CLI source?](#94-how-do-you-lint-the-cli-source)
- [95: What is the Node.js requirement?](#95-what-is-the-nodejs-requirement)
- [96: Why do many commands have a hidden agent flag?](#96-why-do-many-commands-have-a-hidden-agent-flag)
- [97: What is the design reason for JSON output on discovery commands?](#97-what-is-the-design-reason-for-json-output-on-discovery-commands)
- [98: How should a script handle the exit code of the CLI?](#98-how-should-a-script-handle-the-exit-code-of-the-cli)
- [99: What are the risks of running a template from a remote URL?](#99-what-are-the-risks-of-running-a-template-from-a-remote-url)
- [100: Why does the CLI check the target directory before it writes anything?](#100-why-does-the-cli-check-the-target-directory-before-it-writes-anything)
- [101: How do you move from create-tsrouter-app to the current CLI?](#101-how-do-you-move-from-create-tsrouter-app-to-the-current-cli)
- [102: How do you move from create-start-app to the current CLI?](#102-how-do-you-move-from-create-start-app-to-the-current-cli)
- [103: What should a team do with an old starter that uses the starter flag?](#103-what-should-a-team-do-with-an-old-starter-that-uses-the-starter-flag)
- [104: How do you keep a generated project up to date with TanStack libraries?](#104-how-do-you-keep-a-generated-project-up-to-date-with-tanstack-libraries)
- [105: How does the CLI differ from a plain project generator?](#105-how-does-the-cli-differ-from-a-plain-project-generator)
- [106: How does the add-on system wire code into an app?](#106-how-does-the-add-on-system-wire-code-into-an-app)
- [107: How do add-ons avoid overwriting each other?](#107-how-do-add-ons-avoid-overwriting-each-other)
- [108: What happens if two add-ons want the same file?](#108-what-happens-if-two-add-ons-want-the-same-file)
- [109: What is a good way to design a custom add-on?](#109-what-is-a-good-way-to-design-a-custom-add-on)
- [110: How do you add a new add-on to the CLI repo?](#110-how-do-you-add-a-new-add-on-to-the-cli-repo)
- [111: What does the maintain custom add-ons skill cover?](#111-what-does-the-maintain-custom-add-ons-skill-cover)
- [112: Which skills does the package ship?](#112-which-skills-does-the-package-ship)
- [113: What does the choose ecosystem integrations skill use for reference?](#113-what-does-the-choose-ecosystem-integrations-skill-use-for-reference)
- [114: When should a team choose Start over router-only mode?](#114-when-should-a-team-choose-start-over-router-only-mode)
- [115: How do you decide between a template and a starter for a team?](#115-how-do-you-decide-between-a-template-and-a-starter-for-a-team)
- [116: What is the risk of relying on the --json output across versions?](#116-what-is-the-risk-of-relying-on-the---json-output-across-versions)
- [117: How would you debug an add-on that does not show up in the generated app?](#117-how-would-you-debug-an-add-on-that-does-not-show-up-in-the-generated-app)
- [118: How would you debug a create command that fails in CI?](#118-how-would-you-debug-a-create-command-that-fails-in-ci)
- [119: How would a coding agent find the right docs for a router question?](#119-how-would-a-coding-agent-find-the-right-docs-for-a-router-question)
- [120: How would you choose between libraries and ecosystem when you plan a project?](#120-how-would-you-choose-between-libraries-and-ecosystem-when-you-plan-a-project)

---

# Easy Questions (1-40)

## 1: What is the TanStack CLI?

It is the official command line tool for TanStack. You use it to create new TanStack apps, add add-ons to an existing app, look up library docs, and list the TanStack libraries and partners. The npm package is `@tanstack/cli` and the command it installs is `tanstack`. It is still pre-1.0, so flags and output can change between releases.

## 2: What is the npm package name and the command name?

The npm package is `@tanstack/cli`. After a global install, the binary is called `tanstack`. You can also run it without installing by using `npx @tanstack/cli <command>`.

## 3: How do you create a new app with the CLI?

Run `npx @tanstack/cli create my-app`. The CLI asks a few questions unless you pass flags to skip them. The default result is a TanStack Start app with server rendering.

## 4: What does the create command build by default?

It builds a TanStack Start app. Start is the full-stack framework with server rendering, and it is the default mode.

## 5: What does the router-only flag do?

The `--router-only` flag creates a TanStack Router single page app. There is no server rendering and no Start-specific setup. Use it when you only need client routing and a static build.

## 6: What does the blank flag do?

The `--blank` flag creates the smallest useful Start project. It has one route and no starter interface. It also skips the default Tailwind setup, devtools and tests.

## 7: What does the yes flag do?

The `-y` or `--yes` flag accepts all default answers and skips the prompts. Scripts and CI jobs use it so the command does not wait for input.

## 8: What is the target directory flag for?

The `--target-dir <path>` flag sets the folder where the app root is created. Use it when you do not want the project created in the current folder.

## 9: What happens if the target folder is not empty?

The CLI stops and does not create the project. Pass `-f` or `--force` if you want to create the project anyway.

## 10: Which frameworks can the CLI create?

The CLI supports React and Solid. The `--framework` flag takes one of those names. The old value `react-cra` is mapped to `react`.

## 11: Which build tools can you choose?

You can choose Vite or Rsbuild with the `--build-tool` flag. The flag applies to React and Solid projects.

## 12: How do you choose a package manager?

Use the `--package-manager` flag and give it one of the supported names. The create engine lists npm, pnpm, yarn, bun and deno. Pass `--no-install` if you want to skip dependency installation.

## 13: How do you skip installing dependencies?

Pass `--no-install`. The project files are still created, but the CLI does not run the package manager. You then run the install step yourself.

## 14: How do you control git setup for a new project?

Pass `--git` to create a git repository. Pass `--no-git` to skip it. The flags are useful in CI, where you may already have a repository.

## 15: How do you pass add-ons when you create an app?

Use the `--add-ons` flag with a comma separated list, for example `--add-ons clerk,drizzle,tanstack-query`. The names are add-on ids. You can find them with `--list-add-ons`.

## 16: How do you see which add-ons are available?

Run `npx @tanstack/cli create --list-add-ons`. The output shows every add-on id the CLI can install.

## 17: How do you read the details of one add-on?

Use `--addon-details <addon-id>` and add `--json` for machine readable output. For example, `npx @tanstack/cli create --addon-details tanstack-query --json` returns the details for the TanStack Query add-on.

## 18: What does the json flag do?

It makes the command print JSON instead of text. Scripts and coding agents use it to read results without parsing human text. Several discovery commands support it, including `libraries`, `search-docs` and `ecosystem`.

## 19: What is the add command?

`tanstack add` adds one or more add-ons to an app that already exists. For example, `npx @tanstack/cli add clerk drizzle` adds two add-ons to the current project. Add-on names can be separated by spaces or commas.

## 20: What does the forced flag do on the add command?

The `--forced` flag forces the add-on to be added. Use it only when you understand why the CLI refused the add-on in the first place, for example a conflict with another add-on.

## 21: What do the examples flags do?

`--examples` includes the demo pages in the generated app. `--no-examples` leaves them out. Use `clean-demos` if you want to remove demo files from a project after it is created.

## 22: What does the libraries command do?

It lists the TanStack libraries known to the CLI. Add `--json` to get machine readable output, or `--group <group>` to filter by a library group. It is a good first command when you need the library ids for other commands.

## 23: What does the doc command do?

It fetches one page of TanStack documentation. The command takes a library id and a path, for example `tanstack doc router framework/react/overview`. Use `--docs-version` to pick a version, and the default is `latest`.

## 24: What does the search-docs command do?

It searches the TanStack documentation for a query. You can narrow the search with `--library` and `--framework`. The `--limit` flag sets how many results you get. The default is 10 and the maximum is 50.

## 25: What does the ecosystem command do?

It lists TanStack ecosystem partners, such as hosting or data providers. You can filter the list with `--category` or `--library`. Add `--json` for scripts.

## 26: What is the telemetry command?

`tanstack telemetry` shows and changes anonymous usage telemetry. The subcommands are `status`, `enable` and `disable`. Telemetry is on by default.

## 27: What data does the CLI send in telemetry?

It sends command names, durations, the selected framework, build tool, package manager and add-on ids, and coarse result data. It does not send project names, file paths, raw search queries or environment variables. The CLI README lists these rules.

## 28: How do you turn telemetry off?

Run `tanstack telemetry disable`. You can also set `DO_NOT_TRACK=1` or `TANSTACK_CLI_TELEMETRY_DISABLED=1`. Telemetry is also turned off automatically when the `CI` environment variable is set.

## 29: What does the clean-demos command do?

It removes demo and example files from a project that the CLI created. It takes an optional target directory, which defaults to the current folder. Run it with `--dry-run` first to see the list of files without deleting anything.

## 30: What does the pin-versions command do?

It pins the versions of the TanStack libraries in the project. Use it when you want stable versions instead of the latest ones. The command description is "Pin versions of the TanStack libraries."

## 31: What is the difference between a starter and an add-on?

An add-on adds code, dependencies and hooks to an app. A starter is a preset list of add-ons and holds configuration only, with no code of its own. You can use a starter as a shortcut to pick many add-ons at once.

## 32: What does the template flag accept?

The `--template` flag takes a URL or a built-in template id. A local path also works, because the CLI treats values that start with `./`, `../` or `/` as local paths. The template sets up the project from that source.

## 33: What does the template-id flag do?

The `--template-id <id>` flag creates the project from one of the built-in template ids. It is a more direct option than passing a URL to `--template`.

## 34: What is the deprecated starter flag?

The `--starter` flag is deprecated. The help text says to use `--template` instead. Old scripts that use `--starter` still parse, but new scripts should move to `--template`.

## 35: What is create-tsrouter-app now?

It is a thin wrapper package that is kept for compatibility. It prints a warning and then runs the new CLI in router-only mode. New projects should run `npx @tanstack/cli create --router-only` directly.

## 36: What is the dev command for?

`tanstack dev` creates a sandbox app and watches the built-in framework templates and add-ons. Developers use it to test a template or add-on change without creating a new app each time. It accepts the same options as `create`.

## 37: What does the dev-watch option do?

The `--dev-watch <path>` option watches a framework directory and rebuilds when a file changes. The `--run-dev` option starts the app dev server next to the watcher. Both options belong to the `dev` workflow.

## 38: What does the intent flag do?

The `--intent` flag sets up TanStack Intent skill mappings for coding agents. The `--no-intent` flag skips that setup. The same flag is also available on the `add` command.

## 39: Does the CLI have an MCP server command?

No. In version 0.72.16, the CLI has no `mcp` subcommand. Coding agents use the `--json` output of discovery commands such as `libraries`, `search-docs` and `doc`, and the Intent skill setup.

## 40: How do TanStack Start and TanStack Router differ in the CLI?

Start is the full-stack framework that the CLI creates by default. It adds server rendering on top of Router. Router is the type-safe routing library underneath Start. The `--router-only` flag gives you Router alone in a single page app.

# Moderate Questions (41-80)

## 41: How do you create a router-only app without prompts?

Run `npx @tanstack/cli create my-app --router-only -y`. The `-y` flag accepts the defaults, so the command runs without questions. This is the same router-only mode the old create-tsrouter-app package used.

## 42: How do you build a React app with Rsbuild in one command?

Run `npx @tanstack/cli create my-app --build-tool rsbuild -y`. The `--build-tool` flag picks Rsbuild over Vite. Rsbuild is one of the two bundler choices the CLI offers for React and Solid.

## 43: How do you create an app with add-ons already installed?

Pass the add-on ids to `--add-ons` as a comma separated list. For example, `npx @tanstack/cli create my-app --add-ons clerk,drizzle,tanstack-query -y` creates the app with those three add-ons. The add-on ids come from `--list-add-ons`.

## 44: How do you add an add-on to a project that already exists?

Run `npx @tanstack/cli add clerk drizzle` from the project root. The add command takes one or more add-on names, separated by spaces or commas. The project must be a TanStack app that the CLI can read.

## 45: How do you pass options to an add-on?

Use the `--add-on-config` flag with a JSON string. The string holds the option values for the add-ons you pick. Check the add-on details with `--addon-details <addon-id> --json` to see which options the add-on accepts.

## 46: Why do you run --addon-details with --json in a script?

The text output is made for people and can change between releases. The JSON output is stable enough to parse. Your script reads the fields it needs and ignores the rest.

## 47: How do you find TanStack libraries from a script?

Run `npx @tanstack/cli libraries --json` and parse the output with `JSON.parse`. You can add `--group <group>` to narrow the list. The output gives you the library ids that the `doc` and `search-docs` commands expect.

```js
import { execFile } from "node:child_process";
import { promisify } from "node:util";

const run = promisify(execFile);

// execFile does not start a shell, so arguments are passed as they are.
const { stdout } = await run("npx", ["@tanstack/cli", "libraries", "--json"]);
const libraries = JSON.parse(stdout);
console.log(libraries);
```

## 48: How do you search the docs for a topic like loaders?

Run `npx @tanstack/cli search-docs "loaders" --library router --framework react --json`. The query is required. The `--library` and `--framework` flags narrow the results, and `--limit` sets how many come back.

## 49: How do you read one docs page from the terminal?

Run `npx @tanstack/cli doc router framework/react/overview`. The first argument is the library id and the second is the docs path. Add `--json` if a script reads the output.

## 50: When would you use search-docs and doc together?

Use `search-docs` first to find the right page. Then call `doc` with the library id and the path from the result. This two step flow keeps each result small.

## 51: How do you limit the number of search results?

Pass `--limit <n>`. The default is 10 and the maximum is 50, so keep the limit low when the output goes into a prompt.

## 52: How do you list partners for one category?

Run `npx @tanstack/cli ecosystem --category <category>`. The category is resolved against the known categories. Add `--library <id>` to see only the partners that support one TanStack library.

## 53: How do you remove demo files before you ship a project?

Run `npx @tanstack/cli clean-demos --dry-run` to see the files that would be removed. Then run it again without `--dry-run`, and use `-y` if you want to skip the confirmation prompt.

## 54: How do you check telemetry status in CI?

Run `npx @tanstack/cli telemetry status --json`. The CLI turns telemetry off on its own when the CI variable is set, so you usually do not need to set anything extra.

## 55: How do you choose a linter or formatter toolchain?

Use the `--toolchain` flag with the option the CLI lists, such as eslint or biome. Pass `--no-toolchain` to skip the toolchain step. Both flags are on the create command.

## 56: How do you choose a deployment target?

Use the `--deployment` flag and pick one of the listed deployment adapters. The engine ships adapters for hosts such as Vercel, Netlify and Cloudflare. Check the list in your CLI version before you script it.

## 57: What is a good set of flags for a CI pipeline?

A common set is `-y`, `--no-install`, `--no-git` and `--target-dir <path>`. The `-y` flag removes prompts, the other flags skip steps that CI does not need. Add `--json` if the pipeline reads the result.

## 58: Why does the CLI refuse some project names?

The CLI checks the project name before it writes files. A name that fails the check stops the command with an error message. Pick a name that matches the npm package name rules.

## 59: How do you use a template from a remote URL?

Pass the URL to `--template`, for example `--template https://example.com/template.json`. The CLI fetches the template and uses it to create the project. Treat a remote template like code you run, because it decides what files the project gets.

## 60: What does the deprecated tailwind flag mean now?

The `--tailwind` and `--no-tailwind` flags are kept for compatibility. Standard scaffolds always enable Tailwind. If you want a project without Tailwind, use `--blank`, which also drops the default starter UI.

## 61: How do you move from the starter flag to the template flag?

Replace `--starter` with `--template`. The help text marks the starter flag as deprecated. The template flag accepts a URL or a built-in template id.

## 62: How do you use the starter init command in new code?

Do not use it in new code. The `starter init` command is a deprecated alias for template creation. Use `template init` and `template compile` instead.

## 63: What does the add-on init command do?

`tanstack add-on init` creates an add-on from the current project. You run it inside a project that already has the code you want to turn into an add-on. The command writes the add-on metadata for you.

## 64: What does add-on compile do?

`tanstack add-on compile` updates an add-on from the current project. Use it after you change the project and want the add-on to match. Run it again each time the add-on code changes.

## 65: What does add-on dev do?

`tanstack add-on dev` watches the project files. It keeps the `.add-on` and `add-on.json` files up to date while you work. It saves you from running compile by hand after every edit.

## 66: What does template init do?

`tanstack template init` creates a project template from the current project. The template is a reusable setup you can share with a team. Run `template compile` after you change the project to regenerate the template JSON file.

## 67: What fields does add-on info.json have?

The file has `name`, `description` and `type`. The type is one of add-on, toolchain, deployment or example. It also has `phase`, `modes`, `priority`, `dependsOn` and `conflicts`, plus optional `routes`, `integrations` and `options`.

## 68: What do the modes field and the phase field do?

The `modes` field lists the project modes the add-on supports. The engine notes list two modes, `file-router` and `code-router`. The `phase` field sets when the add-on runs, as setup, add-on or example.

## 69: What does the priority field do?

It sets the order in which add-ons run. A lower number runs earlier. The engine groups the ranges so toolchains run first, then core libraries, then UI foundations, then feature add-ons, and deployment last.

## 70: What do dependsOn and conflicts do?

`dependsOn` lists add-ons that must be present for this add-on to work. `conflicts` lists add-ons that cannot be used with it. The engine checks both when it finalizes the add-on list.

## 71: What are integrations in add-on metadata?

An integration tells the engine where to place generated code in the app. The types are provider, root-provider, vite-plugin, devtools, header-user and layout. Each type has its own place in the generated files.

## 72: What does a provider integration do?

A provider integration wraps the app in the root route file. It is a common way to add a context provider, such as a query client, to every route. The engine writes the wrapper into `__root.tsx`.

## 73: What does a devtools integration do?

A devtools integration is placed after the app in the root route file. This keeps the devtools panel outside the main app tree.

## 74: What does a vite-plugin integration do?

It adds a plugin to the Vite configuration file. Use it when an add-on needs a build step in Vite.

## 75: How do you give an add-on a select option?

Add an entry under `options` with `type` set to `select`, plus a `label`, a `default` and a list of `options` with `value` and `label`. The database example in the engine docs uses this shape, with PostgreSQL and SQLite choices.

## 76: What do the EJS template variables give you?

Templates can read values such as `projectName`, `typescript`, `tailwind`, `fileRouter`, `addOnEnabled`, `routes` and `integrations`. Use them to write code that changes with the options the user picked. An add-on template can check `addOnEnabled['tanstack-query']` before it writes an import.

## 77: How do file names control the output?

A file ending in `.ejs` is processed as a template and the `.ejs` part is removed. A file named `_dot_gitignore` becomes `.gitignore`. A file with a `__option__` prefix is only written when that option is picked.

## 78: What does the append suffix do?

A file ending in `.append` adds its content to an existing file. Use it to add a line to a file that another add-on already writes, without replacing the file.

## 79: What does the force flag do on add, and when is it needed?

The `--forced` flag tells the CLI to add the add-on even when the normal checks would stop it. It is rarely the right fix. First check `dependsOn` and `conflicts` in the add-on metadata, then use the flag only when you know the risk.

## 80: Why do add-ons and starters use metadata instead of code in starters?

A starter has only configuration, which keeps it small and easy to share. The code lives in the add-ons, so the starter just names which add-ons to use. This keeps one add-on maintained in one place, even when many starters use it.

# Advanced Questions (81-120)

## 81: How does the CLI decide between Start and router-only output?

The CLI reads the `--router-only` flag and the template options when it normalizes the command line. The project mode is always file-based routing. Router-only mode then removes the Start-specific parts, such as server rendering. The `create-tsrouter-app` wrapper sets router-only mode as its default.

## 82: Why is the CLI split from the create engine?

The `@tanstack/cli` package holds the commands, prompts and output formats. The `@tanstack/create` package holds the engine that renders frameworks, add-ons and toolchains. This split lets the command surface change without touching the templates. In version 0.72.16 the CLI depends on `@tanstack/create` at 0.71.15.

## 83: How is the framework code laid out in the engine?

Each framework has its own folder, such as `react` and `solid`. Inside it, `project/base` holds the base app, `add-ons` holds the add-on code, `toolchains` holds lint and format setup, `hosts` holds deployment targets and `examples` holds demo projects. Other frameworks follow the same layout.

## 84: How does the engine turn a template file into project output?

The engine reads each file and applies its naming rules. A file ending in `.ejs` is rendered with the project variables, and other files are copied as they are. Files with the `.append` suffix add to existing output. A helper named `ignoreFile()` can skip a file during rendering.

## 85: How do templates build import paths between files?

The engine provides a `relativePath(target, stripExt?)` helper. It calculates the relative import path from the current file to the target. Using the helper avoids hard coded paths like `../../` in templates, which break when a file moves.

## 86: How do templates produce install and run commands for the right package manager?

The engine provides `getPackageManagerAddScript` for install commands and `getPackageManagerRunScript` for run commands. Both pick the command for the package manager the user chose, such as npm, pnpm or bun. Templates call these helpers instead of writing package manager names by hand.

## 87: What does finalizeAddOns do?

It takes the add-ons the user picked and works out the final list. It uses the dependency and conflict data from each add-on to do that. The CLI calls it while it prepares the project.

## 88: Why do add-on options get defaults filled in before rendering?

The `populateAddOnOptionsDefaults` step fills in the default value for each option the user did not set. A template can then read every option without checking whether the user set it. This keeps templates short and avoids missing value errors.

## 89: Why does the engine run toolchains before add-ons?

Toolchains have the lowest priority numbers, in the range 0 to 10. They set up lint and format rules, and they run before feature add-ons add their code. Running them first means the feature code is written in the final layout.

## 90: How are routes and integrations gathered before rendering?

The engine collects the routes from every enabled add-on and puts them in a `routes` list. It does the same for integrations, which go in an `integrations` list. Templates then read those lists when they write shared files.

## 91: What does dev-watch depend on?

The dev-watch feature uses the `chokidar` file watcher. The `dev` command and `add-on dev` both watch project files and rebuild or refresh output when a file changes. This keeps the feedback loop short while you write an add-on.

## 92: What does the add-on dev command keep up to date?

It keeps the `.add-on` and `add-on.json` files in step with the project files. Those two files are the metadata the engine reads. Running it while you edit saves you from calling `add-on compile` after each change.

## 93: How do you test the CLI itself?

The package uses Vitest for unit tests, with `npm test` for one run and `npm run test:watch` for watch mode. The end to end suite uses Playwright. The `test:e2e` script runs tests tagged `@blocking`, and `test:e2e:matrix` runs the tests tagged `@matrix`.

## 94: How do you lint the CLI source?

The package has a `test:lint` script that runs ESLint on the `src` folder. It is part of the CLI repo, not the generated apps. Run it before you open a pull request against the CLI.

## 95: What is the Node.js requirement?

The package sets its engine field to `^20.17.0 || >=22.9.0`. Node 21, Node 20 before 20.17 and Node 22 before 22.9 fall outside that range. Check the engine field in the installed package if your CI image uses an older Node version.

## 96: Why do many commands have a hidden agent flag?

The hidden `--agent` flag marks a command as started by an agent instead of a person. The help text describes it as internal, so it is hidden from normal help output.

## 97: What is the design reason for JSON output on discovery commands?

Discovery commands like `libraries`, `search-docs`, `doc` and `ecosystem` are meant to be read by tools. JSON output gives a stable shape that a script or agent can parse without guessing. Human text is for reading only.

## 98: How should a script handle the exit code of the CLI?

Check the exit code and the JSON output together. A non zero exit code means the command failed. Do not parse the human text in a script, because the wording can change between releases.

## 99: What are the risks of running a template from a remote URL?

The template decides which files are written and which packages are installed. A malicious or broken template can write files you did not expect. Review the template before you use it in a shared pipeline, and pin the URL to a version you trust.

## 100: Why does the CLI check the target directory before it writes anything?

Writing into a folder with existing files can overwrite work. The CLI stops when the folder is not empty unless you pass `--force`.

## 101: How do you move from create-tsrouter-app to the current CLI?

Replace the old command with `npx @tanstack/cli create <name> --router-only`. The old package prints a deprecation warning and calls the same CLI code. Updating the command removes the warning and makes the project setup explicit.

## 102: How do you move from create-start-app to the current CLI?

Use `npx @tanstack/cli create <name>`. The default output is a TanStack Start app, so no extra flag is needed for the same result. Check the flags you used before and map each one to the current name.

## 103: What should a team do with an old starter that uses the starter flag?

Convert it to a template or a set of add-ons. The `--starter` flag is deprecated, and the help text says to use `--template`. Moving the setup now avoids a break when the old flag is removed.

## 104: How do you keep a generated project up to date with TanStack libraries?

The `pin-versions` command pins the TanStack library versions in a project. Review the changes it makes, then run the project tests. Do not rely on the latest tag for production builds, because the latest version can change at any time.

## 105: How does the CLI differ from a plain project generator?

A plain generator writes files once and then stops. The TanStack CLI also adds add-ons to existing apps, searches the docs, lists libraries and runs a dev watcher for add-on authors.

## 106: How does the add-on system wire code into an app?

Each add-on declares where its code goes with integrations and routes. The engine merges those declarations into shared files such as the root route and the layout wrapper.

## 107: How do add-ons avoid overwriting each other?

The engine uses the priority field to order the writes, the dependency and conflict fields to check the set, and the append suffix to add lines to a shared file. Together these rules keep the output stable. An add-on that writes a whole shared file can still break the others, so use append for shared files.

## 108: What happens if two add-ons want the same file?

The engine uses the priority order and the append suffix to combine the output. An add-on that does not use append can replace the file that an earlier add-on wrote. Add a conflict entry if the two add-ons cannot share a file safely.

## 109: What is a good way to design a custom add-on?

Keep the add-on small and declare every file it writes. Use integrations for shared wiring, options for choices, and dependsOn for the add-ons it needs. Test the add-on with `tanstack dev` before you share it.

## 110: How do you add a new add-on to the CLI repo?

Build the add-on in a test project, then run `add-on init` to create the metadata. Move the code into the add-ons folder of the framework it targets, and run `add-on compile` after each change. Run the test suite before you open a pull request.

## 111: What does the maintain custom add-ons skill cover?

The package ships a skill named `maintain-custom-addons-dev-watch`. It covers custom add-ons that use the dev watcher. Coding agents can load it when they work on add-on code.

## 112: Which skills does the package ship?

The `skills` folder includes `create-app-scaffold`, `add-addons-existing-app`, `choose-ecosystem-integrations`, `maintain-custom-addons-dev-watch` and `query-docs-library-metadata`. Each one is a `SKILL.md` file that explains one task to a coding agent. The `--intent` flag sets up TanStack Intent skill mappings for coding agents.

## 113: What does the choose ecosystem integrations skill use for reference?

Its references folder covers authentication providers, data layer providers and deployment targets. They are guidance for choosing providers. Check the current provider docs before you commit to one.

## 114: When should a team choose Start over router-only mode?

Choose Start when the app needs server rendering, server functions or a deployment adapter. Choose router-only when the app is a client single page app and a static build is enough. The choice shapes the whole project, so make it before you add add-ons.

## 115: How do you decide between a template and a starter for a team?

Use a template when the team needs a reusable project with its own files. Use add-ons or a starter when the team needs a preset list of features on top of the standard project. Both can be shared, but a template gives more control.

## 116: What is the risk of relying on the --json output across versions?

The shape of the output can change in a new release. Pin the CLI version in your pipeline and test the parser after each update. A small test that checks one field catches most breaking changes early.

## 117: How would you debug an add-on that does not show up in the generated app?

Start with `--list-add-ons` and check that the add-on id is listed. Then check the `modes` and `dependsOn` fields, and the `conflicts` list. Finally, look at the priority and the integrations, because a wrong placement can hide the code.

## 118: How would you debug a create command that fails in CI?

Run the same command locally with `--json` and check the error. Confirm the target directory is empty, the project name is valid and the package manager is installed. Remember that the CI variable turns telemetry off.

## 119: How would a coding agent find the right docs for a router question?

It runs `search-docs` with a query and the `--library router` and `--framework react` filters. It then reads the top result with `doc`, using the library id and the path from the search output. The `--json` flag keeps both steps easy to parse.

## 120: How would you choose between libraries and ecosystem when you plan a project?

Use `libraries` to see the TanStack packages and their groups, and use `ecosystem` to see the outside partners that work with them. Filter both lists to the library you plan to use. Pick the partners only after you confirm they fit your hosting and data needs.
