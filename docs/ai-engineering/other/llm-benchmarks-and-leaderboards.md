# LLM Benchmarks and Leaderboards Interview Questions and Answers

_Last updated: December 9, 2026_

This file covers 150 interview questions and answers about LLM benchmarks and leaderboards: 50 easy, 50 moderate and 50 advanced. It focuses on public benchmarks such as MMLU-Pro, GPQA Diamond, SWE-bench Verified, Humanity's Last Exam and ARC-AGI-2, and on public leaderboards such as LMArena. Scores and rankings change often, so the answers describe how the benchmarks work instead of quoting current numbers.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is an LLM benchmark?](#1-what-is-an-llm-benchmark)
- [2: What is an LLM leaderboard?](#2-what-is-an-llm-leaderboard)
- [3: Why do teams look at public benchmarks when they pick a model?](#3-why-do-teams-look-at-public-benchmarks-when-they-pick-a-model)
- [4: What does MMLU measure?](#4-what-does-mmlu-measure)
- [5: How is MMLU-Pro different from MMLU?](#5-how-is-mmlu-pro-different-from-mmlu)
- [6: What is GPQA Diamond?](#6-what-is-gpqa-diamond)
- [7: What is HumanEval?](#7-what-is-humaneval)
- [8: What is SWE-bench?](#8-what-is-swe-bench)
- [9: What is SWE-bench Verified?](#9-what-is-swe-bench-verified)
- [10: What is Humanity's Last Exam?](#10-what-is-humanitys-last-exam)
- [11: What is ARC-AGI-2?](#11-what-is-arc-agi-2)
- [12: What is LMArena?](#12-what-is-lmarena)
- [13: What was the Open LLM Leaderboard and what happened to it?](#13-what-was-the-open-llm-leaderboard-and-what-happened-to-it)
- [14: What is GSM8K?](#14-what-is-gsm8k)
- [15: What is the MATH benchmark?](#15-what-is-the-math-benchmark)
- [16: What is IFEval?](#16-what-is-ifeval)
- [17: What is MT-Bench?](#17-what-is-mt-bench)
- [18: What is Terminal-Bench?](#18-what-is-terminal-bench)
- [19: What is tau-bench?](#19-what-is-tau-bench)
- [20: What is benchmark contamination?](#20-what-is-benchmark-contamination)
- [21: What is benchmark saturation?](#21-what-is-benchmark-saturation)
- [22: What is a held-out test set?](#22-what-is-a-held-out-test-set)
- [23: What is the difference between a multiple choice benchmark and a free-form benchmark?](#23-what-is-the-difference-between-a-multiple-choice-benchmark-and-a-free-form-benchmark)
- [24: What is exact match scoring?](#24-what-is-exact-match-scoring)
- [25: How is accuracy calculated on a benchmark?](#25-how-is-accuracy-calculated-on-a-benchmark)
- [26: What is zero-shot evaluation?](#26-what-is-zero-shot-evaluation)
- [27: What is few-shot evaluation?](#27-what-is-few-shot-evaluation)
- [28: What is chain-of-thought evaluation?](#28-what-is-chain-of-thought-evaluation)
- [29: What is an Elo rating?](#29-what-is-an-elo-rating)
- [30: What is pairwise human preference voting?](#30-what-is-pairwise-human-preference-voting)
- [31: What is a win rate?](#31-what-is-a-win-rate)
- [32: What is LLM-as-a-judge?](#32-what-is-llm-as-a-judge)
- [33: What is a benchmark harness?](#33-what-is-a-benchmark-harness)
- [34: What does pass@1 mean?](#34-what-does-pass1-mean)
- [35: How does temperature affect benchmark results?](#35-how-does-temperature-affect-benchmark-results)
- [36: Why do two labs report different scores for the same model?](#36-why-do-two-labs-report-different-scores-for-the-same-model)
- [37: What is a self-reported score?](#37-what-is-a-self-reported-score)
- [38: What is MMMU?](#38-what-is-mmmu)
- [39: What is the Berkeley Function Calling Leaderboard?](#39-what-is-the-berkeley-function-calling-leaderboard)
- [40: What is a needle in a haystack test?](#40-what-is-a-needle-in-a-haystack-test)
- [41: What is a context window benchmark?](#41-what-is-a-context-window-benchmark)
- [42: Why do some leaderboards show confidence intervals?](#42-why-do-some-leaderboards-show-confidence-intervals)
- [43: What is the difference between a benchmark and an eval?](#43-what-is-the-difference-between-a-benchmark-and-an-eval)
- [44: What is TruthfulQA?](#44-what-is-truthfulqa)
- [45: What is HellaSwag?](#45-what-is-hellaswag)
- [46: What is the ARC benchmark from AI2?](#46-what-is-the-arc-benchmark-from-ai2)
- [47: What is a test split and a validation split?](#47-what-is-a-test-split-and-a-validation-split)
- [48: What does it mean for a leaderboard to be self-hosted or run by the model maker?](#48-what-does-it-mean-for-a-leaderboard-to-be-self-hosted-or-run-by-the-model-maker)
- [49: Why should a single top ranking not decide which model to use?](#49-why-should-a-single-top-ranking-not-decide-which-model-to-use)
- [50: What is an agentic benchmark?](#50-what-is-an-agentic-benchmark)

### Moderate Questions (51-100)

- [51: How do you compute pass@k when you sample more than k answers?](#51-how-do-you-compute-passk-when-you-sample-more-than-k-answers)
- [52: Why not just generate k samples and check whether any passed?](#52-why-not-just-generate-k-samples-and-check-whether-any-passed)
- [53: What is the difference between pass@k and pass^k?](#53-what-is-the-difference-between-passk-and-passk)
- [54: How do you build a small benchmark harness in Node.js?](#54-how-do-you-build-a-small-benchmark-harness-in-nodejs)
- [55: How do you pull the final answer out of a model response?](#55-how-do-you-pull-the-final-answer-out-of-a-model-response)
- [56: Why do benchmark reports list the exact prompt and format?](#56-why-do-benchmark-reports-list-the-exact-prompt-and-format)
- [57: How does an Elo update work?](#57-how-does-an-elo-update-work)
- [58: What is the Bradley-Terry model?](#58-what-is-the-bradley-terry-model)
- [59: How can you fit Bradley-Terry strengths in code?](#59-how-can-you-fit-bradley-terry-strengths-in-code)
- [60: Why do arena leaderboards use Bradley-Terry instead of running Elo on the votes in order?](#60-why-do-arena-leaderboards-use-bradley-terry-instead-of-running-elo-on-the-votes-in-order)
- [61: How do you put a confidence interval on a benchmark score?](#61-how-do-you-put-a-confidence-interval-on-a-benchmark-score)
- [62: What is position bias in pairwise judging?](#62-what-is-position-bias-in-pairwise-judging)
- [63: What is verbosity bias in LLM judges?](#63-what-is-verbosity-bias-in-llm-judges)
- [64: What is self-preference bias in a judge?](#64-what-is-self-preference-bias-in-a-judge)
- [65: How do you write a good rubric for an LLM judge?](#65-how-do-you-write-a-good-rubric-for-an-llm-judge)
- [66: How do you measure agreement between an LLM judge and human graders?](#66-how-do-you-measure-agreement-between-an-llm-judge-and-human-graders)
- [67: How does SWE-bench check a patch?](#67-how-does-swe-bench-check-a-patch)
- [68: What is the difference between FAIL_TO_PASS and PASS_TO_PASS tests?](#68-what-is-the-difference-between-fail_to_pass-and-pass_to_pass-tests)
- [69: Why do SWE-bench results depend on the agent scaffold?](#69-why-do-swe-bench-results-depend-on-the-agent-scaffold)
- [70: How does Terminal-Bench grade a task?](#70-how-does-terminal-bench-grade-a-task)
- [71: How does tau-bench grade an agent?](#71-how-does-tau-bench-grade-an-agent)
- [72: How do you estimate the token cost of running a benchmark?](#72-how-do-you-estimate-the-token-cost-of-running-a-benchmark)
- [73: How do you handle rate limits in a harness?](#73-how-do-you-handle-rate-limits-in-a-harness)
- [74: What is answer position bias in multiple choice tests?](#74-what-is-answer-position-bias-in-multiple-choice-tests)
- [75: How do you check a benchmark for contamination with n-grams?](#75-how-do-you-check-a-benchmark-for-contamination-with-n-grams)
- [76: What is a canary string?](#76-what-is-a-canary-string)
- [77: Why do labs keep some benchmark test sets private?](#77-why-do-labs-keep-some-benchmark-test-sets-private)
- [78: How do you compare two models on the same questions with a statistical test?](#78-how-do-you-compare-two-models-on-the-same-questions-with-a-statistical-test)
- [79: Why can a small gap between two models on a benchmark mean nothing?](#79-why-can-a-small-gap-between-two-models-on-a-benchmark-mean-nothing)
- [80: How do you handle ties in pairwise votes?](#80-how-do-you-handle-ties-in-pairwise-votes)
- [81: Why do leaderboards sometimes show results by category?](#81-why-do-leaderboards-sometimes-show-results-by-category)
- [82: What is a reasoning budget and why does it affect scores?](#82-what-is-a-reasoning-budget-and-why-does-it-affect-scores)
- [83: How should a benchmark report the tools available to an agent?](#83-how-should-a-benchmark-report-the-tools-available-to-an-agent)
- [84: Why is running untrusted model code in a benchmark a risk?](#84-why-is-running-untrusted-model-code-in-a-benchmark-a-risk)
- [85: How do you parse structured output from a model in a harness?](#85-how-do-you-parse-structured-output-from-a-model-in-a-harness)
- [86: Why run a benchmark more than once?](#86-why-run-a-benchmark-more-than-once)
- [87: How do you report benchmark results in a table?](#87-how-do-you-report-benchmark-results-in-a-table)
- [88: What is a problem with averaging scores across many benchmarks?](#88-what-is-a-problem-with-averaging-scores-across-many-benchmarks)
- [89: How do you normalize scores for a combined index?](#89-how-do-you-normalize-scores-for-a-combined-index)
- [90: Why can a leaderboard rank change when new models are added?](#90-why-can-a-leaderboard-rank-change-when-new-models-are-added)
- [91: How do you check whether a result is reproducible?](#91-how-do-you-check-whether-a-result-is-reproducible)
- [92: What is a long-context benchmark beyond needle tests?](#92-what-is-a-long-context-benchmark-beyond-needle-tests)
- [93: What is a multilingual benchmark like MGSM?](#93-what-is-a-multilingual-benchmark-like-mgsm)
- [94: Why might a model score well on a benchmark but poorly in a product?](#94-why-might-a-model-score-well-on-a-benchmark-but-poorly-in-a-product)
- [95: What is benchmark gaming?](#95-what-is-benchmark-gaming)
- [96: What is the difference between best-of-n reporting and a single-run score?](#96-what-is-the-difference-between-best-of-n-reporting-and-a-single-run-score)
- [97: Why do benchmarks have label noise?](#97-why-do-benchmarks-have-label-noise)
- [98: How does the number of test questions affect a benchmark?](#98-how-does-the-number-of-test-questions-affect-a-benchmark)
- [99: How do you pick the sample size for your own comparison of two models?](#99-how-do-you-pick-the-sample-size-for-your-own-comparison-of-two-models)
- [100: What should a team record about each benchmark run?](#100-what-should-a-team-record-about-each-benchmark-run)

### Advanced Questions (101-150)

- [101: How does Goodhart's law apply to benchmarks?](#101-how-does-goodharts-law-apply-to-benchmarks)
- [102: What is a dynamic benchmark, and why do some teams build them?](#102-what-is-a-dynamic-benchmark-and-why-do-some-teams-build-them)
- [103: How does adversarial filtering build a hard benchmark?](#103-how-does-adversarial-filtering-build-a-hard-benchmark)
- [104: What are the main threats to validity in a benchmark?](#104-what-are-the-main-threats-to-validity-in-a-benchmark)
- [105: How does item response theory help benchmark design?](#105-how-does-item-response-theory-help-benchmark-design)
- [106: Why is a pass rate on a coding benchmark not a measure of code quality?](#106-why-is-a-pass-rate-on-a-coding-benchmark-not-a-measure-of-code-quality)
- [107: What is flaky test handling in SWE-bench style harnesses?](#107-what-is-flaky-test-handling-in-swe-bench-style-harnesses)
- [108: What is environment leakage in an agent benchmark?](#108-what-is-environment-leakage-in-an-agent-benchmark)
- [109: How would you design a sandbox for an agent benchmark that runs model-written code?](#109-how-would-you-design-a-sandbox-for-an-agent-benchmark-that-runs-model-written-code)
- [110: How do you measure whether a model is contaminated without its training data?](#110-how-do-you-measure-whether-a-model-is-contaminated-without-its-training-data)
- [111: What is a canary-based check for contamination, and what does it not prove?](#111-what-is-a-canary-based-check-for-contamination-and-what-does-it-not-prove)
- [112: Why do benchmark makers version their datasets?](#112-why-do-benchmark-makers-version-their-datasets)
- [113: How do you detect that an API model changed behind the same name?](#113-how-do-you-detect-that-an-api-model-changed-behind-the-same-name)
- [114: Why can two runs of the same model at temperature zero still give different results?](#114-why-can-two-runs-of-the-same-model-at-temperature-zero-still-give-different-results)
- [115: How do you run a paired comparison between two models with a bootstrap?](#115-how-do-you-run-a-paired-comparison-between-two-models-with-a-bootstrap)
- [116: How do leaderboards report ranks when models are statistically tied?](#116-how-do-leaderboards-report-ranks-when-models-are-statistically-tied)
- [117: What is the difference between a Bradley-Terry model with ties and a Davidson extension?](#117-what-is-the-difference-between-a-bradley-terry-model-with-ties-and-a-davidson-extension)
- [118: How does style control work in Bradley-Terry rankings?](#118-how-does-style-control-work-in-bradley-terry-rankings)
- [119: Why does a leaderboard based on votes need to handle prompt distribution?](#119-why-does-a-leaderboard-based-on-votes-need-to-handle-prompt-distribution)
- [120: How can a lab game an arena leaderboard without training on the test?](#120-how-can-a-lab-game-an-arena-leaderboard-without-training-on-the-test)
- [121: What is the Pareto frontier in a score versus cost chart?](#121-what-is-the-pareto-frontier-in-a-score-versus-cost-chart)
- [122: Why should a benchmark report cost per task, not only cost per token?](#122-why-should-a-benchmark-report-cost-per-task-not-only-cost-per-token)
- [123: What is ARC-AGI-2 cost reporting, and why does it matter?](#123-what-is-arc-agi-2-cost-reporting-and-why-does-it-matter)
- [124: How should you interpret a jump in score when a model uses more test-time compute?](#124-how-should-you-interpret-a-jump-in-score-when-a-model-uses-more-test-time-compute)
- [125: What is a scaffold effect and how can you control for it?](#125-what-is-a-scaffold-effect-and-how-can-you-control-for-it)
- [126: What does a good benchmark card include?](#126-what-does-a-good-benchmark-card-include)
- [127: How do you audit a benchmark for label errors?](#127-how-do-you-audit-a-benchmark-for-label-errors)
- [128: What is the risk of a judge model that is also a contestant?](#128-what-is-the-risk-of-a-judge-model-that-is-also-a-contestant)
- [129: How do you calibrate an LLM judge against human grades?](#129-how-do-you-calibrate-an-llm-judge-against-human-grades)
- [130: What is a ceiling effect in a benchmark?](#130-what-is-a-ceiling-effect-in-a-benchmark)
- [131: What are floor effects, and why do they matter for new benchmarks?](#131-what-are-floor-effects-and-why-do-they-matter-for-new-benchmarks)
- [132: How do you choose a metric for a free-form answer benchmark?](#132-how-do-you-choose-a-metric-for-a-free-form-answer-benchmark)
- [133: Why do multiple choice benchmarks reward guessing, and how do designers handle it?](#133-why-do-multiple-choice-benchmarks-reward-guessing-and-how-do-designers-handle-it)
- [134: What is the difference between a closed-book and an open-book benchmark?](#134-what-is-the-difference-between-a-closed-book-and-an-open-book-benchmark)
- [135: How do you decide whether a benchmark measures reasoning or retrieval?](#135-how-do-you-decide-whether-a-benchmark-measures-reasoning-or-retrieval)
- [136: What is a perturbation test, and why run one?](#136-what-is-a-perturbation-test-and-why-run-one)
- [137: Why do benchmark results often drop when items are rewritten?](#137-why-do-benchmark-results-often-drop-when-items-are-rewritten)
- [138: How would you design an evaluation for a long-running agent?](#138-how-would-you-design-an-evaluation-for-a-long-running-agent)
- [139: What is a pass^k metric and why is it stricter than pass@k for agents?](#139-what-is-a-passk-metric-and-why-is-it-stricter-than-passk-for-agents)
- [140: How do you estimate the number of runs needed for a stable agent score?](#140-how-do-you-estimate-the-number-of-runs-needed-for-a-stable-agent-score)
- [141: What is an oracle solution and how is it used?](#141-what-is-an-oracle-solution-and-how-is-it-used)
- [142: How do you check whether a benchmark's tests reject correct answers?](#142-how-do-you-check-whether-a-benchmarks-tests-reject-correct-answers)
- [143: What is a time-split evaluation and when is it useful?](#143-what-is-a-time-split-evaluation-and-when-is-it-useful)
- [144: How do you present an arena result to a non-expert reader?](#144-how-do-you-present-an-arena-result-to-a-non-expert-reader)
- [145: What are the risks of relying on one number from a leaderboard in a buying decision?](#145-what-are-the-risks-of-relying-on-one-number-from-a-leaderboard-in-a-buying-decision)
- [146: How do you turn a public benchmark into a private eval for your product?](#146-how-do-you-turn-a-public-benchmark-into-a-private-eval-for-your-product)
- [147: Why is it useful to keep a record of benchmark results over time?](#147-why-is-it-useful-to-keep-a-record-of-benchmark-results-over-time)
- [148: What does it mean for a benchmark to be governed, and who should own it?](#148-what-does-it-mean-for-a-benchmark-to-be-governed-and-who-should-own-it)
- [149: How would you explain the limits of benchmarks to a product manager?](#149-how-would-you-explain-the-limits-of-benchmarks-to-a-product-manager)
- [150: What would you check first if a model's benchmark score suddenly dropped in your own harness?](#150-what-would-you-check-first-if-a-models-benchmark-score-suddenly-dropped-in-your-own-harness)

---

# Easy Questions (1-50)

## 1: What is an LLM benchmark?

An LLM benchmark is a fixed set of tasks with known correct answers, plus a scoring method, used to measure how well a language model performs. The same tasks are given to every model so the results can be compared. Benchmarks can test knowledge, reasoning, coding, math, tool use or instruction following.

## 2: What is an LLM leaderboard?

A leaderboard is a public table that ranks models by their scores on one or more benchmarks, or by ratings from human votes. Some leaderboards are run by independent groups and others are run by the model makers. Ranks change as new models come out and as the benchmark or its rules change.

## 3: Why do teams look at public benchmarks when they pick a model?

Public benchmarks give a quick, shared way to compare models before running any tests of their own. They help narrow a long list of candidates to a few that are worth trying. They should not replace testing on the real task, because a high benchmark score does not always mean the model will work well in a specific product.

## 4: What does MMLU measure?

MMLU (Massive Multitask Language Understanding) measures knowledge across 57 subjects, from math and history to law and medicine. Each question is multiple choice with four options. It was a standard general knowledge benchmark for several years, but top models now score so high that it no longer separates them well.

## 5: How is MMLU-Pro different from MMLU?

MMLU-Pro was built to replace MMLU when it became too easy. It adds more answer options (ten instead of four), removes many easy or noisy questions, and puts more weight on reasoning. Because random guessing gives a lower chance of success with ten options, the scores are harder to inflate by luck.

## 6: What is GPQA Diamond?

GPQA is a set of graduate-level questions in biology, chemistry and physics that were written by domain experts. The Diamond subset keeps the questions that experts answered correctly and that most non-experts with internet access got wrong. It is a common test for scientific reasoning, and it has around 200 questions, so scores can move quite a bit from a few answers.

## 7: What is HumanEval?

HumanEval is a coding benchmark from OpenAI that has 164 hand-written Python programming problems. Each problem gives a function signature and a docstring, and the model writes the body. The answer is checked by running unit tests, so the score is based on whether the code passes.

## 8: What is SWE-bench?

SWE-bench is a benchmark where a model gets a real GitHub issue from an open source Python project and must write a patch that fixes it. The patch is checked by running the project's tests. It is a much closer test of real software work than writing short standalone functions.

## 9: What is SWE-bench Verified?

SWE-bench Verified is a subset of 500 SWE-bench tasks that human engineers checked for clear issue descriptions and correct tests. The filtering was done to remove tasks that could not be solved fairly. Because scores are now near the top of the scale, many people treat it as saturated and look at harder or newer coding benchmarks too.

## 10: What is Humanity's Last Exam?

Humanity's Last Exam (HLE) is a benchmark of a few thousand expert-written questions across many fields, including math, the sciences and the humanities. It includes some image questions. Its questions were chosen so that current models failed them when the benchmark was built, which is why it was meant to be hard for a long time.

## 11: What is ARC-AGI-2?

ARC-AGI-2 is the second version of the ARC-AGI benchmark from the ARC Prize Foundation. Each task is a small visual grid puzzle where the solver sees a few examples and must work out a rule for a new input. The tasks are designed so that memorizing patterns from training data does not work well, and the benchmark tests fluid reasoning on new problems.

## 12: What is LMArena?

LMArena (formerly known as Chatbot Arena) is a public platform where people compare two anonymous model answers to the same prompt and vote for the better one. The votes are turned into ratings for each model. It measures human preference, so it captures how answers feel to users, not only whether they are correct.

## 13: What was the Open LLM Leaderboard and what happened to it?

The Open LLM Leaderboard was a Hugging Face leaderboard that ran several standard benchmarks on open weight models and ranked them. The original version was archived in 2024 because many models had been trained on the same benchmarks and the scores stopped being useful. Hugging Face kept the archived results as a dataset, and a newer leaderboard replaced it with harder tests.

## 14: What is GSM8K?

GSM8K is a set of about 8,500 grade school math word problems. Each problem needs a few steps of arithmetic reasoning, and the answer is a single number. It was popular for a while, but it is now easy for frontier models, so it is used more as a basic sanity check.

## 15: What is the MATH benchmark?

MATH is a set of about 12,500 competition-style math problems from high school contests. The answers are usually short expressions or numbers that can be checked by comparing them to a reference answer. It covers algebra, geometry, number theory and more, and it is harder than GSM8K.

## 16: What is IFEval?

IFEval tests instruction following. It gives prompts with rules that can be checked by a program, such as "answer in fewer than 100 words", "use no commas" or "include the word X three times". Because the checks are code, the score does not need a judge model.

## 17: What is MT-Bench?

MT-Bench is a set of 80 multi-turn questions used to test how well a chat model answers follow-up questions. The answers are graded with a strong model as a judge, which gives each answer a score out of ten. It was an early example of using an LLM as the judge in a benchmark.

## 18: What is Terminal-Bench?

Terminal-Bench is a benchmark of realistic tasks that an agent must finish in a command line environment, such as building software, configuring a system or fixing a broken setup. Each task has a Docker environment, a set of tests and a reference solution. It tests how well an agent can use a shell, not just write code in a file.

## 19: What is tau-bench?

tau-bench (tau-bench from Sierra) tests an agent that talks to a simulated user and uses tools to change data in a fake system, such as a retail store or an airline booking system. The agent must follow policy rules while it talks. The grading checks the final database state, so the agent has to do the right actions, not just sound right.

## 20: What is benchmark contamination?

Contamination means that test questions or their answers appeared in the data the model was trained on. The model then looks better than it really is, because it has seen the answers before. Contamination is one of the main reasons benchmarks lose value over time.

## 21: What is benchmark saturation?

A benchmark is saturated when most top models score close to the maximum, so the test no longer shows differences between them. Saturation is one reason benchmark makers release harder versions, such as MMLU-Pro after MMLU or SWE-bench Verified after the original SWE-bench.

## 22: What is a held-out test set?

A held-out test set is a set of examples that were kept away from training and tuning. The model is only scored on these examples, so the result says more about how well it generalizes. Private test sets are used by some leaderboards so that model makers cannot train on them.

## 23: What is the difference between a multiple choice benchmark and a free-form benchmark?

In a multiple choice benchmark, the model picks one answer from a list, and scoring is easy and exact. In a free-form benchmark, the model writes its own answer, which is closer to real use but harder to grade. Free-form tasks often need a checker program, a judge model or a human to decide if the answer is correct.

## 24: What is exact match scoring?

Exact match scoring counts an answer as correct only if it is the same as the reference answer after simple cleanup, such as trimming spaces or lowercasing. It is strict and easy to run. It can mark an answer wrong when it has the right meaning but a different wording.

## 25: How is accuracy calculated on a benchmark?

Accuracy is the number of correct answers divided by the total number of questions, usually shown as a percentage. For example, 420 correct answers out of 500 questions is 84 percent. Results are only comparable when the same questions, the same prompts and the same scoring rules are used.

```javascript
function accuracy(results) {
  // results is an array of booleans: true when the answer was correct
  const correct = results.filter(Boolean).length;
  return correct / results.length;
}

console.log(accuracy([true, true, false, true])); // 0.75
```

## 26: What is zero-shot evaluation?

In zero-shot evaluation, the model gets the question with no example answers in the prompt. It shows how well the model can do the task from its training and the instructions alone. Many leaderboards use zero-shot for newer models, because it is closer to how people use them.

## 27: What is few-shot evaluation?

Few-shot evaluation puts a small number of solved examples in the prompt before the real question. The examples show the format and the style of answer that the benchmark expects. Results can change a lot based on how many examples are used and which ones are picked.

## 28: What is chain-of-thought evaluation?

Chain-of-thought evaluation lets the model write out its reasoning before it gives the final answer. The answer is then taken from the end of the response. This often raises scores on math and logic tasks, so scores with and without reasoning are not directly comparable.

## 29: What is an Elo rating?

Elo is a rating system from chess. Each player has a number, and when a player wins against an opponent, they gain points while the opponent loses points. A win against a stronger opponent gives more points than a win against a weaker one. LMArena uses an Elo-style system to rank models from pairwise votes.

## 30: What is pairwise human preference voting?

In pairwise voting, a person sees two answers to the same prompt and picks the one they like more, or chooses a tie. Pairs are often chosen at random, so each model meets many different opponents. The votes are then fit to a rating model to produce a ranking.

## 31: What is a win rate?

A win rate is the share of comparisons where one model's answer was preferred over another's. For example, if model A wins 60 of 100 pairwise comparisons against model B, its win rate against B is 60 percent. Win rates are easy to read, but they depend on which opponents were used.

## 32: What is LLM-as-a-judge?

LLM-as-a-judge means using a strong language model to grade the answers of other models. The judge gets the question, the answer and a grading rubric, then gives a score or a winner. It is cheaper than human grading and scales well, but the judge can have its own biases, such as preferring longer answers.

## 33: What is a benchmark harness?

A benchmark harness is the software that runs a benchmark. It loads the questions, builds the prompts, calls the model, collects the answers and scores them. Two harnesses can give different scores for the same model, so the harness and its version are part of any result.

## 34: What does pass@1 mean?

pass@1 is the share of problems that the model solves on its first try. For coding benchmarks, it means the first generated program passes all tests. It is the most common way to report coding results, because it matches the experience of a single request.

## 35: How does temperature affect benchmark results?

Temperature controls how random the output is. A high temperature gives more varied answers, and a low or zero temperature gives more repeatable answers. Benchmark results can change with temperature, so good reports say which setting was used.

## 36: Why do two labs report different scores for the same model?

Labs can use different prompts, different numbers of examples, different harnesses, different tool setups, different reasoning budgets or different versions of the benchmark. Any of these changes can move the score by a noticeable amount. This is why the settings should be checked before comparing two numbers.

## 37: What is a self-reported score?

A self-reported score is a result that the model's maker published, usually in a launch post or a model card. These scores are often run with the maker's own settings. Independent leaderboards that run the same tests on their own are used to check these claims.

## 38: What is MMMU?

MMMU is a benchmark of college-level multimodal questions. The questions include images such as charts, diagrams, maps and scientific figures, and they cover many academic subjects. It tests whether a model can read images and reason with the knowledge in them.

## 39: What is the Berkeley Function Calling Leaderboard?

The Berkeley Function Calling Leaderboard (BFCL) tests whether a model can call functions with the correct name and arguments. It covers simple calls, multiple calls in one turn, calls that run in parallel and cases where the model should not call a function at all. It is useful for checking tool use, although real tool use also depends on how the app is built.

## 40: What is a needle in a haystack test?

A needle in a haystack test hides one fact, the needle, inside a long text, the haystack, and asks the model to find it. The test is repeated with different text lengths and different positions of the fact. It checks whether the model can use its full context window, but it does not test reasoning over that context.

## 41: What is a context window benchmark?

A context window benchmark checks how well a model uses long inputs. It may ask the model to answer questions over long documents, find several facts or follow long conversations. The score often falls as the input gets longer, which is why a large advertised window does not mean every part of it is used well.

## 42: Why do some leaderboards show confidence intervals?

A confidence interval shows how much a score could change if the test set were slightly different. Two models can look far apart on a leaderboard but still overlap in their intervals, which means the gap may be noise. Showing intervals helps readers avoid overreading small differences.

## 43: What is the difference between a benchmark and an eval?

A benchmark is a public, standard test that many models are run against, so results can be compared across the industry. An eval is a test that a team writes for its own product or use case, usually with its own data and criteria. Benchmarks help pick a model, and evals help check that the chosen model works for the product.

## 44: What is TruthfulQA?

TruthfulQA is a benchmark with questions where people often give wrong answers because of common myths or false beliefs. It measures whether a model repeats these false beliefs or gives true answers. It was built to test truthfulness, not only knowledge.

## 45: What is HellaSwag?

HellaSwag tests commonsense reasoning by asking the model to choose the most likely ending to a short scene description. The wrong endings were chosen to look plausible to a model but not to a person. Top models now score very high on it, so it is mostly of historical interest.

## 46: What is the ARC benchmark from AI2?

The AI2 Reasoning Challenge (ARC) is a set of grade school science questions. The challenge set contains questions that simple word-matching methods get wrong. It is a different test from ARC-AGI, which uses visual puzzles and tests fluid reasoning on new problems.

## 47: What is a test split and a validation split?

A validation split is a set of examples used during development to pick settings, prompts or models. A test split is kept for the final score. Using the test split to make choices leaks information into the result, so the final number is no longer a fair estimate.

## 48: What does it mean for a leaderboard to be self-hosted or run by the model maker?

A self-hosted leaderboard is one that the maker of a model or product runs, often on its own servers and with its own settings. These results can be useful but may be less neutral than those from an independent group. Readers should check who ran the tests and whether the test code is public.

## 49: Why should a single top ranking not decide which model to use?

A top rank can be based on a small margin, a single benchmark or a test that does not match the task. Cost, speed, context length, privacy and reliability also matter for a product. A model that is ranked first may be too slow or too costly for the job.

## 50: What is an agentic benchmark?

An agentic benchmark gives a model tools, such as a shell, a browser or an API, and checks whether it reaches a goal over several steps. Examples are SWE-bench, Terminal-Bench and tau-bench. These tests are harder to run than question answering because the environment must be reset and the results must be checked after each run.

# Moderate Questions (51-100)

## 51: How do you compute pass@k when you sample more than k answers?

Sampling only k answers per problem gives a noisy estimate, so the usual method draws n samples per problem (n is greater than k), counts the c correct ones, and uses the unbiased estimator from the Codex paper. The estimator is one minus the chance that all k picked samples are wrong. Computing it with a product avoids large binomial numbers.

```javascript
// n samples generated, c of them pass the tests, k is the budget
function passAtK(n, c, k) {
  if (n - c < k) return 1; // any set of k samples must contain a correct one
  let allWrong = 1;
  for (let i = n - c + 1; i <= n; i++) {
    allWrong *= 1 - k / i;
  }
  return 1 - allWrong;
}

console.log(passAtK(10, 3, 1)); // 0.3
console.log(passAtK(10, 3, 5)); // about 0.9167
```

The final benchmark score is the average of this value over all problems.

## 52: Why not just generate k samples and check whether any passed?

That gives an unbiased answer for one run, but the result changes each time you repeat the run. Drawing n samples and using the combinatorial estimator uses all of the generated samples, so the number is more stable. It also lets you report pass@1, pass@5 and pass@10 from the same batch of generations.

## 53: What is the difference between pass@k and pass^k?

pass@k asks whether at least one of k attempts succeeds. pass^k asks whether all k attempts succeed. The second one measures reliability: a model with a high pass@k can still fail often when the same task is repeated. tau-bench uses pass^k to show how consistent an agent is across repeated runs of the same task.

## 54: How do you build a small benchmark harness in Node.js?

A basic harness loads a dataset file, sends each question to the model, extracts the answer, scores it and reports the total. Keep the model call in one function so you can swap providers. Log every raw answer, because scoring bugs are much easier to find when the outputs are saved.

```javascript
import { readFile, writeFile } from "node:fs/promises";

export async function runBenchmark(datasetPath, askModel, outPath) {
  const rows = (await readFile(datasetPath, "utf8"))
    .split("\n")
    .filter(Boolean)
    .map((line) => JSON.parse(line));

  const log = [];
  let correct = 0;

  for (const row of rows) {
    const raw = await askModel(row.question); // your API call goes here
    const predicted = raw.trim().toLowerCase();
    const isCorrect = predicted === row.answer.trim().toLowerCase();
    if (isCorrect) correct++;
    log.push({ id: row.id, raw, isCorrect });
  }

  await writeFile(outPath, JSON.stringify(log, null, 2));
  return correct / rows.length;
}
```

This version runs one question at a time. A real harness adds a concurrency limit, retries for rate limit errors and a fixed set of settings.

## 55: How do you pull the final answer out of a model response?

Models often write long answers, so the harness needs a rule for finding the answer. Common methods are asking for a fixed format such as "Answer: X" and using a regular expression, or reading the last letter or number in the text. Parsing should be tested on sample outputs, because a parser that is too loose can give a wrong model a correct score.

## 56: Why do benchmark reports list the exact prompt and format?

The prompt wording, the answer format and the few-shot examples can change the score by a lot. A report that lists them lets others repeat the test and compare results fairly. Without them, a number has little meaning beyond the lab that produced it.

## 57: How does an Elo update work?

After each game, the expected score of each player is worked out from the rating gap. The winner gains points in proportion to how surprising the win was, and the loser loses the same number of points. The K factor sets how fast ratings change.

```javascript
function expectedScore(ratingA, ratingB) {
  return 1 / (1 + 10 ** ((ratingB - ratingA) / 400));
}

function updateElo(ratingA, ratingB, scoreA, k = 32) {
  const expectedA = expectedScore(ratingA, ratingB);
  const expectedB = 1 - expectedA;
  return [
    ratingA + k * (scoreA - expectedA),
    ratingB + k * (1 - scoreA - expectedB),
  ];
}

console.log(updateElo(1000, 1000, 1)); // [ 1016, 984 ]
```

scoreA is 1 for a win, 0.5 for a tie and 0 for a loss.

## 58: What is the Bradley-Terry model?

The Bradley-Terry model gives each item a strength value. The probability that item i beats item j is exp(s_i) divided by (exp(s_i) plus exp(s_j)). Given a table of pairwise wins, the strengths can be fit by maximum likelihood. It is the model behind many arena rankings, and it fits all the votes at once instead of updating ratings one game at a time.

## 59: How can you fit Bradley-Terry strengths in code?

One simple method is the MM (minorize-maximize) iteration. Each round sets a model's strength to its total wins divided by a sum over its games, using the current strengths, and then rescales the values. The loop stops after a fixed number of rounds or when the values stop changing.

```javascript
// wins[i][j] is how many times model i beat model j
function fitBradleyTerry(wins, iterations = 200) {
  const n = wins.length;
  let p = Array(n).fill(1);

  for (let iter = 0; iter < iterations; iter++) {
    const next = Array(n).fill(0);
    for (let i = 0; i < n; i++) {
      let totalWins = 0;
      let denom = 0;
      for (let j = 0; j < n; j++) {
        const games = wins[i][j] + wins[j][i];
        if (i === j || games === 0) continue;
        totalWins += wins[i][j];
        denom += games / (p[i] + p[j]);
      }
      next[i] = denom > 0 ? totalWins / denom : p[i];
    }
    const sum = next.reduce((a, b) => a + b, 0);
    p = next.map((v) => (v * n) / sum);
  }
  return p; // higher is stronger
}
```

If one model wins every game, the maximum likelihood strength goes to infinity, so real systems add a small prior or regularization.

## 60: Why do arena leaderboards use Bradley-Terry instead of running Elo on the votes in order?

Elo depends on the order of the games, so the final rating can change with the order even when the votes are the same. Bradley-Terry fits all the votes together, so it gives one answer no matter the order. It also gives a clear way to add confidence intervals.

## 61: How do you put a confidence interval on a benchmark score?

If each question is scored 0 or 1, you can resample the questions with replacement many times and compute the accuracy for each sample. The 2.5th and 97.5th percentiles of those accuracies give a 95 percent interval. This is called the bootstrap, and it needs no assumption about the shape of the score distribution.

```javascript
function bootstrapInterval(scores, rounds = 1000) {
  const means = [];
  for (let r = 0; r < rounds; r++) {
    let sum = 0;
    for (let i = 0; i < scores.length; i++) {
      sum += scores[Math.floor(Math.random() * scores.length)];
    }
    means.push(sum / scores.length);
  }
  means.sort((a, b) => a - b);
  return [means[Math.floor(rounds * 0.025)], means[Math.floor(rounds * 0.975)]];
}
```

## 62: What is position bias in pairwise judging?

Position bias means the judge prefers an answer because of where it appears, often the first one. This skews the results when the order is always the same. A common fix is to run each pair twice with the order swapped and count a win only when the judge picks the same answer both times.

## 63: What is verbosity bias in LLM judges?

Verbosity bias is the tendency of judges to prefer longer answers, even when the extra text adds nothing. It can push a model with long, padded answers up the ranking. Leaderboards handle this with style control, which models the effect of length and formatting and removes part of it from the ratings.

## 64: What is self-preference bias in a judge?

Self-preference bias is when a judge gives higher scores to answers that look like its own style, which can happen when the judge model is from the same family as one of the models being graded. Using a judge from a different family, or several judges, reduces this effect.

## 65: How do you write a good rubric for an LLM judge?

A good rubric names each criterion, gives a short definition for each score level, and includes examples of answers at the top and bottom. It asks for a short reason before the score, and it sets the output format so the score is easy to parse. Testing the judge against a set of human grades tells you whether the rubric works.

## 66: How do you measure agreement between an LLM judge and human graders?

Give the same items to the judge and to the humans, then compare the results. Percent agreement is simple but ignores agreement by chance, so Cohen's kappa is often used for categories. For numeric scores, a correlation such as Spearman's rank correlation can show how well the judge orders the answers.

## 67: How does SWE-bench check a patch?

The harness starts from the repository at the commit before the fix, applies the model's patch and runs the test suite. Each task lists FAIL_TO_PASS tests, which must fail before the patch and pass after it, and PASS_TO_PASS tests, which must keep passing. A task counts as solved only when both sets behave as expected.

## 68: What is the difference between FAIL_TO_PASS and PASS_TO_PASS tests?

FAIL_TO_PASS tests check that the bug is fixed, because they fail on the original code and must pass after the patch. PASS_TO_PASS tests check that nothing else broke, because they pass before and after. A patch that fixes the bug but breaks other behavior is counted as a failure.

## 69: Why do SWE-bench results depend on the agent scaffold?

The scaffold decides which tools the model can use, how files are read, how many steps it gets and how it reports its patch. A stronger scaffold can add many points to the same model's score. Reports should name the scaffold and its version, or two results may not be comparable.

## 70: How does Terminal-Bench grade a task?

Each task runs inside a container built from its Dockerfile. After the agent finishes, the task's test scripts run inside the same container and check the final state, such as a file's content or a running service. The task passes only when the tests pass, so grading depends on the result, not on the commands the agent ran.

## 71: How does tau-bench grade an agent?

tau-bench compares the final state of the simulated database with the state expected for the task. It also checks the answer that the agent gave to the user in some cases. Because the grade looks at the final state, an agent that does the right action through a different sequence still passes.

## 72: How do you estimate the token cost of running a benchmark?

Multiply the number of questions by the average input and output tokens per question, then apply the price per million tokens for each type. Agent benchmarks can use many turns per task, so the cost can be much higher than a single call per question. Running a small sample first gives a better estimate.

```javascript
function estimateCost({
  questions,
  inputTokens,
  outputTokens,
  inputPricePerM,
  outputPricePerM,
  runs = 1,
}) {
  const input = ((questions * inputTokens * runs) / 1_000_000) * inputPricePerM;
  const output =
    ((questions * outputTokens * runs) / 1_000_000) * outputPricePerM;
  return input + output; // in the same currency as the prices
}

console.log(
  estimateCost({
    questions: 500,
    inputTokens: 1200,
    outputTokens: 300,
    inputPricePerM: 3,
    outputPricePerM: 15,
    runs: 3,
  }),
); // total cost for 3 runs
```

## 73: How do you handle rate limits in a harness?

Use a concurrency limit, retry failed calls with exponential backoff and a random delay, and save each result as it arrives so a crash does not lose the whole run. Count retries separately, because a run with many silent retries may use a different setup than planned. Results from a run that hit the provider's limits should still be checked for timeouts.

## 74: What is answer position bias in multiple choice tests?

Models can favor a certain letter, such as A or C, when they are unsure. Shuffling the answer options for each question and running the test with several orders reduces this bias. Reporting the average over orders gives a fairer score.

## 75: How do you check a benchmark for contamination with n-grams?

Split the test questions into word sequences of a fixed length, such as 13 words, and check how many of those sequences also appear in the training corpus you have access to. A high share of matching sequences is a warning sign. The check only finds exact copies, so paraphrased leaks are missed.

```javascript
function ngrams(text, n = 13) {
  const words = text.toLowerCase().split(/\s+/).filter(Boolean);
  const grams = new Set();
  for (let i = 0; i + n <= words.length; i++) {
    grams.add(words.slice(i, i + n).join(" "));
  }
  return grams;
}

function overlapRatio(question, corpusGrams) {
  const grams = ngrams(question);
  if (grams.size === 0) return 0;
  let hits = 0;
  for (const g of grams) {
    if (corpusGrams.has(g)) hits++;
  }
  return hits / grams.size;
}
```

## 76: What is a canary string?

A canary string is a unique random string that a benchmark publisher puts in its dataset files. If a model can reproduce the string or the test items when asked, the data was probably in its training set. Canary strings are a cheap warning sign, but they can be removed from copies of the data, so they are not proof.

## 77: Why do labs keep some benchmark test sets private?

A private test set cannot be copied into training data, so the score is less likely to be inflated by contamination. Private sets are often run by the benchmark owner or a trusted third party. The trade-off is that outsiders cannot inspect the questions or re-run the test on their own.

## 78: How do you compare two models on the same questions with a statistical test?

Because both models answer the same questions, the results are paired. McNemar's test looks only at the questions where the two models disagree. It is a simple and fair test for this case, and it avoids treating the two scores as if they came from separate samples.

```javascript
// b: questions model A got right and B got wrong
// c: questions model A got wrong and B got right
function mcnemarChiSquare(b, c) {
  if (b + c === 0) return 0;
  return (Math.abs(b - c) - 1) ** 2 / (b + c); // with continuity correction
}

console.log(mcnemarChiSquare(30, 12)); // about 6.7
```

A chi-square value above 3.84 is significant at the 5 percent level with one degree of freedom.

## 79: Why can a small gap between two models on a benchmark mean nothing?

A gap of one or two points on a test with a few hundred questions can be within the noise of the test. Repeat runs, different question orders and sampling randomness can all move the score by that much. A gap is only worth acting on when it is large compared with the interval, or when the paired test is significant.

## 80: How do you handle ties in pairwise votes?

A tie can count as half a win for each side, which is the common approach in Elo-style systems. Some arenas also let voters pick both answers as bad, and these votes are dropped or counted separately. The choice changes the ratings slightly, so it should be stated with the leaderboard.

## 81: Why do leaderboards sometimes show results by category?

Categories such as coding, math, creative writing and hard prompts let readers see where each model is strong. A single overall score can hide big differences between tasks. Category results also show whether a model's rank is driven by one type of question.

## 82: What is a reasoning budget and why does it affect scores?

A reasoning budget is the number of hidden thinking tokens a model may use before it answers. Models with bigger budgets often score higher on math and science tests, but they also cost more and take longer. A fair comparison uses the same budget or reports the score at each budget.

## 83: How should a benchmark report the tools available to an agent?

The report should list each tool, its inputs and outputs, and any limits, such as time, steps or network access. Two agents with different tools are not solving the same task. Listing the tools also helps readers see whether a model had an unfair advantage, such as access to the internet during a test that was meant to be offline.

## 84: Why is running untrusted model code in a benchmark a risk?

Agent benchmarks run code that the model writes, and a poor or hostile command can delete files or reach the network. Harnesses use containers or sandboxes with limited access, time limits and no secrets. The sandbox is part of the test setup, so it should be the same for every model.

## 85: How do you parse structured output from a model in a harness?

Ask for JSON with a fixed schema, try to parse it, and validate the fields. If parsing fails, count it as a failure with a clear reason, and track how often it happens. A high parse failure rate can be a real weakness of the model, so it should not be silently retried until it passes.

```javascript
function parseAnswer(raw, schema) {
  let data;
  try {
    data = JSON.parse(raw);
  } catch {
    return { ok: false, reason: "invalid_json" };
  }
  if (typeof data.answer !== schema.answerType) {
    return { ok: false, reason: "wrong_type" };
  }
  return { ok: true, value: data.answer };
}
```

## 86: Why run a benchmark more than once?

Sampling with a temperature above zero gives different outputs on each run, so one run can be lucky or unlucky. Running several times and reporting the mean and spread shows how stable the score is. For agent tasks, repeated runs also show whether a model is consistent, which pass^k measures.

## 87: How do you report benchmark results in a table?

Show the score, the sample size, the number of runs, the settings, and an interval or standard error for each model. Put the date and the harness version in the caption or footnote. A table with bare numbers is hard to trust and hard to repeat.

## 88: What is a problem with averaging scores across many benchmarks?

Benchmarks use different scales, have different difficulty and have different numbers of questions. A plain average gives extra weight to benchmarks that are easy to move or that have many items. Normalizing each score or showing the results separately gives a clearer picture.

## 89: How do you normalize scores for a combined index?

One common method is to convert each benchmark score to a z-score, using the mean and spread across the models being compared. Another is to rescale each score between a random baseline and the maximum. Either way, the combined index changes when the set of models changes, so the index is only good for relative comparisons.

## 90: Why can a leaderboard rank change when new models are added?

Rank-based and rating-based systems compare models against each other, so a new model can push others up or down. Normalized scores also shift when the set changes. A model's position is not a fixed property, so older rankings should not be quoted as if they were permanent.

## 91: How do you check whether a result is reproducible?

Pin the harness commit, the dataset version, the prompt template and the model version, then run the test again with the same settings. Compare the new score with the published one and check the interval. A result that only one team can get is not a strong result.

## 92: What is a long-context benchmark beyond needle tests?

RULER is one example. It extends the needle test with several task types, such as multi-key retrieval, variable tracking and aggregation, at different lengths. Harder tasks show whether a model uses long context, instead of only finding a single phrase.

## 93: What is a multilingual benchmark like MGSM?

MGSM is a multilingual version of GSM8K. The same math problems are translated into many languages, so the scores show how well reasoning carries over to other languages. Translation quality matters, because a bad translation can make a problem harder or unsolvable.

## 94: Why might a model score well on a benchmark but poorly in a product?

A benchmark uses clear questions, fixed formats and sometimes a test set the model has seen in some form. Real users ask unclear questions, use long context, expect a certain tone and push the model in unexpected ways. The gap between the two is why a team should build its own evals.

## 95: What is benchmark gaming?

Benchmark gaming happens when a lab tunes a model for the test instead of for the real skill. Examples include training on test-like data, choosing the best of many runs and using special prompts that only work on the test. Good practice is to report all runs and to use held-out or private sets.

## 96: What is the difference between best-of-n reporting and a single-run score?

Best-of-n reporting picks the best result from several runs or several prompt settings and reports only that one. A single-run score is the result of one planned run. Best-of-n numbers look higher and do not show the normal variation of the model, so they should be labeled.

## 97: Why do benchmarks have label noise?

Human-written answers can be wrong, two answers can both be correct, or the question can be unclear. Label noise sets a ceiling on the score, because no model can get the wrong answers right on purpose. Benchmark owners check a sample of items and remove or fix the bad ones.

## 98: How does the number of test questions affect a benchmark?

More questions give a narrower interval and a more stable score. A test with 50 questions can swing by many points from a few answers, while one with 5,000 questions gives a much tighter estimate. The minimum size depends on how far apart the models are, so a power estimate helps.

## 99: How do you pick the sample size for your own comparison of two models?

Decide the smallest gap that matters, such as five points, and the level of confidence you want. Estimate the rate of disagreement between the models from a small pilot. Then use a standard power calculation for paired tests to find the number of questions, and add a margin for failed runs.

## 100: What should a team record about each benchmark run?

Record the model name and version, the date, the dataset version, the prompt template, the few-shot examples, the temperature and other sampling settings, the tool setup, the harness commit, the scores with intervals and the raw outputs. These fields let someone repeat the run or find why two runs differ. They are also the first things to check when a score looks wrong.

# Advanced Questions (101-150)

## 101: How does Goodhart's law apply to benchmarks?

Goodhart's law says that when a measure becomes a target, it stops being a good measure. Once labs optimize for a public benchmark, the score can rise without the underlying skill rising. The fix is to keep some tests private, rotate questions and measure the same skill with several different tests.

## 102: What is a dynamic benchmark, and why do some teams build them?

A dynamic benchmark adds new questions on a schedule, using fresh material such as recent contests, new pull requests or news after the model's training cutoff. Because the test items did not exist when the model was trained, contamination is much less likely. LiveCodeBench, which uses new competitive programming problems over time, is an example of this approach.

## 103: How does adversarial filtering build a hard benchmark?

Writers submit questions, and the questions are run against a set of current models. Items that the models answer correctly are removed or sent back for rewrites, so only items that stump the models remain. Humanity's Last Exam used this kind of filtering. The method can also select for quirks of the current models, so the benchmark may age quickly.

## 104: What are the main threats to validity in a benchmark?

Construct validity asks whether the test measures the skill it claims to measure. Content validity asks whether the items cover the skill well. Predictive validity asks whether scores predict real performance. A benchmark can have high reliability and still fail on these three, for example a math test that mostly measures reading speed.

## 105: How does item response theory help benchmark design?

Item response theory models the chance that a model answers an item correctly as a function of the model's ability and the item's difficulty and discrimination. Fitting it to many models lets a designer drop items that do not separate strong and weak models, and it gives a score on a common scale. Some newer benchmark efforts use this to build smaller tests that still rank models well.

## 106: Why is a pass rate on a coding benchmark not a measure of code quality?

A passing test shows the code behaves correctly on the checks that exist. It says nothing about readability, security, performance or whether the change fits the codebase. Tests can also be weak, so a wrong patch can pass. Quality measures need code review, extra tests or a judge with a clear rubric.

## 107: What is flaky test handling in SWE-bench style harnesses?

Some tests pass or fail at random, because of timing, network calls or shared state. A flaky test can make a correct patch look wrong. Harnesses run the tests several times on the reference fix, remove tests that are not stable, and record the issues so the benchmark can be fixed.

## 108: What is environment leakage in an agent benchmark?

Environment leakage happens when the agent can find the answer outside the intended path. Examples include reading the git history for the fix, reaching the internet to download the upstream patch or finding the expected output on disk. Harnesses hide the history, block network access and check the workspace for copies of the answer.

## 109: How would you design a sandbox for an agent benchmark that runs model-written code?

Run each task in a fresh container with no secrets and with a read-only base image. Limit CPU, memory, disk, time and process count, and cut network access unless the task needs it. Log every command, then reset the container between tasks so one run cannot change the next. Test the sandbox with known bad commands, such as fork bombs, to confirm the limits work.

## 110: How do you measure whether a model is contaminated without its training data?

Membership inference methods look at how the model scores the test text. One method is min-K% probability: compute the average log-probability of the lowest-probability tokens in a passage. Text the model saw during training tends to get higher probabilities across its tokens, so a high score suggests memorization. The signal is weak for a single item, so it is used across many items.

```javascript
// logProbs: array of per-token log probabilities for one passage
function minKPercent(logProbs, k = 0.2) {
  const sorted = [...logProbs].sort((a, b) => a - b);
  const count = Math.max(1, Math.floor(sorted.length * k));
  const lowest = sorted.slice(0, count);
  return lowest.reduce((sum, v) => sum + v, 0) / count;
}
```

A higher value (closer to zero) means the passage is more likely to have been seen. Compare it with passages known to be unseen before drawing any conclusion.

## 111: What is a canary-based check for contamination, and what does it not prove?

A canary check plants a unique string in a dataset and then asks the model to complete the text that comes before it. If the model completes it, the data probably reached its training set. It does not prove the benchmark was used for training, because the model may have seen the public copy of the data through another source. A missing canary also does not show clean training.

## 112: Why do benchmark makers version their datasets?

A version pins the exact questions, answers and grading code. Without a version, two runs can use different test sets while sharing a name, and the scores are not comparable. Versioning also lets the maker fix wrong items in a new release and keep the old one for history.

## 113: How do you detect that an API model changed behind the same name?

Hosted model names are sometimes updated without a change in name. Keep a fixed set of probe prompts with known answers and run them on a schedule. Record the outputs and the date, and compare the new results with past ones. A sudden change in the probe results is a sign that the model or its serving stack changed.

## 114: Why can two runs of the same model at temperature zero still give different results?

Floating point math is not always the same across batch sizes and hardware, and servers can batch requests in different ways. Mixture-of-experts routing and some kernel choices also change the order of operations. The results can differ slightly, so zero temperature is not a guarantee of identical output, and repeated runs are still useful.

## 115: How do you run a paired comparison between two models with a bootstrap?

Because both models answer the same items, resample item indexes with replacement and compute the difference in correct answers for each sample. The share of resamples where model A is ahead gives a rough confidence measure. This method keeps the pairing, so it is more sensitive than comparing two separate intervals.

```javascript
// aCorrect and bCorrect are arrays of booleans, one entry per shared item
function pairedBootstrap(aCorrect, bCorrect, rounds = 2000) {
  const n = aCorrect.length;
  let aAhead = 0;
  for (let r = 0; r < rounds; r++) {
    let diff = 0;
    for (let i = 0; i < n; i++) {
      const j = Math.floor(Math.random() * n);
      diff += (aCorrect[j] ? 1 : 0) - (bCorrect[j] ? 1 : 0);
    }
    if (diff > 0) aAhead++;
  }
  return aAhead / rounds;
}
```

A value near 0.5 means the data cannot separate the two models. A value near 0.97 or higher is strong evidence in one direction, though the result still depends on the item set.

## 116: How do leaderboards report ranks when models are statistically tied?

Instead of one rank per model, many leaderboards show a rank range, such as rank 2 to 4. The range comes from bootstrap runs: each model's rank is computed in every resample, and the middle 95 percent of ranks is shown. Models with overlapping ranges are reported as tied. This avoids presenting small gaps as firm orderings.

## 117: What is the difference between a Bradley-Terry model with ties and a Davidson extension?

The basic Bradley-Terry model only handles wins and losses. The Davidson model adds a parameter for ties, so the chance of a tie depends on the strengths of the two models. This lets the model use tie votes directly instead of splitting them as half wins. The choice changes the fitted strengths when many votes are ties.

## 118: How does style control work in Bradley-Terry rankings?

Style control adds features to the regression, such as the length difference between the two answers, the number of markdown headers or lists, and other style measures. The model learns a coefficient for each feature, and the strength of each model is estimated with those effects held fixed. The result is meant to show quality with style effects removed, but it can still miss other kinds of bias.

## 119: Why does a leaderboard based on votes need to handle prompt distribution?

Votes come from users who choose the prompts, so the mix of tasks can favor some models. If one model is strong at coding prompts and many voters ask coding questions, its rating benefits. Reweighting by category, or reporting categories separately, makes the ranking more representative of the intended use.

## 120: How can a lab game an arena leaderboard without training on the test?

A lab can test many private model variants on the arena, then publish only the best one. It can also tune the style, length or formatting to please voters. Because votes are human, these tricks can raise the rating without a real gain in skill. Arenas respond with rules on anonymous testing, disclosure and style control.

## 121: What is the Pareto frontier in a score versus cost chart?

The Pareto frontier is the set of models that no other model beats on both score and cost. A model off the frontier is strictly worse than some other model at the same or lower cost. The frontier is often more useful than a single rank, because it shows the trade-off a buyer can make.

```javascript
// models: [{ name, score, cost }], higher score is better, lower cost is better
function paretoFrontier(models) {
  return models.filter(
    (m) =>
      !models.some(
        (o) =>
          o !== m &&
          o.score >= m.score &&
          o.cost <= m.cost &&
          (o.score > m.score || o.cost < m.cost),
      ),
  );
}
```

## 122: Why should a benchmark report cost per task, not only cost per token?

Models differ in how many tokens they use to reach an answer. A model with a cheaper price per token can cost more per solved task if it reasons for many more tokens or takes more steps. Reporting cost per solved task, along with the number of tokens used, gives a fairer view of value.

## 123: What is ARC-AGI-2 cost reporting, and why does it matter?

ARC-AGI-2 results are often reported with the compute spent per task, because a model can reach a higher score by using far more reasoning tokens. Showing the score next to the cost lets readers separate a better model from a model that simply thinks longer. Scores without cost can make an expensive setup look like a general gain.

## 124: How should you interpret a jump in score when a model uses more test-time compute?

Test-time compute can lift scores on reasoning tasks, so a jump may come from the budget and not from the model's weights. A fair comparison fixes or reports the budget at several levels. The curve of score against budget is more informative than a single point.

## 125: What is a scaffold effect and how can you control for it?

A scaffold is the code that wraps the model in an agent loop. It sets the prompt, tools, memory, retries and stopping rule. Two scaffolds with the same model can differ by many points. To control for it, run every model with one shared scaffold and report that setup, and also report results with each lab's own scaffold, labeled as such.

## 126: What does a good benchmark card include?

A good card lists the purpose, the skills tested, the data source, how items were chosen and checked, the license, the known errors, the scoring method, the judge details if any, the contamination checks, the versions and the limits of the benchmark. Readers use it to decide whether the benchmark fits their question. It is part of the benchmark, not an extra.

## 127: How do you audit a benchmark for label errors?

Sample a random set of items, have two or more experts answer them without seeing the key, and compare the results with the key. Items where experts disagree or where the key is wrong go to a review queue. The error rate in the sample sets an upper limit on the achievable score, and the items can be fixed or removed in a new version.

## 128: What is the risk of a judge model that is also a contestant?

When a judge is one of the models being graded, it can favor its own answers, as in self-preference bias. Its own answers may also be used to create the rubric, which creates a loop. Keeping the judge separate from the contestants, and checking a sample by hand, reduces the risk.

## 129: How do you calibrate an LLM judge against human grades?

Collect a set of items with human grades, run the judge on the same items, and compare them with agreement and correlation measures. Look at the errors by category, because a judge can be good on average and poor on a certain type of question. Adjust the rubric or the prompt, and repeat until the agreement is acceptable for the use case.

## 130: What is a ceiling effect in a benchmark?

A ceiling effect happens when most models score near the maximum, so small real gains cannot be seen. Hard items or new metrics can move the ceiling up. A benchmark with a ceiling effect is saturated, and its ranking carries less information than before.

## 131: What are floor effects, and why do they matter for new benchmarks?

A floor effect happens when nearly all models score near zero, so the test cannot rank them. This can happen when a new benchmark is much harder than the models that exist. Designers check early results and adjust the difficulty so the scores spread out.

## 132: How do you choose a metric for a free-form answer benchmark?

Start with the task. For short factual answers, use exact match with normalization or a set of accepted answers. For open-ended answers, use a rubric and a judge, with calibration against humans. Report the metric with its error rate and the judge version, because each metric has its own blind spots.

## 133: Why do multiple choice benchmarks reward guessing, and how do designers handle it?

With four options, a random guess gets about 25 percent of questions right, which sets a floor for the score. Designers add more options, use negative marking in some tests, or use a free-form answer. MMLU-Pro added options for this reason.

## 134: What is the difference between a closed-book and an open-book benchmark?

A closed-book benchmark does not let the model use outside tools or the web, so it measures what the model already knows and can reason out. An open-book benchmark allows search or a document. The two measure different skills, so a leaderboard should say which one it uses.

## 135: How do you decide whether a benchmark measures reasoning or retrieval?

Make a variant of each question with the facts supplied in the prompt and compare the scores with the original version. Scores that hold up when the facts are given show reasoning, and scores that drop a lot show a dependence on recall. Changing the wording or the numbers can also show whether the model used a memorized pattern.

## 136: What is a perturbation test, and why run one?

A perturbation test changes parts of each question, such as names, numbers, option order or wording, and checks whether the answer still holds. A model that does well only on the original form may have memorized it. Perturbation results give a view of robustness that a single score cannot.

## 137: Why do benchmark results often drop when items are rewritten?

Rewritten items remove exact wording that may have been in training data, and they force the model to use the reasoning rather than recall. A drop after rewriting is a sign that some of the original score came from memory. Benchmark owners sometimes publish rewritten or hidden variants for this reason.

## 138: How would you design an evaluation for a long-running agent?

Define a task with clear success criteria, a fixed environment and a time or step limit. Record every action, check the final state with tests, and report success, cost, time and the number of steps. Run each task several times to get a pass^k value, and add checks for unsafe actions, such as deleting files outside the task folder.

## 139: What is a pass^k metric and why is it stricter than pass@k for agents?

pass^k is the chance that all k independent runs of the same task succeed. An agent that solves a task only one time in two can have a high pass@2 but a poor pass^2. For a user who relies on the agent every day, pass^k is closer to the real experience. tau-bench reports this kind of reliability measure.

## 140: How do you estimate the number of runs needed for a stable agent score?

Start with a pilot of a few runs per task and measure the variance of the task success. Then use the variance and the target interval width to find the number of runs per task and the number of tasks. Agent runs are expensive, so the number of tasks often matters more than the number of repeats, as long as tasks are varied.

## 141: What is an oracle solution and how is it used?

An oracle solution is a reference answer or program that is known to pass the tests. Benchmark builders run it to check that a task can be solved and that the tests pass. Some benchmarks also use it to find tests that reject valid solutions, which points to bad tests.

## 142: How do you check whether a benchmark's tests reject correct answers?

Collect several correct solutions from different approaches, including human and model answers. Run them through the tests and check that they all pass. Any valid solution that fails points to an over-strict test or a hidden assumption, and it should be fixed in the next version.

## 143: What is a time-split evaluation and when is it useful?

A time-split evaluation uses items created after a certain date, such as after a model's training cutoff. Because the items did not exist during training, contamination is much less likely. It is useful for coding and news tasks. The drawback is that the scores depend on the date chosen, so results should show the cutoff.

## 144: How do you present an arena result to a non-expert reader?

Show the rank range or the rating with an interval, not a bare rank. Explain that the scores come from human votes on random prompts, and show the number of votes per model. Say what the arena measures, such as preference on general prompts, and what it does not measure, such as factual accuracy or speed.

## 145: What are the risks of relying on one number from a leaderboard in a buying decision?

One number hides the task mix, the cost, the latency, the data policy and the failure cases. Scores also depend on settings that may not match your product. A better approach is to shortlist models with leaderboards, then test two or three on your own data with cost and latency measured under real load.

## 146: How do you turn a public benchmark into a private eval for your product?

Start with the benchmark's task type, then collect real examples from your product and label them with clear rules. Keep a held-out set that is never used for prompt tuning. Add the failure cases you see in production, run the set on each candidate model, and track score, cost and latency together.

## 147: Why is it useful to keep a record of benchmark results over time?

A time record shows whether a model's score changes after a provider update, and it shows whether a claimed gain holds up. Store the inputs, the outputs, the settings and the date so each result can be checked again. Without history, a silent change can look like a new model.

## 148: What does it mean for a benchmark to be governed, and who should own it?

Governance covers who chooses the items, who fixes errors, how versions are released, how private sets are held and how conflicts of interest are handled. An independent group or a non-profit is often a better owner than a company that sells models, but the owner still needs a clear process and public records. Labs that fund a benchmark should disclose it.

## 149: How would you explain the limits of benchmarks to a product manager?

A benchmark measures a narrow task under fixed rules, so it tells you whether a model is in the right range, not whether it will work for your users. Scores can be inflated by contamination, prompt choices and repeated tries. Use benchmarks to pick candidates, then use your own tests and cost data to decide.

## 150: What would you check first if a model's benchmark score suddenly dropped in your own harness?

Check the things that changed in the harness before blaming the model: the dataset version, the prompt template, the answer parser, the temperature and the max token limit, and the provider's model version. Rerun a small set of known items to see whether the drop is real. Look at the raw outputs for truncation or parse failures, since these often cause sudden drops.
