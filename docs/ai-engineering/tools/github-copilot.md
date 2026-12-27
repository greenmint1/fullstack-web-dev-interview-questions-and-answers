# GitHub Copilot Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about GitHub Copilot: 50 easy, 50 moderate and 50 advanced. The answers describe Copilot as it works in late 2026, across VS Code, the Copilot CLI, the Copilot cloud agent and github.com. The product changes often, so the answers avoid pinning a single release number and point to the official docs for exact settings.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is GitHub Copilot?](#1-what-is-github-copilot)
- [2: How does GitHub Copilot produce a suggestion?](#2-how-does-github-copilot-produce-a-suggestion)
- [3: Which editors and environments support Copilot?](#3-which-editors-and-environments-support-copilot)
- [4: What are inline suggestions, also called ghost text?](#4-what-are-inline-suggestions-also-called-ghost-text)
- [5: How do you accept, reject or cycle through a suggestion in VS Code?](#5-how-do-you-accept-reject-or-cycle-through-a-suggestion-in-vs-code)
- [6: What is Copilot Chat?](#6-what-is-copilot-chat)
- [7: What is inline chat?](#7-what-is-inline-chat)
- [8: What are slash commands in Copilot Chat?](#8-what-are-slash-commands-in-copilot-chat)
- [9: What is a chat participant such as @workspace?](#9-what-is-a-chat-participant-such-as-workspace)
- [10: What is agent mode?](#10-what-is-agent-mode)
- [11: What is the Copilot CLI?](#11-what-is-the-copilot-cli)
- [12: What is the Copilot cloud agent?](#12-what-is-the-copilot-cloud-agent)
- [13: What are the main Copilot plans?](#13-what-are-the-main-copilot-plans)
- [14: How do you sign in to Copilot in VS Code?](#14-how-do-you-sign-in-to-copilot-in-vs-code)
- [15: What is the model picker?](#15-what-is-the-model-picker)
- [16: What is a premium request?](#16-what-is-a-premium-request)
- [17: What is the copilot-instructions.md file?](#17-what-is-the-copilot-instructionsmd-file)
- [18: Where do repository custom instructions go?](#18-where-do-repository-custom-instructions-go)
- [19: What are path-specific instructions?](#19-what-are-path-specific-instructions)
- [20: What does the applyTo field do?](#20-what-does-the-applyto-field-do)
- [21: What is an AGENTS.md file?](#21-what-is-an-agentsmd-file)
- [22: What are prompt files?](#22-what-are-prompt-files)
- [23: What is Copilot code review?](#23-what-is-copilot-code-review)
- [24: What is a pull request summary from Copilot?](#24-what-is-a-pull-request-summary-from-copilot)
- [25: What is the public code filter?](#25-what-is-the-public-code-filter)
- [26: What is content exclusion?](#26-what-is-content-exclusion)
- [27: What context does Copilot use when it answers?](#27-what-context-does-copilot-use-when-it-answers)
- [28: What is the difference between code completion and chat?](#28-what-is-the-difference-between-code-completion-and-chat)
- [29: What are next edit suggestions?](#29-what-are-next-edit-suggestions)
- [30: How do you turn Copilot on or off?](#30-how-do-you-turn-copilot-on-or-off)
- [31: What does the Copilot status bar icon show?](#31-what-does-the-copilot-status-bar-icon-show)
- [32: What is an MCP server in the context of Copilot?](#32-what-is-an-mcp-server-in-the-context-of-copilot)
- [33: How do you add an MCP server in VS Code?](#33-how-do-you-add-an-mcp-server-in-vs-code)
- [34: How does Copilot on github.com differ from Copilot in the IDE?](#34-how-does-copilot-on-githubcom-differ-from-copilot-in-the-ide)
- [35: What is Copilot Autofix?](#35-what-is-copilot-autofix)
- [36: Where can you see Copilot usage data?](#36-where-can-you-see-copilot-usage-data)
- [37: Can Copilot write unit tests?](#37-can-copilot-write-unit-tests)
- [38: What makes a good prompt for Copilot?](#38-what-makes-a-good-prompt-for-copilot)
- [39: What is a context window?](#39-what-is-a-context-window)
- [40: Are Copilot suggestions always correct?](#40-are-copilot-suggestions-always-correct)
- [41: What is Copilot Edits?](#41-what-is-copilot-edits)
- [42: What was the gh copilot extension?](#42-what-was-the-gh-copilot-extension)
- [43: What is the difference between a personal plan and a business plan?](#43-what-is-the-difference-between-a-personal-plan-and-a-business-plan)
- [44: What does the /explain command do?](#44-what-does-the-explain-command-do)
- [45: What does the /fix command do?](#45-what-does-the-fix-command-do)
- [46: What does the /tests command do?](#46-what-does-the-tests-command-do)
- [47: What are the chat variables #file, #selection and #codebase?](#47-what-are-the-chat-variables-file-selection-and-codebase)
- [48: How do you open Copilot Chat in VS Code?](#48-how-do-you-open-copilot-chat-in-vs-code)
- [49: Can Copilot generate a commit message?](#49-can-copilot-generate-a-commit-message)
- [50: Should you trust Copilot with security-sensitive code?](#50-should-you-trust-copilot-with-security-sensitive-code)

### Moderate Questions (51-100)

- [51: How do you write effective custom instructions?](#51-how-do-you-write-effective-custom-instructions)
- [52: How do you set up path-specific instructions for a Python folder?](#52-how-do-you-set-up-path-specific-instructions-for-a-python-folder)
- [53: How do you use prompt files for a team task?](#53-how-do-you-use-prompt-files-for-a-team-task)
- [54: How do you use agent mode to run tests and fix failures?](#54-how-do-you-use-agent-mode-to-run-tests-and-fix-failures)
- [55: What tools can agent mode use?](#55-what-tools-can-agent-mode-use)
- [56: How do you control terminal commands in agent mode?](#56-how-do-you-control-terminal-commands-in-agent-mode)
- [57: How do you assign an issue to the Copilot cloud agent?](#57-how-do-you-assign-an-issue-to-the-copilot-cloud-agent)
- [58: What happens after the cloud agent opens a pull request?](#58-what-happens-after-the-cloud-agent-opens-a-pull-request)
- [59: How do you review a pull request made by the cloud agent?](#59-how-do-you-review-a-pull-request-made-by-the-cloud-agent)
- [60: How do you write an issue that suits the cloud agent?](#60-how-do-you-write-an-issue-that-suits-the-cloud-agent)
- [61: What is the copilot-setup-steps.yml workflow?](#61-what-is-the-copilot-setup-stepsyml-workflow)
- [62: How do you limit what the cloud agent can change?](#62-how-do-you-limit-what-the-cloud-agent-can-change)
- [63: How does Copilot code review differ from a human review?](#63-how-does-copilot-code-review-differ-from-a-human-review)
- [64: How do you request a Copilot review on a pull request?](#64-how-do-you-request-a-copilot-review-on-a-pull-request)
- [65: How do you use the Copilot CLI with git?](#65-how-do-you-use-the-copilot-cli-with-git)
- [66: How do you add an MCP server to the Copilot CLI?](#66-how-do-you-add-an-mcp-server-to-the-copilot-cli)
- [67: How does usage-based billing change team planning?](#67-how-does-usage-based-billing-change-team-planning)
- [68: How do you choose a model for a task?](#68-how-do-you-choose-a-model-for-a-task)
- [69: How does Copilot find relevant code in a large repository?](#69-how-does-copilot-find-relevant-code-in-a-large-repository)
- [70: How do you debug a bad suggestion?](#70-how-do-you-debug-a-bad-suggestion)
- [71: When is @workspace more useful than a plain chat question?](#71-when-is-workspace-more-useful-than-a-plain-chat-question)
- [72: How do you use #codebase in a chat question?](#72-how-do-you-use-codebase-in-a-chat-question)
- [73: How do you keep secrets out of Copilot prompts?](#73-how-do-you-keep-secrets-out-of-copilot-prompts)
- [74: How do you set content exclusion for a repository?](#74-how-do-you-set-content-exclusion-for-a-repository)
- [75: How do you roll out Copilot to a team in an organization?](#75-how-do-you-roll-out-copilot-to-a-team-in-an-organization)
- [76: What organization policies control Copilot features?](#76-what-organization-policies-control-copilot-features)
- [77: How do you measure whether Copilot helps your team?](#77-how-do-you-measure-whether-copilot-helps-your-team)
- [78: How would you use Copilot to write tests for an Express route in Node.js?](#78-how-would-you-use-copilot-to-write-tests-for-an-express-route-in-nodejs)
- [79: How do you use Copilot to refactor code?](#79-how-do-you-use-copilot-to-refactor-code)
- [80: How do you use Copilot to explain legacy code?](#80-how-do-you-use-copilot-to-explain-legacy-code)
- [81: How do you use Copilot for commit messages and pull request descriptions?](#81-how-do-you-use-copilot-for-commit-messages-and-pull-request-descriptions)
- [82: How do you ask Copilot to write JSDoc comments?](#82-how-do-you-ask-copilot-to-write-jsdoc-comments)
- [83: How does Copilot handle TypeScript types?](#83-how-does-copilot-handle-typescript-types)
- [84: When does Copilot Autofix help most?](#84-when-does-copilot-autofix-help-most)
- [85: What are the security risks of accepting completions without thought?](#85-what-are-the-security-risks-of-accepting-completions-without-thought)
- [86: How do licensing concerns relate to Copilot?](#86-how-do-licensing-concerns-relate-to-copilot)
- [87: What is the difference between inline chat and the chat panel?](#87-what-is-the-difference-between-inline-chat-and-the-chat-panel)
- [88: What can Copilot do on github.com for issues?](#88-what-can-copilot-do-on-githubcom-for-issues)
- [89: How do you review a large AI-generated diff?](#89-how-do-you-review-a-large-ai-generated-diff)
- [90: How do you keep instructions up to date in a monorepo?](#90-how-do-you-keep-instructions-up-to-date-in-a-monorepo)
- [91: How can issue trackers connect to the Copilot cloud agent?](#91-how-can-issue-trackers-connect-to-the-copilot-cloud-agent)
- [92: How do you make Copilot follow your lint rules?](#92-how-do-you-make-copilot-follow-your-lint-rules)
- [93: What should you do when agent mode loops or gets stuck?](#93-what-should-you-do-when-agent-mode-loops-or-gets-stuck)
- [94: How do you use Copilot for SQL queries?](#94-how-do-you-use-copilot-for-sql-queries)
- [95: How do Copilot features differ across IDEs?](#95-how-do-copilot-features-differ-across-ides)
- [96: What is the difference between a suggestion and an edit in agent mode?](#96-what-is-the-difference-between-a-suggestion-and-an-edit-in-agent-mode)
- [97: How do you prompt Copilot to write a React component?](#97-how-do-you-prompt-copilot-to-write-a-react-component)
- [98: What are the trade-offs of next edit suggestions?](#98-what-are-the-trade-offs-of-next-edit-suggestions)
- [99: How do you control how many suggestions appear?](#99-how-do-you-control-how-many-suggestions-appear)
- [100: How do you troubleshoot Copilot when it stops working?](#100-how-do-you-troubleshoot-copilot-when-it-stops-working)

### Advanced Questions (101-150)

- [101: How does Copilot assemble the prompt for a completion?](#101-how-does-copilot-assemble-the-prompt-for-a-completion)
- [102: Why does latency matter for inline suggestions?](#102-why-does-latency-matter-for-inline-suggestions)
- [103: What is fill-in-the-middle?](#103-what-is-fill-in-the-middle)
- [104: How should you think about caching in Copilot?](#104-how-should-you-think-about-caching-in-copilot)
- [105: How do you evaluate the quality of Copilot suggestions?](#105-how-do-you-evaluate-the-quality-of-copilot-suggestions)
- [106: How do custom instructions combine when several files apply?](#106-how-do-custom-instructions-combine-when-several-files-apply)
- [107: How do you keep instruction files from bloating the context?](#107-how-do-you-keep-instruction-files-from-bloating-the-context)
- [108: How do you secure an MCP server?](#108-how-do-you-secure-an-mcp-server)
- [109: How do you defend against prompt injection in issues the cloud agent reads?](#109-how-do-you-defend-against-prompt-injection-in-issues-the-cloud-agent-reads)
- [110: How do you scope the permissions of the cloud agent?](#110-how-do-you-scope-the-permissions-of-the-cloud-agent)
- [111: How does the cloud agent run its work?](#111-how-does-the-cloud-agent-run-its-work)
- [112: How do you handle secrets for the cloud agent?](#112-how-do-you-handle-secrets-for-the-cloud-agent)
- [113: How do you design a review workflow for agent pull requests?](#113-how-do-you-design-a-review-workflow-for-agent-pull-requests)
- [114: How does Copilot code review interact with CODEOWNERS?](#114-how-does-copilot-code-review-interact-with-codeowners)
- [115: A team finds that Copilot suggestions contain a real API key. What do you do?](#115-a-team-finds-that-copilot-suggestions-contain-a-real-api-key-what-do-you-do)
- [116: Copilot picks the wrong context in a large monorepo. How do you fix it?](#116-copilot-picks-the-wrong-context-in-a-large-monorepo-how-do-you-fix-it)
- [117: How would you meet an audit requirement for Copilot usage?](#117-how-would-you-meet-an-audit-requirement-for-copilot-usage)
- [118: How would you use Copilot to help migrate a Node.js app from version 16 to 22?](#118-how-would-you-use-copilot-to-help-migrate-a-nodejs-app-from-version-16-to-22)
- [119: Copilot keeps suggesting deprecated APIs. How do you fix it?](#119-copilot-keeps-suggesting-deprecated-apis-how-do-you-fix-it)
- [120: How do you stop an agent from editing protected files?](#120-how-do-you-stop-an-agent-from-editing-protected-files)
- [121: What are the trade-offs between a fast model and a reasoning model for agent work?](#121-what-are-the-trade-offs-between-a-fast-model-and-a-reasoning-model-for-agent-work)
- [122: How do you test custom instructions and prompt files?](#122-how-do-you-test-custom-instructions-and-prompt-files)
- [123: What happens when two agent tasks touch the same file?](#123-what-happens-when-two-agent-tasks-touch-the-same-file)
- [124: How does the cloud agent use GitHub Actions resources?](#124-how-does-the-cloud-agent-use-github-actions-resources)
- [125: How would you build a shared Copilot playbook for a team?](#125-how-would-you-build-a-shared-copilot-playbook-for-a-team)
- [126: What are the main failure modes of AI code review?](#126-what-are-the-main-failure-modes-of-ai-code-review)
- [127: A cloud agent pull request passes locally but fails in CI. How do you investigate?](#127-a-cloud-agent-pull-request-passes-locally-but-fails-in-ci-how-do-you-investigate)
- [128: How do you monitor premium request cost across a team?](#128-how-do-you-monitor-premium-request-cost-across-a-team)
- [129: How do you protect against hallucinated package names?](#129-how-do-you-protect-against-hallucinated-package-names)
- [130: How do you decide whether an MCP tool is safe to use with an agent?](#130-how-do-you-decide-whether-an-mcp-tool-is-safe-to-use-with-an-agent)
- [131: What makes a repository easy for Copilot to work in?](#131-what-makes-a-repository-easy-for-copilot-to-work-in)
- [132: How do you handle license and attribution risk with Copilot?](#132-how-do-you-handle-license-and-attribution-risk-with-copilot)
- [133: How would you roll out Copilot to 500 engineers?](#133-how-would-you-roll-out-copilot-to-500-engineers)
- [134: How does Copilot handle prompts in languages other than English?](#134-how-does-copilot-handle-prompts-in-languages-other-than-english)
- [135: Can you control the randomness of Copilot's output in the editor?](#135-can-you-control-the-randomness-of-copilots-output-in-the-editor)
- [136: How do you test whether a Copilot change to instructions helped?](#136-how-do-you-test-whether-a-copilot-change-to-instructions-helped)
- [137: How does agent mode decide when to stop?](#137-how-does-agent-mode-decide-when-to-stop)
- [138: The agent keeps editing generated files. How do you stop it?](#138-the-agent-keeps-editing-generated-files-how-do-you-stop-it)
- [139: How do you keep secrets out of agent terminal output?](#139-how-do-you-keep-secrets-out-of-agent-terminal-output)
- [140: How do you use Copilot code review without weakening the merge rules?](#140-how-do-you-use-copilot-code-review-without-weakening-the-merge-rules)
- [141: What are the risks of running the Copilot CLI with write access?](#141-what-are-the-risks-of-running-the-copilot-cli-with-write-access)
- [142: What should a team know about Copilot telemetry and data retention?](#142-what-should-a-team-know-about-copilot-telemetry-and-data-retention)
- [143: How would you onboard a new engineer to a repository that uses Copilot?](#143-how-would-you-onboard-a-new-engineer-to-a-repository-that-uses-copilot)
- [144: How would you measure the review quality of AI-written pull requests?](#144-how-would-you-measure-the-review-quality-of-ai-written-pull-requests)
- [145: How would you structure a prompt file for a Node.js migration?](#145-how-would-you-structure-a-prompt-file-for-a-nodejs-migration)
- [146: When would you choose the cloud agent over local agent mode?](#146-when-would-you-choose-the-cloud-agent-over-local-agent-mode)
- [147: How do you limit the damage if an agent change is wrong?](#147-how-do-you-limit-the-damage-if-an-agent-change-is-wrong)
- [148: How does Copilot handle long-running tasks and session state?](#148-how-does-copilot-handle-long-running-tasks-and-session-state)
- [149: What open questions remain about code ownership when AI writes code?](#149-what-open-questions-remain-about-code-ownership-when-ai-writes-code)
- [150: How would you answer the question "Will Copilot replace developers?"](#150-how-would-you-answer-the-question-will-copilot-replace-developers)

---

# Easy Questions (1-50)

## 1: What is GitHub Copilot?

GitHub Copilot is an AI coding assistant from GitHub. It suggests code as you type, answers questions in a chat panel, edits several files on request, and can work on issues in the background. It runs on large language models hosted by GitHub and its model partners, and it works in editors such as VS Code, JetBrains IDEs, Visual Studio, Xcode and Neovim, plus on github.com and in a terminal.

## 2: How does GitHub Copilot produce a suggestion?

Copilot reads the code around your cursor and some related context, such as open files and project structure. It sends that context to a model, which predicts the most likely next tokens. The editor shows the result as ghost text that you can accept or ignore. The model does not run your code or check that it compiles, so every suggestion still needs a review.

## 3: Which editors and environments support Copilot?

Copilot has extensions or built-in support for VS Code, Visual Studio, the JetBrains family (IntelliJ IDEA, WebStorm, PyCharm and others), Xcode, Eclipse, Neovim and Vim. You can also use it on github.com for chat and pull request help, and in a terminal with the Copilot CLI. Feature coverage differs between editors, so check the feature matrix for the one you use.

## 4: What are inline suggestions, also called ghost text?

Inline suggestions are code completions that appear in grey text at the cursor. They can be a single line or a whole block. You accept one with the Tab key in most setups, and you keep typing to ignore it. They are the feature most developers use every day.

## 5: How do you accept, reject or cycle through a suggestion in VS Code?

Press Tab to accept the full suggestion and keep typing or press Escape to dismiss it. For a word-by-word accept, use the accept-word shortcut in the Copilot keybindings. When Copilot has several options, you can step through them with the next and previous suggestion shortcuts. Exact keys depend on your OS and keybinding settings, so check the keyboard shortcuts editor in VS Code.

## 6: What is Copilot Chat?

Copilot Chat is a conversation panel inside the editor, and a chat experience on github.com. You can ask it to explain code, write tests, find bugs, or describe a change. It can read the file you have open, the selected text, or other files you point it to. It keeps the conversation history for the session.

## 7: What is inline chat?

Inline chat opens a small prompt box right in the editor at your cursor, so you can ask for a change to the selected code without leaving the file. In VS Code you open it with Ctrl+I on Windows and Linux or Cmd+I on macOS. The suggested change appears as a diff that you accept or discard.

## 8: What are slash commands in Copilot Chat?

Slash commands are short shortcuts that start a common task. In VS Code, examples include /explain to describe selected code, /fix to propose a fix for a problem, /tests to generate unit tests, and /doc to write documentation comments. You type the slash at the start of a chat message and pick the command from the list.

## 9: What is a chat participant such as @workspace?

A chat participant is a named helper you address with an @ mention inside chat. The @workspace participant gives Copilot knowledge of your whole workspace, so it can answer questions about code in many files. Other participants connect Copilot to other tools, such as a terminal or GitHub data. You choose the participant that fits the question.

## 10: What is agent mode?

Agent mode lets Copilot Chat plan a task, read files, edit several files, run terminal commands, and check the result, all in a loop until the task is done or it asks for help. You give it a goal, for example "add input validation to the signup route and run the tests". You can approve or reject each tool call and each terminal command. It is a step beyond a normal chat answer, which only suggests changes.

## 11: What is the Copilot CLI?

The Copilot CLI is a terminal app that brings Copilot's agent features to the command line. You start it with the copilot command in a project folder, ask it questions, have it edit files, and have it run commands with your approval. It is a separate tool from the older gh copilot extension for the GitHub CLI, which is now legacy.

## 12: What is the Copilot cloud agent?

The Copilot cloud agent, also called the coding agent, works on a task in the background. You assign it a GitHub issue, or ask it from chat, and it runs in its own environment. It then creates a branch, commits its changes, and opens a draft pull request for you to review. You do not have to keep your editor open while it works.

## 13: What are the main Copilot plans?

Copilot is sold as personal plans (Free, Pro and Pro+) and business plans (Business and Enterprise). Each plan has different limits on chat and agent use, premium model access, and admin controls. Business and Enterprise add organization-level policies, seat management and audit features. Prices and limits change, so check the current pricing page before you quote them.

## 14: How do you sign in to Copilot in VS Code?

Install the GitHub Copilot and GitHub Copilot Chat extensions, then sign in with your GitHub account when VS Code prompts you. You can also use the Accounts menu or the Copilot icon in the status bar. Your account must have a Copilot plan, or an organization must have assigned you a seat.

## 15: What is the model picker?

The model picker is a dropdown in the chat panel where you choose which language model answers your request. Different models trade off speed, cost and reasoning depth. Some models are only available on paid plans or in certain editors. The list changes over time as GitHub adds and retires models.

## 16: What is a premium request?

A premium request is a unit of usage for certain advanced features, such as using a premium model or some agent work. Each plan includes a set number of them, and extra usage can be billed depending on the plan and the organization's settings. Interviewers often ask candidates to explain how usage limits affect team planning, so know the term.

## 17: What is the copilot-instructions.md file?

It is a Markdown file at .github/copilot-instructions.md in your repository. Copilot reads it and applies the rules inside to chat, and to other Copilot features that support repository instructions. You use it to tell Copilot about your stack, coding style, test commands and project rules, so you do not repeat them in every prompt.

## 18: Where do repository custom instructions go?

Put them in .github/copilot-instructions.md at the root of the repository. Copilot loads them when the repository is open in an editor or used on github.com. Keep the file short and specific, for example "Use TypeScript strict mode. Run npm test before you finish a task." Support for the file varies by client, so check the support matrix in the official docs.

## 19: What are path-specific instructions?

Path-specific instructions apply only to files that match a pattern. You create them as .github/instructions/NAME.instructions.md files. Each file has a front matter field called applyTo with a glob, such as "**/*.py". This lets Python rules stay out of your front-end code.

## 20: What does the applyTo field do?

The applyTo field is a glob pattern in the front matter of a path-specific instructions file. Copilot applies that file's instructions only when the file it is working on matches the pattern. For example, applyTo: "src/api/**" limits rules to the API folder. A broad pattern such as "**" applies the rules everywhere.

## 21: What is an AGENTS.md file?

AGENTS.md is a plain Markdown file with instructions for AI coding agents. Some Copilot features read it, as well as other agent tools. It is a good place for setup steps, build and test commands, and project conventions that agents need. Check the support matrix to see which Copilot features read it.

## 22: What are prompt files?

Prompt files are reusable prompts stored as .prompt.md files, typically in .github/prompts/. You run one from the chat panel with a slash command, so a team can share the same review or migration prompt. You can reference files or selections in the prompt, so the same prompt works on different code.

## 23: What is Copilot code review?

Copilot code review is a feature where Copilot reviews a pull request and leaves comments on the changed lines. You can request it on a pull request in the reviewers list on github.com, or set it to run automatically in some setups. It is useful for catching obvious bugs and style issues, but a human still needs to review the change.

## 24: What is a pull request summary from Copilot?

Copilot can write a draft description for a pull request based on the commits and changed files. You can use it when you open a pull request on github.com, then edit the text before you submit. It saves time, but the author still has to check that the summary matches what the change really does.

## 25: What is the public code filter?

The public code filter blocks suggestions that match public code on GitHub above a set length. Organizations can set it to block, allow, or warn. It helps teams reduce license risk. Check the setting in your personal or organization Copilot policies, since the options differ by plan.

## 26: What is content exclusion?

Content exclusion lets an organization or repository owner stop Copilot from using certain files as context. You list paths, such as secrets folders or generated code, and Copilot ignores them when it builds suggestions and chat answers. It is set in the GitHub settings for the repository or organization, and it affects context only, not what you can type yourself.

## 27: What context does Copilot use when it answers?

Copilot uses the current file, nearby open tabs, the selected text, and related files it finds through search or an index. In chat you can add more with variables such as #file, #selection or #codebase. The model only sees what Copilot sends, so the context you give matters as much as the prompt.

## 28: What is the difference between code completion and chat?

Completion works on the text around the cursor and fills it in as you type. Chat takes a request in natural language and returns an answer or a set of changes. Completion is fast and small, while chat can reason about larger tasks and multiple files.

## 29: What are next edit suggestions?

Next edit suggestions are a VS Code feature that predicts your next edit based on the changes you just made. For example, if you rename a variable in one place, Copilot can offer the matching renames elsewhere in the file. You accept them with the same Tab flow as inline suggestions.

## 30: How do you turn Copilot on or off?

You can turn it off for the whole editor, or for specific languages, from the Copilot icon in the status bar or from the settings. In VS Code, the github.copilot.enable setting takes a map of language IDs to true or false. You can also pause suggestions from the status bar menu for a set time.

## 31: What does the Copilot status bar icon show?

The icon shows whether Copilot is active, disabled, signed out, or having an error. Clicking it opens a menu where you can enable or disable Copilot for the current language, change settings, or see the status of the service. It is the fastest place to check why suggestions stopped.

## 32: What is an MCP server in the context of Copilot?

MCP stands for Model Context Protocol. An MCP server exposes tools, resources or prompts that an AI client can call. Copilot agent mode can connect to MCP servers, so it can use tools such as a database query tool, a ticket tracker, or a documentation search. Each MCP server adds tools that the agent can choose from.

## 33: How do you add an MCP server in VS Code?

Create a .vscode/mcp.json file in the project, or add the server from the MCP commands in VS Code. A simple local server looks like this:

```json
{
  "servers": {
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "./docs"]
    }
  }
}
```

Only add servers you trust, because they run code or call external services on your behalf.

## 34: How does Copilot on github.com differ from Copilot in the IDE?

On github.com, Copilot works on the web pages you are viewing, such as issues, pull requests, and the repository's files. It can summarize an issue, explain a file, or help with a pull request. The IDE version works on your local files and editor state, with inline suggestions and full agent mode.

## 35: What is Copilot Autofix?

Copilot Autofix is a feature that suggests a fix for alerts from code scanning, which is GitHub's static analysis. When a scan finds a vulnerability, Autofix proposes a code change in the pull request. A developer still reviews and merges the change.

## 36: Where can you see Copilot usage data?

Organization owners can see Copilot usage in the usage and metrics views on GitHub, and they can pull data through the Copilot usage metrics API. The data covers things like active users and feature usage. It helps teams see how Copilot is used, but it does not measure code quality by itself.

## 37: Can Copilot write unit tests?

Yes. You can select a function and use the /tests slash command, or ask in chat for tests with a named framework. Agent mode can write tests, run them, and fix failures. Always read the generated tests, since they can pass without checking the right behavior.

## 38: What makes a good prompt for Copilot?

A good prompt names the goal, the inputs, the expected output, the language and framework, and any constraints. For example, "Add a function that parses ISO dates in src/utils/date.js. Return null for invalid input and add tests with node:test." Short, specific prompts usually work better than vague ones, and you can refine the answer in the same chat.

## 39: What is a context window?

The context window is the maximum amount of text a model can read in one request, measured in tokens. Copilot must fit your prompt, the code context and the answer inside that limit. When a repository is large, Copilot selects the most relevant parts, so you may need to point it to the right files.

## 40: Are Copilot suggestions always correct?

No. Copilot can produce code that looks right but has bugs, uses an API that does not exist, or ignores edge cases. Treat every suggestion as a draft. Run the code, read it, and write tests before you commit it.

## 41: What is Copilot Edits?

Copilot Edits was an earlier chat mode for making changes across several files at once, with a working set of files. Agent mode has largely replaced it in VS Code. Interviewers may ask about it when they want to see whether you know the newer workflow, so mention it as a legacy feature.

## 42: What was the gh copilot extension?

It was an extension for the GitHub CLI that let you ask for shell commands and explanations, using the gh copilot suggest and gh copilot explain commands. It is now a legacy tool. The standalone Copilot CLI is the current terminal option.

## 43: What is the difference between a personal plan and a business plan?

A personal plan is for one person who signs in with a personal account. A business plan is managed by an organization that assigns seats to members and sets policies for them. Business plans add features such as organization-wide content exclusion, policy controls for models and features, and audit logs.

## 44: What does the /explain command do?

/explain asks Copilot to describe the selected code or the open file in plain language. It is useful when you join a new project or review code you did not write. Ask follow-up questions in the same chat to dig into parts you do not follow.

## 45: What does the /fix command do?

/fix asks Copilot to propose a change that fixes a problem in the selected code. It often works from a warning in the Problems panel or from a failing line. You get a diff to review before anything changes, so you stay in control of the edit.

## 46: What does the /tests command do?

/tests asks Copilot to generate unit tests for the selected function or file. It picks up the test framework already used in the project when it can detect it. Check that the tests cover the real cases and the edge cases, not just the happy path.

## 47: What are the chat variables #file, #selection and #codebase?

Chat variables add specific context to a question. #file adds a file you name, #selection adds the text you have highlighted, and #codebase asks Copilot to search the workspace for relevant code. Using them tells Copilot exactly where to look, which often gives better answers than a vague question.

## 48: How do you open Copilot Chat in VS Code?

You can open the chat view from the Chat icon in the activity bar or from the Command Palette. By default the shortcut is Ctrl+Alt+I on Windows and Linux and Ctrl+Cmd+I on macOS. You can change the shortcut in the keyboard shortcuts editor.

## 49: Can Copilot generate a commit message?

Yes. In VS Code's Source Control view, Copilot can write a commit message from your staged changes. You can edit the message before you commit. Read the message, since it can describe changes the code does not make.

## 50: Should you trust Copilot with security-sensitive code?

Not without review. Copilot can suggest code that handles input, authentication or secrets in unsafe ways. For security-sensitive code, read the change closely, run a security scanner, and have a second person review it. Copilot is a tool for speed, not a replacement for security review.

# Moderate Questions (51-100)

## 51: How do you write effective custom instructions?

Keep them short, concrete and about things Copilot cannot infer from the code. Good examples are the test command, the framework version, naming rules, and which folders not to touch. Vague rules like "write clean code" add noise. Review the file when the project changes, since stale rules send Copilot in the wrong direction.

## 52: How do you set up path-specific instructions for a Python folder?

Create .github/instructions/python.instructions.md with a front matter block that sets applyTo to "**/*.py", then add the rules below it. For example:

```markdown
---
applyTo: "**/*.py"
---

Use type hints on public functions. Run pytest before finishing a task.
```

Copilot then applies those rules only to Python files, and the front-end rules stay out of the way.

## 53: How do you use prompt files for a team task?

Put a reusable prompt in .github/prompts/ as a .prompt.md file. Describe the task, the output format and the files it should look at, then commit the file so the whole team can run it from the chat panel. This keeps code review checklists and migration steps consistent across people.

## 54: How do you use agent mode to run tests and fix failures?

Give agent mode a clear goal, such as "run npm test and fix the failing tests without changing the public API". It runs the tests, reads the output, edits the code, and runs the tests again. Set a clear stopping rule, because the agent can keep trying changes that do not help.

## 55: What tools can agent mode use?

Agent mode can use built-in tools to read and edit files, search the workspace, and run terminal commands. It can also use tools from MCP servers you connect. You can turn individual tools on or off in the chat tools picker, which limits what the agent can do.

## 56: How do you control terminal commands in agent mode?

Agent mode asks before it runs a terminal command unless you have approved that command or enabled an auto-approve setting. Read each command before you approve it, especially commands that delete files, install packages, or send data over the network. Auto-approve settings reduce prompts but also reduce your chance to catch a bad command.

## 57: How do you assign an issue to the Copilot cloud agent?

On github.com you can assign the issue to Copilot in the assignees list, or start a task from the Copilot agent in the repository. The agent reads the issue, works in its own environment, and opens a draft pull request with its changes. You can also start a task from supported chat clients or integrations.

## 58: What happens after the cloud agent opens a pull request?

The agent pushes its commits to a branch, and the pull request shows the work in progress. It checks its work with tests and linters where configured, and it updates the pull request when you leave comments. A person still reviews the change and decides whether to merge it.

## 59: How do you review a pull request made by the cloud agent?

Review it the same way as any other pull request. Read the diff, run the code, check that the tests cover the change, and look for changes outside the scope of the issue. Leave comments on the pull request, and the agent can respond to them in the same branch.

## 60: How do you write an issue that suits the cloud agent?

Write an issue with a clear goal, the files likely involved, the acceptance criteria, and the test commands to run. Small, scoped issues work better than large projects. Link related issues and mention any constraints, such as "do not change the database schema".

## 61: What is the copilot-setup-steps.yml workflow?

It is a GitHub Actions workflow at .github/workflows/copilot-setup-steps.yml that prepares the environment for the cloud agent. You use it to install dependencies, set up the right runtime version, and run any build step the agent needs. Without it, the agent may spend time installing tools that a normal developer would already have.

## 62: How do you limit what the cloud agent can change?

Use the same controls you use for people: branch protection rules, required reviews, required status checks, and CODEOWNERS. The agent creates its own branch and draft pull request, so these rules decide whether its work can reach the main branch. Do not rely on the prompt alone to keep it out of sensitive folders.

## 63: How does Copilot code review differ from a human review?

Copilot code review is fast and checks every changed line, but it lacks deep knowledge of the product and team decisions. It can miss design problems and can raise false positives. A human review catches intent and fit, so use both. Copilot's review is a comment review, so it does not count as the required human approval.

## 64: How do you request a Copilot review on a pull request?

On github.com, open the pull request, then choose Copilot from the reviewers list. Copilot leaves review comments on the changes. You can ask follow-up questions in the pull request or fix the issues and request a new review.

## 65: How do you use the Copilot CLI with git?

Start the copilot command in the repository and ask it to explain a change, draft a commit message, or fix a failing test. It can run git commands with your approval, so read each command first. Keep the working tree clean before a large agent task, so you can see and undo its edits easily.

## 66: How do you add an MCP server to the Copilot CLI?

The CLI reads MCP server settings from its own configuration, which you can manage from inside the app or in a config file. The exact setup changes between releases, so check the current CLI docs before you write a config. The concept is the same as in VS Code: a server exposes tools, and you approve which ones the agent may use.

## 67: How does usage-based billing change team planning?

Usage-based billing means some work costs more when it uses premium models or long agent sessions. Teams should track usage, set budgets, and choose the right model for each task. A simple rule is to use a fast default model for routine edits and a stronger model for hard debugging.

## 68: How do you choose a model for a task?

Use a fast model for small edits, autocomplete-style questions, and boilerplate. Use a model with stronger reasoning for multi-file refactors, tricky bugs, and architectural questions. Test the same task on two models if the result matters, because the difference is not always obvious.

## 69: How does Copilot find relevant code in a large repository?

Copilot uses search and an index of the workspace to find files that match your question. It ranks results and sends the top matches to the model, so it can miss code that uses different names. Improve results with clear names, a short README, path-specific instructions, and explicit #file references.

## 70: How do you debug a bad suggestion?

First check the context that Copilot used. Was the right file open, were the types visible, and did the prompt name the goal? Then rewrite the prompt, add a file reference, or add a short comment that states the intent. If the same mistake repeats, add a rule to the instructions file.

## 71: When is @workspace more useful than a plain chat question?

Use @workspace when the answer depends on code spread across many files, such as "where do we validate JWT tokens?" or "which routes call the billing service?" A plain question only sees the open file or the context you attach. For a single function, a plain question with #selection is faster.

## 72: How do you use #codebase in a chat question?

Add #codebase to a question when you want Copilot to search the whole workspace before it answers. For example, "#codebase list every place we call the payments API". Check the answer against the files it names, since search can miss matches or include irrelevant ones.

## 73: How do you keep secrets out of Copilot prompts?

Never paste API keys, tokens or passwords into chat. Keep secret files excluded through content exclusion, and load secrets from environment variables or a secret manager. Also check that terminal output you share in chat does not contain credentials.

## 74: How do you set content exclusion for a repository?

Repository and organization owners set content exclusion in the GitHub settings for Copilot. You list the paths to exclude, and Copilot stops using them as context. Test it by asking Copilot about an excluded file, since the answer should not reflect that file's content.

## 75: How do you roll out Copilot to a team in an organization?

Start with a small pilot group, then assign seats from the organization's Copilot settings. Set policies for models, the public code filter and MCP use before you widen access. Share a short guide on prompts, instructions and review rules, and track usage so you can adjust the rollout.

## 76: What organization policies control Copilot features?

Organization owners can set policies for things like which models are available, whether the public code filter is on, whether Copilot can use MCP servers, and whether certain features such as the cloud agent are allowed. Policies apply to every member with a seat. Check the policy page before you tell developers a feature is unavailable, because it may be a policy and not a bug.

## 77: How do you measure whether Copilot helps your team?

Combine usage metrics, such as active users and accepted suggestions, with delivery metrics, such as cycle time, review time and defect rates. Accepted suggestions alone can look high even when the code needs many fixes. Compare teams over several weeks, and ask developers how they feel about the tool.

## 78: How would you use Copilot to write tests for an Express route in Node.js?

Select the route handler or the validation helper and ask Copilot for tests with the built-in node:test runner. For HTTP routes, add a request helper such as supertest. A useful prompt names the status codes and error cases you need. Here is a small example of the kind of test a Copilot answer might produce for a validation helper:

```javascript
import { test } from "node:test";
import assert from "node:assert/strict";

function validateEmail(value) {
  return typeof value === "string" && /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value);
}

test("rejects an email without an @ sign", () => {
  assert.equal(validateEmail("user.example.com"), false);
});

test("accepts a normal email address", () => {
  assert.equal(validateEmail("user@example.com"), true);
});
```

Read the tests and add the cases Copilot missed, such as empty input and very long strings.

## 79: How do you use Copilot to refactor code?

Select the code and use inline chat or agent mode with a clear goal, such as "split this function into parsing and saving steps and keep the behavior the same". Ask for small steps and run the tests after each one. Large refactors are easier to review when they come as several small commits.

## 80: How do you use Copilot to explain legacy code?

Open the file, select a block, and use /explain. Ask follow-up questions about side effects, data flow, and the callers of the function. Verify the explanation by reading the code and tracing a real input, because the model can guess at behavior it cannot see.

## 81: How do you use Copilot for commit messages and pull request descriptions?

Stage your changes and ask Copilot to draft a commit message from the diff. For a pull request, use the summary feature on github.com and add the reason for the change, since the diff shows only what changed. Edit both before you submit, so the history stays accurate.

## 82: How do you ask Copilot to write JSDoc comments?

Select a function and ask for JSDoc with the parameter types, return value and thrown errors. Check that the types match the code, since a model can write a type that looks right but is wrong. For a TypeScript project, ask for comments that rely on the types instead of repeating them.

## 83: How does Copilot handle TypeScript types?

Copilot uses the types it can see in the file and in nearby files, so suggestions often match your interfaces. It can still invent types or ignore generics. Run the TypeScript compiler after accepting a change, and give Copilot the type definitions you need with #file.

## 84: When does Copilot Autofix help most?

Autofix helps most with common vulnerability patterns that code scanning finds, such as injection risks or unsafe deserialization. It proposes a change in the pull request, so you can review the fix in context. For novel or complex issues, a developer still needs to design the fix.

## 85: What are the security risks of accepting completions without thought?

Completions can add unsafe defaults, weak cryptography, hard-coded secrets, or input handling that skips validation. They can also copy patterns from code with known issues. Read every accepted suggestion, and run static analysis and dependency checks in CI.

## 86: How do licensing concerns relate to Copilot?

Copilot can produce code that resembles public code. The public code filter can block long matches, and business plans offer features such as duplicate detection and IP indemnity for eligible customers. The details depend on the plan and the settings, so check the current terms with your legal team.

## 87: What is the difference between inline chat and the chat panel?

Inline chat works on the selection and returns a diff at the cursor, so it is good for small, focused edits. The chat panel keeps a longer conversation and can use more context, so it suits design questions and multi-file work. Pick inline chat for "change this line" and the panel for "how should we structure this module".

## 88: What can Copilot do on github.com for issues?

Copilot on github.com can summarize a long issue, suggest next steps, and help write a pull request description. It can also answer questions about files in the repository you are viewing. Use it to speed up reading and triage, but check its summary against the actual thread.

## 89: How do you review a large AI-generated diff?

Break the diff into logical parts and review each one. Start with the tests and the public interface, then read the implementation. Ask the author what each file was meant to do, and reject parts that add code without a clear purpose.

## 90: How do you keep instructions up to date in a monorepo?

Put shared rules in the root copilot-instructions.md file and package rules in path-specific files near each package. Assign an owner for the instruction files and review them when tooling changes. Add a check to the pull request template that asks whether the instructions still match the new behavior.

## 91: How can issue trackers connect to the Copilot cloud agent?

Some issue trackers have integrations that let you assign work to the cloud agent from outside GitHub. The integration creates or updates a GitHub issue that the agent then works on. Check the integration's setup guide, because the required permissions and install steps differ by tracker.

## 92: How do you make Copilot follow your lint rules?

Put the lint command and the style rules in your instructions file, then ask agent mode to run the linter after each change. Let the linter in your editor show problems, since Copilot can read those diagnostics. The strongest approach is a linter in CI, so bad code fails the build no matter who wrote it.

## 93: What should you do when agent mode loops or gets stuck?

Stop the run, then narrow the goal. Give the agent the exact file, the failing test name, and the error text. Break the task into steps, and check whether the instructions or the tools it needs are missing. If the same failure repeats, take over the fix yourself.

## 94: How do you use Copilot for SQL queries?

Ask for a query with the table names, column types and the database engine. Share the schema with #file so the query matches your tables. Run the query on a test database first, and read the plan with EXPLAIN before you run it on production data.

## 95: How do Copilot features differ across IDEs?

VS Code usually gets new features first, and features such as agent mode and next edit suggestions may arrive later in other IDEs. JetBrains and Visual Studio have their own chat and agent versions. Xcode and Neovim support fewer features. Check the feature matrix before you train a team on one IDE.

## 96: What is the difference between a suggestion and an edit in agent mode?

A suggestion is code that you accept or reject in the editor, and it is a single proposal. An agent edit changes files directly as part of a longer task, and it can run commands and see the results. Agent edits need more review because they can touch many files at once.

## 97: How do you prompt Copilot to write a React component?

Name the framework version, the props, the state, the styling approach and any accessibility needs. For example, "Write a React 19 component for a dialog with a title, close button and Escape key handling. Use no external libraries." Ask for tests too, since a component can look fine but break on keyboard use.

## 98: What are the trade-offs of next edit suggestions?

They save time on repeated changes, such as renaming a field across a file. They can also suggest changes you did not intend, so you must read each one. Turn them off if they distract you, since they are optional.

## 99: How do you control how many suggestions appear?

Copilot usually shows one suggestion at a time, and you can cycle through other options when it has several. Shorter prompts and a clear comment at the cursor can narrow the options. You can also disable inline suggestions for a language if they are not helpful.

## 100: How do you troubleshoot Copilot when it stops working?

Check the status bar icon, then confirm you are signed in and have a seat. Look at the Output panel for the Copilot channel, update the extension, and restart the editor. If you use a proxy or a firewall, check that Copilot's endpoints are allowed, and contact your admin if the policy blocks the feature.

# Advanced Questions (101-150)

## 101: How does Copilot assemble the prompt for a completion?

Copilot takes the text before the cursor, usually the code after it, and extra context from nearby files and open tabs. It trims that context to fit the model's window and drops less useful parts first. The exact assembly rules are internal to GitHub, so treat them as a design you can observe, not a spec you can rely on.

## 102: Why does latency matter for inline suggestions?

A suggestion that arrives late is less useful, because the developer has already typed past it. Completion models are smaller and faster than chat models for this reason. Teams notice latency most in large files, slow networks, and remote development setups.

## 103: What is fill-in-the-middle?

Fill-in-the-middle is a training and prompting approach where the model sees the text before and after a gap, then writes the missing part. Code completion needs this because the code after the cursor often constrains what should go in the gap. Chat models usually see text in one direction, so completion uses a different format.

## 104: How should you think about caching in Copilot?

Caching can reuse results for repeated context to reduce latency and cost. The details are internal and can change, so do not design your own system around assumptions about them. If you need predictable results, make the prompt and context explicit so the output depends less on hidden state.

## 105: How do you evaluate the quality of Copilot suggestions?

Track acceptance rate, the share of accepted suggestions that survive later edits, and the number of bugs linked to generated code. Compare these against a baseline team that does not use Copilot, and read a sample of accepted code by hand. A high acceptance rate alone can hide poor quality.

## 106: How do custom instructions combine when several files apply?

Copilot merges the path-specific instruction files that match the file it is working on with the repository-wide file and any agent instruction files. The official docs list an order of priority for each client. When rules conflict, make one file the source of truth and remove the duplicate rule from the others.

## 107: How do you keep instruction files from bloating the context?

Each instruction file adds tokens to every request that uses it, so long files cost context and can dilute the important rules. Keep the rules short, move long reference material into the docs and link to it, and use applyTo to limit scope. Measure a few tasks with and without a change to see whether it helps.

## 108: How do you secure an MCP server?

Give each server the least access it needs, such as a read-only token or a single project scope. Review what tools it exposes, since each tool can act on your behalf. Do not let untrusted servers run on a developer machine, and rotate tokens if a server is compromised.

## 109: How do you defend against prompt injection in issues the cloud agent reads?

Treat issue text, comments and linked pages as untrusted input. Limit the agent's permissions, require human review of its pull requests, and keep secrets out of its environment. Watch for instructions inside issues that ask the agent to reveal secrets, change CI, or disable checks.

## 110: How do you scope the permissions of the cloud agent?

The agent works through the repository permissions and branch rules that apply to its task. Use branch protection so it cannot push to the main branch, require reviews from CODEOWNERS for sensitive paths, and check its workflow permissions. Review the access model in the official docs, since it changes over time.

## 111: How does the cloud agent run its work?

The cloud agent runs in an isolated environment that GitHub provisions, using GitHub Actions infrastructure. It checks out the repository, follows the setup steps, and works on a branch. Its network access and the secrets it can read are controlled by settings you can configure, so review them before you enable the agent on sensitive repositories.

## 112: How do you handle secrets for the cloud agent?

Store only the secrets the agent needs in the environment that Copilot uses, and scope them to the smallest set of values. Use short-lived tokens where possible. Never put production credentials there, since the agent's output and logs may be read by people who should not see them.

## 113: How do you design a review workflow for agent pull requests?

Require the same checks as human pull requests, such as tests, lint, security scans and at least one human approval. Add a label or template section that marks the pull request as agent-made, so reviewers know what to check. Keep agent tasks small so each review stays manageable.

## 114: How does Copilot code review interact with CODEOWNERS?

CODEOWNERS decides who must approve a change in certain folders. Copilot's review leaves comments but does not replace that approval, so the required owner still has to approve. Use Copilot to speed up the review, and keep the ownership rule as the gate.

## 115: A team finds that Copilot suggestions contain a real API key. What do you do?

Revoke and rotate the key at once, because it may already be in history or in logs. Find where the key came from, remove it from the code, and check the repository's secret scanning alerts. Then add the path to content exclusion, teach the team not to paste secrets into prompts, and add a pre-commit or CI secret scan.

## 116: Copilot picks the wrong context in a large monorepo. How do you fix it?

Start by naming the exact files with #file or by scoping the question to one package. Add path-specific instructions for each package with its test command and conventions. Exclude generated and vendored folders from context, and open the relevant package as a workspace folder if the editor setup allows it.

## 117: How would you meet an audit requirement for Copilot usage?

Use the organization audit log and the Copilot usage data to show who has access and how it is used. Record which policies are on, such as models and MCP access, and keep a dated record of changes. Share the evidence with the compliance team and review it on a schedule.

## 118: How would you use Copilot to help migrate a Node.js app from version 16 to 22?

Write a migration plan first, then use agent mode one module at a time. Ask it to list the breaking changes from the Node.js release notes, update the code, and run the tests after each step. Check native modules, deprecated APIs and CI images by hand, because the agent can miss runtime-only problems.

## 119: Copilot keeps suggesting deprecated APIs. How do you fix it?

Put the target versions in the instructions file, such as the Node.js version and the framework major version. Turn on lint rules that flag deprecated APIs, so the problem shows up in the editor. Give Copilot the current docs with #file or a link, and ask it to cite the docs for new APIs.

## 120: How do you stop an agent from editing protected files?

Content exclusion only hides files from Copilot's context, so it does not stop writes. Use code owners, branch protection, and the agent's tool approval to limit writes. Review the diff for any change to the protected paths, and fail CI when those paths change without approval.

## 121: What are the trade-offs between a fast model and a reasoning model for agent work?

A fast model is cheaper and answers quickly, which suits small edits and repeated tasks. A reasoning model handles long plans, tricky bugs and cross-file changes better, but it costs more and takes longer. Pick the model per task, and measure whether the stronger model actually fixes the problem that the faster one misses.

## 122: How do you test custom instructions and prompt files?

Keep a small set of tasks, run each one with and without the change, and compare the results. Check for correct test commands, the right file layout and the rules you care about. Repeat the check after each model change, since behavior can shift with a new model.

## 123: What happens when two agent tasks touch the same file?

Both branches change the same lines, so the second pull request gets merge conflicts. Split issues by folder or module, and set the agent to work on separate areas where possible. Merge the smaller change first, and ask the agent to rebase or resolve conflicts on its own branch.

## 124: How does the cloud agent use GitHub Actions resources?

The cloud agent runs on Actions infrastructure, so its work can count against your Actions minutes and limits. Check the billing page for your organization, and watch the usage for agent runs. Large repositories with slow builds can use more minutes per task, so set a timeout and keep the setup steps lean.

## 125: How would you build a shared Copilot playbook for a team?

Write a short guide that covers the instruction files, the prompt files, the approved models, the review rules and the security rules. Include a few example prompts for common tasks, such as tests and migrations. Keep it in the repository, review it every quarter, and update it when the tools change.

## 126: What are the main failure modes of AI code review?

AI review can miss context that lives outside the diff, such as product rules or past incidents. It can raise false positives on code that is correct but unusual. It can also praise code that looks clean but has a logic error. Use it as a first pass, and track which of its comments the team actually acts on.

## 127: A cloud agent pull request passes locally but fails in CI. How do you investigate?

Compare the runtime versions, environment variables and installed tools between the agent environment and CI. Check that the copilot-setup-steps.yml workflow installs the same dependencies that CI uses. Read the failing job log, reproduce it with the same commands, and fix the setup rather than only the test.

## 128: How do you monitor premium request cost across a team?

Use the usage data for the organization and set budgets or limits where your plan allows. Group usage by team or project, and look for agent sessions that run for a long time without a result. Share the numbers with the team so they can adjust how they use agent mode.

## 129: How do you protect against hallucinated package names?

Copilot can suggest a package name that does not exist, and attackers can register such names with malicious code. Check every new dependency on the package registry before you install it, confirm the maintainer and download counts, and commit the lockfile. Run a dependency audit in CI, and block installs of packages that are not on the approved list.

## 130: How do you decide whether an MCP tool is safe to use with an agent?

Check who owns the server, what data it can read and write, and whether it runs local code or calls a remote API. Test it in a sandbox with a fake account, and review the tool list for write actions that need approval. Limit it to the project it needs, and remove it when the work ends.

## 131: What makes a repository easy for Copilot to work in?

Clear folder names, a short README with the setup and test commands, consistent naming, and small modules help both people and the model. Keep the test suite fast and runnable from one command. Add instruction files for the rules that are not obvious from the code.

## 132: How do you handle license and attribution risk with Copilot?

Turn on the public code filter, and use the duplicate detection feature where your plan offers it. Keep records of which features the team uses, and check the IP indemnity terms for your plan with legal counsel. For code that matches a public project, review the license of that project before you ship it.

## 133: How would you roll out Copilot to 500 engineers?

Run a pilot with a few teams for a few weeks, and collect feedback and metrics. Write the policy and the guide first, then train teams in small groups. Expand in waves, tune the policies based on what you see, and keep a support channel open during the rollout.

## 134: How does Copilot handle prompts in languages other than English?

Model quality depends on the language, and it varies by model. Common languages work well, while smaller languages may get weaker answers. Code identifiers are often in English, so ask for explanations in your language and keep the code terms in English.

## 135: Can you control the randomness of Copilot's output in the editor?

Not directly. The editor does not expose settings for the model's sampling parameters in the way an API does. You can make results more consistent by writing clearer prompts, giving more context, and using the same model. For fully controlled output, use a direct model API in your own code.

## 136: How do you test whether a Copilot change to instructions helped?

Pick a set of representative tasks and record the results before the change. Run the same tasks after the change, then compare test pass rates, review comments and the number of edits needed. Keep the changes that help and roll back the ones that do not.

## 137: How does agent mode decide when to stop?

The agent stops when it believes the goal is met, when it reaches a limit on steps or time, or when you stop it. It may also ask you for input when a tool needs approval or the goal is unclear. Set clear success criteria, such as a passing test command, so the stopping point is clear.

## 138: The agent keeps editing generated files. How do you stop it?

State in the instructions that generated folders must not be edited, and name the generator command to run instead. Exclude those folders from context, so the agent does not learn from them. Add a lint or CI check that fails if a generated file changes without its source.

## 139: How do you keep secrets out of agent terminal output?

Commands can print environment variables or config files, and the output goes into the model context. Use placeholders in scripts, avoid echoing secret values, and load secrets from a secret store at runtime. Review the command list before you approve it, especially for commands that print environment data.

## 140: How do you use Copilot code review without weakening the merge rules?

Keep the required human approval and the required checks in your branch ruleset. Let Copilot review add comments and speed up the first pass, but do not treat its comments as a substitute for approval. Make sure a person resolves or accepts each important comment before the merge.

## 141: What are the risks of running the Copilot CLI with write access?

The CLI can change files and run commands, so a bad instruction can delete work or leak data. Use a clean working tree, read each command before you approve it, and keep backups or commits you can revert. Run it in a container or a throwaway clone for risky tasks.

## 142: What should a team know about Copilot telemetry and data retention?

Copilot sends prompts and context to GitHub and its model providers to produce answers. The retention and training terms depend on the plan and the settings, so read the current data and privacy docs. Give developers clear guidance on what they should not paste into chat, such as customer data.

## 143: How would you onboard a new engineer to a repository that uses Copilot?

Give them the README, the setup commands and the instruction files, then ask them to run a small starter task with Copilot. Show them how to review a diff, how to use content exclusion, and what not to paste into chat. Pair them with a teammate for the first few pull requests.

## 144: How would you measure the review quality of AI-written pull requests?

Track the number of review rounds, the defects found after merge, and the time to fix them. Compare agent pull requests with similar human pull requests on the same kind of task. Use the results to set the size limit for agent tasks and the review depth they need.

## 145: How would you structure a prompt file for a Node.js migration?

Give it a clear goal, the target versions, the files it should read, and a checklist of steps. Ask the agent to run the test command after each step and to report any change it could not make. Keep the prompt short, and link to the migration guide rather than copying it in.

## 146: When would you choose the cloud agent over local agent mode?

Choose the cloud agent for well-scoped issues that you can review later, such as small bug fixes, test coverage, or dependency bumps. Choose local agent mode when you need to watch each step, debug something live, or work with local services and data. Local work is faster to steer, and the cloud agent frees your time for other work.

## 147: How do you limit the damage if an agent change is wrong?

Keep agent tasks small, so each pull request is easy to revert. Require the same checks and reviews as for human code, and merge through a normal pull request. Keep the deploy process separate from the agent, so a bad merge does not go straight to production.

## 148: How does Copilot handle long-running tasks and session state?

Chat keeps the conversation history for the session, and agent runs keep the state of the task while they run. Long sessions can lose early details as the context fills up. Start a new session with a short summary of the goal and the decisions made, instead of pushing one thread forever.

## 149: What open questions remain about code ownership when AI writes code?

Teams still debate who owns and is accountable for generated code, and the answer depends on company policy and local law. The safe practice is that the person who opens the pull request owns the change. Teams should also decide how to label AI-assisted work and how to credit it, if at all.

## 150: How would you answer the question "Will Copilot replace developers?"

I would say no, but the work changes. Copilot takes over routine typing, boilerplate, and first drafts, which frees time for design, reviews, debugging and talking with users. Developers who learn to specify problems clearly, check output carefully and own the result will get the most from it.
