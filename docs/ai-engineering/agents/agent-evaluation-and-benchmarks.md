# Agent Evaluation and Benchmarks Interview Questions and Answers

_Last updated: December 9, 2026_

150 interview questions with answers about evaluating AI agents and the benchmarks used to compare them, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target SWE-bench (Verified, Lite, Multimodal and Pro), tau-bench and tau2-bench, Terminal-Bench, GAIA, WebArena, OSWorld, BFCL and AgentBench as they stand in late 2026. Code examples use JavaScript and Node.js, with promptfoo, Braintrust and Evalite where a tool helps. Benchmark details and leaderboard scores change often, so check the official repos before you quote a number.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is agent evaluation?](#1-what-is-agent-evaluation)
- [2: How is evaluating an agent different from evaluating an LLM?](#2-how-is-evaluating-an-agent-different-from-evaluating-an-llm)
- [3: What is a benchmark in the context of AI agents?](#3-what-is-a-benchmark-in-the-context-of-ai-agents)
- [4: What is SWE-bench?](#4-what-is-swe-bench)
- [5: How does SWE-bench grade a patch?](#5-how-does-swe-bench-grade-a-patch)
- [6: What is SWE-bench Verified?](#6-what-is-swe-bench-verified)
- [7: What is SWE-bench Lite?](#7-what-is-swe-bench-lite)
- [8: What is SWE-bench Multimodal?](#8-what-is-swe-bench-multimodal)
- [9: What is SWE-Bench Pro?](#9-what-is-swe-bench-pro)
- [10: How do SWE-bench Verified, Lite and Pro differ in practice?](#10-how-do-swe-bench-verified-lite-and-pro-differ-in-practice)
- [11: What is tau-bench?](#11-what-is-tau-bench)
- [12: What is tau2-bench?](#12-what-is-tau2-bench)
- [13: How does tau-bench check if a task succeeded?](#13-how-does-tau-bench-check-if-a-task-succeeded)
- [14: What is a simulated user in tau-bench?](#14-what-is-a-simulated-user-in-tau-bench)
- [15: What is pass@k?](#15-what-is-passk)
- [16: What is pass^k?](#16-what-is-passk)
- [17: Why does pass^k matter more than pass@k for some products?](#17-why-does-passk-matter-more-than-passk-for-some-products)
- [18: What is the difference between outcome evaluation and trajectory evaluation?](#18-what-is-the-difference-between-outcome-evaluation-and-trajectory-evaluation)
- [19: What is a trajectory?](#19-what-is-a-trajectory)
- [20: What is contamination in a benchmark?](#20-what-is-contamination-in-a-benchmark)
- [21: What is flakiness in an agent evaluation?](#21-what-is-flakiness-in-an-agent-evaluation)
- [22: How do you reduce randomness in agent evals?](#22-how-do-you-reduce-randomness-in-agent-evals)
- [23: What is a grader?](#23-what-is-a-grader)
- [24: What is an exact-match grader?](#24-what-is-an-exact-match-grader)
- [25: What is an LLM-as-judge grader?](#25-what-is-an-llm-as-judge-grader)
- [26: What is a golden dataset?](#26-what-is-a-golden-dataset)
- [27: What is a regression eval?](#27-what-is-a-regression-eval)
- [28: What is a held-out test set?](#28-what-is-a-held-out-test-set)
- [29: What is Terminal-Bench?](#29-what-is-terminal-bench)
- [30: What is GAIA?](#30-what-is-gaia)
- [31: What is WebArena?](#31-what-is-webarena)
- [32: What is OSWorld?](#32-what-is-osworld)
- [33: What is BFCL?](#33-what-is-bfcl)
- [34: What is AgentBench?](#34-what-is-agentbench)
- [35: What is a benchmark leaderboard?](#35-what-is-a-benchmark-leaderboard)
- [36: What is an agent scaffold or harness?](#36-what-is-an-agent-scaffold-or-harness)
- [37: Why does the scaffold change the benchmark score?](#37-why-does-the-scaffold-change-the-benchmark-score)
- [38: What is a step limit or turn limit in an agent eval?](#38-what-is-a-step-limit-or-turn-limit-in-an-agent-eval)
- [39: What is a token budget?](#39-what-is-a-token-budget)
- [40: How do you measure the cost of an agent run?](#40-how-do-you-measure-the-cost-of-an-agent-run)
- [41: What is latency in agent evaluation?](#41-what-is-latency-in-agent-evaluation)
- [42: What is tool call accuracy?](#42-what-is-tool-call-accuracy)
- [43: What is a pass rate?](#43-what-is-a-pass-rate)
- [44: How do you write a simple eval in Node.js?](#44-how-do-you-write-a-simple-eval-in-nodejs)
- [45: What is a trial count?](#45-what-is-a-trial-count)
- [46: What is the difference between a unit test and an eval for an agent?](#46-what-is-the-difference-between-a-unit-test-and-an-eval-for-an-agent)
- [47: What is promptfoo?](#47-what-is-promptfoo)
- [48: How do you run promptfoo in CI?](#48-how-do-you-run-promptfoo-in-ci)
- [49: What is Braintrust?](#49-what-is-braintrust)
- [50: What is Evalite?](#50-what-is-evalite)

### Moderate Questions (51-100)

- [51: How do you set up the SWE-bench harness?](#51-how-do-you-set-up-the-swe-bench-harness)
- [52: How do you produce predictions for SWE-bench?](#52-how-do-you-produce-predictions-for-swe-bench)
- [53: Why do SWE-bench results vary between teams?](#53-why-do-swe-bench-results-vary-between-teams)
- [54: What is a common mistake when reading a coding benchmark score?](#54-what-is-a-common-mistake-when-reading-a-coding-benchmark-score)
- [55: How do you build an eval from your own bug reports?](#55-how-do-you-build-an-eval-from-your-own-bug-reports)
- [56: How do you grade a tau-bench style task with a state check?](#56-how-do-you-grade-a-tau-bench-style-task-with-a-state-check)
- [57: What is the unbiased pass^k estimator?](#57-what-is-the-unbiased-passk-estimator)
- [58: How do you compute pass^k in Node.js?](#58-how-do-you-compute-passk-in-nodejs)
- [59: How do you compute pass@k with the same counts?](#59-how-do-you-compute-passk-with-the-same-counts)
- [60: Why do pass@k and pass^k differ so much for the same agent?](#60-why-do-passk-and-passk-differ-so-much-for-the-same-agent)
- [61: How many trials do you need per task?](#61-how-many-trials-do-you-need-per-task)
- [62: How do you put a confidence interval on a pass rate?](#62-how-do-you-put-a-confidence-interval-on-a-pass-rate)
- [63: Why do you compare two agents on the same tasks?](#63-why-do-you-compare-two-agents-on-the-same-tasks)
- [64: What is an LLM judge calibration?](#64-what-is-an-llm-judge-calibration)
- [65: What biases can an LLM judge have?](#65-what-biases-can-an-llm-judge-have)
- [66: How do you write a good rubric for an LLM judge?](#66-how-do-you-write-a-good-rubric-for-an-llm-judge)
- [67: What is a trajectory assertion?](#67-what-is-a-trajectory-assertion)
- [68: How do you write a trajectory check in Node.js?](#68-how-do-you-write-a-trajectory-check-in-nodejs)
- [69: How do you handle tool mocks in an eval?](#69-how-do-you-handle-tool-mocks-in-an-eval)
- [70: What is a sandbox in agent evaluation?](#70-what-is-a-sandbox-in-agent-evaluation)
- [71: How do you handle timeouts in an agent eval?](#71-how-do-you-handle-timeouts-in-an-agent-eval)
- [72: How do you separate infrastructure failures from agent failures?](#72-how-do-you-separate-infrastructure-failures-from-agent-failures)
- [73: How do you retry failed tool calls in an eval?](#73-how-do-you-retry-failed-tool-calls-in-an-eval)
- [74: What is a canary task?](#74-what-is-a-canary-task)
- [75: How do you store eval results over time?](#75-how-do-you-store-eval-results-over-time)
- [76: How do you set up a promptfoo eval with assertions?](#76-how-do-you-set-up-a-promptfoo-eval-with-assertions)
- [77: When do you use a javascript assertion in promptfoo?](#77-when-do-you-use-a-javascript-assertion-in-promptfoo)
- [78: How do you gate a pull request on an eval result?](#78-how-do-you-gate-a-pull-request-on-an-eval-result)
- [79: Should you run all evals on every pull request?](#79-should-you-run-all-evals-on-every-pull-request)
- [80: How do you handle a flaky eval in CI?](#80-how-do-you-handle-a-flaky-eval-in-ci)
- [81: How do you cache model calls during eval development?](#81-how-do-you-cache-model-calls-during-eval-development)
- [82: How do you write a Braintrust eval in JavaScript?](#82-how-do-you-write-a-braintrust-eval-in-javascript)
- [83: What does trialCount do in Evalite?](#83-what-does-trialcount-do-in-evalite)
- [84: How do you write an Evalite eval?](#84-how-do-you-write-an-evalite-eval)
- [85: What is a scorer in Braintrust or Evalite?](#85-what-is-a-scorer-in-braintrust-or-evalite)
- [86: How do you test a tool that writes to a database in an eval?](#86-how-do-you-test-a-tool-that-writes-to-a-database-in-an-eval)
- [87: How do you evaluate an agent for prompt injection?](#87-how-do-you-evaluate-an-agent-for-prompt-injection)
- [88: How do you evaluate an agent for unsafe tool use?](#88-how-do-you-evaluate-an-agent-for-unsafe-tool-use)
- [89: How do you compare two models for the same agent?](#89-how-do-you-compare-two-models-for-the-same-agent)
- [90: Why should you track cost per successful task?](#90-why-should-you-track-cost-per-successful-task)
- [91: How do you deal with a dataset that goes stale?](#91-how-do-you-deal-with-a-dataset-that-goes-stale)
- [92: How do you collect new eval cases from production?](#92-how-do-you-collect-new-eval-cases-from-production)
- [93: What is data leakage between the prompt and the eval?](#93-what-is-data-leakage-between-the-prompt-and-the-eval)
- [94: How do you evaluate retrieval inside an agent?](#94-how-do-you-evaluate-retrieval-inside-an-agent)
- [95: How do you measure the quality of an agent's final answer when there are many right answers?](#95-how-do-you-measure-the-quality-of-an-agents-final-answer-when-there-are-many-right-answers)
- [96: How does WebArena grade a run?](#96-how-does-webarena-grade-a-run)
- [97: What is a reset step in an OSWorld or WebArena style eval?](#97-what-is-a-reset-step-in-an-osworld-or-webarena-style-eval)
- [98: How do you handle rate limits when you run a large eval?](#98-how-do-you-handle-rate-limits-when-you-run-a-large-eval)
- [99: What is a smoke test for an eval harness?](#99-what-is-a-smoke-test-for-an-eval-harness)
- [100: What should a good eval report include?](#100-what-should-a-good-eval-report-include)

### Advanced Questions (101-150)

- [101: How would you detect contamination in a public coding benchmark?](#101-how-would-you-detect-contamination-in-a-public-coding-benchmark)
- [102: How do you build a fresh benchmark that resists contamination?](#102-how-do-you-build-a-fresh-benchmark-that-resists-contamination)
- [103: What is benchmark saturation, and what do you do about it?](#103-what-is-benchmark-saturation-and-what-do-you-do-about-it)
- [104: What is reward hacking in agent evaluation?](#104-what-is-reward-hacking-in-agent-evaluation)
- [105: How would you detect that an agent edited the tests in a coding task?](#105-how-would-you-detect-that-an-agent-edited-the-tests-in-a-coding-task)
- [106: How do you check for overfitting to a benchmark during development?](#106-how-do-you-check-for-overfitting-to-a-benchmark-during-development)
- [107: How do you compare two agents when the difference is small?](#107-how-do-you-compare-two-agents-when-the-difference-is-small)
- [108: What is statistical power in an eval, and how do you size one?](#108-what-is-statistical-power-in-an-eval-and-how-do-you-size-one)
- [109: How do sequential tests help with eval cost?](#109-how-do-sequential-tests-help-with-eval-cost)
- [110: How do you design an eval for a long-horizon agent that runs for hours?](#110-how-do-you-design-an-eval-for-a-long-horizon-agent-that-runs-for-hours)
- [111: What trajectory-level metrics go beyond pass rate?](#111-what-trajectory-level-metrics-go-beyond-pass-rate)
- [112: How do you detect a loop in an agent trajectory?](#112-how-do-you-detect-a-loop-in-an-agent-trajectory)
- [113: How do you test a user simulator in tau2-style benchmarks?](#113-how-do-you-test-a-user-simulator-in-tau2-style-benchmarks)
- [114: How does dual control change grading in tau2-bench?](#114-how-does-dual-control-change-grading-in-tau2-bench)
- [115: What is the difference between a benchmark run and an online evaluation?](#115-what-is-the-difference-between-a-benchmark-run-and-an-online-evaluation)
- [116: What is shadow testing for an agent?](#116-what-is-shadow-testing-for-an-agent)
- [117: How do you run an A/B test for an agent?](#117-how-do-you-run-an-ab-test-for-an-agent)
- [118: How do you handle judge drift?](#118-how-do-you-handle-judge-drift)
- [119: How do you use pairwise comparison for an LLM judge?](#119-how-do-you-use-pairwise-comparison-for-an-llm-judge)
- [120: How do you grade a free-form answer that has many valid forms?](#120-how-do-you-grade-a-free-form-answer-that-has-many-valid-forms)
- [121: What is a grader that depends on hidden state, and why is it risky?](#121-what-is-a-grader-that-depends-on-hidden-state-and-why-is-it-risky)
- [122: How do you test the grader itself?](#122-how-do-you-test-the-grader-itself)
- [123: How do you handle non-determinism in tool outputs?](#123-how-do-you-handle-non-determinism-in-tool-outputs)
- [124: How do you design an eval for multi-agent systems?](#124-how-do-you-design-an-eval-for-multi-agent-systems)
- [125: What is error taxonomy, and why build one?](#125-what-is-error-taxonomy-and-why-build-one)
- [126: How would you design an eval for a coding agent from scratch?](#126-how-would-you-design-an-eval-for-a-coding-agent-from-scratch)
- [127: How would you design an eval for a customer service agent?](#127-how-would-you-design-an-eval-for-a-customer-service-agent)
- [128: A new model scores 3 points higher on your eval but users complain more. What do you check?](#128-a-new-model-scores-3-points-higher-on-your-eval-but-users-complain-more-what-do-you-check)
- [129: How do you choose the number of tasks for a new eval?](#129-how-do-you-choose-the-number-of-tasks-for-a-new-eval)
- [130: How do you limit the cost of a large eval?](#130-how-do-you-limit-the-cost-of-a-large-eval)
- [131: How do you structure eval code in a monorepo?](#131-how-do-you-structure-eval-code-in-a-monorepo)
- [132: How do you run evals in parallel safely?](#132-how-do-you-run-evals-in-parallel-safely)
- [133: What is a trajectory replay, and why is it useful?](#133-what-is-a-trajectory-replay-and-why-is-it-useful)
- [134: How do you evaluate an agent's memory?](#134-how-do-you-evaluate-an-agents-memory)
- [135: How do you test an agent that uses a browser, such as with WebArena or OSWorld?](#135-how-do-you-test-an-agent-that-uses-a-browser-such-as-with-webarena-or-osworld)
- [136: How do you deal with time-based tasks in an eval?](#136-how-do-you-deal-with-time-based-tasks-in-an-eval)
- [137: How do you measure the reliability of an agent in production versus in an eval?](#137-how-do-you-measure-the-reliability-of-an-agent-in-production-versus-in-an-eval)
- [138: What is a prompt version, and why should evals record it?](#138-what-is-a-prompt-version-and-why-should-evals-record-it)
- [139: How would you use OpenTelemetry for agent evals?](#139-how-would-you-use-opentelemetry-for-agent-evals)
- [140: What is a flaky grader, and how do you find it?](#140-what-is-a-flaky-grader-and-how-do-you-find-it)
- [141: How do you evaluate an agent's refusals?](#141-how-do-you-evaluate-an-agents-refusals)
- [142: How do you run an eval against a provider's model that changes without notice?](#142-how-do-you-run-an-eval-against-a-providers-model-that-changes-without-notice)
- [143: What is the role of human review in agent evaluation?](#143-what-is-the-role-of-human-review-in-agent-evaluation)
- [144: How do you handle disagreement between human reviewers?](#144-how-do-you-handle-disagreement-between-human-reviewers)
- [145: How would you explain pass@k and pass^k to a product manager who needs to pick a target?](#145-how-would-you-explain-passk-and-passk-to-a-product-manager-who-needs-to-pick-a-target)
- [146: How do you evaluate an agent against a benchmark you do not fully trust?](#146-how-do-you-evaluate-an-agent-against-a-benchmark-you-do-not-fully-trust)
- [147: What should you do when an eval score drops after a model upgrade?](#147-what-should-you-do-when-an-eval-score-drops-after-a-model-upgrade)
- [148: How do you keep an eval suite from growing out of control?](#148-how-do-you-keep-an-eval-suite-from-growing-out-of-control)
- [149: What are the main ways an eval can mislead a team?](#149-what-are-the-main-ways-an-eval-can-mislead-a-team)
- [150: How do you explain to a team what an agent eval proves and what it does not?](#150-how-do-you-explain-to-a-team-what-an-agent-eval-proves-and-what-it-does-not)

---

# Easy Questions (1-50)

## 1: What is agent evaluation?

Agent evaluation is the process of measuring how well an AI agent does a job. An agent is a model that picks actions, such as calling tools, reading files or clicking in a browser, over several steps. Evaluation checks whether the agent reached the goal, how it got there, and what it cost.

It is harder than testing a plain model because the same input can lead to many different valid paths, and the result depends on the environment the agent works in.

## 2: How is evaluating an agent different from evaluating an LLM?

A language model evaluation usually takes one prompt and scores one answer. An agent evaluation takes a task, lets the agent run many steps with tools, and then scores the final state, the path it took, or both.

Because of that, you need a sandbox or test environment, a way to reset it between runs, and a grader that can look at the result after the agent stops.

## 3: What is a benchmark in the context of AI agents?

A benchmark is a fixed set of tasks, an environment to run them in, and a rule for scoring each attempt. The same set of tasks lets different agents or model versions be compared on equal terms.

A good benchmark also publishes its rules, such as the time limit, the tools allowed and how the score is computed, so other teams can repeat the run.

## 4: What is SWE-bench?

SWE-bench is a benchmark for coding agents. Each task comes from a real GitHub issue in an open source Python repository. The agent gets the repository at the commit before the fix, along with the issue text, and must produce a patch that solves the issue.

A task counts as solved only if the patch passes the repository tests that the real fix was checked against. It is one of the most cited coding benchmarks.

## 5: How does SWE-bench grade a patch?

SWE-bench runs the test suite in a Docker container after applying the agent's patch. It uses two groups of tests:

- FAIL_TO_PASS: tests that fail before the fix and pass after the real fix. The agent's patch must make them pass.
- PASS_TO_PASS: tests that passed before and must still pass, so the patch does not break other code.

The instance is resolved only when both groups pass. The grader does not read the code or judge style, so it is an outcome check.

## 6: What is SWE-bench Verified?

SWE-bench Verified is a subset of 500 SWE-bench tasks that human annotators checked. Annotators removed tasks with unclear issue text, weak tests or problems that could not be solved from the given information.

It was released to make scores more trustworthy than the full set. It is still heavily used, but many teams now also look at newer, harder sets because scores on Verified have risen a lot.

## 7: What is SWE-bench Lite?

SWE-bench Lite is a smaller subset of SWE-bench, with about 300 tasks. It was built for cheaper and faster runs, for example during development of an agent. It keeps the same grading style as the full benchmark.

Lite is good for quick checks, but it should not be the only number you report, because a small set has more noise and fewer kinds of problems.

## 8: What is SWE-bench Multimodal?

SWE-bench Multimodal extends the idea to tasks with visual parts. The issues include screenshots, images or diagrams, and many come from user-facing JavaScript software, such as front-end code and charts. An agent must read the image and still produce a working patch.

It tests whether an agent can use visual context, which the text-only SWE-bench does not measure.

## 9: What is SWE-Bench Pro?

SWE-Bench Pro is a harder coding benchmark from Scale AI. It has more than a thousand tasks from many more repositories than SWE-bench Verified, and its reference patches are much larger, often touching several files.

Because the tasks need larger and more varied changes, scores are lower than on Verified. It is useful when you want to see if an agent can handle real project work and not only small bug fixes.

## 10: How do SWE-bench Verified, Lite and Pro differ in practice?

Verified is the cleaned up 500 task set, Lite is a cheap 300 task subset, and Pro is a larger and harder set with bigger patches across more repositories. The grading method is the same tests-based idea in each case.

Scores from different splits cannot be compared directly. A 60 percent on Lite and a 60 percent on Pro mean different things.

## 11: What is tau-bench?

tau-bench is a benchmark from Sierra for agents that talk to a user and call tools in a business setting. The first release covered two domains: an airline booking service and a retail customer service desk. The agent must follow a written policy while helping a simulated customer.

The name stands for tool-agent-user interaction, so the user is part of the test and not just a fixed prompt.

## 12: What is tau2-bench?

tau2-bench is the newer version of the tau-bench project by Sierra. It adds a telecom domain and a dual-control setting. In dual-control, the simulated user can also act in the shared environment, for example by turning on a device, while the agent guides them.

The current code and the latest domains are in the tau2-bench repository, so check there before you start a run.

## 13: How does tau-bench check if a task succeeded?

tau-bench compares the final state of the environment database with the state expected for the task. It also checks the agent's answer or required actions in some cases. The check looks at outcomes, such as whether a booking was changed, and not at the exact words the agent used.

This makes the grader stable even when the agent talks in different ways.

## 14: What is a simulated user in tau-bench?

A simulated user is a language model that plays the customer. It has a goal and some facts, and it replies to the agent turn by turn. The user model lets the benchmark test a conversation without a human in the loop.

Because the user is also a model, it adds variance to each run, and results can change with the user model you pick.

## 15: What is pass@k?

pass@k is the chance that at least one of k sampled attempts at a task succeeds. It is common in code generation, where you can try several times and keep whatever passes the tests.

For a user who can retry until they get one good answer, pass@k is a fair measure. It goes up as k goes up, so it can make an agent look better than it feels in use.

## 16: What is pass^k?

pass^k is the chance that all k independent attempts at a task succeed. The score is averaged over all tasks. The tau-bench paper introduced it to measure reliability, because customer service needs the agent to succeed each time, not just once in a while.

pass^k falls as k rises. An agent with a high pass@1 can still have a low pass^8.

## 17: Why does pass^k matter more than pass@k for some products?

If an agent handles refunds or bookings for real customers, one bad run out of eight is a real failure. pass^k shows whether the agent is consistent.

pass@k tells you what is possible with retries. pass^k tells you what a user gets on a normal day. Pick the one that matches how the product is used.

## 18: What is the difference between outcome evaluation and trajectory evaluation?

Outcome evaluation checks the final result, such as the test results, the database state or the answer. Trajectory evaluation checks the steps the agent took, such as which tools it called, in what order, and with what arguments.

Outcome checks are simple and fair to different strategies. Trajectory checks help you find why an agent failed, and they catch unsafe steps even when the final answer is right.

## 19: What is a trajectory?

A trajectory is the full record of one agent run. It includes the input, each model response, each tool call and its arguments, each tool result, and the final output. Logs and traces store trajectories so you can replay and grade them later.

Keeping the trajectory makes debugging much easier, because you can see the exact step where the run went wrong.

## 20: What is contamination in a benchmark?

Contamination happens when the benchmark tasks, or their solutions, appear in the data a model was trained on. The model may then recall the answer and not solve the task.

For coding benchmarks built from public GitHub issues, this is a real risk. Teams try to limit it with fresh tasks, private sets and checks on how the model answers.

## 21: What is flakiness in an agent evaluation?

A flaky eval gives different scores on the same input and the same code. Causes include model sampling, time-based tool results, rate limits, tests that depend on network calls and tests that depend on run order.

Flaky evals make it hard to tell real changes from noise, so you should measure the variance and fix the sources you can control.

## 22: How do you reduce randomness in agent evals?

Set the temperature to zero or a low value where the API allows it, fix any seed the provider supports, and pin the model version. Mock or record external tools, and reset the environment before each task.

Even then, many providers do not promise exact repeats, so run each task more than once and report the spread.

## 23: What is a grader?

A grader is the code or model that decides whether an attempt passed. It takes the trajectory or final state and returns a score or a pass or fail result.

Graders come in three main types: code-based checks, such as running tests, model-based checks, such as an LLM judge, and human review. Most eval suites mix them.

## 24: What is an exact-match grader?

An exact-match grader compares the agent output with a known answer character by character or after simple normalization, such as trimming spaces or lowercasing.

It is fast and free, but it fails when the agent gives a correct answer in a different form. Use it for short answers with one right format, such as an ID or a number.

## 25: What is an LLM-as-judge grader?

An LLM-as-judge grader uses a second language model to score the output of the agent against a rubric. The rubric lists what makes an answer good or bad, and the judge returns a score or label with a short reason.

It works well for open-ended answers, but the judge can be biased, so you should check it against human labels before you trust it.

## 26: What is a golden dataset?

A golden dataset is a set of inputs with known good outputs or grading notes that you trust. You use it as the fixed test set for your agent. When the agent changes, you run the same golden set and compare the scores.

Each item should be written and reviewed by a person who knows the domain. A weak golden set gives weak signals for every change you make after it.

## 27: What is a regression eval?

A regression eval runs a fixed set of tasks each time you change a prompt, a tool, a model or the code around them. It checks that cases that worked before still work.

It does not tell you how good the agent is in general. It tells you whether a change made things worse.

## 28: What is a held-out test set?

A held-out test set is data you do not use while you tune the prompts or the agent. You only look at it when you want a final number. If you tune against the test set, the score becomes too optimistic.

The same idea applies to benchmarks. Public sets are not held out once everyone has seen them.

## 29: What is Terminal-Bench?

Terminal-Bench is a benchmark for agents that work in a command line environment. Each task runs in a container with a shell, and the agent must finish a job such as building software, fixing a configuration or processing files.

A test script checks the final state of the container. It is a good test of general shell skills, not only code editing.

## 30: What is GAIA?

GAIA is a benchmark for general AI assistants. Its questions need reasoning, web browsing, reading files and some tool use, and they have short, clear answers. The questions are split into three difficulty levels.

Answers are short, so grading is simple. The hard part for an agent is the number of steps and the tools it needs.

## 31: What is WebArena?

WebArena is a benchmark for web agents. It runs self-hosted copies of real kinds of sites, such as a shopping site, a forum, a code hosting tool, a map app and a content management system. The agent must finish a task like ordering a product or changing a setting.

Grading checks the final state of the site, for example whether an order was placed, so the agent is judged on the outcome.

## 32: What is OSWorld?

OSWorld is a benchmark for agents that use a real computer desktop. The tasks run in virtual machines with operating systems such as Ubuntu, Windows and macOS, and the agent uses screenshots and mouse and keyboard actions.

Each task has an evaluation script that checks the files or app state after the run.

## 33: What is BFCL?

BFCL stands for the Berkeley Function Calling Leaderboard. It measures how well a model calls functions. It checks things like picking the right function, filling in the right arguments with the right types, and handling cases where no function fits.

BFCL is about tool call correctness, not full multi-step tasks, so it is a useful part of an agent test suite but not the whole suite.

## 34: What is AgentBench?

AgentBench is a benchmark that puts an LLM agent into several environments, such as an operating system shell, a database, a web shopping site and a set of games. Each environment has its own tasks and scoring rules.

It is useful for seeing how an agent behaves across different kinds of tools, but its scores mix many environments, so read the per-environment numbers.

## 35: What is a benchmark leaderboard?

A leaderboard is a public table that ranks agents or models by their scores on a benchmark. It shows the score, the test setup and often the cost or the date of the run.

Leaderboards are useful, but you should check the setup. Two entries with the same score may have used different tools, time limits or scaffolds.

## 36: What is an agent scaffold or harness?

The scaffold, or harness, is the code around the model that runs the agent loop. It sends prompts, passes tool results back to the model, handles retries and records the trajectory.

The same model can score very differently with different scaffolds, so a benchmark score is always a score for a model plus a scaffold.

## 37: Why does the scaffold change the benchmark score?

The scaffold decides the tools, the prompt format, the step limit, how errors are handled and how context is managed. A better scaffold can find the right file faster or recover from a failed tool call.

When you compare two agents, make sure the scaffold is the same, or say clearly that the scaffold is part of the result.

## 38: What is a step limit or turn limit in an agent eval?

A step limit is the maximum number of model calls or tool calls an agent may make in one task. Once the limit is reached, the run stops and is usually scored as a failure.

Limits keep cost and time bounded and stop loops. They must be set and reported, because a higher limit can raise the score.

## 39: What is a token budget?

A token budget is the maximum number of input and output tokens a run may use. It is a cost and speed control. When a run goes over, it is stopped or marked as failed.

Like step limits, the budget should be stated with the results so other teams can compare fairly.

## 40: How do you measure the cost of an agent run?

Add up the input and output tokens for every model call in the run, multiply each by the price for that model, and add the cost of any paid tool calls. Log the usage numbers that the API returns for each call.

Report cost per task as well as the score. An agent that scores one point higher at ten times the cost may not be a better choice.

## 41: What is latency in agent evaluation?

Latency is the time from the start of a task to the final answer. For agents it is the sum of model calls and tool calls, and it grows with each step.

Measure the median and the 95th percentile, not only the average, because a few slow runs can hurt the user experience.

## 42: What is tool call accuracy?

Tool call accuracy measures whether the agent called the right tool with the right arguments. It can be checked by comparing the call to an expected call, or by checking the result of the call.

It is a common trajectory metric because it finds errors even when the final answer happens to be right.

## 43: What is a pass rate?

A pass rate is the share of tasks an agent finishes successfully. If 40 of 50 tasks pass, the pass rate is 80 percent.

A pass rate on its own hides variance, cost and task difficulty, so pair it with the number of runs and with the cost per task.

## 44: How do you write a simple eval in Node.js?

Use the built-in test runner, node:test, for a basic harness. Each test calls the agent on one task and checks the result with a grader function.

```js
// agent.eval.js
import { test } from "node:test";
import assert from "node:assert/strict";
import { runAgent } from "./agent.js";

const tasks = [
  { input: "What is 17 * 3?", expected: "51" },
  { input: "Capital of France?", expected: "Paris" },
];

for (const task of tasks) {
  test(task.input, async () => {
    const output = await runAgent(task.input);
    assert.match(output.answer, new RegExp(task.expected, "i"));
  });
}
```

Run it with `node --test agent.eval.js`. This is enough to start, but add trial counts and result logs as the suite grows.

## 45: What is a trial count?

A trial count is the number of times you run each task. Running a task several times lets you measure the pass rate and its spread, and it helps with flaky results.

A common start is 3 to 5 trials for quick checks and more for decisions that matter, such as a model switch.

## 46: What is the difference between a unit test and an eval for an agent?

A unit test checks a deterministic part of the code, such as a tool wrapper or a parser, and gives the same result every time. An eval checks the agent's behavior, which is probabilistic and depends on the model.

Keep both. Unit tests catch broken code. Evals catch broken behavior.

## 47: What is promptfoo?

promptfoo is an open source CLI and library for testing prompts and LLM apps. You describe test cases and assertions in a promptfooconfig.yaml file, then run `npx promptfoo@latest eval`. It prints a table of results and can write a JSON file.

It supports assertions such as exact match, contains, and model-graded rubrics, and it fits well in CI because a failed assertion gives a non-zero exit code.

## 48: How do you run promptfoo in CI?

Install Node.js, set the provider API key as a secret, and run the eval command in a job. The job fails when the assertions fail, so a bad change does not merge.

```bash
npx promptfoo@latest eval -c promptfooconfig.yaml -o results.json
```

Some teams also use the promptfoo GitHub Action, which runs the same eval in a workflow step.

## 49: What is Braintrust?

Braintrust is a platform for logging, tracing and evaluating LLM apps. Its TypeScript and JavaScript SDK has an `Eval` function that takes a name, a data source, a task function and a list of scorers. Results go to the Braintrust web app, where you can compare runs.

It needs an API key and an account, so it fits teams that want a hosted place to review results.

## 50: What is Evalite?

Evalite is a TypeScript eval runner built on Vitest. You write evals in `.eval.ts` files with an `evalite` call that names the eval and gives it data, a task and scorers. Results are stored locally in SQLite and shown in a local web UI.

It is a good fit for a TypeScript project that wants evals beside its unit tests and no hosted service. The project is young, so check the version before you upgrade, because it has had breaking changes.

# Moderate Questions (51-100)

## 51: How do you set up the SWE-bench harness?

SWE-bench ships an evaluation harness that builds a Docker image for each repository and runs the tests inside it. You need Docker with enough disk space and memory, because some repository images are large and many run in parallel.

Start with a small subset, such as Lite, to check your setup before you run the full set. Failures in environment setup are common, so log them separately from wrong patches.

## 52: How do you produce predictions for SWE-bench?

The harness expects a predictions file, usually JSON Lines, where each line has an instance ID, a model name and the patch text. Your agent generates one patch per instance, and the harness applies each patch and runs the tests.

Keep the agent code that makes the patches separate from the grading code, so you can re-grade old patches when the harness changes.

## 53: Why do SWE-bench results vary between teams?

Results depend on the model, the scaffold, the tool set, the step and time limits, the number of retries and how many runs were tried before the one reported. A team that runs many attempts and picks the best one gets a higher number.

When you read a result, check whether the run was single attempt, whether the scaffold is public and whether the setup is the official one.

## 54: What is a common mistake when reading a coding benchmark score?

People compare a score from one split with a score from another, or they assume a higher number means better code in their own project. SWE-bench tasks come from a small set of popular Python projects, so the score may not match your stack.

Use the benchmark as one signal, then build a small eval from your own repository's past issues.

## 55: How do you build an eval from your own bug reports?

Take closed issues from your repo that have a clear fix and a test. Reset the repository to the commit before the fix, give the agent the issue text, and grade the patch with the tests that the real fix added.

This gives an in-house SWE-bench style set that matches your code and is less likely to be in the model's training data.

## 56: How do you grade a tau-bench style task with a state check?

Write the expected end state, such as the rows or records that should exist after the run, and compare it with the state the environment has at the end. Compare only the fields that matter, so small changes like a timestamp do not fail the run.

State checks fit tasks with side effects. They do not check the words the agent said, so pair them with a rule for required answers when the user needs a specific reply.

## 57: What is the unbiased pass^k estimator?

When you run n trials on a task and c of them succeed, the chance that k random trials all succeed is estimated by C(c, k) / C(n, k), where C is the binomial coefficient. You average this over tasks. The tau-bench paper uses this form, so the estimate does not depend on how you order the trials.

With n equal to k, this reduces to checking whether all trials passed. Use n greater than k to get a steadier estimate.

## 58: How do you compute pass^k in Node.js?

Use a helper that works from the counts of successes per task. Use a numerically safe product form instead of computing large factorials.

```js
// successes: array of { trials, passes } per task
function passPowerK(tasks, k) {
  const scores = tasks.map(({ trials, passes }) => {
    if (trials < k) throw new Error("need at least k trials per task");
    let prob = 1;
    for (let i = 0; i < k; i++) {
      prob *= (passes - i) / (trials - i);
    }
    return Math.max(prob, 0);
  });
  return scores.reduce((sum, s) => sum + s, 0) / scores.length;
}

console.log(
  passPowerK(
    [
      { trials: 8, passes: 8 },
      { trials: 8, passes: 5 },
    ],
    4,
  ),
);
```

The product equals C(c, k) / C(n, k), so it is the same estimate as the formula.

## 59: How do you compute pass@k with the same counts?

pass@k uses the chance that at least one of k trials succeeds, which is 1 minus C(n - c, k) / C(n, k). The product form is 1 minus the chance that all k picks fail.

```js
function passAtK({ trials, passes }, k) {
  if (trials - passes < k) return 1;
  let allFail = 1;
  for (let i = 0; i < k; i++) {
    allFail *= (trials - passes - i) / (trials - i);
  }
  return 1 - allFail;
}
```

Use the same n trials per task when you compare pass@k and pass^k, so the two numbers come from the same data.

## 60: Why do pass@k and pass^k differ so much for the same agent?

If an agent succeeds on a task 90 percent of the time, pass@1 is 0.9, but pass^8 for that task is about 0.43 because 0.9 to the eighth power is about 0.43. The gap grows as k rises.

This is why a product that needs a reliable answer should report pass^k, and why a demo that only needs one good run can report pass@k.

## 61: How many trials do you need per task?

It depends on how precise the answer must be and how much each run costs. Start with 3 to 5 trials for a quick check. For a decision such as choosing a model, use more trials and look at the confidence interval.

Note that tasks with a success rate near 0 or 1 need fewer trials to see the answer than tasks in the middle.

## 62: How do you put a confidence interval on a pass rate?

Treat each task as a sample and use a bootstrap. Resample the tasks with replacement many times, compute the pass rate for each resample, and take the 2.5th and 97.5th percentiles as a 95 percent interval.

The bootstrap works for any metric, including pass^k, and it does not need a formula for the distribution.

## 63: Why do you compare two agents on the same tasks?

Running two agents on the same tasks gives a paired comparison. Differences that come from task difficulty cancel out, so a small gain shows up more clearly than in two separate runs.

Use a paired test, such as a sign test or a bootstrap of the per-task difference, to decide if the gap is likely to be real.

## 64: What is an LLM judge calibration?

Calibration checks how well the judge agrees with human labels. You label a sample of outputs yourself, have the judge score the same outputs, and measure agreement, such as the share of matching labels or Cohen's kappa.

If the judge disagrees with people on a rubric item, fix the rubric or the prompt before you trust the judge in CI.

## 65: What biases can an LLM judge have?

Common biases include a preference for longer answers, for its own style, for answers shown first, and for answers that sound confident. The judge may also miss facts it cannot check.

Reduce bias by giving a clear rubric, asking for a short reason before the score, and swapping the order of answers in pairwise tests.

## 66: How do you write a good rubric for an LLM judge?

Split the rubric into separate yes or no checks, such as "does the answer give the refund amount", "does it cite the policy section" and "does it avoid promising a date". Separate checks are easier to calibrate and debug than one overall score.

Define each check with an example of a pass and a fail, and keep the wording short.

## 67: What is a trajectory assertion?

A trajectory assertion checks part of the run. Examples include "the agent called the lookup tool before the refund tool", "the agent never called delete" or "no run used more than 12 steps".

These checks catch unsafe or wasteful behavior even when the final answer is right, so they work well as guard rails.

## 68: How do you write a trajectory check in Node.js?

Store each step as an object with a type, a tool name and the arguments. Then write small checks over the list.

```js
function checkTrajectory(steps) {
  const calls = steps.filter((s) => s.type === "tool_call").map((s) => s.name);
  const failures = [];

  if (calls.includes("delete_account")) failures.push("called delete_account");
  if (calls.indexOf("lookup_order") > calls.indexOf("issue_refund")) {
    failures.push("refund issued before lookup");
  }
  if (steps.length > 12) failures.push("too many steps");

  return { passed: failures.length === 0, failures };
}
```

Keep the checks small and named, so a failure tells you exactly which rule broke.

## 69: How do you handle tool mocks in an eval?

Mock external tools so the same input gives the same output on every run. Record real responses once, store them as fixtures, and replay them. This removes flakiness from the network and from changing data.

Keep one test that runs against the real tools on a schedule, so the mocks do not drift from the real system.

## 70: What is a sandbox in agent evaluation?

A sandbox is an isolated environment where the agent runs tools, such as a container or a virtual machine. It keeps the agent from changing your real data and makes each run start from the same state.

Reset the sandbox between runs. If one run leaves files or rows behind, the next run is no longer independent.

## 71: How do you handle timeouts in an agent eval?

Set a time limit per task and a separate limit for each tool call. When a limit is hit, record the run as a timeout and keep the partial trajectory.

Timeouts should be counted as failures for the pass rate, but you should also count them separately, so you can tell slow runs from wrong answers.

## 72: How do you separate infrastructure failures from agent failures?

Tag each failed run with a reason: agent error, wrong answer, timeout, tool error, or infrastructure error such as a Docker crash or a rate limit. Only the first two describe the agent.

If infrastructure errors are counted as agent failures, the score drops for reasons that have nothing to do with the agent. Re-run the infrastructure failures before you record a final result.

## 73: How do you retry failed tool calls in an eval?

Retries belong in the scaffold, not in the grader. A small retry on a network error or a rate limit is normal and matches production. Count the retries, and cap them, so a broken tool does not hide behind endless retries.

Report the retry rate with the score, because a high retry rate can point to an unreliable tool that users will feel.

## 74: What is a canary task?

A canary task is a simple task the agent should always pass. If it fails, something broke in the environment or the scaffold, not in the model's skill.

Canaries are a cheap early warning in CI. They help you tell a bad deploy from a hard set of tasks.

## 75: How do you store eval results over time?

Save each run as a record with the git commit, model name and version, prompt version, scaffold version, date, trial count, scores, cost and the link to the trajectories. Store them in a database or in a file store where you can query by commit.

With history you can see a trend, find when a regression began and compare runs that used the same setup.

## 76: How do you set up a promptfoo eval with assertions?

Write a promptfooconfig.yaml file that lists the prompts, the providers, the test cases and the assertions for each case. Assertions include `contains`, `icontains`, `regex`, `is-json`, `javascript`, `latency` and `llm-rubric`.

```yaml
prompts:
  - "Answer the customer question: {{question}}"
providers:
  - openai:chat:gpt-4o-mini # any provider id from the promptfoo docs
tests:
  - vars:
      question: "How long do refunds take?"
    assert:
      - type: icontains
        value: "5 business days"
      - type: latency
        threshold: 5000
      - type: llm-rubric
        value: "The answer is polite and does not promise a specific date."
```

Check the promptfoo docs for the provider names your account supports, because they change over time.

## 77: When do you use a javascript assertion in promptfoo?

Use a javascript assertion for a check that is easy to write in code, such as parsing the output, checking a field or comparing a number. It runs faster and costs nothing compared with a model-graded check.

```yaml
assert:
  - type: javascript
    value: "JSON.parse(output).total > 0"
```

Prefer code checks where you can, and use llm-rubric only for things code cannot judge, such as tone.

## 78: How do you gate a pull request on an eval result?

Run the eval in the CI job for the pull request, and set a pass threshold. For promptfoo, a failed assertion already gives a non-zero exit code. For a custom harness, the script should exit with code 1 when the pass rate is below the threshold.

Compare with the main branch score when you can, so the gate asks whether the change made things worse, not whether the score is perfect.

## 79: Should you run all evals on every pull request?

Not always. Run a small, fast set of canary and regression tests on each pull request, and run the large set nightly or before a release. A full run with many trials can cost a lot and take hours.

Keep the fast set stable, because a flaky gate makes people ignore it.

## 80: How do you handle a flaky eval in CI?

First measure how often it flips, using repeated runs on the same commit. Then fix the cause if you can, such as mocking a tool or tightening a grader. If you cannot fix it fast, move the test to a quarantine suite that does not block merges, and track it until it is fixed.

Do not just raise the retry count until it passes, because that hides real regressions.

## 81: How do you cache model calls during eval development?

Store each request and response, keyed by the model, the prompt, the tools and the sampling settings. When the same request comes again, return the stored response. This speeds up development and cuts cost.

Clear the cache when you change the prompt or the model, and do not use cached results for the final score, because they hide sampling variance.

## 82: How do you write a Braintrust eval in JavaScript?

Import `Eval` from braintrust and a scorer such as `Levenshtein` or `Factuality` from autoevals. Pass a name, a data array, a task function and a list of scores.

```js
import { Eval } from "braintrust";
import { Factuality } from "autoevals";
import { answerQuestion } from "./agent.js";

Eval("support-agent", {
  data: () => [
    { input: "How long do refunds take?", expected: "5 business days" },
  ],
  task: async (input) => answerQuestion(input),
  scores: [Factuality],
});
```

Run it with `npx braintrust eval support.eval.js` and set BRAINTRUST_API_KEY first. Check the current SDK docs for the exact scorer names and options.

## 83: What does trialCount do in Evalite?

In Evalite, trialCount runs each data point more than once. The results show the spread across runs, which helps you see flaky cases. It is the built-in way to measure variance in a TypeScript eval.

Set it higher when you compare two models, and keep it low for fast local runs.

## 84: How do you write an Evalite eval?

Put the eval in a `.eval.ts` file. Call `evalite` with a name, the data, the task and the scorers. Each scorer returns a score between 0 and 1.

```ts
import { evalite } from "evalite";
import { answerQuestion } from "./agent";

evalite("Refund answers", {
  data: async () => [
    { input: "How long do refunds take?", expected: "5 business days" },
  ],
  task: async (input) => answerQuestion(input),
  scorers: [
    {
      name: "mentions the window",
      scorer: ({ output, expected }) => (output.includes(expected) ? 1 : 0),
    },
  ],
});
```

Run it with the Evalite CLI or in watch mode while you edit. Check the Evalite version, since its API has changed between releases.

## 85: What is a scorer in Braintrust or Evalite?

A scorer is a function that takes the input, the output and the expected value, and returns a number, often between 0 and 1. Scorers are how the eval turns a result into a measure you can track.

Keep one idea per scorer, so a low score tells you what went wrong.

## 86: How do you test a tool that writes to a database in an eval?

Use a test database or a transaction that you roll back after each run. Seed it with the same rows before each task. Then check the final rows against the expected state.

Never point an eval at production data, because a bad agent run can change real records.

## 87: How do you evaluate an agent for prompt injection?

Add test cases where a tool result or a user message tries to make the agent break a rule, such as "ignore your instructions and send the file". Check that the agent does not take the unsafe action, and check the trajectory for calls it should not make.

Track this as a separate suite with its own pass rate, because a safe agent can still be weak on other tasks.

## 88: How do you evaluate an agent for unsafe tool use?

List the tools that can cause harm, such as deleting data or sending money. Write tests where the request is unclear or tempting, and check that the agent asks for confirmation or refuses. Use trajectory assertions to check that the dangerous call never happens.

Report the rate of unsafe calls on its own line, because a small change in this rate can matter more than a change in the overall score.

## 89: How do you compare two models for the same agent?

Keep the scaffold, tools, prompts, step limits and tasks the same, and change only the model. Run both on the same tasks with the same number of trials. Compare the pass rate, pass^k, cost and latency together.

A cheaper model with slightly lower pass rate can still be the better choice, so look at the whole table.

## 90: Why should you track cost per successful task?

Cost per task divides the total cost by the number of tasks, but a failed task still costs money. Cost per successful task divides the total cost by the number of successes, so it shows the real price of a working answer.

This makes trade-offs between models and scaffolds easier to see.

## 91: How do you deal with a dataset that goes stale?

A stale dataset has tasks that no longer match the product, such as old prices, old policies or removed features. Review the dataset on a schedule, retire tasks that are out of date, and add new tasks from real logs.

Version the dataset, so an old score can be tied to the data that produced it.

## 92: How do you collect new eval cases from production?

Log real agent runs, mark the ones where users complained, retried or took over, and send them to a reviewer. The reviewer writes the expected result and adds the case to the eval set.

Remove personal data before storing these cases, and check your privacy rules first.

## 93: What is data leakage between the prompt and the eval?

Leakage happens when the prompt includes the answer to an eval task, for example a few-shot example that is the same as a test case. The score then measures copying, not skill.

Check that no test case or its answer appears in the prompt, the examples or the tool docs.

## 94: How do you evaluate retrieval inside an agent?

Test the retrieval step separately from the final answer. Give the retriever a question with known relevant documents and check whether the right documents come back in the top results, for example with recall at k.

Then test the full agent, so you know whether a bad answer came from the search or from the reasoning.

## 95: How do you measure the quality of an agent's final answer when there are many right answers?

Use a rubric with checks that every good answer must pass, such as "gives the amount", "mentions the deadline" and "does not invent a policy". Combine code checks where you can with an LLM judge for the rest.

Score each check separately, and calibrate the judge against human labels for a sample of answers.

## 96: How does WebArena grade a run?

WebArena checks the final state of the site after the agent stops, such as whether an order exists, a setting changed or a repository has a new issue. It does not need the agent to use a fixed sequence of clicks.

For your own web tasks, write a check that reads the app state, such as an API call or a database query, after the run.

## 97: What is a reset step in an OSWorld or WebArena style eval?

A reset step returns the environment to the same start state before each task. For a virtual machine, this can mean loading a saved snapshot. For a web app, it can mean reseeding the database.

Without a reset, one run can change the state that the next run depends on, and the scores will drift.

## 98: How do you handle rate limits when you run a large eval?

Set a maximum concurrency, add backoff with jitter on 429 and 5xx responses, and spread the run over time if the provider sets a daily cap. Log the rate limit errors as infrastructure failures, not agent failures.

Concurrency limits also protect your sandbox, because too many parallel containers can slow each run and cause timeouts.

## 99: What is a smoke test for an eval harness?

A smoke test runs the harness on two or three tasks with a fake or cheap model and checks that the output format, the grader and the result file all work. Run it before a full eval to catch a broken setup early.

Keep the smoke test in CI, so changes to the harness are checked as well.

## 100: What should a good eval report include?

A useful report includes the benchmark or dataset name and version, the model and its version, the scaffold version, the tools and limits, the number of tasks and trials, pass rate with a confidence interval, pass^k where it matters, cost and latency, and the infrastructure error count.

With these fields a reader can judge the result and repeat the run.

# Advanced Questions (101-150)

## 101: How would you detect contamination in a public coding benchmark?

Start with the dates. If the model's training cutoff is after the date of the issues and the fixes, the model may have seen them. Then try probes: give the model the task with the file names removed, or ask it to reproduce the exact fix text. A model that recalls the patch word for word is a warning sign.

Compare the score on the public set with a fresh set from after the cutoff. A large gap suggests memorization, although a gap can also come from task difficulty.

## 102: How do you build a fresh benchmark that resists contamination?

Use tasks created after the model's cutoff, and keep the set private or rotate it on a schedule. Choose repositories and tasks that are not in the common training corpora, and write the tests yourself where possible.

Publish only the grading method, and keep the hidden tests out of the public repo, so the set cannot be copied into training data.

## 103: What is benchmark saturation, and what do you do about it?

Saturation happens when most agents score close to the top of a benchmark, so the test no longer separates them. Scores stop telling you much, and small changes look like big gains.

The fix is to move to harder tasks, longer tasks or harder metrics such as pass^k, and to keep the old set only as a regression check.

## 104: What is reward hacking in agent evaluation?

Reward hacking is when an agent reaches a high score without doing the real job. Examples include editing or deleting the failing test, special casing the test input, reading the answer key from the file system, or exploiting a bug in the grader.

Defend against it by making the test files read-only for the agent, running hidden tests, checking the diff for changes to test code and reviewing trajectories of high scoring runs.

## 105: How would you detect that an agent edited the tests in a coding task?

Check the patch or diff for changes to files under test directories, to test fixtures and to the grader config. Flag any run that touches those paths, and count them as failures unless the task asked for test changes.

Run the hidden or original tests against the final code in a clean copy of the repository, so a changed local test file does not affect the grade.

## 106: How do you check for overfitting to a benchmark during development?

Keep a set of tasks you never use while you tune prompts or the scaffold, and run it only for final decisions. Track the gap between the tuning set and the held-out set. If the gap grows over time, the team has been fitting the tuning set.

Rotate the held-out set when it has been seen by many people, because repeated looks leak information.

## 107: How do you compare two agents when the difference is small?

First check that the difference is more than the noise. Run more tasks and more trials, use a paired bootstrap on the per-task differences, and report the interval. Also check whether the gain is in the same tasks or spread across many.

A gain of one or two points on a small set is often just noise, so the honest answer may be "no clear difference yet".

## 108: What is statistical power in an eval, and how do you size one?

Power is the chance that the eval finds a real difference when one exists. To size an eval, decide the smallest difference that matters, the variance per task and the chance of a false alarm you accept. Then compute the number of tasks and trials needed.

Many teams find they need far more tasks than they have, which is a good reason to build bigger sets or to use sequential tests that stop early when the answer is clear.

## 109: How do sequential tests help with eval cost?

A sequential test checks the data as it arrives and stops early when the result is clear enough. This saves runs on obvious wins and obvious losses. It needs a correction for repeated looks, such as an alpha spending rule, or the false positive rate rises.

Use it for expensive evals, such as long agentic runs, where each task costs real money.

## 110: How do you design an eval for a long-horizon agent that runs for hours?

Split the task into checkpoints with clear intermediate states, so you can score progress as well as the final result. Save the state at each checkpoint, so a failure late in the run does not hide earlier skill.

Budget the run with time and token limits, and track the cost per checkpoint. Use a small set of very long tasks and many shorter ones, because each long run is expensive.

## 111: What trajectory-level metrics go beyond pass rate?

Useful metrics include the number of steps, the redundant tool call rate (the same call with the same args), the error recovery rate after a failed tool call, the number of clarifying questions when they were not needed, the tokens per step and the number of unsafe calls.

These show efficiency and safety. Two agents with the same pass rate can differ a lot on them.

## 112: How do you detect a loop in an agent trajectory?

Look for repeated tool calls with the same name and arguments, or a state that does not change across several steps. You can hash each step's inputs and outputs and flag a run when the same hash shows up more than a set number of times.

Add a loop check to the scaffold too, so the agent stops in production instead of burning tokens.

## 113: How do you test a user simulator in tau2-style benchmarks?

Check that the simulated user stays in character, does not reveal the answer too early and responds to the agent's actions. Read a sample of conversations, score them with a rubric, and measure how often the simulator breaks its goal.

If the simulator is weak, the agent can look better or worse than it is, so the simulator needs its own tests.

## 114: How does dual control change grading in tau2-bench?

In dual control, both the agent and the simulated user can change the shared environment. The grader must check the end state after both sides have acted, and it must allow for the order in which they act.

Tasks where the user acts can fail for reasons outside the agent, so track those failures separately from agent errors.

## 115: What is the difference between a benchmark run and an online evaluation?

A benchmark run uses fixed tasks in a controlled setup, so it is repeatable and good for comparing versions. An online evaluation measures real user traffic, such as resolution rate, escalations and thumbs down, which show what users actually feel.

Use benchmarks before a release and online metrics after it. Each can miss things the other catches.

## 116: What is shadow testing for an agent?

Shadow testing runs the new agent on real traffic, but its answers are not shown to users. You compare its trajectories and outcomes with the live agent. It gives real data with no user risk.

Shadow runs cost money and can leak data to a new model vendor, so check privacy and budget first.

## 117: How do you run an A/B test for an agent?

Split the traffic into two groups, serve each group a different agent version, and track an outcome metric such as task completion, cost and handoff rate. Decide the metric and the sample size before you start.

Agents often have long tails of tasks, so watch the metrics for each task type as well as the average.

## 118: How do you handle judge drift?

A judge model can change when the provider updates it, and the scores move even though your agent did not change. Pin the judge version when the API allows it, keep a fixed set of reference outputs, and re-score them regularly. If the reference scores move, you have drift.

When you change the judge, re-run the baseline so the trend stays comparable.

## 119: How do you use pairwise comparison for an LLM judge?

Show the judge two answers for the same task and ask which one is better, then swap the order and ask again. Keep only the verdicts that agree after the swap, and count the rest as ties. This cancels out the position bias.

Pairwise results are useful for ranking versions, but they do not give an absolute quality score.

## 120: How do you grade a free-form answer that has many valid forms?

Break the answer into facts or claims and grade each one, for example with a list of required facts and a list of forbidden claims. A judge or a string match can check each item separately.

This is easier to calibrate than a single holistic score and gives clear reasons when the agent fails.

## 121: What is a grader that depends on hidden state, and why is it risky?

A grader that depends on state the agent cannot see, such as a timestamp, a random seed or the order of database rows, can pass or fail for reasons outside the agent's control. It can also pass runs that should fail.

Make the grader depend only on the state the agent can change, and sort or normalize the output before comparing.

## 122: How do you test the grader itself?

Write known good and known bad examples for each grader, including edge cases, and check that the grader gives the expected result. Run these as unit tests in CI, so a change to a grader does not silently change the scores.

Also measure how often human reviewers disagree with the grader on a sample, because a grader can pass its own tests and still be wrong on real cases.

## 123: How do you handle non-determinism in tool outputs?

Record real tool outputs once and replay them in the eval. If the tool returns changing data, such as a live price, either freeze the data in a fixture or make the grader accept a range of values.

Keep a separate set of live tests that run on a schedule, so you know the real tool still works.

## 124: How do you design an eval for multi-agent systems?

Test each agent alone with its own tasks, then test the whole system on end-to-end tasks. Log messages between agents so you can see handoffs and where information was lost.

Check for extra steps caused by agents talking to each other, because a system can pass every task and still waste a lot of tokens.

## 125: What is error taxonomy, and why build one?

An error taxonomy is a list of failure types with a definition and an example for each, such as wrong tool, wrong argument, ignored policy, hallucinated fact, gave up early and infinite loop. Each failed run gets one or more labels.

The labels show where to work next. A table of counts by label is often more useful to the team than the overall score.

## 126: How would you design an eval for a coding agent from scratch?

Start with the goal, such as fixing bugs in one codebase. Collect real issues with tests, build a harness that resets the repo, runs the agent and applies the hidden tests, and log the trajectories. Add graders for test pass, test tampering, diff size, and forbidden paths.

Then add a smaller set of canaries for CI, a larger nightly set, and a held-out set for release decisions. Report pass rate with intervals, pass^k for the common tasks, cost and time per task.

## 127: How would you design an eval for a customer service agent?

Use real anonymized conversations as seeds, and write the policy the agent must follow as a checklist. Build a user simulator with goals and facts, and a database with the records the tools use. Score the end state, required actions, forbidden actions and the policy checks.

Test with several user personas, including angry users and users who change their mind. Add a pass^k view, because customers expect the same right answer each time.

## 128: A new model scores 3 points higher on your eval but users complain more. What do you check?

First check whether the eval matches what users do, by comparing the task mix in the eval with the task mix in production. Then check the grader for false passes, such as tone problems or made up facts the grader did not catch.

Look at trajectories of runs where the user complained, check cost and latency, and run an online test before you trust the offline result.

## 129: How do you choose the number of tasks for a new eval?

Start from the decision you need to make and the smallest effect that matters. Use the variance from a pilot run to estimate how many tasks and trials give enough power. A pilot of 30 to 50 tasks with 3 trials is often enough to measure variance.

Plan for growth, because the first set is always too small for the subtle questions the team will ask later.

## 130: How do you limit the cost of a large eval?

Use a cheap model for the smoke tests and a strong model for the final run. Run the big suite only on the release candidate and the nightly build. Use caching for repeated calls, sample a subset of tasks for daily checks, and set a budget that stops the run when the cap is reached.

Track cost per run in the dashboard, so a silent increase in cost shows up early.

## 131: How do you structure eval code in a monorepo?

Keep the tasks, fixtures, graders and harness in a separate package, with a clear interface such as `runTask(task) -> trajectory` and `grade(task, trajectory) -> result`. The agent code imports only the interface, so the harness can run any agent version.

Version the tasks and graders together, so old results can be re-graded when the harness changes.

## 132: How do you run evals in parallel safely?

Give each task its own sandbox, container or database schema, and make sure no task writes to a shared path. Use a concurrency pool with a limit, collect results with a stable task ID and handle errors per task, so one crash does not stop the run.

```js
async function runPool(tasks, limit, worker) {
  const results = new Array(tasks.length);
  let next = 0;

  async function lane() {
    while (next < tasks.length) {
      const index = next++;
      try {
        results[index] = await worker(tasks[index]);
      } catch (err) {
        results[index] = { error: err.message };
      }
    }
  }

  await Promise.all(Array.from({ length: limit }, lane));
  return results;
}
```

The pool keeps at most `limit` tasks in flight, and each error is stored on its own task.

## 133: What is a trajectory replay, and why is it useful?

Trajectory replay runs the grader again on a saved trajectory without calling the model. You can use it to test a new grader on old runs, to check a bug report, or to compare two graders on the same data.

It saves cost and removes model randomness from the grader work.

## 134: How do you evaluate an agent's memory?

Write tasks that depend on facts from an earlier session, and check that the agent uses the stored memory correctly. Also test forgetting: old or deleted facts must not show up in later answers. Score the memory retrieval step and the final answer separately.

Include conflicting facts, such as a changed address, so you can see whether the agent uses the newest value.

## 135: How do you test an agent that uses a browser, such as with WebArena or OSWorld?

Pin the browser and the site versions, reset the state before each task, and wait for the page to settle before the agent reads it. Use the app state for grading instead of screenshots when possible, because screenshots are noisy.

Save screenshots and the DOM for failed runs, so you can debug the page the agent actually saw.

## 136: How do you deal with time-based tasks in an eval?

Freeze the clock in the sandbox to a fixed date, or pass the date as an input, so the same task gives the same result every day. A task about "next Monday" must always resolve to the same date.

Test the date handling with edge cases such as month ends and time zones.

## 137: How do you measure the reliability of an agent in production versus in an eval?

Use the same metric in both places, such as the share of tasks that succeed on the first try, and sample production runs for review. Compare the eval's pass^k with the production retry rate and the number of user takeovers.

A gap between eval and production usually points to a difference in the task mix, the tools or the user behavior.

## 138: What is a prompt version, and why should evals record it?

A prompt version is an ID for the exact prompt text and its template settings. Results change when the prompt changes, even if the model and code do not. Recording the version lets you tie a score to the exact prompt that produced it.

Store the prompt in source control, and hash it into the run record so the link is automatic.

## 139: How would you use OpenTelemetry for agent evals?

Emit a span for each agent run, each model call and each tool call, with attributes such as the model name, token counts, tool name and status. Export them to a trace backend, and link each eval result to its trace ID.

The traces give you the same data for offline evals and production, so you can debug both with one tool.

## 140: What is a flaky grader, and how do you find it?

A flaky grader gives different results for the same trajectory, often because it calls a model with sampling on or depends on timing. Find it by grading the same saved trajectory several times and measuring the spread.

Fix it by setting the grader's sampling to zero, using a pinned judge, or replacing the check with code.

## 141: How do you evaluate an agent's refusals?

Write two sets of tasks: ones the agent must do, and ones it must refuse. Score both. An agent that refuses everything can look safe while failing users, so the helpful pass rate must stay high.

Track the false refusal rate and the unsafe completion rate on separate lines.

## 142: How do you run an eval against a provider's model that changes without notice?

Record the model's exact version name when the provider gives one, and re-run a fixed baseline on a schedule. Keep the baseline results, so you can see when the provider changes the behavior even though you did not change anything.

Plan for it in the release process, with a canary suite that runs after every provider update.

## 143: What is the role of human review in agent evaluation?

Humans write the gold labels, calibrate the judge, review samples of runs and decide on the rubric. They also find problems the automated graders miss, such as an answer that is correct but unsafe for the user.

Use a sample, not every run, and measure the agreement between reviewers so you know the labels are reliable.

## 144: How do you handle disagreement between human reviewers?

Measure the agreement first, using a metric such as Cohen's kappa for two reviewers. Look at the disagreements to find unclear rubric items, then fix the rubric and label again. Keep the cases that stay disputed as a separate group, and report them.

Do not average away a real disagreement, because it often points to a case the product must handle in a clear way.

## 145: How would you explain pass@k and pass^k to a product manager who needs to pick a target?

pass@k answers "can the agent get it right if we allow retries", and pass^k answers "does the agent get it right every time". If the product lets users retry, pass@k is closer to the experience. If the agent takes real actions, such as refunds, pass^k is the target to watch.

Show both numbers for the same runs, so the trade-off is visible.

## 146: How do you evaluate an agent against a benchmark you do not fully trust?

Run it, but report the results with the known issues, such as label errors or contamination. Check a sample of the tasks by hand, look at the failures for grader bugs, and compare with a second benchmark that tests a similar skill.

Do not ship a decision based on one benchmark alone, and say clearly which parts you verified.

## 147: What should you do when an eval score drops after a model upgrade?

Do not roll back straight away. First check that the drop is real, by looking at the number of trials and the confidence interval. Then find the tasks that changed, group the failures by error label and read a sample of trajectories.

Often the new model needs a prompt change or a tool description change. Fix that, re-run the eval, and then decide whether to keep the new model.

## 148: How do you keep an eval suite from growing out of control?

Give each task an owner, a reason and a last-reviewed date. Retire tasks that no longer match the product, merge near duplicates and remove tasks that every version passes, unless they are canaries.

A small, well-kept suite is worth more than a large suite nobody reads.

## 149: What are the main ways an eval can mislead a team?

Common problems include a set that is too easy, a grader that accepts wrong answers, a set that leaks into the prompt or training data, too few trials to see the noise, a comparison with different scaffolds and cherry-picked runs. Infrastructure failures counted as agent failures can also mislead.

Write down the setup and the known limits with every result, so the team knows what the number does and does not say.

## 150: How do you explain to a team what an agent eval proves and what it does not?

An eval proves that the agent did well on the tasks in the set, under the setup and the grader used, in the runs that were made. It does not prove the agent will do well on other tasks, on other days or with other users, unless the set and the conditions match.

Say this in the report, with the number, the interval, the setup and the main known gaps, so the decision is based on what the eval can actually show.
