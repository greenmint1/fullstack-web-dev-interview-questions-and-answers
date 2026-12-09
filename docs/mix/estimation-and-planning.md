# Estimation and Planning Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions about estimating software work and planning delivery: 50 easy, 50 moderate and 50 advanced. The answers describe common practice in agile teams and general project planning, so they do not depend on one tool or version. Where a code example helps, it is written in JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the difference between an estimate and a commitment?](#1-what-is-the-difference-between-an-estimate-and-a-commitment)
- [2: What is a story point?](#2-what-is-a-story-point)
- [3: How are story points different from hours?](#3-how-are-story-points-different-from-hours)
- [4: What is velocity in agile planning?](#4-what-is-velocity-in-agile-planning)
- [5: What is planning poker and how does it work?](#5-what-is-planning-poker-and-how-does-it-work)
- [6: Why do teams use the Fibonacci sequence for story points?](#6-why-do-teams-use-the-fibonacci-sequence-for-story-points)
- [7: What is a user story?](#7-what-is-a-user-story)
- [8: What does it mean to break down work into tasks?](#8-what-does-it-mean-to-break-down-work-into-tasks)
- [9: What is a spike?](#9-what-is-a-spike)
- [10: What is a sprint and how does it affect planning?](#10-what-is-a-sprint-and-how-does-it-affect-planning)
- [11: What is a backlog and who owns it?](#11-what-is-a-backlog-and-who-owns-it)
- [12: What is a roadmap and how is it different from a plan?](#12-what-is-a-roadmap-and-how-is-it-different-from-a-plan)
- [13: What is the cone of uncertainty?](#13-what-is-the-cone-of-uncertainty)
- [14: What is a buffer in project planning?](#14-what-is-a-buffer-in-project-planning)
- [15: What is a dependency and why does it matter for estimates?](#15-what-is-a-dependency-and-why-does-it-matter-for-estimates)
- [16: What is the difference between effort and duration?](#16-what-is-the-difference-between-effort-and-duration)
- [17: What is an ideal day?](#17-what-is-an-ideal-day)
- [18: What is a T-shirt size estimate?](#18-what-is-a-t-shirt-size-estimate)
- [19: What is relative estimation?](#19-what-is-relative-estimation)
- [20: What is a definition of done and how does it affect estimates?](#20-what-is-a-definition-of-done-and-how-does-it-affect-estimates)
- [21: What is an acceptance criterion?](#21-what-is-an-acceptance-criterion)
- [22: What is scope creep?](#22-what-is-scope-creep)
- [23: What is a milestone?](#23-what-is-a-milestone)
- [24: What is a burndown chart?](#24-what-is-a-burndown-chart)
- [25: What is a burnup chart?](#25-what-is-a-burnup-chart)
- [26: What is the difference between a deadline and a target date?](#26-what-is-the-difference-between-a-deadline-and-a-target-date)
- [27: What is a Gantt chart?](#27-what-is-a-gantt-chart)
- [28: What is a work in progress limit?](#28-what-is-a-work-in-progress-limit)
- [29: What is a time box?](#29-what-is-a-time-box)
- [30: What is a retrospective and how does it help estimation?](#30-what-is-a-retrospective-and-how-does-it-help-estimation)
- [31: What is anchoring bias in estimation?](#31-what-is-anchoring-bias-in-estimation)
- [32: What is the planning fallacy?](#32-what-is-the-planning-fallacy)
- [33: What is a risk register?](#33-what-is-a-risk-register)
- [34: What is a placeholder estimate?](#34-what-is-a-placeholder-estimate)
- [35: What is the daily stand-up and how does it help planning?](#35-what-is-the-daily-stand-up-and-how-does-it-help-planning)
- [36: What is a Kanban board and how does it help flow?](#36-what-is-a-kanban-board-and-how-does-it-help-flow)
- [37: What is a release plan?](#37-what-is-a-release-plan)
- [38: What is the difference between a commitment and a forecast?](#38-what-is-the-difference-between-a-commitment-and-a-forecast)
- [39: What is a story split?](#39-what-is-a-story-split)
- [40: What is an epic?](#40-what-is-an-epic)
- [41: What is a technical task and when should it be on the backlog?](#41-what-is-a-technical-task-and-when-should-it-be-on-the-backlog)
- [42: What is a bug estimate and should bugs get points?](#42-what-is-a-bug-estimate-and-should-bugs-get-points)
- [43: Who is responsible for estimates in a team?](#43-who-is-responsible-for-estimates-in-a-team)
- [44: What is a sprint goal?](#44-what-is-a-sprint-goal)
- [45: What is capacity planning?](#45-what-is-capacity-planning)
- [46: What is a rough estimate and how is it different from a detailed estimate?](#46-what-is-a-rough-estimate-and-how-is-it-different-from-a-detailed-estimate)
- [47: What does MoSCoW mean in planning?](#47-what-does-moscow-mean-in-planning)
- [48: What is a sprint review?](#48-what-is-a-sprint-review)
- [49: What is a sprint backlog?](#49-what-is-a-sprint-backlog)
- [50: How do you say no to a deadline that is not realistic?](#50-how-do-you-say-no-to-a-deadline-that-is-not-realistic)

### Moderate Questions (51-100)

- [51: How do you estimate a story that nobody on the team understands yet?](#51-how-do-you-estimate-a-story-that-nobody-on-the-team-understands-yet)
- [52: How do you turn story points into a delivery date?](#52-how-do-you-turn-story-points-into-a-delivery-date)
- [53: Why is an average velocity over several sprints better than the last sprint?](#53-why-is-an-average-velocity-over-several-sprints-better-than-the-last-sprint)
- [54: How do you plan the first sprints for a new team with no velocity history?](#54-how-do-you-plan-the-first-sprints-for-a-new-team-with-no-velocity-history)
- [55: How do you run planning poker with a remote team?](#55-how-do-you-run-planning-poker-with-a-remote-team)
- [56: What do you do when planning poker results are far apart?](#56-what-do-you-do-when-planning-poker-results-are-far-apart)
- [57: How do you split a large story into smaller ones?](#57-how-do-you-split-a-large-story-into-smaller-ones)
- [58: What is the PERT estimate and how do you calculate it?](#58-what-is-the-pert-estimate-and-how-do-you-calculate-it)
- [59: How do you estimate a bug when you do not know the cause yet?](#59-how-do-you-estimate-a-bug-when-you-do-not-know-the-cause-yet)
- [60: How do you estimate work that depends on another team?](#60-how-do-you-estimate-work-that-depends-on-another-team)
- [61: How do you add a buffer to a schedule without hiding it?](#61-how-do-you-add-a-buffer-to-a-schedule-without-hiding-it)
- [62: What is a risk-adjusted estimate and how do you build one?](#62-what-is-a-risk-adjusted-estimate-and-how-do-you-build-one)
- [63: How do you estimate a data migration project?](#63-how-do-you-estimate-a-data-migration-project)
- [64: How do you plan for support work and interruptions?](#64-how-do-you-plan-for-support-work-and-interruptions)
- [65: How do you plan a sprint when team members are on holiday?](#65-how-do-you-plan-a-sprint-when-team-members-are-on-holiday)
- [66: How do you map dependencies between teams?](#66-how-do-you-map-dependencies-between-teams)
- [67: How do you build a roadmap that is not just a list of promises?](#67-how-do-you-build-a-roadmap-that-is-not-just-a-list-of-promises)
- [68: How do you explain a range estimate to a product manager?](#68-how-do-you-explain-a-range-estimate-to-a-product-manager)
- [69: How do you choose between fixed scope and fixed date?](#69-how-do-you-choose-between-fixed-scope-and-fixed-date)
- [70: How do you use a spike to reduce uncertainty?](#70-how-do-you-use-a-spike-to-reduce-uncertainty)
- [71: How do you track progress against a plan without micromanaging?](#71-how-do-you-track-progress-against-a-plan-without-micromanaging)
- [72: How do you decide when to stop estimating and start building?](#72-how-do-you-decide-when-to-stop-estimating-and-start-building)
- [73: How do you respond to a stakeholder who wants one exact date?](#73-how-do-you-respond-to-a-stakeholder-who-wants-one-exact-date)
- [74: What is the difference between a sprint commitment and a sprint goal?](#74-what-is-the-difference-between-a-sprint-commitment-and-a-sprint-goal)
- [75: How do you estimate testing and QA work?](#75-how-do-you-estimate-testing-and-qa-work)
- [76: How do you estimate refactoring work?](#76-how-do-you-estimate-refactoring-work)
- [77: How do you include code review time in an estimate?](#77-how-do-you-include-code-review-time-in-an-estimate)
- [78: How do you estimate a feature that needs design, backend and frontend work?](#78-how-do-you-estimate-a-feature-that-needs-design-backend-and-frontend-work)
- [79: How does the planning fallacy show up in a sprint?](#79-how-does-the-planning-fallacy-show-up-in-a-sprint)
- [80: How do you track how accurate your estimates are over time?](#80-how-do-you-track-how-accurate-your-estimates-are-over-time)
- [81: What is a reference class forecast?](#81-what-is-a-reference-class-forecast)
- [82: How do you estimate work on a team with mixed skill levels?](#82-how-do-you-estimate-work-on-a-team-with-mixed-skill-levels)
- [83: Which metrics help a team improve its estimates?](#83-which-metrics-help-a-team-improve-its-estimates)
- [84: What is cycle time and how is it used for planning?](#84-what-is-cycle-time-and-how-is-it-used-for-planning)
- [85: What is throughput and how can it replace story points?](#85-what-is-throughput-and-how-can-it-replace-story-points)
- [86: How do you handle a deadline set by an executive?](#86-how-do-you-handle-a-deadline-set-by-an-executive)
- [87: How do you replan when a sprint goes off track in the middle?](#87-how-do-you-replan-when-a-sprint-goes-off-track-in-the-middle)
- [88: How do you handle scope creep that comes in the middle of a sprint?](#88-how-do-you-handle-scope-creep-that-comes-in-the-middle-of-a-sprint)
- [89: When do you use a formal change request process?](#89-when-do-you-use-a-formal-change-request-process)
- [90: How do you estimate non-functional work like security fixes or performance work?](#90-how-do-you-estimate-non-functional-work-like-security-fixes-or-performance-work)
- [91: How does on-call duty affect sprint capacity?](#91-how-does-on-call-duty-affect-sprint-capacity)
- [92: How do you estimate an integration with a third-party API?](#92-how-do-you-estimate-an-integration-with-a-third-party-api)
- [93: How do you estimate work that depends on a vendor's response?](#93-how-do-you-estimate-work-that-depends-on-a-vendors-response)
- [94: How do you use a dependency map to find the critical path?](#94-how-do-you-use-a-dependency-map-to-find-the-critical-path)
- [95: What is the critical path and how do you find it?](#95-what-is-the-critical-path-and-how-do-you-find-it)
- [96: How do you plan a release with a feature freeze?](#96-how-do-you-plan-a-release-with-a-feature-freeze)
- [97: How do you decide what to cut when a release is at risk?](#97-how-do-you-decide-what-to-cut-when-a-release-is-at-risk)
- [98: How do you estimate work when requirements change every week?](#98-how-do-you-estimate-work-when-requirements-change-every-week)
- [99: How should a team re-estimate a backlog item that was estimated months ago?](#99-how-should-a-team-re-estimate-a-backlog-item-that-was-estimated-months-ago)
- [100: How do you plan work for a team that is split across several projects?](#100-how-do-you-plan-work-for-a-team-that-is-split-across-several-projects)

### Advanced Questions (101-150)

- [101: How does a Monte Carlo forecast work for software delivery?](#101-how-does-a-monte-carlo-forecast-work-for-software-delivery)
- [102: Show a simple Monte Carlo forecast for how many weeks a backlog will take.](#102-show-a-simple-monte-carlo-forecast-for-how-many-weeks-a-backlog-will-take)
- [103: What are the limits of Monte Carlo forecasting?](#103-what-are-the-limits-of-monte-carlo-forecasting)
- [104: How do you choose the sample window for a Monte Carlo forecast?](#104-how-do-you-choose-the-sample-window-for-a-monte-carlo-forecast)
- [105: How do you model dependencies and risks in a Monte Carlo simulation?](#105-how-do-you-model-dependencies-and-risks-in-a-monte-carlo-simulation)
- [106: What is the difference between NoEstimates and a team that only estimates a little?](#106-what-is-the-difference-between-noestimates-and-a-team-that-only-estimates-a-little)
- [107: What are the main arguments for NoEstimates?](#107-what-are-the-main-arguments-for-noestimates)
- [108: What are the main arguments against NoEstimates?](#108-what-are-the-main-arguments-against-noestimates)
- [109: How do you move a team toward NoEstimates safely?](#109-how-do-you-move-a-team-toward-noestimates-safely)
- [110: How do you present a forecast to executives who want certainty?](#110-how-do-you-present-a-forecast-to-executives-who-want-certainty)
- [111: How should you handle a missed deadline that was a commitment?](#111-how-should-you-handle-a-missed-deadline-that-was-a-commitment)
- [112: How do you recover a project that has already missed several dates?](#112-how-do-you-recover-a-project-that-has-already-missed-several-dates)
- [113: Should you add people to a late project?](#113-should-you-add-people-to-a-late-project)
- [114: What are scenarios in planning and how do you build them?](#114-what-are-scenarios-in-planning-and-how-do-you-build-them)
- [115: How do you use scenario planning to decide what to build first?](#115-how-do-you-use-scenario-planning-to-decide-what-to-build-first)
- [116: What is the difference between a P50 and a P85 date?](#116-what-is-the-difference-between-a-p50-and-a-p85-date)
- [117: How do you handle estimates that are used for budgeting?](#117-how-do-you-handle-estimates-that-are-used-for-budgeting)
- [118: What is the difference between a contingency and a management reserve?](#118-what-is-the-difference-between-a-contingency-and-a-management-reserve)
- [119: How do you design a planning process for a large program with many teams?](#119-how-do-you-design-a-planning-process-for-a-large-program-with-many-teams)
- [120: What is the big room planning method?](#120-what-is-the-big-room-planning-method)
- [121: How do you estimate and plan work with an uncertain scope in a fixed-price contract?](#121-how-do-you-estimate-and-plan-work-with-an-uncertain-scope-in-a-fixed-price-contract)
- [122: How do you plan for technical debt in a roadmap?](#122-how-do-you-plan-for-technical-debt-in-a-roadmap)
- [123: How do you estimate a rewrite of a legacy system?](#123-how-do-you-estimate-a-rewrite-of-a-legacy-system)
- [124: How do you use a risk burndown chart?](#124-how-do-you-use-a-risk-burndown-chart)
- [125: How do you estimate the value of a feature and not only its cost?](#125-how-do-you-estimate-the-value-of-a-feature-and-not-only-its-cost)
- [126: What is weighted shortest job first?](#126-what-is-weighted-shortest-job-first)
- [127: Explain cost of delay and how it affects planning.](#127-explain-cost-of-delay-and-how-it-affects-planning)
- [128: How do you deal with optimism in estimates coming from senior leaders?](#128-how-do-you-deal-with-optimism-in-estimates-coming-from-senior-leaders)
- [129: How do you estimate work when the team is not yet stable?](#129-how-do-you-estimate-work-when-the-team-is-not-yet-stable)
- [130: How do you estimate a project with many unknown unknowns?](#130-how-do-you-estimate-a-project-with-many-unknown-unknowns)
- [131: How do you handle estimation in a team that uses both Scrum and Kanban?](#131-how-do-you-handle-estimation-in-a-team-that-uses-both-scrum-and-kanban)
- [132: What are the risks of tying developer bonuses to velocity?](#132-what-are-the-risks-of-tying-developer-bonuses-to-velocity)
- [133: How do you use the Goodhart's law idea in planning?](#133-how-do-you-use-the-goodharts-law-idea-in-planning)
- [134: How do you estimate and plan for a migration to a new cloud platform?](#134-how-do-you-estimate-and-plan-for-a-migration-to-a-new-cloud-platform)
- [135: How do you plan an on-call and incident response change as part of a project?](#135-how-do-you-plan-an-on-call-and-incident-response-change-as-part-of-a-project)
- [136: How do you estimate and plan a security audit or compliance work?](#136-how-do-you-estimate-and-plan-a-security-audit-or-compliance-work)
- [137: How do you plan for work that has no clear end, like maintenance?](#137-how-do-you-plan-for-work-that-has-no-clear-end-like-maintenance)
- [138: How do you design a forecast that updates itself each week?](#138-how-do-you-design-a-forecast-that-updates-itself-each-week)
- [139: Show how to compute a percentile from a list of forecast results in JavaScript.](#139-show-how-to-compute-a-percentile-from-a-list-of-forecast-results-in-javascript)
- [140: How do you compare two estimation methods to see which one works better for a team?](#140-how-do-you-compare-two-estimation-methods-to-see-which-one-works-better-for-a-team)
- [141: How do you handle estimates for work with a high degree of creativity or research?](#141-how-do-you-handle-estimates-for-work-with-a-high-degree-of-creativity-or-research)
- [142: What is a stop-loss rule in planning?](#142-what-is-a-stop-loss-rule-in-planning)
- [143: How do you deal with sunk cost bias in planning reviews?](#143-how-do-you-deal-with-sunk-cost-bias-in-planning-reviews)
- [144: How do you present a roadmap to customers without making promises you cannot keep?](#144-how-do-you-present-a-roadmap-to-customers-without-making-promises-you-cannot-keep)
- [145: How do you use a probabilistic roadmap?](#145-how-do-you-use-a-probabilistic-roadmap)
- [146: How do you estimate an API redesign that many clients depend on?](#146-how-do-you-estimate-an-api-redesign-that-many-clients-depend-on)
- [147: How do you plan for a feature that has to be released to a small group of users first?](#147-how-do-you-plan-for-a-feature-that-has-to-be-released-to-a-small-group-of-users-first)
- [148: How do you estimate a project when you have only one past example?](#148-how-do-you-estimate-a-project-when-you-have-only-one-past-example)
- [149: How do you explain to a team why its estimates were wrong without blaming people?](#149-how-do-you-explain-to-a-team-why-its-estimates-were-wrong-without-blaming-people)
- [150: How would you design a planning process for a new product team that must give dates to leadership?](#150-how-would-you-design-a-planning-process-for-a-new-product-team-that-must-give-dates-to-leadership)

---

# Easy Questions (1-50)

## 1: What is the difference between an estimate and a commitment?

An estimate is our best guess of how much effort or time a piece of work will take, and it comes with uncertainty. A commitment is a promise to deliver something by a date or inside a scope. Teams often mix the two up. A good habit is to say "our estimate is 3 to 5 weeks" and only promise a date after the team has enough data to back it.

## 2: What is a story point?

A story point is a unit that measures the relative size of a piece of work. It mixes effort, complexity and risk into one number, so a 5 point story is about twice the work of a 2 point story. Story points do not describe hours or days. Their value comes from comparing items with each other inside one team.

## 3: How are story points different from hours?

Hours try to measure time directly, while story points measure relative size. Hours change a lot between people, because a senior engineer and a junior engineer will not spend the same time on the same task. Story points stay more stable because the team agrees on a common reference story. Teams that use hours often find that the numbers give a false sense of precision.

## 4: What is velocity in agile planning?

Velocity is the number of story points a team finishes in one sprint. Teams usually take the average of the last three to six sprints. Velocity is useful for forecasting how much work fits in the next sprint. It is not a performance score, and it should not be used to compare teams with each other.

## 5: What is planning poker and how does it work?

Planning poker is a group estimating method. Each person picks a card with a story point value, and everyone shows their card at the same time, so nobody is swayed by the first answer. If the cards differ a lot, the people with the highest and lowest values explain their reasons, and the group estimates again. The process usually repeats until the cards are close together.

## 6: Why do teams use the Fibonacci sequence for story points?

Teams use values like 1, 2, 3, 5, 8, 13 and 21 because the gaps grow as the numbers grow. People are good at telling small items apart but poor at telling a 19 from a 20. The big gaps at the high end show that large items are uncertain. Many teams also add a special card for "too big to estimate" and split those stories.

## 7: What is a user story?

A user story describes a small piece of value from the point of view of a user. The common format is "As a <role>, I want <goal> so that <benefit>." A story is small enough to finish in one sprint or less. It also has acceptance criteria that say when it is done.

## 8: What does it mean to break down work into tasks?

Breaking down work means splitting a big item into smaller pieces that the team can estimate and finish. For example, a "add login" story can become tasks for the database table, the API route, the form and the tests. Smaller tasks make estimates more accurate, because each piece is easier to think about. They also show dependencies and gaps that a big item hides.

## 9: What is a spike?

A spike is a time-boxed task that exists to answer a question, not to build a feature. For example, a team might spend two days checking whether a third party payment API supports refunds. The output of a spike is knowledge, such as a short note or a prototype, plus a better estimate for the real work. Teams use spikes when a story is too uncertain to estimate.

## 10: What is a sprint and how does it affect planning?

A sprint is a fixed period of work, often one or two weeks, at the end of which the team delivers a working increment. Planning happens at the start of each sprint, when the team chooses items that fit its capacity. The fixed length gives a rhythm for measuring velocity and for making commitments. Work that does not fit the sprint goes back to the backlog.

## 11: What is a backlog and who owns it?

A backlog is the ordered list of work the team might do. It holds features, bugs, tasks and technical improvements. In Scrum, the product owner owns the backlog and decides the order, while the whole team estimates the items. A backlog should be kept clean, so old items are removed or re-checked before they are estimated.

## 12: What is a roadmap and how is it different from a plan?

A roadmap shows the direction and the main goals over a longer period, such as the next two quarters. It usually shows themes or outcomes, not exact tasks and dates. A plan is more detailed and lists the work, owners and dates needed to reach the goals. A good roadmap changes as the team learns, while a plan changes more often in small steps.

## 13: What is the cone of uncertainty?

The cone of uncertainty is an idea from software and engineering estimates. At the start of a project, the range of possible end dates and costs is very wide. As the team makes decisions and finishes work, the range shrinks. The estimate is most accurate near the end, and the early estimate should show a wide range rather than one exact date.

## 14: What is a buffer in project planning?

A buffer is extra time or capacity added to a plan to absorb surprises. It covers things that are hard to predict, such as bugs, illness, scope changes and waiting on other teams. Buffers can be added to each task or kept as one block at the end of the schedule. A good buffer is named and visible, so people can see how much of it is left.

## 15: What is a dependency and why does it matter for estimates?

A dependency is a link where one piece of work needs something from another piece before it can finish. Examples include waiting for an API, a design, a database migration or approval from a team. Dependencies make estimates less reliable, because the start date depends on someone else. Teams should list dependencies early and track them as risks.

## 16: What is the difference between effort and duration?

Effort is the amount of work needed, usually counted in person hours or days. Duration is the calendar time from the start to the end of the work. Two people working on a 10 hour task take 5 hours of duration, but the effort is still 10 hours. Meetings, reviews, waiting and context switching make duration longer than effort.

## 17: What is an ideal day?

An ideal day is a day of work with no meetings, no interruptions and no other tasks. Some teams estimate in ideal days and then convert the estimate into real days by applying a factor, for example 0.6. The factor depends on how much time people really spend on focused work. Ideal days help teams compare work without the noise of daily life, but the conversion can be wrong if the factor is not checked.

## 18: What is a T-shirt size estimate?

T-shirt sizing uses labels such as XS, S, M, L and XL instead of numbers. It is a quick way to group work into rough sizes, often used early in planning when little is known. Each size can be mapped to a range of story points or days later. T-shirt sizes are good for big items, such as epics, where exact numbers would give false confidence.

## 19: What is relative estimation?

Relative estimation means judging the size of a new item compared with items the team has already finished or agreed on. The team says that a new item is about the same as a known 5 point story, or twice as big. Comparing is easier for people than guessing absolute time. Relative estimates still need a shared reference to stay consistent over time.

## 20: What is a definition of done and how does it affect estimates?

The definition of done is a shared checklist that says when a work item is complete. It often includes code review, tests, documentation, and deployment to a test environment. If the definition of done is unclear, two people may estimate the same story with different ideas of what "finished" means. Adding testing or documentation to the definition raises the estimate, and it should be included in the numbers.

## 21: What is an acceptance criterion?

An acceptance criterion is a condition a story must meet for the product owner to accept it. For example, "a user can reset a password by email within 15 minutes" is a clear criterion. Good criteria make estimates better because the team knows the scope before it starts. Vague criteria often hide extra work that shows up late in the sprint.

## 22: What is scope creep?

Scope creep is when the work grows after the plan has been agreed, without a matching change to time or budget. It often comes from small requests that seem easy, such as "can we also add a filter?". Scope creep makes estimates look wrong, even when the team worked well. Teams handle it by writing down changes, estimating them, and deciding what to drop.

## 23: What is a milestone?

A milestone is a point in the plan that marks an important event, such as the end of a beta, a security review or a public launch. Milestones have a date or a condition, but no work of their own. They help people track progress at a high level. A milestone is only useful if the work behind it is planned and estimated.

## 24: What is a burndown chart?

A burndown chart shows the amount of work left in a sprint or release over time. The line should move down toward zero by the end date. If the line stays flat, the team has a blocker or the work is bigger than expected. Burndown charts help a team see risk early, but they do not show scope added during the sprint unless the chart is adjusted.

## 25: What is a burnup chart?

A burnup chart shows the work completed over time, with a separate line for the total scope. The gap between the two lines shows how much work is left. A burnup chart is better than a burndown chart when scope changes often, because the total line moves up when new work is added. This makes scope creep easy to see.

## 26: What is the difference between a deadline and a target date?

A deadline is a date that cannot move, such as a contract end date, a legal requirement or a trade show. A target date is a date the team aims for, but it can change if the work needs more time. Mixing the two causes trouble, because people treat targets as deadlines. When a date is a deadline, the team should plan scope to fit it.

## 27: What is a Gantt chart?

A Gantt chart is a bar chart that shows tasks on a timeline. Each bar shows the start, end and duration of a task, and arrows can show dependencies. Gantt charts help people see how the work fits together over time. They can give a false sense of precision when the bars are based on guesses, so teams should show ranges when the work is uncertain.

## 28: What is a work in progress limit?

A work in progress limit is a maximum number of items that can be active at the same time in a column of a Kanban board. For example, the "in review" column might allow only three items. Limits stop people from starting too much at once, which makes work finish sooner. Lower work in progress makes delivery dates easier to predict.

## 29: What is a time box?

A time box is a fixed amount of time set for an activity, after which the activity stops, even if it is not finished. A spike, a meeting or a debugging session can be time boxed. For example, "we will spend two days on this bug and then decide" limits the risk of a task that grows without an end. Time boxes make planning safer because they limit the cost of unknowns.

## 30: What is a retrospective and how does it help estimation?

A retrospective is a meeting at the end of a sprint where the team looks back at what went well and what did not. For estimation, the team can compare estimates with actual results and find where they were wrong. Patterns such as "database work always takes twice as long" can then be added to future estimates. Retrospectives turn past surprises into better planning.

## 31: What is anchoring bias in estimation?

Anchoring bias happens when the first number people hear shapes all the later estimates. If a manager says "this should take about a week", the team will often guess close to a week even if they had a different idea. Planning poker reduces anchoring by showing cards at the same time. Teams can also ask people to write their estimate before they hear the others.

## 32: What is the planning fallacy?

The planning fallacy is the habit of underestimating how long a task will take, even when people know that similar tasks took longer in the past. People tend to picture the best case and forget about interruptions, bugs and reviews. The fix is to look at how long similar work really took, instead of only imagining the work. This is called using a reference class.

## 33: What is a risk register?

A risk register is a list of possible problems that could affect a project. Each entry has a description, a likelihood, an impact, an owner and a plan to reduce or handle the risk. A risk register helps the team think about uncertainty before it happens. The team should review it often, because risks change as the work moves forward.

## 34: What is a placeholder estimate?

A placeholder estimate is a rough number given to a work item so that planning can go on before the details are known. For example, a team might give a new feature a placeholder of 8 points until a spike is done. Placeholders should be marked clearly so that nobody treats them as final. Once more is known, the placeholder is replaced with a real estimate.

## 35: What is the daily stand-up and how does it help planning?

The daily stand-up is a short meeting, usually under 15 minutes, where each person shares progress, plans and blockers. It helps planning because it shows early when a task is slower than expected or waiting on someone. The team can adjust the sprint plan on the same day instead of finding out at the end. Stand-ups are for coordination, not for status reports to managers.

## 36: What is a Kanban board and how does it help flow?

A Kanban board shows work as cards that move through columns, such as to do, in progress, review and done. The board makes it easy to see where work is stuck and how many items are active. Teams that use Kanban focus on flow, which means how fast items move from start to finish. Flow data, such as cycle time, can be used to forecast future delivery.

## 37: What is a release plan?

A release plan lists the work planned for one release, with the expected dates, owners and the checks needed before release. It connects the roadmap to the sprints. A good release plan includes buffer time, testing time and a rollback plan. It is updated as the team learns more about the work.

## 38: What is the difference between a commitment and a forecast?

A commitment is a promise that the team will deliver a set amount of work by a date. A forecast is a prediction based on data, such as "there is an 80 percent chance we finish by June." A forecast gives a range and a confidence level, and it changes when new data arrives. Teams should use forecasts for planning and be careful with commitments.

## 39: What is a story split?

A story split is the act of breaking one large user story into several smaller stories that each deliver some value. For example, a "export reports" story can be split into "export as CSV" and "export as PDF". Splitting makes estimates more accurate and lets the team finish part of the work sooner. Good splits keep each piece useful on its own.

## 40: What is an epic?

An epic is a large body of work that is split into many user stories over time. It is often too big to estimate directly, so teams use T-shirt sizes or rough ranges for it. Epics usually map to a goal or a feature area, such as "checkout improvements". Once the team starts the epic, its stories should be estimated one by one.

## 41: What is a technical task and when should it be on the backlog?

A technical task is work that does not add a visible feature, such as upgrading a library, changing a database index or cleaning up old code. It belongs on the backlog when it has a clear reason, such as reducing errors or making future work faster. Technical tasks should be estimated like other items and explained in terms of the value they bring. Hiding them in feature stories makes the plan less honest.

## 42: What is a bug estimate and should bugs get points?

A bug is a defect in existing behavior, and it can be estimated like any other work item if the team has a clear reproduction steps and expected behavior. Some teams do not give bugs points and track them as a separate measure, because bugs can show up in large numbers. The choice depends on how the team uses velocity. What matters is that bug work is visible in the plan and not hidden.

## 43: Who is responsible for estimates in a team?

The whole development team estimates the work together, because the people who build the work know it best. The product owner explains the goal and the acceptance criteria, but does not set the numbers alone. In Scrum, the Scrum Master helps the process run well and removes blockers. Estimates should never be set by a manager who does not do the work.

## 44: What is a sprint goal?

A sprint goal is a short statement of what the team wants to achieve in the sprint. It gives the team one focus, even if some stories change during the sprint. A sprint goal is different from a list of tasks, because it describes the result, such as "users can pay with a saved card". The goal helps the team decide what to do when plans change.

## 45: What is capacity planning?

Capacity planning is the work of checking how much time people have to do the planned work. It takes into account holidays, meetings, on-call duty, training and support work. For example, a team of five with two days off and one day of on-call has less capacity than five full weeks. Good capacity planning stops teams from committing to more work than they can do.

## 46: What is a rough estimate and how is it different from a detailed estimate?

A rough estimate is a quick guess based on little information, usually given early in planning. A detailed estimate is made after the team has broken the work into tasks and understood the risks. Rough estimates often have a wide range, while detailed estimates are narrower. Teams should label each estimate with its level of detail so that people know how much to trust it.

## 47: What does MoSCoW mean in planning?

MoSCoW is a way to rank work into four groups: must have, should have, could have and won't have this time. It helps a team decide what to cut when time is short. The "won't have" group is important because it states what is outside this release. MoSCoW works best when the groups are agreed by the people who own the product.

## 48: What is a sprint review?

A sprint review is a meeting at the end of a sprint where the team shows finished work to stakeholders. It is a good moment to check whether the work meets the goal and whether the plan still makes sense. Feedback from the review can change the backlog for the next sprint. The review is about the product, not about the team's status.

## 49: What is a sprint backlog?

A sprint backlog is the list of items chosen for one sprint, along with the plan for how to finish them. It belongs to the development team and can change during the sprint as the team learns. The sprint backlog is different from the product backlog, which is the larger list for the whole product. Items in the sprint backlog should be small enough to finish within the sprint.

## 50: How do you say no to a deadline that is not realistic?

Start by showing the data, such as the team's velocity, the size of the work and the known risks. Explain the trade-off clearly: the team can meet the date if scope is cut, or keep the scope and move the date. Offer a few options with their costs, so the decision belongs to the people who own the product. Saying no is easier when the team has a clear estimate and a record of past delivery.

# Moderate Questions (51-100)

## 51: How do you estimate a story that nobody on the team understands yet?

First, do not give a number. Hold a short discussion to find out what the story means, what the users need and what is unknown. If the team still cannot size it, create a spike with a time box, then estimate after the spike ends. Writing down the open questions often makes the next step clear.

## 52: How do you turn story points into a delivery date?

Count how many points are left in the backlog for the release, then divide by the team's average velocity to get the number of sprints. Multiply the sprints by the sprint length and add the calendar dates. For example, 120 points at a velocity of 30 per sprint is 4 sprints, or about 8 weeks for two week sprints. Show this as a range, not one date, because velocity changes.

## 53: Why is an average velocity over several sprints better than the last sprint?

One sprint can be unusual because of holidays, a production incident or a team member leaving. The last sprint can be a poor guide if it was very high or very low. An average of three to six sprints smooths these changes and gives a more stable forecast. Teams should still watch the trend, because a steady drop in velocity can show a real problem.

## 54: How do you plan the first sprints for a new team with no velocity history?

Start with a small commitment and treat the first two or three sprints as learning sprints. Use the team's own guess of how much fits, then measure what gets done. Some teams use a reference story to size the first items, so the points have a shared meaning. Velocity becomes useful after a few sprints of real data.

## 55: How do you run planning poker with a remote team?

Use a shared tool that shows each person's card at the same time, or a simple poll in a chat or video call. Keep the timer short, so people do not wait too long. Ask the people who gave the highest and lowest cards to explain before the second round. Remote teams often need a clear written version of the story, because they cannot read the room.

## 56: What do you do when planning poker results are far apart?

The gap usually means people understand the story in different ways. Ask the highest and lowest estimators what they were thinking, and listen for missing assumptions, such as a new service or a missing design. Clarify the story and vote again. If the team still disagrees after one or two rounds, split the story or create a spike.

## 57: How do you split a large story into smaller ones?

Look for natural seams in the work, such as by user role, by platform, by step in a flow or by simple and advanced cases. For example, "user can pay" can become "user can pay with a card" and "user can pay with a saved card". Each new story should still give some value and have its own acceptance criteria. Splitting usually takes a short meeting with the product owner and the team.

## 58: What is the PERT estimate and how do you calculate it?

PERT is a method that uses three numbers for each task: the optimistic, most likely and pessimistic estimates. The expected value is a weighted average that gives the most likely value four times the weight. Here is a short example:

```js
// PERT: (optimistic + 4 * most likely + pessimistic) / 6
function pertEstimate(optimistic, mostLikely, pessimistic) {
  return (optimistic + 4 * mostLikely + pessimistic) / 6;
}

const expected = pertEstimate(3, 5, 13); // 6 days
const spread = (13 - 3) / 6; // about 1.67 days, a rough standard deviation
console.log(expected.toFixed(1), spread.toFixed(2));
```

The spread gives a sense of how wide the range should be. The method is most useful when the team has to explain uncertainty to others.

## 59: How do you estimate a bug when you do not know the cause yet?

Time box the investigation first. Give the team a set amount of time to reproduce the bug and find the cause, then decide based on what was learned. Once the cause is known, estimate the fix as a normal task. If the investigation shows a large problem, split it into a separate item for the fix, so the plan stays honest.

## 60: How do you estimate work that depends on another team?

Find out when the other team can start, how long they usually take and what they need from you. Add the waiting time to the plan as a risk, not as part of your own effort. Agree on a clear handoff, such as an API contract, so both teams can work in parallel. Check the dependency in each planning meeting until it is delivered.

## 61: How do you add a buffer to a schedule without hiding it?

Show the buffer as its own line in the plan with a clear name, such as "unplanned work buffer". Explain what the buffer covers and how it is used up over time. Do not spread hidden padding across task estimates, because that makes it hard to see which tasks are really uncertain. Report how much of the buffer is left at each checkpoint.

## 62: What is a risk-adjusted estimate and how do you build one?

A risk-adjusted estimate adds time for the risks that could slow the work. For each task, the team gives a base estimate, then decides a risk factor based on how well it is known. For example, a task with a new third party integration may get a factor of 1.5, while a task the team did many times may get 1.1. The adjusted total is the base estimate times the factor, summed across tasks.

## 63: How do you estimate a data migration project?

Start by checking the data: how many records, how many formats, how clean the data is and how many sources there are. Plan time for mapping, scripts, test runs on copies of the data, reconciliation and the final cutover. Migrations often hide long tails of edge cases, so add a larger buffer than for a normal feature. A dry run on a sample of the data is the best way to reduce the uncertainty.

## 64: How do you plan for support work and interruptions?

Track how much time the team spends on support, bug triage and urgent requests over several sprints. Set a fixed share of capacity for this work, such as 20 percent, and plan the rest of the sprint around it. Some teams use a rotating support role so that the planned work is not interrupted each day. Be clear that this time is part of the plan, not extra work.

## 65: How do you plan a sprint when team members are on holiday?

Count the available days for each person, then subtract their time off from the sprint capacity. If the sprint is planned by points, lower the expected velocity to match the capacity. Do not plan a full sprint for a team with a big holiday in the middle of it. Agree on the lower target early, so no one is surprised later.

## 66: How do you map dependencies between teams?

List each work item and the team that owns each part, then draw an arrow for each handoff. Look for chains where one late item delays several others. A simple table with columns for the item, the owner, the needed date and the status works well for a small program. Review the map in a regular meeting with all the team leads.

## 67: How do you build a roadmap that is not just a list of promises?

Describe the roadmap in terms of goals and outcomes, such as "reduce checkout drop-off", and show the themes that help reach them. Show the confidence level for each item, for example now, next and later. Avoid exact dates for work that is more than a quarter away, because the plan will change. Update the roadmap as the team learns, and say what changed.

## 68: How do you explain a range estimate to a product manager?

Start with the reason for the range: what is known and what is unknown. Give the most likely value and the range, such as "most likely 4 weeks, between 3 and 6 weeks". Say which items cause the widest part of the range, so the product manager can decide whether to reduce that risk. Range estimates lead to better decisions than one number that is wrong.

## 69: How do you choose between fixed scope and fixed date?

Fixed scope means the team delivers all the planned items and the date moves if needed. Fixed date means the date stays and the scope changes to fit. Use fixed date when there is an external event, such as a conference or a contract end. Use fixed scope when the features are required for the product to work.

## 70: How do you use a spike to reduce uncertainty?

Write down the question the spike must answer, such as "can the service handle 10,000 requests per second?". Set a time box, do the work, and record what was found in a short note. After the spike, the team can estimate the real work with more confidence or decide the story is not worth doing. A spike that does not answer its question should still end with a clear next step.

## 71: How do you track progress against a plan without micromanaging?

Look at the team's flow and the goals, not at how many hours each person works. Use simple measures such as cycle time, the number of items done and the burnup chart. Talk with the team about blockers in the stand-up rather than in status reports. Good tracking helps people ask for help early.

## 72: How do you decide when to stop estimating and start building?

Stop estimating when the estimate is good enough for the decision at hand. A rough range is often enough to decide whether to start a feature. If the estimate would take longer than the work itself, the team should start with a small piece and learn more. Estimation is a tool for making decisions, not a goal.

## 73: How do you respond to a stakeholder who wants one exact date?

Explain that one exact date is a guess and that a range with a confidence level is more honest. Offer a date with a clear confidence level, such as "we are 80 percent sure we can finish by June 15". Show the scope items that could move the date, and ask which ones matter most. Stakeholders usually accept a range when they see what it is based on.

## 74: What is the difference between a sprint commitment and a sprint goal?

A sprint commitment is the list of items the team agrees to try to finish in the sprint. A sprint goal is the one result the team wants from the sprint. The goal stays the same even if the items change, which helps the team respond when something goes wrong. Both should be visible to the team and the product owner.

## 75: How do you estimate testing and QA work?

Estimate testing as part of each story, not as a separate phase at the end. For each story, include time for writing test cases, automated tests, manual checks and fixing issues found in testing. If QA is a separate team, plan the handoff, because waiting for QA is a common delay. Keep a buffer for the bugs that testing will find.

## 76: How do you estimate refactoring work?

Refactoring is hard to estimate because the team does not know how many hidden problems it will uncover. Time box the work or break it into small steps that can each be shipped. Make sure each step keeps the tests passing, so the work can stop at any point. Explain to stakeholders what the refactoring will make easier, such as adding a feature later.

## 77: How do you include code review time in an estimate?

Code review takes time for the author, who fixes comments, and for the reviewer, who reads the change. Add review time to the plan, not as an extra step that happens later. Large changes take longer to review, so a split into smaller pull requests can help. Teams often forget review time, and it becomes a hidden delay.

## 78: How do you estimate a feature that needs design, backend and frontend work?

Break the feature into work for each discipline and add the handoffs between them. Design should come first for the parts that are unclear, and backend work often must be ready before the frontend can be finished. Estimate each part with its own team member, then add time for integration and testing. Plan the order so that the team does not wait for each step.

## 79: How does the planning fallacy show up in a sprint?

It shows up as stories that always take longer than planned, even when the team knows this. People picture the ideal path and forget about the review, the meetings and the bugs that come up. The sprint then ends with unfinished work, and the team feels behind. Using past sprint data as the basis for new estimates helps reduce the bias.

## 80: How do you track how accurate your estimates are over time?

Compare each story's estimate with the actual time or points it took, and record the result in a simple table or spreadsheet. Look at the ratio between estimate and actual, and check whether it is closer to 1 over time. Use the data in retrospectives to find the types of work that are often wrong. Share the results with the team so they can improve.

## 81: What is a reference class forecast?

A reference class forecast uses the results of similar past projects to predict a new one. Instead of asking how long this project should take, the team asks how long similar projects really took. For example, if past integrations took 3 to 8 weeks, the forecast for a new integration should be in that range. This method reduces the planning fallacy because it uses real data.

## 82: How do you estimate work on a team with mixed skill levels?

Estimate based on who will do the work, because a senior engineer and a junior engineer will spend different amounts of time. If the team uses story points, the points should reflect the average person on the team, not the fastest one. Pair programming or review can help junior members finish the work without long delays. Be honest about the skills needed, and do not hide them in a small estimate.

## 83: Which metrics help a team improve its estimates?

Useful metrics include velocity, cycle time, throughput, the ratio of estimated to actual work, and the number of items that carry over from one sprint to the next. Each metric shows a different part of the flow. Use them to find problems and learn, not to rank people. A team that watches a few honest metrics usually improves its estimates over time.

## 84: What is cycle time and how is it used for planning?

Cycle time is the time from when work starts on an item to when it is done. It is easy to measure from a Kanban board or an issue tracker. The team can use the distribution of past cycle times to predict how long new items will take. Planning with cycle time works well when items are similar in size.

## 85: What is throughput and how can it replace story points?

Throughput is the number of items finished in a period, such as a week. Some teams stop estimating story points and count items instead, which is faster and avoids debate. This works when items are kept small and similar in size, because each item counts the same. Throughput can then feed a Monte Carlo forecast to predict delivery dates.

## 86: How do you handle a deadline set by an executive?

Thank the executive for the goal, then check the facts: the scope, the team's capacity and the known risks. Show the trade-offs, such as which features can move to a later release, and ask the executive to decide on the priority. Put the decision in writing, so the team knows what is expected. Avoid agreeing to a date the team cannot meet, because the cost comes later.

## 87: How do you replan when a sprint goes off track in the middle?

Look at what is done, what is left and what changed. Talk with the team and the product owner about which items matter most for the sprint goal. Drop or split items that do not fit, and tell stakeholders what changed and why. Do not add new work without removing something of similar size.

## 88: How do you handle scope creep that comes in the middle of a sprint?

Write down the new request and estimate it, even if it looks small. Show the product owner what would have to move out of the sprint to make room. Let the product owner decide which item to swap, so the trade-off is visible. If the request is urgent, treat it as a separate item and talk about the impact on the sprint goal.

## 89: When do you use a formal change request process?

A change request process is useful when a project has a fixed budget, a contract or many stakeholders. Each change is written down with its reason, the estimated effort and the impact on the schedule. The change is approved or rejected by someone with authority. For small teams and internal products, a lighter process based on the backlog is often enough.

## 90: How do you estimate non-functional work like security fixes or performance work?

Non-functional work is often hard to see on a backlog, so write its purpose clearly, such as "reduce API p95 latency from 800 ms to 300 ms". Estimate the investigation, the change and the testing separately, because the investigation can take longer than expected. Performance and security work often needs a spike first. Measure before and after, so the team knows whether the work was successful.

## 91: How does on-call duty affect sprint capacity?

On-call duty takes time for alerts, incident handling and follow-up tasks, and it often comes with less focused work. A person on call may have a fraction of their normal capacity during the sprint. Plan the on-call rotation with the sprint, and count the lost time in the capacity. If incidents are frequent, the team should treat reducing them as planned work.

## 92: How do you estimate an integration with a third-party API?

Read the API documentation and check for features the team needs, such as authentication, rate limits and webhooks. Build a small spike to call the API from the team's code, because the docs often hide edge cases. Plan time for error handling, retries, test accounts and sandbox issues. Add a risk factor if the vendor has a history of changes or poor support.

## 93: How do you estimate work that depends on a vendor's response?

Treat the vendor's response as an external dependency with its own date range. Ask the vendor for a rough timeline and write it down with the date of the answer. Plan other work that does not depend on the vendor, so the team stays busy while waiting. If the vendor is late, the plan should show the impact right away.

## 94: How do you use a dependency map to find the critical path?

Write each task with its duration and the tasks it depends on. The critical path is the longest chain of dependent tasks from start to end, because any delay on that chain delays the whole plan. Tasks off the critical path have some slack and can move without harm. Focus the team's attention and buffers on the critical path.

## 95: What is the critical path and how do you find it?

The critical path is the longest sequence of dependent tasks in a plan. Its total duration sets the earliest date the project can finish. To find it, list each task with its duration and predecessors, then add up the durations along every path and pick the longest one. Parallel work that is not on this path has slack, so it can slip a little without moving the end date.

## 96: How do you plan a release with a feature freeze?

Set the freeze date early and work backward from it, so the team knows which items must be done before it. After the freeze, only bug fixes and agreed changes are allowed. Plan time for testing, staging checks and release notes after the freeze. Tell all teams the date and the rules, so late work does not slip in.

## 97: How do you decide what to cut when a release is at risk?

Sort the remaining items by the value they bring and by the risk they add. Use MoSCoW or a similar method so the product owner can see the trade-offs. Cut the items that do not change the main goal of the release first. Tell users and stakeholders what was cut and when it will come back.

## 98: How do you estimate work when requirements change every week?

Keep the estimates short and at a high level, and avoid detailed plans that will be thrown away. Use a time box or a fixed capacity for the work, instead of a fixed scope. Ask the product owner to freeze the requirements for each sprint, even if the rest of the roadmap is open. Frequent changes are a sign of a planning problem that should be discussed in a retrospective.

## 99: How should a team re-estimate a backlog item that was estimated months ago?

Look at the item again, because the code, the team and the users may have changed. Check the old acceptance criteria and what has been learned since then. Re-estimate the item with the team, using the same process as a new item. Do not keep the old number just because it was written down.

## 100: How do you plan work for a team that is split across several projects?

Count the total capacity of the team, then divide it between the projects based on their priorities. Write down the share for each project, such as 60 percent for one and 40 percent for another. Expect context switching to cost time, and plan fewer active items per person. Review the split each month, because priorities change.

# Advanced Questions (101-150)

## 101: How does a Monte Carlo forecast work for software delivery?

A Monte Carlo forecast uses past data to simulate many possible futures. The team takes the throughput from past weeks, such as the number of items finished each week, and draws random samples from that history to build a delivery plan. Each run gives one possible finish date, and running thousands of runs gives a spread of dates. The answer is a set of percentiles, for example the date that 85 percent of runs finish by.

## 102: Show a simple Monte Carlo forecast for how many weeks a backlog will take.

This example uses weekly throughput from past weeks and samples from it with replacement. It is a plain JavaScript sketch, not a full tool.

```js
// Weekly throughput: items finished in each of the last 8 weeks
const history = [3, 5, 4, 2, 6, 4, 3, 5];

function forecastWeeks(backlogSize, history, runs = 10000) {
  const results = [];
  for (let i = 0; i < runs; i++) {
    let remaining = backlogSize;
    let weeks = 0;
    while (remaining > 0) {
      const pick = history[Math.floor(Math.random() * history.length)];
      remaining -= pick;
      weeks++;
    }
    results.push(weeks);
  }
  results.sort((a, b) => a - b);
  const pct = (p) => results[Math.floor((p / 100) * (runs - 1))];
  return { p50: pct(50), p85: pct(85), p95: pct(95) };
}

console.log(forecastWeeks(40, history));
```

The 85th percentile is usually a safer commitment than the median, because the median means a coin flip. The model assumes the future looks like the past, so the history should include a normal mix of holidays, incidents and scope changes.

## 103: What are the limits of Monte Carlo forecasting?

The forecast is only as good as the history behind it. If the team changed how it works, or the type of work changed, old data can mislead the forecast. It also assumes that items are similar in size and that past throughput will continue. A forecast with few data points gives a wide range that looks more certain than it is. Teams should show the assumptions next to the result.

## 104: How do you choose the sample window for a Monte Carlo forecast?

Use a window that reflects the current team and the current type of work, often the last 6 to 12 weeks. A very long window may include old teams, old tools and old practices. A very short window may include one unusual week. Many teams check the forecast against two windows and see whether the results are similar.

## 105: How do you model dependencies and risks in a Monte Carlo simulation?

You can add risk events to the simulation with a probability and an impact. For example, each run might have a 20 percent chance of an extra two weeks from a vendor delay. Dependencies can be modeled as separate items with their own date ranges, sampled from a triangular distribution. The output shows how often each risk changes the final date, which helps the team decide where to spend effort.

## 106: What is the difference between NoEstimates and a team that only estimates a little?

NoEstimates is a practice where the team does not estimate each item in points or time. Instead, the team breaks work into small, similar-sized items and tracks how many items it finishes. Forecasts come from throughput, not from estimates. A team that only estimates a little still gives rough sizes for some items, but it does not spend time on detailed estimates for everything.

## 107: What are the main arguments for NoEstimates?

Estimates take time, they are often wrong, and they can create pressure to deliver what was guessed. When items are kept small and of similar size, throughput works as a forecast without point debates. The practice also pushes the team to slice work thinner and to get feedback sooner. Many teams find that the time saved goes into building the product.

## 108: What are the main arguments against NoEstimates?

Some stakeholders need a rough size to decide whether a project is worth funding at all. Large or very unclear items can hide big differences in effort, and throughput alone will not show them. The practice needs a strong habit of splitting work and a stable team, which many organizations do not have. Without that discipline, NoEstimates can turn into no planning at all.

## 109: How do you move a team toward NoEstimates safely?

Start by checking how consistent the item sizes are, and set a rule for the largest item allowed on the board. Track throughput for several sprints before using it for forecasts. Keep rough sizes for items that are large or uncertain until the team has enough data. Move away from point estimates slowly, and show stakeholders the forecast results side by side with the old ones.

## 110: How do you present a forecast to executives who want certainty?

Show the forecast as a set of dates with confidence levels, not one date. For example, say that 50 percent of runs finish by one date, and 85 percent by a later date. Explain which assumptions are in the model and which events could change the result. Offer the decision as a trade-off between date, scope and confidence, so the executive can choose.

## 111: How should you handle a missed deadline that was a commitment?

Tell the stakeholders as early as possible, with facts about what is done, what is left and the new estimate. Do not wait for the deadline to pass, because early warning gives more options. Offer choices, such as cutting scope, adding people or moving the date, with the cost of each. Afterwards, run a review to find the cause and change the process so the same miss does not happen again.

## 112: How do you recover a project that has already missed several dates?

Stop making new promises for a short time and get a clear view of the true state. Measure the actual throughput and remaining work, and build a new forecast from that data. Cut scope to what the release really needs, and fix the main blocker before adding more work. Rebuild trust with stakeholders by promising less and meeting smaller goals on time.

## 113: Should you add people to a late project?

Adding people to a late project often makes it later in the short term. New people need time to learn the code, and existing team members must spend time helping them. This is described in Brooks's law, which says that adding people to a late software project makes it later. Adding people can help when the work can be split cleanly and the team has time to onboard them.

## 114: What are scenarios in planning and how do you build them?

A scenario is a possible future with a set of assumptions, such as "the vendor is on time" or "two engineers leave". The team builds a few scenarios, often best case, expected case and worst case. For each scenario, it estimates the date and the scope that can be delivered. Scenarios help the team and the stakeholders see which assumptions matter most.

## 115: How do you use scenario planning to decide what to build first?

Compare the scenarios for each option, looking at the value delivered and the risk. An option that delivers value even in the worst case is usually safer to start first. The team can then use the result to order the backlog. Scenario planning shows where a small decision, such as an early spike, would reduce the range the most.

## 116: What is the difference between a P50 and a P85 date?

A P50 date is the date by which half of the forecast runs finish, so it is a fifty-fifty guess. A P85 date is the date by which 85 percent of runs finish, which is a safer promise. Teams often use the P50 for internal planning and the P85 or P90 for external commitments. The two dates tell the same story, but they carry very different risk.

## 117: How do you handle estimates that are used for budgeting?

Budgets need a range and a contingency, because the actual cost is uncertain. Estimate with a base case, then add a contingency that matches the risk level, such as 20 percent for a well known project and 50 percent for a new one. Review the budget at set points, and release contingency money only when a risk is reduced or happens. Make it clear to the finance team that the budget is a plan with a range, not a fixed cost.

## 118: What is the difference between a contingency and a management reserve?

A contingency is money or time for known risks that are included in the plan, and it is usually held by the project team. A management reserve is money or time for unknown risks, and it is held by senior management outside the project baseline. The split matters because it shows who can spend the reserve. A project should be honest about both.

## 119: How do you design a planning process for a large program with many teams?

Set a shared cadence, such as a quarterly planning event where teams agree on goals and dependencies. Each team states its capacity and the risks it sees, and the program owner makes the trade-offs visible. Use a shared dependency board and review it weekly. Keep the planning light, because heavy processes cost time that teams need for delivery.

## 120: What is the big room planning method?

Big room planning is an event where teams from a large program meet in one room, often for one or two days, to plan the next iteration or quarter. Each team presents its plan, its dependencies and its risks, and the teams adjust with each other on the spot. The output includes a program board with features, owners and dependency links. The method works well because it reduces handoff delays between teams.

## 121: How do you estimate and plan work with an uncertain scope in a fixed-price contract?

Fixed-price contracts leave little room for change, so the estimate must include a clear scope and a good contingency. Write down the assumptions, the exclusions and the change process in the contract, so both sides know what triggers a change. Break the work into milestones with payments, so the cost is tied to delivered value. Review the estimate often, and raise any assumption that proves wrong as early as possible.

## 122: How do you plan for technical debt in a roadmap?

Treat technical debt as a set of items with clear costs and benefits, not as a vague wish. Estimate how much slower feature work becomes because of each debt item, and compare that with the cost of fixing it. Reserve a fixed share of each sprint for debt, such as 15 percent, so it is not always pushed back. Show stakeholders the trend, because debt often grows quietly until it blocks delivery.

## 123: How do you estimate a rewrite of a legacy system?

Rewrites are among the hardest things to estimate, because the old system often does more than the documents say. Start by listing the features and behaviors the old system has, including the odd edge cases, which can be found with logs and tests. Use a strangler approach to move parts over in steps, so the plan has many smaller delivery points. Treat the first estimate as very uncertain, and expect the range to shrink only after a few parts are done.

## 124: How do you use a risk burndown chart?

A risk burndown chart shows the total risk exposure over time, often calculated as the sum of likelihood times impact for each open risk. The line should go down as risks are reduced or closed. If it stays flat or rises, the team is not handling its risks. The chart gives the team a way to show progress on uncertainty, not only on features.

## 125: How do you estimate the value of a feature and not only its cost?

Estimate the value in the same units as the cost, such as expected revenue, cost saved or users reached. Use a simple model, such as value times probability of success, divided by cost, to compare items. The numbers are rough, but they make trade-offs clear. Revisit the values after the feature ships, because the real results show whether the model was right.

## 126: What is weighted shortest job first?

Weighted shortest job first is a scheduling method that ranks items by their cost of delay divided by their duration. The cost of delay is how much value is lost each week the item waits. Items with high delay cost and short duration go first. The method helps a team decide the order of work when value and size both matter.

## 127: Explain cost of delay and how it affects planning.

Cost of delay is the value lost for each unit of time that a feature is not yet delivered. It can be a steady amount, such as lost revenue per week, or a sudden one, such as a missed trade show. Knowing the cost of delay lets a team compare a small, urgent feature with a big, less urgent one. It turns the debate about priority into a comparison of numbers.

## 128: How do you deal with optimism in estimates coming from senior leaders?

Make the estimate process visible, so the reasoning and the data are in writing. Ask for the assumptions behind the optimistic number, and show the history of similar work. Use ranges and scenarios, so a leader can see the best case without it becoming the only case. Agree in advance how the team will report when the work is behind.

## 129: How do you estimate work when the team is not yet stable?

When people often move between teams or leave, the velocity and throughput data become unreliable. Plan with wider ranges and a larger buffer until the team has been stable for a few sprints. Record which people were on the team for each sprint, so the data can be compared. Fix the team composition for a period if you can, because stability is the main source of good forecasts.

## 130: How do you estimate a project with many unknown unknowns?

Unknown unknowns are problems that nobody can name yet, so they cannot be planned for directly. Use a general buffer, a time box for discovery and short release cycles, so problems appear sooner. Plan a regular review where the team looks for new risks and updates the plan. Accept that the first forecast will be wide, and be clear about that with stakeholders.

## 131: How do you handle estimation in a team that uses both Scrum and Kanban?

Use the same measures for both, such as cycle time and throughput, so the data can be compared. Use sprints for planning cadence and the board for flow, and agree on which one drives commitments. Keep work item sizes similar so that the forecasts remain useful. Make the team's rules explicit, so people know whether they are in a sprint or in a flow model.

## 132: What are the risks of tying developer bonuses to velocity?

When velocity counts toward pay or ranking, people have a reason to inflate estimates. This makes velocity meaningless as a measure of progress or as a forecasting tool. It also discourages splitting work, helping other teams and fixing debt, because those tasks do not raise the points. A better approach is to judge teams on outcomes, such as user results and quality, not on points.

## 133: How do you use the Goodhart's law idea in planning?

Goodhart's law says that when a measure becomes a target, it stops being a good measure. Story points, velocity and burndown charts all lose meaning when they are used as goals. The fix is to keep the measures for the team to learn, and to set goals on outcomes that the team does not control alone. Watch for signs that a metric is being gamed, such as points that keep rising with no gain in output.

## 134: How do you estimate and plan for a migration to a new cloud platform?

Break the migration into workloads, and rank them by risk and by dependency. Estimate the setup, the data moves, the testing, the cutover and the rollback for each workload. Include a parallel run period, where the old and new systems both work, and count its cost in the plan. Set clear go or no-go checks for each step, so the plan can stop safely if a step fails.

## 135: How do you plan an on-call and incident response change as part of a project?

Changes in alerting and on-call are often left out of project plans, which causes problems after launch. Add tasks for alerts, runbooks, dashboards and training to the plan, with their own estimates. Plan a period of extra support after launch, when the team handles incidents and fixes gaps. Count this work in the capacity, so it does not take time from planned features without being seen.

## 136: How do you estimate and plan a security audit or compliance work?

Start with a gap analysis to see how far the system is from the required controls. Estimate the fixes, the evidence gathering and the audit timeline, which often depends on the auditor's schedule. Add buffer for findings, because audits often find issues that need more work. Put the audit dates on the roadmap early, since they are hard to move.

## 137: How do you plan for work that has no clear end, like maintenance?

Give maintenance a fixed share of capacity, and treat it as an ongoing item rather than a project. Track the types of maintenance work, such as bug fixes, library upgrades and small requests. Use the data to see whether the share is enough or whether the system needs a larger fix. Review the share every quarter, because old systems often need more time as they age.

## 138: How do you design a forecast that updates itself each week?

Store the weekly throughput or the completed items in a simple log, and rerun the forecast on a schedule. Keep the history window fixed or rolling, so the results change only when real data changes. Show the forecast as a range that narrows over time, and highlight large changes to the team. A forecast that updates automatically helps the team see trends without a manual report.

## 139: Show how to compute a percentile from a list of forecast results in JavaScript.

Sort the results and take the value at the right index. The example below handles small lists, and it uses the nearest rank method.

```js
// Nearest rank percentile for a list of numbers
function percentile(values, p) {
  if (values.length === 0) {
    throw new Error("No values to measure");
  }
  const sorted = [...values].sort((a, b) => a - b);
  const rank = Math.ceil((p / 100) * sorted.length);
  const index = Math.min(Math.max(rank - 1, 0), sorted.length - 1);
  return sorted[index];
}

const finishWeeks = [6, 7, 7, 8, 8, 8, 9, 10, 12, 14];
console.log(percentile(finishWeeks, 50)); // 8
console.log(percentile(finishWeeks, 85)); // 12
```

Different percentile methods give slightly different numbers on small lists, so write down which method the team uses.

## 140: How do you compare two estimation methods to see which one works better for a team?

Use the same set of past items and check how close each method came to the actual result. Measure the error, such as the average percentage difference, and the spread of the errors. Look at the cost of each method too, because a method that takes many hours may not be worth it. Run the comparison for a few months before changing the team's practice.

## 141: How do you handle estimates for work with a high degree of creativity or research?

Creative and research work is hard to size, because the answer is not known in advance. Use a time box, a goal for learning and a set of checkpoints, instead of a fixed output. Explain to stakeholders that the output may be a decision, not a feature. Track the time spent and what was learned, so the team can judge progress.

## 142: What is a stop-loss rule in planning?

A stop-loss rule sets a limit on how much time or money the team will spend on a piece of work before it reviews the decision. For example, "if the spike is not done in five days, we stop and review". The rule protects the team from sunk cost thinking, where people keep working because they already spent time. It works best when the rule is agreed in advance and written down.

## 143: How do you deal with sunk cost bias in planning reviews?

Sunk cost bias is the habit of continuing a project because of the time already spent, not because of the value left. Review the remaining work and the expected value only, and ignore the past cost in the decision. Ask the team what they would do if they were starting today. A clear stop-loss rule and a neutral reviewer help break the bias.

## 144: How do you present a roadmap to customers without making promises you cannot keep?

Use themes and goals instead of exact features and dates. Mark items with a confidence level, and say that the roadmap is a plan that can change. Share the reasons behind each theme, so customers understand the direction. Avoid showing dates for work that is far away, because customers will treat them as promises.

## 145: How do you use a probabilistic roadmap?

A probabilistic roadmap shows each item with a range of dates or a probability of being done by a given time. It is built from the same forecasts used for internal planning, with the results shown as ranges. The team can update the probabilities as new data comes in. This type of roadmap makes uncertainty visible, but it needs good data and some training for readers.

## 146: How do you estimate an API redesign that many clients depend on?

Start by listing all the clients and how they use the API, since the hidden users often cause the most work. Plan a versioning approach, a deprecation timeline and a migration guide, and estimate the time each client team needs. Add time for support, because clients will ask questions and report issues. A long timeline with clear checkpoints is often safer than a short cutover.

## 147: How do you plan for a feature that has to be released to a small group of users first?

A staged rollout needs extra work for feature flags, monitoring, user feedback and rollback. Estimate the flag system if it does not exist, and plan the analytics to measure the results. Include time to review the feedback and make changes before the wider release. The rollout plan should say what success looks like and when the team will expand or stop.

## 148: How do you estimate a project when you have only one past example?

One past example gives a very weak basis for a forecast, so the range should be wide. Use it as a starting point, and split the new project into parts that are closer to the past work. Compare each part with the past example and adjust the range up or down. Update the forecast after each part is done, because the new data will be much stronger than the single example.

## 149: How do you explain to a team why its estimates were wrong without blaming people?

Focus on the process and the assumptions, not on the people. Show the data for the estimate and the actual result side by side, and ask what the team knew at the time. Look for patterns, such as missing review time or unclear scope, and change the process for those. A blameless review makes people more willing to share their real view on risk.

## 150: How would you design a planning process for a new product team that must give dates to leadership?

Start with a light process that fits the team's size, with a short planning meeting, a backlog and a sprint review. Use throughput or relative estimates to build a rough forecast after a few sprints of data. Give leadership a range with a confidence level, plus a short list of the main risks and the scenarios behind them. Review the forecast every sprint, share the changes early, and invest in splitting work and removing dependencies, since those improve every date that comes after.
