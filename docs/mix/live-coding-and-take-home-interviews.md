# Live Coding and Take-Home Interviews Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. It covers how to act in a live coding round, how to think out loud while you code, how to handle pair programming and take-home tests, and what to expect in follow-up review interviews. The code examples use JavaScript and Node.js and target current Node.js LTS releases.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is a live coding interview?](#1-what-is-a-live-coding-interview)
- [2: What is the difference between a live coding round and a take-home test?](#2-what-is-the-difference-between-a-live-coding-round-and-a-take-home-test)
- [3: How do you prepare for a live coding interview?](#3-how-do-you-prepare-for-a-live-coding-interview)
- [4: What should you check before a live coding round starts?](#4-what-should-you-check-before-a-live-coding-round-starts)
- [5: Why should you ask clarifying questions before coding?](#5-why-should-you-ask-clarifying-questions-before-coding)
- [6: What clarifying questions should you ask about the input?](#6-what-clarifying-questions-should-you-ask-about-the-input)
- [7: What clarifying questions should you ask about the output?](#7-what-clarifying-questions-should-you-ask-about-the-output)
- [8: What does thinking out loud mean?](#8-what-does-thinking-out-loud-mean)
- [9: How should you explain your approach before writing code?](#9-how-should-you-explain-your-approach-before-writing-code)
- [10: Should you start coding right away?](#10-should-you-start-coding-right-away)
- [11: Why should you mention a brute force solution first?](#11-why-should-you-mention-a-brute-force-solution-first)
- [12: How do you talk about time and space complexity in an interview?](#12-how-do-you-talk-about-time-and-space-complexity-in-an-interview)
- [13: How should you name variables and functions in a live round?](#13-how-should-you-name-variables-and-functions-in-a-live-round)
- [14: What should you do when the interviewer stays silent?](#14-what-should-you-do-when-the-interviewer-stays-silent)
- [15: Why should you write down example inputs and outputs?](#15-why-should-you-write-down-example-inputs-and-outputs)
- [16: How do you test your solution by hand?](#16-how-do-you-test-your-solution-by-hand)
- [17: What is a dry run?](#17-what-is-a-dry-run)
- [18: What does it mean to write a small working version first?](#18-what-does-it-mean-to-write-a-small-working-version-first)
- [19: Why should your code be simple during a live round?](#19-why-should-your-code-be-simple-during-a-live-round)
- [20: What should you do when you find a bug in your code?](#20-what-should-you-do-when-you-find-a-bug-in-your-code)
- [21: Is it okay to use console.log during a live coding round?](#21-is-it-okay-to-use-consolelog-during-a-live-coding-round)
- [22: What is a pair programming round?](#22-what-is-a-pair-programming-round)
- [23: What are the driver and navigator roles?](#23-what-are-the-driver-and-navigator-roles)
- [24: What is a take-home assignment?](#24-what-is-a-take-home-assignment)
- [25: What does scope mean in a take-home?](#25-what-does-scope-mean-in-a-take-home)
- [26: What should a take-home README include?](#26-what-should-a-take-home-readme-include)
- [27: Why should a take-home include tests?](#27-why-should-a-take-home-include-tests)
- [28: What should a commit history look like in a take-home?](#28-what-should-a-commit-history-look-like-in-a-take-home)
- [29: How long should you spend on a take-home?](#29-how-long-should-you-spend-on-a-take-home)
- [30: What should you do if a take-home takes longer than the time limit?](#30-what-should-you-do-if-a-take-home-takes-longer-than-the-time-limit)
- [31: What is a follow-up or review interview?](#31-what-is-a-follow-up-or-review-interview)
- [32: What do reviewers look for in a take-home?](#32-what-do-reviewers-look-for-in-a-take-home)
- [33: What is the difference between done and complete?](#33-what-is-the-difference-between-done-and-complete)
- [34: Should you use a framework in a take-home?](#34-should-you-use-a-framework-in-a-take-home)
- [35: What is an AI tool policy in an interview?](#35-what-is-an-ai-tool-policy-in-an-interview)
- [36: What is the difference between allowed and forbidden AI use?](#36-what-is-the-difference-between-allowed-and-forbidden-ai-use)
- [37: How should you disclose AI tool use?](#37-how-should-you-disclose-ai-tool-use)
- [38: Should you use a starter repo or template?](#38-should-you-use-a-starter-repo-or-template)
- [39: What is an online assessment?](#39-what-is-an-online-assessment)
- [40: How do you set up for a shared-screen live round?](#40-how-do-you-set-up-for-a-shared-screen-live-round)
- [41: What is the happy path?](#41-what-is-the-happy-path)
- [42: What is an edge case?](#42-what-is-an-edge-case)
- [43: What should you do when you do not know the answer?](#43-what-should-you-do-when-you-do-not-know-the-answer)
- [44: What is a stub?](#44-what-is-a-stub)
- [45: What should you say when you are stuck?](#45-what-should-you-say-when-you-are-stuck)
- [46: How should you end a live coding round?](#46-how-should-you-end-a-live-coding-round)
- [47: Should you send a thank you note after a take-home or a live round?](#47-should-you-send-a-thank-you-note-after-a-take-home-or-a-live-round)
- [48: Should you use a linter in a take-home?](#48-should-you-use-a-linter-in-a-take-home)
- [49: What makes code readable under time pressure?](#49-what-makes-code-readable-under-time-pressure)
- [50: What is a code smell and why does it matter?](#50-what-is-a-code-smell-and-why-does-it-matter)

### Moderate Questions (51-100)

- [51: How do you write a debounce function?](#51-how-do-you-write-a-debounce-function)
- [52: How do you write a throttle function?](#52-how-do-you-write-a-throttle-function)
- [53: How do you write an event emitter with on, once, off and emit?](#53-how-do-you-write-an-event-emitter-with-on-once-off-and-emit)
- [54: How do you write a promise pool that limits concurrency?](#54-how-do-you-write-a-promise-pool-that-limits-concurrency)
- [55: How do you build an LRU cache?](#55-how-do-you-build-an-lru-cache)
- [56: How do you write a REST endpoint in a live round?](#56-how-do-you-write-a-rest-endpoint-in-a-live-round)
- [57: How do you write a retry with exponential backoff?](#57-how-do-you-write-a-retry-with-exponential-backoff)
- [58: How do you implement Promise.all?](#58-how-do-you-implement-promiseall)
- [59: How do you write a memoize function?](#59-how-do-you-write-a-memoize-function)
- [60: How do you write a curry function?](#60-how-do-you-write-a-curry-function)
- [61: How do you flatten a nested array?](#61-how-do-you-flatten-a-nested-array)
- [62: How do you deep clone an object?](#62-how-do-you-deep-clone-an-object)
- [63: How do you write a sleep helper?](#63-how-do-you-write-a-sleep-helper)
- [64: How do you add a timeout to a fetch request?](#64-how-do-you-add-a-timeout-to-a-fetch-request)
- [65: How do you group an array of objects by a key?](#65-how-do-you-group-an-array-of-objects-by-a-key)
- [66: How do you split an array into chunks?](#66-how-do-you-split-an-array-into-chunks)
- [67: How do you write a deep equal function?](#67-how-do-you-write-a-deep-equal-function)
- [68: How do you parse a query string?](#68-how-do-you-parse-a-query-string)
- [69: How do you write a small todo store with add, toggle and remove?](#69-how-do-you-write-a-small-todo-store-with-add-toggle-and-remove)
- [70: How do you build a tree from a flat list with parent ids?](#70-how-do-you-build-a-tree-from-a-flat-list-with-parent-ids)
- [71: How do you compare two version strings like 1.10.0 and 1.9.2?](#71-how-do-you-compare-two-version-strings-like-1100-and-192)
- [72: How do you solve two sum with a Map?](#72-how-do-you-solve-two-sum-with-a-map)
- [73: How do you check whether brackets are valid?](#73-how-do-you-check-whether-brackets-are-valid)
- [74: How do you reverse a linked list?](#74-how-do-you-reverse-a-linked-list)
- [75: How do you find the first character that does not repeat in a string?](#75-how-do-you-find-the-first-character-that-does-not-repeat-in-a-string)
- [76: How do you write a binary search?](#76-how-do-you-write-a-binary-search)
- [77: How do you handle stale responses in an autocomplete?](#77-how-do-you-handle-stale-responses-in-an-autocomplete)
- [78: How do you build infinite scroll with IntersectionObserver?](#78-how-do-you-build-infinite-scroll-with-intersectionobserver)
- [79: How do you read a POST body with the Node.js http module?](#79-how-do-you-read-a-post-body-with-the-nodejs-http-module)
- [80: How do you write a fixed window rate limiter?](#80-how-do-you-write-a-fixed-window-rate-limiter)
- [81: How do you write a cache with a time to live?](#81-how-do-you-write-a-cache-with-a-time-to-live)
- [82: How do you count word frequencies in a text?](#82-how-do-you-count-word-frequencies-in-a-text)
- [83: How do you deep merge two objects?](#83-how-do-you-deep-merge-two-objects)
- [84: How do you write tests for a small function with node:test?](#84-how-do-you-write-tests-for-a-small-function-with-nodetest)
- [85: How do you sort an array of objects by more than one key?](#85-how-do-you-sort-an-array-of-objects-by-more-than-one-key)
- [86: How do you find duplicates in an array?](#86-how-do-you-find-duplicates-in-an-array)
- [87: How do you build a queue with two stacks?](#87-how-do-you-build-a-queue-with-two-stacks)
- [88: How do you run async tasks one after another?](#88-how-do-you-run-async-tasks-one-after-another)
- [89: How do you turn a callback function into a promise?](#89-how-do-you-turn-a-callback-function-into-a-promise)
- [90: How do you write your own Function.prototype.bind?](#90-how-do-you-write-your-own-functionprototypebind)
- [91: How do you debug a failing test during a live round?](#91-how-do-you-debug-a-failing-test-during-a-live-round)
- [92: What do you do when the interviewer changes the requirements mid-round?](#92-what-do-you-do-when-the-interviewer-changes-the-requirements-mid-round)
- [93: How do you explain the trade-offs between two solutions?](#93-how-do-you-explain-the-trade-offs-between-two-solutions)
- [94: How do you structure a small React take-home app?](#94-how-do-you-structure-a-small-react-take-home-app)
- [95: How do you build a client that reads every page of a paginated API?](#95-how-do-you-build-a-client-that-reads-every-page-of-a-paginated-api)
- [96: How do you validate input in a REST endpoint?](#96-how-do-you-validate-input-in-a-rest-endpoint)
- [97: How do you lay out a small Node.js project for a take-home?](#97-how-do-you-lay-out-a-small-nodejs-project-for-a-take-home)
- [98: What should the run section of a README say?](#98-what-should-the-run-section-of-a-readme-say)
- [99: How do you decide what to leave out of a take-home?](#99-how-do-you-decide-what-to-leave-out-of-a-take-home)
- [100: How do you convert snake_case keys to camelCase?](#100-how-do-you-convert-snake_case-keys-to-camelcase)

### Advanced Questions (101-150)

- [101: What do you do when a take-home asks for something the brief does not cover?](#101-what-do-you-do-when-a-take-home-asks-for-something-the-brief-does-not-cover)
- [102: How do you prepare for a follow-up review interview?](#102-how-do-you-prepare-for-a-follow-up-review-interview)
- [103: How do you walk a reviewer through your take-home?](#103-how-do-you-walk-a-reviewer-through-your-take-home)
- [104: How do you respond when a reviewer criticizes your code?](#104-how-do-you-respond-when-a-reviewer-criticizes-your-code)
- [105: What should you do in a pair programming round where the interviewer types everything?](#105-what-should-you-do-in-a-pair-programming-round-where-the-interviewer-types-everything)
- [106: How do you approach a pair programming round with unfamiliar code?](#106-how-do-you-approach-a-pair-programming-round-with-unfamiliar-code)
- [107: How do you choose between a clean solution and an optimized one?](#107-how-do-you-choose-between-a-clean-solution-and-an-optimized-one)
- [108: How do you test concurrency logic like a promise pool?](#108-how-do-you-test-concurrency-logic-like-a-promise-pool)
- [109: How do you test a debounce function without waiting in real time?](#109-how-do-you-test-a-debounce-function-without-waiting-in-real-time)
- [110: Does an LRU cache need locks in Node.js?](#110-does-an-lru-cache-need-locks-in-nodejs)
- [111: How would you share an LRU cache across several Node.js processes?](#111-how-would-you-share-an-lru-cache-across-several-nodejs-processes)
- [112: How do you avoid over-engineering a take-home?](#112-how-do-you-avoid-over-engineering-a-take-home)
- [113: How should you use an AI coding assistant when the policy allows it?](#113-how-should-you-use-an-ai-coding-assistant-when-the-policy-allows-it)
- [114: What should you do if AI-generated code in your take-home does not make sense to you?](#114-what-should-you-do-if-ai-generated-code-in-your-take-home-does-not-make-sense-to-you)
- [115: How do you describe AI use in your README?](#115-how-do-you-describe-ai-use-in-your-readme)
- [116: What do company AI policies usually cover?](#116-what-do-company-ai-policies-usually-cover)
- [117: What do you do when the requirements in a take-home conflict?](#117-what-do-you-do-when-the-requirements-in-a-take-home-conflict)
- [118: How do you scope a 45-minute live task to build a rate limiter with Redis?](#118-how-do-you-scope-a-45-minute-live-task-to-build-a-rate-limiter-with-redis)
- [119: How do you handle a system design question during a live coding round?](#119-how-do-you-handle-a-system-design-question-during-a-live-coding-round)
- [120: How do you add cancellation to a promise pool?](#120-how-do-you-add-cancellation-to-a-promise-pool)
- [121: How do you keep partial results when some tasks in a pool fail?](#121-how-do-you-keep-partial-results-when-some-tasks-in-a-pool-fail)
- [122: What is a listener leak in an event emitter, and how do you catch it?](#122-what-is-a-listener-leak-in-an-event-emitter-and-how-do-you-catch-it)
- [123: What status codes should a REST endpoint return for common cases?](#123-what-status-codes-should-a-rest-endpoint-return-for-common-cases)
- [124: How do you make a POST endpoint safe to retry?](#124-how-do-you-make-a-post-endpoint-safe-to-retry)
- [125: What do you do when the interviewer asks for a new feature after you say you are done?](#125-what-do-you-do-when-the-interviewer-asks-for-a-new-feature-after-you-say-you-are-done)
- [126: How do you give a good closing summary at the end of a live round?](#126-how-do-you-give-a-good-closing-summary-at-the-end-of-a-live-round)
- [127: What is the difference between a take-home and a work sample?](#127-what-is-the-difference-between-a-take-home-and-a-work-sample)
- [128: What should you do if your computer or internet fails during a live round?](#128-what-should-you-do-if-your-computer-or-internet-fails-during-a-live-round)
- [129: What do you do when a take-home asks for a deployed app?](#129-what-do-you-do-when-a-take-home-asks-for-a-deployed-app)
- [130: What do you do in a live round when the language or framework is one you do not know well?](#130-what-do-you-do-in-a-live-round-when-the-language-or-framework-is-one-you-do-not-know-well)
- [131: How do you debug a failing test suite that you did not write?](#131-how-do-you-debug-a-failing-test-suite-that-you-did-not-write)
- [132: How do you answer "why did you choose this data structure?"](#132-how-do-you-answer-why-did-you-choose-this-data-structure)
- [133: How do you show your skill in a short time box without rushing?](#133-how-do-you-show-your-skill-in-a-short-time-box-without-rushing)
- [134: How do you build a reusable practice set for live coding?](#134-how-do-you-build-a-reusable-practice-set-for-live-coding)
- [135: How should you run a mock live coding interview?](#135-how-should-you-run-a-mock-live-coding-interview)
- [136: What is the time complexity of a promise pool, and how do you explain it?](#136-what-is-the-time-complexity-of-a-promise-pool-and-how-do-you-explain-it)
- [137: What are common mistakes candidates make in a live round?](#137-what-are-common-mistakes-candidates-make-in-a-live-round)
- [138: What are common mistakes in take-home submissions?](#138-what-are-common-mistakes-in-take-home-submissions)
- [139: What do you do when you disagree with a review comment?](#139-what-do-you-do-when-you-disagree-with-a-review-comment)
- [140: How do you present a solution you know is not optimal?](#140-how-do-you-present-a-solution-you-know-is-not-optimal)
- [141: How do you write a token bucket rate limiter, and where does it break?](#141-how-do-you-write-a-token-bucket-rate-limiter-and-where-does-it-break)
- [142: How do you check that a debounce keeps the right this and arguments?](#142-how-do-you-check-that-a-debounce-keeps-the-right-this-and-arguments)
- [143: How would you handle a take-home that needs a database?](#143-how-would-you-handle-a-take-home-that-needs-a-database)
- [144: When should you use a library instead of writing your own code in a take-home?](#144-when-should-you-use-a-library-instead-of-writing-your-own-code-in-a-take-home)
- [145: How do you answer "how would this scale to a million users?"](#145-how-do-you-answer-how-would-this-scale-to-a-million-users)
- [146: What do you do if the interviewer asks you to stop coding and talk about design?](#146-what-do-you-do-if-the-interviewer-asks-you-to-stop-coding-and-talk-about-design)
- [147: How do you ask for a minute to reset when you get stuck?](#147-how-do-you-ask-for-a-minute-to-reset-when-you-get-stuck)
- [148: Should you ask for feedback after a rejection from a take-home or live round?](#148-should-you-ask-for-feedback-after-a-rejection-from-a-take-home-or-live-round)
- [149: How do you make sure your take-home runs on the reviewer's machine?](#149-how-do-you-make-sure-your-take-home-runs-on-the-reviewers-machine)
- [150: How do you explain AI-assisted changes in a follow-up review?](#150-how-do-you-explain-ai-assisted-changes-in-a-follow-up-review)

---

# Easy Questions (1-50)

## 1: What is a live coding interview?

A live coding interview is a round where you write code in front of an interviewer, usually in a shared editor or on a video call. The interviewer gives you a problem and watches how you think, ask questions, write code and test it. The goal is usually not a perfect answer. Interviewers want to see how you work through a problem in real time.

## 2: What is the difference between a live coding round and a take-home test?

A live coding round happens in real time, usually 45 to 90 minutes, and the interviewer watches you work. A take-home test is a task you finish on your own time, often within a few days, and then send back as a repository or a link. Live rounds test how you think under pressure. Take-homes test how you structure a project, write tests and explain your choices, with more time to polish.

## 3: How do you prepare for a live coding interview?

Practice writing small programs without help from autocomplete or a search engine. Use the same kind of editor the company is likely to use, and practice saying your thoughts while you type. Review common patterns such as arrays, maps, sets, async code and recursion. Do two or three mock rounds with a friend before the real one.

## 4: What should you check before a live coding round starts?

Test your microphone, camera and internet connection a few minutes early. Close extra tabs and notifications, and make sure the font in the shared editor is big enough to read on a screen share. Find out which language and Node.js version the interviewer expects, and whether you can run code in the editor. If the platform is new to you, ask the recruiter for a link to try it before the day.

## 5: Why should you ask clarifying questions before coding?

Most interview prompts are short on purpose. If you start coding before you know the inputs, outputs and edge cases, you may build the wrong thing and lose time. Questions also show that you think about the problem before you type. Ask them calmly, and write the answers down so you can check them later.

## 6: What clarifying questions should you ask about the input?

Ask about the type and shape of the input. Can the array be empty? Can numbers be negative? Can a string contain unicode? Ask about size too, because a list of ten items and a list of ten million items lead to different solutions. Also ask whether you may change the input or should leave it as it is.

## 7: What clarifying questions should you ask about the output?

Ask what the function should return when there is no answer, such as null, an empty array or an error. Ask whether the result should be sorted, unique or in the original order. If the task involves timing, ask about the time unit and what happens when two events happen at the same moment.

## 8: What does thinking out loud mean?

Thinking out loud means saying what you are doing and why while you work. You describe the options you see, the one you pick and any doubts you have. Interviewers cannot read your mind, so silence makes it hard for them to score you, even when your solution is good. You do not need to narrate every key press, just the decisions.

## 9: How should you explain your approach before writing code?

Describe the idea in two or three sentences, then walk through one small example by hand. Mention the time and space cost of the idea, and say whether you think it can be improved. Wait for a short nod or a "sounds good" before you start typing. This saves you from rewriting code if the interviewer had a different idea in mind.

## 10: Should you start coding right away?

Usually no. A short pause to agree on the problem and the plan keeps you from solving the wrong problem. Some interviewers like you to start quickly, so if they say so, begin with a simple version and refine it. Either way, state your plan in words before the first function is written.

## 11: Why should you mention a brute force solution first?

A brute force solution is the simplest correct approach, even if it is slow. Saying it out loud shows you understand the problem, and it gives you a working baseline. Then you can explain what is slow about it and how a better approach reduces the cost. Many interviewers expect this step before they accept an optimized answer.

## 12: How do you talk about time and space complexity in an interview?

Say the cost in terms of the input size, usually n. For example, "one loop over the array is O(n) time, and the Map adds O(n) extra space." Do not stop at the result. Explain where the cost comes from, such as a nested loop or a sort. If you are not sure, say so and say what you would check.

## 13: How should you name variables and functions in a live round?

Use names that match the problem, such as `userIds` instead of `arr` or `x`. Short names are fine for simple loop counters like `i`. Clear names help the interviewer follow your code while you type, and they reduce the number of questions they need to ask.

## 14: What should you do when the interviewer stays silent?

Keep talking about what you are doing, and ask a short question such as "Do you want me to keep going this way, or try something else?" Silence often means the interviewer is reading your code or thinking about a hint. Do not fill the gap with random guesses. If you need a moment, say so.

## 15: Why should you write down example inputs and outputs?

Examples turn an abstract prompt into concrete cases you can check. Write two or three, including a normal case, an edge case and a case with empty or invalid input. These examples later become the test cases you run at the end. Many candidates find a bug at this point, before they write any code.

## 16: How do you test your solution by hand?

Pick a small example and trace each step on paper or in a scratch file. Write down the value of each variable after each line for a few steps. This catches off-by-one errors and missed branches. Do this before you tell the interviewer the code is done.

## 17: What is a dry run?

A dry run is walking through your code line by line with a sample input, without running it. You track the state at each step and check that the output matches what you expect. For example, for `[3, 1, 2]` in a find-max function, you note that `max` starts at 3, compare 1 and 2 with it, and return 3. Dry runs are fast and still work when the platform cannot run code.

## 18: What does it mean to write a small working version first?

It means you aim for a solution that runs and returns the right answer for the basic cases before you handle every edge case or add speed. A working version gives you something to show and to build on. If time runs out, you still have a partial answer that works. Add the extra features one at a time and test after each one.

## 19: Why should your code be simple during a live round?

Simple code is easier to read, test and explain under time pressure. Clever one-line tricks are hard to follow, and the interviewer may wonder whether you can explain them. Use plain loops, clear conditions and small named helpers when they help. You can refactor later if there is time.

## 20: What should you do when you find a bug in your code?

Stay calm and say what you found. Trace the failing example to find the line where the value goes wrong, then fix that line. Tell the interviewer what the bug was and why it happened, because that shows good debugging skills. Run the same example again to confirm the fix before you move on.

## 21: Is it okay to use console.log during a live coding round?

Yes. In Node.js, `console.log` is a quick way to show values while you trace code. Remove the logs once you have found the problem. Say what you are logging and why, so the interviewer knows the logs are intentional.

## 22: What is a pair programming round?

A pair programming round is a live session where you and the interviewer write code together, usually on one shared screen. Unlike a solo live coding round, the interviewer may join in, ask for changes or take turns at the keyboard. The round tests how you work with another person, take feedback and keep the work moving.

## 23: What are the driver and navigator roles?

The driver types the code and makes the small decisions. The navigator reads the code, spots mistakes and plans the next steps. In an interview you may play either role, and the roles can switch. Ask which role the interviewer wants at the start, and say clearly when you hand over the keyboard.

## 24: What is a take-home assignment?

A take-home assignment is a coding task you do on your own, usually with a time estimate of a few hours to a week. The company sends a brief, and you return working code, often in a repository with a README. Take-homes show how you handle a realistic task without an interviewer watching.

## 25: What does scope mean in a take-home?

Scope is the set of features the brief asks you to build. A good take-home does what is asked, does it well and stops there. Adding extra features, a database, login or deployment when they are not requested can waste time and make review harder. If the brief leaves something open, write your assumption in the README.

## 26: What should a take-home README include?

Include how to install, run and test the project, with the exact commands and the Node.js version. Add a short summary of your design choices, the assumptions you made, the known limits and what you would do with more time. Keep it short and accurate. A reviewer should be able to run the project from the README alone.

## 27: Why should a take-home include tests?

Tests show that the code does what it claims, and they make review faster because the reviewer can run them and see the results. Focus on the core logic and the important paths rather than chasing a high coverage number. The built-in `node:test` runner works without extra packages.

## 28: What should a commit history look like in a take-home?

Use small commits with clear messages, such as "feat: add search endpoint" or "test: cover empty input". A history with one commit called "final" hides how you worked. Use the commit style the team uses if it is named in the brief. Never commit `node_modules`, secrets or build output.

## 29: How long should you spend on a take-home?

Follow the time estimate in the brief. If it says three to four hours, aim for about that. Spend most of your time on the core features, the tests and the README. Going far past the estimate can hurt you, and some companies track it. If you run out of time, document what is missing.

## 30: What should you do if a take-home takes longer than the time limit?

Stop at a sensible point, make sure what you have runs, and list the unfinished parts in the README. Send the recruiter a short note saying what you finished and what you did not. Do not quietly keep working past the limit if the brief asks you to stop. Honest partial work is better than hidden extra hours.

## 31: What is a follow-up or review interview?

After a take-home, many companies hold a review call where you walk the interviewer through your code. They may ask why you made certain choices, ask you to change something live or ask about edge cases. The review checks whether you wrote the code and understand it.

## 32: What do reviewers look for in a take-home?

They look at whether the code runs, whether it matches the brief, how the project is organized, how the tests read and how clear the README is. They also look at naming, error handling and whether the code is easy to change. Reviewers rarely expect perfection. They want clear, honest and well-scoped work.

## 33: What is the difference between done and complete?

Done means the features in the brief work and you have tested them. Complete means the project also has a clear README, a sensible structure and notes about trade-offs. Aim for a project that is done and easy to review first. Extra polish after that is optional.

## 34: Should you use a framework in a take-home?

Use the stack the company names, or the one you know best, unless the brief says otherwise. A large framework for a small task adds setup work and review cost. If the brief asks for plain Node.js, do not add Express or a database unless you really need them.

## 35: What is an AI tool policy in an interview?

An AI tool policy is a rule from the company about whether and how you can use AI assistants such as ChatGPT, Claude or Copilot during a test. Some companies allow them, some ban them and some allow them only with disclosure. Read the policy in the invitation before you start.

## 36: What is the difference between allowed and forbidden AI use?

Allowed use might include asking an assistant to explain an error message or to draft test data that you then check. Forbidden use often includes having an assistant write the whole solution or answer live questions for you. When the rules are unclear, ask the recruiter before you start, not after you submit.

## 37: How should you disclose AI tool use?

Follow the company's rule. If disclosure is required, add a short note to the README that names the tool and says what it helped with, for example "used an assistant to draft test cases, and I reviewed each one." Be honest about it. Undisclosed use can get a candidate rejected even when the code is good.

## 38: Should you use a starter repo or template?

If the company gives you a starter repo, use it, because the reviewers expect that structure. If you create your own, keep it simple and do not copy a large boilerplate you do not understand. Be ready to explain every file during the review.

## 39: What is an online assessment?

An online assessment is a timed set of coding problems, usually run on a platform that records your code and runs tests against it. It is often the first filter before a live round. The problems are usually short and well defined, so focus on passing all the tests with clean code.

## 40: How do you set up for a shared-screen live round?

Use a large font and a theme that reads well on a screen share. Hide personal notifications and bookmarks you do not want to show. Have a terminal ready, know how to run `node file.js` and `node --test`, and keep a scratch file open for your examples. A clean setup saves time and keeps the focus on the problem.

## 41: What is the happy path?

The happy path is the normal case, where the input is valid and everything works as expected. Start with it because it proves the main idea. After it works, handle edge cases such as empty input, very large input or the wrong type. Saying "I will do the happy path first" also shows that you have a plan.

## 42: What is an edge case?

An edge case is an unusual input at the boundary of what the code must handle. Examples include an empty array, a single element, zero, a negative number or a repeated value. Many bugs show up only at the edges. Name the edge cases out loud and check them before you finish.

## 43: What should you do when you do not know the answer?

Say so, then reason out loud. Describe what you know, what you would look up and a guess you would test. Interviewers often care more about how you approach an unknown problem than about the answer itself. Do not make up an API or a method name.

## 44: What is a stub?

A stub is a placeholder function with the right name and signature but a simple body, such as returning an empty value. Writing stubs first lets you see the shape of the solution and keeps the file runnable. Replace each stub as you finish its logic.

## 45: What should you say when you are stuck?

Say that you are stuck and what you are stuck on, for example "I am not sure how to keep track of the order of the items." Then propose a next step, such as trying a smaller example or a simpler version. Asking for a hint is normal in a live round. Most interviewers would rather help with a clear question than watch silence.

## 46: How should you end a live coding round?

Run your final example one more time, then say what the solution does. List the limits you know about, such as memory use or a case you did not handle. If you have ideas for improvement, mention them briefly. Thank the interviewer for their time.

## 47: Should you send a thank you note after a take-home or a live round?

A short thank you note is polite and common. Keep it to two or three sentences, thank the interviewer for their time and mention one thing you enjoyed about the task. Do not use the first note to ask for feedback or write a long message.

## 48: Should you use a linter in a take-home?

Yes, if the project already has a lint setup or the brief allows one. A linter catches unused variables and common mistakes. Run it before you submit and fix the warnings in your own code. Keep the setup light, such as a few ESLint or Biome rules, rather than a heavy config that adds noise.

## 49: What makes code readable under time pressure?

Short functions with one job, clear names, early returns for error cases and a consistent style all help. Avoid deep nesting, long chains of ternaries and clever tricks. Readable code is easier to test and explain, and it reduces mistakes when you are typing fast.

## 50: What is a code smell and why does it matter?

A code smell is a sign that code may be hard to maintain, such as a very long function, duplicated logic or a function that changes global state. A smell does not always mean the code is wrong, but interviewers notice it. Point out a smell in your own code and say what you would change with more time.

# Moderate Questions (51-100)

## 51: How do you write a debounce function?

Debounce delays a call until a quiet period has passed. Each new call resets the timer, so the function runs once, after the calls stop. Use it for search boxes and similar inputs.

```js
function debounce(fn, wait) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), wait);
  };
}

const logSearch = debounce((text) => console.log("search:", text), 300);
logSearch("a");
logSearch("ab");
logSearch("abc"); // logs once, about 300 ms after the last call
```

Mention that `this` and the arguments are passed through. A stronger version adds a `cancel` method and an option to run on the leading edge.

## 52: How do you write a throttle function?

Throttle lets a function run at most once per time window. Calls that come in during the window are dropped. Use it for scroll and resize handlers, where you want steady updates and not one update per event.

```js
function throttle(fn, wait) {
  let last = 0;
  return function (...args) {
    const now = Date.now();
    if (now - last >= wait) {
      last = now;
      fn.apply(this, args);
    }
  };
}
```

This version drops the calls in between. A full version also schedules a trailing call so the last value is not lost. Say that trade-off out loud.

## 53: How do you write an event emitter with on, once, off and emit?

Store listeners in a Map keyed by event name. For `once`, wrap the listener so it removes itself before it runs. Copy the listener array inside `emit`, so a listener that removes itself does not break the loop.

```js
class EventEmitter {
  constructor() {
    this.listeners = new Map();
  }

  on(event, listener) {
    if (!this.listeners.has(event)) this.listeners.set(event, []);
    this.listeners.get(event).push(listener);
    return this;
  }

  once(event, listener) {
    const wrapper = (...args) => {
      this.off(event, wrapper);
      listener.apply(this, args);
    };
    wrapper.original = listener;
    return this.on(event, wrapper);
  }

  off(event, listener) {
    const list = this.listeners.get(event);
    if (!list) return this;
    this.listeners.set(
      event,
      list.filter((fn) => fn !== listener && fn.original !== listener),
    );
    return this;
  }

  emit(event, ...args) {
    const list = this.listeners.get(event);
    if (!list || list.length === 0) return false;
    [...list].forEach((fn) => fn.apply(this, args));
    return true;
  }
}

const emitter = new EventEmitter();
emitter.once("ready", (n) => console.log("ready", n));
emitter.emit("ready", 1); // prints: ready 1
emitter.emit("ready", 2); // prints nothing
```

## 54: How do you write a promise pool that limits concurrency?

A promise pool runs tasks with a maximum number running at once. Start a fixed number of workers. Each worker takes the next task index, awaits it and then takes another, until the list is empty. The tasks must be functions, not promises, so they only start when a worker picks them up.

```js
async function promisePool(tasks, limit) {
  const results = new Array(tasks.length);
  let next = 0;

  async function worker() {
    while (next < tasks.length) {
      const index = next++;
      results[index] = await tasks[index]();
    }
  }

  const workers = Array.from({ length: Math.min(limit, tasks.length) }, () =>
    worker(),
  );
  await Promise.all(workers);
  return results;
}

const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));
const tasks = [1, 2, 3, 4].map((n) => () => sleep(100 * n).then(() => n * 10));
promisePool(tasks, 2).then(console.log); // [ 10, 20, 30, 40 ]
```

The `next++` step is safe because JavaScript runs one piece of code at a time. Mention that one failed task rejects the whole pool, and ask whether the caller wants partial results.

## 55: How do you build an LRU cache?

An LRU cache keeps the most recently used items and removes the least recently used one when it is full. A JavaScript `Map` keeps insertion order, so you can move a key to the end on each read or write and drop the first key when the size goes over the limit. Both `get` and `put` run in O(1) time.

```js
class LRUCache {
  constructor(capacity) {
    this.capacity = capacity;
    this.map = new Map();
  }

  get(key) {
    if (!this.map.has(key)) return undefined;
    const value = this.map.get(key);
    this.map.delete(key);
    this.map.set(key, value);
    return value;
  }

  put(key, value) {
    if (this.map.has(key)) this.map.delete(key);
    this.map.set(key, value);
    if (this.map.size > this.capacity) {
      const oldestKey = this.map.keys().next().value;
      this.map.delete(oldestKey);
    }
  }
}

const cache = new LRUCache(2);
cache.put("a", 1);
cache.put("b", 2);
cache.get("a"); // 1, so 'b' is now the oldest
cache.put("c", 3); // removes 'b'
```

## 56: How do you write a REST endpoint in a live round?

Start with the route, the method and the status codes. Keep the data in memory so you do not need a database. Check the input, return 400 for bad input and 404 for a missing item, and return 201 when you create something. This example uses Express 5, which passes async errors to the error handler for you.

```js
import express from "express";

const app = express();
app.use(express.json());

const users = new Map([[1, { id: 1, name: "Ada" }]]);

app.get("/users/:id", (req, res) => {
  const user = users.get(Number(req.params.id));
  if (!user) return res.status(404).json({ error: "User not found" });
  res.json(user);
});

app.post("/users", (req, res) => {
  const name = req.body?.name;
  if (typeof name !== "string" || name.trim() === "") {
    return res.status(400).json({ error: "name is required" });
  }
  const id = users.size + 1;
  const user = { id, name: name.trim() };
  users.set(id, user);
  res.status(201).json(user);
});

app.listen(3000);
```

If the interviewer does not allow packages, the same routes can be built with `node:http`. Say which one you chose and why.

## 57: How do you write a retry with exponential backoff?

Call the function, and if it fails, wait a little longer before each new try. Double the delay each time, and stop after a set number of retries by throwing the last error. Only retry calls that are safe to repeat, such as reads or idempotent writes.

```js
async function retry(fn, { retries = 3, baseDelay = 200 } = {}) {
  for (let attempt = 0; ; attempt++) {
    try {
      return await fn();
    } catch (error) {
      if (attempt >= retries) throw error;
      const delay = baseDelay * 2 ** attempt;
      await new Promise((resolve) => setTimeout(resolve, delay));
    }
  }
}
```

With `retries = 3`, the function runs up to four times in total. In production, add random jitter so many clients do not retry at the same moment.

## 58: How do you implement Promise.all?

Create a new promise and keep a counter of the items still waiting. Store each result at its original index, so the order matches the input even if the items finish in a different order. Resolve when the counter reaches zero, and reject on the first failure. An empty input must resolve right away.

```js
function promiseAll(items) {
  return new Promise((resolve, reject) => {
    const results = new Array(items.length);
    let remaining = items.length;
    if (remaining === 0) return resolve(results);

    items.forEach((item, index) => {
      Promise.resolve(item).then((value) => {
        results[index] = value;
        remaining -= 1;
        if (remaining === 0) resolve(results);
      }, reject);
    });
  });
}
```

## 59: How do you write a memoize function?

Memoize keeps a cache of results, keyed by the argument, so repeated calls with the same input return the saved value. A `Map` works well as the cache. This version handles one argument. For several arguments, you can build a key from them, but then you must think about how to compare objects.

```js
function memoize(fn) {
  const cache = new Map();
  return function (arg) {
    if (cache.has(arg)) return cache.get(arg);
    const result = fn(arg);
    cache.set(arg, result);
    return result;
  };
}

const square = memoize((n) => n * n);
square(4); // computed
square(4); // from cache
```

## 60: How do you write a curry function?

A curried function takes its arguments in parts. The wrapper collects arguments until it has at least as many as the original function expects, then calls it. It uses `fn.length` to know that number, which counts parameters before the first default value.

```js
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return (...more) => curried.apply(this, [...args, ...more]);
  };
}

const add3 = curry((a, b, c) => a + b + c);
add3(1)(2)(3); // 6
add3(1, 2)(3); // 6
```

## 61: How do you flatten a nested array?

Walk the array with `reduce`. When an item is an array and the depth limit is not reached, flatten it recursively. Otherwise add the item as is. Mention that `Array.prototype.flat(depth)` already does this in JavaScript, and that the interviewer may ask you to write it anyway.

```js
function flatten(array, depth = Infinity) {
  return array.reduce((acc, item) => {
    if (Array.isArray(item) && depth > 0) {
      acc.push(...flatten(item, depth - 1));
    } else {
      acc.push(item);
    }
    return acc;
  }, []);
}

flatten([1, [2, [3, [4]]]]); // [1, 2, 3, 4]
flatten([1, [2, [3, [4]]]], 1); // [1, 2, [3, [4]]]
```

## 62: How do you deep clone an object?

Use `structuredClone`, which is built into Node.js 17 and newer. It copies nested objects, arrays, dates, maps and sets. It does not copy functions, and it drops class prototypes, so mention that limit if the object has methods.

```js
const original = { name: "Ada", tags: ["math"], meta: { born: 1815 } };
const copy = structuredClone(original);

copy.tags.push("code");
console.log(original.tags); // [ 'math' ]
```

If the interviewer asks for a hand-written version, handle arrays, plain objects and the `null` case, and say that dates and maps need their own branch.

## 63: How do you write a sleep helper?

A sleep helper returns a promise that resolves after a delay. It is a small building block for retries, polling and rate limits. It uses `setTimeout` inside a `Promise` constructor.

```js
const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

async function demo() {
  console.log("start");
  await sleep(500);
  console.log("500 ms later");
}
```

## 64: How do you add a timeout to a fetch request?

Use `AbortSignal.timeout`, which gives you a signal that aborts after a set time. Pass it to `fetch`. When the timeout fires, `fetch` rejects with an error whose name is `TimeoutError`, so you can handle it separately from other errors.

```js
async function fetchJson(url, ms = 5000) {
  const response = await fetch(url, { signal: AbortSignal.timeout(ms) });
  if (!response.ok) throw new Error(`Request failed: ${response.status}`);
  return response.json();
}
```

## 65: How do you group an array of objects by a key?

Use `reduce` and put each item into an array under its key. Use the logical assignment `??=` to create the array the first time you see a key. Node.js 21 and newer also have `Object.groupBy`, which does the same job, so you can mention both.

```js
function groupBy(items, getKey) {
  return items.reduce((groups, item) => {
    const key = getKey(item);
    (groups[key] ??= []).push(item);
    return groups;
  }, {});
}

const users = [
  { name: "Ada", city: "London" },
  { name: "Ben", city: "Paris" },
  { name: "Cy", city: "London" },
];
groupBy(users, (u) => u.city).London.length; // 2
```

## 66: How do you split an array into chunks?

Loop with a step equal to the chunk size and take a slice at each step. Check that the size is a positive number, because a size of zero would loop forever. The last chunk can be smaller than the others.

```js
function chunk(array, size) {
  if (size < 1) throw new RangeError("size must be at least 1");
  const result = [];
  for (let i = 0; i < array.length; i += size) {
    result.push(array.slice(i, i + size));
  }
  return result;
}

chunk([1, 2, 3, 4, 5], 2); // [ [ 1, 2 ], [ 3, 4 ], [ 5 ] ]
```

## 67: How do you write a deep equal function?

Compare with `Object.is` first, then check that both values are objects with the same kind, the same keys and equal values for each key. Recurse into nested values. This version does not handle dates, maps, sets or circular references, so say that out loud and name how you would add them.

```js
function deepEqual(a, b) {
  if (Object.is(a, b)) return true;
  if (
    typeof a !== "object" ||
    typeof b !== "object" ||
    a === null ||
    b === null
  ) {
    return false;
  }
  if (Array.isArray(a) !== Array.isArray(b)) return false;

  const keysA = Object.keys(a);
  const keysB = Object.keys(b);
  if (keysA.length !== keysB.length) return false;

  return keysA.every(
    (key) => Object.hasOwn(b, key) && deepEqual(a[key], b[key]),
  );
}

deepEqual({ a: [1, { b: 2 }] }, { a: [1, { b: 2 }] }); // true
deepEqual({ a: 1 }, { a: "1" }); // false
```

## 68: How do you parse a query string?

Use `URLSearchParams`, which is built into Node.js and browsers. Loop over the pairs and turn repeated keys into an array. Check each key with `Object.hasOwn`, so a key such as `constructor` does not match a prototype property.

```js
function parseQuery(search) {
  const result = {};
  for (const [key, value] of new URLSearchParams(search)) {
    if (Object.hasOwn(result, key)) {
      result[key] = [].concat(result[key], value);
    } else {
      result[key] = value;
    }
  }
  return result;
}

parseQuery("?a=1&b=2&a=3"); // { a: [ '1', '3' ], b: '2' }
```

## 69: How do you write a small todo store with add, toggle and remove?

Keep the todos in a closure and never change the array in place. Each change creates a new array, then the store calls its subscribers. This pattern is the same idea behind many state libraries, and it makes it easy to compare old and new state.

```js
function createTodoStore() {
  let todos = [];
  let nextId = 1;
  const listeners = new Set();
  const notify = () => listeners.forEach((fn) => fn(todos));

  return {
    subscribe(fn) {
      listeners.add(fn);
      return () => listeners.delete(fn);
    },
    add(title) {
      todos = [...todos, { id: nextId++, title, done: false }];
      notify();
    },
    toggle(id) {
      todos = todos.map((t) => (t.id === id ? { ...t, done: !t.done } : t));
      notify();
    },
    remove(id) {
      todos = todos.filter((t) => t.id !== id);
      notify();
    },
  };
}
```

## 70: How do you build a tree from a flat list with parent ids?

Put every node in a `Map` by its id first, with an empty `children` array. Then walk the nodes again and attach each one to its parent. Nodes with no parent become roots. Ask what to do with orphans, meaning nodes whose parent id is missing, before you decide how to handle them.

```js
function buildTree(items) {
  const byId = new Map(
    items.map((item) => [item.id, { ...item, children: [] }]),
  );
  const roots = [];

  for (const node of byId.values()) {
    if (node.parentId == null) {
      roots.push(node);
    } else {
      byId.get(node.parentId)?.children.push(node);
    }
  }
  return roots;
}

buildTree([
  { id: 1, parentId: null },
  { id: 2, parentId: 1 },
  { id: 3, parentId: 2 },
]); // one root (1), with 2 as its child, and 3 under 2
```

## 71: How do you compare two version strings like 1.10.0 and 1.9.2?

Split both strings on dots and compare the numbers part by part. Treat a missing part as zero, so `1.2` equals `1.2.0`. Compare as numbers, not strings, because the string `'10'` sorts before `'9'`.

```js
function compareVersions(a, b) {
  const partsA = a.split(".").map(Number);
  const partsB = b.split(".").map(Number);
  const length = Math.max(partsA.length, partsB.length);

  for (let i = 0; i < length; i++) {
    const x = partsA[i] ?? 0;
    const y = partsB[i] ?? 0;
    if (x !== y) return x > y ? 1 : -1;
  }
  return 0;
}

compareVersions("1.10.0", "1.9.2"); // 1
compareVersions("1.2", "1.2.0"); // 0
```

Mention that the function does not check for bad input such as `'1.x'`, which would give `NaN`.

## 72: How do you solve two sum with a Map?

Walk the array once and store each number with its index. For each number, check whether the value that completes the target is already in the map. This gives O(n) time, compared with O(n squared) for two nested loops.

```js
function twoSum(nums, target) {
  const seen = new Map();
  for (let i = 0; i < nums.length; i++) {
    const need = target - nums[i];
    if (seen.has(need)) return [seen.get(need), i];
    seen.set(nums[i], i);
  }
  return null;
}

twoSum([2, 7, 11, 15], 9); // [ 0, 1 ]
```

## 73: How do you check whether brackets are valid?

Use a stack. Push each opening bracket. When you see a closing bracket, the top of the stack must be its matching opening bracket. At the end, the stack must be empty. Other characters are ignored in this version.

```js
function isValid(s) {
  const pairs = { ")": "(", "]": "[", "}": "{" };
  const stack = [];

  for (const ch of s) {
    if (ch in pairs) {
      if (stack.pop() !== pairs[ch]) return false;
    } else if ("([{".includes(ch)) {
      stack.push(ch);
    }
  }
  return stack.length === 0;
}

isValid("{[()]}"); // true
isValid("{[(])}"); // false
```

## 74: How do you reverse a linked list?

Walk the list once and point each node back to the previous one. Keep three variables: the previous node, the current node and the next node, saved before you change the pointer. The old head becomes the tail, and `prev` ends up as the new head.

```js
function reverseList(head) {
  let prev = null;
  let current = head;

  while (current !== null) {
    const next = current.next;
    current.next = prev;
    prev = current;
    current = next;
  }
  return prev;
}
```

## 75: How do you find the first character that does not repeat in a string?

Count each character in a `Map` on the first pass. On the second pass, return the first character whose count is 1. Two passes keep the order of the original string, which a single pass over the counts would lose.

```js
function firstUnique(s) {
  const counts = new Map();
  for (const ch of s) counts.set(ch, (counts.get(ch) ?? 0) + 1);

  for (const ch of s) {
    if (counts.get(ch) === 1) return ch;
  }
  return null;
}

firstUnique("swiss"); // 'w'
```

## 76: How do you write a binary search?

Keep a range with a low and a high index. Look at the middle value, and if it is too small, move low up. If it is too big, move high down. Stop when the value is found or the range is empty. The array must be sorted, and the search takes O(log n) time.

```js
function binarySearch(sorted, target) {
  let low = 0;
  let high = sorted.length - 1;

  while (low <= high) {
    const mid = Math.floor((low + high) / 2);
    if (sorted[mid] === target) return mid;
    if (sorted[mid] < target) low = mid + 1;
    else high = mid - 1;
  }
  return -1;
}

binarySearch([1, 3, 5, 7, 9], 7); // 3
```

## 77: How do you handle stale responses in an autocomplete?

When the user types a new query, the old request may finish after the new one and show old results. Keep one `AbortController`, abort the previous request before you start a new one, and ignore the abort error. Pair this with a debounce so you do not send a request on every key press.

```js
let controller;

async function search(query, render) {
  controller?.abort();
  controller = new AbortController();

  try {
    const response = await fetch(`/api/search?q=${encodeURIComponent(query)}`, {
      signal: controller.signal,
    });
    render(await response.json());
  } catch (error) {
    if (error.name !== "AbortError") throw error;
  }
}
```

## 78: How do you build infinite scroll with IntersectionObserver?

Place a sentinel element at the bottom of the list and watch it with `IntersectionObserver`. When it becomes visible, load the next page. Use a flag so you do not start two loads at once, and reset the flag in a `finally` block so an error does not block future loads.

```js
const sentinel = document.querySelector("#sentinel");
let loading = false;

const observer = new IntersectionObserver(async (entries) => {
  if (!entries[0].isIntersecting || loading) return;
  loading = true;
  try {
    await loadNextPage(); // assumed to exist in the app
  } finally {
    loading = false;
  }
});

observer.observe(sentinel);
```

Mention that you should call `observer.disconnect()` when there are no more pages.

## 79: How do you read a POST body with the Node.js http module?

Node.js streams the request body in chunks. Collect the chunks into a string, then parse the JSON. Return 400 when the JSON is invalid. In a real service you would also set a size limit, so one request cannot fill the memory.

```js
import { createServer } from "node:http";

createServer(async (req, res) => {
  if (req.method !== "POST" || req.url !== "/echo") {
    res.writeHead(404).end();
    return;
  }

  let body = "";
  for await (const chunk of req) body += chunk;

  let data;
  try {
    data = JSON.parse(body);
  } catch {
    res.writeHead(400, { "Content-Type": "application/json" });
    return res.end(JSON.stringify({ error: "invalid JSON" }));
  }

  res.writeHead(200, { "Content-Type": "application/json" });
  res.end(JSON.stringify({ received: data }));
}).listen(3000);
```

## 80: How do you write a fixed window rate limiter?

Store a counter and a window start time for each key, such as a user id. Reset the counter when the window has passed. Allow the call while the count is under the limit, and reject it after that. It is simple, but a client can send a burst at the edge of two windows, so say that trade-off.

```js
function createRateLimiter(limit, windowMs) {
  const hits = new Map();

  return function allow(key) {
    const now = Date.now();
    const entry = hits.get(key);

    if (!entry || now - entry.start >= windowMs) {
      hits.set(key, { start: now, count: 1 });
      return true;
    }
    if (entry.count < limit) {
      entry.count += 1;
      return true;
    }
    return false;
  };
}

const allow = createRateLimiter(5, 60_000);
allow("user-1"); // true for the first 5 calls in a minute
```

## 81: How do you write a cache with a time to live?

Store each value with its expiry time. When you read a value, check the time first. If it has expired, delete it and return `undefined`. This version removes expired keys only when they are read, so a real cache may also need a timer or a periodic sweep.

```js
class TtlCache {
  constructor(ttlMs) {
    this.ttlMs = ttlMs;
    this.map = new Map();
  }

  set(key, value) {
    this.map.set(key, { value, expiresAt: Date.now() + this.ttlMs });
  }

  get(key) {
    const entry = this.map.get(key);
    if (!entry) return undefined;
    if (Date.now() >= entry.expiresAt) {
      this.map.delete(key);
      return undefined;
    }
    return entry.value;
  }
}
```

## 82: How do you count word frequencies in a text?

Lowercase the text, pull out the words with a regular expression and count them in a `Map`. Sort the entries by count, highest first. The regex here only matches letters and apostrophes, so mention that numbers and other scripts need a different pattern.

```js
function wordCounts(text) {
  const counts = new Map();
  for (const word of text.toLowerCase().match(/[a-z']+/g) ?? []) {
    counts.set(word, (counts.get(word) ?? 0) + 1);
  }
  return [...counts].sort((a, b) => b[1] - a[1]);
}

wordCounts("the cat and the hat"); // [ [ 'the', 2 ], [ 'cat', 1 ], ... ]
```

## 83: How do you deep merge two objects?

Walk the keys of the source object. When both the source value and the target value are plain objects, merge them recursively. Otherwise the source value replaces the target value. Arrays are replaced, not merged, and you should say so if the interviewer asks what you want.

```js
const isPlainObject = (v) =>
  v !== null && typeof v === "object" && !Array.isArray(v);

function deepMerge(target, source) {
  const result = { ...target };
  for (const [key, value] of Object.entries(source)) {
    result[key] =
      isPlainObject(value) && isPlainObject(target[key])
        ? deepMerge(target[key], value)
        : value;
  }
  return result;
}

deepMerge({ a: { x: 1 }, b: 2 }, { a: { y: 3 } }); // { a: { x: 1, y: 3 }, b: 2 }
```

## 84: How do you write tests for a small function with node:test?

Use the built-in `node:test` runner and `node:assert/strict`, so you need no extra packages. Put each test in a `test` call, and run `node --test` in the project folder. Use the same examples you wrote down at the start of the round.

```js
// chunk.test.js
import { test } from "node:test";
import assert from "node:assert/strict";
import { chunk } from "./chunk.js";

test("splits an array into groups", () => {
  assert.deepEqual(chunk([1, 2, 3], 2), [[1, 2], [3]]);
});

test("returns an empty array for empty input", () => {
  assert.deepEqual(chunk([], 3), []);
});
```

## 85: How do you sort an array of objects by more than one key?

Use a comparison function. Compare the first key, and if the values are equal, the `||` operator moves on to the next key. Copy the array first with the spread operator, so you do not change the original order.

```js
const people = [
  { name: "Ana", age: 30 },
  { name: "Ben", age: 25 },
  { name: "Cy", age: 30 },
];

const sorted = [...people].sort(
  (a, b) => b.age - a.age || a.name.localeCompare(b.name),
);
// Ana and Cy (age 30, by name), then Ben (age 25)
```

## 86: How do you find duplicates in an array?

Keep one `Set` of values you have seen and another `Set` of values you have seen twice. Use the second set so each duplicate appears once in the result, even if it occurs three or more times.

```js
function findDuplicates(items) {
  const seen = new Set();
  const dupes = new Set();

  for (const item of items) {
    if (seen.has(item)) dupes.add(item);
    else seen.add(item);
  }
  return [...dupes];
}

findDuplicates([1, 2, 2, 3, 3, 3]); // [ 2, 3 ]
```

## 87: How do you build a queue with two stacks?

Push new items onto an inbox array. When you need to dequeue and the outbox is empty, move everything from the inbox to the outbox, which reverses the order. Then pop from the outbox. Each item moves at most twice, so the cost is O(1) on average.

```js
class Queue {
  constructor() {
    this.inbox = [];
    this.outbox = [];
  }

  enqueue(value) {
    this.inbox.push(value);
  }

  dequeue() {
    if (this.outbox.length === 0) {
      while (this.inbox.length > 0) this.outbox.push(this.inbox.pop());
    }
    return this.outbox.pop();
  }
}
```

## 88: How do you run async tasks one after another?

Use a `for...of` loop with `await` inside. Each task waits for the one before it to finish. This is the simple option when order matters or when each task depends on the last. Use a promise pool when you want speed with a limit.

```js
async function runInSeries(tasks) {
  const results = [];
  for (const task of tasks) {
    results.push(await task());
  }
  return results;
}
```

## 89: How do you turn a callback function into a promise?

Wrap the call in a `new Promise`. Call `reject` when the callback gets an error, and `resolve` with the value otherwise. Node.js also has `util.promisify`, which does this for functions that follow the error-first callback style, so mention it as the shorter option.

```js
import { readFile } from "node:fs";

function readFileAsync(path, encoding = "utf8") {
  return new Promise((resolve, reject) => {
    readFile(path, encoding, (err, data) =>
      err ? reject(err) : resolve(data),
    );
  });
}
```

## 90: How do you write your own Function.prototype.bind?

Return a new function that calls the original with the fixed `this` value. Put the bound arguments before the new ones. This version does not support calling the bound function with `new`, which the real `bind` does, so say so if the interviewer asks about it.

```js
function myBind(fn, thisArg, ...boundArgs) {
  return function (...args) {
    return fn.apply(thisArg, [...boundArgs, ...args]);
  };
}

function greet(greeting, punctuation) {
  return `${greeting}, ${this.name}${punctuation}`;
}
const hi = myBind(greet, { name: "Ada" }, "Hello");
hi("!"); // 'Hello, Ada!'
```

## 91: How do you debug a failing test during a live round?

Read the failure message first, then run only that test. Node.js can filter by name with `node --test --test-name-pattern="chunk"`. Compare the expected and actual values, and add one log at the point where they start to differ. Narrate each step, because the interviewer wants to see your method more than a quick fix.

## 92: What do you do when the interviewer changes the requirements mid-round?

Repeat the new requirement in your own words to confirm it. Ask which part is most important, and whether the old behavior still needs to work. Then decide if you can adjust the code in place or need to restructure it. Say what you will change before you change it, and keep the passing parts working.

## 93: How do you explain the trade-offs between two solutions?

Pick the two or three things that matter for this problem, such as speed, memory, readability and how easy the code is to change. Compare the options on those points with one small example. End with a clear choice and the reason for it. Interviewers like a decision more than a list of pros and cons.

## 94: How do you structure a small React take-home app?

Keep the layout simple. Put the API calls in a small module, put the state logic in custom hooks, and keep components focused on rendering. Use one folder per feature when the app has more than two or three screens. Explain the choice in the README, and avoid adding a state library unless the state really is shared across many components.

## 95: How do you build a client that reads every page of a paginated API?

An async generator is a clean fit. Fetch a page, yield its items, then follow the next link until there are none left. Check `response.ok` so an error stops the loop instead of returning bad data. The API shape below is assumed for the example.

```js
async function* fetchAllPages(url) {
  let next = url;

  while (next) {
    const response = await fetch(next);
    if (!response.ok) throw new Error(`Request failed: ${response.status}`);

    const body = await response.json();
    yield* body.items;
    next = body.nextUrl ?? null;
  }
}

for await (const item of fetchAllPages("https://api.example.com/items")) {
  console.log(item.id);
}
```

## 96: How do you validate input in a REST endpoint?

Check each field's type and value before you use it. Collect all the errors and return them together with status 400, so the client can fix everything in one go. Keep the validation in one function, so it is easy to test. Libraries such as Zod or Joi do the same job, but a small hand-written check is fine in a live round.

```js
function validateCreateUser(body) {
  const errors = [];
  if (typeof body?.email !== "string" || !body.email.includes("@")) {
    errors.push("email is invalid");
  }
  if (typeof body?.age !== "number" || body.age < 0) {
    errors.push("age must be a non-negative number");
  }
  return errors;
}
```

## 97: How do you lay out a small Node.js project for a take-home?

Keep the project flat and easy to read. Put the core logic in `src/`, tests in `test/`, and the entry point in `src/index.js` or the `package.json` start script. Add a `package.json` with a `test` script, and avoid folders you do not need yet. A reviewer should find the main logic in under a minute.

## 98: What should the run section of a README say?

List the exact steps a reviewer must follow: the Node.js version, the install command, the start command and the test command. Use code blocks for the commands so they can be copied. If the project needs environment variables, list them with example values. Test the steps on a clean folder before you submit.

## 99: How do you decide what to leave out of a take-home?

Start from the brief and list the required features. Build those first, then decide if an extra item adds value for the reviewer, such as a useful test or a clear error message. Leave out features that the brief does not ask for, such as deployment, auth or a full UI, unless they are clearly expected. Write the omissions in the README so they look like choices, not gaps.

## 100: How do you convert snake_case keys to camelCase?

Use a regular expression with a replace callback. Match an underscore followed by a lowercase letter, and turn that letter into an uppercase one. Apply the function to each key of the object, and say that nested objects would need a recursive call.

```js
const toCamel = (text) =>
  text.replace(/_([a-z])/g, (_, letter) => letter.toUpperCase());

toCamel("first_name"); // 'firstName'
toCamel("created_at_utc"); // 'createdAtUtc'
```

# Advanced Questions (101-150)

## 101: What do you do when a take-home asks for something the brief does not cover?

First check whether the item is really missing or just vague. If it is vague, make the smallest reasonable choice, write it in the README as an assumption and keep the code easy to change. If the item is clearly outside the brief, leave it out and say why. Asking the recruiter a short question is also fine if the answer would change the design a lot.

## 102: How do you prepare for a follow-up review interview?

Reread your own code as if a stranger wrote it. Run the tests, check the README against what the code really does, and write down the three choices you are least sure of. Prepare short answers for "why did you choose this?" and "what would you change with more time?" Expect the reviewer to ask you to change something live, so know how the project is laid out well enough to find the code fast.

## 103: How do you walk a reviewer through your take-home?

Start with the big picture: what the app does and how it is organized. Then open the core logic, explain the main flow, and show one test that matches it. Mention the decisions you are proud of and the parts you would rewrite. Keep it under ten minutes unless the reviewer asks for more detail.

## 104: How do you respond when a reviewer criticizes your code?

Listen fully and ask a question if the criticism is unclear. If it is right, say so and explain what you would change. If you made a choice on purpose, explain the reason and the trade-off, without getting defensive. Good candidates treat review as a conversation about the code, not a test of their ego.

## 105: What should you do in a pair programming round where the interviewer types everything?

Stay engaged. Explain each step you would take, and ask the interviewer to pause when you want to suggest a change. Offer to take the keyboard for a small part, if it feels natural. If the interviewer keeps control, focus on the reasoning: name the edge cases, call out risks and suggest tests they could run next.

## 106: How do you approach a pair programming round with unfamiliar code?

Ask for a short tour first: what the main files do, how to run the tests and what the current failure is. Read only the code you need for the task. Say what you think a function does, then check it by reading the code or running it. Interviewers want to see that you can learn a codebase quickly, not that you know every file.

## 107: How do you choose between a clean solution and an optimized one?

Start with the clean solution that is easy to explain and test. Then ask whether the input size or the requirements make the slower part a real problem. If they do, optimize that one part and keep the rest simple. Say why you chose each option, because the decision matters more than the speed of the final code.

## 108: How do you test concurrency logic like a promise pool?

The main risk is that more tasks run at once than the limit allows. Write tasks that track how many are running at the same moment, then check that the maximum never goes over the limit. Use short delays so the test runs fast, and check the results in the original order.

```js
// promise-pool.test.js
import { test } from "node:test";
import assert from "node:assert/strict";
import { promisePool } from "./promise-pool.js";

const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));

test("never runs more tasks than the limit at once", async () => {
  let running = 0;
  let maxRunning = 0;

  const tasks = Array.from({ length: 10 }, (_, i) => async () => {
    running += 1;
    maxRunning = Math.max(maxRunning, running);
    await sleep(10);
    running -= 1;
    return i;
  });

  const results = await promisePool(tasks, 3);
  assert.equal(maxRunning, 3);
  assert.deepEqual(
    results,
    Array.from({ length: 10 }, (_, i) => i),
  );
});
```

## 109: How do you test a debounce function without waiting in real time?

Use the mock timers in `node:test`. Enable the `setTimeout` mock on the test context, call the debounced function, then move the fake clock forward with `tick`. This makes the test fast and exact, so you can check that the function does not run one millisecond early.

```js
// debounce.test.js
import { test } from "node:test";
import assert from "node:assert/strict";
import { debounce } from "./debounce.js";

test("calls once, after the quiet period", (t) => {
  t.mock.timers.enable({ apis: ["setTimeout"] });
  const spy = t.mock.fn();
  const run = debounce(spy, 300);

  run("a");
  run("b");

  t.mock.timers.tick(299);
  assert.equal(spy.mock.callCount(), 0);

  t.mock.timers.tick(1);
  assert.equal(spy.mock.callCount(), 1);
  assert.deepEqual(spy.mock.calls[0].arguments, ["b"]);
});
```

## 110: Does an LRU cache need locks in Node.js?

Node.js runs your JavaScript on a single thread, so two synchronous method calls never run at the same time. The `Map` updates in `get` and `put` are safe because they have no `await` inside them. Locks become a concern only when you add async steps in the middle of an update, such as reading from a database before you write the value. In that case, load the data first and then update the cache in one step.

## 111: How would you share an LRU cache across several Node.js processes?

An in-memory `Map` lives in one process, so each instance has its own cache. For a shared cache, use an external store such as Redis, with a key expiry or a `maxmemory-policy` set to an LRU policy. Explain the trade-off: a shared cache adds a network hop and another system to run, but the hit rate and consistency across instances improve.

## 112: How do you avoid over-engineering a take-home?

Build only what the brief asks for, and make it work end to end first. Skip layers, patterns and abstractions that are not needed by the current features. If you feel the urge to add a plugin system or a generic framework, write that idea in the README as a future option instead. A simple, tested project reads better than a complex one with gaps.

## 113: How should you use an AI coding assistant when the policy allows it?

Use it for the work that saves time without replacing your thinking. Good examples are explaining an unfamiliar error, suggesting test names or reviewing your own diff for typos. Read and understand every line before you keep it. Be ready to explain any part of the code without the assistant, because the review will check that.

## 114: What should you do if AI-generated code in your take-home does not make sense to you?

Do not submit it. Remove it or rewrite it in your own way, then test the new version. Code you cannot explain is a risk in the review, even if it passes the tests. If the generated code looks useful, read the official docs for the function it uses and rebuild the logic from there.

## 115: How do you describe AI use in your README?

Be short and specific. Name the tool, say which parts used it, and state how you checked the output. For example, "I used an AI assistant to suggest test cases for the parser. I wrote the parser myself and checked each test against the spec." This tells the reviewer how you worked and builds trust.

## 116: What do company AI policies usually cover?

They usually cover three things: whether AI tools are allowed in a test, what kind of help is allowed and whether you must disclose its use. Some policies also ask you not to paste confidential data, such as the brief or other candidates' work, into an external tool. Read the whole policy and ask the recruiter about anything unclear before you start.

## 117: What do you do when the requirements in a take-home conflict?

Pick the requirement that the brief stresses most, or the one that is easiest to test. Write the conflict and your choice in the README, with a short note on the other option. If you can support both with a small config value or a flag, that may be a clean way out. Do not spend long hours on a conflict that a single sentence in the README can explain.

## 118: How do you scope a 45-minute live task to build a rate limiter with Redis?

Start by asking what the limit is, per user or per IP, and whether requests must be exact or can be approximate. Then pick the smallest working design, such as a fixed window with `INCR` and `EXPIRE`, and build that first. Mention the Redis version of the algorithm after the core works. Keep the scope visible, so the interviewer knows what you will cover in the time you have.

## 119: How do you handle a system design question during a live coding round?

Ask about the scale, the main use cases and the failure cases first. Sketch the main parts on the shared screen, such as the client, the API, the store and the cache. Name the trade-offs as you go, and say what you would measure. Keep the code parts small, because the interviewer wants to see the design thinking more than a full implementation.

## 120: How do you add cancellation to a promise pool?

Pass an `AbortSignal` into the pool. Check `signal.aborted` before a worker starts a new task, and pass the signal to each task so long tasks can stop early. Note that a task already running keeps going unless it reads the signal. The example below throws the abort reason to stop the workers.

```js
async function cancellablePool(tasks, limit, signal) {
  const results = new Array(tasks.length);
  let next = 0;

  async function worker() {
    while (next < tasks.length) {
      if (signal?.aborted) throw signal.reason;
      const index = next++;
      results[index] = await tasks[index](signal);
    }
  }

  await Promise.all(
    Array.from({ length: Math.min(limit, tasks.length) }, () => worker()),
  );
  return results;
}

const sleep = (ms) => new Promise((resolve) => setTimeout(resolve, ms));
const tasks = Array.from(
  { length: 5 },
  (_, i) => () => sleep(500).then(() => i),
);

const controller = new AbortController();
setTimeout(() => controller.abort(), 1000);
cancellablePool(tasks, 2, controller.signal).catch((err) =>
  console.log(err.name),
);
```

## 121: How do you keep partial results when some tasks in a pool fail?

Catch the error inside the worker for each task, and store a result that says whether it succeeded. This is the same idea as `Promise.allSettled`, applied to a limited pool. The caller then decides what to do with the failed items, such as retrying them or reporting them.

```js
async function settledPool(tasks, limit) {
  const results = new Array(tasks.length);
  let next = 0;

  async function worker() {
    while (next < tasks.length) {
      const index = next++;
      try {
        results[index] = { status: "fulfilled", value: await tasks[index]() };
      } catch (reason) {
        results[index] = { status: "rejected", reason };
      }
    }
  }

  await Promise.all(
    Array.from({ length: Math.min(limit, tasks.length) }, () => worker()),
  );
  return results;
}
```

## 122: What is a listener leak in an event emitter, and how do you catch it?

A listener leak happens when code adds listeners again and again but never removes them, such as adding a handler on every render. Memory grows, and each emit gets slower. Node.js prints a `MaxListenersExceededWarning` when one event gets more than 10 listeners by default. Fix the leak by removing listeners when the owner is gone, and use `once` for one-time work.

## 123: What status codes should a REST endpoint return for common cases?

Return 200 for a successful read or update, and 201 for a create, with a `Location` header when you can. Use 204 for a delete that has no body. Return 400 for malformed input, 401 when the user is not logged in, 403 when they are logged in but not allowed, 404 for a missing resource and 409 for a conflict such as a duplicate key. Use 422 if the team prefers it for validation errors.

## 124: How do you make a POST endpoint safe to retry?

Clients can send the same POST twice after a timeout, so the server might create two orders. Accept an `Idempotency-Key` header from the client, store the result for that key with an expiry, and return the saved result on any repeat. Say that this is needed for payments and similar actions, and that a PUT or DELETE is idempotent by design.

## 125: What do you do when the interviewer asks for a new feature after you say you are done?

Stay calm and check the new requirement. Ask what should happen first, then estimate the time it needs. Make the change in a small step, run the tests after each change and tell the interviewer what you touched. If the time is almost over, say what you would do next and where, instead of rushing and leaving broken code.

## 126: How do you give a good closing summary at the end of a live round?

Keep it to about thirty seconds. Say what the solution does, the complexity, the main edge cases you handled and any gaps you know about. Name one improvement you would make next. A clear summary helps the interviewer write good notes, even if the code had a rough spot.

## 127: What is the difference between a take-home and a work sample?

A take-home is a project-style task with a brief, usually a few hours, that you do alone. A work sample is a smaller, focused task that copies a real piece of the job, such as fixing a bug in a sample repo or writing one module. Both show real skills, but a work sample is often shorter and more tied to the team's actual code.

## 128: What should you do if your computer or internet fails during a live round?

Tell the interviewer right away and say what you can do. Switch to a phone hotspot or another device if you have one, and keep the same code in a shared file or gist so you can resume. If you cannot recover, ask the recruiter to reschedule. Do not hide the problem, because a quick and honest message is better than a silent drop-out.

## 129: What do you do when a take-home asks for a deployed app?

Read the brief carefully to see if the link is required or just nice to have. If it is required, deploy to a free tier of a service the company accepts, and test the live link before you submit. Put the URL at the top of the README. If you cannot deploy, run the app locally and explain why in the README.

## 130: What do you do in a live round when the language or framework is one you do not know well?

Say so at the start, and ask if you can use the language you know best if the team allows it. If you must use the required tool, focus on the logic first, since the core problem often works the same in both. Look up the exact method names in the official docs, and say what you are checking as you do it.

## 131: How do you debug a failing test suite that you did not write?

Start by running the whole suite once and noting which tests fail and what the messages say. Look for a shared cause, such as a setup step, a missing environment variable or a changed fixture. Fix one root cause, rerun, and repeat. Say your hypothesis out loud before each change, so the interviewer can follow your thinking.

## 132: How do you answer "why did you choose this data structure?"

Name what the code does most often, such as lookups by key, adding to the end or keeping things in order. Then explain how the structure supports that operation, for example, a `Map` gives fast lookups by key. Also say what you gave up, such as extra memory or the cost of keeping the order. Keep the answer tied to the problem, not to a list of facts.

## 133: How do you show your skill in a short time box without rushing?

Plan the time before you start. Spend the first few minutes on the approach and examples, then code the simple version, then test it, then improve it if there is time. Check the clock at each step, and tell the interviewer when you are moving on. Slow, clear steps look better than fast, messy code that you cannot explain.

## 134: How do you build a reusable practice set for live coding?

Keep a folder with ten or so small problems that cover arrays, maps, async code, timers, parsing and simple classes. For each one, write the solution, a set of tests and a short note on the trade-offs. Redo the problems after a week without looking at the answers, and track which ones take you longest. This gives you a steady set of patterns you can explain.

## 135: How should you run a mock live coding interview?

Use a real timer, a shared editor and a friend or a peer who will ask questions and push back. Start the round with the usual prompt, and do not allow pauses to look things up. After the round, watch a recording or write down what went well, what caused silence and where you lost time. Repeat with a new problem each time.

## 136: What is the time complexity of a promise pool, and how do you explain it?

The pool does the same total work as running all the tasks, so the total time depends on the task durations and the limit. If each task takes the same time `t` and there are `n` tasks with a limit of `k`, the total time is about `(n / k) * t`. The space cost is O(n) for the results array plus the workers. Say that the limit controls the speed and the memory use, not the work done.

## 137: What are common mistakes candidates make in a live round?

Starting to code before agreeing on the problem is one. Staying silent while thinking is another. Other common mistakes include skipping the examples, testing only the happy path, using very short names, hiding a known bug and not saying what is left unfinished. Most of these are fixed by a short plan and a habit of checking edge cases out loud.

## 138: What are common mistakes in take-home submissions?

The most common ones are missing or wrong run steps in the README, committed `node_modules`, tests that do not run, and code that does not match the brief. Many candidates also add features nobody asked for and leave the required ones half done. Before you submit, clone your repo into a clean folder and follow the README exactly.

## 139: What do you do when you disagree with a review comment?

Start by making sure you understand the comment. Then explain your reasoning and the trade-off you made. If the reviewer still prefers a different approach, you can agree to change it, or you can note it as a choice for later. Stay respectful and focused on the code. A calm discussion shows a good working style, even when you do not change your mind.

## 140: How do you present a solution you know is not optimal?

Say it is not optimal, and say why you chose it first. Explain the cost, such as O(n squared) time, and what would make it a problem. Then show how you would improve it and where the improvement would come from. Naming the trade-off yourself shows that you understand the problem better than a candidate who hides it.

## 141: How do you write a token bucket rate limiter, and where does it break?

A token bucket holds up to a set number of tokens, adds tokens at a steady rate and takes one token per request. A request is allowed only when a token is available. This allows short bursts and a steady average rate. It works only inside one process, so a load-balanced service needs a shared store, and the clock must be reliable.

```js
function createTokenBucket(capacity, refillPerSecond) {
  let tokens = capacity;
  let last = Date.now();

  return function take() {
    const now = Date.now();
    tokens = Math.min(
      capacity,
      tokens + ((now - last) / 1000) * refillPerSecond,
    );
    last = now;

    if (tokens >= 1) {
      tokens -= 1;
      return true;
    }
    return false;
  };
}

const take = createTokenBucket(10, 2); // bursts of 10, then 2 per second
```

## 142: How do you check that a debounce keeps the right this and arguments?

Put the debounced function on an object as a method, and check that `this` points to that object when the timer fires. Then call it with two or more arguments and check that the last call's arguments reach the original function. These checks are quick and catch the most common mistakes, such as using an arrow function where you need `this`.

```js
const counter = {
  value: 42,
  show: debounce(function () {
    console.log(this.value); // 42, because the wrapper keeps this
  }, 100),
};

counter.show();
```

## 143: How would you handle a take-home that needs a database?

First check if the brief allows an in-memory store or a file, since that avoids setup for the reviewer. If a real database is required, pick one that is easy to run, such as SQLite or a Docker Compose file with Postgres. Provide the schema or migrations, a seed script and a clear command to start the database. Put all of this in the README.

## 144: When should you use a library instead of writing your own code in a take-home?

Use a library for hard, well-tested problems such as date handling, validation of complex formats or cryptography. Write your own code for the small, specific logic the brief is testing, such as the business rules. Say in the README why you chose each one, because the reviewer wants to see that you know when to build and when to reuse.

## 145: How do you answer "how would this scale to a million users?"

Ask what "scale" means here, such as requests per second, data size or the number of concurrent connections. Name the parts that would break first, such as a single in-memory store, a slow query or a single server. Then suggest the steps in order: measure, cache the hot data, add more instances, and move shared state to an external store. Say that you would measure before you change anything.

## 146: What do you do if the interviewer asks you to stop coding and talk about design?

Stop typing and listen. Summarize the current code in two sentences so the interviewer knows you understood the change of focus. Then answer the design question with the same structure you use for coding: clarify the goal, sketch the parts, name the trade-offs and state the risks. Keep the code open in case the interviewer wants to return to it.

## 147: How do you ask for a minute to reset when you get stuck?

Say it directly: "I want to take a minute to rethink this approach." Then use the minute to reread the problem and the examples, and write a one-line plan. When you come back, say what you are trying next. A short, clear pause reads as control, while a long silence without a word reads as being lost.

## 148: Should you ask for feedback after a rejection from a take-home or live round?

Yes, if it is polite and short. Email the recruiter, thank them for the process and ask whether they can share one or two points you could work on. Many companies cannot share detailed notes, so take what you get without pushing. Use any feedback to change your practice, such as a topic to review or a habit to change.

## 149: How do you make sure your take-home runs on the reviewer's machine?

Use the Node.js version named in the brief, or set `engines` in `package.json` and add an `.nvmrc` file. Avoid absolute paths and any setting that only works on your machine. Run the install, test and start commands in a fresh clone or a new folder, and check the output matches the README. Mention the operating system you tested on if it matters.

## 150: How do you explain AI-assisted changes in a follow-up review?

Be direct about what the assistant did and what you did yourself. Show the parts you changed after its suggestion, and explain why you chose that version. If the reviewer asks about a line you cannot explain, say so and walk through it with them. Clear ownership of the code matters more than where the first draft came from.
