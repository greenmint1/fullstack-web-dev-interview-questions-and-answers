# JetBrains AI Assistant and Junie Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers on JetBrains AI Assistant and Junie: 50 easy, 50 moderate and 50 advanced. The answers target the AI Assistant 2026.x help docs (the newest version checked was 2026.3) and Junie as it was generally available in mid-2026, including Junie CLI. Feature names and file locations can change between releases, so check the JetBrains help site before relying on a specific setting.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is JetBrains AI Assistant?](#1-what-is-jetbrains-ai-assistant)
- [2: What is Junie?](#2-what-is-junie)
- [3: How is AI Assistant different from Junie?](#3-how-is-ai-assistant-different-from-junie)
- [4: Which JetBrains IDEs support AI Assistant?](#4-which-jetbrains-ides-support-ai-assistant)
- [5: What is the AI chat in AI Assistant?](#5-what-is-the-ai-chat-in-ai-assistant)
- [6: What is inline code completion?](#6-what-is-inline-code-completion)
- [7: What are next edit suggestions?](#7-what-are-next-edit-suggestions)
- [8: How does AI Assistant help with commit messages?](#8-how-does-ai-assistant-help-with-commit-messages)
- [9: How can AI Assistant explain code?](#9-how-can-ai-assistant-explain-code)
- [10: How can AI Assistant refactor code?](#10-how-can-ai-assistant-refactor-code)
- [11: How can AI Assistant help write tests?](#11-how-can-ai-assistant-help-write-tests)
- [12: What is Junie CLI?](#12-what-is-junie-cli)
- [13: Do I need a JetBrains account to use AI Assistant?](#13-do-i-need-a-jetbrains-account-to-use-ai-assistant)
- [14: What is the AI Free tier?](#14-what-is-the-ai-free-tier)
- [15: Is Junie included in the AI subscription?](#15-is-junie-included-in-the-ai-subscription)
- [16: How do I turn AI Assistant off?](#16-how-do-i-turn-ai-assistant-off)
- [17: What does it mean to give Junie a task?](#17-what-does-it-mean-to-give-junie-a-task)
- [18: Does Junie plan before it writes code?](#18-does-junie-plan-before-it-writes-code)
- [19: Can Junie run tests?](#19-can-junie-run-tests)
- [20: Can Junie use the debugger?](#20-can-junie-use-the-debugger)
- [21: What is an AGENTS.md file?](#21-what-is-an-agentsmd-file)
- [22: Where does Junie look for project guidelines?](#22-where-does-junie-look-for-project-guidelines)
- [23: What should go into a guidelines file?](#23-what-should-go-into-a-guidelines-file)
- [24: What is a Junie playbook?](#24-what-is-a-junie-playbook)
- [25: How do I write a good prompt for Junie?](#25-how-do-i-write-a-good-prompt-for-junie)
- [26: What does Junie do with a change it makes?](#26-what-does-junie-do-with-a-change-it-makes)
- [27: Can I undo changes made by Junie?](#27-can-i-undo-changes-made-by-junie)
- [28: What is the Agent Communication Protocol in the Junie context?](#28-what-is-the-agent-communication-protocol-in-the-junie-context)
- [29: Can Junie use different AI models?](#29-can-junie-use-different-ai-models)
- [30: What is Bring Your Own Key in AI Assistant?](#30-what-is-bring-your-own-key-in-ai-assistant)
- [31: What does the AI Chat use as context?](#31-what-does-the-ai-chat-use-as-context)
- [32: Can AI Assistant answer questions about my project?](#32-can-ai-assistant-answer-questions-about-my-project)
- [33: What is the difference between a prompt and a task in Junie?](#33-what-is-the-difference-between-a-prompt-and-a-task-in-junie)
- [34: Can I ask AI Assistant to fix an error?](#34-can-i-ask-ai-assistant-to-fix-an-error)
- [35: What is a code review with AI Assistant?](#35-what-is-a-code-review-with-ai-assistant)
- [36: Can Junie review a pull request?](#36-can-junie-review-a-pull-request)
- [37: What is the difference between Junie in the IDE and Junie CLI?](#37-what-is-the-difference-between-junie-in-the-ide-and-junie-cli)
- [38: Can Junie run tasks in the background?](#38-can-junie-run-tasks-in-the-background)
- [39: What is Junie Lite?](#39-what-is-junie-lite)
- [40: Can I use AI Assistant offline?](#40-can-i-use-ai-assistant-offline)
- [41: What does the next edit suggestion feature need?](#41-what-does-the-next-edit-suggestion-feature-need)
- [42: What is the Junie guidelines file for a team?](#42-what-is-the-junie-guidelines-file-for-a-team)
- [43: Should I commit AI-generated code without reading it?](#43-should-i-commit-ai-generated-code-without-reading-it)
- [44: What is a good first task for Junie?](#44-what-is-a-good-first-task-for-junie)
- [45: How does AI Assistant handle my code privacy?](#45-how-does-ai-assistant-handle-my-code-privacy)
- [46: What is the context window?](#46-what-is-the-context-window)
- [47: Can AI Assistant generate documentation?](#47-can-ai-assistant-generate-documentation)
- [48: What is a skill in AI Assistant?](#48-what-is-a-skill-in-ai-assistant)
- [49: How do I stop Junie in the middle of a task?](#49-how-do-i-stop-junie-in-the-middle-of-a-task)
- [50: What is the main benefit of Junie for a developer?](#50-what-is-the-main-benefit-of-junie-for-a-developer)

### Moderate Questions (51-100)

- [51: How do I choose a model for AI Chat and for Junie?](#51-how-do-i-choose-a-model-for-ai-chat-and-for-junie)
- [52: How does BYOK change the billing?](#52-how-does-byok-change-the-billing)
- [53: What is a provider account for an integrated agent?](#53-what-is-a-provider-account-for-an-integrated-agent)
- [54: How do I limit what Junie changes?](#54-how-do-i-limit-what-junie-changes)
- [55: Why does Junie sometimes repeat work it already did?](#55-why-does-junie-sometimes-repeat-work-it-already-did)
- [56: How do I review changes from an agent task?](#56-how-do-i-review-changes-from-an-agent-task)
- [57: What is a good way to split a big refactoring for Junie?](#57-what-is-a-good-way-to-split-a-big-refactoring-for-junie)
- [58: How do I write tests with Junie for existing code?](#58-how-do-i-write-tests-with-junie-for-existing-code)
- [59: What should a guidelines file say about tests?](#59-what-should-a-guidelines-file-say-about-tests)
- [60: How do I use the skills manager well?](#60-how-do-i-use-the-skills-manager-well)
- [61: What are experimental AI features in AI Assistant?](#61-what-are-experimental-ai-features-in-ai-assistant)
- [62: How does AI Assistant use the project index?](#62-how-does-ai-assistant-use-the-project-index)
- [63: How do I get a good answer from the chat about a large file?](#63-how-do-i-get-a-good-answer-from-the-chat-about-a-large-file)
- [64: Can AI Assistant generate a regular expression?](#64-can-ai-assistant-generate-a-regular-expression)
- [65: What is a common mistake when using inline completion?](#65-what-is-a-common-mistake-when-using-inline-completion)
- [66: How do I handle a failing test that Junie cannot fix?](#66-how-do-i-handle-a-failing-test-that-junie-cannot-fix)
- [67: How do I use Junie with a monorepo?](#67-how-do-i-use-junie-with-a-monorepo)
- [68: What is a playbook for a database migration?](#68-what-is-a-playbook-for-a-database-migration)
- [69: How do I reduce the cost of agent tasks?](#69-how-do-i-reduce-the-cost-of-agent-tasks)
- [70: Does Junie use my existing terminal commands?](#70-does-junie-use-my-existing-terminal-commands)
- [71: How do I make AI Assistant follow my code style?](#71-how-do-i-make-ai-assistant-follow-my-code-style)
- [72: Can I use Junie to migrate a framework version?](#72-can-i-use-junie-to-migrate-a-framework-version)
- [73: What is a good way to ask Junie to write a commit?](#73-what-is-a-good-way-to-ask-junie-to-write-a-commit)
- [74: How does AI Assistant help with code from a stack trace?](#74-how-does-ai-assistant-help-with-code-from-a-stack-trace)
- [75: What should I check before I trust an AI-written SQL query?](#75-what-should-i-check-before-i-trust-an-ai-written-sql-query)
- [76: How do I handle sensitive data in prompts?](#76-how-do-i-handle-sensitive-data-in-prompts)
- [77: What does the context shown in the chat tell me?](#77-what-does-the-context-shown-in-the-chat-tell-me)
- [78: How do I test a Junie change in a running app?](#78-how-do-i-test-a-junie-change-in-a-running-app)
- [79: What is a good way to write AGENTS.md for a team?](#79-what-is-a-good-way-to-write-agentsmd-for-a-team)
- [80: Can Junie update documentation?](#80-can-junie-update-documentation)
- [81: How do I work on the same files as Junie at the same time?](#81-how-do-i-work-on-the-same-files-as-junie-at-the-same-time)
- [82: What is the best way to use AI Assistant with a new library?](#82-what-is-the-best-way-to-use-ai-assistant-with-a-new-library)
- [83: How do I debug a slow AI response?](#83-how-do-i-debug-a-slow-ai-response)
- [84: How do I use AI Assistant for code search?](#84-how-do-i-use-ai-assistant-for-code-search)
- [85: What is the risk of letting an agent install packages?](#85-what-is-the-risk-of-letting-an-agent-install-packages)
- [86: How do I handle agent output that breaks the build?](#86-how-do-i-handle-agent-output-that-breaks-the-build)
- [87: What is a good use of AI Assistant for learning a codebase?](#87-what-is-a-good-use-of-ai-assistant-for-learning-a-codebase)
- [88: How do I make Junie explain its plan first?](#88-how-do-i-make-junie-explain-its-plan-first)
- [89: What is the value of a small test suite for agent work?](#89-what-is-the-value-of-a-small-test-suite-for-agent-work)
- [90: How do I use Junie for a bug report from a user?](#90-how-do-i-use-junie-for-a-bug-report-from-a-user)
- [91: Can AI Assistant help with accessibility fixes?](#91-can-ai-assistant-help-with-accessibility-fixes)
- [92: What should I do when two agent tasks conflict?](#92-what-should-i-do-when-two-agent-tasks-conflict)
- [93: How do I keep agent-generated code readable?](#93-how-do-i-keep-agent-generated-code-readable)
- [94: What is the difference between a rule and a prompt for an agent?](#94-what-is-the-difference-between-a-rule-and-a-prompt-for-an-agent)
- [95: How do I use AI Assistant with a legacy codebase?](#95-how-do-i-use-ai-assistant-with-a-legacy-codebase)
- [96: What is a safe way to automate repetitive changes?](#96-what-is-a-safe-way-to-automate-repetitive-changes)
- [97: Can I ask AI Assistant to write a SQL migration?](#97-can-i-ask-ai-assistant-to-write-a-sql-migration)
- [98: How do I keep track of what the agent changed?](#98-how-do-i-keep-track-of-what-the-agent-changed)
- [99: Should I trust the agent's summary of its work?](#99-should-i-trust-the-agents-summary-of-its-work)
- [100: What is a good review checklist for Junie output?](#100-what-is-a-good-review-checklist-for-junie-output)

### Advanced Questions (101-150)

- [101: How does a coding agent like Junie work in a loop?](#101-how-does-a-coding-agent-like-junie-work-in-a-loop)
- [102: How does the agent decide what context to read?](#102-how-does-the-agent-decide-what-context-to-read)
- [103: What causes an agent to hallucinate an API?](#103-what-causes-an-agent-to-hallucinate-an-api)
- [104: How does the agent's plan relate to the final diff?](#104-how-does-the-agents-plan-relate-to-the-final-diff)
- [105: What is the security risk of reading untrusted repo content?](#105-what-is-the-security-risk-of-reading-untrusted-repo-content)
- [106: How should I handle secrets when an agent runs commands?](#106-how-should-i-handle-secrets-when-an-agent-runs-commands)
- [107: What are the data retention concerns with BYOK?](#107-what-are-the-data-retention-concerns-with-byok)
- [108: How would you evaluate whether an agent is good enough for your team?](#108-how-would-you-evaluate-whether-an-agent-is-good-enough-for-your-team)
- [109: What is the role of benchmarks like SWE-bench in choosing an agent?](#109-what-is-the-role-of-benchmarks-like-swe-bench-in-choosing-an-agent)
- [110: How do you control cost for many agent runs?](#110-how-do-you-control-cost-for-many-agent-runs)
- [111: How does model routing work for an agent?](#111-how-does-model-routing-work-for-an-agent)
- [112: What is the trade-off with local models for an agent?](#112-what-is-the-trade-off-with-local-models-for-an-agent)
- [113: How would you put an agent into CI?](#113-how-would-you-put-an-agent-into-ci)
- [114: What are the risks of letting an agent run tests in CI?](#114-what-are-the-risks-of-letting-an-agent-run-tests-in-ci)
- [115: How do you prevent an agent from editing generated code?](#115-how-do-you-prevent-an-agent-from-editing-generated-code)
- [116: How would you design a playbook for a risky operation?](#116-how-would-you-design-a-playbook-for-a-risky-operation)
- [117: How does the guidance file precedence affect a team?](#117-how-does-the-guidance-file-precedence-affect-a-team)
- [118: What is a good way to share guidance across many repos?](#118-what-is-a-good-way-to-share-guidance-across-many-repos)
- [119: How do you handle an agent that loops on the same failing test?](#119-how-do-you-handle-an-agent-that-loops-on-the-same-failing-test)
- [120: What is the relationship between Junie and the IDE's inspections?](#120-what-is-the-relationship-between-junie-and-the-ides-inspections)
- [121: How do concurrency and file locks matter for agents?](#121-how-do-concurrency-and-file-locks-matter-for-agents)
- [122: How would you measure whether an agent saves time?](#122-how-would-you-measure-whether-an-agent-saves-time)
- [123: What are the failure modes of AI-generated tests?](#123-what-are-the-failure-modes-of-ai-generated-tests)
- [124: How do you handle a large refactor that an agent cannot finish?](#124-how-do-you-handle-a-large-refactor-that-an-agent-cannot-finish)
- [125: How does AI Assistant's context affect answer quality at scale?](#125-how-does-ai-assistants-context-affect-answer-quality-at-scale)
- [126: What are the performance trade-offs of inline completion?](#126-what-are-the-performance-trade-offs-of-inline-completion)
- [127: How does Junie fit into a code review process?](#127-how-does-junie-fit-into-a-code-review-process)
- [128: What are the trade-offs of running an agent in the terminal instead of the IDE?](#128-what-are-the-trade-offs-of-running-an-agent-in-the-terminal-instead-of-the-ide)
- [129: How do you protect a production system from an agent?](#129-how-do-you-protect-a-production-system-from-an-agent)
- [130: What is the risk of letting an agent change configuration files?](#130-what-is-the-risk-of-letting-an-agent-change-configuration-files)
- [131: How would you audit agent activity in a team?](#131-how-would-you-audit-agent-activity-in-a-team)
- [132: What is a good approach to agent rollback?](#132-what-is-a-good-approach-to-agent-rollback)
- [133: How do you handle an agent that modifies its own guidance file?](#133-how-do-you-handle-an-agent-that-modifies-its-own-guidance-file)
- [134: What is the role of types in helping an agent?](#134-what-is-the-role-of-types-in-helping-an-agent)
- [135: How do you keep an agent's test runs fast?](#135-how-do-you-keep-an-agents-test-runs-fast)
- [136: What is the value of a clean git history for agent work?](#136-what-is-the-value-of-a-clean-git-history-for-agent-work)
- [137: How do you design a prompt template for a team?](#137-how-do-you-design-a-prompt-template-for-a-team)
- [138: How does the agent handle ambiguous requirements?](#138-how-does-the-agent-handle-ambiguous-requirements)
- [139: What is a sound way to pick between Junie and manual coding?](#139-what-is-a-sound-way-to-pick-between-junie-and-manual-coding)
- [140: How do you handle licensing concerns with AI-generated code?](#140-how-do-you-handle-licensing-concerns-with-ai-generated-code)
- [141: What are the risks of an agent copying code from another repo?](#141-what-are-the-risks-of-an-agent-copying-code-from-another-repo)
- [142: How do you test a guidance file change before you merge it?](#142-how-do-you-test-a-guidance-file-change-before-you-merge-it)
- [143: What is a good strategy for agent-based code review at scale?](#143-what-is-a-good-strategy-for-agent-based-code-review-at-scale)
- [144: How does the agent handle generated migrations and schema changes?](#144-how-does-the-agent-handle-generated-migrations-and-schema-changes)
- [145: What is the impact of the IDE index on agent performance?](#145-what-is-the-impact-of-the-ide-index-on-agent-performance)
- [146: How do you decide when an agent output is ready to merge?](#146-how-do-you-decide-when-an-agent-output-is-ready-to-merge)
- [147: How do you think about vendor lock-in with agent tools?](#147-how-do-you-think-about-vendor-lock-in-with-agent-tools)
- [148: What is a good way to teach a team to use agents well?](#148-what-is-a-good-way-to-teach-a-team-to-use-agents-well)
- [149: What does a scenario with a flaky test and an agent look like?](#149-what-does-a-scenario-with-a-flaky-test-and-an-agent-look-like)
- [150: How would you explain the difference between AI Assistant and Junie to a manager?](#150-how-would-you-explain-the-difference-between-ai-assistant-and-junie-to-a-manager)

---

# Easy Questions (1-50)

## 1: What is JetBrains AI Assistant?

JetBrains AI Assistant is a set of AI features built into JetBrains IDEs such as IntelliJ IDEA, PyCharm, WebStorm and Rider. It includes an AI chat panel, code completion, code explanations, refactoring help and commit message generation. It also includes coding agents that can work on multi-step tasks.

## 2: What is Junie?

Junie is JetBrains' AI coding agent. Give it a task in plain language, such as adding a feature or fixing a failing test, and it plans the steps, edits files, runs commands and reports back. It is available inside the IDE and as a separate command line tool called Junie CLI.

## 3: How is AI Assistant different from Junie?

AI Assistant covers the smaller, interactive help you ask for while you code, such as chat answers, inline completion and explaining a method. Junie works more autonomously on a whole task and changes several files on its own. In practice you use AI Assistant for quick questions and small edits, and Junie for bigger tasks you can hand off.

## 4: Which JetBrains IDEs support AI Assistant?

AI Assistant works in the main JetBrains IDEs, including IntelliJ IDEA, PyCharm, WebStorm, PhpStorm, GoLand, Rider, CLion and RubyMine. Support for each IDE comes from the same plugin family, but the features that show up depend on the IDE and on the version you have installed. Check the IDE's help pages for the current list.

## 5: What is the AI chat in AI Assistant?

The AI chat is a panel where you type questions or requests about your project. You can ask it to explain code, write a function, find a bug or describe a change. It can use the file or selection you have open as context, so you do not need to paste code into the prompt.

## 6: What is inline code completion?

Inline code completion suggests code as you type, shown in grey text at the cursor. You accept a suggestion with the Tab key or ignore it and keep typing. It works for many languages supported by the IDE and it runs alongside the standard completion from the IDE itself.

## 7: What are next edit suggestions?

Next edit suggestions predict the next change you are likely to make, based on the edits you just made. They show up as a hint you can accept with a keystroke. They are useful for repetitive edits, such as renaming a variable in several places or updating similar lines one after another.

## 8: How does AI Assistant help with commit messages?

AI Assistant can write a commit message from the changes you have staged or selected in the commit dialog. You review the message, edit it if needed and then commit as usual. It saves time, but the message should still be checked because it only sees the diff, not the reason behind the change.

## 9: How can AI Assistant explain code?

Select a block of code and ask the chat to explain it, or use the explain action from the editor menu when it is available. The answer covers what the code does, what it depends on and where the risky parts are. Explanations are most useful for old code you did not write.

## 10: How can AI Assistant refactor code?

Select code and ask for a refactoring, such as splitting a long function, renaming for clarity or converting a callback to async and await. AI Assistant shows the proposed change so you can review it before accepting. Always run the tests after a refactoring, because the model can change behavior by accident.

## 11: How can AI Assistant help write tests?

You can select a function and ask the chat to write unit tests for it. The answer uses the test framework it finds in the project. Here is a simple example of the kind of test you might ask for in a JavaScript project:

```javascript
// sum.js
export function sum(values) {
  return values.reduce((total, value) => total + value, 0);
}

// sum.test.js
import { test, expect } from "vitest";
import { sum } from "./sum.js";

test("sum returns 0 for an empty array", () => {
  expect(sum([])).toBe(0);
});

test("sum adds all numbers", () => {
  expect(sum([1, 2, 3])).toBe(6);
});
```

## 12: What is Junie CLI?

Junie CLI is the terminal version of Junie. You run it in a project folder, give it a task and it works through the terminal. It is useful for people who prefer working in the shell or who run agent tasks outside the IDE. It was released as a beta in early 2026 and was LLM-agnostic from the start.

## 13: Do I need a JetBrains account to use AI Assistant?

Yes. You sign in with a JetBrains account and an AI subscription or an eligible free tier. Without a sign in, the AI features stay off. Your plan decides which models and how much usage you get.

## 14: What is the AI Free tier?

JetBrains offers a free tier of AI features with limited usage. It lets you try AI chat and some completion features without a paid subscription. Some features, such as certain experimental options and the full set of agent features, need a paid plan.

## 15: Is Junie included in the AI subscription?

Junie is included in the JetBrains AI subscription, so you do not need a separate product to use it. The included usage depends on your plan. JetBrains also offers a lighter model option for Junie, so check the pricing page for the current limits before you rely on heavy agent use.

## 16: How do I turn AI Assistant off?

You can disable the AI features from the IDE settings. Disabling the plugin stops the AI chat, completion and agent features until you turn them back on. Use this when you work on code that must not go to an AI service or when you want the IDE to run without AI prompts.

## 17: What does it mean to give Junie a task?

Giving Junie a task means writing a short description of what you want, such as "add pagination to the users list and update the tests". Junie reads the project, makes a plan, edits files and reports the result. Clear tasks with a clear end point give the best results.

## 18: Does Junie plan before it writes code?

Yes. Junie creates a plan for the task before it edits files. You can read the plan and correct it before the work starts. Planning helps it avoid changing unrelated code, though you should still review the final diff.

## 19: Can Junie run tests?

Junie can run commands in the project, including the test suite, and then read the results. If a test fails, it can try to fix the code and run the tests again. You should still check the output yourself, because a passing test run only shows that the tests you have are happy.

## 20: Can Junie use the debugger?

Junie can work with the IDE debugger on some tasks, for example to inspect values at a breakpoint when it investigates a bug. This helps it find the cause of a problem instead of guessing from the code alone. The exact debugging actions depend on the IDE and the task.

## 21: What is an AGENTS.md file?

AGENTS.md is a plain markdown file in the project root that gives coding agents instructions about the project. It can describe the stack, the folder layout, the test command and the coding style. Junie reads it, and many other coding agents read it too, so one file can guide several tools.

## 22: Where does Junie look for project guidelines?

Junie reads project guidance from files in the project. Its current docs rank a file at .junie/AGENTS.md first. If that file does not exist, it uses the project root AGENTS.md together with files from .junie/playbook.md and .junie/rules/. The older .junie/guidelines.md location is marked as legacy.

## 23: What should go into a guidelines file?

Put things an agent cannot guess from the code. This includes the build and test commands, the naming rules, which folders are generated, and which libraries are preferred. Keep the file short and specific, because long files take up context and the agent may skip the parts that matter most.

## 24: What is a Junie playbook?

A playbook is a markdown file, usually .junie/playbook.md, that describes the steps for common tasks in your project. For example, it can list the steps for adding a new API endpoint. Junie uses it as guidance when a task matches the steps described.

## 25: How do I write a good prompt for Junie?

Name the goal, the files or area involved and how you will know the work is done. Mention constraints such as not changing the public API or keeping the tests green. A prompt like "add an email field to the signup form, validate it on the server and add a test" works much better than "improve signup".

## 26: What does Junie do with a change it makes?

Junie edits files in your project and shows the result as changes you can review. You can look at the diff, accept the changes or undo them. Treat its output like a pull request from a new team member: read it before you commit.

## 27: Can I undo changes made by Junie?

You can undo changes in the editor or revert them with your version control system. IntelliJ IDEA also keeps a local history of file edits that you can use to roll back. Committing to git before you hand off a task makes it easy to compare or revert the agent's work.

## 28: What is the Agent Communication Protocol in the Junie context?

The Agent Communication Protocol, often called ACP, is a standard way for a coding agent to talk to an editor or IDE. JetBrains moved Junie's IDE integration to ACP when Junie left beta in mid-2026. Junie CLI uses the same protocol to talk to the IDE.

## 29: Can Junie use different AI models?

Yes. Junie supports several frontier models and can also use local model runtimes, depending on your setup. Model choice affects cost, speed and quality, so you can pick a stronger model for hard tasks and a cheaper one for simple edits.

## 30: What is Bring Your Own Key in AI Assistant?

Bring Your Own Key, or BYOK, lets you connect your own API key from a model provider instead of using the JetBrains subscription for those requests. The requests then go to the provider you chose and are billed by that provider. JetBrains added BYOK for AI chat and agents, including Junie, in 2025.3.

## 31: What does the AI Chat use as context?

The chat can use the current file, the selected code and files you attach or mention. It does not send your whole project by default. Adding the right files gives better answers than adding everything.

## 32: Can AI Assistant answer questions about my project?

Yes. You can ask how a module works, where a function is called or what a config option does. The answers are only as good as the context the model sees, so attach the relevant files when the question spans several parts of the code.

## 33: What is the difference between a prompt and a task in Junie?

A prompt in the chat is usually a single question or request that gets one answer. A task for Junie is a bigger job that it plans, executes and reports on. Tasks often change several files and run commands, so they need a clearer goal and a review step.

## 34: Can I ask AI Assistant to fix an error?

Yes. Select the stack trace or the error message in the IDE and ask the chat to explain it and suggest a fix. The chat can use the code around the error to suggest a change. Always check the suggested fix against the real behavior, because it can be wrong.

## 35: What is a code review with AI Assistant?

You can ask the chat to review a selected file or a set of changes for bugs, naming issues or missing tests. It gives a list of comments you can act on. It catches some obvious issues but does not replace a human reviewer for design decisions.

## 36: Can Junie review a pull request?

Junie can review a pull request as one of its tasks. It reads the changes, looks for bugs and style issues and writes comments. Use it as a second reader, because a human still needs to judge the product side of the change.

## 37: What is the difference between Junie in the IDE and Junie CLI?

Junie in the IDE runs inside the editor and uses the open project and IDE tools. Junie CLI runs in a terminal and is handy in scripts, remote machines or environments without a desktop IDE. Both read the same project guidance files.

## 38: Can Junie run tasks in the background?

Junie can run tasks asynchronously, so you can start a task and keep coding while it works. You check back later for the result. This works best for tasks with clear steps, such as a refactor or a set of test updates.

## 39: What is Junie Lite?

Junie Lite is a lighter model option for Junie that is available on a free basis. It suits simple tasks and quick edits. For hard problems, a stronger model usually gives better results.

## 40: Can I use AI Assistant offline?

Cloud model features need a network connection to reach the model provider. Some local model setups can run without the internet if you configure a local runtime. Plan for a fallback to normal IDE tools when you work offline.

## 41: What does the next edit suggestion feature need?

Next edit suggestions depend on the AI plan and the IDE version. They are generally available for paid subscribers on the Pro, Ultimate and Enterprise plans, according to JetBrains release notes. Check the current plan page if you are on a different tier.

## 42: What is the Junie guidelines file for a team?

A guidelines file is committed to the repo so the whole team gives the agent the same rules. It keeps agent output consistent across people and machines. Treat it like any other project doc and update it when the build or the conventions change.

## 43: Should I commit AI-generated code without reading it?

No. Read the diff, run the tests and check the behavior before you commit. The author of the commit is still you, so you own the code. AI output can look correct while it hides a wrong assumption.

## 44: What is a good first task for Junie?

Start with a small, well-defined job that has tests, such as adding a unit test, renaming a function in a few places or updating a config value. These tasks are easy to check. Once you trust the results, try bigger tasks.

## 45: How does AI Assistant handle my code privacy?

JetBrains explains how it handles data sent to its AI services in its privacy and data-sharing documentation. When you use BYOK, requests go to the provider you configured, and that provider's terms apply. Read these terms before you use AI on code that is confidential.

## 46: What is the context window?

The context window is the amount of text a model can read in one request. Code, instructions and chat history all use this space. A big context lets the model see more of your project, but it also costs more and can slow responses.

## 47: Can AI Assistant generate documentation?

Yes. You can ask the chat to write doc comments for a function, a class or a module. Check that the comments match what the code does, because the model reads the code and not the intent behind it.

## 48: What is a skill in AI Assistant?

A skill is a reusable set of instructions the agent can load for a certain kind of task. AI Assistant added a skills manager in its 2026.1 release, so you can install and reuse skills from one place inside the IDE. Skills are useful when the same steps come up across projects.

## 49: How do I stop Junie in the middle of a task?

You can usually stop a Junie task while it runs. Stopping leaves the files it already changed in place, so you need to review them. Use a git diff to see what it did before you continue.

## 50: What is the main benefit of Junie for a developer?

Junie saves time on multi-step work that is easy to describe but slow to do by hand, such as updating many call sites or writing tests for a set of functions. It also runs the checks and reports back. You still decide what gets merged.

# Moderate Questions (51-100)

## 51: How do I choose a model for AI Chat and for Junie?

Model choice is set in the AI Assistant settings, and Junie can use a different model from the chat. Pick a stronger model for planning and debugging, and a faster, cheaper one for small edits. Changing models mid-project is fine, but compare results on the same task so you know the difference is real.

## 52: How does BYOK change the billing?

With BYOK, the model calls go to your provider account, so you pay that provider per token or per request. Your JetBrains subscription still covers the IDE, but not those calls. Check the provider's usage page after a few agent runs so you know what each task costs.

## 53: What is a provider account for an integrated agent?

Some agents inside the IDE can use your own account with a model provider instead of the JetBrains quota. You sign in to the provider from the agent settings and the agent sends its calls under that account. Use this when a team already has a contract with a provider.

## 54: How do I limit what Junie changes?

Scope the task to a folder, a module or a list of files, and say what must not change. Add the rules to the guidelines file so they apply to every task. Review the diff before you commit, because the agent sometimes touches shared helpers when it only needed a local change.

## 55: Why does Junie sometimes repeat work it already did?

Long tasks fill the context window, so the agent can lose track of earlier steps. Break a big task into smaller tasks with clear checkpoints. Commit or save notes between steps so the next run starts from a known state.

## 56: How do I review changes from an agent task?

Open the diff view in the IDE or run git diff in the terminal. Read each file, check the tests and run the app or the affected flow. If something looks wrong, ask Junie to fix that specific part instead of re-running the whole task.

## 57: What is a good way to split a big refactoring for Junie?

Split by layer or by module, such as first the data layer, then the service layer, then the UI. Run the tests after each step. This keeps each diff small enough to review and makes it easy to roll back one step without losing the others.

## 58: How do I write tests with Junie for existing code?

Ask it to write tests for a named module and to match the existing test style. Give it the test command so it can run the suite. Here is a small example of the style you might ask for in a Node.js project using the built-in test runner:

```javascript
// slugify.js
export function slugify(text) {
  return text
    .toLowerCase()
    .trim()
    .replace(/[^a-z0-9]+/g, "-")
    .replace(/^-|-$/g, "");
}

// slugify.test.js
import { test } from "node:test";
import assert from "node:assert/strict";
import { slugify } from "./slugify.js";

test("slugify turns spaces into dashes", () => {
  assert.equal(slugify("Hello World"), "hello-world");
});

test("slugify removes leading and trailing dashes", () => {
  assert.equal(slugify("  Hi!  "), "hi");
});
```

## 59: What should a guidelines file say about tests?

Name the test runner, the command that runs all tests and the command for a single file. Say where tests live and how they are named. Add any rule about mocks or database access, because agents often pick a default that does not match your project.

## 60: How do I use the skills manager well?

Install only the skills your team uses often, and keep each skill focused on one kind of task. Review what a skill tells the agent to do before you rely on it. Remove skills that nobody uses, since unused instructions add noise.

## 61: What are experimental AI features in AI Assistant?

Experimental features are optional options that are still being tested before a wider release. The 2026.1 help docs describe an optional plugin that gathers context and annotates code automatically. Some of these features are not available on the free tier, so check the plan before you enable them.

## 62: How does AI Assistant use the project index?

The IDE already indexes the project for search, navigation and inspections. AI features can use that knowledge to find symbols and related files faster. A slow or stale index can give weaker context, so let indexing finish before you start a big task.

## 63: How do I get a good answer from the chat about a large file?

Select the part of the file that matters and ask a narrow question. Attach related files by name when the answer depends on them. A focused question with the right context beats a vague question with the whole file.

## 64: Can AI Assistant generate a regular expression?

Yes, and it is a good use of the chat. Describe the input and the output you want, then ask for an example that matches and one that does not. Test the expression on real data before you use it, because regular expressions are easy to get almost right.

## 65: What is a common mistake when using inline completion?

Accepting long suggestions without reading them is the most common mistake. Completions can use a function that does not exist in your version of a library. Read each accepted line, especially imports and types.

## 66: How do I handle a failing test that Junie cannot fix?

Read the failure yourself first and check whether the test or the code is wrong. Give Junie the error text and the file where you think the bug is. If it still fails after two tries, fix it by hand or split the task into smaller steps.

## 67: How do I use Junie with a monorepo?

Put the guidelines in the root and add a smaller file for each package when its rules differ. Tell Junie which package the task is about in the prompt. Keep the commands for each package listed, because a single root command can run the whole repo when you only want one part.

## 68: What is a playbook for a database migration?

A playbook for migrations lists the steps for writing a migration, running it on a test database and checking the rollback. It should also say what must never be changed, such as an old migration file that has already run. Junie follows it better when the steps are numbered and specific.

## 69: How do I reduce the cost of agent tasks?

Use smaller models for simple tasks, keep prompts short and limit the scope of each task. Avoid tasks that read the whole repo when a few files are enough. Watch your usage numbers after each day of heavy work so you can see which tasks cost the most.

## 70: Does Junie use my existing terminal commands?

Junie runs commands in the project environment, so it uses the tools that are on the path for that project. If your build needs a specific runtime version, say so in the guidelines. Otherwise it may use the wrong version and report a confusing error.

## 71: How do I make AI Assistant follow my code style?

Write the rules in the guidelines file and point to a linter config or formatter config in the repo. The agent is more likely to follow rules it can check with a tool. Run the formatter after each agent task, so style drift is caught early.

## 72: Can I use Junie to migrate a framework version?

Yes, for example to move from one major version of a library to the next. Give the migration guide link or the list of breaking changes in the prompt. Run the full test suite after each batch of changes, because framework migrations often break in places the tests do not cover.

## 73: What is a good way to ask Junie to write a commit?

Ask it to group changes into logical commits with clear messages. Review each commit with git log and git show. Commit in the order the agent prepared, or reorder them if the history reads badly.

## 74: How does AI Assistant help with code from a stack trace?

Paste or select the stack trace and ask the chat which frame is most likely the source of the bug. It reads the code at each frame and gives a guess with a reason. Check the guess with the debugger, because a stack trace can point at the wrong layer.

## 75: What should I check before I trust an AI-written SQL query?

Run it against a test database, check the query plan for missing indexes and look for accidental writes or deletes. Make sure it filters the rows you expect. Never run an AI-written query against production without a review.

## 76: How do I handle sensitive data in prompts?

Do not paste passwords, API keys or private customer data into the chat. Use placeholders and describe the shape of the data instead. Keep secrets in environment variables and out of the files the agent can read.

## 77: What does the context shown in the chat tell me?

The chat often shows which files it used to answer. Check that list and remove files that do not matter, or add the ones that are missing. A wrong context list is a common cause of a wrong answer.

## 78: How do I test a Junie change in a running app?

Ask Junie to start the dev server and run a short smoke test, or do it yourself after the agent finishes. Check the main flow, the edge cases and the error states. Agent tests often miss UI problems, so a manual check still matters.

## 79: What is a good way to write AGENTS.md for a team?

Keep it to the facts an agent needs: stack, commands, folder layout, rules and things to avoid. Update it in the same pull request as the change that makes it stale. Ask a teammate to read it once, since they will notice missing facts faster than you do.

## 80: Can Junie update documentation?

Yes. Ask it to update the README or a docs page after a change that affects usage. Check that the docs match the code and that the example commands still work. Stale docs are worse than missing docs, so review the change.

## 81: How do I work on the same files as Junie at the same time?

Avoid editing a file that the agent is changing. If you must, save your work first and review the merge after the task ends. Using a separate git branch for the agent task keeps your changes apart.

## 82: What is the best way to use AI Assistant with a new library?

Ask the chat for a short example that uses the library's current API, then check it against the official docs. Models can know an older API better than the new one. Pin the version in the prompt so the example matches your lockfile.

## 83: How do I debug a slow AI response?

Check the model you picked, the size of the context and your network connection. A large context and a heavy model both add time. Try a smaller context or a faster model for a quick question.

## 84: How do I use AI Assistant for code search?

Ask the chat where a feature is implemented or which files use a certain function. It answers from the context it can see, so attach the folder or search results first. Confirm the answer with the IDE's find-usages tool.

## 85: What is the risk of letting an agent install packages?

The agent may add a dependency that is large, unmaintained or has a known vulnerability. Ask it to list new packages before it installs them, and review the lockfile diff. Never accept a new dependency only because the agent suggested it.

## 86: How do I handle agent output that breaks the build?

Read the build error and check whether the agent changed a shared file. Ask Junie to fix the build error alone, with the error text in the prompt. If the fix is larger than a small change, revert the task and split it.

## 87: What is a good use of AI Assistant for learning a codebase?

Ask the chat to walk through one feature from the UI to the database. Follow up with questions about the parts that are unclear. Verify each claim by reading the code, because a fluent explanation can still be wrong.

## 88: How do I make Junie explain its plan first?

Ask it to write the plan before it edits any file and to wait for your approval. Read the plan and fix any step that touches the wrong area. A short plan review catches most scope mistakes before they reach the diff.

## 89: What is the value of a small test suite for agent work?

Agents can only check their work against the tests you have. A fast test suite lets the agent run checks often and fix its own mistakes. Without tests, every change needs more manual review.

## 90: How do I use Junie for a bug report from a user?

Paste the report and the steps to reproduce it, then ask Junie to write a failing test first. Once the test fails for the right reason, ask it to fix the code. The failing test proves the bug and guards against a repeat.

## 91: Can AI Assistant help with accessibility fixes?

Yes. Ask the chat to review a component for missing labels, poor contrast in the code or keyboard traps. It finds common issues quickly. Test with a real screen reader and keyboard, because the model cannot see how the page behaves.

## 92: What should I do when two agent tasks conflict?

Run them on separate branches, then merge them one at a time. Resolve conflicts by hand, since the agent may not know what the other task changed. Keep task scopes small so conflicts are rare.

## 93: How do I keep agent-generated code readable?

Ask for small functions, clear names and comments only where the reasoning is not obvious. Run the linter and the formatter. Read the code as if a teammate wrote it, and simplify anything that looks clever.

## 94: What is the difference between a rule and a prompt for an agent?

A rule lives in the project guidance file and applies to all tasks. A prompt applies only to the current task. Put stable facts and standards in rules, and put one-off goals in prompts.

## 95: How do I use AI Assistant with a legacy codebase?

Ask for explanations of one module at a time and keep a list of questions as you go. Use the chat to find dead code or unclear names, but check every removal with tests. Legacy code often hides behavior the model cannot infer from the code alone.

## 96: What is a safe way to automate repetitive changes?

Write one example change by hand, then ask Junie to apply the same pattern to a small set of files. Check the results and widen the scope step by step. This is safer than one big change to the whole codebase.

## 97: Can I ask AI Assistant to write a SQL migration?

Yes, for a clear change such as adding a column with a default. Check the SQL against your database engine, and make sure the down migration reverses it. Run the migration on a copy of real data before you deploy it.

## 98: How do I keep track of what the agent changed?

Use a clean git state before the task starts, then review the diff afterward. Keep a short note of the goal and the files you expected to change. Compare the two and ask the agent about any file that is not on your list.

## 99: Should I trust the agent's summary of its work?

Use the summary as a guide, not as proof. Check the diff and run the tests yourself. Agents sometimes say a test passed when they only ran a subset.

## 100: What is a good review checklist for Junie output?

Check the scope of the diff, the tests added or changed, the new dependencies, the error handling and the changes to public APIs. Run the app for the main flow. Confirm that no secrets or generated files were added.

# Advanced Questions (101-150)

## 101: How does a coding agent like Junie work in a loop?

A coding agent usually reads the task, builds a plan, takes an action such as reading a file or running a command, observes the result and decides the next step. It repeats until the task is done or it gets stuck. The quality of each step depends on the context it has and the tools it can call, so most failures trace back to one of those two.

## 102: How does the agent decide what context to read?

The agent starts from the task, the project guidance files and the files it finds through search or the IDE index. It reads more files as it learns what the task touches. Context selection is a trade-off, because reading too little causes wrong edits and reading too much fills the window and dilutes the important facts.

## 103: What causes an agent to hallucinate an API?

The model fills a gap in its knowledge with a plausible name, often from an older version of a library. This is most common with fast-moving libraries and private internal code. Pinning versions in the guidance file and letting the agent read the installed type definitions reduces the problem.

## 104: How does the agent's plan relate to the final diff?

The plan is a commitment the agent makes before it edits. A good run keeps the diff inside the plan's scope and explains any deviation. A diff that grows beyond the plan is a signal to stop and review, because the agent is probably chasing a side issue.

## 105: What is the security risk of reading untrusted repo content?

Files in a repo, such as comments, docs or issue text pasted into a prompt, can contain instructions that try to change the agent's behavior. This is called prompt injection. Treat repo text as data, keep secrets out of the agent's reach and review any command the agent wants to run that touches the network or credentials.

## 106: How should I handle secrets when an agent runs commands?

Keep secrets in environment variables loaded outside the repo, and never write them into the guidance file or a test fixture. Use test credentials for agent runs. Check the agent's command log for anything that printed a token.

## 107: What are the data retention concerns with BYOK?

With BYOK, the provider you chose sees the prompts and the code sent in each request, so its retention policy applies. JetBrains' own data handling docs describe what it keeps for its services. Read both before you use agents on code under a contract or regulation.

## 108: How would you evaluate whether an agent is good enough for your team?

Pick a set of real past tasks with known good outcomes. Run the agent on each one, count the tasks that pass the tests and the review without rework, and measure the time spent. Repeat the test after a model or guidance change, so you can see whether quality moved.

## 109: What is the role of benchmarks like SWE-bench in choosing an agent?

Benchmarks measure agents on public tasks, which helps compare them roughly. They can be gamed, the results change between runs and the tasks may not look like your code. Use them as one input and test on your own repo before you commit to a tool.

## 110: How do you control cost for many agent runs?

Set a budget per task type, choose the model by task size and cap the context size for routine work. Track usage per team member or per repo, so you can see which workflows are expensive. Review the cost report at the end of each sprint.

## 111: How does model routing work for an agent?

Routing sends easy steps to a cheaper model and hard steps to a stronger one. The rule can be as simple as one model for planning and another for editing. Measure the quality of each route, because a cheap model can make a mistake that costs more time than it saves.

## 112: What is the trade-off with local models for an agent?

Local models keep code on your machine, which helps with privacy and offline work. They are usually slower and weaker on hard tasks, and they need enough memory and a good GPU. Choose them for simple tasks or for code that cannot leave your network.

## 113: How would you put an agent into CI?

Run the agent in a branch-per-task workflow that opens a draft pull request. The CI pipeline runs tests, linting and security checks on the result. A human reviews the draft before it is merged, and the agent has no rights to merge on its own.

## 114: What are the risks of letting an agent run tests in CI?

Tests can call real services, use real credentials or write to a shared database. Run agent tasks with test doubles or an isolated environment. Limit the permissions of the CI job so a bad change cannot leak data or deploy.

## 115: How do you prevent an agent from editing generated code?

List the generated folders in the guidance file and add a rule that says to change the source instead. Mark those files with a header comment that tools can read. Check the diff for any generated file in the list before you accept a task.

## 116: How would you design a playbook for a risky operation?

Write the steps as a checklist with a stop point before each risky action, such as a production deploy or a schema drop. Require a human confirmation at each stop. Keep the steps short and testable, so the agent cannot skip one without a visible gap.

## 117: How does the guidance file precedence affect a team?

If .junie/AGENTS.md exists, Junie uses it alone and ignores the root AGENTS.md. A team that adds a file in the .junie folder can silently hide the root rules. Keep one source of truth, or document the precedence so the team knows which file wins.

## 118: What is a good way to share guidance across many repos?

Keep a shared baseline in a central repo or a template, then copy it into each project and add project-specific rules. Use the user-level or organization-level agent file for personal or company-wide rules, where it is supported. Review drift every few months, because copies get stale quickly.

## 119: How do you handle an agent that loops on the same failing test?

Stop the run after two or three repeats of the same fix attempt. Read the error yourself, then write a smaller reproduction or a narrower task. Looping usually means the agent lacks a key fact, so give it that fact instead of more retries.

## 120: What is the relationship between Junie and the IDE's inspections?

The IDE inspections can catch many issues that an agent introduces, such as unused imports, type errors and unreachable code. Running them after a task gives a cheap second check. Treat new inspection warnings in agent diffs as review items.

## 121: How do concurrency and file locks matter for agents?

Two processes editing one file at once can overwrite each other's work. Give each agent task its own worktree or branch, so edits do not clash. Merge the results in a controlled order and rerun the tests after each merge.

## 122: How would you measure whether an agent saves time?

Track the time from task start to merged change, the number of review rounds and the number of bugs found after merge. Compare those numbers with similar tasks done by hand. Count the time spent on prompts and reviews too, because the total matters more than the agent's run time.

## 123: What are the failure modes of AI-generated tests?

The tests can assert the current behavior even when that behavior is wrong, or they can check only the happy path. Some tests pass because they mock the thing they should test. Review each new test for the failure it would catch, and try breaking the code to see whether the test fails.

## 124: How do you handle a large refactor that an agent cannot finish?

Stop at a clean checkpoint, commit the working part and write a short note about what is left. Start the next task from that note with the same guidance file. Breaking the refactor into checkpoints is safer than one attempt that leaves the repo half-changed.

## 125: How does AI Assistant's context affect answer quality at scale?

In a large repo, the model sees only a slice of the code, so answers can miss a call site in a far folder. The index and the attached files help, but they do not cover everything. Confirm important answers with search across the whole repo before you act on them.

## 126: What are the performance trade-offs of inline completion?

Completion runs on every pause in typing, so a slow response can feel laggy. Smaller models and shorter context make it faster but less accurate. Users who type quickly may prefer a fast suggestion, while those who write complex code may prefer better quality.

## 127: How does Junie fit into a code review process?

Junie can prepare the change and a first review pass, but a human approves it. The review checklist should cover the agent's scope, its tests and its new dependencies. Record which changes came from the agent so you can study the defect rate over time.

## 128: What are the trade-offs of running an agent in the terminal instead of the IDE?

The terminal version works in scripts and on remote hosts, so it suits automation. It lacks some of the IDE's live views, such as the editor's diff and the debugger state. Pick the terminal version for repeatable jobs and the IDE for interactive work.

## 129: How do you protect a production system from an agent?

Give the agent read-only credentials for production, if it needs any at all. Put deploy steps behind a separate approval. Keep the agent in a development or staging environment, and test any change there first.

## 130: What is the risk of letting an agent change configuration files?

A small change to a config file can alter behavior across the whole app, such as a timeout or a feature flag. Require a separate review for config changes, and list the config files that need a human sign-off in the guidance.

## 131: How would you audit agent activity in a team?

Keep the task prompts, the plan and the diff together in the pull request description or in a linked log. Save the command history if your setup supports it. Review a sample of runs each month to find patterns of bad output.

## 132: What is a good approach to agent rollback?

Make each task a separate commit or branch, so a revert is one command. Store the guidance file and the lockfile changes in the same commit as the code they support. Test the rollback once on a copy of the repo, so you know it works before you need it.

## 133: How do you handle an agent that modifies its own guidance file?

Treat changes to the guidance file as a review item, because they change every later task. Require a human to approve the change. Keep the guidance in a folder with code owners, so the file cannot change without review.

## 134: What is the role of types in helping an agent?

Strong types tell the agent what a function accepts and returns, which reduces guesses. A compiler error is also a quick, reliable check for the agent's work. Adding types to a loose codebase often improves agent results more than any prompt tweak.

## 135: How do you keep an agent's test runs fast?

Run only the tests for the changed files during the task, then the full suite in CI. Put the fast test command in the guidance file. Slow tests make the agent stop early or skip checks, so speeding up the suite improves the results.

## 136: What is the value of a clean git history for agent work?

A clean history lets you see what the agent changed in each step and go back to a known state. It also gives the agent a clear baseline for diffs. Squash or reorder commits before merging, but keep the logical steps visible.

## 137: How do you design a prompt template for a team?

Use fixed sections for the goal, the scope, the files, the constraints and the done criteria. Fill them in for each task. A template keeps prompts consistent and makes it easier to compare results across people.

## 138: How does the agent handle ambiguous requirements?

A good agent asks a question or states its assumption in the plan. If it guesses silently, the output may solve the wrong problem. Make ambiguity visible by asking the agent to list its assumptions before it starts.

## 139: What is a sound way to pick between Junie and manual coding?

Use Junie for tasks with clear steps, tests and low risk, such as repetitive edits or test writing. Code by hand when the design is new or when the change touches a sensitive area. The more a task needs judgment, the less useful an agent tends to be.

## 140: How do you handle licensing concerns with AI-generated code?

Check the license policy of your company and the terms of the provider. Scan new code and dependencies with your usual license or code scanning tools. Ask legal to review the policy if the code will ship to customers.

## 141: What are the risks of an agent copying code from another repo?

The agent may paste code with a license that does not fit your project or with a secret that was in the source. Review new code blocks that look too polished or too specific. Run your license and secret scanning tools on the diff.

## 142: How do you test a guidance file change before you merge it?

Run two or three representative tasks with the old file and the new file, then compare the diffs and the test results. Look for changes in scope, style and tool use. Merge only when the new file produces the same or better results.

## 143: What is a good strategy for agent-based code review at scale?

Run the agent on each pull request as a first pass that flags risks, tests and style issues. Keep human review for design and product decisions. Measure how often reviewers accept the agent's comments, and tune the rules based on that.

## 144: How does the agent handle generated migrations and schema changes?

The agent can write a migration that looks right but breaks a rollback or locks a large table. Have a human review each migration for locking, data loss and backfill steps. Test the migration on a realistic copy of the data before it runs in production.

## 145: What is the impact of the IDE index on agent performance?

A fresh index makes search, symbols and references faster and more accurate. Right after a big branch switch, the index may be stale and the agent can read old code. Wait for indexing to finish before a large task.

## 146: How do you decide when an agent output is ready to merge?

It is ready when the tests pass, the diff is in scope, the code is readable and a human has read it. The team also needs to understand the change well enough to support it later. If nobody can explain a block of code, it is not ready.

## 147: How do you think about vendor lock-in with agent tools?

Keep your guidance files and playbooks in plain markdown in your repo, so they are not tied to one tool. Use open protocols where the tool supports them. Track the cost of switching, because the prompts and habits you build are part of the lock-in.

## 148: What is a good way to teach a team to use agents well?

Start with a small set of tasks and share the good and bad results in a weekly review. Keep a shared list of prompts and guidance rules that work. Pair new users with someone who has done several agent tasks.

## 149: What does a scenario with a flaky test and an agent look like?

The agent sees a test fail, changes the code to make it pass and reports success. The real problem was a timing issue in the test. Check the failing test with several runs, and ask the agent to find the cause before it changes any code.

## 150: How would you explain the difference between AI Assistant and Junie to a manager?

AI Assistant helps a developer with small, interactive tasks inside the editor, such as explaining code, completing a line or writing a commit message. Junie takes a whole task, plans it, edits several files and runs the checks, so it saves more time on bigger jobs. Both need review, cost tracking and clear rules to be useful.
