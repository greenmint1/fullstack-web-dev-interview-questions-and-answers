# LLM Data Privacy and Regulation (GDPR, EU AI Act) Interview Questions and Answers

_Last updated: December 9, 2026_

150 questions about privacy and regulation for LLM apps, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers cover the GDPR and the EU AI Act as they stand in December 2026, including the Digital Omnibus on AI (Regulation (EU) 2026/1744, in force since 27 July 2026).

This is not legal advice. Read the official texts and talk to counsel or your DPO before you ship a feature that handles personal data in the EU.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is personal data under the GDPR?](#1-what-is-personal-data-under-the-gdpr)
- [2: What is the difference between a controller and a processor?](#2-what-is-the-difference-between-a-controller-and-a-processor)
- [3: What are the six lawful bases in GDPR Article 6?](#3-what-are-the-six-lawful-bases-in-gdpr-article-6)
- [4: What makes consent valid under the GDPR?](#4-what-makes-consent-valid-under-the-gdpr)
- [5: What are special category data?](#5-what-are-special-category-data)
- [6: What is data minimization?](#6-what-is-data-minimization)
- [7: What is purpose limitation?](#7-what-is-purpose-limitation)
- [8: What is storage limitation?](#8-what-is-storage-limitation)
- [9: What is a Data Protection Impact Assessment (DPIA)?](#9-what-is-a-data-protection-impact-assessment-dpia)
- [10: Which rights do people have under the GDPR?](#10-which-rights-do-people-have-under-the-gdpr)
- [11: What is the right to erasure?](#11-what-is-the-right-to-erasure)
- [12: What does the right of access cover?](#12-what-does-the-right-of-access-cover)
- [13: What is the difference between pseudonymization and anonymization?](#13-what-is-the-difference-between-pseudonymization-and-anonymization)
- [14: What is the EU AI Act?](#14-what-is-the-eu-ai-act)
- [15: How does the AI Act's risk-based approach work?](#15-how-does-the-ai-acts-risk-based-approach-work)
- [16: Which AI practices does the AI Act ban?](#16-which-ai-practices-does-the-ai-act-ban)
- [17: When did the bans in the AI Act start to apply?](#17-when-did-the-bans-in-the-ai-act-start-to-apply)
- [18: What is a general-purpose AI (GPAI) model?](#18-what-is-a-general-purpose-ai-gpai-model)
- [19: When did the GPAI rules start to apply?](#19-when-did-the-gpai-rules-start-to-apply)
- [20: What is the difference between a provider and a deployer?](#20-what-is-the-difference-between-a-provider-and-a-deployer)
- [21: What makes an AI system high-risk?](#21-what-makes-an-ai-system-high-risk)
- [22: When do the high-risk rules apply now?](#22-when-do-the-high-risk-rules-apply-now)
- [23: What is AI literacy under the AI Act?](#23-what-is-ai-literacy-under-the-ai-act)
- [24: What transparency duty applies to chatbots under the AI Act?](#24-what-transparency-duty-applies-to-chatbots-under-the-ai-act)
- [25: Does the GDPR apply to a company based outside the EU?](#25-does-the-gdpr-apply-to-a-company-based-outside-the-eu)
- [26: What is a legitimate interests assessment?](#26-what-is-a-legitimate-interests-assessment)
- [27: Can I train a model on user chat logs under the GDPR?](#27-can-i-train-a-model-on-user-chat-logs-under-the-gdpr)
- [28: What did the EDPB say about AI models in Opinion 28/2024?](#28-what-did-the-edpb-say-about-ai-models-in-opinion-282024)
- [29: What must a data processing agreement (DPA) contain?](#29-what-must-a-data-processing-agreement-dpa-contain)
- [30: What are sub-processors and why do they matter?](#30-what-are-sub-processors-and-why-do-they-matter)
- [31: What is a record of processing activities?](#31-what-is-a-record-of-processing-activities)
- [32: When must a company appoint a Data Protection Officer?](#32-when-must-a-company-appoint-a-data-protection-officer)
- [33: What does data protection by design and by default mean?](#33-what-does-data-protection-by-design-and-by-default-mean)
- [34: What counts as a personal data breach?](#34-what-counts-as-a-personal-data-breach)
- [35: How large can GDPR fines be?](#35-how-large-can-gdpr-fines-be)
- [36: What is an international data transfer?](#36-what-is-an-international-data-transfer)
- [37: What is an adequacy decision?](#37-what-is-an-adequacy-decision)
- [38: What is the EU-US Data Privacy Framework?](#38-what-is-the-eu-us-data-privacy-framework)
- [39: Is the EU-US Data Privacy Framework still in force?](#39-is-the-eu-us-data-privacy-framework-still-in-force)
- [40: What are Standard Contractual Clauses?](#40-what-are-standard-contractual-clauses)
- [41: What is a transfer impact assessment?](#41-what-is-a-transfer-impact-assessment)
- [42: Does EU data residency mean data never leaves the EU?](#42-does-eu-data-residency-mean-data-never-leaves-the-eu)
- [43: What is the automated decision rule in Article 22?](#43-what-is-the-automated-decision-rule-in-article-22)
- [44: What is the right to object?](#44-what-is-the-right-to-object)
- [45: What is the right to restriction of processing?](#45-what-is-the-right-to-restriction-of-processing)
- [46: What is the right to data portability?](#46-what-is-the-right-to-data-portability)
- [47: Do cookie rules apply to a chat widget?](#47-do-cookie-rules-apply-to-a-chat-widget)
- [48: What should a privacy notice say for an LLM feature?](#48-what-should-a-privacy-notice-say-for-an-llm-feature)
- [49: Are prompts and responses personal data?](#49-are-prompts-and-responses-personal-data)
- [50: Are LLM model weights personal data?](#50-are-llm-model-weights-personal-data)

### Moderate Questions (51-100)

- [51: How do you run a DPIA for an LLM feature in practice?](#51-how-do-you-run-a-dpia-for-an-llm-feature-in-practice)
- [52: What should a DPIA for a customer support chatbot cover?](#52-what-should-a-dpia-for-a-customer-support-chatbot-cover)
- [53: How do you redact personal data from a prompt before it is sent?](#53-how-do-you-redact-personal-data-from-a-prompt-before-it-is-sent)
- [54: Why is regex redaction not enough for names and addresses?](#54-why-is-regex-redaction-not-enough-for-names-and-addresses)
- [55: How do you store and check consent in a Node.js app?](#55-how-do-you-store-and-check-consent-in-a-nodejs-app)
- [56: How do you enforce a retention period for prompt logs?](#56-how-do-you-enforce-a-retention-period-for-prompt-logs)
- [57: How do you delete one user's data from a vector store and other stores?](#57-how-do-you-delete-one-users-data-from-a-vector-store-and-other-stores)
- [58: How do you write audit logs without storing personal data in them?](#58-how-do-you-write-audit-logs-without-storing-personal-data-in-them)
- [59: How do you enforce access control in a RAG system?](#59-how-do-you-enforce-access-control-in-a-rag-system)
- [60: What should you ask an LLM provider about data use before you sign?](#60-what-should-you-ask-an-llm-provider-about-data-use-before-you-sign)
- [61: How do you check that a US vendor is covered by the Data Privacy Framework?](#61-how-do-you-check-that-a-us-vendor-is-covered-by-the-data-privacy-framework)
- [62: When do you need SCCs instead of relying on the Data Privacy Framework?](#62-when-do-you-need-sccs-instead-of-relying-on-the-data-privacy-framework)
- [63: How do you handle a data subject access request when the data sits in LLM memory?](#63-how-do-you-handle-a-data-subject-access-request-when-the-data-sits-in-llm-memory)
- [64: How do you set retention for chat memory and summaries?](#64-how-do-you-set-retention-for-chat-memory-and-summaries)
- [65: Is an AI tool that screens job applicants a high-risk system?](#65-is-an-ai-tool-that-screens-job-applicants-a-high-risk-system)
- [66: Is an internal document summarizer a high-risk system?](#66-is-an-internal-document-summarizer-a-high-risk-system)
- [67: What duties does a deployer of a high-risk AI system have?](#67-what-duties-does-a-deployer-of-a-high-risk-ai-system-have)
- [68: What does the AI Act require for logs of high-risk systems?](#68-what-does-the-ai-act-require-for-logs-of-high-risk-systems)
- [69: What does human oversight mean in practice under Article 14?](#69-what-does-human-oversight-mean-in-practice-under-article-14)
- [70: What does conformity assessment mean for a high-risk system?](#70-what-does-conformity-assessment-mean-for-a-high-risk-system)
- [71: Does fine-tuning an open model make me a GPAI provider?](#71-does-fine-tuning-an-open-model-make-me-a-gpai-provider)
- [72: How must AI-generated content be labeled under Article 50?](#72-how-must-ai-generated-content-be-labeled-under-article-50)
- [73: What is a serious incident under the AI Act?](#73-what-is-a-serious-incident-under-the-ai-act)
- [74: What does the GDPR right to an explanation require?](#74-what-does-the-gdpr-right-to-an-explanation-require)
- [75: How do you apply data minimization to a prompt?](#75-how-do-you-apply-data-minimization-to-a-prompt)
- [76: What should you check before giving staff an LLM tool that reads their work data?](#76-what-should-you-check-before-giving-staff-an-llm-tool-that-reads-their-work-data)
- [77: How does the GDPR treat children's data in an LLM app?](#77-how-does-the-gdpr-treat-childrens-data-in-an-llm-app)
- [78: What should an LLM app do first after a suspected data leak through logs?](#78-what-should-an-llm-app-do-first-after-a-suspected-data-leak-through-logs)
- [79: Is a prompt injection that makes the bot reveal another user's data a breach?](#79-is-a-prompt-injection-that-makes-the-bot-reveal-another-users-data-a-breach)
- [80: What do you need before using customer data to fine-tune a model?](#80-what-do-you-need-before-using-customer-data-to-fine-tune-a-model)
- [81: Is synthetic data made from personal data still personal data?](#81-is-synthetic-data-made-from-personal-data-still-personal-data)
- [82: Who is the controller when an LLM app calls third-party tools or plugins?](#82-who-is-the-controller-when-an-llm-app-calls-third-party-tools-or-plugins)
- [83: How do you handle a multi-tenant SaaS app where each customer is a controller?](#83-how-do-you-handle-a-multi-tenant-saas-app-where-each-customer-is-a-controller)
- [84: What is shadow AI and how do you control it?](#84-what-is-shadow-ai-and-how-do-you-control-it)
- [85: How can an SDK or library leak prompts without you noticing?](#85-how-can-an-sdk-or-library-leak-prompts-without-you-noticing)
- [86: What does abuse monitoring retention mean for my data?](#86-what-does-abuse-monitoring-retention-mean-for-my-data)
- [87: How do you automate a data subject request workflow?](#87-how-do-you-automate-a-data-subject-request-workflow)
- [88: Can an LLM summarizer of support tickets trigger a transfer issue?](#88-can-an-llm-summarizer-of-support-tickets-trigger-a-transfer-issue)
- [89: What must change in your records when you add a new model?](#89-what-must-change-in-your-records-when-you-add-a-new-model)
- [90: How do you handle erasure when chats can be shared with other people?](#90-how-do-you-handle-erasure-when-chats-can-be-shared-with-other-people)
- [91: What must you tell users about decisions made by an AI system?](#91-what-must-you-tell-users-about-decisions-made-by-an-ai-system)
- [92: How do you record explicit consent for health data in a chatbot?](#92-how-do-you-record-explicit-consent-for-health-data-in-a-chatbot)
- [93: Can you analyze tone in call center recordings under the AI Act?](#93-can-you-analyze-tone-in-call-center-recordings-under-the-ai-act)
- [94: Can you train a model on public web pages?](#94-can-you-train-a-model-on-public-web-pages)
- [95: What is a training data summary for a GPAI model?](#95-what-is-a-training-data-summary-for-a-gpai-model)
- [96: What does a vendor due diligence checklist for an LLM provider include?](#96-what-does-a-vendor-due-diligence-checklist-for-an-llm-provider-include)
- [97: How do you limit what an LLM can reveal about a person from its training data?](#97-how-do-you-limit-what-an-llm-can-reveal-about-a-person-from-its-training-data)
- [98: What does a privacy-safe logging pattern look like for LLM calls?](#98-what-does-a-privacy-safe-logging-pattern-look-like-for-llm-calls)
- [99: What does the AI Act require for general-purpose model documentation?](#99-what-does-the-ai-act-require-for-general-purpose-model-documentation)
- [100: How would you write a privacy incident runbook for an LLM app?](#100-how-would-you-write-a-privacy-incident-runbook-for-an-llm-app)

### Advanced Questions (101-150)

- [101: How would you design a privacy-preserving LLM architecture from the start?](#101-how-would-you-design-a-privacy-preserving-llm-architecture-from-the-start)
- [102: What does differential privacy give you when training a model?](#102-what-does-differential-privacy-give-you-when-training-a-model)
- [103: Does federated learning keep personal data private?](#103-does-federated-learning-keep-personal-data-private)
- [104: What is machine unlearning, and how far can it be trusted for erasure?](#104-what-is-machine-unlearning-and-how-far-can-it-be-trusted-for-erasure)
- [105: What is a membership inference attack and how do you test for it?](#105-what-is-a-membership-inference-attack-and-how-do-you-test-for-it)
- [106: How do you test whether a model memorized secret strings from its training data?](#106-how-do-you-test-whether-a-model-memorized-secret-strings-from-its-training-data)
- [107: Why can deleting a record from the database still leave a privacy problem for a trained model?](#107-why-can-deleting-a-record-from-the-database-still-leave-a-privacy-problem-for-a-trained-model)
- [108: How do you maintain data lineage for a training pipeline with many sources?](#108-how-do-you-maintain-data-lineage-for-a-training-pipeline-with-many-sources)
- [109: How do you check whether a new purpose for existing data is compatible?](#109-how-do-you-check-whether-a-new-purpose-for-existing-data-is-compatible)
- [110: When are two companies joint controllers, and what must they agree?](#110-when-are-two-companies-joint-controllers-and-what-must-they-agree)
- [111: How does the one-stop-shop mechanism work for a company active in several EU countries?](#111-how-does-the-one-stop-shop-mechanism-work-for-a-company-active-in-several-eu-countries)
- [112: What have regulators done to LLM services so far?](#112-what-have-regulators-done-to-llm-services-so-far)
- [113: How do you test whether an LLM output is personal data about a person?](#113-how-do-you-test-whether-an-llm-output-is-personal-data-about-a-person)
- [114: How do you make erasure work for encrypted backups?](#114-how-do-you-make-erasure-work-for-encrypted-backups)
- [115: How do you resolve a conflict between a legal hold and an erasure request?](#115-how-do-you-resolve-a-conflict-between-a-legal-hold-and-an-erasure-request)
- [116: Should you use customer-managed keys for LLM logs?](#116-should-you-use-customer-managed-keys-for-llm-logs)
- [117: What do confidential computing and trusted execution environments protect in LLM inference?](#117-what-do-confidential-computing-and-trusted-execution-environments-protect-in-llm-inference)
- [118: What does a zero data retention agreement cover, and what does it leave out?](#118-what-does-a-zero-data-retention-agreement-cover-and-what-does-it-leave-out)
- [119: How do you choose a conformity assessment route for a high-risk system?](#119-how-do-you-choose-a-conformity-assessment-route-for-a-high-risk-system)
- [120: What should a post-market monitoring plan contain?](#120-what-should-a-post-market-monitoring-plan-contain)
- [121: How do the AI Act incident reports and the GDPR breach notice work together?](#121-how-do-the-ai-act-incident-reports-and-the-gdpr-breach-notice-work-together)
- [122: What does the Digital Omnibus change for small and mid-sized companies?](#122-what-does-the-digital-omnibus-change-for-small-and-mid-sized-companies)
- [123: Can the AI Act fine and a GDPR fine apply to the same event?](#123-can-the-ai-act-fine-and-a-gdpr-fine-apply-to-the-same-event)
- [124: The EU-US Data Privacy Framework is challenged and fails. What is your contingency plan?](#124-the-eu-us-data-privacy-framework-is-challenged-and-fails-what-is-your-contingency-plan)
- [125: How do a DPIA and a fundamental rights impact assessment (FRIA) fit together?](#125-how-do-a-dpia-and-a-fundamental-rights-impact-assessment-fria-fit-together)
- [126: How do you propagate a deletion request through a RAG pipeline?](#126-how-do-you-propagate-a-deletion-request-through-a-rag-pipeline)
- [127: How does an AI agent with tool access raise privacy questions?](#127-how-does-an-ai-agent-with-tool-access-raise-privacy-questions)
- [128: How do the AI Act and the Medical Device Regulation interact for a clinical summarizer?](#128-how-do-the-ai-act-and-the-medical-device-regulation-interact-for-a-clinical-summarizer)
- [129: How do you handle a dataset merged from two EU sources using pseudonymized keys?](#129-how-do-you-handle-a-dataset-merged-from-two-eu-sources-using-pseudonymized-keys)
- [130: Can you use the outputs of a commercial LLM API to train your own model?](#130-can-you-use-the-outputs-of-a-commercial-llm-api-to-train-your-own-model)
- [131: A user asks for the inferences the model made about them. Are those covered by the access right?](#131-a-user-asks-for-the-inferences-the-model-made-about-them-are-those-covered-by-the-access-right)
- [132: How do you balance explainability with trade secrets and privacy?](#132-how-do-you-balance-explainability-with-trade-secrets-and-privacy)
- [133: How do you run a privacy red team for an LLM product?](#133-how-do-you-run-a-privacy-red-team-for-an-llm-product)
- [134: Which privacy metrics should go into CI for an LLM feature?](#134-which-privacy-metrics-should-go-into-ci-for-an-llm-feature)
- [135: Can synthetic conversation datasets re-identify people?](#135-can-synthetic-conversation-datasets-re-identify-people)
- [136: Why might a deleted vector still exist on disk after you delete it?](#136-why-might-a-deleted-vector-still-exist-on-disk-after-you-delete-it)
- [137: How should an LLM app respond when it states a false fact about a real person?](#137-how-should-an-llm-app-respond-when-it-states-a-false-fact-about-a-real-person)
- [138: When is using an LLM on-premises not a transfer?](#138-when-is-using-an-llm-on-premises-not-a-transfer)
- [139: How do you keep logs usable as evidence in a regulator inquiry?](#139-how-do-you-keep-logs-usable-as-evidence-in-a-regulator-inquiry)
- [140: How do GDPR Article 25 and AI Act Article 10 overlap for training data?](#140-how-do-gdpr-article-25-and-ai-act-article-10-overlap-for-training-data)
- [141: What happens to personal data in a model when the provider is acquired or shuts down?](#141-what-happens-to-personal-data-in-a-model-when-the-provider-is-acquired-or-shuts-down)
- [142: Which privacy-enhancing techniques help with LLM inference, and where do they stop?](#142-which-privacy-enhancing-techniques-help-with-llm-inference-and-where-do-they-stop)
- [143: How do you verify that a sub-processor really deleted your data?](#143-how-do-you-verify-that-a-sub-processor-really-deleted-your-data)
- [144: A regulator asks for model documentation within 48 hours. What do you have ready?](#144-a-regulator-asks-for-model-documentation-within-48-hours-what-do-you-have-ready)
- [145: How do you keep memory separate between user sessions in an agent?](#145-how-do-you-keep-memory-separate-between-user-sessions-in-an-agent)
- [146: When national regulators disagree with EDPB guidance, what do you do?](#146-when-national-regulators-disagree-with-edpb-guidance-what-do-you-do)
- [147: How do you propagate consent withdrawal to derived artifacts like embeddings and fine-tuned models?](#147-how-do-you-propagate-consent-withdrawal-to-derived-artifacts-like-embeddings-and-fine-tuned-models)
- [148: How would you prepare a 90-day privacy and regulation program for a new LLM product?](#148-how-would-you-prepare-a-90-day-privacy-and-regulation-program-for-a-new-llm-product)
- [149: What should you do when a vendor tells you it has had a breach?](#149-what-should-you-do-when-a-vendor-tells-you-it-has-had-a-breach)
- [150: What is the most common mistake companies make on LLM privacy and regulation?](#150-what-is-the-most-common-mistake-companies-make-on-llm-privacy-and-regulation)

---

# Easy Questions (1-50)

## 1: What is personal data under the GDPR?

Personal data is any information about a person who is identified or can be identified. A name, an email address, an IP address, a device ID or a photo can all count. The test is whether someone can be singled out directly or indirectly, using the data alone or with other data the controller can reasonably get. Pseudonymized data is still personal data. Only data that is truly anonymous falls outside the GDPR.

## 2: What is the difference between a controller and a processor?

The controller decides why and how personal data is used. The processor handles the data on the controller's behalf and follows its instructions. If your app sends user messages to an LLM API, you are usually the controller for your users' data and the LLM provider is your processor or sub-processor. The roles depend on who actually makes the decisions, not on what the contract calls them.

## 3: What are the six lawful bases in GDPR Article 6?

They are consent, contract, legal obligation, vital interests, public task and legitimate interests. Every processing activity needs one of them, and you must pick it before you collect the data. Do not switch to a different basis later just because a new AI feature needs the data.

## 4: What makes consent valid under the GDPR?

Consent must be freely given, specific, informed and unambiguous, and it must come from a clear action such as ticking a box that is not pre-ticked. It must be as easy to withdraw as it was to give. Consent bundled into unrelated terms, or made a condition of using a service that does not need the data, is usually not freely given.

## 5: What are special category data?

Special category data (Article 9) includes health data, biometric data used to identify someone, genetic data, racial or ethnic origin, political opinions, religious or philosophical beliefs, trade union membership, and data about sex life or sexual orientation. Processing is banned by default unless one of the Article 9(2) exceptions applies, such as explicit consent. A health or mental wellness chatbot can collect this data without the team planning for it, so check every prompt flow.

## 6: What is data minimization?

Collect and keep only the data you need for the stated purpose. For an LLM feature, send the model only the fields it needs, not the whole user record. Trim the context window to what the task uses, and avoid logging full prompts when a shorter record would do.

## 7: What is purpose limitation?

Data collected for one purpose cannot be used for an incompatible purpose without a new legal basis and a compatibility check. For example, support tickets collected to answer customers cannot simply be used to train a marketing model. Write the purposes down for each data set so you can check new uses against them.

## 8: What is storage limitation?

Article 5(1)(e) says personal data should be kept no longer than needed. You need a retention period for each kind of data and a job that really deletes data when the period ends. For LLM apps this covers prompt logs, cached responses, embeddings, vector store entries and backups.

## 9: What is a Data Protection Impact Assessment (DPIA)?

A DPIA is required under Article 35 when processing is likely to be high risk, for example large-scale special category data, systematic monitoring, or profiling with legal or similar effects. It describes the processing, why it is needed, the risks and the measures that reduce them. If a DPIA shows a high risk that you cannot reduce, you must consult the supervisory authority before you start (Article 36).

## 10: Which rights do people have under the GDPR?

People have the right to be informed, to access their data, to have it corrected, to have it erased, to restrict its use, to receive a copy in a portable format, to object to certain processing, and not to be subject to some automated decisions. You must answer a request within one month, and you can extend that by two more months for complex cases if you tell the person why.

## 11: What is the right to erasure?

Under Article 17, a person can ask you to delete their data when, for example, it is no longer needed or they withdraw consent. There are exceptions, such as a legal obligation or a legal claim. For an LLM app, erasure reaches the database, logs, caches, embeddings and fine-tuning datasets. Whether a trained model must change is still debated, so document how you handle it.

## 12: What does the right of access cover?

Under Article 15, a person can ask for a copy of their personal data and for information about the purposes, recipients, retention period and sources. In an LLM app that means the prompts, responses and any derived data linked to that person, not only the profile table. Make sure your export can find data in logs and vector stores.

## 13: What is the difference between pseudonymization and anonymization?

Pseudonymization replaces direct identifiers with a token, but the mapping still exists, so the data is still personal data (Recital 26). Anonymization means no one can be re-identified using any means that is reasonably likely to be used, and then the GDPR no longer applies. Anonymizing free text is hard, because prompts often contain names, places and dates.

## 14: What is the EU AI Act?

The EU AI Act is Regulation (EU) 2024/1689, the first broad law that regulates AI across sectors. It entered into force on 1 August 2024 and applies in stages. It sets rules by risk level and by role, such as provider or deployer. It applies to companies that place AI systems on the EU market, and to anyone whose AI output is used in the EU.

## 15: How does the AI Act's risk-based approach work?

The Act has four tiers. Unacceptable risk practices are banned. High-risk systems face strict duties before and after they go to market. Limited-risk systems, such as chatbots, must meet transparency duties. Minimal-risk systems have no specific duties. A general chat assistant is usually limited risk, unless you use it in one of the high-risk areas.

## 16: Which AI practices does the AI Act ban?

Article 5 bans, among other things, social scoring that leads to unjustified or disproportionate treatment, manipulation that exploits vulnerabilities, untargeted scraping of facial images to build face databases, emotion recognition in workplaces and schools (with medical and safety exceptions), and biometric categorization that infers sensitive traits. It also restricts real-time remote biometric identification in public spaces for law enforcement, with narrow exceptions.

## 17: When did the bans in the AI Act start to apply?

The bans on prohibited practices and the AI literacy duty started on 2 February 2025. Fines for prohibited practices can reach EUR 35 million or 7% of worldwide annual turnover, whichever is higher. Companies that run an LLM feature in the EU should make sure none of their use cases fall into Article 5.

## 18: What is a general-purpose AI (GPAI) model?

A GPAI model is trained on large amounts of data, can perform many different tasks, and can be built into many downstream systems. Large language models are the main example. Under Article 53, GPAI providers must keep technical documentation, give information to downstream providers, follow a copyright policy and publish a summary of training content.

## 19: When did the GPAI rules start to apply?

The GPAI obligations started on 2 August 2025. Models placed on the market before that date have until 2 August 2027 to comply. The Commission's enforcement powers over GPAI providers start on 2 August 2026, so 2026 is the first year regulators can act against them.

## 20: What is the difference between a provider and a deployer?

A provider develops an AI system or GPAI model, or has one developed, and places it on the market or puts it into service under its own name. A deployer uses an AI system under its own authority in a professional setting. If you fine-tune a model or change it in a way that turns it into a new high-risk system, you may become a provider. The role decides which duties apply to you.

## 21: What makes an AI system high-risk?

Article 6 and Annex III list high-risk uses. They include biometrics, critical infrastructure, education and vocational training, employment (recruitment, screening, performance and task allocation), access to essential services such as credit scoring and insurance pricing, law enforcement, migration and border control, and the administration of justice. AI used as a safety component of a regulated product (Annex I) is also high-risk.

## 22: When do the high-risk rules apply now?

The original date was 2 August 2026, but the Digital Omnibus on AI moved it. Under the omnibus, stand-alone Annex III systems are covered from 2 December 2027, and high-risk AI embedded in regulated products (Annex I) from 2 August 2028. Parliament adopted the text on 16 June 2026, the Council approved it on 29 June 2026, it was published in the Official Journal on 24 July 2026, and it entered into force on 27 July 2026. Check the final text for the exact conditions.

## 23: What is AI literacy under the AI Act?

Article 4 requires providers and deployers to take measures so that their staff and others who operate or use AI systems on their behalf have a sufficient level of AI literacy. The duty has applied since 2 February 2025. Write a short internal policy, train the people who use the tools, and record it. Check the final omnibus text for any changes to how the article is worded.

## 24: What transparency duty applies to chatbots under the AI Act?

Article 50 says people must be told when they are interacting with an AI system, unless that is obvious from the context. This applies from 2 August 2026. The Act also requires deployers to disclose deepfakes, and providers to mark synthetic output in a machine-readable way. The omnibus sets transition timing for some of these marking rules, so check the current text.

## 25: Does the GDPR apply to a company based outside the EU?

Yes. Under Article 3(2), the GDPR applies when you offer goods or services to people in the EU, or monitor their behavior inside the EU. An LLM app with EU users is in scope even if its servers are in the US. Article 3(1) also applies when processing takes place in the context of an EU establishment.

## 26: What is a legitimate interests assessment?

A legitimate interests assessment (LIA) checks whether legitimate interests can be used as the lawful basis. It has three steps: the purpose is legitimate, the processing is necessary for it, and the rights and interests of the person do not override it. Write the LIA down before you start. Fraud detection and abuse prevention are common examples.

## 27: Can I train a model on user chat logs under the GDPR?

Only with a valid lawful basis, a clear privacy notice and a way for people to object or opt out. Consent is the simplest basis to defend. Legitimate interests can work, but only with a documented LIA and an easy opt-out, and regulators look closely at training on chat data. Data collected to run a chat service is not automatically free to use for training, because of purpose limitation.

## 28: What did the EDPB say about AI models in Opinion 28/2024?

The European Data Protection Board adopted Opinion 28/2024 in December 2024. It says a model trained on personal data is not automatically anonymous. Anonymity has to be assessed case by case, including whether personal data can be extracted from the model or inferred through membership inference. It also says that unlawful processing during development can affect whether the model can be deployed lawfully.

## 29: What must a data processing agreement (DPA) contain?

Article 28 requires a contract between the controller and each processor. It must cover the subject matter, duration, nature and purpose of the processing, the types of data and people, and the processor's duties. Those duties include confidentiality, security, using sub-processors only with approval, helping with data subject requests, deleting or returning data at the end, and allowing audits. Sign the DPA before the vendor receives any personal data.

## 30: What are sub-processors and why do they matter?

A sub-processor is a third party that a processor uses to handle personal data, such as the cloud host under an LLM API. The controller must authorize them, either in general or for each one, and the processor must tell the controller about changes. Keep a current list of sub-processors, because a new one can change where data goes and which transfer rules apply.

## 31: What is a record of processing activities?

Article 30 requires a register of processing. It lists the purposes, the categories of data and people, the recipients, transfers, retention periods and security measures. Most organizations with 250 or more employees must keep one, and smaller ones must keep one when processing is not occasional or includes special category data. For an LLM feature, list prompts, logs, embeddings and each vendor.

## 32: When must a company appoint a Data Protection Officer?

Article 37 requires a DPO for public authorities, for organizations whose core activities involve large-scale regular and systematic monitoring of people, and for large-scale processing of special category data. The DPO reports to top management, advises on DPIAs and is the contact for the regulator. Many small companies do not need one, but they still need someone who owns privacy decisions.

## 33: What does data protection by design and by default mean?

Article 25 says you must build privacy into systems from the start, and the default settings should use the least data needed. For an LLM app, this means redacting personal data before the prompt is sent, keeping retention short by default, and turning prompt logging off unless someone switches it on for a reason.

## 34: What counts as a personal data breach?

A breach is a security incident that leads to accidental or unlawful destruction, loss, alteration, or unauthorized disclosure of or access to personal data. Under Article 33, you must notify the supervisory authority within 72 hours of becoming aware of it, unless the breach is unlikely to risk people's rights. Under Article 34, you must also tell the affected people when the risk is high.

## 35: How large can GDPR fines be?

There are two tiers. Some infringements can lead to fines of up to EUR 10 million or 2% of worldwide annual turnover, whichever is higher. The most serious ones, such as breaking the basic principles, the lawful basis rules, data subject rights or transfer rules, can reach EUR 20 million or 4% of worldwide annual turnover, whichever is higher. Regulators also can order you to stop processing.

## 36: What is an international data transfer?

A transfer happens when personal data leaves the EEA or can be accessed from outside it. Chapter V of the GDPR allows transfers to countries with an adequacy decision, or with appropriate safeguards such as Standard Contractual Clauses, or in narrow cases under derogations. Calling a US-hosted LLM API from an EU app is a transfer, and so is remote support access from another country.

## 37: What is an adequacy decision?

An adequacy decision is a Commission finding that a country or framework gives personal data protection that is essentially equivalent to the EU's. Examples include the UK, Japan, Switzerland and the EU-US Data Privacy Framework for certified US organizations. Transfers covered by an adequacy decision do not need extra transfer tools.

## 38: What is the EU-US Data Privacy Framework?

The Commission adopted the EU-US Data Privacy Framework adequacy decision on 10 July 2023. It covers transfers to US organizations that have self-certified under the framework and appear on the official list. It does not cover every US company. Before you rely on it, check that the specific vendor is certified and that the certification covers the data you send.

## 39: Is the EU-US Data Privacy Framework still in force?

As of December 2026, yes. The General Court dismissed the Latombe challenge (case T-553/23) on 3 September 2025. An appeal was lodged with the Court of Justice (case C-703/25 P) and is still pending. The framework stays in force while the appeal runs, but the risk is real. Keep a fallback such as SCCs and a transfer impact assessment, and check for any ruling before you rely on it.

## 40: What are Standard Contractual Clauses?

Standard Contractual Clauses (SCCs) are model contract terms approved by the European Commission for transfers to countries without an adequacy decision. The 2021 set has modules for different roles, such as controller to processor. You pick the right module, sign the clauses and attach them to your DPA. SCCs alone are not enough, because you also need to check the local law of the destination.

## 41: What is a transfer impact assessment?

A transfer impact assessment (TIA) is done after you choose SCCs or another safeguard. It checks whether the law of the destination country lets public authorities access the data in ways that go beyond what EU law allows. If it does, you must add supplementary measures, such as encryption with keys you control. Write the assessment down and review it when the law or vendor changes.

## 42: Does EU data residency mean data never leaves the EU?

No. Data residency usually describes where data is stored at rest. Support staff, telemetry, abuse monitoring or a sub-processor may still access the data from another country, and that access is a transfer. Ask the vendor for the full data flow, including logs, backups and support access.

## 43: What is the automated decision rule in Article 22?

Under Article 22, a person has the right not to be subject to a decision based only on automated processing when it has legal or similarly significant effects. There are exceptions for contracts, laws and explicit consent, but they come with safeguards: a right to human intervention, to express a view and to contest the decision. This matters for LLM systems that screen job applicants or decide on credit.

## 44: What is the right to object?

Under Article 21, people can object to processing based on legitimate interests or public task. They can always object to direct marketing, and that objection is absolute. You must stop unless you can show compelling legitimate grounds. Build a suppression flag and check it in every pipeline, including training jobs and analytics exports.

## 45: What is the right to restriction of processing?

Under Article 18, a person can ask you to keep their data but stop using it, for example while an accuracy dispute is being checked. For an LLM system, mark the record as restricted so that retrieval, training and analytics skip it, while the data itself stays in place.

## 46: What is the right to data portability?

Under Article 20, people can receive the personal data they gave you, in a structured, commonly used and machine-readable format, and can ask you to send it to another controller. It applies when the processing is based on consent or contract and is carried out by automated means. A chat history export in JSON is a common way to meet it.

## 47: Do cookie rules apply to a chat widget?

Yes. The ePrivacy Directive, Article 5(3), requires consent before you store or read information on a user's device, unless the storage is strictly necessary for the service they asked for. A chat widget that sets cookies or local storage for analytics or advertising needs consent. These rules sit next to the GDPR, and a regulator can enforce both.

## 48: What should a privacy notice say for an LLM feature?

Articles 13 and 14 require you to say who the controller is, what you do with the data, your lawful basis, who receives it, any transfers, how long you keep it, and the person's rights. For an LLM feature, also say which AI providers see the prompts, whether prompts are used for training, whether the feature makes automated decisions, and how long logs are kept.

## 49: Are prompts and responses personal data?

Often, yes. A prompt that contains a name, an email address or a health detail is personal data. A response that names a person or infers a trait about them is personal data too. Treat logs, caches and stored responses as personal data unless you have a documented reason to think they are not.

## 50: Are LLM model weights personal data?

This is debated, and the answer depends on the facts. EDPB Opinion 28/2024 says a model trained on personal data is not automatically anonymous, and that personal data can sometimes be extracted from it. Assess each model with tests for memorization, extraction resistance and membership inference. Do not assume the weights are safe just because they are numbers.

# Moderate Questions (51-100)

## 51: How do you run a DPIA for an LLM feature in practice?

Start before any code ships. Write down what data goes into the prompt, what comes back, which vendors see it, how long it is kept, and who can read the logs. Then list the risks to people (leaks, wrong answers about them, unfair decisions, loss of control) and the controls that reduce each one. Get sign-off from the DPO and the product owner, and review the DPIA when the model, vendor or data changes.

## 52: What should a DPIA for a customer support chatbot cover?

It should cover the purposes, such as answering questions and routing tickets, and the lawful basis, usually contract or legitimate interests. It should list the data the bot sees, including free text where customers often write card numbers or health details. It should also cover retention of transcripts, the AI providers involved, transfers, handoff to human agents, and how the bot tells people it is an AI system.

## 53: How do you redact personal data from a prompt before it is sent?

Run a redaction step in your own server before the call to the model. Replace matches with typed placeholders, and keep the mapping only if you need to restore the text later, stored separately and encrypted. Here is a simple version with patterns for emails, phone numbers and card-like numbers:

```js
const PATTERNS = [
  { type: "email", regex: /[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}/g },
  { type: "phone", regex: /\+?\d[\d\s().-]{7,}\d/g },
  { type: "card", regex: /\b(?:\d[ -]?){13,16}\b/g },
];

function redactPII(text) {
  const found = {};
  let redacted = text;
  for (const { type, regex } of PATTERNS) {
    redacted = redacted.replace(regex, () => {
      found[type] = (found[type] || 0) + 1;
      return `[${type.toUpperCase()}_REDACTED]`;
    });
  }
  return { text: redacted, found };
}

const { text } = redactPII(
  "Email me at jane@example.com or call +44 20 7946 0958",
);
// "Email me at [EMAIL_REDACTED] or call [PHONE_REDACTED]"
```

## 54: Why is regex redaction not enough for names and addresses?

Regex finds structured data such as emails and card numbers, but names, street addresses and health details are free text with no fixed shape. You need a named entity recognition model or a dedicated PII detector for those, and even then recall is below 100%. Add a rule that blocks or flags prompts from high-risk features, and test the redactor on real sample data from your own product.

## 55: How do you store and check consent in a Node.js app?

Store consent as an append-only log. Each row holds the user, the purpose, whether it was granted, the policy version and the time. Never overwrite a row, and check the latest row for the purpose before you use the data. Here is a small check that also requires the current policy version:

```js
const CURRENT_POLICY_VERSION = "2026-11-01";

function hasConsent(records, userId, purpose) {
  const latest = records
    .filter((r) => r.userId === userId && r.purpose === purpose)
    .sort((a, b) => b.at - a.at)[0];

  return (
    latest?.granted === true && latest.policyVersion === CURRENT_POLICY_VERSION
  );
}
```

## 56: How do you enforce a retention period for prompt logs?

Run a scheduled job that deletes rows older than the retention period, and log how many rows it removed. Do not rely on someone remembering to do it. Keep the period in one config value so that legal and product can read it.

```js
const PROMPT_LOG_RETENTION_MS = 30 * 24 * 60 * 60 * 1000;

async function purgeExpiredPromptLogs(db, now = Date.now()) {
  const cutoff = new Date(now - PROMPT_LOG_RETENTION_MS);
  const result = await db.query(
    "DELETE FROM prompt_logs WHERE created_at < $1",
    [cutoff],
  );
  return result.rowCount;
}
```

## 57: How do you delete one user's data from a vector store and other stores?

Keep a user ID in the metadata of every embedding, and build one erasure function that runs through every store where that user's data may live. Each step should be a checked, logged action. Here is the shape of it. The helper objects are your own wrappers around each store:

```js
async function eraseUser(userId, stores) {
  const steps = [
    ["vectors", () => stores.vectors.deleteWhere({ userId })],
    ["promptLogs", () => stores.promptLogs.deleteWhere({ userId })],
    ["cache", () => stores.cache.deleteWhere({ userId })],
    ["fineTuneQueue", () => stores.fineTuneQueue.removeUser(userId)],
  ];

  const report = {};
  for (const [name, run] of steps) {
    report[name] = await run();
  }
  return report;
}
```

Also record a deletion ticket, and check backups against your retention policy.

## 58: How do you write audit logs without storing personal data in them?

Log what happened, who did it and when, but not the raw content. Replace the user ID with a keyed hash, so the log can be linked to a person by the team holding the key, but is not readable by someone who only has the log. Never put prompts or responses into the audit log.

```js
import { createHmac } from "node:crypto";

const AUDIT_KEY = process.env.AUDIT_HMAC_KEY;

function pseudonymId(userId) {
  return createHmac("sha256", AUDIT_KEY).update(userId).digest("hex");
}

function auditEvent(userId, action, details) {
  return {
    ts: new Date().toISOString(),
    actor: pseudonymId(userId),
    action,
    details, // only ids, counts and reasons, never prompt text
  };
}
```

## 59: How do you enforce access control in a RAG system?

Apply the user's permissions in the retrieval query, on the server, before the model sees any document. Never let the model choose the filter. If a document is not allowed for the user, it must not reach the prompt, even if it is semantically the best match. Test this with a user who should not see a document, and check that it never appears in the answer.

```js
function buildRetrievalFilter(user) {
  return {
    tenantId: user.tenantId,
    allowedGroups: { $in: user.groups },
  };
}

async function retrieve(index, query, user) {
  return index.search(query, { topK: 8, filter: buildRetrievalFilter(user) });
}
```

## 60: What should you ask an LLM provider about data use before you sign?

Ask whether prompts and outputs are used for training by default, and how to opt out. Ask how long they keep logs for abuse monitoring, where data is stored and processed, which sub-processors are involved, whether support staff can read content, and whether a zero data retention option is available for your plan. Get the answers in writing, and make them part of the DPA.

## 61: How do you check that a US vendor is covered by the Data Privacy Framework?

Look up the vendor on the official Data Privacy Framework list maintained by the US Department of Commerce. Check that the certification is active and that it covers HR or non-HR data, as needed. Save a dated screenshot or export in your vendor file. Repeat the check each year, because certifications can lapse.

## 62: When do you need SCCs instead of relying on the Data Privacy Framework?

Use SCCs when the vendor is not certified under the framework, when the certification does not cover your data type, or when you want a fallback in case the framework is struck down. Many teams sign both: the framework covers the transfer while it is valid, and the SCCs with a TIA apply if it is not. Keep both on file.

## 63: How do you handle a data subject access request when the data sits in LLM memory?

Treat conversation memory as personal data. Build an export that pulls stored memories, summaries and conversation history by user ID, then include them in the access response. Check what the memory summary says about the person, because it may be inferred data. Respond within one month, and log the request and the response date.

## 64: How do you set retention for chat memory and summaries?

Set a separate retention period for raw messages, summaries and long-term memory, because each one is a different kind of data. Let users clear their memory from the settings page, and make that action run the same erasure path as a deletion request. Default to short retention for raw messages and to explicit opt-in for long-term memory.

## 65: Is an AI tool that screens job applicants a high-risk system?

Usually yes. Annex III lists AI used to recruit or select people, especially to place targeted job ads, screen or filter applications, or evaluate candidates. Using an LLM to rank resumes falls into that group. If you are the deployer, you must follow the provider's instructions, keep human oversight, watch the system, keep logs, and inform workers and their representatives before you put it in use.

## 66: Is an internal document summarizer a high-risk system?

Usually not, if it does not decide anything in an Annex III area. It is more likely to be a limited-risk or minimal-risk system. But the answer depends on use. If the summaries are used to decide on a loan, a promotion or a benefit, the system falls into a high-risk area, even if the summarizer itself is simple. Check the use, not only the tool.

## 67: What duties does a deployer of a high-risk AI system have?

Article 26 requires deployers to use the system according to the provider's instructions, assign human oversight to people with the right training and authority, make sure the input data is relevant, and monitor operation. Deployers must keep the automatically generated logs for at least six months, and tell affected workers before using the system at work. Some public bodies and certain private deployers must also do a fundamental rights impact assessment under Article 27.

## 68: What does the AI Act require for logs of high-risk systems?

Article 12 requires high-risk systems to allow automatic recording of events over their lifetime, so that the system can be traced. The logs should support identifying situations that create risk, post-market monitoring and the monitoring of deployers. Providers must keep the logs for the period set in the Act, and deployers must keep them for at least six months under Article 26.

## 69: What does human oversight mean in practice under Article 14?

The people overseeing the system must be able to understand what it can and cannot do, notice problems such as automation bias, interpret its output correctly, and decide not to use or override it. There must be a way to stop it. A review button that reviewers click through without reading the case does not meet the goal. Log the reviewer's decisions so you can show the oversight happened.

## 70: What does conformity assessment mean for a high-risk system?

Before a high-risk system goes on the EU market, the provider must check that it meets the requirements in Articles 9 to 15. It must prepare technical documentation (Annex IV), set up a quality management system, write an EU declaration of conformity, affix the CE marking and register the system in the EU database. Some systems need a notified body, while others can use the internal control route. Check Article 43 for the route that fits.

## 71: Does fine-tuning an open model make me a GPAI provider?

It can. The Commission's GPAI guidelines use a compute threshold as a rough marker: if the modification uses more than one third of the original model's training compute, the modifier is presumed to be a provider. Below that, you are usually a downstream modifier with narrower duties. Keep records of the compute and data you used, because you may have to show which side of the line you are on.

## 72: How must AI-generated content be labeled under Article 50?

Providers must mark synthetic audio, image, video and text output in a machine-readable way so it can be detected as artificially generated. Deployers must disclose deepfakes. For text published to inform the public on matters of public interest, deployers must disclose that it was AI-generated, unless a human reviewed it and holds editorial responsibility. Check the current omnibus text for the transition dates on marking.

## 73: What is a serious incident under the AI Act?

A serious incident is an event that leads to death or serious harm to health, serious and irreversible disruption of critical infrastructure, infringement of fundamental rights duties, or serious harm to property or the environment, caused or contributed to by an AI system. Providers must report these to the market surveillance authority within deadlines that depend on severity. Check Article 73 for the exact timing, and write an internal runbook before you need it.

## 74: What does the GDPR right to an explanation require?

It is not a general right to a full explanation of the model. Articles 13(2)(f), 14(2)(g) and 15(1)(h) require you to give meaningful information about the logic involved in automated decisions, along with the significance and the likely consequences for the person. Describe the factors the system uses and how they affect the outcome, without giving away trade secrets or exposing other people's data.

## 75: How do you apply data minimization to a prompt?

Send the model only the text and fields the task needs. Pull the field you need from the record, not the whole object. Here is a simple example that sends the ticket body and drops the customer record:

```js
function buildSummaryMessages(ticket) {
  return [
    {
      role: "system",
      content:
        "Summarize the customer issue in two sentences. Do not repeat names, emails or account numbers.",
    },
    { role: "user", content: ticket.body },
  ];
}
```

Measure what the model actually uses. If it never reads a field, do not send it.

## 76: What should you check before giving staff an LLM tool that reads their work data?

Check the lawful basis, and be careful, because employee consent is rarely freely given because of the power gap. Do a DPIA, since monitoring is a high-risk area. Tell staff what is recorded and why. In some countries works councils must be consulted before the tool is introduced. Limit the tool to the purpose it was approved for, and keep it out of performance decisions unless the AI Act and labor law rules are met.

## 77: How does the GDPR treat children's data in an LLM app?

Article 8 applies when you offer an information society service directly to a child and rely on consent. The age of digital consent is set by each member state, between 13 and 16. If your app can be used by younger users, use an age gate and get parental consent where needed, and do not use children's chats for training or profiling. Design the defaults for the youngest user who can sign up.

## 78: What should an LLM app do first after a suspected data leak through logs?

Contain it: restrict the log store, rotate any keys that may be exposed, and stop the leak path. Then find out what personal data was involved, how many people, and whether it was disclosed to anyone unauthorized. Decide the risk level within the 72-hour window and notify the supervisory authority if needed. Record every step in the incident file, including the decision not to notify if you make one.

## 79: Is a prompt injection that makes the bot reveal another user's data a breach?

If personal data was disclosed to someone who should not have it, it is a personal data breach, whatever the attack method was. Treat prompt injection as a security incident. Assess the risk, notify where required, and fix the cause, which is usually missing access control in retrieval or tools, not the prompt wording alone.

## 80: What do you need before using customer data to fine-tune a model?

You need a lawful basis for the new purpose, which is often consent, a contract term that allows it, or a documented legitimate interests assessment. The privacy notice must say the data is used for training. You must remove or redact personal data you do not need, keep the training set in an access-controlled store and set a deletion path for it. Check whether the vendor will train on your data and under which terms.

## 81: Is synthetic data made from personal data still personal data?

It can be. Synthetic data that is generated from real records can still allow a person to be singled out, or can leak details of real people in the source data. Test it: check for near copies of real records, run membership and attribute inference tests, and document the result. Treat it as personal data until the test shows otherwise.

## 82: Who is the controller when an LLM app calls third-party tools or plugins?

The controller is the company that decides to call the tool and why. Each tool that receives personal data is a processor or a separate controller, depending on what it does with the data. A search plugin that uses the data only to answer the request is a processor. A plugin that uses the data for its own product is a controller. Put each tool into your record of processing and sign the right contract.

## 83: How do you handle a multi-tenant SaaS app where each customer is a controller?

Each tenant is usually a controller for its own end users, and your company is the processor. Keep tenant data separate in storage, retrieval and logs. Do not let one tenant's data train a shared model unless the contract allows it. Give each tenant a clear way to export and delete its data, and make sure the DPA covers those duties.

## 84: What is shadow AI and how do you control it?

Shadow AI is staff using public chatbots or browser extensions with customer data, outside of approved tools. Control it with a clear acceptable use policy, a short list of approved tools with signed contracts, and technical controls such as blocking unapproved AI domains on managed devices or using data loss prevention rules. Offer a good approved tool, because a ban alone pushes people to hide their use.

## 85: How can an SDK or library leak prompts without you noticing?

Some SDKs send telemetry, crash reports or debug traces that include request bodies. Check the default settings and the documentation for what is sent and when. Turn off telemetry where you can, scrub payloads in your error handler, and test the traffic with a proxy in a staging environment. Re-check after each upgrade.

## 86: What does abuse monitoring retention mean for my data?

Many LLM providers keep prompts and outputs for a period to detect misuse, even when they say they do not train on them. That period is a retention and transfer question, not only a training question. Read the vendor's data policy, ask whether a zero data retention option is available, and record the period in your record of processing and your privacy notice.

## 87: How do you automate a data subject request workflow?

Route each request into a ticket with a deadline, verify the identity of the requester, and run a fixed set of export or erasure steps from one place. Keep the audit trail of what was done. Automate the steps that are the same every time, and keep a human check for anything that changes the outcome, such as refusing a request.

## 88: Can an LLM summarizer of support tickets trigger a transfer issue?

Yes. If the vendor is outside the EEA, or its support team can view the content from another country, the summarizer causes a transfer. Check the vendor's data location, sub-processors and access controls, and make sure you have a DPF certification, SCCs or another safeguard in place before the first ticket is sent.

## 89: What must change in your records when you add a new model?

Add the new model and the vendor to the record of processing, with the purposes, data types, recipients, transfers and retention. Update the DPIA if the risk changed, the privacy notice, the DPA and sub-processor list, and the retention jobs. Check the AI Act role too: using a model as is makes you a deployer, while changing it heavily may make you a provider.

## 90: How do you handle erasure when chats can be shared with other people?

A shared chat is a copy in another person's account. You need a policy: deleting the original can remove the share link, but the recipient may already have saved a copy. Tell the requester what can and cannot be removed, and remove the share link and cached previews. Do not promise that a copy held by another user will disappear.

## 91: What must you tell users about decisions made by an AI system?

Under Articles 13(2)(f) and 14(2)(g), you must say when automated decisions are made, including profiling, and give meaningful information about the logic and consequences. Tell users how to request human review and how to contest the result. Put the notice in the flow where the decision is shown, not only in a long policy page.

## 92: How do you record explicit consent for health data in a chatbot?

Store a consent record with the exact text shown, the version of the text, the time, the method (such as a checkbox that was not pre-ticked), and the purpose. Show it again when the text changes. Here is a check that refuses health processing when there is no matching record:

```js
function canProcessHealthData(consents, userId, textVersion) {
  return consents.some(
    (c) =>
      c.userId === userId &&
      c.purpose === "health-chat" &&
      c.granted === true &&
      c.textVersion === textVersion,
  );
}
```

## 93: Can you analyze tone in call center recordings under the AI Act?

Be careful. Article 5 bans emotion recognition systems in the workplace, with exceptions for medical or safety reasons. Sentiment analysis of voice that infers how an agent or customer feels can fall into that ban when used on workers. Analysis of the content of text, such as a sentiment label on a transcript, is different. Get legal review before you build anything that reads emotion from voice or face.

## 94: Can you train a model on public web pages?

The EU copyright rules for text and data mining (Directive (EU) 2019/790, Article 4) allow mining with an exception, but rights holders can opt out in a machine-readable way. Personal data on public pages is still personal data under the GDPR, so you need a lawful basis and a notice route. GPAI providers must have a copyright policy that respects these opt-outs. Filter out sites that opt out, and keep the record of what was collected.

## 95: What is a training data summary for a GPAI model?

Article 53(1)(d) requires GPAI providers to publish a sufficiently detailed summary of the content used for training, using the template the Commission published. The summary should describe the main data sources and the types of content, without listing every file. If you build on a GPAI model as a deployer, ask the provider for its summary and its documentation for downstream users.

## 96: What does a vendor due diligence checklist for an LLM provider include?

Cover the data flow, the DPA and sub-processors, the transfer mechanism (DPF, SCCs or TIA), the retention and abuse monitoring periods, training use, security certifications such as ISO 27001 or SOC 2 reports, breach notification time, support access, deletion and export tools, and the AI Act role and documentation they provide. Repeat the review when the vendor changes its terms.

## 97: How do you limit what an LLM can reveal about a person from its training data?

Remove personal data you do not need before training, filter or deduplicate records that contain identifiers, and test the model for memorization with known strings from the training set. Add output filters for patterns such as emails and IDs, and restrict tool access so the model cannot fetch records it should not see. These are mitigations, not guarantees, so record the residual risk.

## 98: What does a privacy-safe logging pattern look like for LLM calls?

Log the request ID, the model name, token counts, latency, the pseudonymous user ID and the outcome. Store the prompt and response only when a feature needs them, for a short time, with encryption at rest and tight access control. Mark each log record with its retention date, so the purge job can find it.

## 99: What does the AI Act require for general-purpose model documentation?

Article 53 requires providers to keep technical documentation about the model, including training and testing processes and evaluation results, and to give enough information to downstream providers to meet their own duties. Annex XI and XII set out the detail. Providers of models with systemic risk have extra duties, including model evaluation, risk assessment and incident reporting.

## 100: How would you write a privacy incident runbook for an LLM app?

List the roles (incident lead, DPO, engineering, legal, communications), the first 24 hours actions (contain, preserve evidence, scope), the decision points for notifying the supervisory authority within 72 hours and for notifying people, the vendor contacts, the template for notices, and the post-incident review. Test the runbook once a year with a tabletop exercise, and update the contacts and the vendor list each time.

# Advanced Questions (101-150)

## 101: How would you design a privacy-preserving LLM architecture from the start?

Work in layers. Redact or pseudonymize data at the edge, before any prompt is built. Send only the fields each task needs. Enforce tenant and user permissions in retrieval and tool calls on the server. Encrypt stored prompts and logs with keys you control, and keep retention short by default. Log events with pseudonymous IDs, and put a purge job and an erasure path behind every store. Each layer is a separate control, so one failure does not expose everything.

## 102: What does differential privacy give you when training a model?

Differential privacy adds calibrated noise during training (often through DP-SGD) so that the presence or absence of any one person's record changes the output only by a bounded amount. It gives a formal privacy budget, usually written as epsilon. The cost is lower accuracy, and a small epsilon can hurt quality on rare cases. It does not protect against leaks of the data that goes into the prompt at inference time, so it is one control among several.

## 103: Does federated learning keep personal data private?

Not by itself. Data stays on the devices, but model updates can leak information about the data. Gradient inversion attacks can reconstruct training examples from updates in some settings. Combine federated learning with secure aggregation and differential privacy, and test the update leakage. Treat it as data minimization and reduced exposure, not as anonymization.

## 104: What is machine unlearning, and how far can it be trusted for erasure?

Machine unlearning tries to remove the effect of specific training records from a model without full retraining. Exact methods retrain on shards from which the records were removed. Approximate methods adjust the weights, but there are no strong standards yet for proving that a record is gone. For an erasure request, the practical options are to remove the data from future training sets, retrain on a cycle, or use retrieval so the model does not depend on the data. Document the choice and the residual risk.

## 105: What is a membership inference attack and how do you test for it?

A membership inference attack tries to decide whether a given record was in the training set, by looking at how confident the model is on it or how its loss compares with other records. To test, build a set of known training and non-training examples, run an attack classifier, and measure the accuracy. An accuracy close to 50% is a good sign. Run the test before each release of a fine-tuned model, and record the result in the DPIA.

## 106: How do you test whether a model memorized secret strings from its training data?

Insert canary strings, such as made-up but unique emails and tokens, into a sample of the training data. After training, prompt the model with the start of each canary and check whether it completes the rest. Compare the rate with a baseline. This gives you a measurable memorization signal. Remove any canary that leaks in a real data set and retrain.

## 107: Why can deleting a record from the database still leave a privacy problem for a trained model?

The database delete removes the source, but the trained weights may still carry information from it. The regulator asks whether the person can still be singled out or their data can be extracted from the model. You need to argue the case with evidence: memorization tests, the training pipeline, the retraining plan and the retention period of the old model. Keep the evidence in the DPIA and explain the decision to the requester in plain language.

## 108: How do you maintain data lineage for a training pipeline with many sources?

Give every dataset a source ID, a lawful basis, a purpose, a retention date and a record of which training runs used it. Store the mapping in a catalog that the training job reads. When a person withdraws consent or asks for erasure, the catalog tells you which datasets and model versions are affected. Without lineage, erasure of training data is guesswork.

## 109: How do you check whether a new purpose for existing data is compatible?

Article 6(4) gives a set of factors. Check the link between the original and the new purpose, the context of collection and the relationship with the person, the nature of the data (especially special category data), the possible consequences for the person, and the safeguards you have in place, such as pseudonymization or encryption. Write the test down. If the new purpose is not compatible, you need a fresh lawful basis, which is often consent.

## 110: When are two companies joint controllers, and what must they agree?

Under Article 26, joint controllers decide the purposes and means together. Examples include a platform and a brand that both set the rules for a shared chatbot and share the data. They must set out in an arrangement who handles transparency, who answers rights requests, and who is the contact for data subjects. The essence of the arrangement must be made available to the person. A processor arrangement does not replace this when both parties make decisions.

## 111: How does the one-stop-shop mechanism work for a company active in several EU countries?

Under Article 56, if your main establishment is in one EU country, its data protection authority is the lead supervisory authority for cross-border processing. It coordinates with the others under Article 60. If you have no EU establishment, every authority where people are affected can act. Choosing your main establishment is a real decision, and it affects which regulator can reach you and how complaints are handled.

## 112: What have regulators done to LLM services so far?

The Italian data protection authority temporarily blocked ChatGPT in March 2023 over transparency, age checks and the lawful basis for training, and later took enforcement action against the provider. Other regulators opened inquiries into chatbots and into the accuracy of personal data in outputs. Expect questions about the lawful basis for training, the accuracy of outputs about people, transparency and age controls. Prepare evidence for each before a regulator asks.

## 113: How do you test whether an LLM output is personal data about a person?

Test with questions about known people and check whether the answer identifies them, reveals a non-public detail, or infers a trait. Look at the output, not only the input. Record the test set, the results and the fixes. This is the same kind of evidence you would show for the accuracy principle, and it helps you decide whether the output needs filtering.

## 114: How do you make erasure work for encrypted backups?

Use crypto-shredding. Give each user a data key, store it in a key table, and encrypt that user's records with it. Backups hold only ciphertext. To erase the person, delete the key. The data becomes unreadable everywhere, including in backups, without rewriting every backup file. Here is the core idea in Node.js:

```js
import { randomBytes, createCipheriv, createDecipheriv } from "node:crypto";

function encryptForUser(plaintext, userKey) {
  const iv = randomBytes(12);
  const cipher = createCipheriv("aes-256-gcm", userKey, iv);
  const data = Buffer.concat([
    cipher.update(plaintext, "utf8"),
    cipher.final(),
  ]);
  return { iv, tag: cipher.getAuthTag(), data };
}

function decryptForUser({ iv, tag, data }, userKey) {
  const decipher = createDecipheriv("aes-256-gcm", userKey, iv);
  decipher.setAuthTag(tag);
  return Buffer.concat([decipher.update(data), decipher.final()]).toString(
    "utf8",
  );
}
```

The key must be generated with `randomBytes(32)`, and the key table must be access-controlled and itself backed up with care.

## 115: How do you resolve a conflict between a legal hold and an erasure request?

A legal hold can require you to keep data for a dispute. Article 17(3) allows you to refuse erasure when data is needed to establish, exercise or defend legal claims. Limit the held data to what the dispute needs, restrict access, and tell the requester that you are keeping it and why. Once the hold ends, the normal deletion must run. Log the decision and the end date of the hold.

## 116: Should you use customer-managed keys for LLM logs?

For high-sensitivity data, yes. With customer-managed keys, you can revoke access by disabling or destroying the key, which supports erasure and incident response. The trade-off is operational work: key rotation, key policies and the risk of locking yourself out. Use separate keys per tenant or per data class where the business needs isolation, and test the recovery process before you rely on it.

## 117: What do confidential computing and trusted execution environments protect in LLM inference?

They protect data in use: the prompt and the weights are processed inside a hardware-isolated enclave, and the host operator cannot read the memory. This reduces the risk from the cloud operator and insiders. It does not protect against the application code that you write, against a misconfigured endpoint, or against the logs you keep outside the enclave. Ask the vendor for the attestation process and check what they actually log.

## 118: What does a zero data retention agreement cover, and what does it leave out?

It usually means the provider does not store prompts and outputs after the request is served, except for a short period for abuse monitoring or legal reasons. Read the exceptions carefully: some providers keep data for safety review, and some features (such as file storage, conversation history or fine-tuning) store data by design. Get the scope in the contract, and map each product feature you use to its retention behavior.

## 119: How do you choose a conformity assessment route for a high-risk system?

Article 43 gives two routes for most Annex III systems. The internal control route (Annex VI) lets the provider assess conformity itself. The notified body route (Annex VII) needs a third party, and it is required for some biometric systems. Check the exact route for your category, plan for the time it takes, and keep the technical documentation updated, because it is the evidence in either case.

## 120: What should a post-market monitoring plan contain?

Under Article 72, providers must set up a plan that collects and reviews data about the system's performance once it is on the market. The plan should describe the data sources, the metrics for accuracy and harm, the process for user complaints, the review cycle, and the triggers for corrective action. It should feed back into the risk management system and the technical documentation.

## 121: How do the AI Act incident reports and the GDPR breach notice work together?

They can both apply to the same event. A serious incident under the AI Act goes to the market surveillance authority with its own deadlines. A personal data breach under the GDPR goes to the data protection authority within 72 hours. The two processes need a shared incident record and a clear owner, so the facts you send to each regulator are consistent. Build one runbook with both checks.

## 122: What does the Digital Omnibus change for small and mid-sized companies?

The omnibus extends some of the simpler rules that were designed for SMEs to small mid-cap companies, and it reduces some documentation duties. Read the final text for the exact scope, because the details decide whether your company qualifies. Do not assume a simplification applies just because you are small.

## 123: Can the AI Act fine and a GDPR fine apply to the same event?

They can. The two regimes protect different interests, and each regulator decides its own penalty. Both fines can apply to the same conduct, and the principle that you should not be punished twice for the same act is argued case by case. Plan your compliance budget and your evidence for both, and keep the records of decisions that show you acted in good faith.

## 124: The EU-US Data Privacy Framework is challenged and fails. What is your contingency plan?

Prepare before it happens. Keep signed SCCs and a current TIA for each US vendor. Map which features depend on the framework and which data flows go to the US. Choose a vendor or region that can switch to an EU-hosted option or to SCCs without a rewrite. Test the switch in staging, and set a trigger for the switch, such as a court ruling or a regulator notice, so the team does not argue about it during an incident.

## 125: How do a DPIA and a fundamental rights impact assessment (FRIA) fit together?

A DPIA is required by the GDPR for high-risk processing of personal data. A FRIA is required by Article 27 of the AI Act for some deployers of high-risk systems, and it covers fundamental rights more widely. They overlap in the description of the system, the affected people and the risks. Run them together with one shared description, then separate the parts that only one of them covers. Keep both documents current.

## 126: How do you propagate a deletion request through a RAG pipeline?

Deletion must reach every copy: the source files, the parsed text, the chunks, the embeddings, the vector index, any keyword index, caches and the prompt logs. Use a stable document ID that links all of them, and record where each copy lives. Many vector indexes mark deleted vectors and only remove them at compaction, so check when the data is physically gone and whether your SLA allows for it. Verify with a test query that the content no longer comes back.

## 127: How does an AI agent with tool access raise privacy questions?

An agent can read and write personal data in several systems on behalf of a user. Each tool call needs a lawful basis and a purpose check, and the agent must not use data from one task in another without a reason. Scope the tokens to the user and the task, log each tool call with a pseudonymous ID, and ask for explicit user confirmation before actions with legal or significant effects. If an agent makes a decision that significantly affects a person, Article 22 applies.

## 128: How do the AI Act and the Medical Device Regulation interact for a clinical summarizer?

Medical devices under Regulation (EU) 2017/745 (MDR) and in vitro diagnostics under Regulation (EU) 2017/746 are in Annex I of the AI Act when the AI is a safety component or the product itself. Such systems are high-risk, and the AI Act requirements are integrated into the conformity assessment under the sector law. A summarizer that only formats a clinical note may not be a device, but a tool that suggests diagnoses or treatment usually is. Get a regulatory review of the intended purpose, because the claims in your marketing decide the classification.

## 129: How do you handle a dataset merged from two EU sources using pseudonymized keys?

Pseudonymized data is still personal data, so the merge is processing that needs a lawful basis for each source and a compatible purpose. Document who holds the key, because the party that holds it is the one that can re-identify people. Run a DPIA for the merged set, minimize the fields, and limit access. If one party never holds the key, its view of the data may be anonymous for it, but this must be assessed carefully and not assumed.

## 130: Can you use the outputs of a commercial LLM API to train your own model?

Check the provider's terms first, because many prohibit using outputs to build a competing model. Under the GDPR, outputs can contain personal data, so you need a lawful basis for the new use and a way to remove personal data from the training set. Filter out outputs that contain identifiers, and record what you used and under which terms.

## 131: A user asks for the inferences the model made about them. Are those covered by the access right?

Yes. The CJEU's SCHUFA judgment (C-634/21, December 2023) treated a score that a third party used to decide on a person as personal data covered by the access right. For an LLM, that includes stored profiles, memory summaries and labels that the system generated about the person. Export them in the access response, explain their source, and correct them if they are wrong.

## 132: How do you balance explainability with trade secrets and privacy?

Give people the factors that drove a decision and how they mattered, in plain language, and give them a way to contest it. You do not have to publish model weights or the full prompt. Avoid exposing other people's data in the explanation, and test the explanation with a sample of people to see if it is understood. Record what you disclosed and why.

## 133: How do you run a privacy red team for an LLM product?

Define the threats first: data extraction from prompts, cross-user leaks, memorization, prompt injection that exfiltrates data and over-collection in tool calls. Build test cases for each, with real-looking but fake personal data. Run them against each release, record the findings, and assign owners and deadlines for fixes. Include the results in the DPIA and the post-market plan.

## 134: Which privacy metrics should go into CI for an LLM feature?

Track the rate of PII that gets through the redactor on a labeled test set, the number of cross-tenant retrieval failures in a permissions test suite, the membership inference score for fine-tuned models, the share of logs past their retention date (which should be zero), and the number of erasure requests that completed within the SLA. Failing thresholds should block the release, the same as a failing unit test.

## 135: Can synthetic conversation datasets re-identify people?

They can, if they copy rare details from real conversations, such as a specific diagnosis plus a location and a date. Run a nearest-neighbor check against the source data, remove near matches, and generalize rare attributes. Then measure re-identification risk with an attack test. Do not treat synthetic data as safe by default.

## 136: Why might a deleted vector still exist on disk after you delete it?

Many approximate nearest neighbor indexes, such as HNSW-based ones, use tombstones or soft deletes. The vector is hidden from queries but stays in the storage files until a compaction or rebuild runs. Check the vendor's documentation for the exact behavior, schedule compaction, and include the purge time in your erasure SLA. A test that searches for the deleted content tells you only that it is hidden, not that it is gone.

## 137: How should an LLM app respond when it states a false fact about a real person?

The accuracy principle in Article 5(1)(d) and the rectification right in Article 16 apply. Treat it as a data subject request, and check what the model says in other sessions too. Correct the source data where you control it, add a block or filter for that person's false statements, and tell the person what you did. Privacy groups have complained to regulators about exactly this kind of hallucinated personal data, so keep records of each case.

## 138: When is using an LLM on-premises not a transfer?

When the model runs inside your own infrastructure in the EU, and no personal data goes to a party outside the EEA, there is no transfer to a third country. Check the whole chain, including updates, telemetry, license checks and support access, because any of those can send data out. An on-premises deployment still needs a DPIA, security controls and retention rules.

## 139: How do you keep logs usable as evidence in a regulator inquiry?

Keep an append-only log with timestamps, a hash chain or signed batches so that changes are detectable, and a clear record of who accessed the logs. Keep the retention rules, the purge events and the access records, so you can show what was kept and why. Restrict who can export, and document every export.

## 140: How do GDPR Article 25 and AI Act Article 10 overlap for training data?

Article 10 of the AI Act requires data governance for high-risk training, validation and testing data, including a review of the data sources and the gaps. Article 10(5) allows the processing of special category data for bias detection and correction, but only with strict conditions: the bias cannot be detected with other data, technical limits apply, the data is protected, and it is deleted after the bias is corrected. Article 25 asks for the same data to be minimized and protected by design.

## 141: What happens to personal data in a model when the provider is acquired or shuts down?

Your DPA should say what happens to the data on a change of ownership or shutdown. The processor must follow your instructions, so you can ask for return or deletion of the data at the end of the service under Article 28(3)(g). Check whether the contract lets the new owner take over the processing on the same terms, and whether it needs your approval. Keep an exit plan with a tested export of your logs, embeddings and fine-tuning data, so a shutdown does not leave personal data stranded at a vendor.

## 142: Which privacy-enhancing techniques help with LLM inference, and where do they stop?

Homomorphic encryption can compute on encrypted inputs, but it is far too slow for large models in most products today. Secure multi-party computation has similar cost limits. Confidential computing and private inference gateways reduce exposure to the host, while redaction and minimization reduce what is sent. Use the techniques that fit the threat, and be honest about the cost in latency and money.

## 143: How do you verify that a sub-processor really deleted your data?

Ask for a written deletion confirmation that names the systems and the dates, plus the certification reports that cover retention and deletion, such as a SOC 2 report or ISO 27001 certificate. Use your audit rights, or a sample test, where the contract allows it. Compare the vendor's answer with what the DPA promised. A verbal promise or a generic policy page is not evidence.

## 144: A regulator asks for model documentation within 48 hours. What do you have ready?

Keep an evidence pack that you update as you go: the record of processing entry, the DPIA and its review dates, the lawful basis and LIA, the DPA and sub-processor list, the transfer records, the retention settings, the memorization and membership test results, the model card and training data summary, the incident log and the list of data subject requests with their outcomes. Assign an owner to each item. A pack that exists only in one person's head fails the deadline.

## 145: How do you keep memory separate between user sessions in an agent?

Scope each memory store to a user and a tenant, and never load another user's memory into the prompt, even for a shared assistant. Use separate keys or namespaces, and test the isolation with two test accounts. When a session ends, decide whether its summary is kept, and apply the same retention and deletion rules as other personal data.

## 146: When national regulators disagree with EDPB guidance, what do you do?

Follow the stricter position for the markets where you operate, and record the reasoning. The EDPB opinions are not binding on every question, but a national authority that is the lead for your company will weigh them heavily. If your main establishment is in one country, engage that authority early, and document how you addressed the EDPB points in your DPIA.

## 147: How do you propagate consent withdrawal to derived artifacts like embeddings and fine-tuned models?

Tag each derived artifact with the source records and the consent version it depends on. When consent is withdrawn, the job removes the source rows, the embeddings that depend on them, the cache entries, and marks any fine-tuning dataset that contains them for exclusion from the next run. For a trained model, document the plan to retrain on a cycle or to show that the model no longer depends on the data.

## 148: How would you prepare a 90-day privacy and regulation program for a new LLM product?

In the first 30 days, map the data flows, pick the lawful basis for each purpose, sign the DPAs and check the DPF or SCC status for each vendor, and set the retention periods. In days 31 to 60, complete the DPIA, build redaction and access control, the erasure path and the audit logs, and draft the privacy notice and the AI disclosure. In days 61 to 90, run the red team and membership tests, train staff for AI literacy, write the incident runbook, and set the CI privacy checks. Review the plan monthly.

## 149: What should you do when a vendor tells you it has had a breach?

The processor must notify you without undue delay under Article 33(2), and your own 72-hour clock starts when you become aware of the breach, which can be when the vendor tells you. Ask the vendor for the facts: what data, which people, how many records, when it started, and what has been done. Decide your risk assessment and notify the supervisory authority if needed. Record the times of each step, because the regulator will check them.

## 150: What is the most common mistake companies make on LLM privacy and regulation?

The most common mistake is treating privacy as a policy document instead of a set of controls. Teams write a privacy notice and sign a DPA, but do not check what the prompts contain, where the logs go, how long they stay, or whether erasure reaches the vector store. A close second is assuming that an AI vendor's "EU region" or "no training" setting covers everything. Test the data flow end to end with fake personal data, and keep the evidence.
