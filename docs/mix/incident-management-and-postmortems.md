# Incident Management and Postmortems Interview Questions and Answers

_Last updated: December 9, 2026_

150 incident management and postmortem interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced.

The answers are not tied to one tool. They describe common practice from site reliability engineering (SRE) and incident response teams, based on ideas from the Google SRE books and the Incident Command System used by emergency teams. Code examples use JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is an incident in software operations?](#1-what-is-an-incident-in-software-operations)
- [2: What is incident management?](#2-what-is-incident-management)
- [3: What is on-call?](#3-what-is-on-call)
- [4: How does an on-call rotation usually work?](#4-how-does-an-on-call-rotation-usually-work)
- [5: What is a severity level?](#5-what-is-a-severity-level)
- [6: What is the difference between SEV1 and SEV2?](#6-what-is-the-difference-between-sev1-and-sev2)
- [7: What is an incident commander?](#7-what-is-an-incident-commander)
- [8: What does the incident commander do and what do they not do?](#8-what-does-the-incident-commander-do-and-what-do-they-not-do)
- [9: What is a postmortem?](#9-what-is-a-postmortem)
- [10: What does blameless mean in a postmortem?](#10-what-does-blameless-mean-in-a-postmortem)
- [11: What is a root cause?](#11-what-is-a-root-cause)
- [12: What is root cause analysis?](#12-what-is-root-cause-analysis)
- [13: What is the 5 whys technique?](#13-what-is-the-5-whys-technique)
- [14: What is mitigation in incident response?](#14-what-is-mitigation-in-incident-response)
- [15: What is the difference between a mitigation and a fix?](#15-what-is-the-difference-between-a-mitigation-and-a-fix)
- [16: What is a runbook?](#16-what-is-a-runbook)
- [17: What should a good runbook include?](#17-what-should-a-good-runbook-include)
- [18: What is an SLI?](#18-what-is-an-sli)
- [19: What is an SLO?](#19-what-is-an-slo)
- [20: What is the difference between an SLA and an SLO?](#20-what-is-the-difference-between-an-sla-and-an-slo)
- [21: What is an error budget?](#21-what-is-an-error-budget)
- [22: What is an action item in a postmortem?](#22-what-is-an-action-item-in-a-postmortem)
- [23: What is the difference between an alert and a page?](#23-what-is-the-difference-between-an-alert-and-a-page)
- [24: What is a status page?](#24-what-is-a-status-page)
- [25: What is an incident channel or war room?](#25-what-is-an-incident-channel-or-war-room)
- [26: What is MTTD?](#26-what-is-mttd)
- [27: What is MTTR and what does the R stand for?](#27-what-is-mttr-and-what-does-the-r-stand-for)
- [28: What is an incident timeline?](#28-what-is-an-incident-timeline)
- [29: What is the difference between an outage and a degradation?](#29-what-is-the-difference-between-an-outage-and-a-degradation)
- [30: What is a false positive alert?](#30-what-is-a-false-positive-alert)
- [31: What is alert fatigue?](#31-what-is-alert-fatigue)
- [32: What is a bridge call?](#32-what-is-a-bridge-call)
- [33: What does the scribe do during an incident?](#33-what-does-the-scribe-do-during-an-incident)
- [34: What is an incident ticket?](#34-what-is-an-incident-ticket)
- [35: What is a rollback?](#35-what-is-a-rollback)
- [36: What is a kill switch?](#36-what-is-a-kill-switch)
- [37: What is a hotfix?](#37-what-is-a-hotfix)
- [38: What is the difference between a near miss and an incident?](#38-what-is-the-difference-between-a-near-miss-and-an-incident)
- [39: Why does an on-call engineer need a dashboard?](#39-why-does-an-on-call-engineer-need-a-dashboard)
- [40: What is chaos engineering?](#40-what-is-chaos-engineering)
- [41: What is a game day?](#41-what-is-a-game-day)
- [42: What is a health check?](#42-what-is-a-health-check)
- [43: What is a canary release?](#43-what-is-a-canary-release)
- [44: What is a change freeze?](#44-what-is-a-change-freeze)
- [45: What is the difference between monitoring and observability?](#45-what-is-the-difference-between-monitoring-and-observability)
- [46: What is a heartbeat alert?](#46-what-is-a-heartbeat-alert)
- [47: How would you write a simple health check endpoint in Node.js?](#47-how-would-you-write-a-simple-health-check-endpoint-in-nodejs)
- [48: What is escalation?](#48-what-is-escalation)
- [49: How do you calculate availability from request counts in Node.js?](#49-how-do-you-calculate-availability-from-request-counts-in-nodejs)
- [50: What is a customer impact statement?](#50-what-is-a-customer-impact-statement)

### Moderate Questions (51-100)

- [51: How do you pick a severity when you do not know the full impact yet?](#51-how-do-you-pick-a-severity-when-you-do-not-know-the-full-impact-yet)
- [52: How do you declare an incident?](#52-how-do-you-declare-an-incident)
- [53: What does the incident commander do in the first five minutes?](#53-what-does-the-incident-commander-do-in-the-first-five-minutes)
- [54: What roles should an incident response have?](#54-what-roles-should-an-incident-response-have)
- [55: How should the team communicate during an incident?](#55-how-should-the-team-communicate-during-an-incident)
- [56: How often should you send status updates?](#56-how-often-should-you-send-status-updates)
- [57: What should a status page update contain?](#57-what-should-a-status-page-update-contain)
- [58: How do you write a good incident timeline?](#58-how-do-you-write-a-good-incident-timeline)
- [59: How do you hand off an incident to another responder?](#59-how-do-you-hand-off-an-incident-to-another-responder)
- [60: When should you roll back and when should you roll forward?](#60-when-should-you-roll-back-and-when-should-you-roll-forward)
- [61: Should you mitigate first or debug first?](#61-should-you-mitigate-first-or-debug-first)
- [62: How do you write a runbook step that a tired engineer can follow at 3 AM?](#62-how-do-you-write-a-runbook-step-that-a-tired-engineer-can-follow-at-3-am)
- [63: How do you design an alert that is actionable?](#63-how-do-you-design-an-alert-that-is-actionable)
- [64: How do you calculate an error budget in Node.js?](#64-how-do-you-calculate-an-error-budget-in-nodejs)
- [65: What do you do when the error budget runs out?](#65-what-do-you-do-when-the-error-budget-runs-out)
- [66: How do you run a blameless postmortem meeting?](#66-how-do-you-run-a-blameless-postmortem-meeting)
- [67: How do you write action items that get done?](#67-how-do-you-write-action-items-that-get-done)
- [68: What is the difference between a root cause and a contributing factor?](#68-what-is-the-difference-between-a-root-cause-and-a-contributing-factor)
- [69: How do you use the 5 whys well, and where does it fail?](#69-how-do-you-use-the-5-whys-well-and-where-does-it-fail)
- [70: What is a fishbone diagram in incident analysis?](#70-what-is-a-fishbone-diagram-in-incident-analysis)
- [71: How do you handle an incident caused by a third-party provider?](#71-how-do-you-handle-an-incident-caused-by-a-third-party-provider)
- [72: How do you build a fair and sustainable on-call rotation?](#72-how-do-you-build-a-fair-and-sustainable-on-call-rotation)
- [73: What should an on-call handoff include?](#73-what-should-an-on-call-handoff-include)
- [74: How do you protect engineers from burnout on call?](#74-how-do-you-protect-engineers-from-burnout-on-call)
- [75: How do you measure incident management performance?](#75-how-do-you-measure-incident-management-performance)
- [76: How do you run a retrospective for a small incident versus a large one?](#76-how-do-you-run-a-retrospective-for-a-small-incident-versus-a-large-one)
- [77: How do you prevent a storm of duplicate alerts?](#77-how-do-you-prevent-a-storm-of-duplicate-alerts)
- [78: How do you communicate with customers after a data loss incident?](#78-how-do-you-communicate-with-customers-after-a-data-loss-incident)
- [79: How do you know when an incident is over?](#79-how-do-you-know-when-an-incident-is-over)
- [80: What is the difference between the resolved and monitoring states?](#80-what-is-the-difference-between-the-resolved-and-monitoring-states)
- [81: How is a security incident handled differently from an outage?](#81-how-is-a-security-incident-handled-differently-from-an-outage)
- [82: How do you protect evidence during an incident?](#82-how-do-you-protect-evidence-during-an-incident)
- [83: How do you use a feature flag to mitigate an incident?](#83-how-do-you-use-a-feature-flag-to-mitigate-an-incident)
- [84: How do you write a simple circuit breaker in Node.js?](#84-how-do-you-write-a-simple-circuit-breaker-in-nodejs)
- [85: How do retries make incidents worse, and how do you add backoff with jitter?](#85-how-do-retries-make-incidents-worse-and-how-do-you-add-backoff-with-jitter)
- [86: What is load shedding and when do you use it in an incident?](#86-what-is-load-shedding-and-when-do-you-use-it-in-an-incident)
- [87: What is graceful degradation in a checkout flow?](#87-what-is-graceful-degradation-in-a-checkout-flow)
- [88: How do you handle a noisy alert during an incident?](#88-how-do-you-handle-a-noisy-alert-during-an-incident)
- [89: How do you run a tabletop exercise?](#89-how-do-you-run-a-tabletop-exercise)
- [90: What should go into a public postmortem?](#90-what-should-go-into-a-public-postmortem)
- [91: How do you run a near miss review?](#91-how-do-you-run-a-near-miss-review)
- [92: How do you handle disagreement about the root cause in a postmortem?](#92-how-do-you-handle-disagreement-about-the-root-cause-in-a-postmortem)
- [93: How do you involve support and sales teams during an incident?](#93-how-do-you-involve-support-and-sales-teams-during-an-incident)
- [94: Should you deploy changes during an active incident?](#94-should-you-deploy-changes-during-an-active-incident)
- [95: How do you track postmortem action items across several teams?](#95-how-do-you-track-postmortem-action-items-across-several-teams)
- [96: What is a dependency map and why does it help during incidents?](#96-what-is-a-dependency-map-and-why-does-it-help-during-incidents)
- [97: How do you write an SLO for API latency in Node.js?](#97-how-do-you-write-an-slo-for-api-latency-in-nodejs)
- [98: How do you pick a good SLO target?](#98-how-do-you-pick-a-good-slo-target)
- [99: What is a burn rate and how do you use it?](#99-what-is-a-burn-rate-and-how-do-you-use-it)
- [100: How do you test that an on-call page reaches the right person?](#100-how-do-you-test-that-an-on-call-page-reaches-the-right-person)

### Advanced Questions (101-150)

- [101: How do you design a multi-window, multi-burn-rate alert?](#101-how-do-you-design-a-multi-window-multi-burn-rate-alert)
- [102: How do you run chaos experiments safely in production?](#102-how-do-you-run-chaos-experiments-safely-in-production)
- [103: How do you write a chaos experiment with a clear hypothesis?](#103-how-do-you-write-a-chaos-experiment-with-a-clear-hypothesis)
- [104: What are the risks of chaos engineering and how do you limit them?](#104-what-are-the-risks-of-chaos-engineering-and-how-do-you-limit-them)
- [105: How would you run a game day for a payment service?](#105-how-would-you-run-a-game-day-for-a-payment-service)
- [106: How do you find causes when there are many contributing factors?](#106-how-do-you-find-causes-when-there-are-many-contributing-factors)
- [107: What is the Swiss cheese model in incident analysis?](#107-what-is-the-swiss-cheese-model-in-incident-analysis)
- [108: How do you avoid hindsight bias in a postmortem?](#108-how-do-you-avoid-hindsight-bias-in-a-postmortem)
- [109: How does a cascading failure happen and how do you stop one?](#109-how-does-a-cascading-failure-happen-and-how-do-you-stop-one)
- [110: How do you stop a thundering herd when a cache entry expires?](#110-how-do-you-stop-a-thundering-herd-when-a-cache-entry-expires)
- [111: How should timeouts be set across layers so they work together?](#111-how-should-timeouts-be-set-across-layers-so-they-work-together)
- [112: What is a metastable failure and how do you recognize one?](#112-what-is-a-metastable-failure-and-how-do-you-recognize-one)
- [113: How do you use idempotency to handle partial failures?](#113-how-do-you-use-idempotency-to-handle-partial-failures)
- [114: How do you design a data repair runbook that is safe to run?](#114-how-do-you-design-a-data-repair-runbook-that-is-safe-to-run)
- [115: How do you analyze a capacity incident?](#115-how-do-you-analyze-a-capacity-incident)
- [116: How do you investigate a memory leak in a running Node.js service?](#116-how-do-you-investigate-a-memory-leak-in-a-running-nodejs-service)
- [117: How do you detect event loop blocking in production?](#117-how-do-you-detect-event-loop-blocking-in-production)
- [118: How do you keep request context across async calls for debugging?](#118-how-do-you-keep-request-context-across-async-calls-for-debugging)
- [119: How do you handle an incident caused by a bad config push?](#119-how-do-you-handle-an-incident-caused-by-a-bad-config-push)
- [120: How do you design a progressive delivery pipeline to limit blast radius?](#120-how-do-you-design-a-progressive-delivery-pipeline-to-limit-blast-radius)
- [121: How do you decide whether a customer-facing root cause analysis is needed?](#121-how-do-you-decide-whether-a-customer-facing-root-cause-analysis-is-needed)
- [122: How do you measure whether postmortem action items work?](#122-how-do-you-measure-whether-postmortem-action-items-work)
- [123: How do you build a culture where people report incidents early?](#123-how-do-you-build-a-culture-where-people-report-incidents-early)
- [124: How do you handle a breach with a regulatory notification deadline?](#124-how-do-you-handle-a-breach-with-a-regulatory-notification-deadline)
- [125: How do you run an incident for a multi-region outage?](#125-how-do-you-run-an-incident-for-a-multi-region-outage)
- [126: What are RTO and RPO and how do they shape incident response?](#126-what-are-rto-and-rpo-and-how-do-they-shape-incident-response)
- [127: How do you test a failover without causing an outage?](#127-how-do-you-test-a-failover-without-causing-an-outage)
- [128: Scenario: p99 latency jumps across the API right after a deploy. What do you do?](#128-scenario-p99-latency-jumps-across-the-api-right-after-a-deploy-what-do-you-do)
- [129: Scenario: the primary database is at 100 percent CPU and writes are slow. What now?](#129-scenario-the-primary-database-is-at-100-percent-cpu-and-writes-are-slow-what-now)
- [130: Scenario: an engineer accidentally deleted production data. What now?](#130-scenario-an-engineer-accidentally-deleted-production-data-what-now)
- [131: Scenario: a payment provider returns errors for 30 minutes. What do you tell customers?](#131-scenario-a-payment-provider-returns-errors-for-30-minutes-what-do-you-tell-customers)
- [132: Scenario: alerts fire for a service that nobody on the team owns. What do you do?](#132-scenario-alerts-fire-for-a-service-that-nobody-on-the-team-owns-what-do-you-do)
- [133: Scenario: two senior engineers disagree on the cause during a live incident. What do you do?](#133-scenario-two-senior-engineers-disagree-on-the-cause-during-a-live-incident-what-do-you-do)
- [134: Scenario: a postmortem has no action items, and the same incident happened again. What now?](#134-scenario-a-postmortem-has-no-action-items-and-the-same-incident-happened-again-what-now)
- [135: Scenario: a cron job floods a queue with duplicate messages. How do you handle it?](#135-scenario-a-cron-job-floods-a-queue-with-duplicate-messages-how-do-you-handle-it)
- [136: Scenario: a DNS TTL change caused a partial outage. What do you explain?](#136-scenario-a-dns-ttl-change-caused-a-partial-outage-what-do-you-explain)
- [137: Scenario: the team missed its SLO for the quarter, and the product team wants to ship features. What do you recommend?](#137-scenario-the-team-missed-its-slo-for-the-quarter-and-the-product-team-wants-to-ship-features-what-do-you-recommend)
- [138: How do you write an incident summary for executives?](#138-how-do-you-write-an-incident-summary-for-executives)
- [139: How do you handle an incident where the root cause is human error?](#139-how-do-you-handle-an-incident-where-the-root-cause-is-human-error)
- [140: How do you design an alert for queue lag in Node.js?](#140-how-do-you-design-an-alert-for-queue-lag-in-nodejs)
- [141: How do you set SLOs for a background job pipeline?](#141-how-do-you-set-slos-for-a-background-job-pipeline)
- [142: What is the "it fixed itself" incident and how should the team handle it?](#142-what-is-the-it-fixed-itself-incident-and-how-should-the-team-handle-it)
- [143: How do you stop a crash loop from a flaky health check?](#143-how-do-you-stop-a-crash-loop-from-a-flaky-health-check)
- [144: How do you shut down a Node.js service gracefully so a deploy does not cause errors?](#144-how-do-you-shut-down-a-nodejs-service-gracefully-so-a-deploy-does-not-cause-errors)
- [145: How do you run a postmortem for an incident you were part of?](#145-how-do-you-run-a-postmortem-for-an-incident-you-were-part-of)
- [146: How do you judge whether the incident process is working?](#146-how-do-you-judge-whether-the-incident-process-is-working)
- [147: How do you handle a case where dashboards are green but customers say the product is slow?](#147-how-do-you-handle-a-case-where-dashboards-are-green-but-customers-say-the-product-is-slow)
- [148: What would you set up in the first 90 days on a team with no incident process?](#148-what-would-you-set-up-in-the-first-90-days-on-a-team-with-no-incident-process)
- [149: What is toil and how does it relate to incident load?](#149-what-is-toil-and-how-does-it-relate-to-incident-load)
- [150: What do you do when the on-call engineer cannot be reached during a SEV1?](#150-what-do-you-do-when-the-on-call-engineer-cannot-be-reached-during-a-sev1)

---

# Easy Questions (1-50)

## 1: What is an incident in software operations?

An incident is an unplanned event that hurts users or the business, or puts them at risk. Examples are a checkout page that returns errors, data that stops syncing, or a login system that is down for a region. Teams usually decide what counts as an incident by writing down clear rules, such as "any error rate above 5 percent for 10 minutes".

## 2: What is incident management?

Incident management is the process a team follows from the moment a problem is noticed until service is back to normal and the team has learned from it. It covers detection, who responds, how people talk to each other, how the problem is fixed, and the follow-up work. A good process keeps the response calm and organized, so people do not guess or step on each other.

## 3: What is on-call?

On-call is a duty where an engineer must be ready to respond to alerts outside normal working hours or during their shift. The on-call person is the first responder for pages about the services they own. Most teams rotate the duty across a group so that no one is always on call.

## 4: How does an on-call rotation usually work?

A rotation is a schedule that moves the on-call duty from one engineer to the next, often every one or two weeks. Each shift has a primary responder and often a secondary who gets the page if the primary does not answer within a set time. Teams usually use a paging tool such as PagerDuty or Opsgenie to handle the schedule, escalation and notifications.

## 5: What is a severity level?

A severity level, often called a SEV, is a label that shows how big an incident is. Higher severity means more users are hurt and more people should be pulled in. Most teams use a small scale, such as SEV1 for a full outage and SEV4 for a minor issue, and they write down the criteria for each level.

## 6: What is the difference between SEV1 and SEV2?

A SEV1 is a critical incident, such as a full outage of a core product or a data breach, and it needs an immediate response from many people. A SEV2 is a major incident that hurts a large part of users or a key feature, but the service still works in some form. The main difference is the scale of impact and how fast the team must act, not how hard the bug is to fix.

## 7: What is an incident commander?

An incident commander, or IC, is the person who leads the response to an incident. The IC does not need to be the best engineer on the problem. Their job is to coordinate people, set priorities, make decisions when the team disagrees, and keep track of what is happening.

## 8: What does the incident commander do and what do they not do?

The IC decides who works on what, sets the goal (for example, "restore checkout first"), and asks for updates at regular intervals. The IC usually does not debug the problem in detail, because that would take their attention away from coordination. A good IC also decides when to hand off the role or end the incident.

## 9: What is a postmortem?

A postmortem is a written review of an incident. It describes what happened, the impact on users, the timeline of events, the root cause, what went well and what did not, and the action items that will reduce the chance of the same problem happening again. The goal is to learn and improve the system, not to find someone to blame.

## 10: What does blameless mean in a postmortem?

A blameless postmortem focuses on how the system and the process allowed the incident to happen, instead of on the person who made the mistake. People are expected to make mistakes, so the question is why the system made the mistake easy and the damage large. Blameless reviews encourage people to share the full story, because they do not fear punishment.

## 11: What is a root cause?

A root cause is the underlying condition that, if removed, would have prevented the incident or made it much less likely. It is not just the last thing that broke. For example, a bad deploy may be the trigger, but the root cause could be that the deploy had no automated test that would have caught the bug.

## 12: What is root cause analysis?

Root cause analysis (RCA) is the set of methods a team uses to find the underlying causes of an incident. It usually starts with the timeline of events, then looks for the factors that made the incident possible and the factors that made it worse. Most teams accept that a single incident can have more than one root cause.

## 13: What is the 5 whys technique?

The 5 whys is a simple method where you ask "why" repeatedly, usually about five times, to move from a symptom to a deeper cause. For example, the site was down, because the database ran out of connections, because a job opened connections without closing them, because the code had no test for connection leaks. The number five is a guide, not a rule, and you stop when you reach a cause the team can act on.

## 14: What is mitigation in incident response?

Mitigation is an action that reduces the impact of an incident right now, even if the real problem is not fixed yet. Examples are rolling back a deploy, turning off a feature with a flag, or adding more servers to handle load. The goal is to stop the user pain first, then find and fix the cause later.

## 15: What is the difference between a mitigation and a fix?

A mitigation makes the impact smaller or stops it quickly, often with a temporary or risky action. A fix removes the root cause so the same problem does not come back. For example, turning off a broken recommendation widget is a mitigation, and correcting the bug in the widget code and adding a test is the fix.

## 16: What is a runbook?

A runbook is a written guide that tells an engineer how to handle a known situation, such as an alert, a failed job or a failover step. It usually lists the symptoms, how to confirm the problem, the steps to take, and who to contact if the steps do not work. Good runbooks save time because the on-call person does not need to rebuild the knowledge from scratch.

## 17: What should a good runbook include?

A good runbook states its purpose and the alert or symptom it covers. It lists the exact commands or links to dashboards, gives clear steps in order, and says what success looks like. It also has a section for rollback or escalation and an owner, and it is reviewed after each incident where it was used.

## 18: What is an SLI?

A service level indicator (SLI) is a measurement of how well a service is working from the user's point of view. Common SLIs are the share of requests that succeed, the share of requests faster than a target, or the share of time a service is available. A good SLI is a ratio, such as good events divided by total events, so it is easy to compare over time.

## 19: What is an SLO?

A service level objective (SLO) is a target for an SLI over a period of time, such as "99.9 percent of requests succeed over 30 days". The SLO tells the team how reliable the service needs to be. It guides decisions about when to focus on reliability work and when to ship new features.

## 20: What is the difference between an SLA and an SLO?

An SLO is an internal target that the engineering team uses to make decisions. An SLA (service level agreement) is a contract with customers that says what happens, such as credits or refunds, if the service misses a target. The SLA is usually less strict than the internal SLO, so the team has room to react before the contract is broken.

## 21: What is an error budget?

An error budget is the amount of unreliability an SLO allows over a time period. If the SLO is 99.9 percent success, then the error budget is the remaining 0.1 percent of requests. Teams use it to balance speed and stability: while the budget is healthy, they can ship more changes, and when it runs low, they slow down and fix reliability.

## 22: What is an action item in a postmortem?

An action item is a specific task created from a postmortem to prevent a repeat of the incident or to reduce its impact. It should have one owner, a due date, and a way to check that it is done. Examples are adding an alert, writing a test, or changing a timeout value.

## 23: What is the difference between an alert and a page?

An alert is a signal from a monitoring system that something may be wrong, such as an error rate going above a threshold. A page is a notification that wakes up or interrupts a person right away, usually by phone or push message. Good teams page only for alerts that need a human to act now, and send other alerts to a ticket queue or a chat channel.

## 24: What is a status page?

A status page is a public or customer-facing web page that shows the current state of a service and any ongoing incidents. It tells users what is affected, what the team is doing, and when the next update will come. Status pages help reduce support tickets because customers can check the status themselves.

## 25: What is an incident channel or war room?

An incident channel is a dedicated chat room, often in Slack or Microsoft Teams, where the people working on an incident share updates and decisions. A war room can also mean a voice or video call for the same purpose. Using one place for communication keeps the history in one spot and makes it easy to write the timeline later.

## 26: What is MTTD?

MTTD stands for mean time to detect. It is the average time between when a problem starts and when the team notices it. A low MTTD usually comes from good alerts and dashboards, because the team finds out before users start to complain.

## 27: What is MTTR and what does the R stand for?

MTTR is mean time to recovery, and it is the average time from the start of an incident until service is back to normal for users. Some teams use the same letters for mean time to respond, mean time to repair or mean time to resolve, so it is a good idea to say which one you mean. MTTR is most useful when you track it by severity over several quarters.

## 28: What is an incident timeline?

An incident timeline is a list of key events in order, with the time of each event. It usually includes when the problem started, when it was detected, when people were paged, what actions were taken, and when service recovered. The timeline is one of the most important parts of a postmortem because it shows what the team knew and when.

## 29: What is the difference between an outage and a degradation?

An outage means a service or feature is completely unavailable to users. A degradation means the service still works but is slower, returns partial results, or fails for some users or regions. Both can be serious, but a degradation is often harder to spot because the dashboard may still show that the system is up.

## 30: What is a false positive alert?

A false positive is an alert that fires when there is no real problem that needs action. False positives waste time and make people ignore alerts. Teams reduce them by tuning thresholds, using longer evaluation windows, and alerting on user-facing symptoms instead of small internal signals.

## 31: What is alert fatigue?

Alert fatigue happens when on-call engineers receive so many alerts, especially false ones, that they start to ignore or slow down their response. It leads to missed incidents and burnout. The usual fix is to remove or merge noisy alerts and to keep pages for problems that need action.

## 32: What is a bridge call?

A bridge call is a shared voice or video call that the incident team joins to talk in real time. It is useful when the problem is complex or when people need to talk faster than they can type. Many teams record the key decisions in the incident channel too, so the written history is still complete.

## 33: What does the scribe do during an incident?

The scribe keeps a running log of what is happening, including key decisions, actions taken, and who is doing what. They also record times, so the timeline is accurate later. A scribe lets the IC and the engineers focus on solving the problem instead of writing notes.

## 34: What is an incident ticket?

An incident ticket is a record in a tracking tool such as Jira, Linear or ServiceNow that holds the details of one incident. It stores the severity, status, owner, impact, links to the channel and dashboards, and the postmortem. Having one record makes it easier to report on incidents and to follow up on actions.

## 35: What is a rollback?

A rollback is the act of returning a system to a previous, known good version, such as an older build of an app or an earlier database schema state that works with the old code. Rollbacks are one of the fastest mitigations when a recent change causes the problem. Not every change can be rolled back cleanly, for example when a database migration has already removed data.

## 36: What is a kill switch?

A kill switch is a feature flag or setting that lets the team turn off a feature quickly without a new deploy. It is useful during an incident because it can stop a broken feature in seconds. Good kill switches are tested ahead of time, so the team knows they work when they are needed.

## 37: What is a hotfix?

A hotfix is a small, urgent code change that is shipped outside the normal release schedule to fix a serious problem. Hotfixes should be as small as possible and go through a shorter review and test process, but they still need some checks. After a hotfix, the team usually merges the change back into the main development branch.

## 38: What is the difference between a near miss and an incident?

An incident is an event that already hurt users or the business. A near miss is an event that could have caused harm but did not, for example a bad config that was caught before it reached production. Teams often review near misses in the same way as incidents, because they show weak spots before a real outage happens.

## 39: Why does an on-call engineer need a dashboard?

A dashboard gives the on-call engineer a quick view of the health of the service, such as request rate, error rate, latency and saturation. It helps them confirm whether an alert is real and find where the problem starts. Good dashboards are built around user-facing symptoms and are linked from the alert and the runbook.

## 40: What is chaos engineering?

Chaos engineering is the practice of running controlled experiments that break parts of a system on purpose, such as killing a server or adding network delay. The goal is to find weak points before a real failure does. A chaos experiment starts with a clear hypothesis, such as "the service stays under 300 ms if the cache is down", and it has a way to stop quickly if things go wrong.

## 41: What is a game day?

A game day is a planned exercise where a team simulates an incident or a failure and practices its response. It may involve a fake outage, a chaos experiment, or a tabletop discussion. Game days show gaps in runbooks, alerts and communication before a real incident does.

## 42: What is a health check?

A health check is an endpoint or script that reports whether a service is able to handle requests. Load balancers and orchestrators use it to decide where to send traffic or when to restart an instance. A simple health check looks only at whether the process is alive, while a deeper one also checks important dependencies.

## 43: What is a canary release?

A canary release sends a new version of a service to a small share of users or servers first. The team watches error rates and latency for that group, and if the numbers look bad, they stop the rollout. Canaries limit how many users a bad change can hurt.

## 44: What is a change freeze?

A change freeze is a period when the team stops or limits new deploys and config changes, usually because of a busy sales event, a holiday, or a fragile state after an incident. It lowers the chance that a new change causes an incident at a bad time. Teams usually allow emergency fixes during a freeze with extra approval.

## 45: What is the difference between monitoring and observability?

Monitoring checks known signals against known thresholds, such as an error rate or CPU usage. Observability is the ability to ask new questions about a system from the data it produces, such as logs, metrics and traces, even for problems you did not expect. Monitoring tells you that something is wrong, and observability helps you understand why.

## 46: What is a heartbeat alert?

A heartbeat alert, sometimes called a dead man's switch, fires when an expected signal stops arriving. For example, a scheduled job sends a ping after each run, and if no ping arrives for two hours, an alert fires. It catches problems that a normal error alert would miss, such as a job that never starts.

## 47: How would you write a simple health check endpoint in Node.js?

You can build a basic health check with the built-in `http` module. The endpoint returns a 200 status when the process can serve requests and a 503 status when a required dependency is down. The example below checks a database with a short ping.

```javascript
import http from "node:http";

async function checkDatabase() {
  // Replace with a real ping, such as SELECT 1 on your database client.
  return true;
}

const server = http.createServer(async (req, res) => {
  if (req.url !== "/healthz") {
    res.writeHead(404).end();
    return;
  }

  const dbOk = await checkDatabase().catch(() => false);
  const status = dbOk ? 200 : 503;

  res.writeHead(status, { "Content-Type": "application/json" });
  res.end(JSON.stringify({ status: dbOk ? "ok" : "degraded", database: dbOk }));
});

server.listen(3000);
```

## 48: What is escalation?

Escalation is the process of passing an incident or alert to someone with more authority, skill or context when the current responder cannot solve it. Escalation paths are written in the on-call tool and in the runbook, so anyone knows who to call. A good rule is to escalate early, because asking for help late costs more time.

## 49: How do you calculate availability from request counts in Node.js?

Availability is usually the share of good requests out of all requests in a time window. You count the requests that succeeded and divide by the total. The example below shows the calculation for a 30-day window.

```javascript
function availability(goodRequests, totalRequests) {
  if (totalRequests === 0) {
    return 1; // No traffic, so no failed requests.
  }
  return goodRequests / totalRequests;
}

const ratio = availability(999_412, 1_000_000);
console.log(`${(ratio * 100).toFixed(3)} percent`); // 99.941 percent
```

## 50: What is a customer impact statement?

A customer impact statement is a short description of who was affected by an incident, how they were affected, and for how long. It includes the number or share of users, the features that failed, and any data loss. Support and leadership use it to answer questions, and the postmortem uses it to judge how serious the incident was.

# Moderate Questions (51-100)

## 51: How do you pick a severity when you do not know the full impact yet?

Pick the higher severity when you are unsure, then lower it later when you know more. Waiting for perfect facts wastes the first minutes of a response. Most teams write this rule in their process, so nobody feels bad about declaring a high severity that turns out smaller.

## 52: How do you declare an incident?

Anyone who sees a serious problem should be able to declare an incident with a simple, known step, such as a slash command in the chat tool or a button in the incident tool. The declaration creates the channel, the ticket and the paging for the right people. Making it easy to declare early is more useful than trying to avoid false alarms.

## 53: What does the incident commander do in the first five minutes?

The IC confirms the severity, names themselves as IC, and asks who is on the response team. They post a short summary of what is known, set the first goal (for example, "find out if payments are failing"), and assign a scribe and a communications owner. They also set a time for the next update, so people know when to expect news.

## 54: What roles should an incident response have?

Most teams use four roles: the incident commander who leads, the operations or technical lead who drives the fix, the communications lead who writes updates for customers and leaders, and the scribe who keeps the record. Small incidents may combine roles, but the IC should not also be the main debugger for a large one. Having clear roles stops people from doing the same work twice.

## 55: How should the team communicate during an incident?

Use one channel for the response, and keep it focused on facts, actions and decisions. Post short updates that say what is known, what is being done, and what is next, and avoid long debates in the main channel. Keep side discussions in a thread or a separate call, and bring the result back to the main channel.

## 56: How often should you send status updates?

Send updates on a fixed schedule that matches the severity, such as every 30 minutes for a SEV1 and every hour for a SEV2. Even if there is no new progress, send a short update that says the team is still working on it. Regular updates reduce the number of questions from leaders and customers, because they know when the next news will arrive.

## 57: What should a status page update contain?

A status page update should say what users see, which parts of the product are affected, and what the team is doing about it. It should avoid internal names, guesses about the cause, and technical words that customers do not understand. Each update should include the time it was written and when the next one is expected.

## 58: How do you write a good incident timeline?

Record each event with a time in one time zone, usually UTC, and say who did what and why. Include the first sign of trouble, the time of the first alert, the time people were paged, the decisions made, the mitigations, and the recovery. Write facts from the logs and the chat, not memory, and note any gaps where the time is unknown.

## 59: How do you hand off an incident to another responder?

A handoff should be done in person or on a call, not only by a chat message. The outgoing person gives a short summary: current status, what was tried, what is running, and what they think comes next. The new person repeats the summary back to confirm they understand it, and the IC records the handoff in the timeline.

## 60: When should you roll back and when should you roll forward?

Roll back when a recent change is the likely cause and the rollback is safe and fast. Roll forward, which means shipping a new fix, when the rollback is risky, such as after a data migration that cannot be reversed, or when the fix is small and clearly correct. In both cases, check the result with the same dashboards you used to find the problem.

## 61: Should you mitigate first or debug first?

In most cases, mitigate first, because the users are hurt now and the fix may take hours. Debugging can continue in parallel, but the team should not wait for a full explanation before taking a safe action. The exception is when the mitigation could cause more damage, such as deleting data, and then the team must understand the risk first.

## 62: How do you write a runbook step that a tired engineer can follow at 3 AM?

Write each step as one action with the exact command, dashboard link or button. Say what the output should look like, so the person knows if the step worked. Keep the steps short, put the most common fix at the top, and avoid long background text that is not needed during the response.

## 63: How do you design an alert that is actionable?

An actionable alert is tied to a user-facing symptom, has a clear threshold, and tells the responder what to do next. Link the alert to the dashboard and the runbook, and make sure someone can act on it right away. If the on-call engineer cannot do anything about it, the alert should go to a ticket queue instead of a pager.

## 64: How do you calculate an error budget in Node.js?

The error budget is the total number of allowed bad events in a window, which is the total events multiplied by the error share allowed by the SLO. You then subtract the bad events you already had to see how much budget is left. The code below shows a simple calculation for a 99.9 percent SLO over one month.

```javascript
function errorBudget({ sloTarget, totalRequests, failedRequests }) {
  const allowedFailures = totalRequests * (1 - sloTarget);
  const remaining = allowedFailures - failedRequests;
  const percentUsed = (failedRequests / allowedFailures) * 100;

  return {
    allowedFailures: Math.floor(allowedFailures),
    remaining: Math.floor(remaining),
    percentUsed: Number(percentUsed.toFixed(1)),
  };
}

console.log(
  errorBudget({
    sloTarget: 0.999,
    totalRequests: 10_000_000,
    failedRequests: 6_000,
  }),
);
// { allowedFailures: 10000, remaining: 4000, percentUsed: 60 }
```

## 65: What do you do when the error budget runs out?

When the budget is used up, the team usually stops risky changes and focuses on reliability work until the budget recovers. The rule is written before it is needed, and leaders agree on it ahead of time. Feature work can resume once the budget is healthy again or once leaders accept a documented exception.

## 66: How do you run a blameless postmortem meeting?

Start by saying that the goal is to learn, not to blame anyone, and then walk through the timeline with the people who were involved. Ask what they knew at each point and why the action made sense at the time. Keep the discussion on the system and the process, and end with a short list of action items and owners.

## 67: How do you write action items that get done?

Each action item should have one owner, a due date, a clear result, and a ticket in the team's normal backlog. Items that are vague, such as "improve monitoring", are rarely finished. Review open action items in a regular meeting, and close them only when the change is in production and tested.

## 68: What is the difference between a root cause and a contributing factor?

A root cause is a factor that, if fixed, would have prevented the incident. A contributing factor is something that made the incident worse or more likely, but would not have caused it alone. For example, a bad deploy is the trigger, the missing canary is a contributing factor, and the lack of automated checks may be the root cause.

## 69: How do you use the 5 whys well, and where does it fail?

Use the 5 whys with the facts from the timeline, and check each answer against evidence. It works well for a chain of simple events, but it can fail when there are many causes, because it tends to follow one path. Some teams combine it with other methods, such as listing all contributing factors and checking each one.

## 70: What is a fishbone diagram in incident analysis?

A fishbone diagram, also called an Ishikawa diagram, is a visual tool that lists possible causes under groups such as people, process, tools, code and environment. It helps the team look at many factors at once, instead of following a single chain. It is useful in a group meeting because everyone can add ideas to the same picture.

## 71: How do you handle an incident caused by a third-party provider?

Confirm the provider's status page and your own logs to see the exact impact. Tell customers clearly that the cause is outside your control, but do not blame the provider in a way that sounds careless. Add a fallback if you can, such as a second provider or a queue that retries later, and review the provider's terms and your service levels with them afterward.

## 72: How do you build a fair and sustainable on-call rotation?

Share the load across enough people so that each person is on call only a few times a quarter. Make sure the rotation includes people who know the services well, and give new engineers a shadow period first. Track the number of pages per shift, and give time off or other support after a heavy week.

## 73: What should an on-call handoff include?

A handoff note should list open incidents, alerts that fired recently, known flaky alerts, planned deploys or changes, and anything that needs a watch. It should also say who to contact for each service. The outgoing engineer and the incoming engineer should talk for a few minutes, so the important details are not lost in a note.

## 74: How do you protect engineers from burnout on call?

Keep the number of pages low by fixing noisy alerts and automating common steps. Give people time to recover after a bad night, such as a day off or a later start. Set a clear policy for compensation or time off, and let the team talk openly about how the rotation feels.

## 75: How do you measure incident management performance?

Common measures are the number of incidents by severity, time to detect, time to acknowledge, time to mitigate, and time to recover. Track the trend over several months, not one number, because a single bad month can mean little. Be careful with targets on these numbers, since teams can game them, for example by declaring fewer incidents.

## 76: How do you run a retrospective for a small incident versus a large one?

For a small incident, a short written review or a 20-minute meeting is often enough. For a large incident, run a full postmortem with the timeline, the contributing factors, a review meeting, and a published document. The size of the review should match the size of the impact, so the team does not spend days on a minor issue.

## 77: How do you prevent a storm of duplicate alerts?

Group related alerts into one incident by service or dependency, and suppress child alerts while the parent alert is firing. Set a short delay before paging, so brief spikes do not wake people. Many alerting tools support grouping, deduplication and routing rules, and these should be set up before a big outage happens.

## 78: How do you communicate with customers after a data loss incident?

Tell affected customers quickly what data was lost, when, and what they should do, even if the full cause is still unknown. Be clear and do not hide the impact or use soft words to describe it. Offer a path to recovery, such as a restore or a contact for help, and follow up when the root cause is known.

## 79: How do you know when an incident is over?

An incident is over when the service is back to normal for users, the monitoring shows stable numbers for a set period, and no mitigation is still running that needs watching. The IC then moves the incident to a resolved or monitoring state and schedules the postmortem. Teams often watch for about 30 minutes or more after a fix before they close the incident.

## 80: What is the difference between the resolved and monitoring states?

The monitoring state means the cause looks fixed or the mitigation is in place, but the team is still watching the system before it declares the incident over. The resolved state means the team is confident that users are back to normal and no more work is needed for the response. Using both states keeps the team honest about how sure it is.

## 81: How is a security incident handled differently from an outage?

A security incident needs the security team involved early, and the response must protect evidence, such as logs, memory and system images. Access to the affected systems may be restricted, and only certain people should talk about the incident outside the team. Legal and privacy teams may also need to be involved, especially if personal data is affected.

## 82: How do you protect evidence during an incident?

Take snapshots of logs, configuration and running state before you restart or change systems, if it is safe to do so. Record every command or change in the incident channel so the history is complete. Keep logs for the period of the incident, and make sure log retention is long enough for the postmortem.

## 83: How do you use a feature flag to mitigate an incident?

A feature flag lets you turn off the broken part of the code without a deploy. The application checks the flag at runtime and falls back to the old behavior or a safe default. The example below shows a simple check with a fallback.

```javascript
// flags is loaded from a config service or an environment variable.
const flags = {
  newRecommendations: process.env.FLAG_NEW_RECS === "on",
};

async function getRecommendations(userId) {
  if (!flags.newRecommendations) {
    return getPopularItems(); // Safe default during an incident.
  }
  try {
    return await getPersonalItems(userId);
  } catch (err) {
    console.error("personal items failed, using defaults", err);
    return getPopularItems();
  }
}

async function getPopularItems() {
  return ["item-1", "item-2"];
}

async function getPersonalItems(userId) {
  throw new Error(`not implemented for ${userId}`);
}
```

## 84: How do you write a simple circuit breaker in Node.js?

A circuit breaker stops calls to a failing dependency for a short time, so the failures do not pile up and slow the whole service. After a set number of errors, the breaker opens and calls fail fast. After a cooldown, it lets a trial call through, and it closes again if that call works.

```javascript
class CircuitBreaker {
  constructor(fn, { failureThreshold = 5, cooldownMs = 10_000 } = {}) {
    this.fn = fn;
    this.failureThreshold = failureThreshold;
    this.cooldownMs = cooldownMs;
    this.failures = 0;
    this.openedAt = null;
  }

  async call(...args) {
    if (this.openedAt && Date.now() - this.openedAt < this.cooldownMs) {
      throw new Error("circuit open, failing fast");
    }
    try {
      const result = await this.fn(...args);
      this.failures = 0;
      this.openedAt = null;
      return result;
    } catch (err) {
      this.failures += 1;
      if (this.failures >= this.failureThreshold) {
        this.openedAt = Date.now();
      }
      throw err;
    }
  }
}
```

## 85: How do retries make incidents worse, and how do you add backoff with jitter?

Retries from many clients at the same time can multiply the load on a service that is already struggling, which can turn a small problem into a full outage. Exponential backoff waits longer after each failure, and jitter adds randomness so clients do not retry at the same moment. The example below uses full jitter with a cap.

```javascript
async function withRetry(
  fn,
  { retries = 4, baseMs = 200, capMs = 5_000 } = {},
) {
  for (let attempt = 0; ; attempt += 1) {
    try {
      return await fn();
    } catch (err) {
      if (attempt >= retries) {
        throw err;
      }
      const exp = Math.min(capMs, baseMs * 2 ** attempt);
      const delay = Math.random() * exp; // full jitter
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
}
```

## 86: What is load shedding and when do you use it in an incident?

Load shedding means rejecting some requests on purpose so the rest can be served well. It is used when the system is over capacity and would otherwise fail for everyone. Good load shedding rejects low-priority work first, such as background syncs or anonymous traffic, and returns a clear error that tells clients to retry later.

## 87: What is graceful degradation in a checkout flow?

Graceful degradation means the system keeps its core function working when a non-essential part fails. For checkout, the payment and order steps are critical, but the product recommendations, reviews or loyalty points can be hidden or shown from cache. The team decides in advance which features are critical, so the response does not have to make that choice under pressure.

## 88: How do you handle a noisy alert during an incident?

Do not ignore it, but do not let it take over the response either. Decide if the alert is pointing at the real problem or a side effect, and if it is noise, mute it for a set time with a note in the channel. Then fix the alert after the incident, so it does not wake the next person.

## 89: How do you run a tabletop exercise?

A tabletop is a meeting where the team talks through a fake incident scenario step by step, without touching real systems. A facilitator gives the scenario, adds new facts over time, and asks people what they would do and who they would call. The team writes down the gaps in runbooks, tools and roles, and then turns them into action items.

## 90: What should go into a public postmortem?

A public postmortem usually includes a summary, the customer impact, the timeline at a high level, the cause in plain words, and the steps taken to prevent a repeat. It should not include private customer data, internal names that are not needed, or security details that could help an attacker. Legal and communications teams usually review it before it is shared.

## 91: How do you run a near miss review?

Treat the near miss like an incident but with a shorter review. Describe what almost happened, what stopped it, and what could have made it worse. Then decide if any action items would make the next near miss a non-event, such as adding a check in the pipeline or a warning in the tool.

## 92: How do you handle disagreement about the root cause in a postmortem?

Write down each view with the evidence behind it, and check which ones the logs or tests can confirm. If two views are still possible, you can record both, and make action items that help under either explanation. The IC or review lead decides when the document is final, and the team agrees to revisit it if new data shows up.

## 93: How do you involve support and sales teams during an incident?

Give support a short, approved message they can use with customers, and update it when the status changes. Tell sales and account managers which customers are most affected, so they can reach out with care. Ask support to share the common questions they receive, because those questions show the impact that the dashboards may miss.

## 94: Should you deploy changes during an active incident?

Avoid unrelated deploys during an incident, because they add noise and make it harder to see the cause. A deploy that is part of the mitigation or the fix is allowed, but the IC should approve it and it should be tracked in the timeline. A change freeze can make this rule clear for everyone.

## 95: How do you track postmortem action items across several teams?

Create a ticket in each owner's team backlog, and link it to the postmortem. Review the open items in a regular meeting that includes the leads of the affected teams. Keep a small dashboard of open and overdue items, so leaders can see if the follow-up is slipping.

## 96: What is a dependency map and why does it help during incidents?

A dependency map shows which services call which other services, and which data stores or third parties each one uses. During an incident, it helps the responder find the likely source of a problem and see what else may be affected. Teams often build it from service catalogs, traces and config files, and they keep it up to date.

## 97: How do you write an SLO for API latency in Node.js?

A latency SLO has two parts: a threshold, such as 300 ms, and a target share of requests that must meet it, such as 99 percent over 28 days. You count the requests that were faster than the threshold, then divide by the total. The example below shows the check for one window of requests.

```javascript
const LATENCY_THRESHOLD_MS = 300;
const SLO_TARGET = 0.99;

function latencySli(durationsMs) {
  const fast = durationsMs.filter((ms) => ms <= LATENCY_THRESHOLD_MS).length;
  const sli = durationsMs.length === 0 ? 1 : fast / durationsMs.length;
  return { sli, meetsSlo: sli >= SLO_TARGET };
}

console.log(latencySli([120, 250, 410, 90, 180]));
// { sli: 0.8, meetsSlo: false }
```

## 98: How do you pick a good SLO target?

Start from what users actually notice and what the business needs, not from the best number the system can reach. Look at the current performance over a few months, and set a target a bit below it so the team has room for normal failures. Review the target every few quarters, and make sure the team can measure it accurately.

## 99: What is a burn rate and how do you use it?

A burn rate is how fast the team is using up its error budget compared with the rate that would use it up exactly at the end of the window. A burn rate of 1 means the budget will last the whole period, and a burn rate of 10 means it will be gone in a tenth of that time. Teams use burn rate alerts to page for fast, serious drops in reliability and to ticket for slow ones.

## 100: How do you test that an on-call page reaches the right person?

Send a test page through the same path that real alerts use, and confirm the right person gets it on their phone within the expected time. Include the escalation step, so you know what happens if the primary does not answer. Repeat the test after any change to the schedule, the paging tool or the contact details.

# Advanced Questions (101-150)

## 101: How do you design a multi-window, multi-burn-rate alert?

A single threshold on error rate either fires too late for fast burns or fires too often for slow ones. A multi-window policy pairs a long window with a short one, for example a 1 hour window with a 5 minute window at a high burn rate to page, and a 6 hour window with a 30 minute window at a lower rate to ticket. The short window makes sure the problem is still happening, so the alert resets quickly after recovery. The exact numbers depend on the SLO period, so teams often copy the pattern from the Google SRE workbook and adjust it.

## 102: How do you run chaos experiments safely in production?

Start small, with a limited blast radius such as one instance, one zone or a small share of traffic. Define the steady state with SLIs before the test, set an abort condition that stops the experiment when a key metric crosses a line, and make sure the team is watching. Run the experiment only when the on-call team is ready, and avoid peak hours and change freezes.

## 103: How do you write a chaos experiment with a clear hypothesis?

A good experiment states a hypothesis, such as "if the recommendation service adds 500 ms of latency, the product page p95 stays under 800 ms". Then you inject the fault for a short time and compare the metrics to the steady state. The example below adds latency to a dependency call only when an environment flag is set.

```javascript
const CHAOS_ENABLED = process.env.CHAOS_LATENCY_MS !== undefined;
const CHAOS_LATENCY_MS = Number(process.env.CHAOS_LATENCY_MS ?? 0);
const CHAOS_RATE = Number(process.env.CHAOS_RATE ?? 0.05); // 5 percent of calls

function withLatencyChaos(fn) {
  return async (...args) => {
    if (CHAOS_ENABLED && Math.random() < CHAOS_RATE) {
      await new Promise((resolve) => setTimeout(resolve, CHAOS_LATENCY_MS));
    }
    return fn(...args);
  };
}

const getRecommendations = withLatencyChaos(async (userId) => {
  return ["item-1", "item-2", userId];
});
```

## 104: What are the risks of chaos engineering and how do you limit them?

The main risks are real customer impact, a fault that spreads wider than planned, and a team that loses trust in the practice after a bad test. You limit them with a small blast radius, a kill switch that stops the fault, clear owners, and a rollback plan. Start with tests in staging or a low-traffic region, and move to production only after the team has a record of safe experiments.

## 105: How would you run a game day for a payment service?

Pick a realistic failure, such as the payment provider returning timeouts for 20 minutes, and write the scenario down without telling the responders the details. Run the drill in a staging or controlled environment, and let the on-call team respond as if it were real. Afterward, compare what happened with the runbook, the alerts and the communication plan, and turn the gaps into action items.

## 106: How do you find causes when there are many contributing factors?

Build a timeline and list every factor that changed the outcome, not only the one that looks like the trigger. Group the factors by layer, such as process, code, infrastructure and people, and ask what would have stopped each one. The goal is to find a few actions that remove several factors at once, rather than to pick a single cause.

## 107: What is the Swiss cheese model in incident analysis?

The Swiss cheese model compares each safety layer to a slice of cheese with holes. An incident happens when the holes in several layers line up, so a failure gets through every defense. This model helps teams see that an incident is usually caused by several weak points, and that fixing any one layer reduces the chance of the same path happening again.

## 108: How do you avoid hindsight bias in a postmortem?

Hindsight bias makes past decisions look obvious once you know the outcome. To avoid it, rebuild what the responders knew at each moment, using the logs and the chat, and ask why the choice made sense then. Avoid phrases like "they should have known", and write the timeline in the order the team experienced it.

## 109: How does a cascading failure happen and how do you stop one?

A cascading failure starts when one component slows or fails and the callers respond in ways that add load, such as retries, longer queues or more connections. The extra load then pushes other components over their limits. You stop it with timeouts, retry limits with backoff, circuit breakers, load shedding and bulkheads that keep one part of the system from using all the shared resources.

## 110: How do you stop a thundering herd when a cache entry expires?

When a popular cache key expires, many requests can miss the cache at once and hit the database together. Request coalescing, also called single flight, lets only one request load the value while the others wait for the same promise. The example below shows the idea for one process.

```javascript
const inFlight = new Map();

async function getCached(key, loader) {
  if (inFlight.has(key)) {
    return inFlight.get(key);
  }
  const promise = loader(key).finally(() => {
    inFlight.delete(key);
  });
  inFlight.set(key, promise);
  return promise;
}

// Usage: 100 concurrent calls for the same key start one database query.
// const user = await getCached(`user:${id}`, (k) => db.loadUser(k));
```

This only protects one process, so you may also add a jittered expiry time to spread the refresh across time.

## 111: How should timeouts be set across layers so they work together?

Each call should have a timeout that is shorter than the timeout of the caller above it, so the outer call can give up and return a useful error. If the client waits 2 seconds, the service should give up on its database call before that, and the database driver should have its own limit. Deadline propagation passes the remaining time down the call chain, so inner calls do not wait longer than the user will. The example below uses the global `fetch` with `AbortSignal.timeout`.

```javascript
async function fetchInventory(itemId, { timeoutMs = 800 } = {}) {
  const res = await fetch(`https://inventory.internal/items/${itemId}`, {
    signal: AbortSignal.timeout(timeoutMs),
  });
  if (!res.ok) {
    throw new Error(`inventory returned ${res.status}`);
  }
  return res.json();
}
```

## 112: What is a metastable failure and how do you recognize one?

A metastable failure is a state where a system stays broken even after the original trigger is gone, because its own recovery behavior keeps the load high. A common case is a queue that fills up during an outage, so every request now times out, and the retries keep the queue full. You recognize it when the error rate stays high after the root trigger ends, and the fix is to drop or shed the extra work until the backlog clears.

## 113: How do you use idempotency to handle partial failures?

When a request might have run before the client saw a timeout, retrying it could charge a customer twice. An idempotency key lets the server recognize the repeated request and return the stored result instead of running it again. The example below stores the result under the key and reuses it.

```javascript
import { randomUUID } from "node:crypto";

const results = new Map(); // Use a database table with a unique key in production.

async function chargeOnce(idempotencyKey, amountCents, chargeFn) {
  if (results.has(idempotencyKey)) {
    return results.get(idempotencyKey);
  }
  const result = await chargeFn({ amountCents, ref: randomUUID() });
  results.set(idempotencyKey, result);
  return result;
}

// The client sends the same key on every retry of one purchase.
// await chargeOnce('order-8841', 4999, paymentProvider.charge);
```

In production, store the key and the result in the same transaction, and set an expiry window.

## 114: How do you design a data repair runbook that is safe to run?

A data repair should start with a backup or snapshot, a dry run that reports what would change, and a count of affected rows. Run it in batches with a pause between them, so the database and the team can watch the effect. Log every change with the old value, so you can roll back, and get a second person to approve the script before it runs.

## 115: How do you analyze a capacity incident?

Look at saturation signals such as CPU, memory, queue depth, connection pool use and disk I/O, and find which one hit its limit first. Compare the traffic pattern with the normal baseline, because a spike from a new client or a batch job can look like a bug. The fix may be short term, such as scaling out, and the long term fix may be a limit, a queue or a change to the code that uses the resource.

## 116: How do you investigate a memory leak in a running Node.js service?

Start by checking the heap trend in your metrics, and confirm that memory grows over time and does not drop after garbage collection. You can take a heap snapshot from a running process using `kill -USR2` if the service starts with `--heapsnapshot-signal=SIGUSR2`, then compare two snapshots in Chrome DevTools to find the objects that keep growing. Common causes are caches with no size limit, event listeners that are added but never removed, and closures that hold large objects.

## 117: How do you detect event loop blocking in production?

Event loop lag shows that synchronous work is blocking all requests in the process. The `perf_hooks` module can record the delay as a histogram, and you can export the high percentiles to your metrics system. The example below reports the p99 event loop delay every 10 seconds.

```javascript
import { monitorEventLoopDelay } from "node:perf_hooks";

const histogram = monitorEventLoopDelay({ resolution: 20 });
histogram.enable();

setInterval(() => {
  const p99Ms = histogram.percentile(99) / 1e6; // values are in nanoseconds
  console.log(
    JSON.stringify({ metric: "eventloop_p99_ms", value: p99Ms.toFixed(1) }),
  );
  histogram.reset();
}, 10_000);
```

A high value points to a CPU-heavy task, a large JSON parse or a regex that backtracks, and a CPU profile will show the function.

## 118: How do you keep request context across async calls for debugging?

Correlation IDs and user context must follow a request through every async call, or the logs cannot be joined during an incident. `AsyncLocalStorage` from `node:async_hooks` stores data for the current async chain without passing it through every function. The example below attaches a request ID to each log line.

```javascript
import { AsyncLocalStorage } from "node:async_hooks";
import { randomUUID } from "node:crypto";
import http from "node:http";

const requestContext = new AsyncLocalStorage();

function log(message, extra = {}) {
  const ctx = requestContext.getStore() ?? {};
  console.log(
    JSON.stringify({
      time: new Date().toISOString(),
      ...ctx,
      message,
      ...extra,
    }),
  );
}

http
  .createServer((req, res) => {
    const requestId = req.headers["x-request-id"] ?? randomUUID();
    requestContext.run({ requestId }, () => {
      log("request started", { path: req.url });
      res.end("ok");
    });
  })
  .listen(3000);
```

## 119: How do you handle an incident caused by a bad config push?

Config changes often skip the review and testing that code gets, so they need the same safeguards. Roll back the config to the last known good version, and make sure the config system keeps history. Going forward, validate the config against a schema before it is applied, and roll it out in stages with a health check at each step.

## 120: How do you design a progressive delivery pipeline to limit blast radius?

A progressive pipeline ships a change to one small group first, then to a larger group if the metrics stay healthy. Each stage has automated checks on error rate, latency and business signals, and it stops or rolls back when a check fails. Feature flags and per-region rollouts are common tools, and they let the team separate a deploy from a release to users.

## 121: How do you decide whether a customer-facing root cause analysis is needed?

Write a customer-facing report when the incident affected many customers, caused data loss, or broke a commitment in a contract. The report should explain the impact and the fix in plain language, and avoid details that create security risk. Legal and communications teams should review it, and the internal postmortem stays the detailed source.

## 122: How do you measure whether postmortem action items work?

Track whether the same type of incident happens again, how long the action items take to finish, and how many are still open after their due date. Look for patterns in the causes, such as many incidents caused by missing tests, and check if the action items for those causes reduced the count. Review these numbers in a quarterly meeting, so the process improves over time.

## 123: How do you build a culture where people report incidents early?

People report late when they fear blame, when reporting feels like extra work, or when they think the problem is too small. Leaders can reward early reports, thank people who declare incidents, and show that postmortems focus on the system. Making the declaration process fast and never punishing a false alarm helps a lot.

## 124: How do you handle a breach with a regulatory notification deadline?

Start the legal and privacy review as soon as you suspect personal data was exposed, because some laws set short deadlines. For example, the GDPR asks controllers to report a personal data breach to the supervisory authority within 72 hours after becoming aware of it, where feasible. Keep a clear record of when the team became aware, what was known, and what was done, since regulators often ask for this timeline.

## 125: How do you run an incident for a multi-region outage?

First decide whether to fail over to another region, and check the recovery time objective (RTO) and recovery point objective (RPO) that the business agreed on. Watch the DNS and traffic routing carefully, because caches and client retries can keep traffic in the failed region for a while. Coordinate the team by region, so each person knows which part of the system they own during the failover.

## 126: What are RTO and RPO and how do they shape incident response?

The recovery time objective (RTO) is the longest time the business accepts a service being down after a disaster. The recovery point objective (RPO) is the most data, measured in time, that the business accepts losing. They shape the response because a short RTO means you must fail over quickly, and a short RPO means you need frequent backups or replication.

## 127: How do you test a failover without causing an outage?

Run the failover on a schedule in a staging environment first, then in production during a low-traffic window with the team ready. Use a small share of traffic or one non-critical service for the first test, and measure the time to switch and any lost data. Record the results and compare them with the RTO and RPO, because an untested failover often fails when it is needed.

## 128: Scenario: p99 latency jumps across the API right after a deploy. What do you do?

Declare the incident if users are affected, and ask the IC to confirm the severity. Check whether the spike started at the time of the deploy, and roll back if the new version is the likely cause and the rollback is safe. While the rollback runs, look at the diff for changes to database queries, caching, timeouts or new dependencies, and check the traces for the slowest span.

## 129: Scenario: the primary database is at 100 percent CPU and writes are slow. What now?

First protect the database from more load, for example by turning off background jobs, reports and non-critical features with flags, and by shedding low-priority traffic. Check for slow queries, missing indexes, lock waits and a sudden change in the query pattern. Only after the load is under control should you consider a failover to a replica or a larger instance, and you should check the replication lag first.

## 130: Scenario: an engineer accidentally deleted production data. What now?

Stop any process that could delete more data, and tell the IC right away. Check the backups and point-in-time recovery options, and plan the restore on a copy first so you can check the result before you replace live data. Write down every step in the incident channel, then review why one command could delete that much data and add guardrails such as limited permissions and confirmation steps.

## 131: Scenario: a payment provider returns errors for 30 minutes. What do you tell customers?

Post a short status page update that says customers may see payment failures and that the team is working with the provider. Tell customers what they should do, such as retry later or use another payment method if you offer one. Do not guess the cause or promise a time you cannot control, and post an update when the payments work again, with a note about any orders that need a follow-up.

## 132: Scenario: alerts fire for a service that nobody on the team owns. What do you do?

Find out who owns it from the service catalog, the repository history or the deploy logs, and page that team if it is clear. If no one owns it, the IC should assign an owner for the incident, and the service should get a clear owner after the incident. Ownership gaps are a finding for the postmortem, because unowned services tend to have weak alerts and no runbook.

## 133: Scenario: two senior engineers disagree on the cause during a live incident. What do you do?

Ask each engineer to state the evidence behind their view, and decide what test would tell them apart. If the test is quick and safe, run it now. If the fix works for both views, apply the fix and keep the investigation open. The IC makes the final call on what to do next, and the disagreement goes into the postmortem as an open question if it is still not clear.

## 134: Scenario: a postmortem has no action items, and the same incident happened again. What now?

Reopen the postmortem, because the first review did not produce a useful fix. Ask why the earlier review did not lead to action, such as no owner, a vague goal, or pressure to close the review quickly. Write specific actions with owners and dates, and add a check in the review process so postmortems that end without action items get a second look.

## 135: Scenario: a cron job floods a queue with duplicate messages. How do you handle it?

Pause the cron job or the producer first to stop the flood, then drain or replay the queue with a plan that avoids double processing. Make sure the consumers are idempotent, so a duplicate message does not charge a customer or send an email twice. After the incident, fix the scheduler so it cannot start a second run while the first is still going, and add a lock or a unique job key.

## 136: Scenario: a DNS TTL change caused a partial outage. What do you explain?

Explain that clients and resolvers cache DNS answers for the old TTL, so some users kept using the old address after the change, while others got the new one. Show the timeline of the change, the TTL values, and the traffic on each address. In the postmortem, add a rule to lower the TTL well before a planned change and to test that both old and new targets work during the switch.

## 137: Scenario: the team missed its SLO for the quarter, and the product team wants to ship features. What do you recommend?

Show the error budget status and the incidents that used it, so the decision is based on data. Recommend a plan that focuses on the top causes of the lost budget, and allow only low-risk features while the budget recovers. Agree on the rule ahead of time with the product and engineering leads, and record the decision so it is clear why the team slowed down.

## 138: How do you write an incident summary for executives?

Keep it to a few lines: what happened, who was affected and for how long, what was done to recover, and what is being done to prevent a repeat. Use plain words and avoid internal names and technical terms. Give the numbers that matter to the business, such as lost orders or minutes of downtime, and say when the full postmortem will be ready.

## 139: How do you handle an incident where the root cause is human error?

Treat the human error as a symptom of the system, and ask why the system allowed it. A person who typed the wrong command was not given a safe way to check it, or the tool made the dangerous action too easy. The fix is usually a change in tooling, permissions, defaults or review steps, not a warning to be more careful.

## 140: How do you design an alert for queue lag in Node.js?

Queue depth alone can be misleading, because a large queue can be healthy if the consumers are fast. Alerting on the age of the oldest message is more direct, because it tells you how long users wait for work. The example below computes the oldest age from a list of message timestamps and reports if it crosses a limit.

```javascript
const MAX_AGE_SECONDS = 300;

function oldestMessageAge(messages, now = Date.now()) {
  if (messages.length === 0) {
    return 0;
  }
  const oldest = Math.min(...messages.map((m) => m.enqueuedAt));
  return Math.floor((now - oldest) / 1000);
}

function checkQueueLag(messages) {
  const ageSeconds = oldestMessageAge(messages);
  if (ageSeconds > MAX_AGE_SECONDS) {
    console.error(JSON.stringify({ alert: "queue_lag", ageSeconds }));
  }
  return ageSeconds;
}

console.log(checkQueueLag([{ enqueuedAt: Date.now() - 400_000 }]));
// 400
```

In a real system, the broker or the database gives you the oldest timestamp directly, so the code is only a sketch.

## 141: How do you set SLOs for a background job pipeline?

Background jobs do not have a request latency, so use freshness and completion as the SLIs. For example, "99 percent of orders are processed within 10 minutes of being placed" measures what the business cares about. Count a job as good when it finishes on time and bad when it fails or finishes late, and alert on the burn rate of that measure.

## 142: What is the "it fixed itself" incident and how should the team handle it?

It is an incident where the impact stops before the team finds the cause, often after a traffic spike ends or a cache refills. The team should not close it just because the graphs look normal. Record the timeline, check the logs for the cause, and decide if the problem can come back. If it can, the postmortem still needs an owner and action items.

## 143: How do you stop a crash loop from a flaky health check?

A health check that is too strict, too slow or tied to a flaky dependency can make a healthy service restart again and again. Separate liveness from readiness: liveness should only check that the process is not stuck, and readiness can check dependencies and remove the instance from traffic without restarting it. Also set a startup grace period, so slow boots are not killed too early.

## 144: How do you shut down a Node.js service gracefully so a deploy does not cause errors?

When the process receives SIGTERM, it should stop accepting new connections, finish the requests in progress, close the database connections, and then exit. A timer makes sure the process does not hang forever. The example below shows the pattern for an HTTP server.

```javascript
import http from "node:http";

const server = http.createServer((req, res) => {
  setTimeout(() => res.end("done"), 200); // Simulated slow request.
});

server.listen(3000);

function shutdown(signal) {
  console.log(`received ${signal}, closing`);
  server.close((err) => {
    // Close database pools and other resources here, then exit.
    process.exit(err ? 1 : 0);
  });

  // Force exit if requests do not finish in time.
  setTimeout(() => process.exit(1), 10_000).unref();
}

process.on("SIGTERM", () => shutdown("SIGTERM"));
process.on("SIGINT", () => shutdown("SIGINT"));
```

Without this, a rolling deploy can cut off requests that were in progress and produce a short spike of errors.

## 145: How do you run a postmortem for an incident you were part of?

Being involved is a conflict of interest, so ask a neutral person to facilitate the review if you can. Share your own decisions openly, including the ones you would now make differently, and explain the reasons you had at the time. The review works best when people see that their honesty is safe, so set that tone at the start.

## 146: How do you judge whether the incident process is working?

Look at the trend of incident counts, the time to detect and recover, how many postmortems are finished on time, and how many action items are closed. Ask the on-call engineers how the process feels in a short survey, since they feel the pain first. A healthy process shows fewer repeat incidents, quicker recovery and people who are willing to report problems early.

## 147: How do you handle a case where dashboards are green but customers say the product is slow?

Trust the customer reports, and check the metrics from the user's side, such as real user monitoring, synthetic checks from different regions, and client-side errors. Look for a segment that the averages hide, such as one region, one browser version or one large customer. The dashboards may be measuring the wrong thing, so update the SLI to match what users feel.

## 148: What would you set up in the first 90 days on a team with no incident process?

In the first month, learn the services and their owners, and set up a single channel and a simple severity scale. In the second month, write the runbooks for the top alerts, reduce the noisy pages, and start a rotation with a shadow period. In the third month, set SLOs for the main user journeys, run a game day, and hold the first postmortem review with a clear action item list.

## 149: What is toil and how does it relate to incident load?

Toil is manual, repetitive operational work that does not add lasting value, such as restarting a service by hand or copying data between systems. High toil leaves little time for fixing the cause of incidents, so the same problems keep coming back. Teams track the share of time spent on toil and set a goal to automate the most common tasks from runbooks.

## 150: What do you do when the on-call engineer cannot be reached during a SEV1?

Use the escalation path in the paging tool, and try the secondary and then the manager or team lead. Start the incident response anyway if the impact is serious, because waiting for one person can add a long delay. Record each attempt to reach people in the timeline, and review the escalation policy in the postmortem, because a missed page is a process gap.
