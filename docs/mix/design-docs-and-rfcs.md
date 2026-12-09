# Design Docs and RFCs Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about design docs and RFCs in software teams: 50 easy, 50 moderate and 50 advanced. It covers why teams write these documents, how to structure them, how to review and decide, how to get buy-in, and how to keep them useful after the work ships. The answers describe common practice and point to a few public examples (Architecture Decision Records, the Rust RFC process, Python PEPs), since every team tunes the format to its own needs.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a design doc?](#1-what-is-a-design-doc)
- [2: What is an RFC in software teams?](#2-what-is-an-rfc-in-software-teams)
- [3: Is a design doc the same as an RFC?](#3-is-a-design-doc-the-same-as-an-rfc)
- [4: What is an ADR?](#4-what-is-an-adr)
- [5: Why do teams write design docs at all?](#5-why-do-teams-write-design-docs-at-all)
- [6: When should you write a design doc?](#6-when-should-you-write-a-design-doc)
- [7: What are the main sections of a typical design doc?](#7-what-are-the-main-sections-of-a-typical-design-doc)
- [8: What goes in the context section?](#8-what-goes-in-the-context-section)
- [9: What is the difference between goals and non-goals?](#9-what-is-the-difference-between-goals-and-non-goals)
- [10: Why are non-goals useful?](#10-why-are-non-goals-useful)
- [11: What should an alternatives section contain?](#11-what-should-an-alternatives-section-contain)
- [12: What is a trade-off in a design doc?](#12-what-is-a-trade-off-in-a-design-doc)
- [13: What are open questions in a design doc?](#13-what-are-open-questions-in-a-design-doc)
- [14: What is a rollout or migration plan?](#14-what-is-a-rollout-or-migration-plan)
- [15: What does the status field of a doc mean?](#15-what-does-the-status-field-of-a-doc-mean)
- [16: What does it mean when a doc is superseded?](#16-what-does-it-mean-when-a-doc-is-superseded)
- [17: What is a one-way door decision?](#17-what-is-a-one-way-door-decision)
- [18: What is a two-way door decision?](#18-what-is-a-two-way-door-decision)
- [19: How long should a design doc be?](#19-how-long-should-a-design-doc-be)
- [20: Where should design docs live?](#20-where-should-design-docs-live)
- [21: What is a design review?](#21-what-is-a-design-review)
- [22: Who should review a design doc?](#22-who-should-review-a-design-doc)
- [23: What is a spike, and how does it relate to a design doc?](#23-what-is-a-spike-and-how-does-it-relate-to-a-design-doc)
- [24: What is a risk section?](#24-what-is-a-risk-section)
- [25: What is a glossary section and when do you need it?](#25-what-is-a-glossary-section-and-when-do-you-need-it)
- [26: What is a success metric in a design doc?](#26-what-is-a-success-metric-in-a-design-doc)
- [27: What is a security section and what goes in it?](#27-what-is-a-security-section-and-what-goes-in-it)
- [28: What is an observability section?](#28-what-is-an-observability-section)
- [29: What is a testing plan in a design doc?](#29-what-is-a-testing-plan-in-a-design-doc)
- [30: What is a rollback plan?](#30-what-is-a-rollback-plan)
- [31: Why should the doc have an owner?](#31-why-should-the-doc-have-an-owner)
- [32: What is a pre-read?](#32-what-is-a-pre-read)
- [33: What is a TL;DR or summary at the top of a doc?](#33-what-is-a-tldr-or-summary-at-the-top-of-a-doc)
- [34: What is a decision log?](#34-what-is-a-decision-log)
- [35: What is the "why now" question?](#35-what-is-the-why-now-question)
- [36: What is prior art?](#36-what-is-prior-art)
- [37: What is a data model section?](#37-what-is-a-data-model-section)
- [38: What is an API sketch?](#38-what-is-an-api-sketch)
- [39: What are diagrams for in a design doc, and which kinds are common?](#39-what-are-diagrams-for-in-a-design-doc-and-which-kinds-are-common)
- [40: What does "bikeshedding" mean in a review?](#40-what-does-bikeshedding-mean-in-a-review)
- [41: What is lazy consensus?](#41-what-is-lazy-consensus)
- [42: What is a design doc template?](#42-what-is-a-design-doc-template)
- [43: What is the difference between a design doc and a product spec or PRD?](#43-what-is-the-difference-between-a-design-doc-and-a-product-spec-or-prd)
- [44: What is a comment thread on a doc, and why does it matter?](#44-what-is-a-comment-thread-on-a-doc-and-why-does-it-matter)
- [45: What is an estimate in a design doc, and how exact should it be?](#45-what-is-an-estimate-in-a-design-doc-and-how-exact-should-it-be)
- [46: What is an "accepted" ADR?](#46-what-is-an-accepted-adr)
- [47: What is a dissent or objection, and where does it go?](#47-what-is-a-dissent-or-objection-and-where-does-it-go)
- [48: What is a deprecation section?](#48-what-is-a-deprecation-section)
- [49: Should code be in a design doc?](#49-should-code-be-in-a-design-doc)
- [50: What is version history for a doc?](#50-what-is-version-history-for-a-doc)

### Moderate Questions (51-100)

- [51: How do you run a design review meeting?](#51-how-do-you-run-a-design-review-meeting)
- [52: How do you keep a design review meeting short?](#52-how-do-you-keep-a-design-review-meeting-short)
- [53: How do you pick the right reviewers?](#53-how-do-you-pick-the-right-reviewers)
- [54: How do you write goals that you can check later?](#54-how-do-you-write-goals-that-you-can-check-later)
- [55: How do you write non-goals so they stop scope creep?](#55-how-do-you-write-non-goals-so-they-stop-scope-creep)
- [56: How do you write an alternatives section that is fair?](#56-how-do-you-write-an-alternatives-section-that-is-fair)
- [57: How do you present trade-offs without picking a winner too early?](#57-how-do-you-present-trade-offs-without-picking-a-winner-too-early)
- [58: How do you number ADRs?](#58-how-do-you-number-adrs)
- [59: How would you store ADRs in a repo?](#59-how-would-you-store-adrs-in-a-repo)
- [60: How do you link an ADR to the code it affects?](#60-how-do-you-link-an-adr-to-the-code-it-affects)
- [61: How do you handle a decision that changes after approval?](#61-how-do-you-handle-a-decision-that-changes-after-approval)
- [62: How do you use pull requests to review an RFC?](#62-how-do-you-use-pull-requests-to-review-an-rfc)
- [63: What are the pros and cons of reviewing in Google Docs compared to a Markdown pull request?](#63-what-are-the-pros-and-cons-of-reviewing-in-google-docs-compared-to-a-markdown-pull-request)
- [64: How do you set a review deadline?](#64-how-do-you-set-a-review-deadline)
- [65: How do you escalate a stalled review?](#65-how-do-you-escalate-a-stalled-review)
- [66: How do you get buy-in from a manager who wants to skip the doc?](#66-how-do-you-get-buy-in-from-a-manager-who-wants-to-skip-the-doc)
- [67: How do you get buy-in from a senior engineer who disagrees?](#67-how-do-you-get-buy-in-from-a-senior-engineer-who-disagrees)
- [68: How do you involve security and SRE early?](#68-how-do-you-involve-security-and-sre-early)
- [69: How do you write a migration plan for a data change?](#69-how-do-you-write-a-migration-plan-for-a-data-change)
- [70: How do you write a rollback plan that actually works?](#70-how-do-you-write-a-rollback-plan-that-actually-works)
- [71: How do you write a risk register?](#71-how-do-you-write-a-risk-register)
- [72: How do you write an API design section?](#72-how-do-you-write-an-api-design-section)
- [73: How do you write a data model section?](#73-how-do-you-write-a-data-model-section)
- [74: How do you describe failure modes?](#74-how-do-you-describe-failure-modes)
- [75: How do you write a testing strategy for a design?](#75-how-do-you-write-a-testing-strategy-for-a-design)
- [76: How do you write an observability plan?](#76-how-do-you-write-an-observability-plan)
- [77: How do you write a lightweight doc for a small change?](#77-how-do-you-write-a-lightweight-doc-for-a-small-change)
- [78: How do you choose a template for a team?](#78-how-do-you-choose-a-template-for-a-team)
- [79: What is disagree and commit, and how does it fit with design reviews?](#79-what-is-disagree-and-commit-and-how-does-it-fit-with-design-reviews)
- [80: How do you record dissent in a decision?](#80-how-do-you-record-dissent-in-a-decision)
- [81: How do you use a prototype to test a design claim?](#81-how-do-you-use-a-prototype-to-test-a-design-claim)
- [82: How do you use a weighted decision matrix, and when does it help?](#82-how-do-you-use-a-weighted-decision-matrix-and-when-does-it-help)
- [83: What is analysis paralysis and how do you avoid it?](#83-what-is-analysis-paralysis-and-how-do-you-avoid-it)
- [84: How do you announce a design to people who did not review it?](#84-how-do-you-announce-a-design-to-people-who-did-not-review-it)
- [85: How do you write a summary for executives?](#85-how-do-you-write-a-summary-for-executives)
- [86: What do you do with a design doc after the project ships?](#86-what-do-you-do-with-a-design-doc-after-the-project-ships)
- [87: How do you handle doc drift?](#87-how-do-you-handle-doc-drift)
- [88: How do you link design docs to tickets?](#88-how-do-you-link-design-docs-to-tickets)
- [89: What should a reviewer look for when reading someone else's design doc?](#89-what-should-a-reviewer-look-for-when-reading-someone-elses-design-doc)
- [90: How do you give feedback on a design doc without sounding harsh?](#90-how-do-you-give-feedback-on-a-design-doc-without-sounding-harsh)
- [91: How do you review a doc written by a junior engineer?](#91-how-do-you-review-a-doc-written-by-a-junior-engineer)
- [92: How do you run async reviews across time zones?](#92-how-do-you-run-async-reviews-across-time-zones)
- [93: How do you measure whether the design doc process works?](#93-how-do-you-measure-whether-the-design-doc-process-works)
- [94: How do you handle a doc that is written after the code is already done?](#94-how-do-you-handle-a-doc-that-is-written-after-the-code-is-already-done)
- [95: How do you write a cost estimate for a cloud design?](#95-how-do-you-write-a-cost-estimate-for-a-cloud-design)
- [96: How do you handle a review that is bypassed?](#96-how-do-you-handle-a-review-that-is-bypassed)
- [97: How do you handle a doc that is too long to read?](#97-how-do-you-handle-a-doc-that-is-too-long-to-read)
- [98: How do you decide if a decision needs a formal doc at all?](#98-how-do-you-decide-if-a-decision-needs-a-formal-doc-at-all)
- [99: How do you write an ADR that is useful to a new hire two years later?](#99-how-do-you-write-an-adr-that-is-useful-to-a-new-hire-two-years-later)
- [100: How do you deal with a reviewer who keeps asking for more detail with no end?](#100-how-do-you-deal-with-a-reviewer-who-keeps-asking-for-more-detail-with-no-end)

### Advanced Questions (101-150)

- [101: Scenario: a team wants to split a monolith. What must the design doc cover?](#101-scenario-a-team-wants-to-split-a-monolith-what-must-the-design-doc-cover)
- [102: Scenario: two RFCs propose conflicting designs for the same service. How do you resolve it?](#102-scenario-two-rfcs-propose-conflicting-designs-for-the-same-service-how-do-you-resolve-it)
- [103: Scenario: an RFC has been stuck in review for three months. What do you do?](#103-scenario-an-rfc-has-been-stuck-in-review-for-three-months-what-do-you-do)
- [104: Scenario: a decision was made in a chat thread. How do you capture it?](#104-scenario-a-decision-was-made-in-a-chat-thread-how-do-you-capture-it)
- [105: Scenario: leadership asks to skip the design doc for a launch deadline. How do you respond?](#105-scenario-leadership-asks-to-skip-the-design-doc-for-a-launch-deadline-how-do-you-respond)
- [106: Scenario: a team proposes a breaking change to a public API. What should the RFC include?](#106-scenario-a-team-proposes-a-breaking-change-to-a-public-api-what-should-the-rfc-include)
- [107: Scenario: a database migration needs dual writes. How do you document the plan?](#107-scenario-a-database-migration-needs-dual-writes-how-do-you-document-the-plan)
- [108: Scenario: an auth system change needs a security review. What goes in the doc?](#108-scenario-an-auth-system-change-needs-a-security-review-what-goes-in-the-doc)
- [109: Scenario: you need to decide between a managed service and self-hosting. How do you frame it?](#109-scenario-you-need-to-decide-between-a-managed-service-and-self-hosting-how-do-you-frame-it)
- [110: Scenario: a team wants to rewrite a legacy system. How do you document a strangler fig approach?](#110-scenario-a-team-wants-to-rewrite-a-legacy-system-how-do-you-document-a-strangler-fig-approach)
- [111: Scenario: an RFC covers a cross-team change with three owners. How do you split responsibilities?](#111-scenario-an-rfc-covers-a-cross-team-change-with-three-owners-how-do-you-split-responsibilities)
- [112: Scenario: how would you scale the RFC process to 100 engineers?](#112-scenario-how-would-you-scale-the-rfc-process-to-100-engineers)
- [113: Scenario: how do open source projects like Rust and Python handle RFCs or PEPs?](#113-scenario-how-do-open-source-projects-like-rust-and-python-handle-rfcs-or-peps)
- [114: Scenario: an event schema needs a breaking change. How do you version it?](#114-scenario-an-event-schema-needs-a-breaking-change-how-do-you-version-it)
- [115: Scenario: a GDPR deletion requirement hits a data pipeline. How do you design for it?](#115-scenario-a-gdpr-deletion-requirement-hits-a-data-pipeline-how-do-you-design-for-it)
- [116: Scenario: multi-region failover design. What do you define first?](#116-scenario-multi-region-failover-design-what-do-you-define-first)
- [117: Scenario: implementation drifted from the approved doc. What do you do?](#117-scenario-implementation-drifted-from-the-approved-doc-what-do-you-do)
- [118: Scenario: how do you measure whether design docs are helping?](#118-scenario-how-do-you-measure-whether-design-docs-are-helping)
- [119: Scenario: a feature needs a gradual rollout. How do you document the ramp?](#119-scenario-a-feature-needs-a-gradual-rollout-how-do-you-document-the-ramp)
- [120: Scenario: a pre-mortem for a design doc. How does it work?](#120-scenario-a-pre-mortem-for-a-design-doc-how-does-it-work)
- [121: Scenario: a doc is used as a contract with an external vendor. What changes?](#121-scenario-a-doc-is-used-as-a-contract-with-an-external-vendor-what-changes)
- [122: Scenario: an incident leads to a design change. How do you record it?](#122-scenario-an-incident-leads-to-a-design-change-how-do-you-record-it)
- [123: Scenario: a new hire needs to understand why the system is built this way. How do ADRs help?](#123-scenario-a-new-hire-needs-to-understand-why-the-system-is-built-this-way-how-do-adrs-help)
- [124: Scenario: an architecture review board exists. How do you avoid it becoming a bottleneck?](#124-scenario-an-architecture-review-board-exists-how-do-you-avoid-it-becoming-a-bottleneck)
- [125: Scenario: choosing a third-party library. How do you write the RFC?](#125-scenario-choosing-a-third-party-library-how-do-you-write-the-rfc)
- [126: Scenario: a capacity plan for a traffic spike. What does the doc need?](#126-scenario-a-capacity-plan-for-a-traffic-spike-what-does-the-doc-need)
- [127: Scenario: a team wants to adopt event sourcing. What questions must the doc answer?](#127-scenario-a-team-wants-to-adopt-event-sourcing-what-questions-must-the-doc-answer)
- [128: Scenario: a design needs to cover retention and deletion of logs. What goes in?](#128-scenario-a-design-needs-to-cover-retention-and-deletion-of-logs-what-goes-in)
- [129: Scenario: an ML feature needs a model rollout. What does the design cover?](#129-scenario-an-ml-feature-needs-a-model-rollout-what-does-the-design-cover)
- [130: Scenario: a design depends on a service owned by another org that is not ready. What do you do?](#130-scenario-a-design-depends-on-a-service-owned-by-another-org-that-is-not-ready-what-do-you-do)
- [131: Scenario: a doc from six months ago contradicts current code. How do you fix it?](#131-scenario-a-doc-from-six-months-ago-contradicts-current-code-how-do-you-fix-it)
- [132: Scenario: a team wants to move from REST to GraphQL. What should the RFC answer?](#132-scenario-a-team-wants-to-move-from-rest-to-graphql-what-should-the-rfc-answer)
- [133: Scenario: a design doc for a cache layer. What are the key questions?](#133-scenario-a-design-doc-for-a-cache-layer-what-are-the-key-questions)
- [134: Scenario: a design needs an SLO. How do you set and document it?](#134-scenario-a-design-needs-an-slo-how-do-you-set-and-document-it)
- [135: Scenario: a design for background jobs needs idempotency. How do you document it?](#135-scenario-a-design-for-background-jobs-needs-idempotency-how-do-you-document-it)
- [136: Scenario: you must write a design for a feature with unclear requirements. What do you do?](#136-scenario-you-must-write-a-design-for-a-feature-with-unclear-requirements-what-do-you-do)
- [137: Scenario: a team proposes a microservice for one small function. How do you review it?](#137-scenario-a-team-proposes-a-microservice-for-one-small-function-how-do-you-review-it)
- [138: Scenario: a design needs legal or compliance review. Where does that fit?](#138-scenario-a-design-needs-legal-or-compliance-review-where-does-that-fit)
- [139: Scenario: a team is distributed across regions with different languages. How do you write docs?](#139-scenario-a-team-is-distributed-across-regions-with-different-languages-how-do-you-write-docs)
- [140: Scenario: how do you handle AI-generated design doc drafts?](#140-scenario-how-do-you-handle-ai-generated-design-doc-drafts)
- [141: Scenario: a design doc is so good that the team wants to reuse it as a template. What do you check?](#141-scenario-a-design-doc-is-so-good-that-the-team-wants-to-reuse-it-as-a-template-what-do-you-check)
- [142: Scenario: how do you handle reversing a decision that was accepted and built?](#142-scenario-how-do-you-handle-reversing-a-decision-that-was-accepted-and-built)
- [143: Scenario: a decision has a long time horizon. How do you record assumptions that may expire?](#143-scenario-a-decision-has-a-long-time-horizon-how-do-you-record-assumptions-that-may-expire)
- [144: Scenario: you are asked to review a doc outside your expertise. What do you do?](#144-scenario-you-are-asked-to-review-a-doc-outside-your-expertise-what-do-you-do)
- [145: Scenario: a quick prototype turned into production code. How do you document the gap?](#145-scenario-a-quick-prototype-turned-into-production-code-how-do-you-document-the-gap)
- [146: Scenario: a design needs a performance budget. How do you write it?](#146-scenario-a-design-needs-a-performance-budget-how-do-you-write-it)
- [147: Scenario: how do you decide the right level of detail for a doc going to a non-technical audience?](#147-scenario-how-do-you-decide-the-right-level-of-detail-for-a-doc-going-to-a-non-technical-audience)
- [148: Scenario: a team keeps re-debating decisions already made. What is the fix?](#148-scenario-a-team-keeps-re-debating-decisions-already-made-what-is-the-fix)
- [149: Scenario: a doc proposes a tool that needs a new vendor contract. What goes in the doc?](#149-scenario-a-doc-proposes-a-tool-that-needs-a-new-vendor-contract-what-goes-in-the-doc)
- [150: Scenario: what does a healthy design doc culture look like after two years?](#150-scenario-what-does-a-healthy-design-doc-culture-look-like-after-two-years)

---

# Easy Questions (1-50)

## 1: What is a design doc?

A design doc is a short written plan for a technical change. It explains the problem, the proposed solution, and the options the team considered. The main goal is to get feedback and agreement before a lot of code gets written.

Most design docs are written before a project starts or before a large part of it begins. They are not meant to be a full spec of every line of code. They are meant to make the big decisions clear enough that people can review them.

## 2: What is an RFC in software teams?

RFC stands for "request for comments". In software teams it usually means a design proposal that is open for anyone to read and comment on, often across several teams or even outside the company. The word comes from the Internet standards process, where RFCs were the official way to publish protocols.

In practice, many teams use "RFC" and "design doc" to mean almost the same thing. The main difference is usually the audience and the level of formality. An RFC tends to be wider in reach and more formal about how a decision gets accepted.

## 3: Is a design doc the same as an RFC?

Often they are close, but not always. A design doc is usually owned by one team and reviewed by people who work on the same system. An RFC is often shared more widely, with a clear process for reviewing it, a deadline for comments, and a formal decision at the end.

The names matter less than the process. What matters is that the team knows who reviews the document, how long the review lasts, and who makes the final call.

## 4: What is an ADR?

An ADR is an Architecture Decision Record. It is a short document that records one architectural decision, the context that led to it, and the consequences. The idea was made popular by Michael Nygard in 2011. ADRs are usually stored as text files in the same repo as the code, so they change with the code and have a history in version control.

An ADR is smaller than a design doc. A design doc explores a problem and the options. An ADR records the outcome of a decision once it has been made.

## 5: Why do teams write design docs at all?

Writing a plan forces the author to think through the problem before coding. It also gives other people a chance to find mistakes, missing cases and bad assumptions while changes are still cheap. Later, the doc helps new people understand why the system looks the way it does.

Design docs also help with alignment. When several teams depend on the same API or data model, a written document makes it easier to agree on one shared plan than to rely on meetings and chat threads.

## 6: When should you write a design doc?

Write one when a change is hard to undo, affects more than one team, adds a new system or dependency, changes an important interface, or carries a lot of risk. A good rule is to write one when you would need to explain the decision to someone later.

Small changes usually do not need a design doc. A bug fix, a small refactor or a copy change can go straight to a pull request. Many teams set a simple rule, such as "more than two weeks of work or more than two teams involved", to decide.

## 7: What are the main sections of a typical design doc?

A common structure is: title and status, summary, context or background, goals, non-goals, proposed design, alternatives considered, trade-offs, risks, open questions, rollout or migration plan, and testing or observability. Some teams also add a section for security, cost, or a glossary.

The exact list matters less than whether each section helps the reader decide. If a section is empty or repeats another one, remove it.

## 8: What goes in the context section?

The context section explains the situation before any proposal. It describes the current system, the problem or need, the constraints that matter, and any past decisions that shape the choice. A reader who has not worked on the system should be able to understand the problem after reading this section.

Keep it factual. Avoid jumping to the solution here. If the context is long, link to other docs instead of copying them in.

## 9: What is the difference between goals and non-goals?

Goals are the outcomes the design must achieve. Non-goals are things that the design will not try to solve, even though someone might expect it to. For example, a goal might be "reduce checkout latency under 300 ms at p95", while a non-goal might be "redesign the cart page".

Both should be clear and short. Goals tell the reader what success looks like. Non-goals tell the reader where the boundary is.

## 10: Why are non-goals useful?

Non-goals stop scope creep before it starts. In a review, people often ask "what about X?" and the answer can be "that is a non-goal for this doc, and here is why". Without that line, the design grows until it is too big to ship.

Non-goals also help future readers. If someone later wants to add a feature, the doc shows that it was left out on purpose and can explain the reason.

## 11: What should an alternatives section contain?

It should list the other realistic options the team looked at, with a short description of each. For every option, explain why it was not chosen. Good alternatives sections are fair. They show the strongest case for each option, not a weak version that makes the chosen design look good.

Include the option of doing nothing if it is a real choice. It is often the simplest baseline to compare against.

## 12: What is a trade-off in a design doc?

A trade-off is a cost you accept to get a benefit. For example, a design might use eventual consistency to get better write speed, which means some reads can return old data for a short time. A design doc should name the trade-offs clearly so reviewers can judge whether the cost is acceptable.

Hiding trade-offs is one of the most common reasons a design gets rejected late. It is better to state them up front.

## 13: What are open questions in a design doc?

Open questions are things the author does not know yet or has not decided. They might be about performance, legal rules, or how another team will react. Listing them is a good sign. It shows the author knows where the gaps are.

Each open question should have an owner and, if possible, a date by which it will be answered. Once answered, move the result into the design and remove the question.

## 14: What is a rollout or migration plan?

A rollout plan describes how the change will reach users or systems. It may include feature flags, a percentage ramp, a canary release, or a phased move between old and new systems. A migration plan covers moving existing data or traffic from the old design to the new one.

The plan should name the order of steps, who is responsible for each step, and how you will know each step worked.

## 15: What does the status field of a doc mean?

The status tells readers where the doc is in its life. Common values are Draft, In Review, Accepted, Rejected, Implemented, Superseded and Abandoned. The status is useful because readers often find old docs by search, and the status tells them whether to trust what they read.

Update the status when the state changes. A doc that says Draft for two years is confusing, and readers may treat it as a plan the team still follows.

## 16: What does it mean when a doc is superseded?

Superseded means a newer doc or decision has replaced this one. The old doc stays in the repo so the history is kept, but its status changes and it should link to the new doc. This is common with ADRs, where a new decision can replace an old one without deleting it.

Never silently rewrite an old decision. The record of what the team believed at a given time is useful.

## 17: What is a one-way door decision?

A one-way door decision is one that is hard or very costly to reverse. Examples include a public API that customers depend on, a data format that is stored for years, or choosing a vendor with a long contract. These decisions deserve more review, more time and more written detail.

The term comes from the idea that some doors can be walked back through and others cannot. Teams use it to decide how much process a decision needs.

## 18: What is a two-way door decision?

A two-way door decision is easy to reverse. An internal helper function, a library used in one service, or a feature behind a flag can often be changed later with little cost. These decisions can be made faster, often by one person, with a short note.

Mixing the two types up causes trouble. Teams sometimes review small reversible choices for weeks and approve large irreversible ones in a hallway chat.

## 19: How long should a design doc be?

There is no fixed number. Most useful design docs are between three and fifteen pages. A small change may need one page. A cross-team platform change may need more. The right length is whatever lets a reader understand the decision and its risks without extra questions.

If a doc is too long to read in about thirty minutes, consider splitting it into a main doc and appendices, or cutting detail that does not affect the decision.

## 20: Where should design docs live?

Teams usually keep them in a shared place that people can search and comment on. This might be a shared document tool, a wiki, or a folder in the repo. ADRs are often kept in the code repo, in a folder such as docs/adr, so they stay close to the code they describe.

The best place is the one people actually use. A doc nobody can find is the same as a doc that was never written.

## 21: What is a design review?

A design review is a process where people read a design doc and give feedback before the team starts building. It can be a meeting, an asynchronous comment thread, or both. The goal is to find problems, agree on the plan, and record the decision.

A good review has a clear end point. Someone should say what was decided, what is still open, and who will follow up.

## 22: Who should review a design doc?

Reviewers should include people who own the systems the design touches, people who will run or support it, and someone with a stake in the risk, such as security or data privacy. It is also useful to include one or two people from outside the team who can question assumptions the team has stopped noticing.

Too many reviewers slow things down. Too few miss important problems. Name the reviewers and their roles in the doc so everyone knows what is expected from them.

## 23: What is a spike, and how does it relate to a design doc?

A spike is a short, time-boxed experiment used to answer a question the team cannot settle by reading or talking. For example, you might test how a database handles a certain write load. The results of a spike often feed into the design doc as evidence.

A spike is not a design doc, and it is not production code. It should have a clear question, a time limit, and a written result.

## 24: What is a risk section?

The risk section lists what could go wrong and what the team will do about it. Each risk should have a short description, a rough likelihood or impact, and a mitigation or fallback. Examples include a third-party API that might be slow, a data format that may not scale, or a team that may be too busy to help.

Risks that the team accepts should be written down too. Saying "we accept this risk because" is a valid answer.

## 25: What is a glossary section and when do you need it?

A glossary defines terms that readers may not know or that the team uses in a special way. It is useful when a doc uses internal names, acronyms, or words that mean something different in another team. It can be short, often a few bullet points at the end or the start of the doc.

Do not add a glossary to make the doc look more complete. Add it when a reader would otherwise get stuck.

## 26: What is a success metric in a design doc?

A success metric is a number or observable result that shows the design worked. For example, "95 percent of uploads finish within 5 seconds" or "support tickets about login drop by 30 percent in the first quarter". Metrics turn goals into something you can check after launch.

Good metrics have a baseline, a target, and a date. If you cannot measure it today, say how you will measure it.

## 27: What is a security section and what goes in it?

The security section describes how the design protects data and access. It covers who can call what, how data is encrypted in transit and at rest, which secrets are used and where they are stored, and what data is logged. If the design touches personal data, it should say how that data is classified and retained.

Ask the security team early. Even a short note from them is better than a late surprise.

## 28: What is an observability section?

The observability section explains how you will know the system works after it ships. It lists the logs, metrics and traces you will add, the alerts that will fire, and the dashboards people will use. It also names the signals that show the feature is harmful, such as a rise in errors or latency.

Many designs skip this part and then struggle during the first incident. Writing it down early makes the work part of the build, not an afterthought.

## 29: What is a testing plan in a design doc?

A testing plan describes how you will check that the design works before and after release. It can name unit tests, integration tests, load tests, a staging environment, a canary, or a chaos test for failure cases. The plan should match the risk. A small change may only need unit and integration tests, while a payment change may need much more.

Do not write a long list of generic tests. Focus on the risky parts of the design and how you will check them.

## 30: What is a rollback plan?

A rollback plan describes how to return to the old behavior if the new one causes problems. It might be a feature flag that turns the new path off, a previous deploy that can be restored, or a data step that restores old records. The plan should say who makes the call to roll back and what signals trigger it.

A rollback plan is only useful if it has been tested. For data changes, rollback is often much harder than for code, so the doc should say so.

## 31: Why should the doc have an owner?

Every doc needs one person who is responsible for keeping it up to date and making the final call on open questions. Without an owner, comments pile up and nobody decides. The owner does not have to be the only author, but they should be clearly named.

The owner is also the person who will update the status and close the doc when the work is done.

## 32: What is a pre-read?

A pre-read is a doc or summary that people read before a meeting so the meeting time can be used for discussion rather than explanation. Sending a design doc as a pre-read a day or two before the review is common. Ask people to read it and write their questions or concerns in comments beforehand.

A pre-read works best when the doc has a clear summary at the top and a short list of the decisions that need to be made.

## 33: What is a TL;DR or summary at the top of a doc?

A TL;DR is a short summary at the top, usually three to six sentences. It states the problem, the proposed solution, the main trade-off, and what the reader is asked to do. Many people will read only this part, so it has to stand on its own.

Write the summary last. It is easier to summarize a finished doc than to guess what it will say.

## 34: What is a decision log?

A decision log is a list of decisions the team made, with the date, the decision, and a link to the doc or ADR where the reasoning lives. It is a quick way for someone to scan what has been decided. Some teams keep the log in the wiki, and others keep it in the repo next to the ADRs.

A decision log is not a replacement for the full reasoning. It is an index that points to the place where the reasoning is written.

## 35: What is the "why now" question?

"Why now" asks why the change should happen at this time rather than later. The answer might be a new customer need, a deadline, a cost that is growing, or a risk that is becoming real. Without a clear reason, reviewers may ask whether the work is needed at all.

Including a short "why now" section helps the team decide whether the design is worth the effort.

## 36: What is prior art?

Prior art is what other teams, companies or open source projects have already done for the same problem. Citing it shows you did your research and can save time. It also helps reviewers understand what a common solution looks like, and why your team might do something different.

Prior art includes internal systems too. Often the best example is another team in the same company that solved a similar problem.

## 37: What is a data model section?

The data model section describes the data the design stores or passes around. It usually shows the main entities, their fields, the keys, the relationships, and the expected size or growth. For a database change, it should also show the schema change and whether old and new data can coexist.

Keep the focus on what matters for the decision. Full field lists can go in an appendix.

## 38: What is an API sketch?

An API sketch shows how other code will call the new interface. It is usually a short list of endpoints, function signatures, or message formats with example input and output. The point is to let reviewers judge the shape of the interface before anyone builds it.

Use real names and realistic examples. A sketch with vague placeholder names gives reviewers little to react to.

## 39: What are diagrams for in a design doc, and which kinds are common?

Diagrams show things that are hard to explain in text, such as how services talk to each other, the order of steps in a request, or the state changes in a workflow. Common types are architecture diagrams, sequence diagrams and state diagrams. A simple box and arrow diagram is often enough.

Each diagram should answer one question. If it tries to show everything, nobody can read it.

## 40: What does "bikeshedding" mean in a review?

Bikeshedding means spending a lot of time on small, easy-to-understand details, such as a field name or a color, while the hard questions get little attention. The term comes from a story about a committee that argued longer over a bike shed than over a nuclear plant, because everyone had an opinion about the bike shed.

A good review lead notices when this happens and moves the discussion back to the big risks.

## 41: What is lazy consensus?

Lazy consensus means a proposal is accepted if nobody objects within a set time. For example, a doc might be marked accepted if no reviewer raises a blocking concern within five working days. It saves time when the change is low risk and most reviewers are unlikely to care.

Lazy consensus only works when the deadline is clear and people know they need to respond. It is not a way to hide a decision.

## 42: What is a design doc template?

A template is a starting point that lists the sections a doc should have, with short notes on what each section should answer. Templates help new authors get started and make docs easier to compare. A good template is short. Long templates with many empty sections lead to padded docs.

Teams usually update the template after a few docs reveal which sections are never useful.

## 43: What is the difference between a design doc and a product spec or PRD?

A product spec or PRD (product requirements document) focuses on what the user needs and why the product should do something. A design doc focuses on how the system will be built to meet those needs. The PRD answers "what and why" and the design doc answers "how".

The two often link to each other. A design doc usually points back to the PRD for the requirements it is trying to satisfy.

## 44: What is a comment thread on a doc, and why does it matter?

A comment thread is the place where reviewers ask questions, raise concerns and agree or disagree with the author. It matters because it is a record of the review. Good threads stay on topic, have clear responses, and are resolved before the doc is accepted.

Ask reviewers to mark comments as blocking or non-blocking. This helps the author know what must change and what can wait.

## 45: What is an estimate in a design doc, and how exact should it be?

An estimate says how long the work will take, how much it will cost, or how much load the system must handle. Estimates in design docs are rough. They should show the assumptions behind the number so reviewers can challenge the assumptions rather than argue about the final figure.

An estimate that is off by a factor of two is often fine for a design decision. An estimate with no basis at all is not useful.

## 46: What is an "accepted" ADR?

An accepted ADR is one that the team has agreed to follow. Its status says Accepted, and the date and the people who agreed may be recorded. Once accepted, the decision should be followed in new code, or the ADR should be updated or superseded if the team changes course.

Accepting an ADR does not mean the code exists. It means the team agreed on the direction.

## 47: What is a dissent or objection, and where does it go?

A dissent is a concern a person raised that the team did not fully agree with. It should be written in the doc or the decision record, not left in a private chat. This helps future readers understand that the decision had opposition and why the team went ahead.

Recording dissent is not a way to blame anyone. It keeps the history honest and can save time if the concern turns out to be right.

## 48: What is a deprecation section?

A deprecation section explains what old behavior, API or system will be removed, when it will be removed, and how users will move to the new one. It should name the users affected, the warnings they will see, the support window, and the steps to migrate.

Deprecation without a clear end date tends to last forever. Writing the date in the doc gives the team something to hold to.

## 49: Should code be in a design doc?

Small code snippets are fine when they explain an interface, a data shape or a tricky algorithm. A short JavaScript function signature or a few lines of pseudocode can make an idea clearer. Long code listings are not useful in a design doc, because the code will change and the doc will get out of date.

Link to a prototype or a pull request when readers need to see the full code.

## 50: What is version history for a doc?

Version history is the record of changes made to a doc over time. Most shared document tools keep it automatically. Version history helps reviewers see what changed after they commented, and it helps future readers see how the design evolved.

For ADRs and other docs in a repo, version history comes from Git. Use clear commit messages that describe the change in the doc.

# Moderate Questions (51-100)

## 51: How do you run a design review meeting?

Send the doc as a pre-read at least a day before. Start the meeting by stating the decision that needs to be made and the questions the author wants answered. Give the author a few minutes to summarize, then go through the open questions and blocking comments in order of risk.

Assign someone to take notes. End by saying what was decided, what is still open, and who owns each open item. Send the notes the same day so the decision is written down.

## 52: How do you keep a design review meeting short?

Most of the reading should happen before the meeting. Ask reviewers to leave comments in the doc, and use the meeting only for the unresolved ones. Set a time limit, often thirty or forty-five minutes, and stick to it. If the discussion goes past the limit, schedule a follow-up with the people who need to be there.

A short meeting needs a clear agenda. Put the agenda in the invite with the doc link.

## 53: How do you pick the right reviewers?

Start with the owners of each system the design touches. Add the people who will run the change in production, such as on-call engineers. Add someone from security or privacy if data or access is involved. Then add one or two people from outside the team who have a different view.

Write the reviewers and their roles at the top of the doc. A reviewer who knows why they were asked will give more useful feedback.

## 54: How do you write goals that you can check later?

A good goal has a measure, a target and a time. "Make search faster" is not checkable. "Search results return in under 200 ms at p95 for queries with five words or fewer, within one quarter of launch" can be checked. If a goal cannot be measured, make it a principle and say how you will judge it.

Keep the list short. Three to five goals is usually enough for one doc.

## 55: How do you write non-goals so they stop scope creep?

Write non-goals as specific statements, not vague ones. "Not improving the admin UI" is clearer than "keep things simple". Explain briefly why each one is out of scope, and point to where it might be handled later. When someone asks for a feature in review, you can point to the non-goal and ask whether it should move into the design or wait for another doc.

Non-goals are not a list of things nobody asked for. Add the ones people are likely to ask about.

## 56: How do you write an alternatives section that is fair?

Describe each alternative as its strongest supporter would. Use the same level of detail for each one, and list the same criteria for all of them. If an alternative is clearly worse, say why in concrete terms, such as cost, risk or effort. Avoid words like "obviously" or "simply", which hide the reasoning.

Ask a colleague who disagrees with your choice to read this section. If they feel it is unfair, fix it before the review.

## 57: How do you present trade-offs without picking a winner too early?

Put the options in a table or a short list, with the same criteria on each row. Criteria might include cost, speed, risk, reversibility and team skills. Show the numbers you have, and mark the ones that are guesses. Then describe what you would choose and why, so the reader can see your reasoning and push back on it.

The goal is to make the decision easy to inspect, not to win an argument in the doc.

## 58: How do you number ADRs?

Use a simple, sequential number with leading zeros, such as 0001, 0002, and so on. The number never changes, even if the ADR is later superseded. Put the number and a short title in the file name, for example 0007-use-postgres-for-orders.md.

Here is a small Node.js script that finds the next number in a folder:

```js
const fs = require("node:fs");
const path = require("node:path");

function nextAdrNumber(dir) {
  const files = fs.readdirSync(dir).filter((f) => /^\d{4}-.+\.md$/.test(f));
  const numbers = files.map((f) => Number(f.slice(0, 4)));
  const max = numbers.length ? Math.max(...numbers) : 0;
  return String(max + 1).padStart(4, "0");
}

console.log(nextAdrNumber(path.join(process.cwd(), "docs", "adr")));
```

Running this in a repo with ADRs 0001 to 0006 prints 0007.

## 59: How would you store ADRs in a repo?

Keep them in a folder like docs/adr, one Markdown file per decision. Use a small, fixed template so every file looks the same. Each file should have a title, a status, a date, the context, the decision, and the consequences. Keep the file short, often one or two pages.

Reviewing an ADR should work the same way as reviewing code. Open a pull request, get approval, then merge. This puts the decision in version control with the code it affects.

## 60: How do you link an ADR to the code it affects?

Add a short reference in the code that points to the ADR number, such as a comment near the module or the config file. Add a link from the ADR to the main files or packages it covers. This makes it easier for a developer who sees a strange choice in the code to find the reason.

Keep the links few and useful. Linking every line of code to an ADR creates noise and goes out of date quickly.

Here is a short ADR template that many teams use:

```md
# 0007: Use Postgres for order storage

Status: Accepted
Date: 2026-11-14
Deciders: Orders team, data platform lead

## Context

Orders need transactions across several tables and strong consistency.

## Decision

We will store orders in Postgres 16 in the existing cluster.

## Consequences

- Schema changes go through the migration tool.
- We need a backup plan for the orders schema.
- The team must learn Postgres partitioning if volume grows.
```

## 61: How do you handle a decision that changes after approval?

Do not quietly change the approved design. Write a short addendum or a new doc that explains what changed, why it changed, and what new risks it brings. Ask the original reviewers to look at the change, especially if it affects something they own. If the change is large, treat it as a new decision and supersede the old one.

Silent changes are one of the main ways trust in the doc process breaks down.

## 62: How do you use pull requests to review an RFC?

Store the RFC as a Markdown file in a repo and open a pull request for it. Reviewers leave comments on lines of the file, and the author edits the file to address them. When the RFC is accepted, the PR is merged, and the file becomes the official record.

This works well for teams that already review code this way. The downside is that people who do not use Git may find it hard to join in, and rich content such as diagrams is harder to review.

## 63: What are the pros and cons of reviewing in Google Docs compared to a Markdown pull request?

Google Docs is easy for everyone to use. It has inline comments, suggestions, and real-time editing, and non-engineers can join without learning Git. The downside is that the history is less tied to the code, and it is harder to link a decision to a specific commit.

A Markdown pull request keeps the doc next to the code and gives a clear history. It is harder for non-engineers and not good at diagrams or tables. Many teams use a doc tool for the discussion and then copy the final decision into an ADR in the repo.

## 64: How do you set a review deadline?

State the deadline in the doc header, such as "comments due by Thursday at noon". Give people enough time to read, usually three to five working days for a normal doc. If the doc is complex or touches many teams, allow more time, but still set a date.

After the deadline, the owner should summarize the open comments and decide what to do. A deadline with no follow-up teaches people to ignore deadlines.

## 65: How do you escalate a stalled review?

First, ask the blocking reviewer directly what would make them comfortable. Often the concern is small, or it can be solved by a short meeting. If that fails, bring the question to the person who owns the decision, such as a tech lead or an architecture group. Give them a short summary of the disagreement and the options.

Escalation should be a clear decision by a named person, not a loud argument in a larger channel.

## 66: How do you get buy-in from a manager who wants to skip the doc?

Explain the cost of skipping in terms the manager cares about. Mention the time lost to rework, the risk of an outage, or the cost of a bad choice that is hard to reverse. Offer a lighter version, such as a one-page doc with a short review, that takes a day or two instead of weeks.

Also show that the doc will save time later. A short doc that avoids one meeting of confusion or one bad decision usually pays for itself.

## 67: How do you get buy-in from a senior engineer who disagrees?

Talk to them before the review, one to one, and ask what worries them. Listen for the real concern, which is often about maintenance, operations or a past failure. Then add their concern to the doc, with their name and their view, and show how the design handles it or why you still disagree.

Treat them as a co-author of the risk section if you can. People support decisions more when their concerns are visible.

## 68: How do you involve security and SRE early?

Add them as reviewers when you open the doc, not after the design is finished. Ask them specific questions, such as "does this store personal data" or "what alerts would you need". Early input often changes the design a little, which is much cheaper than changing it after launch.

Put their names and the questions they answered in the doc, so the review trail is clear.

## 69: How do you write a migration plan for a data change?

Describe each step in order, including the code deploy, the schema change, the backfill of old data, the switch of reads and writes, and the cleanup. For each step, say how long it takes, how you will check it, and how you will undo it. Pay attention to the period when old and new code run together, because that is often where bugs hide.

Name a point of no return if there is one. A migration that deletes the old column should not happen until the new path has run cleanly for a set period.

## 70: How do you write a rollback plan that actually works?

Start by listing what can be undone and what cannot. Code can usually be rolled back with a deploy. A schema change that drops a column cannot. For each step, write the exact action to undo it, who runs it, and the signal that tells you to run it. Keep the rollback steps short enough to follow under stress.

Test the rollback in staging, or at least walk through it with someone who did not write the plan. A rollback that has never been run is a guess.

## 71: How do you write a risk register?

A risk register is a table with one row per risk. Columns usually include the risk, the likelihood, the impact, the owner, the mitigation, and the status. Keep it to the risks that matter. Ten well-chosen risks are more useful than fifty generic ones such as "the project might be late".

Review the register at each stage of the project and update the status. A register that is never reviewed becomes a list of old worries.

## 72: How do you write an API design section?

Start with the use cases the API must support. Then show the main calls, with names, parameters, return values and error cases. Use real examples with realistic data. Explain the choices that matter, such as how paging works, how errors are reported, and how versions change. Note any backward compatibility rules.

Show how a client would use the API in a few lines of code, so reviewers can judge the ergonomics. A short example in JavaScript is often clearer than a long description.

## 73: How do you write a data model section?

Start with the main entities and how they relate. Show the keys and the fields that matter for the decision, not every column. Explain how the data will grow, how it will be accessed, and which queries must be fast. If there are indexes or partition keys, explain why you chose them.

For a change to existing data, explain what happens to old records, whether both versions can coexist, and how you will check the migrated data.

## 74: How do you describe failure modes?

List the ways the system can fail: a dependency is down, a queue is full, a request times out, a data store is slow, or a bad deploy goes out. For each one, describe what users see, what the system does, and what the on-call engineer should do. Include whether the failure can cause data loss or duplicates.

A failure modes section is one of the most useful parts of a design doc for future on-call engineers.

## 75: How do you write a testing strategy for a design?

Focus on the parts of the design that could break in a way that matters. For each risky part, say how you will test it: unit tests for logic, integration tests with real dependencies, load tests for scale, or chaos tests for failure. State what must pass before the feature can ship and what the team will check after the release.

Avoid a long generic list. A short plan that targets the real risks is more useful.

## 76: How do you write an observability plan?

List the metrics you will record, such as request count, error rate, latency and queue depth. Describe the logs you will write and make sure they do not contain private data. Name the alerts, who gets them, and what action they require. Add a dashboard plan so the team knows where to look during an incident.

Connect each metric to a goal or a failure mode in the doc. Metrics that do not answer a question are noise.

## 77: How do you write a lightweight doc for a small change?

Use a half-page or one-page template with the problem, the proposed change, the alternatives in one or two lines, the risks, and the test plan. Skip sections that do not apply. Post it as a short comment thread or a pull request description. The goal is to leave a record and get a quick check from the right person, not to write a long essay.

A small doc should still answer the question "why are we doing this and what could go wrong".

## 78: How do you choose a template for a team?

Look at the last five to ten docs the team wrote. Find the sections that people actually used to make decisions and the ones that were always empty or repeated. Build a template with those sections and short notes on what each should answer. Ask two or three people to try it on a real change and adjust it.

Review the template every six months or so. The right template changes as the team and the systems change.

## 79: What is disagree and commit, and how does it fit with design reviews?

Disagree and commit means a person can voice a strong objection during the review, and then support the decision once it is made. The team gets the benefit of the objection, and the group can move forward. This works only when the objection was heard and recorded, not ignored.

The doc should state the decision, the main objection, and the reason the team went ahead. Anyone who disagrees can then commit to the plan without pretending they agree.

## 80: How do you record dissent in a decision?

Add a short section called "Dissent" or "Open concerns" to the doc or ADR. Write the concern in the person's own words if you can, then add the team's response. Mark whether the concern was resolved, accepted as a risk, or left open for later.

Recording dissent makes the decision more honest. It also gives you a clear list to check later if the concern turns out to matter.

## 81: How do you use a prototype to test a design claim?

If the doc claims something you are not sure about, such as "this query will run in 50 ms at our data size", build a small test to check it. Keep the prototype narrow. Test the one claim that matters, use data close to the real size, and write down the setup and the result.

Link the prototype and the result from the doc. The reviewers can then judge the claim with evidence instead of guesses.

## 82: How do you use a weighted decision matrix, and when does it help?

A weighted matrix scores each option against criteria, with a weight for each criterion that reflects how much it matters. It helps when there are several options and clear criteria, and when the team disagrees about what matters most. Making the weights explicit often surfaces the real debate.

Do not treat the score as the answer. Use it to check your reasoning and to show the trade-offs. Here is a small example in JavaScript:

```js
const weights = { cost: 0.3, speed: 0.2, risk: 0.5 };
const scores = {
  managed: { cost: 3, speed: 5, risk: 4 },
  selfHosted: { cost: 4, speed: 2, risk: 2 },
};

function total(option) {
  return Object.entries(weights).reduce(
    (sum, [criterion, weight]) => sum + weight * scores[option][criterion],
    0,
  );
}

console.log("managed", total("managed"));
console.log("selfHosted", total("selfHosted"));
```

This prints 3.9 for the managed option and 2.6 for the self-hosted one. The numbers are only as good as the weights, so the doc should explain why risk counts for half.

## 83: What is analysis paralysis and how do you avoid it?

Analysis paralysis is when a team keeps researching and comparing options and never makes a decision. It often happens with reversible choices, where the cost of a wrong guess is low. To avoid it, set a decision date, name the person who decides, and label decisions as one-way or two-way so the effort matches the risk.

If new information would not change the decision, stop researching and decide.

## 84: How do you announce a design to people who did not review it?

Post a short message in the right channel with the title, a three-sentence summary, the decision, and a link to the doc. Say what changes for them and what, if anything, they need to do. Name the owner so people know who to ask. For larger changes, a short talk or a recorded walkthrough can help.

An announcement is not a substitute for review of decisions that affect other teams. It only helps people stay informed.

## 85: How do you write a summary for executives?

Keep it to a few sentences or one slide. State the problem in business terms, the recommendation, the cost in time or money, the main risk, and the decision you need from them. Leave out internal names of components and most technical detail. Link to the full doc for anyone who wants it.

A good test is whether the executive can repeat the decision to someone else after reading the summary.

## 86: What do you do with a design doc after the project ships?

Update the status to Implemented and add a short note at the top that says what was actually built. Record any differences from the plan and why they happened. If the design is still the right reference, leave it in place. If it is out of date, mark it as superseded or archived and link to what replaced it.

Do not leave a doc that says Draft or In Review after the work is done. Readers will think it is still in progress.

## 87: How do you handle doc drift?

Doc drift is when the doc and the real system no longer match. Reduce it by keeping the doc short, linking to the code and config rather than copying them, and updating the doc when a decision changes. Once a quarter, pick the docs for the systems that changed most and check them.

Put an owner and a review date in the header of each long-lived doc. When the date passes, the owner either confirms the doc is still right or updates it.

## 88: How do you link design docs to tickets?

Put the doc link in the epic or the first ticket of the work, and link back from the doc to the ticket or project board. This makes it easy to find the reasoning when someone picks up the work later. Keep the ticket short and point to the doc for details, so you do not copy the same text in two places.

When the work is split into tickets, add a note in the doc that says which ticket covers which section of the plan.

## 89: What should a reviewer look for when reading someone else's design doc?

Check that the problem is clear and worth solving. Look for goals that can be measured, non-goals that match the scope, and alternatives that were fairly described. Look for missing cases such as failure, scale, security, and data retention. Ask whether the rollout can be undone and how the team will know it is working.

Also check the assumptions. Most design mistakes come from a wrong assumption that nobody challenged.

## 90: How do you give feedback on a design doc without sounding harsh?

Focus on the design, not the author. Use phrases such as "I am not sure this handles X" instead of "this is wrong". Say what you would need to feel confident, and suggest a change when you have one. Mark whether the comment is blocking or a suggestion so the author knows what matters most.

Ask questions before you assume. "What happens when the queue is full?" often gets a better answer than a statement that the design is missing it.

## 91: How do you review a doc written by a junior engineer?

Start by thanking them for writing it, since most people find this hard. Focus on the two or three things that matter most for the decision, not every small issue. Explain why a point matters, not only what to change. Offer to sit with them for thirty minutes to go through the structure if that helps.

Good feedback here builds the skill. The author will write better docs the next time if they understand the reasons behind the comments.

## 92: How do you run async reviews across time zones?

Set a clear deadline that gives everyone a full working day in their own time zone. Ask people to write their main concerns in the doc, not only in chat. Use a shared comment thread so the discussion does not get split across tools. Summarize the open comments at the end of each day, so people in other regions can see where things stand.

If a live meeting is needed, rotate the time so the same region does not always have to join late or early.

## 93: How do you measure whether the design doc process works?

Look at a few signals: how long reviews take, how many decisions were reversed later, how many incidents came from areas that had no doc, and how often people say they could not find the reasoning for a past choice. Ask the team in a short survey or a retro whether the docs helped them.

Do not measure the number of docs written. That number rewards padding, not good decisions.

## 94: How do you handle a doc that is written after the code is already done?

Be honest about it at the top of the doc. Say that it describes what was built, and explain why it was written late. Focus on the decisions, the alternatives that were actually considered, and the risks that are still there. Ask a few people to review it as if it were a plan, because that is what future readers will need.

A late doc is still useful. It is better than no record at all, especially for systems that other teams will maintain.

## 95: How do you write a cost estimate for a cloud design?

List the main resources the design uses, such as compute, storage, network transfer, managed services, and logs. For each one, write the unit price, the expected volume, and the monthly total. Show the formula so reviewers can change the volume and see the new cost. Note any costs that depend on traffic patterns or data growth.

Round the numbers and say they are estimates. The goal is to show whether the design is in the right range, not to match the bill to the cent.

## 96: How do you handle a review that is bypassed?

If someone ships a change that should have had a doc, do not start a blame hunt. Ask for a short doc after the fact, and treat the review as a learning step. Then look at why the process was bypassed. Maybe the deadline was too tight, the template was too heavy, or the reviewers were hard to reach.

Fix the cause in the process, not only the person. If the process is too slow, people will skip it.

## 97: How do you handle a doc that is too long to read?

Put the summary and the decision at the top, so readers can stop early. Move long material such as data tables, benchmarks, and full schemas into appendices. Cut repeated text and examples that do not change the decision. Ask a reviewer who did not help write it to read it cold and tell you where they got lost.

Length is only a problem when the reader cannot find what they need.

## 98: How do you decide if a decision needs a formal doc at all?

Ask three questions. Is it hard to reverse? Does it affect more than one team? Would someone need to know the reasoning in a year? If the answer to any of these is yes, write a doc or an ADR. If all three are no, a short message in the team channel or a pull request description is usually enough.

When you are unsure, write a short doc. It costs less than a decision that nobody can explain later.

## 99: How do you write an ADR that is useful to a new hire two years later?

Write the context in full sentences that explain the constraints at the time, such as team size, budget, and load. Explain the options that were not chosen and why. Be clear about the consequences, including the costs the team accepted. Use the real names of systems, and link to the code and the incident reports that shaped the decision.

A new hire will not know what was true in the past. The ADR should give them enough background to judge whether the reasons still apply.

## 100: How do you deal with a reviewer who keeps asking for more detail with no end?

Ask what question the detail would answer and what decision it would change. If the answer is nothing, say so politely and propose that the open point becomes a follow-up task with an owner. If the reviewer keeps raising new points, set a limit on review rounds and ask them to name the one thing that would make them agree.

A design can be good enough to start, even if some details will be learned during the build. Say that clearly in the doc.

# Advanced Questions (101-150)

## 101: Scenario: a team wants to split a monolith. What must the design doc cover?

Start with the reason for the split and the problems it solves, such as deploy speed or team ownership. Then cover the boundaries: which modules move, which data they own, and how they talk to each other. A monolith split fails most often because of shared data, so the doc should say which tables move, which stay, and how joins are replaced.

Add a migration path that is incremental. Name the first service to extract, the traffic that moves first, and the criteria for stopping if the split causes more problems than it solves. Cover the operational side too: deploys, tracing across services, and on-call ownership.

## 102: Scenario: two RFCs propose conflicting designs for the same service. How do you resolve it?

First, stop treating it as a fight between two authors. Put both docs side by side, and list the goals each one tries to meet. Often the conflict is about different goals, not different technology. Ask a neutral owner, such as a staff engineer or an architecture group, to make the call on which goals come first.

If the goals are the same, run a short bake-off. Test the claims that matter most with a prototype or a load test. Write one decision record that explains the choice and records the rejected design, so the other author's work is not lost.

## 103: Scenario: an RFC has been stuck in review for three months. What do you do?

Find out why. Read the open comments and sort them into blocking and non-blocking. Often the doc is waiting for an answer that no one owns. Assign an owner to each open question with a date. Hold a single meeting to close the blocking items, and then mark the rest as follow-ups.

If someone is blocking without a clear reason, escalate to the person who owns the decision with a short summary. If the scope is too big, split the doc into smaller decisions, so each one can be approved on its own.

## 104: Scenario: a decision was made in a chat thread. How do you capture it?

Write a short decision record within a day or two. Include the question, the options, the decision, the people involved, and a link to the chat thread. Post the record in the team channel and ask the people in the thread to confirm it is accurate. Then add it to the decision log or the ADR folder.

Do not rely on the chat thread as the record. Chat threads are hard to search, and they get lost quickly.

## 105: Scenario: leadership asks to skip the design doc for a launch deadline. How do you respond?

Agree on the goal first, which is to launch on time with acceptable risk. Then propose the smallest doc that covers the risky parts: the data changes, the failure modes, the rollback plan, and the owner. This can often be done in a day. Be clear about what skipping the doc means in practice, such as no review of the data model or no plan for a bad deploy.

If leadership still wants to skip it, record the decision and the accepted risks in writing. That is not a refusal, but it makes the trade-off visible to everyone, and it protects the team if the launch goes badly.

## 106: Scenario: a team proposes a breaking change to a public API. What should the RFC include?

Start with the users affected, grouped by type, such as external partners, mobile apps on old versions, and internal teams. For each group, state the timeline, the support window, and what they need to do. Describe the new version and the old one, and explain how both will run during the transition.

Include how you will measure adoption of the new version, the criteria for removing the old one, and the communication plan. Name the people who will answer questions. A breaking change without a migration path is a support problem waiting to happen.

## 107: Scenario: a database migration needs dual writes. How do you document the plan?

Describe the phases: write to the old store, write to both, backfill, read from the new store, then stop writing to the old one. For each phase, explain what happens when one write fails, how you detect divergence, and how you repair it. Name the tool or job that compares the two stores and the rule for deciding they match.

Be explicit about the risks of dual writes. There is a window where the stores can disagree, and retries can create duplicates unless writes are idempotent. The doc should say how each write is made safe to retry.

## 108: Scenario: an auth system change needs a security review. What goes in the doc?

Describe the current flow and the new flow, with a diagram that shows each actor and each token or credential. List the assets being protected and the threats you considered, such as token theft, replay, and privilege escalation. Explain how tokens are issued, stored, rotated and revoked, and what the session lifetime is.

Include the migration plan for users and sessions, because the old and new systems often run together. Name the security reviewer in the doc, and list the specific questions you want them to answer.

## 109: Scenario: you need to decide between a managed service and self-hosting. How do you frame it?

Compare the total cost, not only the price. Include the engineer time to run the service, the on-call load, the upgrade work, the data export options, and the vendor lock-in. Write down what the team already knows how to run and what it would need to learn. Be specific about the volume and growth assumptions that the cost depends on.

Then state the point where the answer would change. For example, "if we pass ten terabytes of storage, self-hosting becomes cheaper". This turns a debate into a concrete question the team can check later.

## 110: Scenario: a team wants to rewrite a legacy system. How do you document a strangler fig approach?

Describe the legacy system and the parts that will move first. Put a routing layer or a proxy in front of the old system, and send small slices of traffic to the new code. Each slice should be something you can measure and roll back. Document the order of slices and the criteria for moving to the next one.

Be honest about the costs. The team runs two systems for a while, which means more operations work and more data sync. Also decide when the old code will be removed, because strangler projects often leave the old system running for years.

## 111: Scenario: an RFC covers a cross-team change with three owners. How do you split responsibilities?

Write a responsibility table with each piece of the change, the owning team, the people who will review it, and the date. Keep one person as the overall owner of the doc, even if three teams do the work. Each team should review the parts that touch their systems, and the doc should name the interfaces between the teams in detail.

Schedule one joint review after each team has commented. Dependencies between teams are where most cross-team projects get stuck, so put the handoff points in the doc early.

## 112: Scenario: how would you scale the RFC process to 100 engineers?

At this size, one shared review process will not work for every doc. Set tiers. Small changes use a lightweight doc and a single reviewer. Cross-team changes use the full RFC with a formal review window. Company-wide changes go to an architecture group that meets on a set schedule. Each tier has a clear owner and a clear deadline.

Keep the process visible. Publish an index of open RFCs and the decision log. Measure how long reviews take and act when a tier becomes a bottleneck. Expect to change the tiers as the company grows.

## 113: Scenario: how do open source projects like Rust and Python handle RFCs or PEPs?

Rust uses a public RFC repository. Anyone can open a proposal as a pull request, and a team member is assigned to shepherd it. There is a fixed comment period, then a final comment period, and then a team decision. Python uses PEPs (Python Enhancement Proposals), which have a status field, a clear author list, and a decision by the steering council or the core team for the larger ones.

Both projects keep the history in the repo and make the decision process public. The main lesson for a company is the clear stages and named decision owners, not the exact tooling.

## 114: Scenario: an event schema needs a breaking change. How do you version it?

First, decide whether the change can be made additive. Adding an optional field is usually safe, and removing or renaming a field is not. For a breaking change, publish a new version of the event, such as order.created.v2, and run both versions in parallel. Document the producers, the consumers, and the date when the old version stops.

Consumers need time to move. List each consumer, the owner, and their migration status. Add a schema registry check or a contract test so the producer cannot publish an incompatible change by accident.

## 115: Scenario: a GDPR deletion requirement hits a data pipeline. How do you design for it?

Map where personal data is stored: the main database, the event log, the analytics warehouse, backups, and any caches. For each store, write how a deletion request reaches it and how long the delete takes. Be honest about backups, which often cannot be edited and need a retention rule rather than an instant delete.

Design the pipeline so that deletion events flow through the same path as normal data, so no store is missed. Add a check that confirms the delete worked. The doc should name the legal owner and the proof you will keep for an audit.

## 116: Scenario: multi-region failover design. What do you define first?

Define the recovery targets before the design. Recovery time objective (RTO) is how long the service can be down. Recovery point objective (RPO) is how much data loss is acceptable. Without these two numbers, the team cannot judge whether the design is good enough, and the cost can grow without limit.

Then describe the failover trigger, who makes the call, how traffic moves, and how data replicates between regions. Be clear about which writes are safe during a failover and which can cause conflicts. Test the plan with a real drill and write the results into the doc.

## 117: Scenario: implementation drifted from the approved doc. What do you do?

First find out whether the drift was a good change or an accident. Talk to the engineer who made it and ask what they learned. If the change is better, update the doc, note the reason, and ask the reviewers to confirm. If it is worse, plan a fix and add it to the work queue with a date.

Either way, do not leave the doc saying something the system does not do. Add a short note in the doc about any difference that remains, so the next reader is not misled.

## 118: Scenario: how do you measure whether design docs are helping?

Pick a few signals and track them over time. Look at the number of incidents traced to decisions that had no doc, the number of decisions reversed within a year, the time from first draft to accepted decision, and the number of times people had to ask a question that the doc should have answered. Combine that with a short survey of the team.

Avoid vanity measures such as the number of docs. A team can write many docs and still make poor decisions. Use the results to change the template or the process, not to score people.

## 119: Scenario: a feature needs a gradual rollout. How do you document the ramp?

List each stage of the rollout with the percentage of users, the time at each stage, and the checks that must pass before moving on. Name the metrics to watch and the thresholds that stop the rollout. Give each stage an owner who can pause it.

Here is a simple example of how a ramp plan can be kept as code, so it lives next to the feature flag:

```js
const rollout = [
  { percent: 1, minutes: 60, stopIf: "error rate above 0.5 percent" },
  { percent: 10, minutes: 240, stopIf: "p99 latency up 20 percent" },
  { percent: 50, minutes: 1440, stopIf: "support tickets up 2x" },
  { percent: 100, minutes: 0, stopIf: null },
];

for (const stage of rollout) {
  console.log(
    `Ramp to ${stage.percent} percent, watch for: ${stage.stopIf ?? "nothing"}`,
  );
}
```

The doc should also say how to roll back at each stage, not only how to move forward.

## 120: Scenario: a pre-mortem for a design doc. How does it work?

A pre-mortem asks the team to imagine that the project has failed badly six months after launch, and then to write down the reasons. Each person writes their own list first, so quiet people are not drowned out. The lists are then grouped, and each cause gets a check: a test, a metric, a decision change, or an accepted risk.

Add the top causes to the risk section of the doc. This is one of the best ways to find failure modes that the authors were too close to see.

## 121: Scenario: a doc is used as a contract with an external vendor. What changes?

The doc now has legal and business weight, so its wording must be exact. Words like "should" and "will" can have different meanings in a contract. Separate the parts that bind the vendor, such as service levels and data handling, from the parts that describe the design. Get legal review before the doc is shared.

Keep the internal design doc and the vendor-facing summary separate. Internal docs contain trade-offs and rejected options that you do not want to share, and vendor summaries need only the agreed interface and commitments.

## 122: Scenario: an incident leads to a design change. How do you record it?

Link the incident report to the design change. Write a short ADR or design addendum that explains what failed, what the team learned, and what changed in the design. Include the trigger, the root cause, and the new safeguards, such as a timeout, a limit, or an alert. Note any remaining risks the team accepted.

This creates a path that a future engineer can follow from the code back to the failure that shaped it.

## 123: Scenario: a new hire needs to understand why the system is built this way. How do ADRs help?

A set of ADRs in version control gives the new hire a timeline of the main choices. They can read the decisions in order and see the constraints that shaped each one. Where an ADR has been superseded, the link to the newer one shows how the thinking changed.

Give new hires a reading list of the most important ADRs in their first week. This is faster than asking senior engineers to explain the same history again and again.

## 124: Scenario: an architecture review board exists. How do you avoid it becoming a bottleneck?

Give the board a narrow scope. It should handle decisions that are hard to reverse and that affect several teams, not every technical choice. Set a fixed meeting schedule and a maximum wait time for each review. Let teams make reversible decisions on their own, and ask them to record those in an ADR.

Publish the board's criteria so teams know what to bring to it. If the board is still slow, look at the queue. The fix is often fewer items or clearer owners, not more meetings.

## 125: Scenario: choosing a third-party library. How do you write the RFC?

Describe the problem and the current workaround, then the options, including building it yourself. For each library, cover the license, the maintenance status, the release history, the security record, the size of the community, and the cost of moving away later. Add a quick test of the library against your real workload, with the results in the doc.

Name the owner who will keep the dependency up to date. A library nobody updates becomes a security risk over time.

## 126: Scenario: a capacity plan for a traffic spike. What does the doc need?

Start with the expected peak. Use past traffic, the marketing plan, and the size of the event, and state the numbers and where they came from. Then show the load on each part of the system: front end, API, queue, and database. Find the first component that will fail, because that sets the limit.

Describe the scaling steps, the limits you will set, the load test that proves the numbers, and the plan for shedding load if the peak is higher than expected. Add a cost estimate for the extra capacity.

## 127: Scenario: a team wants to adopt event sourcing. What questions must the doc answer?

Start with the reason. Event sourcing helps with audit trails and rebuilding state, but it adds complexity. The doc should answer how events are named and versioned, how snapshots work, how long events are kept, and how the team will fix bad events. It should also explain how projections are rebuilt and how long that takes.

Cover the team side too. Event sourcing changes how engineers debug and test code, so the doc should name the training and the first use case where the team will learn the pattern.

## 128: Scenario: a design needs to cover retention and deletion of logs. What goes in?

List the log types, what each one contains, and who uses it. Some logs hold personal data or secrets, and those need shorter retention and stricter access. For each log type, write the retention period, the reason for it, and the way it gets deleted. Check that logs are not written with values that should never be stored, such as tokens or card numbers.

Name the person who approves exceptions, such as a longer retention for a legal case. Without that, the rules will be broken with good intentions.

## 129: Scenario: an ML feature needs a model rollout. What does the design cover?

Cover the model's inputs and outputs, the data used to train it, and how you will evaluate it against the current behavior. Describe the offline tests, the shadow run where the model runs without affecting users, and the online test that compares results. Set the metrics and the thresholds for each stage.

Also cover the fallback. If the model fails or drifts, what does the system do? A simple rule-based path is often the safe default, and the doc should say when to switch to it.

## 130: Scenario: a design depends on a service owned by another org that is not ready. What do you do?

Write the dependency in the doc and name its owner and the date it is expected. Then decide if you can build against a stub or a contract. A stub that follows the agreed interface lets your team move forward and test the rest of the design. Agree on the contract in writing with the other team and add a test that checks it.

Add a fallback plan for the case where the dependency is late. This could be a delayed launch, a reduced feature, or a temporary workaround. Put the decision on the schedule in the doc so it does not come as a surprise later.

## 131: Scenario: a doc from six months ago contradicts current code. How do you fix it?

Find out which one is right. The code is the truth about what runs, and the doc is the truth about why it was built that way, so both matter. Ask the owner whether the change was intended. If it was, update the doc or write a superseding ADR that explains the new decision. If it was not, file a bug or a task to bring the code back in line.

Then add a note to the old doc that points to the new state. Do not delete the history, because it still explains the old choice.

## 132: Scenario: a team wants to move from REST to GraphQL. What should the RFC answer?

Start with the problem that REST does not solve for the team, such as too many round trips from mobile clients. Then explain what GraphQL would change: the schema, the resolvers, the caching model, and how authorization is checked for each field. Cover the risks, including expensive queries, N+1 database calls, and the harder work of HTTP caching.

Give a plan for both APIs to run side by side, and name the clients that move first. Also state which problems GraphQL does not solve, so the team does not expect it to fix everything.

## 133: Scenario: a design doc for a cache layer. What are the key questions?

Ask what the cache stores, how big it will be, and how often the data changes. Decide how invalidation works: time to live, explicit delete on write, or a versioned key. Be clear about what happens when the cache is empty or down, because a cold cache can overload the database. Name the stale data your users can accept and for how long.

Describe how you will measure the hit rate and what it must reach to be worth the cost. A cache with a low hit rate adds complexity and gives little benefit.

## 134: Scenario: a design needs an SLO. How do you set and document it?

Start with what users care about, such as successful requests or fast page loads. Pick an indicator you can measure, such as the share of requests that succeed under 300 ms. Set a target, such as 99.9 percent over thirty days, and check that the target matches what the business can afford. Then add an error budget, which is the amount of failure allowed before the team slows down new changes.

Write down who reviews the SLO and how often. An SLO that nobody looks at does not help the team make decisions.

## 135: Scenario: a design for background jobs needs idempotency. How do you document it?

Explain that jobs can run more than once because of retries, timeouts, or worker crashes. For each job type, state what the job writes and how it avoids doing the same work twice. A common approach is an idempotency key stored with the result, so a repeat run sees the earlier result and stops.

Name the failure cases: a job that finishes but fails to record that it finished, a job that runs after the data changed, and a job that is stuck. Describe how each one is detected and handled.

## 136: Scenario: you must write a design for a feature with unclear requirements. What do you do?

Do not wait for perfect requirements. Write the problem as you understand it, list the assumptions in a clear section, and mark the points that need an answer from product or users. Build the design so the parts that depend on unclear requirements are isolated and easy to change. A thin slice or a prototype can show the real needs faster than another meeting.

Set a date to revisit the doc once the open questions are answered. Say in the doc which decisions are safe to make now and which should wait.

## 137: Scenario: a team proposes a microservice for one small function. How do you review it?

Ask what the service does that a library or a module inside an existing service could not. Count the costs: a new deploy pipeline, monitoring, on-call, a network hop, and a new failure mode. Ask who owns it and whether the team can support it. A small function that is called from many places may be worth a service, but one used by one team usually is not.

Suggest the simpler option first, and ask the author to explain why it is not enough. If the answer is about scaling, ask for the numbers.

## 138: Scenario: a design needs legal or compliance review. Where does that fit?

Bring legal or compliance in early, when the data flows and the retention rules are still being shaped. Give them a short summary of the data types, the regions, the sharing with other parties, and the retention periods. Ask them specific questions, not a general request to review the design.

Add their answers and any conditions to the doc. If they require a change, record it as a requirement with a reference to the rule that drives it.

## 139: Scenario: a team is distributed across regions with different languages. How do you write docs?

Write in short, plain sentences that translate well, and avoid slang and idioms. Define acronyms the first time they appear. Use a clear summary at the top that a reader can translate with a tool if needed. Keep the same terms for the same things throughout the doc, and add a glossary if the team uses many internal names.

Hold review times that work for each region, and let people comment in their own language if that makes the feedback better, as long as the owner can understand it.

## 140: Scenario: how do you handle AI-generated design doc drafts?

A generated draft can speed up the first pass, but the author still owns the content. Check every claim, number and API name against the real system, because generated text can sound confident and be wrong. Remove sections that were filled with generic text. Make sure the alternatives and trade-offs reflect real discussion, not made-up options.

Tell reviewers if a draft was generated, so they know what to check. The reviewers' job is to test the decision, not the prose.

## 141: Scenario: a design doc is so good that the team wants to reuse it as a template. What do you check?

Check that the doc is good because of its structure and not only because of its topic. Remove the details that belong only to that system, such as names, numbers and a specific database. Keep the section headings, the notes on what each section should answer, and the example of a good risk list or failure mode table.

Test the template on two or three new changes. If the authors struggle with a section, rewrite the note that explains it.

## 142: Scenario: how do you handle reversing a decision that was accepted and built?

Write a new decision record that explains the reversal. Include what changed in the world, what the old decision got right, what it got wrong, and the cost of changing it now. Plan the reversal as a project with its own doc, its own rollout, and its own rollback. Mark the old ADR as superseded and link to the new one.

Be honest about the sunk cost. The team should reverse a decision when the current design is worse, not because the first choice looks bad in hindsight.

## 143: Scenario: a decision has a long time horizon. How do you record assumptions that may expire?

List each assumption on its own line, with a date or condition that would make it false. For example, "we assume traffic stays under 5,000 requests per second until 2028" or "we assume the vendor keeps the current pricing through next year". Put these in a section that is easy to find, and set a review date that matches the earliest expiry.

When an assumption expires, the owner either confirms it or writes a new decision. This keeps old choices from quietly lasting past the point where they made sense.

## 144: Scenario: you are asked to review a doc outside your expertise. What do you do?

Say so at the start of your comment. Focus on the parts you can judge, such as clarity, missing sections, questions about the risks, and the logic of the goals and non-goals. Ask questions instead of making claims about the technology. Suggest the right expert to review the deep technical parts.

A good review from outside the field often finds the assumptions that experts stopped seeing. Do not pretend to know more than you do.

## 145: Scenario: a quick prototype turned into production code. How do you document the gap?

Write a short doc that describes what the prototype did, what it did not handle, and what was added before launch. List the gaps as explicit items with owners: missing tests, no retry logic, weak input checks, or no monitoring. Decide which gaps must be closed before launch and which are accepted for now with a date to fix them.

Prototypes that become production code are common. Naming the gap in writing makes sure it does not stay hidden.

## 146: Scenario: a design needs a performance budget. How do you write it?

Set limits for the things users feel and the things the system can afford. For a web page, that might be the time to first useful content, the bundle size, and the number of requests. For a backend, it might be the latency at a given percentile and the cost per request. Write the budget with the test that enforces it, such as a CI check or a load test.

Explain how the budget was chosen. A budget with no reason will be ignored when a deadline arrives, and the reason helps the team know when it is safe to relax the limit.

## 147: Scenario: how do you decide the right level of detail for a doc going to a non-technical audience?

Start with the question the audience must answer. A product manager may need the user impact, the timeline, the cost and the risk. An executive may need the business trade-off and the decision they are asked to make. Put that at the top, and keep the technical details in an appendix that engineers can read if they need to.

Test the doc on one person from that audience. If they cannot say what decision is being asked of them, the doc needs a clearer summary.

## 148: Scenario: a team keeps re-debating decisions already made. What is the fix?

Look for the cause. Often the decision was never written down clearly, or the people who debate it were not part of the original review. Make sure every accepted decision has an ADR or a decision record with the reasons, the alternatives, and the date. Link to it from the place where people discuss the topic, such as the team channel or the code.

If a person still wants to reopen a decision, ask them what new information they have. If there is new information, write a short proposal to supersede the old decision. If not, point to the record and move on.

## 149: Scenario: a doc proposes a tool that needs a new vendor contract. What goes in the doc?

Cover the business terms that affect the design: price, the pricing model, the volume limits, the data location, the exit terms, and the support levels. Explain how data leaves the vendor and how you would move to another tool if you had to. Note the lock-in and how you would reduce it, such as using open formats or an abstraction layer.

Add the security review, the legal review and the procurement steps, with owners and dates. A good technical choice can still fail at the contract stage, so the timeline should include it.

## 150: Scenario: what does a healthy design doc culture look like after two years?

Engineers write short docs for changes that need them and skip the rest without feeling guilty. Decisions are easy to find, and new hires use the ADR history to learn the system. Reviews end on time with a clear decision and a named owner. When a decision goes wrong, the team writes a new record instead of hiding it.

The docs are also kept alive. Owners update them after changes, and stale docs are marked as superseded. Leaders read the summaries and use them to make choices, and the team can point to the docs when someone asks why the system works the way it does.
