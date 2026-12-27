# Architecture Diagrams (C4, UML) Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions and answers about architecture diagrams: 50 easy, 50 moderate and 50 advanced. The answers cover the C4 model, UML diagram types, entity relationship diagrams, and diagrams as code with Mermaid, PlantUML and Structurizr DSL. The C4 answers follow the C4 model as described by Simon Brown, and the Mermaid and PlantUML examples use current syntax as of late 2026.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is an architecture diagram?](#1-what-is-an-architecture-diagram)
- [2: What is the C4 model?](#2-what-is-the-c4-model)
- [3: What are the four levels of the C4 model?](#3-what-are-the-four-levels-of-the-c4-model)
- [4: What is a system context diagram?](#4-what-is-a-system-context-diagram)
- [5: What is a container in the C4 model?](#5-what-is-a-container-in-the-c4-model)
- [6: What is a component diagram in the C4 model?](#6-what-is-a-component-diagram-in-the-c4-model)
- [7: What is the code level in the C4 model?](#7-what-is-the-code-level-in-the-c4-model)
- [8: Who is the audience for a system context diagram?](#8-who-is-the-audience-for-a-system-context-diagram)
- [9: How do you show people in a C4 diagram?](#9-how-do-you-show-people-in-a-c4-diagram)
- [10: What are supplementary diagrams in the C4 model?](#10-what-are-supplementary-diagrams-in-the-c4-model)
- [11: What is UML?](#11-what-is-uml)
- [12: What are the two main groups of UML diagrams?](#12-what-are-the-two-main-groups-of-uml-diagrams)
- [13: What is a UML class diagram?](#13-what-is-a-uml-class-diagram)
- [14: What is a UML sequence diagram?](#14-what-is-a-uml-sequence-diagram)
- [15: What is a lifeline and what is a message in a sequence diagram?](#15-what-is-a-lifeline-and-what-is-a-message-in-a-sequence-diagram)
- [16: What is a UML activity diagram?](#16-what-is-a-uml-activity-diagram)
- [17: What is a UML state machine diagram?](#17-what-is-a-uml-state-machine-diagram)
- [18: What is a UML component diagram?](#18-what-is-a-uml-component-diagram)
- [19: What is a UML deployment diagram?](#19-what-is-a-uml-deployment-diagram)
- [20: What is an entity relationship diagram?](#20-what-is-an-entity-relationship-diagram)
- [21: What is a primary key and a foreign key in an ERD?](#21-what-is-a-primary-key-and-a-foreign-key-in-an-erd)
- [22: What is cardinality in an ERD?](#22-what-is-cardinality-in-an-erd)
- [23: What is Mermaid?](#23-what-is-mermaid)
- [24: What is PlantUML?](#24-what-is-plantuml)
- [25: What is Structurizr DSL?](#25-what-is-structurizr-dsl)
- [26: What is diagrams as code and why would a team use it?](#26-what-is-diagrams-as-code-and-why-would-a-team-use-it)
- [27: How do you draw a class diagram in Mermaid?](#27-how-do-you-draw-a-class-diagram-in-mermaid)
- [28: How do you write a sequence diagram in Mermaid?](#28-how-do-you-write-a-sequence-diagram-in-mermaid)
- [29: How do you draw a state diagram in Mermaid?](#29-how-do-you-draw-a-state-diagram-in-mermaid)
- [30: How do you write an entity relationship diagram in Mermaid?](#30-how-do-you-write-an-entity-relationship-diagram-in-mermaid)
- [31: How do you write a sequence diagram in PlantUML?](#31-how-do-you-write-a-sequence-diagram-in-plantuml)
- [32: How do you write a component diagram in PlantUML?](#32-how-do-you-write-a-component-diagram-in-plantuml)
- [33: How do you write a C4 container diagram in PlantUML?](#33-how-do-you-write-a-c4-container-diagram-in-plantuml)
- [34: How do you define a system and its containers in Structurizr DSL?](#34-how-do-you-define-a-system-and-its-containers-in-structurizr-dsl)
- [35: What does the views block do in Structurizr DSL?](#35-what-does-the-views-block-do-in-structurizr-dsl)
- [36: What does autoLayout do in Structurizr DSL?](#36-what-does-autolayout-do-in-structurizr-dsl)
- [37: What is a system boundary in the C4 model?](#37-what-is-a-system-boundary-in-the-c4-model)
- [38: How should you label relationships in a C4 diagram?](#38-how-should-you-label-relationships-in-a-c4-diagram)
- [39: What is the technology label on a C4 element?](#39-what-is-the-technology-label-on-a-c4-element)
- [40: What is an association in a UML class diagram?](#40-what-is-an-association-in-a-uml-class-diagram)
- [41: What is inheritance in a UML class diagram?](#41-what-is-inheritance-in-a-uml-class-diagram)
- [42: What is a UML use case diagram?](#42-what-is-a-uml-use-case-diagram)
- [43: What is a swimlane in an activity diagram?](#43-what-is-a-swimlane-in-an-activity-diagram)
- [44: What is an initial node and a final node?](#44-what-is-an-initial-node-and-a-final-node)
- [45: Why should a diagram include a legend or a key?](#45-why-should-a-diagram-include-a-legend-or-a-key)
- [46: What is the difference between a diagram and a model?](#46-what-is-the-difference-between-a-diagram-and-a-model)
- [47: What is a node in a UML deployment diagram?](#47-what-is-a-node-in-a-uml-deployment-diagram)
- [48: What is a Mermaid C4 diagram?](#48-what-is-a-mermaid-c4-diagram)
- [49: How should you name things in an architecture diagram?](#49-how-should-you-name-things-in-an-architecture-diagram)
- [50: What is a deployment node in the C4 model?](#50-what-is-a-deployment-node-in-the-c4-model)

### Moderate Questions (51-100)

- [51: When should you draw a container diagram instead of a component diagram?](#51-when-should-you-draw-a-container-diagram-instead-of-a-component-diagram)
- [52: How do you decide what to leave out of a diagram?](#52-how-do-you-decide-what-to-leave-out-of-a-diagram)
- [53: How do you show an asynchronous message in a sequence diagram?](#53-how-do-you-show-an-asynchronous-message-in-a-sequence-diagram)
- [54: How do you show a branch or a loop in a Mermaid sequence diagram?](#54-how-do-you-show-a-branch-or-a-loop-in-a-mermaid-sequence-diagram)
- [55: What is a dynamic view in Structurizr DSL?](#55-what-is-a-dynamic-view-in-structurizr-dsl)
- [56: How do you change colors and shapes in Structurizr DSL?](#56-how-do-you-change-colors-and-shapes-in-structurizr-dsl)
- [57: How do you split a large Structurizr workspace across files?](#57-how-do-you-split-a-large-structurizr-workspace-across-files)
- [58: How do you show deployments in Structurizr DSL?](#58-how-do-you-show-deployments-in-structurizr-dsl)
- [59: What is Structurizr Lite?](#59-what-is-structurizr-lite)
- [60: How do you keep an ERD in sync with the database?](#60-how-do-you-keep-an-erd-in-sync-with-the-database)
- [61: How can you generate a diagram from code?](#61-how-can-you-generate-a-diagram-from-code)
- [62: How do you put a Mermaid diagram in a Markdown file on GitHub?](#62-how-do-you-put-a-mermaid-diagram-in-a-markdown-file-on-github)
- [63: How do you draw a flowchart in Mermaid with groups?](#63-how-do-you-draw-a-flowchart-in-mermaid-with-groups)
- [64: What is the difference between a UML class diagram and an ERD?](#64-what-is-the-difference-between-a-uml-class-diagram-and-an-erd)
- [65: How do you show aggregation and composition in Mermaid class diagrams?](#65-how-do-you-show-aggregation-and-composition-in-mermaid-class-diagrams)
- [66: What is a common mistake in sequence diagrams?](#66-what-is-a-common-mistake-in-sequence-diagrams)
- [67: How do you show a user action and a background job in one sequence diagram?](#67-how-do-you-show-a-user-action-and-a-background-job-in-one-sequence-diagram)
- [68: How do you show a single sign-on or OAuth flow in a sequence diagram?](#68-how-do-you-show-a-single-sign-on-or-oauth-flow-in-a-sequence-diagram)
- [69: How do you show multiple environments in an architecture diagram?](#69-how-do-you-show-multiple-environments-in-an-architecture-diagram)
- [70: How do you show a message broker in a container diagram?](#70-how-do-you-show-a-message-broker-in-a-container-diagram)
- [71: How do you show an external system in a C4 diagram?](#71-how-do-you-show-an-external-system-in-a-c4-diagram)
- [72: How do you add a note to a sequence diagram in Mermaid?](#72-how-do-you-add-a-note-to-a-sequence-diagram-in-mermaid)
- [73: How do you show activation bars in a sequence diagram?](#73-how-do-you-show-activation-bars-in-a-sequence-diagram)
- [74: How do you export a diagram to an image?](#74-how-do-you-export-a-diagram-to-an-image)
- [75: How do you review diagram changes in a pull request?](#75-how-do-you-review-diagram-changes-in-a-pull-request)
- [76: How do you show a retry or a timeout in a sequence diagram?](#76-how-do-you-show-a-retry-or-a-timeout-in-a-sequence-diagram)
- [77: What is a trust boundary and how do you show it?](#77-what-is-a-trust-boundary-and-how-do-you-show-it)
- [78: How do you show data flows for a threat model?](#78-how-do-you-show-data-flows-for-a-threat-model)
- [79: What is a bounded context and how does it show up in diagrams?](#79-what-is-a-bounded-context-and-how-does-it-show-up-in-diagrams)
- [80: How do you show a microservice architecture without it becoming a mess?](#80-how-do-you-show-a-microservice-architecture-without-it-becoming-a-mess)
- [81: What is the difference between a logical view and a physical view?](#81-what-is-the-difference-between-a-logical-view-and-a-physical-view)
- [82: What is the 4+1 architectural view model?](#82-what-is-the-41-architectural-view-model)
- [83: How do you show a cache in an architecture diagram?](#83-how-do-you-show-a-cache-in-an-architecture-diagram)
- [84: How do you show a CDN and an edge layer?](#84-how-do-you-show-a-cdn-and-an-edge-layer)
- [85: How do you draw an AWS architecture diagram in a tool-neutral way?](#85-how-do-you-draw-an-aws-architecture-diagram-in-a-tool-neutral-way)
- [86: What is the difference between a sequence diagram and a dynamic diagram?](#86-what-is-the-difference-between-a-sequence-diagram-and-a-dynamic-diagram)
- [87: How do you show a synchronous and an asynchronous call in the same diagram?](#87-how-do-you-show-a-synchronous-and-an-asynchronous-call-in-the-same-diagram)
- [88: How do you handle a diagram that has become out of date?](#88-how-do-you-handle-a-diagram-that-has-become-out-of-date)
- [89: What is the difference between a diagram for developers and one for executives?](#89-what-is-the-difference-between-a-diagram-for-developers-and-one-for-executives)
- [90: How do you show failure modes in an architecture diagram?](#90-how-do-you-show-failure-modes-in-an-architecture-diagram)
- [91: What is the Model-View-Controller pattern in a UML diagram?](#91-what-is-the-model-view-controller-pattern-in-a-uml-diagram)
- [92: How do you show a plugin or extension point in a component diagram?](#92-how-do-you-show-a-plugin-or-extension-point-in-a-component-diagram)
- [93: What are the main UML relationship types and when do you use each?](#93-what-are-the-main-uml-relationship-types-and-when-do-you-use-each)
- [94: How do you show an interface in a UML class diagram?](#94-how-do-you-show-an-interface-in-a-uml-class-diagram)
- [95: Why do diagrams often fail in design reviews?](#95-why-do-diagrams-often-fail-in-design-reviews)
- [96: How do you use an architecture diagram in a design review?](#96-how-do-you-use-an-architecture-diagram-in-a-design-review)
- [97: What should a design review diagram always include?](#97-what-should-a-design-review-diagram-always-include)
- [98: What are common mistakes when using C4 diagrams?](#98-what-are-common-mistakes-when-using-c4-diagrams)
- [99: What are common mistakes when using UML diagrams?](#99-what-are-common-mistakes-when-using-uml-diagrams)
- [100: What are common mistakes when keeping diagrams current?](#100-what-are-common-mistakes-when-keeping-diagrams-current)

### Advanced Questions (101-150)

- [101: How do you design a diagram set for a large platform with many teams?](#101-how-do-you-design-a-diagram-set-for-a-large-platform-with-many-teams)
- [102: How do you model the difference between a service boundary and a deployment boundary?](#102-how-do-you-model-the-difference-between-a-service-boundary-and-a-deployment-boundary)
- [103: How do you show eventual consistency in a sequence diagram?](#103-how-do-you-show-eventual-consistency-in-a-sequence-diagram)
- [104: How do you show the saga pattern in a diagram?](#104-how-do-you-show-the-saga-pattern-in-a-diagram)
- [105: How do you represent a state machine for a long running process in a diagram?](#105-how-do-you-represent-a-state-machine-for-a-long-running-process-in-a-diagram)
- [106: How do you show scaling in a deployment diagram?](#106-how-do-you-show-scaling-in-a-deployment-diagram)
- [107: What does a good deployment diagram show for a multi-region setup?](#107-what-does-a-good-deployment-diagram-show-for-a-multi-region-setup)
- [108: How do you model access control in an architecture diagram?](#108-how-do-you-model-access-control-in-an-architecture-diagram)
- [109: How do you show data classification and residency in a diagram?](#109-how-do-you-show-data-classification-and-residency-in-a-diagram)
- [110: What is the trade-off between a single large diagram and many small ones?](#110-what-is-the-trade-off-between-a-single-large-diagram-and-many-small-ones)
- [111: How does Structurizr handle multiple views of one model, and why does that matter?](#111-how-does-structurizr-handle-multiple-views-of-one-model-and-why-does-that-matter)
- [112: How do you use the Structurizr DSL implied relationships setting?](#112-how-do-you-use-the-structurizr-dsl-implied-relationships-setting)
- [113: How do you make an architecture diagram accessible?](#113-how-do-you-make-an-architecture-diagram-accessible)
- [114: How do you show the security of a message queue in a diagram?](#114-how-do-you-show-the-security-of-a-message-queue-in-a-diagram)
- [115: How do you model event sourcing in diagrams?](#115-how-do-you-model-event-sourcing-in-diagrams)
- [116: What is the role of an ADR alongside a diagram?](#116-what-is-the-role-of-an-adr-alongside-a-diagram)
- [117: How do you handle a system that is too large for one container diagram?](#117-how-do-you-handle-a-system-that-is-too-large-for-one-container-diagram)
- [118: What are the trade-offs of automatic diagram generation from code?](#118-what-are-the-trade-offs-of-automatic-diagram-generation-from-code)
- [119: How do you show a hybrid or multi-cloud architecture?](#119-how-do-you-show-a-hybrid-or-multi-cloud-architecture)
- [120: How do you draw a diagram for a legacy system that nobody fully understands?](#120-how-do-you-draw-a-diagram-for-a-legacy-system-that-nobody-fully-understands)
- [121: How do you show a migration from an old system to a new one?](#121-how-do-you-show-a-migration-from-an-old-system-to-a-new-one)
- [122: What is a strangler fig diagram?](#122-what-is-a-strangler-fig-diagram)
- [123: How do you represent a circuit breaker or bulkhead in a diagram?](#123-how-do-you-represent-a-circuit-breaker-or-bulkhead-in-a-diagram)
- [124: How do you show performance budgets or capacity numbers in an architecture diagram?](#124-how-do-you-show-performance-budgets-or-capacity-numbers-in-an-architecture-diagram)
- [125: What makes a diagram a good long term asset?](#125-what-makes-a-diagram-a-good-long-term-asset)
- [126: How would you review an architecture diagram that a colleague sent you?](#126-how-would-you-review-an-architecture-diagram-that-a-colleague-sent-you)
- [127: How do you decide between Mermaid, PlantUML and Structurizr DSL for a team?](#127-how-do-you-decide-between-mermaid-plantuml-and-structurizr-dsl-for-a-team)
- [128: How do you test that a diagram file is valid in CI?](#128-how-do-you-test-that-a-diagram-file-is-valid-in-ci)
- [129: How do you structure a repository that stores architecture diagrams as code?](#129-how-do-you-structure-a-repository-that-stores-architecture-diagrams-as-code)
- [130: What should you do when the diagram tool and the code disagree?](#130-what-should-you-do-when-the-diagram-tool-and-the-code-disagree)
- [131: How do you show a message contract between two services in a diagram?](#131-how-do-you-show-a-message-contract-between-two-services-in-a-diagram)
- [132: What is the role of the deployment view in a security review?](#132-what-is-the-role-of-the-deployment-view-in-a-security-review)
- [133: How do you show a graph of module dependencies for a monolith?](#133-how-do-you-show-a-graph-of-module-dependencies-for-a-monolith)
- [134: How do you design a Structurizr workspace for a platform with many systems?](#134-how-do-you-design-a-structurizr-workspace-for-a-platform-with-many-systems)
- [135: What is the cost of keeping an architecture diagram current?](#135-what-is-the-cost-of-keeping-an-architecture-diagram-current)
- [136: How do you explain a diagram to a new hire during onboarding?](#136-how-do-you-explain-a-diagram-to-a-new-hire-during-onboarding)
- [137: How do you use diagrams in an incident review?](#137-how-do-you-use-diagrams-in-an-incident-review)
- [138: How do you check whether a diagram matches a running system?](#138-how-do-you-check-whether-a-diagram-matches-a-running-system)
- [139: How do you show a read-heavy and a write-heavy path differently?](#139-how-do-you-show-a-read-heavy-and-a-write-heavy-path-differently)
- [140: What is a common mistake in deployment diagrams?](#140-what-is-a-common-mistake-in-deployment-diagrams)
- [141: How do you show a serverless architecture in a diagram?](#141-how-do-you-show-a-serverless-architecture-in-a-diagram)
- [142: How do you describe a diagram in a pull request description?](#142-how-do-you-describe-a-diagram-in-a-pull-request-description)
- [143: What are the risks of putting too much detail in a diagram?](#143-what-are-the-risks-of-putting-too-much-detail-in-a-diagram)
- [144: How do you check that a diagram is useful for its audience?](#144-how-do-you-check-that-a-diagram-is-useful-for-its-audience)
- [145: How do you show a service mesh in an architecture diagram?](#145-how-do-you-show-a-service-mesh-in-an-architecture-diagram)
- [146: How do you handle the diagram for a system with many external integrations?](#146-how-do-you-handle-the-diagram-for-a-system-with-many-external-integrations)
- [147: What is the purpose of a dynamic view in a design, and when is it the wrong tool?](#147-what-is-the-purpose-of-a-dynamic-view-in-a-design-and-when-is-it-the-wrong-tool)
- [148: What are the signs that an architecture diagram needs to be split or redrawn?](#148-what-are-the-signs-that-an-architecture-diagram-needs-to-be-split-or-redrawn)
- [149: How do you choose the right diagram for a question about a system?](#149-how-do-you-choose-the-right-diagram-for-a-question-about-a-system)
- [150: What is the most important thing to remember about architecture diagrams?](#150-what-is-the-most-important-thing-to-remember-about-architecture-diagrams)

---

# Easy Questions (1-50)

## 1: What is an architecture diagram?

An architecture diagram is a picture of a software system. It shows the main parts of the system, how those parts talk to each other, and where they run. Teams use it to explain a design to others, to spot problems early, and to keep a shared picture of the system over time.

There is no single standard format for architecture diagrams. Some teams draw boxes and arrows by hand, while others use a notation such as C4 or UML. What matters most is that the diagram is clear about what it shows and who it is for.

## 2: What is the C4 model?

The C4 model is a way to draw software architecture as a set of zoomable diagrams. It was created by Simon Brown. It has four levels: context, container, component and code. Each level zooms into one box from the level above, so a reader can start with the big picture and go deeper only when they need to.

The name C4 comes from those four levels. The model is about communication. It does not force you to use one tool, and it does not define a strict notation. It gives teams a shared vocabulary for talking about systems.

## 3: What are the four levels of the C4 model?

The four levels are:

- **System context**: the software system as one box, plus the people and other systems it talks to.
- **Container**: the separately running or deployable parts inside the system, such as a web app, an API and a database.
- **Component**: the major building blocks inside one container, such as services, controllers or repositories.
- **Code**: the classes, functions or interfaces that make up one component. This level is usually generated from code, not drawn by hand.

Most teams only draw the first two or three levels. The code level is rarely useful as a hand-drawn diagram because it goes out of date fast.

## 4: What is a system context diagram?

A system context diagram shows the software system you are building as a single box in the middle. Around it you place the people who use the system and the other software systems it depends on. Arrows show the main interactions, with a short label on each arrow.

It is the highest level of the C4 model and the easiest one to understand. A product manager, a new team member or an external partner can read it without knowing any technical details. Keep it free of internal detail. Do not show databases or services here.

## 5: What is a container in the C4 model?

In C4, a container is something that runs or stores data separately, such as a web application, a mobile app, a REST API, a message queue or a database. A container is not the same as a Docker container, although a C4 container can be deployed as one. The word means "a unit that has to be running for the system to work."

Each container should have a name, a short description and a technology choice, such as "React single page app" or "PostgreSQL database". The technology label helps readers understand what they are looking at.

## 6: What is a component diagram in the C4 model?

A component diagram zooms into one container and shows the main components inside it. A component is a group of related code behind a clear interface, such as an order service, a payment gateway client or an authentication module.

Component diagrams are most useful for the containers that hold the most logic, usually the backend API. Only draw them when the container is big enough to need explaining. A small container with three files does not need a component diagram.

## 7: What is the code level in the C4 model?

The code level is the lowest level. It zooms into one component and shows the classes, interfaces or functions behind it. In the original C4 material this level was shown with UML class diagrams.

Most teams do not maintain code-level diagrams by hand. The code is already the most accurate description of itself. If a team needs a code-level view, it is usually generated from the source with a tool, and it is only used when someone is working on that exact part.

## 8: Who is the audience for a system context diagram?

The audience is wide. It includes non-technical stakeholders, product managers, new hires, support staff, security reviewers and people from other teams. Because of that, the system context diagram should use plain names and avoid technical terms.

A good test is to show the diagram to someone outside engineering and ask them what the system does and who uses it. If they can answer, the diagram works.

## 9: How do you show people in a C4 diagram?

In C4, people are drawn as a person shape or a box labelled "Person". A person is a role, not a specific individual. Use "Customer", "Store manager" or "Support agent" rather than a name like "John".

Show each person with a short description of what they do with the system. This helps readers see who the system serves without reading the code.

## 10: What are supplementary diagrams in the C4 model?

The C4 model has four core levels, and it also suggests a few extra diagrams that help the reader. The most common are:

- **System landscape**: all the software systems in one company or product area, with their relationships.
- **Dynamic diagram**: a numbered series of steps that shows how elements in one scenario work together, such as a checkout flow.
- **Deployment diagram**: how containers map to servers, cloud services, networks or regions.

These diagrams do not replace the four levels. They answer questions that the core levels cannot answer, such as "where does this run?" or "what happens in this order?"

## 11: What is UML?

UML stands for Unified Modeling Language. It is a standard notation for drawing software models, and it is maintained by the Object Management Group (OMG). The current version is UML 2.5.1, published in 2017.

UML has many diagram types. Some describe the structure of a system, such as class and component diagrams. Others describe behavior, such as sequence and activity diagrams. Teams use only the few types they need. Most do not use all of them.

## 12: What are the two main groups of UML diagrams?

UML diagrams are split into two groups:

- **Structure diagrams** show what the parts of a system are and how they are connected. Examples are class, component, deployment, object and package diagrams.
- **Behavior diagrams** show how the system acts over time. Examples are use case, sequence, activity and state machine diagrams.

When you are asked which diagram to use, first decide if the question is about structure or behavior. That usually narrows the choice to two or three types.

## 13: What is a UML class diagram?

A class diagram shows classes, their attributes and methods, and how classes relate to each other. A class is drawn as a box with three parts: the name, the attributes and the operations.

Common relationships include association (a plain line), aggregation (a line with an open diamond), composition (a line with a filled diamond), inheritance (a line with a hollow triangle) and dependency (a dashed arrow). Class diagrams are useful for showing the domain model and the object design, but they become hard to read when they show every class in a large system.

## 14: What is a UML sequence diagram?

A sequence diagram shows how objects or services send messages to each other over time. Time goes down the page, and each participant has a vertical line called a lifeline. Messages are arrows between lifelines, drawn in the order they happen.

Sequence diagrams are very good for showing a single use case, such as "user logs in" or "order is paid". They make it easy to see who calls whom, and in what order, which is hard to see from code alone.

## 15: What is a lifeline and what is a message in a sequence diagram?

A lifeline is the dashed vertical line under each participant in a sequence diagram. It shows that the participant exists during the time shown on the diagram. A participant can be a user, a browser, an API, a database or any other object.

A message is an arrow between two lifelines. A solid arrow with a filled head is a synchronous call, and a dashed arrow with an open head is a reply. Each message has a short name, often a method name or an HTTP call such as `POST /orders`.

## 16: What is a UML activity diagram?

An activity diagram shows the steps in a process, the decisions in it and the parallel work that can happen. It is similar to a flowchart, but it follows the UML rules. It starts with an initial node (a filled circle), shows actions as rounded boxes, uses diamonds for decisions and bars for forks and joins, and ends with a final node (a circle with a ring around it).

Use an activity diagram for business processes or complex logic, such as an order approval flow with several branches. It is less useful for showing how systems talk to each other, which is what sequence diagrams are for.

## 17: What is a UML state machine diagram?

A state machine diagram shows the states an object can be in, and the events that move it from one state to another. For example, an order might move from "Draft" to "Submitted" to "Shipped". Each arrow is labelled with the event that causes the change.

State machine diagrams are useful when an object has clear lifecycle rules, such as a payment, a support ticket or a user account. They help developers find missing transitions, such as "what happens if a shipped order is cancelled?"

## 18: What is a UML component diagram?

A component diagram shows the components of a system and the interfaces they provide and require. A component is drawn as a box with a small component icon in the corner. Interfaces are drawn as small circles (provided) or half circles (required).

The C4 component level and the UML component diagram are related but not the same. UML component diagrams are more formal and show interfaces in detail. C4 component diagrams are simpler and focus on the responsibilities of each part.

## 19: What is a UML deployment diagram?

A deployment diagram shows how software is deployed onto hardware or infrastructure. The main parts are nodes, which are physical or virtual machines, containers, or cloud services. Artifacts such as compiled files or Docker images are drawn inside the nodes, and lines show the communication paths between them.

Deployment diagrams answer questions such as "which server runs the API?" and "how many database replicas do we have?" They are useful for ops teams, security reviews and capacity planning.

## 20: What is an entity relationship diagram?

An entity relationship diagram, or ERD, shows the tables or entities in a database, the columns inside each table, and the relationships between them. Each table is a box. Lines between boxes show how rows in one table link to rows in another.

ERDs are the most common diagram for data design. They are used in database design reviews, migrations and onboarding. Many database tools can generate an ERD from an existing schema.

## 21: What is a primary key and a foreign key in an ERD?

A primary key is a column, or a set of columns, that uniquely identifies each row in a table. A foreign key is a column that points to the primary key of another table. For example, `orders.customer_id` is a foreign key that points to `customers.id`.

In an ERD, primary keys are often marked as PK and foreign keys as FK inside the table box. This makes it easy to see how the tables connect without reading the SQL.

## 22: What is cardinality in an ERD?

Cardinality describes how many rows in one table can link to rows in another. Common cases are one to one, one to many and many to many. A customer can have many orders, but each order has one customer. That is a one to many relationship.

Most ERD notations draw cardinality at the ends of the line. The crow's foot notation is common: a single line means one, a circle means zero, and the three-pronged foot means many. Mermaid uses symbols such as `||--o{` for the same idea.

## 23: What is Mermaid?

Mermaid is an open source tool that turns text into diagrams. You write a diagram in a simple text syntax, and Mermaid renders it as an SVG image. It supports flowcharts, sequence diagrams, class diagrams, state diagrams, ER diagrams, Gantt charts and more.

Mermaid is built into many tools, including GitHub, GitLab, Notion and many Markdown editors. Because the diagram is plain text, it can be stored in Git, reviewed in pull requests and changed like code.

## 24: What is PlantUML?

PlantUML is an open source tool that creates UML diagrams from plain text. You write the diagram between `@startuml` and `@enduml` tags, and PlantUML renders it to an image. It supports all UML diagram types and has a large standard library, including a C4 library.

PlantUML needs Java or a server to render diagrams, unlike Mermaid, which renders in the browser. Many teams use PlantUML when they need full UML support or a set of stencils and macros.

## 25: What is Structurizr DSL?

Structurizr DSL is a domain-specific language for describing software architecture with the C4 model. You write one text file that describes the people, software systems, containers, components and deployments. From that one model you can generate several views, such as a system context view and a container view.

The main idea is that the model is the single source of truth and the diagrams are generated from it. If a container is renamed in the model, it changes in every diagram that shows it.

## 26: What is diagrams as code and why would a team use it?

Diagrams as code means writing diagrams in a text format, such as Mermaid, PlantUML or Structurizr DSL, instead of drawing them in a visual editor. The text file lives in the same repository as the code.

Teams use it for several reasons. The diagrams can be reviewed in pull requests, diffs show what changed, and there is no need to keep a separate copy of the drawing in a slide deck. The tradeoff is that the layout is less controlled, and complex diagrams can look messy.

## 27: How do you draw a class diagram in Mermaid?

Start the file with `classDiagram`. Each class has a block with its attributes and methods. Relationships go between class names, with symbols for the type of link. The `<|--` symbol means inheritance.

```mermaid
classDiagram
    class Customer {
        +String id
        +String email
        +placeOrder(items)
    }
    class Order {
        +String id
        +Date createdAt
        +total()
    }
    class SpecialOrder
    Customer "1" --> "*" Order : places
    Order <|-- SpecialOrder
```

The `+` sign means a public member. The text in quotes at each end of the line is the cardinality.

## 28: How do you write a sequence diagram in Mermaid?

Start the file with `sequenceDiagram`, then list the participants in the order you want them to appear. Messages use `->>` for a solid arrow and `-->>` for a dashed reply. Use `actor` for a person.

```mermaid
sequenceDiagram
    actor User
    participant Web as Web App
    participant API
    participant DB as Database
    User->>Web: Submit order
    Web->>API: POST /orders
    API->>DB: Insert order
    DB-->>API: Saved
    API-->>Web: 201 Created
    Web-->>User: Show confirmation
```

Mermaid also supports `alt`, `opt` and `loop` blocks for branches and repeats, but keep the diagram small enough to read.

## 29: How do you draw a state diagram in Mermaid?

Use `stateDiagram-v2` at the top of the file. `[*]` marks the start and end. Each arrow is a transition, and the text after the colon is the event that causes it.

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Submitted: submit
    Submitted --> Approved: approve
    Submitted --> Draft: request changes
    Approved --> Shipped: ship
    Shipped --> [*]
```

Use `stateDiagram-v2` and not the older `stateDiagram` keyword. The v2 version is the one that supports the current features.

## 30: How do you write an entity relationship diagram in Mermaid?

Start the file with `erDiagram`. Relationships use a notation with two symbols on each side of the line. The left side of the relationship is written first, then the line, then the right side. Each table is listed with its columns, and PK or FK can be added after the type.

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDER : places
    ORDER ||--|{ LINE_ITEM : contains
    CUSTOMER {
        int id PK
        string email
    }
    ORDER {
        int id PK
        int customer_id FK
        date created_at
    }
    LINE_ITEM {
        int id PK
        int order_id FK
        int quantity
    }
```

The symbol `||` means exactly one, `o{` means zero or more, and `|{` means one or more.

## 31: How do you write a sequence diagram in PlantUML?

Wrap the diagram in `@startuml` and `@enduml`. Declare participants with keywords such as `actor`, `participant` and `database`, then write messages with `->` for a call and `-->` for a reply. Text after the colon is the label.

```plantuml
@startuml
actor User
participant "Web App" as Web
participant "API" as API
database "Orders DB" as DB

User -> Web : Submit order
Web -> API : POST /orders
API -> DB : Insert order
DB --> API : Saved
API --> Web : 201 Created
Web --> User : Show confirmation
@enduml
```

PlantUML's syntax is more forgiving than Mermaid's, but it is also more varied. Keep to one style across the team.

## 32: How do you write a component diagram in PlantUML?

Use the `component` keyword for boxes, and the `database`, `queue` or `node` keywords for other kinds of elements. Use `-->` to draw a link, and optionally add a label after the colon.

```plantuml
@startuml
component "Web App" as web
component "Order Service" as orders
component "Payment Client" as pay
database "Orders DB" as db
cloud "Payment Provider" as provider

web --> orders : calls
orders --> db : reads and writes
orders --> pay : charges
pay --> provider : HTTPS
@enduml
```

The same file can hold several diagrams if you use `newpage`. Most teams keep one diagram per file so that each one can be linked from documentation.

## 33: How do you write a C4 container diagram in PlantUML?

PlantUML has a C4 standard library. Include it with `!include <C4/C4_Container>`, then use macros such as `Person`, `System`, `Container`, `ContainerDb` and `Rel`. The macros take the alias, the label, the technology and a description.

```plantuml
@startuml
!include <C4/C4_Container>

Person(customer, "Customer", "Buys products")
System_Boundary(shop, "Shop") {
    Container(web, "Web App", "React", "Serves the UI")
    Container(api, "API", "Node.js", "Handles orders")
    ContainerDb(db, "Database", "PostgreSQL", "Stores orders")
}

Rel(customer, web, "Uses", "HTTPS")
Rel(web, api, "Calls", "JSON/HTTPS")
Rel(api, db, "Reads and writes", "SQL")
@enduml
```

This approach gives you C4 diagrams in PlantUML without writing the styling by hand.

## 34: How do you define a system and its containers in Structurizr DSL?

Inside the `model` block, declare people and software systems with `person` and `softwareSystem`. Containers go inside the braces of their system, and each container takes a name, a description and a technology. Relationships use `->`.

```
workspace "Shop" "Online shop" {
    model {
        customer = person "Customer" "Buys products"
        shop = softwareSystem "Shop" "Sells products" {
            web = container "Web App" "Serves the UI" "React"
            api = container "API" "Handles orders" "Node.js"
            db = container "Database" "Stores orders" "PostgreSQL" "Database"
        }

        customer -> web "Uses" "HTTPS"
        web -> api "Calls" "JSON/HTTPS"
        api -> db "Reads and writes" "SQL"
    }
}
```

The names on the left of `=` are identifiers you can use later in the file. They are not shown in the diagram.

## 35: What does the views block do in Structurizr DSL?

The `views` block tells Structurizr which diagrams to draw from the model. Each view type has a keyword: `systemContext` for the system context diagram, `container` for containers, `component` for components, `dynamic` for numbered steps and `deployment` for deployments.

```
views {
    systemContext shop "SystemContext" {
        include *
        autoLayout
    }
    container shop "Containers" {
        include *
        autoLayout lr
    }
}
```

The `include *` line adds every element that is related to the chosen scope. You can also list specific elements, which helps keep large diagrams readable.

## 36: What does autoLayout do in Structurizr DSL?

`autoLayout` tells Structurizr to place the elements in the view for you. You can pass a direction such as `tb` for top to bottom or `lr` for left to right. You can also set spacing values after the direction.

Automatic layout is a good starting point. If a diagram is hard to read, you can set element positions by hand in the Structurizr interface, or change the model to reduce the number of relationships on one view.

## 37: What is a system boundary in the C4 model?

A system boundary is the outline around a set of elements that belong together. In a container diagram, the boundary around all the containers shows what your software system includes. Things outside the boundary are the people and other systems your system talks to.

In the PlantUML C4 library, the `System_Boundary` and `Container_Boundary` macros draw these outlines. Use them to make the scope of the diagram clear at a glance.

## 38: How should you label relationships in a C4 diagram?

A relationship label should say what happens, not how the code works. "Sends order confirmation" is a good label. "Calls method sendEmail on EmailService" is too detailed.

Add the technology as a second label, such as "HTTPS", "JSON over HTTPS", "SQL" or "AMQP". The label is short, and it helps readers see how two parts communicate without reading the code.

## 39: What is the technology label on a C4 element?

Each container and component in C4 should show its main technology, such as "React", "Spring Boot", "PostgreSQL" or "Redis". The technology tells the reader what kind of thing it is and what skills are needed to work on it.

Do not list every library. One or two main technologies are enough. A React app with a state library does not need the state library in the diagram.

## 40: What is an association in a UML class diagram?

An association is a plain line between two classes. It means that one class knows about or uses the other. Each end can have a name, a multiplicity (such as 1 or 0..*) and a navigation arrow that shows which way the link goes.

Associations are the default relationship. If a stronger relationship exists, such as ownership or part-of, use aggregation or composition instead.

## 41: What is inheritance in a UML class diagram?

Inheritance is shown with a solid line that ends in a hollow triangle. The triangle points to the parent class. A subclass inherits attributes and methods from its parent.

In Mermaid, you write the parent and child on one line with `<|--`. In a UML tool, you draw the line from the child to the parent with the hollow triangle at the parent end.

## 42: What is a UML use case diagram?

A use case diagram shows the actors who use a system and the main things they can do, called use cases. Actors are drawn as stick figures. Use cases are ovals. A line connects an actor to each use case it can perform.

Use case diagrams are good for talking to business people about scope. They do not show the order of steps, which is what activity or sequence diagrams are for.

## 43: What is a swimlane in an activity diagram?

A swimlane is a column or row in an activity diagram that groups actions by who or what performs them. For example, one lane might be "Customer", another "Warehouse" and another "Payment system". The actions inside each lane belong to that party.

Swimlanes make handoffs between teams or systems easy to see. They are common in business process diagrams and in workflows that cross several services.

## 44: What is an initial node and a final node?

In UML activity and state machine diagrams, the initial node is a filled black circle. It marks where the flow starts. The final node is a circle with a ring around a filled center. It marks where the flow ends.

Some diagrams have a flow final node, which ends one branch without ending the whole process. That is a more advanced case, but it helps when parallel branches need to stop separately.

## 45: Why should a diagram include a legend or a key?

A legend explains what the shapes, colors and line styles mean. Without one, a reader has to guess. Is the dashed line an async call or a reply? Is the blue box a service or a database?

Keep the legend short. A few lines in the corner are usually enough. If the diagram uses only one shape and one line style, a legend may not be needed.

## 46: What is the difference between a diagram and a model?

A model is the set of facts about a system, such as its containers, components and relationships. A diagram is one view of that model. The same model can produce many diagrams, each showing a different part or a different level.

This difference matters most in tools such as Structurizr, where you edit the model once and generate many views. In a drawing tool, each diagram is a separate picture, and changes have to be made in each one.

## 47: What is a node in a UML deployment diagram?

A node is a piece of hardware or a runtime environment where software runs. Examples include a physical server, a virtual machine, a container runtime or a managed cloud service. Nodes are drawn as 3D boxes.

Nodes can hold other nodes, such as a virtual machine inside a physical server. Artifacts, which are the deployed files, go inside the nodes where they are installed.

## 48: What is a Mermaid C4 diagram?

Mermaid has a C4 diagram type that uses keywords such as `C4Context`, `C4Container` and `C4Component`. You write each element with functions such as `Person`, `System`, `Container` and `Rel`.

The C4 syntax in Mermaid is still marked as experimental, and its layout is less flexible than the PlantUML or Structurizr versions. It is fine for simple diagrams that need to render in a Markdown file.

```mermaid
C4Context
    title System context for the Shop
    Person(customer, "Customer", "Buys products")
    System(shop, "Shop", "Sells products online")
    System_Ext(payments, "Payment Provider", "Takes card payments")
    Rel(customer, shop, "Places orders", "HTTPS")
    Rel(shop, payments, "Charges cards", "HTTPS")
```

## 49: How should you name things in an architecture diagram?

Use names that match the code and the team's language. If the code has an `OrderService`, call it "Order Service" in the diagram, not "Backend thing". Avoid generic names such as "Service 1" or "Module A", because they say nothing.

Keep names consistent across all the diagrams in a project. If a container is called "Web App" in the context diagram, do not call it "Frontend" in the container diagram.

## 50: What is a deployment node in the C4 model?

In C4, a deployment node is a physical or virtual machine, a container runtime or a cloud service where containers run. It is shown in a deployment diagram, which is a supplementary diagram and not one of the four core levels.

A deployment node can be nested. For example, an AWS region can contain an availability zone, which contains a Kubernetes cluster, which contains a pod that runs a container.

# Moderate Questions (51-100)

## 51: When should you draw a container diagram instead of a component diagram?

Draw a container diagram when the question is about deployable parts and how they talk to each other. Examples are "Which parts do we deploy?" or "Where does the data live?" Most teams need a container diagram for every system, because it is the level developers, ops and security staff use most.

Draw a component diagram when one container has enough internal structure to confuse new people. Typical cases are a large backend API, a monolith with many modules or a worker that runs several jobs. Skip it for a small container that a reader can understand from its code layout.

## 52: How do you decide what to leave out of a diagram?

Start from the question the diagram has to answer, then remove everything that does not help answer it. A diagram for a security review needs trust boundaries and data flows, but it does not need the name of every helper class. A diagram for onboarding needs the main parts and how they connect.

A good rule is to keep one diagram to about 10 to 15 elements. If you need more, split the diagram into a higher level overview and a set of detailed views. Do not hide things just to make the picture look clean if a reader needs them to understand the system.

## 53: How do you show an asynchronous message in a sequence diagram?

An asynchronous message is one where the sender does not wait for a reply, such as publishing an event to a queue. In Mermaid, use `-)` for an async arrow. PlantUML has its own arrow styles for this, so check its docs for the exact form before you use it in a team standard.

```mermaid
sequenceDiagram
    participant Orders
    participant Queue
    participant Email
    Orders-)Queue: OrderPlaced event
    Queue-)Email: OrderPlaced event
    Email-->>Email: Send receipt
```

Name the event after what happened, such as "OrderPlaced", not after the action the receiver takes.

## 54: How do you show a branch or a loop in a Mermaid sequence diagram?

Mermaid has block keywords for control flow. `alt` starts an if branch, `else` starts the other path and `end` closes the block. `loop` repeats a set of messages and `opt` shows an optional step.

```mermaid
sequenceDiagram
    participant Web
    participant API
    participant Payments
    Web->>API: Pay for order
    alt Card accepted
        API->>Payments: Charge card
        Payments-->>API: Success
        API-->>Web: 200 OK
    else Card declined
        API-->>Web: 402 Payment Required
    end
    loop Every 5 seconds
        Web->>API: Check status
    end
```

Use these blocks sparingly. Two or three branches are readable. Ten nested branches are a sign that the flow should be split into two diagrams.

## 55: What is a dynamic view in Structurizr DSL?

A dynamic view shows how elements interact for one scenario, such as a checkout. You pick a scope, such as a software system, and then write the relationships in the order they happen. Structurizr numbers the steps for you when it draws the view.

```
dynamic shop "Checkout" "Customer places an order" {
    customer -> web "Adds items to cart"
    web -> api "POST /orders"
    api -> db "Saves order"
    autoLayout
}
```

Dynamic views are the Structurizr version of the sequence diagram. They are good for showing one flow at the container level, and sequence diagrams are better for detail.

## 56: How do you change colors and shapes in Structurizr DSL?

Use a `styles` block inside `views`. You can match elements by their tag, such as `Database`, or by their type, such as `Person`. Set `shape`, `background`, `color` and other properties.

```
views {
    styles {
        element "Person" {
            shape Person
            background #08427b
            color #ffffff
        }
        element "Database" {
            shape Cylinder
        }
        element "External" {
            background #999999
        }
    }
}
```

Use styles to show meaning, such as grey for external systems. Do not use color only to show meaning, because some readers cannot tell colors apart.

## 57: How do you split a large Structurizr workspace across files?

Use `!include` to bring in another DSL file. The path is relative to the file that contains the `!include` line. A common pattern is one file for the model, one for the views and one for the styles.

```
workspace "Shop" {
    !include model.dsl
    !include views.dsl
}
```

Splitting the workspace helps teams work on different parts without merge conflicts. Keep the names of model elements stable, because the views refer to them by name.

## 58: How do you show deployments in Structurizr DSL?

Use a `deploymentEnvironment` block inside `model`. Inside it, add `deploymentNode` for servers, cloud regions or containers, and use `containerInstance` to place a container on a node. Then add a `deployment` view for the environment.

```
model {
    customer = person "Customer"
    shop = softwareSystem "Shop" {
        web = container "Web App" "" "React"
        api = container "API" "" "Node.js"
    }

    live = deploymentEnvironment "Live" {
        region = deploymentNode "AWS eu-west-1" {
            server = deploymentNode "Container Service" {
                containerInstance web
                containerInstance api
            }
        }
    }
}

views {
    deployment shop "Live" "LiveDeployment" {
        include *
        autoLayout
    }
}
```

The `deployment` view takes the software system, the environment name and a key. Replace the empty strings with descriptions if you want them.

## 59: What is Structurizr Lite?

Structurizr Lite is a small server that renders a workspace from DSL files on your own machine. It is often run in Docker. You put your DSL file in a folder, start the container, and open the web page to see the diagrams. It also lets you edit the DSL in the browser and see the result update.

Teams use it for local preview. The same DSL file can be published to the hosted Structurizr service or exported to images.

## 60: How do you keep an ERD in sync with the database?

The best way is to generate the ERD from the live schema or from the migration files. Many database tools and open source libraries can read a schema and output Mermaid or DOT. You can run the generator in CI so that the ERD in the repo is always up to date.

If you have to draw the ERD by hand, add a check in the review process. Any pull request that changes the schema should also change the ERD. Hand drawn ERDs drift quickly, and a stale ERD is often worse than none.

## 61: How can you generate a diagram from code?

You can read the source and output a graph in a text format. For JavaScript modules, tools such as dependency-cruiser can output module graphs in DOT format, and Graphviz can turn that DOT into an image. For architecture models, Structurizr can be fed by annotations or code analysis plugins that build the model from the code.

The output is only as good as the input. Generated diagrams show what exists, not what was intended. They are useful for finding unwanted dependencies, but they can be too detailed to explain a design.

## 62: How do you put a Mermaid diagram in a Markdown file on GitHub?

Put the diagram in a fenced code block with the language set to `mermaid`. GitHub renders the block as a diagram when the page is viewed.

````markdown
```mermaid
flowchart LR
    Client --> API
    API --> DB[(Database)]
```
````

The same approach works in GitLab, Notion and many other Markdown tools. If a tool does not support Mermaid, the diagram shows as plain text, which is still readable.

## 63: How do you draw a flowchart in Mermaid with groups?

Use `flowchart` with a direction such as `LR` for left to right or `TB` for top to bottom. Group nodes with `subgraph`, and link between them with arrows. Node shapes are set with brackets: `[text]` for a box, `(text)` for a rounded box, `[(text)]` for a database cylinder and `{text}` for a decision.

```mermaid
flowchart LR
    subgraph Browser
        UI[React App]
    end
    subgraph Cloud
        API[API] --> DB[(PostgreSQL)]
        API --> Cache[(Redis)]
    end
    UI -->|HTTPS| API
```

Subgraphs are a good way to show boundaries, such as a cloud account or a region.

## 64: What is the difference between a UML class diagram and an ERD?

A UML class diagram describes objects in code: classes, their methods and how they relate. It is about behavior and design. An ERD describes tables in a database: columns, keys and how rows relate. It is about data storage.

The two often look alike, and a class can map to a table. But they answer different questions. A class diagram can have methods and inheritance. An ERD does not have methods, and inheritance is usually turned into extra columns or separate tables.

## 65: How do you show aggregation and composition in Mermaid class diagrams?

Aggregation is a "has" relationship where the part can exist without the whole. Composition is a stronger relationship where the part is owned by the whole and usually dies with it. In Mermaid, aggregation uses `o--` with a hollow diamond and composition uses `*--` with a filled diamond.

```mermaid
classDiagram
    class Team
    class Player
    class Order
    class LineItem
    Team o-- Player : has members
    Order *-- LineItem : owns
```

Players can exist without a team, so that is aggregation. Line items belong to one order, so that is composition.

## 66: What is a common mistake in sequence diagrams?

A common mistake is putting too many participants on one diagram, which makes the arrows hard to follow. Another is mixing internal steps with external calls, such as showing a private method call next to an HTTP request. A third is showing only the happy path and leaving out the error case.

A good sequence diagram shows one scenario, has a clear start and end, and names the participants the way the team names them. If the flow has many branches, use two diagrams.

## 67: How do you show a user action and a background job in one sequence diagram?

Use separate lifelines for the user, the web app, the API and the worker. The user action ends with a message to the queue, and the worker picks up that message later. Use an async arrow for the message to the queue, so the reader can see that the sender does not wait.

Use a note to say that the job runs later, such as "Runs every hour" or "Runs after the event". This prevents readers from assuming the job runs right away.

## 68: How do you show a single sign-on or OAuth flow in a sequence diagram?

List the user's browser, the app, the identity provider and the API as participants. Show the redirect to the login page, the authorization code sent back to the app, and the exchange of that code for tokens. Keep the diagram focused on the browser and server calls, not on the details of token contents.

Security reviewers often ask for this diagram. Mark where tokens are sent and where they are stored, because those points are where the risk is.

## 69: How do you show multiple environments in an architecture diagram?

You can use one diagram per environment, or one diagram with grouping for each environment. A deployment diagram per environment is the clearest way, because each one can show its own hosts, regions and scaling settings. A context or container diagram usually does not need environments.

In Structurizr, use separate deployment environments in the model and one deployment view for each. Keep the names consistent, such as "Dev", "Staging" and "Production".

## 70: How do you show a message broker in a container diagram?

Draw the broker as a container, such as "Kafka" or "RabbitMQ", using a queue or cylinder shape if the tool supports it. Show each producer and consumer with an arrow to the broker, and label the arrows with the event names or topic names.

This makes it clear which services depend on which events. It also shows that the producer does not need to know which consumers exist.

## 71: How do you show an external system in a C4 diagram?

An external system is one your team does not own, such as a payment provider, an email service or a third-party API. In C4, mark it as external, usually with a different color or a grey fill. In Structurizr, you can add the tag `External` and style it in the `styles` block.

Showing external systems helps readers see the risks and the dependencies. A failure in a payment provider affects the checkout flow, so it should be visible on the diagram.

## 72: How do you add a note to a sequence diagram in Mermaid?

Use `Note over` for a note across one or more participants, `Note left of` or `Note right of` for a note beside one. The note sits on the diagram and can explain a rule or a timing detail.

```mermaid
sequenceDiagram
    participant API
    participant Cache
    API->>Cache: Get product
    Note over API,Cache: Cache entries expire after 60 seconds
    Cache-->>API: Product data
```

Notes are a good place to put a short business rule. Keep them short, because long notes make the diagram hard to read.

## 73: How do you show activation bars in a sequence diagram?

An activation bar shows when a participant is busy handling a message. In Mermaid, use `activate` and `deactivate`, or put `+` and `-` after the arrow. In PlantUML, use `activate` and `deactivate`.

```mermaid
sequenceDiagram
    participant Web
    participant API
    Web->>+API: GET /orders/42
    API-->>-Web: Order data
```

Activation bars make it easy to see which call is still waiting for a reply. They are optional, so leave them out when they add clutter.

## 74: How do you export a diagram to an image?

For Mermaid, use the Mermaid CLI. It is published as `@mermaid-js/mermaid-cli` and gives the command `mmdc`. A command such as `npx -p @mermaid-js/mermaid-cli mmdc -i diagram.mmd -o diagram.png` renders the file to a PNG.

For PlantUML, run the jar file on the `.puml` file. By default it writes a PNG next to the source. For Structurizr, the web interface and the CLI can export diagrams to PNG, SVG or PlantUML format. Check the exact options in each tool's help output before you add them to a build script.

## 75: How do you review diagram changes in a pull request?

Treat a diagram like code. Look at the diff of the text file, then render the diagram and check it. Ask whether the change matches the code change, whether any new dependency is missing and whether any element was removed without a reason.

Render the diagram in CI if you can. A syntax error is then caught before merge, and the rendered image can be attached to the pull request for a quick review.

## 76: How do you show a retry or a timeout in a sequence diagram?

Show the retry as a loop or an alt block with a clear limit. For example, the caller tries three times, then gives up. Put the timeout as a note next to the call, with the value, so the reader knows the rule without reading the client code.

```mermaid
sequenceDiagram
    participant Client
    participant Payments
    loop Up to 3 attempts
        Client->>Payments: Charge card (timeout 5s)
        alt Response in time
            Payments-->>Client: Result
        else Timed out
            Note over Client: Wait 1s, then retry
        end
    end
```

Retries are easy to get wrong in real systems. Diagrams like this help the team agree on limits before the code is written.

## 77: What is a trust boundary and how do you show it?

A trust boundary is a line that separates parts of a system that trust each other from parts that do not. Typical boundaries are the edge of the browser, the public internet, the internal network and a third-party service. Data that crosses a boundary needs checks, such as validation, authentication or encryption.

In a container or deployment diagram, draw the boundary as a box around the trusted parts, and label it. Security reviewers use these diagrams to find places where input is not checked.

## 78: How do you show data flows for a threat model?

Use a data flow diagram (DFD) style. Draw processes as circles or boxes, data stores as parallel lines or cylinders, external entities as squares, and data flows as labelled arrows. Each arrow should say what data moves, such as "card token" or "session cookie".

Mark the trust boundaries on the same diagram. Then the threat model can ask, for each arrow that crosses a boundary, "what can go wrong here?" Keep the DFD at the container level, because the component level usually has too much detail for a threat review.

## 79: What is a bounded context and how does it show up in diagrams?

A bounded context is an area of a system with its own language and rules, as described in domain-driven design. In a context map, each bounded context is a box, and lines show how the contexts relate, such as customer and supplier. The relationship type, such as "shared kernel" or "anti-corruption layer", is written on the line.

This is useful when the same word means different things in different parts of the business, such as "account" for billing and for login. A context map keeps those meanings apart on the diagram.

## 80: How do you show a microservice architecture without it becoming a mess?

Start with a system context diagram that shows the platform as one system. Then draw a container diagram that groups services by domain, such as Orders, Payments and Catalog, and shows only the calls that matter for the topic. Do not draw every service-to-service call on one picture.

Use a separate diagram for event flows, with the message broker in the middle. Mark each service with its owning team, so the diagram also shows who to ask about each part.

## 81: What is the difference between a logical view and a physical view?

A logical view shows the parts of a system and how they relate, without saying where they run. A physical view, or deployment view, shows the servers, regions, networks and other infrastructure, and which parts run on each one.

Keep the two apart. Mixing them in one picture makes it hard to change either one. A logical change, such as splitting a service, should not force a new physical diagram, and a physical change, such as moving to another region, should not change the logical view.

## 82: What is the 4+1 architectural view model?

The 4+1 model was proposed by Philippe Kruchten in 1995. It describes a system with five views: logical, development, process, physical and scenarios. The scenarios view, the "+1", ties the other four together using a small set of key use cases.

The model is older than C4 and is still used in some large projects. Many modern teams use C4 for most of the work and borrow ideas from 4+1 when they need a process or deployment view.

## 83: How do you show a cache in an architecture diagram?

Draw the cache as a container, such as Redis, with arrows from the services that read or write it. Label the arrows with the access pattern, such as "read-through" or "write-behind", if the pattern matters for the design.

Show the cache where it sits in the request path. A cache that sits between the API and the database changes the failure story, so readers should see it on the same picture as the database.

## 84: How do you show a CDN and an edge layer?

Show the CDN as a container or system outside your main boundary, between the users and your origin servers. Draw arrows from the browser to the CDN, and from the CDN to the origin. If the edge runs code, such as edge functions, show that as a separate container with its own technology label.

This makes it clear which requests are served from the edge and which reach the origin, which is often the first question in a performance review.

## 85: How do you draw an AWS architecture diagram in a tool-neutral way?

Start with the C4 container view and use the cloud service names as technology labels, such as "Amazon S3", "AWS Lambda" or "Amazon RDS for PostgreSQL". The shape of the diagram does not need to follow the AWS icon set. Keep the same boxes and arrows so the diagram still makes sense when the cloud provider changes.

Use the deployment view for the AWS account, region and availability zone layout. That keeps the logical diagram clean and puts the cloud details in one place.

## 86: What is the difference between a sequence diagram and a dynamic diagram?

A sequence diagram shows the detailed messages between objects or services for one scenario, with lifelines and time going down the page. A dynamic diagram in C4 or Structurizr shows the same kind of flow at the container or component level, with numbered steps on the arrows.

Use a sequence diagram when you need the message names, return values and timing. Use a dynamic diagram when you want a quick overview of the parts involved in a flow, and when you want to keep the diagram in sync with the static model.

## 87: How do you show a synchronous and an asynchronous call in the same diagram?

Use a different arrow style for each. A solid arrow with a filled head means the caller waits for the reply, and a dashed or open-headed arrow means the caller does not wait. Add a label that says whether the call is "sync" or "async" if the arrow style alone is not clear to all readers.

Use a legend if the diagram uses both styles many times. Readers who skip the legend will misread the diagram.

## 88: How do you handle a diagram that has become out of date?

First, decide whether the diagram is still needed. If it is not, delete it or mark it as archived, so no one trusts it by mistake. If it is needed, update it in the same pull request as the code change that made it stale, or assign an owner who checks it on a set schedule.

Store the diagram near the code it describes. A diagram in the same repository is more likely to be updated than one in a shared slide deck.

## 89: What is the difference between a diagram for developers and one for executives?

A developer diagram shows internal parts, names of services, protocols and data flows. An executive diagram shows the business capabilities, the main systems and the main risks, with few technical terms. The two can describe the same system but must not be mixed up.

Build the executive diagram from the context view, and keep the developer diagram at the container or component level. Tell each reader which one they are looking at in the title.

## 90: How do you show failure modes in an architecture diagram?

Mark the parts that can fail and what happens when they do. Use a note or a label such as "Falls back to cached prices" or "Retries 3 times" on the arrow. For a critical dependency, such as a payment provider, mark it as a single point of failure or show the backup path.

Failure notes make diagrams more useful in incident reviews. They also make it easier to spot a missing fallback during design.

## 91: What is the Model-View-Controller pattern in a UML diagram?

MVC splits an application into a model for data and rules, a view for what the user sees and a controller that handles input and updates the model. In a UML class or component diagram, each part is a box, and arrows show that the view reads from the model and the controller changes it.

Keep the diagram at the level the team uses. A web app with a React front end and a Node.js API may be better shown as two containers than as one MVC diagram.

## 92: How do you show a plugin or extension point in a component diagram?

Show the core component with an interface that plugins must implement. Draw each plugin as a separate component that provides that interface. In UML, the interface is a small circle, and the plugin points to it with a "provided" lollipop.

This shows the rule that plugins depend on the core, not the other way round. It is a good diagram to bring to an architecture review when a team plans to let outside code run inside the product.

## 93: What are the main UML relationship types and when do you use each?

The main relationship types are:

- **Association**: one class uses or knows about another.
- **Aggregation**: a whole has parts, but the parts can exist on their own.
- **Composition**: a whole owns its parts, and the parts end with the whole.
- **Generalization** (inheritance): one class is a more specific kind of another.
- **Dependency**: one element uses another for a short time, such as a method parameter.
- **Realization**: a class implements an interface.

Pick the weakest relationship that tells the truth. Using composition for everything makes the diagram harder to read and can suggest ownership that does not exist.

## 94: How do you show an interface in a UML class diagram?

An interface is a box with the stereotype `<<interface>>` above its name, or a small circle with a line to the class that provides it. Classes that implement the interface are connected with a dashed line and a hollow triangle.

In Mermaid, you can write `<<interface>>` inside the class block, or use the `class Name` with an annotation line. Check the Mermaid class diagram docs for the exact annotation syntax before you rely on it in a team template.

## 95: Why do diagrams often fail in design reviews?

Common reasons are that the diagram shows too much, the audience was not clear, the scope was not stated, or the diagram was made after the design was already decided. A reviewer cannot judge a diagram that has no title, no legend and no date.

Better reviews start with a short statement of the question, then show one diagram at the right level, and then list the open decisions. The diagram is a tool for the discussion, not a replacement for it.

## 96: How do you use an architecture diagram in a design review?

Send the diagram ahead of the meeting with a short note that says what to look at. In the meeting, walk through the diagram from the context level down, and stop at the level where the decision is. Ask the group to point out missing parts, unclear arrows and risks.

Write down the changes you agree on, and update the diagram after the meeting. The diagram that was discussed should be the one that is stored in the repo, so the decision is not lost.

## 97: What should a design review diagram always include?

It should have a title, the date, the owner, the scope and a short legend. It should show the system boundary, the main external dependencies and the data that crosses each boundary. It should also mark the parts that are new or changed in the design, so the reviewers can focus on them.

Including the open questions in the diagram or next to it is also helpful. A reviewer who sees "Open: where do we store refresh tokens?" can give a useful answer without guessing.

## 98: What are common mistakes when using C4 diagrams?

Common mistakes include mixing levels on one diagram, such as showing classes next to containers, leaving out the technology labels, and drawing the code level by hand. Another is making a diagram for every service, which makes the set too big to read. A third is using vague labels such as "uses" for every arrow.

Fix these by keeping one level per diagram, adding a technology to each container, and writing a short verb phrase on each arrow.

## 99: What are common mistakes when using UML diagrams?

People often draw every UML type when only one or two would help. They also use the wrong arrow for the relationship, such as a solid line for a dependency, and mix class and sequence ideas on one diagram. Another mistake is treating UML as the goal, not as a tool for understanding.

Ask what question the diagram answers before you draw it. If a simple box and arrow picture answers the question, use that.

## 100: What are common mistakes when keeping diagrams current?

The most common mistake is storing diagrams in a slide tool that nobody updates. Another is drawing the diagram once and treating it as finished. Diagrams also go stale when they show names that no longer exist, such as a service that was renamed last year.

Store diagrams as text in the repo, review them with the code, and check them during onboarding. A new team member who finds a wrong arrow is often the best way to catch drift.

# Advanced Questions (101-150)

## 101: How do you design a diagram set for a large platform with many teams?

Build the set in layers. One system landscape diagram shows every platform and its main links. Each team owns a context and container diagram for its own system, and those diagrams link back to the landscape. Shared components, such as the identity provider, get one container diagram that all teams reference.

Store each diagram with the code it describes, and give each one an owner. Add a short index page that lists the diagrams, their owners and their last review date. Without an index, the set grows and no one can find the right diagram.

## 102: How do you model the difference between a service boundary and a deployment boundary?

A service boundary is about ownership and code. A deployment boundary is about what is released together and what runs on which node. One team may own two services that deploy together, or one service may be split across two regions.

Draw the two boundaries on separate views. In C4, the container view shows the service boundary, and the deployment view shows the deployment boundary. Mixing them makes it look like a service must always be one deployable unit, which is not true.

## 103: How do you show eventual consistency in a sequence diagram?

Show the write path and the read path as separate scenarios, or put a note on the read that says the data may be stale for a set time. Draw the event flow with an async arrow, so the reader sees that the read model updates later.

```mermaid
sequenceDiagram
    actor User
    participant Orders
    participant Bus
    participant Search
    User->>Orders: Place order
    Orders-->>User: 202 Accepted
    Orders-)Bus: OrderPlaced
    Bus-)Search: OrderPlaced
    Note over Search: Index updated within a few seconds
    User->>Search: Find my order
    Search-->>User: May not show the new order yet
```

Naming the delay in the diagram prevents the wrong assumption that the read is always current.

## 104: How do you show the saga pattern in a diagram?

A saga is a sequence of local transactions, each with a compensating action if a later step fails. In a sequence diagram, draw the happy path first, then a second diagram or an alt block for each failure step, showing the compensation message.

Showing compensation is what separates a saga diagram from a simple flow. Without it, readers assume a failed payment leaves the order in a clean state, and often it does not.

## 105: How do you represent a state machine for a long running process in a diagram?

Use a state diagram for the process itself, with one state for each stable point, such as "Pending payment" or "Awaiting shipment". Events that come from outside, such as a webhook or a timer, become the transition labels. Timeouts should be states or transitions with clear names, not hidden in code.

Keep the state diagram separate from the sequence diagram that shows the messages. A state diagram answers "what can happen next?" and a sequence diagram answers "who calls whom?"

## 106: How do you show scaling in a deployment diagram?

Show the number of instances as a label on the node or a note, such as "3 to 10 replicas, CPU target 70 percent". For stateful parts, show the replicas and the primary and standby roles. Draw the load balancer and the autoscaling group as separate nodes, so the reader sees where traffic is split.

Do not draw every instance. One box with a count is clearer than ten identical boxes, unless the instances differ.

## 107: What does a good deployment diagram show for a multi-region setup?

It shows each region as a node, the data replication between regions, and the traffic routing at the edge, such as DNS or a global load balancer. It marks which region is primary for writes, and which regions serve reads. It also shows the failover path, because a multi-region diagram without failover is only half the story.

Label the replication with its mode, such as synchronous or asynchronous, since that changes the data loss risk on failover.

## 108: How do you model access control in an architecture diagram?

Show the identity provider, the token issuer and the services that check tokens as separate parts. Draw the flow of a token from login to the API call, and mark where authorization decisions happen, such as at the gateway or in the service. If you use a policy engine, show it as its own container with arrows from the services that ask it questions.

Access control diagrams are most useful when they show where each check happens. A reader should be able to find the place where a user is denied access.

## 109: How do you show data classification and residency in a diagram?

Mark each data store with its classification, such as personal data, payment data or public data, using a tag or a color. Draw a region boundary for data residency rules, such as an EU-only boundary, and show which stores sit inside it. Any arrow that crosses a boundary is a potential compliance issue and should be labelled with the data sent.

Keep the classification in the model if you can, so it can be checked against a rule, not just looked at.

## 110: What is the trade-off between a single large diagram and many small ones?

A single large diagram shows everything in one place, which helps when you want to see the whole system. It becomes unreadable quickly, and it is hard to keep it correct. Many small diagrams are easier to read and to update, but a reader can miss the links between them.

The best approach is a small set with clear links. Use one overview diagram, then a few focused diagrams. Each focused diagram should name the overview it belongs to, so the reader knows where it fits.

## 111: How does Structurizr handle multiple views of one model, and why does that matter?

Structurizr stores the model once and generates views from it. A change to an element is shown in every view that includes it. This reduces drift, because you cannot have two different versions of the same container in two diagrams.

The trade-off is that the layout is controlled by Structurizr, so some diagrams need manual tuning. Also, a view that uses `include *` can pull in elements you did not intend to show, so use explicit includes for important views.

## 112: How do you use the Structurizr DSL implied relationships setting?

Structurizr can create implied relationships. When a container uses another container, and the parent software systems are related, it can add a relationship between the parents. This is controlled by the `impliedRelationships` setting in the workspace or model. Turning it off gives you only the relationships you wrote.

Choose the setting on purpose. Implied relationships reduce the work of writing the model, but they can add lines to a view that the team did not mean to show. Check the Structurizr docs for the current default before you rely on it.

## 113: How do you make an architecture diagram accessible?

Use text labels, not only color, to show meaning. Make sure the text has enough contrast with the background, and that the font size is readable when the diagram is shown on a projector or scaled down. Provide a text description or a table of the same information for screen reader users, since an image alone is not readable by a screen reader.

For diagrams in Markdown or HTML, use the alt text of the image or a nearby paragraph that explains the key points. Text based diagrams like Mermaid can help here, because the source is text and can be read by assistive tools when the rendered output is not.

## 114: How do you show the security of a message queue in a diagram?

Show each producer and consumer with the queue name and the access rule, such as "publish only" or "subscribe to orders.* only". Mark the encryption in transit and at rest if it matters for the review. If the queue is shared across trust boundaries, draw the boundary and show that messages cross it.

Include the dead letter queue on the diagram if one exists, because it is a place where data can sit for a long time and be read by people with access.

## 115: How do you model event sourcing in diagrams?

Show the event store as a container with a clear name, and draw the write path as commands going to an aggregate, which records events in the store. Draw the read path as projections that read the events and build read models. Keep the event names in the diagram, since they are the main contract between parts.

A sequence diagram works well for one command, and a state diagram works well for one aggregate. A container view shows the store and the projections together.

## 116: What is the role of an ADR alongside a diagram?

An architecture decision record (ADR) is a short document that records one decision, the options considered, and the reason for the choice. A diagram shows the result of the decision, but it does not show why. Link the diagram to the ADR, so a reader can see both the picture and the reasoning.

Use the ADR for the decision and the diagram for the structure. When the diagram changes, the ADR may need a new record if the decision changed too.

## 117: How do you handle a system that is too large for one container diagram?

Split it by domain or by team, and give each part its own container diagram. Then draw a context-style diagram that shows the parts as systems, and link each one to its own view. This keeps each diagram readable while still showing how the parts fit together.

Avoid splitting by technical layer, such as one diagram for all the APIs and one for all the databases. That split hides the flow of a single feature across the system.

## 118: What are the trade-offs of automatic diagram generation from code?

Generated diagrams are always close to the code, so they do not go out of date in the same way as hand drawn ones. They also show what is really there, including unwanted dependencies. The downsides are that they can be very detailed, they show the code structure instead of the design intent, and they can be hard to read at scale.

Use generated diagrams for analysis and drift checks. Use hand made or modelled diagrams for explaining design choices. Many teams use both, and keep the generated one in a separate folder.

## 119: How do you show a hybrid or multi-cloud architecture?

Show each cloud as a separate deployment environment or node, and draw the connections between them, such as VPN, private link or public internet. Label the connections with the protocol and the owner of each side. Mark which parts are managed by which provider, because the operations model changes with the provider.

Keep the logical container diagram free of cloud names if the design does not depend on them. Put the cloud detail in the deployment view.

## 120: How do you draw a diagram for a legacy system that nobody fully understands?

Start from what can be observed, not from documentation. Use tracing, logs, network captures and database query logs to find the real calls and data stores. Draw those as a first version and mark the parts that no one could confirm.

Use a legend that marks confirmed, unclear and assumed links. A diagram with honest gaps is more useful than a clean one that is wrong. Update the diagram as the team learns more.

## 121: How do you show a migration from an old system to a new one?

Draw three states: the current architecture, the target architecture and the transition state in between. The transition state is often the most useful, because it shows the old and new parts running at once, the traffic split and the data sync. Label each arrow with the cutover step or the date.

Keep the target diagram stable while the transition diagrams change. Teams often lose track of which state they are in, and separate diagrams for each stage prevent that.

## 122: What is a strangler fig diagram?

A strangler fig diagram shows a legacy system, a facade or proxy in front of it, and new services that take over parts of its work over time. The facade routes each request to the old or new system. Over time, the old system shrinks until it can be removed.

Show the routing rule on the facade and the list of features moved so far. The diagram is most useful when it is updated each time a feature moves.

## 123: How do you represent a circuit breaker or bulkhead in a diagram?

Draw the circuit breaker as a component between the caller and the dependency, and label it with its rules, such as "opens after 5 failures in 30 seconds". For a bulkhead, show the separate pools or queues for each kind of work, so the reader sees that one slow dependency cannot use all the capacity.

These parts are easy to forget in diagrams. Showing them helps reviewers ask whether the failure of one dependency can take down the whole system.

## 124: How do you show performance budgets or capacity numbers in an architecture diagram?

Add the numbers as labels on the arrows or nodes. Examples are requests per second, average payload size, p95 latency target and the storage size. Keep the units and the date of the measurement next to the number, so the reader can tell a target from a measured value.

Do not put a number on a diagram unless someone owns it and checks it. Old numbers on a diagram are misleading, and they can turn a design review into a debate about outdated data.

## 125: What makes a diagram a good long term asset?

A good long term diagram is small, has a clear purpose and a clear level, and is stored as text next to the code. It has an owner, a date and a link to the decisions it reflects. It is reviewed when the system changes, and old versions can be found in version control.

Diagrams that try to show everything, live in a slide tool or have no owner tend to be abandoned. Keeping the set small and close to the code is the most reliable way to keep the diagrams useful for years.

## 126: How would you review an architecture diagram that a colleague sent you?

Start with the title, the scope and the audience. Check that the level matches the audience, and that the boundaries are clear. Then check the arrows: does each one have a verb and a technology, and does it match the code or the design doc? Look for missing parts, such as the cache, the queue or the third-party service that the feature uses.

Finish with questions the diagram does not answer, such as failure handling, data ownership and security boundaries. Ask for the diagram to be updated where the answer is missing, rather than fixing it in a meeting.

## 127: How do you decide between Mermaid, PlantUML and Structurizr DSL for a team?

Look at where the diagrams will be read and how they will be changed. Mermaid is the easiest when the diagrams live in Markdown on GitHub or GitLab, since it renders in the browser and needs no extra server. PlantUML gives the most UML coverage and a mature C4 library, but it needs Java or a render service. Structurizr DSL is best when you want one model that produces many C4 views and deployment views.

Pick one primary tool and stick to it. Using all three in one repo makes the diagrams harder to find and maintain.

## 128: How do you test that a diagram file is valid in CI?

Run the renderer in CI and fail the build if it errors. For Mermaid, the Mermaid CLI exits with an error when the syntax is wrong, so a step that runs `mmdc` on each `.mmd` file catches broken diagrams. For PlantUML, the jar returns an error for bad syntax. For Structurizr, the validation command or the export step fails if the model has a problem.

Keep the rendering step separate from the publish step. A diagram that renders in CI can still be wrong, so the review is still needed.

## 129: How do you structure a repository that stores architecture diagrams as code?

Put the diagram source in a `docs/architecture` folder, one file per view or one file per system. Keep the Structurizr workspace or the Mermaid files together with a short README that says how to render them. Store generated images only if the team needs them in a slide deck, and generate them in CI rather than committing them by hand.

Keep the names of the views stable, so links from other docs do not break when someone renames a file.

## 130: What should you do when the diagram tool and the code disagree?

Assume the code is right until you check. Find the part of the code that the diagram shows, and compare its name, its calls and its data. If the code is right, fix the diagram. If the diagram shows the intended design and the code has drifted, open a task to fix the code, and mark the diagram as the target.

Record the decision in the diagram or in an ADR, so the next reader knows which one is the source of truth at the time.

## 131: How do you show a message contract between two services in a diagram?

List the event or request names, the schema version and the owner of the contract on the arrow or in a note. Link the diagram to the schema file, such as an OpenAPI or AsyncAPI document, so the reader can find the details. The diagram shows that the contract exists, and the schema defines it.

When a contract changes, update the diagram label and the schema version together. Otherwise readers will look at an old name and build against it.

## 132: What is the role of the deployment view in a security review?

The deployment view shows where data is stored and processed, which network zones the parts sit in and which ports or paths are open between them. Security reviewers use it to find exposed services, shared databases and places where production data reaches test environments.

Keep the view accurate for the real environment, not the ideal one. A deployment view that shows a private subnet, when the database is actually public, is worse than no view at all.

## 133: How do you show a graph of module dependencies for a monolith?

Generate the graph from the source with a tool that reads imports, such as dependency-cruiser for JavaScript and TypeScript. Group the modules by folder or domain, and draw only the links between groups, not every file. Mark any link that breaks an agreed rule, such as a UI module that calls the database directly.

Use the graph in a review or in CI to stop new forbidden links from being added. The diagram is then both a picture and a check.

## 134: How do you design a Structurizr workspace for a platform with many systems?

Put each system in its own file, and keep shared people and external systems in a common file. Use a deployment environment for each real environment, such as dev, staging and production. Use tags on elements, such as "Internal" and "External", and style them in one shared styles file.

Use `include` lists in each view instead of `include *` when the model grows, so new elements do not appear in old views by accident.

## 135: What is the cost of keeping an architecture diagram current?

The cost is the time to update the diagram when the design changes, and the time to review it. It is smaller when the diagram is text stored with the code, and it is larger when the diagram lives in a visual tool that needs manual moves and resizing.

Budget for the cost by keeping the set small. A few diagrams that are correct are worth more than many that are out of date. Remove diagrams that no one reads, because each one still needs an owner.

## 136: How do you explain a diagram to a new hire during onboarding?

Start with the context diagram and explain the people and the other systems in plain words. Then move to the container diagram, and walk through one real feature from the user to the database. Ask the new hire to find one part in the code that matches a box on the diagram. This connects the picture to the code.

Ask the new hire to report any mismatch they find. New people spot gaps that long-time team members no longer see.

## 137: How do you use diagrams in an incident review?

Use the diagram to show the path the failing request took, and mark the point where it failed. Add the timeline on a sequence diagram or as a numbered dynamic view, so the group can see the order of events. Include the parts that were missing or unclear in the diagram, because they often explain why the incident was hard to diagnose.

Afterwards, update the diagram with what was learned. An incident is a good reason to fix a diagram that has drifted.

## 138: How do you check whether a diagram matches a running system?

Compare the diagram with the traces, the service registry and the network logs. A distributed tracing tool shows which services call which, and a service mesh or gateway log shows the real routes. Compare the list of containers in the diagram with the list of deployed services, and check the database names against the schema.

Do this check on a schedule or after big changes. A diagram that matches the code but not the running system still misleads people.

## 139: How do you show a read-heavy and a write-heavy path differently?

Draw the two paths as separate flows, or use different arrow labels and styles. Show the read path through the cache and the read replica, and the write path through the API, the queue and the primary database. Put the numbers, such as reads per second and writes per second, on the labels if they matter for the design.

Separate paths make the trade-offs clearer. A reader can see why the write path has more steps and why the read path is cheap.

## 140: What is a common mistake in deployment diagrams?

A common mistake is putting the logical containers into the deployment diagram without the nodes that run them, so the reader cannot see where anything runs. Another is leaving out the network boundaries, such as the public and private subnets. A third is showing a single server when the real setup has many replicas.

Start the deployment view with the environment and the regions, then add the nodes and the containers inside them. Mark the boundaries and the replica counts.

## 141: How do you show a serverless architecture in a diagram?

Draw each function as a component or a container, with its trigger shown as an arrow, such as an HTTP request, a queue message or a schedule. Show the managed services it uses, such as the database, the object store and the event bus, as containers with their names. Mark cold start or concurrency limits as notes where they matter for the design.

Serverless diagrams can get large, because each function is a unit. Group functions by domain in one container view, and keep the function-level detail in a separate diagram.

## 142: How do you describe a diagram in a pull request description?

Say what changed in the system, which diagram was updated, and what the reviewer should check. A short line such as "Adds a queue between Orders and Email, see the container diagram in docs/architecture" is enough. Link the rendered image or the file in the same branch, so the reviewer does not have to search for it.

If the change does not affect the diagrams, say so. That tells the reviewer that you checked.

## 143: What are the risks of putting too much detail in a diagram?

Too much detail makes the diagram hard to read, so people stop looking at it. It also makes the diagram harder to keep correct, because every small change becomes a diagram change. Detail can also hide the important parts, since the reader cannot see the main flow.

Show the detail in a lower level diagram or in the code. Keep the top level diagram simple enough to explain in one minute.

## 144: How do you check that a diagram is useful for its audience?

Ask the audience to use the diagram for a task. For example, ask a developer to find where the payment call happens, or ask a security reviewer to find the data that leaves the company. If they can do the task, the diagram works. If they cannot, the diagram needs a different level, a legend or a title change.

Repeat the check after the diagram changes. A diagram that worked for the team last year may not work for new people now.

## 145: How do you show a service mesh in an architecture diagram?

Show the mesh as a layer that sits around the services, not as a separate business container. In C4 terms, draw the proxies as a note or a small container on each service, or show the control plane as its own container. Draw the traffic rules, such as mutual TLS or retries, as labels on the arrows that use the mesh.

Keep the mesh out of the context diagram. It is a platform detail, and most readers do not need it to understand the system.

## 146: How do you handle the diagram for a system with many external integrations?

Group the integrations by type, such as payments, identity, messaging and analytics, and show each group as one external system or as a group boundary. Show the most important integrations by name, and note the rest in a list. Mark which integrations hold personal data and which are critical to the service.

This keeps the context diagram readable, and it gives the security and compliance teams the information they need without a diagram with twenty boxes.

## 147: What is the purpose of a dynamic view in a design, and when is it the wrong tool?

A dynamic view shows one scenario across the container or component level, with steps in order. It is the right tool when the design is about a flow, such as a checkout or a sign-up. It is the wrong tool for showing the full list of relationships in the system, which a static container view does better. It is also the wrong tool for detailed timing or the exact messages, which a sequence diagram shows better.

Use a dynamic view for the story of a feature, and keep the static views for the structure.

## 148: What are the signs that an architecture diagram needs to be split or redrawn?

Signs include a diagram that needs a zoom level to read, arrows that cross the whole page, more than one kind of boundary on the same picture, and a legend with a long list of exceptions. Another sign is when people argue about the diagram in a meeting because each one has a different picture of it.

Redraw the diagram at a clear level, or split it into an overview and focused views. A diagram that needs many words to explain is usually not the right diagram.

## 149: How do you choose the right diagram for a question about a system?

Start with the question. "What does the system do and who uses it?" needs a context diagram. "Where does the data live and how do the parts talk?" needs a container diagram. "How is this component built?" needs a component diagram. "Where does it run?" needs a deployment diagram. "In what order do things happen?" needs a sequence or dynamic diagram. "Which states can this object be in?" needs a state diagram.

If no single diagram answers the question, combine two or three small ones and link them together.

## 150: What is the most important thing to remember about architecture diagrams?

A diagram is a tool for communication, so its value depends on who reads it and what they need to decide. Pick the right level, keep it small, store it as text with the code, give it an owner and update it when the system changes. A simple diagram that is correct and used is worth far more than a detailed one that nobody trusts.
