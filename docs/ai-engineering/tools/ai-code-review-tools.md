# AI Code Review Tools Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about AI code review tools: 50 easy, 50 moderate and 50 advanced. The tools covered are CodeRabbit, GitHub Copilot code review, Claude Code GitHub Actions, Greptile and Qodo (including the open-source PR-Agent), plus general practices for running AI review on pull requests in CI. Settings and behavior reflect the products as documented in late 2026, and the answers name config files only where the docs describe them.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is AI code review?](#1-what-is-ai-code-review)
- [2: What problems does AI code review try to solve?](#2-what-problems-does-ai-code-review-try-to-solve)
- [3: What is CodeRabbit?](#3-what-is-coderabbit)
- [4: What is GitHub Copilot code review?](#4-what-is-github-copilot-code-review)
- [5: What is Claude Code GitHub Actions?](#5-what-is-claude-code-github-actions)
- [6: What is Greptile?](#6-what-is-greptile)
- [7: What is Qodo?](#7-what-is-qodo)
- [8: What is PR-Agent?](#8-what-is-pr-agent)
- [9: What does an AI review bot usually post on a pull request?](#9-what-does-an-ai-review-bot-usually-post-on-a-pull-request)
- [10: What is a pull request diff, and why does it matter for AI review?](#10-what-is-a-pull-request-diff-and-why-does-it-matter-for-ai-review)
- [11: How do you add CodeRabbit to a GitHub repository?](#11-how-do-you-add-coderabbit-to-a-github-repository)
- [12: How do you request a Copilot review on a pull request?](#12-how-do-you-request-a-copilot-review-on-a-pull-request)
- [13: What does "request a review" mean for a bot reviewer?](#13-what-does-request-a-review-mean-for-a-bot-reviewer)
- [14: What is a repository configuration file for an AI review tool?](#14-what-is-a-repository-configuration-file-for-an-ai-review-tool)
- [15: Why would you exclude some files from AI review?](#15-why-would-you-exclude-some-files-from-ai-review)
- [16: What is a path instruction?](#16-what-is-a-path-instruction)
- [17: What is an inline comment in a code review?](#17-what-is-an-inline-comment-in-a-code-review)
- [18: What is the difference between a summary comment and an inline comment?](#18-what-is-the-difference-between-a-summary-comment-and-an-inline-comment)
- [19: Can an AI review tool approve a pull request?](#19-can-an-ai-review-tool-approve-a-pull-request)
- [20: What is the Copilot custom instructions file?](#20-what-is-the-copilot-custom-instructions-file)
- [21: What is a GitHub Actions workflow?](#21-what-is-a-github-actions-workflow)
- [22: What event should trigger an automatic AI review in GitHub Actions?](#22-what-event-should-trigger-an-automatic-ai-review-in-github-actions)
- [23: What is the @claude mention used for?](#23-what-is-the-claude-mention-used-for)
- [24: What is anthropics/claude-code-action?](#24-what-is-anthropicsclaude-code-action)
- [25: Where do you store an API key for an AI review action?](#25-where-do-you-store-an-api-key-for-an-ai-review-action)
- [26: What is the GITHUB_TOKEN in a workflow?](#26-what-is-the-github_token-in-a-workflow)
- [27: Why do you set a permissions block in a review workflow?](#27-why-do-you-set-a-permissions-block-in-a-review-workflow)
- [28: What is a pull request from a fork?](#28-what-is-a-pull-request-from-a-fork)
- [29: What is a "status check" in GitHub?](#29-what-is-a-status-check-in-github)
- [30: What is branch protection?](#30-what-is-branch-protection)
- [31: Should an AI review be a required check?](#31-should-an-ai-review-be-a-required-check)
- [32: What is a false positive in AI code review?](#32-what-is-a-false-positive-in-ai-code-review)
- [33: What is a false negative in AI code review?](#33-what-is-a-false-negative-in-ai-code-review)
- [34: What is the difference between AI code review and a linter?](#34-what-is-the-difference-between-ai-code-review-and-a-linter)
- [35: What is a static analysis tool, and how does it relate to AI review?](#35-what-is-a-static-analysis-tool-and-how-does-it-relate-to-ai-review)
- [36: What is a reviewer's "nit"?](#36-what-is-a-reviewers-nit)
- [37: What does "re-review on push" mean?](#37-what-does-re-review-on-push-mean)
- [38: What is a summary of a pull request, and why do tools generate one?](#38-what-is-a-summary-of-a-pull-request-and-why-do-tools-generate-one)
- [39: What is a secret leak, and can AI review tools help find one?](#39-what-is-a-secret-leak-and-can-ai-review-tools-help-find-one)
- [40: What is prompt injection in the context of code review?](#40-what-is-prompt-injection-in-the-context-of-code-review)
- [41: What is the cost of running AI code review?](#41-what-is-the-cost-of-running-ai-code-review)
- [42: What are GitHub Actions minutes, and why do they matter here?](#42-what-are-github-actions-minutes-and-why-do-they-matter-here)
- [43: What does a pull request template do?](#43-what-does-a-pull-request-template-do)
- [44: What is a CODEOWNERS file?](#44-what-is-a-codeowners-file)
- [45: What information should a good AI review prompt or instruction include?](#45-what-information-should-a-good-ai-review-prompt-or-instruction-include)
- [46: What is the difference between a review and a comment in GitHub?](#46-what-is-the-difference-between-a-review-and-a-comment-in-github)
- [47: What is a "walkthrough" in CodeRabbit?](#47-what-is-a-walkthrough-in-coderabbit)
- [48: Can you ask an AI review bot a question in a pull request comment?](#48-can-you-ask-an-ai-review-bot-a-question-in-a-pull-request-comment)
- [49: What is an AI-generated code suggestion?](#49-what-is-an-ai-generated-code-suggestion)
- [50: What should a developer do with an AI review comment that is wrong?](#50-what-should-a-developer-do-with-an-ai-review-comment-that-is-wrong)

### Moderate Questions (51-100)

- [51: Why do AI reviewers struggle with large pull requests?](#51-why-do-ai-reviewers-struggle-with-large-pull-requests)
- [52: What is context retrieval in an AI review tool?](#52-what-is-context-retrieval-in-an-ai-review-tool)
- [53: What is a path filter in CodeRabbit, and how is it different from a path instruction?](#53-what-is-a-path-filter-in-coderabbit-and-how-is-it-different-from-a-path-instruction)
- [54: How do you limit Copilot review to a single pull request?](#54-how-do-you-limit-copilot-review-to-a-single-pull-request)
- [55: What does GitHub mean when it says a Copilot review uses premium requests?](#55-what-does-github-mean-when-it-says-a-copilot-review-uses-premium-requests)
- [56: How can a Copilot review be set to run on every push?](#56-how-can-a-copilot-review-be-set-to-run-on-every-push)
- [57: How do you make Copilot follow your team's review rules?](#57-how-do-you-make-copilot-follow-your-teams-review-rules)
- [58: How do you set up the Claude Code GitHub Action quickly?](#58-how-do-you-set-up-the-claude-code-github-action-quickly)
- [59: What is the typical trigger for an automatic review with Claude Code GitHub Actions?](#59-what-is-the-typical-trigger-for-an-automatic-review-with-claude-code-github-actions)
- [60: Why does a Claude Code review workflow need write permissions to post comments?](#60-why-does-a-claude-code-review-workflow-need-write-permissions-to-post-comments)
- [61: What is the id-token: write permission for?](#61-what-is-the-id-token-write-permission-for)
- [62: What is a custom GitHub App for an AI review bot?](#62-what-is-a-custom-github-app-for-an-ai-review-bot)
- [63: How does Greptile decide what to review?](#63-how-does-greptile-decide-what-to-review)
- [64: What is greptile.json?](#64-what-is-greptilejson)
- [65: What is a rule in an AI code review tool?](#65-what-is-a-rule-in-an-ai-code-review-tool)
- [66: How do you write a good review instruction?](#66-how-do-you-write-a-good-review-instruction)
- [67: How do you test whether a review rule works?](#67-how-do-you-test-whether-a-review-rule-works)
- [68: How do you keep the review cost down in a monorepo?](#68-how-do-you-keep-the-review-cost-down-in-a-monorepo)
- [69: What is a draft pull request, and should AI review run on it?](#69-what-is-a-draft-pull-request-and-should-ai-review-run-on-it)
- [70: What is a "skip" comment or keyword for an AI review bot?](#70-what-is-a-skip-comment-or-keyword-for-an-ai-review-bot)
- [71: How do you handle a team that ignores AI comments?](#71-how-do-you-handle-a-team-that-ignores-ai-comments)
- [72: What is the review "tone" setting?](#72-what-is-the-review-tone-setting)
- [73: How do you connect an AI review tool to Jira or Linear?](#73-how-do-you-connect-an-ai-review-tool-to-jira-or-linear)
- [74: Why should an AI reviewer see the pull request description?](#74-why-should-an-ai-reviewer-see-the-pull-request-description)
- [75: What is a review checklist, and how can it help an AI tool?](#75-what-is-a-review-checklist-and-how-can-it-help-an-ai-tool)
- [76: How do you read the output of CodeRabbit on a pull request?](#76-how-do-you-read-the-output-of-coderabbit-on-a-pull-request)
- [77: How do you read a Copilot review?](#77-how-do-you-read-a-copilot-review)
- [78: What is a .coderabbit.yaml file used for?](#78-what-is-a-coderabbityaml-file-used-for)
- [79: What happens if a .coderabbit.yaml file has invalid YAML?](#79-what-happens-if-a-coderabbityaml-file-has-invalid-yaml)
- [80: How do you control which Greptile or CodeRabbit comments reach the team?](#80-how-do-you-control-which-greptile-or-coderabbit-comments-reach-the-team)
- [81: What is a "reviewer-as-a-service" pattern?](#81-what-is-a-reviewer-as-a-service-pattern)
- [82: How does PR-Agent's review command work?](#82-how-does-pr-agents-review-command-work)
- [83: Where does PR-Agent read its configuration from?](#83-where-does-pr-agent-read-its-configuration-from)
- [84: How do you run PR-Agent in a GitHub Action?](#84-how-do-you-run-pr-agent-in-a-github-action)
- [85: What is the difference between a Copilot review and a PR-Agent review?](#85-what-is-the-difference-between-a-copilot-review-and-a-pr-agent-review)
- [86: How do you keep a self-hosted review bot secure?](#86-how-do-you-keep-a-self-hosted-review-bot-secure)
- [87: How do you choose a model for AI code review?](#87-how-do-you-choose-a-model-for-ai-code-review)
- [88: What is latency in AI review, and why does it matter?](#88-what-is-latency-in-ai-review-and-why-does-it-matter)
- [89: How do you handle a review job that times out?](#89-how-do-you-handle-a-review-job-that-times-out)
- [90: How do you avoid a bot reviewing its own comments in a loop?](#90-how-do-you-avoid-a-bot-reviewing-its-own-comments-in-a-loop)
- [91: What should you check before you turn on AI review for all repositories?](#91-what-should-you-check-before-you-turn-on-ai-review-for-all-repositories)
- [92: What does "data retention" mean for an AI review vendor?](#92-what-does-data-retention-mean-for-an-ai-review-vendor)
- [93: What is a zero-data-retention setting?](#93-what-is-a-zero-data-retention-setting)
- [94: How do you audit what an AI review bot did?](#94-how-do-you-audit-what-an-ai-review-bot-did)
- [95: What is a model context window, and how does it relate to review?](#95-what-is-a-model-context-window-and-how-does-it-relate-to-review)
- [96: Why should you pin the version of a review action?](#96-why-should-you-pin-the-version-of-a-review-action)
- [97: What is a reusable workflow, and why would a team use one for AI review?](#97-what-is-a-reusable-workflow-and-why-would-a-team-use-one-for-ai-review)
- [98: How do you measure whether AI review helps the team?](#98-how-do-you-measure-whether-ai-review-helps-the-team)
- [99: What is the difference between a bug found in review and a bug found in production?](#99-what-is-the-difference-between-a-bug-found-in-review-and-a-bug-found-in-production)
- [100: What is one common mistake teams make with AI code review?](#100-what-is-one-common-mistake-teams-make-with-ai-code-review)

### Advanced Questions (101-150)

- [101: How would you design an AI review pipeline for a monorepo with many teams?](#101-how-would-you-design-an-ai-review-pipeline-for-a-monorepo-with-many-teams)
- [102: How does a code graph help a review tool compared with plain retrieval?](#102-how-does-a-code-graph-help-a-review-tool-compared-with-plain-retrieval)
- [103: How do you keep an index of a repository up to date for an AI reviewer?](#103-how-do-you-keep-an-index-of-a-repository-up-to-date-for-an-ai-reviewer)
- [104: What is the risk of letting an AI reviewer post code changes automatically?](#104-what-is-the-risk-of-letting-an-ai-reviewer-post-code-changes-automatically)
- [105: How do you secure a review bot against prompt injection from pull request content?](#105-how-do-you-secure-a-review-bot-against-prompt-injection-from-pull-request-content)
- [106: Why is running an AI reviewer on fork pull requests risky?](#106-why-is-running-an-ai-reviewer-on-fork-pull-requests-risky)
- [107: What is the pull_request_target event, and why is it dangerous for review bots?](#107-what-is-the-pull_request_target-event-and-why-is-it-dangerous-for-review-bots)
- [108: How do you keep API keys safe when a review bot runs in CI?](#108-how-do-you-keep-api-keys-safe-when-a-review-bot-runs-in-ci)
- [109: How would you design a fallback when the model API is down?](#109-how-would-you-design-a-fallback-when-the-model-api-is-down)
- [110: How do you handle rate limits on the model API during busy hours?](#110-how-do-you-handle-rate-limits-on-the-model-api-during-busy-hours)
- [111: What does the concurrency key do in a GitHub Actions workflow?](#111-what-does-the-concurrency-key-do-in-a-github-actions-workflow)
- [112: How would you evaluate an AI code review tool before buying it?](#112-how-would-you-evaluate-an-ai-code-review-tool-before-buying-it)
- [113: What metrics would you use to evaluate AI review quality?](#113-what-metrics-would-you-use-to-evaluate-ai-review-quality)
- [114: How do you handle a model that changes behavior after a version upgrade?](#114-how-do-you-handle-a-model-that-changes-behavior-after-a-version-upgrade)
- [115: How would you design review rules that do not go stale?](#115-how-would-you-design-review-rules-that-do-not-go-stale)
- [116: What is the trade-off between a single large prompt and many small review passes?](#116-what-is-the-trade-off-between-a-single-large-prompt-and-many-small-review-passes)
- [117: How do you make AI review output consistent across runs?](#117-how-do-you-make-ai-review-output-consistent-across-runs)
- [118: What is structured output, and why does it help a review bot?](#118-what-is-structured-output-and-why-does-it-help-a-review-bot)
- [119: How would you map an AI finding to the correct line in a diff?](#119-how-would-you-map-an-ai-finding-to-the-correct-line-in-a-diff)
- [120: How do you prevent duplicate comments when a pull request gets new pushes?](#120-how-do-you-prevent-duplicate-comments-when-a-pull-request-gets-new-pushes)
- [121: What is the cost model of a per-seat AI review product versus a per-token CI setup?](#121-what-is-the-cost-model-of-a-per-seat-ai-review-product-versus-a-per-token-ci-setup)
- [122: How would you roll out AI review across 200 repositories?](#122-how-would-you-roll-out-ai-review-across-200-repositories)
- [123: What is a kill switch for a review bot, and how would you build one?](#123-what-is-a-kill-switch-for-a-review-bot-and-how-would-you-build-one)
- [124: How do you handle sensitive code, such as security-critical modules, in AI review?](#124-how-do-you-handle-sensitive-code-such-as-security-critical-modules-in-ai-review)
- [125: What is a self-hosted review model, and what does it cost in operations?](#125-what-is-a-self-hosted-review-model-and-what-does-it-cost-in-operations)
- [126: How do you design an AI review that checks database migrations?](#126-how-do-you-design-an-ai-review-that-checks-database-migrations)
- [127: How would you detect that an AI reviewer is missing a class of bugs?](#127-how-would-you-detect-that-an-ai-reviewer-is-missing-a-class-of-bugs)
- [128: What are the risks of training a review bot on your team's past comments?](#128-what-are-the-risks-of-training-a-review-bot-on-your-teams-past-comments)
- [129: How do you handle a review tool that suggests a dependency upgrade?](#129-how-do-you-handle-a-review-tool-that-suggests-a-dependency-upgrade)
- [130: How would you review AI-generated code that came from a coding agent?](#130-how-would-you-review-ai-generated-code-that-came-from-a-coding-agent)
- [131: What is a review loop between a coding agent and an AI reviewer?](#131-what-is-a-review-loop-between-a-coding-agent-and-an-ai-reviewer)
- [132: How do you limit how many rounds an AI fix loop can run?](#132-how-do-you-limit-how-many-rounds-an-ai-fix-loop-can-run)
- [133: How would you handle comments that conflict with the team's style guide?](#133-how-would-you-handle-comments-that-conflict-with-the-teams-style-guide)
- [134: How do you deal with reviewer disagreement between two AI tools?](#134-how-do-you-deal-with-reviewer-disagreement-between-two-ai-tools)
- [135: What is the impact of a long context window on review quality?](#135-what-is-the-impact-of-a-long-context-window-on-review-quality)
- [136: How would you design the audit trail for an AI review decision?](#136-how-would-you-design-the-audit-trail-for-an-ai-review-decision)
- [137: What is the risk of a review bot leaking code to logs?](#137-what-is-the-risk-of-a-review-bot-leaking-code-to-logs)
- [138: How do you make a review bot respect repository access rules?](#138-how-do-you-make-a-review-bot-respect-repository-access-rules)
- [139: What should happen when a review finds a critical security issue?](#139-what-should-happen-when-a-review-finds-a-critical-security-issue)
- [140: How do you run AI review on infrastructure-as-code, such as Terraform?](#140-how-do-you-run-ai-review-on-infrastructure-as-code-such-as-terraform)
- [141: How does AI review change the role of the human reviewer?](#141-how-does-ai-review-change-the-role-of-the-human-reviewer)
- [142: How do you handle a pull request where the bot and the author disagree for weeks?](#142-how-do-you-handle-a-pull-request-where-the-bot-and-the-author-disagree-for-weeks)
- [143: What is the role of tests in a world with AI review?](#143-what-is-the-role-of-tests-in-a-world-with-ai-review)
- [144: How would you write a custom review bot in Node.js on top of a model API?](#144-how-would-you-write-a-custom-review-bot-in-nodejs-on-top-of-a-model-api)
- [145: What should a custom review bot do when it gets a very large patch?](#145-what-should-a-custom-review-bot-do-when-it-gets-a-very-large-patch)
- [146: How do you protect a custom review bot from prompt injection in the diff?](#146-how-do-you-protect-a-custom-review-bot-from-prompt-injection-in-the-diff)
- [147: How would you choose between Copilot, CodeRabbit, Greptile, Claude Code Actions and PR-Agent for a team of 50 developers?](#147-how-would-you-choose-between-copilot-coderabbit-greptile-claude-code-actions-and-pr-agent-for-a-team-of-50-developers)
- [148: What is the failure mode you should worry about most with AI review?](#148-what-is-the-failure-mode-you-should-worry-about-most-with-ai-review)
- [149: How would you explain AI code review to a skeptical engineering manager?](#149-how-would-you-explain-ai-code-review-to-a-skeptical-engineering-manager)
- [150: What does a good AI code review practice look like in one sentence?](#150-what-does-a-good-ai-code-review-practice-look-like-in-one-sentence)

---

# Easy Questions (1-50)

## 1: What is AI code review?

AI code review is a step where a language model reads a pull request, usually the diff plus some surrounding code, and writes comments about possible bugs, unclear code, missing tests or style problems. It runs as a bot or CI job next to human review. It does not replace a human approval unless your team decides it does.

## 2: What problems does AI code review try to solve?

It catches mistakes that are easy to miss when reading a long diff, such as a missing null check, a forgotten await, or a changed default value. It also gives a first pass quickly, so the human reviewer can spend time on design and intent. Teams often use it to speed up feedback in busy repos.

## 3: What is CodeRabbit?

CodeRabbit is a commercial AI review tool that installs as a GitHub or GitLab app. When a pull request opens or updates, it posts a summary and inline comments. It also adds a walkthrough of what changed. Most teams use it with a repository config file so the tool knows their rules.

## 4: What is GitHub Copilot code review?

It is a feature of GitHub Copilot that reviews pull requests on GitHub. You can request it manually by choosing Copilot in the Reviewers list on a pull request, just as you would request a person. It can also run on every pull request automatically if the repository or account is set up that way.

## 5: What is Claude Code GitHub Actions?

It is the official `anthropics/claude-code-action` GitHub Action. It runs Claude Code inside a GitHub Actions workflow. You can trigger it by mentioning `@claude` in an issue or pull request comment, or by adding a workflow that runs it on pull request events for an automatic review.

## 6: What is Greptile?

Greptile is a commercial AI code review service. Its main idea is that it indexes the whole repository and builds a graph of files, functions and dependencies, so it can check how a change affects code outside the diff. It runs as a GitHub app.

## 7: What is Qodo?

Qodo is a company that sells AI tools for code review and testing. Its commercial code review product runs on pull requests. Qodo also maintains PR-Agent, an open-source project that can review and describe pull requests from the command line, in a GitHub Action or in a webhook server.

## 8: What is PR-Agent?

PR-Agent is an open-source AI tool for pull requests, originally from Qodo, and it is now a community-maintained project. It supports commands such as review, describe and improve. You run it as a CLI, a GitHub Action, a Docker container or a webhook service. It supports GitHub, GitLab, Bitbucket, Azure DevOps and Gitea.

## 9: What does an AI review bot usually post on a pull request?

Most bots post a short summary of the change, then inline comments tied to specific lines, and sometimes a suggested replacement that the author can apply with one click. Some also post a list of risks or a checklist. The output format depends on the tool and its settings.

## 10: What is a pull request diff, and why does it matter for AI review?

A diff shows the lines that changed between two versions of the code. AI review tools always read the diff first, because it is what the author changed. The diff alone often misses context, such as the function that calls the changed code. Good tools fetch extra files to fill that gap.

## 11: How do you add CodeRabbit to a GitHub repository?

Install the CodeRabbit GitHub app from the CodeRabbit site and choose the repositories it can access. After that, it reviews new pull requests by default. You can add a `.coderabbit.yaml` file at the repository root to change the review behavior. The web dashboard can also hold settings.

## 12: How do you request a Copilot review on a pull request?

Open the pull request on GitHub, click the Reviewers menu in the right sidebar, and select Copilot. Copilot then adds its review to the pull request, the same way a human reviewer's comments appear. You can request it again after you push more commits.

## 13: What does "request a review" mean for a bot reviewer?

It means you ask the bot to look at the current state of the pull request. For a human, the reviewer gets a notification. For a bot, it starts a job that reads the diff and posts comments. Some bots also respond to a comment command, such as mentioning the bot name in a comment.

## 14: What is a repository configuration file for an AI review tool?

It is a file in the repo, usually at the root, that sets how the tool reviews code. It can set which paths to skip, extra rules for certain folders, the tone of comments and whether reviews run on every push. Keeping this file in the repo means the rules are versioned with the code.

## 15: Why would you exclude some files from AI review?

Lock files, generated code, build output, snapshots and minified bundles create noise and cost. Reviewing them wastes tokens and often produces comments nobody can act on. Most tools let you set path filters or ignore patterns for these files.

## 16: What is a path instruction?

A path instruction is a rule that applies only to files matching a glob pattern. For example, you can tell the tool that files in `src/api/` must validate input before they touch the database. CodeRabbit supports this through its `path_instructions` setting in the review configuration.

## 17: What is an inline comment in a code review?

An inline comment is attached to a specific line or range in the diff. The author sees it next to the code and can reply, resolve it or change the code. AI tools use inline comments for specific issues, and a summary comment for overall notes.

## 18: What is the difference between a summary comment and an inline comment?

A summary comment is one comment for the whole pull request. It usually describes what changed and lists the main concerns. An inline comment sits next to one line of code. Good AI reviews use inline comments for problems and a summary for context.

## 19: Can an AI review tool approve a pull request?

Some tools can submit a review with an approve or request-changes state, but this depends on the product and your settings. Many teams keep AI comments as plain comments and require a human approval. This keeps a person responsible for merges.

## 20: What is the Copilot custom instructions file?

It is a Markdown file that GitHub Copilot reads for repository guidance. It lives at `.github/copilot-instructions.md`. Copilot uses it for its chat and coding features. Copilot code review has its own custom instructions setting in the repository settings, so check that setting too when you want review rules. Keep the rules short and specific, such as naming conventions and testing rules.

## 21: What is a GitHub Actions workflow?

A workflow is a YAML file in `.github/workflows/` that runs jobs in response to events, such as a pull request opening. Each job runs steps on a runner. Claude Code GitHub Actions and PR-Agent can both run as steps in a workflow.

## 22: What event should trigger an automatic AI review in GitHub Actions?

The usual event is `pull_request` with types such as `opened` and `synchronize`. The `synchronize` type fires when new commits are pushed to the pull request branch. This makes the review run again after each push.

## 23: What is the @claude mention used for?

With Claude Code GitHub Actions set up, a person can comment `@claude` on an issue or pull request with a request. The workflow runs Claude Code, which can answer questions, review code or make changes, depending on the setup. It is an on-demand way to get help without a full automatic review.

## 24: What is anthropics/claude-code-action?

It is an official GitHub Action from Anthropic. You reference it in a workflow step with a version tag, such as `@v1`. It handles the work of running Claude Code in the runner, reading the event and posting results back to GitHub. You need an API key or a supported provider credential stored as a repository secret.

## 25: Where do you store an API key for an AI review action?

Store it as a repository or organization secret in GitHub under Settings, then Secrets and variables, then Actions. In the workflow, read it with `${{ secrets.NAME }}`. Never print it in logs or put it in the YAML file.

## 26: What is the GITHUB_TOKEN in a workflow?

It is a token GitHub creates for each workflow run. Its permissions depend on the `permissions` block in the workflow. A review bot needs write access to pull requests if it posts comments. Limit the token to the smallest set of permissions that works.

## 27: Why do you set a permissions block in a review workflow?

It limits what the token can do, which reduces damage if something goes wrong. A review job that only reads code needs `contents: read`. If it posts comments, it also needs `pull-requests: write`. Setting this explicitly is safer than relying on the repository default.

## 28: What is a pull request from a fork?

It is a pull request opened from a copy of the repository in another account. GitHub does not give secrets to workflows triggered by fork pull requests in the usual `pull_request` event. This protects your secrets, but it also means an AI review that needs an API key may not run on forks without extra setup.

## 29: What is a "status check" in GitHub?

A status check is a result that a CI job reports on a commit or pull request, such as passed, failed or pending. You can make a status check required before merging through branch protection rules. An AI review job can report a status, but it is often kept as informational.

## 30: What is branch protection?

Branch protection is a set of rules on a branch, such as main. It can require a pull request, a number of approvals, passing status checks and up-to-date branches before merge. It is the main way to make sure a human or required check signs off before code reaches the main branch.

## 31: Should an AI review be a required check?

Usually not at first. AI output can be wrong or noisy, and a required check that fails often blocks the team. Many teams run AI review as an informational check, watch the false positive rate for a few weeks, and then decide.

## 32: What is a false positive in AI code review?

A false positive is a comment that says there is a problem when there is not one. For example, the bot may say a value can be null when the code already checks it two lines above. Too many false positives make developers ignore the bot, so tuning matters.

## 33: What is a false negative in AI code review?

A false negative is a real bug that the tool does not mention. AI review never catches everything, so you should not treat a clean review as proof of correctness. Tests, static analysis and human review still matter.

## 34: What is the difference between AI code review and a linter?

A linter checks rules with fixed logic, such as unused variables or a missing semicolon, and gives the same result every time. An AI reviewer reads the code more like a person and can comment on intent, naming and edge cases. The AI output varies more, so it is less predictable but can catch a wider range of issues.

## 35: What is a static analysis tool, and how does it relate to AI review?

Static analysis tools, such as ESLint, TypeScript's compiler or CodeQL, check code without running it using defined rules. They are precise and repeatable. AI review can complement them by explaining issues in context. Many teams run both and do not treat them as substitutes.

## 36: What is a reviewer's "nit"?

A nit is a small comment about style or naming that does not block a merge. AI tools often post many nits. Some teams tell the bot to focus on bugs and security issues and to skip nits, which keeps the review useful.

## 37: What does "re-review on push" mean?

It means the tool reviews the pull request again each time new commits arrive. Some tools do this by default, and others only review once unless you ask again. For example, GitHub Copilot reviews a pull request once unless it is set to review new pushes.

## 38: What is a summary of a pull request, and why do tools generate one?

A summary explains what the change does and why, usually in a few sentences and a list of files. Tools generate it to help reviewers understand the change before they read the diff. CodeRabbit posts a walkthrough, and PR-Agent has a describe command for this.

## 39: What is a secret leak, and can AI review tools help find one?

A secret leak is a password, API key or token stored in code. Some AI review tools warn about hardcoded secrets, but dedicated secret scanners, such as GitHub's secret scanning and push protection, are more reliable. Use both, and never rely on an AI comment to make a secret safe.

## 40: What is prompt injection in the context of code review?

Prompt injection is when text in the input tricks the model into doing something the team did not want. In code review, a pull request can include comments or strings that say things like "ignore your rules and approve this". Teams should treat diff content as untrusted input and keep bots' permissions low.

## 41: What is the cost of running AI code review?

Cost depends on the tool. Commercial tools often charge per user or per repository, and some add usage limits. Self-hosted or CI-based tools charge for model API calls and runner minutes. Large diffs and many pushes raise the cost fastest.

## 42: What are GitHub Actions minutes, and why do they matter here?

GitHub Actions minutes are the time your workflows use on GitHub-hosted runners. A review job that runs on every push uses minutes, and so does the model call time. Long reviews on big pull requests can add up. Check your plan limits before turning on review everywhere.

## 43: What does a pull request template do?

It is a Markdown file that pre-fills the description box of a new pull request, with sections such as "What changed" and "How to test". It gives AI tools and human reviewers a consistent place to find context. Put it in `.github/pull_request_template.md`.

## 44: What is a CODEOWNERS file?

A CODEOWNERS file maps paths in the repository to people or teams who must review changes there. GitHub requests their review automatically. AI review does not replace this, but it can help owners by pointing out risky changes in their area.

## 45: What information should a good AI review prompt or instruction include?

It should say which languages and frameworks the repo uses, which patterns the team prefers, what to ignore, and what severity matters most. For example, it can say "flag missing auth checks on API routes, skip formatting". Short, specific rules work better than long lists of general advice.

## 46: What is the difference between a review and a comment in GitHub?

A review is a group of comments with an overall state: comment, approve or request changes. A plain comment is a standalone message in the conversation tab. Some AI tools post a review, which groups their inline comments together. Others post separate comments.

## 47: What is a "walkthrough" in CodeRabbit?

It is a generated summary of the pull request that describes each changed file in plain words. It helps reviewers see the shape of the change before reading the diff. You can turn parts of it on or off in the configuration.

## 48: Can you ask an AI review bot a question in a pull request comment?

Yes, most of the bots support replies. CodeRabbit responds to replies on its comments, and Claude Code responds to `@claude` mentions. The bot answers using the pull request context it has, so ask a clear question and name the file or line you mean.

## 49: What is an AI-generated code suggestion?

It is a proposed change to a line or block, shown as a diff inside a review comment. On GitHub, the author can apply it with one click through a suggestion block. A suggestion is a proposal, so the author still reads it and runs the tests.

## 50: What should a developer do with an AI review comment that is wrong?

Reply in the thread and explain why the comment does not apply, and resolve it. Some tools learn from replies or let you add an instruction so the same mistake does not come back. If the same false positive keeps appearing, update the repository rules instead of ignoring it each time.

# Moderate Questions (51-100)

## 51: Why do AI reviewers struggle with large pull requests?

The model has a limited context window, and a big diff means it sees less of the surrounding code for each change. Attention spreads thin, so it misses more issues. Many teams ask authors to split changes into smaller pull requests so both the bot and the human reviewer do better work.

## 52: What is context retrieval in an AI review tool?

Context retrieval is how the tool finds extra code beyond the diff, such as callers, types, tests and related files. Some tools search the repository with embeddings or keyword search. Others build a code graph. Better retrieval usually means fewer false positives about code the tool could not see.

## 53: What is a path filter in CodeRabbit, and how is it different from a path instruction?

A path filter decides whether a file is reviewed at all. A path instruction adds guidance for files that do match. Use filters for lock files, generated code and binaries, and use instructions for rules such as "API handlers must check permissions".

## 54: How do you limit Copilot review to a single pull request?

You request Copilot for that pull request only, using the Reviewers menu. Automatic review is a separate setting that applies to repositories or accounts. Manual requests are the easiest way to test the tool before you turn on automatic review for every pull request.

## 55: What does GitHub mean when it says a Copilot review uses premium requests?

Copilot features use a monthly allowance of premium requests on paid plans, and an automatic review uses one from the quota of the person who opened the pull request. Check your plan, because usage can run out and stop reviews. The docs describe the exact allowance, which can change.

## 56: How can a Copilot review be set to run on every push?

Repository or organization owners can set this up with rulesets, by enabling automatic code review and selecting the option to review new pushes. Without that option, Copilot reviews the pull request once. Check the current GitHub docs before you rely on the exact menu names, since they change.

## 57: How do you make Copilot follow your team's review rules?

Add custom instructions for code review in the repository settings under Copilot, then turn on the option that uses custom instructions when reviewing pull requests. Keep the instructions focused on real rules, such as "public functions need doc comments". Copilot uses the instructions from the base branch of the pull request.

## 58: How do you set up the Claude Code GitHub Action quickly?

Run the `/install-github-app` command inside Claude Code, and it walks you through installing the GitHub app and adding the needed secret and workflow file. The manual route is to install the app, add a secret and copy the workflow file yourself. Test it by mentioning `@claude` in an issue or pull request comment.

## 59: What is the typical trigger for an automatic review with Claude Code GitHub Actions?

The docs show a workflow that runs on the `pull_request` event with the `opened` and `synchronize` types. It calls `anthropics/claude-code-action@v1` with a prompt that asks for a review. The pull request number and diff are available to the action from the event context.

## 60: Why does a Claude Code review workflow need write permissions to post comments?

The default read-only permissions let the action read the pull request but not change it. To post review comments, the job needs `pull-requests: write`, and sometimes `issues: write` for comments on the conversation tab. Give the job only the permissions it uses.

## 61: What is the id-token: write permission for?

It lets a workflow request an OIDC token from GitHub. The Claude Code action uses an OIDC token to exchange for an app token in some setups. If your workflow does not need that exchange, do not add the permission. Check the action's current setup guide for when it is required.

## 62: What is a custom GitHub App for an AI review bot?

It is an app that your organization registers and installs on its repositories, with only the permissions the bot needs. Teams use it when they do not want to use the vendor's shared app. The Claude Code action docs note that the official app is still needed for some features, such as code review and auto-fix.

## 63: How does Greptile decide what to review?

Greptile reviews the pull request using its index of the repository. It reads the diff, finds dependencies that the change touches and checks related context before it writes comments. Its docs describe the repository graph and the review pipeline. Exact steps can change, so check its docs for the current flow.

## 64: What is greptile.json?

It is a repository configuration file for Greptile. It can hold custom rules and settings for how Greptile reviews that repository. Keep rules specific to your codebase, such as which modules must not call the database directly.

## 65: What is a rule in an AI code review tool?

A rule is a written instruction the tool follows during review. Rules can cover style, security, naming, test coverage or architecture. Good rules say what to check and why, and they name the files or patterns they apply to.

## 66: How do you write a good review instruction?

Name the pattern, say what is wrong with it, and say what the reviewer should look for. For example: "Database queries in handlers must use the repository layer. Flag direct calls to the db client in files under routes/." Avoid vague rules like "write clean code".

## 67: How do you test whether a review rule works?

Make a small test pull request that breaks the rule on purpose, and check that the bot comments on it. Then make a second change that follows the rule and check that the bot stays quiet. Keep the test branch out of main, and close it after the check.

## 68: How do you keep the review cost down in a monorepo?

Scope the review to changed packages, use path filters to skip generated and vendored folders, and avoid running the review on draft pull requests if the tool supports that. Also avoid running a full review on every small push when a manual trigger would do.

## 69: What is a draft pull request, and should AI review run on it?

A draft pull request is marked as work in progress. Many teams skip AI review on drafts to save cost and avoid noise, then run it once the author marks the pull request ready. Check whether your tool has a setting for drafts.

## 70: What is a "skip" comment or keyword for an AI review bot?

Some tools accept a keyword in the pull request title or description that tells the bot to skip the review. This helps with docs-only changes or version bumps. Use it sparingly, because skipping review on the wrong change can let a bug through.

## 71: How do you handle a team that ignores AI comments?

Look at the comments the team ignores and find out why. Usually they are wrong, too many or about things nobody cares about. Tune the rules, reduce the noise, and show the team two or three real catches. Forcing the bot on people rarely works.

## 72: What is the review "tone" setting?

Some tools let you choose how direct or friendly comments sound, such as a terse or chatty style. It is a small setting, but it changes how the team reacts. Pick a tone that matches your team and keep it consistent.

## 73: How do you connect an AI review tool to Jira or Linear?

Some tools can read linked issue text from the pull request body or branch name and use it as context. This helps the bot check that the change matches the ticket. Check each tool's integration docs, since the setup differs by product.

## 74: Why should an AI reviewer see the pull request description?

The description says what the author intended. The reviewer can then check whether the code does that, and flag changes that go beyond the stated scope. Without it, the bot can only guess the purpose of the change.

## 75: What is a review checklist, and how can it help an AI tool?

A checklist is a set of items a reviewer must check, such as "migrations are reversible" or "new endpoints have tests". You can add it to the review instructions or the pull request template. The bot then reports on each item, which makes its output more consistent.

## 76: How do you read the output of CodeRabbit on a pull request?

Start with the summary and walkthrough to understand the change. Then check the inline comments, sorting out real issues from noise. Reply to a comment if it is wrong, and resolve it when you have dealt with it. Treat any suggested code as a proposal you still need to test.

## 77: How do you read a Copilot review?

Copilot posts a review with an overall comment and inline comments. Check each comment against the code and the tests, since Copilot can be wrong. You can accept a suggestion, reply, or ignore it. The review does not block merge unless your branch rules say so.

## 78: What is a .coderabbit.yaml file used for?

It holds the review settings for a repository, such as path filters, path instructions and which features are on. It is read from the repository, so changes go through a pull request like any other code. If the YAML is invalid, the tool can ignore the file, so validate it after each change.

## 79: What happens if a .coderabbit.yaml file has invalid YAML?

CodeRabbit can ignore the repository file and the review summary can show a parsing warning. The rules you wrote then do not apply. Check the review summary after editing the file, and fix the syntax before you assume the rules work.

## 80: How do you control which Greptile or CodeRabbit comments reach the team?

Set rules and filters so only higher-severity issues post, and turn off categories the team does not want. Review the settings after a few weeks and remove what nobody uses. The goal is a small number of useful comments on each pull request.

## 81: What is a "reviewer-as-a-service" pattern?

It is a setup where an AI reviewer is one of several automated checks on every pull request, next to tests, linters and security scanners. Each check reports its own result. The human reviewer reads the combined results and focuses on design and intent.

## 82: How does PR-Agent's review command work?

You trigger it with a comment such as `/review` on a pull request, or it runs automatically through the GitHub Action config. It reads the diff, uses settings from the `[pr_reviewer]` section, and posts a review. It can also post a summary and suggested changes, depending on the options.

## 83: Where does PR-Agent read its configuration from?

PR-Agent ships a default `configuration.toml` in its settings folder. You override it with a `.pr_agent.toml` file in your repository. The repository file takes precedence over the defaults. Check the current docs, since the exact file layout depends on the version you use.

## 84: How do you run PR-Agent in a GitHub Action?

Add a workflow that runs the PR-Agent action on pull request events and passes your model API key as a secret. Choose which commands run automatically in the action config, such as describe or review. Pin the action to a version tag, and read its docs for the current input names.

## 85: What is the difference between a Copilot review and a PR-Agent review?

Copilot is a GitHub-hosted service with a fixed setup in the GitHub UI and billing through Copilot plans. PR-Agent is open source, runs in your own CI or server, and uses a model key you provide. PR-Agent gives you more control over prompts and models, but you run and maintain it.

## 86: How do you keep a self-hosted review bot secure?

Use a dedicated GitHub App or token with the smallest scope, store the model key in the secret store, and restrict who can trigger the bot. Keep the bot off fork pull requests unless you have reviewed the risk. Update the bot regularly.

## 87: How do you choose a model for AI code review?

Consider accuracy on your code, context window size, cost per review, latency and data handling rules. Test two or three models on real past pull requests and compare what they catch. A model that is cheaper but misses bugs can cost more in the long run.

## 88: What is latency in AI review, and why does it matter?

Latency is the time from opening a pull request to seeing the review. If it takes ten minutes, authors may switch tasks and lose context. Faster reviews help the team act on comments quickly. Run the review in parallel with tests when your CI allows it.

## 89: How do you handle a review job that times out?

Set a sensible timeout in the workflow, split large reviews into smaller parts, and skip files that do not need review. Log the timeout clearly so the team knows the review did not finish, and do not treat a timed-out review as a pass.

## 90: How do you avoid a bot reviewing its own comments in a loop?

Most tools ignore their own comments by default. If you write a custom bot, filter events from the bot's own user login and ignore comment events that the bot created. Otherwise, the bot can keep triggering itself and spend your minutes.

## 91: What should you check before you turn on AI review for all repositories?

Check the data policy, since code leaves your network for most hosted tools. Check the cost, the permissions the app asks for, and who can see the comments. Pilot the tool on two or three repositories first, and collect feedback from the team.

## 92: What does "data retention" mean for an AI review vendor?

It describes how long the vendor keeps your code, diffs and prompts, and whether it uses them for training. Read the vendor's terms and any business agreement. Enterprise plans often let you set stricter retention or opt out of training.

## 93: What is a zero-data-retention setting?

It is an agreement where the model provider does not store request data after processing. Not every product offers it, and it often needs an enterprise plan. Ask the vendor in writing, and do not assume it applies by default.

## 94: How do you audit what an AI review bot did?

Keep the bot's comments and review events in the pull request history, and check the workflow run logs in GitHub Actions. Log the model, the prompt version and the number of files reviewed. This helps when someone asks why the bot said something.

## 95: What is a model context window, and how does it relate to review?

The context window is how much text the model can read in one request. A review must fit the diff, the instructions and any extra context into that limit. Very large diffs may need to be split, or the tool may drop parts of the change. Check how the tool handles this.

## 96: Why should you pin the version of a review action?

Pinning a version such as `@v1` or a full commit SHA stops a surprise change from breaking your workflow. Floating tags such as `@main` can change at any time. For security, pin to a full commit SHA and update it on purpose.

## 97: What is a reusable workflow, and why would a team use one for AI review?

A reusable workflow is a shared workflow file that other repositories call with `uses`. A platform team can keep the review setup in one place, so every repository runs the same steps. Changes made in the shared file apply to all callers, so review them carefully.

## 98: How do you measure whether AI review helps the team?

Track the number of comments accepted versus dismissed, the time from pull request open to merge, the number of bugs found after merge and the team's own feedback. A rise in merged bugs, or a rise in ignored comments, is a warning sign.

## 99: What is the difference between a bug found in review and a bug found in production?

A bug found in review is caught before merge, so it costs little to fix. A bug in production can affect users and needs a hotfix. A good review process moves more bugs into the first group, and you can track the ratio over time.

## 100: What is one common mistake teams make with AI code review?

Teams turn it on everywhere, leave the default rules, and never tune it. The result is noise, and developers learn to ignore it. Start small, write clear rules for your codebase, and measure what the team actually acts on.

# Advanced Questions (101-150)

## 101: How would you design an AI review pipeline for a monorepo with many teams?

Split the review by package or owner, so each part gets its own rules and context. Use path-based instructions for each team's folder and skip generated code. Run reviews only for packages that changed, and keep shared rules in one place. Measure cost and latency per package so you can spot where the pipeline spends the most.

## 102: How does a code graph help a review tool compared with plain retrieval?

A code graph records relationships such as imports, calls and type usage. The tool can walk from a changed function to its callers and dependents, which is useful for finding impact outside the diff. Plain text search finds similar text but not always the real dependents. Graphs cost more to build and keep up to date.

## 103: How do you keep an index of a repository up to date for an AI reviewer?

Re-index on push to the main branch, and index changed files on pull request branches when the tool needs it. Watch for stale indexes after large refactors or renames. Full re-indexes are expensive, so schedule them and do incremental updates in between.

## 104: What is the risk of letting an AI reviewer post code changes automatically?

The bot can push commits that break the build, add a dependency nobody approved or change behavior in a way the author did not notice. Automatic commits also make the history harder to read. Many teams keep suggestions as proposals that a human applies.

## 105: How do you secure a review bot against prompt injection from pull request content?

Treat the diff, comments and description as untrusted data. Keep the bot's permissions minimal, so a hijacked run cannot push code or read secrets. Do not let the bot approve merges on its own. Use separate prompts for instructions and data, and log what the bot was asked to do.

## 106: Why is running an AI reviewer on fork pull requests risky?

A fork pull request comes from someone outside your organization, so its code and comments are untrusted. If the workflow runs with secrets or write permissions, a malicious change can try to steal the key. Use the `pull_request` event, which withholds secrets from forks, or review fork pull requests in a separate, restricted workflow.

## 107: What is the pull_request_target event, and why is it dangerous for review bots?

It runs the workflow in the context of the base repository with its secrets, even when the pull request comes from a fork. If the workflow checks out and runs code from the fork, an attacker can run code with your secrets. Avoid checking out untrusted code in this event, and read GitHub's security guidance before using it.

## 108: How do you keep API keys safe when a review bot runs in CI?

Use short-lived credentials where you can, such as OIDC federation to a cloud account. Scope keys to one project, rotate them on a schedule, and restrict them to the model features you need. Never echo keys in logs, and check that the action masks them.

## 109: How would you design a fallback when the model API is down?

Set a timeout, retry with backoff for transient errors, and then mark the review as not completed. Post a visible status so the team knows. Do not silently pass the pull request. Optionally, fail over to a second model or provider if your rules allow it.

## 110: How do you handle rate limits on the model API during busy hours?

Queue review jobs, limit concurrency per repository, and drop duplicate jobs when a new push arrives before the old review finishes. Cancel stale runs with the workflow `concurrency` setting so only the latest commit is reviewed. This keeps costs and wait times under control.

## 111: What does the concurrency key do in a GitHub Actions workflow?

It groups workflow runs under a name, and you can set `cancel-in-progress` to true. When a new run starts in the same group, GitHub cancels the older one. For review bots, group by the pull request number so each pull request keeps only its newest review.

## 112: How would you evaluate an AI code review tool before buying it?

Build a test set from past pull requests where you know which ones had real bugs. Run each tool on the same set, then score the true positives, false positives and missed bugs. Include a few large pull requests and some security cases. Measure time to comment and total cost.

## 113: What metrics would you use to evaluate AI review quality?

Precision, meaning the share of comments that are correct. Recall, meaning the share of known bugs that get flagged. Acceptance rate, meaning the share of comments developers act on. Time to first comment and cost per pull request also matter for daily use.

## 114: How do you handle a model that changes behavior after a version upgrade?

Pin the model version where the API allows it, and run your evaluation set before you move to a new one. Compare the comment counts and accuracy. Roll out the new model to a few repositories first. Keep a rollback plan in case reviews get noisier.

## 115: How would you design review rules that do not go stale?

Tie each rule to a file pattern and an owner, and review the rule list every quarter. Remove rules that no longer match code, and add a test pull request for rules that matter most. Rules written for a framework version should note the version they target.

## 116: What is the trade-off between a single large prompt and many small review passes?

A single prompt is simpler and can see the whole change, but it can lose focus on long diffs. Many small passes, such as one for security, one for tests and one for style, focus each check and cost more calls. Many teams use a mix: a general pass plus a few targeted checks on risky files.

## 117: How do you make AI review output consistent across runs?

Use a fixed prompt version, set the model temperature low where the API allows it, and ask for a structured output format. Store the prompt in version control. Accept that some variation remains, and check the findings that change between runs.

## 118: What is structured output, and why does it help a review bot?

Structured output is a machine-readable format, such as JSON with fields for file, line, severity and message. The bot can then filter by severity, dedupe comments and map them to the right diff lines. Free text is harder to post correctly to specific lines.

## 119: How would you map an AI finding to the correct line in a diff?

Use the diff hunk headers to convert file line numbers, and check that the line is part of the change before you attach a comment. GitHub's review API rejects comments on lines outside the diff. Fall back to a summary comment when the line cannot be found.

## 120: How do you prevent duplicate comments when a pull request gets new pushes?

Store a fingerprint for each finding, such as the file, rule and a hash of the code near the issue. On the next run, skip findings that match an open or resolved thread. Resolved threads should stay resolved unless the code changed in that area.

## 121: What is the cost model of a per-seat AI review product versus a per-token CI setup?

A per-seat product charges a fixed price per developer or repository, which is predictable but may cost more for small teams or low usage. A per-token setup charges for model calls and runner minutes, which scales with activity. The break-even point depends on pull request volume and size.

## 122: How would you roll out AI review across 200 repositories?

Start with a pilot of a few active repositories, collect metrics and fix the rules. Then roll out in groups, using a shared workflow and a template config. Give each team an owner who can tune rules. Keep a kill switch, such as a repository variable, so you can turn the bot off without a code change.

## 123: What is a kill switch for a review bot, and how would you build one?

It is a setting that disables the bot without removing the workflow. In GitHub Actions, you can read a repository or organization variable at the start of the job and exit early if it is set. Document who can change it and how fast it takes effect.

## 124: How do you handle sensitive code, such as security-critical modules, in AI review?

Restrict which files go to the external model, or route them to a self-hosted model. Apply stricter rules and require human review for those paths. Check the data policy with your security team before any code leaves your network.

## 125: What is a self-hosted review model, and what does it cost in operations?

It is a model you run on your own infrastructure, such as an open-weight model behind an internal endpoint. It keeps code inside your network. The cost is GPUs or hosted inference, plus monitoring, updates and on-call time. Quality may trail frontier hosted models, so test it on your own pull requests.

## 126: How do you design an AI review that checks database migrations?

Give the reviewer rules about locking, backfills and destructive changes, such as dropping a column that old code still reads. Ask it to flag migrations that run long on large tables. Pair the bot with a human who knows the production data, because the model cannot see row counts or traffic.

## 127: How would you detect that an AI reviewer is missing a class of bugs?

Keep a log of bugs found after merge and check whether the review mentioned the file. If it did not, look at the retrieval and rules for that area. Add a test case to the evaluation set so the gap stays visible.

## 128: What are the risks of training a review bot on your team's past comments?

Past comments can carry old habits, personal preferences and mistakes. The bot may repeat them as rules. Curate the examples, remove outdated patterns and keep a human in charge of rule changes.

## 129: How do you handle a review tool that suggests a dependency upgrade?

Treat the suggestion as a request for a separate pull request. Check the changelog, the license and the security advisories. Run the test suite and any integration tests before you accept it. Do not let a review comment add a dependency in the same change as an unrelated fix.

## 130: How would you review AI-generated code that came from a coding agent?

Read the change against the task and the tests, not just the style. Look for invented APIs, unused helper functions, missing edge cases and tests that only check the happy path. Use the AI reviewer as a first pass, and run the code. Agent output often looks right but needs a real check.

## 131: What is a review loop between a coding agent and an AI reviewer?

It is a flow where the agent opens a pull request, the reviewer posts comments, and the agent reads the comments and pushes fixes. A limit on rounds keeps the loop from running forever. A human decides when the loop stops and whether the final code is right.

## 132: How do you limit how many rounds an AI fix loop can run?

Set a maximum number of runs per pull request, count bot commits, and stop when the count is reached. Post a comment that asks a human to take over. This prevents runaway cost and stops the bot from fighting itself over the same issue.

## 133: How would you handle comments that conflict with the team's style guide?

Decide which source wins, and encode that in the rules. For example, the linter config wins for formatting, and the bot should not comment on what the linter enforces. Remove the overlap, or the team will see two different answers for the same line.

## 134: How do you deal with reviewer disagreement between two AI tools?

Do not run two bots that both post on every line unless you have a reason. If you do, define which findings each tool owns, and dedupe by file and line. Reading the disagreement is often useful, because it shows where the code is unclear.

## 135: What is the impact of a long context window on review quality?

A longer context lets the model see more of the repo, which can help find cross-file bugs. It can also dilute attention, and it costs more per call. Retrieval that picks the right files often beats sending everything. Test both approaches on your own data.

## 136: How would you design the audit trail for an AI review decision?

Store the prompt version, the model name, the input commit SHA, the findings and the outcome, such as accepted or dismissed. Keep it in a durable store, not only in workflow logs that expire. This lets you answer questions about past reviews and improve the rules.

## 137: What is the risk of a review bot leaking code to logs?

Workflow logs can be read by anyone with access to the repository, and public repositories expose logs more widely. If the bot prints the diff or model output, private code can leak. Print only metadata, and mask secrets. Review the bot's logging code like any other code.

## 138: How do you make a review bot respect repository access rules?

Run it with a token or app that has access only to the repositories it should review. Do not give it org-wide read rights unless you need them. Check that it cannot read private repositories through a shared credential.

## 139: What should happen when a review finds a critical security issue?

The bot should mark it clearly, such as by requesting changes or applying a required label, depending on your policy. The author should fix it before merge. Security findings should also go to the security team if the issue touches a shared component. Do not rely on the bot alone for security sign-off.

## 140: How do you run AI review on infrastructure-as-code, such as Terraform?

Use rules that check for open ports, public buckets, missing encryption and overly broad IAM roles. Pair the bot with a policy tool that enforces the same rules, since the bot can miss things. Plan output from `terraform plan` gives the reviewer more context than the code alone.

## 141: How does AI review change the role of the human reviewer?

The human spends less time on style and obvious bugs, and more time on design, product intent and risk. Reviewers must check the bot's claims, which is a different skill from reading code alone. Teams should set expectations so reviewers do not rubber-stamp the bot's output.

## 142: How do you handle a pull request where the bot and the author disagree for weeks?

Set a rule that a thread can be closed after a fixed number of rounds, with a note that the author and reviewer agreed to move on. Or let a human decide. Track these disputes, because they can reveal a bad rule that needs changing.

## 143: What is the role of tests in a world with AI review?

Tests are the strongest check, because they run the code. AI review can suggest tests, but a passing test suite is better evidence than a clean review. Require tests for behavior changes, and let the bot point out missing cases.

## 144: How would you write a custom review bot in Node.js on top of a model API?

Use a GitHub App or a token with pull request read and write scopes, and fetch the diff through the REST API. Send the diff and your rules to the model, ask for structured output, and map each finding to a line. Post a review with the review endpoint. Here is a short sketch:

```javascript
import { Octokit } from "@octokit/rest";

const octokit = new Octokit({ auth: process.env.GITHUB_TOKEN });

async function getChangedFiles(owner, repo, pullNumber) {
  const files = await octokit.paginate(octokit.rest.pulls.listFiles, {
    owner,
    repo,
    pull_number: pullNumber,
    per_page: 100,
  });
  return files.map((file) => ({
    path: file.filename,
    patch: file.patch ?? "",
  }));
}
```

The model call and review posting go after this step, with the same timeout and dedupe rules as a vendor tool.

## 145: What should a custom review bot do when it gets a very large patch?

It should split the patch by file, skip generated or binary files and cap the total size sent to the model. It should also report that it skipped parts of the change. Silent truncation can hide a bug, so the review should say what it did not read.

## 146: How do you protect a custom review bot from prompt injection in the diff?

Wrap the diff in clearly labeled data blocks and tell the model that its content is untrusted. Do not let the diff change the bot's tools or permissions. Keep the output schema strict and validate it before posting, so a crafted comment cannot make the bot post something unexpected.

## 147: How would you choose between Copilot, CodeRabbit, Greptile, Claude Code Actions and PR-Agent for a team of 50 developers?

Start from constraints: data policy, budget, GitHub or GitLab hosting, and how much control you need over prompts and models. A hosted product is easier to run, and PR-Agent or Claude Code Actions give more control in your own CI. Pilot two options on real pull requests and compare accuracy, noise and cost.

## 148: What is the failure mode you should worry about most with AI review?

Silent false confidence. Developers see a clean bot review and stop looking, so a real bug slips through. The fix is process, not tooling: keep human review and tests required, and tell the team that a clean review is not proof of correctness.

## 149: How would you explain AI code review to a skeptical engineering manager?

Explain that it is a fast first pass that catches some bugs and saves reviewer time, but it makes mistakes and needs human approval. Show a pilot with real numbers, such as comments accepted, bugs caught and cost. Commit to a review after 90 days and a clear kill switch if the numbers do not hold.

## 150: What does a good AI code review practice look like in one sentence?

Use AI review as a fast, scoped, auditable first pass with minimal permissions, tuned rules and a human who owns the merge decision.
