# Spec-Driven Development with AI Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions on spec-driven development with AI coding agents: 50 easy, 50 moderate and 50 advanced. The answers describe the workflow in general terms and refer to current tools such as GitHub Spec Kit, Kiro, AGENTS.md, CLAUDE.md and Cursor rules, as of late 2026. Tool names, file layouts and command names change quickly, so check the official docs before you rely on a specific detail.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is spec-driven development?](#1-what-is-spec-driven-development)
- [2: Why does an AI coding agent need a spec?](#2-why-does-an-ai-coding-agent-need-a-spec)
- [3: What are the usual parts of a feature spec?](#3-what-are-the-usual-parts-of-a-feature-spec)
- [4: What is a requirements document in this context?](#4-what-is-a-requirements-document-in-this-context)
- [5: What is a design document in a spec?](#5-what-is-a-design-document-in-a-spec)
- [6: What is a tasks file?](#6-what-is-a-tasks-file)
- [7: What is GitHub Spec Kit?](#7-what-is-github-spec-kit)
- [8: Which agents work with GitHub Spec Kit?](#8-which-agents-work-with-github-spec-kit)
- [9: What is Kiro?](#9-what-is-kiro)
- [10: What files does Kiro create for a feature spec?](#10-what-files-does-kiro-create-for-a-feature-spec)
- [11: What are steering files in Kiro?](#11-what-are-steering-files-in-kiro)
- [12: What is a constitution in Spec Kit?](#12-what-is-a-constitution-in-spec-kit)
- [13: What is the difference between a spec and a prompt?](#13-what-is-the-difference-between-a-spec-and-a-prompt)
- [14: What is the difference between a spec and a PRD?](#14-what-is-the-difference-between-a-spec-and-a-prd)
- [15: What is a spec file in a repo?](#15-what-is-a-spec-file-in-a-repo)
- [16: Why keep specs in the repo instead of a wiki?](#16-why-keep-specs-in-the-repo-instead-of-a-wiki)
- [17: What does it mean to review a spec before coding?](#17-what-does-it-mean-to-review-a-spec-before-coding)
- [18: What is a steering or rules file?](#18-what-is-a-steering-or-rules-file)
- [19: What is AGENTS.md?](#19-what-is-agentsmd)
- [20: What is CLAUDE.md?](#20-what-is-claudemd)
- [21: What are Cursor rules?](#21-what-are-cursor-rules)
- [22: What is a user story?](#22-what-is-a-user-story)
- [23: What are acceptance criteria?](#23-what-are-acceptance-criteria)
- [24: What is traceability in a spec?](#24-what-is-traceability-in-a-spec)
- [25: What is a task in an AI-driven workflow?](#25-what-is-a-task-in-an-ai-driven-workflow)
- [26: What does "done" mean for a task?](#26-what-does-done-mean-for-a-task)
- [27: Why do agents need small tasks?](#27-why-do-agents-need-small-tasks)
- [28: What is a plan in Spec Kit?](#28-what-is-a-plan-in-spec-kit)
- [29: What is a "what and why, not how" rule?](#29-what-is-a-what-and-why-not-how-rule)
- [30: What does a spec usually leave out?](#30-what-does-a-spec-usually-leave-out)
- [31: What is an open question in a spec?](#31-what-is-an-open-question-in-a-spec)
- [32: What is a non-goal in a spec?](#32-what-is-a-non-goal-in-a-spec)
- [33: What is scope creep with AI agents?](#33-what-is-scope-creep-with-ai-agents)
- [34: What is a spec checklist?](#34-what-is-a-spec-checklist)
- [35: How is a spec different from a test?](#35-how-is-a-spec-different-from-a-test)
- [36: What is a Given When Then format?](#36-what-is-a-given-when-then-format)
- [37: What is EARS notation?](#37-what-is-ears-notation)
- [38: Why do teams review AI-generated specs?](#38-why-do-teams-review-ai-generated-specs)
- [39: What is a review loop in spec-driven work?](#39-what-is-a-review-loop-in-spec-driven-work)
- [40: What is a spec drift?](#40-what-is-a-spec-drift)
- [41: How do you keep a spec in sync with code?](#41-how-do-you-keep-a-spec-in-sync-with-code)
- [42: What is a glossary in a spec?](#42-what-is-a-glossary-in-a-spec)
- [43: What is a data model section in a design doc?](#43-what-is-a-data-model-section-in-a-design-doc)
- [44: What is an API contract in a spec?](#44-what-is-an-api-contract-in-a-spec)
- [45: Why do specs list error cases?](#45-why-do-specs-list-error-cases)
- [46: What is a definition of done in a spec workflow?](#46-what-is-a-definition-of-done-in-a-spec-workflow)
- [47: What is a constraint in a spec?](#47-what-is-a-constraint-in-a-spec)
- [48: What is the main benefit of spec-driven development for teams?](#48-what-is-the-main-benefit-of-spec-driven-development-for-teams)
- [49: What is the main risk of spec-driven development?](#49-what-is-the-main-risk-of-spec-driven-development)
- [50: When is spec-driven development not worth the effort?](#50-when-is-spec-driven-development-not-worth-the-effort)

### Moderate Questions (51-100)

- [51: How does a Spec Kit workflow usually run from start to finish?](#51-how-does-a-spec-kit-workflow-usually-run-from-start-to-finish)
- [52: What does a consistency check across spec artifacts look for?](#52-what-does-a-consistency-check-across-spec-artifacts-look-for)
- [53: How do you write a good requirement for an AI agent?](#53-how-do-you-write-a-good-requirement-for-an-ai-agent)
- [54: How do you split a large feature into several specs?](#54-how-do-you-split-a-large-feature-into-several-specs)
- [55: What is a good size for one spec?](#55-what-is-a-good-size-for-one-spec)
- [56: How does Kiro's requirements-first workflow differ from design-first?](#56-how-does-kiros-requirements-first-workflow-differ-from-design-first)
- [57: How do Kiro steering files help with consistency?](#57-how-do-kiro-steering-files-help-with-consistency)
- [58: What goes in a product steering file?](#58-what-goes-in-a-product-steering-file)
- [59: What goes in a technology steering file?](#59-what-goes-in-a-technology-steering-file)
- [60: How do you keep AGENTS.md short and useful?](#60-how-do-you-keep-agentsmd-short-and-useful)
- [61: How do AGENTS.md and CLAUDE.md relate?](#61-how-do-agentsmd-and-claudemd-relate)
- [62: What is the difference between a rule and a spec?](#62-what-is-the-difference-between-a-rule-and-a-spec)
- [63: How do you make a Cursor rule apply only to some files?](#63-how-do-you-make-a-cursor-rule-apply-only-to-some-files)
- [64: How do you write a task that an agent can verify?](#64-how-do-you-write-a-task-that-an-agent-can-verify)
- [65: What should a review of an AI-written task list look at?](#65-what-should-a-review-of-an-ai-written-task-list-look-at)
- [66: How do you handle a requirement the agent cannot meet?](#66-how-do-you-handle-a-requirement-the-agent-cannot-meet)
- [67: What is a spec change request during implementation?](#67-what-is-a-spec-change-request-during-implementation)
- [68: How do you stop an agent from editing outside the task scope?](#68-how-do-you-stop-an-agent-from-editing-outside-the-task-scope)
- [69: What is a test-first approach with specs?](#69-what-is-a-test-first-approach-with-specs)
- [70: How do tests and specs connect in a traceability matrix?](#70-how-do-tests-and-specs-connect-in-a-traceability-matrix)
- [71: How do you tag requirements so tests can point back to them?](#71-how-do-you-tag-requirements-so-tests-can-point-back-to-them)
- [72: What is a stable ID and why does it matter?](#72-what-is-a-stable-id-and-why-does-it-matter)
- [73: How do you review an agent's pull request against a spec?](#73-how-do-you-review-an-agents-pull-request-against-a-spec)
- [74: What makes a review loop with an agent effective?](#74-what-makes-a-review-loop-with-an-agent-effective)
- [75: How many review rounds is normal?](#75-how-many-review-rounds-is-normal)
- [76: What is an agent-generated spec and how should you treat it?](#76-what-is-an-agent-generated-spec-and-how-should-you-treat-it)
- [77: How do you generate a spec from existing code?](#77-how-do-you-generate-a-spec-from-existing-code)
- [78: What is a brownfield spec?](#78-what-is-a-brownfield-spec)
- [79: How do you write a spec for a bug fix?](#79-how-do-you-write-a-spec-for-a-bug-fix)
- [80: How do you spec a database migration?](#80-how-do-you-spec-a-database-migration)
- [81: What should a spec say about security?](#81-what-should-a-spec-say-about-security)
- [82: What should a spec say about performance?](#82-what-should-a-spec-say-about-performance)
- [83: How do specs help with accessibility?](#83-how-do-specs-help-with-accessibility)
- [84: How do you handle a feature flag in a spec?](#84-how-do-you-handle-a-feature-flag-in-a-spec)
- [85: How do you write a non-functional requirement?](#85-how-do-you-write-a-non-functional-requirement)
- [86: What is the role of a design review in spec work?](#86-what-is-the-role-of-a-design-review-in-spec-work)
- [87: How do you use an agent to find gaps in a spec?](#87-how-do-you-use-an-agent-to-find-gaps-in-a-spec)
- [88: What is adversarial review of a spec?](#88-what-is-adversarial-review-of-a-spec)
- [89: How do you handle conflicting requirements?](#89-how-do-you-handle-conflicting-requirements)
- [90: What is a spec for an API change with consumers?](#90-what-is-a-spec-for-an-api-change-with-consumers)
- [91: How do you check whether an agent followed the spec?](#91-how-do-you-check-whether-an-agent-followed-the-spec)
- [92: What is a common failure when agents follow specs too literally?](#92-what-is-a-common-failure-when-agents-follow-specs-too-literally)
- [93: How do you keep long specs readable for an agent?](#93-how-do-you-keep-long-specs-readable-for-an-agent)
- [94: How do you version a spec?](#94-how-do-you-version-a-spec)
- [95: What is the difference between a living spec and a frozen spec?](#95-what-is-the-difference-between-a-living-spec-and-a-frozen-spec)
- [96: How do you archive a finished spec?](#96-how-do-you-archive-a-finished-spec)
- [97: How do you measure whether spec-driven work helps a team?](#97-how-do-you-measure-whether-spec-driven-work-helps-a-team)
- [98: What is a spec backlog?](#98-what-is-a-spec-backlog)
- [99: How do you run several agents on one spec?](#99-how-do-you-run-several-agents-on-one-spec)
- [100: What is the biggest mistake teams make when they adopt spec-driven development?](#100-what-is-the-biggest-mistake-teams-make-when-they-adopt-spec-driven-development)

### Advanced Questions (101-150)

- [101: How do you design a spec workflow for a team of many agents and humans?](#101-how-do-you-design-a-spec-workflow-for-a-team-of-many-agents-and-humans)
- [102: How would you keep a large spec tree maintainable?](#102-how-would-you-keep-a-large-spec-tree-maintainable)
- [103: How do you decide what belongs in steering versus in a per-feature spec?](#103-how-do-you-decide-what-belongs-in-steering-versus-in-a-per-feature-spec)
- [104: What are the risks of a very large steering file?](#104-what-are-the-risks-of-a-very-large-steering-file)
- [105: How do you test instructions in an AGENTS.md or rules file?](#105-how-do-you-test-instructions-in-an-agentsmd-or-rules-file)
- [106: How do you handle conflicting rules from several instruction files?](#106-how-do-you-handle-conflicting-rules-from-several-instruction-files)
- [107: How would you design a spec-to-test pipeline?](#107-how-would-you-design-a-spec-to-test-pipeline)
- [108: What are the limits of automated traceability checks?](#108-what-are-the-limits-of-automated-traceability-checks)
- [109: How do you prevent an agent from changing the spec to match the code?](#109-how-do-you-prevent-an-agent-from-changing-the-spec-to-match-the-code)
- [110: How do you handle spec changes that conflict with work in progress?](#110-how-do-you-handle-spec-changes-that-conflict-with-work-in-progress)
- [111: What is the role of spec analysis tools in a CI pipeline?](#111-what-is-the-role-of-spec-analysis-tools-in-a-ci-pipeline)
- [112: How do you design the planning step so it does not lock in a bad architecture?](#112-how-do-you-design-the-planning-step-so-it-does-not-lock-in-a-bad-architecture)
- [113: How do you evaluate whether an agent's design is sound?](#113-how-do-you-evaluate-whether-an-agents-design-is-sound)
- [114: What is a spec-driven approach to a distributed system change?](#114-what-is-a-spec-driven-approach-to-a-distributed-system-change)
- [115: How do you specify idempotency for an AI-generated API?](#115-how-do-you-specify-idempotency-for-an-ai-generated-api)
- [116: How do you specify concurrency behavior?](#116-how-do-you-specify-concurrency-behavior)
- [117: How do you spec observability for a new feature?](#117-how-do-you-spec-observability-for-a-new-feature)
- [118: What is a rollout plan in a spec?](#118-what-is-a-rollout-plan-in-a-spec)
- [119: How do you spec backward compatibility for a data format?](#119-how-do-you-spec-backward-compatibility-for-a-data-format)
- [120: How do you specify a migration that touches millions of rows?](#120-how-do-you-specify-a-migration-that-touches-millions-of-rows)
- [121: What is the risk of spec-driven development with long-running agents?](#121-what-is-the-risk-of-spec-driven-development-with-long-running-agents)
- [122: How do you store progress for an agent that works across sessions?](#122-how-do-you-store-progress-for-an-agent-that-works-across-sessions)
- [123: How do you prevent an agent from marking tasks done without evidence?](#123-how-do-you-prevent-an-agent-from-marking-tasks-done-without-evidence)
- [124: How do you handle ambiguous spec text that the agent resolves on its own?](#124-how-do-you-handle-ambiguous-spec-text-that-the-agent-resolves-on-its-own)
- [125: What is the role of tests as a specification?](#125-what-is-the-role-of-tests-as-a-specification)
- [126: How do you spec error handling across layers?](#126-how-do-you-spec-error-handling-across-layers)
- [127: How do you specify security controls that agents often miss?](#127-how-do-you-specify-security-controls-that-agents-often-miss)
- [128: How do you spec a dependency addition?](#128-how-do-you-spec-a-dependency-addition)
- [129: How would you evaluate spec quality objectively?](#129-how-would-you-evaluate-spec-quality-objectively)
- [130: What is the cost of a bad spec in an AI workflow?](#130-what-is-the-cost-of-a-bad-spec-in-an-ai-workflow)
- [131: How do you measure the token cost of a spec?](#131-how-do-you-measure-the-token-cost-of-a-spec)
- [132: How do you structure a spec so an agent loads only the relevant part?](#132-how-do-you-structure-a-spec-so-an-agent-loads-only-the-relevant-part)
- [133: What is a spec compiler idea and where does it fit?](#133-what-is-a-spec-compiler-idea-and-where-does-it-fit)
- [134: What are the trade-offs between generating code from specs and reviewing agent code?](#134-what-are-the-trade-offs-between-generating-code-from-specs-and-reviewing-agent-code)
- [135: How do you handle a spec that is correct but the product idea is wrong?](#135-how-do-you-handle-a-spec-that-is-correct-but-the-product-idea-is-wrong)
- [136: How do you audit an AI-built feature after it ships?](#136-how-do-you-audit-an-ai-built-feature-after-it-ships)
- [137: How do you handle regulated requirements in a spec?](#137-how-do-you-handle-regulated-requirements-in-a-spec)
- [138: What does a good review checklist for an agent pull request include?](#138-what-does-a-good-review-checklist-for-an-agent-pull-request-include)
- [139: How do you keep an agent from editing generated or vendored files?](#139-how-do-you-keep-an-agent-from-editing-generated-or-vendored-files)
- [140: How do you design a feedback loop between production and specs?](#140-how-do-you-design-a-feedback-loop-between-production-and-specs)
- [141: What is a multi-repo spec and how do you manage it?](#141-what-is-a-multi-repo-spec-and-how-do-you-manage-it)
- [142: How do you handle a spec that depends on an unreleased library version?](#142-how-do-you-handle-a-spec-that-depends-on-an-unreleased-library-version)
- [143: What is the role of a constitution or principles file at scale?](#143-what-is-the-role-of-a-constitution-or-principles-file-at-scale)
- [144: How do you spec a refactor without changing behavior?](#144-how-do-you-spec-a-refactor-without-changing-behavior)
- [145: What is a failure mode of spec-driven loops with agents?](#145-what-is-a-failure-mode-of-spec-driven-loops-with-agents)
- [146: How do you evaluate a spec tool before adopting it?](#146-how-do-you-evaluate-a-spec-tool-before-adopting-it)
- [147: What questions should you ask about a new spec tool's lock-in?](#147-what-questions-should-you-ask-about-a-new-spec-tools-lock-in)
- [148: How would you design a spec process for a regulated or high-risk system with AI agents?](#148-how-would-you-design-a-spec-process-for-a-regulated-or-high-risk-system-with-ai-agents)
- [149: What does a mature spec-driven practice look like?](#149-what-does-a-mature-spec-driven-practice-look-like)
- [150: How would you explain the value of spec-driven development to a skeptical engineering manager?](#150-how-would-you-explain-the-value-of-spec-driven-development-to-a-skeptical-engineering-manager)

---

# Easy Questions (1-50)

## 1: What is spec-driven development?

Spec-driven development is a way of working where you write down what you want before you let an AI agent write any code. The written spec describes the behavior, the constraints and the done conditions. The agent then builds from that spec instead of from a short chat prompt.

## 2: Why does an AI coding agent need a spec?

A short prompt leaves many choices open, such as edge cases, data formats and error handling. The agent fills those gaps with guesses, and the guesses are often wrong or inconsistent across a feature. A spec makes those choices visible so you can review them before any code exists.

## 3: What are the usual parts of a feature spec?

Most workflows split a feature into requirements, design and tasks. Requirements say what the feature must do and how to tell when it is done. Design says how it will be built. Tasks break the design into small steps the agent can finish and test one at a time.

## 4: What is a requirements document in this context?

A requirements document lists what the system must do, usually as user stories with acceptance criteria. Each criterion is something you can check, such as "when the password is wrong three times, the account is locked for 15 minutes." It describes the behavior from the user's side, not the code.

## 5: What is a design document in a spec?

A design document describes how the feature will work technically. It covers the components involved, data models, APIs, key flows and the choices made and why. A good design doc is short enough that a reviewer can read it in one sitting.

## 6: What is a tasks file?

A tasks file is an ordered checklist of implementation steps derived from the design. Each task should be small, testable and clear about what done means. Agents usually work through the list in order and tick items off as they go.

## 7: What is GitHub Spec Kit?

GitHub Spec Kit is an open source toolkit from GitHub for spec-driven development. It gives you a command line tool, called specify, that sets up a project with spec templates. It also adds slash commands for each phase, such as writing a spec, making a plan, generating tasks and implementing them.

## 8: Which agents work with GitHub Spec Kit?

GitHub says Spec Kit works with several coding agents, including GitHub Copilot, Claude Code and Gemini CLI. The exact command names differ by agent and by version, so check the Spec Kit docs for the form your agent uses.

## 9: What is Kiro?

Kiro is an agentic IDE from AWS that makes specs the unit of work. You describe a feature, and Kiro generates requirements, design and task documents for it. You can review and edit those files before the agent starts building.

## 10: What files does Kiro create for a feature spec?

For each feature, Kiro creates a folder under the project's spec directory that holds three markdown files: requirements, design and tasks. The files are plain markdown, so you can read, edit and version them like any other project file.

## 11: What are steering files in Kiro?

Steering files hold project-wide context that the agent reads before it works. They cover things such as product goals, the technology stack and the folder structure. Kiro keeps them in a steering folder inside the project.

## 12: What is a constitution in Spec Kit?

The constitution is a file of governing principles for the project, such as rules about testing, libraries or architecture. Spec Kit has a slash command to create or update it. The plan and implementation steps are then checked against it.

## 13: What is the difference between a spec and a prompt?

A prompt is a one-off instruction given to an agent in a chat. A spec is a saved document that stays in the repo, can be reviewed, and can be used again when the agent or the team changes. Prompts are fine for small fixes, while specs suit features that span several files.

## 14: What is the difference between a spec and a PRD?

A product requirements document (PRD) is written for product decisions, such as who the users are and why the feature matters. A spec is written for building the feature, with concrete behavior, interfaces and tests. Many teams keep both, and the spec links back to the PRD.

## 15: What is a spec file in a repo?

A spec file is any written document in the repo that describes intended behavior for a change. It can be a single markdown file or a folder with several files. Its main job is to be the reference that the code, the tests and the reviewers all check against.

## 16: Why keep specs in the repo instead of a wiki?

Specs in the repo are versioned with the code, so the spec for a change lives in the same branch and pull request. They are easy for agents to read because agents usually work inside the repo. A wiki page can drift away from the code without anyone noticing.

## 17: What does it mean to review a spec before coding?

It means a person reads the requirements, design and tasks and agrees to them before the agent writes code. The review catches wrong assumptions early, when they are cheap to fix. Coding only starts after the reviewer approves the spec.

## 18: What is a steering or rules file?

A steering or rules file is a long-lived instruction file that tells an agent how to work in a project. It holds conventions, banned patterns, test commands and architecture notes. Examples include AGENTS.md, CLAUDE.md and Cursor rules files.

## 19: What is AGENTS.md?

AGENTS.md is a plain markdown file at the root of a repo that gives instructions to AI coding agents. Several tools read it, including Claude Code, Cursor and GitHub Copilot. It is often used for build commands, code style and project layout.

## 20: What is CLAUDE.md?

CLAUDE.md is a file that Claude Code reads at the start of a session. It holds project instructions, such as how to run tests and which conventions to follow. Claude Code can also import other files from it, so shared content can live in one place.

## 21: What are Cursor rules?

Cursor rules are instruction files that Cursor reads when it works on a project. Newer rules live in a rules folder as markdown files with a short header that sets when each rule applies. The older single .cursorrules file is the legacy form.

## 22: What is a user story?

A user story describes a feature from the point of view of the person using it, usually in the form "as a user, I want to do X, so that Y." It keeps the focus on the value of the feature. Specs often attach acceptance criteria to each story.

## 23: What are acceptance criteria?

Acceptance criteria are the conditions that must be true for a requirement to count as done. Each one should be testable. A criterion like "the search returns results within 500 ms for 10,000 rows" can be checked, while "the search is fast" cannot.

## 24: What is traceability in a spec?

Traceability means you can follow a link from a requirement to the design part that covers it, to the task that builds it, and to the test that checks it. It lets you see whether each requirement is built and tested. It also shows which code changes are needed when a requirement changes.

## 25: What is a task in an AI-driven workflow?

A task is one small unit of work the agent can finish in one session. It should name the files involved, the expected result and the test that proves it works. Tasks that are too big make the agent lose track or mix up changes.

## 26: What does "done" mean for a task?

A task is done when the code is written, the tests for it pass, the spec checkboxes are updated, and a reviewer has looked at the change. The agent's own claim that it finished is not enough. Done should be checked by running the tests.

## 27: Why do agents need small tasks?

Agents work best with a limited amount of context at a time. Small tasks keep each change focused, make failures easier to find, and let you review each step. Large tasks tend to produce large diffs that are hard to check.

## 28: What is a plan in Spec Kit?

In Spec Kit, the plan step turns the spec into a technical implementation plan. You choose the stack and architecture here, while the spec itself stays focused on what and why. The plan is the input for generating the tasks.

## 29: What is a "what and why, not how" rule?

It is a guideline that says the spec should describe the behavior and the reasons for it, not the code structure. Keeping implementation details out of the spec lets you change the technology later without rewriting the requirements. The plan or design is where the how goes.

## 30: What does a spec usually leave out?

A good spec leaves out exact code, variable names and low-level steps that the agent can choose itself. It also avoids vague goals that no one can test. Its job is to fix the decisions that matter and leave the rest open.

## 31: What is an open question in a spec?

An open question is a decision in the spec that is not settled yet. Writing it down makes the gap visible, so it does not get filled by an agent guess. Teams often mark open questions and resolve them before approval.

## 32: What is a non-goal in a spec?

A non-goal is something the feature explicitly will not do. It stops the agent and the reviewers from adding extra scope. Writing non-goals is one of the cheapest ways to keep a change small.

## 33: What is scope creep with AI agents?

Scope creep is when an agent adds features, refactors or files that the task did not ask for. Agents do this often because they try to be helpful. A clear spec with non-goals and a short task list keeps the diff focused.

## 34: What is a spec checklist?

A spec checklist is a list of checkboxes in the spec or tasks file that marks what is done. Agents or people update it as work progresses. It gives a quick view of progress without reading the diff.

## 35: How is a spec different from a test?

A spec describes the expected behavior in plain language. A test checks that behavior in code and can fail when the behavior is wrong. Good acceptance criteria can be turned into tests, which makes the spec and the test suite agree.

## 36: What is a Given When Then format?

Given When Then is a way of writing acceptance criteria with three parts: the starting context, the action, and the expected result. For example, "given a logged-out user, when they open the cart page, then they are sent to the login page." It maps easily to automated tests.

## 37: What is EARS notation?

EARS is a set of simple sentence patterns for writing requirements, such as "when an event happens, the system shall do something." It makes requirements short and testable. Kiro's requirement files use this style, and other teams use it as well.

## 38: Why do teams review AI-generated specs?

An AI model can write a spec that looks complete but misses edge cases or uses the wrong assumptions. A reviewer checks the spec against the real product needs and the existing code. The review is the step that makes the spec trustworthy.

## 39: What is a review loop in spec-driven work?

A review loop is the cycle of drafting a spec, getting feedback, updating the spec, and repeating until it is approved. Each round should change the spec, not just the chat. The approved version is what the agent builds from.

## 40: What is a spec drift?

Spec drift happens when the code changes but the spec does not, so the two no longer match. Over time the spec becomes misleading. Teams reduce drift by updating the spec in the same pull request as the code.

## 41: How do you keep a spec in sync with code?

Update the spec in the same change that changes the behavior, and make the review check both. Some teams add a check in the pull request template or in CI that asks whether the spec was updated. Linking tasks to requirements also helps spot gaps.

## 42: What is a glossary in a spec?

A glossary defines the domain words used in the spec, such as "order," "active user" or "trial period." It stops the agent and the reviewers from using the same word in different ways. It is especially useful when a team uses words that differ from common usage.

## 43: What is a data model section in a design doc?

The data model section lists the entities, their fields, their types and the relationships between them. It may include constraints such as unique keys or required fields. Agents use it to write migrations, types and validation code.

## 44: What is an API contract in a spec?

An API contract describes the endpoints, request shapes, response shapes and error codes that a feature exposes. It can be written in plain text, in OpenAPI, or in a schema file. Frontend and backend work can then proceed against the same contract.

## 45: Why do specs list error cases?

Agents often write the happy path well and skip failures. Listing error cases, such as invalid input, timeouts and missing records, forces the spec to say what should happen. The tasks then include handling and tests for each case.

## 46: What is a definition of done in a spec workflow?

The definition of done is a team-wide list of conditions that every change must meet, such as tests passing, docs updated and a review done. It is often written in the project's rules file. Each task is checked against it in addition to its own acceptance criteria.

## 47: What is a constraint in a spec?

A constraint is a limit the solution must respect, such as a performance budget, a supported browser list, a data privacy rule or a required library. Constraints stop agents from picking options that the team cannot accept. They belong in the spec so the reviewer can see them.

## 48: What is the main benefit of spec-driven development for teams?

The main benefit is that decisions are made and reviewed in writing before code is produced. This makes the AI output easier to check, easier to hand over, and less likely to surprise the team. The specs also serve as documentation after the feature ships.

## 49: What is the main risk of spec-driven development?

The main risk is writing a long spec that nobody reads carefully, so it becomes a rubber stamp. Specs can also grow stale or become too detailed to be useful. Keeping them short, reviewed and updated avoids most of these problems.

## 50: When is spec-driven development not worth the effort?

It is usually not worth writing a full spec for a typo fix, a copy change or a quick experiment. Those tasks are small enough that a short prompt and a normal review work fine. The effort pays off for features that touch many files, several teams, or important data.

# Moderate Questions (51-100)

## 51: How does a Spec Kit workflow usually run from start to finish?

You set up the project with the specify tool, write the constitution, write the spec, make the technical plan, generate the tasks, check the artifacts for consistency, and then run the implement step. Each phase produces a file that the next phase reads. A person reviews the output of each phase before moving on.

## 52: What does a consistency check across spec artifacts look for?

It checks that the requirements, plan and tasks agree with each other and with the constitution. For example, every requirement should map to at least one task, and no task should build something the spec excludes. Spec Kit has an analyze command for this kind of check.

## 53: How do you write a good requirement for an AI agent?

Write one behavior per requirement, state the actor and the trigger, and attach a testable outcome. Name the data involved and the error cases. Keep the words plain so the agent cannot read two meanings into a single sentence.

## 54: How do you split a large feature into several specs?

Split by user-visible outcome or by a clear boundary, such as a new API, a new screen or a data migration. Each spec should be useful and testable on its own. Dependencies between specs should be written down so the order of work is clear.

## 55: What is a good size for one spec?

A spec should cover a change that one reviewer can understand in one sitting, and that results in a pull request of a reasonable size. There is no fixed number, but a spec that needs many screens of design and dozens of tasks is usually too big. Splitting it is cheaper than reviewing it badly.

## 56: How does Kiro's requirements-first workflow differ from design-first?

In the requirements-first workflow, you write requirements, then the design, then the tasks. In the design-first workflow, you start from the architecture and derive requirements and tasks from it. Pick requirements-first when behavior is unclear, and design-first when the technical approach is already decided.

## 57: How do Kiro steering files help with consistency?

Steering files hold the conventions and choices that apply to every feature, such as the chosen libraries and the folder layout. The agent reads them for each spec, so it does not need the same instructions repeated in every prompt. Changing a steering file changes the default behavior for new work.

## 58: What goes in a product steering file?

A product steering file describes the users, the main goals of the product and the business rules that matter. It helps the agent make choices that match the product, such as which errors to show to users. It should stay short and focused on facts that change rarely.

## 59: What goes in a technology steering file?

It lists the languages, frameworks, versions, libraries and tools the project uses, plus the commands for build and test. It may also say which libraries to avoid and why. Agents use it to avoid adding a second date library or an old package by mistake.

## 60: How do you keep AGENTS.md short and useful?

Keep only the instructions that the agent cannot infer from the code, such as build commands, test commands and style rules that are not enforced by a linter. Point to other docs for details instead of copying them. Review it when the project changes, because stale commands cause real failures.

## 61: How do AGENTS.md and CLAUDE.md relate?

Some teams keep the shared instructions in AGENTS.md and make CLAUDE.md a short file that imports it. This lets several agents read the same rules without duplicating them. Claude Code supports importing other files from CLAUDE.md, so the arrangement works in that tool.

## 62: What is the difference between a rule and a spec?

A rule applies to all work in the project, such as "use the repo's logger" or "never edit generated files." A spec applies to one feature or change and describes its behavior. Rules change rarely, while specs are written for each piece of work.

## 63: How do you make a Cursor rule apply only to some files?

Cursor rules can set a file pattern or a description that decides when they are included. A rule for test files, for example, can apply only when the agent works on paths that match the test pattern. This keeps the context small and the instructions relevant.

## 64: How do you write a task that an agent can verify?

Include the files to change, the expected behavior, the commands to run, and the test that must pass. Phrase the task so the agent can run something and see a result. A task without a check tends to be marked done too early.

## 65: What should a review of an AI-written task list look at?

The reviewer checks that each task maps to a requirement, that the order makes sense, and that no task depends on something not built yet. They also check for tasks that are too large or too vague. A task list with missing error handling is a common finding.

## 66: How do you handle a requirement the agent cannot meet?

Stop the task, write down what blocks it, and update the spec with the decision. Options include changing the requirement, adding a dependency, or splitting the work. The agent should not silently change the requirement to make the code pass.

## 67: What is a spec change request during implementation?

It is a change to the spec that happens after coding starts, usually because of a new fact or a rejected design. The spec is updated first, reviewed, and then the tasks are adjusted. Changing code without changing the spec is a common cause of drift.

## 68: How do you stop an agent from editing outside the task scope?

Tell the agent the exact files or folders it may change, and list the non-goals in the spec. Review the diff before merging and reject unrelated changes. Some tools let you limit file access or require approval for edits, which adds a second guard.

## 69: What is a test-first approach with specs?

In a test-first approach, the acceptance criteria become failing tests before the implementation is written. The agent then writes code until the tests pass. This ties the spec directly to the verification and makes completion easy to check.

## 70: How do tests and specs connect in a traceability matrix?

A traceability matrix lists each requirement next to the design section, the tasks and the tests that cover it. Empty cells show gaps, such as a requirement with no test. Some teams keep this table in the spec folder, while others generate it from tags in the tests.

## 71: How do you tag requirements so tests can point back to them?

Give each requirement a stable ID, such as REQ-012, and put that ID in the test name or a comment. The tasks can reference the same ID. Stable IDs survive edits to the wording, which keeps the link intact.

## 72: What is a stable ID and why does it matter?

A stable ID is a permanent label for a requirement that does not change when the text is edited or the items are reordered. It makes references from tasks, tests and reviews reliable. Renumbering the list after every edit breaks those references.

## 73: How do you review an agent's pull request against a spec?

Open the spec and walk through each requirement, then find the code and tests that cover it. Check that the tests really test the acceptance criteria, not just that they pass. Look for changes that are not covered by any requirement.

## 74: What makes a review loop with an agent effective?

Each loop should give the agent specific feedback tied to a requirement or a task, and ask it to fix that one issue. The agent should rerun the tests after each fix and report what changed. Vague feedback such as "make it better" leads to long loops with little progress.

## 75: How many review rounds is normal?

There is no fixed number, but a spec that needs many rounds often has unclear goals or missing decisions. A few focused rounds are usual for a medium feature. If the rounds keep finding new problems, stop and rewrite the spec instead.

## 76: What is an agent-generated spec and how should you treat it?

It is a spec written by an AI tool from a short prompt or from existing code. Treat it as a draft. Check each requirement against the product needs, remove invented behavior, and fill in the decisions the tool could not know.

## 77: How do you generate a spec from existing code?

You can ask an agent to read the module and describe its current behavior, then correct that description by hand. Kiro can generate foundational steering files from an existing code base, for example. The result documents what the code does today, which may differ from what it should do.

## 78: What is a brownfield spec?

A brownfield spec is written for a change to an existing system, not for a new one. It describes the current behavior, the change, and what must not break. Brownfield specs usually need more constraints and a clear compatibility section.

## 79: How do you write a spec for a bug fix?

Describe the current wrong behavior, the expected behavior, and how to reproduce it. Add a requirement that the bug does not come back, with a test that fails on the old code. Keep the change small and say what else must stay the same.

## 80: How do you spec a database migration?

Write the target schema, the steps to move data, the rollback plan and the expected downtime. Include how existing rows are backfilled and how the app works during the change. Tasks should split the migration into safe, reversible steps.

## 81: What should a spec say about security?

It should name the data that is sensitive, who may access it, how authentication works, and what input is trusted. It should list the threats the team cares about, such as injection or leaked tokens. Security rules that apply to all work can go in the steering or rules file.

## 82: What should a spec say about performance?

It should set measurable limits, such as response time under a given load, memory use or the size of a payload. Vague goals like "fast" are not useful to an agent. Include how the limit will be measured.

## 83: How do specs help with accessibility?

Accessibility requirements such as keyboard support, screen reader labels and color contrast can be written as acceptance criteria. Without them, an agent may produce a visually correct page that fails basic checks. Tests or audits then verify those criteria.

## 84: How do you handle a feature flag in a spec?

Describe the flag name, its default value, who sees the feature when it is on, and how it is removed later. Tasks should include the flag check and the test for both states. A spec without a removal plan often leaves dead code behind.

## 85: How do you write a non-functional requirement?

Name the quality, the measure, the target value and the condition, such as "99 percent of search requests finish within 300 ms under 50 concurrent users." It should be testable with a load test or monitoring. Non-functional requirements often get skipped unless they are written down.

## 86: What is the role of a design review in spec work?

A design review checks the technical approach against the requirements, the existing architecture and the team's standards. It catches risky choices such as new dependencies or cross-service coupling. The review should happen before the tasks are generated.

## 87: How do you use an agent to find gaps in a spec?

Ask the agent to list the questions a developer would need answered before building the feature. Review its list and decide which questions are real gaps. Treat the agent's list as a checklist, not as an authority on what the product should do.

## 88: What is adversarial review of a spec?

Adversarial review means asking an agent or a person to try to break the spec by finding ambiguous wording, missing cases and contradictions. Some teams run a second agent that only reviews the spec for errors. The point is to find problems before the code exists.

## 89: How do you handle conflicting requirements?

Write both requirements down, mark the conflict, and decide which one wins for each case. The decision should be recorded in the spec with a reason. Leaving the conflict for the agent to resolve often leads to inconsistent behavior.

## 90: What is a spec for an API change with consumers?

It should list the existing consumers, the change, the versioning plan and the deprecation timeline. Tasks should cover updating the consumers or keeping the old contract working. Breaking changes should have their own requirement and test.

## 91: How do you check whether an agent followed the spec?

Compare the diff against the tasks and requirements, then run the tests and the linters. Check the spec checkboxes and the traceability links. A passing test suite alone does not prove that the spec was followed.

## 92: What is a common failure when agents follow specs too literally?

An agent may implement exactly what the spec says even when the result is clearly wrong, because the spec missed a case. It can also build a feature that matches the text but not the user's goal. Reviewers should watch for these gaps and update the spec.

## 93: How do you keep long specs readable for an agent?

Use short sections with headings, clear IDs and tables where they help. Remove repeated text and move shared rules to steering files. A short, well-structured spec is easier for an agent to follow than a long one with mixed topics.

## 94: How do you version a spec?

Keep the spec in version control with the code, and treat each approved change as a commit or a pull request. When a feature is revised, record what changed and why in the spec history. Old versions remain useful as a record of decisions.

## 95: What is the difference between a living spec and a frozen spec?

A living spec is updated as the feature changes and reflects the current behavior. A frozen spec is written once for a change and then kept as a record. Many teams use living specs for ongoing products and frozen specs for one-time projects.

## 96: How do you archive a finished spec?

Move it out of the active folder, mark its status as shipped, and link it from the pull request that delivered it. Keep the requirements and decisions, since they explain the system later. Remove drafts and notes that no longer add value.

## 97: How do you measure whether spec-driven work helps a team?

Track the number of review rounds, the rework after merge, the defects that match missing requirements, and the time from approved spec to merged change. Compare these numbers before and after the practice. Surveys of the team also show whether the process feels helpful or slow.

## 98: What is a spec backlog?

A spec backlog is a list of planned features or changes that have been written as short specs or outlines. It helps the team pick the next item and keep the agents busy with approved work. Items move from draft to approved before any code is written.

## 99: How do you run several agents on one spec?

Split the tasks so each agent works on separate files, and make dependencies explicit. Agents working on the same file at once cause merge conflicts and inconsistent edits. A person should merge the results and run the full test suite.

## 100: What is the biggest mistake teams make when they adopt spec-driven development?

The most common mistake is writing specs as a formality after the code is written, so they describe the code instead of guiding it. Another is writing overly long specs that nobody reads. Specs should come first, stay short, and be reviewed before implementation starts.

# Advanced Questions (101-150)

## 101: How do you design a spec workflow for a team of many agents and humans?

Define who owns each phase, which artifacts each role approves, and how agents are assigned work. Keep the spec as the shared contract, with IDs that link requirements, tasks and tests. Set up merge rules so agent output goes through the same review as human output.

## 102: How would you keep a large spec tree maintainable?

Use one folder per feature with a fixed set of files, shared glossary and steering files at the top level, and stable IDs across the tree. Add a lint or script that checks links, IDs and required sections. Without tooling, large trees drift and become hard to navigate.

## 103: How do you decide what belongs in steering versus in a per-feature spec?

Put facts that apply to most work in steering, such as stack, conventions and commands. Put behavior that applies to one change in the feature spec. A useful test is whether the instruction would still matter for the next unrelated feature.

## 104: What are the risks of a very large steering file?

It uses up context on every task, which can push out details the agent needs for the current change. It may also contain conflicting rules that the agent resolves in unpredictable ways. Keep steering short, split by area when needed, and review it as code.

## 105: How do you test instructions in an AGENTS.md or rules file?

Write a small set of scenario tasks, run the agent with and without a rule, and compare the output. Check that the rule changes behavior in the expected direction. Rules that make no measurable difference should be removed.

## 106: How do you handle conflicting rules from several instruction files?

Decide a precedence order, such as project rules over user rules, and state it in the files. Remove duplicates and keep one source of truth for each rule. Some tools merge files in a fixed order, so check how your tool loads them.

## 107: How would you design a spec-to-test pipeline?

Parse the requirement IDs from the spec, require each one to appear in at least one test name or tag, and fail the build if a requirement has no test. Store the mapping in a generated report. Keep the check in CI so gaps are caught on every change.

## 108: What are the limits of automated traceability checks?

A script can confirm that an ID appears in a test, but not that the test really checks the requirement. Tests can be tagged and still be weak. Human review of the most important requirements is still needed.

## 109: How do you prevent an agent from changing the spec to match the code?

Make the spec files protected in review, so changes to them need explicit approval. Require that spec changes come in their own commit or pull request with a reason. Track the spec as a separate owner in the review rules.

## 110: How do you handle spec changes that conflict with work in progress?

Record the new decision, mark affected tasks as blocked or changed, and tell the agents working on them. Rebase or re-plan the in-progress tasks instead of patching them silently. The spec history should show when and why the requirement changed.

## 111: What is the role of spec analysis tools in a CI pipeline?

They can check that spec files have the required sections, that IDs are unique, that links resolve and that tasks reference real requirements. Running them in CI catches broken specs before a reviewer sees them. They do not replace the human judgment about whether the spec is right.

## 112: How do you design the planning step so it does not lock in a bad architecture?

Ask the plan to list the alternatives it considered and the trade-offs. Require a review of the chosen option before tasks are generated. Keep the plan revisable, since a plan written early is usually based on partial information.

## 113: How do you evaluate whether an agent's design is sound?

Check it against the constraints, the existing patterns in the codebase, the failure modes and the operational needs, such as logging and rollback. Ask whether a new dependency or service is really needed. A design that adds many new parts for a small feature is a warning sign.

## 114: What is a spec-driven approach to a distributed system change?

Write the contract between services first, including versioning, timeouts, retries and error semantics. Then write the change in each service with its own tasks. Integration tests should map back to the cross-service requirements.

## 115: How do you specify idempotency for an AI-generated API?

State which operations may be retried, what key identifies a request, and how duplicates are detected. Add tests that send the same request twice and check the result. Without this, agents often leave out idempotency keys.

## 116: How do you specify concurrency behavior?

Describe what happens when two requests change the same record, including locking, optimistic checks or last-write rules. Add a test that runs the concurrent case. Agents tend to ignore race conditions unless the spec names them.

## 117: How do you spec observability for a new feature?

List the events to log, the metrics to expose, the traces to add, and the alerts that matter. Name the fields that must never be logged, such as personal data. Tasks should cover the instrumentation and a test that checks the emitted data.

## 118: What is a rollout plan in a spec?

A rollout plan describes how the change reaches users, such as a feature flag, a percentage rollout or a migration window. It states the success signals and the rollback trigger. Tasks should include the flag, the monitoring and the cleanup after full rollout.

## 119: How do you spec backward compatibility for a data format?

Describe the old and new formats, how readers handle both, and when the old format can be removed. Add tests that read data written by the old version. Without this, agents often break existing stored data during refactors.

## 120: How do you specify a migration that touches millions of rows?

Write the batch size, the order of operations, the progress tracking, the resume behavior and the verification query. Include the impact on locks and replicas. Tasks should split the work into steps that can be paused and checked.

## 121: What is the risk of spec-driven development with long-running agents?

An agent working for a long time can drift away from the spec, forget earlier decisions, or accumulate unrelated changes. Limit the session scope, check progress against the tasks often, and restart with a fresh context when needed. Keep the spec and the progress notes in files, not only in the chat.

## 122: How do you store progress for an agent that works across sessions?

Use a progress file that lists the completed tasks, open questions and the next step. The agent reads it at the start of each session. Keep the file in the repo so it can be reviewed, and update it in the same change as the code.

## 123: How do you prevent an agent from marking tasks done without evidence?

Require a link to a passing test run or a command output for each completed task. Reviewers reject checkbox changes without evidence. Some teams make the check part of the pull request template.

## 124: How do you handle ambiguous spec text that the agent resolves on its own?

Ask the agent to list every decision it made that the spec did not state, and review that list. Move important decisions back into the spec. Consider making the agent stop and ask when the ambiguity affects data or security.

## 125: What is the role of tests as a specification?

Tests are an executable form of the spec. Property-based tests and example-based tests can state rules that prose describes loosely. When a test and the spec disagree, the team has to decide which one is right and fix the other.

## 126: How do you spec error handling across layers?

Define the error types, which layer creates each one, how they map to status codes or UI messages, and what is logged. Add tests for each path. Agents often return generic errors unless the spec names the cases.

## 127: How do you specify security controls that agents often miss?

Name the input validation rules, the authorization checks for each action, the secret handling and the output encoding. Add tests that try the unauthorized and malformed cases. Include the dependency policy for new packages.

## 128: How do you spec a dependency addition?

Write why the dependency is needed, the alternatives considered, the license, the maintenance status and the security record. Require approval before adding it. Agents tend to add packages to solve small problems, so this step matters.

## 129: How would you evaluate spec quality objectively?

Score the spec on criteria such as testability of each requirement, presence of non-goals, clear error cases, stable IDs and resolved open questions. Compare scores over time and across authors. Use the score to guide review, not as the only measure.

## 130: What is the cost of a bad spec in an AI workflow?

A bad spec leads to many agent runs, large rewrites and reviews that repeat the same questions. Token cost and time both grow with each round. Investing in the spec upfront usually costs less than fixing the output later.

## 131: How do you measure the token cost of a spec?

Count the tokens of the files an agent loads for each task, including steering, the spec and the code it reads. Track how this changes over time as the spec grows. Keep the files focused so each task loads only what it needs.

## 132: How do you structure a spec so an agent loads only the relevant part?

Split by feature and by concern, with short index files that link to the detail. Agents then read the index first and open only the sections they need. This keeps the context small without losing the full record.

## 133: What is a spec compiler idea and where does it fit?

Some tools treat the spec as the source and generate code, tests or docs from it. The idea is that the spec is the primary artifact and the code is derived. Today most agent workflows still use the spec as guidance and keep the code as the source of runtime behavior.

## 134: What are the trade-offs between generating code from specs and reviewing agent code?

Generating everything from specs can be fast, but the generated code may be hard to change by hand and may hide design choices. Reviewing agent code keeps humans in control of the implementation. Most teams use a mix, with generated scaffolding and reviewed logic.

## 135: How do you handle a spec that is correct but the product idea is wrong?

Escalate to the product owner and record the disagreement in the spec. A spec review checks correctness against requirements, but it cannot fix a bad product goal. Stop implementation until the goal is agreed.

## 136: How do you audit an AI-built feature after it ships?

Compare the shipped behavior against the requirements, review the traceability links, and check the monitoring for unexpected paths. Look for code that has no requirement behind it. Record gaps as follow-up specs.

## 137: How do you handle regulated requirements in a spec?

Write each regulatory rule as a requirement with a source citation and an owner. Add evidence requirements, such as audit logs or retention rules, and tests for them. Keep approvals and sign-offs in the spec history so an auditor can follow them.

## 138: What does a good review checklist for an agent pull request include?

It includes whether the diff matches the task, whether every acceptance criterion has a test, whether the spec was updated, whether new dependencies were approved, and whether logs contain no sensitive data. It also checks for unrelated edits and leftover debug code. Keep the checklist short enough that reviewers use it.

## 139: How do you keep an agent from editing generated or vendored files?

Put those paths in the rules file as off-limits, and configure the linter or the review tool to flag changes there. Regenerate the files through their official command instead of editing them. A lockfile or generated client should never be edited by hand.

## 140: How do you design a feedback loop between production and specs?

Send incidents, support tickets and metrics back into the spec backlog as new requirements or corrections. Link each incident to the spec that should have covered it. Review these links in planning so the specs improve over time.

## 141: What is a multi-repo spec and how do you manage it?

A multi-repo spec describes a change that touches several repositories. Keep one parent spec with links to per-repo tasks and contracts. Version the shared contracts carefully, since each repo may release on a different schedule.

## 142: How do you handle a spec that depends on an unreleased library version?

Record the version constraint, the expected release date and a fallback plan. Add a task to check the release and update the code. Agents should not guess the library API from the planned version.

## 143: What is the role of a constitution or principles file at scale?

It sets the rules that all specs must follow, such as test coverage, error handling and data policy. At scale it prevents each team from inventing its own standard. Changes to it should be rare and reviewed by people who own the standards.

## 144: How do you spec a refactor without changing behavior?

Write the behavior that must stay the same as a set of characterization tests or as acceptance criteria. The tasks should move code in small steps with the tests passing at each step. Non-goals should exclude any behavior change.

## 145: What is a failure mode of spec-driven loops with agents?

The loop can become a cycle where the agent fixes a test, the reviewer rejects the fix, and the spec keeps changing without progress. Break the cycle by stopping, rewriting the requirement clearly, or asking a person to decide. Set a limit on the number of rounds before escalation.

## 146: How do you evaluate a spec tool before adopting it?

Try it on a real feature from your backlog and measure the review time, the rework and the clarity of the output. Check how it stores files, how it fits your agent and CI, and how it handles version updates. Confirm the command names and file layout against the current docs, since they change.

## 147: What questions should you ask about a new spec tool's lock-in?

Ask whether the specs are plain markdown that you can keep without the tool, whether the agent integration is optional, and how the templates can be changed. Check the license and the maintenance history. Plain files are easier to move later than a proprietary format.

## 148: How would you design a spec process for a regulated or high-risk system with AI agents?

Require two reviewers for specs and for protected code paths, keep requirement IDs in the audit trail, and use feature flags with staged rollout. Restrict agent write access to the repo and log agent actions. Test the security and data requirements with independent checks.

## 149: What does a mature spec-driven practice look like?

Specs are short, reviewed and linked to tests and tasks. Steering files are current, progress is recorded in the repo, and drift is caught by CI and review. Agents do most of the routine work, and humans decide the requirements and check the risky parts.

## 150: How would you explain the value of spec-driven development to a skeptical engineering manager?

Explain that the spec is cheap to change and the code is expensive, so deciding in writing first saves rework. Show the traceability from requirement to test as a way to check agent output. Start with one feature, measure the review rounds and rework, and let the numbers decide whether to continue.
