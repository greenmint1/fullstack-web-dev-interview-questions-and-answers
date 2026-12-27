# Aider Interview Questions and Answers

_Last updated: December 9, 2026_

150 Aider interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target the 0.86.x release line of Aider, the terminal AI pair programmer (the latest patch we checked was v0.86.2 from February 2026). Flags and commands can change between releases, so check `aider --help` and the official docs at aider.chat when you use a newer version.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Aider?](#1-what-is-aider)
- [2: How do you install Aider?](#2-how-do-you-install-aider)
- [3: How do you start a session?](#3-how-do-you-start-a-session)
- [4: Why does Aider work best inside a git repository?](#4-why-does-aider-work-best-inside-a-git-repository)
- [5: What does the /add command do?](#5-what-does-the-add-command-do)
- [6: What does the /drop command do?](#6-what-does-the-drop-command-do)
- [7: What does the /ls command show?](#7-what-does-the-ls-command-show)
- [8: What is the difference between an editable file and a read-only file?](#8-what-is-the-difference-between-an-editable-file-and-a-read-only-file)
- [9: How do you choose which model Aider uses?](#9-how-do-you-choose-which-model-aider-uses)
- [10: How do you give Aider an API key?](#10-how-do-you-give-aider-an-api-key)
- [11: What does the /help command do?](#11-what-does-the-help-command-do)
- [12: What does the /clear command do?](#12-what-does-the-clear-command-do)
- [13: What does the /undo command do?](#13-what-does-the-undo-command-do)
- [14: What does the /diff command show?](#14-what-does-the-diff-command-show)
- [15: What does the /commit command do?](#15-what-does-the-commit-command-do)
- [16: What is auto-commit mode and how do you turn it off?](#16-what-is-auto-commit-mode-and-how-do-you-turn-it-off)
- [17: How does Aider mark its commits and author name?](#17-how-does-aider-mark-its-commits-and-author-name)
- [18: What does the /run command do?](#18-what-does-the-run-command-do)
- [19: What does the /test command do?](#19-what-does-the-test-command-do)
- [20: What does the /lint command do?](#20-what-does-the-lint-command-do)
- [21: What does the /ask command do?](#21-what-does-the-ask-command-do)
- [22: What is the /architect command?](#22-what-is-the-architect-command)
- [23: What does the /model command do?](#23-what-does-the-model-command-do)
- [24: What does the /web command do?](#24-what-does-the-web-command-do)
- [25: What is voice input in Aider?](#25-what-is-voice-input-in-aider)
- [26: What is the repo map?](#26-what-is-the-repo-map)
- [27: What does the --map-tokens option control?](#27-what-does-the---map-tokens-option-control)
- [28: What is the .aiderignore file?](#28-what-is-the-aiderignore-file)
- [29: What is the .aider.conf.yml file?](#29-what-is-the-aiderconfyml-file)
- [30: Which takes priority, a command line flag or the config file?](#30-which-takes-priority-a-command-line-flag-or-the-config-file)
- [31: How do you give Aider project conventions?](#31-how-do-you-give-aider-project-conventions)
- [32: What does the --message option do?](#32-what-does-the---message-option-do)
- [33: What does the --yes-always option do?](#33-what-does-the---yes-always-option-do)
- [34: What are the chat history files?](#34-what-are-the-chat-history-files)
- [35: What does the --edit-format option do?](#35-what-does-the---edit-format-option-do)
- [36: What does the --no-git option do?](#36-what-does-the---no-git-option-do)
- [37: How do you leave an Aider session?](#37-how-do-you-leave-an-aider-session)
- [38: Why does adding more files raise the cost?](#38-why-does-adding-more-files-raise-the-cost)
- [39: What is a context window and why does it matter for Aider?](#39-what-is-a-context-window-and-why-does-it-matter-for-aider)
- [40: How does Aider decide what it is allowed to change?](#40-how-does-aider-decide-what-it-is-allowed-to-change)
- [41: How do you use Aider with a local model?](#41-how-do-you-use-aider-with-a-local-model)
- [42: What is the difference between Aider and an IDE autocomplete tool?](#42-what-is-the-difference-between-aider-and-an-ide-autocomplete-tool)
- [43: What does the --watch-files option do?](#43-what-does-the---watch-files-option-do)
- [44: What is the --model-settings-file option?](#44-what-is-the---model-settings-file-option)
- [45: How do you see which models Aider supports?](#45-how-do-you-see-which-models-aider-supports)
- [46: What happens if the model returns an edit that does not apply?](#46-what-happens-if-the-model-returns-an-edit-that-does-not-apply)
- [47: What is the /tokens command?](#47-what-is-the-tokens-command)
- [48: Does Aider only work with Python?](#48-does-aider-only-work-with-python)
- [49: How do you tell Aider to use a specific test command for a Node.js project?](#49-how-do-you-tell-aider-to-use-a-specific-test-command-for-a-nodejs-project)
- [50: What is the basic workflow when you use Aider?](#50-what-is-the-basic-workflow-when-you-use-aider)

### Moderate Questions (51-100)

- [51: How does architect mode work?](#51-how-does-architect-mode-work)
- [52: How do you choose the editor model in architect mode?](#52-how-do-you-choose-the-editor-model-in-architect-mode)
- [53: Why would a team use two models instead of one?](#53-why-would-a-team-use-two-models-instead-of-one)
- [54: What is the trade-off of architect mode?](#54-what-is-the-trade-off-of-architect-mode)
- [55: How do you run tests automatically after each edit?](#55-how-do-you-run-tests-automatically-after-each-edit)
- [56: What does auto-lint do?](#56-what-does-auto-lint-do)
- [57: What is a good lint command for a JavaScript project?](#57-what-is-a-good-lint-command-for-a-javascript-project)
- [58: What does the --subtree-only option do?](#58-what-does-the---subtree-only-option-do)
- [59: How do you keep a long test loop from running forever?](#59-how-do-you-keep-a-long-test-loop-from-running-forever)
- [60: What does the --map-refresh option control?](#60-what-does-the---map-refresh-option-control)
- [61: How do you turn off the repo map?](#61-how-do-you-turn-off-the-repo-map)
- [62: What does the --cache-prompts option do?](#62-what-does-the---cache-prompts-option-do)
- [63: What does the --restore-chat-history option do?](#63-what-does-the---restore-chat-history-option-do)
- [64: How do you add an image to the chat?](#64-how-do-you-add-an-image-to-the-chat)
- [65: How do you save and load a chat session?](#65-how-do-you-save-and-load-a-chat-session)
- [66: What do the /copy and /paste commands do?](#66-what-do-the-copy-and-paste-commands-do)
- [67: How does Aider handle a repository with uncommitted changes?](#67-how-does-aider-handle-a-repository-with-uncommitted-changes)
- [68: How do you undo a change that Aider made without git's help?](#68-how-do-you-undo-a-change-that-aider-made-without-gits-help)
- [69: What does the /git command do?](#69-what-does-the-git-command-do)
- [70: How do you check the settings Aider is using?](#70-how-do-you-check-the-settings-aider-is-using)
- [71: How do you switch Aider to a different model for a single request?](#71-how-do-you-switch-aider-to-a-different-model-for-a-single-request)
- [72: What are model aliases in Aider?](#72-what-are-model-aliases-in-aider)
- [73: How do you use Aider with OpenRouter?](#73-how-do-you-use-aider-with-openrouter)
- [74: How do you use an OpenAI-compatible endpoint that is not OpenAI?](#74-how-do-you-use-an-openai-compatible-endpoint-that-is-not-openai)
- [75: What does the --attribute-co-authored-by option do?](#75-what-does-the---attribute-co-authored-by-option-do)
- [76: How do you use Aider in a continuous integration job?](#76-how-do-you-use-aider-in-a-continuous-integration-job)
- [77: How do you use Aider to fix lint errors in bulk?](#77-how-do-you-use-aider-to-fix-lint-errors-in-bulk)
- [78: What is the --weak-model option?](#78-what-is-the---weak-model-option)
- [79: What happens when the chat history gets too long?](#79-what-happens-when-the-chat-history-gets-too-long)
- [80: How do you limit how much history Aider keeps?](#80-how-do-you-limit-how-much-history-aider-keeps)
- [81: How do you configure Aider to use a custom model that is not in its list?](#81-how-do-you-configure-aider-to-use-a-custom-model-that-is-not-in-its-list)
- [82: Why would the model's edit be rejected even when the file looks right?](#82-why-would-the-models-edit-be-rejected-even-when-the-file-looks-right)
- [83: How do you add a folder of files at once?](#83-how-do-you-add-a-folder-of-files-at-once)
- [84: What is the /map command?](#84-what-is-the-map-command)
- [85: What should you do when Aider edits the wrong file?](#85-what-should-you-do-when-aider-edits-the-wrong-file)
- [86: How do you handle merge conflicts with Aider?](#86-how-do-you-handle-merge-conflicts-with-aider)
- [87: What is the difference between the --yes-always option and the auto-test option?](#87-what-is-the-difference-between-the---yes-always-option-and-the-auto-test-option)
- [88: How do you make Aider follow a coding style guide?](#88-how-do-you-make-aider-follow-a-coding-style-guide)
- [89: How do you use Aider with a monorepo?](#89-how-do-you-use-aider-with-a-monorepo)
- [90: What is the /reset command?](#90-what-is-the-reset-command)
- [91: How do you pass Aider a long instruction from a file?](#91-how-do-you-pass-aider-a-long-instruction-from-a-file)
- [92: What does the --cache-keepalive-pings option do?](#92-what-does-the---cache-keepalive-pings-option-do)
- [93: How do you use Aider with a VS Code workflow?](#93-how-do-you-use-aider-with-a-vs-code-workflow)
- [94: What is the best way to start a task with Aider?](#94-what-is-the-best-way-to-start-a-task-with-aider)
- [95: How do you check Aider's commit history for a task?](#95-how-do-you-check-aiders-commit-history-for-a-task)
- [96: What should you do when the model keeps repeating the same mistake?](#96-what-should-you-do-when-the-model-keeps-repeating-the-same-mistake)
- [97: What does the --auto-accept-architect option do?](#97-what-does-the---auto-accept-architect-option-do)
- [98: How do you limit which commands the model can run?](#98-how-do-you-limit-which-commands-the-model-can-run)
- [99: What are the trade-offs of using --subtree-only in a monorepo?](#99-what-are-the-trade-offs-of-using---subtree-only-in-a-monorepo)
- [100: How do you decide between one model and architect mode for a task?](#100-how-do-you-decide-between-one-model-and-architect-mode-for-a-task)

### Advanced Questions (101-150)

- [101: How is the repo map built?](#101-how-is-the-repo-map-built)
- [102: Why does Aider keep a tags cache?](#102-why-does-aider-keep-a-tags-cache)
- [103: How does the repo map change for the files in the current chat?](#103-how-does-the-repo-map-change-for-the-files-in-the-current-chat)
- [104: What are the main edit formats and how do they differ?](#104-what-are-the-main-edit-formats-and-how-do-they-differ)
- [105: Why do some models do better with one edit format than another?](#105-why-do-some-models-do-better-with-one-edit-format-than-another)
- [106: How does Aider apply a search and replace block?](#106-how-does-aider-apply-a-search-and-replace-block)
- [107: How does Aider count and display the cost of a session?](#107-how-does-aider-count-and-display-the-cost-of-a-session)
- [108: What is the weak model used for, and why is it separate?](#108-what-is-the-weak-model-used-for-and-why-is-it-separate)
- [109: How does prompt caching change the cost of a long session?](#109-how-does-prompt-caching-change-the-cost-of-a-long-session)
- [110: How does Aider handle a context window that is too small for the task?](#110-how-does-aider-handle-a-context-window-that-is-too-small-for-the-task)
- [111: Why does Aider use text-based edit formats instead of native tool calls for edits?](#111-why-does-aider-use-text-based-edit-formats-instead-of-native-tool-calls-for-edits)
- [112: How does the editor model get the architect's plan?](#112-how-does-the-editor-model-get-the-architects-plan)
- [113: How would you keep token use low in a large monorepo with 500 files?](#113-how-would-you-keep-token-use-low-in-a-large-monorepo-with-500-files)
- [114: How do you recover when an Aider commit breaks a shared branch?](#114-how-do-you-recover-when-an-aider-commit-breaks-a-shared-branch)
- [115: How do you keep API keys out of the model's context?](#115-how-do-you-keep-api-keys-out-of-the-models-context)
- [116: What should a company check before it sends code to a hosted model through Aider?](#116-what-should-a-company-check-before-it-sends-code-to-a-hosted-model-through-aider)
- [117: What is the risk of running with --yes-always on a shared machine?](#117-what-is-the-risk-of-running-with---yes-always-on-a-shared-machine)
- [118: How does --watch-files work internally?](#118-how-does---watch-files-work-internally)
- [119: How does Aider's own benchmark help a team choose a model?](#119-how-does-aiders-own-benchmark-help-a-team-choose-a-model)
- [120: How do you evaluate a new model for use with Aider?](#120-how-do-you-evaluate-a-new-model-for-use-with-aider)
- [121: What goes wrong when two Aider sessions run in the same repository?](#121-what-goes-wrong-when-two-aider-sessions-run-in-the-same-repository)
- [122: Why should you avoid giving Aider generated files or lockfiles?](#122-why-should-you-avoid-giving-aider-generated-files-or-lockfiles)
- [123: What is the trade-off of committing every edit by default?](#123-what-is-the-trade-off-of-committing-every-edit-by-default)
- [124: How do you review a large change that Aider made across many files?](#124-how-do-you-review-a-large-change-that-aider-made-across-many-files)
- [125: How do you migrate a JavaScript project to TypeScript with Aider?](#125-how-do-you-migrate-a-javascript-project-to-typescript-with-aider)
- [126: How do you debug a case where Aider ignores a file you added?](#126-how-do-you-debug-a-case-where-aider-ignores-a-file-you-added)
- [127: What does a healthy workflow look like for a team that uses Aider every day?](#127-what-does-a-healthy-workflow-look-like-for-a-team-that-uses-aider-every-day)
- [128: How does Aider compare with autonomous coding agents?](#128-how-does-aider-compare-with-autonomous-coding-agents)
- [129: How do you handle a model that breaks the tests and then rewrites them?](#129-how-do-you-handle-a-model-that-breaks-the-tests-and-then-rewrites-them)
- [130: What happens to Aider's repo map in a repository with many languages?](#130-what-happens-to-aiders-repo-map-in-a-repository-with-many-languages)
- [131: How do you add support for a new language to the repo map?](#131-how-do-you-add-support-for-a-new-language-to-the-repo-map)
- [132: Why does the first run in a large repository feel slow?](#132-why-does-the-first-run-in-a-large-repository-feel-slow)
- [133: How does the --map-tokens setting interact with the context window?](#133-how-does-the---map-tokens-setting-interact-with-the-context-window)
- [134: How do you design a safe default configuration for a team?](#134-how-do-you-design-a-safe-default-configuration-for-a-team)
- [135: How do you handle an edit that is correct but not in the style you want?](#135-how-do-you-handle-an-edit-that-is-correct-but-not-in-the-style-you-want)
- [136: What are the compliance points for attribution in commits?](#136-what-are-the-compliance-points-for-attribution-in-commits)
- [137: What is the risk of an edit that changes a file the task did not mention?](#137-what-is-the-risk-of-an-edit-that-changes-a-file-the-task-did-not-mention)
- [138: How do you handle a model that keeps returning very long replies?](#138-how-do-you-handle-a-model-that-keeps-returning-very-long-replies)
- [139: Why is a clear plan important before you ask for a large change?](#139-why-is-a-clear-plan-important-before-you-ask-for-a-large-change)
- [140: How do you handle a task that needs data from a live service?](#140-how-do-you-handle-a-task-that-needs-data-from-a-live-service)
- [141: What breaks when a provider renames a model?](#141-what-breaks-when-a-provider-renames-a-model)
- [142: How do you recover when the context window overflows mid-task?](#142-how-do-you-recover-when-the-context-window-overflows-mid-task)
- [143: How should you measure whether Aider saves time for your team?](#143-how-should-you-measure-whether-aider-saves-time-for-your-team)
- [144: What information does the chat history file expose?](#144-what-information-does-the-chat-history-file-expose)
- [145: What is the risk of pasting an error log that contains tokens or personal data?](#145-what-is-the-risk-of-pasting-an-error-log-that-contains-tokens-or-personal-data)
- [146: How do you reproduce an Aider session for a bug report?](#146-how-do-you-reproduce-an-aider-session-for-a-bug-report)
- [147: How does the --restore-chat-history option affect reproducibility?](#147-how-does-the---restore-chat-history-option-affect-reproducibility)
- [148: What should you do when you edit a file in your editor while Aider is running?](#148-what-should-you-do-when-you-edit-a-file-in-your-editor-while-aider-is-running)
- [149: How do you audit what the model saw and changed in a session?](#149-how-do-you-audit-what-the-model-saw-and-changed-in-a-session)
- [150: How would you introduce Aider to a team that has never used it?](#150-how-would-you-introduce-aider-to-a-team-that-has-never-used-it)

---

# Easy Questions (1-50)

## 1: What is Aider?

Aider is an open-source AI pair programming tool that runs in your terminal. You start it inside a project folder, tell it what to change in plain language, and it edits the files on disk. It works with many LLM providers, both hosted and local, and it is licensed under Apache 2.0.

## 2: How do you install Aider?

The official install guide recommends the `aider-install` helper. You run `python -m pip install aider-install`, then run `aider-install`, which sets up Aider in its own Python environment. You can also install it with uv using `uv tool install --force --python python3.12 --with pip aider-chat@latest`. A plain `pip install aider-chat` works too, but the isolated setup avoids conflicts with other Python packages.

## 3: How do you start a session?

Change into your project folder and run `aider`. You can also pass files on the command line, for example `aider src/app.js src/utils.js`, so those files are in the chat from the start. Aider then shows a prompt where you type instructions.

## 4: Why does Aider work best inside a git repository?

Aider uses git to track every change it makes. When it edits files, it can commit them with a clear message, which makes it easy to review with `git log` and `git diff`, or to roll back. Without git, some features such as `/undo` and `/diff` are not available, and you lose that safety net.

## 5: What does the /add command do?

The `/add` command puts one or more files into the chat as editable files. Aider can only change files that are in the chat, so you add the files that the task touches. You can also use it to add an image file when you work with a vision model.

## 6: What does the /drop command do?

The `/drop` command removes files from the chat. Once a file is dropped, Aider no longer sends its contents to the model with each request and cannot edit it. This helps keep the prompt small and the cost low when a task moves on to other files.

## 7: What does the /ls command show?

The `/ls` command lists the files that are currently in the chat. It separates the editable files from the read-only ones and also shows the files in the repository that Aider knows about. Use it when you want to check what the model can see before you ask for a change.

## 8: What is the difference between an editable file and a read-only file?

An editable file is one that Aider can change. A read-only file is sent to the model as context, so the model can read it, but Aider will not edit it. You add read-only files with `/read-only` or the `--read` flag, which is useful for API docs, style guides and shared type definitions.

## 9: How do you choose which model Aider uses?

Pass the `--model` flag, for example `aider --model sonnet`, or set the `AIDER_MODEL` environment variable. You can also put `model:` in the config file. Aider has built-in aliases such as `sonnet` for common models, and you can change the model during a session with the `/model` command.

## 10: How do you give Aider an API key?

Set the provider's environment variable, such as `OPENAI_API_KEY` or `ANTHROPIC_API_KEY`, in your shell. Aider can also read these values from a `.env` file. Keep that file out of git, because it contains secrets.

## 11: What does the /help command do?

The `/help` command shows the list of chat commands in Aider, or the help text for one command when you pass its name. It is the quickest way to check the name of a command you have not used before.

## 12: What does the /clear command do?

The `/clear` command removes the chat history, so the model no longer sees earlier messages. The files you added stay in the chat. Use it when the conversation has drifted off topic or has grown large and costly.

## 13: What does the /undo command do?

The `/undo` command reverts the last change that Aider committed to git. It only works for the latest Aider commit, so if you made several edits you need to call it once for each one, or use git directly. It requires that Aider is running inside a git repository.

## 14: What does the /diff command show?

The `/diff` command shows the changes Aider made since your last message, as a git diff. Use it to review what the model did before you accept the work or run the tests.

## 15: What does the /commit command do?

The `/commit` command commits any uncommitted changes in the repository. It can use a commit message that Aider writes for you. Use it when you have made manual edits and want to save them before you ask for more changes.

## 16: What is auto-commit mode and how do you turn it off?

By default, Aider commits each change it makes to git right after the edit. This gives you a clear history of each step. You can turn it off with the `--no-auto-commits` flag, or set `auto-commits: false` in the config file. Then you review and commit the changes yourself.

## 17: How does Aider mark its commits and author name?

By default, Aider adds the text "(aider)" to the author name of its commits, so you can tell its work apart from your own. You can control this with the attribution flags, such as `--attribute-author` and `--attribute-committer`. The commit message is written by the model, so read it before you rely on it.

## 18: What does the /run command do?

The `/run` command runs a shell command and adds its output to the chat. For example, `/run npm test` lets the model see the failing test output and try to fix it. Aider asks for confirmation before it runs the command, unless you turn that prompt off.

## 19: What does the /test command do?

The `/test` command runs the test command set with `--test-cmd`. If the tests fail, Aider adds the output to the chat so the model can respond. Without `--test-cmd`, the command has nothing to run.

## 20: What does the /lint command do?

The `/lint` command runs the lint command set with `--lint-cmd`, and it can work on the files you have in the chat. Aider can also run linting after each edit when auto-lint is on. Lint output that reports errors is passed back to the model so it can fix them.

## 21: What does the /ask command do?

The `/ask` command puts Aider in a mode where it answers questions about the code but does not edit files. Use it to understand a module or to plan a change before you let the model touch anything. You switch back to edit mode with `/code`.

## 22: What is the /architect command?

The `/architect` command switches the chat to architect mode, where one model plans the change and a second model writes the file edits. It is useful for bigger tasks where planning matters. You can also start in this mode with the `--architect` flag.

## 23: What does the /model command do?

The `/model` command changes the main model during a session without restarting Aider. This is handy when you want a stronger model for a hard problem and a cheaper one for simple edits. The chat history is kept when you switch.

## 24: What does the /web command do?

The `/web` command fetches a web page, turns it into text, and adds it to the chat. It is a quick way to give the model current documentation that it may not know about. Check that the page content is what you expect, since the model will read all of it.

## 25: What is voice input in Aider?

Aider supports voice input through the `/voice` command. You speak an instruction, Aider transcribes it, and the text goes into the chat as if you had typed it. It needs a speech-to-text provider configured, so it does not work out of the box.

## 26: What is the repo map?

The repo map is a short summary of your code base that Aider sends to the model with each request. It lists the important files and the functions, classes and other symbols in them. This lets the model find the right code to edit even when the files are not in the chat.

## 27: What does the --map-tokens option control?

The `--map-tokens` option sets the size budget for the repo map, measured in tokens. The default is about 1,000 tokens. A larger value gives the model more context about the project, but it costs more on every request. Setting it to 0 turns the repo map off.

## 28: What is the .aiderignore file?

The `.aiderignore` file lists paths that Aider should ignore. It uses the same pattern style as `.gitignore`. Use it to keep generated files, vendored code and large data files out of the repo map and out of file search.

## 29: What is the .aider.conf.yml file?

The `.aider.conf.yml` file stores Aider settings so you do not need to type flags each time. Each key matches a command line flag without the leading dashes, for example `model: sonnet` or `auto-commits: false`. Aider reads it from your home folder and from the root of the git repository.

## 30: Which takes priority, a command line flag or the config file?

A command line flag wins over the same setting in the config file. The config file is useful for defaults that the whole team shares, while flags are useful for one-off runs. Check the official options reference when you need the exact order for environment variables.

## 31: How do you give Aider project conventions?

Put your conventions in a file, such as `CONVENTIONS.md`, and load it as a read-only file with `--read CONVENTIONS.md`. You can also add the same entry to `.aider.conf.yml` with `read:` so every session loads it. The model then follows the style rules in each request.

## 32: What does the --message option do?

The `--message` option, also written `-m`, sends one instruction to Aider and exits after the model finishes. It is useful in scripts and in one-off changes, for example `aider -m "add a missing semicolon in utils.js" utils.js`. Combine it with `--yes-always` for unattended runs.

## 33: What does the --yes-always option do?

The `--yes-always` option answers yes to every confirmation prompt that Aider would show. This includes prompts to add files, to run commands and to create files. It saves time in scripts, but it also removes the chance to stop a bad action before it happens.

## 34: What are the chat history files?

Aider writes the conversation to `.aider.chat.history.md` in your project, so you can read it later. It also keeps `.aider.input.history` to recall your past inputs with the arrow keys. Both files are for your own use, and most teams add them to `.gitignore`.

## 35: What does the --edit-format option do?

The `--edit-format` option sets how the model writes its changes to files. Formats include `whole`, which returns the full file, and `diff`, which returns search and replace blocks. Aider picks a format that suits the model by default, so you only change it when a model struggles with the default.

## 36: What does the --no-git option do?

The `--no-git` option tells Aider not to use git. Aider still edits files, but it does not commit, so `/undo`, `/diff` and the commit features do not work. Use it for a folder that is not a repository, and make your own backup before you start.

## 37: How do you leave an Aider session?

Type `/exit` or `/quit` at the prompt. Aider saves the chat history to the history file before it closes. You can also press Ctrl-C, but the first option is the clean way to end a session.

## 38: Why does adding more files raise the cost?

Aider sends the contents of every file in the chat with each request. More files means more tokens on every turn, so the cost and response time go up. Add only the files a task needs, and use `/drop` when you move on to something else.

## 39: What is a context window and why does it matter for Aider?

A context window is the maximum amount of text a model can read in one request, measured in tokens. Aider's chat history, the repo map and all the files in the chat must fit inside it. When the chat grows too big, the model may fail, or Aider has to remove older messages.

## 40: How does Aider decide what it is allowed to change?

Aider only edits files that are in the chat as editable files. It can read the repo map and read-only files, but it does not change them. This is a deliberate limit that keeps the model's changes to the files you chose.

## 41: How do you use Aider with a local model?

Run a local server such as Ollama, then point Aider at it with a model name such as `ollama_chat/<model>`. You also set the server address through an environment variable such as `OLLAMA_API_BASE`. The model runs on your machine, so the code does not leave it.

## 42: What is the difference between Aider and an IDE autocomplete tool?

Autocomplete suggests the next few lines while you type inside one file. Aider takes a whole instruction, reads several files, makes edits across them and commits the result. It is a tool for larger changes you describe in plain language.

## 43: What does the --watch-files option do?

The `--watch-files` option makes Aider watch the files in your project for changes. When you add a comment that ends with `AI!` or `AI?` in your editor, Aider picks it up. An `AI!` comment asks for a change, and an `AI?` comment asks a question. This lets you work in your own editor.

## 44: What is the --model-settings-file option?

The `--model-settings-file` option loads a YAML file that sets per-model options, such as the edit format or whether the model supports certain features. It is useful when you use a model that Aider does not know about. Aider ships with a default settings file for the models it supports.

## 45: How do you see which models Aider supports?

Run `aider --list-models` with a search term, for example `aider --list-models sonnet`. Aider lists the models that match. Model names change often, so check this list instead of relying on a name from an old blog post.

## 46: What happens if the model returns an edit that does not apply?

Aider reports that it could not apply the edit to the file. This often happens when the search block does not match the file. You can ask the model to try again, add the file again with `/add` so it has the latest contents, or switch to a different edit format.

## 47: What is the /tokens command?

The `/tokens` command shows how many tokens the current chat uses, broken down by the files, the repo map and the chat history. It helps you see what makes a request expensive. Use it before you add more files to a long session.

## 48: Does Aider only work with Python?

No, Aider works with many programming languages, including JavaScript, TypeScript, Go, Rust and Java. It uses the repo map and your own test and lint commands, so it fits any project that you can run from the command line. Python is a common choice for the tool itself, not a limit on the code it edits.

## 49: How do you tell Aider to use a specific test command for a Node.js project?

Pass the command with `--test-cmd`, for example `aider --test-cmd "npm test" --auto-test`. Aider then runs the command after each edit when auto-test is on, and sends failures back to the model. You can also run it by hand with the `/test` command.

## 50: What is the basic workflow when you use Aider?

Add the files a task needs, describe the change in plain language, and review the diff that Aider shows. Then run the tests, accept the work or ask for a fix, and commit. Keeping each task small and reviewing each commit makes the results easier to trust.

# Moderate Questions (51-100)

## 51: How does architect mode work?

In architect mode, one model reads the request and proposes how to change the code. A second model, the editor, takes that proposal and writes the exact file edits. You turn it on with `--architect` or with the `/architect` command, and you can pick the two models separately.

## 52: How do you choose the editor model in architect mode?

Use the `--editor-model` flag to name the model that writes the edits. You can also set `editor-model:` in the config file. A common setup is a strong reasoning model for planning and a faster, cheaper model for the edits.

## 53: Why would a team use two models instead of one?

Planning and editing are different jobs. A strong model is good at seeing the whole change, while a fast model can turn a clear plan into correct edits at a lower cost. Two models can also give better results on hard tasks, but they double the number of requests, so measure both quality and cost.

## 54: What is the trade-off of architect mode?

Architect mode usually needs more time and more tokens, because two models answer each request. It is worth the cost for a change across many files or a design decision. For a small typo fix, a single model in code mode is faster and simpler.

## 55: How do you run tests automatically after each edit?

Set `--test-cmd` to your test command and turn on `--auto-test`. After each edit, Aider runs the command and sends any failure output to the model. This gives the model a feedback loop without you copying errors into the chat.

## 56: What does auto-lint do?

Auto-lint runs the command from `--lint-cmd` after each edit, and it sends any reported errors back to the model. It is on by default when a lint command is set. Use a lint command that is fast, so each edit does not wait long for the result.

## 57: What is a good lint command for a JavaScript project?

A common choice is `npx eslint` for a project that uses ESLint, or `npx prettier --check` for formatting. You pass it with `--lint-cmd`, for example `--lint-cmd "npx eslint --max-warnings 0"`. Check that the command exits with a non-zero code when it finds a problem, because Aider uses that signal.

## 58: What does the --subtree-only option do?

The `--subtree-only` option limits Aider to the folder where you start it and the folders below it. It keeps the repo map and file search inside one part of a large repository. This helps in monorepos where most of the code is not related to the task.

## 59: How do you keep a long test loop from running forever?

Aider has no endless retry loop that you need to watch, but each test round still costs tokens and time. Set a clear goal in your message, limit the test scope with a fast test command, and stop the session when progress stalls. Review the output after a few rounds instead of letting it run unattended.

## 60: What does the --map-refresh option control?

The `--map-refresh` option decides when Aider rebuilds the repo map. The values are `auto`, which is the default, `always`, `files` and `manual`. Use `manual` when the repo is large and rebuilding the map on each turn slows you down, then refresh it yourself.

## 61: How do you turn off the repo map?

Set `--map-tokens` to 0. Aider then does not send the repo map with requests. This is useful for tiny projects, for models with a small context window, or when the model keeps looking at the wrong files because of the map.

## 62: What does the --cache-prompts option do?

The `--cache-prompts` option asks Aider to use prompt caching with providers that support it. Repeated parts of the prompt, such as the system prompt and the read-only files, are then billed at a lower rate. It helps most in long sessions where the same files are sent again and again.

## 63: What does the --restore-chat-history option do?

The `--restore-chat-history` option loads the previous chat from the history file when Aider starts. You can pick up the work where you left off, with the earlier messages in context. Without it, each session starts with an empty chat.

## 64: How do you add an image to the chat?

Use `/add` with the path to an image, such as `/add screenshots/login-error.png`. The model must support images for this to work, and Aider will tell you if it does not. This is helpful when you want the model to match a design or fix a visual bug.

## 65: How do you save and load a chat session?

The `/save` command writes the list of commands that rebuilds the current session, and `/load` runs such a file again. Use them to reproduce a setup, for example the files and the read-only docs for a task. The saved file holds commands, not the full chat history.

## 66: What do the /copy and /paste commands do?

The `/copy` command copies the last reply from the model to your clipboard. The `/paste` command takes the clipboard contents and adds them to the chat as your message. Together they make it easy to move an error from a browser or a terminal into Aider.

## 67: How does Aider handle a repository with uncommitted changes?

By default, Aider commits your uncommitted changes to git before it makes its own edits. This keeps your work separate from the model's changes, so `/undo` only reverts Aider's commit. You can change this with the `--dirty-commits` and `--no-dirty-commits` flags.

## 68: How do you undo a change that Aider made without git's help?

If the change was committed, use `/undo` or `git revert` on the commit. If you ran with `--no-auto-commits`, use `git diff` to see the changes and `git checkout -- <file>` to discard them, but only after you check that you do not need your own edits in those files.

## 69: What does the /git command do?

The `/git` command runs a git command from inside the chat, for example `/git status`. The output goes to your terminal, and it is not sent to the model unless you add it. It saves you from switching windows during a session.

## 70: How do you check the settings Aider is using?

Use the `/settings` command inside a session to see the active options and the model details. You can also run `aider --help` for the full list of flags. When a setting does not work as expected, check it here before you change the config file.

## 71: How do you switch Aider to a different model for a single request?

Use `/model` for a lasting change, or start a session with the `--model` flag for a different model. For a single run from a script, pass `--model` together with `--message`. This keeps the model choice clear and easy to reproduce.

## 72: What are model aliases in Aider?

Model aliases are short names, such as `sonnet`, that Aider maps to a full model name. They save typing and make it easy to update one mapping when a provider releases a new version. Check `--list-models` to see which aliases your version knows.

## 73: How do you use Aider with OpenRouter?

Set your OpenRouter key in the environment, then choose a model with the `openrouter/` prefix, for example `--model openrouter/<provider>/<model>`. OpenRouter then routes the request to the provider you chose. Check the model name on the OpenRouter site, since the names change.

## 74: How do you use an OpenAI-compatible endpoint that is not OpenAI?

Set the base URL with the `OPENAI_API_BASE` environment variable, and set the key with `OPENAI_API_KEY`. Aider then sends requests to your server in the same format as OpenAI. This works for self-hosted gateways that copy the OpenAI API.

## 75: What does the --attribute-co-authored-by option do?

It is a flag that controls whether Aider adds a co-author line to commits. Teams use it to show that an AI tool made part of the change. Check the official options page for the current behaviour, since attribution options have changed across releases.

## 76: How do you use Aider in a continuous integration job?

Run a single instruction with `--message`, add `--yes-always` so it does not wait for input, and set the API key from the CI secret store. Then open the resulting commit as a pull request for review. Never let the job push to a protected branch without a review step.

## 77: How do you use Aider to fix lint errors in bulk?

Add the files with errors, set `--lint-cmd`, and run with `--message` that asks for a fix. Aider runs the linter and sends the errors back to the model. For a large set of files, split the work into small batches so each commit is easy to review.

## 78: What is the --weak-model option?

The `--weak-model` option sets a cheaper model for small background jobs, such as writing commit messages and summarizing older chat history. This keeps the main model for the real coding work. You can change it with `weak-model:` in the config file.

## 79: What happens when the chat history gets too long?

Aider summarizes older messages so the chat fits within the limit set by the `--max-chat-history-tokens` option. The summary is produced by the weak model when one is set. Summaries can lose detail, so restate important requirements when you notice the model forgetting them.

## 80: How do you limit how much history Aider keeps?

Set `--max-chat-history-tokens` to a lower value. This makes Aider summarize earlier turns sooner, which lowers the cost of each request. A small limit can hurt answers that depend on earlier decisions, so tune it for your task.

## 81: How do you configure Aider to use a custom model that is not in its list?

Use the `--model-metadata-file` option to give Aider the context window and the price of the model, and use `--model-settings-file` to set the edit format. Without these, Aider may not know the context size or the cost, so its estimates can be wrong. Check the official docs for the exact file format.

## 82: Why would the model's edit be rejected even when the file looks right?

Edits in the search and replace format must match the file exactly. Trailing spaces, tabs or a changed line can cause a mismatch. Aider tries a looser match for whitespace, but if the file changed since it was added, the block can still fail. Add the file again and ask for the edit again.

## 83: How do you add a folder of files at once?

Use `/add` with a path or a pattern, such as `/add src/components/*.js`. This is faster than adding files one at a time. Keep the list short, since every file in the chat is sent with each request.

## 84: What is the /map command?

The `/map` command prints the repo map that Aider would send to the model. You use it to see whether the right files and symbols are in the map. If the map misses the code you need, add the files directly with `/add`.

## 85: What should you do when Aider edits the wrong file?

Check the chat with `/ls` and the repo map with `/map`, then drop the files that do not belong to the task. Name the file and the function in your request. If the model still picks the wrong file, use architect mode or add the right file explicitly.

## 86: How do you handle merge conflicts with Aider?

Resolve the conflict in your editor or with git first, then ask Aider to make its change on the clean file. Aider may get confused by conflict markers, so do not ask it to edit a file that still has them. Commit the resolved version before you start a new Aider task.

## 87: What is the difference between the --yes-always option and the auto-test option?

The `--yes-always` option answers yes to prompts, such as file creation and command runs. The `--auto-test` option runs your test command after each edit. They solve different problems, and you can use both in an unattended run, but you should still review the result.

## 88: How do you make Aider follow a coding style guide?

Write the guide in a file, load it with `--read`, and ask the model to follow it. For checks that a machine can do, add a lint command so that style errors are caught and sent back. Rules that are only in a document are followed less reliably than rules a tool enforces.

## 89: How do you use Aider with a monorepo?

Start Aider in the package folder with `--subtree-only`, and add only the files from that package. Keep the repo map small with a sensible `--map-tokens` value. Add shared packages as read-only files when they are only needed for context.

## 90: What is the /reset command?

The `/reset` command clears the chat and drops all the files in it. It is stronger than `/clear`, which keeps the files. Use it when you want to start a new task in the same session without old context.

## 91: How do you pass Aider a long instruction from a file?

Write the instruction in a text file, then open it in your shell and paste the text into the prompt, or pipe it to a script that calls `aider --message`. You can also copy the text and use `/paste`. A file is easier to review and to keep in version control, especially for repeatable tasks.

## 92: What does the --cache-keepalive-pings option do?

It is an option that keeps a prompt cache warm between turns by sending small pings. It only matters for providers that offer prompt caching. It can lower the cost of long, slow sessions, but it uses extra requests, so check the price for your provider.

## 93: How do you use Aider with a VS Code workflow?

Run Aider in the integrated terminal and use `--watch-files` so it picks up `AI!` or `AI?` comments you write in the editor. You can also run Aider in a separate terminal and use the editor for review. The editor shows the changes as they land on disk.

## 94: What is the best way to start a task with Aider?

Start by asking a question with `/ask` to confirm the model understands the code. Then add the files, describe the change with one clear goal, and review the diff. A short, specific request gets better results than a long list of goals.

## 95: How do you check Aider's commit history for a task?

Use `git log --oneline` to list the commits Aider made. Each auto-commit has a clear message and a tag in the author name. Review them with `git show` or `git diff` before you push.

## 96: What should you do when the model keeps repeating the same mistake?

Add the test output or the error text to the chat with `/run` or `/paste`, so the model has the exact failure. Then switch to a stronger model or use architect mode. If it still fails, make the task smaller, since a narrow change is easier for the model to get right.

## 97: What does the --auto-accept-architect option do?

When architect mode is on, the architect's plan is accepted and the editor starts without asking you to confirm. Turning this option off gives you a chance to read the plan first. Use the confirmation step on changes with a wide reach.

## 98: How do you limit which commands the model can run?

Aider only runs commands when you use `/run`, `/test` or `/lint`, or when the auto-test and auto-lint options run your configured commands. The model can suggest commands in its reply, but it does not run them by itself. Keep the configured commands narrow and safe, since they run with your user rights.

## 99: What are the trade-offs of using --subtree-only in a monorepo?

It cuts the repo map and file search to one folder, which lowers cost and avoids noise from other teams' code. The downside is that the model cannot see code outside the folder, so cross-package changes need extra care. Add the shared code as read-only files when you need it.

## 100: How do you decide between one model and architect mode for a task?

Use a single model for small, local changes where the file and the fix are clear. Use architect mode when the change spans several files or needs a design decision first. Compare the time, cost and number of retries on a few real tasks before you pick a default for your team.

# Advanced Questions (101-150)

## 101: How is the repo map built?

Aider parses each source file with tree-sitter, which yields the definitions and references of functions, classes and other symbols. It treats files as nodes in a graph, with references as edges, and ranks them with a PageRank-style algorithm. The top-ranked symbols are then trimmed to fit the token budget set by `--map-tokens`.

## 102: Why does Aider keep a tags cache?

Parsing a large repository on every request would be slow. Aider stores the extracted tags in a local cache file, named with a version suffix such as `.aider.tags.cache.v4`, and only reparses files that changed. When the cache format changes between releases, the version suffix changes too, so old caches are not read by mistake.

## 103: How does the repo map change for the files in the current chat?

Aider personalizes the ranking, giving more weight to the files that are in the chat and to the identifiers that the user mentions. As a result, the map shows the code that is related to the task first. This is why adding the right files often improves the answers more than any other change.

## 104: What are the main edit formats and how do they differ?

The `whole` format asks the model to return the full file, which is simple but costly for large files. The `diff` format uses search and replace blocks, which are short but need an exact match. The `udiff` format uses unified diff hunks, and the editor formats such as `editor-diff` and `editor-whole` are used by the editor model in architect mode.

## 105: Why do some models do better with one edit format than another?

Models differ in how well they follow strict output rules. A format that matches how a model was trained, such as unified diffs for some models, produces fewer broken edits and less lazy output, where the model writes "rest of code unchanged". Aider's model settings pick the format per model, and you can override it when a model underperforms.

## 106: How does Aider apply a search and replace block?

Aider looks for the search text in the file. If it finds an exact match, it replaces the text with the replace block. If the match fails, it tries more flexible matching, for example ignoring whitespace differences, before it reports the edit as failed. This is why the file on disk must match the version the model saw.

## 107: How does Aider count and display the cost of a session?

Aider keeps a table of token prices for each model and multiplies it by the input and output tokens from each response. Cached tokens are counted at their own rate when the provider reports them. The totals are estimates, so check your provider's billing page for the real number.

## 108: What is the weak model used for, and why is it separate?

The weak model handles small, background tasks such as writing a commit message and summarizing older chat history. These tasks do not need the strongest model, so using a cheaper one saves money without hurting the code changes. Separating the roles also keeps the main model's context free from summary chatter.

## 109: How does prompt caching change the cost of a long session?

With caching, the provider stores the start of the prompt, such as the system prompt and the read-only files, and charges less to read it again on the next turn. Aider orders the prompt so the stable parts come first, which makes cache hits more likely. A session that keeps changing the early parts of the prompt gets fewer cache hits.

## 110: How does Aider handle a context window that is too small for the task?

Aider warns you when the prompt is near or above the model's limit. You can reduce the repo map, drop files, summarize the chat or pick a model with a larger context window. Adding the whole project to the chat is the most common cause, so the fix is usually to add fewer files.

## 111: Why does Aider use text-based edit formats instead of native tool calls for edits?

Text formats work with a wide range of models and providers, including local ones that do not support tool calling well. They also let Aider check and apply each edit itself, and they keep the diff readable in the chat. The trade-off is that Aider has to parse model output, so the parser must be robust.

## 112: How does the editor model get the architect's plan?

The architect's reply is passed to the editor as the instruction for the change, along with the editable files. The editor only sees the plan and the files, not the full planning chat. This keeps the editor's prompt short, but a vague plan leads to a vague edit.

## 113: How would you keep token use low in a large monorepo with 500 files?

Start Aider in the package folder with `--subtree-only`, add only the files the task touches, and keep `--map-tokens` at a modest value. Put generated and vendored folders in `.aiderignore`, and use `/drop` to remove files once the task moves on. Check `/tokens` to see where the budget goes.

## 114: How do you recover when an Aider commit breaks a shared branch?

Do not force-push. Find the bad commit with `git log`, then revert it with `git revert <commit>` so the history stays intact. If the work is on a local branch that nobody else has, you can reset it, but only after you confirm that no other commit depends on it.

## 115: How do you keep API keys out of the model's context?

Aider sends the files you add to the model, so a `.env` file that holds secrets must not be in the chat or in the repo map. Add it to `.aiderignore` and `.gitignore`, and load keys from the environment or a secret store. Never paste a key into the chat, because the chat history file can keep it.

## 116: What should a company check before it sends code to a hosted model through Aider?

Check the provider's data policy for training and retention, whether the contract covers your data, and where the data is stored. Limit what is sent by using `.aiderignore` and read-only files. For code that cannot leave your network, run a local model through a server such as Ollama.

## 117: What is the risk of running with --yes-always on a shared machine?

With `--yes-always`, the model can trigger runs of configured commands and file creation without a pause. If a test or lint command has side effects, such as deleting files or calling a live API, those effects happen without review. Use it only in a sandboxed job with narrow commands.

## 118: How does --watch-files work internally?

Aider watches the project folder for file changes. When a changed file has a new comment with the `AI!` or `AI?` marker, Aider reads the comment as a request and adds the file to the chat. This keeps the editor as the place where you write the instruction, while Aider does the work in the background.

## 119: How does Aider's own benchmark help a team choose a model?

Aider's repository includes a benchmark harness that runs models on a set of coding exercises and records the pass rate and the edit format errors. It shows how a model handles real edits, not just how it answers quiz questions. Teams can run a similar test on their own code base before they pick a default model.

## 120: How do you evaluate a new model for use with Aider?

Pick a few real tasks from your backlog, run each one with the same files and the same prompt, and record the number of retries, the time, the cost and whether the tests pass. Run the same tasks with the current model as a baseline. Choose the model only when it wins on your tasks, not on a public leaderboard alone.

## 121: What goes wrong when two Aider sessions run in the same repository?

Both sessions can edit the same file, and git may end up with commits that mix two unrelated changes. One session's `/undo` can revert the other session's work. Run one session per branch or use separate worktrees, so each task has its own working copy.

## 122: Why should you avoid giving Aider generated files or lockfiles?

Generated files are rebuilt by a tool, so a manual edit is lost the next time the tool runs. Lockfiles hold exact versions, and a model edit can break the dependency graph. Put them in `.aiderignore`, change them with the package manager, and let Aider edit only the source files.

## 123: What is the trade-off of committing every edit by default?

Each edit becomes a separate, revertible commit, which makes review and rollback easy. The cost is a noisy history, which some teams squash before merging. You can disable auto-commits and commit once per task, but then `/undo` and step-by-step review get harder.

## 124: How do you review a large change that Aider made across many files?

Review the commits one by one with `git log -p` or `git show`, and run the full test suite and the linter. Check for changes the model made outside the task, such as renamed exports or edited configs. Ask a second person to review it, and treat the model's summary as a claim to check, not as proof.

## 125: How do you migrate a JavaScript project to TypeScript with Aider?

Migrate in small batches, for example one folder at a time, and set a test and lint command so each batch is checked. Add the shared type files as read-only context, and start with leaf modules that have no imports from unmigrated code. Keep each batch as its own commit, so a bad batch is easy to revert.

## 126: How do you debug a case where Aider ignores a file you added?

Check `/ls` to confirm the file is in the chat, then check `.aiderignore` for a pattern that excludes it. Look at the repo map with `/map` to see whether the file is listed. If the file is outside the subtree you started in, restart Aider from a higher folder or add the file by its full path.

## 127: What does a healthy workflow look like for a team that uses Aider every day?

Commit a shared `.aider.conf.yml` with the model, the test command and the read-only docs. Keep the API keys in each person's environment and out of git. Agree on a review step for every Aider commit, and record in the team's guide which tasks suit Aider and which need a human first.

## 128: How does Aider compare with autonomous coding agents?

Aider is a step-by-step tool where you choose the files and review each commit. Autonomous agents run longer loops with more tools on their own. Aider's explicit file set and git history make its changes easy to audit, while agents can cover more ground with less direct control.

## 129: How do you handle a model that breaks the tests and then rewrites them?

Pass the test command and make the test files read-only, so the model cannot edit them. Review any change to test files in the diff, since a model may weaken an assertion to make the suite pass. Treat a green run as correct only when the tests were not changed in the same task.

## 130: What happens to Aider's repo map in a repository with many languages?

Aider supports the languages that have tree-sitter grammars and tag queries. A language without support is still listed by file name, but its symbols are missing from the map. The model then depends more on the files you add by hand, so check the map for the languages in your repository.

## 131: How do you add support for a new language to the repo map?

You add a tree-sitter grammar for the language and write the tag queries that mark definitions and references. Aider then parses files of that type and includes their symbols in the ranking. Test the change on a real repository, since a weak query gives a map with missing or noisy symbols.

## 132: Why does the first run in a large repository feel slow?

Aider parses every source file to build the tags cache, which takes time on the first run. Later runs are faster, because only changed files are parsed again. For very large repos, set `--map-refresh manual` or reduce the map size to keep each turn responsive.

## 133: How does the --map-tokens setting interact with the context window?

The repo map takes a share of the prompt on every request, along with the chat files, the history and the reply. A large map leaves less room for the files you are editing, which can cause the model to miss details. Pick a map size that leaves room for the task, and check `/tokens` after you change it.

## 134: How do you design a safe default configuration for a team?

Set the model, the edit format if needed, the test and lint commands and the read-only conventions in a shared config file. Leave auto-commits on so every change is revertible, and do not set `--yes-always` for interactive use. Put secrets in the environment and document the review step.

## 135: How do you handle an edit that is correct but not in the style you want?

Add the style rule to the conventions file and ask for the change again, so the model sees the rule in the next request. For rules that a tool can check, add a lint command that catches the problem, since Aider sends lint errors back to the model. Keep the fix in its own commit so it is easy to review.

## 136: What are the compliance points for attribution in commits?

The author name and the commit message can record that an AI tool made the change, which helps with audit trails and licence reviews. Check your company's policy on AI-written code, and use the attribution flags to match it. Some teams prefer no attribution, so agree on the rule before you start.

## 137: What is the risk of an edit that changes a file the task did not mention?

The model may rename a function or change an import, which breaks code that depends on it. Aider only edits files in the chat, but a file in the chat can be large and the model may change parts you did not ask for. Review the diff for changes outside the task and revert them before you commit.

## 138: How do you handle a model that keeps returning very long replies?

Long replies cost money and slow the loop. Ask the model to return only the edits, use a narrower task, or use an edit format that returns less text. If the model still rambles, switch to a model that follows output rules better.

## 139: Why is a clear plan important before you ask for a large change?

A vague request gives the model room to make assumptions, and each wrong guess becomes a commit to review and fix. A short plan with the files, the expected behaviour and the tests to run gives the model a clear target. Using `/ask` first is a cheap way to check the plan.

## 140: How do you handle a task that needs data from a live service?

Aider cannot call your live service on its own, so give it the response shape as a file or paste a sample with `/paste`. Add the sample as a read-only file, and mock the service in the tests. Keep secrets out of the sample, since it goes to the model.

## 141: What breaks when a provider renames a model?

Your `--model` value or alias may stop working, and the request fails with a model not found error. Check `--list-models` for the new name, update the config file or model alias, and rerun the task. Pin the model name in the team's config to make the change visible in review.

## 142: How do you recover when the context window overflows mid-task?

Stop the session and check `/tokens` to find the largest part of the prompt. Drop files you no longer need, reduce the repo map or use `/clear` to clear the old history. Then restart with `--restore-chat-history` only if the old messages are still needed.

## 143: How should you measure whether Aider saves time for your team?

Track the time from task start to merged commit, the number of review rounds, the number of failed edits and the cost per task. Compare the same kinds of tasks with and without Aider, not just the easiest ones. Review the numbers each month, since model changes can shift the results.

## 144: What information does the chat history file expose?

The `.aider.chat.history.md` file holds the messages, the replies and the commands from the session. It does not hold secrets if you keep keys out of the chat, but it does hold any code you pasted or added. Treat it like a log file: keep it local, out of git and out of shared folders.

## 145: What is the risk of pasting an error log that contains tokens or personal data?

The log is sent to the model with the request, so any secret or personal data in it leaves your machine. Remove tokens, cookies and user data from the log before you paste it. Use a sanitized sample when you ask for help.

## 146: How do you reproduce an Aider session for a bug report?

Save the session with `/save`, record the Aider version and the model name, and note the config file and the commands you ran. Include the git commit that the session started from. A reviewer can then rerun the same steps, although the model's replies may still differ.

## 147: How does the --restore-chat-history option affect reproducibility?

Restoring the chat puts the old messages back into the prompt, so the next reply depends on them. That is useful for continuing work, but it means the same new request can give a different answer in a fresh session. Start a fresh session when you need a clean, repeatable result.

## 148: What should you do when you edit a file in your editor while Aider is running?

Save your edits and commit them before you ask Aider for more changes, so the two sets of changes do not mix. Aider reads the file from disk for each request, but a model reply written against an older version can fail to apply. Add the file again with `/add` if the edit fails.

## 149: How do you audit what the model saw and changed in a session?

Use the chat history file to see the requests and replies, `git log -p` to see the committed changes and `/tokens` to see the size of the prompt. Together they show what files went to the model and what it did with them. Keep these records with the pull request so a reviewer can check the work.

## 150: How would you introduce Aider to a team that has never used it?

Start with a small pilot on low-risk tasks, such as tests, docs and small bug fixes. Set a shared config, a review rule and a list of files the tool must not touch, such as secrets and lockfiles. Measure the results over a few weeks, then decide which tasks the team should give to Aider by default.
