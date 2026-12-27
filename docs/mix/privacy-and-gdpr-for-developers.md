# Privacy and GDPR for Developers Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers: 50 easy, 50 moderate and 50 advanced. It covers the EU GDPR, the EU-US Data Privacy Framework, California's CCPA and CPRA, and the privacy work developers do day to day, such as cookies, logs, deletion and analytics. The answers reflect the rules as of December 2026. The Digital Omnibus changes to the GDPR are still being negotiated, so check the current text before you rely on them.

Note: these answers are not legal advice. They explain the ideas developers usually need to know. For a real product, work with your legal or privacy team.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is personal data under GDPR?](#1-what-is-personal-data-under-gdpr)
- [2: What is special category data under GDPR?](#2-what-is-special-category-data-under-gdpr)
- [3: Does GDPR only apply to companies in the EU?](#3-does-gdpr-only-apply-to-companies-in-the-eu)
- [4: What is the difference between a controller and a processor?](#4-what-is-the-difference-between-a-controller-and-a-processor)
- [5: What is a lawful basis for processing?](#5-what-is-a-lawful-basis-for-processing)
- [6: What makes consent valid under GDPR?](#6-what-makes-consent-valid-under-gdpr)
- [7: What is legitimate interest?](#7-what-is-legitimate-interest)
- [8: What is data minimization?](#8-what-is-data-minimization)
- [9: What is purpose limitation?](#9-what-is-purpose-limitation)
- [10: What does storage limitation mean?](#10-what-does-storage-limitation-mean)
- [11: What are the principles of processing in GDPR Article 5?](#11-what-are-the-principles-of-processing-in-gdpr-article-5)
- [12: Who is a data subject?](#12-who-is-a-data-subject)
- [13: What are the main data subject rights?](#13-what-are-the-main-data-subject-rights)
- [14: What is the right of access?](#14-what-is-the-right-of-access)
- [15: What is the right to erasure?](#15-what-is-the-right-to-erasure)
- [16: What is the right to data portability?](#16-what-is-the-right-to-data-portability)
- [17: What is the right to object?](#17-what-is-the-right-to-object)
- [18: What is a privacy notice?](#18-what-is-a-privacy-notice)
- [19: What is the difference between essential and non-essential cookies?](#19-what-is-the-difference-between-essential-and-non-essential-cookies)
- [20: Why do websites need a cookie banner?](#20-why-do-websites-need-a-cookie-banner)
- [21: What is the ePrivacy Directive?](#21-what-is-the-eprivacy-directive)
- [22: What is pseudonymization?](#22-what-is-pseudonymization)
- [23: What is anonymization?](#23-what-is-anonymization)
- [24: What is a personal data breach?](#24-what-is-a-personal-data-breach)
- [25: How long do you have to report a breach?](#25-how-long-do-you-have-to-report-a-breach)
- [26: What is a Data Protection Officer?](#26-what-is-a-data-protection-officer)
- [27: What is a DPIA?](#27-what-is-a-dpia)
- [28: What is a Data Processing Agreement?](#28-what-is-a-data-processing-agreement)
- [29: What is privacy by design?](#29-what-is-privacy-by-design)
- [30: What is privacy by default?](#30-what-is-privacy-by-default)
- [31: Is an IP address personal data?](#31-is-an-ip-address-personal-data)
- [32: What is data retention?](#32-what-is-data-retention)
- [33: Why is logging personal data a risk?](#33-why-is-logging-personal-data-a-risk)
- [34: What is CCPA?](#34-what-is-ccpa)
- [35: What did CPRA change?](#35-what-did-cpra-change)
- [36: What is "selling" or "sharing" under CCPA?](#36-what-is-selling-or-sharing-under-ccpa)
- [37: What is Global Privacy Control?](#37-what-is-global-privacy-control)
- [38: What are the GDPR fines?](#38-what-are-the-gdpr-fines)
- [39: When can you use "legal obligation" as a lawful basis?](#39-when-can-you-use-legal-obligation-as-a-lawful-basis)
- [40: What is a Record of Processing Activities?](#40-what-is-a-record-of-processing-activities)
- [41: When can you rely on contract as a lawful basis?](#41-when-can-you-rely-on-contract-as-a-lawful-basis)
- [42: Are cookie IDs personal data?](#42-are-cookie-ids-personal-data)
- [43: What are analytics cookies, and do they need consent?](#43-what-are-analytics-cookies-and-do-they-need-consent)
- [44: What is data residency?](#44-what-is-data-residency)
- [45: What is the risk of putting personal data in URLs?](#45-what-is-the-risk-of-putting-personal-data-in-urls)
- [46: What is the "right to be informed" about data sources?](#46-what-is-the-right-to-be-informed-about-data-sources)
- [47: What is a supervisory authority?](#47-what-is-a-supervisory-authority)
- [48: What is the difference between GDPR and UK GDPR?](#48-what-is-the-difference-between-gdpr-and-uk-gdpr)
- [49: What is the purpose of a consent record?](#49-what-is-the-purpose-of-a-consent-record)
- [50: What is data minimization in a sign-up form?](#50-what-is-data-minimization-in-a-sign-up-form)

### Moderate Questions (51-100)

- [51: How do you build a GDPR-friendly cookie consent flow?](#51-how-do-you-build-a-gdpr-friendly-cookie-consent-flow)
- [52: What should a consent record contain?](#52-what-should-a-consent-record-contain)
- [53: How do you handle a data subject access request from start to finish?](#53-how-do-you-handle-a-data-subject-access-request-from-start-to-finish)
- [54: How do you verify identity before giving out personal data?](#54-how-do-you-verify-identity-before-giving-out-personal-data)
- [55: How do you implement account erasure in an Express app with PostgreSQL?](#55-how-do-you-implement-account-erasure-in-an-express-app-with-postgresql)
- [56: How do you handle erasure with third-party processors?](#56-how-do-you-handle-erasure-with-third-party-processors)
- [57: How do you build a data export for portability?](#57-how-do-you-build-a-data-export-for-portability)
- [58: How do you pseudonymize user IDs for analytics?](#58-how-do-you-pseudonymize-user-ids-for-analytics)
- [59: Why is hashing an email address not anonymization?](#59-why-is-hashing-an-email-address-not-anonymization)
- [60: How do you enforce retention periods in a database?](#60-how-do-you-enforce-retention-periods-in-a-database)
- [61: How do you reduce the amount of personal data a sign-up flow collects?](#61-how-do-you-reduce-the-amount-of-personal-data-a-sign-up-flow-collects)
- [62: How do you keep personal data out of logs in Node.js?](#62-how-do-you-keep-personal-data-out-of-logs-in-nodejs)
- [63: How do you stop personal data from reaching error tracking tools?](#63-how-do-you-stop-personal-data-from-reaching-error-tracking-tools)
- [64: What steps are in a DPIA?](#64-what-steps-are-in-a-dpia)
- [65: What must a Data Processing Agreement include?](#65-what-must-a-data-processing-agreement-include)
- [66: How do you assess a new processor before you sign with it?](#66-how-do-you-assess-a-new-processor-before-you-sign-with-it)
- [67: What are Standard Contractual Clauses?](#67-what-are-standard-contractual-clauses)
- [68: What is a transfer impact assessment?](#68-what-is-a-transfer-impact-assessment)
- [69: How do you handle a breach at a processor?](#69-how-do-you-handle-a-breach-at-a-processor)
- [70: What does a breach notification to the authority need to include?](#70-what-does-a-breach-notification-to-the-authority-need-to-include)
- [71: When must you tell the people affected by a breach?](#71-when-must-you-tell-the-people-affected-by-a-breach)
- [72: What is the difference between a controller and a joint controller?](#72-what-is-the-difference-between-a-controller-and-a-joint-controller)
- [73: How do you handle the age of children in a sign-up flow?](#73-how-do-you-handle-the-age-of-children-in-a-sign-up-flow)
- [74: How do you handle marketing emails under GDPR and ePrivacy?](#74-how-do-you-handle-marketing-emails-under-gdpr-and-eprivacy)
- [75: How do you add a "Do Not Sell or Share" option to a web app?](#75-how-do-you-add-a-do-not-sell-or-share-option-to-a-web-app)
- [76: How do you honor the GPC signal on the server?](#76-how-do-you-honor-the-gpc-signal-on-the-server)
- [77: What are the CCPA response deadlines?](#77-what-are-the-ccpa-response-deadlines)
- [78: How do you run analytics with less personal data?](#78-how-do-you-run-analytics-with-less-personal-data)
- [79: How do you mask IP addresses before storing them?](#79-how-do-you-mask-ip-addresses-before-storing-them)
- [80: How do you handle personal data in backups and replicas?](#80-how-do-you-handle-personal-data-in-backups-and-replicas)
- [81: How do you build a data map?](#81-how-do-you-build-a-data-map)
- [82: How do you handle third-party SDKs in a mobile app?](#82-how-do-you-handle-third-party-sdks-in-a-mobile-app)
- [83: How do you record the lawful basis for each purpose?](#83-how-do-you-record-the-lawful-basis-for-each-purpose)
- [84: How do you implement consent withdrawal?](#84-how-do-you-implement-consent-withdrawal)
- [85: How do you test privacy features?](#85-how-do-you-test-privacy-features)
- [86: How do you handle personal data in staging environments?](#86-how-do-you-handle-personal-data-in-staging-environments)
- [87: How do you handle a request for the list of recipients?](#87-how-do-you-handle-a-request-for-the-list-of-recipients)
- [88: How do you deal with a conflict between erasure and a legal hold?](#88-how-do-you-deal-with-a-conflict-between-erasure-and-a-legal-hold)
- [89: How do you handle a soft delete?](#89-how-do-you-handle-a-soft-delete)
- [90: How do you restrict processing for a user?](#90-how-do-you-restrict-processing-for-a-user)
- [91: How do you run a privacy review for a new feature?](#91-how-do-you-run-a-privacy-review-for-a-new-feature)
- [92: How do you keep personal data out of search indexes and caches?](#92-how-do-you-keep-personal-data-out-of-search-indexes-and-caches)
- [93: How do you handle data subject requests in logs?](#93-how-do-you-handle-data-subject-requests-in-logs)
- [94: How do you handle a complaint from a data subject?](#94-how-do-you-handle-a-complaint-from-a-data-subject)
- [95: How do you stop personal data leaking through page URLs in analytics?](#95-how-do-you-stop-personal-data-leaking-through-page-urls-in-analytics)
- [96: How do you encrypt sensitive fields in the database?](#96-how-do-you-encrypt-sensitive-fields-in-the-database)
- [97: How do you handle users in different countries with different laws?](#97-how-do-you-handle-users-in-different-countries-with-different-laws)
- [98: What is Google Consent Mode?](#98-what-is-google-consent-mode)
- [99: How do you keep a ROPA up to date in a team?](#99-how-do-you-keep-a-ropa-up-to-date-in-a-team)
- [100: How do you respond to a regulator's inquiry?](#100-how-do-you-respond-to-a-regulators-inquiry)

### Advanced Questions (101-150)

- [101: How does the EU-US Data Privacy Framework work?](#101-how-does-the-eu-us-data-privacy-framework-work)
- [102: What is the Latombe case, and what is the risk to the DPF?](#102-what-is-the-latombe-case-and-what-is-the-risk-to-the-dpf)
- [103: What was Schrems II, and why does it matter?](#103-what-was-schrems-ii-and-why-does-it-matter)
- [104: What transfer mechanisms does GDPR offer?](#104-what-transfer-mechanisms-does-gdpr-offer)
- [105: What extra measures can make a transfer safer?](#105-what-extra-measures-can-make-a-transfer-safer)
- [106: How do you erase data from encrypted backups?](#106-how-do-you-erase-data-from-encrypted-backups)
- [107: How do you handle erasure in an event-sourced system?](#107-how-do-you-handle-erasure-in-an-event-sourced-system)
- [108: How do you design for regional data residency?](#108-how-do-you-design-for-regional-data-residency)
- [109: What is differential privacy, and when would you use it?](#109-what-is-differential-privacy-and-when-would-you-use-it)
- [110: Why is true anonymization so hard?](#110-why-is-true-anonymization-so-hard)
- [111: How would you design a consent management system?](#111-how-would-you-design-a-consent-management-system)
- [112: How do you meet the one-month DSAR deadline during a spike in requests?](#112-how-do-you-meet-the-one-month-dsar-deadline-during-a-spike-in-requests)
- [113: How do you handle personal data in machine learning training?](#113-how-do-you-handle-personal-data-in-machine-learning-training)
- [114: What does GDPR Article 22 require for automated decisions?](#114-what-does-gdpr-article-22-require-for-automated-decisions)
- [115: How do you handle a breach that happens at a processor?](#115-how-do-you-handle-a-breach-that-happens-at-a-processor)
- [116: How do you build a breach response runbook?](#116-how-do-you-build-a-breach-response-runbook)
- [117: How do you notify the authority when you do not have all the facts?](#117-how-do-you-notify-the-authority-when-you-do-not-have-all-the-facts)
- [118: How does the one-stop-shop work?](#118-how-does-the-one-stop-shop-work)
- [119: How do GDPR fines work in practice?](#119-how-do-gdpr-fines-work-in-practice)
- [120: What privacy risks do session replay tools bring?](#120-what-privacy-risks-do-session-replay-tools-bring)
- [121: How do you design a privacy-friendly analytics pipeline?](#121-how-do-you-design-a-privacy-friendly-analytics-pipeline)
- [122: Does server-side tagging remove consent duties?](#122-does-server-side-tagging-remove-consent-duties)
- [123: How does CPRA sensitive personal information differ from GDPR special category data?](#123-how-does-cpra-sensitive-personal-information-differ-from-gdpr-special-category-data)
- [124: What is the CCPA private right of action for breaches?](#124-what-is-the-ccpa-private-right-of-action-for-breaches)
- [125: How does the Digital Omnibus affect ePrivacy and cookies?](#125-how-does-the-digital-omnibus-affect-eprivacy-and-cookies)
- [126: How do you handle a request to delete data that is in a data warehouse?](#126-how-do-you-handle-a-request-to-delete-data-that-is-in-a-data-warehouse)
- [127: How do you handle personal data in Kafka topics?](#127-how-do-you-handle-personal-data-in-kafka-topics)
- [128: How do you design an erasure pipeline that is reliable?](#128-how-do-you-design-an-erasure-pipeline-that-is-reliable)
- [129: Why is a plain hash of an ID a weak pseudonymization?](#129-why-is-a-plain-hash-of-an-id-a-weak-pseudonymization)
- [130: How do you handle a request from a person whose data appears in someone else's record?](#130-how-do-you-handle-a-request-from-a-person-whose-data-appears-in-someone-elses-record)
- [131: How do you handle a data transfer to a processor outside the EU?](#131-how-do-you-handle-a-data-transfer-to-a-processor-outside-the-eu)
- [132: What is the risk of a US processor receiving a government access request?](#132-what-is-the-risk-of-a-us-processor-receiving-a-government-access-request)
- [133: How do you handle CCPA service provider contracts?](#133-how-do-you-handle-ccpa-service-provider-contracts)
- [134: How do you deal with a "right to delete" request under CCPA when the data is needed for a transaction?](#134-how-do-you-deal-with-a-right-to-delete-request-under-ccpa-when-the-data-is-needed-for-a-transaction)
- [135: How does GDPR apply to AI chatbots that store chat history?](#135-how-does-gdpr-apply-to-ai-chatbots-that-store-chat-history)
- [136: What privacy issues come with embedding third-party maps or fonts?](#136-what-privacy-issues-come-with-embedding-third-party-maps-or-fonts)
- [137: How do you handle personal data in a file upload feature?](#137-how-do-you-handle-personal-data-in-a-file-upload-feature)
- [138: How do you protect personal data in a public API?](#138-how-do-you-protect-personal-data-in-a-public-api)
- [139: How do you write a privacy policy that stays accurate as the code changes?](#139-how-do-you-write-a-privacy-policy-that-stays-accurate-as-the-code-changes)
- [140: What is the role of a privacy champion in an engineering team?](#140-what-is-the-role-of-a-privacy-champion-in-an-engineering-team)
- [141: How do you measure privacy compliance over time?](#141-how-do-you-measure-privacy-compliance-over-time)
- [142: How do you automatically scan for personal data in code and logs?](#142-how-do-you-automatically-scan-for-personal-data-in-code-and-logs)
- [143: What is the right way to handle personal data in a Node.js CLI or batch job?](#143-what-is-the-right-way-to-handle-personal-data-in-a-nodejs-cli-or-batch-job)
- [144: How do you handle personal data in browser storage?](#144-how-do-you-handle-personal-data-in-browser-storage)
- [145: How do you design a retention policy that holds up in an audit?](#145-how-do-you-design-a-retention-policy-that-holds-up-in-an-audit)
- [146: How does privacy by design apply to API versioning?](#146-how-does-privacy-by-design-apply-to-api-versioning)
- [147: What does a privacy incident tabletop exercise cover?](#147-what-does-a-privacy-incident-tabletop-exercise-cover)
- [148: How do you handle consent and cookies for a single-page app?](#148-how-do-you-handle-consent-and-cookies-for-a-single-page-app)
- [149: How do you handle the privacy rules when you launch in a new country?](#149-how-do-you-handle-the-privacy-rules-when-you-launch-in-a-new-country)
- [150: How would you design a privacy program for a small startup that grows into a larger company?](#150-how-would-you-design-a-privacy-program-for-a-small-startup-that-grows-into-a-larger-company)

---

# Easy Questions (1-50)

## 1: What is personal data under GDPR?

Personal data is any information about an identified or identifiable person. A name, email address, phone number, IP address, device ID or cookie ID can all be personal data. The test is whether a person can be singled out, either directly or by combining the data with other data you have or could reasonably get.

## 2: What is special category data under GDPR?

Special category data is data that needs extra protection (Article 9). It includes health data, racial or ethnic origin, political opinions, religious or philosophical beliefs, trade union membership, genetic data, biometric data used to identify someone, and data about sex life or sexual orientation. You need one of the stricter conditions in Article 9 before you process it, on top of a normal lawful basis.

## 3: Does GDPR only apply to companies in the EU?

No. GDPR applies to organizations in the EU, and also to organizations outside the EU when they offer goods or services to people in the EU, or when they monitor the behavior of people in the EU. A US startup with EU customers can fall under GDPR even with no office in Europe. In that case, it usually needs an EU representative (Article 27).

## 4: What is the difference between a controller and a processor?

The controller decides why and how personal data is processed. The processor handles the data on the controller's behalf and follows its instructions. For example, your company is the controller for your customer list, and your email sending service is a processor. The roles are based on the facts of each activity, not on labels in a contract.

## 5: What is a lawful basis for processing?

A lawful basis is the legal reason you process personal data. GDPR Article 6 lists six: consent, contract, legal obligation, vital interests, public task and legitimate interests. You must pick one before you start processing, and you must tell people what it is. Each purpose can have a different basis.

## 6: What makes consent valid under GDPR?

Consent must be freely given, specific, informed and unambiguous. It must be a clear action, such as ticking an empty box or pressing a button. Pre-ticked boxes, silence and "by using this site you agree" are not valid consent. The person must also be able to withdraw consent as easily as they gave it.

## 7: What is legitimate interest?

Legitimate interest lets you process data when you have a real business reason and the processing does not outweigh the person's rights and expectations. You have to run a balancing test and write it down. Marketing to existing customers and fraud prevention are common examples. It is not a free pass, and it cannot be used for every purpose.

## 8: What is data minimization?

Data minimization means you collect only the personal data you need for a stated purpose. If a signup form does not need a birth date, do not ask for one. It is one of the core principles in Article 5. It also reduces your risk, because data you never collect cannot leak in a breach.

## 9: What is purpose limitation?

Purpose limitation means you collect data for specific, stated purposes and do not use it for something incompatible later. If users gave you their phone number for two-factor login, using it for marketing needs a separate basis and, usually, a new notice. Developers often break this rule by reusing a database field for a new feature without checking.

## 10: What does storage limitation mean?

Storage limitation means you keep personal data only as long as you need it for the purpose. You should set a retention period for each type of data and delete or anonymize it when the period ends. Keeping data "just in case" is a common compliance problem.

## 11: What are the principles of processing in GDPR Article 5?

The principles are lawfulness, fairness and transparency, purpose limitation, data minimization, accuracy, storage limitation, integrity and confidentiality (security), and accountability. Accountability means you must be able to show that you follow the other principles. In practice, that means documents, logs and tests, not just good intentions.

## 12: Who is a data subject?

A data subject is the identified or identifiable person the data is about. In a typical app, that is your user, but it can also be a visitor, an employee or a contact in a sales database. GDPR gives data subjects specific rights over their data.

## 13: What are the main data subject rights?

The main rights are the right to be informed, the right of access, the right to rectification, the right to erasure, the right to restrict processing, the right to data portability, the right to object, and rights related to automated decisions. The person can ask you to act on these rights, and you must respond within the time limits set by law.

## 14: What is the right of access?

The right of access (Article 15) lets a person ask whether you process their data and get a copy of it, plus details such as the purposes, recipients and retention periods. You normally have one month to respond. This request is often called a DSAR (data subject access request).

## 15: What is the right to erasure?

The right to erasure, also called the right to be forgotten, lets a person ask you to delete their personal data in certain cases. For example, the data is no longer needed for its purpose, or the person withdrew consent and there is no other basis. There are exceptions, such as legal obligations and legal claims.

## 16: What is the right to data portability?

Data portability (Article 20) lets a person get their data in a structured, commonly used, machine-readable format, such as JSON or CSV. They can also ask you to send it directly to another controller when that is technically possible. It applies to data the person provided and that you process by consent or contract, using automated means.

## 17: What is the right to object?

The right to object lets a person object to processing based on legitimate interests or public tasks. For direct marketing, the right is absolute. If someone objects to marketing, you must stop that processing. You should keep a suppression record so you do not contact them again by mistake.

## 18: What is a privacy notice?

A privacy notice tells people what data you collect, why, on what lawful basis, who receives it, how long you keep it, and what rights they have (Articles 13 and 14). It should be written in clear language. It is different from your internal records of processing, which are not public.

## 19: What is the difference between essential and non-essential cookies?

Essential cookies are strictly needed to deliver a service the user asked for, such as a login session or a shopping cart. Non-essential cookies include analytics, advertising and most social media tracking. In the EU, you need consent before you set non-essential cookies, under the ePrivacy Directive and GDPR.

## 20: Why do websites need a cookie banner?

Cookie banners are how you ask for consent before setting non-essential cookies or using similar tracking technology. The banner must offer a real choice, with reject as easy to click as accept. Nothing non-essential should run before the user chooses. Many regulators have fined sites for banners that hide the reject option.

## 21: What is the ePrivacy Directive?

The ePrivacy Directive (2002/58/EC, updated in 2009) covers privacy in electronic communications. Article 5(3) is the rule that stores or reads information on a user's device, including cookies, needs consent unless the action is strictly necessary. It works alongside GDPR. The EU has proposed replacing it with a new regulation, but that has not been adopted.

## 22: What is pseudonymization?

Pseudonymization replaces identifiers with a code, so the data cannot be linked to a person without extra information, which is stored separately. An example is replacing a user ID with a random token, and keeping the mapping table in a locked, separate system. Pseudonymized data is still personal data under GDPR.

## 23: What is anonymization?

Anonymization means processing personal data so that no person can be identified by any means reasonably likely to be used, now or later. If it can be reversed, it is not anonymous. Truly anonymous data is outside GDPR. In practice, true anonymization is hard, because combining datasets can often re-identify people.

## 24: What is a personal data breach?

A personal data breach is a security incident that leads to accidental or unlawful destruction, loss, alteration, unauthorized disclosure of, or access to personal data (Article 4(12)). A lost laptop with unencrypted customer data is a breach. So is a database misconfiguration that exposes emails to the public internet.

## 25: How long do you have to report a breach?

Under Article 33, you must report a breach to the supervisory authority without undue delay and, where feasible, within 72 hours after you become aware of it. If you cannot give all the details in 72 hours, you can report in phases. You do not have to report a breach that is unlikely to risk people's rights and freedoms, but you must still record it.

## 26: What is a Data Protection Officer?

A Data Protection Officer (DPO) is a person who advises the organization on GDPR and monitors compliance (Articles 37 to 39). You need a DPO if you are a public authority, if your core activities involve large-scale monitoring of people, or if you process special category data at large scale. The DPO must be independent and must not be told what to conclude.

## 27: What is a DPIA?

A Data Protection Impact Assessment (DPIA) is a risk assessment you do before processing that is likely to be high risk to people's rights (Article 35). It describes the processing, checks necessity and proportionality, lists the risks, and names the measures to reduce them. Large-scale profiling, large-scale special category data and public area monitoring usually need one.

## 28: What is a Data Processing Agreement?

A Data Processing Agreement (DPA) is the contract between a controller and a processor. Article 28 says it must cover the subject matter, duration, nature and purpose of the processing, the type of data and the people involved, and the controller's rights and the processor's duties. It must also say the processor only acts on documented instructions.

## 29: What is privacy by design?

Privacy by design means you think about privacy from the start of a project, not as a fix at the end. You build in data minimization, strong security, clear retention and user controls as part of the design. Article 25 makes this a legal duty for controllers, not just a good habit.

## 30: What is privacy by default?

Privacy by default means the strictest privacy settings are the default for a user. A profile should not be public unless the user chooses that. Optional data fields should be empty until the user fills them in. Article 25(2) requires this for each specific purpose.

## 31: Is an IP address personal data?

Usually yes. Recital 30 of GDPR says online identifiers such as IP addresses and cookie identifiers can be personal data. The Court of Justice of the EU has also said a dynamic IP address can be personal data when the website operator can identify the user with legal means. Treat IP addresses as personal data unless you have a clear reason not to.

## 32: What is data retention?

Data retention is how long you keep personal data and the rules for deleting it. Each data category should have a retention period tied to its purpose and any legal duty. Examples are keeping invoices for a set number of years for tax, and deleting inactive account data after a set time. Without a retention policy, data piles up and risk grows.

## 33: Why is logging personal data a risk?

Logs are often copied to many systems, kept for a long time and read by many people. If a log stores emails, tokens, card numbers or full request bodies, those values can leak in a breach or get exposed to staff who should not see them. Log only what you need, and redact personal fields before the log line is written.

## 34: What is CCPA?

The California Consumer Privacy Act (CCPA) is a California law that gives residents rights over their personal information, such as the right to know, delete and opt out of the sale of their data. It took effect in 2020. It applies to for-profit businesses that do business in California and meet certain thresholds, such as annual revenue or the volume of data they handle.

## 35: What did CPRA change?

The California Privacy Rights Act (CPRA) amended the CCPA. It took effect in 2023. It added a right to correct inaccurate data, a right to limit the use of sensitive personal information, and rules on sharing data for cross-context behavioral advertising. It also created the California Privacy Protection Agency (CPPA), which now runs as CalPrivacy.

## 36: What is "selling" or "sharing" under CCPA?

Selling means giving personal information to a third party for money or other valuable consideration. Sharing means giving it to a third party for cross-context behavioral advertising, even with no money involved. Both trigger the consumer's right to opt out, and the site must provide a "Do Not Sell or Share My Personal Information" link or honor an opt-out preference signal.

## 37: What is Global Privacy Control?

Global Privacy Control (GPC) is a browser setting that sends a signal telling websites that the user does not want their data sold or shared. The browser sends it as the HTTP header `Sec-GPC: 1` and exposes it to scripts as `navigator.globalPrivacyControl`. California regulations require businesses to honor it as a valid opt-out request.

## 38: What are the GDPR fines?

Article 83 sets two levels of fines. The higher level is up to 20 million euros or 4% of worldwide annual turnover, whichever is higher. It applies to breaches of basic principles and data subject rights. The lower level is up to 10 million euros or 2% of turnover, for other duties such as record keeping and breach notification.

## 39: When can you use "legal obligation" as a lawful basis?

You can use legal obligation when a law requires you to process the data, such as keeping payroll records for tax or responding to a court order. The law must be in EU or member state law. A company's own internal policy is not enough. Once the basis applies, you still must limit the processing to what the law requires.

## 40: What is a Record of Processing Activities?

A Record of Processing Activities (ROPA) is an internal list required by Article 30. For each processing activity, it records the purposes, the categories of data and people, the recipients, transfers outside the EU, retention periods and security measures. Regulators ask for it first in an investigation, so keep it up to date.

## 41: When can you rely on contract as a lawful basis?

You can rely on contract when processing is needed to perform a contract with the person, or to take steps they asked for before a contract. For example, you need the shipping address to deliver an order. You cannot use contract for things that are not needed for the service, such as building a marketing profile.

## 42: Are cookie IDs personal data?

Yes, when they can single out a device or user. A unique identifier stored in a cookie can be used to track a person over time, so it is personal data under GDPR. This is one reason why analytics and ad cookies need consent in the EU.

## 43: What are analytics cookies, and do they need consent?

Analytics cookies measure how people use a site. In the EU, they are usually not strictly necessary, so they need consent before they are set. Some teams use cookieless or first-party analytics with aggregated data to reduce the need for consent, but you still need to check with your regulator's guidance and your legal team.

## 44: What is data residency?

Data residency is where data is physically stored. Some laws or customer contracts require data to stay in a certain country or region. GDPR does not require EU storage, but it does restrict transfers out of the EU. Many companies choose EU regions for EU customers to simplify compliance.

## 45: What is the risk of putting personal data in URLs?

URLs are stored in browser history, server logs, proxy logs, analytics tools and the Referer header sent to third parties. A URL like `/reset?email=person@example.com` leaks the email to all of those places. Send personal data in the request body or a header, not the query string.

## 46: What is the "right to be informed" about data sources?

When you get personal data from a source other than the person, Article 14 says you must tell them where it came from, within a reasonable time and at the latest at first contact. For example, a data broker that buys lists must inform the people on those lists, unless an exception applies.

## 47: What is a supervisory authority?

A supervisory authority is the independent public body in each EU member state that enforces GDPR. Examples are the UK's ICO, France's CNIL, and Ireland's Data Protection Commission. Each one handles complaints, investigations and breach reports in its territory. Companies with EU operations often deal with one lead authority.

## 48: What is the difference between GDPR and UK GDPR?

After Brexit, the UK kept a version of GDPR, called the UK GDPR, which works with the Data Protection Act 2018. The two are very similar in most areas, but they are separate laws with different supervisory authorities and transfer rules. If you serve UK and EU users, check both.

## 49: What is the purpose of a consent record?

A consent record is proof that a person gave consent for a specific purpose. You need it to show you had a valid basis, which is part of accountability under Article 7. It should include who consented, when, what they agreed to, which version of the notice they saw, and how they consented.

## 50: What is data minimization in a sign-up form?

In a sign-up form, data minimization means you ask only for what the account needs to work. An email and password may be enough. Name, phone number and company can be optional fields, clearly labelled and asked for only when the feature needs them. Each extra field is extra data to protect and delete later.

# Moderate Questions (51-100)

## 51: How do you build a GDPR-friendly cookie consent flow?

Block all non-essential scripts and cookies until the user makes a choice. Show accept and reject buttons with the same weight and size. Do not set any analytics or ad cookies before consent is saved. Load the scripts only after consent is given, as in this simple gate:

```javascript
// consent.js (browser)
const consent = JSON.parse(localStorage.getItem("consent") || "null");

function loadAnalytics() {
  if (!consent || !consent.analytics) return;
  const script = document.createElement("script");
  script.src = "https://analytics.example.com/tracker.js";
  document.head.appendChild(script);
}

loadAnalytics();
```

The consent state should also be stored on the server, so the banner does not appear again on every visit.

## 52: What should a consent record contain?

A consent record should show who consented, when, to which purposes, and with which version of the notice. Store a random consent ID or the hashed user ID, not raw IP addresses if you can avoid them. Keep the record as long as you need it to prove consent, and no longer. Here is a minimal shape for a Node.js service:

```javascript
// Postgres table: consent_records
// id, subject_id, purposes (jsonb), notice_version, granted_at, withdrawn_at, source

async function recordConsent(
  db,
  { subjectId, purposes, noticeVersion, source },
) {
  await db.query(
    `INSERT INTO consent_records (subject_id, purposes, notice_version, granted_at, source)
     VALUES ($1, $2, $3, now(), $4)`,
    [subjectId, JSON.stringify(purposes), noticeVersion, source],
  );
}
```

## 53: How do you handle a data subject access request from start to finish?

First, log the request with its received date. Verify the identity of the person, and check whether the request is valid. Find the person's data across all systems, including backups where needed, logs, support tools and processors. Gather the data, add the required details such as purposes and recipients, and send it securely. You have one month, which can be extended by two more months for complex or numerous requests, and you must tell the person about the extension within the first month.

## 54: How do you verify identity before giving out personal data?

Match the request to data you already hold, such as the email address on the account and a one-time code sent to it. For high-risk data, ask the person to log in and use the account instead. Do not ask for more identity data than you need to verify, and do not use weak checks such as the last four digits of a phone number. The goal is to avoid giving data to the wrong person.

## 55: How do you implement account erasure in an Express app with PostgreSQL?

Erasure should remove or anonymize data in every table, inside one transaction where possible. Keep only what the law requires you to keep, such as an erasure log with a hashed ID and a date. Here is a simplified example:

```javascript
// routes/account.js
import express from "express";

const router = express.Router();

router.delete("/account", async (req, res) => {
  const userId = req.user.id;
  const client = await pool.connect();
  try {
    await client.query("BEGIN");
    await client.query("DELETE FROM sessions WHERE user_id = $1", [userId]);
    await client.query("DELETE FROM orders_contact WHERE user_id = $1", [
      userId,
    ]);
    await client.query(
      "UPDATE orders SET customer_name = NULL, customer_email = NULL WHERE user_id = $1",
      [userId],
    );
    await client.query("DELETE FROM users WHERE id = $1", [userId]);
    await client.query("COMMIT");
    res.status(202).json({ status: "erased" });
  } catch (err) {
    await client.query("ROLLBACK");
    throw err;
  } finally {
    client.release();
  }
});

export default router;
```

Orders are kept because tax law requires it, but the personal fields are removed.

## 56: How do you handle erasure with third-party processors?

You must pass the erasure request to each processor that holds the person's data, such as your email tool, support desk or analytics vendor. Keep a list of processors and their APIs in your data map. Send deletion jobs through a queue, retry failures, and record that each one completed. If a processor cannot delete the data, you need to know that and decide what to do about it.

## 57: How do you build a data export for portability?

Collect the person's data from each system into one JSON object, using stable field names. Include only data the person provided or that was generated by their use of the service, as Article 20 describes. Deliver it through a secure, time-limited download link, and do not send it as an email attachment. Here is a small example:

```javascript
// export.js
export async function buildExport(userId, db) {
  const [profile, orders, prefs] = await Promise.all([
    db.one("SELECT id, email, name, created_at FROM users WHERE id = $1", [
      userId,
    ]),
    db.any("SELECT id, total, created_at FROM orders WHERE user_id = $1", [
      userId,
    ]),
    db.any("SELECT key, value FROM preferences WHERE user_id = $1", [userId]),
  ]);
  return {
    exportedAt: new Date().toISOString(),
    profile,
    orders,
    preferences: prefs,
  };
}
```

## 58: How do you pseudonymize user IDs for analytics?

Use a keyed hash, such as HMAC-SHA256, with a secret key that stays on your server. A plain hash of an ID or email can be reversed by trying common values, but a keyed hash cannot be reversed without the key. Keep the key in a secrets manager and rotate it carefully, since rotation breaks the link between old and new events.

```javascript
import { createHmac } from "node:crypto";

const key = process.env.ANALYTICS_PSEUDO_KEY; // store in a secrets manager

export function pseudonymize(userId) {
  return createHmac("sha256", key).update(String(userId)).digest("hex");
}
```

## 59: Why is hashing an email address not anonymization?

A hash of an email is still personal data. Anyone who has a list of emails can hash each one and match it against your hashes. Only the owner of a secret key can compute the same HMAC, so a keyed hash is better, but it is still pseudonymized data. The controller holds the key, so the data remains personal data under GDPR.

## 60: How do you enforce retention periods in a database?

Store a clear retention rule for each data category, and run a scheduled job that deletes or anonymizes expired records. Add a timestamp column, such as `last_active_at`, to know when the clock starts. Log every run, and test the job on a copy before you turn it on in production. Here is a simple cleanup in Node.js:

```javascript
// jobs/purge-inactive.js
export async function purgeInactiveAccounts(db) {
  const result = await db.query(
    `UPDATE users
        SET email = NULL, name = NULL, phone = NULL, anonymized_at = now()
      WHERE last_active_at < now() - interval '2 years'
        AND anonymized_at IS NULL`,
  );
  return result.rowCount;
}
```

## 61: How do you reduce the amount of personal data a sign-up flow collects?

Start by listing each field and why the account needs it. Remove fields that are not needed for the service, and move the rest to a later step where they are needed. Use optional fields only when the user gets a clear benefit. Also avoid asking for data just because a third-party tool wants it.

## 62: How do you keep personal data out of logs in Node.js?

Use a logger with a built-in redaction feature, and list the fields to remove or mask. Pino supports this with the `redact` option. Also avoid logging whole request bodies, and never log tokens, passwords or card numbers:

```javascript
import pino from "pino";

const logger = pino({
  redact: {
    paths: [
      "req.headers.authorization",
      "req.headers.cookie",
      "email",
      "*.password",
      "*.token",
    ],
    censor: "[REDACTED]",
  },
});

logger.info({ email: "person@example.com", action: "login" }, "user logged in");
// Output has email set to [REDACTED]
```

Test the redaction with a real log line, because a typo in a path means nothing gets masked.

## 63: How do you stop personal data from reaching error tracking tools?

Error tracking tools such as Sentry can capture request bodies, headers, cookies and user details. Turn off the features you do not need, and use a `beforeSend` hook to remove sensitive fields before the event leaves your server:

```javascript
import * as Sentry from "@sentry/node";

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  sendDefaultPii: false,
  beforeSend(event) {
    if (event.request?.data) delete event.request.data;
    if (event.user?.email) delete event.user.email;
    return event;
  },
});
```

Also check the vendor's data processing terms, since the vendor is a processor.

## 64: What steps are in a DPIA?

A DPIA usually follows these steps. Describe the processing, including data, purposes, people affected and recipients. Check that it is necessary and proportionate. Identify the risks to people, such as discrimination, loss or unwanted profiling. Choose measures to reduce each risk, and record the residual risk. If the residual risk is still high, consult the supervisory authority before you start, as Article 36 requires.

## 65: What must a Data Processing Agreement include?

Article 28(3) lists the required terms. The processor must only process data on documented instructions, make sure staff are bound by confidentiality, and apply appropriate security. It must also help with data subject requests and breach notifications, delete or return data at the end of the contract, give the controller information to show compliance, and engage sub-processors only with the controller's permission.

## 66: How do you assess a new processor before you sign with it?

Ask for their security certifications, such as SOC 2 or ISO 27001, and their privacy documentation. Check where they store data and whether they use sub-processors. Read their DPA, and check how they handle breaches, deletion and government requests. Record the decision in your vendor register, and recheck the vendor each year or when its terms change.

## 67: What are Standard Contractual Clauses?

Standard Contractual Clauses (SCCs) are pre-approved contract terms that the European Commission published for transfers of personal data outside the EU to countries without an adequacy decision. The 2021 SCCs are modular, so they work for controller-to-controller, controller-to-processor and processor-to-processor transfers. You add them to your DPA or a separate transfer agreement.

## 68: What is a transfer impact assessment?

A transfer impact assessment (TIA) checks whether the law of the receiving country lets public authorities access the data in a way that goes beyond what EU law allows. You look at the laws, the likely access requests and the safeguards in place. The 2021 SCCs require this check. If the risk is too high, you need extra measures such as strong encryption with keys held in the EU.

## 69: How do you handle a breach at a processor?

The processor must tell you without undue delay after it becomes aware of the breach (Article 33(2)). You, as the controller, have 72 hours from when you become aware to notify the supervisory authority. Put this in the DPA, with a clear contact and a deadline, such as 24 hours. Make sure your team can get the facts quickly.

## 70: What does a breach notification to the authority need to include?

Article 33(3) lists the minimum content. It should describe the nature of the breach, including the categories and approximate number of data subjects and records. It should give the contact details of the DPO or another contact point, describe the likely consequences, and list the measures taken or planned to deal with the breach. If you do not have all the facts, give what you have and update later.

## 71: When must you tell the people affected by a breach?

You must tell the affected people without undue delay if the breach is likely to result in a high risk to their rights and freedoms (Article 34). The message should explain the breach in clear language, the likely effects, and what they can do to protect themselves. Exceptions exist, such as when the data was encrypted and the key was not exposed.

## 72: What is the difference between a controller and a joint controller?

Joint controllers decide together the purposes and means of processing. Article 26 says they must set out their respective responsibilities in an arrangement, and make its key points available to the people concerned. A common example is a website and a social media plugin that both collect visitor data. Each one still has its own duties, and a person can exercise rights against each controller.

## 73: How do you handle the age of children in a sign-up flow?

GDPR Article 8 sets the age for consent to information society services at 16, but member states can lower it to 13. Ask for the user's date of birth and block or require parental consent for younger users in the relevant country. In the US, COPPA applies to children under 13 and has its own rules. Avoid collecting more data than needed from children, and do not use their data for ads.

## 74: How do you handle marketing emails under GDPR and ePrivacy?

For marketing to individuals, many EU countries require prior opt-in consent. The soft opt-in exception lets you email existing customers about similar products, if you collected their address in a sale, gave them a chance to opt out, and offer an unsubscribe link in each message. Keep suppression lists so unsubscribes stick, even when you delete the rest of the data.

## 75: How do you add a "Do Not Sell or Share" option to a web app?

Add a link in the footer, label it clearly, and let the user opt out with one click. Store the opt-out as a flag tied to the user or the browser. Stop sending data to advertising and cross-context tracking tools when the flag is set. Also honor the GPC signal the same way, even when the user has not clicked the link.

## 76: How do you honor the GPC signal on the server?

Check the `Sec-GPC` request header. A value of `1` means the user opted out of sale or sharing. Set the opt-out flag for that visitor, and skip the tags that count as sale or sharing. Here is a middleware example:

```javascript
// middleware/gpc.js
export function gpcMiddleware(req, res, next) {
  const gpcOptOut = req.headers["sec-gpc"] === "1";
  res.locals.optOutOfSale = gpcOptOut;
  next();
}
```

In the browser, the same signal is available as `navigator.globalPrivacyControl`. Use both checks, since not every request passes through your server.

## 77: What are the CCPA response deadlines?

Under CCPA regulations, a business must confirm receipt of a request to know, delete or correct within 10 business days, and respond within 45 calendar days. It can extend the response by another 45 days if it tells the consumer. Requests to opt out of sale or sharing must be acted on within 15 business days. Keep a request log with dates to show you met these limits.

## 78: How do you run analytics with less personal data?

Collect only the events you need, and aggregate them where possible. Drop IP addresses at the edge, or truncate them before storage. Use first-party collection on your own domain, and set short retention periods for raw events. Many teams also use aggregate reports for product decisions, so the raw data is not needed for long.

## 79: How do you mask IP addresses before storing them?

Truncate the last octet of IPv4 addresses, or the last 80 bits of IPv6 addresses. Truncated data is still personal data in some cases, but it reduces risk and is a common step in data minimization. Do it before the value reaches the database or the logs.

```javascript
export function truncateIp(ip) {
  if (ip.includes(":")) {
    // IPv6: keep the first 48 bits (first three groups)
    return ip.split(":").slice(0, 3).join(":") + "::";
  }
  return ip.split(".").slice(0, 3).join(".") + ".0";
}
```

## 80: How do you handle personal data in backups and replicas?

Include backups and replicas in your data map, and set retention periods for them. You usually cannot delete a single row from a full backup, so set backup retention to a short period, such as 30 days, and state it in your privacy notice. Restore from backup should trigger a re-run of pending erasure requests, so deleted data does not come back.

## 81: How do you build a data map?

Start with a list of systems, such as the database, object storage, search index, analytics tool, support desk and email provider. For each system, record what personal data it holds, the purpose, the lawful basis, the retention period, the owner and the processors involved. Interview engineers, check the code for personal fields, and review the infrastructure. Update the map when you add a new service.

## 82: How do you handle third-party SDKs in a mobile app?

SDKs often collect data without the app team noticing. Review each SDK's privacy documentation and its data processing terms. Turn off features you do not need, such as advertising IDs or automatic location tracking. Apple and Google both require app privacy disclosures, so keep them in line with what the SDK really does. Test network traffic to confirm the actual behavior.

## 83: How do you record the lawful basis for each purpose?

Keep a register of processing purposes with the chosen lawful basis for each one. For legitimate interests, store the balancing test. For consent, link to the consent records. Tie each purpose to the fields it uses in your data map. This makes it easier to answer a regulator, and to spot when a new feature uses data for a purpose without a basis.

## 84: How do you implement consent withdrawal?

Withdrawing consent must be as easy as giving it (Article 7(3)). Add a settings page with a toggle, and make the change take effect at once. Stop the processing based on that consent, and record the withdrawal with a timestamp. Here is a basic endpoint:

```javascript
router.post("/privacy/consent/analytics", async (req, res) => {
  const { granted } = req.body;
  await db.query(
    `INSERT INTO consent_records (subject_id, purposes, granted_at, withdrawn_at)
     VALUES ($1, $2, CASE WHEN $3 THEN now() ELSE NULL END, CASE WHEN $3 THEN NULL ELSE now() END)`,
    [req.user.id, JSON.stringify(["analytics"]), granted],
  );
  res.status(204).end();
});
```

Also make sure the analytics code checks the latest consent state, not a cached copy.

## 85: How do you test privacy features?

Write tests for the behaviors that matter. Check that no non-essential cookie is set before consent. Check that a deletion request removes the user from each table and that the erasure job runs on schedule. Check that logs have no email addresses. Use fake test data, never real customer data, and run these tests in CI so regressions are caught early.

## 86: How do you handle personal data in staging environments?

Do not copy production data to staging without a reason. If you need realistic data, use a masked or synthetic dataset. Mask names, emails and phone numbers, and keep the same shape and volume. Limit access to staging, since it often has weaker controls than production but holds the same data.

## 87: How do you handle a request for the list of recipients?

Article 15 gives the person the right to know who received their data. Keep a list of processors and third-party recipients for each purpose in your data map. When someone asks, you can give the categories of recipients, and in some cases the named recipients. Keeping this list up to date is much easier than rebuilding it when a request arrives.

## 88: How do you deal with a conflict between erasure and a legal hold?

A legal hold is a duty to keep data for a court case or investigation. Article 17(3) allows you to refuse erasure when data is needed to establish, exercise or defend legal claims. Restrict the held data so it is not used for any other purpose, mark it with the reason and end date, and delete it when the hold ends. Tell the person why their request was not fully met.

## 89: How do you handle a soft delete?

A soft delete sets a `deleted_at` flag but keeps the row. That is not erasure, because the personal data is still stored. If the user asks for erasure, a soft delete is not enough. Use soft deletes for recovery windows, then run a hard delete or anonymization job after the window ends.

```javascript
// Runs daily. Hard-deletes personal fields after a 30-day recovery window.
await db.query(
  `UPDATE users
      SET email = NULL, name = NULL, phone = NULL
    WHERE deleted_at < now() - interval '30 days'
      AND email IS NOT NULL`,
);
```

## 90: How do you restrict processing for a user?

The right to restriction (Article 18) lets a person ask you to keep their data but stop using it, for example while you check whether it is accurate. Add a `processing_restricted` flag, and check it in every job, report and export. Make sure the data is excluded from marketing and analytics pipelines, and that your team knows what the flag means.

## 91: How do you run a privacy review for a new feature?

Start with a short checklist. What personal data does the feature use? Is the purpose new? What is the lawful basis? How long is data kept, and who can see it? Does it send data to a new processor or outside the EU? Does it need a DPIA? Record the answers in the feature ticket, and get sign-off from the privacy owner before release.

## 92: How do you keep personal data out of search indexes and caches?

Search indexes such as Elasticsearch and caches such as Redis often copy data from the main database. Index only the fields that search needs, and do not index raw emails or phone numbers if you can avoid it. Set short TTLs on cache keys with personal data. Add the index and cache to your erasure process, so deleting a user also removes their search documents and cache entries.

## 93: How do you handle data subject requests in logs?

Logs are often hard to search by user. Keep logs for a short period, such as 30 days, and say so in your retention policy. If a DSAR asks for log data, search by the user ID or hashed token, and return only the entries that identify the person. Avoid storing personal fields in logs in the first place, so this work stays small.

## 94: How do you handle a complaint from a data subject?

Acknowledge the complaint, log it, and check the facts quickly. Work out what data is involved and whether a breach or policy failure happened. Answer the person in clear language, with the steps you took and their rights, including the right to complain to a supervisory authority. Keep a record of the complaint and what you did, since regulators ask for it.

## 95: How do you stop personal data leaking through page URLs in analytics?

Analytics tools record the page URL, so a path like `/users/jane@example.com` leaks data. Strip or replace personal values from the URL before you send the page view. In the browser, you can do this with a filter before the tracking call:

```javascript
function cleanUrl(href) {
  const url = new URL(href);
  url.search = "";
  url.pathname = url.pathname.replace(/[^/]+@[^/]+/g, ":email");
  return url.toString();
}

analytics.page(cleanUrl(window.location.href));
```

## 96: How do you encrypt sensitive fields in the database?

Encrypt them at the application level with a key from a key management service, so a database dump does not reveal plain values. AES-256-GCM is a common choice. Use a fresh random IV for each value, and store the auth tag with it. Keep keys out of the code and rotate them on a schedule.

```javascript
import { createCipheriv, randomBytes } from "node:crypto";

export function encryptField(plaintext, key) {
  const iv = randomBytes(12);
  const cipher = createCipheriv("aes-256-gcm", key, iv);
  const enc = Buffer.concat([cipher.update(plaintext, "utf8"), cipher.final()]);
  const tag = cipher.getAuthTag();
  return Buffer.concat([iv, tag, enc]).toString("base64");
}
```

Encryption does not replace access control. Limit who can read the decrypted values.

## 97: How do you handle users in different countries with different laws?

Start with the strictest rule that applies to your users, such as GDPR consent rules, and apply it to all users when that is simpler. Where rules differ, use the user's location or the country of their account to show the right banner and rights. Keep the logic in one place, such as a consent service, and test each region. Make sure your privacy notice covers all the rules you follow.

## 98: What is Google Consent Mode?

Google Consent Mode lets a site send consent status to Google tags, such as `analytics_storage` and `ad_storage`. Tags adjust what they do based on those signals, and the setting can be granted or denied. Consent Mode v2 added `ad_user_data` and `ad_personalization`. It does not replace your consent banner. You still need a valid consent flow, and the tags must match the choice the user made.

## 99: How do you keep a ROPA up to date in a team?

Make the ROPA part of the development process. Add a question to the feature checklist: does this change add a new purpose, data type, recipient or retention period? Assign an owner for each processing activity, and review the record every quarter. Store the record in a shared tool with version history, so the changes are easy to trace.

## 100: How do you respond to a regulator's inquiry?

Respond on time, and only with what the regulator asks for. Name one contact person and keep the team informed. Gather the ROPA entry, DPIA, DPA, retention rules and logs that relate to the question. Be honest about gaps, and describe the steps you are taking to fix them. Get legal advice before you send anything.

# Advanced Questions (101-150)

## 101: How does the EU-US Data Privacy Framework work?

The EU-US Data Privacy Framework (DPF) is an adequacy decision that the European Commission adopted in July 2023. It lets personal data move from the EU to US companies that certify to the US Department of Commerce. A certified company must follow the framework's privacy principles, and it can be enforced by the FTC. Check a company's status on the DPF list before you rely on it, and note that the certification must cover the right type of data, such as HR data or non-HR data.

## 102: What is the Latombe case, and what is the risk to the DPF?

Philippe Latombe, a French politician, challenged the DPF in the EU General Court. In September 2025, the General Court dismissed his case and upheld the framework. He then appealed to the Court of Justice of the EU, and that appeal was still pending in late 2026. The framework remains in force while the appeal runs. If the court annuls it, companies would need other transfer tools, such as SCCs with a transfer impact assessment, so keep those in place as a fallback.

## 103: What was Schrems II, and why does it matter?

In July 2020, the Court of Justice of the EU ruled in Schrems II that the earlier Privacy Shield was invalid. The court said US surveillance laws did not give EU people protections that are essentially equivalent to EU law. It also said SCCs remain valid but require a case-by-case check of the destination country's law and any extra safeguards. Schrems II is the reason transfer impact assessments became standard.

## 104: What transfer mechanisms does GDPR offer?

Article 45 covers adequacy decisions, where the Commission has found a country's protection adequate. Article 46 covers appropriate safeguards, such as SCCs and binding corporate rules (BCRs) for groups of companies. Article 49 covers derogations, such as explicit consent or the need to perform a contract, and these are meant for occasional transfers, not regular ones. Pick the mechanism first, then check that the safeguards work in practice.

## 105: What extra measures can make a transfer safer?

Technical measures include end-to-end encryption where the importer cannot read the data, and pseudonymization where the key stays in the EU. Contractual measures include commitments to challenge overbroad government requests and to notify you of them. Organizational measures include strict access controls, data minimization and transparency reports. The European Data Protection Board's recommendations list example scenarios, and they are the best reference for these choices.

## 106: How do you erase data from encrypted backups?

Use crypto-shredding. Encrypt each user's personal data with a separate data key, and store those keys in a key store. To erase a user, delete their data key. The encrypted copies in backups remain, but they cannot be decrypted any more, so the personal data is effectively gone. This is a common answer for backups that cannot be edited.

```javascript
// Per-user key store (simplified)
const userKey = await keyStore.getOrCreate(userId);
const cipherText = encrypt(JSON.stringify(profile), userKey);
await db.saveBlob(userId, cipherText);

// Erasure: delete the key
await keyStore.delete(userId);
```

Regulators still expect you to document the approach and show the key deletion is complete.

## 107: How do you handle erasure in an event-sourced system?

Events are meant to be immutable, so you cannot edit them. A common solution is to keep personal data out of the event stream. Store personal fields in a separate store, and put only a reference ID in the events. Erasing the user means deleting the reference data. You can also encrypt personal fields in each event with a per-user key and use crypto-shredding. Designing this on day one is much easier than fixing it later.

## 108: How do you design for regional data residency?

Choose a region per tenant or per user, and keep their primary data in that region. Route requests to the right database, and keep backups and logs in the same region when the contract says so. Be careful with global services, such as a central user directory or global CDN logs, since they can move data across borders. Document each data flow in your transfer register.

## 109: What is differential privacy, and when would you use it?

Differential privacy adds carefully calibrated noise to query results, so the output barely changes whether or not any one person is in the dataset. It gives a mathematical bound on what can be learned about one person. It fits aggregate statistics and reports, not individual records. Libraries such as Google's differential privacy library and OpenDP provide tested implementations. Do not write your own noise code for production.

## 110: Why is true anonymization so hard?

Data is often re-identified by linking it with other data. A zip code, birth date and gender can single out many people. Even "anonymized" location traces can reveal homes and workplaces. Removing names is not enough. You need to consider all the data sources a motivated attacker could use, and test the output with techniques such as k-anonymity, but these methods also have limits.

## 111: How would you design a consent management system?

Model purposes as first-class objects, with a version and a description. Record each user's decision per purpose, with a timestamp, the notice version and the channel, such as web or app. Make consent checks a shared library or API that every service calls before processing. Keep an append-only audit trail, and support export for the user and for regulators. Changing a purpose should create a new version, so old consent does not silently cover new uses.

## 112: How do you meet the one-month DSAR deadline during a spike in requests?

Automate what you can: identity checks, data collection from known systems and secure delivery. Build a data map so the search is fast. Use a queue with clear priorities, and track the clock on each request. Hire or train extra people for busy periods. If a request is complex, send the extension notice early and explain why. Keep a record of each request, even the ones you reject, since regulators check the timeline.

## 113: How do you handle personal data in machine learning training?

Check the lawful basis for each training purpose, and treat a new model purpose as a new processing activity. Minimize the training set by removing identifiers and unused fields. Consider synthetic data or differential privacy for sensitive training data. Models can memorize training records, so test for memorization and watch for leaks through model outputs. Keep a record of data sources and honor deletion requests in future training runs.

## 114: What does GDPR Article 22 require for automated decisions?

Article 22 gives people the right not to be subject to a decision based only on automated processing that has legal or similarly significant effects, such as credit refusal or automated hiring rejection. There are exceptions, such as where the decision is needed for a contract or the person consented, and then you must provide safeguards. Those safeguards include the right to human review, to express a view and to contest the decision. Explain the logic in a meaningful way.

## 115: How do you handle a breach that happens at a processor?

The processor must notify you without undue delay (Article 33(2)). You, as controller, need to assess the breach and decide whether to notify the supervisory authority within 72 hours of becoming aware. The clock typically starts when the controller is aware, and a processor's notice counts as awareness in many cases. Keep the processor's facts, your assessment and your decision in one incident record.

## 116: How do you build a breach response runbook?

A runbook should cover four stages: contain, assess, notify and learn. Containment means stopping the leak, rotating keys and isolating systems. Assessment means working out what data was involved, how many people, and the likely risk. Notification covers the authority and the affected people, with templates ready. Learning covers the root cause and changes made. Article 33(5) requires you to document every breach, even the ones you do not report.

## 117: How do you notify the authority when you do not have all the facts?

Article 33(4) allows phased notification. Send an initial notice within 72 hours with what you know, and say what you are still checking. Then send updates as you learn more. Waiting for complete information is not a valid reason to miss the deadline. Keep the timeline clear in your incident record, since the authority will look at when you became aware.

## 118: How does the one-stop-shop work?

If your main establishment is in one EU country, its supervisory authority acts as the lead authority for cross-border processing (Article 56). The lead authority works with the others through the cooperation mechanism. Your main establishment is where the decisions on the purposes and means of processing are made, not just where your office is. Choosing it wrongly can lead to disputes, so document the reasoning.

## 119: How do GDPR fines work in practice?

Fines are set by the supervisory authority based on the nature, gravity and duration of the breach, whether it was intentional, the mitigating steps and the company's history. The maximum amounts are 20 million euros or 4% of worldwide turnover for the most serious breaches. Fines are often much lower than the maximum, but they can still be large. Good documentation and fast action usually reduce the penalty.

## 120: What privacy risks do session replay tools bring?

Session replay tools record clicks, scrolls and sometimes typed text. Without masking, they can capture passwords, health details or card numbers. Mask all input fields by default, block sensitive pages entirely, and tell users in the notice. Treat the vendor as a processor, check its retention settings, and make sure replays are consent-gated in the EU.

## 121: How do you design a privacy-friendly analytics pipeline?

Start with the event list, and drop fields that are not needed. Send events to your own first-party endpoint, where you can strip IP addresses and personal values before forwarding. Use short retention for raw events and aggregate the rest. Keep a clear route for consent: only send non-essential events when consent is given. Document the pipeline in the data map and in the DPIA if the profiling is significant.

## 122: Does server-side tagging remove consent duties?

No. Moving tags to the server changes where the data is processed, but the purpose is still the same. If the tag sends personal data to an analytics or advertising vendor for a non-essential purpose, you still need consent. The server does not make a non-essential tag essential. It can help with control, since you can filter data before it leaves your system, and that filtering is useful for minimization.

## 123: How does CPRA sensitive personal information differ from GDPR special category data?

CPRA's sensitive personal information includes government IDs, account log-in credentials, precise geolocation, racial or ethnic origin, religious beliefs, union membership, the content of mail or messages, genetic and biometric data, health data, and sexual orientation. The main rule is that the consumer can limit its use to what is needed for the service, with a "Limit the Use of My Sensitive Personal Information" link. GDPR uses consent or other conditions instead. The two lists overlap but are not the same.

## 124: What is the CCPA private right of action for breaches?

Under Civil Code section 1798.150, consumers can sue a business for certain data breaches of their personal information, when the breach was caused by the business failing to maintain reasonable security. The law sets statutory damages per consumer per incident, adjusted for inflation over time, and the consumer does not need to show actual loss. This is the one part of CCPA with a direct lawsuit route, so security controls matter a lot.

## 125: How does the Digital Omnibus affect ePrivacy and cookies?

The European Commission proposed a Digital Omnibus package in late 2025. Part of it would move the cookie and device access rules from the ePrivacy Directive into the GDPR, and would allow some storage and access without consent in more cases. It would also change the breach notification threshold. As of December 2026, the package is still in the European Parliament and the Council, and the final text is not adopted. Keep following the current rules, and watch the outcome before you change your consent flows.

## 126: How do you handle a request to delete data that is in a data warehouse?

Warehouses often copy data from many sources and keep it for a long time. Tag each table with the user ID or hashed ID, and run a deletion job that removes rows from raw, staging and mart tables. Check derived tables too, since aggregates built from individual rows may still be personal data if they can single someone out. Schedule the job, log each run, and test it on a sample account before you rely on it.

## 127: How do you handle personal data in Kafka topics?

Kafka topics keep messages for a set retention time, and compacted topics keep the latest value per key. Keep personal data out of message bodies where you can, and send only IDs. Set topic retention to match your policy. For erasure, use a tombstone message for compacted topics, and encrypt personal fields with per-user keys for topics that must keep history. Consumers that copy data must also handle the erasure event.

## 128: How do you design an erasure pipeline that is reliable?

Use an outbox pattern. When a user asks for erasure, write one erasure request row in the same transaction as the request record. A worker reads the outbox, calls each system's delete or anonymize step, and marks each step done. Retries use backoff, and each step must be idempotent, so running it twice causes no harm. Track the state per system, and alert when a system stays pending past the deadline.

```javascript
// Idempotent step: running it twice does nothing extra
export async function eraseFromSearch(userId, search) {
  await search.deleteByQuery({
    index: "users",
    query: { term: { user_id: userId } },
  });
}
```

## 129: Why is a plain hash of an ID a weak pseudonymization?

If the ID space is small or guessable, such as sequential numbers or phone numbers, anyone can hash all the candidates and match them. Even with random IDs, a plain hash does not protect data when the hash is shared with a partner who has the original IDs. Use a keyed hash, such as HMAC, and keep the key separate from the data. Remember that pseudonymized data is still personal data for the controller.

## 130: How do you handle a request from a person whose data appears in someone else's record?

A support ticket or a comment may name a person who is not the account holder. You still have to respond to that person's request if you can identify them. Find the mentions and decide whether you can redact the third party's data without harming the account holder's rights. Balance the two rights, record the decision, and avoid revealing the other party's identity to the requester.

## 131: How do you handle a data transfer to a processor outside the EU?

Confirm the processor's transfer mechanism, such as the EU-US DPF, SCCs or another valid basis. Check the DPA for sub-processor locations, and make sure the list is current. Run a transfer impact assessment when you use SCCs. Update your privacy notice and your ROPA with the destination. Add a check in your vendor onboarding, so new tools are not added without the transfer review.

## 132: What is the risk of a US processor receiving a government access request?

US authorities can request data from US companies under laws such as FISA Section 702. The DPF includes safeguards, such as the redress mechanism and limits on bulk collection, but the risk is still a point to check. Ask processors how they handle government requests, whether they notify customers, and whether they publish transparency reports. Use encryption where the processor does not need to read the data.

## 133: How do you handle CCPA service provider contracts?

Under CCPA, a service provider must have a written contract that bans selling or sharing the data and limits use to the business purpose. The contract must also ban combining the data with other sources, except as allowed. Without these terms, the vendor may count as a third party, and the sharing may count as a sale. Check the contract clauses against the regulations, not just a short template.

## 134: How do you deal with a "right to delete" request under CCPA when the data is needed for a transaction?

CCPA allows a business to keep personal information when it is needed to complete a transaction, detect security incidents, comply with a legal obligation or use it internally in ways consumers expect. Tell the consumer which exception you are using. Delete everything else. Log the request, the exception and the systems involved, and confirm to the consumer what was done.

## 135: How does GDPR apply to AI chatbots that store chat history?

Chat history can contain personal data, even when users did not intend to share it. Set a retention period and a clear purpose, such as service quality. Do not use chat logs to train models unless you have a valid basis and have told users. Allow users to delete their history, and check whether the model provider uses inputs for training. Filter sensitive content where you can, and treat the model vendor as a processor.

## 136: What privacy issues come with embedding third-party maps or fonts?

Loading a Google font or a map tile from a third-party server sends the user's IP address to that server. German courts have ruled that this needs consent in some cases. Self-host fonts and map assets where you can, or load them through a proxy that strips the IP. Check whether the third party uses the data for its own purposes, since that changes its role.

## 137: How do you handle personal data in a file upload feature?

Uploaded files may contain personal data in metadata, such as EXIF location in photos, and in the content. Strip metadata on upload, scan files for malware, and store them in private buckets with signed, short-lived download URLs. Set a retention period for uploads, and remove them when the account is deleted. Do not expose file paths that include a user's name or email.

## 138: How do you protect personal data in a public API?

Limit each response to the fields the caller needs, and add authorization checks at the object level so one user cannot read another user's records. Rate limit the endpoints that search by personal fields, such as email lookup, to reduce scraping. Avoid endpoints that let a caller enumerate users. Log access in a way that does not store the personal values themselves.

## 139: How do you write a privacy policy that stays accurate as the code changes?

Keep the policy tied to the data map and the ROPA, so each claim can be checked. Review the policy when you add a new processor, purpose or data field. Assign an owner and a review date. Where possible, generate the list of processors in the policy from the vendor register. A policy that does not match the real data flows is a common cause of enforcement.

## 140: What is the role of a privacy champion in an engineering team?

A privacy champion is an engineer who knows the privacy rules and reviews changes for the team. They attend design reviews, help with DPIAs, and check new data fields and third-party tools. They are the first point of contact for privacy questions, and they link engineering work to the privacy team. The role works best when it has time in the sprint and clear authority to ask for changes.

## 141: How do you measure privacy compliance over time?

Pick measurable signals. Examples are the number of DSARs answered on time, the share of data stores in the data map, the number of processors with a current DPA, the age of the oldest unpurged record, and the number of logs with personal fields found by scanning. Review the numbers each quarter, and set goals. These metrics show trends and make gaps visible before an audit.

## 142: How do you automatically scan for personal data in code and logs?

Use a scanner that looks for patterns such as email addresses, phone numbers, card numbers and national ID formats. Run it on logs in a test environment, on database schemas, and on code in CI with a tool such as Microsoft Presidio, or a regex-based check for a simple start. Treat findings as a signal to review, since patterns create false positives. Fix the source of the leak instead of only masking the output.

## 143: What is the right way to handle personal data in a Node.js CLI or batch job?

Batch jobs often run with broad access and write output files to shared folders. Limit the job's database role to the tables it needs. Write output to a restricted folder, encrypt it at rest, and delete temporary files when the job finishes. Log the job's row count and purpose, but not the data. Schedule deletion of old outputs, and document the job in the data map.

## 144: How do you handle personal data in browser storage?

localStorage and IndexedDB are readable by any script on the page, so a cross-site scripting bug can expose them. Avoid storing personal data there when you can, and keep only short-lived tokens. Clear the storage on logout. Set a retention limit in code, and remember that users can see the data in developer tools. Use httpOnly cookies for session tokens, not localStorage.

```javascript
// On logout, remove personal data kept in the browser
export function clearLocalPersonalData() {
  localStorage.removeItem("profile");
  sessionStorage.clear();
  indexedDB.databases?.().then((dbs) => {
    dbs.forEach((db) => indexedDB.deleteDatabase(db.name));
  });
}
```

## 145: How do you design a retention policy that holds up in an audit?

A good retention policy lists each data category, the purpose, the legal reason for the period, the trigger for the clock, such as last login or contract end, and the deletion method. It also covers backups, logs and processors. Auditors look for proof that deletion happens, so keep job logs and sample checks. Review the periods each year, and document the reason when you change them.

## 146: How does privacy by design apply to API versioning?

When you change an API, the change can expose new fields to clients that did not need them. Review each version for field changes, and keep the default response minimal. Deprecate old fields with a clear date, and check that old clients do not still receive data they should not see. Treat a new field as a new data flow that needs the same review as a new feature.

## 147: What does a privacy incident tabletop exercise cover?

A tabletop exercise walks the team through a fake breach scenario. The team decides who to call, how to contain the issue, what to tell the authority and the people affected, and how to record decisions. It tests the 72-hour timeline, the contact list and the message templates. Run one each year, and update the runbook with the gaps you find.

## 148: How do you handle consent and cookies for a single-page app?

Route changes in a single-page app do not reload the page, so scripts loaded for one page can keep running on another. Check consent in the app's router guard and in the place where tags are loaded. When consent is withdrawn, remove the tags and clear the cookies they set, since removing the script alone does not delete the cookies. Test with a real browser and a clean profile after each change.

## 149: How do you handle the privacy rules when you launch in a new country?

Start with a short review of the country's data protection law, its consent rules, its breach notice rules and any data localization duties. Compare it with what you already do for GDPR and CCPA, and find the gaps. Update the privacy notice, consent flows and DPA templates for that country. Name a local contact if the law requires one, and record the decisions so the next country is easier.

## 150: How would you design a privacy program for a small startup that grows into a larger company?

Begin with the basics: a data map, a ROPA, a privacy notice, a retention policy, a DSAR process, a breach runbook, and DPAs with each processor. Automate the highest-volume tasks first, such as deletion and export. Assign owners in engineering, legal and product, and add privacy checks to the design review. As the company grows, add a DPO when the law requires one, run DPIAs for risky features, and review the program each year against the rules that apply. Keep it simple enough that the team follows it.
