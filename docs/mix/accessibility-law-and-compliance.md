# Accessibility Law and Compliance (WCAG, ADA, EAA) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 interview questions and answers about digital accessibility law and compliance: 50 easy, 50 moderate and 50 advanced. The answers cover WCAG 2.2 and WCAG 3, the ADA (Title II and Title III), Section 508, the European Accessibility Act (EAA) and EN 301 549. They also cover audits, VPATs, overlays, lawsuits and how to build accessibility into the development process.

Note: the answers are for learning and interview preparation. They are not legal advice. Laws, rules and deadlines change, so check the official sources and talk to a lawyer before you make a legal decision.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is web accessibility?](#1-what-is-web-accessibility)
- [2: What does WCAG stand for and who publishes it?](#2-what-does-wcag-stand-for-and-who-publishes-it)
- [3: What are the four principles of WCAG?](#3-what-are-the-four-principles-of-wcag)
- [4: What are the WCAG conformance levels?](#4-what-are-the-wcag-conformance-levels)
- [5: Which WCAG version do most laws ask for today?](#5-which-wcag-version-do-most-laws-ask-for-today)
- [6: What is a success criterion?](#6-what-is-a-success-criterion)
- [7: What is the ADA?](#7-what-is-the-ada)
- [8: What is the difference between ADA Title II and Title III?](#8-what-is-the-difference-between-ada-title-ii-and-title-iii)
- [9: What is Section 508?](#9-what-is-section-508)
- [10: What is the European Accessibility Act?](#10-what-is-the-european-accessibility-act)
- [11: What is EN 301 549?](#11-what-is-en-301-549)
- [12: What is a VPAT?](#12-what-is-a-vpat)
- [13: What is an ACR?](#13-what-is-an-acr)
- [14: What is an accessibility statement?](#14-what-is-an-accessibility-statement)
- [15: What is an accessibility audit?](#15-what-is-an-accessibility-audit)
- [16: Name three common automated accessibility testing tools.](#16-name-three-common-automated-accessibility-testing-tools)
- [17: What is a screen reader?](#17-what-is-a-screen-reader)
- [18: What does "keyboard accessible" mean?](#18-what-does-keyboard-accessible-mean)
- [19: What is alt text?](#19-what-is-alt-text)
- [20: What is a color contrast ratio?](#20-what-is-a-color-contrast-ratio)
- [21: What are captions?](#21-what-are-captions)
- [22: What is a transcript?](#22-what-is-a-transcript)
- [23: What is an ARIA attribute and when should you use it?](#23-what-is-an-aria-attribute-and-when-should-you-use-it)
- [24: What is focus visible?](#24-what-is-focus-visible)
- [25: What does "skip link" mean?](#25-what-does-skip-link-mean)
- [26: What is a heading structure and why does it matter?](#26-what-is-a-heading-structure-and-why-does-it-matter)
- [27: What is a form label and why is it required?](#27-what-is-a-form-label-and-why-is-it-required)
- [28: What is a WCAG failure versus a technique?](#28-what-is-a-wcag-failure-versus-a-technique)
- [29: What is the difference between accessibility and usability?](#29-what-is-the-difference-between-accessibility-and-usability)
- [30: What does "text resize" mean in WCAG?](#30-what-does-text-resize-mean-in-wcag)
- [31: What is a reflow requirement?](#31-what-is-a-reflow-requirement)
- [32: What is an accessible name?](#32-what-is-an-accessible-name)
- [33: What is the role of a link versus a button?](#33-what-is-the-role-of-a-link-versus-a-button)
- [34: What is a live region?](#34-what-is-a-live-region)
- [35: What does "polite" versus "assertive" mean for live regions?](#35-what-does-polite-versus-assertive-mean-for-live-regions)
- [36: What is a landmark region?](#36-what-is-a-landmark-region)
- [37: What is WCAG 2.5.8 Target Size (Minimum)?](#37-what-is-wcag-258-target-size-minimum)
- [38: What is a keyboard trap?](#38-what-is-a-keyboard-trap)
- [39: What is a timeout in accessibility terms?](#39-what-is-a-timeout-in-accessibility-terms)
- [40: What is a CAPTCHA issue under WCAG?](#40-what-is-a-captcha-issue-under-wcag)
- [41: What is WCAG 2.4.11 Focus Not Obscured (Minimum)?](#41-what-is-wcag-2411-focus-not-obscured-minimum)
- [42: What is WCAG 3.3.7 Redundant Entry?](#42-what-is-wcag-337-redundant-entry)
- [43: What is WCAG 2.5.7 Dragging Movements?](#43-what-is-wcag-257-dragging-movements)
- [44: What is WCAG 3.2.6 Consistent Help?](#44-what-is-wcag-326-consistent-help)
- [45: What is WCAG 4.1.1 Parsing and why was it removed?](#45-what-is-wcag-411-parsing-and-why-was-it-removed)
- [46: What is a PDF accessibility issue?](#46-what-is-a-pdf-accessibility-issue)
- [47: What is "accessible by default"?](#47-what-is-accessible-by-default)
- [48: What is an accessibility statement's contact requirement?](#48-what-is-an-accessibility-statements-contact-requirement)
- [49: What is a disability inclusion review?](#49-what-is-a-disability-inclusion-review)
- [50: Why do lawyers and product teams both care about accessibility?](#50-why-do-lawyers-and-product-teams-both-care-about-accessibility)

### Moderate Questions (51-100)

- [51: How does the ADA Title II web rule work?](#51-how-does-the-ada-title-ii-web-rule-work)
- [52: What are the Title II compliance dates after the 2026 change?](#52-what-are-the-title-ii-compliance-dates-after-the-2026-change)
- [53: Does the Title II rule change the WCAG version?](#53-does-the-title-ii-rule-change-the-wcag-version)
- [54: Who decides whether a site is covered by Title III?](#54-who-decides-whether-a-site-is-covered-by-title-iii)
- [55: What is an ADA demand letter?](#55-what-is-an-ada-demand-letter)
- [56: What is the difference between WCAG 2.1 and WCAG 2.2 for legal purposes?](#56-what-is-the-difference-between-wcag-21-and-wcag-22-for-legal-purposes)
- [57: What is Section 508 and how does it relate to WCAG?](#57-what-is-section-508-and-how-does-it-relate-to-wcag)
- [58: What is a VPAT in a procurement process?](#58-what-is-a-vpat-in-a-procurement-process)
- [59: What is an accessibility conformance claim?](#59-what-is-an-accessibility-conformance-claim)
- [60: What does "conformance" mean in the EAA?](#60-what-does-conformance-mean-in-the-eaa)
- [61: What is a harmonised standard?](#61-what-is-a-harmonised-standard)
- [62: What are the EAA product and service categories?](#62-what-are-the-eaa-product-and-service-categories)
- [63: Are microenterprises exempt from the EAA?](#63-are-microenterprises-exempt-from-the-eaa)
- [64: What is the EN 301 549 v4.1.1 update?](#64-what-is-the-en-301-549-v411-update)
- [65: What is WCAG 3 and what is its status?](#65-what-is-wcag-3-and-what-is-its-status)
- [66: How is WCAG 3 different from WCAG 2?](#66-how-is-wcag-3-different-from-wcag-2)
- [67: What should a team do about WCAG 3 today?](#67-what-should-a-team-do-about-wcag-3-today)
- [68: What are the main changes in WCAG 2.2 Level AA that teams notice first?](#68-what-are-the-main-changes-in-wcag-22-level-aa-that-teams-notice-first)
- [69: What is WCAG 2.4.12 Focus Not Obscured (Enhanced)?](#69-what-is-wcag-2412-focus-not-obscured-enhanced)
- [70: What is WCAG 2.4.13 Focus Appearance?](#70-what-is-wcag-2413-focus-appearance)
- [71: What is WCAG 3.3.9 Accessible Authentication (Enhanced)?](#71-what-is-wcag-339-accessible-authentication-enhanced)
- [72: What does "conformance claim" mean for a partial site?](#72-what-does-conformance-claim-mean-for-a-partial-site)
- [73: What is an accessibility audit scope?](#73-what-is-an-accessibility-audit-scope)
- [74: How do you run an audit with automated tools?](#74-how-do-you-run-an-audit-with-automated-tools)
- [75: Show a simple axe-core check in Node.js with Playwright.](#75-show-a-simple-axe-core-check-in-nodejs-with-playwright)
- [76: What is a manual accessibility test?](#76-what-is-a-manual-accessibility-test)
- [77: What is a screen reader test script?](#77-what-is-a-screen-reader-test-script)
- [78: What is the difference between a VPAT and an audit?](#78-what-is-the-difference-between-a-vpat-and-an-audit)
- [79: What is a third-party accessibility overlay?](#79-what-is-a-third-party-accessibility-overlay)
- [80: What did the FTC do about accessiBe?](#80-what-did-the-ftc-do-about-accessibe)
- [81: Why do disability advocates criticize overlays?](#81-why-do-disability-advocates-criticize-overlays)
- [82: What is a lawsuit risk from using an overlay?](#82-what-is-a-lawsuit-risk-from-using-an-overlay)
- [83: How do you explain to a manager why overlays are not enough?](#83-how-do-you-explain-to-a-manager-why-overlays-are-not-enough)
- [84: What is a remediation plan?](#84-what-is-a-remediation-plan)
- [85: How do you prioritize accessibility issues?](#85-how-do-you-prioritize-accessibility-issues)
- [86: What is an accessibility statement review cycle?](#86-what-is-an-accessibility-statement-review-cycle)
- [87: What should an accessibility statement list?](#87-what-should-an-accessibility-statement-list)
- [88: What is the EAA enforcement model?](#88-what-is-the-eaa-enforcement-model)
- [89: What is a "reasonable accommodation" in accessibility law?](#89-what-is-a-reasonable-accommodation-in-accessibility-law)
- [90: What is the difference between "undue burden" and "fundamental alteration"?](#90-what-is-the-difference-between-undue-burden-and-fundamental-alteration)
- [91: How do you test color for color blindness?](#91-how-do-you-test-color-for-color-blindness)
- [92: What is a cognitive accessibility concern?](#92-what-is-a-cognitive-accessibility-concern)
- [93: What is WCAG 1.4.3 Contrast Minimum?](#93-what-is-wcag-143-contrast-minimum)
- [94: What is a common audit finding for forms?](#94-what-is-a-common-audit-finding-for-forms)
- [95: What is an accessible PDF in an audit?](#95-what-is-an-accessible-pdf-in-an-audit)
- [96: What is a "reasonable" time for fixing issues after an audit?](#96-what-is-a-reasonable-time-for-fixing-issues-after-an-audit)
- [97: What does a document of conformance look like?](#97-what-does-a-document-of-conformance-look-like)
- [98: What is an accessibility bug bounty?](#98-what-is-an-accessibility-bug-bounty)
- [99: What is the link between accessibility law and public procurement?](#99-what-is-the-link-between-accessibility-law-and-public-procurement)
- [100: How do you explain the difference between a legal requirement and a best practice?](#100-how-do-you-explain-the-difference-between-a-legal-requirement-and-a-best-practice)

### Advanced Questions (101-150)

- [101: How do you map a WCAG 2.2 audit to EN 301 549 clauses?](#101-how-do-you-map-a-wcag-22-audit-to-en-301-549-clauses)
- [102: Why does an audit need both the WCAG level and the scope of the standard?](#102-why-does-an-audit-need-both-the-wcag-level-and-the-scope-of-the-standard)
- [103: How do you handle third-party content in an audit?](#103-how-do-you-handle-third-party-content-in-an-audit)
- [104: What is the risk of a single-page app to accessibility?](#104-what-is-the-risk-of-a-single-page-app-to-accessibility)
- [105: How do you test focus management in a modal dialog?](#105-how-do-you-test-focus-management-in-a-modal-dialog)
- [106: What is the risk of custom components that replace native controls?](#106-what-is-the-risk-of-custom-components-that-replace-native-controls)
- [107: How do you test a complex data table for accessibility?](#107-how-do-you-test-a-complex-data-table-for-accessibility)
- [108: What is the role of the accessibility tree in testing?](#108-what-is-the-role-of-the-accessibility-tree-in-testing)
- [109: How would you write a test that checks focus order in Playwright?](#109-how-would-you-write-a-test-that-checks-focus-order-in-playwright)
- [110: How do you write a test that checks the accessible name of a button?](#110-how-do-you-write-a-test-that-checks-the-accessible-name-of-a-button)
- [111: What are the limits of automated testing for accessibility law?](#111-what-are-the-limits-of-automated-testing-for-accessibility-law)
- [112: How do you set a testing budget for a large site?](#112-how-do-you-set-a-testing-budget-for-a-large-site)
- [113: What is a continuous accessibility pipeline?](#113-what-is-a-continuous-accessibility-pipeline)
- [114: How do you stop a new accessibility regression from merging?](#114-how-do-you-stop-a-new-accessibility-regression-from-merging)
- [115: What is the risk of design tokens and color contrast?](#115-what-is-the-risk-of-design-tokens-and-color-contrast)
- [116: How do you handle accessibility in a design system?](#116-how-do-you-handle-accessibility-in-a-design-system)
- [117: What is a "tested with real assistive technology" claim?](#117-what-is-a-tested-with-real-assistive-technology-claim)
- [118: How do you handle an accessibility lawsuit that names your site?](#118-how-do-you-handle-an-accessibility-lawsuit-that-names-your-site)
- [119: What is a consent decree in accessibility cases?](#119-what-is-a-consent-decree-in-accessibility-cases)
- [120: How do you measure the real-world accessibility of a product?](#120-how-do-you-measure-the-real-world-accessibility-of-a-product)
- [121: How does accessibility affect security and privacy compliance?](#121-how-does-accessibility-affect-security-and-privacy-compliance)
- [122: What is the role of accessibility in legal review of AI features?](#122-what-is-the-role-of-accessibility-in-legal-review-of-ai-features)
- [123: What is a claim based on partial conformance?](#123-what-is-a-claim-based-on-partial-conformance)
- [124: How do you handle a conflict between a legal standard and a design choice?](#124-how-do-you-handle-a-conflict-between-a-legal-standard-and-a-design-choice)
- [125: How do you keep accessibility work in the sprint without slowing releases?](#125-how-do-you-keep-accessibility-work-in-the-sprint-without-slowing-releases)
- [126: How do you structure an accessibility team in a large company?](#126-how-do-you-structure-an-accessibility-team-in-a-large-company)
- [127: What is the role of training in accessibility compliance?](#127-what-is-the-role-of-training-in-accessibility-compliance)
- [128: How do you check a vendor's accessibility claim before you buy?](#128-how-do-you-check-a-vendors-accessibility-claim-before-you-buy)
- [129: What should a contract say about accessibility?](#129-what-should-a-contract-say-about-accessibility)
- [130: How do you handle a legacy product that cannot be fully fixed?](#130-how-do-you-handle-a-legacy-product-that-cannot-be-fully-fixed)
- [131: What is the role of a user research panel with disabled users?](#131-what-is-the-role-of-a-user-research-panel-with-disabled-users)
- [132: How do you measure accessibility across a mobile app?](#132-how-do-you-measure-accessibility-across-a-mobile-app)
- [133: What are the EAA rules for mobile apps?](#133-what-are-the-eaa-rules-for-mobile-apps)
- [134: What is the difference between an EAA service and a product?](#134-what-is-the-difference-between-an-eaa-service-and-a-product)
- [135: How do you handle accessibility in a multi-country EU rollout?](#135-how-do-you-handle-accessibility-in-a-multi-country-eu-rollout)
- [136: What is the difference between a directive and a regulation in the EU?](#136-what-is-the-difference-between-a-directive-and-a-regulation-in-the-eu)
- [137: What is the risk of a claim that a site is "WCAG compliant" with no proof?](#137-what-is-the-risk-of-a-claim-that-a-site-is-wcag-compliant-with-no-proof)
- [138: What does a safe accessibility claim look like?](#138-what-does-a-safe-accessibility-claim-look-like)
- [139: How do you handle an accessibility complaint from a customer?](#139-how-do-you-handle-an-accessibility-complaint-from-a-customer)
- [140: What is an accessibility dashboard for leaders?](#140-what-is-an-accessibility-dashboard-for-leaders)
- [141: What are the common legal risks for a small business?](#141-what-are-the-common-legal-risks-for-a-small-business)
- [142: How do you keep accessibility records for audits?](#142-how-do-you-keep-accessibility-records-for-audits)
- [143: What is the role of the accessibility statement in the EAA?](#143-what-is-the-role-of-the-accessibility-statement-in-the-eaa)
- [144: How do you handle an accessibility issue in a third-party library?](#144-how-do-you-handle-an-accessibility-issue-in-a-third-party-library)
- [145: What is the impact of server-side rendering on accessibility?](#145-what-is-the-impact-of-server-side-rendering-on-accessibility)
- [146: How do you handle captions and transcripts for live events?](#146-how-do-you-handle-captions-and-transcripts-for-live-events)
- [147: What is the role of plain language in accessibility compliance?](#147-what-is-the-role-of-plain-language-in-accessibility-compliance)
- [148: How do you handle a dispute over whether a site is accessible?](#148-how-do-you-handle-a-dispute-over-whether-a-site-is-accessible)
- [149: What questions should you ask in an accessibility interview for a senior role?](#149-what-questions-should-you-ask-in-an-accessibility-interview-for-a-senior-role)
- [150: How would you plan accessibility compliance for a new national service launch in the EU and the US?](#150-how-would-you-plan-accessibility-compliance-for-a-new-national-service-launch-in-the-eu-and-the-us)

---

# Easy Questions (1-50)

## 1: What is web accessibility?

Web accessibility means that people with disabilities can perceive, understand, navigate and use websites and apps. Disabilities include blindness, low vision, deafness, motor impairments, cognitive and learning disabilities, and temporary conditions like a broken arm. Accessible sites work with screen readers, keyboards, voice control and other assistive technology.

## 2: What does WCAG stand for and who publishes it?

WCAG stands for Web Content Accessibility Guidelines. The World Wide Web Consortium (W3C) publishes it through its Web Accessibility Initiative (WAI). WCAG is the most common technical standard that laws point to when they talk about accessible websites.

## 3: What are the four principles of WCAG?

WCAG is built on four principles, often shortened to POUR. Content must be Perceivable, Operable, Understandable and Robust. Each guideline and success criterion falls under one of these four principles.

## 4: What are the WCAG conformance levels?

WCAG has three levels: A, AA and AAA. Level A covers the most basic requirements. Level AA is the level most laws and procurement rules ask for. Level AAA is the highest level, and W3C says it is not realistic to require it for a whole site in every case.

## 5: Which WCAG version do most laws ask for today?

Most laws and rules ask for WCAG 2.1 Level AA or WCAG 2.2 Level AA. WCAG 2.2 was published as a W3C Recommendation on October 5, 2023. It keeps every WCAG 2.1 success criterion except 4.1.1 Parsing, which was removed, and it adds nine new criteria.

## 6: What is a success criterion?

A success criterion is a testable statement in WCAG. For example, 1.1.1 Non-text Content says that images need a text alternative. Each success criterion has a number, a level and a short description, and testers check a page against each one.

## 7: What is the ADA?

The ADA is the Americans with Disabilities Act, a United States federal civil rights law passed in 1990. It bans discrimination against people with disabilities. Courts and agencies have applied it to websites, though the law itself does not name WCAG.

## 8: What is the difference between ADA Title II and Title III?

Title II covers state and local governments, and their websites and apps. Title III covers private businesses that are open to the public, such as shops, hotels and banks. Title III websites are mostly handled through lawsuits and court decisions, while Title II has a rule from the Department of Justice (DOJ).

## 9: What is Section 508?

Section 508 is part of the US Rehabilitation Act of 1973. It requires federal agencies to make their electronic and information technology accessible to people with disabilities. The 2017 refresh of the rule points to WCAG 2.0 Level A and AA.

## 10: What is the European Accessibility Act?

The European Accessibility Act (EAA) is an EU directive, Directive (EU) 2019/882. It sets accessibility rules for many products and services, including e-commerce, banking, e-books, transport tickets and some apps. Member states had to turn it into national law, and most rules have applied since June 28, 2025.

## 11: What is EN 301 549?

EN 301 549 is a European standard for accessibility of ICT products and services. It covers websites, software, hardware, documents and more. For web content, it uses WCAG as its base, so meeting WCAG is the main part of meeting EN 301 549.

## 12: What is a VPAT?

A VPAT is a Voluntary Product Accessibility Template. It is a form that a vendor fills in to say how well its product meets Section 508 and other standards. Buyers read VPATs when they compare products.

## 13: What is an ACR?

An ACR is an Accessibility Conformance Report. It is the filled-in report that follows the VPAT format and maps the product to a standard such as EN 301 549 or WCAG. In the EU, many buyers ask for an ACR instead of a US-style VPAT.

## 14: What is an accessibility statement?

An accessibility statement is a page on a website that says how accessible the site is. It lists the standard the site aims for, the parts that do not meet it, and how to contact the owner to ask for help or report a barrier. In the EU, public sector sites and the EAA both require a statement.

## 15: What is an accessibility audit?

An accessibility audit is a check of a site or app against a standard such as WCAG. It can be automated, manual or both. A good audit includes tests with real assistive technology and a report with each issue, the WCAG criterion it breaks and how to fix it.

## 16: Name three common automated accessibility testing tools.

axe DevTools, Lighthouse and WAVE are common automated checkers. Automated tools can usually find only about a third of accessibility issues, so they must be combined with manual testing. The axe-core library can also run inside your own tests.

## 17: What is a screen reader?

A screen reader reads the content of a page out loud or sends it to a braille display. Common screen readers are NVDA and JAWS on Windows, VoiceOver on macOS and iOS, and TalkBack on Android. Developers should test with at least one of them.

## 18: What does "keyboard accessible" mean?

A page is keyboard accessible when every feature works with the keyboard alone. Users can reach each control with Tab and Shift+Tab, activate it with Enter or Space, and never get stuck in one place. People who cannot use a mouse rely on this.

## 19: What is alt text?

Alt text is a text alternative for an image. Screen readers read it instead of the image. In HTML it is the alt attribute on an img element. Decorative images should have an empty alt attribute, like alt="", so screen readers skip them.

## 20: What is a color contrast ratio?

Contrast ratio is the difference in brightness between text and its background. WCAG 2.2 Level AA asks for at least 4.5 to 1 for normal text and 3 to 1 for large text. Level AAA asks for 7 to 1 for normal text.

## 21: What are captions?

Captions are text versions of the spoken words and important sounds in a video. They help deaf and hard-of-hearing users and also people in noisy places. WCAG 1.2.2 asks for captions on prerecorded video with audio at Level A.

## 22: What is a transcript?

A transcript is a full text version of an audio or video recording. It includes spoken words and important sounds. WCAG 1.2.1 asks for an alternative for prerecorded audio-only and video-only content.

## 23: What is an ARIA attribute and when should you use it?

ARIA stands for Accessible Rich Internet Applications. ARIA attributes such as aria-expanded, aria-label and role add meaning for assistive technology. The first rule of ARIA says to use a native HTML element when one exists, such as a button, instead of adding a role to a div.

## 24: What is focus visible?

Focus visible means the element with keyboard focus shows a clear indicator, like an outline. WCAG 2.4.7 Focus Visible asks for this at Level AA. Removing the outline with CSS and giving no replacement breaks this rule.

## 25: What does "skip link" mean?

A skip link is a link at the top of a page that lets keyboard users jump past the navigation to the main content. It is a common fix for WCAG 2.4.1 Bypass Blocks. It is usually hidden until it gets focus.

## 26: What is a heading structure and why does it matter?

Headings like h1, h2 and h3 give a page an outline. Screen reader users jump between headings to scan a page. Good heading structure has one h1 for the page title and does not skip levels just to get a certain font size.

## 27: What is a form label and why is it required?

A label tells the user what a form field is for. Each input needs a label that is linked to it, usually with the for attribute on the label. WCAG 3.3.2 Labels or Instructions and 1.3.1 Info and Relationships cover this.

## 28: What is a WCAG failure versus a technique?

A success criterion is a requirement, and a technique is a way to meet it. W3C publishes many sufficient techniques and common failures. A site can use a different method than the listed techniques as long as it meets the success criterion.

## 29: What is the difference between accessibility and usability?

Usability is how easy a product is for most people to use. Accessibility makes sure people with disabilities can use it at all. A site can be easy to use for most people and still be blocked for a screen reader user, so the two overlap but are not the same.

## 30: What does "text resize" mean in WCAG?

WCAG 1.4.4 Resize Text asks that text can be scaled to 200 percent without losing content or function. Users with low vision often set a larger text size in their browser. Pages with fixed heights and clipped text fail this rule.

## 31: What is a reflow requirement?

WCAG 1.4.10 Reflow asks that content works at a width of 320 CSS pixels without the user scrolling in two directions. This helps people who zoom in a lot. Responsive layouts with flexbox or grid usually handle this well.

## 32: What is an accessible name?

The accessible name is the text that assistive technology reads for a control, such as a button or link. It comes from the content, a label, aria-label or aria-labelledby. A button with only an icon and no name reads as just "button", which is not useful.

## 33: What is the role of a link versus a button?

A link goes to a new place, and a button does something on the current page, such as opening a dialog or submitting a form. Screen readers tell users which is which. Using a div with a click handler instead of a button removes keyboard and screen reader support unless you add a lot of extra code.

## 34: What is a live region?

A live region is an area on a page that screen readers announce when its content changes, without moving focus. You create one with aria-live, for example aria-live="polite". Use it for status messages such as "Item added to cart".

## 35: What does "polite" versus "assertive" mean for live regions?

A polite live region waits until the screen reader finishes its current speech before it announces the update. An assertive live region interrupts the current speech. Most updates should be polite, and assertive is only for urgent messages such as errors that block the user.

## 36: What is a landmark region?

A landmark is a region such as header, nav, main, footer or aside. Screen reader users jump between landmarks to move around a page quickly. Use real HTML elements for landmarks before you add role attributes.

## 37: What is WCAG 2.5.8 Target Size (Minimum)?

It is a new WCAG 2.2 criterion at Level AA. It asks that pointer targets such as buttons are at least 24 by 24 CSS pixels. There are exceptions for targets that have enough space around them, targets inside a sentence and targets where the size is set by the browser.

## 38: What is a keyboard trap?

A keyboard trap happens when focus goes into a part of the page, such as a modal or an embedded widget, and the user cannot leave it with the keyboard. WCAG 2.1.2 No Keyboard Trap is a Level A requirement. Modal dialogs must trap focus while they are open but must let the user close them with Escape.

## 39: What is a timeout in accessibility terms?

Some pages end a session after a set time. WCAG 2.2.1 Timing Adjustable asks that users can turn off, adjust or extend the time limit. Users with slower reading or motor speed may need more time before the session closes.

## 40: What is a CAPTCHA issue under WCAG?

Many CAPTCHAs ask users to solve puzzles that screen readers or people with cognitive disabilities cannot solve. Success criterion 3.3.8 Accessible Authentication (Minimum) is a new Level AA criterion in WCAG 2.2. It asks that login steps do not need a cognitive function test, unless there is an alternative or help with the test.

## 41: What is WCAG 2.4.11 Focus Not Obscured (Minimum)?

It is a new WCAG 2.2 criterion at Level AA. It asks that a focused element is not completely hidden by other content, like a sticky header or a cookie banner. Partial hiding is allowed under the minimum level.

## 42: What is WCAG 3.3.7 Redundant Entry?

It is a new WCAG 2.2 criterion at Level A. A multi-step process should not ask users to type the same information again in the same session. The site can auto-fill the data or let the user pick from the data they already gave.

## 43: What is WCAG 2.5.7 Dragging Movements?

It is a new WCAG 2.2 criterion at Level AA. Any action that uses dragging, such as a slider or a drag-and-drop list, must also work with a single pointer click or tap. Dragging is hard for people with motor disabilities.

## 44: What is WCAG 3.2.6 Consistent Help?

It is a new WCAG 2.2 criterion at Level A. If a site has help options such as a contact link or a chat button, they must be in the same place on each page. This helps users find help without searching.

## 45: What is WCAG 4.1.1 Parsing and why was it removed?

Parsing said that HTML must be well-formed, with no duplicate IDs and correct nesting. It was removed from WCAG 2.2 because browsers and assistive technology handle broken markup in a more consistent way now. Parsing errors can still cause other failures, so valid HTML is still good practice.

## 46: What is a PDF accessibility issue?

PDFs often have no tags, so screen readers cannot tell headings, lists or tables apart. A PDF can be tagged and still fail if the reading order is wrong. Many EU and US rules cover PDFs in the same way as web pages, so PDFs need the same care as HTML.

## 47: What is "accessible by default"?

It means building accessibility into the product from the start instead of fixing it at the end. Teams pick accessible components, write tests and include disabled users in design research. It is cheaper than fixing a finished product.

## 48: What is an accessibility statement's contact requirement?

A good statement gives a way for users to tell the owner about a barrier. This is often an email, a form or a phone number. The EU and many public bodies expect this contact route as part of the statement.

## 49: What is a disability inclusion review?

It is a review in which people with disabilities test a product, often with assistive technology, and report problems. It adds real user feedback to automated tests and expert reviews. Paid testing with disabled users is a good practice that many teams use.

## 50: Why do lawyers and product teams both care about accessibility?

Lawyers care because laws and lawsuits can require accessible sites and make inaccessible sites a legal risk. Product teams care because accessible sites reach more users, work better on mobile and support search engines and automated testing. Both groups get more value when accessibility is part of normal work.

# Moderate Questions (51-100)

## 51: How does the ADA Title II web rule work?

In April 2024 the DOJ issued a final rule under Title II. It says state and local government web content and mobile apps must meet WCAG 2.1 Level AA. The rule covers content the government controls, and some exceptions apply, such as certain archived content and some third-party content.

## 52: What are the Title II compliance dates after the 2026 change?

The DOJ issued an interim final rule on April 20, 2026. It moved the original dates back by one year. For entities with a population of 50,000 or more, one law firm summary gives April 26, 2027. Smaller entities get a later date. Check the Federal Register text before you rely on any date, because summaries disagree on the details.

## 53: Does the Title II rule change the WCAG version?

No. The 2026 change moved the deadlines, not the standard. The technical standard is still WCAG 2.1 Level AA. Any DOJ move to WCAG 2.2 would need a new rulemaking step.

## 54: Who decides whether a site is covered by Title III?

Title III has no DOJ web rule yet. Courts decide case by case whether a website is a place of public accommodation. Some federal circuits have said a website must be tied to a physical location to count, while other courts have read the law more broadly. The result is uneven.

## 55: What is an ADA demand letter?

A demand letter is a letter from a lawyer or a plaintiff's firm to a business. It names accessibility problems on the site and asks for a fix, often with a settlement payment. Many lawsuits start with a letter, and a fast, documented fix can often close the matter.

## 56: What is the difference between WCAG 2.1 and WCAG 2.2 for legal purposes?

WCAG 2.2 keeps the 2.1 criteria, except 4.1.1 Parsing, and adds nine new criteria. Many laws still point to 2.1 because they were written before 2.2 existed. A team that meets 2.2 Level AA usually also meets 2.1 Level AA, though the removed Parsing criterion is one exception to think about.

## 57: What is Section 508 and how does it relate to WCAG?

Section 508 applies to federal agencies and to the products they buy. The 2017 refresh points to WCAG 2.0 Level A and AA through its own technical standards. Many government buyers in the US also ask vendors for a VPAT that shows Section 508 conformance.

## 58: What is a VPAT in a procurement process?

Procurement teams ask vendors for a VPAT to compare products. The VPAT lists each criterion and marks it as Supports, Partially Supports, Does Not Support or Not Applicable. A vague or empty VPAT is a warning sign, so buyers often test the product themselves.

## 59: What is an accessibility conformance claim?

It is a statement that a product meets a standard. Claims should be specific, state the standard and version, and state the scope. A claim such as "fully accessible" without a standard has no legal weight and can count as a misleading claim.

## 60: What does "conformance" mean in the EAA?

The EAA asks products and services to meet the accessibility requirements in its Annex I. Conformance is shown in a few ways, such as following harmonised standards, using a common specification or doing a self-assessment. Companies must keep documentation that proves conformance.

## 61: What is a harmonised standard?

A harmonised standard is a European standard that the European Commission has listed in the Official Journal of the EU. Following it gives a presumption of conformity with the law. EN 301 549 v3.2.1 is the version that has been harmonised for the EAA, and the newer v4.1.1 needs to be listed in the Official Journal before it has the same legal effect.

## 62: What are the EAA product and service categories?

The EAA covers consumer products such as computers, phones, e-readers and ATMs. It also covers services such as e-commerce, banking, e-books, audiovisual media, transport ticketing and emergency calls. The rules apply to businesses that sell these products or services in the EU.

## 63: Are microenterprises exempt from the EAA?

Yes. Microenterprises are exempt from the EAA under the directive. A microenterprise has fewer than 10 staff and either an annual turnover or balance sheet total of 2 million euros or less. This exemption is narrow and most teams check with counsel before they rely on it.

## 64: What is the EN 301 549 v4.1.1 update?

EN 301 549 v4.1.1 was published in September 2026 by ETSI, CEN and CENELEC. It moves its web requirements from WCAG 2.1 to WCAG 2.2 and adds an annex that maps the standard to the EAA. Until the Commission lists it in the Official Journal, the legal presumption still rests on v3.2.1.

## 65: What is WCAG 3 and what is its status?

WCAG 3 is the next major version of the W3C accessibility guidelines. It is still a working draft and not a W3C Recommendation. The W3C has said it will take a few more years to finish, and that WCAG 2.x will remain in use for several years after WCAG 3 is final.

## 66: How is WCAG 3 different from WCAG 2?

WCAG 3 uses a different structure. It moves from pass or fail success criteria to outcomes and a scoring model, and it covers more types of content and tools. The current draft has many items still in exploration, so teams should not build their compliance plans around it yet.

## 67: What should a team do about WCAG 3 today?

Keep building to WCAG 2.2 Level AA, which is the level most laws use now. Watch the W3C WAI updates and test with real users. Do not promise WCAG 3 conformance to customers or buyers yet, because the criteria will still change.

## 68: What are the main changes in WCAG 2.2 Level AA that teams notice first?

Teams usually notice Focus Not Obscured, Target Size (Minimum), Dragging Movements and Accessible Authentication (Minimum). These criteria affect sticky headers, small icon buttons, drag-and-drop lists and login forms. They are the most likely to show up in an audit.

## 69: What is WCAG 2.4.12 Focus Not Obscured (Enhanced)?

It is a WCAG 2.2 criterion at Level AAA. It asks that a focused element is not hidden at all by other content. The AA version only asks for a partial reveal. Teams that aim for AA usually treat the enhanced version as a stretch goal.

## 70: What is WCAG 2.4.13 Focus Appearance?

It is a WCAG 2.2 criterion at Level AAA. It sets a minimum size and contrast for the focus indicator. Teams that style focus rings carefully often meet this without extra effort.

## 71: What is WCAG 3.3.9 Accessible Authentication (Enhanced)?

It is a WCAG 2.2 criterion at Level AAA. It removes the exception for object recognition and personal content in login steps. Few sites meet it because many login flows still use image-based checks.

## 72: What does "conformance claim" mean for a partial site?

A site can say it conforms to a standard only for the pages it covers. A partial claim should say which pages or features are in scope. Hiding out-of-scope parts makes the claim misleading.

## 73: What is an accessibility audit scope?

The scope is the list of pages, flows, templates and features that the audit covers. A good scope includes the main user journeys, such as sign-up, checkout and search. Sampling a few pages is not enough to claim full conformance.

## 74: How do you run an audit with automated tools?

Run a tool such as axe-core on each page in a list of URLs. Save the results, group issues by WCAG criterion and fix the highest-impact issues first. Automated tools catch things like missing alt text and low contrast but miss problems such as confusing focus order.

## 75: Show a simple axe-core check in Node.js with Playwright.

This example opens a page and runs axe-core on it. It fails if the scan finds any WCAG 2.0, 2.1 or 2.2 Level A or AA violations.

```javascript
import { chromium } from "playwright";
import AxeBuilder from "@axe-core/playwright";

const browser = await chromium.launch();
const page = await browser.newPage();
await page.goto("https://example.com/");

const results = await new AxeBuilder({ page })
  .withTags(["wcag2a", "wcag2aa", "wcag21a", "wcag21aa", "wcag22aa"])
  .analyze();

if (results.violations.length > 0) {
  for (const v of results.violations) {
    console.log(v.id, v.impact, v.help, v.nodes.length);
  }
  process.exitCode = 1;
}

await browser.close();
```

## 76: What is a manual accessibility test?

A manual test is a check done by a person who uses the site with a keyboard, a screen reader, zoom or speech input. It finds problems that automated tools miss, such as a confusing reading order or a modal that does not return focus. Manual tests are the main part of a real audit.

## 77: What is a screen reader test script?

It is a short list of tasks, such as "find the search box, submit a query and open the first result", run with a screen reader. Testers note what the reader says and whether the task can be done. A script makes results repeatable across testers.

## 78: What is the difference between a VPAT and an audit?

A VPAT is a self-reported claim from the vendor. An audit is an independent or internal check of the product against a standard. Buyers should ask for an audit or test results, because a VPAT can be filled in with optimistic answers.

## 79: What is a third-party accessibility overlay?

An overlay is a script that adds an accessibility toolbar or automatic fixes to a site. Vendors often promise that it makes a site compliant. Overlays cannot fix the underlying code, so they often miss real barriers and can get in the way of assistive technology.

## 80: What did the FTC do about accessiBe?

In January 2025 the FTC proposed a settlement with accessiBe, a maker of an accessibility overlay. The FTC said its claims that the tool made websites WCAG compliant were false or unsupported. The final order in April 2025 required a $1 million payment and bans claims that its automated product makes sites compliant, unless it has evidence.

## 81: Why do disability advocates criticize overlays?

Many disability advocates say overlays are a poor replacement for real accessibility work. Some tools change the page in ways that break screen readers, and some users turn them off because they interfere with their own tools. Advocates also say overlays give companies a false sense of safety.

## 82: What is a lawsuit risk from using an overlay?

Using an overlay does not protect a site from lawsuits. Courts and plaintiffs look at the site's actual code and user experience. Some lawsuits have named overlay vendors and their customers, so a company that relies on an overlay can still face claims.

## 83: How do you explain to a manager why overlays are not enough?

Explain that an overlay sits on top of the page and cannot fix the code underneath. Many barriers, such as missing form labels or broken keyboard flows, need changes in the source. Real fixes cost less over time than handling repeated complaints and claims that an overlay does not stop.

## 84: What is a remediation plan?

A remediation plan lists each audit issue, the WCAG criterion it breaks, its severity, the owner and the target date. It sets priorities so the highest-risk barriers are fixed first. It also gives a record that the company is working on the problem.

## 85: How do you prioritize accessibility issues?

Start with issues that block a task, such as a keyboard trap or a form that cannot be submitted. Then fix issues that confuse users, such as bad labels or unclear errors. Cosmetic issues come last. Also fix the same problem in shared components so it stops showing up across pages.

## 86: What is an accessibility statement review cycle?

An accessibility statement should be reviewed on a regular schedule and after big site changes. Many teams review it once a year and update the date and the list of known issues. A statement that has not changed in years signals that the site has not been checked.

## 87: What should an accessibility statement list?

It should name the standard, such as WCAG 2.2 Level AA, state the conformance status, and list the known issues and parts out of scope. It should also give the date of the last review, a contact route and a path to report barriers or ask for another format.

## 88: What is the EAA enforcement model?

The EAA is enforced by national market surveillance authorities in each member state. Each country sets its own penalties, which must be effective, proportionate and dissuasive. Consumers can also complain, and some countries allow groups to bring cases.

## 89: What is a "reasonable accommodation" in accessibility law?

Reasonable accommodation is a term from US employment law under Title I of the ADA and from other civil rights laws. It means a change that lets a person with a disability do a job or use a service, unless it causes undue hardship. For websites, the term is less common than the idea of equal access.

## 90: What is the difference between "undue burden" and "fundamental alteration"?

Both are defenses that some laws allow. Undue burden means a change is too costly or disruptive for an entity to handle. Fundamental alteration means a change would change the nature of the service or program. Do not assume these defenses will cover a web problem, and check with counsel before you use one.

## 91: How do you test color for color blindness?

Test that color is not the only way to show information, such as an error shown only in red. WCAG 1.4.1 Use of Color asks for this at Level A. Check the page with a color blindness simulator and make sure icons or text labels also show the state.

## 92: What is a cognitive accessibility concern?

Cognitive disabilities affect memory, attention, reading and problem solving. Good design uses clear language, consistent layouts, clear error messages and time to finish tasks. WCAG has few criteria for cognitive needs, so the COGA guidance from W3C adds more detail.

## 93: What is WCAG 1.4.3 Contrast Minimum?

It is a Level AA criterion. It asks for a contrast ratio of at least 4.5 to 1 for normal text and 3 to 1 for large text. The rule applies to text images and text on backgrounds, with some exceptions for logos and decoration.

## 94: What is a common audit finding for forms?

Teams often find inputs with no label, error messages that are not linked to the field, and required fields marked only with color or an asterisk with no explanation. Fixing these usually takes little code and removes many issues.

## 95: What is an accessible PDF in an audit?

An accessible PDF is tagged, has a logical reading order, uses alt text for images and has clear headings and table headers. Scanned PDFs without text fail most checks. Many teams replace PDFs with HTML pages where they can.

## 96: What is a "reasonable" time for fixing issues after an audit?

There is no legal rule for the fix time in general. Teams usually fix critical blockers first, often within weeks, and address the rest on a set schedule. The fix plan should be written down and shared with the people who can change it.

## 97: What does a document of conformance look like?

It is a record of the audit scope, the standard, the test dates, the testers, the tools, the results and the fixes made. It supports a conformance claim and helps in procurement and legal reviews. Keep it with the product's release notes or compliance records.

## 98: What is an accessibility bug bounty?

It is a program where outside testers get a reward for reporting accessibility bugs. Some companies run one to find barriers that internal teams miss. It works best after the basic audit work is done.

## 99: What is the link between accessibility law and public procurement?

Many governments buy software only if it meets an accessibility standard, such as Section 508 or EN 301 549. The buyer may ask for a VPAT or ACR and may test the product. Failing procurement can cost a vendor a large contract, even if no lawsuit happens.

## 100: How do you explain the difference between a legal requirement and a best practice?

A legal requirement is something the law says you must do, such as meeting WCAG 2.1 Level AA for government sites. A best practice is good work that the law does not require, such as adding a plain language summary. Teams should meet the legal requirement first, then use best practices to go further.

# Advanced Questions (101-150)

## 101: How do you map a WCAG 2.2 audit to EN 301 549 clauses?

EN 301 549 has its own clause numbers, such as 9 for web content. For web pages, each WCAG 2.x success criterion maps to a clause in EN 301 549. Use the mapping table in the standard and record both numbers in the audit report. This lets one audit answer a buyer who asks for EN 301 549 and a lawyer who asks about WCAG.

## 102: Why does an audit need both the WCAG level and the scope of the standard?

A claim is only as good as its scope. A site can meet WCAG 2.2 AA on its public pages and still fail in its logged-in area. The audit should list which pages, states and user flows are covered. The scope should match the claim in the accessibility statement.

## 103: How do you handle third-party content in an audit?

Third-party widgets such as payment forms, maps and chat often create barriers. Some laws exclude third-party content in certain cases, but the site owner still has a duty when it chooses the widget. Test the embedded content in place, ask the vendor for its ACR and keep a record of the vendor's answers.

## 104: What is the risk of a single-page app to accessibility?

Single-page apps change content without a full page load. Screen readers may not announce the new view, and focus may stay on a removed element. The fix is to move focus to the new heading or main region after a route change and to use a live region for status messages.

## 105: How do you test focus management in a modal dialog?

When a modal opens, focus should move inside it, usually to the first useful control or the heading. Tab should cycle inside the dialog, Escape should close it and focus should return to the button that opened it. Test each step with the keyboard and a screen reader. The native dialog element gives much of this for free when used with showModal().

## 106: What is the risk of custom components that replace native controls?

Custom selects, date pickers and tabs often lose keyboard and screen reader support. They need correct roles, states and key handling from the ARIA Authoring Practices Guide. Most of the time a native element, with some styling, is a safer choice. Custom widgets need the most testing of any part of a site.

## 107: How do you test a complex data table for accessibility?

Use a real table element with th elements and a scope attribute or headers association. Complex tables with merged cells need extra care. Test that a screen reader reads each cell with its row and column headers. Avoid using a table only for layout.

## 108: What is the role of the accessibility tree in testing?

The accessibility tree is the structure browsers build from the DOM and pass to assistive technology. Tools such as Chrome DevTools show the accessible name, role and state of each element. Testing the tree helps find cases where the HTML looks right but the name or role is wrong.

## 109: How would you write a test that checks focus order in Playwright?

This example tabs through the first few focusable elements and records their labels. Compare the list with the expected order, which should follow the visual reading order.

```javascript
import { test, expect } from "@playwright/test";

test("focus order follows the visual order on the sign-up page", async ({
  page,
}) => {
  await page.goto("/sign-up");

  const order = [];
  for (let i = 0; i < 5; i++) {
    await page.keyboard.press("Tab");
    order.push(
      await page.evaluate(() => {
        const el = document.activeElement;
        return el.getAttribute("aria-label") || el.textContent.trim() || el.id;
      }),
    );
  }

  expect(order).toEqual([
    "Email",
    "Password",
    "Show password",
    "Sign up",
    "Log in",
  ]);
});
```

## 110: How do you write a test that checks the accessible name of a button?

Playwright gives you role-based locators. The test below checks that a button has the accessible name the design needs. It fails if the name is missing or wrong, which is a common WCAG 4.1.2 Name, Role, Value problem.

```javascript
import { test, expect } from "@playwright/test";

test("close button has an accessible name", async ({ page }) => {
  await page.goto("/product/42");
  await expect(page.getByRole("button", { name: "Close cart" })).toBeVisible();
});
```

## 111: What are the limits of automated testing for accessibility law?

Automated tools find some issues, such as missing alt text and low contrast, but not all of them. They cannot tell if alt text is meaningful or if a reading order makes sense. Courts and regulators expect a mix of automated and manual testing, and a claim based only on an automated scan is weak.

## 112: How do you set a testing budget for a large site?

Start with the pages and flows that bring the most users or hold the most risk, such as sign-up, checkout and account pages. Automate checks in the build and run manual tests on each major release. Keep a regression list of fixed issues so they do not come back.

## 113: What is a continuous accessibility pipeline?

It is a set of automated checks that run in the continuous integration (CI) system on each pull request. The pipeline runs axe-core on key pages, lints templates for missing labels and blocks merges that add new serious issues. Manual audits still run on a schedule.

## 114: How do you stop a new accessibility regression from merging?

Set a baseline of known issues and fail the build when new violations appear. Store the baseline in a file, and remove entries as they are fixed. This stops the count from growing while the team works down the old backlog.

## 115: What is the risk of design tokens and color contrast?

A design token system can make a color look fine in one place and fail in another, because the same token is used on a different background. Check the contrast of each token pair that is used together, not only the colors in isolation. Automated checks in design tools can catch many of these.

## 116: How do you handle accessibility in a design system?

Build accessible components once and reuse them in every product. Document the keyboard behavior, states and ARIA usage for each component. Test each component in isolation and in real pages. A design system with accessible defaults saves many audit findings.

## 117: What is a "tested with real assistive technology" claim?

It means the team tested with real screen readers, voice control and keyboard setups, not just with a tool. Testing should include the common pairs such as NVDA with Firefox, JAWS with Chrome, and VoiceOver with Safari. A claim should name the tools and versions used.

## 118: How do you handle an accessibility lawsuit that names your site?

Speak with counsel right away and keep records of the audit work, fixes and the timeline. Do not ignore the letter or delete logs. A fast, documented fix plan often helps in settlement talks. Many lawsuits end with an agreement to fix the site and report on progress over time.

## 119: What is a consent decree in accessibility cases?

A consent decree is a court-approved agreement in which the defendant agrees to fix problems and report on its work. It often sets deadlines, an external audit and penalties if the fixes do not happen. Government agencies and large companies have signed these after cases under Title II and Title III.

## 120: How do you measure the real-world accessibility of a product?

Use a mix of metrics, such as the number of open WCAG issues by severity, the time to fix a blocker, the share of pages tested in the last year and the results of user testing. Track trends over several releases, not one scan. Support tickets about access problems are also useful signals.

## 121: How does accessibility affect security and privacy compliance?

Some accessibility fixes, such as larger touch targets or clearer errors, also help security. Accessible login (success criterion 3.3.8) favors password managers and passkeys over puzzle-based CAPTCHAs. Privacy rules and accessibility rules both push teams to show clear information, so they should be reviewed together.

## 122: What is the role of accessibility in legal review of AI features?

AI features such as chat assistants and generated content must also be accessible. Teams should check that chat messages are announced to screen readers, that generated images have useful alt text and that users can turn off features they cannot use. AI output that is not checked can create new barriers.

## 123: What is a claim based on partial conformance?

A partial conformance claim says the product meets a standard in some areas and not others. The claim must list each area that does not meet the standard and give a plan. Buyers often accept partial claims when the plan is clear and dated.

## 124: How do you handle a conflict between a legal standard and a design choice?

Put the legal requirement first, then find a design that meets it. For example, if a brand color fails contrast, use a darker shade for text and keep the brand color for large graphics. Document the decision and the reason. Ask counsel when a design choice might create a legal risk.

## 125: How do you keep accessibility work in the sprint without slowing releases?

Add accessibility acceptance criteria to each user story and include a check in the definition of done. Use accessible components so the team does not rebuild the basics. Schedule a small amount of time each sprint for fixing old issues. This keeps the backlog from growing without slowing delivery.

## 126: How do you structure an accessibility team in a large company?

Many companies have a small central team that sets standards, runs training and owns tools. Product teams own the fixes and the testing in their own code. Legal and procurement teams review claims and vendor reports. Clear owners stop issues from falling between teams.

## 127: What is the role of training in accessibility compliance?

Developers, designers, writers and product managers each need training that fits their job. Developers need ARIA and keyboard skills. Designers need contrast and focus rules. Training that is linked to real bugs in the company's code sticks better than general talks.

## 128: How do you check a vendor's accessibility claim before you buy?

Ask for the ACR or VPAT and check the date and the standard. Test the product with your own staff using a keyboard and a screen reader. Ask for a remediation plan for known issues and add an accessibility clause to the contract. Keep the vendor's answers in your records.

## 129: What should a contract say about accessibility?

It should name the standard, such as EN 301 549 or WCAG 2.2 Level AA, and require an ACR or VPAT. It should give a right to test, a process for reporting barriers and a remedy if the product fails. Many contracts also ask for a fix timeline and a commitment to update the report after major releases.

## 130: How do you handle a legacy product that cannot be fully fixed?

Be honest about the gaps in the accessibility statement and the ACR. Name the affected parts, add workarounds such as alternative paths and give a dated plan to fix or replace the product. Document the decision and the reasons. Regulators often accept a clear plan more than silence.

## 131: What is the role of a user research panel with disabled users?

A research panel gives repeat access to users who use assistive technology. They can test new features before release and confirm that fixes work in real use. Pay panel members for their time and make the process accessible, such as by offering remote sessions and different formats.

## 132: How do you measure accessibility across a mobile app?

Test each app screen with VoiceOver on iOS and TalkBack on Android. Check that touch targets are large enough, that text scales with system settings and that custom controls expose roles and states. Native accessibility APIs, such as UIAccessibility and Android's semantics, are the basis for these checks.

## 133: What are the EAA rules for mobile apps?

The EAA covers the apps and services that fall in its scope, including banking, e-commerce and transport apps. Apps must meet the accessibility requirements in Annex I, which include perceivable, operable, understandable and robust use. Companies must also provide accessibility information and keep records of their conformance.

## 134: What is the difference between an EAA service and a product?

A product is a physical item or software sold to a user, such as a phone or an e-reader. A service is something the user receives through a process, such as online banking or an e-commerce site. The EAA has rules for both, and the rules for services focus on the process and the information given to the user.

## 135: How do you handle accessibility in a multi-country EU rollout?

The EAA is a directive, so each country has its own law and enforcement. Check the national rules for each country where you sell. Use the same technical baseline everywhere, such as EN 301 549, and add country-specific records or statements when the law asks for them.

## 136: What is the difference between a directive and a regulation in the EU?

A regulation applies directly in all member states. A directive sets a goal and each member state writes its own law to reach it. The EAA is a directive, so the wording and dates vary a little by country. Teams need to read the local law, not only the EU text.

## 137: What is the risk of a claim that a site is "WCAG compliant" with no proof?

Such a claim is a misleading statement and can lead to a complaint, a regulator's action or a lawsuit. The FTC case against accessiBe shows that regulators will look at claims about automatic compliance. A good claim has a standard, a scope, a date and evidence.

## 138: What does a safe accessibility claim look like?

A safe claim names the standard and version, such as WCAG 2.2 Level AA, gives the scope, lists known issues and shows the date of the last test. It does not claim full compliance if the audit found open blockers. It also points to a contact route for users.

## 139: How do you handle an accessibility complaint from a customer?

Answer quickly, thank the customer and ask what they were trying to do and which tool they used. Try to reproduce the issue and fix it or give a workaround. Record the complaint in the issue tracker and link it to the accessibility statement's contact route. Many complaints become lawsuits when they go unanswered.

## 140: What is an accessibility dashboard for leaders?

A dashboard shows the number of open issues by severity, the progress on the remediation plan, the test coverage and the number of user complaints. It should avoid raw counts that hide risk. Leaders need to see whether blockers are shrinking, not only whether the total is going down.

## 141: What are the common legal risks for a small business?

Small businesses often get demand letters about their online booking forms, menus, images and pop-up menus. They rarely have an audit budget. The practical steps are to fix the worst blockers, add a statement with a contact route and keep a record of changes.

## 142: How do you keep accessibility records for audits?

Keep the audit reports, the scope, the test dates, the tools and versions, the owners of each fix and the release notes. Store the records with the product so they match each version. Regulators and courts may ask for records from several years back, so set a retention period with counsel.

## 143: What is the role of the accessibility statement in the EAA?

The EAA requires a clear statement about how the service meets the law. The statement should explain the conformance level, the parts that do not meet the rules and the way to complain or request help. It must be available in an accessible format and updated when the service changes.

## 144: How do you handle an accessibility issue in a third-party library?

Report it to the library maintainers with a clear test case and check the library's issue tracker for known problems. If you cannot wait for a fix, add a workaround in your own code and record it. Choose libraries with a good accessibility history and test them before you adopt them.

## 145: What is the impact of server-side rendering on accessibility?

Server-side rendering often helps screen readers because the content is in the HTML when the page loads. Problems appear when hydration replaces the markup or when the client code moves focus. Test the page before and after the JavaScript runs, and make sure the same focus and labels remain.

## 146: How do you handle captions and transcripts for live events?

Live captions need a human captioner or a tested automatic service with an accuracy target. Post a transcript after the event and link it from the event page. Some rules, including the EAA, cover the audiovisual media services that carry live content, so check the local rules for your service.

## 147: What is the role of plain language in accessibility compliance?

Plain language helps people with cognitive and learning disabilities and people who read in a second language. It also supports WCAG 3.1.5 Reading Level, which is a Level AAA criterion. Clear error messages and short sentences make forms easier for all users.

## 148: How do you handle a dispute over whether a site is accessible?

Agree on the standard, scope and test method first. Then run a joint test with both sides present, record the results and the steps that reproduce each issue. A neutral third-party audit can settle the question faster than a debate over tools.

## 149: What questions should you ask in an accessibility interview for a senior role?

Ask how the candidate builds accessibility into a sprint, how they test with a screen reader and what they did when a legal deadline was close. Ask how they handle a vendor that refuses to provide an ACR. Good answers show that the person knows the law and the code and can work with product and legal teams.

## 150: How would you plan accessibility compliance for a new national service launch in the EU and the US?

Start with a scope list and map each market's rules, including the EAA for the EU and Title III or Section 508 for the US. Adopt WCAG 2.2 Level AA and EN 301 549 as the technical base, and test the key flows with real assistive technology. Write the statement, collect vendor ACRs and set up a CI pipeline with regular manual audits. Keep the records, set a review date and track the open issues so the launch has a clear path to conformance.
