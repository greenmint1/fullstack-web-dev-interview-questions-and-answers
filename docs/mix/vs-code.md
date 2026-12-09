# VS Code Interview Questions and Answers

_Last updated: December 9, 2026_

150 Visual Studio Code interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target current stable VS Code (the 1.143 release line and later). Shortcuts are shown for macOS, with Windows and Linux notes where the key is different. Code samples use JSON with comments (jsonc) for settings and config files, and JavaScript or TypeScript for extension code.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Visual Studio Code?](#1-what-is-visual-studio-code)
- [2: How is VS Code different from Visual Studio?](#2-how-is-vs-code-different-from-visual-studio)
- [3: How do you open the Command Palette and what can you use it for?](#3-how-do-you-open-the-command-palette-and-what-can-you-use-it-for)
- [4: How do you open a file by its name?](#4-how-do-you-open-a-file-by-its-name)
- [5: How do you open the Settings editor and the settings JSON file?](#5-how-do-you-open-the-settings-editor-and-the-settings-json-file)
- [6: What is the difference between user settings and workspace settings?](#6-what-is-the-difference-between-user-settings-and-workspace-settings)
- [7: What is the Explorer and how do you open a folder?](#7-what-is-the-explorer-and-how-do-you-open-a-folder)
- [8: What is the difference between opening a file and opening a folder?](#8-what-is-the-difference-between-opening-a-file-and-opening-a-folder)
- [9: How do you open a terminal inside VS Code?](#9-how-do-you-open-a-terminal-inside-vs-code)
- [10: How do you show or hide the sidebar and the bottom panel?](#10-how-do-you-show-or-hide-the-sidebar-and-the-bottom-panel)
- [11: How do you search for text in one file and across the whole project?](#11-how-do-you-search-for-text-in-one-file-and-across-the-whole-project)
- [12: How do you comment and uncomment lines?](#12-how-do-you-comment-and-uncomment-lines)
- [13: How do you move or copy a line?](#13-how-do-you-move-or-copy-a-line)
- [14: How do you edit several places at once?](#14-how-do-you-edit-several-places-at-once)
- [15: What is IntelliSense?](#15-what-is-intellisense)
- [16: How do you jump to a definition and find where a function is used?](#16-how-do-you-jump-to-a-definition-and-find-where-a-function-is-used)
- [17: How do you rename a variable or function across a project?](#17-how-do-you-rename-a-variable-or-function-across-a-project)
- [18: What is the lightbulb and the quick fix menu?](#18-what-is-the-lightbulb-and-the-quick-fix-menu)
- [19: How do you format a document?](#19-how-do-you-format-a-document)
- [20: What is format on save and how do you turn it on?](#20-what-is-format-on-save-and-how-do-you-turn-it-on)
- [21: What is auto save and how do you enable it?](#21-what-is-auto-save-and-how-do-you-enable-it)
- [22: What are the Problems and Output panels used for?](#22-what-are-the-problems-and-output-panels-used-for)
- [23: How do you split the editor to see two files at once?](#23-how-do-you-split-the-editor-to-see-two-files-at-once)
- [24: How do you jump to a specific line?](#24-how-do-you-jump-to-a-specific-line)
- [25: What is Zen Mode?](#25-what-is-zen-mode)
- [26: How do you change a keyboard shortcut?](#26-how-do-you-change-a-keyboard-shortcut)
- [27: What are the minimap and sticky scroll?](#27-what-are-the-minimap-and-sticky-scroll)
- [28: What is Emmet?](#28-what-is-emmet)
- [29: What is a snippet?](#29-what-is-a-snippet)
- [30: What is an extension?](#30-what-is-an-extension)
- [31: How do you install an extension?](#31-how-do-you-install-an-extension)
- [32: How do you turn off an extension without uninstalling it?](#32-how-do-you-turn-off-an-extension-without-uninstalling-it)
- [33: What are extension recommendations?](#33-what-are-extension-recommendations)
- [34: What is the Source Control view?](#34-what-is-the-source-control-view)
- [35: How do you stage, commit and push a change in VS Code?](#35-how-do-you-stage-commit-and-push-a-change-in-vs-code)
- [36: What is the Outline view and what are breadcrumbs?](#36-what-is-the-outline-view-and-what-are-breadcrumbs)
- [37: What does the status bar show?](#37-what-does-the-status-bar-show)
- [38: How do you change the language mode of a file?](#38-how-do-you-change-the-language-mode-of-a-file)
- [39: How do you change the color theme and the icon theme?](#39-how-do-you-change-the-color-theme-and-the-icon-theme)
- [40: How do you toggle word wrap?](#40-how-do-you-toggle-word-wrap)
- [41: How do you use the regular expression and match case options in Find?](#41-how-do-you-use-the-regular-expression-and-match-case-options-in-find)
- [42: How do you open a recently used project?](#42-how-do-you-open-a-recently-used-project)
- [43: What is the difference between a preview tab and a pinned tab?](#43-what-is-the-difference-between-a-preview-tab-and-a-pinned-tab)
- [44: How do you create, rename and delete files in the Explorer?](#44-how-do-you-create-rename-and-delete-files-in-the-explorer)
- [45: What is the Debug view for?](#45-what-is-the-debug-view-for)
- [46: How do you set the indentation for a file?](#46-how-do-you-set-the-indentation-for-a-file)
- [47: What is the difference between Quick Open and the Command Palette?](#47-what-is-the-difference-between-quick-open-and-the-command-palette)
- [48: What is the Welcome page and how do you open it again?](#48-what-is-the-welcome-page-and-how-do-you-open-it-again)
- [49: How do you reload VS Code without quitting the app?](#49-how-do-you-reload-vs-code-without-quitting-the-app)
- [50: What is the Remote indicator in the bottom left corner?](#50-what-is-the-remote-indicator-in-the-bottom-left-corner)

### Moderate Questions (51-100)

- [51: What is a .code-workspace file and when should you use one?](#51-what-is-a-code-workspace-file-and-when-should-you-use-one)
- [52: What is a multi-root workspace and how do you add a folder to one?](#52-what-is-a-multi-root-workspace-and-how-do-you-add-a-folder-to-one)
- [53: How do settings work in a multi-root workspace?](#53-how-do-settings-work-in-a-multi-root-workspace)
- [54: What is launch.json and where does it live?](#54-what-is-launchjson-and-where-does-it-live)
- [55: How do you debug a Node.js script with launch.json?](#55-how-do-you-debug-a-nodejs-script-with-launchjson)
- [56: What is the difference between the node and pwa-node debug types?](#56-what-is-the-difference-between-the-node-and-pwa-node-debug-types)
- [57: How do you attach the debugger to a process that is already running?](#57-how-do-you-attach-the-debugger-to-a-process-that-is-already-running)
- [58: How do you debug TypeScript code with source maps?](#58-how-do-you-debug-typescript-code-with-source-maps)
- [59: How do you debug Jest tests in VS Code?](#59-how-do-you-debug-jest-tests-in-vs-code)
- [60: What kinds of breakpoints does VS Code support?](#60-what-kinds-of-breakpoints-does-vs-code-support)
- [61: What is the Debug Console and how do you use it while the program is paused?](#61-what-is-the-debug-console-and-how-do-you-use-it-while-the-program-is-paused)
- [62: What are compound launch configurations?](#62-what-are-compound-launch-configurations)
- [63: How do you debug a front-end app running in Chrome?](#63-how-do-you-debug-a-front-end-app-running-in-chrome)
- [64: What is tasks.json and where does it live?](#64-what-is-tasksjson-and-where-does-it-live)
- [65: How do you run an npm script as a task?](#65-how-do-you-run-an-npm-script-as-a-task)
- [66: What is a problem matcher?](#66-what-is-a-problem-matcher)
- [67: How do you make a task the default build task?](#67-how-do-you-make-a-task-the-default-build-task)
- [68: How do dependsOn and preLaunchTask work together?](#68-how-do-dependson-and-prelaunchtask-work-together)
- [69: What are task input variables?](#69-what-are-task-input-variables)
- [70: What is task.allowAutomaticTasks and why does it matter?](#70-what-is-taskallowautomatictasks-and-why-does-it-matter)
- [71: How do you load environment variables from a .env file when debugging?](#71-how-do-you-load-environment-variables-from-a-env-file-when-debugging)
- [72: How do you stage a single line or a hunk in Git?](#72-how-do-you-stage-a-single-line-or-a-hunk-in-git)
- [73: How do you resolve a merge conflict in VS Code?](#73-how-do-you-resolve-a-merge-conflict-in-vs-code)
- [74: How do you create and switch Git branches from VS Code?](#74-how-do-you-create-and-switch-git-branches-from-vs-code)
- [75: What do the git.autofetch and git.confirmSync settings do?](#75-what-do-the-gitautofetch-and-gitconfirmsync-settings-do)
- [76: What is the Timeline view and how do you see who changed a line?](#76-what-is-the-timeline-view-and-how-do-you-see-who-changed-a-line)
- [77: What is Git smart commit?](#77-what-is-git-smart-commit)
- [78: How do you set the default terminal profile?](#78-how-do-you-set-the-default-terminal-profile)
- [79: What is a Dev Container?](#79-what-is-a-dev-container)
- [80: What goes in a devcontainer.json file?](#80-what-goes-in-a-devcontainerjson-file)
- [81: How do you open a project in a Dev Container?](#81-how-do-you-open-a-project-in-a-dev-container)
- [82: What are dev container features?](#82-what-are-dev-container-features)
- [83: How does Remote-SSH work?](#83-how-does-remote-ssh-work)
- [84: How do you use VS Code with WSL?](#84-how-do-you-use-vs-code-with-wsl)
- [85: What is a profile and what does it store?](#85-what-is-a-profile-and-what-does-it-store)
- [86: How do you switch to a profile?](#86-how-do-you-switch-to-a-profile)
- [87: Where are user snippets stored and how do you create one?](#87-where-are-user-snippets-stored-and-how-do-you-create-one)
- [88: What do the scope, prefix, body and description fields of a snippet do?](#88-what-do-the-scope-prefix-body-and-description-fields-of-a-snippet-do)
- [89: What placeholders and variables can you use in a snippet?](#89-what-placeholders-and-variables-can-you-use-in-a-snippet)
- [90: What is Settings Sync?](#90-what-is-settings-sync)
- [91: What is kept out of Settings Sync, and how do you exclude items?](#91-what-is-kept-out-of-settings-sync-and-how-do-you-exclude-items)
- [92: What does a language block in settings do?](#92-what-does-a-language-block-in-settings-do)
- [93: How do you set up ESLint and Prettier to work together on save?](#93-how-do-you-set-up-eslint-and-prettier-to-work-together-on-save)
- [94: What is jsconfig.json and when do you need it?](#94-what-is-jsconfigjson-and-when-do-you-need-it)
- [95: How do you make VS Code use the TypeScript version of your project?](#95-how-do-you-make-vs-code-use-the-typescript-version-of-your-project)
- [96: What is the Testing view?](#96-what-is-the-testing-view)
- [97: What is Workspace Trust and Restricted Mode?](#97-what-is-workspace-trust-and-restricted-mode)
- [98: How do you recommend extensions to a team and mark some as unwanted?](#98-how-do-you-recommend-extensions-to-a-team-and-mark-some-as-unwanted)
- [99: How do you run an npm script from package.json?](#99-how-do-you-run-an-npm-script-from-packagejson)
- [100: What is the order of precedence for settings?](#100-what-is-the-order-of-precedence-for-settings)

### Advanced Questions (101-150)

- [101: How is VS Code split into processes, and why does that matter for performance?](#101-how-is-vs-code-split-into-processes-and-why-does-that-matter-for-performance)
- [102: What are activation events, and why should an extension activate lazily?](#102-what-are-activation-events-and-why-should-an-extension-activate-lazily)
- [103: What does a typical extension package.json contain?](#103-what-does-a-typical-extension-packagejson-contain)
- [104: What do the activate and deactivate functions do?](#104-what-do-the-activate-and-deactivate-functions-do)
- [105: How do you read and write settings from an extension?](#105-how-do-you-read-and-write-settings-from-an-extension)
- [106: How do you show messages, prompts and progress from an extension?](#106-how-do-you-show-messages-prompts-and-progress-from-an-extension)
- [107: How do you change the text in the editor from code?](#107-how-do-you-change-the-text-in-the-editor-from-code)
- [108: How do you register a completion provider for a language?](#108-how-do-you-register-a-completion-provider-for-a-language)
- [109: How do you report errors from an extension into the Problems panel?](#109-how-do-you-report-errors-from-an-extension-into-the-problems-panel)
- [110: How do you add a document formatter for a language?](#110-how-do-you-add-a-document-formatter-for-a-language)
- [111: How do you build a custom sidebar view?](#111-how-do-you-build-a-custom-sidebar-view)
- [112: What is a webview, and what are its security rules?](#112-what-is-a-webview-and-what-are-its-security-rules)
- [113: What is the Language Server Protocol, and when do you use it?](#113-what-is-the-language-server-protocol-and-when-do-you-use-it)
- [114: How do you package and publish an extension?](#114-how-do-you-package-and-publish-an-extension)
- [115: Why do extensions use a bundler such as esbuild?](#115-why-do-extensions-use-a-bundler-such-as-esbuild)
- [116: How do you test an extension?](#116-how-do-you-test-an-extension)
- [117: How do you debug an extension's own code?](#117-how-do-you-debug-an-extensions-own-code)
- [118: What does the capabilities field do in package.json?](#118-what-does-the-capabilities-field-do-in-packagejson)
- [119: What is extensionKind, and what does it control?](#119-what-is-extensionkind-and-what-does-it-control)
- [120: How do you find out why VS Code starts slowly?](#120-how-do-you-find-out-why-vs-code-starts-slowly)
- [121: How do you find an extension that uses too much CPU or memory?](#121-how-do-you-find-an-extension-that-uses-too-much-cpu-or-memory)
- [122: What is Extension Bisect and when do you use it?](#122-what-is-extension-bisect-and-when-do-you-use-it)
- [123: What do files.watcherExclude and search.exclude do, and how do they affect speed?](#123-what-do-fileswatcherexclude-and-searchexclude-do-and-how-do-they-affect-speed)
- [124: What can you do when the TypeScript server uses too much memory?](#124-what-can-you-do-when-the-typescript-server-uses-too-much-memory)
- [125: What do large file optimizations do, and when do they matter?](#125-what-do-large-file-optimizations-do-and-when-do-they-matter)
- [126: How do you control telemetry, and what does the setting do?](#126-how-do-you-control-telemetry-and-what-does-the-setting-do)
- [127: How do you collect logs when something goes wrong?](#127-how-do-you-collect-logs-when-something-goes-wrong)
- [128: What are the useful command-line flags for code?](#128-what-are-the-useful-command-line-flags-for-code)
- [129: How does an AI agent mode in the chat differ from ask and edit modes?](#129-how-does-an-ai-agent-mode-in-the-chat-differ-from-ask-and-edit-modes)
- [130: How do you give an AI assistant project rules?](#130-how-do-you-give-an-ai-assistant-project-rules)
- [131: What is MCP in VS Code and how do you configure a server?](#131-what-is-mcp-in-vs-code-and-how-do-you-configure-a-server)
- [132: What privacy questions should a team ask before using AI features in the editor?](#132-what-privacy-questions-should-a-team-ask-before-using-ai-features-in-the-editor)
- [133: What are the risks of installing extensions, and how do you reduce them?](#133-what-are-the-risks-of-installing-extensions-and-how-do-you-reduce-them)
- [134: How do you keep debug configs and tasks portable across operating systems?](#134-how-do-you-keep-debug-configs-and-tasks-portable-across-operating-systems)
- [135: How do keybindings and when clauses work together?](#135-how-do-keybindings-and-when-clauses-work-together)
- [136: How do you contribute your own settings from an extension?](#136-how-do-you-contribute-your-own-settings-from-an-extension)
- [137: How do you add a quick fix to a language, and how does VS Code know when to show it?](#137-how-do-you-add-a-quick-fix-to-a-language-and-how-does-vs-code-know-when-to-show-it)
- [138: How do you keep a long-running command from blocking the user?](#138-how-do-you-keep-a-long-running-command-from-blocking-the-user)
- [139: How do you add a TypeScript plugin to the built-in language service?](#139-how-do-you-add-a-typescript-plugin-to-the-built-in-language-service)
- [140: What is a context key, and where do you use one in an extension?](#140-what-is-a-context-key-and-where-do-you-use-one-in-an-extension)
- [141: How do you handle multiple workspace folders in an extension?](#141-how-do-you-handle-multiple-workspace-folders-in-an-extension)
- [142: How do you cache data in an extension so it survives a restart?](#142-how-do-you-cache-data-in-an-extension-so-it-survives-a-restart)
- [143: What is the difference between the main window, a remote window and a dev container from the extension's point of view?](#143-what-is-the-difference-between-the-main-window-a-remote-window-and-a-dev-container-from-the-extensions-point-of-view)
- [144: What happens when two extensions register formatters for the same language?](#144-what-happens-when-two-extensions-register-formatters-for-the-same-language)
- [145: A teammate says their editor is slow after they open a big monorepo. How do you troubleshoot it?](#145-a-teammate-says-their-editor-is-slow-after-they-open-a-big-monorepo-how-do-you-troubleshoot-it)
- [146: Format on save changes many lines in a file that you did not edit. What do you check?](#146-format-on-save-changes-many-lines-in-a-file-that-you-did-not-edit-what-do-you-check)
- [147: Breakpoints in a Next.js or other framework app do not hit. How do you find the cause?](#147-breakpoints-in-a-nextjs-or-other-framework-app-do-not-hit-how-do-you-find-the-cause)
- [148: A dev container is slow on macOS when you run npm install and the dev server. What helps?](#148-a-dev-container-is-slow-on-macos-when-you-run-npm-install-and-the-dev-server-what-helps)
- [149: How would you roll out a shared VS Code setup to a team without forcing personal choices?](#149-how-would-you-roll-out-a-shared-vs-code-setup-to-a-team-without-forcing-personal-choices)
- [150: How would you send usage data from an extension without ignoring the user's privacy setting?](#150-how-would-you-send-usage-data-from-an-extension-without-ignoring-the-users-privacy-setting)

---

# Easy Questions (1-50)

## 1: What is Visual Studio Code?

Visual Studio Code, usually called VS Code, is a free source code editor from Microsoft. It runs on Windows, macOS and Linux. It is built on Electron, so the app is made with web technologies, and it has a large extension marketplace. Most web developers use it for JavaScript, TypeScript, HTML, CSS and Node.js work.

## 2: How is VS Code different from Visual Studio?

Visual Studio is a full IDE, mostly used for .NET and C++ work, and it is a paid product with a large install. VS Code is a lighter editor. It gets its language support from extensions and language servers, so you add only what you need for your stack. The names are similar, but the two products are separate.

## 3: How do you open the Command Palette and what can you use it for?

Press `Cmd+Shift+P` on macOS or `Ctrl+Shift+P` on Windows and Linux. The Command Palette lists almost every action in the editor, such as "Format Document", "Reload Window" or "Preferences: Open User Settings (JSON)". You type part of the name and press Enter to run it. It is the fastest way to find a command that has no shortcut.

## 4: How do you open a file by its name?

Press `Cmd+P` (or `Ctrl+P`) to open Quick Open, then type part of the file name. You can also type `:` followed by a line number to jump to a line in the file you are on, or `@` followed by a symbol name to jump to a function or class in the file. Typing `>` in Quick Open switches it to Command Palette mode.

## 5: How do you open the Settings editor and the settings JSON file?

Press `Cmd+,` (or `Ctrl+,`) to open the Settings editor. It has a search box and a form-style UI. To edit the raw file, run "Preferences: Open User Settings (JSON)" from the Command Palette. Both views change the same settings, so you can use whichever is faster for you.

## 6: What is the difference between user settings and workspace settings?

User settings apply to every project you open on your machine. Workspace settings apply only to the current project and are stored in a `.vscode/settings.json` file inside the project folder. Workspace settings win over user settings when both set the same key. Because the workspace file is usually committed to Git, it is a good place to store team-wide rules such as the formatter or the tab size.

## 7: What is the Explorer and how do you open a folder?

The Explorer is the file tree in the Activity Bar on the left. You open it with `Cmd+Shift+E`. To open a project, choose "File > Open Folder" and select the project folder. VS Code then shows that folder as the root of the tree, and the Explorer lists its files and subfolders.

## 8: What is the difference between opening a file and opening a folder?

Opening a single file gives you a small editor window with no project context, so features like search, Git and debugging have little to work with. Opening a folder gives VS Code the whole project. It can read the folder's settings, `.vscode` config, Git history and dependencies. For most web work, open the project folder, not a single file.

## 9: How do you open a terminal inside VS Code?

Press `` Ctrl+` `` (backtick) to toggle the integrated terminal. It opens at the bottom of the window, and it starts in the project folder. You can open a new terminal with the plus button in the terminal panel, or run "Terminal: Create New Terminal" from the Command Palette. Each terminal is a real shell, so you can run `npm install`, `git` or any other command there.

## 10: How do you show or hide the sidebar and the bottom panel?

Press `Cmd+B` to toggle the primary sidebar, which holds the Explorer, Search, Source Control and Extensions views. Press `Cmd+J` to toggle the panel at the bottom, which holds the Terminal, Problems, Output and Debug Console. You can also use the View menu for both.

## 11: How do you search for text in one file and across the whole project?

Press `Cmd+F` to search inside the current file. The Find widget has buttons for match case, whole word and regular expressions. Press `Cmd+Shift+F` to search across all files in the workspace. The search panel lets you filter by folder, include or exclude paths, and replace text in many files at once.

## 12: How do you comment and uncomment lines?

Select the lines and press `Cmd+/` (or `Ctrl+/`). VS Code uses the right comment syntax for the file type, so `//` in JavaScript, `<!-- -->` in HTML and `/* */` in CSS. Press the same shortcut again to remove the comment. If you want a block comment, use `Shift+Option+A` on macOS.

## 13: How do you move or copy a line?

Press `Option+Up` or `Option+Down` on macOS (`Alt+Up` or `Alt+Down` on Windows and Linux) to move the current line up or down. Press `Shift+Option+Up` or `Shift+Option+Down` to copy the line above or below. These keys work on a selection as well, so you can move a whole block of code.

## 14: How do you edit several places at once?

Hold `Option` and click to add a cursor on each line you click. Press `Cmd+D` to select the next match of the word under the cursor, and press it again to add the next match. `Cmd+Shift+L` selects every match in the file. Anything you type then applies to all the cursors at once.

## 15: What is IntelliSense?

IntelliSense is the set of smart editing features that VS Code shows while you type. It includes auto-complete suggestions, parameter hints, hover information and error squiggles. For JavaScript and TypeScript it comes from the built-in TypeScript language service, and other languages get it from their own extensions or language servers.

## 16: How do you jump to a definition and find where a function is used?

Press `F12` to go to the definition of the symbol under the cursor. Press `Cmd+F12` to open the definition in a peek window without leaving the file. Press `Shift+F12` to list all references to the symbol. `Cmd+Click` does the same as `F12` if you prefer the mouse.

## 17: How do you rename a variable or function across a project?

Place the cursor on the name and press `F2`. Type the new name and press Enter. VS Code uses the language service to update every reference, so the rename works across files and does not break code that happens to contain the same text. A plain find and replace does not know about scope, so it can change the wrong things.

## 18: What is the lightbulb and the quick fix menu?

The lightbulb appears on a line that has a problem or an action that can help, such as an unused import or a missing return type. Click it or press `Cmd+.` to see the list of quick fixes and refactorings. Many fixes come from extensions such as ESLint, so the list depends on which tools you have installed.

## 19: How do you format a document?

Press `Shift+Option+F` on macOS (`Shift+Alt+F` on Windows and Linux) to format the current file. If no formatter is set up for the file type, VS Code asks you to choose one. You can also run "Format Document" from the Command Palette. Formatting only changes layout, such as spacing and line breaks, and does not change the meaning of the code.

## 20: What is format on save and how do you turn it on?

Format on save runs the formatter each time you save a file. Turn it on with the setting `editor.formatOnSave`, which you can add to your user or workspace settings.

```jsonc
// .vscode/settings.json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
}
```

The `editor.defaultFormatter` key tells VS Code which formatter to use. Without it, format on save may pick a formatter you did not expect or do nothing.

## 21: What is auto save and how do you enable it?

Auto save writes your changes to disk after a short delay or when the editor loses focus. You turn it on with the `files.autoSave` setting, for example `"files.autoSave": "afterDelay"`. Auto save helps when you run a dev server and want the changes picked up right away, but some people prefer to save by hand so they can control when a file changes on disk.

## 22: What are the Problems and Output panels used for?

The Problems panel lists errors and warnings from the language service, linters and build tasks. Click an item to jump to the line. It is open with `Cmd+Shift+M`. The Output panel shows the logs that extensions and VS Code itself write, such as the TypeScript server, ESLint or Git. Use it when a feature stops working and you need to see the reason.

## 23: How do you split the editor to see two files at once?

Press `Cmd+\` (or `Ctrl+\`) to split the editor into two columns. You can also drag a tab to the side of the editor. Each column can show a different file, or the same file at a different scroll position, which is handy when you compare a component with its test.

## 24: How do you jump to a specific line?

Press `Ctrl+G` to open "Go to Line" and type the line number. You can also press `Cmd+P` (or `Ctrl+P`) and type a colon followed by the line number. Going to a line is useful when a stack trace or a linter message gives you a file and line.

## 25: What is Zen Mode?

Zen Mode hides the sidebar, panels, status bar and tabs so you can focus on the code. Press `Cmd+K` and then `Z` to toggle it. Press `Esc` twice to leave it. Zen Mode is a view setting only, and it does not change any file or setting.

## 26: How do you change a keyboard shortcut?

Open the Keyboard Shortcuts editor with `Cmd+K Cmd+S` (or `Ctrl+K Ctrl+S`). Search for the command, double-click its row, and press the new key combination. You can also edit the list as JSON with "Preferences: Open Keyboard Shortcuts (JSON)". A custom shortcut is stored in your user keybindings file, so the default one stays as it is.

## 27: What are the minimap and sticky scroll?

The minimap is the small picture of the file on the right side of the editor. It helps you move around long files, and you can turn it off with `editor.minimap.enabled`. Sticky scroll pins the parent lines, such as the function or class name, to the top of the editor while you scroll inside it. It is controlled by `editor.stickyScroll.enabled`.

## 28: What is Emmet?

Emmet is a shortcut system for writing HTML and CSS quickly. In an HTML file you type `ul>li*3` and press `Tab` to get a list with three items. In CSS, `m10` expands to `margin: 10px`. VS Code includes Emmet support, and you can set the abbreviation behaviour with the `emmet` settings group.

## 29: What is a snippet?

A snippet is a short template that expands into a longer block of code when you type its prefix and press `Tab`. For example, a `log` snippet can expand to `console.log()` with the cursor placed inside the brackets. VS Code has built-in snippets for many languages, and you can write your own, as covered in the moderate questions.

## 30: What is an extension?

An extension adds features to VS Code. Extensions can add languages, themes, debuggers, linters, formatters, commands and views. They are published to the Visual Studio Marketplace and installed from the Extensions view. Each extension runs in a separate process called the extension host, so a slow extension has less effect on the editor itself.

## 31: How do you install an extension?

Open the Extensions view with `Cmd+Shift+X` (or `Ctrl+Shift+X`), search for the name, and click Install. You can also run "Extensions: Install Extensions" from the Command Palette, or use the command line with `code --install-extension <publisher.name>`. Check the publisher and the number of installs before you install a new extension, since anyone can publish one.

## 32: How do you turn off an extension without uninstalling it?

Open the extension's context menu in the Extensions view and choose "Disable" or "Disable (Workspace)". "Disable" turns it off everywhere, and "Disable (Workspace)" turns it off only for the current project. Disabling is useful when you want to check whether an extension causes a slowdown or a bug, because you can switch it back on in one click.

## 33: What are extension recommendations?

A project can list the extensions that its developers should install in a `.vscode/extensions.json` file. When someone opens the project, VS Code shows a notification that offers to install them. This keeps the team on the same linter, formatter and language tools.

```jsonc
// .vscode/extensions.json
{
  "recommendations": ["dbaeumer.vscode-eslint", "esbenp.prettier-vscode"],
}
```

## 34: What is the Source Control view?

The Source Control view shows the Git state of the project. It lists changed files, lets you stage and unstage them, write a commit message and commit or push. Open it with `Ctrl+Shift+G` on Windows and Linux, or `Cmd+Shift+G` on macOS. It also has a diff view, so you can see each change before you commit it.

## 35: How do you stage, commit and push a change in VS Code?

Open the Source Control view, hover over a changed file and click the plus icon to stage it, or stage all changes with the plus icon next to the Changes group. Type a message in the box at the top and press `Cmd+Enter` to commit. Use the Sync or Push button in the status bar to send the commit to the remote. Each step is also available as a Git command in the Command Palette.

## 36: What is the Outline view and what are breadcrumbs?

The Outline view lists the symbols in the current file, such as functions, classes and variables, in a tree. Breadcrumbs appear above the editor and show the path to the current symbol, for example `src > components > Button.tsx > Button`. Click a breadcrumb to see a list of its siblings. Both are good ways to move around a large file.

## 37: What does the status bar show?

The status bar sits at the bottom of the window. It shows the Git branch, the error and warning count, the line and column of the cursor, the indentation setting, the file encoding, the line ending, and the language mode. Some extensions add their own items there, such as a test runner or a Node.js version. Click an item to change the setting it shows.

## 38: How do you change the language mode of a file?

Click the language name on the right side of the status bar, or run "Change Language Mode" from the Command Palette. VS Code uses the mode to pick the syntax highlighting, comment style, formatter and snippets. If a file is detected as the wrong type, for example a `.env` file shown as plain text, changing the mode fixes the highlighting for that session.

## 39: How do you change the color theme and the icon theme?

Run "Preferences: Color Theme" from the Command Palette and pick a theme. The arrow keys preview each one as you move through the list. Run "Preferences: File Icon Theme" to change the icons in the Explorer. Both settings are stored in your user settings, so the choice follows you to every project.

## 40: How do you toggle word wrap?

Press `Option+Z` on macOS (`Alt+Z` on Windows and Linux) to wrap long lines to the width of the editor. The change is a view setting for that editor. To make it the default for all files, set `editor.wordWrap` to `"on"` in your user settings. Word wrap is useful for Markdown and long strings, but it can make long code harder to read.

## 41: How do you use the regular expression and match case options in Find?

In the Find widget, click the `.*` button to turn on regular expressions, the `Aa` button to match case, and the `ab` button to match whole words. You can also use the same shortcuts shown in the tooltips. Regex search supports capture groups, and the replace box accepts `$1`-style references, so you can rewrite code in bulk.

## 42: How do you open a recently used project?

Press `Ctrl+R` on macOS to open the recent list, or run "File > Open Recent". The list shows folders, workspaces and single files you used lately. You can clear entries from the list, which is handy when a project was moved or renamed. It is also a quick way to get back to a project from the Welcome screen.

## 43: What is the difference between a preview tab and a pinned tab?

When you click a file in the Explorer, VS Code opens it as a preview tab. Its name is in italics, and the next file you open replaces it. If you edit the file, or double-click its tab, the tab stays open and is called pinned. Preview tabs stop the editor from filling up with files you only looked at.

## 44: How do you create, rename and delete files in the Explorer?

Right-click a folder in the Explorer and choose "New File" or "New Folder". Select a file and press `F2` to rename it, or press `Delete` to send it to the trash. You can also drag files between folders. The Explorer's keyboard shortcuts work the same way on all platforms, so you do not need the mouse for most file work.

## 45: What is the Debug view for?

The Debug view, opened with `Cmd+Shift+D`, is where you start and stop debug sessions. It lists the variables, call stack, breakpoints and watch expressions for the running program. For Node.js you need a launch configuration, which is covered in the moderate questions. You can set a breakpoint by clicking in the gutter to the left of a line number.

## 46: How do you set the indentation for a file?

Click the indentation label in the status bar, such as "Spaces: 2", and choose a new size or switch between tabs and spaces. The same settings are `editor.tabSize` and `editor.insertSpaces`. Set them in the workspace settings if the whole team should use the same indentation. VS Code also has a "Convert Indentation to Spaces" command for files that mix tabs and spaces.

## 47: What is the difference between Quick Open and the Command Palette?

Quick Open (`Cmd+P`) finds files, and it also has prefixes for line numbers, symbols and commands. The Command Palette (`Cmd+Shift+P`) lists commands only. Both use the same search box, so you can start in one and switch with a prefix. Use Quick Open to go to files and the Command Palette to run actions.

## 48: What is the Welcome page and how do you open it again?

The Welcome page shows recent projects, starter tutorials and quick links to set up a new editor. It opens on first launch, but you can open it again with the "Help > Welcome" menu item or by running "Welcome: Open Walkthrough" from the Command Palette. Walkthroughs there explain common tasks, such as setting up a language or using Git.

## 49: How do you reload VS Code without quitting the app?

Run "Developer: Reload Window" from the Command Palette. It restarts the window, the extension host and the language servers, and it keeps your open files. Reloading is the first step when an extension stops responding, a setting does not seem to apply, or the TypeScript server gets stuck. It is faster than quitting and reopening the app.

## 50: What is the Remote indicator in the bottom left corner?

The Remote indicator is the green or blue button at the bottom left of the window. It shows when the window is connected to a remote place, such as an SSH host, a WSL distribution, a container or a tunnel. Click it to open the list of remote options. When the indicator shows nothing special, VS Code is running on your local machine.

# Moderate Questions (51-100)

## 51: What is a .code-workspace file and when should you use one?

A `.code-workspace` file is a JSON file that describes a workspace. It lists the folders that belong to it and can hold settings, extension recommendations and launch settings for the whole group. You open it with "File > Open Workspace from File". Use one when a project spans several folders, such as a front end, a back end and a shared package, and you want them open together with shared settings.

```jsonc
// shop.code-workspace
{
  "folders": [
    { "path": "web" },
    { "path": "api" },
    { "path": "shared", "name": "Shared code" },
  ],
  "settings": {
    "editor.formatOnSave": true,
  },
}
```

## 52: What is a multi-root workspace and how do you add a folder to one?

A multi-root workspace is a window that holds more than one root folder. Each folder shows as its own top-level item in the Explorer, and search, Git and debugging work across all of them. To add a folder to the current window, run "File > Add Folder to Workspace". To keep the set, save it with "File > Save Workspace As".

## 53: How do settings work in a multi-root workspace?

Settings have more than one layer. A setting in the `.code-workspace` file applies to every folder in it. A setting in a folder's own `.vscode/settings.json` applies only to that folder, and it wins over the workspace-level value for files in that folder. This lets the API folder use a different test runner or formatter from the web folder without making two separate windows.

## 54: What is launch.json and where does it live?

`launch.json` describes how VS Code starts and attaches a debugger. It sits in `.vscode/launch.json` in the project, or in the `launch` section of a `.code-workspace` file. Each entry in its `configurations` array is one debug option you can pick from the Run and Debug dropdown. Commit it to Git so the whole team can debug the project in the same way.

## 55: How do you debug a Node.js script with launch.json?

Add a configuration with `"type": "pwa-node"`, `"request": "launch"` and the path to the entry file in `program`. Then press `F5` to start debugging. The debugger runs the script under its own process and stops at any breakpoint you set.

```jsonc
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "pwa-node",
      "request": "launch",
      "name": "Debug server",
      "program": "${workspaceFolder}/src/server.js",
      "skipFiles": ["<node_internals>/**"],
    },
  ],
}
```

## 56: What is the difference between the node and pwa-node debug types?

`pwa-node` is the type used by the built-in JavaScript Debugger (js-debug), which VS Code uses by default. The older `node` type is the legacy type from the previous Node.js debugger. Most new configurations use `pwa-node`, and VS Code's "Add Configuration" menu creates it for you.

## 57: How do you attach the debugger to a process that is already running?

Start the Node.js process with the `--inspect` flag, for example `node --inspect src/server.js`. Then add an `attach` configuration that points to the port. The default port is 9229.

```jsonc
{
  "type": "pwa-node",
  "request": "attach",
  "name": "Attach to 9229",
  "port": 9229,
  "restart": true,
  "skipFiles": ["<node_internals>/**"],
}
```

The `restart` option makes VS Code reconnect when the process restarts, which is handy with `node --watch` or a dev server. Use `--inspect-brk` instead if you want the process to pause on the first line and wait for you.

## 58: How do you debug TypeScript code with source maps?

The debugger needs source maps to map the compiled JavaScript back to the `.ts` files. Turn on `"sourceMap": true` in your `tsconfig.json`, so the compiler writes the `.map` files. If you run the compiled output, set `outFiles` in the launch configuration so VS Code can find the maps. Breakpoints that show as hollow or grey usually mean the map is missing or the `outFiles` glob does not match the built files.

```jsonc
{
  "type": "pwa-node",
  "request": "launch",
  "name": "Debug built server",
  "program": "${workspaceFolder}/dist/server.js",
  "outFiles": ["${workspaceFolder}/dist/**/*.js"],
}
```

If you run the TypeScript source directly with a loader such as `tsx`, the debugger can often use the `.ts` file without a build step, depending on the loader setup.

## 59: How do you debug Jest tests in VS Code?

Point the launch configuration at the Jest binary and run it in the integrated terminal, with `--runInBand` so the tests run in one process and the breakpoints work reliably.

```jsonc
{
  "type": "pwa-node",
  "request": "launch",
  "name": "Debug Jest tests",
  "program": "${workspaceFolder}/node_modules/jest/bin/jest.js",
  "args": ["--runInBand", "--testPathPattern", "${fileBasenameNoExtension}"],
  "console": "integratedTerminal",
  "internalConsoleOptions": "neverOpen",
}
```

The Jest extension from the marketplace also adds a "Debug" link above each test, which is often faster than writing a launch entry.

## 60: What kinds of breakpoints does VS Code support?

Click the gutter to the left of a line to set a normal breakpoint. Right-click the gutter to add a conditional breakpoint, which pauses only when an expression is true, or a hit count breakpoint, which pauses after a number of hits. A logpoint prints a message to the console and does not pause. Function breakpoints pause when a named function is called, and you add them from the Breakpoints view.

## 61: What is the Debug Console and how do you use it while the program is paused?

The Debug Console shows the output of the program and lets you run expressions. When the program is paused, you can type a variable name or an expression and see its value, or call a function from the current scope. This is faster than adding a `console.log` and restarting. Watch expressions in the Variables and Watch views do a similar job and keep updating at each step.

## 62: What are compound launch configurations?

A compound runs two or more launch configurations at the same time. It is useful for a full-stack app, where you want the API and the front end to start under the debugger together. You add it to the `compounds` array in `launch.json`.

```jsonc
{
  "compounds": [
    {
      "name": "Full stack",
      "configurations": ["Debug server", "Debug web in Chrome"],
    },
  ],
}
```

The names must match the `name` fields of the configurations in the `configurations` array.

## 63: How do you debug a front-end app running in Chrome?

Use a `pwa-chrome` configuration with the dev server URL. VS Code launches Chrome with the debugger attached, so breakpoints in your source files pause the page. The `webRoot` setting tells the debugger where the source files are.

```jsonc
{
  "type": "pwa-chrome",
  "request": "launch",
  "name": "Debug web in Chrome",
  "url": "http://localhost:5173",
  "webRoot": "${workspaceFolder}/src",
}
```

Most front-end projects that use Vite or Next.js also work with the `pwa-chrome` type. Make sure the dev server is already running, or add a `preLaunchTask` that starts it.

## 64: What is tasks.json and where does it live?

`tasks.json` defines commands that VS Code can run, such as a build, a test run or a dev server. It lives in `.vscode/tasks.json`. You run a task with "Tasks: Run Task" from the Command Palette. Tasks are useful when the same command is used from several places, for example from a debug configuration or from the Run Build shortcut.

## 65: How do you run an npm script as a task?

Use a task with `"type": "npm"` and the name of the script in `"script"`. VS Code then runs the script through npm with the right working directory. You can also click the "Run Script" link above a script in `package.json`, which runs it without writing a task at all.

```jsonc
// .vscode/tasks.json
{
  "version": "2.0.0",
  "tasks": [
    {
      "label": "build",
      "type": "npm",
      "script": "build",
      "group": { "kind": "build", "isDefault": true },
      "problemMatcher": "$tsc",
    },
  ],
}
```

## 66: What is a problem matcher?

A problem matcher reads the output of a task and turns error lines into entries in the Problems panel. Clicking an entry opens the file at the right line. VS Code includes built-in matchers such as `$tsc` for the TypeScript compiler and `$eslint-stylish` for ESLint. You can also write a custom matcher with a regular expression for a tool that has no built-in one.

## 67: How do you make a task the default build task?

Set `"group": { "kind": "build", "isDefault": true }` on the task. Then the shortcut `Cmd+Shift+B` (or `Ctrl+Shift+B`) runs it without asking. If you have more than one task in the build group, only the one marked as default runs with the shortcut. The Run Build Task command does the same thing from the Command Palette.

## 68: How do dependsOn and preLaunchTask work together?

`dependsOn` lists tasks that must run before the task itself. You can set `dependsOrder` to `"parallel"` so the listed tasks start at the same time, which suits a dev stack where the API and the web server run together. `preLaunchTask` in a launch configuration runs a task before the debugger starts. It can point to a task that uses `dependsOn`, so one debug button can start the whole stack.

```jsonc
// tasks.json
{
  "label": "dev stack",
  "dependsOn": ["start api", "start web"],
  "dependsOrder": "parallel",
}
```

If a task runs a long server, set `"isBackground": true` and add a problem matcher with `beginsPattern` and `endsPattern`. Without them, VS Code waits for the task to finish before it continues, and a dev server never finishes.

## 69: What are task input variables?

Input variables let a task or launch configuration ask the user for a value when it runs. You define them in an `inputs` array, and reference them with `${input:id}`. Three types exist: `promptString` asks for free text, `pickString` shows a list, and `command` runs a command and uses its result. They are useful for things like choosing an environment name without hard-coding it.

```jsonc
{
  "inputs": [
    {
      "id": "env",
      "type": "pickString",
      "description": "Which environment?",
      "options": ["dev", "staging"],
      "default": "dev",
    },
  ],
  "tasks": [
    {
      "label": "deploy",
      "type": "shell",
      "command": "npm run deploy -- --env ${input:env}",
    },
  ],
}
```

## 70: What is task.allowAutomaticTasks and why does it matter?

Some tasks are set to run automatically when a folder opens, using `"runOptions": { "runOn": "folderOpen" }`. Those tasks can run code as soon as you open a project, so they are a security risk when the project comes from someone you do not trust. The `task.allowAutomaticTasks` setting controls whether they run. Leave it off unless you know where the project came from, and rely on Workspace Trust to block them in untrusted folders.

## 71: How do you load environment variables from a .env file when debugging?

Set `envFile` in the launch configuration to the path of the file. The debugger loads the variables before the program starts. This works for Node.js launch and attach configurations and keeps secrets out of `launch.json`, since the `.env` file can stay in `.gitignore`.

```jsonc
{
  "type": "pwa-node",
  "request": "launch",
  "name": "Debug with env",
  "program": "${workspaceFolder}/src/server.js",
  "envFile": "${workspaceFolder}/.env",
}
```

Remember that the `.env` file is read only by the debugger. Terminal sessions do not see it unless your shell or a tool loads it.

## 72: How do you stage a single line or a hunk in Git?

Open the file's diff view from the Source Control panel. Select the lines you want, right-click, and choose "Stage Selected Ranges". You can also click the gutter next to a changed block and choose "Stage Block" to stage one hunk. The same menu has "Revert Selected Ranges" to throw away a part of the change. This is useful when one file has two unrelated edits that you want in separate commits.

## 73: How do you resolve a merge conflict in VS Code?

When a merge leaves conflict markers in a file, VS Code shows a "Resolve in Merge Editor" link and, in the file itself, buttons above each conflict. The buttons are "Accept Current Change", "Accept Incoming Change", "Accept Both Changes" and "Compare Changes". The merge editor shows the current, incoming and result panes, so you can pick changes from each side and see the final file before you save it and stage it.

## 74: How do you create and switch Git branches from VS Code?

Click the branch name in the status bar at the bottom left. A list opens where you can switch to another branch, create a new one from the current commit, or check out a remote branch. Creating a branch from the list does not change your files, so you can start working on the new branch straight away. The same actions are in the Command Palette under "Git: Create Branch" and "Git: Checkout to".

## 75: What do the git.autofetch and git.confirmSync settings do?

`git.autofetch` tells VS Code to run `git fetch` in the background on a timer, so the status bar knows when the remote has new commits. It is off by default. Set it to `true` to fetch from the current remote, or to `"all"` to fetch from every remote. `git.confirmSync` asks you to confirm before a sync (pull and push) runs. Keep it on if you often push by mistake from the status bar button.

## 76: What is the Timeline view and how do you see who changed a line?

The Timeline view sits under the Explorer and lists the Git commits and local saves for the open file. Click a commit to open the diff from that point. To see who changed a single line, use a blame extension such as GitLens, which shows the author and date next to each line. Blame lets you find the commit that introduced a bug, and then you can open that commit's diff.

## 77: What is Git smart commit?

Smart commit is a feature that lets VS Code commit all changes when you press the commit button and nothing is staged. The setting is `git.enableSmartCommit`. When it is on, the commit button commits all changes when nothing is staged, instead of asking you what to do. Many developers turn it off so they stage deliberately and avoid committing a debug line by accident.

## 78: How do you set the default terminal profile?

Profiles define which shell a new terminal starts with. The defaults are set per operating system, so on macOS you use `terminal.integrated.defaultProfile.osx`. You can also add a custom profile under `terminal.integrated.profiles.osx`, for example one that starts `zsh` with a login flag.

```jsonc
{
  "terminal.integrated.defaultProfile.osx": "zsh",
  "terminal.integrated.profiles.osx": {
    "zsh": { "path": "/bin/zsh", "args": ["-l"] },
  },
}
```

Use the names from the profiles list, not a random string. The `osx` suffix changes to `windows` or `linux` on the other systems.

## 79: What is a Dev Container?

A Dev Container is a Docker container set up as the development environment for a project. VS Code runs its server inside the container, so the editor, the terminal, extensions and the debugger all use the tools in that environment. It gives every developer the same Node.js version, system packages and tools, and it removes the "works on my machine" problem. The Dev Containers extension is needed to use it.

## 80: What goes in a devcontainer.json file?

The file is stored in `.devcontainer/devcontainer.json`, and it describes the container. It sets the base `image` or a `build` section, the `features` to install, the `forwardPorts` to expose, the `postCreateCommand` to run after the container is created, and the `customizations.vscode.extensions` to install inside the container.

```jsonc
// .devcontainer/devcontainer.json
{
  "name": "Node app",
  "image": "mcr.microsoft.com/devcontainers/javascript-node:1-22-bookworm",
  "features": {
    "ghcr.io/devcontainers/features/github-cli:1": {},
  },
  "forwardPorts": [3000],
  "postCreateCommand": "npm ci",
  "customizations": {
    "vscode": {
      "extensions": ["dbaeumer.vscode-eslint", "esbenp.prettier-vscode"],
    },
  },
}
```

## 81: How do you open a project in a Dev Container?

Open the project folder, then run "Dev Containers: Reopen in Container" from the Command Palette. VS Code builds the image, starts the container and reconnects the window. If you change `devcontainer.json`, run "Dev Containers: Rebuild Container" so the change takes effect. Docker (or a compatible engine) must be running on your machine first.

## 82: What are dev container features?

Features are small add-on packages that install a tool into the container, such as the Git CLI, the Docker CLI or a specific language version. You list them in the `features` object of `devcontainer.json`, and each entry is a package reference with a version. This is simpler than writing the same install steps in a Dockerfile, and features can be shared between projects.

## 83: How does Remote-SSH work?

Remote-SSH lets VS Code connect to a machine over SSH. The editor UI stays on your computer, but the files, the terminal, the extensions and the language servers run on the remote host. VS Code installs a small VS Code Server on the host the first time you connect. Hosts usually come from your `~/.ssh/config` file, and you connect with "Remote-SSH: Connect to Host" from the Command Palette.

## 84: How do you use VS Code with WSL?

On Windows, install the WSL extension and open a folder inside a WSL distribution with "WSL: Open Folder in WSL" or by running `code .` from the WSL terminal. The project files stay in the Linux file system, so the file watchers, Git and Node.js tools run at full speed. Keep your project in `~/` inside WSL and not in `/mnt/c`, because cross-file-system work is much slower.

## 85: What is a profile and what does it store?

A profile is a named set of settings that you can switch between in one click. A profile can hold settings, keybindings, snippets, extensions, tasks and UI layout. You might have one profile for front-end work with a dark theme and Prettier, and another for data work with a different set of extensions. Create one with "Profiles: Create Profile" from the Command Palette, or from the profile icon in the Activity Bar.

## 86: How do you switch to a profile?

Click the profile icon in the Activity Bar, or run "Profiles: Switch Profile" from the Command Palette. VS Code reloads the window with the new profile's settings and extensions. Workspace settings in the project's `.vscode` folder still apply on top of the profile, so project rules stay the same no matter which profile you use.

## 87: Where are user snippets stored and how do you create one?

Run "Snippets: Configure Snippets" from the Command Palette. Choose "New Global Snippets file" to make snippets for every language, or pick a language to make a file for it only. VS Code creates a JSON file in your user folder, and it is also possible to put a `.code-snippets` file inside a project's `.vscode` folder, so the team can share it.

## 88: What do the scope, prefix, body and description fields of a snippet do?

Each snippet has a name at the top, with these fields inside it. `prefix` is the text you type to find the snippet in the suggestion list. `body` is the code it inserts, and it can be a string or an array of lines. `description` is the text that shows in the list. `scope` is an optional comma-separated list of language IDs, for example `"javascript,typescript"`, that limits where the snippet appears.

```jsonc
// Snippets file for JavaScript and TypeScript
{
  "Log a value": {
    "scope": "javascript,typescript",
    "prefix": "clg",
    "body": ["console.log('$1:', $1);", "$0"],
    "description": "Log a labelled value",
  },
}
```

## 89: What placeholders and variables can you use in a snippet?

`$1`, `$2` and so on are tab stops. You press `Tab` to move from one to the next. `${1:default}` gives the tab stop a default value, and `${1|one,two|}` shows a choice list. `$0` is the final cursor position. Built-in variables such as `$TM_FILENAME`, `$CLIPBOARD`, `$CURRENT_YEAR` and `$WORKSPACE_NAME` fill in values from the editor, so a snippet can insert the file name or today's date.

## 90: What is Settings Sync?

Settings Sync keeps your VS Code setup the same on several computers. It can sync settings, keybindings, snippets, UI state, extensions and profiles. You turn it on with "Settings Sync: Turn On" and sign in with a GitHub or Microsoft account. It is a user-level feature, so it does not change the `.vscode` folder inside a project. Settings Sync is a good fit for people who use more than one laptop.

## 91: What is kept out of Settings Sync, and how do you exclude items?

You can stop specific settings from syncing with `settingsSync.ignoredSettings`, and stop extensions with `settingsSync.ignoredExtensions`. Sensitive values, such as a proxy URL or a path that is only valid on one computer, are good candidates for this list. The setting `settingsSync.keybindingsPerPlatform` keeps separate keybindings for each operating system, which helps when the Mac and Windows shortcuts differ.

```jsonc
{
  "settingsSync.ignoredSettings": [
    "terminal.integrated.defaultProfile.windows",
  ],
  "settingsSync.ignoredExtensions": ["ms-vscode-remote.remote-ssh"],
}
```

## 92: What does a language block in settings do?

A key such as `"[javascript]"` or `"[markdown]"` sets values only for that language. It holds the same kind of settings as the top level, and it wins over the general value for files of that type. This is the usual way to use a different formatter or tab size for one language without changing the rest of the project.

```jsonc
{
  "editor.tabSize": 2,
  "[markdown]": {
    "editor.wordWrap": "on",
    "editor.defaultFormatter": "esbenp.prettier-vscode",
  },
  "[python]": {
    "editor.tabSize": 4,
  },
}
```

## 93: How do you set up ESLint and Prettier to work together on save?

Install both extensions, set Prettier as the default formatter for the languages you use, and let ESLint fix its own rules on save. Use `editor.codeActionsOnSave` for the ESLint fix, and set `editor.formatOnSave` for the formatter. Keeping the roles separate is easier to read. A linter rule that clashes with Prettier, such as a quote style or a semicolon rule, should be turned off in the ESLint config.

```jsonc
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": "explicit",
  },
}
```

## 94: What is jsconfig.json and when do you need it?

`jsconfig.json` sets up a plain JavaScript project for editor features. It is a TypeScript config with some defaults for JavaScript, and it tells the language service which files belong to the project. Add it when you need path aliases such as `@/components`, type checking with `checkJs`, or a target version for the IntelliSense. You do not need it for a simple folder of scripts, but it is needed for good autocomplete in a larger JavaScript app.

```jsonc
// jsconfig.json
{
  "compilerOptions": {
    "checkJs": true,
    "paths": {
      "@/*": ["src/*"],
    },
  },
  "include": ["src/**/*"],
}
```

## 95: How do you make VS Code use the TypeScript version of your project?

The editor ships with its own TypeScript, but your project may use a newer or older version. Open a `.ts` file, click the TypeScript version in the status bar, and choose "Use Workspace Version". The setting `typescript.tsdk` points to the `node_modules/typescript/lib` folder, so the language service matches the compiler your build uses. Mismatched versions can cause errors that appear only in the editor.

## 96: What is the Testing view?

The Testing view, opened from the flask icon in the Activity Bar, lists the tests found in the project. It shows a tree of files and test names, and you can run or debug a single test, or run them all. Test results appear next to the code. Test frameworks such as Jest, Vitest and Mocha have extensions that register with this view, so you get one place to run tests in any project.

## 97: What is Workspace Trust and Restricted Mode?

Workspace Trust protects you when you open a project you do not know. When a folder is untrusted, VS Code runs in Restricted Mode. In that mode tasks and debugging are blocked, some extensions do not activate, and workspace settings that can run code are ignored. You choose to trust a folder with the prompt that appears when you open it, or change it later with "Workspace: Manage Workspace Trust".

## 98: How do you recommend extensions to a team and mark some as unwanted?

Put the extension IDs in `recommendations` in `.vscode/extensions.json`, so the team is asked to install them. Put IDs you do not want in `unwantedRecommendations`, so VS Code stops suggesting them for that project. Recommendations do not install anything by themselves. Each person still clicks Install, and that keeps the choice with the developer.

```jsonc
// .vscode/extensions.json
{
  "recommendations": ["dbaeumer.vscode-eslint"],
  "unwantedRecommendations": ["hookyqr.beautify"],
}
```

## 99: How do you run an npm script from package.json?

Open `package.json`. VS Code shows a "Run Script" link above each entry in the `scripts` object, so you can click it to run the script in a terminal. The npm Scripts view in the Explorer lists all scripts in a tree and can run or debug them. This is quicker than typing `npm run` in the terminal, and it uses the same package manager as your lock file.

## 100: What is the order of precedence for settings?

From lowest to highest priority, VS Code uses the default values, then user settings, then remote settings when you are connected to a remote, then workspace settings, then folder settings in a multi-root workspace. Language-specific settings such as `"[python]"` apply on top of those, so they win for files of that language. A profile sits in the user layer. When two layers set the same key, the higher one wins, and the Settings editor shows which layer each value comes from.

# Advanced Questions (101-150)

## 101: How is VS Code split into processes, and why does that matter for performance?

VS Code runs as several processes. The main process manages windows and the app lifecycle. Each window has a renderer process that draws the UI and the editor. The extension host runs extension code in a separate Node.js process, so a slow extension does not freeze typing. A shared process handles background work such as extension installs. When you debug a slow editor, you check which of these processes uses the CPU or memory, because the fix is different for each one.

## 102: What are activation events, and why should an extension activate lazily?

An activation event is the moment VS Code loads an extension's code. Examples are `onCommand:myExt.run`, `onLanguage:python` or `workspaceContains:**/tsconfig.json`. An extension that activates at startup costs time on every launch, even when the user never uses it. Recent versions of VS Code create most activation events from the `contributes` section automatically, so you often do not need to list them. Use `"*"` only when there is no better trigger, since it loads the extension for every window.

## 103: What does a typical extension package.json contain?

The manifest tells VS Code what the extension is and what it adds. The main fields are `name`, `publisher`, `version`, `main` (the entry file, for example `./dist/extension.js`), `engines.vscode` (the minimum VS Code version), `activationEvents`, `contributes` (commands, keybindings, views, configuration and languages) and `capabilities` (how it behaves in Restricted Mode or a virtual workspace).

```jsonc
{
  "name": "todo-tools",
  "publisher": "my-team",
  "version": "0.1.0",
  "engines": { "vscode": "^1.90.0" },
  "main": "./dist/extension.js",
  "contributes": {
    "commands": [
      { "command": "todoTools.list", "title": "Todo Tools: List Todos" },
    ],
  },
}
```

## 104: What do the activate and deactivate functions do?

VS Code calls `activate(context)` when an activation event fires. In it you register commands, providers and listeners. Anything that needs cleanup goes into `context.subscriptions`, because VS Code disposes those items when the extension is deactivated or the window closes. `deactivate()` is optional and should only stop work that cannot be handled by the disposables, such as closing a child process.

```javascript
const vscode = require("vscode");

function activate(context) {
  const disposable = vscode.commands.registerCommand("todoTools.list", () => {
    vscode.window.showInformationMessage("Listing todos");
  });
  context.subscriptions.push(disposable);
}

function deactivate() {}

module.exports = { activate, deactivate };
```

## 105: How do you read and write settings from an extension?

Call `vscode.workspace.getConfiguration(section)` to read values, and pass the scope when you read: `getConfiguration("todoTools").get("maxItems", 50)` returns the value or the default. To write a value, call `update(key, value, target)` with a `ConfigurationTarget`, such as `Global`, `Workspace` or `WorkspaceFolder`. Listen for changes with `workspace.onDidChangeConfiguration` so the extension picks up a user edit without a reload. Declare each setting in `contributes.configuration` so it shows in the Settings editor with a type and a description.

## 106: How do you show messages, prompts and progress from an extension?

Use `window.showInformationMessage`, `showWarningMessage` or `showErrorMessage` for short notices, and `window.showInputBox` or `window.showQuickPick` to ask the user for input. For slow work, wrap the task in `window.withProgress` with a `ProgressLocation`. The progress UI then shows while your promise runs and can be cancelled with a `CancellationToken`. Keep messages short, since users see the same notice each time the action runs.

## 107: How do you change the text in the editor from code?

You use `TextEditorEdit` for the active editor, or a `WorkspaceEdit` for changes that can span files. A `WorkspaceEdit` is applied in one step, so it can be undone as a single action. Use `window.activeTextEditor` to get the current editor and its `document`, and read the text with `document.getText(range)`.

```javascript
const vscode = require("vscode");

async function insertDate() {
  const editor = vscode.window.activeTextEditor;
  if (!editor) return;
  const date = new Date().toISOString().slice(0, 10);
  await editor.edit((builder) => {
    builder.insert(editor.selection.active, date);
  });
}
```

## 108: How do you register a completion provider for a language?

Call `languages.registerCompletionItemProvider` with a document selector, an object with `provideCompletionItems`, and optional trigger characters. The selector says which files the provider applies to, for example `{ language: "javascript" }`. The trigger characters, such as `.`, tell VS Code to ask the provider when the user types them. Return a list of `CompletionItem` objects, each with a label, kind and optional insert text.

```javascript
const vscode = require("vscode");

const provider = vscode.languages.registerCompletionItemProvider(
  { language: "html" },
  {
    provideCompletionItems() {
      const item = new vscode.CompletionItem(
        "data-testid",
        vscode.CompletionItemKind.Property,
      );
      item.insertText = new vscode.SnippetString('data-testid="$1"');
      return [item];
    },
  },
  "-",
);
```

Push the returned provider into `context.subscriptions` so it is removed when the extension stops.

## 109: How do you report errors from an extension into the Problems panel?

Create a collection with `languages.createDiagnosticCollection(name)`. Then call `set(uri, diagnostics)` with an array of `vscode.Diagnostic` objects. Each diagnostic has a range, a message and a severity. This is the same channel that ESLint and the TypeScript server use, so the errors appear in the Problems panel and as squiggles in the editor. Clear the collection with `clear()` when the source file is fixed or deleted.

## 110: How do you add a document formatter for a language?

Register a `DocumentFormattingEditProvider` with `languages.registerDocumentFormattingEditProvider`. Its `provideDocumentFormattingEdits` method returns a list of `TextEdit` objects, and VS Code applies them. Set `editor.defaultFormatter` to your extension ID in the user or workspace settings so that format on save uses it. Return an empty list when the file has nothing to change, so the formatter does not mark the file as dirty.

## 111: How do you build a custom sidebar view?

Declare a view in `contributes.views` and a view container in `contributes.viewsContainers`. In code, create a class that implements `vscode.TreeDataProvider`, with `getTreeItem` and `getChildren` methods, and register it with `window.createTreeView` or `window.registerTreeDataProvider`. Fire the `onDidChangeTreeData` event when the data changes, so the tree refreshes. Keep `getChildren` fast, because VS Code calls it each time a node expands.

## 112: What is a webview, and what are its security rules?

A webview is an isolated HTML page inside VS Code, created with `window.createWebviewPanel`. It runs its own scripts and styles, and it talks to the extension through `postMessage` and `onDidReceiveMessage`. Because the page can run script, you set a Content Security Policy in its HTML and use `webview.cspSource` in it. You also limit which folders it can load from with `localResourceRoots`, and you turn scripts on only when you need them through `enableScripts`. Convert local file URIs with `webview.asWebviewUri` before using them in `src` attributes.

## 113: What is the Language Server Protocol, and when do you use it?

The Language Server Protocol (LSP) is a standard way for an editor to talk to a language analysis server over JSON-RPC. The server does the parsing, completion and diagnostics, and the client (VS Code) shows the results. The benefit is that one server works in many editors, and the heavy work runs outside the extension host. Use an LSP server when the language analysis is large, such as a compiler frontend, and use the `vscode-languageclient` package on the extension side to start it.

```javascript
const { LanguageClient, TransportKind } = require("vscode-languageclient/node");

const client = new LanguageClient(
  "myLang",
  "My Language Server",
  { run: { module: serverPath, transport: TransportKind.ipc } },
  { documentSelector: [{ scheme: "file", language: "mylang" }] },
);

client.start();
```

A plain extension is enough for small features, such as snippets or a command. An LSP adds value only when the analysis is heavy or must be shared across editors.

## 114: How do you package and publish an extension?

Use `@vscode/vsce` for the Visual Studio Marketplace. Run `npx @vscode/vsce package` to create a `.vsix` file for local testing or private sharing, and `npx @vscode/vsce publish` to upload it with a Personal Access Token from Azure DevOps. The publisher name in `package.json` must match your Marketplace publisher. To publish to Open VSX, which is used by VS Code forks and some other editors, use `ovsx publish`. Before publishing, check `.vscodeignore` so that source files, tests and `node_modules` stay out of the package.

## 115: Why do extensions use a bundler such as esbuild?

Bundling merges an extension's code and its dependencies into one or a few files. This shortens startup time, because VS Code loads fewer files, and it keeps `node_modules` out of the package. The `vscode` module is provided by the host at runtime, so mark it as external in the bundler config. Without that, the bundle tries to include a module that does not exist on disk.

```javascript
// esbuild.config.mjs
import * as esbuild from "esbuild";

await esbuild.build({
  entryPoints: ["src/extension.ts"],
  bundle: true,
  outfile: "dist/extension.js",
  external: ["vscode"],
  format: "cjs",
  platform: "node",
  sourcemap: true,
});
```

## 116: How do you test an extension?

Start the extension with F5 from its own project, which opens an Extension Development Host window with the extension loaded. Use that window to try the commands by hand. For automated tests, use `@vscode/test-electron` to download VS Code and run a test suite inside it, so the tests can use the real `vscode` API. Unit tests for pure logic can run in plain Node.js with the `vscode` module mocked.

## 117: How do you debug an extension's own code?

Use the default "Run Extension" launch configuration, which VS Code adds when you create an extension with the Yeoman generator. Set breakpoints in your TypeScript or JavaScript source, then press F5. The debugger attaches to the Extension Development Host, and the breakpoints pause when the extension code runs. Make sure the `sourceMap` is on in the build, so the breakpoints map to your `.ts` files.

## 118: What does the capabilities field do in package.json?

`capabilities` tells VS Code how the extension behaves when the workspace is not fully trusted or when it runs in a virtual workspace. Under `untrustedWorkspaces`, you set `supported` to `true`, `false` or `"limited"`. A value of `"limited"` means the extension runs in Restricted Mode but does not use any settings or tasks that could run code. If you leave it out, VS Code assumes the extension does not support untrusted folders and does not run it there.

## 119: What is extensionKind, and what does it control?

`extensionKind` decides where an extension runs when you use a remote window, such as SSH or a dev container. `"ui"` means the extension runs on your local machine, which suits themes or a keymap. `"workspace"` means it runs on the remote host next to the files, which suits language servers and linters. Choosing wrongly can make an extension unable to see the files it needs, or make it slow because each file crosses the network.

## 120: How do you find out why VS Code starts slowly?

Run "Developer: Startup Performance" from the Command Palette. It shows the time spent in each phase of startup and the extensions that activated. If one extension takes most of the time, check whether its activation event is too broad, for example `"*"`. Then disable it and start again to confirm the change. Compare the result with a start using `code --disable-extensions`, which removes every extension and tells you the cost of the editor core.

## 121: How do you find an extension that uses too much CPU or memory?

Run "Developer: Show Running Extensions" from the Command Palette. It lists each extension with its activation time and its recent impact. If the CPU use stays high, open Help > Process Explorer, which shows the CPU and memory of every VS Code process. Find the extension host in the list to see whether the cost comes from extensions or from the window itself. If you need to see the slow function, profile the extension host with the performance tab in Developer Tools.

## 122: What is Extension Bisect and when do you use it?

Extension Bisect is a built-in tool that helps you find the extension that causes a bug. It turns off half of the installed extensions, asks you whether the bug still happens, and repeats until it finds the culprit. It is faster than disabling extensions one by one, and it works well when you have many extensions. You can run it from the Command Palette, and it ends by telling you which extension to disable.

## 123: What do files.watcherExclude and search.exclude do, and how do they affect speed?

`files.watcherExclude` tells the file watcher to skip folders such as `**/node_modules/**` or `**/.git/objects/**`. Watching a folder with tens of thousands of files uses a lot of CPU and can exhaust the watcher limit on Linux. `search.exclude` hides folders from search results, but it does not stop the watcher. `files.exclude` hides them from the Explorer. Set all three for large monorepos, because each one reduces work in a different part of the editor.

```jsonc
{
  "files.watcherExclude": {
    "**/node_modules/**": true,
    "**/dist/**": true,
  },
  "search.exclude": {
    "**/node_modules": true,
    "**/dist": true,
  },
}
```

## 124: What can you do when the TypeScript server uses too much memory?

Run "TypeScript: Restart TS Server" first, since a restart often clears a leak. If memory is still high on a large project, raise the limit with `typescript.tsserver.maxTsServerMemory`, which is set in megabytes. Narrow the project too: a root `tsconfig.json` that includes the whole monorepo forces the server to load every file. Split it into smaller projects, and use `exclude` for generated folders such as `dist` and `build`. Turn on `typescript.tsserver.log` only when you need a log for a bug report, because it writes a lot of data.

## 125: What do large file optimizations do, and when do they matter?

Large files, such as a minified bundle or a log dump, make tokenizing and rendering slow. VS Code turns on large file optimizations for big files automatically, which disables some features, such as bracket matching and some language features. You can control this with `editor.largeFileOptimizations`. Check it when a big file is slow but a normal file is fast. Adding generated bundles to `files.exclude` is often better than trying to edit them.

## 126: How do you control telemetry, and what does the setting do?

`telemetry.telemetryLevel` sets how much usage data VS Code sends. The values are `all`, `error`, `crash` and `off`. Set it to `off` on a shared or regulated machine when the policy forbids sending data. Extensions have their own telemetry, but they should respect this setting by using `vscode.env.createTelemetryLogger`, which applies the user's level for them.

## 127: How do you collect logs when something goes wrong?

The Output panel shows the logs for each extension and service, such as Git, the TypeScript server and ESLint. For more detail, run "Developer: Open Logs Folder" from the Command Palette, which opens the folder with one log per session. Start VS Code from a terminal with `code --verbose` to see extra output. Attach the relevant logs to a bug report, and remove any tokens or paths that may contain private data.

## 128: What are the useful command-line flags for code?

The `code` command opens files and folders from a terminal. `code -g file.ts:42:5` opens a file at a line and column. `code --diff a.js b.js` shows a diff between two files. `code --wait` blocks the terminal until you close the file, which Git can use as its editor with `git config core.editor "code --wait"`. `code --profile "Name"` starts a named profile, and `code --disable-extensions` starts with every extension turned off. `code --new-window` opens a separate window.

## 129: How does an AI agent mode in the chat differ from ask and edit modes?

Ask mode answers a question about the code and does not change files. Edit mode proposes changes to the files you name, and you accept or reject them. Agent mode works on a task by itself, which can include reading files, running terminal commands, using tools and changing several files, and it loops until the task is done or it needs help. Because agent mode can run commands, you should review each step, and keep the terminal approval rules strict unless the task is safe to run without a check.

## 130: How do you give an AI assistant project rules?

VS Code reads instruction files from the project. A `.github/copilot-instructions.md` file applies to the whole repository. Files ending in `.instructions.md` in `.github/instructions` can apply to a subset of files, and the setting `chat.instructionsFilesLocations` lets you choose other folders. Keep the rules short and specific, such as the test command, the naming style and the packages that must not be used. Long, vague instructions are often ignored or make answers worse.

## 131: What is MCP in VS Code and how do you configure a server?

Model Context Protocol (MCP) is a standard way for an AI tool to call external tools and data sources. VS Code can connect to MCP servers that you list in `.vscode/mcp.json` for the project, or in your user settings. Each server is a command or an HTTP endpoint that exposes tools. MCP support is controlled by the `chat.mcp.enabled` setting. Only add servers you trust, since each server can run code or send data outside the machine.

```jsonc
// .vscode/mcp.json
{
  "servers": {
    "docs": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@example/docs-mcp-server"],
    },
  },
}
```

The server name and package in this sample are placeholders. Check the server's own docs before you use it.

## 132: What privacy questions should a team ask before using AI features in the editor?

Ask which code and prompts leave the machine, and where they are stored. Check whether the AI provider trains on your data, what the retention period is, and whether your plan or organization offers a setting to block training. Check what context the assistant reads, such as open tabs, the whole workspace or the terminal output, because secrets in a `.env` file or in a log can be sent with it. Set policies for team members, and use content exclusion rules where the provider supports them.

## 133: What are the risks of installing extensions, and how do you reduce them?

An extension runs code with the same rights as your user account, so it can read files, use the network and run commands. Reduce the risk by installing only extensions from known publishers with many installs and recent updates, and by reading the permissions and the source repository. Remove the ones you no longer use. For teams, use an allowlist of extensions, and check the `extensions.autoUpdate` setting so updates are reviewed before they reach everyone. Use a private registry or a `.vsix` file for internal tools.

## 134: How do you keep debug configs and tasks portable across operating systems?

Use the platform-specific keys inside a task or launch configuration. A `windows`, `osx` or `linux` block overrides the command for that system. For paths, use variables such as `${workspaceFolder}` and `${env:HOME}` instead of hard-coded values. Avoid shell syntax that only works in one shell, such as `export` on Windows. Test the file on each OS your team uses, because a task that works on macOS can fail on Windows without a clear error.

```jsonc
{
  "label": "start api",
  "type": "shell",
  "command": "npm run dev",
  "windows": { "command": "npm.cmd run dev" },
}
```

## 135: How do keybindings and when clauses work together?

A keybinding maps a key to a command and can add a `when` clause. The clause uses context keys such as `editorTextFocus`, `resourceLangId` or `terminalFocus`, so the same key can do different things in different places. VS Code picks the most specific match, and a later entry in the keybindings file wins over an earlier one. To debug a conflict, open the Keyboard Shortcuts editor and check the "When" column, or run "Developer: Inspect Key Mappings JSON".

```jsonc
// keybindings.json
[
  {
    "key": "cmd+shift+l",
    "command": "editor.action.selectHighlights",
    "when": "editorTextFocus && editorLangId == 'markdown'",
  },
]
```

## 136: How do you contribute your own settings from an extension?

Add a `configuration` object to `contributes`. It is a JSON Schema style object with a title and a list of properties, each with a type, a default value and a description. VS Code shows the properties in the Settings editor and checks the values against the schema. Use an `enum` with `enumDescriptions` for choice settings, and mark a property with `"scope": "resource"` when it can differ per folder.

```jsonc
{
  "contributes": {
    "configuration": {
      "title": "Todo Tools",
      "properties": {
        "todoTools.maxItems": {
          "type": "number",
          "default": 50,
          "description": "Maximum number of todos to list.",
        },
      },
    },
  },
}
```

## 137: How do you add a quick fix to a language, and how does VS Code know when to show it?

Register a `CodeActionProvider` for the language with `languages.registerCodeActionsProvider`. Its `provideCodeActions` method gets the range and diagnostics at the cursor, and returns `CodeAction` objects. Each action can have a `kind`, such as `vscode.CodeActionKind.QuickFix`, and an `edit` to apply. Pass the kinds your provider returns in the `providedCodeActionKinds` option, so VS Code knows what the provider can offer before it runs.

## 138: How do you keep a long-running command from blocking the user?

Run the work asynchronously and report progress with `withProgress`. Use a `CancellationToken` so the user can stop a long job. Avoid running synchronous file system calls such as `readFileSync` in the extension host, because they block every other extension. Batch file reads, or use `vscode.workspace.fs`, which works with remote files as well. For very heavy analysis, run it in a child process or a language server so it does not slow the editor.

## 139: How do you add a TypeScript plugin to the built-in language service?

A TypeScript plugin runs inside the TypeScript server and can change completions, diagnostics or the hover text for TypeScript and JavaScript files. The extension declares the plugin in `contributes.typescriptServerPlugins` with its name. The plugin module exports a function that receives the `typescript` module and returns a language service wrapper. This is an advanced option, because it runs in the TypeScript server process, so a bug there can slow the whole language service.

## 140: What is a context key, and where do you use one in an extension?

A context key is a named value that VS Code updates as you work, such as `editorHasSelection`, `resourceExtname` or `isLinux`. You use them in `when` clauses for menus, keybindings and views, so a command appears only in the right place. An extension can set its own key with `vscode.commands.executeCommand("setContext", "todoTools.active", true)` and then use `"when": "todoTools.active"` in `package.json`. This keeps the UI clean, because an item is hidden until it can work.

## 141: How do you handle multiple workspace folders in an extension?

Use `vscode.workspace.workspaceFolders` to read the list, and `workspace.getWorkspaceFolder(uri)` to find the folder that owns a file. Read settings per folder with `getConfiguration(section, folderUri)`, so each folder can set its own options. Watch for folder changes with `workspace.onDidChangeWorkspaceFolders`, and clean up any per-folder state when a folder is removed. Ignoring this and reading only the first folder is a common bug in multi-root projects.

## 142: How do you cache data in an extension so it survives a restart?

Use the `context.globalState` object for data that applies across every workspace, and `context.workspaceState` for data that belongs to the current project. Both are key-value stores that persist between sessions. Store only small, serializable values, such as a last-used option or a list of IDs. For larger data, write files into `context.globalStorageUri` or `context.storageUri`, which give you a folder that VS Code creates for the extension.

## 143: What is the difference between the main window, a remote window and a dev container from the extension's point of view?

An extension sees the same `vscode` API in each case, but the files and the machine are different. In a local window the extension host and the files are on your computer. In an SSH or dev container window, the extension host runs on the remote machine next to the files, while the UI stays local. The `extensionKind` decides which side runs the code. When you write file code, use `vscode.workspace.fs` and workspace URIs, because a hard-coded local path breaks in a remote window.

## 144: What happens when two extensions register formatters for the same language?

VS Code does not pick one for you. When you run "Format Document" and no default formatter is set, it asks you to choose. When `editor.defaultFormatter` is set for the language, that formatter runs on save and on the format command. If the setting is missing, format on save can use a different extension each time, which makes the diff noisy. Check the Output panel for the formatter's log, and set `editor.defaultFormatter` per language in the workspace settings to make the choice fixed for the team.

## 145: A teammate says their editor is slow after they open a big monorepo. How do you troubleshoot it?

Start with the cause that is cheapest to check. Ask them to open the Command Palette and run "Developer: Show Running Extensions" to see if an extension is heavy. Check the Process Explorer for the CPU use of the file watcher and the TypeScript server. Look at the Output panel for the TypeScript and Git logs, and check whether `git status` itself is slow because of untracked files. Then tune the watcher and search excludes, split the TypeScript project, and turn off Git auto fetch if the network is slow. Change one thing at a time so you know which change helped.

## 146: Format on save changes many lines in a file that you did not edit. What do you check?

Check the formatter first. Open the Output panel and select the formatter's channel to see what ran. Check that `editor.defaultFormatter` for the language matches the formatter the team uses, and that the project has one formatter config, such as one Prettier config file. A formatter version mismatch between two developers can change many lines, so pin the version in `package.json`. Finally, check whether an ESLint auto fix on save makes its own changes, and whether a language block in a user setting overrides the workspace one.

## 147: Breakpoints in a Next.js or other framework app do not hit. How do you find the cause?

Confirm that the debugger attached to the right process by checking the Debug Console and the call stack. Check that the source map is generated and that `webRoot` or `outFiles` matches the built files. For a server-side app, make sure the process is started with `--inspect` and that the port is free. Compare the path in the browser's source view with the path in your workspace, because a mismatch means the mapping is wrong. Starting with a minimal config and adding one option at a time is faster than changing several at once.

## 148: A dev container is slow on macOS when you run npm install and the dev server. What helps?

Bind mounts from macOS to a Linux container are slow for many small file operations, which is what `node_modules` has. A common fix is to keep `node_modules` in a named Docker volume, so the install and the file watcher use the container's file system. You can mount a volume at `node_modules` in the `mounts` section of `devcontainer.json`. Also use `postCreateCommand` to install the packages once after the container is created, and keep the dev server watch list small.

```jsonc
{
  "mounts": [
    "source=node-modules-volume,target=${containerWorkspaceFolder}/node_modules,type=volume",
  ],
  "postCreateCommand": "npm ci",
}
```

## 149: How would you roll out a shared VS Code setup to a team without forcing personal choices?

Put team rules in the project: `.vscode/extensions.json` for recommended extensions, `.vscode/settings.json` for the formatter, the tab size and the test runner, `.vscode/tasks.json` for build and test commands, and `.vscode/launch.json` for debug setups. Leave theme, font, keybindings and Settings Sync to each person, using profiles. Keep the team rules short so they are easy to review, and note in the README why each one exists. Make sure no personal paths or secrets are in the committed files.

## 150: How would you send usage data from an extension without ignoring the user's privacy setting?

Create a logger with `vscode.env.createTelemetryLogger(sender)`. The sender is an object with `sendEventData` and `sendErrorData` methods, which send to your own service only if the logger is enabled. VS Code checks `telemetry.telemetryLevel` and calls your sender only when the user allows that kind of data. Remove file paths and user content from any event before sending, and say in the extension's privacy notes what is collected. This keeps the extension honest even when the user has turned telemetry off.
