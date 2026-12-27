# Technical Leadership and Mentoring Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers on technical leadership and mentoring: 50 easy, 50 moderate and 50 advanced. The topics cover the tech lead and staff engineer roles, mentoring, code review culture, delegation, influencing without authority, technical vision, onboarding, feedback, handling disagreement, and scenario questions. The answers describe common industry practice as of 2026 and are not tied to a specific tool or version.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What does a tech lead do?](#1-what-does-a-tech-lead-do)
- [2: How is a tech lead different from an engineering manager?](#2-how-is-a-tech-lead-different-from-an-engineering-manager)
- [3: What is a staff engineer?](#3-what-is-a-staff-engineer)
- [4: What is the difference between a senior engineer and a staff engineer?](#4-what-is-the-difference-between-a-senior-engineer-and-a-staff-engineer)
- [5: What is the principal engineer track?](#5-what-is-the-principal-engineer-track)
- [6: What is mentoring?](#6-what-is-mentoring)
- [7: What is coaching, and how does it differ from mentoring?](#7-what-is-coaching-and-how-does-it-differ-from-mentoring)
- [8: Why do teams do code reviews?](#8-why-do-teams-do-code-reviews)
- [9: What makes a good code review comment?](#9-what-makes-a-good-code-review-comment)
- [10: What is the SBI model for feedback?](#10-what-is-the-sbi-model-for-feedback)
- [11: What is delegation, and why does it matter for a tech lead?](#11-what-is-delegation-and-why-does-it-matter-for-a-tech-lead)
- [12: What is psychological safety?](#12-what-is-psychological-safety)
- [13: What is a one-on-one meeting?](#13-what-is-a-one-on-one-meeting)
- [14: How do you onboard a new engineer to a team?](#14-how-do-you-onboard-a-new-engineer-to-a-team)
- [15: What is a technical vision?](#15-what-is-a-technical-vision)
- [16: What is an architecture decision record?](#16-what-is-an-architecture-decision-record)
- [17: What is a design doc or RFC?](#17-what-is-a-design-doc-or-rfc)
- [18: What is pair programming?](#18-what-is-pair-programming)
- [19: What is a bus factor?](#19-what-is-a-bus-factor)
- [20: What is a blameless postmortem?](#20-what-is-a-blameless-postmortem)
- [21: What is technical debt?](#21-what-is-technical-debt)
- [22: How should a tech lead run a sprint planning meeting?](#22-how-should-a-tech-lead-run-a-sprint-planning-meeting)
- [23: What is a retrospective?](#23-what-is-a-retrospective)
- [24: How do you give praise that helps?](#24-how-do-you-give-praise-that-helps)
- [25: What is a career ladder?](#25-what-is-a-career-ladder)
- [26: What is a sponsor, and how is it different from a mentor?](#26-what-is-a-sponsor-and-how-is-it-different-from-a-mentor)
- [27: Why should a tech lead keep writing code?](#27-why-should-a-tech-lead-keep-writing-code)
- [28: How do you decide what to say no to?](#28-how-do-you-decide-what-to-say-no-to)
- [29: What is an engineering manager's most important job?](#29-what-is-an-engineering-managers-most-important-job)
- [30: What is a team charter or working agreement?](#30-what-is-a-team-charter-or-working-agreement)
- [31: What is a 30-60-90 day plan?](#31-what-is-a-30-60-90-day-plan)
- [32: How do you handle a team member who is struggling?](#32-how-do-you-handle-a-team-member-who-is-struggling)
- [33: What is burnout, and what are the warning signs?](#33-what-is-burnout-and-what-are-the-warning-signs)
- [34: What is imposter syndrome?](#34-what-is-imposter-syndrome)
- [35: What is a stand-up meeting for?](#35-what-is-a-stand-up-meeting-for)
- [36: How do you run a design review?](#36-how-do-you-run-a-design-review)
- [37: What is a bike-shedding problem?](#37-what-is-a-bike-shedding-problem)
- [38: What does it mean to be a good listener as a tech lead?](#38-what-does-it-mean-to-be-a-good-listener-as-a-tech-lead)
- [39: What is a roadmap?](#39-what-is-a-roadmap)
- [40: How do you keep a team focused?](#40-how-do-you-keep-a-team-focused)
- [41: What is knowledge sharing in an engineering team?](#41-what-is-knowledge-sharing-in-an-engineering-team)
- [42: What is a brown bag session?](#42-what-is-a-brown-bag-session)
- [43: What is an engineering guild or community of practice?](#43-what-is-an-engineering-guild-or-community-of-practice)
- [44: What should a tech lead do during an incident?](#44-what-should-a-tech-lead-do-during-an-incident)
- [45: What is an on-call rotation?](#45-what-is-an-on-call-rotation)
- [46: What is a runbook?](#46-what-is-a-runbook)
- [47: How do you make hiring decisions fairer?](#47-how-do-you-make-hiring-decisions-fairer)
- [48: What is a hiring loop?](#48-what-is-a-hiring-loop)
- [49: What is a performance review?](#49-what-is-a-performance-review)
- [50: What is a development plan?](#50-what-is-a-development-plan)

### Moderate Questions (51-100)

- [51: How do you influence a team without having formal authority?](#51-how-do-you-influence-a-team-without-having-formal-authority)
- [52: How do you handle disagreement with another senior engineer?](#52-how-do-you-handle-disagreement-with-another-senior-engineer)
- [53: What does "disagree and commit" mean?](#53-what-does-disagree-and-commit-mean)
- [54: How do you run an RFC process?](#54-how-do-you-run-an-rfc-process)
- [55: How do you keep code review turnaround fast?](#55-how-do-you-keep-code-review-turnaround-fast)
- [56: What is a nit label in code review?](#56-what-is-a-nit-label-in-code-review)
- [57: How do you build a healthy code review culture?](#57-how-do-you-build-a-healthy-code-review-culture)
- [58: How should you handle a large pull request?](#58-how-should-you-handle-a-large-pull-request)
- [59: How do you delegate a task that you care a lot about?](#59-how-do-you-delegate-a-task-that-you-care-a-lot-about)
- [60: How do you grow a junior engineer?](#60-how-do-you-grow-a-junior-engineer)
- [61: How do you give difficult feedback?](#61-how-do-you-give-difficult-feedback)
- [62: What is a performance improvement plan?](#62-what-is-a-performance-improvement-plan)
- [63: How do you give someone a stretch assignment?](#63-how-do-you-give-someone-a-stretch-assignment)
- [64: How do you decide between build and buy?](#64-how-do-you-decide-between-build-and-buy)
- [65: How do you manage scope creep?](#65-how-do-you-manage-scope-creep)
- [66: How do you work with a product manager on priorities?](#66-how-do-you-work-with-a-product-manager-on-priorities)
- [67: How do you say no to a senior executive?](#67-how-do-you-say-no-to-a-senior-executive)
- [68: What is a technical debt budget?](#68-what-is-a-technical-debt-budget)
- [69: How do you handle a team that depends on another team's work?](#69-how-do-you-handle-a-team-that-depends-on-another-teams-work)
- [70: What is an architecture decision review?](#70-what-is-an-architecture-decision-review)
- [71: How do you track team health?](#71-how-do-you-track-team-health)
- [72: What are DORA metrics?](#72-what-are-dora-metrics)
- [73: What is Goodhart's law, and why does it matter for leads?](#73-what-is-goodharts-law-and-why-does-it-matter-for-leads)
- [74: How do you run a career conversation?](#74-how-do-you-run-a-career-conversation)
- [75: How do you prepare someone for promotion?](#75-how-do-you-prepare-someone-for-promotion)
- [76: What should you look for when interviewing a candidate for a tech lead role?](#76-what-should-you-look-for-when-interviewing-a-candidate-for-a-tech-lead-role)
- [77: How do you run a reference check?](#77-how-do-you-run-a-reference-check)
- [78: How do you manage a remote engineering team?](#78-how-do-you-manage-a-remote-engineering-team)
- [79: How do you use asynchronous communication well?](#79-how-do-you-use-asynchronous-communication-well)
- [80: How do you reduce knowledge silos?](#80-how-do-you-reduce-knowledge-silos)
- [81: When is pairing better than mobbing?](#81-when-is-pairing-better-than-mobbing)
- [82: How do you handle a hero engineer who fixes everything?](#82-how-do-you-handle-a-hero-engineer-who-fixes-everything)
- [83: How do you communicate an outage to executives?](#83-how-do-you-communicate-an-outage-to-executives)
- [84: What is a tech strategy document?](#84-what-is-a-tech-strategy-document)
- [85: How do you make sure a new idea gets a fair hearing?](#85-how-do-you-make-sure-a-new-idea-gets-a-fair-hearing)
- [86: How do you avoid making decisions alone?](#86-how-do-you-avoid-making-decisions-alone)
- [87: How do you deal with a team member who keeps missing deadlines?](#87-how-do-you-deal-with-a-team-member-who-keeps-missing-deadlines)
- [88: What is the role of a tech lead during planning?](#88-what-is-the-role-of-a-tech-lead-during-planning)
- [89: How do you estimate work well?](#89-how-do-you-estimate-work-well)
- [90: What should a tech lead do when a project is late?](#90-what-should-a-tech-lead-do-when-a-project-is-late)
- [91: How do you mentor someone who is more senior than you?](#91-how-do-you-mentor-someone-who-is-more-senior-than-you)
- [92: How do you build trust with a new team?](#92-how-do-you-build-trust-with-a-new-team)
- [93: How do you handle a team that does not want to change how they work?](#93-how-do-you-handle-a-team-that-does-not-want-to-change-how-they-work)
- [94: What is a guild lead's job?](#94-what-is-a-guild-leads-job)
- [95: How do you handle a code review that becomes a fight?](#95-how-do-you-handle-a-code-review-that-becomes-a-fight)
- [96: What is a good way to share a long technical update?](#96-what-is-a-good-way-to-share-a-long-technical-update)
- [97: What are some signs that a team's process is hurting people?](#97-what-are-some-signs-that-a-teams-process-is-hurting-people)
- [98: How do you help a team learn from a failed project?](#98-how-do-you-help-a-team-learn-from-a-failed-project)
- [99: What is a spike in agile work?](#99-what-is-a-spike-in-agile-work)
- [100: How do you keep your own skills sharp as a tech lead?](#100-how-do-you-keep-your-own-skills-sharp-as-a-tech-lead)

### Advanced Questions (101-150)

- [101: You inherit a team with a messy codebase and low morale. What do you do first?](#101-you-inherit-a-team-with-a-messy-codebase-and-low-morale-what-do-you-do-first)
- [102: A staff engineer with no direct reports needs to migrate five teams to a new platform. How do they lead it?](#102-a-staff-engineer-with-no-direct-reports-needs-to-migrate-five-teams-to-a-new-platform-how-do-they-lead-it)
- [103: How do you handle a senior engineer who is very skilled but treats others badly?](#103-how-do-you-handle-a-senior-engineer-who-is-very-skilled-but-treats-others-badly)
- [104: Your team is split over which framework to use for a new product. How do you decide?](#104-your-team-is-split-over-which-framework-to-use-for-a-new-product-how-do-you-decide)
- [105: A reorg moves your team to a new group with unclear ownership. What do you do?](#105-a-reorg-moves-your-team-to-a-new-group-with-unclear-ownership-what-do-you-do)
- [106: Leadership wants a full rewrite of a core system. You think a gradual change is safer. How do you respond?](#106-leadership-wants-a-full-rewrite-of-a-core-system-you-think-a-gradual-change-is-safer-how-do-you-respond)
- [107: You have a technical vision that the team does not buy into. What now?](#107-you-have-a-technical-vision-that-the-team-does-not-buy-into-what-now)
- [108: How do you grow an engineering team from five people to twenty?](#108-how-do-you-grow-an-engineering-team-from-five-people-to-twenty)
- [109: You want to change the engineering culture from heroic firefighting to planned work. How do you start?](#109-you-want-to-change-the-engineering-culture-from-heroic-firefighting-to-planned-work-how-do-you-start)
- [110: How do you design a career ladder for a new engineering organization?](#110-how-do-you-design-a-career-ladder-for-a-new-engineering-organization)
- [111: How do you reduce the risk of a team with a very low bus factor?](#111-how-do-you-reduce-the-risk-of-a-team-with-a-very-low-bus-factor)
- [112: You are asked to lead a code review process where one reviewer is harsh and hurts morale. What do you do?](#112-you-are-asked-to-lead-a-code-review-process-where-one-reviewer-is-harsh-and-hurts-morale-what-do-you-do)
- [113: How do you mentor engineers across different time zones?](#113-how-do-you-mentor-engineers-across-different-time-zones)
- [114: How do you build succession plans for a tech lead?](#114-how-do-you-build-succession-plans-for-a-tech-lead)
- [115: How do you manage up when your boss does not understand the technical problem?](#115-how-do-you-manage-up-when-your-boss-does-not-understand-the-technical-problem)
- [116: The tech lead and the engineering manager disagree on a hiring decision for the team. How do you resolve it?](#116-the-tech-lead-and-the-engineering-manager-disagree-on-a-hiring-decision-for-the-team-how-do-you-resolve-it)
- [117: How do you promote a senior engineer to staff engineer?](#117-how-do-you-promote-a-senior-engineer-to-staff-engineer)
- [118: How do you decide when to stop a project?](#118-how-do-you-decide-when-to-stop-a-project)
- [119: How do you avoid the sunk cost trap in a long-running project?](#119-how-do-you-avoid-the-sunk-cost-trap-in-a-long-running-project)
- [120: You are asked to manage a team of contractors from an outside company. What do you watch for?](#120-you-are-asked-to-manage-a-team-of-contractors-from-an-outside-company-what-do-you-watch-for)
- [121: How do you rebuild trust after a failed product launch?](#121-how-do-you-rebuild-trust-after-a-failed-product-launch)
- [122: How do you set up a culture of good postmortems?](#122-how-do-you-set-up-a-culture-of-good-postmortems)
- [123: What is your role as a tech lead during a major outage that lasts for hours?](#123-what-is-your-role-as-a-tech-lead-during-a-major-outage-that-lasts-for-hours)
- [124: How do you reduce deployment risk through leadership and not only tooling?](#124-how-do-you-reduce-deployment-risk-through-leadership-and-not-only-tooling)
- [125: How would you evaluate whether a tech lead is doing a good job?](#125-how-would-you-evaluate-whether-a-tech-lead-is-doing-a-good-job)
- [126: How does Conway's law apply to team design?](#126-how-does-conways-law-apply-to-team-design)
- [127: What are team topologies, and how would you use them?](#127-what-are-team-topologies-and-how-would-you-use-them)
- [128: How do you set up a platform team so it helps and does not become a blocker?](#128-how-do-you-set-up-a-platform-team-so-it-helps-and-does-not-become-a-blocker)
- [129: What is inner source, and how can a tech lead encourage it?](#129-what-is-inner-source-and-how-can-a-tech-lead-encourage-it)
- [130: How do you reduce cognitive load for a team that owns too many systems?](#130-how-do-you-reduce-cognitive-load-for-a-team-that-owns-too-many-systems)
- [131: How do you set a hiring bar that is high but fair?](#131-how-do-you-set-a-hiring-bar-that-is-high-but-fair)
- [132: How do you run a calibration meeting for performance reviews?](#132-how-do-you-run-a-calibration-meeting-for-performance-reviews)
- [133: How do you respond when a valued engineer resigns?](#133-how-do-you-respond-when-a-valued-engineer-resigns)
- [134: How do you work to reduce attrition on your team?](#134-how-do-you-work-to-reduce-attrition-on-your-team)
- [135: How do you handle equity in code review across the team?](#135-how-do-you-handle-equity-in-code-review-across-the-team)
- [136: How do you spot and address bias in promotion decisions?](#136-how-do-you-spot-and-address-bias-in-promotion-decisions)
- [137: How do you onboard engineers remotely in a way that works?](#137-how-do-you-onboard-engineers-remotely-in-a-way-that-works)
- [138: How do you run an internal guild or community of practice that lasts?](#138-how-do-you-run-an-internal-guild-or-community-of-practice-that-lasts)
- [139: How do you measure the impact of mentoring?](#139-how-do-you-measure-the-impact-of-mentoring)
- [140: Your team wants to adopt a new tool that the company has not approved. What do you do?](#140-your-team-wants-to-adopt-a-new-tool-that-the-company-has-not-approved-what-do-you-do)
- [141: How do you lead a team through a difficult change in direction?](#141-how-do-you-lead-a-team-through-a-difficult-change-in-direction)
- [142: How do you think about ethics as a technical leader?](#142-how-do-you-think-about-ethics-as-a-technical-leader)
- [143: How do you manage a team that is spread across several products with competing priorities?](#143-how-do-you-manage-a-team-that-is-spread-across-several-products-with-competing-priorities)
- [144: What is a good way to handle a critical technical decision made by someone above you that you disagree with?](#144-what-is-a-good-way-to-handle-a-critical-technical-decision-made-by-someone-above-you-that-you-disagree-with)
- [145: How would you structure a system design interview to test leadership skills, not only coding?](#145-how-would-you-structure-a-system-design-interview-to-test-leadership-skills-not-only-coding)
- [146: How do you help a team that is high-performing but has a low sense of belonging?](#146-how-do-you-help-a-team-that-is-high-performing-but-has-a-low-sense-of-belonging)
- [147: How do you decide between hiring a senior engineer and growing a junior one?](#147-how-do-you-decide-between-hiring-a-senior-engineer-and-growing-a-junior-one)
- [148: How do you prepare a team for a major change in technology that they have not used before?](#148-how-do-you-prepare-a-team-for-a-major-change-in-technology-that-they-have-not-used-before)
- [149: How do you handle a situation where your team's work is not visible to leaders?](#149-how-do-you-handle-a-situation-where-your-teams-work-is-not-visible-to-leaders)
- [150: How do you end a tech lead's tenure on a team well?](#150-how-do-you-end-a-tech-leads-tenure-on-a-team-well)

---

# Easy Questions (1-50)

## 1: What does a tech lead do?

A tech lead is an engineer who owns the technical direction of a team or a project. They make sure the team builds the right thing in a sound way, and they stay hands-on enough to review code and make design choices. Unlike a manager, a tech lead usually does not own hiring, pay, or performance reviews. Their main job is to help the team make good technical decisions and ship work.

## 2: How is a tech lead different from an engineering manager?

A tech lead focuses on the technical side of the work: architecture, code quality, and the way the team solves problems. An engineering manager focuses on people: hiring, careers, feedback, and team health. In some companies one person does both, but many teams split the two roles so each one can go deeper. A good tech lead and a good manager work closely together.

## 3: What is a staff engineer?

A staff engineer is a senior individual contributor who works on the hardest technical problems across a group of teams. Staff engineers are expected to influence direction without having a team that reports to them. They often write design docs, set technical standards, and help other engineers grow. The role is usually one or two levels above senior engineer.

## 4: What is the difference between a senior engineer and a staff engineer?

A senior engineer is expected to own large features and deliver them well inside one team. A staff engineer is expected to own problems that span several teams, such as a platform migration or a shared architecture. The staff engineer scope is wider, and the work is more about direction and alignment than writing the most code. Both roles stay technical.

## 5: What is the principal engineer track?

Some companies have a career path above staff engineer called principal engineer. Principals work on the most important technical problems for the whole company, often for years at a time. The scope is usually the whole organization, and the impact comes from setting direction and making rare, high-stakes calls. Titles vary a lot between companies, so it is good to check the actual expectations.

## 6: What is mentoring?

Mentoring is a longer relationship in which a more experienced person shares advice, context, and perspective with someone who is less experienced. The mentor helps the other person grow in their career and skills over months or years. A mentor does not have to be the person's manager, and the goals are usually about long-term growth. Mentoring is a two-way relationship, and mentors often learn new things too.

## 7: What is coaching, and how does it differ from mentoring?

Coaching is more focused and short-term than mentoring. A coach helps someone reach a specific goal, such as improving a skill or handling a certain type of meeting. The coach asks questions and helps the person find their own answers instead of just giving advice. Coaching and mentoring can both happen in the same relationship.

## 8: Why do teams do code reviews?

Code reviews catch bugs before they reach production, spread knowledge about the codebase, and keep the code style consistent. They also help junior engineers learn from more senior people. A good review is about the code, not the person who wrote it. Reviews work best when they are quick, kind, and specific.

## 9: What makes a good code review comment?

A good review comment explains what the problem is and why it matters. It is specific and points to a line or an example, and it often suggests a way forward. Phrasing such as "What do you think about using a map here?" invites discussion, while "This is wrong" does not help much. Marking small style points as optional helps the author see what matters most.

## 10: What is the SBI model for feedback?

SBI stands for Situation, Behavior, and Impact. You describe the situation where something happened, the specific behavior you saw, and the effect it had on the team or the work. Because the feedback sticks to facts and effects, it is easier for the other person to hear it without getting defensive. SBI is a simple way to give feedback that is clear and fair.

## 11: What is delegation, and why does it matter for a tech lead?

Delegation means giving someone else ownership of a task or decision, along with the authority to make it happen. A tech lead who does everything becomes a bottleneck and stops other people from growing. Good delegation gives clear goals, enough context, and a way to check progress without taking over the work. It also means accepting that the other person may do some things differently than you would.

## 12: What is psychological safety?

Psychological safety is a team climate where people feel safe to speak up, ask questions, admit mistakes, and disagree without fear of punishment or embarrassment. Teams with high psychological safety find problems earlier because people share bad news. A tech lead builds this by listening well, responding calmly to bad news, and thanking people for raising concerns. It is a base for good engineering work.

## 13: What is a one-on-one meeting?

A one-on-one is a regular private meeting between a manager or lead and one team member. It is a time for the team member to talk about progress, blockers, growth, and anything on their mind. The meeting belongs to the team member, so they should set the agenda as much as possible. Regular one-on-ones build trust and give early warning of problems.

## 14: How do you onboard a new engineer to a team?

Start with a clear plan for the first week, including access to tools, a list of people to meet, and a small first task. Give the new hire a buddy who can answer everyday questions. Write down or update the setup guide so the next person has an easier time. Check in often in the first month and agree on what success looks like by 30, 60, and 90 days.

## 15: What is a technical vision?

A technical vision is a clear description of where the team's systems and practices should go over the next one to three years. It gives people a shared direction so they can make local decisions that fit together. A good vision is short, makes trade-offs clear, and names the problems it is trying to solve. It should change when the facts change.

## 16: What is an architecture decision record?

An architecture decision record, or ADR, is a short document that records one important technical decision. It usually covers the context, the options that were considered, the decision that was made, and the consequences. ADRs are stored with the code so future engineers can see why things are the way they are. They are easy to write and very useful later.

## 17: What is a design doc or RFC?

A design doc, sometimes called an RFC, is a written proposal for a technical change. It explains the problem, the proposed solution, the alternatives, and the risks. Other engineers read it and leave comments before the team starts building. Writing things down helps the team agree before work begins and gives a record of the reasoning.

## 18: What is pair programming?

Pair programming means two engineers work on the same code at the same time, usually at one computer. One person drives by typing, and the other navigates and reviews each step. It spreads knowledge quickly and can catch mistakes early. Teams often use pairing for onboarding, hard problems, and tricky parts of the codebase.

## 19: What is a bus factor?

The bus factor is the number of people who would have to leave, for example by being hit by a bus, before a project would be in serious trouble. A low bus factor means only one or two people understand a system. A tech lead reduces it by sharing knowledge, rotating ownership, and writing things down. A bus factor of one is a risk worth fixing.

## 20: What is a blameless postmortem?

A blameless postmortem is a written review of an incident that focuses on what happened and why, not on who caused it. The team looks at the system, the process, and the signals that were missed. People who were involved can speak openly because they will not be punished for mistakes. The goal is to learn and prevent the same problem from happening again.

## 21: What is technical debt?

Technical debt is the extra future work that comes from taking shortcuts or choosing quick solutions today. Some debt is a smart trade-off, such as shipping a simple version to learn from users. Other debt builds up from neglect and makes the code harder to change. A tech lead should track debt, explain its cost to others, and plan time to pay it down.

## 22: How should a tech lead run a sprint planning meeting?

Before the meeting, the tech lead should know the goals and have the main tasks broken down enough to discuss. In the meeting, the team talks through each task, asks questions, and agrees on what is realistic. The tech lead should let the team estimate and commit, and should step in only to clear up scope. The meeting ends with a clear list of what the team is doing and why.

## 23: What is a retrospective?

A retrospective is a regular meeting where the team looks back at the last period of work and talks about what went well, what did not, and what to change. It is a safe place to raise problems with process, tools, or teamwork. Good retros end with one or two concrete actions that have an owner. Without follow-up, retros quickly become a waste of time.

## 24: How do you give praise that helps?

Good praise is specific, timely, and tied to a behavior or result. Saying "Your design doc made the trade-offs clear, and it saved us two meetings" tells the person what to repeat. Vague praise like "Good job" is nice to hear but does not help people grow. Public praise works well for team wins, and private praise is often better for personal growth.

## 25: What is a career ladder?

A career ladder is a set of levels that describe what is expected at each stage of an engineering career. It usually covers skills, scope of work, and impact on the team and the company. A good ladder helps engineers understand what they need to do to get promoted. It also helps managers make fair decisions about pay and promotion.

## 26: What is a sponsor, and how is it different from a mentor?

A mentor gives advice and perspective. A sponsor uses their own influence to help someone get a chance, such as a stretch project or a promotion. Sponsors speak up for people in rooms where those people are not present. Everyone benefits from mentors, but people from underrepresented groups often gain the most from sponsors.

## 27: Why should a tech lead keep writing code?

Staying close to the code keeps the tech lead's decisions grounded in reality. It also helps them review changes with real understanding and stay credible with the team. The tech lead should choose work that does not block others, such as a spike, a tool, or a fix in a hard area. Writing too much code can become a bottleneck, so the balance needs care.

## 28: How do you decide what to say no to?

Start by asking what the team's main goal is this quarter. Any request that does not help that goal should be questioned, and the tech lead can say no or suggest a later date. A good no comes with a reason and an alternative, such as "We can do this after the migration, and here is what it would replace." Saying no clearly is kinder than saying yes and missing the deadline.

## 29: What is an engineering manager's most important job?

Most experienced leaders would say it is helping people do their best work and grow in their careers. This includes setting clear expectations, giving honest feedback, and removing things that get in the way. The manager also protects the team from distractions so they can focus. If the people are healthy and growing, the delivery usually follows.

## 30: What is a team charter or working agreement?

A team charter is a short document that says how the team works together. It covers things like meeting times, how to handle urgent requests, how code review works, and how decisions get made. Teams write these agreements together so everyone has a say. Revisiting the charter every few months helps keep it useful.

## 31: What is a 30-60-90 day plan?

A 30-60-90 day plan is a shared list of goals for a new hire or a new leader at three points in their first three months. Early goals are about learning people, systems, and the codebase. Later goals focus on owning real work and making a visible contribution. The plan gives both sides a way to see progress and spot problems early.

## 32: How do you handle a team member who is struggling?

Start with a private, curious conversation to understand what is going on. The problem could be skill, workload, life outside work, or a lack of clear goals, and each one needs a different response. Agree on specific steps and a date to check in. Keep a record of what was agreed so both sides can see progress.

## 33: What is burnout, and what are the warning signs?

Burnout is a state of long-term exhaustion and low motivation caused by stress at work that is not managed. Warning signs include working late every day, missing breaks, getting irritable, and losing interest in work that used to feel good. A tech lead should watch for these signs and talk about workload openly. Fixing burnout usually means changing priorities, not just taking a holiday.

## 34: What is imposter syndrome?

Imposter syndrome is the feeling that you are not as capable as others think, even when you have clear evidence of your skill. Many engineers feel it, especially after a promotion or when joining a new team. A tech lead can help by naming it as normal and by pointing to real examples of the person's work. Saying "I was not sure either the first time" can help a lot.

## 35: What is a stand-up meeting for?

A stand-up is a short daily meeting where the team shares progress, plans for the day, and blockers. Its main purpose is to find problems early, not to report status to a manager. Keeping it to about fifteen minutes stops it from becoming a long status update. A tech lead should step in when blockers are raised and help solve them after the meeting.

## 36: How do you run a design review?

Send the design doc to reviewers in advance, with a clear question for each reviewer. The meeting should focus on the open questions and the trade-offs, not on reading the doc out loud. The author presents the main points, the reviewers challenge the design, and the group agrees on next steps. Someone should write down the decisions and open items at the end.

## 37: What is a bike-shedding problem?

Bike-shedding is when a team spends a lot of time on small, easy topics and very little on the big, hard ones. The name comes from a story about a committee that argued about the color of a bike shed for longer than it discussed a nuclear plant. A tech lead can stop it by naming the pattern, setting time limits, and moving on when a decision is good enough.

## 38: What does it mean to be a good listener as a tech lead?

Good listening means hearing the whole message before you respond, and asking questions to check you understood. It means letting people finish, noticing what they are not saying, and thinking about their point of view. Listening well helps people trust you with bad news and helps you make better decisions. It is one of the most useful skills a lead can practice.

## 39: What is a roadmap?

A roadmap is a plan that shows what the team expects to work on over the next few months or quarters. It gives an order to the work and helps others see what is coming. A good roadmap is a plan, not a promise, and it should change when the facts change. Technical work such as upgrades and debt should appear on it next to product features.

## 40: How do you keep a team focused?

Limit work in progress so people finish things before starting new ones. Set clear goals for each sprint or quarter and say what is not in scope. Protect time for deep work by reducing unnecessary meetings and interruptions. A tech lead should also filter urgent requests so the team is not pulled in all directions.

## 41: What is knowledge sharing in an engineering team?

Knowledge sharing is the work of making useful information about the code, the systems, and the decisions available to everyone. It includes tech talks, written docs, code walkthroughs, and pairing sessions. Good knowledge sharing reduces the bus factor and helps new people become productive faster. A tech lead should make time for it in the team plan.

## 42: What is a brown bag session?

A brown bag is an informal talk where someone shares an idea, a tool, or a project with colleagues during a lunch break. People bring their own food, which is where the name comes from. Brown bags are a cheap way to spread knowledge and get engineers to practice presenting. They work best when they are regular and short.

## 43: What is an engineering guild or community of practice?

A guild is a group of people across teams who share an interest, such as testing, frontend, or security. The group meets regularly to share practices, tools, and lessons learned. Guilds help keep standards consistent across teams that do not work together every day. They are usually voluntary, so they need an active organizer to stay alive.

## 44: What should a tech lead do during an incident?

The tech lead should focus on coordinating the response and helping the team make good decisions under pressure. Someone else, often an incident commander, can handle communication with stakeholders. The tech lead should keep the team calm, ask for updates, and decide whether to roll back or keep going. After the incident, they should make sure there is a blameless postmortem with clear follow-up tasks.

## 45: What is an on-call rotation?

An on-call rotation is a schedule where engineers take turns being responsible for responding to production alerts outside normal working hours. A fair rotation spreads the load evenly and does not put the same person on call all the time. Teams should have clear runbooks, good alerts, and time off after heavy on-call weeks. The tech lead should watch the health of the rotation and fix alerts that wake people up for no reason.

## 46: What is a runbook?

A runbook is a written guide that explains how to handle a known problem in a system. It usually lists the symptoms, the steps to check, and the steps to fix the issue. Good runbooks make on-call work easier, especially for people who did not build the system. They should be tested and updated after each incident.

## 47: How do you make hiring decisions fairer?

Use a structured interview process with the same questions for every candidate and a clear scoring guide. Train interviewers to look for evidence rather than gut feelings. Have several people interview each candidate and compare notes before the final decision. Fair hiring also means checking for bias in job posts and in who gets invited to interview.

## 48: What is a hiring loop?

A hiring loop is the set of interviews a candidate goes through before a decision is made. It usually includes a technical interview, a system design interview, and a behavioral or culture interview. Each interviewer checks a specific skill and writes down their score and evidence. A good loop saves time by giving each interviewer a clear focus.

## 49: What is a performance review?

A performance review is a formal conversation, usually once or twice a year, that looks back at what someone did and how they did it. It should include specific examples, clear strengths, and areas to grow. The review should not contain surprises, because feedback should be given throughout the year. A good review also sets goals for the next period.

## 50: What is a development plan?

A development plan is a written list of goals and steps that help someone grow in their role or career. It might include skills to learn, projects to take on, and people to learn from. The plan should be reviewed regularly and updated as goals change. A tech lead can use it to match stretch work to each person's interests.

# Moderate Questions (51-100)

## 51: How do you influence a team without having formal authority?

Start by building trust through good work and by being easy to work with. Use data, examples, and clear written proposals to make your case, and listen to the concerns of the people you want to convince. Find allies early and let them help shape the idea. Accept that people may choose another path, and be ready to try a small experiment instead of forcing a big change.

## 52: How do you handle disagreement with another senior engineer?

Make sure you both agree on the problem before you talk about solutions. Ask questions to understand the reasoning behind their view, and say what would change your mind. Write down the options and the trade-offs so the decision is based on facts. If you still cannot agree, take it to the person who owns the decision, and then commit to that choice.

## 53: What does "disagree and commit" mean?

Disagree and commit means you share your concerns openly, and then once a decision is made, you support it fully. You do not keep arguing in hallways or quietly slow the work down. The team gets the benefit of your honest input, and the decision still moves forward. It works only when the decision-making process was fair and open.

## 54: How do you run an RFC process?

Publish a clear template and a short guide that explains when an RFC is needed. Authors share the draft with a set window for comments, usually a week or two. A named decision maker reads the comments, makes the call, and writes down the result. The process should be fast enough that people use it, and it should be kept for changes that are large or hard to reverse.

## 55: How do you keep code review turnaround fast?

Set a team goal for how long a review should wait, such as one working day for the first response. Keep pull requests small, so they are easier and quicker to review. Mark reviews that are blocking others so they get attention first. Watch the review queue in standups, and if one person is always the bottleneck, share the load.

## 56: What is a nit label in code review?

A nit is a small comment about something minor, such as naming or formatting, that the author can take or leave. Marking a comment as a nit tells the author that it does not block the merge. This keeps reviews focused on real problems and reduces stress for the author. Some teams use prefixes like "nit:" or "optional:" to make this clear.

## 57: How do you build a healthy code review culture?

Make reviews a normal part of the work, not a gate that people try to get past. Agree on what reviewers should look for, such as correctness, tests, and clarity. Thank people for good reviews and do not punish authors for mistakes they made in good faith. Share examples of great reviews so the team learns what good looks like.

## 58: How should you handle a large pull request?

Ask the author to split it into smaller pull requests that each do one thing. If that is not possible, schedule a walkthrough so the author can explain the change in person. Focus the review on the design and the risks, and accept that some parts may get a lighter review. Large pull requests often hide bugs, so the team should try to avoid them.

## 59: How do you delegate a task that you care a lot about?

Share your goals and the reasons the task matters, but let the person choose how to reach them. Agree on checkpoints so you can see progress without micromanaging. Expect the result to be different from what you would have done, and judge it by whether it meets the goal. Give feedback after the work is done, both on what went well and what to improve.

## 60: How do you grow a junior engineer?

Give them tasks that stretch them a little beyond what they can do alone, and offer support when they need it. Pair with them on hard problems and explain your thinking out loud. Review their work with care and explain why, not just what to change. Give them chances to present their work and make decisions, so they build confidence.

## 61: How do you give difficult feedback?

Prepare by writing down the specific behavior, the impact, and what you want to change. Choose a private place and a calm time, and start by saying why you want to talk. Ask for the other person's view, and listen before you respond. Agree on next steps and a time to check in again.

## 62: What is a performance improvement plan?

A performance improvement plan, or PIP, is a formal document that sets clear goals and a time frame to fix performance problems. It should list the specific gaps, the expected changes, and the support the company will give. Regular check-ins show progress or the lack of it. A PIP should be fair and honest, and it should be used only after earlier feedback has not worked.

## 63: How do you give someone a stretch assignment?

Pick work that is a little beyond the person's current skill but still achievable with support. Explain why you chose them and what success looks like. Set up check-ins and make it clear that they can ask for help. Afterward, talk about what they learned, what was hard, and what they would do next time.

## 64: How do you decide between build and buy?

Start by listing the problem, the must-have features, and the cost of getting it wrong. Compare the cost of building and running a custom solution with the cost of a vendor or open-source tool, including time, support, and lock-in. Think about whether the capability is a core part of your product or a support function. Write down the decision and the reasons so it can be revisited later.

## 65: How do you manage scope creep?

Keep a written definition of done for each project and check new requests against it. When someone asks for something new, ask what they would remove to make room, or what the trade-off is. Split large asks into a first phase and later phases. Make the cost of changes visible to the people who asked for them.

## 66: How do you work with a product manager on priorities?

Build a shared understanding of the goals, the users, and the constraints before debating features. Bring technical facts about cost, risk, and time, and explain them in terms of the product goals. Agree on how to handle requests that come in mid-sprint. Respect that the product manager owns what to build while you own how to build it.

## 67: How do you say no to a senior executive?

Be clear, respectful, and specific. Explain the risk or the cost of the request and what it would push out of the plan. Offer options, such as a smaller version, a later date, or a trade with another item. If the decision still goes against the team, make sure the trade-off is written down so it is visible.

## 68: What is a technical debt budget?

A technical debt budget is an agreed share of the team's capacity, such as 20 percent, that goes to paying down debt each quarter. It makes debt work part of normal planning instead of something that only gets done in emergencies. The team can use the budget on refactors, tests, upgrades, and tooling. Tracking the budget helps show leaders the value of the work.

## 69: How do you handle a team that depends on another team's work?

Map the dependency early and write down what each team needs and when. Agree on an interface or contract so both teams can work without waiting. Meet regularly to check progress and risks, and flag delays as soon as they appear. If the dependency keeps causing problems, talk to leaders about changing the team setup.

## 70: What is an architecture decision review?

An architecture decision review is a meeting where a group checks a major technical choice before it is made or after it has been in use. It looks at the context, the options, and the risks, and it asks whether the decision still holds. A review gives people a chance to raise concerns that a single author might miss. It works best when it is short and focused.

## 71: How do you track team health?

Use a mix of signals, such as how often people are blocked, how long reviews take, how often incidents happen, and how people feel in surveys or one-on-ones. Share the results with the team and ask what they think the numbers mean. Avoid using one metric as a score for individuals. Look for trends over several months, not single data points.

## 72: What are DORA metrics?

DORA metrics are four measures of software delivery from the DevOps Research and Assessment program: deployment frequency, lead time for changes, change failure rate, and time to restore service. Together they show how fast a team ships and how stable its systems are. They are useful as a starting point for talking about delivery health. They should not be used to rank individual engineers.

## 73: What is Goodhart's law, and why does it matter for leads?

Goodhart's law says that when a measure becomes a target, it stops being a good measure. If a team is judged only by the number of tickets closed, people may close easy tickets and skip hard ones. A tech lead should choose a few measures that reflect real outcomes and watch for gaming. Metrics should start conversations, not end them.

## 74: How do you run a career conversation?

Ask the person what they want from their career in the next one to two years, and listen without judging. Compare their goals with the expectations of the next level, and point out the gaps. Agree on a few concrete steps and who will help with each one. Follow up later to see what changed.

## 75: How do you prepare someone for promotion?

Make the expectations of the next level clear, and check how the person is doing against them. Give them chances to work at that level, such as leading a project or mentoring others. Ask other people who work with them for feedback and share it with the person. Be honest if they are not ready yet, and say what they still need to show.

## 76: What should you look for when interviewing a candidate for a tech lead role?

Look for proof that they have made good technical decisions and explained the trade-offs. Ask about times they helped others grow, and listen for specific examples rather than general claims. Check how they handled disagreement and how they communicated with people outside engineering. A good tech lead candidate is strong in the code and also in how they work with others.

## 77: How do you run a reference check?

Ask the candidate for references who have worked closely with them in the past year or two. Ask open questions about strengths, growth areas, and how the person handled hard situations. Compare the answers with what you saw in the interviews. Be careful to avoid questions that could lead to discrimination, and keep the notes factual.

## 78: How do you manage a remote engineering team?

Write things down so that people can find information without waiting for a meeting. Agree on working hours overlap and response times, and respect time zones when scheduling. Make an effort to build relationships, with regular video calls and informal time together. Check in more often on how people are doing, because it is easier to miss problems at a distance.

## 79: How do you use asynchronous communication well?

Write clear messages that include the context, the question, and the deadline. Use documents and threads for decisions, and keep meetings for discussion that needs back-and-forth. Respond within a time that the team has agreed on, and say when you will be away. Good async work means people can make progress without waiting for everyone to be online.

## 80: How do you reduce knowledge silos?

Rotate people across parts of the system, especially during on-call and during planned work. Ask people to pair on tasks outside their normal area. Write docs for each system and keep them updated after changes. Make it a goal that at least two people can handle every important part of the code.

## 81: When is pairing better than mobbing?

Pairing works well for two people who need to share context on a task. Mobbing, or mob programming, involves the whole team working on one task at the same time, with one person typing and others taking turns. Mobbing is useful for hard problems, onboarding, and building shared understanding. It can feel slow for simple tasks, so teams should choose based on the work.

## 82: How do you handle a hero engineer who fixes everything?

Hero culture can hide problems, because the team does not learn to solve them alone. Ask the hero to share what they know, document the fix, and walk others through it. Move urgent work to a rota so that more people build the skill. Recognize the hero's work, but also make it clear that you want the team to be able to do this without one person.

## 83: How do you communicate an outage to executives?

Send a short message as soon as you know the impact, even if the cause is not clear yet. Say what users see, what the team is doing, and when the next update will come. Avoid technical jargon, and do not guess at the cause or the time to fix it. After the outage, share a summary and the follow-up plan.

## 84: What is a tech strategy document?

A tech strategy is a short written plan that explains the main technical choices for the next one to three years and why they were made. It usually covers the platform, the main risks, the investments, and the principles the team follows. It differs from a roadmap, which lists the work, and from a vision, which describes the goal. Strategy documents help align many teams on the same direction.

## 85: How do you make sure a new idea gets a fair hearing?

Write the idea in a short doc that explains the problem it solves and the trade-offs. Share it with the people who will be affected and ask for their input. Set a clear time when a decision will be made. Make sure the person who had the idea knows how the decision was reached, even if it was not accepted.

## 86: How do you avoid making decisions alone?

Ask the people who will live with the decision to take part, especially those who see the problem most closely. Use a simple method, such as writing a proposal and collecting comments, to gather input. Make sure someone is clearly responsible for the final choice. Explain the decision and the reasons when it is made.

## 87: How do you deal with a team member who keeps missing deadlines?

Start by checking whether the deadlines were clear and realistic. Ask the person what is getting in the way, and look for workload, unclear goals, or skill gaps. Agree on a plan with smaller steps and regular check-ins. If the pattern continues, be direct about the impact and about what happens next.

## 88: What is the role of a tech lead during planning?

The tech lead helps turn product goals into technical work the team can estimate and plan. They point out risks, dependencies, and parts of the system that need more design. They make sure the plan includes time for testing, debt, and on-call. They also help the team say no or push back when the scope is too big.

## 89: How do you estimate work well?

Break the work into small tasks and compare each one to similar work the team has done before. Give a range, not a single date, and say what could change the estimate. Include time for review, testing, and deployment. Track actual results so the next estimate is better.

## 90: What should a tech lead do when a project is late?

Find out early and tell stakeholders as soon as the risk is clear. Look at the remaining scope and decide what to cut, delay, or add resources to, with the product owner. Explain the trade-offs honestly, and avoid promising a new date until the team has a clear plan. After the project, look at why it slipped so the next one goes better.

## 91: How do you mentor someone who is more senior than you?

Mentoring can go both ways, so ask them what they know that you could learn. Be honest about what you know and do not know, and ask for their view on hard problems. Focus the conversation on the goals you both care about, such as improving a system or a process. The relationship works best when both people gain something.

## 92: How do you build trust with a new team?

Listen first and learn how the team works before you suggest big changes. Keep your promises, even small ones, and let people see that you follow through. Share your own mistakes and what you learned from them. Give credit to the team and show that you want their input.

## 93: How do you handle a team that does not want to change how they work?

Start by understanding why. People often resist change when they do not see the benefit, when they were not part of the decision, or when they have been hurt by past changes. Try a small, time-limited experiment and agree on how to measure the result. Involve the people most affected in the design of the change.

## 94: What is a guild lead's job?

A guild lead keeps a community of practice active across teams. They plan meetings, find speakers, collect questions, and track what the group is working on. They also link the guild's work to the company's goals so people see the value. Guild leads need time in their plan, or the role becomes unpaid extra work.

## 95: How do you handle a code review that becomes a fight?

Move the conversation out of the comments and into a short call or a meeting. Restate the problem and the goal of the change, and ask each person to explain their view. Agree on the decision or on a way to test the options. Once the call is over, write a short summary in the review so everyone sees the outcome.

## 96: What is a good way to share a long technical update?

Start with a short summary that says what changed, why it matters, and what is needed from the reader. Use headings and short sections so people can skim. Put the details in an appendix or a linked doc. Ask for feedback by a specific date.

## 97: What are some signs that a team's process is hurting people?

Signs include people working late often, a lot of rework, long review queues, and people avoiding meetings. Other signs are quiet people who stop speaking up, and frequent last-minute changes. A tech lead should look at these signals and ask the team what is causing them. Small process changes can often help a lot.

## 98: How do you help a team learn from a failed project?

Hold a retrospective that focuses on what happened and why, without blaming individuals. Write down the decisions that led to the failure and what the team would do differently. Share the lessons with other teams so they do not repeat the same mistakes. Thank people for being honest about what went wrong.

## 99: What is a spike in agile work?

A spike is a short time-boxed task used to research a problem or test an idea before committing to a plan. The goal is to answer a specific question, such as whether a library can handle the load. Spikes end with a short write-up of what was learned and a recommendation. They help teams reduce risk before they estimate large work.

## 100: How do you keep your own skills sharp as a tech lead?

Set aside time each week for hands-on work, such as code reviews, prototypes, or small fixes. Read the code and the docs of the systems you are responsible for. Learn from peers in other companies through talks, books, and community events. Ask your team for feedback on how you are doing, and act on it.

# Advanced Questions (101-150)

## 101: You inherit a team with a messy codebase and low morale. What do you do first?

Spend the first few weeks listening and learning. Talk one-on-one with each person about what works, what hurts, and what they would fix first. Look at the incident history, the delivery numbers, and the biggest sources of pain. Pick one or two visible wins that reduce daily pain, and avoid announcing a big rewrite before you understand the system.

## 102: A staff engineer with no direct reports needs to migrate five teams to a new platform. How do they lead it?

Start with a clear problem statement and a written plan that shows the benefits and the costs for each team. Find one team willing to go first and make the migration work there, so the plan is based on real results. Build tooling and docs that make the change easy, because the cost of migration is the main reason teams resist. Use the managers of each team as partners, and make sure the work fits their roadmaps.

## 103: How do you handle a senior engineer who is very skilled but treats others badly?

Talk to them privately and describe specific behavior and its impact on others, using clear examples. Explain that technical skill does not excuse harm, and that the team's health is part of the job. Set clear expectations and follow up with real consequences if the behavior continues. Protect the people who were affected, and do not let the person's skill be used as a reason to ignore the problem.

## 104: Your team is split over which framework to use for a new product. How do you decide?

Write down the options and the criteria that matter most, such as team skills, hiring, performance, and long-term support. Ask each side to make their case in a short written doc, and test the top options with a small spike. Agree on the decision rule before the test results come in, so the outcome is not argued over. Make the final call with a named owner and then commit to it as a team.

## 105: A reorg moves your team to a new group with unclear ownership. What do you do?

Find out what the new leaders expect and what they plan to change in the next few months. Write down the systems and work the team owns today, and ask where the boundaries are with nearby teams. Settle the unclear areas quickly, because gaps in ownership cause incidents and wasted effort. Keep the team informed, and say clearly what is known and what is still open.

## 106: Leadership wants a full rewrite of a core system. You think a gradual change is safer. How do you respond?

Ask what problem the rewrite is supposed to solve, and check whether that problem is about the code or about the team, process, or product. Show the risks of a full rewrite, such as long delays, feature freezes, and the cost of keeping two systems running. Propose a strangler approach where new parts are built and old parts are removed bit by bit, with clear milestones. If leadership still wants the rewrite, make sure the risks are written down and that there is a plan to limit them.

## 107: You have a technical vision that the team does not buy into. What now?

Find out which part they disagree with and why. Maybe the vision is good but the timing is wrong, or maybe it does not solve the problems they care about. Revise the vision with their input and test the most important parts with a small project. A vision that people do not believe in will not survive, so it is better to adjust it than to push harder.

## 108: How do you grow an engineering team from five people to twenty?

Hire ahead of need, and build a clear interview process before the hiring rush starts. Split the team into smaller groups with clear ownership, and make sure each group has a lead. Write down the norms for code review, releases, and on-call so new people can learn them quickly. Watch for communication problems, because the number of connections grows fast as the team grows.

## 109: You want to change the engineering culture from heroic firefighting to planned work. How do you start?

Show the cost of the firefighting in numbers, such as hours lost, incidents per month, and missed goals. Make small changes that reduce the need for heroics, such as better alerts, runbooks, and a rota for on-call. Protect time for planned reliability work and make it visible to leaders. Celebrate quiet weeks and the people who prevent problems, not only the ones who fix them.

## 110: How do you design a career ladder for a new engineering organization?

Start by describing the work that each role does, such as the scope, the complexity, and the influence on others. Define levels based on real examples from the best people you already have, and avoid writing levels that describe only tasks. Include both a technical path and a management path that have similar pay and status. Test the ladder with managers and a few engineers before publishing it.

## 111: How do you reduce the risk of a team with a very low bus factor?

Identify the systems that only one or two people understand, and add them to the plan. Set up pairing and rotation so others work in those areas over time. Write runbooks and design notes for the critical systems, and test that a new person can follow them. Make the knowledge transfer part of the goals for the people who hold it.

## 112: You are asked to lead a code review process where one reviewer is harsh and hurts morale. What do you do?

Look at the review comments with the team and agree on what good feedback looks like. Talk privately with the reviewer, and show them specific comments that could be worded in a kinder or clearer way. Give them a chance to change, and watch how the authors respond over time. If the behavior does not change, treat it as a conduct issue and act on it.

## 113: How do you mentor engineers across different time zones?

Schedule mentoring sessions at times that work for both people, even if it means one person meets early or late. Use recorded walkthroughs and written notes so that people can learn at their own pace. Set up a shared place for questions that others can read and answer. Check that the mentee has the same access to chances to lead and to present as people in the main office.

## 114: How do you build succession plans for a tech lead?

Name the skills the role needs and find two or three people who could grow into it. Give each one stretch work, such as running planning or leading a design review, and watch how they do. Share the context that the current lead has, such as vendor relationships and long-term plans. Make the plan visible to the team so that people know the role will not be left empty.

## 115: How do you manage up when your boss does not understand the technical problem?

Learn what your boss cares about, such as risk, cost, customers, or dates, and talk in those terms. Use simple analogies and avoid long technical details. Bring a short written summary with options and a recommendation. Keep your boss informed early so they are not surprised later.

## 116: The tech lead and the engineering manager disagree on a hiring decision for the team. How do you resolve it?

Agree on the criteria for the role first, so the disagreement is about evidence and not preference. Compare the notes from each interview and look for specific examples that support each view. Decide who has the final say on this kind of decision before you talk about the candidate. Once the decision is made, both should explain it the same way to the team.

## 117: How do you promote a senior engineer to staff engineer?

Check the work against the expectations of the staff level, such as impact across teams and influence on direction. Ask for input from peers and stakeholders outside the team, and look for evidence in design docs, incident work, and mentoring. Make sure the promotion case is written clearly, with examples that show the scope. Be honest if the person is not ready, and say what they still need to show.

## 118: How do you decide when to stop a project?

Set clear success criteria and checkpoints before the project starts. At each checkpoint, ask whether the expected value still justifies the remaining cost and risk. Think about the time already spent, but do not let it decide the matter, because that is the sunk cost trap. If you stop, write down what was learned and what can be reused.

## 119: How do you avoid the sunk cost trap in a long-running project?

Look only at the future costs and benefits when you decide whether to continue. Ask a person who did not start the project to review the decision, since they are less attached to it. Use regular checkpoints so the team does not wait until the end to see that the work is not working. Make it safe to say that a project should stop.

## 120: You are asked to manage a team of contractors from an outside company. What do you watch for?

Set clear goals, acceptance criteria, and a shared definition of done before work begins. Check the quality of the work early and often, using code review and demos. Make sure contractors know the team's norms and have the same access to information as employees. Watch for knowledge that stays with the contractor company, and plan how it will move to your team.

## 121: How do you rebuild trust after a failed product launch?

Be open about what went wrong and take ownership without making excuses. Explain what you learned and what changes you are making. Show the progress through small, reliable deliveries rather than big promises. Listen to the people who were most hurt by the failure and let them shape the next steps.

## 122: How do you set up a culture of good postmortems?

Start by writing a postmortem template and doing the first few yourself so others can see the standard. Focus the review on the system and the decisions, not on who made the mistake. Track the action items and check that they are done. Share the lessons widely and thank people who write honest postmortems.

## 123: What is your role as a tech lead during a major outage that lasts for hours?

Keep the team focused on the next step, and make sure someone is in charge of the response. Ask for regular short updates so you know the state without interrupting the people who are fixing it. Watch for fatigue and plan handoffs so people do not stay on for too long. After the outage, make sure the postmortem happens while people still remember the details.

## 124: How do you reduce deployment risk through leadership and not only tooling?

Agree as a team on the rules for releases, such as small changes, feature flags, and a clear rollback plan. Make it normal to say when a change is risky, and give people time to test and prepare. Review the failed deployments with the team and change the process when a pattern shows up. Tools help, but the habits of the team make the biggest difference.

## 125: How would you evaluate whether a tech lead is doing a good job?

Look at the team's results over time, such as delivery, quality, and how stable the systems are. Ask the team directly through anonymous surveys and one-on-ones about how clear the direction is and how well they are supported. Check whether other people have grown and whether they can make decisions without the lead. A good tech lead should make the team stronger, even when the lead is not in the room.

## 126: How does Conway's law apply to team design?

Conway's law says that the systems a company builds tend to copy the communication structure of the company. If three teams build one feature, the feature often ends up with three parts that are hard to connect. A tech lead can use this idea on purpose by shaping teams around the systems they should build. When the architecture and the team boundaries do not match, expect friction and slow delivery.

## 127: What are team topologies, and how would you use them?

Team topologies describe a few team types, such as stream-aligned, platform, enabling, and complicated-subsystem teams, and the ways they interact. The idea is to make team boundaries match the flow of value and to reduce the cognitive load on each team. You would use it to decide which teams to create, what they own, and how they work with each other. The model is a guide, and real teams need to adapt it.

## 128: How do you set up a platform team so it helps and does not become a blocker?

Give the platform team clear customers and measure how they help those teams. Treat the platform as a product, with a roadmap, documentation, and feedback loops. Avoid making every request go through the platform team, and build self-service tools where you can. Review the platform team's work with its customers each quarter.

## 129: What is inner source, and how can a tech lead encourage it?

Inner source means teams use open source practices inside a company, such as sharing code across team boundaries and accepting changes from other teams. A tech lead can encourage it by making shared code easy to find, setting clear contribution guidelines, and reviewing outside pull requests quickly. It reduces duplicate work and spreads good practices. It needs owners who are willing to accept changes from others.

## 130: How do you reduce cognitive load for a team that owns too many systems?

Look at the number of systems each team owns and whether they are closely related. Move ownership of systems that do not fit well, or split the team so each one owns a smaller area. Write docs and automate the routine tasks, such as deployments and alerts. Set limits on how many new systems a team can take on without a plan to support them.

## 131: How do you set a hiring bar that is high but fair?

Define the skills and behaviors the role needs, and write a clear rubric for each interview. Train interviewers to score against the rubric and not against their own style. Compare scores in a debrief, and be ready to change your mind when the evidence is strong. Track results over time, such as how new hires perform, to see whether the bar is set in the right place.

## 132: How do you run a calibration meeting for performance reviews?

Bring the managers together and ask each one to present their people with specific examples. Compare the ratings across teams and look for patterns, such as one team rating everyone highly. Adjust the ratings where the evidence does not match the rating, and explain the changes. Write down the final decisions and the reasons for them.

## 133: How do you respond when a valued engineer resigns?

Thank them and ask what led to the decision, so you can learn from it. Make sure the work is handed over, and plan how to cover the gap without overloading others. Keep the door open for future work together if they are happy to stay in touch. Look at the team to see whether the same problem might push others to leave.

## 134: How do you work to reduce attrition on your team?

Look at the reasons people leave, from exit interviews and one-on-ones, and fix the causes you can control. Common causes include unclear growth paths, too much on-call, poor pay, and lack of recognition. Make sure each person has a development plan and a clear career talk every few months. Track attrition as a signal of team health, not only as a number.

## 135: How do you handle equity in code review across the team?

Watch who gets reviews, who gives them, and whose comments are accepted without debate. Look for patterns, such as senior people approving each other's code faster or junior people getting more nitpicks. Set clear review guidelines and rotate reviewers so every person's work gets careful attention. Use the review data to check for gaps and fix them.

## 136: How do you spot and address bias in promotion decisions?

Use a clear set of criteria and ask for specific evidence for each promotion case. Look at the data for who gets promoted, how long it takes, and how ratings compare across groups. Ask whether the same behavior is described differently for different people, such as "aggressive" versus "confident". Bring in a second reviewer to challenge the case before the decision is final.

## 137: How do you onboard engineers remotely in a way that works?

Set up a clear first-week plan with the tools, accounts, and people they need to meet. Give them a small first task early so they can see the full cycle of work, from change to review to deploy. Pair them with a buddy for daily questions, and schedule regular check-ins in the first months. Ask for feedback on the onboarding and update the plan each time.

## 138: How do you run an internal guild or community of practice that lasts?

Give it a clear purpose, such as improving testing or sharing frontend practices, and keep the scope narrow at first. Rotate the organizer role so the work does not fall on one person. Keep meetings short and useful, and ask members what topics they want. Link the guild's work to team goals so managers see the value and give people time for it.

## 139: How do you measure the impact of mentoring?

Set goals with the mentee at the start, such as a skill they want to build or a project they want to lead. Check progress every few months, and look for changes in the quality of their work and their confidence. Ask the mentee and their manager for feedback on how the mentoring helped. Be careful not to treat mentoring as a score, because the best results are often hard to count.

## 140: Your team wants to adopt a new tool that the company has not approved. What do you do?

Ask what problem the tool solves and whether the current tools can solve it. Find out the risks, such as security, cost, and data handling, and check them with the right people. Run a short trial with clear rules, and ask for an approval decision with the evidence you have. If the answer is no, help the team find another way and explain the reasons.

## 141: How do you lead a team through a difficult change in direction?

Explain the reasons for the change clearly, including what has changed in the business or the system. Give people time to ask questions and voice concerns, and answer honestly even when the answer is "I do not know yet". Involve the team in planning the transition so they feel ownership. Check in often after the change, because the first few weeks are the hardest.

## 142: How do you think about ethics as a technical leader?

Think about how the systems you build affect users, employees, and the wider public, including privacy, fairness, and safety. Make sure these concerns are part of design reviews and not added at the end. Give people a safe way to raise concerns, and back them up when they do. If a product goal conflicts with a clear ethical limit, say so and escalate it.

## 143: How do you manage a team that is spread across several products with competing priorities?

Make the priorities clear to the team and to the leaders who set them. Limit the number of projects each engineer works on at the same time, because context switching slows everyone down. Use a shared list of work that shows what each product is getting. Hold a regular review where the leaders trade off the work openly.

## 144: What is a good way to handle a critical technical decision made by someone above you that you disagree with?

Make your concerns clear once, in writing, with the risks and the options you see. Ask what would have to be true for the decision to work, and help the team plan for that. Once the decision is final, support it and make it work in practice. Keep a record of the outcome so the team can review it later with real data.

## 145: How would you structure a system design interview to test leadership skills, not only coding?

Give an open-ended problem that involves trade-offs, such as a system with unclear requirements and competing users. Ask the candidate how they would gather requirements, how they would split the work, and how they would get buy-in from other teams. Listen for how they handle questions about risk, cost, and timelines. Score the answer on how clearly they explain the decisions, not only on the design.

## 146: How do you help a team that is high-performing but has a low sense of belonging?

Look for groups that work together but do not know each other well, and create chances for people to connect across roles. Make space for people to share their work and their life outside work, if they want to. Watch for people who are left out of informal conversations and bring them in on purpose. Belonging is part of the team's health, not an extra.

## 147: How do you decide between hiring a senior engineer and growing a junior one?

Look at the current and planned work to see what skills the team needs now and in six months. A senior hire brings experience and speed, but costs more and takes time to learn the context. A junior hire takes longer to become productive, but grows loyalty and fits the team's long-term needs. Many strong teams have a mix, and the lead should plan for mentoring capacity either way.

## 148: How do you prepare a team for a major change in technology that they have not used before?

Set up a short spike or pilot to learn what the new technology really costs and what it gives. Give people training time and clear learning goals, and pair experienced and new people on the first real tasks. Write down the new patterns and the mistakes to avoid, and update them as you learn. Do not ask people to switch fully until the team has real confidence in the change.

## 149: How do you handle a situation where your team's work is not visible to leaders?

Write short updates that show the work, the results, and the next steps, and share them on a regular schedule. Connect the work to goals that leaders care about, such as customer impact, cost, or risk. Invite leaders to demos and reviews so they see the progress for themselves. Credit the people who did the work by name in these updates.

## 150: How do you end a tech lead's tenure on a team well?

Plan the handover early, with a list of the systems, the people, the open decisions, and the risks. Make sure the new lead gets time with the team and with the key people outside the team. Say goodbye to the team in a clear and honest way, and thank people for their specific contributions. Check in with the team after the change to see how they are doing, because handover is a risky time.
