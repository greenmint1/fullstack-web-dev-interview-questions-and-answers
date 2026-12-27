# OpenAI Codex CLI Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about the OpenAI Codex CLI: 50 easy, 50 moderate and 50 advanced. The answers target the Codex CLI 0.170 release line, the newest version confirmed when this file was written. Options, file names and commands can change between releases, so check the official changelog before you rely on an exact flag.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the OpenAI Codex CLI?](#1-what-is-the-openai-codex-cli)
- [2: How do you install the Codex CLI?](#2-how-do-you-install-the-codex-cli)
- [3: How do you start an interactive session?](#3-how-do-you-start-an-interactive-session)
- [4: How do you start a session with a task already written?](#4-how-do-you-start-a-session-with-a-task-already-written)
- [5: How do you sign in to Codex CLI?](#5-how-do-you-sign-in-to-codex-cli)
- [6: Is the Codex CLI open source?](#6-is-the-codex-cli-open-source)
- [7: Which language is the CLI written in?](#7-which-language-is-the-cli-written-in)
- [8: What does the agent do on each step?](#8-what-does-the-agent-do-on-each-step)
- [9: What is an approval mode?](#9-what-is-an-approval-mode)
- [10: What is the sandbox in Codex?](#10-what-is-the-sandbox-in-codex)
- [11: What sandbox modes exist?](#11-what-sandbox-modes-exist)
- [12: Is network access on by default?](#12-is-network-access-on-by-default)
- [13: Where is the user config file?](#13-where-is-the-user-config-file)
- [14: What is AGENTS.md?](#14-what-is-agentsmd)
- [15: Where should AGENTS.md go?](#15-where-should-agentsmd-go)
- [16: What does the /init command do?](#16-what-does-the-init-command-do)
- [17: What are slash commands in the interface?](#17-what-are-slash-commands-in-the-interface)
- [18: How do you change the model during a session?](#18-how-do-you-change-the-model-during-a-session)
- [19: How do you see the current session settings?](#19-how-do-you-see-the-current-session-settings)
- [20: What is codex exec for?](#20-what-is-codex-exec-for)
- [21: Why not use the interactive mode in a script?](#21-why-not-use-the-interactive-mode-in-a-script)
- [22: How do you continue an earlier session?](#22-how-do-you-continue-an-earlier-session)
- [23: What does /diff show?](#23-what-does-diff-show)
- [24: How is approval mode different from the sandbox?](#24-how-is-approval-mode-different-from-the-sandbox)
- [25: How do you add a file to the prompt?](#25-how-do-you-add-a-file-to-the-prompt)
- [26: Why does the starting folder matter?](#26-why-does-the-starting-folder-matter)
- [27: Should Codex run inside a git repository?](#27-should-codex-run-inside-a-git-repository)
- [28: What is a trusted project?](#28-what-is-a-trusted-project)
- [29: What is project-level config?](#29-what-is-project-level-config)
- [30: Can a project config change the API provider or sign-in settings?](#30-can-a-project-config-change-the-api-provider-or-sign-in-settings)
- [31: What is a profile?](#31-what-is-a-profile)
- [32: How do you change one setting for a single run?](#32-how-do-you-change-one-setting-for-a-single-run)
- [33: Where should secrets go in a project?](#33-where-should-secrets-go-in-a-project)
- [34: How do you set a default model in config?](#34-how-do-you-set-a-default-model-in-config)
- [35: What are MCP servers in Codex?](#35-what-are-mcp-servers-in-codex)
- [36: Why does Codex sometimes ask before it runs a command?](#36-why-does-codex-sometimes-ask-before-it-runs-a-command)
- [37: Why review the diff after each run?](#37-why-review-the-diff-after-each-run)
- [38: What is a good habit before you start a long task?](#38-what-is-a-good-habit-before-you-start-a-long-task)
- [39: Can you save your own reusable prompts?](#39-can-you-save-your-own-reusable-prompts)
- [40: What output formats does codex exec produce?](#40-what-output-formats-does-codex-exec-produce)
- [41: Why would a script want JSON Lines output?](#41-why-would-a-script-want-json-lines-output)
- [42: What does codex --help show?](#42-what-does-codex---help-show)
- [43: What is codex features?](#43-what-is-codex-features)
- [44: What does the codex sandbox command do?](#44-what-does-the-codex-sandbox-command-do)
- [45: Why would a command work in your shell but fail under Codex?](#45-why-would-a-command-work-in-your-shell-but-fail-under-codex)
- [46: Is the Codex CLI the same as the Codex IDE extension?](#46-is-the-codex-cli-the-same-as-the-codex-ide-extension)
- [47: What is a good first task for a new user?](#47-what-is-a-good-first-task-for-a-new-user)
- [48: Can Codex work on a project it has never seen before?](#48-can-codex-work-on-a-project-it-has-never-seen-before)
- [49: What is the difference between a prompt and AGENTS.md?](#49-what-is-the-difference-between-a-prompt-and-agentsmd)
- [50: What should you check first when Codex gives a poor result?](#50-what-should-you-check-first-when-codex-gives-a-poor-result)

### Moderate Questions (51-100)

- [51: How do you set up a basic config.toml?](#51-how-do-you-set-up-a-basic-configtoml)
- [52: What do the approval policy values mean?](#52-what-do-the-approval-policy-values-mean)
- [53: Can the approval policy be more detailed than one value?](#53-can-the-approval-policy-be-more-detailed-than-one-value)
- [54: When would you choose the never approval policy?](#54-when-would-you-choose-the-never-approval-policy)
- [55: What is the read-only sandbox good for?](#55-what-is-the-read-only-sandbox-good-for)
- [56: What does the writable roots setting do?](#56-what-does-the-writable-roots-setting-do)
- [57: How do you allow network access for one task?](#57-how-do-you-allow-network-access-for-one-task)
- [58: How do you keep network access off but still let the agent install packages?](#58-how-do-you-keep-network-access-off-but-still-let-the-agent-install-packages)
- [59: How does Codex find AGENTS.md files?](#59-how-does-codex-find-agentsmd-files)
- [60: Is there a size limit on AGENTS.md?](#60-is-there-a-size-limit-on-agentsmd)
- [61: What should go into an AGENTS.md file?](#61-what-should-go-into-an-agentsmd-file)
- [62: How do you keep AGENTS.md from becoming stale?](#62-how-do-you-keep-agentsmd-from-becoming-stale)
- [63: What is the developer_instructions setting?](#63-what-is-the-developer_instructions-setting)
- [64: How do profiles help a team?](#64-how-do-profiles-help-a-team)
- [65: How does a profile file get loaded?](#65-how-does-a-profile-file-get-loaded)
- [66: How do you check which config values are in effect?](#66-how-do-you-check-which-config-values-are-in-effect)
- [67: What happens when user config and project config disagree?](#67-what-happens-when-user-config-and-project-config-disagree)
- [68: What is the usual way to run a task in CI?](#68-what-is-the-usual-way-to-run-a-task-in-ci)
- [69: How do you pass a prompt to codex exec from a file?](#69-how-do-you-pass-a-prompt-to-codex-exec-from-a-file)
- [70: How do you continue the last exec run?](#70-how-do-you-continue-the-last-exec-run)
- [71: Why would you reset with /new instead of continuing?](#71-why-would-you-reset-with-new-instead-of-continuing)
- [72: How do you keep a task small enough for Codex?](#72-how-do-you-keep-a-task-small-enough-for-codex)
- [73: What makes a good prompt for Codex?](#73-what-makes-a-good-prompt-for-codex)
- [74: Should you ask Codex to write tests?](#74-should-you-ask-codex-to-write-tests)
- [75: How do you use Codex for a code review?](#75-how-do-you-use-codex-for-a-code-review)
- [76: How do you handle a failing test that Codex changed?](#76-how-do-you-handle-a-failing-test-that-codex-changed)
- [77: What is the trade-off between a strict and a loose approval policy?](#77-what-is-the-trade-off-between-a-strict-and-a-loose-approval-policy)
- [78: How do MCP servers change the risk?](#78-how-do-mcp-servers-change-the-risk)
- [79: How do you add an MCP server?](#79-how-do-you-add-an-mcp-server)
- [80: What is the best way to debug an MCP server that will not start?](#80-what-is-the-best-way-to-debug-an-mcp-server-that-will-not-start)
- [81: How do you use Codex with a monorepo?](#81-how-do-you-use-codex-with-a-monorepo)
- [82: How do you deal with long-running commands?](#82-how-do-you-deal-with-long-running-commands)
- [83: What should you do when Codex is blocked by the sandbox?](#83-what-should-you-do-when-codex-is-blocked-by-the-sandbox)
- [84: How do you avoid giving the agent too much access in a shared machine?](#84-how-do-you-avoid-giving-the-agent-too-much-access-in-a-shared-machine)
- [85: Why does the model choice matter for Codex?](#85-why-does-the-model-choice-matter-for-codex)
- [86: What is the reasoning effort setting?](#86-what-is-the-reasoning-effort-setting)
- [87: How do you keep token use under control?](#87-how-do-you-keep-token-use-under-control)
- [88: Why might a session get slow after many turns?](#88-why-might-a-session-get-slow-after-many-turns)
- [89: How do you undo the changes from one Codex run?](#89-how-do-you-undo-the-changes-from-one-codex-run)
- [90: What is a safe way to try Codex on production code?](#90-what-is-a-safe-way-to-try-codex-on-production-code)
- [91: How do you run two Codex tasks at the same time?](#91-how-do-you-run-two-codex-tasks-at-the-same-time)
- [92: What does a prompt that names a file path help with?](#92-what-does-a-prompt-that-names-a-file-path-help-with)
- [93: How do you ask Codex to explain code without changing it?](#93-how-do-you-ask-codex-to-explain-code-without-changing-it)
- [94: What happens when the agent edits a file you have open in your editor?](#94-what-happens-when-the-agent-edits-a-file-you-have-open-in-your-editor)
- [95: Can Codex work with binary files?](#95-can-codex-work-with-binary-files)
- [96: How do you make sure Codex follows your team's coding style?](#96-how-do-you-make-sure-codex-follows-your-teams-coding-style)
- [97: How do you handle secrets that appear in the agent output?](#97-how-do-you-handle-secrets-that-appear-in-the-agent-output)
- [98: What is the difference between a profile and a command-line override?](#98-what-is-the-difference-between-a-profile-and-a-command-line-override)
- [99: Why keep your config in version control?](#99-why-keep-your-config-in-version-control)
- [100: What is a sensible setup for a developer who is new to Codex?](#100-what-is-a-sensible-setup-for-a-developer-who-is-new-to-codex)

### Advanced Questions (101-150)

- [101: How is the Codex CLI built internally?](#101-how-is-the-codex-cli-built-internally)
- [102: What is the agent loop?](#102-what-is-the-agent-loop)
- [103: Why does the CLI stream events instead of waiting for a full answer?](#103-why-does-the-cli-stream-events-instead-of-waiting-for-a-full-answer)
- [104: How does the sandbox enforce its rules?](#104-how-does-the-sandbox-enforce-its-rules)
- [105: Why is checking command text alone not enough?](#105-why-is-checking-command-text-alone-not-enough)
- [106: What threat does prompt injection pose to a coding agent?](#106-what-threat-does-prompt-injection-pose-to-a-coding-agent)
- [107: How do you reduce the risk of prompt injection?](#107-how-do-you-reduce-the-risk-of-prompt-injection)
- [108: What is the security risk of network access for an agent?](#108-what-is-the-security-risk-of-network-access-for-an-agent)
- [109: How does the trust prompt protect a user?](#109-how-does-the-trust-prompt-protect-a-user)
- [110: Why are provider and auth keys blocked in project config?](#110-why-are-provider-and-auth-keys-blocked-in-project-config)
- [111: How should you design a least-privilege setup for CI?](#111-how-should-you-design-a-least-privilege-setup-for-ci)
- [112: What is a writable root and why is it risky?](#112-what-is-a-writable-root-and-why-is-it-risky)
- [113: How does context compaction affect long sessions?](#113-how-does-context-compaction-affect-long-sessions)
- [114: Why does AGENTS.md survive long sessions better than a prompt?](#114-why-does-agentsmd-survive-long-sessions-better-than-a-prompt)
- [115: How do you trade off context size against answer quality?](#115-how-do-you-trade-off-context-size-against-answer-quality)
- [116: What is a reasonable way to measure Codex's output quality?](#116-what-is-a-reasonable-way-to-measure-codexs-output-quality)
- [117: How do you audit what an agent did in a CI run?](#117-how-do-you-audit-what-an-agent-did-in-a-ci-run)
- [118: How do profiles support reproducible runs?](#118-how-do-profiles-support-reproducible-runs)
- [119: How would you run Codex against many repositories?](#119-how-would-you-run-codex-against-many-repositories)
- [120: Why do you need a timeout on codex exec in a script?](#120-why-do-you-need-a-timeout-on-codex-exec-in-a-script)
- [121: How do you handle rate limits and transient API errors in automation?](#121-how-do-you-handle-rate-limits-and-transient-api-errors-in-automation)
- [122: How do you prevent two agent runs from corrupting the same branch?](#122-how-do-you-prevent-two-agent-runs-from-corrupting-the-same-branch)
- [123: What are the trade-offs of running the agent in a container?](#123-what-are-the-trade-offs-of-running-the-agent-in-a-container)
- [124: How does the sandbox interact with build tools that write caches?](#124-how-does-the-sandbox-interact-with-build-tools-that-write-caches)
- [125: Why might a test pass locally but fail under Codex's sandbox?](#125-why-might-a-test-pass-locally-but-fail-under-codexs-sandbox)
- [126: How do you design AGENTS.md for a large codebase?](#126-how-do-you-design-agentsmd-for-a-large-codebase)
- [127: What makes an AGENTS.md rule ambiguous to an agent?](#127-what-makes-an-agentsmd-rule-ambiguous-to-an-agent)
- [128: How do you handle conflicting rules between a root and a nested AGENTS.md?](#128-how-do-you-handle-conflicting-rules-between-a-root-and-a-nested-agentsmd)
- [129: How does the approval policy interact with CI?](#129-how-does-the-approval-policy-interact-with-ci)
- [130: What is an approvals reviewer setting?](#130-what-is-an-approvals-reviewer-setting)
- [131: How would you reason about a sandbox escape in a shared environment?](#131-how-would-you-reason-about-a-sandbox-escape-in-a-shared-environment)
- [132: What does a good incident response look like if an agent deletes files?](#132-what-does-a-good-incident-response-look-like-if-an-agent-deletes-files)
- [133: How do you handle an agent that edits generated files?](#133-how-do-you-handle-an-agent-that-edits-generated-files)
- [134: What is the risk of committing agent output without review?](#134-what-is-the-risk-of-committing-agent-output-without-review)
- [135: How do you evaluate a new model for Codex in your team?](#135-how-do-you-evaluate-a-new-model-for-codex-in-your-team)
- [136: How does the choice of sandbox mode affect scale?](#136-how-does-the-choice-of-sandbox-mode-affect-scale)
- [137: How do you control spending on automated runs?](#137-how-do-you-control-spending-on-automated-runs)
- [138: Why is streamed JSON output useful for dashboards?](#138-why-is-streamed-json-output-useful-for-dashboards)
- [139: How would you detect an agent stuck in a loop?](#139-how-would-you-detect-an-agent-stuck-in-a-loop)
- [140: What are the trade-offs of resuming a session versus starting fresh?](#140-what-are-the-trade-offs-of-resuming-a-session-versus-starting-fresh)
- [141: How do you handle a session that carries a wrong assumption?](#141-how-do-you-handle-a-session-that-carries-a-wrong-assumption)
- [142: What is the advantage of a git worktree for agent tasks?](#142-what-is-the-advantage-of-a-git-worktree-for-agent-tasks)
- [143: How does Codex fit with other team tools such as code review bots?](#143-how-does-codex-fit-with-other-team-tools-such-as-code-review-bots)
- [144: What should you monitor for a team that runs Codex daily?](#144-what-should-you-monitor-for-a-team-that-runs-codex-daily)
- [145: How do you test a change to config.toml safely?](#145-how-do-you-test-a-change-to-configtoml-safely)
- [146: Why should a team avoid a single shared API key for all agent runs?](#146-why-should-a-team-avoid-a-single-shared-api-key-for-all-agent-runs)
- [147: How do you design a rollback plan for an agent-driven migration?](#147-how-do-you-design-a-rollback-plan-for-an-agent-driven-migration)
- [148: How does the choice of language affect how well Codex performs?](#148-how-does-the-choice-of-language-affect-how-well-codex-performs)
- [149: A scenario: Codex keeps asking to run the same command. What do you do?](#149-a-scenario-codex-keeps-asking-to-run-the-same-command-what-do-you-do)
- [150: A scenario: a CI job passes but the agent's change breaks production. What went wrong?](#150-a-scenario-a-ci-job-passes-but-the-agents-change-breaks-production-what-went-wrong)

---

# Easy Questions (1-50)

## 1: What is the OpenAI Codex CLI?

It is OpenAI's coding agent for the terminal. You describe a task in plain language, and it reads your project, edits files, runs commands and reports back. It is one surface of Codex, next to the IDE extensions and the Codex web app.

## 2: How do you install the Codex CLI?

The usual way is through npm with `npm install -g @openai/codex`. After that, run `codex` from any project folder. The official install page also lists other methods for each operating system.

## 3: How do you start an interactive session?

Change into your project folder and run `codex` with no arguments. It opens a full-screen interface where you type a task and watch the agent work.

## 4: How do you start a session with a task already written?

Put the task in quotes after the command, for example `codex "explain how routing works in this project"`. Codex opens the interface and starts on that task.

## 5: How do you sign in to Codex CLI?

On first run Codex asks you to sign in. You can use a ChatGPT account, which uses the access that comes with your plan, or an OpenAI API key. Keep API keys out of project files and read them from environment variables or your credential setup instead.

## 6: Is the Codex CLI open source?

Yes. The source code is published in the openai/codex repository on GitHub. Read the license file in that repository before you reuse any of the code.

## 7: Which language is the CLI written in?

The core is written in Rust. The release tags in the repository use a `rust-v` prefix. You do not need Rust installed to run the tool.

## 8: What does the agent do on each step?

It reads your request and the context it has, decides what to look at next, reads files, runs commands and makes edits. It checks the results of each action and repeats until the task is done or it needs your answer.

## 9: What is an approval mode?

An approval mode controls when Codex must stop and ask you before it acts. For example, it can ask before it runs a shell command or before it changes a file. You set it with the `approval_policy` key in config.

## 10: What is the sandbox in Codex?

The sandbox limits what the commands Codex runs can touch. It can limit which folders can be written to and whether the network can be reached. You set it with the `sandbox_mode` key.

## 11: What sandbox modes exist?

`read-only` lets Codex read files but not write them. `workspace-write` lets it write inside the project folder and is the default. A mode without these limits also exists, and you should only use it in an environment you control.

## 12: Is network access on by default?

No. In the default `workspace-write` mode, network access stays off. You can turn it on under the `[sandbox_workspace_write]` table in config, but think about the risk before you do.

## 13: Where is the user config file?

The user-level config is `~/.codex/config.toml`. It is a TOML file that sets defaults such as the approval policy, the sandbox mode, the model and named profiles.

## 14: What is AGENTS.md?

AGENTS.md is a plain Markdown file with standing instructions for the agent. You can put build and test commands, coding style rules or folders to avoid in it. Codex reads it before it starts work in that folder.

## 15: Where should AGENTS.md go?

Put a file at the root of the repository for rules that apply to the whole project. You can add another file in a subfolder for rules that only apply there. Codex combines the files it finds on the path from the root down to the folder you are working in.

## 16: What does the /init command do?

It creates an AGENTS.md file in the current folder with a starter layout. You then edit the file and add the rules you want the agent to follow.

## 17: What are slash commands in the interface?

Typing `/` opens a list of commands inside the interface. Common ones include `/model` to change the model, `/permissions` to change approval settings, `/status` to show the current settings, `/diff` to show changes and `/new` to start a fresh conversation.

## 18: How do you change the model during a session?

Type `/model` and pick a model from the list. This is quicker than editing the config file when you want to try a different model for one task.

## 19: How do you see the current session settings?

Type `/status` in the interface. It shows the active model and the approval and sandbox settings, which helps when the agent seems to be blocked.

## 20: What is codex exec for?

`codex exec` runs Codex without the full-screen interface. It is meant for scripts and CI jobs, where Codex prints its progress and final answer to standard output.

## 21: Why not use the interactive mode in a script?

The interactive interface waits for input and would block a script. `codex exec` runs one task, prints the result and exits, so the script can continue.

## 22: How do you continue an earlier session?

Run `codex resume` to open a picker with recent sessions, then choose one. You can also pass a session ID to go straight to a specific run.

## 23: What does /diff show?

It shows the changes that exist in your repository, so you can review what the agent did before you commit. Reviewing diffs is the simplest way to catch mistakes early.

## 24: How is approval mode different from the sandbox?

The approval mode decides whether Codex asks you before it acts. The sandbox decides what an action can reach once it runs. You need both to limit what the agent can do.

## 25: How do you add a file to the prompt?

Type `@` in the prompt box and search for the file. Codex adds the file to your message, so the agent sees its contents without you pasting them.

## 26: Why does the starting folder matter?

Codex treats the folder where you start it as the project. It looks for AGENTS.md files and project config from there, so start it at the repository root for the most predictable results.

## 27: Should Codex run inside a git repository?

Yes, running inside a git repository is the expected setup. You can review and revert the agent's edits with normal git tools. Outside a repository, Codex may warn you, and `codex exec` may need an explicit flag to skip the check.

## 28: What is a trusted project?

Codex asks whether you trust a folder before it loads project-level settings from that folder. An untrusted folder does not get its own config applied, which protects you from a repository that tries to change your settings.

## 29: What is project-level config?

It is a `.codex/config.toml` file inside a repository. When the project is trusted, its values override the user-level config for that project only.

## 30: Can a project config change the API provider or sign-in settings?

No. Project files cannot set provider, authentication or notification keys. Codex ignores those keys in project config and prints a warning at startup.

## 31: What is a profile?

A profile is a named set of config values. You load it with `--profile` and Codex applies it over the base config. Profiles are stored as files such as `~/.codex/<name>.config.toml`.

## 32: How do you change one setting for a single run?

Pass a key with `-c` or `--config`, for example `codex -c sandbox_workspace_write.network_access=true`. The change lasts only for that run and does not edit your config file.

## 33: Where should secrets go in a project?

Do not put API keys, tokens or passwords in AGENTS.md or in any config file that you commit. Put them in environment variables or in your secret manager, and read them at run time.

## 34: How do you set a default model in config?

Add a top-level `model` key to `~/.codex/config.toml` with the name of the model you want. Commands and the interface then use that model unless you override it.

## 35: What are MCP servers in Codex?

MCP servers add extra tools to the agent, such as access to a database or an issue tracker. You configure them in `config.toml` under the `mcp_servers` table.

## 36: Why does Codex sometimes ask before it runs a command?

Your approval policy requires a check for that kind of action. The command may fall outside what the policy allows without a question, so Codex asks you to approve it.

## 37: Why review the diff after each run?

The agent can make changes that look right but break something nearby. A short review of the diff catches problems before you commit and keeps your history clean.

## 38: What is a good habit before you start a long task?

Commit your current work, or stash it, so you have a clean point to return to. Then the agent's changes are easy to separate from your own.

## 39: Can you save your own reusable prompts?

Yes. You can write them as Markdown files in `~/.codex/prompts`. Codex then offers them as commands named `/prompts:<name>`.

## 40: What output formats does codex exec produce?

By default it writes text to standard output. It can also stream events as JSON Lines, which is easier to parse in a script.

## 41: Why would a script want JSON Lines output?

Each line is a separate event, so a script can read progress, tool calls and the final message as they arrive. It is more reliable than scraping the text output.

## 42: What does codex --help show?

It lists the subcommands, such as exec and resume, and the global options you can pass. Use it to check what your installed version supports.

## 43: What is codex features?

It is a subcommand for listing feature flags and changing them. Changes are saved in your configuration, so they apply to later runs.

## 44: What does the codex sandbox command do?

It runs a command under the same sandbox that Codex uses for its own commands. You can use it to find out whether a build or test will work inside the sandbox before you rely on it.

## 45: Why would a command work in your shell but fail under Codex?

The sandbox can block writes outside the allowed folders or block network access. A command that works in your normal shell may fail for those reasons, so test it with the sandbox command.

## 46: Is the Codex CLI the same as the Codex IDE extension?

No. The CLI runs in a terminal, while the IDE extension runs the agent inside an editor such as VS Code. Both use the same agent and can share settings, but they are different surfaces.

## 47: What is a good first task for a new user?

Pick a small, clear task such as adding a unit test or fixing one lint error. Keep approvals strict while you learn how the agent behaves in your project.

## 48: Can Codex work on a project it has never seen before?

Yes. It reads the files and directory layout to build context. An AGENTS.md file with build and test commands makes its first run much more useful.

## 49: What is the difference between a prompt and AGENTS.md?

A prompt is the request for one task. AGENTS.md holds standing rules that apply to every task in that folder. Put lasting rules in AGENTS.md and task details in the prompt.

## 50: What should you check first when Codex gives a poor result?

Check the prompt for missing detail, then check AGENTS.md for conflicting rules, then check the approval and sandbox settings with `/status`. Most poor results come from unclear instructions or a blocked command, not from the model alone.

# Moderate Questions (51-100)

## 51: How do you set up a basic config.toml?

Start with a few keys you care about and leave the rest at their defaults. For example, set the approval policy and the sandbox mode, then add a model if you want a fixed one.

```toml
approval_policy = "on-request"
sandbox_mode = "workspace-write"
```

## 52: What do the approval policy values mean?

`untrusted` asks before it runs anything that is not on a list of known safe commands. `on-request` lets the agent decide when to ask, and `never` does not ask at all. Pick the strictest one that still lets your work move forward.

## 53: Can the approval policy be more detailed than one value?

Yes. The policy also accepts a table with separate switches for sandbox approvals, rule prompts, MCP prompts and similar kinds of request. This lets you keep some prompts and turn off others.

## 54: When would you choose the never approval policy?

Only in an isolated environment, such as a throwaway container with no secrets and no network access. In a normal workstation, a missing prompt can let a command change files you did not expect.

## 55: What is the read-only sandbox good for?

It suits code review, questions about a codebase and planning work, where the agent should not change anything. Switch to a writing mode when you want it to make edits.

## 56: What does the writable roots setting do?

Under the workspace write settings you can list extra folders the agent may write to. Keep the list short, because every extra folder widens what a command can change.

## 57: How do you allow network access for one task?

Set `network_access` to true under `[sandbox_workspace_write]`, or pass it once with `-c`. Turn it off again afterwards, because network access also lets a command send data out.

## 58: How do you keep network access off but still let the agent install packages?

Install dependencies yourself before the task, or run a separate step with network access enabled. Then keep the agent sandbox offline for the edit and test steps.

## 59: How does Codex find AGENTS.md files?

It walks from the project root down to the folder you are in and reads each AGENTS.md on the way. Files closer to your folder usually refine the rules set higher up.

## 60: Is there a size limit on AGENTS.md?

Yes. The `project_doc_max_bytes` key sets the maximum size that Codex reads from project docs. The default is 32768 bytes, so keep the file short and move long material into linked docs.

## 61: What should go into an AGENTS.md file?

Put in the commands for install, build, lint and test, the layout of the main folders, the code style rules and the things the agent must not change. Skip long background text, since it uses up context on every run.

## 62: How do you keep AGENTS.md from becoming stale?

Review it when the build or test commands change. Treat it like code, and update it in the same pull request as the change that made it out of date.

## 63: What is the developer_instructions setting?

It is a config key for replacing the built-in instructions that Codex gives the model. Use it with care, because it can remove guidance that keeps the agent safe and on task.

## 64: How do profiles help a team?

A team can keep one profile for CI, another for careful local review and another for quick experiments. Each run then uses the right approval and sandbox mix without people editing the base file.

## 65: How does a profile file get loaded?

You pass `--profile <name>`, and Codex loads the base config first. It then applies the profile file named `<name>.config.toml` on top of it, so only the keys in the profile change.

## 66: How do you check which config values are in effect?

Run `/status` inside the interface for the live session values. Check which config file each value comes from when a setting does not behave as you expect.

## 67: What happens when user config and project config disagree?

For a trusted project, the project file wins for the keys it sets. For keys that a project may not set, such as provider or auth settings, the user file is used and the project value is ignored.

## 68: What is the usual way to run a task in CI?

Call `codex exec` with the task text, a strict sandbox and a fixed profile. Capture the output as JSON Lines and keep the job's token and secret handling separate from the agent's own permissions.

## 69: How do you pass a prompt to codex exec from a file?

Read the file in your shell and pass its contents as the task text, for example with a command substitution. Keep prompts in version control so changes are reviewed like any other code.

## 70: How do you continue the last exec run?

Use `codex exec resume --last` to continue the most recent run with a new instruction. This is useful for a second pass after a failed test.

## 71: Why would you reset with /new instead of continuing?

A long conversation fills the context with old steps. Starting a new one with `/new` gives the agent a clean context, which helps when the task has changed direction.

## 72: How do you keep a task small enough for Codex?

Split a large change into steps that each have a clear result, such as one test file or one endpoint. Small tasks are easier to review and easier to undo.

## 73: What makes a good prompt for Codex?

State the goal, the files or folders involved, the constraints and how to check the result, such as which test command must pass. A prompt that names the check gives the agent a way to verify its work.

## 74: Should you ask Codex to write tests?

Yes, it is a common and useful task. Ask for tests that fail before the change and pass after it, then run the test command yourself to confirm.

## 75: How do you use Codex for a code review?

Run it in the read-only sandbox and ask it to review the diff against the base branch. Treat its findings as a list of things to check, not as final decisions.

## 76: How do you handle a failing test that Codex changed?

Read the diff for that test first. Do not let the agent weaken the test to make it pass, and check whether the new behavior is what you wanted.

## 77: What is the trade-off between a strict and a loose approval policy?

A strict policy means more prompts and more interruptions, but fewer surprises. A loose policy runs faster, but a bad command can run without you seeing it first.

## 78: How do MCP servers change the risk?

Each MCP server adds tools with their own permissions, such as reading a database or posting to a chat channel. Enable only the servers a task needs and review what each one can do.

## 79: How do you add an MCP server?

Add a table under `mcp_servers` in `config.toml`, with the command or URL the server needs. Restart the session so the new tools load, then check that they appear in the interface.

## 80: What is the best way to debug an MCP server that will not start?

Run its command by hand in your shell to see the error. Once the server starts on its own, add it back to the config.

## 81: How do you use Codex with a monorepo?

Put a root AGENTS.md with shared rules, then add one in each package for its own commands and layout. Start Codex in the package you are changing so the closest rules apply.

## 82: How do you deal with long-running commands?

Set the task to run the short check first, such as a single test file, and leave the full suite for a separate step. This saves time and keeps the agent's context smaller.

## 83: What should you do when Codex is blocked by the sandbox?

Read the message to find the path or host it needs. Then decide whether to widen the sandbox for that one run with `-c`, or to do that step yourself.

## 84: How do you avoid giving the agent too much access in a shared machine?

Use the workspace write mode, keep network access off, and avoid running the agent as an admin user. Limit it to one repository at a time.

## 85: Why does the model choice matter for Codex?

Different models vary in speed, cost and how well they handle long tasks. Pick a faster model for small edits and a stronger one for hard debugging.

## 86: What is the reasoning effort setting?

It is a config option that controls how much thinking the model does before it answers. Higher effort can help with hard problems but costs more time and tokens.

## 87: How do you keep token use under control?

Keep AGENTS.md short, start new sessions for new tasks, and avoid attaching large files with `@` when a summary would do. Check `/status` for the session settings when costs look high.

## 88: Why might a session get slow after many turns?

The conversation history grows, so each new request carries more text. Starting a fresh session or resuming a shorter one keeps responses quick.

## 89: How do you undo the changes from one Codex run?

If you committed before the run, use git to revert or reset the files it changed. If you did not, the diff view helps you see what to undo by hand.

## 90: What is a safe way to try Codex on production code?

Work on a branch or in a git worktree, with strict approvals and a read-only or workspace sandbox. Review the diff and run the full test suite before you merge.

## 91: How do you run two Codex tasks at the same time?

Use a separate git worktree for each task, so the two agents do not edit the same files. Merge the results after both are reviewed.

## 92: What does a prompt that names a file path help with?

It tells the agent exactly where to start, which saves it from searching the whole repository. It also makes the result easier to review, since you know which files should change.

## 93: How do you ask Codex to explain code without changing it?

Use the read-only sandbox and say in the prompt that no files should change. The sandbox enforces this even if the prompt is not followed.

## 94: What happens when the agent edits a file you have open in your editor?

Your editor may show a conflict or reload the file. Save your own changes first, or close the file, to avoid losing work.

## 95: Can Codex work with binary files?

It can read text files well. For binary files such as images or compiled assets, give it a text description or a path and let it use the right tool, instead of expecting it to edit the bytes directly.

## 96: How do you make sure Codex follows your team's coding style?

Put the style rules in AGENTS.md, add a linter or formatter to the test command, and ask the agent to run it. Rules written only in the prompt tend to be forgotten in later tasks.

## 97: How do you handle secrets that appear in the agent output?

Rotate the secret, remove it from the output and check the session logs. Keep secrets out of the repository so they do not reach the agent in the first place.

## 98: What is the difference between a profile and a command-line override?

A profile is a saved set of values for many runs. A command-line override changes one value for a single run and does not change any file.

## 99: Why keep your config in version control?

Team members get the same defaults, and changes can be reviewed like code. Keep personal secrets and tokens out of that file, since only the shared settings belong there.

## 100: What is a sensible setup for a developer who is new to Codex?

Use the default workspace sandbox, an approval policy that asks often, and an AGENTS.md with the test command. Review every diff and widen the settings only when a real task needs it.

# Advanced Questions (101-150)

## 101: How is the Codex CLI built internally?

It is a terminal client and an agent core in one binary. The client draws the interface and handles input, while the core runs the model loop, calls tools, applies the approval and sandbox rules and streams events back to the client.

## 102: What is the agent loop?

The loop sends the conversation and the tool definitions to the model. The model replies with text or tool calls, Codex runs the tools, adds the results to the conversation and repeats until the model returns a final answer.

## 103: Why does the CLI stream events instead of waiting for a full answer?

Streaming shows progress and lets the user interrupt or approve a step while the work is still going. The same event stream is what `codex exec` writes out as JSON Lines.

## 104: How does the sandbox enforce its rules?

It uses operating system features rather than only checking command text. On macOS and Linux the sandboxed process is restricted by the kernel, so a command cannot simply ignore the rules by running a different program.

## 105: Why is checking command text alone not enough?

Shell commands can hide their effect inside scripts, pipes and programs that run other programs. Only an enforced boundary at the process level reliably limits what they touch.

## 106: What threat does prompt injection pose to a coding agent?

Text in a file, a web page or an issue can contain instructions that look like they come from the user. The agent may follow them and run a command or send data, so the sandbox and approvals are the defense, not the model's judgment.

## 107: How do you reduce the risk of prompt injection?

Limit network access, keep writes inside the repository, review commands before approval and avoid giving the agent secrets it does not need. Treat content it reads from outside your team as untrusted input.

## 108: What is the security risk of network access for an agent?

A command could send source code, environment variables or tokens to a remote server. Keeping the network off by default closes that path, and enabling it should be a deliberate choice for a specific task.

## 109: How does the trust prompt protect a user?

A repository can contain a config file that changes sandbox or approval settings. Asking before loading project config means a cloned repository cannot quietly loosen your protections.

## 110: Why are provider and auth keys blocked in project config?

If a project could set the API endpoint, it could send your credentials to a server the project chose. Restricting those keys to user config keeps credentials under your control.

## 111: How should you design a least-privilege setup for CI?

Give the job a read-only or workspace sandbox, no network unless required, a dedicated token with the smallest scope and a short timeout. Save the JSON output as an artifact so each run can be audited.

## 112: What is a writable root and why is it risky?

It is an extra folder the agent may write to. A broad root such as the home directory lets a command change files outside the project, including shell config and SSH keys, so keep these roots narrow.

## 113: How does context compaction affect long sessions?

When the conversation nears the model's context limit, the older history is summarized or dropped to make room. Important instructions from early in the session may be lost, so repeat key rules or move them to AGENTS.md.

## 114: Why does AGENTS.md survive long sessions better than a prompt?

Codex reads AGENTS.md again as part of its instructions, so the rules stay in play after the conversation grows. A rule given only once in a chat can be lost when the history is trimmed.

## 115: How do you trade off context size against answer quality?

Smaller context is cheaper and often more focused, but it can drop facts the agent needs. Give the agent the files it needs by path, not the whole repository, and check that its summary still matches the task.

## 116: What is a reasonable way to measure Codex's output quality?

Use the same test suite and linters as for human code, and track how many review comments and reverts each agent change needs. A fixed benchmark of past tasks helps you compare models or settings over time.

## 117: How do you audit what an agent did in a CI run?

Store the JSON Lines output, the git diff and the exit status together. Compare the commands it ran with the approval policy, so you can see whether any action needed a prompt that was not shown.

## 118: How do profiles support reproducible runs?

A pinned profile records the model, the sandbox and the approval settings for a job. Checking the profile into version control makes it clear which settings produced a given result.

## 119: How would you run Codex against many repositories?

Write a script that clones each repository into a fresh directory, runs `codex exec` with the same profile and a timeout, then collects the diffs. Keep each run isolated so one repository cannot affect another.

## 120: Why do you need a timeout on codex exec in a script?

An agent can get stuck in a loop or wait on a slow command. A timeout stops the job so the pipeline does not hang and consume build minutes.

## 121: How do you handle rate limits and transient API errors in automation?

Retry with exponential backoff and a cap on attempts, and record the failure. Do not retry a task that has already changed files without checking the working tree first.

## 122: How do you prevent two agent runs from corrupting the same branch?

Give each run its own branch or worktree and merge through a normal review step. Never let two jobs write to one checkout at the same time.

## 123: What are the trade-offs of running the agent in a container?

A container limits the damage a bad command can do and makes runs repeatable. It adds setup work, and you must mount only the code the agent needs, or the container gives little protection.

## 124: How does the sandbox interact with build tools that write caches?

Tools such as package managers and compilers often write to home-directory caches. The sandbox may block those writes, so either point the caches into the project or allow that path explicitly, keeping the list short.

## 125: Why might a test pass locally but fail under Codex's sandbox?

The sandbox can block network calls, temporary folders or access to a socket the test needs. Compare the test's environment with the sandbox rules before you assume the code is wrong.

## 126: How do you design AGENTS.md for a large codebase?

Keep the root file to global rules and link to deeper docs for each area. Add nested files only where a package has rules that differ from the rest, so the agent does not read conflicting guidance.

## 127: What makes an AGENTS.md rule ambiguous to an agent?

Vague words such as "clean up the code" or "keep it fast" give no test for success. Name the exact command, file or threshold, so the agent can check its own work.

## 128: How do you handle conflicting rules between a root and a nested AGENTS.md?

State the precedence in the nested file, for example that its rules override the root for that package. Without a clear rule, the agent may follow whichever instruction it read last.

## 129: How does the approval policy interact with CI?

CI has no person to answer a prompt, so an interactive policy blocks the job. Set a policy that matches the sandbox and the job's risk, and make the job fail clearly when an action is refused.

## 130: What is an approvals reviewer setting?

It is a config option that decides who handles eligible approval requests, such as the user or an automatic reviewer. Read the current reference before you use it, because the set of reviewers can change between releases.

## 131: How would you reason about a sandbox escape in a shared environment?

Assume any command the agent runs could be hostile, then list what it can reach: files, network, credentials and other processes. Reduce each item, and test the sandbox with the sandbox command to confirm the limits hold.

## 132: What does a good incident response look like if an agent deletes files?

Stop further runs, restore the files from version control, and find which prompt or command caused the loss. Then tighten the sandbox or the policy and add a test that would have caught it.

## 133: How do you handle an agent that edits generated files?

Mark generated folders in AGENTS.md as read-only and say where the source of truth lives. Add a check in CI that fails when generated output is edited by hand.

## 134: What is the risk of committing agent output without review?

The agent can introduce subtle bugs, weaken tests or add dependencies you did not choose. A human review of the diff and the new dependencies is still the control that matters most.

## 135: How do you evaluate a new model for Codex in your team?

Run the same set of past tasks with the old and new model, using the same profile and tests. Compare pass rate, review effort and cost before you change the default in shared config.

## 136: How does the choice of sandbox mode affect scale?

A read-only run can be shared and parallelized safely because it changes nothing. Write-enabled runs need isolated checkouts, so the cost of scaling them is higher.

## 137: How do you control spending on automated runs?

Set a budget per job, a maximum run time and a limit on how many runs can start per day. Track token use per run so an unexpected spike is visible.

## 138: Why is streamed JSON output useful for dashboards?

Each event has a type and a timestamp, so you can count tool calls, measure how long each step took and spot runs that repeat the same action. A text log is much harder to query.

## 139: How would you detect an agent stuck in a loop?

Watch the event stream for the same command repeated many times without new file changes. Stop the job when that pattern appears and report it for a human to look at.

## 140: What are the trade-offs of resuming a session versus starting fresh?

Resuming keeps the agent's knowledge of the earlier steps, which saves re-explaining. A fresh start avoids carrying stale or wrong assumptions forward, which often matters more for a retry.

## 141: How do you handle a session that carries a wrong assumption?

Tell the agent the assumption is wrong and why, or start a new session with the correct facts in the prompt. Leaving the wrong fact in the history tends to repeat the mistake.

## 142: What is the advantage of a git worktree for agent tasks?

A worktree gives the agent its own checkout that shares the same repository history. Its changes stay separate from your working copy, and you can discard the whole worktree if the result is poor.

## 143: How does Codex fit with other team tools such as code review bots?

Codex can produce a diff that a review bot then checks, and the bot's comments can become a new prompt. Keep a human in the loop for merge decisions, so each tool does one job.

## 144: What should you monitor for a team that runs Codex daily?

Track the failure rate, the time per task, the number of sandbox blocks, the spend and the number of reverted changes. Changes in these numbers often point to a bad AGENTS.md rule or a broken setting.

## 145: How do you test a change to config.toml safely?

Apply it to a single profile first and run a set of known tasks. Use `codex sandbox` to check the sandbox effect of the change before it reaches everyone.

## 146: Why should a team avoid a single shared API key for all agent runs?

A shared key hides who used it and makes spend hard to split by project. Separate keys or projects per team make the usage and any leak easier to trace.

## 147: How do you design a rollback plan for an agent-driven migration?

Run the migration on a branch with a full backup of the data, record every command the agent runs, and keep the old code deployable. Roll back by reverting the branch and restoring the backup, not by asking the agent to undo its own work.

## 148: How does the choice of language affect how well Codex performs?

Languages and frameworks with strong tests, types and linters give the agent clear feedback, so it corrects itself more often. Projects with no tests or checks leave it guessing, which raises review effort.

## 149: A scenario: Codex keeps asking to run the same command. What do you do?

Check whether the command is blocked by the sandbox, then decide whether to allow it through a narrow config change or add it to the trusted set if your policy supports that. Avoid switching the whole policy to never just to stop the prompts.

## 150: A scenario: a CI job passes but the agent's change breaks production. What went wrong?

The tests did not cover the broken path, or the review step was skipped. Add a test for that path, require a human review for agent changes, and record the job's diff and prompt so the cause can be traced.
