# Open Source Licensing Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers: 50 easy, 50 moderate and 50 advanced. The answers cover the main open source licenses (MIT, BSD, Apache 2.0, MPL, the GPL family and AGPL), source-available licenses (SSPL, BSL, Elastic License), license compatibility, contributor agreements (CLA and DCO), SPDX identifiers, the npm license field, license scanning in CI, and recent relicensing cases. The license facts are checked against public project announcements and news coverage, and the dates are the ones reported at the time.

These answers are for learning and interview prep. They are not legal advice. For real products, talk to a lawyer before you pick, combine or change a license.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is open source software?](#1-what-is-open-source-software)
- [2: Why does a software license matter?](#2-why-does-a-software-license-matter)
- [3: What is the difference between free software and open source?](#3-what-is-the-difference-between-free-software-and-open-source)
- [4: Who owns the copyright in code a developer writes?](#4-who-owns-the-copyright-in-code-a-developer-writes)
- [5: What is a permissive license?](#5-what-is-a-permissive-license)
- [6: What is copyleft?](#6-what-is-copyleft)
- [7: What does the MIT license allow and require?](#7-what-does-the-mit-license-allow-and-require)
- [8: What is the difference between BSD 2-Clause and BSD 3-Clause?](#8-what-is-the-difference-between-bsd-2-clause-and-bsd-3-clause)
- [9: What is the Apache License 2.0 known for?](#9-what-is-the-apache-license-20-known-for)
- [10: What is the GPL?](#10-what-is-the-gpl)
- [11: What is the LGPL?](#11-what-is-the-lgpl)
- [12: What is the AGPL?](#12-what-is-the-agpl)
- [13: What is the Mozilla Public License 2.0 (MPL 2.0)?](#13-what-is-the-mozilla-public-license-20-mpl-20)
- [14: What is SPDX?](#14-what-is-spdx)
- [15: What is an SPDX license expression?](#15-what-is-an-spdx-license-expression)
- [16: What is the license field in package.json?](#16-what-is-the-license-field-in-packagejson)
- [17: What does "UNLICENSED" mean in package.json?](#17-what-does-unlicensed-mean-in-packagejson)
- [18: How do you set the license field for a custom license?](#18-how-do-you-set-the-license-field-for-a-custom-license)
- [19: What is a proprietary license?](#19-what-is-a-proprietary-license)
- [20: What is source-available software?](#20-what-is-source-available-software)
- [21: What is the Open Source Initiative (OSI)?](#21-what-is-the-open-source-initiative-osi)
- [22: What is the Free Software Foundation (FSF)?](#22-what-is-the-free-software-foundation-fsf)
- [23: What is a LICENSE file?](#23-what-is-a-license-file)
- [24: What is a NOTICE file?](#24-what-is-a-notice-file)
- [25: What is a copyright header in source files?](#25-what-is-a-copyright-header-in-source-files)
- [26: What is dual licensing?](#26-what-is-dual-licensing)
- [27: What is public domain software?](#27-what-is-public-domain-software)
- [28: What does "or later" mean in a GPL identifier?](#28-what-does-or-later-mean-in-a-gpl-identifier)
- [29: What is license compatibility?](#29-what-is-license-compatibility)
- [30: What is a transitive dependency?](#30-what-is-a-transitive-dependency)
- [31: What is a Contributor License Agreement (CLA)?](#31-what-is-a-contributor-license-agreement-cla)
- [32: What is the Developer Certificate of Origin (DCO)?](#32-what-is-the-developer-certificate-of-origin-dco)
- [33: How do you add a DCO sign-off to a commit?](#33-how-do-you-add-a-dco-sign-off-to-a-commit)
- [34: Why do projects ask contributors to agree to terms before merging?](#34-why-do-projects-ask-contributors-to-agree-to-terms-before-merging)
- [35: What is copyright assignment?](#35-what-is-copyright-assignment)
- [36: What is a trademark, and how is it different from a license?](#36-what-is-a-trademark-and-how-is-it-different-from-a-license)
- [37: What is a fork?](#37-what-is-a-fork)
- [38: Can a company use open source code internally without sharing its changes?](#38-can-a-company-use-open-source-code-internally-without-sharing-its-changes)
- [39: What counts as distribution under the GPL?](#39-what-counts-as-distribution-under-the-gpl)
- [40: What is a warranty disclaimer?](#40-what-is-a-warranty-disclaimer)
- [41: What is attribution in a license?](#41-what-is-attribution-in-a-license)
- [42: What do people often forget about the MIT license?](#42-what-do-people-often-forget-about-the-mit-license)
- [43: How does Apache 2.0 handle patents?](#43-how-does-apache-20-handle-patents)
- [44: What is The Unlicense?](#44-what-is-the-unlicense)
- [45: Should Creative Commons licenses be used for code?](#45-should-creative-commons-licenses-be-used-for-code)
- [46: What is the license of code snippets on Stack Overflow?](#46-what-is-the-license-of-code-snippets-on-stack-overflow)
- [47: Does the GPL mean you cannot charge money for software?](#47-does-the-gpl-mean-you-cannot-charge-money-for-software)
- [48: What is an open core business model?](#48-what-is-an-open-core-business-model)
- [49: What is a license scanner?](#49-what-is-a-license-scanner)
- [50: Why should developers care about licenses at all?](#50-why-should-developers-care-about-licenses-at-all)

### Moderate Questions (51-100)

- [51: How do you choose between MIT and Apache 2.0 for a new library?](#51-how-do-you-choose-between-mit-and-apache-20-for-a-new-library)
- [52: Can Apache 2.0 code go into a GPL project?](#52-can-apache-20-code-go-into-a-gpl-project)
- [53: Can MIT code go into a GPL project?](#53-can-mit-code-go-into-a-gpl-project)
- [54: How can closed-source software link to an LGPL library?](#54-how-can-closed-source-software-link-to-an-lgpl-library)
- [55: How does MPL 2.0 differ from the GPL in practice?](#55-how-does-mpl-20-differ-from-the-gpl-in-practice)
- [56: What triggers the source sharing rule in the AGPL?](#56-what-triggers-the-source-sharing-rule-in-the-agpl)
- [57: What is the SSPL, and why did the OSI reject it?](#57-what-is-the-sspl-and-why-did-the-osi-reject-it)
- [58: How does the Business Source License (BSL) work?](#58-how-does-the-business-source-license-bsl-work)
- [59: What is the Functional Source License (FSL)?](#59-what-is-the-functional-source-license-fsl)
- [60: How do you scan npm dependencies for licenses?](#60-how-do-you-scan-npm-dependencies-for-licenses)
- [61: How do you add a license check to CI?](#61-how-do-you-add-a-license-check-to-ci)
- [62: What does a license policy look like in practice?](#62-what-does-a-license-policy-look-like-in-practice)
- [63: What does UNKNOWN mean in a license scan?](#63-what-does-unknown-mean-in-a-license-scan)
- [64: How do you handle a dual-licensed npm package?](#64-how-do-you-handle-a-dual-licensed-npm-package)
- [65: What is an SBOM, and how do licenses fit in?](#65-what-is-an-sbom-and-how-do-licenses-fit-in)
- [66: How do you ship third-party license notices with a web app?](#66-how-do-you-ship-third-party-license-notices-with-a-web-app)
- [67: Does a minified JavaScript bundle still need license notices?](#67-does-a-minified-javascript-bundle-still-need-license-notices)
- [68: How do you set up a CLA check on GitHub?](#68-how-do-you-set-up-a-cla-check-on-github)
- [69: How do you enforce the DCO on pull requests?](#69-how-do-you-enforce-the-dco-on-pull-requests)
- [70: When is a CLA better than a DCO?](#70-when-is-a-cla-better-than-a-dco)
- [71: What happens when a dependency changes its license in a new version?](#71-what-happens-when-a-dependency-changes-its-license-in-a-new-version)
- [72: Can you use GPL code in a closed-source mobile app?](#72-can-you-use-gpl-code-in-a-closed-source-mobile-app)
- [73: How should an Electron app handle licenses?](#73-how-should-an-electron-app-handle-licenses)
- [74: What is the license of a Docker base image?](#74-what-is-the-license-of-a-docker-base-image)
- [75: How do you handle code copied from Stack Overflow in a commercial project?](#75-how-do-you-handle-code-copied-from-stack-overflow-in-a-commercial-project)
- [76: What is a license exception, and why is it used?](#76-what-is-a-license-exception-and-why-is-it-used)
- [77: How do you pick a license for a new open source project?](#77-how-do-you-pick-a-license-for-a-new-open-source-project)
- [78: How do you handle many copyright holders in one project?](#78-how-do-you-handle-many-copyright-holders-in-one-project)
- [79: What is the Commons Clause, and why do people object to it?](#79-what-is-the-commons-clause-and-why-do-people-object-to-it)
- [80: How do you check the licenses of a whole dependency tree?](#80-how-do-you-check-the-licenses-of-a-whole-dependency-tree)
- [81: How do you read a license expression like (MIT OR GPL-2.0) AND BSD-3-Clause?](#81-how-do-you-read-a-license-expression-like-mit-or-gpl-20-and-bsd-3-clause)
- [82: How do licenses work in a monorepo?](#82-how-do-licenses-work-in-a-monorepo)
- [83: Does npm include the LICENSE file in a published package?](#83-does-npm-include-the-license-file-in-a-published-package)
- [84: What problems come from copying license headers between files?](#84-what-problems-come-from-copying-license-headers-between-files)
- [85: How do you handle vendored code?](#85-how-do-you-handle-vendored-code)
- [86: How does a GPL plugin affect a host application such as WordPress?](#86-how-does-a-gpl-plugin-affect-a-host-application-such-as-wordpress)
- [87: How does a trademark policy relate to open source?](#87-how-does-a-trademark-policy-relate-to-open-source)
- [88: What should you do when a dependency you already use changes its license?](#88-what-should-you-do-when-a-dependency-you-already-use-changes-its-license)
- [89: What is the difference between a license and copyright?](#89-what-is-the-difference-between-a-license-and-copyright)
- [90: What are the most common license mistakes teams make?](#90-what-are-the-most-common-license-mistakes-teams-make)
- [91: How do you check that package metadata matches the license file?](#91-how-do-you-check-that-package-metadata-matches-the-license-file)
- [92: What is license drift?](#92-what-is-license-drift)
- [93: How would you handle an AGPL package for an internal admin tool?](#93-how-would-you-handle-an-agpl-package-for-an-internal-admin-tool)
- [94: What do you do about a Git submodule with a different license?](#94-what-do-you-do-about-a-git-submodule-with-a-different-license)
- [95: How do you run license checks in a project that uses several languages?](#95-how-do-you-run-license-checks-in-a-project-that-uses-several-languages)
- [96: What belongs in an open source release checklist?](#96-what-belongs-in-an-open-source-release-checklist)
- [97: What are inbound and outbound licenses?](#97-what-are-inbound-and-outbound-licenses)
- [98: How does a GPL dependency affect a product's own code?](#98-how-does-a-gpl-dependency-affect-a-products-own-code)
- [99: How do you explain a license choice to a non-lawyer manager?](#99-how-do-you-explain-a-license-choice-to-a-non-lawyer-manager)
- [100: What happens to the license when a contributor's code is removed?](#100-what-happens-to-the-license-when-a-contributors-code-is-removed)

### Advanced Questions (101-150)

- [101: What do the Terraform and OpenTofu cases show about source-available licenses?](#101-what-do-the-terraform-and-opentofu-cases-show-about-source-available-licenses)
- [102: What happened with Redis licenses?](#102-what-happened-with-redis-licenses)
- [103: How did the Elasticsearch license change play out?](#103-how-did-the-elasticsearch-license-change-play-out)
- [104: What does the Grafana AGPL change show?](#104-what-does-the-grafana-agpl-change-show)
- [105: What did MongoDB's move to the SSPL show?](#105-what-did-mongodbs-move-to-the-sspl-show)
- [106: Why do forks matter after a license change?](#106-why-do-forks-matter-after-a-license-change)
- [107: How do CLAs help or hurt when a project changes its license?](#107-how-do-clas-help-or-hurt-when-a-project-changes-its-license)
- [108: How do you design a dual licensing business model?](#108-how-do-you-design-a-dual-licensing-business-model)
- [109: How does open core affect licensing?](#109-how-does-open-core-affect-licensing)
- [110: What is the patent risk with permissive licenses that have no patent grant?](#110-what-is-the-patent-risk-with-permissive-licenses-that-have-no-patent-grant)
- [111: How do you handle AGPL in a SaaS architecture?](#111-how-do-you-handle-agpl-in-a-saas-architecture)
- [112: How do you tell whether an app and a library form one combined work?](#112-how-do-you-tell-whether-an-app-and-a-library-form-one-combined-work)
- [113: What is the Additional Use Grant in the BSL?](#113-what-is-the-additional-use-grant-in-the-bsl)
- [114: What are the risks of deprecated SPDX identifiers?](#114-what-are-the-risks-of-deprecated-spdx-identifiers)
- [115: How do you turn a license policy into a rule a tool can check?](#115-how-do-you-turn-a-license-policy-into-a-rule-a-tool-can-check)
- [116: How are machine learning model licenses different?](#116-how-are-machine-learning-model-licenses-different)
- [117: What is the Open Database License (ODbL)?](#117-what-is-the-open-database-license-odbl)
- [118: How does the Open Source Definition judge a license?](#118-how-does-the-open-source-definition-judge-a-license)
- [119: Why do some companies ban AGPL?](#119-why-do-some-companies-ban-agpl)
- [120: How do you handle a GPL v2-only dependency in a GPL v3-only project?](#120-how-do-you-handle-a-gpl-v2-only-dependency-in-a-gpl-v3-only-project)
- [121: What are patent termination and patent retaliation clauses?](#121-what-are-patent-termination-and-patent-retaliation-clauses)
- [122: How do contributor grants interact with code from other projects?](#122-how-do-contributor-grants-interact-with-code-from-other-projects)
- [123: What is a clean-room implementation?](#123-what-is-a-clean-room-implementation)
- [124: How do you run license compliance across a large organization?](#124-how-do-you-run-license-compliance-across-a-large-organization)
- [125: How do export controls relate to open source licenses?](#125-how-do-export-controls-relate-to-open-source-licenses)
- [126: Why is the Linux kernel license interesting?](#126-why-is-the-linux-kernel-license-interesting)
- [127: How do you change the license of your own open source project?](#127-how-do-you-change-the-license-of-your-own-open-source-project)
- [128: What is a Change License in the BSL?](#128-what-is-a-change-license-in-the-bsl)
- [129: How do you structure a repository with more than one license?](#129-how-do-you-structure-a-repository-with-more-than-one-license)
- [130: What does an AND expression in a package license mean?](#130-what-does-an-and-expression-in-a-package-license-mean)
- [131: How do you check the license of a GitHub Action or a Docker image?](#131-how-do-you-check-the-license-of-a-github-action-or-a-docker-image)
- [132: Why is a non-commercial license not open source?](#132-why-is-a-non-commercial-license-not-open-source)
- [133: What does the Elastic License 2.0 restrict?](#133-what-does-the-elastic-license-20-restrict)
- [134: What is a license key restriction?](#134-what-is-a-license-key-restriction)
- [135: How do you respond to a license violation report on your project?](#135-how-do-you-respond-to-a-license-violation-report-on-your-project)
- [136: How does license compliance apply to AI-generated code?](#136-how-does-license-compliance-apply-to-ai-generated-code)
- [137: How do you relicense an existing codebase under a CLA?](#137-how-do-you-relicense-an-existing-codebase-under-a-cla)
- [138: What are the trade-offs between AGPL and SSPL for a database?](#138-what-are-the-trade-offs-between-agpl-and-sspl-for-a-database)
- [139: What should a reviewer think when a package uses GPL-3.0-or-later AND MIT?](#139-what-should-a-reviewer-think-when-a-package-uses-gpl-30-or-later-and-mit)
- [140: How do you handle trademark conflicts in a fork?](#140-how-do-you-handle-trademark-conflicts-in-a-fork)
- [141: What is license proliferation, and why is it a problem?](#141-what-is-license-proliferation-and-why-is-it-a-problem)
- [142: How do you avoid license conflicts in a plugin ecosystem?](#142-how-do-you-avoid-license-conflicts-in-a-plugin-ecosystem)
- [143: What is a choice of law clause, and why does it matter?](#143-what-is-a-choice-of-law-clause-and-why-does-it-matter)
- [144: How do you assess a fork that was made without permission?](#144-how-do-you-assess-a-fork-that-was-made-without-permission)
- [145: What is license washing?](#145-what-is-license-washing)
- [146: What should a contribution guide say about licensing?](#146-what-should-a-contribution-guide-say-about-licensing)
- [147: How do you answer a customer who asks for an SBOM with licenses?](#147-how-do-you-answer-a-customer-who-asks-for-an-sbom-with-licenses)
- [148: What is an open weights model license?](#148-what-is-an-open-weights-model-license)
- [149: Why does a license decision still need legal review when you have good tools?](#149-why-does-a-license-decision-still-need-legal-review-when-you-have-good-tools)
- [150: What would you check first when you inherit a codebase with unknown licenses?](#150-what-would-you-check-first-when-you-inherit-a-codebase-with-unknown-licenses)

---

# Easy Questions (1-50)

## 1: What is open source software?

Open source software is software whose source code is released under a license that lets people use, study, change and share it. The Open Source Initiative (OSI) publishes the Open Source Definition, and a license counts as open source when it meets that definition. The word open source is about the license terms, not about the price or who wrote the code.

## 2: Why does a software license matter?

Under copyright law, the default is that nobody may copy, change or share code without the author's permission. A license is the document that gives people permission to do specific things, and it sets the conditions they must follow. Without a license, a public repository is not really open to anyone.

## 3: What is the difference between free software and open source?

Free software is a movement with four freedoms defined by the Free Software Foundation (FSF): to run, study, share and modify the software. Open source is a term from 1998 that focuses on practical benefits such as collaboration and better code. Most OSI-approved licenses are also free software licenses, so the two groups overlap a lot, but they do not agree on every license.

## 4: Who owns the copyright in code a developer writes?

By default, the author owns the copyright as soon as the code is written. Many employment contracts and local laws give work done on the job to the employer instead. Contractors often keep their rights unless the contract moves them to the client. This is why companies and open source projects use written agreements.

## 5: What is a permissive license?

A permissive license lets people use, change and share the code, including inside closed-source products, with few conditions. The main condition is usually to keep the copyright notice and the license text. MIT, BSD and Apache 2.0 are common permissive licenses.

## 6: What is copyleft?

Copyleft uses copyright to keep code free. If you distribute a modified copyleft program, you must release your changes under a similar license. The GPL is the classic copyleft license. Copyleft comes in different strengths: file level (MPL), whole program (GPL) and network use (AGPL).

## 7: What does the MIT license allow and require?

The MIT license lets anyone use, copy, change, merge, publish, distribute, sublicense and sell the software, for free. The one main condition is that the copyright notice and the permission notice stay in all copies or large parts of the software. The software comes with no warranty. The license is short, about one page, which is one reason it is so popular.

## 8: What is the difference between BSD 2-Clause and BSD 3-Clause?

Both are short permissive licenses that look a lot like MIT. BSD 2-Clause requires you to keep the copyright notice and the disclaimer when you redistribute the code, in source or binary form. BSD 3-Clause adds a third rule: you may not use the names of the copyright holders or contributors to endorse a product built from the code, unless you have permission.

## 9: What is the Apache License 2.0 known for?

Apache 2.0 is a permissive license with an explicit patent grant. Each contributor gives users a license to any patents that cover their contribution. The license also says it does not grant trademark rights. If you change a file, you must mark the change, and if the project has a NOTICE file, you must pass its content on when you redistribute.

## 10: What is the GPL?

The GNU General Public License is a strong copyleft license. If you distribute a program that uses GPL code, the combined program generally must be released under the GPL too, and users must get the source code. There are two main versions, GPL v2 and GPL v3. The license gives users the freedom to run, study and change the program.

## 11: What is the LGPL?

The GNU Lesser General Public License is a weaker copyleft license, made mostly for libraries. If you change the LGPL library itself and distribute it, the changes must stay under the LGPL. Code that only uses the library can keep its own license, as long as users can swap in a different version of the library. Dynamic linking usually makes that possible.

## 12: What is the AGPL?

The GNU Affero General Public License adds one rule to the GPL. If you run a modified AGPL program as a network service, you must offer the source code of your modified version to the users who use it over the network. It closes the gap where a company runs changed GPL code on a server and never distributes it.

## 13: What is the Mozilla Public License 2.0 (MPL 2.0)?

MPL 2.0 is a file-level copyleft license. If you change an MPL file and distribute it, the changed file must stay under MPL. You can combine MPL files with proprietary code in a bigger work, and that bigger work does not have to be MPL. Terraform used MPL 2.0 until 2023, and Firefox is also under MPL.

## 14: What is SPDX?

SPDX stands for Software Package Data Exchange. It is a standard for naming licenses with short identifiers such as MIT, Apache-2.0 and GPL-3.0-or-later. The SPDX project is run under the Linux Foundation, and the standard is also published as an ISO standard. Tools and package files use SPDX names so that everyone reads the same license name.

## 15: What is an SPDX license expression?

An SPDX expression joins license identifiers with operators. OR means you may choose one of the licenses. AND means you must follow all of them. WITH adds an exception, as in GPL-2.0-only WITH Classpath-exception-2.0. Parentheses group the parts. For example, (MIT OR Apache-2.0) means you may use the code under either license.

## 16: What is the license field in package.json?

The license field in package.json names the license of the package. npm recommends an SPDX identifier or expression, such as "MIT" or "Apache-2.0". Tools read this field to report and check licenses. npm does not enforce the license, so the field is only a label, and the LICENSE file is what people actually read.

```json
{
  "name": "my-lib",
  "version": "1.0.0",
  "license": "MIT"
}
```

## 17: What does "UNLICENSED" mean in package.json?

UNLICENSED means the package is proprietary and nobody has permission to use it outside your organization. Teams often use it for private code. Setting "private": true in package.json also stops npm publish from sending the package to the public registry, so the two settings often go together.

## 18: How do you set the license field for a custom license?

Use "SEE LICENSE IN" followed by the file name, for example "SEE LICENSE IN LICENSE.txt". This tells readers that the terms are in that file. It works, but tools cannot read a custom license as easily as an SPDX name. Use an SPDX identifier whenever one fits the license.

## 19: What is a proprietary license?

A proprietary license keeps the software closed. Users get the right to run it under the vendor's terms, but they cannot see the source, copy it freely or change it. Most commercial desktop software and many SaaS products use proprietary terms.

## 20: What is source-available software?

Source-available software publishes its source code so people can read it, but the license limits some uses. Examples include the SSPL, the Business Source License (BSL) and the Elastic License 2.0. The OSI does not count these as open source, because the terms restrict uses that the Open Source Definition allows.

## 21: What is the Open Source Initiative (OSI)?

The OSI is a non-profit that maintains the Open Source Definition and reviews licenses against it. A license that the OSI has approved is called OSI-approved. Checking for OSI approval is the usual way to tell whether a license is open source.

## 22: What is the Free Software Foundation (FSF)?

The FSF is a non-profit founded by Richard Stallman. It maintains the GNU project and the GNU licenses, including the GPL and LGPL. The FSF publishes its own list of free software licenses. That list and the OSI list overlap, but they are not the same.

## 23: What is a LICENSE file?

A LICENSE file is a plain text file at the root of a repository that holds the full license text. Most projects name it LICENSE or LICENSE.md. Reviewers, scanners and package managers all look for this file first, so every public project should have one.

## 24: What is a NOTICE file?

A NOTICE file is an optional file that lists copyright notices and attributions. Apache 2.0 says that if a project includes a NOTICE file, you must keep its content in redistributions in a place users can see. The NOTICE file does not replace the LICENSE file.

## 25: What is a copyright header in source files?

Many projects put a short copyright and license header at the top of each source file. It names the copyright holder, the year and the license. A header helps when code gets copied to another place, because the license travels with the file. Many projects still rely on the root LICENSE file alone.

## 26: What is dual licensing?

Dual licensing means the same code is offered under two licenses. Usually one is an open source license, and the other is a commercial license for companies that do not want to follow the open source terms. The company must own the copyright or hold rights from every contributor to offer both. MySQL and Qt have used this model.

## 27: What is public domain software?

Public domain means no copyright applies. The work may be old enough that its copyright has expired, or the author may have given it up. People can use the code with no conditions. Authors who want this often use CC0 or The Unlicense, which try to give the work to the public as far as the law allows.

## 28: What does "or later" mean in a GPL identifier?

GPL-2.0-or-later means you may use the code under GPL version 2 or any later version, including GPL 3. GPL-2.0-only means you may only use version 2. The "or later" choice gives more room, but it matters for compatibility, because some licenses only work with one specific version.

## 29: What is license compatibility?

License compatibility asks whether code under one license can be combined with code under another and still be shared legally. For example, MIT code can go into a GPL project, but GPL code cannot go into an MIT project while keeping the MIT license. The answer depends on the direction of the combination and on the version of each license.

## 30: What is a transitive dependency?

A transitive dependency is a package that one of your dependencies needs, and that you did not add yourself. A typical Node.js project can have hundreds of them. Each one has its own license, and you must follow all of them when you ship. That is why license scanners check the whole tree, not only the packages listed in package.json.

## 31: What is a Contributor License Agreement (CLA)?

A CLA is an agreement between a contributor and a project. The contributor gives the project a license, or in some cases transfers the copyright, for the code they submit. With this in place, the project can relicense or dual license the code later. Many companies use CLAs for this reason.

## 32: What is the Developer Certificate of Origin (DCO)?

The DCO is a short statement in which a contributor says they have the right to submit the code under the project's license. The contributor shows agreement by adding a Signed-off-by line to each commit. The DCO does not transfer copyright. The Linux kernel uses the DCO.

## 33: How do you add a DCO sign-off to a commit?

Use the -s flag with git commit. Git adds a line such as Signed-off-by: Jane Doe, using the name and email from your git config.

```bash
git commit -s -m "Fix parser bug"
```

## 34: Why do projects ask contributors to agree to terms before merging?

Contributors may hold copyright in their own code. Without an agreement, the project cannot be sure it has the right to ship that code under its license. An agreement also protects the project if a contributor later claims the code was theirs to control. CLAs and DCO sign-offs are the usual tools for this.

## 35: What is copyright assignment?

Copyright assignment moves full ownership of the copyright from the author to another party, such as a company or a foundation. The author gives up the rights. Some projects ask for assignment, while others only ask for a license. Assignment gives the project more control, but many contributors do not want to give up their rights.

## 36: What is a trademark, and how is it different from a license?

A trademark protects a name, logo or brand that identifies a product. A software license covers copying, changing and sharing the code. Open source licenses such as MIT and Apache 2.0 do not grant trademark rights. That is why many projects have a separate trademark policy that says how others may use the project name.

## 37: What is a fork?

A fork is a copy of a repository that a new group develops on its own path. Permissive licenses allow forks, and copyleft licenses require the fork to keep a similar license. Forks matter most when a project changes its license, because the last open version can keep going under the old terms.

## 38: Can a company use open source code internally without sharing its changes?

It depends on the license. With MIT, BSD and Apache 2.0, internal use with private changes is allowed. With GPL, the sharing duty starts when you distribute the software to other people or companies. With AGPL, offering a modified version to users over a network can trigger the duty to share the source.

## 39: What counts as distribution under the GPL?

Distribution means giving copies to other people or organizations. Shipping a desktop app, an installer, a mobile app or a Docker image counts. Running software inside your own company usually does not. This is why GPL software was long used in web services without any source sharing, and why the AGPL was written.

## 40: What is a warranty disclaimer?

Most open source licenses say the software is provided "as is", with no warranty, and that the authors are not liable for damages. The disclaimer protects the authors. It does not remove your duty to follow the license. A company that sells a product still needs its own support and liability terms.

## 41: What is attribution in a license?

Attribution means keeping the copyright notice and the license text when you pass the code on. Most permissive licenses require it. For a web app that sends JavaScript to browsers, attribution often means shipping a third-party notices file with the bundle.

## 42: What do people often forget about the MIT license?

The MIT condition applies to all copies and large parts of the software. People often copy a function from an MIT project and drop the copyright line, which breaks the license. Keeping the license text in a third-party notices file fixes this in most cases.

## 43: How does Apache 2.0 handle patents?

Each contributor gives users a royalty-free license to any patents that cover their contribution. If a user sues the project or a contributor over a patent covered by the work, that user's patent license ends. This is called patent termination. It discourages patent attacks against the project.

## 44: What is The Unlicense?

The Unlicense is a template that puts software into the public domain as far as the law allows. It has no conditions for use. Some countries do not recognize a public domain dedication, so the text adds a fallback permissive grant for those places.

## 45: Should Creative Commons licenses be used for code?

Creative Commons is built for creative works such as text, images and music. Creative Commons itself advises against using its licenses for software, mainly because they do not deal with patents and other software issues. For software, use a license made for code, such as MIT or Apache 2.0. CC0 is fine when you want to dedicate work to the public domain.

## 46: What is the license of code snippets on Stack Overflow?

Stack Overflow content is licensed under CC BY-SA 4.0. Using a snippet can require attribution, and the share-alike term can apply to the result. Many developers copy small generic snippets without thinking about it, but a careful team records the source link. Large pieces of code need a clear decision with legal input.

## 47: Does the GPL mean you cannot charge money for software?

No. The GPL allows you to sell copies of the software. The buyer, however, has the right to get the source code and to pass copies on under the GPL. Many companies make money from GPL software by selling support, hosting or add-ons, instead of by blocking copies.

## 48: What is an open core business model?

Open core means the core product is open source, and some extra features are closed and sold as a paid version. The license boundary matters a lot here. The team must be clear about which code is open, which is closed, and how the two parts link together.

## 49: What is a license scanner?

A license scanner reads your dependencies and reports the license of each one. Examples include license-checker for npm and scanners for container images. Teams use the report to check their license policy and to produce notice files. A scanner reports what it can find, so a package with no clear license shows up as unknown.

## 50: Why should developers care about licenses at all?

A license decides whether you can ship a product, use a library in a paid app, or accept a contribution. Breaking a license can lead to legal claims, forced product changes, or removal of a product from app stores. Developers also need licenses to judge risk when a dependency changes its terms. Knowing the basics helps you ask the right questions early.

# Moderate Questions (51-100)

## 51: How do you choose between MIT and Apache 2.0 for a new library?

Both are permissive, and both work well for libraries. MIT is shorter and easy to read. Apache 2.0 adds an explicit patent grant and patent termination, which many companies prefer, and it has a clear trademark clause. For a library that companies may contribute to, Apache 2.0 is a common choice. Pick the one your users and contributors are used to.

## 52: Can Apache 2.0 code go into a GPL project?

It depends on the GPL version. Apache 2.0 is compatible with GPL v3, so Apache 2.0 code can be combined into a GPL v3 project. The FSF considers Apache 2.0 incompatible with GPL v2, because the Apache patent and termination terms add conditions that GPL v2 does not allow. A GPL v2-only project should not include Apache 2.0 code.

## 53: Can MIT code go into a GPL project?

Yes. The MIT terms are light enough to fit inside a GPL project. The combined work can be distributed under the GPL as long as the MIT copyright notice stays in the files. The reverse is not allowed: you cannot take GPL code and release it under MIT, because MIT does not give recipients the GPL rights.

## 54: How can closed-source software link to an LGPL library?

An application can use an LGPL library and keep its own code proprietary, as long as users can replace the library with a modified version. Dynamic linking, where the library is a separate shared file, usually meets this. Static linking usually requires you to give users object files or another way to relink the app. The application's own code stays closed in both cases.

## 55: How does MPL 2.0 differ from the GPL in practice?

MPL applies at the file level. Only the changed MPL files must stay under MPL when you distribute them. You may add new files under any license and mix them with proprietary code in one product. The GPL applies to the whole program when the program is a combined work, so the whole product usually has to be GPL. MPL is easier to combine.

## 56: What triggers the source sharing rule in the AGPL?

Section 13 of the AGPL applies when you modify the program and users interact with it remotely over a network. You must offer those users the source code of your modified version under the AGPL. Running an unchanged AGPL program does not trigger the rule. Many companies ban AGPL dependencies because the rule is strict and hard to check.

## 57: What is the SSPL, and why did the OSI reject it?

MongoDB created the Server Side Public License (SSPL) in 2018. It works like the AGPL, but if you offer the software as a service, you must release the source for the whole service stack, including management tools, under the SSPL. The OSI did not approve the SSPL, because that requirement reaches beyond the software itself and limits how it can be offered.

## 58: How does the Business Source License (BSL) work?

BSL 1.1 makes the source code available, but blocks production use that competes with the licensor's offering. The licensor sets an Additional Use Grant that defines which uses are allowed, a Change Date and a Change License. After the Change Date, the code moves to the Change License, which is usually an open source license such as GPL or Apache 2.0. The Change Date is often set four years after each release.

## 59: What is the Functional Source License (FSL)?

FSL is a source-available license created by Sentry. It blocks competing uses for two years from each release. After two years, each version converts to Apache 2.0 or MIT, whichever the user picks. The goal is a middle ground between full open source and strict closed terms.

## 60: How do you scan npm dependencies for licenses?

Use a tool such as license-checker. Running it with --summary gives a count of packages by license, and --json gives the full details. Add --production to skip dev dependencies. The --onlyAllow option takes a list of allowed licenses and fails when another license shows up.

```bash
npx license-checker --production --onlyAllow "MIT;Apache-2.0;BSD-2-Clause;BSD-3-Clause;ISC"
```

## 61: How do you add a license check to CI?

Run the scanner in the CI pipeline after the dependencies are installed. Make the job fail when a disallowed license appears. Keep the allow list in the repository so that any change to it goes through review. Run the check on pull requests too, so problems show up before the merge, and save the report as a build artifact for audits.

## 62: What does a license policy look like in practice?

A policy usually has three groups. Allowed licenses, such as MIT, Apache 2.0, BSD and ISC, can be used freely. Review licenses, such as MPL, LGPL and EPL, need a legal check before use. Banned licenses, such as AGPL or SSPL for most product teams, cannot be used. Unknown licenses are blocked until someone identifies them.

## 63: What does UNKNOWN mean in a license scan?

UNKNOWN means the scanner could not find a license field or a license file for that package. It does not mean the package has no license. Look at the repository, check for a LICENSE file, and ask the maintainer if needed. If no license can be found, pin the version and plan to replace the package.

## 64: How do you handle a dual-licensed npm package?

Some packages use expressions such as (MIT OR Apache-2.0). That means you may pick either license. Your policy should say which choice you accept, and the team should record it. Some scanners flag the whole expression, so the policy has to handle OR correctly. Pick the license you can comply with, and mention it in your notices file.

## 65: What is an SBOM, and how do licenses fit in?

An SBOM, or software bill of materials, is a list of every component in a product, with versions and suppliers. The SPDX and CycloneDX formats can include license data for each component. Licenses are one input for compliance and security reviews. Generate the SBOM during the build, not by hand.

## 66: How do you ship third-party license notices with a web app?

Generate a file that lists each bundled package, its license and its copyright text. Include it in the build output, for example as THIRD-PARTY-NOTICES.txt, or link to it from an about page. The license-checker tool can write license texts to a file. Make sure the file covers the packages that end up in the bundle, not the whole dev tree.

## 67: Does a minified JavaScript bundle still need license notices?

Yes. Minifying does not remove the license duty. Many minifiers keep comments marked with @license or @preserve, but do not rely on that alone. Generate a separate notices file so the required text is always shipped.

## 68: How do you set up a CLA check on GitHub?

Install a CLA bot, such as CLA Assistant, on the repository. The bot comments on new pull requests and asks the author to sign. Add the check as a required status check in the branch protection rules, so the pull request cannot merge until the signature exists. Keep the signature records in a place that the project controls.

## 69: How do you enforce the DCO on pull requests?

Install a DCO check app on the repository, or run a check in CI that looks for a Signed-off-by line in each commit. If a contributor forgets, they can fix the last commit with git commit --amend -s. For several commits, they can use git rebase --signoff. Make the check required so pull requests cannot merge without it.

## 70: When is a CLA better than a DCO?

A CLA is better when the project may need to relicense, dual license, or collect copyright in one place. A DCO is lighter, because contributors do not sign a separate document. That suits community projects that do not plan to change the license. Many foundations use the DCO. The trade-off is legal control against contributor friction.

## 71: What happens when a dependency changes its license in a new version?

Your lock file keeps the old version until you update it. The next upgrade can bring in a new license, though. Run the scanner on every dependency update, not only when a new package is added. Pin critical dependencies and read the changelog for license notes before you upgrade.

## 72: Can you use GPL code in a closed-source mobile app?

In most cases, no, if you distribute the app. App store distribution counts as distribution. The GPL requires you to provide source code and to allow redistribution under GPL terms, and that conflicts with the terms of most app stores. Some projects add an explicit exception to solve this. Get legal advice, because the answer depends on what is linked and how.

## 73: How should an Electron app handle licenses?

Electron bundles Chromium and Node.js, and both come with their own licenses, such as BSD and MIT, plus other third-party code. Ship a notices file that covers all of these, along with your app's own dependencies. Check what your packaging tool generates on its own, and add anything missing.

## 74: What is the license of a Docker base image?

A Docker image is a bundle of packages, and each package has its own license. Base images such as Debian contain GPL and LGPL packages. Using them in your image does not make your application GPL. Distributing the image does mean you must provide the notices, and for GPL packages you must make the source available. Image scanners such as Trivy can report the licenses found in an image.

## 75: How do you handle code copied from Stack Overflow in a commercial project?

Stack Overflow content is under CC BY-SA 4.0, which needs attribution and share-alike. For a small, generic snippet, many teams accept the risk, but they still record the link and the license in a code comment or the commit message. For larger pieces, rewrite the code yourself or ask legal.

## 76: What is a license exception, and why is it used?

An exception changes a license for certain cases. The GCC Runtime Library Exception lets programs compiled with GCC ship under their own license, even though the runtime library is GPL. The Classpath Exception lets other code link to GPL-licensed Java code without becoming GPL. In SPDX, an exception is written with WITH, for example GPL-3.0-only WITH GCC-exception-3.1.

## 77: How do you pick a license for a new open source project?

Start with three questions. Should companies be able to use the code in closed products? Must improvements be shared? Do you want to block a hosted service from competing with you? MIT or Apache 2.0 suit broad adoption. GPL, AGPL or MPL suit projects that want derived work to stay open. Add the LICENSE file, the copyright holder and the year at the start of the project.

## 78: How do you handle many copyright holders in one project?

You can keep a copyright line for each major contributor or company, or use a general line such as "Copyright (c) 2026 The Example Project Contributors". Large projects often use the general line along with an AUTHORS file. When you change a file, leave other people's copyright lines in place.

## 79: What is the Commons Clause, and why do people object to it?

The Commons Clause is a license condition that you add on top of a license such as MIT. It forbids selling a product whose value comes mostly from the software. People object because it blocks commercial use, which goes against the Open Source Definition. Software under the Commons Clause is source-available, not open source.

## 80: How do you check the licenses of a whole dependency tree?

Run a scanner to collect the license of every package in the tree. Then compare each license with your policy and with how you ship the code. Compatibility depends on how you combine the code: linking, bundling or serving it over a network. Libraries such as spdx-satisfies can check an SPDX expression against a list of allowed licenses. Send unclear cases to legal review.

## 81: How do you read a license expression like (MIT OR GPL-2.0) AND BSD-3-Clause?

It means the package has a BSD-3-Clause part that always applies, and a choice between MIT and GPL-2.0. The AND means both parts apply. Your policy check should pass only when there is a valid choice that meets the rules. In this case, the choice of MIT satisfies the policy, and the BSD notice still has to be kept.

## 82: How do licenses work in a monorepo?

Each published package in the monorepo should have its own license field and its own LICENSE file. The root package.json may use a different license, or it may be private. Run the scanner per package, or on the lock file, so every package that ships is checked. Confirm that the license field of each package matches its LICENSE file.

## 83: Does npm include the LICENSE file in a published package?

Yes. npm always includes the README, the LICENSE (or LICENCE) file and package.json in the tarball, even when you use the files field to limit what gets published. Put the LICENSE file at the root of the package so that npm finds it.

## 84: What problems come from copying license headers between files?

Copied headers can keep the wrong copyright year or the wrong name. They can also carry a header from another project, which is confusing and sometimes wrong. Use a header checker in CI so that every source file has the right header, and keep the headers in line with the repository's LICENSE file.

## 85: How do you handle vendored code?

Vendored code is a copy of another project's code stored inside your repository. Keep its original LICENSE file and copyright notices inside the copied folder. Record the version and the source URL. Update vendored code by replacing the whole copy, not by hand-editing it, and note any local changes. Scanners can miss vendored code, so add it to the notices file yourself.

## 86: How does a GPL plugin affect a host application such as WordPress?

WordPress is licensed under the GPL, and the WordPress project considers plugins that load into it to be derivative works. The WordPress.org plugin directory requires a GPL-compatible license. Many commercial plugins therefore ship under the GPL, even though they are sold for money.

## 87: How does a trademark policy relate to open source?

A trademark policy says how others may use the project name and logo, for example in a fork or in a hosted service. An open source license does not give anyone trademark rights. Projects such as Firefox have trademark guidelines for this reason. Forks often rename themselves to avoid trademark claims.

## 88: What should you do when a dependency you already use changes its license?

Read the new LICENSE and the changelog before you upgrade. If the new license does not fit your product, stay on the old version and plan a replacement or a fork under the old license. Write the decision in your risk log, so the team remembers why the upgrade was not made.

## 89: What is the difference between a license and copyright?

Copyright is the automatic right that belongs to the author of a work. A license is permission that the author gives to others to use the work. A LICENSE file states the copyright holder and the license terms. Code still has copyright when it has no license, but then nobody else may use it.

## 90: What are the most common license mistakes teams make?

Common mistakes include: publishing a repository with no license, copying GPL code into a closed product, ignoring transitive dependencies, dropping required notices, misreading "or later", trusting package metadata without reading the LICENSE file, and putting AGPL code into a hosted service without a review. Most of these come from skipping a scan or a review step.

## 91: How do you check that package metadata matches the license file?

Compare the SPDX identifier in package.json with the text in the LICENSE file. Scanners such as license-checker read both sources, and they can flag a mismatch. Mismatches often come from copied project templates that keep the old license name. Automate the check in CI so it runs on every change.

## 92: What is license drift?

License drift happens when the set of licenses in a codebase changes over time without anyone reviewing it. The usual cause is a new transitive dependency or a new version of an existing one. Old compliance reviews go stale. Running scans on every merge and keeping a reviewed allow list help prevent drift.

## 93: How would you handle an AGPL package for an internal admin tool?

If only employees use the tool and it is not offered over a network to outside users, the AGPL network rule may not apply. The license still needs a review, though. If the access changes later, for example for partners or customers, the answer can change too. Write down the decision and ask legal to confirm it.

## 94: What do you do about a Git submodule with a different license?

A submodule is a separate repository, so it keeps its own LICENSE file. Make sure the submodule's license is in your notices file, because some package scanners do not look inside submodules. Check the submodule's license during review, the same way you would check a direct dependency.

## 95: How do you run license checks in a project that uses several languages?

Use one tool for each ecosystem, such as npm, pip, Maven or Go modules, or use a multi-language SBOM tool. Merge the reports and check them against one shared policy file. Scan container images and vendored code separately, because package managers do not see them.

## 96: What belongs in an open source release checklist?

Include a LICENSE file, copyright lines in the source, a dependency license report, a third-party notices file, and a check that no secrets or proprietary code went into the repository. Add trademark notes if the project has a trademark policy. Set the package license field, and link to the contributor guide that explains the CLA or DCO rules.

## 97: What are inbound and outbound licenses?

The inbound license is the terms under which contributions come into a project, which a DCO or CLA can set. The outbound license is the terms under which the project gives the code to users. Many projects use the same license for both, which is called inbound equals outbound. Apache 2.0 projects often follow this rule.

## 98: How does a GPL dependency affect a product's own code?

If your product distributes the GPL project, and the product is one combined work with it, you usually have to release the source of the combined work under the GPL. Users must get the right to change and redistribute it. Check whether the link between the two is a plugin, a separate process, or a direct link, because the answer can change with the architecture.

## 99: How do you explain a license choice to a non-lawyer manager?

Keep it short and use plain terms. Permissive means others can use the code in closed products if they keep the notice. Copyleft means changes must be shared when the product ships. Show the list of dependencies and the policy. Say which decisions need legal help, and why.

## 100: What happens to the license when a contributor's code is removed?

The license still applies to the code that remains. The contributor keeps the copyright in their own code unless they assigned it, so any of their code still in the project remains under the project's license. Some projects rewrite code that has a disputed origin, which is a practical way to clean up the history.

# Advanced Questions (101-150)

## 101: What do the Terraform and OpenTofu cases show about source-available licenses?

HashiCorp changed Terraform from MPL 2.0 to the Business Source License 1.1 in August 2023. Companies that built competing products or offered Terraform as a service had to rethink their plans. Community members forked the last MPL-licensed release, Terraform 1.5.7, as OpenTF, which was renamed OpenTofu. OpenTofu is licensed under MPL 2.0 and is hosted by the Linux Foundation. The case shows that a license change can split a community, and that a fork can keep the old license going.

## 102: What happened with Redis licenses?

In March 2024, Redis moved from the BSD license to a dual license with RSALv2 and SSPLv1, which are not OSI-approved. Cloud providers and many users objected, and the Linux Foundation project Valkey was started as a BSD-licensed fork. In May 2025, Redis 8 added AGPLv3 as a third option, which gives users an OSI-approved license again. Redis describes this as adding an option, not as a full return to the old license.

## 103: How did the Elasticsearch license change play out?

In early 2021, Elastic moved Elasticsearch and Kibana to the SSPL and the Elastic License 2.0, which blocked cloud providers from offering them as managed services. AWS forked the last Apache 2.0 release, 7.10.2, as OpenSearch under Apache 2.0 in April 2021. In August 2024, Elastic added AGPLv3 as a third license option. OpenSearch is still developed, and many teams use it.

## 104: What does the Grafana AGPL change show?

Grafana moved from Apache 2.0 to AGPLv3 in 2021, starting with Grafana 8. The aim was to keep the project open source while requiring cloud providers that run modified versions as a service to share their changes. Companies that had an AGPL ban had to stay on the older Apache 2.0 release or review the change with their legal team.

## 105: What did MongoDB's move to the SSPL show?

MongoDB moved to the SSPL in 2018 after cloud providers began offering MongoDB as a service. The OSI did not approve the SSPL, and some Linux distributions dropped MongoDB packages because of the license. The case shows that a license meant to stop cloud resellers can also push away users who need a clearly open license.

## 106: Why do forks matter after a license change?

A fork lets the community keep developing from the last open version. It needs that version's license to allow copying, which is why the last open release matters. Forks can split contributors and can also face trademark issues, so they often pick a new name. Valkey and OpenTofu both show how a fork can gain support from large companies and developers.

## 107: How do CLAs help or hurt when a project changes its license?

A CLA that grants relicensing rights lets the project change the license for all past contributions without asking each person again. Without that right, relicensing needs consent from every copyright holder. For a large project such as the Linux kernel, that is almost impossible. Some contributors dislike CLAs because they feel the project gets too much control over their code.

## 108: How do you design a dual licensing business model?

Keep an open source license for the community, and sell a commercial license to companies that cannot follow the open source terms. The company must hold the copyright or have CLA rights to all the code it offers under both licenses. Support contracts often come with the commercial license. Explain the split clearly, so users know which license applies to them.

## 109: How does open core affect licensing?

An open core product ships a free open source core and keeps some features closed. The license boundary must be clear, meaning the team knows which files are open and which are closed. Linking copyleft code to closed features can break the closed part, so the architecture needs legal review before the split is made.

## 110: What is the patent risk with permissive licenses that have no patent grant?

MIT and BSD do not include an explicit patent grant. Courts may imply some patent permission in certain cases, but the result is unclear and depends on the country. A contributor could sue a user over a patent on their code. Apache 2.0 avoids this with an express patent grant and a termination clause. This is a legal question, so the answer needs a lawyer in the relevant jurisdiction.

## 111: How do you handle AGPL in a SaaS architecture?

There are a few options. You can avoid AGPL dependencies, isolate them in a separate service that talks through a clear interface, or make sure you offer the source of any modifications to users. Isolation helps, but it may not be enough if the two parts form one combined work. Get a legal review, and many companies keep AGPL tools for internal use only.

## 112: How do you tell whether an app and a library form one combined work?

There is no bright line in most countries. Courts and FSF guidance look at how the two parts are coupled. Using internal data structures or building a plugin points to one combined work. Talking over a network socket or running as separate processes is usually treated differently. Borderline cases need legal advice.

## 113: What is the Additional Use Grant in the BSL?

The Additional Use Grant is a parameter that the licensor sets in a BSL 1.1 license. It describes uses that are allowed even though the production use restriction would block them. For example, a licensor can allow production use by small companies or by uses that do not compete with its product. The grant is specific to each project, so you must read the exact text.

## 114: What are the risks of deprecated SPDX identifiers?

SPDX deprecated some identifiers, such as GPL-2.0 and GPL-3.0 without an -only or -or-later suffix, in favor of explicit versions. Older package.json files still use them. Scanners may flag them or read them the wrong way. Normalize the identifiers in your policy, and map each deprecated form to its replacement in one place.

## 115: How do you turn a license policy into a rule a tool can check?

Write the policy as data. List each SPDX identifier with a category, such as allowed, review or banned. Evaluate each dependency's expression against that list. An OR expression passes when at least one option is allowed, and an AND expression passes only when all parts are allowed. Keep the policy file in version control and require review for any change.

```js
const policy = {
  allowed: ["MIT", "Apache-2.0", "BSD-2-Clause", "BSD-3-Clause", "ISC"],
  review: ["MPL-2.0", "LGPL-3.0-only"],
  banned: ["AGPL-3.0-only", "SSPL-1.0"],
};

function isAllowed(license) {
  return policy.allowed.includes(license);
}

console.log(isAllowed("MIT")); // true
console.log(isAllowed("AGPL-3.0-only")); // false
```

## 116: How are machine learning model licenses different?

Model weights can carry licenses such as Apache 2.0, MIT or the OpenRAIL family, which adds use restrictions. Some models are open weights but not open source, because they limit certain uses or do not publish training data. Check the model card and the license file, and remember that the training data may have its own terms.

## 117: What is the Open Database License (ODbL)?

ODbL is a share-alike license for databases, and OpenStreetMap uses it. If you publicly use and change the database, you must share the changes under ODbL. Works produced from the database may also need attribution. ODbL treats database rights separately from the rights in code, so a code license does not cover the data.

## 118: How does the Open Source Definition judge a license?

The Open Source Definition lists criteria. The license must allow free redistribution, include or give access to source code, allow derived works, and not discriminate against people, groups or fields of endeavor. It must not be tied to one product, and it must not restrict other software. A license that bans commercial use fails the field of endeavor rule.

## 119: Why do some companies ban AGPL?

Legal teams often find the AGPL unclear, especially for network use and for what counts as a combined work. The duty to publish modified source over a network is strict, and it is hard to check. Many banned lists are a conservative choice to avoid risk, not a final legal conclusion about every use.

## 120: How do you handle a GPL v2-only dependency in a GPL v3-only project?

GPL-2.0-only and GPL-3.0-only code cannot be combined into one distributed work, because the two licenses do not allow each other's terms. Your options are to use a different library, ask the author to relicense or dual license, or keep the two in separate processes if that is allowed. The -only and -or-later suffixes matter here, so read the SPDX identifiers carefully.

## 121: What are patent termination and patent retaliation clauses?

Apache 2.0 section 3 ends the patent license for any user who sues a contributor or the project over patents covered by the work. GPL v3 also includes patent terms that apply when you pass on a covered work. These clauses discourage patent litigation against the community. They are a main reason many companies prefer Apache 2.0 over MIT for shared infrastructure.

## 122: How do contributor grants interact with code from other projects?

A contributor must submit only code they have the right to share. Code copied from another project may still carry that project's license, which can clash with the new one. A CLA or DCO asks the contributor to confirm their rights, but the confirmation cannot fix an incompatible origin. Review the code, and if the origin is unclear, rewrite it.

## 123: What is a clean-room implementation?

A clean-room implementation writes code from a specification, without copying the code of the original work. Teams often split into two groups to prove that the writers never saw the original code. It is used to avoid copyright claims when someone re-implements a proprietary or copyleft work. The process records must be kept, because they are the evidence.

## 124: How do you run license compliance across a large organization?

Set up a central policy, automated scans in CI, and an SBOM for each release. Create a review queue for new licenses and an inventory of products that use copyleft code. Assign an owner to each product, and train developers on the most common licenses. Keep the records so you can show them in an audit.

## 125: How do export controls relate to open source licenses?

Open source licenses do not override export control laws. Some cryptographic software is restricted in certain countries, and publishing code can fall under rules that differ by country. Teams that distribute software internationally should check local rules and ask counsel. This is a legal question, so the license alone does not answer it.

## 126: Why is the Linux kernel license interesting?

The Linux kernel is licensed under GPL-2.0-only. Its COPYING file adds a note that user programs that use system calls are not derivative works. Contributions use the DCO, and the kernel has thousands of copyright holders. That makes relicensing almost impossible without the agreement of each one, which is the reason the kernel has kept its license.

## 127: How do you change the license of your own open source project?

First, check who holds the copyright in the code, and whether a CLA gives you the right to change the license. If you need consent, ask the contributors in writing. Announce the change and explain the reasons. Keep the old license for the last release under the old terms. Expect a fork, and plan for the trust cost in the community.

## 128: What is a Change License in the BSL?

The Change License is the open source license that a BSL release moves to after its Change Date. Each release has its own Change Date, so the terms can change version by version. Users of a release keep the BSL terms until that release converts. The Change License is written into the license text, so it is easy to check.

## 129: How do you structure a repository with more than one license?

Put each license in its own folder with its own LICENSE file. State in the root README which folder uses which license. Add SPDX headers to the files so that tools can read each one. Make sure build tools and scanners can see each license. Mixing licenses without a good reason makes compliance harder for everyone.

## 130: What does an AND expression in a package license mean?

An AND expression, such as MIT AND BSD-3-Clause, means the package combines code under several licenses. You must comply with all of them at the same time. The scanner has to check every part, not just the first one. A reviewer must also confirm that the combination is allowed for the way you ship the package.

## 131: How do you check the license of a GitHub Action or a Docker image?

Actions and images are separate projects, each with its own license. Read the LICENSE file in the action's repository, or check the image's labels and its base image. Run an image scanner on Docker images. Pin GitHub Actions to a full commit SHA, so the code you review is the code that runs.

## 132: Why is a non-commercial license not open source?

A non-commercial license, such as CC BY-NC, blocks commercial use. The Open Source Definition says a license must not discriminate against a field of endeavor, and commercial use is a field of endeavor. These licenses can still be source-available, but they are not open source under the OSD.

## 133: What does the Elastic License 2.0 restrict?

The Elastic License 2.0 bans offering the software to third parties as a hosted or managed service when that gives access to a substantial part of its features. It also bans circumventing the license key functions in the software. The rest of the license lets people use, copy and change the code. Read the exact text before you offer a product built on it.

## 134: What is a license key restriction?

Some source-available licenses forbid removing the license key checks in the software. Features can be locked behind those checks, even though the code is visible. A scanner cannot see this restriction, because it is in the license text. A reviewer has to read the terms to find it.

## 135: How do you respond to a license violation report on your project?

Acknowledge the report quickly and check the claim. Find the affected code and the people who wrote it. Fix the problem, for example by removing the code, adding the missing notice, or releasing the source. Keep the discussion calm and document each step. Bring in legal help for any serious claim.

## 136: How does license compliance apply to AI-generated code?

The legal position on AI output is still changing, and it varies by country. Teams can use tools that flag output which closely matches public code, and they can set a policy for how AI tools are used. Ask legal before you rely on generated code in a product that you ship.

## 137: How do you relicense an existing codebase under a CLA?

A CLA that grants relicensing rights lets you change the license for the contributions it covers. Check that every contributor signed before the change, and that no third-party code is included under the CLA. Earlier releases stay under their original license. Document which code was covered and when.

## 138: What are the trade-offs between AGPL and SSPL for a database?

The AGPL requires sharing modified source with users who interact with the software over a network, and it is OSI-approved. The SSPL extends the duty to the whole service stack, which makes it broader and not OSI-approved. Companies choose the SSPL when they want stronger protection against cloud resellers, but they accept that many users will avoid it.

## 139: What should a reviewer think when a package uses GPL-3.0-or-later AND MIT?

The package needs both the GPL-3.0-or-later terms and the MIT terms. The GPL covers the combined work, so redistribution may be restricted. The reviewer must check whether the package can be shipped in the product, and under which conditions. The MIT part only adds a notice requirement.

## 140: How do you handle trademark conflicts in a fork?

Rename the fork, remove the original logos, and state clearly how the fork relates to the original. Many forks rename themselves to avoid trademark claims, and Valkey and OpenTofu both changed their names. Check the original project's trademark policy first, because it may limit what a fork can say.

## 141: What is license proliferation, and why is it a problem?

License proliferation means the number of similar but different licenses keeps growing. Each new license adds work for lawyers, scanners and developers, and small differences can lead to mistakes. The OSI and many developers discourage creating new licenses when an existing one fits. Scanners and policies handle a few well-known licenses much better than many custom ones.

## 142: How do you avoid license conflicts in a plugin ecosystem?

Set a minimum license requirement for plugins and publish a guide that explains it. Use a plugin API that clearly separates plugin code from core code. Review plugins that link to the core's internal parts, because those are more likely to form a combined work. Keep a list of approved plugin licenses for each host version.

## 143: What is a choice of law clause, and why does it matter?

A choice of law clause says which country's law governs a contract. Many open source licenses do not include one, so the law that applies in a dispute depends on the jurisdiction. Copyright rules differ between countries, which can change how a license is read. Companies with users in several countries should ask counsel about this.

## 144: How do you assess a fork that was made without permission?

The fork's author may not have the right to relicense the code or may break the original license. Check the upstream license, the commit history and the fork's LICENSE file. A fork that drops the original copyright notices breaks permissive terms too. Get legal advice before you use or ship it.

## 145: What is license washing?

License washing is the practice of copying code from a copyleft project into a permissive or closed project, often by rewriting it or by using it through a different path, to avoid the obligations. Courts treat derivative works seriously, so this is not a safe workaround. A clean-room process is the legitimate way to reimplement an idea without copying the expression.

## 146: What should a contribution guide say about licensing?

It should state the inbound license, which is usually the same as the outbound license. It should say whether contributors must sign a CLA or add a DCO sign-off. It should explain how to add copyright headers, how to disclose third-party code, and where to find the LICENSE file. Keep the guide short, so people actually read it.

## 147: How do you answer a customer who asks for an SBOM with licenses?

Generate an SBOM from the build in SPDX or CycloneDX format. Include the license data and the version of each component. Check the SBOM against the artifacts you actually shipped, because a lock file alone can miss things. Share it under a non-disclosure agreement if needed, and say what it does not cover.

## 148: What is an open weights model license?

An open weights license publishes the model weights but may limit how they can be used, for example by user count or by field of use. Such a license does not meet the Open Source Definition, because it restricts certain uses. Read the license and the acceptable use policy before you rely on the model in a product.

## 149: Why does a license decision still need legal review when you have good tools?

Tools can find license names, but they cannot judge how code is combined, what counts as distribution, or how laws differ between countries. Copyleft rules are also unsettled in many places. Tools make the review faster and catch most problems, but a lawyer should make the final call on risky cases.

## 150: What would you check first when you inherit a codebase with unknown licenses?

Start with a full scan of direct and transitive dependencies, and produce an SBOM. List every copyleft and unknown license, then check how each one is linked or shipped. Find out whether the product distributes the code or only hosts it, because that decides which duties apply. Send the high-risk items to legal, and fix the unknown ones first.
