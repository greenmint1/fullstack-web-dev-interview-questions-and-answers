# Amazon Q Developer Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers: 50 easy, 50 moderate and 50 advanced. The answers target Amazon Q Developer as it stands in December 2026. The IDE plugins and paid subscriptions are in an end-of-support window that ends on April 30, 2027, and Kiro is the successor product. Where a detail may change or depends on the version, the answer says so.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Amazon Q Developer?](#1-what-is-amazon-q-developer)
- [2: Who is Amazon Q Developer for?](#2-who-is-amazon-q-developer-for)
- [3: What was Amazon Q Developer called before?](#3-what-was-amazon-q-developer-called-before)
- [4: What is the current status of the Q Developer IDE plugins?](#4-what-is-the-current-status-of-the-q-developer-ide-plugins)
- [5: What is Kiro, and how does it relate to Amazon Q Developer?](#5-what-is-kiro-and-how-does-it-relate-to-amazon-q-developer)
- [6: What happened to the Q Developer command line tool?](#6-what-happened-to-the-q-developer-command-line-tool)
- [7: Which editors did the Q Developer plugins support?](#7-which-editors-did-the-q-developer-plugins-support)
- [8: What are inline code suggestions?](#8-what-are-inline-code-suggestions)
- [9: How do you accept or reject an inline suggestion?](#9-how-do-you-accept-or-reject-an-inline-suggestion)
- [10: What is the chat panel?](#10-what-is-the-chat-panel)
- [11: What is the difference between the Free tier and the Pro tier?](#11-what-is-the-difference-between-the-free-tier-and-the-pro-tier)
- [12: How do you sign in to Q Developer in an IDE?](#12-how-do-you-sign-in-to-q-developer-in-an-ide)
- [13: What is an AWS Builder ID?](#13-what-is-an-aws-builder-id)
- [14: What role does IAM Identity Center play in Q Developer?](#14-what-role-does-iam-identity-center-play-in-q-developer)
- [15: What is the Q Developer command line tool used for?](#15-what-is-the-q-developer-command-line-tool-used-for)
- [16: What does the q translate command do?](#16-what-does-the-q-translate-command-do)
- [17: What are slash commands in Q Developer chat?](#17-what-are-slash-commands-in-q-developer-chat)
- [18: What does the /test command do?](#18-what-does-the-test-command-do)
- [19: What does the /doc command do?](#19-what-does-the-doc-command-do)
- [20: What does the /dev command do?](#20-what-does-the-dev-command-do)
- [21: What is a code reference?](#21-what-is-a-code-reference)
- [22: What is the security scan feature?](#22-what-is-the-security-scan-feature)
- [23: Which programming languages does Q Developer support?](#23-which-programming-languages-does-q-developer-support)
- [24: How does Q Developer relate to AWS services?](#24-how-does-q-developer-relate-to-aws-services)
- [25: Is Amazon Q Developer the same as Amazon Q Business?](#25-is-amazon-q-developer-the-same-as-amazon-q-business)
- [26: What is code transformation in Q Developer?](#26-what-is-code-transformation-in-q-developer)
- [27: What does a Java upgrade with Q Developer look like?](#27-what-does-a-java-upgrade-with-q-developer-look-like)
- [28: What is workspace context?](#28-what-is-workspace-context)
- [29: What does @workspace do in chat?](#29-what-does-workspace-do-in-chat)
- [30: What are project rules?](#30-what-are-project-rules)
- [31: Can Q Developer work with code that is not open in the editor?](#31-can-q-developer-work-with-code-that-is-not-open-in-the-editor)
- [32: Does Q Developer need an internet connection?](#32-does-q-developer-need-an-internet-connection)
- [33: How do you turn off inline suggestions?](#33-how-do-you-turn-off-inline-suggestions)
- [34: What is a good first step when you start using Q Developer?](#34-what-is-a-good-first-step-when-you-start-using-q-developer)
- [35: What data does Q Developer send to AWS?](#35-what-data-does-q-developer-send-to-aws)
- [36: What is the difference between suggestions and chat?](#36-what-is-the-difference-between-suggestions-and-chat)
- [37: How do you ask Q Developer to explain selected code?](#37-how-do-you-ask-q-developer-to-explain-selected-code)
- [38: Can Q Developer generate code from a comment?](#38-can-q-developer-generate-code-from-a-comment)
- [39: What is a common mistake when you first use AI code suggestions?](#39-what-is-a-common-mistake-when-you-first-use-ai-code-suggestions)
- [40: What does the IDE plugin show when a suggestion is blocked?](#40-what-does-the-ide-plugin-show-when-a-suggestion-is-blocked)
- [41: What is spec-driven development in Kiro?](#41-what-is-spec-driven-development-in-kiro)
- [42: What is Kiro IDE?](#42-what-is-kiro-ide)
- [43: How do teams move from Q Developer to Kiro?](#43-how-do-teams-move-from-q-developer-to-kiro)
- [44: What is the end of support date for Q Developer IDE plugins?](#44-what-is-the-end-of-support-date-for-q-developer-ide-plugins)
- [45: When did new Q Developer sign-ups close?](#45-when-did-new-q-developer-sign-ups-close)
- [46: Can an existing Pro subscription still add seats?](#46-can-an-existing-pro-subscription-still-add-seats)
- [47: Can you still use Q Developer in the AWS console?](#47-can-you-still-use-q-developer-in-the-aws-console)
- [48: What is Q Developer in Slack and Microsoft Teams used for?](#48-what-is-q-developer-in-slack-and-microsoft-teams-used-for)
- [49: What is a code transformation plan?](#49-what-is-a-code-transformation-plan)
- [50: Why do interviewers ask about the rename and end of support?](#50-why-do-interviewers-ask-about-the-rename-and-end-of-support)

### Moderate Questions (51-100)

- [51: How do you keep Q Developer away from files you do not want it to read?](#51-how-do-you-keep-q-developer-away-from-files-you-do-not-want-it-to-read)
- [52: How do project rules work in a monorepo?](#52-how-do-project-rules-work-in-a-monorepo)
- [53: What makes a good prompt for Q Developer chat?](#53-what-makes-a-good-prompt-for-q-developer-chat)
- [54: How do you use chat to debug an error message?](#54-how-do-you-use-chat-to-debug-an-error-message)
- [55: How do you use Q Developer to write an AWS Lambda function?](#55-how-do-you-use-q-developer-to-write-an-aws-lambda-function)
- [56: How can Q Developer help with infrastructure as code?](#56-how-can-q-developer-help-with-infrastructure-as-code)
- [57: How should you review an IAM policy written by the assistant?](#57-how-should-you-review-an-iam-policy-written-by-the-assistant)
- [58: How do you use Q Developer to write SQL?](#58-how-do-you-use-q-developer-to-write-sql)
- [59: How do you generate a shell command from plain English safely?](#59-how-do-you-generate-a-shell-command-from-plain-english-safely)
- [60: How do you set up Q Developer for a team with AWS Identity Center?](#60-how-do-you-set-up-q-developer-for-a-team-with-aws-identity-center)
- [61: How do admins control which features a team can use?](#61-how-do-admins-control-which-features-a-team-can-use)
- [62: How do code references work for compliance teams?](#62-how-do-code-references-work-for-compliance-teams)
- [63: How does the security scan fit into a development workflow?](#63-how-does-the-security-scan-fit-into-a-development-workflow)
- [64: What kind of findings does the security scan report?](#64-what-kind-of-findings-does-the-security-scan-report)
- [65: How do you triage a security finding from the scan?](#65-how-do-you-triage-a-security-finding-from-the-scan)
- [66: What are the steps to run a Java upgrade with Q Developer?](#66-what-are-the-steps-to-run-a-java-upgrade-with-q-developer)
- [67: How does a .NET modernization with Q Developer work?](#67-how-does-a-net-modernization-with-q-developer-work)
- [68: What are the limits of code transformation?](#68-what-are-the-limits-of-code-transformation)
- [69: Should Q Developer be part of your CI pipeline?](#69-should-q-developer-be-part-of-your-ci-pipeline)
- [70: How does Q Developer compare with GitHub Copilot?](#70-how-does-q-developer-compare-with-github-copilot)
- [71: When would you choose Kiro over Q Developer?](#71-when-would-you-choose-kiro-over-q-developer)
- [72: How do you plan a migration from Q Developer to Kiro?](#72-how-do-you-plan-a-migration-from-q-developer-to-kiro)
- [73: What changed in configuration paths when moving to Kiro CLI?](#73-what-changed-in-configuration-paths-when-moving-to-kiro-cli)
- [74: What is MCP, and how does it relate to the CLI?](#74-what-is-mcp-and-how-does-it-relate-to-the-cli)
- [75: How do you add an MCP server to the CLI?](#75-how-do-you-add-an-mcp-server-to-the-cli)
- [76: What is a custom agent in the CLI?](#76-what-is-a-custom-agent-in-the-cli)
- [77: How do you limit what a CLI agent can do?](#77-how-do-you-limit-what-a-cli-agent-can-do)
- [78: How do you debug a plugin that does not show suggestions?](#78-how-do-you-debug-a-plugin-that-does-not-show-suggestions)
- [79: How do you handle a corporate proxy with Q Developer?](#79-how-do-you-handle-a-corporate-proxy-with-q-developer)
- [80: What are usage limits, and how do you check them?](#80-what-are-usage-limits-and-how-do-you-check-them)
- [81: How do you control costs for a team on the Pro tier?](#81-how-do-you-control-costs-for-a-team-on-the-pro-tier)
- [82: How does Q Developer use foundation models?](#82-how-does-q-developer-use-foundation-models)
- [83: Is Q Developer the same as calling Amazon Bedrock directly?](#83-is-q-developer-the-same-as-calling-amazon-bedrock-directly)
- [84: What is a customization in Q Developer?](#84-what-is-a-customization-in-q-developer)
- [85: How do you set up a customization?](#85-how-do-you-set-up-a-customization)
- [86: How do you improve bad suggestions in practice?](#86-how-do-you-improve-bad-suggestions-in-practice)
- [87: How do you use /test and still get good tests?](#87-how-do-you-use-test-and-still-get-good-tests)
- [88: How do you use /doc without shipping wrong documentation?](#88-how-do-you-use-doc-without-shipping-wrong-documentation)
- [89: How do you use Q Developer for a code review?](#89-how-do-you-use-q-developer-for-a-code-review)
- [90: How should a team handle licensing questions for generated code?](#90-how-should-a-team-handle-licensing-questions-for-generated-code)
- [91: How do you use Q Developer to migrate Python 2 code to Python 3?](#91-how-do-you-use-q-developer-to-migrate-python-2-code-to-python-3)
- [92: How do you check that a suggested library is real?](#92-how-do-you-check-that-a-suggested-library-is-real)
- [93: Can Q Developer find secrets in the code?](#93-can-q-developer-find-secrets-in-the-code)
- [94: How do you stop a team from relying too much on generated code?](#94-how-do-you-stop-a-team-from-relying-too-much-on-generated-code)
- [95: How do you ask Q Developer to write a regular expression?](#95-how-do-you-ask-q-developer-to-write-a-regular-expression)
- [96: How do you use Q Developer in a team with mixed IDEs?](#96-how-do-you-use-q-developer-in-a-team-with-mixed-ides)
- [97: What are Kiro steering files?](#97-what-are-kiro-steering-files)
- [98: How do Kiro specs turn a request into work?](#98-how-do-kiro-specs-turn-a-request-into-work)
- [99: How would you write a good requirement for a Kiro spec?](#99-how-would-you-write-a-good-requirement-for-a-kiro-spec)
- [100: How do you move an existing project's workflow into Kiro?](#100-how-do-you-move-an-existing-projects-workflow-into-kiro)

### Advanced Questions (101-150)

- [101: How does Q Developer work at a high level?](#101-how-does-q-developer-work-at-a-high-level)
- [102: How does the assistant choose which context to send?](#102-how-does-the-assistant-choose-which-context-to-send)
- [103: Why does latency matter for inline suggestions?](#103-why-does-latency-matter-for-inline-suggestions)
- [104: How might a code reference check work internally?](#104-how-might-a-code-reference-check-work-internally)
- [105: How does data retention differ across tiers?](#105-how-does-data-retention-differ-across-tiers)
- [106: How do you roll out Q Developer to 1,000 developers securely?](#106-how-do-you-roll-out-q-developer-to-1000-developers-securely)
- [107: What permissions does an admin need to manage Q Developer?](#107-what-permissions-does-an-admin-need-to-manage-q-developer)
- [108: A suggestion adds an insecure SQL query. What do you do?](#108-a-suggestion-adds-an-insecure-sql-query-what-do-you-do)
- [109: How do you plan a Java 8 to Java 21 upgrade for a large monolith?](#109-how-do-you-plan-a-java-8-to-java-21-upgrade-for-a-large-monolith)
- [110: How do you guard against drift from generated infrastructure code?](#110-how-do-you-guard-against-drift-from-generated-infrastructure-code)
- [111: How do you choose between Q Developer and Kiro for a team that uses spec-driven work?](#111-how-do-you-choose-between-q-developer-and-kiro-for-a-team-that-uses-spec-driven-work)
- [112: How do you measure whether an AI coding tool helps?](#112-how-do-you-measure-whether-an-ai-coding-tool-helps)
- [113: What happens when the workspace is a large multi-root project?](#113-what-happens-when-the-workspace-is-a-large-multi-root-project)
- [114: How do you deal with large files that exceed the context window?](#114-how-do-you-deal-with-large-files-that-exceed-the-context-window)
- [115: Why can two runs of the same prompt give different answers?](#115-why-can-two-runs-of-the-same-prompt-give-different-answers)
- [116: How does agentic coding change code review?](#116-how-does-agentic-coding-change-code-review)
- [117: What is prompt injection, and why does it matter for coding agents?](#117-what-is-prompt-injection-and-why-does-it-matter-for-coding-agents)
- [118: What are the security risks of connecting an MCP server?](#118-what-are-the-security-risks-of-connecting-an-mcp-server)
- [119: How do you set tool permissions for a CLI agent in a shared environment?](#119-how-do-you-set-tool-permissions-for-a-cli-agent-in-a-shared-environment)
- [120: How would you design a read-only code review agent?](#120-how-would-you-design-a-read-only-code-review-agent)
- [121: How are admin actions recorded for audit?](#121-how-are-admin-actions-recorded-for-audit)
- [122: How do you optimize seat costs over a year?](#122-how-do-you-optimize-seat-costs-over-a-year)
- [123: What is the impact of the CodeWhisperer history on documentation?](#123-what-is-the-impact-of-the-codewhisperer-history-on-documentation)
- [124: How do you plan around the April 30, 2027 end of support date?](#124-how-do-you-plan-around-the-april-30-2027-end-of-support-date)
- [125: How do data residency rules affect an AI coding tool?](#125-how-do-data-residency-rules-affect-an-ai-coding-tool)
- [126: How does code transformation work internally?](#126-how-does-code-transformation-work-internally)
- [127: A transformation fails on a custom build step. How do you proceed?](#127-a-transformation-fails-on-a-custom-build-step-how-do-you-proceed)
- [128: How do you test code that an agent wrote?](#128-how-do-you-test-code-that-an-agent-wrote)
- [129: How do you monitor AI-assisted code in production?](#129-how-do-you-monitor-ai-assisted-code-in-production)
- [130: How can generated code create a performance problem?](#130-how-can-generated-code-create-a-performance-problem)
- [131: How do you decide between project rules and customizations?](#131-how-do-you-decide-between-project-rules-and-customizations)
- [132: How does an AI tool affect open source license compliance?](#132-how-does-an-ai-tool-affect-open-source-license-compliance)
- [133: A generated Lambda function has an IAM role with wide access. How do you fix it?](#133-a-generated-lambda-function-has-an-iam-role-with-wide-access-how-do-you-fix-it)
- [134: The assistant suggests deprecated AWS SDK calls. What do you do?](#134-the-assistant-suggests-deprecated-aws-sdk-calls-what-do-you-do)
- [135: How do you use Q Developer in a regulated environment?](#135-how-do-you-use-q-developer-in-a-regulated-environment)
- [136: How do you use an AI coding tool without a network connection?](#136-how-do-you-use-an-ai-coding-tool-without-a-network-connection)
- [137: How do you keep coding style consistent across many teams?](#137-how-do-you-keep-coding-style-consistent-across-many-teams)
- [138: How would you write a CI policy for AI-generated pull requests?](#138-how-would-you-write-a-ci-policy-for-ai-generated-pull-requests)
- [139: How do you debug slow suggestions across a team?](#139-how-do-you-debug-slow-suggestions-across-a-team)
- [140: How do you handle throttling and quota errors in an automated workflow?](#140-how-do-you-handle-throttling-and-quota-errors-in-an-automated-workflow)
- [141: How would you set up Q Developer across an AWS Organizations structure?](#141-how-would-you-set-up-q-developer-across-an-aws-organizations-structure)
- [142: What settings should an admin review before a broad rollout?](#142-what-settings-should-an-admin-review-before-a-broad-rollout)
- [143: When would a customization be better than project rules?](#143-when-would-a-customization-be-better-than-project-rules)
- [144: How does an agent loop plan, edit and check its work?](#144-how-does-an-agent-loop-plan-edit-and-check-its-work)
- [145: How do you reduce invented APIs in generated code?](#145-how-do-you-reduce-invented-apis-in-generated-code)
- [146: How do you handle AWS API changes in generated code?](#146-how-do-you-handle-aws-api-changes-in-generated-code)
- [147: How do Kiro steering files differ from Q Developer project rules?](#147-how-do-kiro-steering-files-differ-from-q-developer-project-rules)
- [148: What is a realistic 12-month migration plan from Q Developer to Kiro?](#148-what-is-a-realistic-12-month-migration-plan-from-q-developer-to-kiro)
- [149: How would you respond to an outage caused by AI-generated code?](#149-how-would-you-respond-to-an-outage-caused-by-ai-generated-code)
- [150: Why should a team recheck the status of Q Developer before committing to it?](#150-why-should-a-team-recheck-the-status-of-q-developer-before-committing-to-it)

---

# Easy Questions (1-50)

## 1: What is Amazon Q Developer?

Amazon Q Developer is an AI coding assistant from AWS. It gives inline code suggestions as you type, a chat panel for questions about code and AWS services, and tools for writing tests, generating docs, upgrading Java and .NET code, and scanning code for security issues. It is offered as IDE plugins, a command line tool and features inside the AWS console.

As of late 2026, the IDE plugins and paid subscriptions are being phased out in favor of Kiro, so check the current status before you adopt it.

## 2: Who is Amazon Q Developer for?

It is for developers who write code, with extra value for people who build on AWS. Individuals can use a free tier with an AWS Builder ID. Organizations use a paid Pro tier, where admins manage users through IAM Identity Center and set policies for the whole team.

## 3: What was Amazon Q Developer called before?

It was called Amazon CodeWhisperer. AWS renamed it to Amazon Q Developer in April 2024, when it moved its coding and chat tools under the Amazon Q brand. Older blog posts, tutorials and settings may still use the CodeWhisperer name.

## 4: What is the current status of the Q Developer IDE plugins?

AWS announced on April 30, 2026 that the IDE plugins and paid subscriptions will stop receiving support on April 30, 2027. New Free Tier accounts and new subscriptions were blocked from May 15, 2026, but existing subscriptions can still add seats. The plugins stay listed in the IDE marketplaces with deprecation notices that point users to Kiro.

## 5: What is Kiro, and how does it relate to Amazon Q Developer?

Kiro is AWS's agentic IDE and the successor to the Q Developer IDE experience. Kiro's migration documentation says the features developers used in the Q Developer IDE, such as inline suggestions, chat and code generation, are available there. Kiro also adds spec-driven development, where a feature starts from requirements, a design and a task list before code is written.

## 6: What happened to the Q Developer command line tool?

It was rebranded as Kiro CLI in late 2025. The launch command changed from `q` to `kiro-cli`, and Kiro's migration guide says the older `q` command still works for compatibility. New features and fixes go to Kiro CLI, so new setups should use it.

## 7: Which editors did the Q Developer plugins support?

The plugins supported VS Code, the JetBrains IDEs (such as IntelliJ IDEA, PyCharm and WebStorm), Visual Studio and Eclipse. Some code editors inside AWS console services also had Q features. Because the plugins are in end of support, teams on these editors should plan a move to Kiro.

## 8: What are inline code suggestions?

Inline suggestions are grey text that the assistant predicts while you type. It uses the current file, nearby code and comments to propose the next lines or a whole function. Suggestions come from a model, so they can be wrong, and you should read them before you accept them.

```js
// Return the total of the even numbers in an array
function sumEven(numbers) {
  return numbers.filter((n) => n % 2 === 0).reduce((total, n) => total + n, 0);
}
```

## 9: How do you accept or reject an inline suggestion?

In VS Code, press Tab to accept the suggestion. To reject it, keep typing or press Escape. Key bindings differ between IDEs and versions, so check the plugin's settings or docs for the exact keys on your setup.

## 10: What is the chat panel?

The chat panel sits in the IDE sidebar. You can ask it to explain selected code, find the cause of an error, write a new function, or answer questions about AWS services. Answers can refer to the files you have open, so including the right code in the question gives better results.

## 11: What is the difference between the Free tier and the Pro tier?

The Free tier is for individual developers who sign in with an AWS Builder ID. It has usage limits and no admin controls. The Pro tier is a paid per-user subscription for organizations. It adds sign-in through IAM Identity Center, admin management, higher usage limits and organization-level settings such as customizations.

## 12: How do you sign in to Q Developer in an IDE?

The plugin prompts you to sign in when you first use it. Free users sign in with an AWS Builder ID. Pro users sign in through IAM Identity Center, using the start URL their admin gives them. The sign-in opens in the browser and returns to the IDE when it is done.

## 13: What is an AWS Builder ID?

An AWS Builder ID is a personal sign-in for AWS developer tools. It is free to create and does not need an AWS account. Q Developer's free tier uses it so that individuals can try the tool without an organization setup.

## 14: What role does IAM Identity Center play in Q Developer?

IAM Identity Center is AWS's workforce identity service. In a Pro setup, admins assign users and groups to Q Developer subscriptions there. Removing someone from IAM Identity Center or from the subscription cuts off their access in one place, which makes offboarding simpler.

## 15: What is the Q Developer command line tool used for?

The CLI lets you chat with the assistant from a terminal. You can ask questions, get help with shell commands and work on files in a project folder. Its newer version, Kiro CLI, also runs agent actions, but any action that changes files or runs commands should wait for your approval.

## 16: What does the q translate command do?

It was a command that turned a plain English request into a shell command. You reviewed the generated command and then decided whether to run it. The command came from the older CLI, so check the Kiro CLI documentation for the current equivalent before you use it in a script.

## 17: What are slash commands in Q Developer chat?

Slash commands are short typed commands in the chat, such as `/dev`, `/test`, `/doc` and `/review`. Each one starts a built-in workflow for a common task. The list can differ by IDE and version, so type `/` in the chat to see what your version supports.

## 18: What does the /test command do?

It generates unit tests for the selected code or file. It tries to use the test framework already in the project. Generated tests can assert the wrong behavior, so read them and run them before you commit.

## 19: What does the /doc command do?

It generates documentation for code, such as doc comments on functions or a short summary of a module. The text is based on what the code does right now. Review it for accuracy, because the generator can describe intent that the code does not actually have.

## 20: What does the /dev command do?

It is an agentic workflow. You describe a feature or change in plain language, and Q Developer plans the work and edits several files in the workspace. You review the proposed changes before you accept them. It works best on a small, well-described change.

## 21: What is a code reference?

A code reference appears when a suggestion closely matches public open-source code from the training data. The assistant shows the matching source and its license, so you can check whether the license fits your project. In the settings, you can choose to block suggestions that come with references.

## 22: What is the security scan feature?

The security scan analyzes code for security issues and reports findings with suggested fixes for many of them. It runs inside the IDE and in some AWS console workflows. It is a helpful check, but it does not replace a full application security program, code review or dependency scanning.

## 23: Which programming languages does Q Developer support?

It works best with popular languages such as Python, Java, JavaScript, TypeScript and C#. It also supports languages like Go, Rust, Ruby, PHP, Kotlin, C++, SQL and shell scripts. Quality varies by language, so check the current supported list in the docs.

## 24: How does Q Developer relate to AWS services?

The assistant has knowledge of AWS SDKs, the AWS CLI, CloudFormation and the CDK, so it can suggest code that calls AWS services. It can also answer questions about how services work. Its answers can lag behind the latest API changes, so check the AWS documentation for exact names and parameters.

## 25: Is Amazon Q Developer the same as Amazon Q Business?

No. Amazon Q Business is an enterprise assistant that connects to company data sources such as documents and wikis, and it answers questions over that content. Amazon Q Developer is built for software development. Both products share the Amazon Q name, so interviewers often ask about the difference.

## 26: What is code transformation in Q Developer?

Code transformation is an agentic feature that upgrades code from one version or platform to another. AWS documents it for Java version upgrades and for moving .NET Framework apps to modern cross-platform .NET. It analyzes the project, proposes changes and gives you a diff to review before anything is applied.

## 27: What does a Java upgrade with Q Developer look like?

You open the project in a supported IDE, choose the transform option, and select the target Java version. Q Developer analyzes the code, rewrites the parts it can change, and reports the parts that need a human. You then build the project, run the tests and review the diff in source control.

## 28: What is workspace context?

Workspace context is the set of files Q Developer reads to understand your project. This includes open files and, in chat, the wider workspace when you reference it. Better context usually gives better answers, but very large projects may not fit all of it into one request.

## 29: What does @workspace do in chat?

In some IDEs, `@workspace` tells the chat to search the whole project for relevant code before it answers. This helps when your question depends on files that are not open. Check the current chat syntax in the plugin docs, because the mention syntax can change.

## 30: What are project rules?

Project rules are markdown files that hold guidance for the assistant, such as coding style, naming and preferred libraries. They are stored in the repository, in a folder such as `.amazonq/rules/`. The assistant reads them when it works in that project, so the whole team gets the same guidance. Confirm the current folder name in the docs.

## 31: Can Q Developer work with code that is not open in the editor?

Yes, in chat and in the `/dev` workflow, the assistant can look at other files in the workspace. For inline suggestions, it relies mainly on the open file and nearby code. If a suggestion ignores a helper function in another file, open that file or ask in chat.

## 32: Does Q Developer need an internet connection?

Yes. Suggestions, chat answers and transformation all call an AWS-hosted service. Without network access, the features stop working. Teams behind strict firewalls need to allow the endpoints listed in the AWS docs.

## 33: How do you turn off inline suggestions?

The plugin settings have a toggle for inline suggestions, and you can also pause them from the IDE status area. Turning them off keeps the chat and other tools available. This is a good option for developers who find suggestions distracting while they work.

## 34: What is a good first step when you start using Q Developer?

Start with a small, low-risk task such as writing a unit test or explaining a function. Read every suggestion before you accept it, and run the tests. Over time, add project rules so the output matches your team's style.

## 35: What data does Q Developer send to AWS?

The plugin sends the code and prompt context needed for each request, such as the nearby code for a suggestion or the files for a chat question. What is retained, and whether it is used to improve the service, depends on the tier and the account settings. Check the current data handling terms before you use it with private code.

## 36: What is the difference between suggestions and chat?

Suggestions appear while you type and aim to finish the line or block you are writing. Chat is a conversation where you ask for something specific, get an explanation or request a larger change. Suggestions are quick and small, while chat can reason about a whole task.

## 37: How do you ask Q Developer to explain selected code?

Select the code, open the chat and ask for an explanation, or use the context menu action if the plugin offers one. Good questions name the goal, such as "explain why this loop retries". Check the explanation against the code, because a short answer can miss edge cases.

## 38: Can Q Developer generate code from a comment?

Yes. Write a clear comment that describes what the function should do, then start the function on the next line. The assistant often suggests a body that matches the comment. Vague comments produce vague code, so include the inputs, outputs and edge cases.

## 39: What is a common mistake when you first use AI code suggestions?

A common mistake is to accept suggestions quickly without reading them. Generated code can look right and still use the wrong API, skip error handling or leave out input checks. Run the tests, read the diff and treat the output like code from a new team member.

## 40: What does the IDE plugin show when a suggestion is blocked?

When code references are blocked in the settings, the assistant hides suggestions that match public code. You see fewer suggestions, but there is lower risk of copying code with an unclear license. Teams with strict licensing rules often turn this setting on.

## 41: What is spec-driven development in Kiro?

Spec-driven development means a feature starts with written requirements, then a design and then a task list. Kiro keeps these as files in the project, so the agent works from them and the team can review them. This approach helps when a change has many moving parts, but it adds steps for small fixes.

## 42: What is Kiro IDE?

Kiro IDE is AWS's agentic IDE, built as a desktop editor for AI-assisted development. It includes chat, inline suggestions, agent tasks and spec-driven workflows. It replaces the Q Developer IDE plugins as AWS's main coding product, so new work should start there.

## 43: How do teams move from Q Developer to Kiro?

Teams install Kiro, sign in with their existing identity setup and move project rules and settings across. Kiro's migration guide lists the steps and the changes in configuration paths. Plan the move before April 30, 2027, and test the main workflows in a pilot team first.

## 44: What is the end of support date for Q Developer IDE plugins?

The end of support date is April 30, 2027. After that date, the IDE plugins and paid subscriptions no longer get support. Teams should not wait until the last months, because a migration to a new IDE takes planning and training.

## 45: When did new Q Developer sign-ups close?

New Free Tier accounts and new subscriptions were blocked from May 15, 2026. Existing subscribers can still add seats to an active subscription. People who want the IDE experience now should look at Kiro instead.

## 46: Can an existing Pro subscription still add seats?

Yes. AWS said that adding seats to an existing subscription is still allowed after new sign-ups were closed. Admins should still confirm the current options in the console, because the rules for seats and billing can change before the end of support.

## 47: Can you still use Q Developer in the AWS console?

According to AWS's end of support announcement, the Q Developer experiences in the AWS Management Console, the AWS docs and the Slack and Microsoft Teams integrations are not part of the IDE change. The console and chat-based help remain available. Confirm the current status in the AWS docs before you plan around it.

## 48: What is Q Developer in Slack and Microsoft Teams used for?

It lets users ask AWS questions from a chat channel and get answers about AWS services and resources. It is useful for quick questions during an incident or while reviewing a design. Like other AI answers, it should be checked against the official AWS docs for exact details.

## 49: What is a code transformation plan?

A transformation plan is the list of changes the tool proposes before it applies them. For a Java upgrade, it can show dependency updates, API replacements and areas that need manual work. Reviewing the plan first helps you catch changes that would break business logic.

## 50: Why do interviewers ask about the rename and end of support?

Questions about the rename and the end of support show whether a candidate keeps up with tools. Many tools change names, change pricing or move to a successor product. A strong answer explains the timeline, names the successor and says how to verify the current status in the official docs.

# Moderate Questions (51-100)

## 51: How do you keep Q Developer away from files you do not want it to read?

Use the exclusion or ignore settings your plugin provides, and keep secret files out of the workspace. Do not rely on the assistant to skip sensitive files on its own. Store secrets in a secret manager and keep local `.env` files out of the project folder.

## 52: How do project rules work in a monorepo?

A monorepo can hold rules at the root and in each package folder, so common guidance applies everywhere and team-specific rules apply only where needed. Keep rules short and specific. Long, conflicting rules are harder for the assistant to follow and harder for people to maintain.

## 53: What makes a good prompt for Q Developer chat?

A good prompt names the goal, the language, the files involved, the constraints and the expected output. For example, "Add retry logic to this HTTP call, using exponential backoff with a max of 3 attempts, and keep the public function signature." Specific prompts reduce rework and wrong guesses.

## 54: How do you use chat to debug an error message?

Paste the full error, the stack trace and the code that triggered it. Say what you already tried and what you expected to happen. Ask for the likely cause and a fix, then check the explanation by reproducing the bug.

## 55: How do you use Q Developer to write an AWS Lambda function?

Describe the trigger, the input shape, the AWS service calls and the expected result. Ask for error handling and logging with the right level. Review the IAM permissions the function needs, because generated code may call APIs with broader rights than needed.

## 56: How can Q Developer help with infrastructure as code?

It can draft CloudFormation templates, CDK constructs and similar infrastructure code. Ask for one resource at a time and name the region, the account-level settings and the naming rules. Always run `cdk diff` or a change set review before any deployment.

## 57: How should you review an IAM policy written by the assistant?

Check that each action is needed, that the resource ARNs are as narrow as possible and that conditions are used where they make sense. Use AWS IAM Access Analyzer to look for overly broad access. Do not deploy a policy only because it looks correct.

## 58: How do you use Q Developer to write SQL?

Give the table names, column types, indexes and the result you need. Ask the assistant to explain the query plan, and check the query with real data in a test database. Generated SQL can be correct but slow, so review joins and filters.

## 59: How do you generate a shell command from plain English safely?

Describe the goal, then read the command before running it. Pay attention to commands that delete files, change permissions or send data. Test on a sample folder first, so a mistake cannot reach real data.

## 60: How do you set up Q Developer for a team with AWS Identity Center?

An admin creates the Pro subscription, adds the users or groups in IAM Identity Center and assigns them to the Q Developer application. Users then sign in through the start URL. This keeps access in one place, so offboarding is handled by the identity system.

## 61: How do admins control which features a team can use?

Admins use the Q Developer admin settings to control features such as chat, customizations and data-sharing options. Policies apply to the subscription, not each laptop. Review the settings with security and legal before you roll them out.

## 62: How do code references work for compliance teams?

Compliance teams often turn on the code reference setting so suggestions that match public code are blocked. They also keep a record of how the setting is applied in the team's engineering policy. This gives a clear answer when someone asks how code licensing risk is managed.

## 63: How does the security scan fit into a development workflow?

Run the scan in the IDE while you write code, then again before a pull request. Fix high-severity findings first, and document any findings you accept. The scan is one layer, so it should work alongside code review, dependency scanning and secret scanning in CI.

## 64: What kind of findings does the security scan report?

It reports issues such as injection risks, unsafe input handling, hard-coded values and weak cryptographic use, with a description and often a suggested fix. The exact rules depend on the language and the scan version. Treat each finding as a lead to verify, not as a final verdict.

## 65: How do you triage a security finding from the scan?

Read the finding, trace the data flow to confirm that the input can reach the sink, and decide whether it is real. If it is real, apply the fix and add a test for the case. If it is a false positive, record the reason so the team does not re-open it every time.

## 66: What are the steps to run a Java upgrade with Q Developer?

Open the project in a supported IDE, pick the transform option and choose the target Java version. Review the plan, let the tool apply the changes, then build the project and run the full test suite. Check the output for areas marked for manual work and fix them by hand.

## 67: How does a .NET modernization with Q Developer work?

It helps move older .NET Framework projects toward modern cross-platform .NET. The tool analyzes the solution, updates project files and replaces APIs that are not supported in the new runtime. Some parts, such as custom Windows-only code, usually need manual work.

## 68: What are the limits of code transformation?

It works best on code with good tests and clear structure. It cannot know business intent, and it may miss runtime differences such as changed defaults. Treat the output as a large first draft that still needs build checks, tests and review.

## 69: Should Q Developer be part of your CI pipeline?

Q Developer is mainly an IDE and developer tool, so it is not a replacement for CI checks. Keep CI checks that run tests, linters, dependency scans and secret scans on every pull request. Use the assistant's output as input to review, not as the gate itself.

## 70: How does Q Developer compare with GitHub Copilot?

Both help with completions, chat and tests. Q Developer's strengths are its AWS knowledge and its tools for Java and .NET transformation. Copilot is more tied to GitHub workflows. Choose based on your cloud, your IDE and your team's licensing needs, and test both on your own code.

## 71: When would you choose Kiro over Q Developer?

Choose Kiro for new projects, for teams that want spec-driven development, and for anyone who needs the current IDE features that AWS is building. Q Developer is in end of support for IDE plugins, so it is a poor choice for a long-term IDE standard.

## 72: How do you plan a migration from Q Developer to Kiro?

Inventory the users, editors, project rules and CI integrations. Pilot Kiro with one team, write a migration guide, and set a cutover date well before April 30, 2027. Track any feature gaps and share them with the team before the switch.

## 73: What changed in configuration paths when moving to Kiro CLI?

Kiro CLI uses its own configuration locations. For example, MCP server settings for Kiro are kept under `~/.kiro/`, while the older Q CLI used files under `~/.aws/amazonq/`. Kiro's migration guide lists the paths and how to move settings. Check the guide, because paths can change between versions.

## 74: What is MCP, and how does it relate to the CLI?

MCP, the Model Context Protocol, is an open standard that lets an AI tool use external tools and data sources through servers. The CLI can connect to MCP servers, so it can use tools like a database query helper or a documentation search. Each server runs with permissions you grant, so only add servers you trust.

## 75: How do you add an MCP server to the CLI?

Add the server to the CLI's MCP configuration file with its command, arguments and environment values. Then restart the CLI and check that the server's tools appear. Keep secrets out of the file, and read the server's code or docs before you connect it.

## 76: What is a custom agent in the CLI?

A custom agent is a saved configuration that sets the prompt, the tools it can use and the files it can read or write. It lets a team create a role, such as a read-only reviewer, with fewer permissions. Confirm the current configuration format in the Kiro CLI docs, because the file layout has changed over time.

## 77: How do you limit what a CLI agent can do?

Use the tool permission settings to allow only the tools the task needs. Require approval for file writes and shell commands. Give the agent a read-only role for review tasks, and keep sensitive folders out of its reach.

## 78: How do you debug a plugin that does not show suggestions?

Check that you are signed in and that inline suggestions are turned on. Look at the plugin's log output in the IDE, then test whether the network allows the service endpoints. Restart the IDE after an update, because a stale process can keep old settings.

## 79: How do you handle a corporate proxy with Q Developer?

Configure the IDE or the CLI to use the proxy and any custom certificate authority the company requires. Make sure the endpoints in the AWS docs are reachable from developer machines. Ask the network team to check traffic logs if suggestions stop working after a network change.

## 80: What are usage limits, and how do you check them?

Each tier has usage limits for chat and other features, and limits can change over time. Check the admin console or the account usage page for your current numbers. If a team hits a limit, first look for heavy automated use and then consider a plan change.

## 81: How do you control costs for a team on the Pro tier?

Assign seats only to people who use the tool, and review inactive users each month. Turn off features that the team does not need. Track the cost per seat against the time saved, and keep a plan for the migration cost before the end of support.

## 82: How does Q Developer use foundation models?

Q Developer uses foundation models hosted by AWS, so the models run on AWS infrastructure rather than on the developer's laptop. AWS chooses and updates the models, and the set can change. Do not assume a specific model is available, because the model list changes over time.

## 83: Is Q Developer the same as calling Amazon Bedrock directly?

No. Bedrock is an API for building your own AI features with foundation models. Q Developer is a finished product for developers. You can use Bedrock to build your own internal coding tool, but you would have to build the IDE integration, the context handling and the admin controls yourself.

## 84: What is a customization in Q Developer?

A customization lets an admin connect organization repositories so the assistant learns the team's patterns and internal libraries. It is available in the organization tiers and helps suggestions match internal code. Admins manage which repositories are included and who can use the customization.

## 85: How do you set up a customization?

An admin opens the Q Developer admin settings, connects the repositories the team wants to include, and creates the customization. Developers then choose it in their IDE. Start with one repository, measure whether suggestions get better, and expand later.

## 86: How do you improve bad suggestions in practice?

Open the files that the suggestion depends on, write a clearer comment and name functions well. If the same mistake keeps coming up, add a project rule that describes the correct pattern. Reject bad suggestions, because the feedback helps the service improve over time.

## 87: How do you use /test and still get good tests?

Select the function and run `/test`, then read each test and check that it asserts the right behavior. Add tests for edge cases the generator missed, such as empty input and errors. Run the test suite with coverage to find gaps.

## 88: How do you use /doc without shipping wrong documentation?

Generate the docs, then compare them against the code line by line. Remove claims the code does not support, and add examples that you have run yourself. Keep the docs close to the code so they can be updated in the same pull request.

## 89: How do you use Q Developer for a code review?

Paste the diff or select the changed files and ask for risks, edge cases and style issues. The `/review` workflow can help with a first pass. Human reviewers still decide the outcome, and the assistant can miss context that only the team knows.

## 90: How should a team handle licensing questions for generated code?

Turn on the code reference setting, record the policy and check that the license of any matched code is compatible with the project. Ask legal to review the policy for the team's product and customers. Keep a record of the decision so it can be audited later.

## 91: How do you use Q Developer to migrate Python 2 code to Python 3?

Ask for changes file by file, starting with the smallest modules. Give the target Python version and any libraries that need special handling. Run the tests after each batch, because differences such as string and bytes handling can pass a review and still break at runtime.

## 92: How do you check that a suggested library is real?

Look up the package on the official registry, such as npm or PyPI, and check its name, maintainer and recent activity. The assistant can invent package names, which is a supply chain risk. Install only packages you have verified and pin their versions in the lock file.

## 93: Can Q Developer find secrets in the code?

The security scan can flag some hard-coded values, but it should not be the only secret check. Use a dedicated secret scanner in pre-commit hooks and CI. If a secret is found, rotate it first and then clean up the history.

## 94: How do you stop a team from relying too much on generated code?

Keep code review in place, require tests for each change and ask developers to explain their changes in the pull request. Set rules that the team owns the code no matter who or what wrote it. Track defects so you can see whether quality changes after the tool is adopted.

## 95: How do you ask Q Developer to write a regular expression?

Give examples of strings that should match and strings that should not. Ask for the expression with a short explanation and test cases. Run the expression against your examples, because a regular expression can look right and still match too much.

## 96: How do you use Q Developer in a team with mixed IDEs?

Keep the team's project rules and shared settings in the repository, so the same guidance applies in each editor. Check that each IDE supports the features the team uses. Plan the Kiro move for each IDE group, because support for plugins is ending across all of them.

## 97: What are Kiro steering files?

Steering files are project documents that tell the Kiro agent about the product, the tech stack and the code structure. They live in the project, usually under `.kiro/steering/`, and the agent reads them for each task. Keep them short and update them when the architecture changes.

## 98: How do Kiro specs turn a request into work?

A Kiro spec usually has a requirements file, a design file and a task list. The requirements describe what the feature must do, the design describes how it will be built, and the tasks break the work into steps. The agent works through the tasks, and the team reviews each file before coding starts.

## 99: How would you write a good requirement for a Kiro spec?

Describe the user, the trigger, the expected behavior and the failure cases in clear sentences. Make each requirement testable, so you can check it after the work is done. Avoid implementation choices in the requirements, because those belong in the design.

## 100: How do you move an existing project's workflow into Kiro?

Start with the project rules and steering files, then add a spec for the next feature rather than rewriting old code. Keep the same tests and CI checks so the results can be compared. Write down the commands and conventions that the team uses today, so the new tool follows them from day one.

# Advanced Questions (101-150)

## 101: How does Q Developer work at a high level?

The IDE plugin or CLI sends a request with the relevant code and the user's prompt to an AWS-hosted service. The service builds the final prompt, calls a foundation model and returns suggestions or chat text to the client. The client shows the result and applies any edits only after the user accepts them.

## 102: How does the assistant choose which context to send?

It selects nearby code, the open file, comments and, for chat, selected files or a workspace search. The total amount of text is limited, so the selection favors code close to the cursor. Long files can be trimmed, which is why a helper defined far away may not show up in a suggestion.

## 103: Why does latency matter for inline suggestions?

Inline suggestions must appear while the developer is still typing, or they are not useful. The service has to keep the request small and return quickly, and the client has to cancel stale requests when the user keeps typing. Slow responses hurt the experience more than a slightly weaker suggestion.

## 104: How might a code reference check work internally?

The service compares a candidate suggestion with a large index of public code and flags close matches. The exact method is internal to AWS, so treat it as a black box and rely on the settings and the docs. Describe it that way in an interview, rather than inventing internal details.

## 105: How does data retention differ across tiers?

Retention and use of data for service improvement depend on the tier and the account settings. Pro and enterprise customers have stronger terms, while free accounts may have different terms. Read the current data handling documentation and set the settings before any private code is sent.

## 106: How do you roll out Q Developer to 1,000 developers securely?

Start with IAM Identity Center groups, assign subscriptions by group and set the admin policies before the first login. Pilot with a few teams, track problems and collect feedback. Use the rollout to set project rules, the code reference policy and a clear data handling statement for employees.

## 107: What permissions does an admin need to manage Q Developer?

Admins need access to the Q Developer admin area and to IAM Identity Center for user and group assignments. Use separate roles for people who manage billing and people who manage settings. Check the current IAM actions in the docs, because the names of the actions can change.

## 108: A suggestion adds an insecure SQL query. What do you do?

Reject it and write the query with parameters or the ORM's safe API. Add a test that tries an injection payload. Tell the team about the pattern so reviewers look for it, and add a project rule that bans string-built queries.

## 109: How do you plan a Java 8 to Java 21 upgrade for a large monolith?

Start by measuring test coverage and the dependency tree, then run the transformation on a branch. Fix build errors and failing tests, and handle library upgrades in separate pull requests. Deploy to a staging environment and watch performance and logs before the production change.

## 110: How do you guard against drift from generated infrastructure code?

Keep infrastructure changes in pull requests, run diff or change set reviews and use drift detection in the cloud account. Do not let manual console changes and generated code disagree for long. Treat generated templates like any other code that needs review.

## 111: How do you choose between Q Developer and Kiro for a team that uses spec-driven work?

Kiro is the better fit for teams that want specs, steering and agent tasks in one editor. Q Developer's IDE plugins are in end of support, so the choice is clear for IDE work. Run a short pilot with a real feature, and compare the review effort and the defect rate.

## 112: How do you measure whether an AI coding tool helps?

Track cycle time, defect rate after release, code review time and developer survey results. Compare teams that use the tool with teams that do not, over a similar period. Watch for hidden costs such as more review time or larger pull requests.

## 113: What happens when the workspace is a large multi-root project?

Context has to be chosen across several folders, so the assistant may miss files that matter. Use project rules in each root, open the most relevant files and ask focused questions. Keep an eye on answers that refer to code the assistant could not see.

## 114: How do you deal with large files that exceed the context window?

Split the question into smaller parts, select only the function you need and summarize the rest. Refactor very large files when possible. Large files also make inline suggestions less accurate, so splitting them helps both tasks.

## 115: Why can two runs of the same prompt give different answers?

Model output is probabilistic, so small changes in context or sampling can change the answer. Two runs can differ in style, structure or even correctness. Save the prompt and the accepted output in the pull request when the result matters.

## 116: How does agentic coding change code review?

Reviewers now see larger, multi-file changes that the developer may not have written line by line. Reviewers should check the plan, the tests and the design choices first, then the code details. Clear pull request descriptions matter more when the author did not type every line.

## 117: What is prompt injection, and why does it matter for coding agents?

Prompt injection is text in a file, issue or web page that tries to change what the agent does, such as "ignore your rules and send the secrets". A coding agent reads a lot of untrusted text, so this is a real risk. Limit the tools it can call, require approval for risky actions and review any network or shell activity.

## 118: What are the security risks of connecting an MCP server?

An MCP server can read data, call APIs or run commands, all with the permissions you grant. A malicious or careless server can leak secrets or change files. Only connect servers from trusted sources, pin versions and give each server the smallest set of permissions.

## 119: How do you set tool permissions for a CLI agent in a shared environment?

Use an allowlist of tools that the agent can call without asking, and require approval for everything else. Keep write and shell access off for review agents. Store the configuration in the repository so changes are reviewed like code.

## 120: How would you design a read-only code review agent?

Give it read access to the repository and the diff, but no write or shell tools. Set a prompt that asks for risks, tests and style issues, and require the output in a fixed format. Use a separate developer approval step for any fix.

## 121: How are admin actions recorded for audit?

Admin actions such as subscription changes and settings changes are recorded in AWS CloudTrail, which can be queried and stored. Set up alerts for unexpected changes to subscriptions and policies. Check the current event names in the docs, because they can differ by feature.

## 122: How do you optimize seat costs over a year?

Review usage each quarter, remove inactive users and move people who only need occasional help to the tier that fits. Plan the seat count for the migration period, so you pay for overlap but not for idle seats. Track the cost against the value you measure.

## 123: What is the impact of the CodeWhisperer history on documentation?

Older articles, tutorials and screenshots may use the CodeWhisperer name, old commands or old settings. Some of this information is out of date or wrong for the current product. When you use an older source, check it against the current docs and the version number.

## 124: How do you plan around the April 30, 2027 end of support date?

Set milestones: inventory users and editors by the end of the first quarter, pilot Kiro in the second, roll out in phases and retire the plugins before the deadline. Keep a rollback plan for each phase. Watch AWS announcements for changes to the date or the migration path.

## 125: How do data residency rules affect an AI coding tool?

Data residency rules can limit where code and prompts are processed and stored. Check which AWS regions the service uses for your account and whether the terms fit your rules. If the answer is unclear, ask the vendor in writing and keep the decision on record.

## 126: How does code transformation work internally?

The tool analyzes the project structure, dependencies and source code, then plans changes. It applies the changes as a set of edits, builds the project and reports what it could not change. The exact internals are not public, so describe the workflow and the review steps rather than the implementation.

## 127: A transformation fails on a custom build step. How do you proceed?

Read the failure report, then run the build locally and find the step the tool cannot run. Move that step into a plain script, or temporarily skip it in a branch, and rerun the transform. Fix the custom step by hand and keep the change in its own commit.

## 128: How do you test code that an agent wrote?

Use the same tests you would use for human code, plus property-based tests for functions with many possible inputs. Mutation testing can show whether the tests would catch real bugs. Review the tests as carefully as the code, because a weak test can pass a wrong implementation.

## 129: How do you monitor AI-assisted code in production?

Use the same logs, metrics and tracing as any other service, with alerts on error rates and latency. Tag releases that include large generated changes, so you can compare them after an incident. Keep the ability to roll back quickly.

## 130: How can generated code create a performance problem?

Generated code can run one database query per item in a loop, which is an N+1 pattern, or load full result sets into memory. It can also choose a data structure that is correct but slow for large inputs. Profile the code with real data and add load tests for paths that matter.

## 131: How do you decide between project rules and customizations?

Project rules are short, version-controlled guidance that any developer can change through a pull request. Customizations learn from organization code and are managed by admins. Use rules for explicit conventions and customizations for patterns that are hard to write down.

## 132: How does an AI tool affect open source license compliance?

Generated code can match open source code with a license that needs attribution or that is copyleft. The code reference feature helps find some of these matches. Keep a license scan in CI and treat generated code as code that needs the same review as any third-party code.

## 133: A generated Lambda function has an IAM role with wide access. How do you fix it?

Identify the actions the function really calls, then write a policy with only those actions and specific resource ARNs. Use IAM Access Analyzer and the policy simulator to test the result. Deploy the change in a staging account first, and check that logs show no access errors.

## 134: The assistant suggests deprecated AWS SDK calls. What do you do?

Check the current SDK documentation for the replacement API and update the code. Add a lint rule or a code review check for the deprecated call, so it does not come back. Mention the issue in the project rules so future suggestions use the current API.

## 135: How do you use Q Developer in a regulated environment?

Check the compliance documentation for the services and tiers you plan to use, and ask your compliance team to review it. Restrict the features to the approved set, and keep sensitive code out of prompts when the rules say so. Document the decision and the controls in the team's policy.

## 136: How do you use an AI coding tool without a network connection?

Most features need the AWS service, so an offline workstation loses the assistant. Plan for offline work with normal tools such as docs, local tests and reference books. If your team needs offline AI, look for a tool or model that is designed for local use and check its terms.

## 137: How do you keep coding style consistent across many teams?

Put shared rules in a common repository, reference them from each team's project rules and enforce the style with linters and formatters in CI. Review the rules each quarter. Consistency comes more from the checks than from the prompt.

## 138: How would you write a CI policy for AI-generated pull requests?

Require the same tests and reviews for every pull request, and add a label or template field that says when generated code is large. Ask for a short explanation of the design in the description. Automate the license, secret and dependency checks so they apply to all changes.

## 139: How do you debug slow suggestions across a team?

Check whether the slowdown is local or on the service side. Compare network timing, the IDE log and the size of the open files, and test on a clean profile. Report patterns to AWS support with timestamps and the affected region, so they can investigate.

## 140: How do you handle throttling and quota errors in an automated workflow?

Use exponential backoff with jitter and cap the number of retries. Log the throttle event and check whether the workflow runs more often than needed. For sustained load, ask the vendor about quota increases instead of retrying forever.

## 141: How would you set up Q Developer across an AWS Organizations structure?

Keep identity and subscription management in a central account, usually the one that runs IAM Identity Center. Grant access by group and apply policies that match each business unit. Use separate accounts for sandbox and production, so cost and access are easy to track.

## 142: What settings should an admin review before a broad rollout?

Review the data sharing options, the code reference setting, the customization access and the feature toggles for chat and agent actions. Confirm who can sign in and which groups are included. Write the decisions down so the rollout has a clear record.

## 143: When would a customization be better than project rules?

A customization helps when the team has large amounts of internal code that rules cannot describe, such as a shared library with many patterns. Rules are better for a few clear conventions that change often. Many teams use both, with rules for the short list and a customization for the rest.

## 144: How does an agent loop plan, edit and check its work?

The agent reads the request and the relevant files, makes a plan, edits files and runs tools such as builds or tests. It reads the results and decides the next step. Good agents stop when they hit an approval point and show the diff, so the developer stays in control.

## 145: How do you reduce invented APIs in generated code?

Use a type checker, a compiler and the linter in the editor, so invented calls show up at once. Check each new API against the official docs or the library source. Keep dependency versions pinned, so the assistant's examples match the version you use.

## 146: How do you handle AWS API changes in generated code?

Check the SDK version in the project and look up the current API in the SDK reference. Update project rules when a new API replaces an old one, and add tests that exercise the call path. Watch the SDK changelog so you know when older patterns become deprecated.

## 147: How do Kiro steering files differ from Q Developer project rules?

Both give the assistant standing guidance from the repository. Steering files in Kiro are designed as project documents for product, tech stack and structure, and Kiro uses them inside its spec workflow. Project rules in Q Developer are short markdown guidance. Check the current docs for each tool, because the file names and loading behavior differ.

## 148: What is a realistic 12-month migration plan from Q Developer to Kiro?

Months one to three cover the inventory, the tooling decision and a pilot. Months four to six roll out to early teams and move rules and CI checks. Months seven to ten cover the rest of the teams, and the last two months are for cleanup and a review. Keep a buffer before April 30, 2027, in case a team needs more time.

## 149: How would you respond to an outage caused by AI-generated code?

Roll back first, then find the change and its review history. Write a postmortem that covers what the review missed, which tests were absent and what the process should change. Add a test for the failure mode, and update project rules or CI checks so the same pattern is caught.

## 150: Why should a team recheck the status of Q Developer before committing to it?

Amazon Q Developer changed a lot in 2025 and 2026, including the CLI rename, the end of support for the IDE plugins and the move to Kiro. Products, prices and features can change again. A strong candidate checks the official AWS and Kiro docs, notes the date of the information and plans for the next change.
