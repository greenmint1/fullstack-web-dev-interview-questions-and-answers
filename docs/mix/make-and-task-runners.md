# Make and Task Runners Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers: 50 easy, 50 moderate and 50 advanced. It covers GNU Make, npm scripts, just, Task (Taskfile), Turborepo, Nx and Gulp, and when to pick each one. The answers describe how these tools behave in current versions, and they avoid version-specific details where a general rule is enough.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is GNU Make and what is it used for?](#1-what-is-gnu-make-and-what-is-it-used-for)
- [2: Where does make look for its configuration file?](#2-where-does-make-look-for-its-configuration-file)
- [3: What are targets, prerequisites and recipes in a Makefile?](#3-what-are-targets-prerequisites-and-recipes-in-a-makefile)
- [4: Why do recipe lines in a Makefile need a tab character?](#4-why-do-recipe-lines-in-a-makefile-need-a-tab-character)
- [5: What does make do when you run it with no arguments?](#5-what-does-make-do-when-you-run-it-with-no-arguments)
- [6: How do you run a specific target with make?](#6-how-do-you-run-a-specific-target-with-make)
- [7: When does make run a recipe and when does it skip a target?](#7-when-does-make-run-a-recipe-and-when-does-it-skip-a-target)
- [8: What is a phony target and why would you declare one?](#8-what-is-a-phony-target-and-why-would-you-declare-one)
- [9: How do you change the default goal in a Makefile?](#9-how-do-you-change-the-default-goal-in-a-makefile)
- [10: What do the at sign and the minus sign mean at the start of a recipe line?](#10-what-do-the-at-sign-and-the-minus-sign-mean-at-the-start-of-a-recipe-line)
- [11: What does the dry run flag do in make?](#11-what-does-the-dry-run-flag-do-in-make)
- [12: What does the always-make flag do?](#12-what-does-the-always-make-flag-do)
- [13: How do you define and use a variable in a Makefile?](#13-how-do-you-define-and-use-a-variable-in-a-makefile)
- [14: How do you set a variable from the command line?](#14-how-do-you-set-a-variable-from-the-command-line)
- [15: What does the ?= assignment do?](#15-what-does-the--assignment-do)
- [16: What does the += operator do?](#16-what-does-the--operator-do)
- [17: How do environment variables interact with Makefile variables?](#17-how-do-environment-variables-interact-with-makefile-variables)
- [18: How do you add a comment to a Makefile?](#18-how-do-you-add-a-comment-to-a-makefile)
- [19: How do you split a long line in a Makefile?](#19-how-do-you-split-a-long-line-in-a-makefile)
- [20: Does each line in a recipe run in the same shell?](#20-does-each-line-in-a-recipe-run-in-the-same-shell)
- [21: Why do you see commands printed when make runs?](#21-why-do-you-see-commands-printed-when-make-runs)
- [22: What does a clean target usually do?](#22-what-does-a-clean-target-usually-do)
- [23: What does the include directive do in a Makefile?](#23-what-does-the-include-directive-do-in-a-makefile)
- [24: What is npm and where do project scripts live?](#24-what-is-npm-and-where-do-project-scripts-live)
- [25: How do you run an npm script?](#25-how-do-you-run-an-npm-script)
- [26: How do you pass extra arguments to an npm script?](#26-how-do-you-pass-extra-arguments-to-an-npm-script)
- [27: Which binaries can an npm script call without a full path?](#27-which-binaries-can-an-npm-script-call-without-a-full-path)
- [28: What is npx and how does it relate to scripts?](#28-what-is-npx-and-how-does-it-relate-to-scripts)
- [29: What is a pre hook or post hook in npm scripts?](#29-what-is-a-pre-hook-or-post-hook-in-npm-scripts)
- [30: What does the npm workspace flag do?](#30-what-does-the-npm-workspace-flag-do)
- [31: What is just and what file does it read?](#31-what-is-just-and-what-file-does-it-read)
- [32: How do you list the recipes in a justfile?](#32-how-do-you-list-the-recipes-in-a-justfile)
- [33: What is Task and what file does it use?](#33-what-is-task-and-what-file-does-it-use)
- [34: What is Turborepo?](#34-what-is-turborepo)
- [35: What is Nx?](#35-what-is-nx)
- [36: What is Gulp and what was it used for?](#36-what-is-gulp-and-what-was-it-used-for)
- [37: What is the difference between a task runner and a build tool?](#37-what-is-the-difference-between-a-task-runner-and-a-build-tool)
- [38: What is an automatic variable in a Makefile?](#38-what-is-an-automatic-variable-in-a-makefile)
- [39: What is incremental building?](#39-what-is-incremental-building)
- [40: What happens when a command in a recipe fails?](#40-what-happens-when-a-command-in-a-recipe-fails)
- [41: Why would a JavaScript project use a Makefile?](#41-why-would-a-javascript-project-use-a-makefile)
- [42: What does the -j flag do in make?](#42-what-does-the--j-flag-do-in-make)
- [43: What shell does make use to run recipes?](#43-what-shell-does-make-use-to-run-recipes)
- [44: What does the shell function do in a Makefile?](#44-what-does-the-shell-function-do-in-a-makefile)
- [45: How do you use a shell variable inside a recipe?](#45-how-do-you-use-a-shell-variable-inside-a-recipe)
- [46: How do you show the version of make and of the other tools?](#46-how-do-you-show-the-version-of-make-and-of-the-other-tools)
- [47: What is a basic Taskfile structure?](#47-what-is-a-basic-taskfile-structure)
- [48: How do you run a task from a Taskfile?](#48-how-do-you-run-a-task-from-a-taskfile)
- [49: How do you run a just recipe that takes an argument?](#49-how-do-you-run-a-just-recipe-that-takes-an-argument)
- [50: How is a monorepo orchestrator different from a plain task runner?](#50-how-is-a-monorepo-orchestrator-different-from-a-plain-task-runner)

### Moderate Questions (51-100)

- [51: How do pattern rules work in GNU Make?](#51-how-do-pattern-rules-work-in-gnu-make)
- [52: What is a static pattern rule and when would you choose it over a plain pattern rule?](#52-what-is-a-static-pattern-rule-and-when-would-you-choose-it-over-a-plain-pattern-rule)
- [53: What does the stem automatic variable hold in a pattern rule?](#53-what-does-the-stem-automatic-variable-hold-in-a-pattern-rule)
- [54: What is the difference between the all prerequisites variable and the variable that keeps duplicates?](#54-what-is-the-difference-between-the-all-prerequisites-variable-and-the-variable-that-keeps-duplicates)
- [55: What is an order-only prerequisite and how is it used?](#55-what-is-an-order-only-prerequisite-and-how-is-it-used)
- [56: What does the variable for newer prerequisites contain?](#56-what-does-the-variable-for-newer-prerequisites-contain)
- [57: What is the difference between = and := when you assign a variable?](#57-what-is-the-difference-between--and--when-you-assign-a-variable)
- [58: Why can a recursive variable cause a shell command to run many times?](#58-why-can-a-recursive-variable-cause-a-shell-command-to-run-many-times)
- [59: What does the shell assignment operator do?](#59-what-does-the-shell-assignment-operator-do)
- [60: How do wildcard and patsubst help build a list of files?](#60-how-do-wildcard-and-patsubst-help-build-a-list-of-files)
- [61: What does the foreach function do?](#61-what-does-the-foreach-function-do)
- [62: How do define and call work together?](#62-how-do-define-and-call-work-together)
- [63: What does the eval function do and when is it risky?](#63-what-does-the-eval-function-do-and-when-is-it-risky)
- [64: How do conditional directives work in a Makefile?](#64-how-do-conditional-directives-work-in-a-makefile)
- [65: How do target-specific variables help?](#65-how-do-target-specific-variables-help)
- [66: How does vpath help when the source files are in another folder?](#66-how-does-vpath-help-when-the-source-files-are-in-another-folder)
- [67: Why does make sometimes delete files that you never named as targets?](#67-why-does-make-sometimes-delete-files-that-you-never-named-as-targets)
- [68: Why should a recipe call the MAKE variable instead of typing make?](#68-why-should-a-recipe-call-the-make-variable-instead-of-typing-make)
- [69: How do you export a variable so that recipes can read it?](#69-how-do-you-export-a-variable-so-that-recipes-can-read-it)
- [70: What does the keep going flag do when you run several targets?](#70-what-does-the-keep-going-flag-do-when-you-run-several-targets)
- [71: How would you debug a Makefile that runs the wrong rule?](#71-how-would-you-debug-a-makefile-that-runs-the-wrong-rule)
- [72: How do the warning and error functions help?](#72-how-do-the-warning-and-error-functions-help)
- [73: What do the question flag and the touch flag do?](#73-what-do-the-question-flag-and-the-touch-flag-do)
- [74: How do you run a Makefile target in a subfolder?](#74-how-do-you-run-a-makefile-target-in-a-subfolder)
- [75: How can a Makefile call npm scripts without repeating the commands?](#75-how-can-a-makefile-call-npm-scripts-without-repeating-the-commands)
- [76: Why should parallel builds avoid two targets that write the same file?](#76-why-should-parallel-builds-avoid-two-targets-that-write-the-same-file)
- [77: What does the not parallel special target do?](#77-what-does-the-not-parallel-special-target-do)
- [78: What does the output sync option do with parallel jobs?](#78-what-does-the-output-sync-option-do-with-parallel-jobs)
- [79: What is the wait prerequisite and how does it change the order of parallel work?](#79-what-is-the-wait-prerequisite-and-how-does-it-change-the-order-of-parallel-work)
- [80: How does the load limit flag help with parallel builds?](#80-how-does-the-load-limit-flag-help-with-parallel-builds)
- [81: How do you run the same npm script in every package of a monorepo?](#81-how-do-you-run-the-same-npm-script-in-every-package-of-a-monorepo)
- [82: What do run-s and run-p do in npm-run-all?](#82-what-do-run-s-and-run-p-do-in-npm-run-all)
- [83: How does concurrently differ from npm-run-all?](#83-how-does-concurrently-differ-from-npm-run-all)
- [84: What does node --run do?](#84-what-does-node---run-do)
- [85: Which environment variables does npm set for a script?](#85-which-environment-variables-does-npm-set-for-a-script)
- [86: How do you pass a value into a Taskfile task from the command line?](#86-how-do-you-pass-a-value-into-a-taskfile-task-from-the-command-line)
- [87: How do sources and generates make a Taskfile task incremental?](#87-how-do-sources-and-generates-make-a-taskfile-task-incremental)
- [88: How does Task decide a task is up to date, and what can you change?](#88-how-does-task-decide-a-task-is-up-to-date-and-what-can-you-change)
- [89: How do you call one task from another in a Taskfile?](#89-how-do-you-call-one-task-from-another-in-a-taskfile)
- [90: How do you split a large Taskfile into several files?](#90-how-do-you-split-a-large-taskfile-into-several-files)
- [91: How do dependencies work in a justfile?](#91-how-do-dependencies-work-in-a-justfile)
- [92: How do variables and backticks work in a justfile?](#92-how-do-variables-and-backticks-work-in-a-justfile)
- [93: What is a shebang recipe in just and why would you use one?](#93-what-is-a-shebang-recipe-in-just-and-why-would-you-use-one)
- [94: How do you load environment variables from a .env file in just?](#94-how-do-you-load-environment-variables-from-a-env-file-in-just)
- [95: How do the dependsOn settings in turbo.json work with the caret?](#95-how-do-the-dependson-settings-in-turbojson-work-with-the-caret)
- [96: Why does the outputs setting matter for caching in Turborepo?](#96-why-does-the-outputs-setting-matter-for-caching-in-turborepo)
- [97: Why should a dev server task be marked as persistent in turbo.json?](#97-why-should-a-dev-server-task-be-marked-as-persistent-in-turbojson)
- [98: How do you run a Turborepo task only for packages changed since a commit?](#98-how-do-you-run-a-turborepo-task-only-for-packages-changed-since-a-commit)
- [99: How does Nx target defaults work?](#99-how-does-nx-target-defaults-work)
- [100: How do nx affected and nx run-many differ?](#100-how-do-nx-affected-and-nx-run-many-differ)

### Advanced Questions (101-150)

- [101: How does GNU make decide whether a target is out of date when its prerequisites are also targets?](#101-how-does-gnu-make-decide-whether-a-target-is-out-of-date-when-its-prerequisites-are-also-targets)
- [102: What are the two phases of a make run?](#102-what-are-the-two-phases-of-a-make-run)
- [103: What are the weak points of timestamp-based builds?](#103-what-are-the-weak-points-of-timestamp-based-builds)
- [104: How do you make a change in a compiler flag or a command trigger a rebuild?](#104-how-do-you-make-a-change-in-a-compiler-flag-or-a-command-trigger-a-rebuild)
- [105: How do automatic header dependencies work in a C build with make?](#105-how-do-automatic-header-dependencies-work-in-a-c-build-with-make)
- [106: Why do recursive makes cause trouble, and what is the alternative?](#106-why-do-recursive-makes-cause-trouble-and-what-is-the-alternative)
- [107: How does the jobserver keep parallel builds within the limit you set?](#107-how-does-the-jobserver-keep-parallel-builds-within-the-limit-you-set)
- [108: What are some causes of build failures that only show up with -j?](#108-what-are-some-causes-of-build-failures-that-only-show-up-with--j)
- [109: Why is running make on an untrusted Makefile a security risk?](#109-why-is-running-make-on-an-untrusted-makefile-a-security-risk)
- [110: How can user-supplied values cause command injection in a recipe?](#110-how-can-user-supplied-values-cause-command-injection-in-a-recipe)
- [111: Why can many shell function calls slow down a Makefile?](#111-why-can-many-shell-function-calls-slow-down-a-makefile)
- [112: When is content hashing better than timestamps for a build cache?](#112-when-is-content-hashing-better-than-timestamps-for-a-build-cache)
- [113: How does Turborepo compute the hash for a task?](#113-how-does-turborepo-compute-the-hash-for-a-task)
- [114: Why can wrong environment settings cause a stale cache hit in Turborepo?](#114-why-can-wrong-environment-settings-cause-a-stale-cache-hit-in-turborepo)
- [115: How does Turborepo's remote cache keep cached artifacts trustworthy?](#115-how-does-turborepos-remote-cache-keep-cached-artifacts-trustworthy)
- [116: How does Nx decide which projects are affected by a change?](#116-how-does-nx-decide-which-projects-are-affected-by-a-change)
- [117: What are inferred targets in Nx and how do they change the configuration?](#117-what-are-inferred-targets-in-nx-and-how-do-they-change-the-configuration)
- [118: What is the Nx daemon and when should you turn it off?](#118-what-is-the-nx-daemon-and-when-should-you-turn-it-off)
- [119: A monorepo CI run takes 40 minutes. How would you approach speeding it up?](#119-a-monorepo-ci-run-takes-40-minutes-how-would-you-approach-speeding-it-up)
- [120: A CI job restores a build cache, but make still rebuilds everything. Why?](#120-a-ci-job-restores-a-build-cache-but-make-still-rebuilds-everything-why)
- [121: What are the trade-offs between Task's checksum method and its timestamp method?](#121-what-are-the-trade-offs-between-tasks-checksum-method-and-its-timestamp-method)
- [122: When would you pick just over Make for a team project?](#122-when-would-you-pick-just-over-make-for-a-team-project)
- [123: Why did streams-based tools like Gulp lose ground to bundlers and newer build tools?](#123-why-did-streams-based-tools-like-gulp-lose-ground-to-bundlers-and-newer-build-tools)
- [124: How do exit codes behave when npm scripts are chained with a semicolon or with the double ampersand?](#124-how-do-exit-codes-behave-when-npm-scripts-are-chained-with-a-semicolon-or-with-the-double-ampersand)
- [125: How do spaces in file names affect a Makefile?](#125-how-do-spaces-in-file-names-affect-a-makefile)
- [126: Why do pipelines in recipes hide failures, and how do you fix it?](#126-why-do-pipelines-in-recipes-hide-failures-and-how-do-you-fix-it)
- [127: How do you run a Makefile on Windows?](#127-how-do-you-run-a-makefile-on-windows)
- [128: What exit codes does GNU make return, and why does it matter in CI?](#128-what-exit-codes-does-gnu-make-return-and-why-does-it-matter-in-ci)
- [129: How do you avoid leaving half-written output files after a failed or interrupted build?](#129-how-do-you-avoid-leaving-half-written-output-files-after-a-failed-or-interrupted-build)
- [130: How would you use a stamp file to skip a slow Docker build?](#130-how-would-you-use-a-stamp-file-to-skip-a-slow-docker-build)
- [131: Should build logic live in package.json scripts or in a Makefile in a monorepo?](#131-should-build-logic-live-in-packagejson-scripts-or-in-a-makefile-in-a-monorepo)
- [132: How would you make CI skip packages that did not change?](#132-how-would-you-make-ci-skip-packages-that-did-not-change)
- [133: How do the different tools report circular dependencies?](#133-how-do-the-different-tools-report-circular-dependencies)
- [134: How does Turborepo order and limit the tasks it runs?](#134-how-does-turborepo-order-and-limit-the-tasks-it-runs)
- [135: How do install scripts create a security risk, and how do you limit it?](#135-how-do-install-scripts-create-a-security-risk-and-how-do-you-limit-it)
- [136: How can secrets leak through a Makefile?](#136-how-can-secrets-leak-through-a-makefile)
- [137: Why does the wildcard function not find files in nested folders with a double star pattern?](#137-why-does-the-wildcard-function-not-find-files-in-nested-folders-with-a-double-star-pattern)
- [138: What is the cost of running each recipe line in a new shell, and how do you reduce it?](#138-what-is-the-cost-of-running-each-recipe-line-in-a-new-shell-and-how-do-you-reduce-it)
- [139: How do you write npm scripts that work on Windows and macOS?](#139-how-do-you-write-npm-scripts-that-work-on-windows-and-macos)
- [140: How would you run tests in parallel shards with make?](#140-how-would-you-run-tests-in-parallel-shards-with-make)
- [141: How do you avoid a race when a Taskfile's deps run in parallel?](#141-how-do-you-avoid-a-race-when-a-taskfiles-deps-run-in-parallel)
- [142: What is double expansion and where does it show up in Makefiles?](#142-what-is-double-expansion-and-where-does-it-show-up-in-makefiles)
- [143: Does make rebuild its own Makefile and included files before running the goal?](#143-does-make-rebuild-its-own-makefile-and-included-files-before-running-the-goal)
- [144: How do you debug an unexpected cache miss in Turborepo?](#144-how-do-you-debug-an-unexpected-cache-miss-in-turborepo)
- [145: When would you choose Nx over Turborepo?](#145-when-would-you-choose-nx-over-turborepo)
- [146: When would you choose Bazel over GNU make for a polyglot build?](#146-when-would-you-choose-bazel-over-gnu-make-for-a-polyglot-build)
- [147: How would you make a database migration task safe to run more than once?](#147-how-would-you-make-a-database-migration-task-safe-to-run-more-than-once)
- [148: How would you run Make and Turborepo together without caching twice?](#148-how-would-you-run-make-and-turborepo-together-without-caching-twice)
- [149: How would you move a team from Gulp to npm scripts and a bundler?](#149-how-would-you-move-a-team-from-gulp-to-npm-scripts-and-a-bundler)
- [150: How would you choose a task tool for a new team project?](#150-how-would-you-choose-a-task-tool-for-a-new-team-project)

---

# Easy Questions (1-50)

## 1: What is GNU Make and what is it used for?

GNU Make is a build tool. It reads a set of rules from a file, usually called a Makefile, and runs commands to bring files up to date. It was built for compiling C programs, but it works for any job that turns input files into output files, such as bundling assets, generating code or running a test suite. Make decides what to run by comparing file timestamps.

## 2: Where does make look for its configuration file?

By default, GNU make looks in the current directory for a file named `GNUmakefile`, then `makefile`, then `Makefile`, and uses the first one it finds. To use another file, pass it with the `-f` flag, for example `make -f build/tasks.mk test`. The `-C` flag changes to another directory before reading the file.

## 3: What are targets, prerequisites and recipes in a Makefile?

A rule has three parts. The target is the thing to build, which is usually a file name but can also be a plain label. The prerequisites come after the colon and are the things the target depends on. The recipe is the list of shell commands under the rule. Each recipe line starts with a tab.

```makefile
dist/app.js: src/index.js src/util.js
	mkdir -p dist
	cat src/index.js src/util.js > dist/app.js
```

## 4: Why do recipe lines in a Makefile need a tab character?

Make requires every recipe line to start with a tab character. Spaces do not count, and a line that starts with spaces gives the error "missing separator". This is an old rule in Make, and it catches many people because editors often turn tabs into spaces. If you cannot use tabs, GNU make lets you change the character with the `.RECIPEPREFIX` variable, but most projects keep the tab.

## 5: What does make do when you run it with no arguments?

It builds the default goal. By default, that is the first target in the Makefile whose name does not start with a dot. Targets that start with a dot are special built-in names, so they are skipped. You can set the default goal yourself with `.DEFAULT_GOAL`, which is useful when the first target is a helper and not the main build.

## 6: How do you run a specific target with make?

Pass the target name after the command, for example `make test` or `make dist/app.js`. You can list several targets, and make runs them in the order given. Each target runs only if it needs to, based on its prerequisites and the files on disk.

## 7: When does make run a recipe and when does it skip a target?

Make runs a recipe when the target file does not exist, or when one of its prerequisites is newer than the target. If the target exists and every prerequisite is older than it, make prints a message such as "is up to date" and skips the recipe. This timestamp check is the basis of incremental builds.

## 8: What is a phony target and why would you declare one?

A phony target is a name that does not refer to a file, such as `clean`, `test` or `install`. You declare it with the `.PHONY` special target. Without the declaration, make checks whether a file called `clean` exists, and if one does, the recipe might never run. Declaring phony targets tells make to run the recipe every time.

```makefile
.PHONY: clean test

clean:
	rm -rf dist

test:
	npm test
```

## 9: How do you change the default goal in a Makefile?

Set the `.DEFAULT_GOAL` variable to the target you want to run when no target is given. A common pattern is to put a `help` target first in the file and make it the default. The `help` target prints the list of useful targets, so a new team member can see what to run.

```makefile
.DEFAULT_GOAL := help

.PHONY: help build test

help:
	@echo "build: bundle the app"
	@echo "test: run the tests"

build:
	npm run build

test:
	npm test
```

## 10: What do the at sign and the minus sign mean at the start of a recipe line?

The at sign, `@`, tells make not to print the command before running it. The minus sign, `-`, tells make to ignore the exit code of that line, so the recipe continues even if the command fails. They can be combined, for example `-@rm -f old.log`. Both are written at the very start of the recipe line, before the command.

## 11: What does the dry run flag do in make?

The `-n` flag, also written `--dry-run`, prints the commands that make would run without running them. It is a good way to check what a rule will do before you run it on real files. Lines that use the `$(MAKE)` variable or that start with a plus sign still run, because they are needed to build the sub-make or the job server.

## 12: What does the always-make flag do?

The `-B` flag, also written `--always-make`, tells make to rebuild every target it visits, even when the files look up to date. It is useful when you want a full rebuild without deleting files by hand. It does not change the Makefile, and it only affects the current run.

## 13: How do you define and use a variable in a Makefile?

Assign a value with `NAME = value` and read it with `$(NAME)`. Parentheses are the usual form, but `${NAME}` also works. Single-letter names can skip the parentheses, so `$X` is the same as `$(X)`, but most projects always use the parentheses for clarity.

```makefile
SRC_DIR = src
OUT_DIR = dist

$(OUT_DIR)/app.js: $(SRC_DIR)/index.js
	mkdir -p $(OUT_DIR)
	cp $(SRC_DIR)/index.js $(OUT_DIR)/app.js
```

## 14: How do you set a variable from the command line?

Put the assignment after the make command, such as `make BUILD_MODE=production build`. A variable set this way overrides the same variable defined inside the Makefile. This makes it easy to change a setting for one run without editing the file.

## 15: What does the ?= assignment do?

The `?=` operator sets a variable only if it has no value yet. This lets a default value in the Makefile be replaced by an environment variable or a command-line value. For example, `PORT ?= 3000` keeps the value 3000 unless something else already set `PORT`.

## 16: What does the += operator do?

The `+=` operator adds text to the end of an existing variable, with a space in between. It is commonly used to build up a list of flags or files in several places in the Makefile. Using it on a variable that was never set simply creates that variable.

```makefile
CFLAGS = -Wall
CFLAGS += -O2
```

## 17: How do environment variables interact with Makefile variables?

Environment variables become make variables when make starts, so a Makefile can read them. If the Makefile assigns a variable with the same name, the Makefile value wins, unless you run make with the `-e` flag. Command-line assignments win over both. This order is easy to forget when a shell variable seems to have no effect.

## 18: How do you add a comment to a Makefile?

Start the comment with the `#` character. Make ignores everything from the `#` to the end of the line. A `#` inside a recipe line is not treated as a comment by make, because the shell receives it, so check the shell's rules for that case.

```makefile
# Build the production bundle
build:
	npm run build
```

## 19: How do you split a long line in a Makefile?

End the line with a backslash. Make joins it with the next line, and the result is treated as one line. This works for long lists of prerequisites, long variable values and long shell commands in a recipe.

```makefile
SOURCES = src/index.js \
          src/util.js \
          src/config.js
```

## 20: Does each line in a recipe run in the same shell?

No. By default, make starts a new shell for each recipe line, so a variable set or a directory changed on one line is lost on the next line. To keep state, join the commands with `&&` or a backslash, or add the `.ONESHELL` special target so the whole recipe runs in a single shell.

## 21: Why do you see commands printed when make runs?

Make prints each recipe line before running it, unless the line starts with `@` or the whole run is silent. This echo helps you see what happened during a build. The `-s` flag, also written `--silent`, turns off the echo for every line without changing the commands themselves.

## 22: What does a clean target usually do?

A clean target removes the files that the build created, so you can start from a fresh state. It is usually marked as phony and uses a command such as `rm -rf dist`. Running it again when nothing is left should not fail, so the command often includes `-f` with `rm`.

## 23: What does the include directive do in a Makefile?

The `include` directive reads another file into the current Makefile, as if its text were written in place. Use `-include` (with a leading dash) when the file might not exist, because make then skips it without an error. This is common for generated dependency files and for shared settings.

## 24: What is npm and where do project scripts live?

npm is the package manager that ships with Node.js. Project scripts live in the `scripts` field of the `package.json` file. Each key is the script name and each value is the shell command that runs for it.

```json
{
  "name": "shop-frontend",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "test": "vitest run",
    "lint": "eslint ."
  }
}
```

## 25: How do you run an npm script?

Use `npm run` followed by the script name, for example `npm run build`. The scripts `start`, `test`, `stop` and `restart` have a shorter form, so `npm test` and `npm start` work without the word run. Running `npm run` with no name lists every script that the project defines.

## 26: How do you pass extra arguments to an npm script?

Add two dashes after the script name, then the arguments. For example, `npm run lint -- --fix` runs the lint script and adds `--fix` to the command at the end. Without the two dashes, npm tries to read the flag itself and it does not reach the script.

## 27: Which binaries can an npm script call without a full path?

npm adds the project's `node_modules/.bin` folder to the PATH when it runs a script. So a script can call a tool installed as a dependency, such as `eslint` or `vite`, by its plain name. This is why a script can work without a global install of the tool.

## 28: What is npx and how does it relate to scripts?

`npx` runs a package binary. With no package name given, it runs a binary from the project's dependencies, which is handy inside scripts. If the binary is not installed, npx can download and run it for one time. Newer npm versions also offer `npm exec`, which does the same job.

## 29: What is a pre hook or post hook in npm scripts?

npm runs a script named `prebuild` before `build`, and a script named `postbuild` after it, when you run `npm run build`. This works for any script name with a pre or post prefix. It is a simple way to add a setup or cleanup step without changing the main script.

```json
{
  "scripts": {
    "prebuild": "rm -rf dist",
    "build": "vite build",
    "postbuild": "echo Build finished"
  }
}
```

## 30: What does the npm workspace flag do?

In a monorepo that uses npm workspaces, the `-w` flag (or `--workspace`) runs a command in one named package, for example `npm run build -w packages/ui`. The `--workspaces` flag runs the command in every workspace. This avoids a separate `cd` into each package folder.

## 31: What is just and what file does it read?

`just` is a command runner. You write named recipes in a file called `justfile`, and then run them with `just <recipe>`. It is a simpler tool than make, because it does not check file timestamps and it does not try to build files. It is mainly used to save and name commands that a team runs often.

## 32: How do you list the recipes in a justfile?

Run `just --list`, or `just -l`, to print every recipe with its comment. Recipes that are marked as private do not appear in the list. Running `just` with no argument runs the first recipe in the file, so put a safe default such as `default` or `help` at the top.

## 33: What is Task and what file does it use?

Task, also called go-task, is a task runner that reads a file named `Taskfile.yml`. Each task has a name and a list of commands. You run a task with `task <name>`, and you can list the tasks with `task --list`. It is written in Go and ships as one binary.

## 34: What is Turborepo?

Turborepo is a build system for JavaScript and TypeScript monorepos. It runs the same task, such as build or test, across many packages in the right order and caches the results. Its settings live in a `turbo.json` file at the root of the repository. It is built to make large workspaces fast, not to replace a general command runner.

## 35: What is Nx?

Nx is a build system for monorepos that supports many languages and frameworks. It keeps a graph of the projects in the workspace and uses it to run tasks in order, skip what did not change, and cache results. Its main settings live in `nx.json`, and each project can also have a `project.json` file.

## 36: What is Gulp and what was it used for?

Gulp is a JavaScript task runner that was popular for front-end builds around 2015 to 2020. It works with streams: files are read with `gulp.src`, passed through a chain of `.pipe` steps, and written with `gulp.dest`. Many teams have since moved to tools such as Vite or esbuild, so Gulp is now mostly found in older projects.

## 37: What is the difference between a task runner and a build tool?

A build tool, such as GNU Make, decides what to rebuild by checking which input files changed since the output was made. A task runner, such as npm scripts or just, runs named commands when you ask for them, and it does not usually track files. Both can run commands in order, but only the build tool is designed around the idea of outputs and inputs.

## 38: What is an automatic variable in a Makefile?

An automatic variable is a special make variable that gets its value from the rule it appears in. Inside a recipe, it holds the target name, the prerequisites and similar values. These variables save you from repeating file names in every rule, and they are the main reason pattern rules are short.

## 39: What is incremental building?

Incremental building means only the steps that depend on a changed input are run again. The rest of the outputs are reused from the last build. This makes builds faster, especially for large projects where a full rebuild takes minutes.

## 40: What happens when a command in a recipe fails?

By default, make stops the whole build as soon as a recipe command returns a non-zero exit code. It prints an error that names the target and the code. You can ignore a failing line with the `-` prefix, or keep going on other targets with the `-k` flag. Add the `.DELETE_ON_ERROR` special target if you want make to delete a target whose recipe failed, so a half-written file does not look up to date next time.

## 41: Why would a JavaScript project use a Makefile?

A Makefile gives a project one set of named commands for building, testing and deploying, and it works the same on a laptop and in CI. It can also manage file-based steps that npm scripts do not track well, such as generating code or converting images. Many JavaScript teams keep npm as the package manager and use a small Makefile as a front door for the common commands.

## 42: What does the -j flag do in make?

The `-j` flag tells make to run independent targets at the same time. For example, `make -j4` allows up to four jobs at once. Without the number, `-j` allows unlimited jobs, which can overload a machine. Parallel runs only help when the targets do not depend on each other.

## 43: What shell does make use to run recipes?

By default, make runs recipes with `/bin/sh`. You can change the shell by setting the `SHELL` variable in the Makefile, such as `SHELL := /bin/bash`. A change like this affects how commands with bash-only features run, so it is set once at the top of the file.

## 44: What does the shell function do in a Makefile?

The `$(shell ...)` function runs a shell command while make reads the Makefile and returns its output as text. Newlines in the output become spaces. It is often used to read a value such as a git commit or a version number from another command.

```makefile
GIT_SHA := $(shell git rev-parse --short HEAD)
```

## 45: How do you use a shell variable inside a recipe?

Write a double dollar sign, `$$`, so make passes a single dollar sign to the shell. For example, `$$HOME` becomes `$HOME` in the shell. A single `$HOME` would be read by make first, and make would look for its own variable named HOME, which is usually empty.

## 46: How do you show the version of make and of the other tools?

Run `make --version` to print the GNU make version. Use `npm --version` for npm, and the matching version flag for just or Task. Checking the version helps when a Makefile uses a feature that older releases do not support.

## 47: What is a basic Taskfile structure?

A Taskfile has a `version` key and a `tasks` map. Each task can list commands in `cmds`, and tasks listed in `deps` run first. The version key is required in Taskfile version 3, which is the current format.

```yaml
version: "3"

tasks:
  build:
    cmds:
      - npm run build

  test:
    deps: [build]
    cmds:
      - npm test
```

## 48: How do you run a task from a Taskfile?

Run `task` followed by the task name, for example `task build`. Run `task --list` to see every task that has a description. Running `task` with no name runs the task called `default`, if the file defines one.

## 49: How do you run a just recipe that takes an argument?

Give the argument after the recipe name, for example `just greet Ana`. Recipes can set default values for arguments in the justfile, so calling the recipe with no argument still works. This is a simple way to pass a value to a command without editing it.

## 50: How is a monorepo orchestrator different from a plain task runner?

A plain task runner runs commands in one project, and you tell it what to run. A monorepo orchestrator, such as Turborepo or Nx, also knows how the packages depend on each other. It runs tasks in the right order across packages, can run only the packages affected by a change, and caches the results so repeat runs are fast.

# Moderate Questions (51-100)

## 51: How do pattern rules work in GNU Make?

A pattern rule uses a percent sign as a wildcard in the target and the prerequisites. The percent sign matches the same text in both places, so one rule can build every file of a kind. The rule below turns any `.c` file into a matching `.o` file.

```makefile
CC = cc
CFLAGS = -Wall -O2

%.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@
```

Make tries the pattern rule for each file it needs and uses the first one whose prerequisite exists or can be built.

## 52: What is a static pattern rule and when would you choose it over a plain pattern rule?

A static pattern rule limits the pattern to a list of targets you name. You write the list first, then a colon, then the pattern. This is safer than a plain pattern rule when several files have the same suffix but should use different rules, because the rule only applies to the listed targets.

```makefile
OBJS = main.o util.o

$(OBJS): %.o: %.c
	$(CC) $(CFLAGS) -c $< -o $@
```

## 53: What does the stem automatic variable hold in a pattern rule?

It holds the part of the target name that the percent sign matched. For a target `util.o` matched by the rule `%.o: %.c`, the stem is `util`. It is useful when a recipe needs the base name without the extension, for example to build a related file name.

## 54: What is the difference between the all prerequisites variable and the variable that keeps duplicates?

The all prerequisites variable removes duplicates from the list, while the variable that keeps duplicates does not. The first one is written as a caret, and the second as a plus sign. Use the caret for normal linking commands, where repeating a library is harmless but noisy, and use the plus sign when the exact order and count matter, such as when a tool reads its inputs in sequence.

## 55: What is an order-only prerequisite and how is it used?

An order-only prerequisite is written after a pipe character in the prerequisite list. Make builds it before the target, but a change to it does not make the target out of date. The usual use is to create an output folder, because the folder's timestamp changes whenever a file is added to it, and that would otherwise force every file to rebuild.

```makefile
dist/%.js: src/%.js | dist
	cp $< $@

dist:
	mkdir -p dist
```

## 56: What does the variable for newer prerequisites contain?

It holds only the prerequisites that are newer than the target. This is handy in a recipe that should only process changed inputs, such as a linter run on the files that changed since the last check. The first prerequisite is in the separate first prerequisite variable, which is usually the main source file in a rule.

## 57: What is the difference between = and := when you assign a variable?

The equals sign creates a recursive variable, whose value is expanded each time the variable is used. The colon equals sign creates a simple variable, whose value is expanded once, at the point of assignment. A simple variable is safer when the value uses functions like shell, because it does not run the command again on every use.

```makefile
NOW_LATE = $(shell date)
NOW_EARLY := $(shell date)
```

In the first line, the date command runs each time `NOW_LATE` is used. In the second line, it runs once.

## 58: Why can a recursive variable cause a shell command to run many times?

Each use of a recursive variable expands it again, including any function calls inside it. If the variable is used in a loop or in many recipes, a `$(shell ...)` call inside it runs once per use. Switching to the colon equals form makes the expansion happen only once and speeds up large Makefiles.

## 59: What does the shell assignment operator do?

The exclamation mark equals operator, written `!=`, runs a shell command at the point of assignment and stores the output in the variable. It was added in GNU make 4.0. It works like `:=` with a shell call, so the command runs only once, when make reads that line.

```makefile
GIT_BRANCH != git rev-parse --abbrev-ref HEAD
```

## 60: How do wildcard and patsubst help build a list of files?

The `$(wildcard ...)` function expands a file pattern, such as `src/*.js`, into the list of matching files. The `$(patsubst ...)` function then rewrites each name in the list using a pattern. Together they can turn a list of sources into a list of outputs without typing each file name.

```makefile
SRC := $(wildcard src/*.js)
OUT := $(patsubst src/%.js,dist/%.js,$(SRC))
```

## 61: What does the foreach function do?

The `$(foreach var,list,text)` function repeats the text for each word in the list and joins the results with spaces. It is a way to build a new list or a set of rule names from an existing list. It is often used with `call` to create similar rules for several targets.

## 62: How do define and call work together?

The `define` directive creates a named block of text, and `$(call name,args)` expands it with arguments. Inside the block, `$(1)` stands for the first argument, `$(2)` for the second, and so on. This is how you write a reusable command template without copying it into every rule.

```makefile
define run_tests
  @echo "Testing $(1)"
  cd $(1) && npm test
endef

test-api:
	$(call run_tests,packages/api)
```

## 63: What does the eval function do and when is it risky?

The `$(eval ...)` function takes text, expands it, and then reads the result as new Makefile lines. It lets a template create many rules at once. It is risky because the text is not checked, so a file name with a space or a shell character can break the rules or run something unexpected.

## 64: How do conditional directives work in a Makefile?

Conditionals such as `ifeq`, `ifneq`, `ifdef` and `ifndef` choose which lines make reads, based on variables. They are read when make parses the file, not when a recipe runs. Use them to change compiler flags, paths or tools for a debug build or a production build.

```makefile
ifeq ($(MODE),production)
  CFLAGS = -O2
else
  CFLAGS = -g
endif
```

## 65: How do target-specific variables help?

You can set a variable for one target and its prerequisites, using the same syntax as a normal assignment but written under the target name. The value applies only inside that build, so one rule can use different flags without changing the global setting. This is useful for a debug or a release variant of the same target.

```makefile
dist/debug.js: MODE := debug
dist/debug.js: src/index.js
	cp $< $@
```

## 66: How does vpath help when the source files are in another folder?

The `vpath` directive and the `VPATH` variable tell make to search other folders when it looks for a prerequisite. When make cannot find `util.c` in the current folder, it checks the folders in the list. This keeps the rules simple when source and build folders are kept apart.

```makefile
vpath %.c src lib
```

## 67: Why does make sometimes delete files that you never named as targets?

Make treats some files created during a chain of implicit rules as intermediate files. After the final target is built, make removes these files to keep the folder clean. If you need to keep them, list them under the `.SECONDARY` special target, or name them as explicit targets in your rules.

## 68: Why should a recipe call the MAKE variable instead of typing make?

Calling `$(MAKE)` starts a sub-make that keeps the flags of the parent, such as `-j` and `-n`. Typing `make` directly loses those flags and can break parallel builds. The `$(MAKE)` form also keeps the dry run working, because make knows the line is part of the build tool.

```makefile
subdirs:
	$(MAKE) -C packages/api
	$(MAKE) -C packages/web
```

## 69: How do you export a variable so that recipes can read it?

Use the `export` directive on the variable name, or on all variables with `export` on its own line. Exported variables are placed in the environment of every command the recipe runs. This is how a Makefile passes a setting, such as `NODE_ENV`, to tools like npm.

```makefile
export NODE_ENV = production

build:
	npm run build
```

## 70: What does the keep going flag do when you run several targets?

The `-k` flag tells make to keep building other targets after one fails. Targets that depend on the failed one are still skipped. This is useful in CI when you want to see all the failures in one run, not just the first one.

## 71: How would you debug a Makefile that runs the wrong rule?

Start with the dry run flag, `-n`, to see the commands, and use `-p` to print the internal rules and variables that make has read. The `--debug=b` option shows why each target is rebuilt or skipped. Adding `$(info ...)` lines to the Makefile can also show the value of a variable at the point it is read.

## 72: How do the warning and error functions help?

The `$(warning text)` function prints a message and keeps going, while `$(error text)` prints a message and stops make at that point. They are useful to check that required variables have a value, for example that `VERSION` was passed on the command line. Both run when make reads the file, not when a recipe runs.

```makefile
ifndef VERSION
$(error Set VERSION by running make release VERSION=1.2.0)
endif
```

## 73: What do the question flag and the touch flag do?

The `-q` flag makes make exit with status 0 when the target is up to date and 1 when it is not, without running the recipe. It is useful in scripts that need to know whether a step is needed. The `-t` flag updates the timestamp of each target to now, without running the recipe, which is handy when you have changed a file on purpose and do not want a rebuild.

## 74: How do you run a Makefile target in a subfolder?

Use the `-C` flag to change into the folder before make reads the Makefile there. For example, `make -C packages/api test` runs the `test` target in that package. This is cleaner than writing `cd` in a recipe, because the shell does not keep its state between recipe lines.

## 75: How can a Makefile call npm scripts without repeating the commands?

Keep the actual commands in `package.json` and let the Makefile call them with `npm run`. The Makefile then holds the order and the file rules, and npm holds the commands. This avoids two copies of a command that can drift apart over time.

```makefile
.PHONY: build test lint

build:
	npm run build

test: build
	npm run test

lint:
	npm run lint
```

## 76: Why should parallel builds avoid two targets that write the same file?

When make runs targets in parallel, the order is not fixed. If two targets write the same output file, the result depends on which one finishes last, and the file can be corrupted or wrong. Each target should write its own output, and shared files should be built by one target that others list as a prerequisite.

## 77: What does the not parallel special target do?

The `.NOTPARALLEL` special target, when used with no prerequisites, turns off parallel execution for the whole Makefile, even when `-j` is given. Use it when a recipe is not safe to run next to others, such as one that changes a shared database.

## 78: What does the output sync option do with parallel jobs?

When many jobs run at once, their output would mix together. The `--output-sync` option, also written `-O`, holds each job's output and prints it as one block. Setting it to `target` groups output by target, which keeps logs readable in CI.

```makefile
make -j8 --output-sync=target build
```

## 79: What is the wait prerequisite and how does it change the order of parallel work?

The `.WAIT` special prerequisite, added in GNU make 4.4, separates prerequisites into groups. Make finishes everything before `.WAIT` before it starts the ones after it, even when `-j` would allow them to run together. This is a simple way to order steps in a parallel build without making each step depend on the last one by name.

```makefile
all: clean .WAIT build test

clean:
	rm -rf dist

build:
	npm run build

test:
	npm test
```

## 80: How does the load limit flag help with parallel builds?

The `-l` flag, also written `--max-load`, tells make not to start new jobs while the system load average is above a given value. For example, `make -j -l 4` lets make run many jobs, but holds back when the machine is busy. It is useful on shared build servers where a full parallel build would slow down other work.

## 81: How do you run the same npm script in every package of a monorepo?

With npm workspaces, the `--workspaces` flag runs the script in every package that has it. The short form `-ws` does the same. For example, `npm run test --workspaces --if-present` skips packages that do not define a test script, so one missing script does not stop the run.

## 82: What do run-s and run-p do in npm-run-all?

The `npm-run-all` package provides the commands `run-s` and `run-p`. The first runs the named npm scripts one after another, and the second runs them in parallel. It is a common way to combine several scripts in one npm script without writing shell operators by hand. Check the package's maintenance status before you adopt it in a new project.

```json
{
  "scripts": {
    "check": "run-s lint test",
    "dev": "run-p watch:css watch:js"
  }
}
```

## 83: How does concurrently differ from npm-run-all?

The `concurrently` package runs several commands at the same time and shows their output with a prefix for each one. It is designed for development, such as running a web server and a file watcher together, and it can stop everything when one command exits. It is a common choice for `dev` scripts that run several processes.

## 84: What does node --run do?

Recent versions of Node.js, starting with version 22, include a `--run` option. It runs a script from the `scripts` field of `package.json` without needing npm. It is a lighter option for running simple scripts, but it does not replace npm for installing packages or for managing workspaces.

## 85: Which environment variables does npm set for a script?

npm sets variables such as `npm_package_name`, `npm_package_version` and `npm_lifecycle_event`, and the script can read them from the shell. The lifecycle event variable holds the name of the script that is running. These values are handy for logging or for a shared script that changes behavior by name.

```json
{
  "scripts": {
    "report": "node -e \"console.log(process.env.npm_lifecycle_event)\""
  }
}
```

## 86: How do you pass a value into a Taskfile task from the command line?

Task accepts variables after the task name in the form `NAME=value`, for example `task deploy ENV=staging`. Inside the file, read the value as `{{.ENV}}`. Arguments placed after a double dash are available as `{{.CLI_ARGS}}`, which lets a task pass extra flags to a tool.

```yaml
version: "3"

tasks:
  deploy:
    cmds:
      - echo "Deploying to {{.ENV}}"
      - npx wrangler deploy {{.CLI_ARGS}}
```

## 87: How do sources and generates make a Taskfile task incremental?

Task skips a task when the files listed in `sources` have not changed since the last run and the files listed in `generates` exist. By default, Task compares checksums of the source files, so a file that was touched but not changed does not trigger a rebuild. Without these keys, Task runs the task every time.

```yaml
version: "3"

tasks:
  bundle:
    sources:
      - src/**/*.js
    generates:
      - dist/app.js
    cmds:
      - npm run build
```

## 88: How does Task decide a task is up to date, and what can you change?

By default, Task uses a checksum method, which compares the contents of the source files with what it saw last time. The `method` key can switch to timestamps or to no check at all. The `--force` flag, or `-f`, runs a task even when it is up to date.

## 89: How do you call one task from another in a Taskfile?

Inside `cmds`, add a step with the `task` key to call another task by name. This is different from `deps`, which runs the listed tasks before the current one and can run them in parallel. Use `cmds` with `task` when the call should happen in the middle of a sequence of commands.

```yaml
version: "3"

tasks:
  release:
    cmds:
      - task: build
      - npm publish
```

## 90: How do you split a large Taskfile into several files?

Use the `includes` key to load other Taskfiles under a namespace. Each included file gets its own tasks, and you call them with the namespace, such as `task docker:build`. This keeps the main file short when a project has many areas, such as backend, frontend and infrastructure.

```yaml
version: "3"

includes:
  docker: ./tasks/docker.yml
  db: ./tasks/db.yml
```

## 91: How do dependencies work in a justfile?

A recipe can list other recipes after a colon, and just runs them first. Each dependency runs once per invocation, even when several recipes depend on it. This is a simple way to make `release` run `test` and `build` without writing those commands again.

```makefile
test:
    npm test

build:
    npm run build

release: test build
    npm publish
```

## 92: How do variables and backticks work in a justfile?

A justfile variable is set with `name := "value"` and used inside recipes as `{{name}}`. A value between backticks runs a shell command and uses its output. This lets a recipe include a value such as the current git commit without a separate script.

```makefile
version := "1.4.0"
commit := `git rev-parse --short HEAD`

image:
    docker build -t app:{{version}}-{{commit}} .
```

## 93: What is a shebang recipe in just and why would you use one?

A recipe whose first line starts with `#!` is run as one script by the interpreter named on that line, not as separate shell lines. This lets you write a Python or Node.js block with its own variables and loops, and keeps the state between lines. The file is written to a temporary location and run from there.

## 94: How do you load environment variables from a .env file in just?

Add `set dotenv-load` at the top of the justfile. just then reads a `.env` file in the working directory and exports its values to every recipe. This keeps local settings out of the justfile itself, and the file should be in `.gitignore`.

## 95: How do the dependsOn settings in turbo.json work with the caret?

In `turbo.json`, a task name with a caret, such as `^build`, means "run the build task in every package this package depends on first". A task name without the caret means "run it in the same package". So `"build": { "dependsOn": ["^build"] }` builds the libraries before the apps that use them.

```json
{
  "$schema": "https://turbo.build/schema.json",
  "tasks": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**"]
    }
  }
}
```

## 96: Why does the outputs setting matter for caching in Turborepo?

Turborepo stores the outputs of a task in its cache, and it can restore them later without running the task again. The `outputs` list tells it which files to save. If a generated folder is missing from the list, a cache hit will not bring it back, and the next build may fail.

## 97: Why should a dev server task be marked as persistent in turbo.json?

A task that runs forever, such as a dev server or a watcher, must be marked with `persistent: true`. Turborepo otherwise waits for it to finish before it moves on, and the run appears to hang. Such tasks are usually set to `cache: false` as well, because their output is not a fixed result.

```json
{
  "tasks": {
    "dev": {
      "cache": false,
      "persistent": true
    }
  }
}
```

## 98: How do you run a Turborepo task only for packages changed since a commit?

Use the `--filter` flag with a git reference, for example `turbo run build --filter=[HEAD^1]`. Turborepo then selects the packages that changed since that commit, plus the packages that depend on them. Filters can also name a package and its dependencies, using the form `web...`.

## 99: How does Nx target defaults work?

The `targetDefaults` key in `nx.json` sets shared settings for a task name across all projects. For example, a `build` default can say that the build depends on the build of its dependencies with `^build`, and that its outputs are in `dist`. Each project then inherits the defaults and can override them in its own `project.json`.

```json
{
  "targetDefaults": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["{projectRoot}/dist"],
      "cache": true
    }
  }
}
```

## 100: How do nx affected and nx run-many differ?

`nx run-many` runs a task for a list of projects, or for all of them when you pass no list. `nx affected` runs a task only for the projects that changed since a base commit, and the projects that depend on them. Use `affected` in CI on pull requests to keep runs fast, and `run-many` when you want everything checked.

# Advanced Questions (101-150)

## 101: How does GNU make decide whether a target is out of date when its prerequisites are also targets?

Make works from the goal backwards. For each target, it first checks and rebuilds each prerequisite that has a rule, and only then compares timestamps. If any prerequisite was rebuilt during this run, the target counts as out of date, even if its own file looks newer. A prerequisite with no file and no rule is an error, and make stops with a message that it has no way to make that file.

## 102: What are the two phases of a make run?

Make first reads the Makefile and all the files it includes, and builds its internal rule and variable tables. Then it works out the goal and runs the recipes that are needed. Functions like `$(shell ...)`, `$(info ...)` and `:=` assignments run during the first phase, while recipe lines run in the second. Mixing these up is a common source of surprises, such as a command that runs even when the target is up to date.

## 103: What are the weak points of timestamp-based builds?

Timestamps are only as good as the file system and the workflow around it. Checking out a branch, restoring a CI cache or copying a folder can give every file a new timestamp, which forces a full rebuild. Coarse timestamps on some file systems can miss a change made within the same second. Clock skew between a network drive and a local machine can also produce wrong results.

## 104: How do you make a change in a compiler flag or a command trigger a rebuild?

Make only compares timestamps of files, so it does not notice when a flag or a recipe changes. A common fix is a stamp file that holds the current flags. The stamp is rewritten only when the flags change, and the outputs depend on it, so a change in flags makes the outputs out of date.

```makefile
FLAGS := $(CFLAGS) $(LDFLAGS)

.flags: FORCE
	@echo '$(FLAGS)' | cmp -s - .flags || echo '$(FLAGS)' > .flags

build/app: src/app.c .flags
	$(CC) $(FLAGS) src/app.c -o build/app

.PHONY: FORCE
FORCE:
```

## 105: How do automatic header dependencies work in a C build with make?

The compiler can write a small dependency file for each object file that lists the headers it used. The `-MMD` flag writes it, and `-MP` adds an empty rule for each header so that deleting a header does not break the build. The Makefile includes these files, so a change in any header rebuilds the objects that use it.

```makefile
CFLAGS += -MMD -MP

SRCS := $(wildcard src/*.c)
OBJS := $(SRCS:src/%.c=build/%.o)
DEPS := $(OBJS:.o=.d)

build/%.o: src/%.c | build
	$(CC) $(CFLAGS) -c $< -o $@

build:
	mkdir -p build

-include $(DEPS)
```

## 106: Why do recursive makes cause trouble, and what is the alternative?

A recursive make runs a separate make for each folder. Each child make only sees its own rules, so the top-level make cannot schedule work across folders well, and dependencies between folders are easy to get wrong. The non-recursive style, described in a well-known essay on the topic, uses one top-level Makefile that includes a fragment from each folder. Every rule then lives in one graph, which lets `-j` work across the whole tree.

## 107: How does the jobserver keep parallel builds within the limit you set?

GNU make creates a pool of tokens equal to the `-j` value and shares it with every sub-make and with recipes that use the `+` prefix. Each job takes a token before it starts and gives it back when it ends. The token pool is passed through the `MAKEFLAGS` variable with the `--jobserver-auth` option, so nested builds do not multiply the number of running jobs.

## 108: What are some causes of build failures that only show up with -j?

The usual cause is a missing prerequisite. Two targets may read a file that a third target writes, and the order works in serial builds only because make happens to visit them in a fixed order. Shared temporary files, folders created by two targets at once, and output that is written in place can also cause races. The fix is to declare every real dependency and to write outputs through temporary files.

## 109: Why is running make on an untrusted Makefile a security risk?

A Makefile is a program. Every recipe line runs as a shell command with the permissions of the user who ran make, and the file can also use `$(shell ...)` to run commands while it is read. A project that accepts pull requests or downloads a Makefile from another source should review it as code, and CI should run it with the least access it needs.

## 110: How can user-supplied values cause command injection in a recipe?

If a variable from the command line or the environment is placed into a recipe without care, its value can add extra shell commands. For example, a value with a semicolon and another command runs that command too. The safer approach is to quote the value in the recipe, check it with a pattern before use, or pass it as an argument that the tool reads as data.

```makefile
# Risky: the value is pasted into the shell command as is
deploy:
	./scripts/deploy.sh $(ENV)

# Safer: quote the value and reject unexpected characters
deploy:
	case "$(ENV)" in staging|production) ./scripts/deploy.sh "$(ENV)" ;; *) echo "bad env" && exit 1 ;; esac
```

## 111: Why can many shell function calls slow down a Makefile?

Each `$(shell ...)` starts a new process, and when it sits in a variable that is read many times, the cost can repeat. In a large repository, a few hundred such calls can add seconds to every run, even for `make help`. Compute the value once with `:=`, or move expensive calls into a rule that only runs when needed.

## 112: When is content hashing better than timestamps for a build cache?

A content hash is based on what the file says, not when it was saved. That makes it stable across machines, CI runners and fresh clones, and it lets a team share a remote cache safely. Timestamps are cheaper to check and need no extra work, so they are fine for one machine with a stable checkout. Turborepo and Task use content-based checks for this reason.

## 113: How does Turborepo compute the hash for a task?

Turborepo hashes the task's inputs. These include the package's tracked source files, the hashes of the tasks it depends on, the task's settings in `turbo.json`, the environment variables the task declares, and global inputs such as the root config and the lockfile. If any of these change, the hash changes and the cache misses. A cache hit restores the saved outputs and skips the command.

## 114: Why can wrong environment settings cause a stale cache hit in Turborepo?

If a task reads an environment variable that Turborepo does not know about, the variable does not change the hash. Two runs with different values can then share one cache entry, and the wrong output is restored. Declaring the variables in the `env` list of the task, or in `globalEnv` when they apply to every task, keeps the hash correct.

## 115: How does Turborepo's remote cache keep cached artifacts trustworthy?

A remote cache is shared between machines, so a poisoned entry would reach many developers and CI runs. Turborepo can sign each artifact with a secret key, and it only restores an artifact when the signature is valid. Access to the cache should also use short-lived tokens, and the cache should not hold secrets, since its outputs are copied to other machines.

## 116: How does Nx decide which projects are affected by a change?

Nx builds a graph of the projects and the files each one owns. It compares the current commit with a base commit, using the `NX_BASE` and `NX_HEAD` variables or the default base, to find the changed files. It then walks the graph to add every project that depends on a changed project. The `implicitDependencies` setting can add links that the code does not show, such as a config file read by a build script.

## 117: What are inferred targets in Nx and how do they change the configuration?

Nx plugins can read a project's config files, such as a Vite or Jest config, and create the matching targets for it automatically. These are called inferred targets. The plugin is listed in `nx.json`, and a project needs only the settings that differ from the plugin's defaults. This reduces the amount of duplicated configuration in a large workspace.

## 118: What is the Nx daemon and when should you turn it off?

The Nx daemon runs in the background and keeps the project graph and file hashes in memory, so later commands are fast. It can cause trouble in short-lived environments such as some containers and CI runners. Setting the `NX_DAEMON` variable to `false` turns it off, and this is a common choice for a clean CI job that runs once.

## 119: A monorepo CI run takes 40 minutes. How would you approach speeding it up?

Start by measuring which tasks take the most time and how often they are cached. Then run only the affected projects on each pull request, and enable a shared cache so repeat runs reuse results. Split slow test suites into shards that run in parallel, and check that dependencies are declared, so the cache does not miss for no reason. Finally, look at the install step, since a warm package cache can save minutes on every job.

## 120: A CI job restores a build cache, but make still rebuilds everything. Why?

The restored files probably get new timestamps during the restore, so every output looks older than its inputs. Make then treats every target as out of date. The fix is to use a tool that checks content, such as Task with its checksum method or a content-hash cache, or to restore the cache in a way that keeps the original timestamps.

## 121: What are the trade-offs between Task's checksum method and its timestamp method?

The checksum method reads every source file and hashes it, which costs time on large inputs, but it is correct after a fresh checkout or a cache restore. The timestamp method is faster, but it can rebuild too much after a checkout, and it can miss a change if a file's timestamp is set back. Use checksums by default and switch to timestamps only where the input set is large and the timestamps are reliable.

## 122: When would you pick just over Make for a team project?

Choose just when the main need is a set of named, documented commands with arguments and no file-based rebuild logic. Its syntax is simpler, it has no tab rule, and it loads a `.env` file cleanly. Choose Make when the work produces files and should rebuild only what changed, such as compiling assets or generating code, because just does not track outputs.

## 123: Why did streams-based tools like Gulp lose ground to bundlers and newer build tools?

Gulp pipelines run plugins in a chain, and each step often holds whole files in memory, which makes large builds slow and hard to debug. Many steps, such as bundling, minifying and resolving imports, now have a single tool that builds a graph of the whole project. Modern bundlers also handle caching and hot reloading, so a team rarely needs to write those steps by hand.

## 124: How do exit codes behave when npm scripts are chained with a semicolon or with the double ampersand?

With `&&`, the chain stops at the first command that fails, and the script exits with that failure code. With a semicolon, the shell runs the next command anyway, and the script's exit code comes from the last command. A chain that uses a semicolon can therefore report success after an earlier step failed. Use `&&` when every step must succeed.

```json
{
  "scripts": {
    "check-bad": "npm run lint ; npm run test",
    "check-good": "npm run lint && npm run test"
  }
}
```

## 125: How do spaces in file names affect a Makefile?

Make splits the prerequisite list on spaces, so a file name with a space is read as two names. To write such a name, escape the space with a backslash, for example `my\ file.txt`. A better choice is to avoid spaces in build outputs, because shell commands and other tools also split on spaces unless the name is quoted.

## 126: Why do pipelines in recipes hide failures, and how do you fix it?

By default, a shell pipeline reports the exit code of its last command only. So `curl ... | jq ...` can succeed even when curl fails. Make's default shell is `/bin/sh`, and it does not stop on pipeline errors. Set the shell flags once at the top of the Makefile to make every recipe stop on the first error and on failed pipes, which needs a shell that supports `pipefail`, such as bash.

```makefile
SHELL := /bin/bash
.SHELLFLAGS := -eu -o pipefail -c
```

## 127: How do you run a Makefile on Windows?

Make is not a native Windows tool, so the usual choice is to run it inside WSL or Git Bash. If you use Git Bash, set `SHELL` to the bash path that Make should use, and keep the commands POSIX-friendly. Path separators, quoting and tools such as `rm` or `cp` differ on `cmd.exe`, so many teams avoid that shell for recipes. Scripts in npm have the same issue, which is why they often use cross-platform helpers.

## 128: What exit codes does GNU make return, and why does it matter in CI?

GNU make returns 0 when the build succeeds, and 2 when a recipe or an error stops the build. With the `-q` flag, it returns 1 when a target is out of date and 0 when everything is current. CI systems read these codes, so a wrong code can make a failed build look like success, or make a simple check fail when nothing is wrong.

## 129: How do you avoid leaving half-written output files after a failed or interrupted build?

Write the output to a temporary name in the same folder, then rename it to the final name in the last step. A rename on the same file system is atomic, so readers see either the old file or the new one. Pair this with the `.DELETE_ON_ERROR` special target, which removes a target when its recipe fails, so the next run does not treat a partial file as up to date.

```makefile
.DELETE_ON_ERROR:

dist/bundle.js: src/index.js
	mkdir -p dist
	npx esbuild src/index.js --bundle --outfile=dist/bundle.js.tmp
	mv dist/bundle.js.tmp dist/bundle.js
```

## 130: How would you use a stamp file to skip a slow Docker build?

Docker builds are slow when they run for every change. A stamp file is an empty file that make creates after a successful build, and it depends on the files that go into the image. The image build reruns only when one of those files is newer than the stamp, and it then touches the stamp again. This keeps the build logic in make while Docker handles the image layers.

```makefile
IMAGE_INPUTS := Dockerfile package.json package-lock.json $(shell find src -type f)

.stamp-image: $(IMAGE_INPUTS)
	docker build -t shop-api:dev .
	touch $@

.PHONY: image
image: .stamp-image
```

## 131: Should build logic live in package.json scripts or in a Makefile in a monorepo?

Keep the commands that belong to one package in that package's `package.json`, because the owner of the package can change them without touching the root. Put cross-package order and file-based steps in a root-level file, such as a Makefile or a Turborepo or Nx config. Mixing both is fine, but each command should have one clear home, so a developer does not have to guess which one runs in CI.

## 132: How would you make CI skip packages that did not change?

Compare the current commit with the base branch and run only the affected packages. Turborepo can filter by a git reference, Nx can use `nx affected`, and a plain Makefile can check changed paths in a shell step before it calls each target. The base branch should be the merge base, not the tip of main, so changes that landed on main after the branch started do not trigger extra work.

## 133: How do the different tools report circular dependencies?

A cycle means a task depends on itself through other tasks, and it has no valid order. GNU make warns about a circular dependency and drops one of the edges, so the build still runs in an order that may be wrong. Turborepo and Nx treat a cycle in the task graph as an error and stop before running anything. A clear error is safer than a build that quietly runs in the wrong order.

## 134: How does Turborepo order and limit the tasks it runs?

Turborepo builds a graph from the packages and the `dependsOn` settings, then runs each task when its dependencies have finished. The order is topological, so libraries build before the apps that use them. The `--concurrency` flag limits how many tasks run at once, which is useful on a small CI runner or when tasks use a lot of memory.

## 135: How do install scripts create a security risk, and how do you limit it?

Packages can run lifecycle scripts such as `postinstall` when you install dependencies. A compromised package can run any command on the machine in that step. In CI, npm's `--ignore-scripts` flag skips these scripts, and you can then run only the scripts you trust in a separate step. Pinning dependencies with a lockfile and reviewing new packages also reduces the risk.

## 136: How can secrets leak through a Makefile?

Recipe lines are printed before they run, so a token written into a command appears in the log. Variables from the Makefile can also show up in output from `make -p`, and environment variables can end up in error messages. Keep secrets in the environment or in the CI secret store, read them inside the command, and use `@` to hide the line when it contains a value.

## 137: Why does the wildcard function not find files in nested folders with a double star pattern?

The `$(wildcard)` function matches one folder level at a time, and it does not understand the `**` pattern that many shells and tools support. To find nested files, use the `find` command inside `$(shell ...)`, or give the nested folders in the pattern one at a time. The `find` command is also faster on very large trees, because it walks the folders once.

```makefile
SRC_FILES := $(shell find src -name '*.js')
```

## 138: What is the cost of running each recipe line in a new shell, and how do you reduce it?

Each recipe line starts a new shell process, which adds time when a recipe has many short lines. The `.ONESHELL` special target runs the whole recipe in one shell, so the shell starts once and variables carry from one line to the next. The trade-off is that a failing line in the middle no longer stops the rest of the recipe unless you set `-e` in the shell flags.

## 139: How do you write npm scripts that work on Windows and macOS?

The shell that runs npm scripts differs by platform: `sh` on macOS and Linux, and `cmd.exe` on Windows. Quoting, environment variable syntax and the `&&` behavior can all differ. A common fix is to avoid shell-specific syntax and call a small Node.js script instead, or to use a helper such as `cross-env` to set environment variables in a portable way.

## 140: How would you run tests in parallel shards with make?

Give each shard its own target that runs a slice of the test suite, then let `make -j` run the shards together. Each shard should write its results to its own file, so parallel runs do not overwrite each other. A final target can merge the results after all shards finish, and it lists every shard as a prerequisite.

```makefile
SHARDS := 1 2 3 4

.PHONY: test $(addprefix test-shard-,$(SHARDS)) merge
test: $(addprefix test-shard-,$(SHARDS)) merge

test-shard-%:
	npx vitest run --shard=$*/4 --reporter=json --outputFile=results/$*.json

merge:
	node scripts/merge-results.js results
```

## 141: How do you avoid a race when a Taskfile's deps run in parallel?

Tasks listed in `deps` can run at the same time, so two of them that write the same folder can collide. The fix is to give each task its own output path, or to move the shared step into a task that runs first with `cmds`, which runs in order. Look for shared folders and temporary files in each task before you add a dependency.

## 142: What is double expansion and where does it show up in Makefiles?

Double expansion happens when text is expanded once by `$(eval ...)` or a `define` block, and then again when the recipe runs. A dollar sign that was meant for the shell can be read as a make variable on the second pass. The usual fix is to write `$$` where you want a shell variable in the first pass, so the second pass sees a single dollar sign.

## 143: Does make rebuild its own Makefile and included files before running the goal?

Yes. GNU make treats each makefile and included file as a target. If an included file has a rule to build it, make rebuilds that file first, then reads it again, and then runs the goal you asked for. This is how generated include files stay current. It is also why a broken rule for an include can stop the whole build before the goal starts.

## 144: How do you debug an unexpected cache miss in Turborepo?

Use the `--summarize` flag to write a run summary, which lists the hash of each task and the inputs that went into it. Comparing two summaries from runs that should match shows which field changed. Often the cause is an environment variable that changed, a file outside the package that was listed in `globalDependencies`, or a generated file that was not excluded from the inputs.

## 145: When would you choose Nx over Turborepo?

Nx fits teams that want more built-in structure, such as generators, plugins for many frameworks and languages, and a graph view of the workspace. Turborepo fits teams that want a small, focused tool that adds caching and task ordering to existing npm, pnpm or Yarn scripts. Both can work in a large JavaScript monorepo, so the choice depends on how much structure the team wants to adopt.

## 146: When would you choose Bazel over GNU make for a polyglot build?

Bazel is built for large, multi-language monorepos where builds must be hermetic and remote execution is needed. It tracks inputs precisely and can share a cache across a whole company. GNU make is simpler to set up and read, and it fits a small project well. Bazel has a steep learning curve and needs its own rules for each language, so the cost is worth it only at a large scale.

## 147: How would you make a database migration task safe to run more than once?

A migration task should not depend on file timestamps. Record each applied migration in a table, and have the task run only the migrations that are missing from that table. The task can then run again without harm, which matters in CI and when two developers run it at once. Make's file rules are a poor fit here, so use a simple phony target that calls the migration tool.

```makefile
.PHONY: migrate
migrate:
	npx knex migrate:latest
```

## 148: How would you run Make and Turborepo together without caching twice?

Pick one tool as the owner of caching. If Turborepo runs the builds, the Makefile should only call `turbo run` and should not add its own file rules for the same outputs. If Make owns the file rules, Turborepo should run only the steps that Make does not cover. A double setup causes stale results or wasted work, because two caches can disagree.

## 149: How would you move a team from Gulp to npm scripts and a bundler?

Start by listing what each Gulp task does, such as bundling, copying assets, compiling styles and watching files. Replace each step with a bundler plugin, a CLI tool or a small Node.js script, and then call them from `package.json`. Move one task at a time, compare the output with the old build, and remove the Gulp file only after the new build passes in CI.

## 150: How would you choose a task tool for a new team project?

Ask what the tool must do. If the work creates files from other files and should rebuild only what changed, use GNU make or a build system. If the work is a set of named commands for people to run, use npm scripts, just or Task. If the repository holds many packages with dependencies between them, add Turborepo or Nx for ordering and caching. Choose the smallest tool that meets the need, because each extra tool adds setup and something new for the team to learn.
