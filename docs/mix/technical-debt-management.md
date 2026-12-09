# Technical Debt Management Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about technical debt management: 50 easy, 50 moderate and 50 advanced. Technical debt is a practice and not a tool, so the answers are not tied to one version of any framework. Code examples are in JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is technical debt?](#1-what-is-technical-debt)
- [2: Who first used the term technical debt?](#2-who-first-used-the-term-technical-debt)
- [3: Why is technical debt a useful metaphor?](#3-why-is-technical-debt-a-useful-metaphor)
- [4: What is the difference between deliberate and accidental technical debt?](#4-what-is-the-difference-between-deliberate-and-accidental-technical-debt)
- [5: What are some common signs of technical debt?](#5-what-are-some-common-signs-of-technical-debt)
- [6: What is code smell?](#6-what-is-code-smell)
- [7: Can you give a simple example of code that adds technical debt?](#7-can-you-give-a-simple-example-of-code-that-adds-technical-debt)
- [8: What is duplicated code and why is it a problem?](#8-what-is-duplicated-code-and-why-is-it-a-problem)
- [9: What is dead code?](#9-what-is-dead-code)
- [10: What is a TODO comment and does it count as debt?](#10-what-is-a-todo-comment-and-does-it-count-as-debt)
- [11: What is refactoring?](#11-what-is-refactoring)
- [12: How is refactoring different from rewriting code?](#12-how-is-refactoring-different-from-rewriting-code)
- [13: What is legacy code?](#13-what-is-legacy-code)
- [14: What is the boy scout rule?](#14-what-is-the-boy-scout-rule)
- [15: What is the difference between a bug and technical debt?](#15-what-is-the-difference-between-a-bug-and-technical-debt)
- [16: What is a quick win in debt cleanup?](#16-what-is-a-quick-win-in-debt-cleanup)
- [17: Why do deadlines create technical debt?](#17-why-do-deadlines-create-technical-debt)
- [18: What is a hard-coded value and why can it be debt?](#18-what-is-a-hard-coded-value-and-why-can-it-be-debt)
- [19: What is a magic number?](#19-what-is-a-magic-number)
- [20: What is a god class or god object?](#20-what-is-a-god-class-or-god-object)
- [21: What is coupling and why does high coupling create debt?](#21-what-is-coupling-and-why-does-high-coupling-create-debt)
- [22: What is cohesion?](#22-what-is-cohesion)
- [23: What is a test suite and how does it reduce debt?](#23-what-is-a-test-suite-and-how-does-it-reduce-debt)
- [24: What is a feature flag and can it create debt?](#24-what-is-a-feature-flag-and-can-it-create-debt)
- [25: What is an outdated library and why is it a debt issue?](#25-what-is-an-outdated-library-and-why-is-it-a-debt-issue)
- [26: What is a dependency upgrade?](#26-what-is-a-dependency-upgrade)
- [27: What is semantic versioning?](#27-what-is-semantic-versioning)
- [28: What is a lockfile and why does it matter for upgrades?](#28-what-is-a-lockfile-and-why-does-it-matter-for-upgrades)
- [29: What is a risk register?](#29-what-is-a-risk-register)
- [30: What is a backlog and how does debt fit into it?](#30-what-is-a-backlog-and-how-does-debt-fit-into-it)
- [31: What is a ticket for debt and what should it include?](#31-what-is-a-ticket-for-debt-and-what-should-it-include)
- [32: What is the difference between paying down debt and avoiding debt?](#32-what-is-the-difference-between-paying-down-debt-and-avoiding-debt)
- [33: What is a code review and how does it help with debt?](#33-what-is-a-code-review-and-how-does-it-help-with-debt)
- [34: What is a static analysis tool?](#34-what-is-a-static-analysis-tool)
- [35: What is cyclomatic complexity?](#35-what-is-cyclomatic-complexity)
- [36: What is a code coverage report?](#36-what-is-a-code-coverage-report)
- [37: What is a rewrite?](#37-what-is-a-rewrite)
- [38: What is a big-bang release?](#38-what-is-a-big-bang-release)
- [39: What is a proof of concept for debt work?](#39-what-is-a-proof-of-concept-for-debt-work)
- [40: What is a spike?](#40-what-is-a-spike)
- [41: How do you explain technical debt to a manager?](#41-how-do-you-explain-technical-debt-to-a-manager)
- [42: What is a sprint or iteration and how do teams reserve time for debt?](#42-what-is-a-sprint-or-iteration-and-how-do-teams-reserve-time-for-debt)
- [43: What is an architecture decision record?](#43-what-is-an-architecture-decision-record)
- [44: What is a README file and how does it relate to debt?](#44-what-is-a-readme-file-and-how-does-it-relate-to-debt)
- [45: What is a monolith?](#45-what-is-a-monolith)
- [46: What is a microservice?](#46-what-is-a-microservice)
- [47: What is a deprecated API?](#47-what-is-a-deprecated-api)
- [48: What is a test flake and why is it a debt problem?](#48-what-is-a-test-flake-and-why-is-it-a-debt-problem)
- [49: What is a retrospective and how can it help with debt?](#49-what-is-a-retrospective-and-how-can-it-help-with-debt)
- [50: What is a simple way to start managing technical debt in a small team?](#50-what-is-a-simple-way-to-start-managing-technical-debt-in-a-small-team)

### Moderate Questions (51-100)

- [51: What is the technical debt quadrant?](#51-what-is-the-technical-debt-quadrant)
- [52: What is reckless deliberate debt?](#52-what-is-reckless-deliberate-debt)
- [53: What is prudent inadvertent debt?](#53-what-is-prudent-inadvertent-debt)
- [54: How do you measure technical debt?](#54-how-do-you-measure-technical-debt)
- [55: What is a debt ratio?](#55-what-is-a-debt-ratio)
- [56: What is code churn and how is it used to find debt?](#56-what-is-code-churn-and-how-is-it-used-to-find-debt)
- [57: What is a hotspot?](#57-what-is-a-hotspot)
- [58: How do you track technical debt over time?](#58-how-do-you-track-technical-debt-over-time)
- [59: What are some useful labels for debt tickets?](#59-what-are-some-useful-labels-for-debt-tickets)
- [60: How do you prioritize technical debt?](#60-how-do-you-prioritize-technical-debt)
- [61: What is cost of delay?](#61-what-is-cost-of-delay)
- [62: What is WSJF?](#62-what-is-wsjf)
- [63: How do you make a business case for paying down debt?](#63-how-do-you-make-a-business-case-for-paying-down-debt)
- [64: What numbers help make a debt business case convincing?](#64-what-numbers-help-make-a-debt-business-case-convincing)
- [65: What are strangler fig migrations?](#65-what-are-strangler-fig-migrations)
- [66: How does a strangler fig migration work in practice?](#66-how-does-a-strangler-fig-migration-work-in-practice)
- [67: What are the risks of a strangler fig migration?](#67-what-are-the-risks-of-a-strangler-fig-migration)
- [68: What is the branch by abstraction pattern?](#68-what-is-the-branch-by-abstraction-pattern)
- [69: What is parallel change or expand and contract?](#69-what-is-parallel-change-or-expand-and-contract)
- [70: What is a feature toggle used for in refactoring?](#70-what-is-a-feature-toggle-used-for-in-refactoring)
- [71: What is a characterization test?](#71-what-is-a-characterization-test)
- [72: What is a seam in legacy code?](#72-what-is-a-seam-in-legacy-code)
- [73: How do you refactor a large function safely?](#73-how-do-you-refactor-a-large-function-safely)
- [74: What is a dependency injection and how does it help refactoring?](#74-what-is-a-dependency-injection-and-how-does-it-help-refactoring)
- [75: What is a codemod?](#75-what-is-a-codemod)
- [76: How do you upgrade a major version of a framework safely?](#76-how-do-you-upgrade-a-major-version-of-a-framework-safely)
- [77: What tools help keep dependencies up to date?](#77-what-tools-help-keep-dependencies-up-to-date)
- [78: How do you handle a dependency that is no longer maintained?](#78-how-do-you-handle-a-dependency-that-is-no-longer-maintained)
- [79: What is a wrapper or adapter around a third-party library?](#79-what-is-a-wrapper-or-adapter-around-a-third-party-library)
- [80: How do you decide between rewrite and refactor?](#80-how-do-you-decide-between-rewrite-and-refactor)
- [81: What is the second-system effect?](#81-what-is-the-second-system-effect)
- [82: Why do rewrites often fail?](#82-why-do-rewrites-often-fail)
- [83: What is Joel Spolsky's advice about rewrites?](#83-what-is-joel-spolskys-advice-about-rewrites)
- [84: How do you measure whether a refactor worked?](#84-how-do-you-measure-whether-a-refactor-worked)
- [85: What are DORA metrics and how do they relate to debt?](#85-what-are-dora-metrics-and-how-do-they-relate-to-debt)
- [86: What is change failure rate?](#86-what-is-change-failure-rate)
- [87: What is lead time for changes?](#87-what-is-lead-time-for-changes)
- [88: What is cycle time and how do you use it?](#88-what-is-cycle-time-and-how-do-you-use-it)
- [89: What is a good way to show debt progress to stakeholders?](#89-what-is-a-good-way-to-show-debt-progress-to-stakeholders)
- [90: How do you handle a team that keeps adding new debt?](#90-how-do-you-handle-a-team-that-keeps-adding-new-debt)
- [91: How do you deal with a manager who says there is no time for debt?](#91-how-do-you-deal-with-a-manager-who-says-there-is-no-time-for-debt)
- [92: What is a legacy modernization roadmap?](#92-what-is-a-legacy-modernization-roadmap)
- [93: How do you find the highest risk parts of legacy code?](#93-how-do-you-find-the-highest-risk-parts-of-legacy-code)
- [94: What is bus factor and why does it matter for debt?](#94-what-is-bus-factor-and-why-does-it-matter-for-debt)
- [95: How do you clean up dead feature flags?](#95-how-do-you-clean-up-dead-feature-flags)
- [96: What should you do when a debt fix changes how the system behaves?](#96-what-should-you-do-when-a-debt-fix-changes-how-the-system-behaves)
- [97: How do you handle debt in a shared library used by many teams?](#97-how-do-you-handle-debt-in-a-shared-library-used-by-many-teams)
- [98: What is an error budget and how does it relate to debt?](#98-what-is-an-error-budget-and-how-does-it-relate-to-debt)
- [99: How do you keep debt work from blocking feature work?](#99-how-do-you-keep-debt-work-from-blocking-feature-work)
- [100: What are common mistakes teams make with technical debt?](#100-what-are-common-mistakes-teams-make-with-technical-debt)

### Advanced Questions (101-150)

- [101: How would you explain the cost of technical debt to a board that only reads revenue numbers?](#101-how-would-you-explain-the-cost-of-technical-debt-to-a-board-that-only-reads-revenue-numbers)
- [102: How do you decide when a monolith should be split into services?](#102-how-do-you-decide-when-a-monolith-should-be-split-into-services)
- [103: How do you handle a shared database that many services write to?](#103-how-do-you-handle-a-shared-database-that-many-services-write-to)
- [104: What is the expand and contract pattern for database schema changes?](#104-what-is-the-expand-and-contract-pattern-for-database-schema-changes)
- [105: How do you approach security debt differently from other debt?](#105-how-do-you-approach-security-debt-differently-from-other-debt)
- [106: How do you handle an old authentication system with weak password hashing?](#106-how-do-you-handle-an-old-authentication-system-with-weak-password-hashing)
- [107: How do you measure the return on a debt investment?](#107-how-do-you-measure-the-return-on-a-debt-investment)
- [108: What is an architecture fitness function?](#108-what-is-an-architecture-fitness-function)
- [109: How do you handle debt in a system with no tests and no documentation?](#109-how-do-you-handle-debt-in-a-system-with-no-tests-and-no-documentation)
- [110: What is the right order to pay down debt in a large system?](#110-what-is-the-right-order-to-pay-down-debt-in-a-large-system)
- [111: How do you measure the impact of debt on developer productivity?](#111-how-do-you-measure-the-impact-of-debt-on-developer-productivity)
- [112: What is the risk of a long-lived feature branch?](#112-what-is-the-risk-of-a-long-lived-feature-branch)
- [113: How do you handle a debt item that the original author will not explain?](#113-how-do-you-handle-a-debt-item-that-the-original-author-will-not-explain)
- [114: What are the signs that a refactor has gone too far?](#114-what-are-the-signs-that-a-refactor-has-gone-too-far)
- [115: How do you handle debt during an acquisition or merger?](#115-how-do-you-handle-debt-during-an-acquisition-or-merger)
- [116: How do you deal with generated code that creates debt?](#116-how-do-you-deal-with-generated-code-that-creates-debt)
- [117: What is a sunset policy for internal tools?](#117-what-is-a-sunset-policy-for-internal-tools)
- [118: How do you manage debt in infrastructure as code?](#118-how-do-you-manage-debt-in-infrastructure-as-code)
- [119: How do you decide whether to upgrade or stay on an old version of a runtime?](#119-how-do-you-decide-whether-to-upgrade-or-stay-on-an-old-version-of-a-runtime)
- [120: How would you handle a team that wants to rewrite a service from scratch?](#120-how-would-you-handle-a-team-that-wants-to-rewrite-a-service-from-scratch)
- [121: What is the role of a platform team in managing debt?](#121-what-is-the-role-of-a-platform-team-in-managing-debt)
- [122: How do you handle debt that exists in a vendor product you cannot change?](#122-how-do-you-handle-debt-that-exists-in-a-vendor-product-you-cannot-change)
- [123: What is a debt budget?](#123-what-is-a-debt-budget)
- [124: How do you prevent debt from growing during a fast-moving startup phase?](#124-how-do-you-prevent-debt-from-growing-during-a-fast-moving-startup-phase)
- [125: What is the difference between a code smell and an architecture smell?](#125-what-is-the-difference-between-a-code-smell-and-an-architecture-smell)
- [126: How would you handle a scenario where a critical service depends on a library with a serious security bug, and the fix is a major version upgrade?](#126-how-would-you-handle-a-scenario-where-a-critical-service-depends-on-a-library-with-a-serious-security-bug-and-the-fix-is-a-major-version-upgrade)
- [127: A team says its build takes 45 minutes and developers have stopped running tests locally. What do you do?](#127-a-team-says-its-build-takes-45-minutes-and-developers-have-stopped-running-tests-locally-what-do-you-do)
- [128: Your team wants to move from JavaScript to TypeScript across a large code base. How do you plan it?](#128-your-team-wants-to-move-from-javascript-to-typescript-across-a-large-code-base-how-do-you-plan-it)
- [129: A product manager wants a new feature in a module that has a lot of debt. What is your advice?](#129-a-product-manager-wants-a-new-feature-in-a-module-that-has-a-lot-of-debt-what-is-your-advice)
- [130: How do you handle a legacy system where the only expert has left the company?](#130-how-do-you-handle-a-legacy-system-where-the-only-expert-has-left-the-company)
- [131: What is the cost of a feature flag that is never removed, and how would you audit it?](#131-what-is-the-cost-of-a-feature-flag-that-is-never-removed-and-how-would-you-audit-it)
- [132: How would you approach a monolithic front end that is slow and hard to change?](#132-how-would-you-approach-a-monolithic-front-end-that-is-slow-and-hard-to-change)
- [133: How do you handle inconsistent code style across a large team?](#133-how-do-you-handle-inconsistent-code-style-across-a-large-team)
- [134: Describe a time you would choose not to pay down a piece of debt.](#134-describe-a-time-you-would-choose-not-to-pay-down-a-piece-of-debt)
- [135: How do you prevent a debt cleanup from breaking production?](#135-how-do-you-prevent-a-debt-cleanup-from-breaking-production)
- [136: What is shadow traffic and how does it help with refactoring?](#136-what-is-shadow-traffic-and-how-does-it-help-with-refactoring)
- [137: How do you clean up a large set of old tests that are slow and flaky?](#137-how-do-you-clean-up-a-large-set-of-old-tests-that-are-slow-and-flaky)
- [138: How would you handle a situation where two teams both want to change the same shared module?](#138-how-would-you-handle-a-situation-where-two-teams-both-want-to-change-the-same-shared-module)
- [139: How do you approach debt in a system with heavy use of global state?](#139-how-do-you-approach-debt-in-a-system-with-heavy-use-of-global-state)
- [140: How do you know when a legacy system should be retired instead of improved?](#140-how-do-you-know-when-a-legacy-system-should-be-retired-instead-of-improved)
- [141: How do you handle performance debt that was hidden by a caching layer?](#141-how-do-you-handle-performance-debt-that-was-hidden-by-a-caching-layer)
- [142: How do you manage debt when the team uses a monorepo with many packages?](#142-how-do-you-manage-debt-when-the-team-uses-a-monorepo-with-many-packages)
- [143: How would you help a team that is afraid to change legacy code?](#143-how-would-you-help-a-team-that-is-afraid-to-change-legacy-code)
- [144: What is the risk of a big rewrite done in secret by a small group?](#144-what-is-the-risk-of-a-big-rewrite-done-in-secret-by-a-small-group)
- [145: How do you handle debt in an API that external customers use?](#145-how-do-you-handle-debt-in-an-api-that-external-customers-use)
- [146: What metrics would you show a team to see if their debt reduction is working?](#146-what-metrics-would-you-show-a-team-to-see-if-their-debt-reduction-is-working)
- [147: How do you decide what debt to fix right before a major launch?](#147-how-do-you-decide-what-debt-to-fix-right-before-a-major-launch)
- [148: How would you respond to a production incident that was caused by known debt?](#148-how-would-you-respond-to-a-production-incident-that-was-caused-by-known-debt)
- [149: How do you handle a very large dependency upgrade that spans many repositories?](#149-how-do-you-handle-a-very-large-dependency-upgrade-that-spans-many-repositories)
- [150: What makes a technical debt management program successful over several years?](#150-what-makes-a-technical-debt-management-program-successful-over-several-years)

---

# Easy Questions (1-50)

## 1: What is technical debt?

Technical debt is the extra work a team creates for itself when it picks a quick solution now instead of a better one that takes longer. Like financial debt, it is not always bad. You pay interest in the form of slower development, more bugs and harder changes, and you pay the principal when you finally fix the code. The useful question is whether the team knows about the debt and has a plan for it.

## 2: Who first used the term technical debt?

Ward Cunningham coined the term in 1992 while explaining to a business audience that shipping code with known problems was like taking a loan. He said that if the team learned more and rewrote the code, the debt would shrink. The term later spread widely across the software industry.

## 3: Why is technical debt a useful metaphor?

The metaphor helps non-technical people understand trade-offs. A team can take on debt on purpose to hit a deadline, just as a company takes a loan to open a store. The "interest" is the ongoing cost of working around the problem. The metaphor also shows why debt should be paid down over time, not left to grow.

## 4: What is the difference between deliberate and accidental technical debt?

Deliberate debt is taken on knowingly, for example when a team skips tests to ship a launch on time and writes down that it must come back to it. Accidental debt happens because the team did not know better at the time, such as when a design that looked good turns out to be a poor fit after the requirements change. Both types need a plan, but deliberate debt is easier to track because the team already knows about it.

## 5: What are some common signs of technical debt?

Common signs include code that is hard to change without breaking something else, long build or test times, many bugs in the same area, features that take longer each time, and developers who avoid touching certain files. Another sign is a long list of TODO comments that nobody reads. Teams often notice debt first by how slow their work feels.

## 6: What is code smell?

A code smell is a sign in the code that something may be wrong, even if the code still works. Examples are very long functions, duplicated blocks, deeply nested if statements and classes that know too much about each other. A smell is not a bug. It is a hint that the code may be hard to maintain and should be looked at.

## 7: Can you give a simple example of code that adds technical debt?

A common example is copying a function and changing a few lines instead of making one shared function with a parameter. The copy works today, but now there are two places to fix every bug.

```javascript
// Debt: two almost identical functions
function formatUserPrice(price) {
  return "$" + price.toFixed(2);
}

function formatProductPrice(price) {
  return "$" + price.toFixed(2);
}

// Less debt: one shared function
function formatPrice(price) {
  return "$" + price.toFixed(2);
}
```

## 8: What is duplicated code and why is it a problem?

Duplicated code is the same logic written in more than one place. It is a problem because a fix or change in one copy often has to be repeated in the others, and someone usually forgets one. Over time the copies drift apart and start to behave in slightly different ways, which makes bugs hard to find.

## 9: What is dead code?

Dead code is code that never runs or that no longer affects the result of the program. It can be an old feature flag that is always on, a function that nothing calls or a branch that can never be reached. Dead code adds reading time and confuses developers. Removing it is one of the cheapest ways to reduce debt.

## 10: What is a TODO comment and does it count as debt?

A TODO comment marks work that should be done later. It is a small form of debt tracking, but it counts as debt only when nobody comes back to it. A TODO without an owner, a ticket number or a date is often just a hidden problem. Teams should link TODOs to tickets so they can be found and planned.

## 11: What is refactoring?

Refactoring is changing the internal structure of code without changing what it does for users. Examples include renaming a variable, splitting a long function or moving code into a module. Good refactoring is done in small steps, with tests that confirm the behavior stays the same.

## 12: How is refactoring different from rewriting code?

Refactoring changes code in small, safe steps and keeps the system working the whole time. A rewrite replaces a large part of the system at once, usually in a new design. Refactoring is lower risk and can be done in normal work. A rewrite can take months and may not deliver the value people expected.

## 13: What is legacy code?

Legacy code is old code that is still in use and is hard to change. The word does not always mean the code is bad. Often it is code that has no tests, uses old libraries or was written by people who have left the team. Michael Feathers described legacy code as code without tests, which is a useful working definition.

## 14: What is the boy scout rule?

The boy scout rule says that you should leave the code a little cleaner than you found it. When you touch a file for a bug fix or a feature, you fix a small thing nearby, such as a bad name or an unused import. The idea comes from Robert C. Martin's book Clean Code. Small changes done often add up and keep debt from growing.

## 15: What is the difference between a bug and technical debt?

A bug is a defect where the software does not behave as it should, and it usually has a clear symptom. Technical debt is a design or code choice that makes future work slower or riskier, even when the software works today. A bug is fixed once. Debt is paid down over time by changing how the code is built.

## 16: What is a quick win in debt cleanup?

A quick win is a small change that removes a lot of pain for little effort. Examples include removing unused packages, fixing a flaky test, adding a missing index on a slow query or updating a broken lint rule. Quick wins build trust with the team and show that paying down debt is worth the time.

## 17: Why do deadlines create technical debt?

When a deadline is close, teams often choose the fastest path, such as skipping tests, copying code or hard-coding values. This is a normal trade-off. The problem starts when the team does not come back to the shortcut after the deadline passes. A short ticket to clean up the work right after launch helps prevent that.

## 18: What is a hard-coded value and why can it be debt?

A hard-coded value is a number, URL or setting written directly into the code instead of being read from a config file or environment variable. It can be fine for a small project. It becomes debt when the value needs to change in many places, or when different environments need different values.

```javascript
// Hard-coded: changing the URL means editing code
const apiUrl = "https://api.example.com";

// Better: read it from the environment
const apiUrl = process.env.API_URL;
```

## 19: What is a magic number?

A magic number is a raw number in the code with no name that explains what it means, such as 86400 in a function. The reader has to guess its meaning. Giving it a name, such as a constant called SECONDS_PER_DAY, makes the code easier to read and change. This is a small type of debt that is cheap to fix.

## 20: What is a god class or god object?

A god class is a class that does too many things and knows too much about other parts of the system. It often grows over time because new features get added to the class that is already there. Such classes are hard to test and hard to change. Splitting them into smaller classes, each with one job, is a common fix.

## 21: What is coupling and why does high coupling create debt?

Coupling is how much one part of the code depends on another part. High coupling means a change in one module forces changes in many others. This makes each feature slower to build and increases the chance of breaking something unrelated. Lower coupling makes it easier to change one part without touching the rest.

## 22: What is cohesion?

Cohesion is how closely the parts of one module belong together. A module with high cohesion does one clear job, and all its functions work on the same kind of data. Low cohesion means a module mixes unrelated work, such as sending emails and calculating taxes in the same file. Low cohesion is a common source of debt.

## 23: What is a test suite and how does it reduce debt?

A test suite is a set of automated checks that confirm the code behaves as expected. Tests make it safer to change code, so teams can refactor without fear. Code with no tests is harder to clean up because nobody can be sure a change did not break something. Adding tests is often the first step in paying down debt in old code.

## 24: What is a feature flag and can it create debt?

A feature flag is a switch that turns a feature on or off without a new deploy. Flags are useful for releases and experiments. They become debt when old flags are never removed, because the code now has two paths to test and maintain. Each flag should have an owner and a planned removal date.

## 25: What is an outdated library and why is it a debt issue?

An outdated library is a dependency that is several versions behind the latest release. It can have known security problems, missing bug fixes and incompatibility with newer tools. When the gap grows large, upgrading becomes a big and risky job. Small, regular updates keep the gap small and the work easy.

## 26: What is a dependency upgrade?

A dependency upgrade means moving a library, framework or tool to a newer version. Some upgrades are patch releases with only bug fixes. Others are major releases that can break your code. Teams should read the changelog before upgrading and should check the release notes for any breaking changes.

## 27: What is semantic versioning?

Semantic versioning uses three numbers, such as 4.2.1. A major number change means breaking changes may happen. A minor number change adds features in a backward-compatible way. A patch number change fixes bugs. Knowing this helps teams decide how risky an upgrade is and how much testing it needs.

## 28: What is a lockfile and why does it matter for upgrades?

A lockfile, such as package-lock.json for npm, records the exact versions of every installed package. It makes builds repeatable. When you upgrade a package, the lockfile changes too, and the change should be reviewed and committed with the code. Never edit a lockfile by hand.

## 29: What is a risk register?

A risk register is a simple list of known risks, with a short description, how likely they are, the impact if they happen and an owner. Teams can use one for technical debt that might cause outages, security problems or delays. It turns vague worries into items that can be planned and tracked.

## 30: What is a backlog and how does debt fit into it?

A backlog is the ordered list of work the team plans to do. Technical debt items should sit in the same backlog as features and bugs. When debt has its own hidden list, it often gets ignored. Putting it in the same place lets the team compare it with other work and make a clear decision.

## 31: What is a ticket for debt and what should it include?

A debt ticket should describe the problem, explain why it matters, say what the fix looks like and estimate the effort. It should also say what risk or cost the debt causes, such as slow releases or a security issue. A clear ticket makes it easy for a manager to say yes or no to the work.

## 32: What is the difference between paying down debt and avoiding debt?

Paying down debt means fixing code that already has problems. Avoiding debt means making better choices while writing new code, such as adding tests, naming things clearly and keeping modules small. Both matter. Avoiding debt is cheaper, but teams still need time to pay down the debt they already have.

## 33: What is a code review and how does it help with debt?

A code review is when another developer reads a change before it is merged. Reviewers can catch duplicated code, unclear names, missing tests and design problems early. This stops many small debts from entering the code base. Good reviews are kind, specific and focused on the change in front of them.

## 34: What is a static analysis tool?

A static analysis tool reads code without running it and reports problems such as unused variables, possible bugs or high complexity. Examples include ESLint for JavaScript and SonarQube for many languages. These tools make debt visible, but the team still has to decide which findings matter and which to ignore.

## 35: What is cyclomatic complexity?

Cyclomatic complexity is a number that counts the number of independent paths through a function, based on its if statements, loops and other branches. Higher numbers mean more paths to test and more places for bugs. Many teams set a limit, such as 10, and flag functions above it for refactoring.

## 36: What is a code coverage report?

A code coverage report shows how much of the code is run by the tests. It is a useful signal for finding parts with no tests. However, high coverage does not prove the tests are good. A test can run a line of code without checking the result. Coverage is best used as a guide, not as the goal.

## 37: What is a rewrite?

A rewrite is building a new version of a system or module from scratch, instead of changing the old one. Rewrites are tempting because the old code looks messy, but they are often slow and risky. The new system has to match all the old behavior, including the edge cases nobody wrote down.

## 38: What is a big-bang release?

A big-bang release is when a team switches everything to a new system at one time. It is risky because if something goes wrong, the whole system fails at once. Teams usually prefer smaller changes that can be checked and rolled back one part at a time.

## 39: What is a proof of concept for debt work?

A proof of concept is a small, quick test that shows a proposed change is possible. For example, before migrating a module to a new library, a team might build one small feature with it. The proof of concept helps estimate effort and find surprises before the team commits to a big project.

## 40: What is a spike?

A spike is a time-boxed piece of research work, often one or two days long. The goal is to answer a question, such as how hard it would be to split a service. A spike produces knowledge, not production code. It helps the team plan debt work with better estimates.

## 41: How do you explain technical debt to a manager?

Describe the debt in business terms. Say what it slows down, such as release speed or how long it takes to fix a bug, and what risk it adds, such as downtime or security issues. Give a rough cost of doing nothing and a rough cost of the fix. Managers respond well to clear trade-offs with simple numbers.

## 42: What is a sprint or iteration and how do teams reserve time for debt?

A sprint is a fixed period of work, often two weeks. Many teams reserve a set share of each sprint for debt work, such as 10 to 20 percent. Others set aside one sprint every few months. The exact amount matters less than doing it on a regular schedule so the work does not get pushed aside.

## 43: What is an architecture decision record?

An architecture decision record, often called an ADR, is a short document that records an important technical choice, the options considered and the reason for the choice. ADRs help future developers understand why the code looks the way it does. They also make it easier to notice when a past decision is now causing debt.

## 44: What is a README file and how does it relate to debt?

A README is a document that explains what a project does, how to set it up and how to run it. A missing or outdated README is a kind of debt. New developers lose time figuring out things that should be written down. Keeping the README current is a cheap way to reduce the cost of working in the code.

## 45: What is a monolith?

A monolith is an application where all the features live in one deployable unit. Monoliths are simple to start with and are often the right choice for small teams. As they grow, they can become hard to change if the parts are tightly coupled. Many teams work on breaking them into smaller pieces over time.

## 46: What is a microservice?

A microservice is a small service that handles one part of a system and can be deployed on its own. Microservices can reduce coupling, but they also add operational work, such as network calls, monitoring and deployment. A team should not split a system into microservices just to follow a trend. The split has to solve a real problem.

## 47: What is a deprecated API?

A deprecated API is one that still works but is marked as old and may be removed later. Using deprecated APIs creates debt, because the team will have to change the code when the API is removed. Good teams check for deprecation warnings during builds and fix them while the old version still works.

## 48: What is a test flake and why is it a debt problem?

A flaky test is a test that sometimes passes and sometimes fails without any change in the code. Flaky tests waste time, because developers stop trusting the test suite and start ignoring failures. They should be fixed quickly or moved out of the main build until they are repaired.

## 49: What is a retrospective and how can it help with debt?

A retrospective is a regular meeting where the team looks back at the last period of work and talks about what went well and what did not. It is a good place to raise debt that slows the team down. The team can then agree on one or two debt items to put in the next sprint.

## 50: What is a simple way to start managing technical debt in a small team?

Start by writing down the debt you already know about in one shared list. Give each item a short description, an estimated cost and an owner. Pick one or two items each sprint to fix. Review the list every month to remove items that no longer matter and add new ones. A simple habit beats a big plan that nobody follows.

# Moderate Questions (51-100)

## 51: What is the technical debt quadrant?

Martin Fowler's debt quadrant sorts debt on two axes. The first axis is deliberate or inadvertent. The second is reckless or prudent. Deliberate and prudent debt is a choice the team makes with a plan, such as "we ship now and refactor next sprint." Deliberate and reckless debt is taking shortcuts with no plan. Inadvertent debt comes from not knowing better. The quadrant helps teams talk about which debts they can accept.

## 52: What is reckless deliberate debt?

Reckless deliberate debt is a shortcut taken on purpose, with no thought about the cost. An example is saying "we do not have time for design" and never coming back to it. This type of debt is the most dangerous, because the team knows the code is poor and chooses to ignore the problem.

## 53: What is prudent inadvertent debt?

Prudent inadvertent debt happens when a team builds the best design it can with what it knows, and later learns something new. A team might build a clean design for a reporting feature, then find that the business now needs real-time data. The debt was not a mistake. It came from learning, and the team should refactor when they understand the new needs.

## 54: How do you measure technical debt?

There is no single perfect number. Teams combine several signals, such as static analysis results, the time it takes to make a change, bug counts in each module, test coverage and how often a file changes. The best measure is often the time lost to debt, such as the hours spent working around a problem each sprint. Measurements should guide decisions, not replace judgment.

## 55: What is a debt ratio?

A debt ratio compares the cost to fix known debt with the cost to build the system from scratch. SonarQube uses a ratio like this, based on the estimated time to fix code issues compared with the estimated time to write the code. It is a rough number, but it helps show how much debt a code base carries compared with its size.

## 56: What is code churn and how is it used to find debt?

Code churn is how often a file changes over a period of time. Files that change often and also have many bugs are usually hotspots. Teams can find them with git history, for example by counting commits per file over the last three months. Hotspots are good places to start paying down debt, because the time spent there pays back quickly.

```javascript
// Count how many times each file changed in the last 90 days
// Run from the root of a git repo
const { execSync } = require("node:child_process");

const output = execSync(
  'git log --since="90 days ago" --name-only --pretty=format:',
  {
    encoding: "utf8",
  },
);

const counts = {};
for (const file of output.split("\n").filter(Boolean)) {
  counts[file] = (counts[file] || 0) + 1;
}

const top = Object.entries(counts)
  .sort((a, b) => b[1] - a[1])
  .slice(0, 10);

console.log(top);
```

## 57: What is a hotspot?

A hotspot is a part of the code that is both complex and changed often. Hotspots matter most because each change there costs more and carries more risk. Fixing a hotspot usually gives a bigger return than fixing a quiet file that nobody touches.

## 58: How do you track technical debt over time?

Keep the debt list in the same tool as the rest of the work, such as Jira or GitHub Issues, and use labels such as tech-debt. Record the estimated cost and the date each item was added. Review the list each month and watch whether it grows or shrinks. A chart of open debt items over time shows whether the team is keeping up.

## 59: What are some useful labels for debt tickets?

Labels can describe the type of debt, such as testing, security, dependencies, performance or design. Another label can show the area of the system, such as billing or search. Labels make it easy to filter tickets and to show how debt is spread across the code base. Keep the label list short so people actually use it.

## 60: How do you prioritize technical debt?

Score each debt item by the cost of leaving it alone and the effort to fix it. Items that slow many developers, touch many users or cause outages come first. Items that are rarely touched can wait. Many teams use a simple table with impact on one axis and effort on the other, and start with high-impact, low-effort items.

## 61: What is cost of delay?

Cost of delay is the amount of value the team loses for each week or month a piece of work is not done. For debt, it can be the extra hours each sprint spent on a slow build or a risky module. Comparing cost of delay with the effort to fix helps teams pick the items that give the most value soonest.

## 62: What is WSJF?

WSJF stands for Weighted Shortest Job First. It is a prioritization method from the Scaled Agile Framework. You divide cost of delay by job size, and work with the highest score goes first. It is useful for debt work because it puts small, high-value fixes ahead of large, low-value ones.

## 63: How do you make a business case for paying down debt?

Write down the problem in plain terms, the cost of leaving it alone and the cost of fixing it. Use real numbers from the team, such as the hours lost per sprint or the number of incidents last quarter. Show the expected result, such as faster releases or fewer outages. End with a clear ask, such as two sprints of work or one developer for a month.

## 64: What numbers help make a debt business case convincing?

Good numbers include developer hours lost to slow builds, the time to ship a simple change, the number of bugs or incidents in a module and the cost of downtime. Compare these with the one-time cost of the fix. Even rough estimates are useful if they come from real data and the assumptions are stated clearly.

## 65: What are strangler fig migrations?

A strangler fig migration replaces an old system slowly, one piece at a time. A façade or router sends requests to the new code for the pieces that are ready and to the old code for everything else. Over time the new code takes over, and the old system is switched off. The name comes from a type of fig tree that grows around a host tree until the host is gone.

## 66: How does a strangler fig migration work in practice?

The team first puts a proxy or routing layer in front of the old system. Then it picks one feature, builds it in the new system and routes only that feature's traffic to the new code. The team repeats this for each feature. The old code is removed once no traffic reaches it. The system keeps working during the whole process.

```javascript
// A simple router that sends some paths to the new service
const express = require("express");
const { createProxyMiddleware } = require("http-proxy-middleware");

const app = express();

// Create each proxy once, not on every request
const newService = createProxyMiddleware({
  target: "http://new-service:3000",
  changeOrigin: true,
});
const legacyApp = createProxyMiddleware({
  target: "http://legacy-app:8080",
  changeOrigin: true,
});

// Paths already moved to the new service
const migratedPrefixes = ["/api/invoices", "/api/reports"];

app.use((req, res, next) => {
  const isMigrated = migratedPrefixes.some((prefix) =>
    req.path.startsWith(prefix),
  );
  return (isMigrated ? newService : legacyApp)(req, res, next);
});

app.listen(8000);
```

## 67: What are the risks of a strangler fig migration?

The main risks are that the migration takes years, that both systems must be kept in sync and that the team gets tired and stops halfway. Data is often the hardest part, because two systems may need the same records. Teams reduce these risks by keeping each step small, setting clear end dates and retiring old code as soon as possible.

## 68: What is the branch by abstraction pattern?

Branch by abstraction is a way to change code in place without a long-running branch. You add an interface in front of the old code, move callers to use the interface, build the new implementation behind it and then switch over. Each step can be merged to the main branch, so the team avoids painful merges later.

## 69: What is parallel change or expand and contract?

Parallel change, also called expand and contract, changes an interface in three steps. First you add the new version alongside the old one. Then you move all callers to the new version. Last, you remove the old version. This lets callers change at their own pace, and nothing breaks in the middle.

## 70: What is a feature toggle used for in refactoring?

A feature toggle lets a team turn new code on or off without a deploy. During a refactor, the team can ship the new path behind a toggle, test it in production for a small group and switch back quickly if there is a problem. Once the new path is stable, the toggle and the old code should both be removed.

## 71: What is a characterization test?

A characterization test records how existing code behaves right now, even if that behavior looks wrong. You run the code with sample inputs and write tests that check the current outputs. These tests protect you while you refactor legacy code. You should not assume the current behavior is correct, but you need it captured before you change anything.

```javascript
// Characterization test: lock in the current output
const { test } = require("node:test");
const assert = require("node:assert");
const { calculateDiscount } = require("./legacy-pricing");

test("current discount output for a large order", () => {
  // This value came from running the old code, not from a spec
  assert.strictEqual(calculateDiscount(1200, "GOLD"), 143.5);
});
```

## 72: What is a seam in legacy code?

A seam is a place where you can change the behavior of code without editing the code at that spot. A common seam is a function parameter or a dependency that you can replace in a test. Michael Feathers used the term in his book on legacy code. Finding seams lets you add tests to old code that was hard to test.

## 73: How do you refactor a large function safely?

First, add tests that cover the current behavior. Then, pull out small pieces of the function one at a time, such as a block that calculates a total. Run the tests after each step. Commit each small change so you can roll back easily. Avoid changing the logic and the structure in the same step.

## 74: What is a dependency injection and how does it help refactoring?

Dependency injection means passing in the things a function or class needs, such as a database client or an email sender, instead of creating them inside. This makes the code easier to test, because you can pass in fakes. It also makes it easier to swap one implementation for another during a refactor.

## 75: What is a codemod?

A codemod is a script that changes many files in a code base in the same way. It reads the code as a syntax tree and makes a set of rewrites. Codemods are useful for large renames or API upgrades. jscodeshift is a common tool for writing codemods in JavaScript.

## 76: How do you upgrade a major version of a framework safely?

Read the migration guide first and list the breaking changes. Upgrade in a separate branch and fix the build errors. Run the full test suite, then test the main user paths by hand. Some teams upgrade one major version at a time instead of jumping several versions. Deploy behind a canary or a staged rollout if the system is large.

## 77: What tools help keep dependencies up to date?

Tools such as Dependabot and Renovate open pull requests when a new version of a dependency is available. They can group updates, run tests and auto-merge patch releases if the checks pass. npm outdated and npm audit show which packages are old or have known security issues. Small automatic updates are much easier to manage than one big upgrade every two years.

## 78: How do you handle a dependency that is no longer maintained?

First check whether the project has a clear successor or a community fork. Then estimate how much of your code depends on it. If the usage is small, you may be able to replace it with a few lines of your own code. If it is large, plan a gradual switch, using a wrapper around the library so that the rest of the code does not need to change at once.

## 79: What is a wrapper or adapter around a third-party library?

A wrapper is a small module that your code uses instead of calling the library directly. The rest of the code talks to the wrapper, and only the wrapper knows about the library. If you need to swap the library later, you change one module instead of many files. This is a common way to limit the spread of debt caused by a dependency.

```javascript
// src/services/email.js
// The rest of the app calls sendEmail, not the vendor SDK directly
const vendor = require("some-email-vendor");

const client = new vendor.Client(process.env.EMAIL_API_KEY);

async function sendEmail({ to, subject, html }) {
  return client.send({ to, subject, body: html });
}

module.exports = { sendEmail };
```

## 80: How do you decide between rewrite and refactor?

Refactor when the core design is sound and the problems are in the details, such as naming, duplication or missing tests. Consider a rewrite only when the design itself cannot support what the business needs, the technology is no longer supported and the team can keep the old system running during the project. Most cases are refactors, even when people want a rewrite.

## 81: What is the second-system effect?

The second-system effect is a term from Fred Brooks. It describes how a team that builds a replacement tends to add too many features and fancy designs because it wants to fix all the old problems at once. The result is often bloated and late. Teams avoid it by keeping scope small and shipping the same features first.

## 82: Why do rewrites often fail?

Rewrites often fail because the old system has many hidden rules that nobody wrote down. The new team only finds them after launch, through bugs and angry users. Rewrites also take longer than planned, and the old system keeps changing while the new one is built. The business may lose patience and stop the project halfway.

## 83: What is Joel Spolsky's advice about rewrites?

Joel Spolsky wrote in 2000 that rewriting a large working product from scratch is usually a mistake. He argued that old code contains years of bug fixes that the team will have to relearn. His advice was to fix the code in place and change it step by step. Many engineers still cite this essay when discussing rewrites.

## 84: How do you measure whether a refactor worked?

Look at the metrics that matter for the problem. For a slow module, check how long a typical change takes before and after. For a bug-prone module, count bugs per release. Check the test coverage and the number of code smells. Also ask developers if the code is easier to change. A refactor that does not show a clear improvement should be questioned.

## 85: What are DORA metrics and how do they relate to debt?

DORA metrics come from the DevOps Research and Assessment team. They are deployment frequency, lead time for changes, change failure rate and time to restore service. Heavy technical debt usually shows up as long lead times, high change failure rates and slow recovery. Tracking these numbers helps show the effect of debt work on delivery.

## 86: What is change failure rate?

Change failure rate is the share of deployments that cause a failure in production, such as a rollback, a hotfix or an outage. It is measured as a percent of all deployments in a time period. A high rate can point to debt in testing, deployment or the code itself, and a falling rate shows that the debt work is paying off.

## 87: What is lead time for changes?

Lead time for changes is the time from when a developer commits code to when it runs in production. Long lead times often come from slow tests, manual release steps or code that needs many approvals. Reducing lead time is one of the clearest ways to show that debt cleanup helps the whole team.

## 88: What is cycle time and how do you use it?

Cycle time is the time a piece of work takes from start to finish in the team's process. Teams can track cycle time for feature work and for bug fixes. If cycle time keeps growing for the same kind of work, that may point to debt in that area. It is a useful signal in sprint reviews.

## 89: What is a good way to show debt progress to stakeholders?

Use a simple dashboard or chart with a few numbers. Show the count of open debt items, the time spent on debt each sprint and one or two outcome metrics, such as lead time or incidents. Update it every month and tie it to the goals the business cares about. Short and regular updates keep trust higher than long reports.

## 90: How do you handle a team that keeps adding new debt?

Look for the cause before you blame people. Often the team is under pressure, the review process does not catch problems or the tools do not help. Add checks such as linting and tests in the build, make the standards clear and agree on how much debt is acceptable. Make the cost of debt visible so the team can make better trade-offs together.

## 91: How do you deal with a manager who says there is no time for debt?

Show the cost of the debt in hours or incidents, and ask for a small, fixed share of time, such as one day each sprint. Pick a debt item that has a clear benefit, like a flaky test that blocks releases, and show the result. Small wins build trust and make it easier to ask for more time later.

## 92: What is a legacy modernization roadmap?

A modernization roadmap is a plan that lists the steps to move old systems to a newer design over time. It sets the order of the work, the goals for each phase and the expected dates. The roadmap should leave room for business features, so the team does not stop shipping while it modernizes.

## 93: How do you find the highest risk parts of legacy code?

Combine several signals. Look at the code churn, the number of bugs, the number of production incidents and the parts of the code that few people understand. Ask the team which areas they avoid. The parts that score high on many signals are usually the ones that cause the most pain and should be handled first.

## 94: What is bus factor and why does it matter for debt?

The bus factor is the number of people who would need to leave before a project is in serious trouble. A low bus factor often comes from legacy code that only one person understands. Spreading knowledge through pairing, code reviews and written docs lowers the risk and reduces the debt of knowing too little about a system.

## 95: How do you clean up dead feature flags?

List all flags in the code and in the flag service. Check which ones are fully rolled out and which ones are no longer used. Remove the flag checks and the old code path in a separate pull request. Give each new flag a planned removal date when it is created, and put a reminder in the backlog to remove it.

## 96: What should you do when a debt fix changes how the system behaves?

First decide if the new behavior is correct. If customers depend on the old behavior, keep it until you have agreed on a change with the product owner. Add tests that show the old and new results side by side. Release the change with a note in the release log so support teams know what changed.

## 97: How do you handle debt in a shared library used by many teams?

Coordinate with the owners of the library and the teams that use it. Make changes backward compatible when you can, and deprecate old functions with a warning before you remove them. Publish a migration guide and give teams a clear date for the cutover. Avoid breaking changes that force every team to upgrade on the same day.

## 98: What is an error budget and how does it relate to debt?

An error budget comes from the Google SRE book. It is the amount of unreliability a service can have while still meeting its target, such as 99.9 percent uptime. If a team uses up its error budget, it can pause new features and spend time on reliability work. This gives a clear, shared reason to pay down debt that affects uptime.

## 99: How do you keep debt work from blocking feature work?

Break debt work into small pieces that fit between features. Pair debt tasks with feature work in the same area, so the cleanup happens as part of the change. Keep a fixed share of each sprint for debt. Avoid large cleanup branches that stay open for weeks, because they cause painful merges.

## 100: What are common mistakes teams make with technical debt?

Common mistakes include never writing debt down, treating all debt as equal, starting a big rewrite with no end date, cleaning up without tests and ignoring the business case. Another mistake is calling every complaint about the code "debt," which hides the real problems. Teams do better when they track the debt that costs money and fix that first.

# Advanced Questions (101-150)

## 101: How would you explain the cost of technical debt to a board that only reads revenue numbers?

Connect the debt to a number the board already tracks. For example, say that the checkout code is so tangled that each payment change takes six weeks, and that this delays two product launches a year. Estimate the revenue those launches would bring and the cost of the team's time. Keep the story short, state the assumptions and say what the fix costs. The board needs a trade-off, not a list of code problems.

## 102: How do you decide when a monolith should be split into services?

Split only when a clear problem needs it, such as two teams blocking each other on releases, parts of the system that need very different scaling or a security boundary that must be enforced. Before splitting, make the modules inside the monolith clean, with explicit interfaces and no shared database tables. Many splits fail because the team splits the deployment before it splits the code.

## 103: How do you handle a shared database that many services write to?

This is one of the hardest types of debt. Start by listing every writer and reader of each table. Pick one service as the owner of each table, and make the others call its API. Put a view or a read copy in place while the other services move over. Use the strangler fig pattern for data, and check the numbers at each step to make sure no records are lost.

## 104: What is the expand and contract pattern for database schema changes?

It is a way to change a database schema with no downtime. In the expand step, you add the new column or table and write to both the old and new places. Then you backfill old rows, switch reads to the new place and finally stop writing to the old place and drop it. Each step is deployed on its own, so the running code always works with the schema.

```javascript
// Expand phase: write both the old and new column
async function saveUser(db, userId, fullName) {
  const [firstName, ...rest] = fullName.split(" ");
  await db.query(
    "UPDATE users SET name = $1, first_name = $2, last_name = $3 WHERE id = $4",
    [fullName, firstName, rest.join(" "), userId],
  );
}
```

## 105: How do you approach security debt differently from other debt?

Security debt carries a higher and less predictable cost, because one unpatched flaw can lead to a breach, legal costs and loss of trust. Track known vulnerabilities by severity, and set time limits for fixing each level, such as a few days for critical issues. Use dependency scanning in the build and make an owner responsible for each finding. Security debt should usually jump the queue over feature work.

## 106: How do you handle an old authentication system with weak password hashing?

Plan a staged migration. Use a modern algorithm such as bcrypt or argon2 for new passwords and keep the old hash alongside it. When a user logs in with the old hash, check the password, then store a new hash and mark the account as migrated. Set a deadline for forcing a reset for accounts that never log in. Keep the migration logged so you can see progress.

```javascript
// On login, upgrade old hashes to a stronger one
const bcrypt = require("bcrypt");

async function verifyAndUpgrade(user, password) {
  if (user.hashVersion === 2) {
    return bcrypt.compare(password, user.hash);
  }

  const ok = legacyMd5Check(password, user.hash);
  if (ok) {
    user.hash = await bcrypt.hash(password, 12);
    user.hashVersion = 2;
    await user.save();
  }
  return ok;
}
```

## 107: How do you measure the return on a debt investment?

Estimate the time the debt costs each month, such as slow builds or bug fixes in a module. Estimate the time the fix takes. Divide the fix cost by the monthly saving to get a payback period. Then look at the actual numbers six months later. The model is rough, but it gives leaders a number to compare with other investments.

## 108: What is an architecture fitness function?

An architecture fitness function is an automated check that tests a property of the architecture over time. An example is a test that fails if the UI layer imports code from the database layer. Fitness functions stop debt from slipping back in after a cleanup. The term comes from Neal Ford and his co-authors in the book Building Evolutionary Architectures.

```javascript
// A simple architecture check: UI code must not import the database layer
const { execSync } = require("node:child_process");
const { test } = require("node:test");
const assert = require("node:assert");

test("ui code does not import the db layer", () => {
  const result = execSync('grep -rl "from .*db/" src/ui || true', {
    encoding: "utf8",
  });
  assert.strictEqual(result.trim(), "");
});
```

## 109: How do you handle debt in a system with no tests and no documentation?

Start with the parts that change most often, since they cost the most. Write characterization tests around the current behavior, using recorded inputs and outputs where possible. Add logging or monitoring to learn how the code is used in production. Write short notes as you learn things, and keep them next to the code. Avoid large refactors until there are tests to catch regressions.

## 110: What is the right order to pay down debt in a large system?

Fix the debt that blocks other work first, such as a missing test harness or a shared module that every team touches. Then fix hotspots that change often and cause bugs. Leave stable code that works and rarely changes until it is needed. This order gives the fastest gains and keeps later work easier.

## 111: How do you measure the impact of debt on developer productivity?

Use a mix of data and survey questions. Track cycle time and the number of pull requests waiting for review. Survey developers about how often they hit slow builds, flaky tests or confusing code. Compare the answers across teams and over time. Be careful with individual metrics, because they can be misused to judge people instead of systems.

## 112: What is the risk of a long-lived feature branch?

A long-lived branch drifts away from the main code, so merging it becomes slow and error-prone. Other developers may change the same files, and bugs can hide in the merge. Long branches also delay feedback and often turn into a rewrite. Teams avoid this by merging small changes often, using feature toggles and branch by abstraction.

## 113: How do you handle a debt item that the original author will not explain?

Start by reading the code and the commit history, including the pull request where it was added. Check whether tests exist that show the intent. Ask other team members who may know the history. If you still do not know why it exists, write a characterization test and make a small change behind a toggle. Document what you learn so the next person does not face the same problem.

## 114: What are the signs that a refactor has gone too far?

Signs include a long list of abstract classes that nobody needs, a design that is harder to follow than the old code, many layers for a simple task and developers who work around the new structure. A refactor should make the code easier to change for the problems the team has now. Stop when the code is clear enough for the next change, not when it is perfect.

## 115: How do you handle debt during an acquisition or merger?

Start with a fast audit of the systems, looking at security, licenses, key people, the build pipeline and the top risks. Avoid rewriting everything. Focus on the integration points and the areas where the two companies will need to share data. Make a list of debt that must be fixed before launch and debt that can wait, and agree on the owners and dates.

## 116: How do you deal with generated code that creates debt?

Treat generated code as a tool output, not as code you edit by hand. Keep the generator and its input files in version control, and regenerate the output in the build. If the generator is out of date or hard to run, the debt is in the generator. Avoid hand edits in generated files, because they will be lost the next time the code is produced.

## 117: What is a sunset policy for internal tools?

A sunset policy sets a clear end date for tools or services that are no longer needed or are being replaced. It names the owner, the replacement and the steps for moving users. It keeps old tools from living on forever and creating debt. Teams should review the list of internal tools each year and remove the ones with no active users.

## 118: How do you manage debt in infrastructure as code?

Keep infrastructure definitions in version control, review changes like application code and avoid manual changes in the cloud console. Remove unused resources, pin provider versions and run a plan step before every apply. Drift between the code and the real cloud resources is a common type of debt, so check for it on a schedule.

## 119: How do you decide whether to upgrade or stay on an old version of a runtime?

Look at the security support dates, the features you need and the libraries you depend on. Staying on an old runtime is fine while it still gets security patches and your key dependencies still work. Plan the upgrade before support ends, and test the new runtime in staging with real traffic. Waiting too long turns a routine upgrade into a crisis.

## 120: How would you handle a team that wants to rewrite a service from scratch?

Ask what problem the rewrite solves and whether the same result is possible with a refactor or a strangler fig migration. Look at the size of the existing features and the number of hidden rules. If the rewrite still seems right, set a clear scope, a deadline, an owner and a plan to run both systems in parallel. Start with the lowest-risk part of the service and measure progress against the old one.

## 121: What is the role of a platform team in managing debt?

A platform team builds shared tools, such as templates, pipelines, libraries and monitoring, that make good practices the easy choice. It can own upgrades for common tools and provide codemods or guides for other teams. It reduces debt across many teams, but it also needs its own backlog and must avoid becoming a bottleneck.

## 122: How do you handle debt that exists in a vendor product you cannot change?

Work around it with a wrapper or an adapter, so your code depends on a small interface you control. Keep a list of the vendor's known problems and bring them up in renewal talks. Track the cost of the workarounds, since they are debt too. If the cost grows, add the replacement to the roadmap and compare options before the contract renews.

## 123: What is a debt budget?

A debt budget sets a fixed share of team capacity for debt work, such as 20 percent of each sprint. It makes the trade-off visible and stops debt from being cut every time a deadline gets close. Some teams also set limits on the number of open debt items or the age of the oldest item, and review the budget with product leaders every quarter.

## 124: How do you prevent debt from growing during a fast-moving startup phase?

Keep a short list of rules that matter most, such as no code without tests in the main paths, one owner per module and a review for every change. Clean up code when you touch it, and schedule a regular review of the debt list. Accept that some shortcuts are needed to find product-market fit, but write them down and plan to remove them once the product is stable.

## 125: What is the difference between a code smell and an architecture smell?

A code smell is a local problem, such as a long function or a repeated block. An architecture smell affects the whole system, such as a cycle between modules, a shared database used by unrelated services or a single class that every feature touches. Architecture smells cost more to fix, but they also cause more harm, so they should be on the main roadmap.

## 126: How would you handle a scenario where a critical service depends on a library with a serious security bug, and the fix is a major version upgrade?

First confirm the bug affects your use. If it does, look for a patch on the older major version or a workaround, such as a config change or a wrapper that blocks the risky input. Run the upgrade in a branch, use codemods where you can and test the main paths. If the upgrade cannot be done in time, add temporary protection at the edge, such as a web application firewall rule, and set a firm date for the full fix.

## 127: A team says its build takes 45 minutes and developers have stopped running tests locally. What do you do?

Measure where the time goes first, using timing logs for each stage. Common causes are slow tests, missing caches, large images and sequential jobs that could run in parallel. Split the test suite so unit tests run first, cache dependencies between runs and run independent jobs in parallel. Set a target, such as under 10 minutes, and track it each week.

## 128: Your team wants to move from JavaScript to TypeScript across a large code base. How do you plan it?

Start by adding TypeScript to the build with a loose setting that allows JavaScript files. Convert the most-changed or most-shared modules first, and add types to the public interfaces. Turn on stricter checks gradually, file by file or folder by folder. Keep the conversion in small pull requests, and do not block feature work on the full migration.

## 129: A product manager wants a new feature in a module that has a lot of debt. What is your advice?

Estimate the feature with the debt in mind, and show the risk clearly. Offer two options: build the feature in the current code with a small, targeted cleanup first, or do a larger cleanup that makes the feature and future work easier. Pick the option that the team can finish, and add the cleanup to the sprint so it is not lost. Make sure the product manager understands the trade-off.

## 130: How do you handle a legacy system where the only expert has left the company?

Start with documentation from the code itself: read the code paths for the main features and trace them with logs or a debugger. Look at tickets, old pull requests and emails for clues. Run the system in a safe test environment and record its behavior. Pair the remaining team members with the code and write notes as you learn. Plan the knowledge transfer as a project with a deadline, not something that happens by accident.

## 131: What is the cost of a feature flag that is never removed, and how would you audit it?

Each unremoved flag adds a branch to test, a path to reason about and a chance for the two paths to drift apart. To audit flags, list them from the flag service and search the code for each name. Flags that are always on or always off for a long time are candidates for removal. Check the owner of each flag and send a removal ticket. Make a rule that flags must be removed within a set number of weeks after full rollout.

## 132: How would you approach a monolithic front end that is slow and hard to change?

Measure the page load first with real user data, such as Core Web Vitals, so you know what users feel. Split the bundles by route, remove unused code, and move slow parts to lazy loading. If the team needs independent release cycles, consider splitting the UI into parts that can be built and deployed on their own. Keep the work in small steps that each improve a measured number.

## 133: How do you handle inconsistent code style across a large team?

Agree on a standard and automate it with a formatter and a linter, such as Prettier and ESLint. Run the formatter once across the whole code base in its own pull request, and keep that change separate from logic changes so reviews are easy. Add the check to the build so new code follows the standard. Avoid long debates about style by letting the tool decide.

## 134: Describe a time you would choose not to pay down a piece of debt.

Some debt is not worth fixing. A module that is rarely touched, works well and will be removed next year is a good example. Spending time on it would take away from work that matters more. The decision should be written down with the reason, and the team should review it again if the module starts to change more often. Not every debt needs a fix.

## 135: How do you prevent a debt cleanup from breaking production?

Make small changes and test each one. Use feature toggles to switch to the new path for a small group of users first. Watch error rates, latency and business metrics during the rollout. Keep a fast rollback plan, and test it. Compare the output of the old and new code on real traffic in a shadow mode when that is possible.

## 136: What is shadow traffic and how does it help with refactoring?

Shadow traffic means sending a copy of real requests to the new code while the old code still serves the user. The new results are logged and compared with the old ones, but users only see the old answer. This lets the team check the new code against real inputs before it takes over. It works well for read-only paths but needs care for writes, which must not be repeated.

## 137: How do you clean up a large set of old tests that are slow and flaky?

Group the tests by how often they fail and how long they take. Move flaky tests out of the main build into a quarantine job while you fix them. Replace slow end-to-end tests with faster unit or integration tests where the test adds no value. Track the count of flaky tests each week, and do not let the quarantine grow forever.

## 138: How would you handle a situation where two teams both want to change the same shared module?

Set up a clear owner for the module who reviews all changes. Give each team a way to request changes through a short design note. If the two needs conflict, look for a way to split the module so each team gets a part it owns. Use versioned releases or a plugin model if the teams need to move at different speeds.

## 139: How do you approach debt in a system with heavy use of global state?

Global state makes code hard to test and hard to reason about, because any part of the code can change it. Start by finding all reads and writes to the global state. Pass the values in as parameters or inject them as dependencies, one module at a time. Add tests for each change. Make the new code explicit about what it needs, and remove the global once no code uses it.

## 140: How do you know when a legacy system should be retired instead of improved?

Retire it when the cost of keeping it running is higher than the value it brings, when the vendor or the platform will no longer be supported, or when the business process it serves no longer exists. Check the number of active users and the number of open incidents. A retirement plan needs a data migration, a support plan for the last users and a date when the system is turned off.

## 141: How do you handle performance debt that was hidden by a caching layer?

A cache can hide a slow query or a heavy computation until the cache misses or is cleared. When this happens, the system may suddenly slow down. Find the hidden cost by measuring cache hit rates and the time of each miss. Fix the query or the computation first, then keep the cache for the cases where it still helps. Add a load test so the problem shows up before production.

## 142: How do you manage debt when the team uses a monorepo with many packages?

Set clear package boundaries and owners, and use tools that show which packages depend on each other. Add checks that stop new imports across boundaries you do not want. Run only the tests for packages that changed, using a build graph tool such as Nx or Turborepo, so the build stays fast. Remove unused packages on a schedule.

## 143: How would you help a team that is afraid to change legacy code?

Build confidence with small steps. Start with a few characterization tests and a safe change that the team can review. Show that the tests catch real problems. Pair developers on the first few changes, and celebrate the wins. Make it clear that breaking things during a cleanup is a process problem, not a personal failure, and give the team time to learn.

## 144: What is the risk of a big rewrite done in secret by a small group?

The rest of the company does not know what is happening, so the new system may not match the business needs. The rewrite group may drift from the real users and build features nobody asked for. When it is ready, the switch is risky because no one else knows the design. Share progress, invite other teams to review the design and plan the switch in phases.

## 145: How do you handle debt in an API that external customers use?

Treat the public API as a contract. Add versions, keep old versions running for an announced period, and send deprecation notices with headers or docs. Offer a migration guide and tools that help customers move. Track which customers still use old endpoints. Only remove an endpoint after the usage is near zero or the agreed date has passed.

## 146: What metrics would you show a team to see if their debt reduction is working?

Show a few trends over time. Include the count of open debt items and the age of the oldest one, the share of sprint time spent on debt, the lead time for changes, the change failure rate and the number of incidents tied to known debt. Look for the trend, not one number. If the numbers do not move after a few months, the team should check whether it is fixing the right debt.

## 147: How do you decide what debt to fix right before a major launch?

Only fix debt that could block the launch, put users at risk or slow the team in the next few weeks. Leave other debt alone, since changes right before a launch add risk. Write down the debt you chose not to fix, with a date to review it after the launch. Keep the freeze strict so the team does not add last-minute changes.

## 148: How would you respond to a production incident that was caused by known debt?

Fix the incident first, with a rollback or a hotfix if needed. Then run a short blameless review to find the chain of events. Add the incident to the debt list with the real cost, such as the hours of downtime and the customer impact. Use it as evidence in the next planning meeting. Make sure the fix to the root cause is planned and tracked, not only the patch.

## 149: How do you handle a very large dependency upgrade that spans many repositories?

Use a list of all repositories and their current versions, and an automated tool to open the upgrade pull requests where possible. Use codemods for the mechanical changes. Start with a pilot repository, record the problems and update the guide. Assign owners for each group of repositories, and track the progress on a shared dashboard. Set a deadline for the old version to be removed from the platform.

## 150: What makes a technical debt management program successful over several years?

A successful program keeps debt visible, makes the cost clear to business leaders, and gives the team a steady share of time to fix it. It uses metrics that show real outcomes, such as faster delivery and fewer incidents, and it adjusts its priorities as the product changes. It also builds habits, such as small changes, good reviews and automated checks, so new debt is less likely to grow. The program should be a normal part of how the team works, not a separate project.
