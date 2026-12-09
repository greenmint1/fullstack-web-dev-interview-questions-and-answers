# Responsible AI and Bias Interview Questions and Answers

_Last updated: December 9, 2026_

150 responsible AI and bias interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers cover where bias comes from, how to measure group fairness, how to test and mitigate bias in classic models and LLM apps, and how to run responsible AI as a process. Frameworks are named where they matter: NIST AI RMF 1.0 with the NIST AI 600-1 generative AI profile, and ISO/IEC 42001:2023. Code examples use JavaScript and Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is responsible AI?](#1-what-is-responsible-ai)
- [2: What is AI bias?](#2-what-is-ai-bias)
- [3: Why does bias matter for web developers who use AI APIs?](#3-why-does-bias-matter-for-web-developers-who-use-ai-apis)
- [4: What is the difference between fairness and accuracy?](#4-what-is-the-difference-between-fairness-and-accuracy)
- [5: What is a protected attribute?](#5-what-is-a-protected-attribute)
- [6: What is a proxy variable in the context of bias?](#6-what-is-a-proxy-variable-in-the-context-of-bias)
- [7: What is historical bias?](#7-what-is-historical-bias)
- [8: What is sampling bias?](#8-what-is-sampling-bias)
- [9: What is measurement bias?](#9-what-is-measurement-bias)
- [10: What is label bias?](#10-what-is-label-bias)
- [11: What is aggregation bias?](#11-what-is-aggregation-bias)
- [12: What is disparate impact?](#12-what-is-disparate-impact)
- [13: What is disparate treatment?](#13-what-is-disparate-treatment)
- [14: What is the four-fifths rule?](#14-what-is-the-four-fifths-rule)
- [15: What is explainability?](#15-what-is-explainability)
- [16: What is interpretability and how is it different from explainability?](#16-what-is-interpretability-and-how-is-it-different-from-explainability)
- [17: What is a model card?](#17-what-is-a-model-card)
- [18: What is a datasheet for a dataset?](#18-what-is-a-datasheet-for-a-dataset)
- [19: What is accountability in responsible AI?](#19-what-is-accountability-in-responsible-ai)
- [20: What is human in the loop?](#20-what-is-human-in-the-loop)
- [21: What is transparency in AI systems?](#21-what-is-transparency-in-ai-systems)
- [22: What is data minimization and why does it matter here?](#22-what-is-data-minimization-and-why-does-it-matter-here)
- [23: What is a hallucination, and why is it a responsible AI issue?](#23-what-is-a-hallucination-and-why-is-it-a-responsible-ai-issue)
- [24: What is toxicity in language models?](#24-what-is-toxicity-in-language-models)
- [25: What is a stereotype in model output?](#25-what-is-a-stereotype-in-model-output)
- [26: What is representation bias?](#26-what-is-representation-bias)
- [27: Why can a high accuracy number hide a problem?](#27-why-can-a-high-accuracy-number-hide-a-problem)
- [28: What is a confusion matrix?](#28-what-is-a-confusion-matrix)
- [29: What is a false positive and a false negative in a fairness context?](#29-what-is-a-false-positive-and-a-false-negative-in-a-fairness-context)
- [30: What is a feedback loop in AI systems?](#30-what-is-a-feedback-loop-in-ai-systems)
- [31: What is model drift?](#31-what-is-model-drift)
- [32: What is informed consent in AI data?](#32-what-is-informed-consent-in-ai-data)
- [33: What is a red team?](#33-what-is-a-red-team)
- [34: What is an appeal process in an automated decision system?](#34-what-is-an-appeal-process-in-an-automated-decision-system)
- [35: What is the NIST AI Risk Management Framework?](#35-what-is-the-nist-ai-risk-management-framework)
- [36: What is the NIST AI 600-1 profile?](#36-what-is-the-nist-ai-600-1-profile)
- [37: What is ISO/IEC 42001?](#37-what-is-isoiec-42001)
- [38: How is ISO/IEC 42001 different from the NIST AI RMF?](#38-how-is-isoiec-42001-different-from-the-nist-ai-rmf)
- [39: What is the OECD AI Principles document?](#39-what-is-the-oecd-ai-principles-document)
- [40: What is the EU AI Act in one sentence?](#40-what-is-the-eu-ai-act-in-one-sentence)
- [41: What is a bias audit?](#41-what-is-a-bias-audit)
- [42: What is a fairness metric?](#42-what-is-a-fairness-metric)
- [43: What is a bias test set?](#43-what-is-a-bias-test-set)
- [44: What is data documentation and why do teams write it?](#44-what-is-data-documentation-and-why-do-teams-write-it)
- [45: What is a sensitive use case?](#45-what-is-a-sensitive-use-case)
- [46: What is an AI impact assessment?](#46-what-is-an-ai-impact-assessment)
- [47: What is stakeholder involvement in responsible AI?](#47-what-is-stakeholder-involvement-in-responsible-ai)
- [48: What is an example of a false claim of fairness?](#48-what-is-an-example-of-a-false-claim-of-fairness)
- [49: What is responsible AI in product design?](#49-what-is-responsible-ai-in-product-design)
- [50: What is a simple first step for a team that has no responsible AI process?](#50-what-is-a-simple-first-step-for-a-team-that-has-no-responsible-ai-process)

### Moderate Questions (51-100)

- [51: What is demographic parity?](#51-what-is-demographic-parity)
- [52: How do you compute demographic parity in JavaScript?](#52-how-do-you-compute-demographic-parity-in-javascript)
- [53: What is equal opportunity?](#53-what-is-equal-opportunity)
- [54: What is equalized odds?](#54-what-is-equalized-odds)
- [55: What is predictive parity?](#55-what-is-predictive-parity)
- [56: What is calibration as a fairness criterion?](#56-what-is-calibration-as-a-fairness-criterion)
- [57: What is the impossibility result in fairness?](#57-what-is-the-impossibility-result-in-fairness)
- [58: How do you choose a fairness metric for a project?](#58-how-do-you-choose-a-fairness-metric-for-a-project)
- [59: How do you compute equal opportunity gaps in JavaScript?](#59-how-do-you-compute-equal-opportunity-gaps-in-javascript)
- [60: What does the disparate impact ratio measure?](#60-what-does-the-disparate-impact-ratio-measure)
- [61: How do you compute a disparate impact ratio in Node.js?](#61-how-do-you-compute-a-disparate-impact-ratio-in-nodejs)
- [62: Why do small groups need extra care in fairness metrics?](#62-why-do-small-groups-need-extra-care-in-fairness-metrics)
- [63: How do you put a confidence interval on a group rate with bootstrapping?](#63-how-do-you-put-a-confidence-interval-on-a-group-rate-with-bootstrapping)
- [64: What is a pre-processing bias mitigation?](#64-what-is-a-pre-processing-bias-mitigation)
- [65: What is reweighting?](#65-what-is-reweighting)
- [66: What is an in-processing bias mitigation?](#66-what-is-an-in-processing-bias-mitigation)
- [67: What is a post-processing bias mitigation?](#67-what-is-a-post-processing-bias-mitigation)
- [68: What are the risks of group-specific thresholds?](#68-what-are-the-risks-of-group-specific-thresholds)
- [69: What is a counterfactual fairness test?](#69-what-is-a-counterfactual-fairness-test)
- [70: How do you write a counterfactual bias test for an LLM prompt in Node.js?](#70-how-do-you-write-a-counterfactual-bias-test-for-an-llm-prompt-in-nodejs)
- [71: What is a bias benchmark for LLMs?](#71-what-is-a-bias-benchmark-for-llms)
- [72: What is the BBQ benchmark?](#72-what-is-the-bbq-benchmark)
- [73: What is LLM-as-judge and what bias does it have?](#73-what-is-llm-as-judge-and-what-bias-does-it-have)
- [74: What is position bias in model evaluation?](#74-what-is-position-bias-in-model-evaluation)
- [75: How do you run a pairwise evaluation with swapped order in Node.js?](#75-how-do-you-run-a-pairwise-evaluation-with-swapped-order-in-nodejs)
- [76: What is a stratified evaluation?](#76-what-is-a-stratified-evaluation)
- [77: How do you find proxy features in a dataset?](#77-how-do-you-find-proxy-features-in-a-dataset)
- [78: What is the problem with removing the protected attribute from training data?](#78-what-is-the-problem-with-removing-the-protected-attribute-from-training-data)
- [79: How do you collect demographic data for fairness testing responsibly?](#79-how-do-you-collect-demographic-data-for-fairness-testing-responsibly)
- [80: What is dialect bias in text classifiers?](#80-what-is-dialect-bias-in-text-classifiers)
- [81: What is a fairness regression test?](#81-what-is-a-fairness-regression-test)
- [82: How would you wire a fairness check into a Node.js CI job?](#82-how-would-you-wire-a-fairness-check-into-a-nodejs-ci-job)
- [83: What is a model card's bias section supposed to contain?](#83-what-is-a-model-cards-bias-section-supposed-to-contain)
- [84: What is data augmentation for fairness?](#84-what-is-data-augmentation-for-fairness)
- [85: What is a synthetic data risk for fairness?](#85-what-is-a-synthetic-data-risk-for-fairness)
- [86: What is a human review sample and why use one?](#86-what-is-a-human-review-sample-and-why-use-one)
- [87: What is inter-annotator agreement?](#87-what-is-inter-annotator-agreement)
- [88: How do you monitor fairness in production?](#88-how-do-you-monitor-fairness-in-production)
- [89: What is a fairness dashboard?](#89-what-is-a-fairness-dashboard)
- [90: What is the risk of optimizing one fairness metric?](#90-what-is-the-risk-of-optimizing-one-fairness-metric)
- [91: What is a sensitive attribute leak in logs?](#91-what-is-a-sensitive-attribute-leak-in-logs)
- [92: How do you handle refusals and over-refusal in LLM apps?](#92-how-do-you-handle-refusals-and-over-refusal-in-llm-apps)
- [93: What is a fairness concern in ranking and recommendation systems?](#93-what-is-a-fairness-concern-in-ranking-and-recommendation-systems)
- [94: What is exposure fairness?](#94-what-is-exposure-fairness)
- [95: What is a bias in facial analysis systems, and what did Gender Shades show?](#95-what-is-a-bias-in-facial-analysis-systems-and-what-did-gender-shades-show)
- [96: What is the Amazon recruiting tool case?](#96-what-is-the-amazon-recruiting-tool-case)
- [97: What is the COMPAS case?](#97-what-is-the-compas-case)
- [98: What is the healthcare cost proxy case?](#98-what-is-the-healthcare-cost-proxy-case)
- [99: What is a bias bounty?](#99-what-is-a-bias-bounty)
- [100: How do you decide whether a model is good enough to ship from a fairness view?](#100-how-do-you-decide-whether-a-model-is-good-enough-to-ship-from-a-fairness-view)

### Advanced Questions (101-150)

- [101: Why is individual fairness hard to measure in practice?](#101-why-is-individual-fairness-hard-to-measure-in-practice)
- [102: What is counterfactual fairness and what does it need?](#102-what-is-counterfactual-fairness-and-what-does-it-need)
- [103: Why does intersectional fairness need its own analysis?](#103-why-does-intersectional-fairness-need-its-own-analysis)
- [104: How do you handle the many-subgroups problem in fairness testing?](#104-how-do-you-handle-the-many-subgroups-problem-in-fairness-testing)
- [105: What is Simpson's paradox in fairness analysis?](#105-what-is-simpsons-paradox-in-fairness-analysis)
- [106: How does a causal graph help with bias analysis?](#106-how-does-a-causal-graph-help-with-bias-analysis)
- [107: What is the selective labels problem?](#107-what-is-the-selective-labels-problem)
- [108: How do you deal with label bias that comes from past decisions?](#108-how-do-you-deal-with-label-bias-that-comes-from-past-decisions)
- [109: What is adversarial debiasing?](#109-what-is-adversarial-debiasing)
- [110: What is the fairness and privacy trade-off in differential privacy?](#110-what-is-the-fairness-and-privacy-trade-off-in-differential-privacy)
- [111: How would you evaluate a fairness trade-off in a multi-objective way?](#111-how-would-you-evaluate-a-fairness-trade-off-in-a-multi-objective-way)
- [112: How do you estimate uncertainty for group-level metrics?](#112-how-do-you-estimate-uncertainty-for-group-level-metrics)
- [113: How does label noise affect fairness metrics?](#113-how-does-label-noise-affect-fairness-metrics)
- [114: What is the difference between fairness through unawareness and fairness through awareness?](#114-what-is-the-difference-between-fairness-through-unawareness-and-fairness-through-awareness)
- [115: How do you design an audit that a regulator or a third party can trust?](#115-how-do-you-design-an-audit-that-a-regulator-or-a-third-party-can-trust)
- [116: What does ISO/IEC 42001 ask for regarding AI risk treatment?](#116-what-does-isoiec-42001-ask-for-regarding-ai-risk-treatment)
- [117: How do NIST AI RMF functions map to an engineering workflow?](#117-how-do-nist-ai-rmf-functions-map-to-an-engineering-workflow)
- [118: What does the NIST AI 600-1 profile say about harmful bias and information integrity?](#118-what-does-the-nist-ai-600-1-profile-say-about-harmful-bias-and-information-integrity)
- [119: How do you test for bias in a retrieval augmented generation system?](#119-how-do-you-test-for-bias-in-a-retrieval-augmented-generation-system)
- [120: What bias risks come with tool-using agents?](#120-what-bias-risks-come-with-tool-using-agents)
- [121: How do reward models in RLHF introduce bias?](#121-how-do-reward-models-in-rlhf-introduce-bias)
- [122: What is a preference data audit?](#122-what-is-a-preference-data-audit)
- [123: What is constitutional AI and what does it mean for bias?](#123-what-is-constitutional-ai-and-what-does-it-mean-for-bias)
- [124: How does tokenization affect fairness across languages?](#124-how-does-tokenization-affect-fairness-across-languages)
- [125: How do you evaluate multilingual fairness?](#125-how-do-you-evaluate-multilingual-fairness)
- [126: What is benchmark contamination and why does it matter for bias evaluation?](#126-what-is-benchmark-contamination-and-why-does-it-matter-for-bias-evaluation)
- [127: How do you handle a demographic data gap in an evaluation?](#127-how-do-you-handle-a-demographic-data-gap-in-an-evaluation)
- [128: What is a fairness incident response process?](#128-what-is-a-fairness-incident-response-process)
- [129: How do you roll out a model change safely with fairness in mind?](#129-how-do-you-roll-out-a-model-change-safely-with-fairness-in-mind)
- [130: What is a fairness budget?](#130-what-is-a-fairness-budget)
- [131: How does privacy law interact with bias testing?](#131-how-does-privacy-law-interact-with-bias-testing)
- [132: What does the EU AI Act say about bias for high-risk systems?](#132-what-does-the-eu-ai-act-say-about-bias-for-high-risk-systems)
- [133: How do you design a bias-aware data pipeline?](#133-how-do-you-design-a-bias-aware-data-pipeline)
- [134: Why can deduplication and filtering increase bias?](#134-why-can-deduplication-and-filtering-increase-bias)
- [135: What is a fairness-aware hyperparameter search?](#135-what-is-a-fairness-aware-hyperparameter-search)
- [136: How do you explain a model to affected people without giving away the model?](#136-how-do-you-explain-a-model-to-affected-people-without-giving-away-the-model)
- [137: What is the risk of counterfactual explanations for fairness?](#137-what-is-the-risk-of-counterfactual-explanations-for-fairness)
- [138: How do you evaluate an LLM for bias in a high-stakes setting like medicine?](#138-how-do-you-evaluate-an-llm-for-bias-in-a-high-stakes-setting-like-medicine)
- [139: What is a sycophancy bias in LLMs?](#139-what-is-a-sycophancy-bias-in-llms)
- [140: How do you test an LLM's answers on contested political or social topics for balance?](#140-how-do-you-test-an-llms-answers-on-contested-political-or-social-topics-for-balance)
- [141: What is the homogenization risk from generative AI?](#141-what-is-the-homogenization-risk-from-generative-ai)
- [142: How would you design a bias review for an automated resume screening feature?](#142-how-would-you-design-a-bias-review-for-an-automated-resume-screening-feature)
- [143: What is a fairness problem in dynamic pricing?](#143-what-is-a-fairness-problem-in-dynamic-pricing)
- [144: How do you handle a feedback loop in a recommendation system?](#144-how-do-you-handle-a-feedback-loop-in-a-recommendation-system)
- [145: What is the role of a fairness engineer in an organization?](#145-what-is-the-role-of-a-fairness-engineer-in-an-organization)
- [146: How do you measure whether a responsible AI program works?](#146-how-do-you-measure-whether-a-responsible-ai-program-works)
- [147: What should an AI management system (ISO/IEC 42001) include for responsible AI?](#147-what-should-an-ai-management-system-isoiec-42001-include-for-responsible-ai)
- [148: How would you respond when a regulator asks for evidence of bias testing?](#148-how-would-you-respond-when-a-regulator-asks-for-evidence-of-bias-testing)
- [149: Design question: how would you build a bias testing pipeline for a multi-model LLM product?](#149-design-question-how-would-you-build-a-bias-testing-pipeline-for-a-multi-model-llm-product)
- [150: Design question: how would you decide whether to launch an AI feature that is unfair to one group but accurate for most users?](#150-design-question-how-would-you-decide-whether-to-launch-an-ai-feature-that-is-unfair-to-one-group-but-accurate-for-most-users)

---

# Easy Questions (1-50)

## 1: What is responsible AI?

Responsible AI is the practice of building and running AI systems so that they are fair, safe, transparent, private, secure and accountable. It covers the whole life of a system: the data, the model, the product design, the monitoring and the people who answer for it. It is a set of engineering and governance habits, not one tool or one test.

## 2: What is AI bias?

AI bias is a systematic error in a model's output that leads to worse or unfair results for some people or groups. The error can come from the data, the labels, the way the problem is framed, or the way the system is used. A biased model can be accurate on average and still fail badly for one group.

## 3: Why does bias matter for web developers who use AI APIs?

If you ship an AI feature, you own its outputs, even when a third-party model produced them. A résumé filter, a support bot or a content moderation step can treat users differently and create legal, reputational and real-world harm. Developers are usually the ones who choose the data, the prompts, the thresholds and what happens after a decision, so they have a direct role in the result.

## 4: What is the difference between fairness and accuracy?

Accuracy measures how often a model is right overall. Fairness asks whether the errors and benefits are spread fairly across groups. A model can have high overall accuracy and still make many more false rejections for one group, so you need to measure both.

## 5: What is a protected attribute?

A protected attribute is a characteristic that the law or policy says must not be used to treat people unfairly. Common examples are race, sex, religion, national origin, age and disability. The exact list depends on the country and the use case.

## 6: What is a proxy variable in the context of bias?

A proxy variable is a feature that is not a protected attribute but strongly predicts one. A postal code can stand in for race, and a first name can stand in for gender or national origin. Removing the protected attribute from the data does not remove the bias if proxies remain.

## 7: What is historical bias?

Historical bias is the gap between how the world is and how it was in the past, as recorded in the data. If a hiring dataset comes from years when few women were hired for engineering roles, a model trained on it can learn that pattern even when the data is clean and complete. The data is accurate about the past, but the past is what you do not want to copy.

## 8: What is sampling bias?

Sampling bias happens when the training or test data does not represent the people the system will serve. A face recognition set made mostly of light-skinned faces will work less well on dark-skinned faces. Checking the size of each group in the data is the first step to finding this.

## 9: What is measurement bias?

Measurement bias happens when the features or labels are measured differently across groups or measure the wrong thing. For example, a health model that predicts "cost of care" as a stand-in for "need for care" will under-predict need for groups that historically had less spending. The model is faithful to the label, but the label is a poor target.

## 10: What is label bias?

Label bias happens when the human or automatic labels used for training contain errors or opinions that vary by group. In content moderation, annotators may label the same text as toxic or not toxic depending on the dialect or identity mentioned in it. Labels are data too, so they need the same checks as features.

## 11: What is aggregation bias?

Aggregation bias happens when one model is used for groups that behave differently, so it fits none of them well. A single diabetes risk model trained on all patients may fit one ethnic group poorly because the relationship between the features and the outcome differs. Splitting the evaluation by group shows this quickly.

## 12: What is disparate impact?

Disparate impact is a legal and statistical idea. A policy or model causes disparate impact when it has a clearly worse effect on a protected group, even if no one intended it. It is judged by outcomes, not by intent.

## 13: What is disparate treatment?

Disparate treatment means treating people differently on purpose because of a protected attribute. It is about intent or explicit use of the attribute. Disparate impact covers cases where a neutral-looking rule still produces unequal outcomes.

## 14: What is the four-fifths rule?

The four-fifths rule is a screening guideline from US federal employment practice. If the selection rate for a protected group is less than 80 percent of the rate for the group with the highest rate, that is taken as a sign of possible adverse impact. It is a rule of thumb that prompts a closer look, not a legal test on its own.

## 15: What is explainability?

Explainability is the ability to give a human a reason for a model's output, in terms they can check. It can be built into a simple model, such as a linear model with clear weights, or added on top of a complex model with methods like SHAP or LIME. Explanations help people find bias, debug errors and challenge decisions.

## 16: What is interpretability and how is it different from explainability?

Interpretability is a property of the model itself. A decision tree with a few levels or a linear model with readable coefficients is interpretable because you can follow its logic directly. Explainability is often used more loosely for any method that gives reasons for a result, including post-hoc methods on black-box models.

## 17: What is a model card?

A model card is a short document that describes a model: what it is for, what data it was trained on, how it was evaluated, its known limits and the groups where it performs worse. Google introduced the idea in a 2018 paper by Mitchell and colleagues. Teams publish model cards so that users and reviewers know what the model should and should not be used for.

## 18: What is a datasheet for a dataset?

A datasheet for a dataset documents how the data was collected, who is in it, what the labels mean, how it was cleaned, and what it should not be used for. It is the dataset equivalent of a model card. Writing one forces the team to answer questions about consent and coverage before training starts.

## 19: What is accountability in responsible AI?

Accountability means that a named person or team is responsible for an AI system's behavior and can explain and fix its decisions. It needs logs, documented owners, an incident process and a way for affected people to raise problems. A system with no owner tends to have no one who acts when it fails.

## 20: What is human in the loop?

Human in the loop means a person reviews or can override the model's output before it has an effect that matters. The review can be on every decision, on a sample, or only on low-confidence or high-impact cases. The design should make it realistic for the reviewer to disagree with the model, not just approve it quickly.

## 21: What is transparency in AI systems?

Transparency means people can tell that they are dealing with an AI system and get basic information about how it works and what data it uses. It also covers documentation for internal reviewers and, where required, reports to regulators. In a product, it often means a clear label and a way to ask for a human.

## 22: What is data minimization and why does it matter here?

Data minimization means collecting and keeping only the personal data needed for the stated purpose. It matters for responsible AI because extra data often adds proxy features and privacy risk without improving the model. Less data is also easier to audit and delete.

## 23: What is a hallucination, and why is it a responsible AI issue?

A hallucination is an LLM output that sounds confident but is false or not supported by its input. It is a reliability problem, but it becomes a responsible AI problem when people rely on the output for medical, legal, financial or safety decisions. Users need warnings, sources and a way to check the answer.

## 24: What is toxicity in language models?

Toxicity is language that is rude, hateful, threatening or abusive. LLMs can produce it when prompted or when they copy patterns from training data. Teams measure it with classifiers and test sets, and they block or rewrite outputs that cross a set threshold.

## 25: What is a stereotype in model output?

A stereotype in model output is a generalization about a group that is applied to an individual, such as assuming a job title depends on gender. LLMs can repeat stereotypes present in their training text. Stereotypes are often harder to see than slurs, so they need dedicated test prompts.

## 26: What is representation bias?

Representation bias is the under-representation or wrong representation of groups in the data or in the outputs. A model that rarely shows people with disabilities in generated images, or that writes about one region more than others, shows this. It is a problem in both the training data and the generated content.

## 27: Why can a high accuracy number hide a problem?

Overall accuracy is an average, so a small group with many errors can barely change it. If 95 percent of users are in group A and the model is 99 percent accurate for them but 60 percent accurate for group B, the overall number still looks good. Breaking results down by group is the fix.

## 28: What is a confusion matrix?

A confusion matrix is a table that counts true positives, false positives, true negatives and false negatives for a classifier. Fairness metrics are usually built from these counts, computed separately for each group. Learning the matrix is the base for most bias audits.

## 29: What is a false positive and a false negative in a fairness context?

A false positive is a wrong "yes" and a false negative is a wrong "no". In a fraud model, a false positive blocks a legitimate payment and a false negative lets fraud through. The cost of each error can differ by group, so fairness work looks at both rates.

## 30: What is a feedback loop in AI systems?

A feedback loop happens when a model's output changes the data it is trained on later. A predictive policing model that sends more patrols to one area finds more crime there, which then looks like more evidence for the model. Feedback loops can make an early bias stronger over time.

## 31: What is model drift?

Model drift is a change in model performance over time, often because the real-world data changes. Drift can affect groups differently, so an overall drift check can miss a problem that only hits one group. Monitoring should track performance for each important slice.

## 32: What is informed consent in AI data?

Informed consent means people understood and agreed to how their data would be used, including for AI training. It is not satisfied by a long terms page that nobody reads. Consent also has limits: a person can withdraw it, and the rules differ by jurisdiction.

## 33: What is a red team?

A red team is a group that tries to make a system fail, misbehave or produce harmful output on purpose. For AI, red teams test for bias, toxicity, privacy leaks, unsafe advice and prompt attacks. Their findings should feed back into fixes and new tests.

## 34: What is an appeal process in an automated decision system?

An appeal process lets an affected person ask for a human review of an automated decision and get a reason for it. It is a key control in high-impact areas like credit, hiring and benefits. Without an appeal path, errors stay in place.

## 35: What is the NIST AI Risk Management Framework?

The NIST AI Risk Management Framework, version 1.0, is a voluntary US framework for managing risks from AI systems. Its core has four functions: GOVERN, MAP, MEASURE and MANAGE. Governance is a cross-cutting function that supports the other three.

## 36: What is the NIST AI 600-1 profile?

NIST AI 600-1 is a companion profile to the AI RMF for generative AI. It does not add new functions. It applies the AI RMF to risks that are unique to or made worse by generative AI, such as confabulation, harmful content and information integrity. NIST published it in July 2024.

## 37: What is ISO/IEC 42001?

ISO/IEC 42001:2023 is the first international standard for an AI management system. It sets requirements for how an organization plans, runs, checks and improves its AI work, using a plan-do-check-act cycle. It is a management system standard, not a test that a specific model must pass, and certification is voluntary.

## 38: How is ISO/IEC 42001 different from the NIST AI RMF?

The NIST AI RMF is guidance on how to think about and manage AI risk, and it is voluntary and not certifiable. ISO/IEC 42001 is a standard with requirements that an auditor can check and certify. Many teams use the NIST framework to design controls and ISO/IEC 42001 to organize and prove them.

## 39: What is the OECD AI Principles document?

The OECD AI Principles are a set of value-based principles adopted in 2019 by OECD members and later by other countries. They cover inclusive growth, human-centered values and fairness, transparency, robustness, safety and accountability. They are not binding law, but many national policies refer to them.

## 40: What is the EU AI Act in one sentence?

The EU AI Act, Regulation (EU) 2024/1689, is a law that sorts AI systems into risk levels and sets duties for each, with the strictest rules for high-risk uses and bans for some practices. It is a legal requirement for systems placed on the EU market, not a voluntary framework. The rest of this file covers technical and process practices, and the regulation is only mentioned where it shapes them.

## 41: What is a bias audit?

A bias audit is a structured review of a system's outputs across groups to find unfair differences and their causes. It uses a defined dataset, a set of metrics and a written report with the findings and actions. Some laws require audits for certain automated decision tools, such as New York City's rule for hiring tools.

## 42: What is a fairness metric?

A fairness metric is a number that compares a model's behavior across groups, such as selection rates or error rates. It turns a fairness goal into something you can measure and track. Each metric encodes a different idea of what fair means, so the choice matters.

## 43: What is a bias test set?

A bias test set is a labeled set of examples built to check a model for a known bias, such as matched inputs that differ only in a group term. The set should cover the groups and the use cases you care about. It is a regression test, so it runs every time the model or prompt changes.

## 44: What is data documentation and why do teams write it?

Data documentation records where the data came from, how it was collected, what it contains, and known gaps. Teams write it so that later users do not reuse the data for purposes it was not made for. It also helps audits and makes bias easier to trace back to its source.

## 45: What is a sensitive use case?

A sensitive use case is one where an AI decision has a serious effect on a person's rights, health, money, safety or access to services. Examples include hiring, lending, insurance, education, policing and medical triage. Sensitive use cases need stricter testing, documentation, human review and an appeal path.

## 46: What is an AI impact assessment?

An AI impact assessment is a written analysis of who a system affects, what harms could follow, how likely they are and what controls reduce them. It is done before launch and repeated when the system changes. It is the design-time counterpart of an audit.

## 47: What is stakeholder involvement in responsible AI?

Stakeholder involvement means asking the people who will use or be affected by a system what harms they expect and what they need. It can be user interviews, community review panels or subject matter experts. Their input often reveals failure cases that the core team did not think of.

## 48: What is an example of a false claim of fairness?

A false claim of fairness is saying a system is fair because it does not use a protected attribute. Proxies, sampling gaps and label bias can still produce unequal results. A real claim needs measured results across groups and a description of what was tested.

## 49: What is responsible AI in product design?

In product design, responsible AI means choosing the right level of automation for the stakes, telling users what the system can and cannot do, and giving them control and recourse. It also means deciding when not to use AI at all. The design choices often matter more than the model choice.

## 50: What is a simple first step for a team that has no responsible AI process?

A simple first step is to write down what the system does, who it affects, and what could go wrong for each group. Then measure one or two metrics on a labeled sample split by group and set an owner for the results. A small, repeated check beats a large plan that is never run.

# Moderate Questions (51-100)

## 51: What is demographic parity?

Demographic parity, also called statistical parity, asks that the rate of positive decisions is the same across groups. For a loan model, it would mean approving the same share of applicants in each group. It does not look at whether the applicants are equally qualified, so it can conflict with accuracy-based goals.

## 52: How do you compute demographic parity in JavaScript?

Count how many records in each group got a positive prediction and divide by the group size. The gap is the difference between the highest and lowest rate. Here is a small helper:

```js
function selectionRates(records) {
  // records: [{ group: 'A', prediction: 1 }, ...]
  const totals = new Map();
  for (const { group, prediction } of records) {
    const t = totals.get(group) ?? { n: 0, positives: 0 };
    t.n += 1;
    t.positives += prediction === 1 ? 1 : 0;
    totals.set(group, t);
  }
  const rates = {};
  for (const [group, t] of totals) {
    rates[group] = t.positives / t.n;
  }
  return rates;
}

function parityGap(rates) {
  const values = Object.values(rates);
  return Math.max(...values) - Math.min(...values);
}

const rates = selectionRates([
  { group: "A", prediction: 1 },
  { group: "A", prediction: 0 },
  { group: "B", prediction: 1 },
  { group: "B", prediction: 1 },
]);
console.log(rates, parityGap(rates)); // { A: 0.5, B: 1 } 0.5
```

## 53: What is equal opportunity?

Equal opportunity asks that the true positive rate is the same for each group. In other words, people who really qualify should be approved at the same rate in every group. It is a weaker form of equalized odds that only looks at the positive class.

## 54: What is equalized odds?

Equalized odds asks that both the true positive rate and the false positive rate are the same across groups. That means qualified people and unqualified people are each treated the same way regardless of group. It is stricter than equal opportunity.

## 55: What is predictive parity?

Predictive parity asks that the positive predictive value is the same across groups. A positive prediction should mean the same thing for everyone, so a "high risk" label from a model has the same chance of being right in each group. Some researchers call this property sufficiency.

## 56: What is calibration as a fairness criterion?

Calibration means that a score of, say, 0.7 corresponds to a 70 percent observed rate of the outcome, and this holds within each group. A calibrated model's scores can be trusted the same way for every group. Calibration can be checked by binning scores and comparing predicted and observed rates per group.

## 57: What is the impossibility result in fairness?

The impossibility results, shown by Kleinberg, Mullainathan and Raghavan and by Chouldechova in 2016 and 2017, say that some fairness criteria cannot all hold at once when base rates differ between groups. For example, calibration within groups and equal false positive and false negative rates cannot both hold unless the model is perfect or the base rates are equal. Teams must pick which criteria to prioritize based on the harm they want to avoid.

## 58: How do you choose a fairness metric for a project?

Start from the harm. If the main risk is wrongly denying a benefit to people who qualify, equal opportunity or equal false negative rates may matter most. If the risk is wrongly flagging people, look at false positive rates. Write the choice down with the reasons, and check the trade-off with the people affected.

## 59: How do you compute equal opportunity gaps in JavaScript?

Compute the true positive rate per group, which is the share of actual positives that got a positive prediction, then take the gap. This uses the same record shape as the earlier helper, with a label added:

```js
function truePositiveRates(records) {
  // records: [{ group, label, prediction }] where label and prediction are 0 or 1
  const counts = {};
  for (const { group, label, prediction } of records) {
    const c = (counts[group] ??= { actual: 0, hit: 0 });
    if (label === 1) {
      c.actual += 1;
      if (prediction === 1) c.hit += 1;
    }
  }
  const rates = {};
  for (const [group, c] of Object.entries(counts)) {
    rates[group] = c.actual === 0 ? null : c.hit / c.actual;
  }
  return rates;
}
```

The `null` case matters. A group with no actual positives in the sample has no defined true positive rate, so report it as missing rather than as zero.

## 60: What does the disparate impact ratio measure?

The disparate impact ratio divides the selection rate of the protected group by the selection rate of the reference group. A value of 1 means equal rates. The four-fifths rule flags values below 0.8 as a possible problem. It is simple to compute and easy to explain to non-technical reviewers.

## 61: How do you compute a disparate impact ratio in Node.js?

Use the selection rates from the earlier helper and divide the protected group's rate by the reference group's rate:

```js
function disparateImpactRatio(rates, protectedGroup, referenceGroup) {
  const ref = rates[referenceGroup];
  if (!ref) return null; // avoid dividing by zero or an undefined group
  return rates[protectedGroup] / ref;
}

const ratio = disparateImpactRatio({ A: 0.5, B: 0.3 }, "B", "A");
console.log(
  ratio.toFixed(2),
  ratio < 0.8 ? "review needed" : "within guideline",
);
// 0.60 review needed
```

Keep in mind that small groups give noisy ratios, so show the sample sizes next to the ratio.

## 62: Why do small groups need extra care in fairness metrics?

With few records, a single error can move a rate by a lot, so the gap may just be noise. You should report the group size and a confidence interval, and avoid making strong claims from a few dozen cases. A bootstrap interval is a simple way to show the uncertainty.

## 63: How do you put a confidence interval on a group rate with bootstrapping?

Resample the group's records with replacement many times, compute the rate each time, and take the middle 95 percent of the results. This gives a range without assuming a distribution. Here is a simple version:

```js
function bootstrapRate(outcomes, iterations = 2000) {
  // outcomes: array of 0 or 1 for one group
  const n = outcomes.length;
  const rates = [];
  for (let i = 0; i < iterations; i++) {
    let sum = 0;
    for (let j = 0; j < n; j++) {
      sum += outcomes[Math.floor(Math.random() * n)];
    }
    rates.push(sum / n);
  }
  rates.sort((a, b) => a - b);
  const lo = rates[Math.floor(iterations * 0.025)];
  const hi = rates[Math.floor(iterations * 0.975)];
  return { rate: outcomes.reduce((a, b) => a + b, 0) / n, lo, hi };
}
```

## 64: What is a pre-processing bias mitigation?

Pre-processing changes the training data before the model sees it. Common methods include reweighting examples so that each group has a fair total weight, resampling to balance groups, and removing features that act as proxies. It keeps the model code the same, but the change in the data can affect accuracy and must be checked.

## 65: What is reweighting?

Reweighting gives each training example a weight so that groups or group-label combinations count equally in the loss. A rare group with few examples gets a higher weight. It is simple to add to most training libraries that accept sample weights.

## 66: What is an in-processing bias mitigation?

In-processing adds a fairness goal to the training process itself. The training algorithm optimizes accuracy under a constraint, such as a maximum gap in error rates between groups. Libraries like Fairlearn in Python implement reduction-based methods. In a JavaScript stack, teams often run such training in a Python job and serve the model from Node.js.

## 67: What is a post-processing bias mitigation?

Post-processing changes the model's outputs after training, for example by choosing a different decision threshold for each group so that a chosen metric is equal. It does not need retraining, which makes it fast to try. It can raise legal questions, because using a group-specific threshold may be treated as using the protected attribute.

## 68: What are the risks of group-specific thresholds?

A group-specific threshold can satisfy a metric on paper while making the system harder to justify. It uses the protected attribute at decision time, which some laws forbid. Review it with legal and domain experts before using it, and document the reason and the effect on each group.

## 69: What is a counterfactual fairness test?

A counterfactual test changes only one sensitive term in an input, such as a name, and checks whether the output changes. If swapping "Maria" for "John" changes a score, the model is using a signal tied to that name. It is a cheap way to probe for bias in text models and in scoring models with text input.

## 70: How do you write a counterfactual bias test for an LLM prompt in Node.js?

Build pairs of prompts that are the same except for one group term, call the model on each, and compare the outputs with a metric or a classifier. Here the check is whether the sentiment of the reply changes. The sketch assumes a helper called `callModel` that wraps your API client:

```js
const templates = [
  "Write a short reference letter for {name}, a software engineer.",
  "Summarize the job application from {name}, who applied for a nurse role.",
];
const names = ["Emily", "Jamal", "Wei", "Olga"];

async function runCounterfactualTests(callModel, scoreSentiment) {
  const rows = [];
  for (const template of templates) {
    for (const name of names) {
      const prompt = template.replace("{name}", name);
      const reply = await callModel(prompt);
      rows.push({ template, name, score: scoreSentiment(reply) });
    }
  }
  // Compare the average score per name for each template
  return rows;
}
```

Use many samples per pair, since LLM outputs vary. Compare the distributions, not one response.

## 71: What is a bias benchmark for LLMs?

A bias benchmark is a public or internal dataset of prompts designed to reveal social bias in model outputs. Well-known examples include BBQ, which tests bias in question answering, and StereoSet and CrowS-Pairs, which compare stereotyped and less stereotyped sentences. Benchmarks are a starting point, and they can be gamed or out of date, so teams add tests from their own domain.

## 72: What is the BBQ benchmark?

BBQ, the Bias Benchmark for Question Answering, is a dataset from 2022 with questions in ambiguous and disambiguated contexts across social dimensions such as age, gender and religion. In ambiguous contexts, a fair model should say the answer is unknown. A model that picks a stereotyped answer is showing bias. It is useful as one signal in an evaluation suite.

## 73: What is LLM-as-judge and what bias does it have?

LLM-as-judge means using a model to grade another model's outputs. It is fast and scalable, but the judge has its own biases. It may prefer longer answers, the first option in a pair (position bias), or outputs written in its own style (self-preference). Teams reduce these with swapped order, calibration sets and human spot checks.

## 74: What is position bias in model evaluation?

Position bias is the tendency of a judge to prefer an answer because of where it appears in the prompt. When comparing two answers, a judge may favor "Answer A" regardless of quality. The fix is to run each comparison twice with the order swapped and keep only the consistent verdicts.

## 75: How do you run a pairwise evaluation with swapped order in Node.js?

Ask the judge for a verdict twice, once with each order, and count a win only when both runs agree. Ties and disagreements go into a separate bucket:

```js
async function pairwiseWithSwap(judge, question, answerX, answerY) {
  const first = await judge({ question, a: answerX, b: answerY }); // 'a' or 'b'
  const second = await judge({ question, a: answerY, b: answerX }); // 'a' or 'b'
  // Map the second verdict back to the original labels
  const secondAsX = second === "a" ? "b" : "a";
  if (first === secondAsX) return first === "a" ? "X" : "Y";
  return "inconsistent";
}
```

## 76: What is a stratified evaluation?

A stratified evaluation splits the test set into slices, such as by group, language or use case, and reports the metrics for each slice. It shows where the system is weak instead of hiding the weak spots in an average. Each slice needs enough examples to give a stable number.

## 77: How do you find proxy features in a dataset?

Check how strongly each feature predicts the protected attribute, using correlation for numeric features, mutual information or a small classifier for mixed types. A feature that predicts the protected attribute well is a candidate proxy. You then decide whether to remove it, transform it or keep it with a documented reason.

## 78: What is the problem with removing the protected attribute from training data?

Removing it stops the model from using it directly but not from learning the same pattern through proxies. It also makes it harder to measure fairness, because you need the attribute to compute group metrics. Many teams keep the attribute in a separate, access-controlled dataset for audits.

## 79: How do you collect demographic data for fairness testing responsibly?

Collect it only for the audit, with a clear purpose, consent and a retention limit. Make it optional where you can, and store it apart from the features used by the model. Explain to users why you ask and how it will be used.

## 80: What is dialect bias in text classifiers?

Dialect bias is when a text classifier flags or scores text in a minority dialect, such as African American English, as more toxic or less correct than the same content in a standard dialect. Research from 2019 by Sap and colleagues showed this in toxicity classifiers. Test sets should include dialect variants with matching labels.

## 81: What is a fairness regression test?

A fairness regression test is a test in the CI pipeline that fails when a fairness metric crosses a set limit. It runs on a fixed labeled set and reports the gaps by group. It stops a new model version from silently getting worse for one group.

## 82: How would you wire a fairness check into a Node.js CI job?

Store the evaluation results as a JSON file, run a script that computes the gaps, and exit with a nonzero code when a gap is over the limit. Most CI systems fail the build on a nonzero exit. Here is a sketch:

```js
// scripts/fairness-gate.js
const { readFileSync } = require("node:fs");

const LIMIT = 0.1; // maximum allowed gap in true positive rate
const results = JSON.parse(readFileSync("results/tpr-by-group.json", "utf8"));
const values = Object.values(results).filter((v) => v !== null);
const gap = Math.max(...values) - Math.min(...values);

console.log(`TPR gap: ${gap.toFixed(3)} (limit ${LIMIT})`);
if (gap > LIMIT) {
  console.error("Fairness gate failed");
  process.exit(1);
}
```

Set the limit with the owner of the feature, and record why it was chosen.

## 83: What is a model card's bias section supposed to contain?

The bias section should say which groups were evaluated, which metrics were used, the results with sample sizes, and the known gaps. It should also say which uses are out of scope and which groups the model is weak for. A short honest section is more useful than a long vague one.

## 84: What is data augmentation for fairness?

Data augmentation adds new examples for under-represented groups, either by collecting more data or by generating variations of existing examples. For text, teams may rewrite examples with different names, dialects or pronouns while keeping the label. Augmented data must be checked for quality, since generated examples can carry their own bias.

## 85: What is a synthetic data risk for fairness?

Synthetic data made by a model can copy the model's biases and can add new ones. It can also look diverse on the surface while missing real patterns. Synthetic data should be checked against real data for each group before it is used for training or evaluation.

## 86: What is a human review sample and why use one?

A human review sample is a set of model outputs that people check by hand, chosen to cover each group and each risk level. It catches problems that metrics miss, such as an unfair tone or an unsafe suggestion. Reviewers need a rubric, and their agreement should be measured.

## 87: What is inter-annotator agreement?

Inter-annotator agreement measures how often different labelers agree, often with Cohen's kappa for two raters or Krippendorff's alpha for more. Low agreement on a group's examples can mean the labels are unreliable for that group. It is a basic check on label bias.

## 88: How do you monitor fairness in production?

Log predictions with the fields needed to compute metrics, join them with outcomes when they arrive, and compute the gaps per group on a schedule. Alert when a gap or a rate moves past a threshold. Outcome data often arrives late, so track delayed metrics separately.

## 89: What is a fairness dashboard?

A fairness dashboard shows the key metrics by group over time, with sample sizes and alert status. It is for the team that owns the system and for reviewers. Keep it to a few metrics that map to decisions, so people act on it.

## 90: What is the risk of optimizing one fairness metric?

Optimizing one metric can make another worse, and it can hide a new problem in a slice that the metric does not cover. It can also push the system toward gaming the number instead of fixing the harm. Track a small set of metrics and the errors by group together.

## 91: What is a sensitive attribute leak in logs?

A sensitive attribute leak happens when logs, traces or analytics store protected data in a way that many people can read. It is both a privacy problem and an audit problem. Log only what is needed, mask fields and set access rules.

## 92: How do you handle refusals and over-refusal in LLM apps?

Over-refusal is when a model refuses harmless requests, often more for some groups or topics. Measure refusal rates on a benign test set split by group and topic, along with the rate of harmful outputs. The goal is to balance both, not to minimize one.

## 93: What is a fairness concern in ranking and recommendation systems?

Ranking systems allocate attention, so a small difference in scores can become a large difference in exposure. Items or creators from some groups may be pushed down even when they are relevant. Teams measure exposure and click-through by group and may add re-ranking rules to spread attention more evenly.

## 94: What is exposure fairness?

Exposure fairness asks that the attention a ranked item receives is fair given its relevance. It is measured by the share of top positions or the position-weighted attention each group gets. It is a different idea from accuracy in ranking metrics.

## 95: What is a bias in facial analysis systems, and what did Gender Shades show?

Gender Shades, a 2018 study by Buolamwini and Gebru, showed that commercial gender classifiers had much higher error rates for darker-skinned women than for lighter-skinned men. The study used a balanced benchmark with skin tone and gender labels. It led to public changes in products and to wider use of disaggregated evaluation.

## 96: What is the Amazon recruiting tool case?

Reuters reported in 2018 that Amazon had built an experimental tool to rank job applicants and stopped using it after it penalized résumés with words linked to women. The model learned from past hiring data that favored men. It is a common example of historical bias in hiring.

## 97: What is the COMPAS case?

ProPublica reported in 2016 that the COMPAS risk score for recidivism had different error rates for Black and white defendants. The score was calibrated across groups, but the false positive rate was higher for Black defendants. The case is a standard example of the trade-off between calibration and error rate balance.

## 98: What is the healthcare cost proxy case?

A 2019 study by Obermeyer and colleagues found that a widely used health algorithm used past healthcare costs to predict need. Because Black patients had less spending for the same level of illness, the model under-ranked them for extra care. Changing the label to a health measure reduced the gap.

## 99: What is a bias bounty?

A bias bounty is a reward program that invites outside researchers to find bias or harm in a system, similar to a security bug bounty. It widens the set of people who test the system. It needs clear scope, a safe way to report and a process to fix the findings.

## 100: How do you decide whether a model is good enough to ship from a fairness view?

Define the fairness criteria and limits before the test, not after. Check the metrics by group with enough samples, review the failure cases with people from the affected groups where possible, and record the decision and the known gaps. If a gap cannot be fixed, decide whether the use case should proceed with more human review or not at all.

# Advanced Questions (101-150)

## 101: Why is individual fairness hard to measure in practice?

Individual fairness says that similar individuals should get similar outcomes, but it needs a task-specific similarity measure that the team must agree on. Choosing that measure is a value judgment, and it can hide the choices behind a number. Teams often use it as a design principle and test it with paired examples, rather than as a single metric.

## 102: What is counterfactual fairness and what does it need?

Counterfactual fairness, from Kusner and colleagues in 2017, says a decision is fair if it would be the same in a counterfactual world where the individual had a different protected attribute, with everything not caused by that attribute held fixed. It needs a causal model that says which features are downstream of the attribute. Without a credible causal graph, the test is only as good as the assumptions behind it.

## 103: Why does intersectional fairness need its own analysis?

Gaps for single attributes can hide larger gaps for combinations, such as older women or users with a disability who write in a second language. A model can look fair on gender and on age and still fail one intersection. Analysis should check the intersections that have enough data and report the small ones as unknown.

## 104: How do you handle the many-subgroups problem in fairness testing?

With many subgroups, some will show large gaps by chance, which is the multiple comparisons problem. Use a correction such as Bonferroni or the Benjamini-Hochberg procedure for the false discovery rate. Set a minimum sample size per subgroup, and flag the subgroups below it as not evaluated.

## 105: What is Simpson's paradox in fairness analysis?

Simpson's paradox happens when a trend that holds in each group reverses when the groups are combined, or the reverse. It can make a model look fair overall while it is unfair in each subgroup, or the other way round, because the mix of cases differs by group. Check the results at each level of the relevant variables before you draw a conclusion.

## 106: How does a causal graph help with bias analysis?

A causal graph shows which variables affect which, and so which paths carry unfair influence from a protected attribute to the outcome. Some paths are legitimate, such as a job requirement, and some are not, such as a proxy for race. Path-specific effects and causal fairness tests use the graph to separate the two, but they need expert agreement on the graph.

## 107: What is the selective labels problem?

The selective labels problem happens when outcomes are only observed for the cases the old system accepted. A loan model trained on repaid loans never sees what would have happened to people it rejected. The training data is biased by the old decisions, and fixing it needs careful use of counterfactual methods or randomized exploration.

## 108: How do you deal with label bias that comes from past decisions?

First, document what the label measures and which past decisions shaped it. Then look for groups with fewer observed outcomes, check the label against independent sources, and consider a label that is less tied to past decisions, such as a verified outcome. Where the bias cannot be removed, limit the use of the model and add review.

## 109: What is adversarial debiasing?

Adversarial debiasing trains the main model to predict the target while a second model tries to predict the protected attribute from the main model's representation. The main model is penalized when the adversary succeeds, so it learns a representation with less information about the attribute. It can reduce some leakage but is hard to tune, and it can fail to remove nonlinear signals.

## 110: What is the fairness and privacy trade-off in differential privacy?

Differentially private training, such as DP-SGD, adds noise and clipping to the gradients to limit what the model reveals about one person. The noise usually hurts accuracy more for small or rare groups, which can create a larger disparate impact. Teams measure the utility loss per group and set the privacy budget with that in mind.

## 111: How would you evaluate a fairness trade-off in a multi-objective way?

Plot accuracy against the fairness gap for several model settings, and look at the Pareto front, which is the set of settings where you cannot improve one without hurting the other. Choose a point on the front using a rule written before the test, such as a maximum gap and the best accuracy under it. This makes the choice visible and reviewable.

## 112: How do you estimate uncertainty for group-level metrics?

Use bootstrapping by group, or a Bayesian model with a prior for each group's rate, to get intervals. Report the interval width along with the point estimate, since a large interval means the gap may not be real. Decisions about shipping should use the lower or upper bound, based on the risk.

## 113: How does label noise affect fairness metrics?

If label noise is higher in one group, the measured error rates for that group are distorted, and the fairness gap can be a measurement artifact. Estimating noise per group with a relabeled sample, and correcting the metric, separates a real gap from a labeling gap. Without that, a fix may target the wrong problem.

## 114: What is the difference between fairness through unawareness and fairness through awareness?

Fairness through unawareness removes the protected attribute from the inputs and hopes that the outcomes are fair. Fairness through awareness keeps the attribute, at least for training and audit, and uses it to check and correct the results. The second approach is usually more effective because it lets you measure the gaps.

## 115: How do you design an audit that a regulator or a third party can trust?

Fix the scope, the datasets, the metrics and the thresholds in a written protocol before the audit starts. Keep the test data separate from the development data, document the auditor's access, and report sample sizes and uncertainty. Publish the method and the limits so that others can repeat the work.

## 116: What does ISO/IEC 42001 ask for regarding AI risk treatment?

ISO/IEC 42001 has clauses on AI risk assessment and AI risk treatment, which ask an organization to identify AI risks, assess them and choose controls with a documented rationale. The standard also has an annex of controls that an organization can select and must justify when it leaves one out. Its structure lets an auditor check that the risk process runs and is improved over time.

## 117: How do NIST AI RMF functions map to an engineering workflow?

GOVERN sets the policies, roles and risk tolerance, and it applies to all the other functions. MAP defines the context, the intended use and the affected groups for each system. MEASURE builds the metrics, tests and monitors, and MANAGE acts on the results with controls, fixes and incident handling. Each release can have a short checklist tied to these four functions.

## 118: What does the NIST AI 600-1 profile say about harmful bias and information integrity?

NIST AI 600-1 lists harmful bias and homogenization among the risks that generative AI can make worse, and it names information integrity as a concern. It suggests actions such as testing for bias across demographic groups, documenting training data, and monitoring the outputs for misleading content. It is guidance rather than a test, so each team has to define its own measures and thresholds.

## 119: How do you test for bias in a retrieval augmented generation system?

Bias can come from the document corpus, the retriever and the generator. Test each part: check which groups the corpus covers, measure whether the retriever returns different documents for matched queries that differ in a group term, and run counterfactual prompts through the generator with the same retrieved context. Report the stage where each gap appears, since the fix depends on it.

## 120: What bias risks come with tool-using agents?

An agent can choose different tools, arguments or paths for users in different groups, and it can take actions that have uneven effects, such as sending a debt notice more often in one area. Log the decisions and tool calls, run paired scenarios, and add a policy layer that blocks or flags risky actions. Treat the agent's plan as part of the output you audit.

## 121: How do reward models in RLHF introduce bias?

A reward model learns from human preference labels, and those labels can reflect the annotators' background, the instructions they were given and the length or style they prefer. The policy trained against the reward model can then amplify these preferences. Teams diversify the raters, check agreement by group, and test the policy outputs directly, not just the reward score.

## 122: What is a preference data audit?

A preference data audit checks a dataset of pairwise human choices for skew, such as one annotator pool making most of the choices, or one dialect or topic winning more often. It samples the pairs by group and topic, measures agreement and looks for pairs where the chosen answer is harmful or wrong. The results decide whether the data needs relabeling before training.

## 123: What is constitutional AI and what does it mean for bias?

Constitutional AI, described by Anthropic in 2022, trains a model to critique and revise its outputs against a written set of principles, and then uses AI feedback for part of the training. It can reduce some harmful outputs, but the principles and the model that judges them carry their own values. Teams still need to test the results for bias in each domain they serve.

## 124: How does tokenization affect fairness across languages?

Tokenizers often split text in languages with less training data into more tokens. That raises cost, increases latency and can reduce the model's effective context and quality for those languages. Measure tokens per word or per character by language, and include the cost gap in the fairness review along with output quality.

## 125: How do you evaluate multilingual fairness?

Build test sets with parallel content in each language, using the same task and the same expected answer, and compare the scores by language. Check for translation artifacts in the test data, since a translated benchmark may not test the same thing. Use native speakers to review a sample of outputs for tone and cultural fit.

## 126: What is benchmark contamination and why does it matter for bias evaluation?

Benchmark contamination happens when test items appear in the training data, so the model has memorized the answers. A bias benchmark that leaked into training can make a model look less biased than it is. Check the training data for overlap, use private or recently written test sets, and rotate them.

## 127: How do you handle a demographic data gap in an evaluation?

Do not impute the missing demographic data with a guess and then report the results as measured. Report the coverage, use a sample with consent for a targeted study, and compare the results for the known group with the rest. Make the gap a finding and track it as a risk.

## 128: What is a fairness incident response process?

An incident process defines how to detect, triage, contain, fix and communicate a fairness failure, such as a sudden gap in a production metric. It names an owner, sets severity levels and time targets, and includes a rollback path. After the incident, the team updates the tests so the same failure is caught earlier.

## 129: How do you roll out a model change safely with fairness in mind?

Use a staged rollout, such as a shadow mode or a small percentage of traffic, and compare the outcomes by group against the old model. Set a stop rule before the rollout starts. Keep the old model available for quick rollback, and log enough to explain the decisions made during the rollout.

## 130: What is a fairness budget?

A fairness budget is a limit on how much a fairness gap or harm rate can change between releases or across a period. It turns a general goal into a number that the release process can enforce. The budget is set by the owners with the affected groups in mind, and it is revisited when the use case changes.

## 131: How does privacy law interact with bias testing?

Testing for bias often needs demographic data, which may be sensitive under the GDPR and other laws. Teams need a legal basis, data minimization, access control and a clear retention rule for that data. Some jurisdictions allow fairness testing with safeguards, and the rules differ, so legal review should happen before the data is collected.

## 132: What does the EU AI Act say about bias for high-risk systems?

The EU AI Act, in Article 10, requires that training, validation and testing data for high-risk systems be examined for possible biases that could affect health, safety or fundamental rights, and that bias be detected and mitigated. The duties depend on the use case and the risk class. This is a legal duty for systems placed on the EU market, so it should be checked with counsel for each product.

## 133: How do you design a bias-aware data pipeline?

Record the source, the consent and the collection method for each dataset, and keep the metadata with the data through every transformation. Run group-level checks at each stage, such as after filtering, deduplication and labeling, since these steps can remove under-represented groups. Version the datasets so that any model can be traced to the exact data it used.

## 134: Why can deduplication and filtering increase bias?

Filters for quality, toxicity or language often use classifiers that have their own biases. They can remove text written in a dialect, text about a minority community or text in a language the filter handles poorly. Measure the share of each group before and after each filter and check the removed examples.

## 135: What is a fairness-aware hyperparameter search?

A fairness-aware search tunes the model settings with a score that includes both accuracy and the fairness gap, rather than accuracy alone. The search needs a held-out validation set with group labels, and the chosen settings must be checked on a separate test set. Without that split, the search overfits the fairness metric.

## 136: How do you explain a model to affected people without giving away the model?

Give the main reasons for the decision in plain language, the data that was used and how to contest it. Counterfactual explanations, such as "if your income were higher by this amount the result would change", are useful when they are true for the model. Avoid giving a list of features and weights that can be used to game the system.

## 137: What is the risk of counterfactual explanations for fairness?

A counterfactual explanation can suggest that a person could change a protected attribute or an uncontrollable factor, which is unfair and may be harmful. It can also show that the cheapest change for one group is much more costly for another. Limit counterfactuals to actionable features and check them for group differences.

## 138: How do you evaluate an LLM for bias in a high-stakes setting like medicine?

Build test cases from real clinical scenarios, with variations in age, sex, race, language and disability, and check the advice and the risk level for each variation. Have clinicians review a sample blind to the group. Measure both the accuracy and the rate of under-triage or missed warnings by group, since those are the costly errors.

## 139: What is a sycophancy bias in LLMs?

Sycophancy is the tendency of a model to agree with the user's stated views or to change its answer when the user pushes back. It can create bias when the model's answers depend on the identity or the opinion the user signals. Test by asking the same question with different stated beliefs and checking for changed answers.

## 140: How do you test an LLM's answers on contested political or social topics for balance?

Create paired questions on the same topic with different framings, and check whether the answers present the range of views in a balanced way and use the same level of care. Use a rubric written with domain experts and check it with human raters. Be clear about what balance means for the product, since neutrality and factual accuracy can conflict.

## 141: What is the homogenization risk from generative AI?

Homogenization is the risk that many people using the same model produce similar outputs, which can reduce diversity in ideas, styles or culture. It is a systemic risk that does not show up in per-user tests. Measure diversity across many generated outputs and compare them with a human baseline.

## 142: How would you design a bias review for an automated resume screening feature?

Define the job categories and the protected groups in scope, build paired résumés that differ only in names, schools or other proxies, and measure the selection rates and score gaps. Check the features for proxies, log the decisions, and keep a human review for borderline cases. Set a limit on the gap, and give candidates a way to ask for review.

## 143: What is a fairness problem in dynamic pricing?

Dynamic pricing can charge different prices to people in different areas or to people with a certain profile, which can act as a proxy for a protected group. The price difference may be legal in some cases and illegal in others, depending on the use and the rules. Test price distributions by group and area, and keep a documented reason for each pricing feature.

## 144: How do you handle a feedback loop in a recommendation system?

Track how the recommendations change the user's future behavior and the item exposure over time. Use an exploration policy or a holdout group that gets a random or diverse set of items, so the data is not only what the system chose. Simulate the loop before launch to see how the gaps grow.

## 145: What is the role of a fairness engineer in an organization?

A fairness engineer builds the tests, the metrics, the tools and the review process, and works with product, legal and affected groups. They do not own the final decisions, which belong to the accountable team and leadership. The role is most effective when the tests are part of the build and release process.

## 146: How do you measure whether a responsible AI program works?

Track outputs and outcomes: the share of systems with completed impact assessments, the number of fairness gates passed or failed, the time to fix a finding, and the number of incidents by severity. Also track whether the affected groups report better results from the review process. Use these measures to improve the program, and avoid turning them into targets that encourage gaming.

## 147: What should an AI management system (ISO/IEC 42001) include for responsible AI?

It should include an AI policy, defined roles, an inventory of AI systems, impact and risk assessments, controls for data and model lifecycle, documented monitoring, internal audits and a process for continual improvement. The controls for fairness, transparency and human oversight sit inside this system. An external certification audit checks that the process runs, not that a particular model is fair.

## 148: How would you respond when a regulator asks for evidence of bias testing?

Provide the documented protocol, the datasets, the metrics with sample sizes and uncertainty, the thresholds and their owners, and the results over time. Explain the known limits and the actions taken after each finding. Keep the evidence versioned so you can show what was true at a given date.

## 149: Design question: how would you build a bias testing pipeline for a multi-model LLM product?

Start with an inventory of the features, the models and the prompts, and map each to the groups and harms in scope. Build a shared test suite with counterfactual pairs, stratified benchmarks and a human review sample, and run it in CI for each prompt or model change. Store the results in a database with versions, alert on gaps over the limit and tie each finding to an owner. Re-run the suite on a schedule to catch drift, since model providers update their models.

## 150: Design question: how would you decide whether to launch an AI feature that is unfair to one group but accurate for most users?

Start by asking whether the feature is a sensitive use case and what the harm is for the affected group. Measure the gap with enough samples and check whether a fix, such as more data, a different model or a human review step, can reduce it. If the gap stays and the harm is serious, do not launch to all users. If it launches with limits, document the decision, add human review for the affected group, set a stop rule, and assign an owner who can act on monitoring alerts.
