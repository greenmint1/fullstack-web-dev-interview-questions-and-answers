# Deployment Strategies Interview Questions and Answers

_Last updated: December 3, 2026_

This file has 450 interview questions and answers about deployment strategies: 150 easy, 150 moderate and 150 advanced. It covers blue-green, canary, rolling and shadow deploys, feature flags, progressive delivery with Argo Rollouts (1.9) and how to roll back safely, for web apps running on Kubernetes, AWS and similar platforms. Code examples use JavaScript and Node.js where a language has to be picked.

## Table of Contents

- [Easy Questions (1-150)](#easy-questions-1-150)
- [Moderate Questions (151-300)](#moderate-questions-151-300)
- [Advanced Questions (301-450)](#advanced-questions-301-450)

### Easy Questions (1-150)

- [1: What is a deployment strategy?](#1-what-is-a-deployment-strategy)
- [2: Why does the deployment strategy matter?](#2-why-does-the-deployment-strategy-matter)
- [3: What is the difference between deploying and releasing?](#3-what-is-the-difference-between-deploying-and-releasing)
- [4: What is the recreate deployment strategy?](#4-what-is-the-recreate-deployment-strategy)
- [5: When is a recreate deploy a good choice?](#5-when-is-a-recreate-deploy-a-good-choice)
- [6: What is a rolling deployment?](#6-what-is-a-rolling-deployment)
- [7: What are the pros and cons of rolling deployments?](#7-what-are-the-pros-and-cons-of-rolling-deployments)
- [8: What is blue-green deployment?](#8-what-is-blue-green-deployment)
- [9: What are the pros and cons of blue-green?](#9-what-are-the-pros-and-cons-of-blue-green)
- [10: What is a canary deployment?](#10-what-is-a-canary-deployment)
- [11: Where does the name "canary" come from?](#11-where-does-the-name-canary-come-from)
- [12: What are the pros and cons of canary releases?](#12-what-are-the-pros-and-cons-of-canary-releases)
- [13: What is a shadow deployment?](#13-what-is-a-shadow-deployment)
- [14: What is a dark launch?](#14-what-is-a-dark-launch)
- [15: What is A/B testing and how is it different from canary?](#15-what-is-ab-testing-and-how-is-it-different-from-canary)
- [16: What is a feature flag?](#16-what-is-a-feature-flag)
- [17: What types of feature flags are there?](#17-what-types-of-feature-flags-are-there)
- [18: What is a kill switch?](#18-what-is-a-kill-switch)
- [19: What is progressive delivery?](#19-what-is-progressive-delivery)
- [20: What is Argo Rollouts?](#20-what-is-argo-rollouts)
- [21: What is a rollback?](#21-what-is-a-rollback)
- [22: What is a roll forward?](#22-what-is-a-roll-forward)
- [23: What does zero-downtime deployment mean?](#23-what-does-zero-downtime-deployment-mean)
- [24: What is a health check in deployments?](#24-what-is-a-health-check-in-deployments)
- [25: What is a readiness probe?](#25-what-is-a-readiness-probe)
- [26: What is a liveness probe?](#26-what-is-a-liveness-probe)
- [27: What is a load balancer's role in deployments?](#27-what-is-a-load-balancers-role-in-deployments)
- [28: What is connection draining?](#28-what-is-connection-draining)
- [29: What is graceful shutdown?](#29-what-is-graceful-shutdown)
- [30: What is a deployment pipeline?](#30-what-is-a-deployment-pipeline)
- [31: What is an artifact and why "build once, deploy many"?](#31-what-is-an-artifact-and-why-build-once-deploy-many)
- [32: What is an immutable deployment?](#32-what-is-an-immutable-deployment)
- [33: What is a mutable (in-place) deployment?](#33-what-is-a-mutable-in-place-deployment)
- [34: What is the blast radius of a deployment?](#34-what-is-the-blast-radius-of-a-deployment)
- [35: What is a staging environment used for in deployment?](#35-what-is-a-staging-environment-used-for-in-deployment)
- [36: What is a smoke test after a deploy?](#36-what-is-a-smoke-test-after-a-deploy)
- [37: What is a deployment window?](#37-what-is-a-deployment-window)
- [38: What is a deployment freeze?](#38-what-is-a-deployment-freeze)
- [39: What is a hotfix deployment?](#39-what-is-a-hotfix-deployment)
- [40: What is semantic versioning and how does it relate to deployments?](#40-what-is-semantic-versioning-and-how-does-it-relate-to-deployments)
- [41: Why tag Docker images with a commit SHA for deploys?](#41-why-tag-docker-images-with-a-commit-sha-for-deploys)
- [42: What is a release train?](#42-what-is-a-release-train)
- [43: What is continuous deployment?](#43-what-is-continuous-deployment)
- [44: What is continuous delivery?](#44-what-is-continuous-delivery)
- [45: What is GitOps in the context of deployments?](#45-what-is-gitops-in-the-context-of-deployments)
- [46: What is Argo CD and how is it different from Argo Rollouts?](#46-what-is-argo-cd-and-how-is-it-different-from-argo-rollouts)
- [47: What is Flagger?](#47-what-is-flagger)
- [48: What is a service mesh's role in deployments?](#48-what-is-a-service-meshs-role-in-deployments)
- [49: What is traffic splitting?](#49-what-is-traffic-splitting)
- [50: What is header-based routing?](#50-what-is-header-based-routing)
- [51: What is a sticky session and why does it matter for canaries?](#51-what-is-a-sticky-session-and-why-does-it-matter-for-canaries)
- [52: What does it mean for two versions to be backward compatible?](#52-what-does-it-mean-for-two-versions-to-be-backward-compatible)
- [53: Why are database changes the hardest part of deployments?](#53-why-are-database-changes-the-hardest-part-of-deployments)
- [54: What is a database migration?](#54-what-is-a-database-migration)
- [55: What is the expand and contract pattern?](#55-what-is-the-expand-and-contract-pattern)
- [56: What is a deployment slot?](#56-what-is-a-deployment-slot)
- [57: How does Kubernetes do a rolling update?](#57-how-does-kubernetes-do-a-rolling-update)
- [58: What do maxSurge and maxUnavailable mean?](#58-what-do-maxsurge-and-maxunavailable-mean)
- [59: How do you roll back a Kubernetes Deployment?](#59-how-do-you-roll-back-a-kubernetes-deployment)
- [60: How do you check the status of a Kubernetes rollout?](#60-how-do-you-check-the-status-of-a-kubernetes-rollout)
- [61: What is progressDeadlineSeconds?](#61-what-is-progressdeadlineseconds)
- [62: What is minReadySeconds?](#62-what-is-minreadyseconds)
- [63: What is revisionHistoryLimit?](#63-what-is-revisionhistorylimit)
- [64: How do you pause a Kubernetes rollout?](#64-how-do-you-pause-a-kubernetes-rollout)
- [65: Can you do a canary with plain Kubernetes Deployments?](#65-can-you-do-a-canary-with-plain-kubernetes-deployments)
- [66: How do you do blue-green with plain Kubernetes?](#66-how-do-you-do-blue-green-with-plain-kubernetes)
- [67: What is a Rollout resource in Argo Rollouts?](#67-what-is-a-rollout-resource-in-argo-rollouts)
- [68: What does a simple Argo Rollouts canary look like?](#68-what-does-a-simple-argo-rollouts-canary-look-like)
- [69: What does a pause step without a duration do in Argo Rollouts?](#69-what-does-a-pause-step-without-a-duration-do-in-argo-rollouts)
- [70: What is the kubectl argo rollouts plugin?](#70-what-is-the-kubectl-argo-rollouts-plugin)
- [71: What does "abort" mean in Argo Rollouts?](#71-what-does-abort-mean-in-argo-rollouts)
- [72: What does "promote" mean in Argo Rollouts?](#72-what-does-promote-mean-in-argo-rollouts)
- [73: What is an AnalysisTemplate in Argo Rollouts?](#73-what-is-an-analysistemplate-in-argo-rollouts)
- [74: What is the stable version and canary version in Argo Rollouts?](#74-what-is-the-stable-version-and-canary-version-in-argo-rollouts)
- [75: What is a blue-green Rollout in Argo Rollouts?](#75-what-is-a-blue-green-rollout-in-argo-rollouts)
- [76: What is a preview service in blue-green?](#76-what-is-a-preview-service-in-blue-green)
- [77: What is scaleDownDelaySeconds in Argo Rollouts blue-green?](#77-what-is-scaledowndelayseconds-in-argo-rollouts-blue-green)
- [78: What is a feature flag service?](#78-what-is-a-feature-flag-service)
- [79: What is OpenFeature?](#79-what-is-openfeature)
- [80: How do you evaluate a flag with OpenFeature in Node.js?](#80-how-do-you-evaluate-a-flag-with-openfeature-in-nodejs)
- [81: What is a percentage rollout with feature flags?](#81-what-is-a-percentage-rollout-with-feature-flags)
- [82: What is user targeting in feature flags?](#82-what-is-user-targeting-in-feature-flags)
- [83: What is flag debt?](#83-what-is-flag-debt)
- [84: Why should feature flags have a default value?](#84-why-should-feature-flags-have-a-default-value)
- [85: What is a canary analysis?](#85-what-is-a-canary-analysis)
- [86: What metrics are commonly checked during a canary?](#86-what-metrics-are-commonly-checked-during-a-canary)
- [87: What is a bake time?](#87-what-is-a-bake-time)
- [88: What is an automated rollback?](#88-what-is-an-automated-rollback)
- [89: What is the ECS deployment circuit breaker?](#89-what-is-the-ecs-deployment-circuit-breaker)
- [90: What is AWS CodeDeploy?](#90-what-is-aws-codedeploy)
- [91: What are CodeDeploy traffic shifting options for Lambda and ECS?](#91-what-are-codedeploy-traffic-shifting-options-for-lambda-and-ecs)
- [92: How do Lambda aliases help with deployments?](#92-how-do-lambda-aliases-help-with-deployments)
- [93: What is a deployment environment promotion?](#93-what-is-a-deployment-environment-promotion)
- [94: What is an approval gate?](#94-what-is-an-approval-gate)
- [95: What is a deployment marker?](#95-what-is-a-deployment-marker)
- [96: What is a release candidate?](#96-what-is-a-release-candidate)
- [97: What is a version skew?](#97-what-is-a-version-skew)
- [98: Why do mobile apps need special deployment care?](#98-why-do-mobile-apps-need-special-deployment-care)
- [99: What is a staged rollout in app stores?](#99-what-is-a-staged-rollout-in-app-stores)
- [100: How do front-end (static site) deployments usually work?](#100-how-do-front-end-static-site-deployments-usually-work)
- [101: What is an atomic deploy for a static site?](#101-what-is-an-atomic-deploy-for-a-static-site)
- [102: Why keep old JS bundles available after a front-end deploy?](#102-why-keep-old-js-bundles-available-after-a-front-end-deploy)
- [103: What is a preview deployment?](#103-what-is-a-preview-deployment)
- [104: What is infrastructure deployment vs application deployment?](#104-what-is-infrastructure-deployment-vs-application-deployment)
- [105: What is a config deployment?](#105-what-is-a-config-deployment)
- [106: What is a blue-green switch at the DNS level?](#106-what-is-a-blue-green-switch-at-the-dns-level)
- [107: What is a weighted target group?](#107-what-is-a-weighted-target-group)
- [108: What is a deployment rollback plan?](#108-what-is-a-deployment-rollback-plan)
- [109: What is a deployment checklist?](#109-what-is-a-deployment-checklist)
- [110: What is a go/no-go decision?](#110-what-is-a-gono-go-decision)
- [111: What are lifecycle hooks in deployments?](#111-what-are-lifecycle-hooks-in-deployments)
- [112: What is a Helm rollback?](#112-what-is-a-helm-rollback)
- [113: What is a deployment's desired state?](#113-what-is-a-deployments-desired-state)
- [114: What is warm-up in deployments?](#114-what-is-warm-up-in-deployments)
- [115: What is a slow start mode on a load balancer?](#115-what-is-a-slow-start-mode-on-a-load-balancer)
- [116: What is an instance refresh?](#116-what-is-an-instance-refresh)
- [117: What is a deployment with zero risk?](#117-what-is-a-deployment-with-zero-risk)
- [118: What is change failure rate?](#118-what-is-change-failure-rate)
- [119: What is deployment frequency?](#119-what-is-deployment-frequency)
- [120: What is failed deployment recovery time?](#120-what-is-failed-deployment-recovery-time)
- [121: Why are smaller deployments safer?](#121-why-are-smaller-deployments-safer)
- [122: What is trunk-based development's link to deployment strategies?](#122-what-is-trunk-based-developments-link-to-deployment-strategies)
- [123: What is a branch deployment?](#123-what-is-a-branch-deployment)
- [124: What is a ring deployment?](#124-what-is-a-ring-deployment)
- [125: What is dogfooding?](#125-what-is-dogfooding)
- [126: What is a beta release?](#126-what-is-a-beta-release)
- [127: What is a regional rollout?](#127-what-is-a-regional-rollout)
- [128: What is a deployment orchestrator?](#128-what-is-a-deployment-orchestrator)
- [129: What is Spinnaker?](#129-what-is-spinnaker)
- [130: What is Kayenta?](#130-what-is-kayenta)
- [131: What is "red/black" deployment?](#131-what-is-redblack-deployment)
- [132: What is a baseline in canary analysis?](#132-what-is-a-baseline-in-canary-analysis)
- [133: What is session affinity's impact on rolling deploys?](#133-what-is-session-affinitys-impact-on-rolling-deploys)
- [134: Why should apps be stateless for easy deployments?](#134-why-should-apps-be-stateless-for-easy-deployments)
- [135: What is a migration job?](#135-what-is-a-migration-job)
- [136: What is a pre-deployment check?](#136-what-is-a-pre-deployment-check)
- [137: What is a post-deployment check?](#137-what-is-a-post-deployment-check)
- [138: What is mean time to deploy?](#138-what-is-mean-time-to-deploy)
- [139: What is a rollback window?](#139-what-is-a-rollback-window)
- [140: What is a deployment lock?](#140-what-is-a-deployment-lock)
- [141: What is the "two-pizza team" link to independent deployments?](#141-what-is-the-two-pizza-team-link-to-independent-deployments)
- [142: What is a deployment contract between services?](#142-what-is-a-deployment-contract-between-services)
- [143: What is consumer-driven contract testing?](#143-what-is-consumer-driven-contract-testing)
- [144: What is a deployment dashboard?](#144-what-is-a-deployment-dashboard)
- [145: What is deployment verification?](#145-what-is-deployment-verification)
- [146: What is "you build it, you ship it"?](#146-what-is-you-build-it-you-ship-it)
- [147: What is the difference between a canary and a pilot?](#147-what-is-the-difference-between-a-canary-and-a-pilot)
- [148: What is traffic mirroring?](#148-what-is-traffic-mirroring)
- [149: Why do you need monitoring to use advanced deployment strategies?](#149-why-do-you-need-monitoring-to-use-advanced-deployment-strategies)
- [150: What makes a deployment process good?](#150-what-makes-a-deployment-process-good)

### Moderate Questions (151-300)

- [151: How do you pick a deployment strategy for a service?](#151-how-do-you-pick-a-deployment-strategy-for-a-service)
- [152: How do you compare rolling, blue-green and canary on cost?](#152-how-do-you-compare-rolling-blue-green-and-canary-on-cost)
- [153: How do you configure Argo Rollouts to shift traffic precisely with NGINX ingress?](#153-how-do-you-configure-argo-rollouts-to-shift-traffic-precisely-with-nginx-ingress)
- [154: Which traffic routers does Argo Rollouts support?](#154-which-traffic-routers-does-argo-rollouts-support)
- [155: How does Argo Rollouts use the Gateway API?](#155-how-does-argo-rollouts-use-the-gateway-api)
- [156: What are canaryService and stableService in Argo Rollouts?](#156-what-are-canaryservice-and-stableservice-in-argo-rollouts)
- [157: How do you write an AnalysisTemplate using Prometheus?](#157-how-do-you-write-an-analysistemplate-using-prometheus)
- [158: How do you attach analysis to a canary rollout?](#158-how-do-you-attach-analysis-to-a-canary-rollout)
- [159: What is an AnalysisRun?](#159-what-is-an-analysisrun)
- [160: What do failureLimit, consecutiveErrorLimit and inconclusiveLimit mean?](#160-what-do-failurelimit-consecutiveerrorlimit-and-inconclusivelimit-mean)
- [161: What is an inconclusive analysis result?](#161-what-is-an-inconclusive-analysis-result)
- [162: What analysis providers does Argo Rollouts support?](#162-what-analysis-providers-does-argo-rollouts-support)
- [163: How do you use a Kubernetes Job as an analysis?](#163-how-do-you-use-a-kubernetes-job-as-an-analysis)
- [164: What is a ClusterAnalysisTemplate?](#164-what-is-a-clusteranalysistemplate)
- [165: What is prePromotionAnalysis and postPromotionAnalysis in blue-green?](#165-what-is-prepromotionanalysis-and-postpromotionanalysis-in-blue-green)
- [166: How do you do header-based routing for canary testing in Argo Rollouts?](#166-how-do-you-do-header-based-routing-for-canary-testing-in-argo-rollouts)
- [167: How do you do traffic mirroring with Argo Rollouts?](#167-how-do-you-do-traffic-mirroring-with-argo-rollouts)
- [168: What is setCanaryScale used for?](#168-what-is-setcanaryscale-used-for)
- [169: What is dynamicStableScale?](#169-what-is-dynamicstablescale)
- [170: What is abortScaleDownDelaySeconds?](#170-what-is-abortscaledowndelayseconds)
- [171: How do you migrate a Deployment to an Argo Rollout?](#171-how-do-you-migrate-a-deployment-to-an-argo-rollout)
- [172: How do Argo CD and Argo Rollouts work together?](#172-how-do-argo-cd-and-argo-rollouts-work-together)
- [173: Why should you revert Git instead of using kubectl undo when using GitOps?](#173-why-should-you-revert-git-instead-of-using-kubectl-undo-when-using-gitops)
- [174: How do you notify a team about rollout events?](#174-how-do-you-notify-a-team-about-rollout-events)
- [175: How do you handle database migrations with blue-green deploys?](#175-how-do-you-handle-database-migrations-with-blue-green-deploys)
- [176: Walk through renaming a database column with zero downtime.](#176-walk-through-renaming-a-database-column-with-zero-downtime)
- [177: Why shouldn't a migration and a code change that depends on it be in the same deploy?](#177-why-shouldnt-a-migration-and-a-code-change-that-depends-on-it-be-in-the-same-deploy)
- [178: How do you run migrations in a Kubernetes deploy pipeline?](#178-how-do-you-run-migrations-in-a-kubernetes-deploy-pipeline)
- [179: How do you deploy a change to an API that clients depend on?](#179-how-do-you-deploy-a-change-to-an-api-that-clients-depend-on)
- [180: How do you handle a breaking change in an event or message format?](#180-how-do-you-handle-a-breaking-change-in-an-event-or-message-format)
- [181: How do you deploy services in the right order when they depend on each other?](#181-how-do-you-deploy-services-in-the-right-order-when-they-depend-on-each-other)
- [182: What is the parallel change pattern?](#182-what-is-the-parallel-change-pattern)
- [183: How do feature flags change the risk of a deploy?](#183-how-do-feature-flags-change-the-risk-of-a-deploy)
- [184: How do you implement a percentage rollout yourself in Node.js?](#184-how-do-you-implement-a-percentage-rollout-yourself-in-nodejs)
- [185: Why is consistent bucketing important for percentage rollouts?](#185-why-is-consistent-bucketing-important-for-percentage-rollouts)
- [186: How do you test code behind feature flags?](#186-how-do-you-test-code-behind-feature-flags)
- [187: How do you manage feature flag lifecycles?](#187-how-do-you-manage-feature-flag-lifecycles)
- [188: What is the risk of nesting feature flags?](#188-what-is-the-risk-of-nesting-feature-flags)
- [189: How do flag services keep latency low?](#189-how-do-flag-services-keep-latency-low)
- [190: Why should client-side flag SDKs not get all flag rules?](#190-why-should-client-side-flag-sdks-not-get-all-flag-rules)
- [191: How do you audit feature flag changes?](#191-how-do-you-audit-feature-flag-changes)
- [192: What is a dark launch with feature flags in practice?](#192-what-is-a-dark-launch-with-feature-flags-in-practice)
- [193: How do you implement shadow traffic at the application level in Node.js?](#193-how-do-you-implement-shadow-traffic-at-the-application-level-in-nodejs)
- [194: What are the risks of shadow deployments?](#194-what-are-the-risks-of-shadow-deployments)
- [195: How do you compare responses in a shadow deployment?](#195-how-do-you-compare-responses-in-a-shadow-deployment)
- [196: How do you do canary releases on AWS ECS?](#196-how-do-you-do-canary-releases-on-aws-ecs)
- [197: How do ECS built-in blue/green deployments work?](#197-how-do-ecs-built-in-bluegreen-deployments-work)
- [198: How do you do canary deployments for Lambda?](#198-how-do-you-do-canary-deployments-for-lambda)
- [199: How do you do blue-green on AWS with an ALB?](#199-how-do-you-do-blue-green-on-aws-with-an-alb)
- [200: How do you do a canary at the CDN or edge?](#200-how-do-you-do-a-canary-at-the-cdn-or-edge)
- [201: How do you do a canary for a static front-end?](#201-how-do-you-do-a-canary-for-a-static-front-end)
- [202: What is skew protection in front-end deploys?](#202-what-is-skew-protection-in-front-end-deploys)
- [203: How do you handle long-lived WebSocket connections during a rolling deploy?](#203-how-do-you-handle-long-lived-websocket-connections-during-a-rolling-deploy)
- [204: How do you avoid dropped requests when Kubernetes removes a Pod?](#204-how-do-you-avoid-dropped-requests-when-kubernetes-removes-a-pod)
- [205: How do you make a Node.js server shut down gracefully for deploys?](#205-how-do-you-make-a-nodejs-server-shut-down-gracefully-for-deploys)
- [206: Why should the container run node directly instead of npm start?](#206-why-should-the-container-run-node-directly-instead-of-npm-start)
- [207: How do readiness probes affect rollout speed and safety?](#207-how-do-readiness-probes-affect-rollout-speed-and-safety)
- [208: What is a startup probe and how does it help deploys?](#208-what-is-a-startup-probe-and-how-does-it-help-deploys)
- [209: How do you make sure a deploy actually finished everywhere?](#209-how-do-you-make-sure-a-deploy-actually-finished-everywhere)
- [210: How do you expose the running version from a Node.js app?](#210-how-do-you-expose-the-running-version-from-a-nodejs-app)
- [211: How do you roll back a Helm-based deploy safely?](#211-how-do-you-roll-back-a-helm-based-deploy-safely)
- [212: How do you roll back when using Terraform for app deploys?](#212-how-do-you-roll-back-when-using-terraform-for-app-deploys)
- [213: What can't be rolled back by redeploying old code?](#213-what-cant-be-rolled-back-by-redeploying-old-code)
- [214: How do you handle a cache format change during deploys?](#214-how-do-you-handle-a-cache-format-change-during-deploys)
- [215: How do you choose canary step sizes and durations?](#215-how-do-you-choose-canary-step-sizes-and-durations)
- [216: How do you decide canary analysis thresholds?](#216-how-do-you-decide-canary-analysis-thresholds)
- [217: Why compare canary to stable instead of using fixed thresholds?](#217-why-compare-canary-to-stable-instead-of-using-fixed-thresholds)
- [218: How do you write a canary vs stable comparison query in Prometheus?](#218-how-do-you-write-a-canary-vs-stable-comparison-query-in-prometheus)
- [219: How do you pass the canary and stable hashes into analysis args?](#219-how-do-you-pass-the-canary-and-stable-hashes-into-analysis-args)
- [220: How do you handle low-traffic services in canary analysis?](#220-how-do-you-handle-low-traffic-services-in-canary-analysis)
- [221: What is the risk of a canary being "too small to fail"?](#221-what-is-the-risk-of-a-canary-being-too-small-to-fail)
- [222: How do you handle canaries for background workers and queue consumers?](#222-how-do-you-handle-canaries-for-background-workers-and-queue-consumers)
- [223: How do you canary a cron job or batch job?](#223-how-do-you-canary-a-cron-job-or-batch-job)
- [224: How do you canary configuration changes?](#224-how-do-you-canary-configuration-changes)
- [225: What is AWS AppConfig?](#225-what-is-aws-appconfig)
- [226: How do you roll out a change across multiple regions?](#226-how-do-you-roll-out-a-change-across-multiple-regions)
- [227: How do you roll out a change to a multi-tenant SaaS?](#227-how-do-you-roll-out-a-change-to-a-multi-tenant-saas)
- [228: How do you decide between feature flags and canary deploys?](#228-how-do-you-decide-between-feature-flags-and-canary-deploys)
- [229: Can feature flags replace blue-green or canary deploys?](#229-can-feature-flags-replace-blue-green-or-canary-deploys)
- [230: How do you deploy a Node.js runtime upgrade safely?](#230-how-do-you-deploy-a-nodejs-runtime-upgrade-safely)
- [231: How do you deploy a dependency upgrade with a big change in behavior?](#231-how-do-you-deploy-a-dependency-upgrade-with-a-big-change-in-behavior)
- [232: How do you handle secrets rotation during deployments?](#232-how-do-you-handle-secrets-rotation-during-deployments)
- [233: How do you deploy infrastructure changes with less risk?](#233-how-do-you-deploy-infrastructure-changes-with-less-risk)
- [234: What is a blue-green deployment for infrastructure?](#234-what-is-a-blue-green-deployment-for-infrastructure)
- [235: How do RDS Blue/Green Deployments work?](#235-how-do-rds-bluegreen-deployments-work)
- [236: How do you upgrade a Kubernetes cluster using blue-green?](#236-how-do-you-upgrade-a-kubernetes-cluster-using-blue-green)
- [237: How do you roll back a bad Kubernetes cluster upgrade?](#237-how-do-you-roll-back-a-bad-kubernetes-cluster-upgrade)
- [238: What are GitOps promotion strategies across environments?](#238-what-are-gitops-promotion-strategies-across-environments)
- [239: What is Kargo?](#239-what-is-kargo)
- [240: How do you verify a deployment in staging before production automatically?](#240-how-do-you-verify-a-deployment-in-staging-before-production-automatically)
- [241: How do you handle environment-specific feature flags?](#241-how-do-you-handle-environment-specific-feature-flags)
- [242: How do you design a rollback runbook?](#242-how-do-you-design-a-rollback-runbook)
- [243: How do you practice rollbacks?](#243-how-do-you-practice-rollbacks)
- [244: What is a "known good" version?](#244-what-is-a-known-good-version)
- [245: How do you decide whether to roll back or roll forward?](#245-how-do-you-decide-whether-to-roll-back-or-roll-forward)
- [246: How do you handle a failed migration during deployment?](#246-how-do-you-handle-a-failed-migration-during-deployment)
- [247: How do you make migrations safe to retry?](#247-how-do-you-make-migrations-safe-to-retry)
- [248: How do you avoid table locks during migrations in Postgres?](#248-how-do-you-avoid-table-locks-during-migrations-in-postgres)
- [249: What is pgroll?](#249-what-is-pgroll)
- [250: How do you handle a deploy that requires downtime?](#250-how-do-you-handle-a-deploy-that-requires-downtime)
- [251: How do you show a maintenance page during a deploy?](#251-how-do-you-show-a-maintenance-page-during-a-deploy)
- [252: How does Vercel or Netlify handle deploys and rollbacks?](#252-how-does-vercel-or-netlify-handle-deploys-and-rollbacks)
- [253: How do you do blue-green for serverless functions?](#253-how-do-you-do-blue-green-for-serverless-functions)
- [254: How do you do a canary with Google Cloud Run?](#254-how-do-you-do-a-canary-with-google-cloud-run)
- [255: How do you handle sticky routing for users in a canary?](#255-how-do-you-handle-sticky-routing-for-users-in-a-canary)
- [256: What problems happen when users switch between versions mid-session?](#256-what-problems-happen-when-users-switch-between-versions-mid-session)
- [257: How do you measure the success of a deployment strategy?](#257-how-do-you-measure-the-success-of-a-deployment-strategy)
- [258: How do you deploy a monolith with a canary?](#258-how-do-you-deploy-a-monolith-with-a-canary)
- [259: How do you coordinate deploys across many microservices for one feature?](#259-how-do-you-coordinate-deploys-across-many-microservices-for-one-feature)
- [260: How do you handle a canary that only fails for certain users?](#260-how-do-you-handle-a-canary-that-only-fails-for-certain-users)
- [261: What is an experiment in Argo Rollouts?](#261-what-is-an-experiment-in-argo-rollouts)
- [262: How do you run a baseline vs canary experiment in a Rollout?](#262-how-do-you-run-a-baseline-vs-canary-experiment-in-a-rollout)
- [263: How do you use the web provider in an AnalysisTemplate?](#263-how-do-you-use-the-web-provider-in-an-analysistemplate)
- [264: How do you protect against false aborts caused by monitoring outages?](#264-how-do-you-protect-against-false-aborts-caused-by-monitoring-outages)
- [265: What is the difference between abort and rollback in Argo Rollouts?](#265-what-is-the-difference-between-abort-and-rollback-in-argo-rollouts)
- [266: How do you skip analysis or steps in an emergency?](#266-how-do-you-skip-analysis-or-steps-in-an-emergency)
- [267: How do you make a hotfix go out fast but still safely?](#267-how-do-you-make-a-hotfix-go-out-fast-but-still-safely)
- [268: How do you handle deploys during an ongoing incident?](#268-how-do-you-handle-deploys-during-an-ongoing-incident)
- [269: What is a deploy queue and why use one?](#269-what-is-a-deploy-queue-and-why-use-one)
- [270: How do you prevent concurrent deploys in GitHub Actions?](#270-how-do-you-prevent-concurrent-deploys-in-github-actions)
- [271: How do you design deploy pipelines for many services consistently?](#271-how-do-you-design-deploy-pipelines-for-many-services-consistently)
- [272: What is a deploy "train" in microservices, and why avoid it?](#272-what-is-a-deploy-train-in-microservices-and-why-avoid-it)
- [273: How do you handle client-side caching (browser, CDN) during deploys?](#273-how-do-you-handle-client-side-caching-browser-cdn-during-deploys)
- [274: How do you deploy a service worker update safely?](#274-how-do-you-deploy-a-service-worker-update-safely)
- [275: How do you deploy GraphQL schema changes safely?](#275-how-do-you-deploy-graphql-schema-changes-safely)
- [276: How do you deploy a gRPC or protobuf API change?](#276-how-do-you-deploy-a-grpc-or-protobuf-api-change)
- [277: What is a deployment SLO?](#277-what-is-a-deployment-slo)
- [278: How do you measure the impact of a deploy on users?](#278-how-do-you-measure-the-impact-of-a-deploy-on-users)
- [279: How do you handle a canary that's healthy technically but hurts business metrics?](#279-how-do-you-handle-a-canary-thats-healthy-technically-but-hurts-business-metrics)
- [280: What is the relationship between progressive delivery and experimentation platforms?](#280-what-is-the-relationship-between-progressive-delivery-and-experimentation-platforms)
- [281: How do you protect the database from a canary with a bad query?](#281-how-do-you-protect-the-database-from-a-canary-with-a-bad-query)
- [282: How do you deploy a change to a shared library used by many services?](#282-how-do-you-deploy-a-change-to-a-shared-library-used-by-many-services)
- [283: How do you handle deploys for apps with on-premises customers?](#283-how-do-you-handle-deploys-for-apps-with-on-premises-customers)
- [284: How do you deploy to edge locations or IoT devices?](#284-how-do-you-deploy-to-edge-locations-or-iot-devices)
- [285: What is an A/B partition update?](#285-what-is-an-ab-partition-update)
- [286: How do you deploy Kubernetes operators or CRD changes safely?](#286-how-do-you-deploy-kubernetes-operators-or-crd-changes-safely)
- [287: How do you use Argo CD sync waves for deployment ordering?](#287-how-do-you-use-argo-cd-sync-waves-for-deployment-ordering)
- [288: What are Argo CD sync hooks?](#288-what-are-argo-cd-sync-hooks)
- [289: How do you run smoke tests after an Argo CD sync?](#289-how-do-you-run-smoke-tests-after-an-argo-cd-sync)
- [290: What is the difference between Argo CD auto-sync and manual sync for production?](#290-what-is-the-difference-between-argo-cd-auto-sync-and-manual-sync-for-production)
- [291: How do you handle rollbacks with Argo CD auto-sync enabled?](#291-how-do-you-handle-rollbacks-with-argo-cd-auto-sync-enabled)
- [292: How do you structure a deployment config repo for multiple services and environments?](#292-how-do-you-structure-a-deployment-config-repo-for-multiple-services-and-environments)
- [293: How do you keep deploys fast while adding more safety steps?](#293-how-do-you-keep-deploys-fast-while-adding-more-safety-steps)
- [294: What is risk-based deployment?](#294-what-is-risk-based-deployment)
- [295: How do you handle deploys for services with very spiky traffic?](#295-how-do-you-handle-deploys-for-services-with-very-spiky-traffic)
- [296: How do you deploy safely on Fridays or before holidays?](#296-how-do-you-deploy-safely-on-fridays-or-before-holidays)
- [297: How do you handle deploys that change resource requirements?](#297-how-do-you-handle-deploys-that-change-resource-requirements)
- [298: How do you avoid a rollout getting stuck?](#298-how-do-you-avoid-a-rollout-getting-stuck)
- [299: How do you handle PodDisruptionBudgets during deploys?](#299-how-do-you-handle-poddisruptionbudgets-during-deploys)
- [300: What is the role of chaos testing in validating deployment strategies?](#300-what-is-the-role-of-chaos-testing-in-validating-deployment-strategies)

### Advanced Questions (301-450)

- [301: How does Argo Rollouts manage ReplicaSets during a canary?](#301-how-does-argo-rollouts-manage-replicasets-during-a-canary)
- [302: Why does Argo Rollouts scale the canary before shifting traffic with traffic routing?](#302-why-does-argo-rollouts-scale-the-canary-before-shifting-traffic-with-traffic-routing)
- [303: What happens to Argo Rollouts if the controller is down during a rollout?](#303-what-happens-to-argo-rollouts-if-the-controller-is-down-during-a-rollout)
- [304: How do you design an automated canary analysis that is statistically sound?](#304-how-do-you-design-an-automated-canary-analysis-that-is-statistically-sound)
- [305: Why can fixed-duration canary steps be misleading?](#305-why-can-fixed-duration-canary-steps-be-misleading)
- [306: How do you handle seasonality and time-of-day effects in canary analysis?](#306-how-do-you-handle-seasonality-and-time-of-day-effects-in-canary-analysis)
- [307: What is the multiple comparisons problem in canary analysis?](#307-what-is-the-multiple-comparisons-problem-in-canary-analysis)
- [308: How do you design progressive delivery for a system with thousands of services?](#308-how-do-you-design-progressive-delivery-for-a-system-with-thousands-of-services)
- [309: How do large cloud providers roll out changes safely?](#309-how-do-large-cloud-providers-roll-out-changes-safely)
- [310: What is a one-box deployment?](#310-what-is-a-one-box-deployment)
- [311: How do you design deploys for a cell-based architecture?](#311-how-do-you-design-deploys-for-a-cell-based-architecture)
- [312: How do you avoid correlated failures across regions during deploys?](#312-how-do-you-avoid-correlated-failures-across-regions-during-deploys)
- [313: Why are global configuration changes so dangerous?](#313-why-are-global-configuration-changes-so-dangerous)
- [314: How would you design a safe global config push system?](#314-how-would-you-design-a-safe-global-config-push-system)
- [315: What lessons do big outages teach about deployment safety?](#315-what-lessons-do-big-outages-teach-about-deployment-safety)
- [316: How do you make software fail safe on bad configuration?](#316-how-do-you-make-software-fail-safe-on-bad-configuration)
- [317: How do you handle a deploy that is backward compatible but not forward compatible?](#317-how-do-you-handle-a-deploy-that-is-backward-compatible-but-not-forward-compatible)
- [318: What is a two-phase deploy for data format changes?](#318-what-is-a-two-phase-deploy-for-data-format-changes)
- [319: How do you roll back a release that already wrote new-format data?](#319-how-do-you-roll-back-a-release-that-already-wrote-new-format-data)
- [320: How do you design deploys with event sourcing or long-lived messages?](#320-how-do-you-design-deploys-with-event-sourcing-or-long-lived-messages)
- [321: How do you handle queued messages during a rollback?](#321-how-do-you-handle-queued-messages-during-a-rollback)
- [322: How do you deploy a database engine major version upgrade with minimal risk?](#322-how-do-you-deploy-a-database-engine-major-version-upgrade-with-minimal-risk)
- [323: How do you switch back after a database blue-green switchover?](#323-how-do-you-switch-back-after-a-database-blue-green-switchover)
- [324: How do you migrate data between two databases with zero downtime?](#324-how-do-you-migrate-data-between-two-databases-with-zero-downtime)
- [325: What are the risks of dual writes and how do you reduce them?](#325-what-are-the-risks-of-dual-writes-and-how-do-you-reduce-them)
- [326: How do you use shadow reads to validate a new database or service?](#326-how-do-you-use-shadow-reads-to-validate-a-new-database-or-service)
- [327: How would you implement a Scientist-style experiment in Node.js?](#327-how-would-you-implement-a-scientist-style-experiment-in-nodejs)
- [328: How do you do shadow traffic at the infrastructure level with Istio?](#328-how-do-you-do-shadow-traffic-at-the-infrastructure-level-with-istio)
- [329: How do you prevent side effects from shadow traffic?](#329-how-do-you-prevent-side-effects-from-shadow-traffic)
- [330: What load issues does shadow traffic cause?](#330-what-load-issues-does-shadow-traffic-cause)
- [331: How do you test a rewrite of a critical service with real traffic before cutover?](#331-how-do-you-test-a-rewrite-of-a-critical-service-with-real-traffic-before-cutover)
- [332: How do you handle canary releases for stateful services like databases or Kafka brokers?](#332-how-do-you-handle-canary-releases-for-stateful-services-like-databases-or-kafka-brokers)
- [333: What is the StatefulSet partition setting used for?](#333-what-is-the-statefulset-partition-setting-used-for)
- [334: How do you design a deployment strategy for a payment service?](#334-how-do-you-design-a-deployment-strategy-for-a-payment-service)
- [335: How do you include business metrics in automated canary analysis without noise?](#335-how-do-you-include-business-metrics-in-automated-canary-analysis-without-noise)
- [336: How do you deal with a canary that passes but problems show up days later?](#336-how-do-you-deal-with-a-canary-that-passes-but-problems-show-up-days-later)
- [337: How do you detect memory leaks during a canary?](#337-how-do-you-detect-memory-leaks-during-a-canary)
- [338: How do you manage feature flags at scale without slowing the app?](#338-how-do-you-manage-feature-flags-at-scale-without-slowing-the-app)
- [339: What is a flag relay proxy?](#339-what-is-a-flag-relay-proxy)
- [340: What happens to your app if the feature flag service goes down?](#340-what-happens-to-your-app-if-the-feature-flag-service-goes-down)
- [341: How do you avoid flags becoming a hidden source of outages?](#341-how-do-you-avoid-flags-becoming-a-hidden-source-of-outages)
- [342: How would you build a minimal feature flag system in Node.js?](#342-how-would-you-build-a-minimal-feature-flag-system-in-nodejs)
- [343: How do you use OpenFeature with flagd for a self-hosted setup?](#343-how-do-you-use-openfeature-with-flagd-for-a-self-hosted-setup)
- [344: How do you define a flagd flag with a percentage rollout?](#344-how-do-you-define-a-flagd-flag-with-a-percentage-rollout)
- [345: How do you run experiments safely alongside progressive delivery?](#345-how-do-you-run-experiments-safely-alongside-progressive-delivery)
- [346: How do you roll back a feature that has been fully released for weeks?](#346-how-do-you-roll-back-a-feature-that-has-been-fully-released-for-weeks)
- [347: How do you implement automatic rollback based on SLO burn rate?](#347-how-do-you-implement-automatic-rollback-based-on-slo-burn-rate)
- [348: How do you handle rollbacks for multi-service releases?](#348-how-do-you-handle-rollbacks-for-multi-service-releases)
- [349: What is the danger of automated rollback loops?](#349-what-is-the-danger-of-automated-rollback-loops)
- [350: How do you decide what is safe to deploy automatically and what needs a human?](#350-how-do-you-decide-what-is-safe-to-deploy-automatically-and-what-needs-a-human)
- [351: How do you deploy infrastructure that has no easy rollback, like a VPC change?](#351-how-do-you-deploy-infrastructure-that-has-no-easy-rollback-like-a-vpc-change)
- [352: How do you handle Terraform changes that would replace a resource?](#352-how-do-you-handle-terraform-changes-that-would-replace-a-resource)
- [353: How do you design a deployment pipeline that is itself highly available?](#353-how-do-you-design-a-deployment-pipeline-that-is-itself-highly-available)
- [354: How do you make rollback independent from the broken system?](#354-how-do-you-make-rollback-independent-from-the-broken-system)
- [355: How do you handle a deploy that breaks authentication for all users, including admins?](#355-how-do-you-handle-a-deploy-that-breaks-authentication-for-all-users-including-admins)
- [356: How do you design progressive delivery for mobile backends with old clients?](#356-how-do-you-design-progressive-delivery-for-mobile-backends-with-old-clients)
- [357: How do you safely deploy a change to an authentication or session system?](#357-how-do-you-safely-deploy-a-change-to-an-authentication-or-session-system)
- [358: How do you rotate JWT signing keys without downtime?](#358-how-do-you-rotate-jwt-signing-keys-without-downtime)
- [359: How do you design blue-green when the app uses a message queue?](#359-how-do-you-design-blue-green-when-the-app-uses-a-message-queue)
- [360: How do you do blue-green with scheduled jobs?](#360-how-do-you-do-blue-green-with-scheduled-jobs)
- [361: How do you use a distributed lock to stop duplicate jobs in Node.js with Postgres?](#361-how-do-you-use-a-distributed-lock-to-stop-duplicate-jobs-in-nodejs-with-postgres)
- [362: How do you design canaries for edge workers or CDN logic?](#362-how-do-you-design-canaries-for-edge-workers-or-cdn-logic)
- [363: How do you roll out a change to a global API gateway configuration?](#363-how-do-you-roll-out-a-change-to-a-global-api-gateway-configuration)
- [364: How do you think about blast radius when choosing deploy granularity?](#364-how-do-you-think-about-blast-radius-when-choosing-deploy-granularity)
- [365: What are the trade-offs of very long canary rollouts?](#365-what-are-the-trade-offs-of-very-long-canary-rollouts)
- [366: How do you handle overlapping rollouts of different services?](#366-how-do-you-handle-overlapping-rollouts-of-different-services)
- [367: How do you deploy safely in a system without good automated tests?](#367-how-do-you-deploy-safely-in-a-system-without-good-automated-tests)
- [368: How do you run a progressive rollout across Kubernetes clusters with Argo CD?](#368-how-do-you-run-a-progressive-rollout-across-kubernetes-clusters-with-argo-cd)
- [369: What is the ApplicationSet RollingSync strategy?](#369-what-is-the-applicationset-rollingsync-strategy)
- [370: How do you handle deploys where Argo CD and the HPA fight over replicas?](#370-how-do-you-handle-deploys-where-argo-cd-and-the-hpa-fight-over-replicas)
- [371: How does Argo Rollouts work with the HPA?](#371-how-does-argo-rollouts-work-with-the-hpa)
- [372: How do you make a canary decision when the canary affects only a small endpoint?](#372-how-do-you-make-a-canary-decision-when-the-canary-affects-only-a-small-endpoint)
- [373: How do you detect a canary that silently drops requests or returns wrong data?](#373-how-do-you-detect-a-canary-that-silently-drops-requests-or-returns-wrong-data)
- [374: How do you handle client-visible API changes with progressive delivery?](#374-how-do-you-handle-client-visible-api-changes-with-progressive-delivery)
- [375: How do you design deployment for a system with strict compliance (like PCI DSS)?](#375-how-do-you-design-deployment-for-a-system-with-strict-compliance-like-pci-dss)
- [376: How do you track every change that reached production for audits?](#376-how-do-you-track-every-change-that-reached-production-for-audits)
- [377: How do you deploy safely when your app depends on a third-party API version change?](#377-how-do-you-deploy-safely-when-your-app-depends-on-a-third-party-api-version-change)
- [378: How do you implement automatic rollback for a static front-end?](#378-how-do-you-implement-automatic-rollback-for-a-static-front-end)
- [379: How do you canary a front-end release without a CDN feature for it?](#379-how-do-you-canary-a-front-end-release-without-a-cdn-feature-for-it)
- [380: How does skew between front-end and back-end versions cause bugs?](#380-how-does-skew-between-front-end-and-back-end-versions-cause-bugs)
- [381: How do you handle server actions or RPC endpoints in frameworks like Next.js during deploys?](#381-how-do-you-handle-server-actions-or-rpc-endpoints-in-frameworks-like-nextjs-during-deploys)
- [382: How do you deploy Next.js self-hosted across multiple instances safely?](#382-how-do-you-deploy-nextjs-self-hosted-across-multiple-instances-safely)
- [383: What does "deploy on every commit" require from the system architecture?](#383-what-does-deploy-on-every-commit-require-from-the-system-architecture)
- [384: How do you prevent a bad deploy from corrupting data before the canary catches it?](#384-how-do-you-prevent-a-bad-deploy-from-corrupting-data-before-the-canary-catches-it)
- [385: How do you recover from a deploy that corrupted data?](#385-how-do-you-recover-from-a-deploy-that-corrupted-data)
- [386: Why is point-in-time recovery important for deployments?](#386-why-is-point-in-time-recovery-important-for-deployments)
- [387: How do you safely deploy a change that deletes data?](#387-how-do-you-safely-deploy-a-change-that-deletes-data)
- [388: How do you design deploys for a multi-region active-active system?](#388-how-do-you-design-deploys-for-a-multi-region-active-active-system)
- [389: How do you drain a region before deploying it?](#389-how-do-you-drain-a-region-before-deploying-it)
- [390: How do you validate capacity before draining a region for a deploy?](#390-how-do-you-validate-capacity-before-draining-a-region-for-a-deploy)
- [391: How do you approach deploy safety for ML models?](#391-how-do-you-approach-deploy-safety-for-ml-models)
- [392: How do you canary an LLM prompt or model change?](#392-how-do-you-canary-an-llm-prompt-or-model-change)
- [393: How do you design rollback for infrastructure managed by Crossplane or operators?](#393-how-do-you-design-rollback-for-infrastructure-managed-by-crossplane-or-operators)
- [394: How do you protect production from a broken CI pipeline deploying something wrong?](#394-how-do-you-protect-production-from-a-broken-ci-pipeline-deploying-something-wrong)
- [395: How do you enforce that only canary-tested images reach full production?](#395-how-do-you-enforce-that-only-canary-tested-images-reach-full-production)
- [396: How do you track which version is running across hundreds of clusters?](#396-how-do-you-track-which-version-is-running-across-hundreds-of-clusters)
- [397: How do you respond to a critical vulnerability that requires deploying to every service quickly?](#397-how-do-you-respond-to-a-critical-vulnerability-that-requires-deploying-to-every-service-quickly)
- [398: How do you balance the urgency of a security patch with deploy safety?](#398-how-do-you-balance-the-urgency-of-a-security-patch-with-deploy-safety)
- [399: How do you deploy safely with service meshes that need sidecar upgrades?](#399-how-do-you-deploy-safely-with-service-meshes-that-need-sidecar-upgrades)
- [400: How do Istio revision-based upgrades work?](#400-how-do-istio-revision-based-upgrades-work)
- [401: How do you think about the cost of progressive delivery tooling?](#401-how-do-you-think-about-the-cost-of-progressive-delivery-tooling)
- [402: When would you not use canary deployments?](#402-when-would-you-not-use-canary-deployments)
- [403: How do you design a rollback strategy for a schema migration that must be irreversible?](#403-how-do-you-design-a-rollback-strategy-for-a-schema-migration-that-must-be-irreversible)
- [404: How do you handle zero-downtime migrations for very large tables in MySQL?](#404-how-do-you-handle-zero-downtime-migrations-for-very-large-tables-in-mysql)
- [405: How does gh-ost avoid triggers and why does that matter?](#405-how-does-gh-ost-avoid-triggers-and-why-does-that-matter)
- [406: How do you deploy Postgres changes that need table rewrites?](#406-how-do-you-deploy-postgres-changes-that-need-table-rewrites)
- [407: How do you deploy safely with ORMs that auto-sync schemas?](#407-how-do-you-deploy-safely-with-orms-that-auto-sync-schemas)
- [408: What is Squawk?](#408-what-is-squawk)
- [409: How do you handle long-running migrations in a deploy pipeline?](#409-how-do-you-handle-long-running-migrations-in-a-deploy-pipeline)
- [410: How do you deal with caches when rolling back?](#410-how-do-you-deal-with-caches-when-rolling-back)
- [411: How do you handle CDN cache poisoning from a bad deploy?](#411-how-do-you-handle-cdn-cache-poisoning-from-a-bad-deploy)
- [412: How do you design canary analysis for latency-sensitive services?](#412-how-do-you-design-canary-analysis-for-latency-sensitive-services)
- [413: How do you prevent "death by a thousand cuts" performance regressions across releases?](#413-how-do-you-prevent-death-by-a-thousand-cuts-performance-regressions-across-releases)
- [414: How do you handle a canary that fails only under peak load?](#414-how-do-you-handle-a-canary-that-fails-only-under-peak-load)
- [415: How do you approach progressive delivery for infrastructure like node images?](#415-how-do-you-approach-progressive-delivery-for-infrastructure-like-node-images)
- [416: How do you test the deploy process itself?](#416-how-do-you-test-the-deploy-process-itself)
- [417: How do you deal with flaky canary analysis?](#417-how-do-you-deal-with-flaky-canary-analysis)
- [418: How do you combine Argo Rollouts with feature flags for maximum safety?](#418-how-do-you-combine-argo-rollouts-with-feature-flags-for-maximum-safety)
- [419: How do you avoid deploying unfinished features accidentally?](#419-how-do-you-avoid-deploying-unfinished-features-accidentally)
- [420: How do you handle a situation where rollback is slower than the damage rate?](#420-how-do-you-handle-a-situation-where-rollback-is-slower-than-the-damage-rate)
- [421: How would you design a deployment strategy for a startup with 3 engineers?](#421-how-would-you-design-a-deployment-strategy-for-a-startup-with-3-engineers)
- [422: How would you evolve that strategy as the company grows to 200 engineers?](#422-how-would-you-evolve-that-strategy-as-the-company-grows-to-200-engineers)
- [423: How do you explain progressive delivery's value to leadership?](#423-how-do-you-explain-progressive-deliverys-value-to-leadership)
- [424: How do you handle stakeholders who want big-bang launches for marketing reasons?](#424-how-do-you-handle-stakeholders-who-want-big-bang-launches-for-marketing-reasons)
- [425: How do you prepare for a high-traffic launch from a deployment standpoint?](#425-how-do-you-prepare-for-a-high-traffic-launch-from-a-deployment-standpoint)
- [426: What is graceful degradation and how does it relate to deployments?](#426-what-is-graceful-degradation-and-how-does-it-relate-to-deployments)
- [427: How do you decide canary metrics for a brand-new service with no history?](#427-how-do-you-decide-canary-metrics-for-a-brand-new-service-with-no-history)
- [428: How do you handle canary analysis for services behind a cache or CDN?](#428-how-do-you-handle-canary-analysis-for-services-behind-a-cache-or-cdn)
- [429: How do you stop canary responses from being cached by a shared CDN?](#429-how-do-you-stop-canary-responses-from-being-cached-by-a-shared-cdn)
- [430: How do you handle progressive delivery for gRPC services?](#430-how-do-you-handle-progressive-delivery-for-grpc-services)
- [431: Why do long-lived HTTP/2 or keep-alive connections break traffic splitting?](#431-why-do-long-lived-http2-or-keep-alive-connections-break-traffic-splitting)
- [432: How do you deploy safely with client libraries embedded in customers' apps (SDKs)?](#432-how-do-you-deploy-safely-with-client-libraries-embedded-in-customers-apps-sdks)
- [433: How do you design deploys for a system with strict ordering guarantees (like a ledger)?](#433-how-do-you-design-deploys-for-a-system-with-strict-ordering-guarantees-like-a-ledger)
- [434: How do you canary a Kafka consumer change by partition?](#434-how-do-you-canary-a-kafka-consumer-change-by-partition)
- [435: How do you roll out a change to rate limits or quotas safely?](#435-how-do-you-roll-out-a-change-to-rate-limits-or-quotas-safely)
- [436: How do you deploy WAF or security rule changes safely?](#436-how-do-you-deploy-waf-or-security-rule-changes-safely)
- [437: How do you approach deploy safety for database-heavy batch pipelines (ETL)?](#437-how-do-you-approach-deploy-safety-for-database-heavy-batch-pipelines-etl)
- [438: How do you use a "write-audit-publish" pattern for data deploys?](#438-how-do-you-use-a-write-audit-publish-pattern-for-data-deploys)
- [439: How do you design rollback for a data pipeline?](#439-how-do-you-design-rollback-for-a-data-pipeline)
- [440: How do you avoid configuration drift between canary and stable?](#440-how-do-you-avoid-configuration-drift-between-canary-and-stable)
- [441: How do you know when your deployment strategy is too complex?](#441-how-do-you-know-when-your-deployment-strategy-is-too-complex)
- [442: How do you handle the human side of rollbacks?](#442-how-do-you-handle-the-human-side-of-rollbacks)
- [443: How do you improve deployment safety after a deploy-caused incident?](#443-how-do-you-improve-deployment-safety-after-a-deploy-caused-incident)
- [444: How do DORA metrics relate to deployment strategy choices?](#444-how-do-dora-metrics-relate-to-deployment-strategy-choices)
- [445: How do you measure escaped regressions?](#445-how-do-you-measure-escaped-regressions)
- [446: How would you build a deploy safety score for services?](#446-how-would-you-build-a-deploy-safety-score-for-services)
- [447: How do you handle deploys in regions with data residency laws?](#447-how-do-you-handle-deploys-in-regions-with-data-residency-laws)
- [448: How would you migrate a company from manual weekly releases to progressive continuous delivery?](#448-how-would-you-migrate-a-company-from-manual-weekly-releases-to-progressive-continuous-delivery)
- [449: What are common mistakes teams make with blue-green and canary deployments?](#449-what-are-common-mistakes-teams-make-with-blue-green-and-canary-deployments)
- [450: Describe how you would roll out a risky change to a critical service end to end.](#450-describe-how-you-would-roll-out-a-risky-change-to-a-critical-service-end-to-end)

---

# Easy Questions (1-150)

## 1: What is a deployment strategy?

A deployment strategy is the way you replace the old version of an app with a new one in an environment. It decides how traffic moves to the new version, how many users are exposed at first, and how you go back if something breaks. Common strategies are recreate, rolling, blue-green, canary and shadow.

## 2: Why does the deployment strategy matter?

Every deploy carries risk. The right strategy limits how many users see a bad version, avoids downtime, and makes rollback fast. A poor strategy can mean outages, long recovery and teams that are afraid to deploy.

## 3: What is the difference between deploying and releasing?

Deploying means putting new code onto servers. Releasing means letting users actually use a feature. With feature flags or dark launches, you can deploy code on Monday and release the feature on Thursday, or release it to 1% of users first.

## 4: What is the recreate deployment strategy?

You stop all instances of the old version, then start the new version. It is simple and avoids running two versions at once, but it causes downtime between stop and start. It's fine for dev environments or apps where short downtime is OK.

## 5: When is a recreate deploy a good choice?

When the old and new versions can't run at the same time (for example, they need incompatible database schemas and you can't fix that), when short downtime is acceptable, or in development environments. In Kubernetes you use `strategy: type: Recreate`.

## 6: What is a rolling deployment?

A rolling deployment replaces instances a few at a time. New instances start, pass health checks and get traffic, then old ones are removed, until all are updated. It's the default in Kubernetes Deployments and many platforms.

## 7: What are the pros and cons of rolling deployments?

Pros: no downtime, no extra full environment needed, built into most platforms. Cons: old and new versions run side by side during the rollout, rollback is another rolling update (not instant), and you have little control over which users hit the new version.

## 8: What is blue-green deployment?

You have two identical environments. Blue runs the current version and gets all traffic. You deploy the new version to green, test it, then switch all traffic to green at once. Blue stays ready so you can switch back quickly.

## 9: What are the pros and cons of blue-green?

Pros: instant switch and instant rollback, you can test the new version in a production-like setting before users see it, no mixed versions serving traffic. Cons: needs double capacity during the switch, every user moves to the new version at once, and databases and other shared state make it more complex.

## 10: What is a canary deployment?

You release the new version to a small share of traffic or users first, for example 5%. You watch metrics. If they look good, you raise the share in steps (25%, 50%, 100%). If they look bad, you send all traffic back to the old version.

## 11: Where does the name "canary" come from?

Coal miners used to bring canaries into mines. The birds were more sensitive to toxic gas, so if the canary got sick, miners knew to leave. A canary release is the small group that shows you problems before everyone is affected.

## 12: What are the pros and cons of canary releases?

Pros: limits the blast radius of a bad release, tests with real production traffic, and can be automated with metrics. Cons: more complex routing and monitoring, both versions run at the same time, and with low traffic it can take a long time to get meaningful data.

## 13: What is a shadow deployment?

In a shadow (or mirror) deployment, the new version receives a copy of real production traffic, but its responses are thrown away. Users only get responses from the current version. You compare the new version's behavior, errors and performance without any user impact.

## 14: What is a dark launch?

A dark launch means deploying a feature to production but hiding it from users, often behind a feature flag or by calling it in the background. You can check how it performs under real load before anyone sees it. Shadow traffic is one way to do a dark launch.

## 15: What is A/B testing and how is it different from canary?

A/B testing shows different versions of a feature to different user groups to measure which one works better for a business goal, like more signups. Canary releases test whether a new version is safe and healthy. A/B tests are about product decisions; canaries are about deployment risk.

## 16: What is a feature flag?

A feature flag is a setting checked in code that turns a feature on or off without a new deploy.

```js
if (await flags.isEnabled("new-checkout", { userId: user.id })) {
  return renderNewCheckout();
}
return renderOldCheckout();
```

Flags let you release gradually, target groups of users and turn off broken features quickly.

## 17: What types of feature flags are there?

A common grouping (from Martin Fowler's site) is:

- **Release toggles**: hide unfinished features; short-lived.
- **Experiment toggles**: A/B tests.
- **Ops toggles**: turn off expensive or risky features during trouble (kill switches).
- **Permission toggles**: enable features for certain users or plans; often long-lived.

## 18: What is a kill switch?

A kill switch is a feature flag used to turn off a feature or integration quickly in an emergency, without a deploy. For example, turning off a recommendation widget when its backing service is slow. It should be fast to flip and well documented.

## 19: What is progressive delivery?

Progressive delivery is releasing changes step by step to growing groups of users, with automatic checks at each step. It combines canary or blue-green deploys, feature flags and metric analysis. If something looks wrong, the rollout stops or rolls back automatically.

## 20: What is Argo Rollouts?

Argo Rollouts is a Kubernetes controller that adds advanced deployment strategies: canary and blue-green, with traffic shifting, pauses, manual or automatic promotion and metric-based analysis. You replace a `Deployment` with a `Rollout` resource that looks very similar.

## 21: What is a rollback?

A rollback is going back to the last known good version after a bad deploy. It's the most common way to fix a deployment incident quickly. Good deployment strategies make rollbacks fast, safe and practiced.

## 22: What is a roll forward?

A roll forward fixes a problem by deploying a new version with a fix, instead of going back. It's used when rollback isn't possible (for example after a one-way data change) or when the fix is small and well understood. Rollback is usually the safer first move.

## 23: What does zero-downtime deployment mean?

It means users don't see errors or outages during a deploy. You get it by running enough instances, starting new ones before stopping old ones, using health checks, draining connections and keeping old and new versions compatible.

## 24: What is a health check in deployments?

A health check is a test (usually an HTTP endpoint) that tells the platform if an instance is ready and working. Deployments use it to decide when a new instance can get traffic and when to stop a rollout because new instances aren't healthy.

## 25: What is a readiness probe?

In Kubernetes, a readiness probe tells whether a Pod is ready to receive traffic. During a rolling update, new Pods only get traffic once they pass readiness, and the rollout waits for that before removing old Pods.

## 26: What is a liveness probe?

A liveness probe tells Kubernetes whether a container is still working. If it fails several times, Kubernetes restarts the container. It shouldn't check dependencies like the database, or a database blip would restart all Pods.

## 27: What is a load balancer's role in deployments?

The load balancer decides which instances get traffic. Deployments change its targets: adding new instances, removing old ones, or shifting weights between versions for canaries and blue-green switches. It also drains connections from instances being removed.

## 28: What is connection draining?

Connection draining (or deregistration delay) lets an instance finish in-flight requests before it's removed from the load balancer. New requests go elsewhere. Without it, deploys cut off active requests and cause errors.

## 29: What is graceful shutdown?

Graceful shutdown means an app stops accepting new work when told to stop (usually SIGTERM), finishes current requests, closes connections, and then exits. It's needed for zero-downtime deploys.

```js
process.on("SIGTERM", () => {
  server.close(() => process.exit(0));
});
```

## 30: What is a deployment pipeline?

A deployment pipeline is the automated path from a commit to production: build, test, package, deploy to staging, check, then deploy to production. The strategy (rolling, canary and so on) is usually the last steps of the pipeline.

## 31: What is an artifact and why "build once, deploy many"?

An artifact is the built output you deploy, like a Docker image. Building once and promoting the same artifact through staging and production means what you tested is exactly what runs in production. Rebuilding per environment can sneak in differences.

## 32: What is an immutable deployment?

In an immutable deployment you never change running servers in place. You create new instances from a new image and remove the old ones. It makes rollbacks simple (point back to the old image) and avoids configuration drift.

## 33: What is a mutable (in-place) deployment?

An in-place deployment updates the code on existing servers, for example by copying new files and restarting the process. It's simple but risky: servers can end up in different states, and failed updates can leave a server half-updated.

## 34: What is the blast radius of a deployment?

The blast radius is how many users or systems can be affected if the deploy goes wrong. Canary releases, feature flags and region-by-region rollouts make the blast radius small.

## 35: What is a staging environment used for in deployment?

Staging is a production-like environment where the new version is deployed and tested before production. It catches config errors, migration problems and integration issues. It can't catch everything, which is why production strategies like canaries still matter.

## 36: What is a smoke test after a deploy?

A smoke test is a short, quick check after deploying, like calling the health endpoint and a few key pages or APIs. If it fails, the pipeline stops or rolls back right away.

## 37: What is a deployment window?

A deployment window is a scheduled time when deploys are allowed, often during low traffic. Teams with safe, automated deployments need them less, but they're still used for risky changes like big database migrations.

## 38: What is a deployment freeze?

A freeze is a period when non-urgent deploys are stopped, like during big sales events or holidays. It reduces risk when the business impact of an outage would be high or when many people are away.

## 39: What is a hotfix deployment?

A hotfix is an urgent fix pushed to production to solve a serious bug. It should still go through the pipeline and tests, often with faster review. Skipping safety steps for hotfixes often causes a second incident.

## 40: What is semantic versioning and how does it relate to deployments?

Semantic versioning (`MAJOR.MINOR.PATCH`) labels releases by the type of change. For services, many teams deploy by Git SHA or build number instead, but SemVer helps for libraries and APIs. Clear version labels make it easy to know what is running and what to roll back to.

## 41: Why tag Docker images with a commit SHA for deploys?

A SHA tag points to one exact build, so you always know what code is running and can roll back by deploying the previous SHA. Mutable tags like `latest` change over time and make rollbacks and debugging unclear.

## 42: What is a release train?

A release train ships whatever is ready on a fixed schedule, like every two weeks. Features that aren't ready wait for the next train. It's common for mobile apps and larger organizations; web teams with continuous delivery usually deploy more often.

## 43: What is continuous deployment?

Continuous deployment means every change that passes the automated pipeline goes to production automatically, without a manual approval. It works best with small changes, strong tests, canaries and automatic rollback.

## 44: What is continuous delivery?

Continuous delivery means every change is kept in a releasable state, and deploying to production is one button click. A human decides when, but the process is fully automated.

## 45: What is GitOps in the context of deployments?

With GitOps, the desired state of what runs in each environment lives in Git. To deploy, you change the image tag in Git through a pull request, and a tool like Argo CD or Flux applies it to the cluster. Rolling back is reverting the commit.

## 46: What is Argo CD and how is it different from Argo Rollouts?

Argo CD syncs Kubernetes manifests from Git to clusters (GitOps). Argo Rollouts controls how a new version replaces the old one (canary, blue-green). They're often used together: Argo CD applies a changed `Rollout`, and Argo Rollouts carries out the progressive rollout.

## 47: What is Flagger?

Flagger is another progressive delivery tool for Kubernetes, part of the Flux project. It automates canary, A/B and blue-green releases using a service mesh or ingress controller, and analyzes metrics from Prometheus or other sources to promote or roll back.

## 48: What is a service mesh's role in deployments?

A service mesh like Istio or Linkerd can split traffic between versions by percentage or by headers, mirror traffic, and collect per-version metrics. This makes fine-grained canary and shadow deploys possible without changing the app.

## 49: What is traffic splitting?

Traffic splitting sends set percentages of requests to different versions, like 90% to v1 and 10% to v2. Load balancers (weighted target groups), ingress controllers, the Gateway API and service meshes support it. It's the base of canary releases.

## 50: What is header-based routing?

Header-based routing sends requests to a version based on a request header, like `x-canary: true` or a cookie. It's used to let testers or internal users try a new version in production before any real users get it.

## 51: What is a sticky session and why does it matter for canaries?

A sticky session keeps a user on the same instance or version for their whole session, often with a cookie. For canaries, it stops a user from bouncing between old and new versions on each request, which can cause confusing UI changes or errors if the versions behave differently.

## 52: What does it mean for two versions to be backward compatible?

During rolling, canary and blue-green deploys, the old and new versions run together and share databases, caches and APIs. Backward compatibility means the new version works with data and requests made for the old version, and vice versa. Without it, mixed-version periods cause errors.

## 53: Why are database changes the hardest part of deployments?

Code can be swapped quickly, but the database is shared state that both versions use. A change like dropping or renaming a column can break the old version during the rollout, and you can't easily undo deleted data. That's why schema changes need careful, multi-step plans.

## 54: What is a database migration?

A database migration is a script that changes the schema or data, like adding a table or a column. Tools such as Prisma Migrate, Knex, Flyway, Liquibase and Rails migrations track which migrations ran. Migrations run as part of the deployment process.

## 55: What is the expand and contract pattern?

It splits a breaking change into safe steps. First expand: add the new column or table while keeping the old. Then deploy code that uses the new structure. Then contract: remove the old structure in a later release when nothing uses it. Each step works with both app versions.

## 56: What is a deployment slot?

Some platforms (like Azure App Service) give you deployment slots: separate copies of your app, like `staging` and `production`. You deploy to the staging slot, warm it up and test it, then swap slots. It's blue-green built into the platform.

## 57: How does Kubernetes do a rolling update?

When you change a Deployment's Pod template (like the image), Kubernetes creates a new ReplicaSet and scales it up while scaling the old one down, following `maxSurge` and `maxUnavailable`. It waits for new Pods to be ready before removing more old ones.

## 58: What do maxSurge and maxUnavailable mean?

`maxSurge` is how many extra Pods above the desired count can exist during the update. `maxUnavailable` is how many Pods below the desired count are allowed. With `maxSurge: 1` and `maxUnavailable: 0`, Kubernetes adds one new Pod at a time and never drops below full capacity.

## 59: How do you roll back a Kubernetes Deployment?

```bash
kubectl rollout undo deployment/api
kubectl rollout undo deployment/api --to-revision=3
kubectl rollout history deployment/api
```

It switches back to a previous ReplicaSet. With GitOps, you should revert the change in Git instead, or Argo CD will apply the bad version again.

## 60: How do you check the status of a Kubernetes rollout?

```bash
kubectl rollout status deployment/api --timeout=5m
```

It waits until the rollout finishes or fails. In CI, a non-zero exit code means the rollout didn't complete in time, and the pipeline can roll back.

## 61: What is progressDeadlineSeconds?

It's a Deployment setting (default 600 seconds) for how long Kubernetes waits for a rollout to make progress. If new Pods don't become ready in time, the Deployment gets a `ProgressDeadlineExceeded` condition. Kubernetes doesn't roll back by itself, but tools and pipelines can react to it.

## 62: What is minReadySeconds?

`minReadySeconds` is how long a new Pod must stay ready before it counts as available. It slows the rollout a bit and catches Pods that pass readiness and then crash soon after.

## 63: What is revisionHistoryLimit?

It's how many old ReplicaSets a Deployment keeps for rollback (default 10). Setting it to 0 removes old ReplicaSets and makes `kubectl rollout undo` impossible.

## 64: How do you pause a Kubernetes rollout?

```bash
kubectl rollout pause deployment/api
kubectl rollout resume deployment/api
```

Pausing stops the rollout mid-way, so you can check the new Pods. Plain Deployments don't control traffic share, so a paused rollout is a rough canary at best.

## 65: Can you do a canary with plain Kubernetes Deployments?

Yes, roughly: run two Deployments (stable and canary) with the same Service label, and the traffic split follows the replica ratio, like 9 stable Pods and 1 canary Pod for about 10%. It's crude: you can't do 1% without 100 Pods, and you can't route by header. Argo Rollouts, a mesh or the Gateway API give precise control.

## 66: How do you do blue-green with plain Kubernetes?

Run two Deployments, `api-blue` and `api-green`, with a `version` label. The Service selector points to one of them. To switch, change the selector:

```bash
kubectl patch service api -p '{"spec":{"selector":{"app":"api","version":"green"}}}'
```

Switching back is the same command with `blue`.

## 67: What is a Rollout resource in Argo Rollouts?

A `Rollout` is a custom resource that replaces a Deployment. It has the same Pod template and replicas, plus a `strategy` section with `canary` or `blueGreen` settings. The Argo Rollouts controller manages ReplicaSets and traffic for it.

## 68: What does a simple Argo Rollouts canary look like?

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: api
spec:
  replicas: 10
  selector:
    matchLabels:
      app: api
  template:
    metadata:
      labels:
        app: api
    spec:
      containers:
        - name: api
          image: ghcr.io/acme/api:3f9c2a1
  strategy:
    canary:
      steps:
        - setWeight: 10
        - pause: { duration: 5m }
        - setWeight: 50
        - pause: { duration: 10m }
```

After the last step it goes to 100%.

## 69: What does a pause step without a duration do in Argo Rollouts?

`- pause: {}` pauses the rollout until someone promotes it manually, for example with `kubectl argo rollouts promote api`. It's used for a human check before going further.

## 70: What is the kubectl argo rollouts plugin?

It's a kubectl plugin to manage Rollouts from the command line:

```bash
kubectl argo rollouts get rollout api --watch
kubectl argo rollouts promote api
kubectl argo rollouts abort api
kubectl argo rollouts undo api
kubectl argo rollouts set image api api=ghcr.io/acme/api:9a1b2c3
```

There's also a dashboard UI.

## 71: What does "abort" mean in Argo Rollouts?

Aborting a rollout sends all traffic back to the stable version and scales down the canary. The Rollout shows as `Degraded` until you either deploy a new version or set the spec back to the stable one. It's the fast "stop everything" button.

## 72: What does "promote" mean in Argo Rollouts?

Promote moves a paused rollout to the next step. `--full` skips the remaining steps and analysis and goes straight to 100%. In blue-green, promote switches the active service to the new version.

## 73: What is an AnalysisTemplate in Argo Rollouts?

An AnalysisTemplate defines metrics to check during a rollout, like error rate from Prometheus, with success and failure conditions. If the analysis fails, the rollout aborts automatically. It turns a canary into an automatic, metric-driven release.

## 74: What is the stable version and canary version in Argo Rollouts?

The stable version is the ReplicaSet currently known to be good. The canary is the new ReplicaSet being rolled out. When a rollout finishes, the canary becomes the new stable. Argo Rollouts labels Pods with a pod-template-hash so services can select each one.

## 75: What is a blue-green Rollout in Argo Rollouts?

```yaml
strategy:
  blueGreen:
    activeService: api-active
    previewService: api-preview
    autoPromotionEnabled: false
```

The new version comes up behind `api-preview` for testing. When promoted, `api-active` switches to the new Pods. The old Pods stay for a while (`scaleDownDelaySeconds`) for fast rollback.

## 76: What is a preview service in blue-green?

It's a Service that points to the new (green) version before it gets real traffic. Testers and automated tests use it to check the new version in production infrastructure. After promotion, the active service points to the same Pods.

## 77: What is scaleDownDelaySeconds in Argo Rollouts blue-green?

It's how long the old version stays running after the switch (default 30 seconds). It gives time for routing changes to spread and lets you switch back quickly. Many teams set it longer, like 10 minutes, for safer rollback.

## 78: What is a feature flag service?

It's a system that stores flag rules and serves them to apps, with a UI for changing flags, targeting users and auditing changes. Examples: LaunchDarkly, Unleash, Flagsmith, GrowthBook, ConfigCat, Statsig, and open-source flagd. Many support the OpenFeature standard.

## 79: What is OpenFeature?

OpenFeature is a CNCF standard API for feature flags. Your code uses the OpenFeature SDK, and a provider connects it to the actual flag service. You can switch flag vendors without changing app code.

## 80: How do you evaluate a flag with OpenFeature in Node.js?

```js
import { OpenFeature } from "@openfeature/server-sdk";
import { FlagdProvider } from "@openfeature/flagd-provider";

await OpenFeature.setProviderAndWait(new FlagdProvider());
const client = OpenFeature.getClient();

const showNewSearch = await client.getBooleanValue("new-search", false, {
  targetingKey: user.id,
  plan: user.plan,
});
```

The second argument is the default if the flag can't be evaluated.

## 81: What is a percentage rollout with feature flags?

You turn a feature on for a percentage of users, like 5%, and raise it over time. The flag service hashes a stable user ID so each user consistently gets the same result. It's like a canary but at the feature level, inside one deployed version.

## 82: What is user targeting in feature flags?

Targeting means turning a flag on for specific users or groups by rules, like internal employees, beta testers, a country, or a pricing plan. It lets you release to friendly users first and to everyone later.

## 83: What is flag debt?

Flag debt is the cost of old flags left in code after they're no longer needed. Each flag adds branches to test and understand. Teams remove flags once a feature is fully rolled out and set reminders or expiry dates.

## 84: Why should feature flags have a default value?

If the flag service is down or slow, the app still needs to decide. A safe default (usually "off" for new features) keeps the app working. Most SDKs also cache the last known rules.

## 85: What is a canary analysis?

Canary analysis is checking whether the canary version is healthy by comparing its metrics (error rate, latency, resource use) with the stable version or with thresholds. It can be manual (someone looks at dashboards) or automatic (a tool decides).

## 86: What metrics are commonly checked during a canary?

HTTP error rate, latency percentiles (p95, p99), saturation (CPU, memory), crash and restart counts, and sometimes business metrics like checkout success or signups. The canary should be compared with stable during the same time window.

## 87: What is a bake time?

Bake time is how long you wait at a rollout step while watching metrics before moving on. Some problems only appear after a while, like memory leaks or nightly jobs. Longer bake times catch more issues but slow releases.

## 88: What is an automated rollback?

An automated rollback happens when monitoring detects a problem with a new version (failed health checks, bad canary analysis, alarms) and the deployment tool reverts without a human. Argo Rollouts, Flagger, AWS CodeDeploy and ECS deployment alarms support it.

## 89: What is the ECS deployment circuit breaker?

It's an Amazon ECS feature that stops a rolling deployment if new tasks keep failing to start or pass health checks, and can roll back to the last working deployment automatically. You enable it in the service's deployment configuration with `rollback: true`.

## 90: What is AWS CodeDeploy?

CodeDeploy is AWS's deployment service for EC2, on-premises servers, Lambda and ECS. It supports in-place and blue/green deploys, traffic shifting configs (all at once, linear, canary), lifecycle hooks and automatic rollback on CloudWatch alarms.

## 91: What are CodeDeploy traffic shifting options for Lambda and ECS?

- **AllAtOnce**: shift all traffic immediately.
- **Canary**: shift a small percent, wait, then shift the rest (for example `Canary10Percent5Minutes`).
- **Linear**: shift equal steps over time (for example `Linear10PercentEvery1Minute`).

## 92: How do Lambda aliases help with deployments?

A Lambda alias (like `live`) points to a published function version and can split traffic between two versions with weights. CodeDeploy or SAM shifts the weight from the old version to the new one gradually, and rolls back by pointing the alias back.

## 93: What is a deployment environment promotion?

Promotion means moving the same artifact from one environment to the next after it passes checks: dev → staging → production. In GitOps, it's often a pull request that copies the image tag to the next environment's config.

## 94: What is an approval gate?

An approval gate is a pipeline step that waits for a person (or an automated check) to approve before continuing, often before production. GitHub Actions environments, GitLab protected environments and Argo Rollouts manual pauses provide gates.

## 95: What is a deployment marker?

A deployment marker (or annotation) records the time and version of a deploy in your monitoring tool. It appears as a line on charts, so you can see if a metric changed right after a deploy.

## 96: What is a release candidate?

A release candidate (RC) is a build that might become the final release if no serious bugs are found. It's common for libraries and apps with release cycles. In continuous delivery, every passing build is effectively a release candidate.

## 97: What is a version skew?

Version skew is when different parts of a system run different versions at the same time, like during a rolling deploy, or when mobile clients run old app versions for months. Systems must handle skew by keeping APIs and data formats compatible.

## 98: Why do mobile apps need special deployment care?

You can't roll back an app users already installed, and many users don't update for a long time. So mobile teams use staged rollouts in app stores, feature flags controlled from the server, forced update screens for critical issues, and backend APIs that support several old app versions.

## 99: What is a staged rollout in app stores?

Google Play and the Apple App Store let you release an update to a percentage of users and increase it over days. You can pause the rollout if crash rates go up. It's the mobile version of a canary.

## 100: How do front-end (static site) deployments usually work?

You build the static files and upload them to a CDN or host, often with a new folder per version, then switch the "current" pointer. Platforms like Vercel, Netlify and Cloudflare Pages make each deploy an immutable version with its own URL and allow instant rollback to a previous one.

## 101: What is an atomic deploy for a static site?

An atomic deploy makes all new files live at the same moment, so users never get a mix of new HTML and old JS. Hosts do it by uploading everything first and then switching a pointer. Without it, users can load broken pages during the upload.

## 102: Why keep old JS bundles available after a front-end deploy?

Users with an open tab still have old HTML that references old bundle filenames (like `main.abc123.js`). If old files are deleted, lazy-loaded chunks fail with 404s. Keeping previous assets for a while avoids "ChunkLoadError" problems.

## 103: What is a preview deployment?

A preview deployment is a temporary, isolated deploy for each pull request with its own URL. Reviewers can check changes before merging. It reduces surprises in production.

## 104: What is infrastructure deployment vs application deployment?

Application deployment ships new app code. Infrastructure deployment changes servers, networks, databases or cloud settings, usually through IaC tools like Terraform. Both need care, and infrastructure changes often have a bigger blast radius.

## 105: What is a config deployment?

A config deployment changes settings without changing code, like a new timeout value or feature flag rule. Config changes cause many outages, so they should also be reviewed, versioned and rolled out gradually.

## 106: What is a blue-green switch at the DNS level?

You point a DNS record at blue's address, and to switch, you change it to green's. It's simple but slow and uneven, since DNS caches (TTL) mean some clients keep going to blue for a while. Load balancer-level switches are faster and more reliable.

## 107: What is a weighted target group?

On AWS Application Load Balancers, a listener rule can forward to several target groups with weights, like 90 to blue and 10 to green. Changing the weights shifts traffic for canary or blue-green deploys.

## 108: What is a deployment rollback plan?

A rollback plan describes how to go back if a release fails: the exact steps or command, how long it takes, what can't be undone (like data changes), and who decides. Writing it before the deploy forces you to think about irreversible steps.

## 109: What is a deployment checklist?

A short list of things to check for a deploy: tests passed, migrations reviewed, feature flags set, monitoring ready, rollback plan known, stakeholders informed for big changes. Automating checklist items into the pipeline is better than relying on memory.

## 110: What is a go/no-go decision?

It's the moment before a release where the team decides whether to proceed based on test results, open issues and readiness. In automated progressive delivery, metric analysis makes many small go/no-go decisions during the rollout.

## 111: What are lifecycle hooks in deployments?

Hooks are scripts or steps that run at certain points of a deploy, like before traffic shifts or after install. Examples are CodeDeploy hooks (`BeforeAllowTraffic`, `AfterAllowTraffic`), Helm hooks (`pre-upgrade`) and Argo CD sync hooks (`PreSync`, `PostSync`). They're used for migrations and tests.

## 112: What is a Helm rollback?

```bash
helm history api
helm rollback api 4
```

Helm keeps a history of releases, and `helm rollback` re-applies the manifests of an earlier revision. It doesn't undo database migrations or other external changes.

## 113: What is a deployment's desired state?

The desired state is what you want running, like "10 replicas of image X". Kubernetes and GitOps tools keep comparing it with the actual state and fix differences. Deploying means changing the desired state.

## 114: What is warm-up in deployments?

New instances can be slow at first: caches are empty, JIT compilation hasn't happened, connections aren't open. Warm-up means sending some traffic or preloading data before full load hits. Load balancers like AWS ALB support slow start, which ramps traffic to new targets gradually.

## 115: What is a slow start mode on a load balancer?

Slow start gives new targets a growing share of traffic over a set time instead of their full share at once. It helps apps that need warm-up time. AWS ALB target groups have a slow start setting.

## 116: What is an instance refresh?

An instance refresh (in AWS Auto Scaling groups) replaces instances with new ones based on a new launch template, a percentage at a time, while keeping a minimum healthy percentage. It's a rolling deploy for VM-based apps.

## 117: What is a deployment with zero risk?

There's no such thing. Every change has some risk. Good strategies make risk small and recovery fast, so problems are caught early and affect few users.

## 118: What is change failure rate?

Change failure rate is the percentage of deployments that cause a failure in production, like an incident, rollback or hotfix. It's one of the DORA metrics. Good deployment strategies and testing lower it.

## 119: What is deployment frequency?

Deployment frequency is how often a team deploys to production. Frequent, small deploys are easier to test, understand and roll back than rare, big ones.

## 120: What is failed deployment recovery time?

It's how long it takes to restore service after a deployment causes a failure. It's a DORA metric. Fast rollbacks, feature flags and good monitoring keep it low.

## 121: Why are smaller deployments safer?

A small change has fewer things that can go wrong, is easier to review and test, and if it breaks, it's easier to find the cause and roll back. Big deploys mix many changes, making failures more likely and harder to debug.

## 122: What is trunk-based development's link to deployment strategies?

In trunk-based development, everyone merges to main often, so main must always be deployable. Unfinished features are hidden with feature flags. This fits continuous deployment with canaries and flags well.

## 123: What is a branch deployment?

Deploying a feature branch to an environment (like a preview or a shared test environment) before merging. It lets you test changes in a realistic setup. It's different from deploying to production from a long-lived branch, which is usually avoided.

## 124: What is a ring deployment?

Ring deployment rolls out to groups of users in rings: first internal employees (ring 0), then early adopters (ring 1), then a larger group, then everyone. Microsoft uses it for Windows and Office. It's a form of canary based on user groups.

## 125: What is dogfooding?

Dogfooding means using your own product internally before customers do. In deployments, it's often the first ring: employees get new versions first and report problems.

## 126: What is a beta release?

A beta release gives a feature or version to a group of users who opted in to try new things and accept some risk. It's often controlled with feature flags or a separate app channel.

## 127: What is a regional rollout?

You deploy to one region (or data center) at a time, starting with a smaller or less critical one. If problems show up, only that region is affected. Big cloud providers deploy this way.

## 128: What is a deployment orchestrator?

A tool that coordinates multi-step deploys across services and environments: Spinnaker, Harness, Argo CD with Argo Rollouts, AWS CodeDeploy, Octopus Deploy and others. It handles ordering, approvals, strategies and rollbacks.

## 129: What is Spinnaker?

Spinnaker is an open-source continuous delivery platform created by Netflix. It supports multi-cloud deployments with strategies like red/black (blue-green) and canary, and integrates Kayenta for automated canary analysis. It's powerful but heavy to run.

## 130: What is Kayenta?

Kayenta is an automated canary analysis tool from Netflix and Google, used with Spinnaker. It compares metrics between a canary and a baseline using statistical tests and gives a score that decides pass or fail.

## 131: What is "red/black" deployment?

It's Netflix's name for blue-green: a new server group comes up (black), takes all traffic, and the old one (red) is disabled but kept for rollback. The idea is the same as blue-green.

## 132: What is a baseline in canary analysis?

A baseline is a fresh copy of the current stable version started at the same time as the canary, with the same number of instances. Comparing canary to baseline (instead of to old, long-running stable instances) removes differences caused by uptime, warm caches or memory growth.

## 133: What is session affinity's impact on rolling deploys?

If users are pinned to instances, removing an instance during a deploy breaks their session unless session data is stored outside the instance (in Redis or a database). Stateless apps make deploys much easier.

## 134: Why should apps be stateless for easy deployments?

If no user data is held only in an instance's memory or disk, you can stop, replace or add instances any time without losing anything. That's what rolling, blue-green and canary deploys need.

## 135: What is a migration job?

A migration job runs database migrations as a separate step before the new app version takes traffic, for example a Kubernetes Job or a pipeline step. Running migrations in every app instance at startup can cause races between instances.

## 136: What is a pre-deployment check?

Checks that run before the deploy starts: is the artifact signed and scanned, are migrations safe, is there an ongoing incident or freeze, are dependencies healthy. They stop bad deploys before they begin.

## 137: What is a post-deployment check?

Checks after the deploy: smoke tests, synthetic checks, error rate and latency comparison, log scans for new errors. If they fail, the pipeline rolls back or alerts.

## 138: What is mean time to deploy?

It's how long a deployment takes from start to finish. Very long deploys slow down fixes and rollbacks. Progressive strategies add time on purpose (bake times), so teams balance safety and speed.

## 139: What is a rollback window?

The rollback window is how long you can still roll back easily, for example while the old blue environment is still running or before the old column is dropped. After it closes, rollback becomes harder or impossible.

## 140: What is a deployment lock?

A lock stops new deploys to a service or environment, for example during an incident, investigation or freeze. Many deploy tools have a lock feature so people don't accidentally deploy over a problem being investigated.

## 141: What is the "two-pizza team" link to independent deployments?

Small teams owning their services can deploy independently without coordinating with everyone. This needs services with clear APIs and compatible changes. Independent deploys make each deploy smaller and safer.

## 142: What is a deployment contract between services?

It's the agreement about APIs and message formats between services. If a deploy changes the contract in a breaking way, other services break. Contract tests (like Pact) check that a new version still meets what its consumers expect before deploying.

## 143: What is consumer-driven contract testing?

Consumers of an API write tests describing what they need from the provider. The provider runs these tests in its pipeline, so it can't deploy a change that breaks a consumer. Pact is the best-known tool. It allows safe, independent deploys.

## 144: What is a deployment dashboard?

A dashboard that shows what version is running where, recent deploys, rollout progress, and health metrics per version. Argo CD, Argo Rollouts and most deploy tools have one. It helps during deploys and incidents.

## 145: What is deployment verification?

Verification is confirming that a deploy worked as intended: the right version is running everywhere, health checks pass, metrics are normal and key flows work. It can be automatic (analysis, smoke tests) or manual.

## 146: What is "you build it, you ship it"?

It means the team that writes the code also owns deploying it and watching it in production. It gives fast feedback and responsibility. It works best with self-service deploy tools and good monitoring.

## 147: What is the difference between a canary and a pilot?

They're similar ideas. "Canary" usually means a small share of production traffic on a new version. "Pilot" often means a small group of customers or a single location trying something new before a wider launch, sometimes for a longer period.

## 148: What is traffic mirroring?

Traffic mirroring copies live requests to another service version without affecting responses to users. Service meshes (Istio), Envoy, NGINX's `mirror` directive and some cloud load balancers support it. It's how shadow deployments are usually done.

## 149: Why do you need monitoring to use advanced deployment strategies?

Canaries and progressive delivery only work if you can tell whether the new version is better or worse. You need metrics split by version, alerts and dashboards. Without monitoring, a canary is just a slower deploy.

## 150: What makes a deployment process good?

It's automated, repeatable and fast, deploys small changes often, uses a strategy that limits blast radius, verifies health automatically, makes rollback quick and practiced, keeps an audit trail, and lets teams deploy without fear.

# Moderate Questions (151-300)

## 151: How do you pick a deployment strategy for a service?

Look at risk, traffic and constraints. Low-risk internal tools can use rolling updates. User-facing services with enough traffic benefit from canaries with automated analysis. Services that must switch versions all at once (for example because of a protocol change) or need full pre-release testing in production fit blue-green. Risky backend rewrites can start with shadow traffic. Feature flags work on top of any of these.

## 152: How do you compare rolling, blue-green and canary on cost?

Rolling needs only a little extra capacity (`maxSurge`). Blue-green needs about double capacity during the switch. Canary needs a bit extra for canary Pods, plus traffic routing tools and monitoring. Shadow needs extra capacity to handle mirrored traffic and its downstream effects.

## 153: How do you configure Argo Rollouts to shift traffic precisely with NGINX ingress?

```yaml
strategy:
  canary:
    canaryService: api-canary
    stableService: api-stable
    trafficRouting:
      nginx:
        stableIngress: api
    steps:
      - setWeight: 5
      - pause: { duration: 10m }
      - setWeight: 25
      - pause: { duration: 10m }
```

Argo Rollouts creates a canary Ingress with NGINX canary annotations and sets the weight. Without `trafficRouting`, weight is approximated by replica counts.

## 154: Which traffic routers does Argo Rollouts support?

Built in: Istio, NGINX Ingress, AWS ALB, SMI, Ambassador, Traefik and Apache APISIX. Others come through traffic router plugins, like the Gateway API plugin, which works with any Gateway API implementation (Envoy Gateway, Cilium, Kong, Istio and more). Since ingress-nginx is being retired, the Gateway API plugin is a good choice for new setups.

## 155: How does Argo Rollouts use the Gateway API?

With the Gateway API plugin, you point the Rollout at an `HTTPRoute` and Argo Rollouts changes the `backendRefs` weights between the stable and canary Services.

```yaml
trafficRouting:
  plugins:
    argoproj-labs/gatewayAPI:
      httpRoute: api-route
      namespace: default
```

The plugin must be registered in the Argo Rollouts config map.

## 156: What are canaryService and stableService in Argo Rollouts?

They're two Services that Argo Rollouts manages by adding a selector on the Pod template hash. `stableService` always selects stable Pods, and `canaryService` selects canary Pods. Traffic routers use them to split traffic by weight or header.

## 157: How do you write an AnalysisTemplate using Prometheus?

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: error-rate
spec:
  args:
    - name: service
  metrics:
    - name: error-rate
      interval: 1m
      count: 5
      failureLimit: 1
      successCondition: result[0] < 0.01
      provider:
        prometheus:
          address: http://prometheus.monitoring:9090
          query: |
            sum(rate(http_requests_total{service="{{args.service}}",status=~"5.."}[2m]))
            /
            sum(rate(http_requests_total{service="{{args.service}}"}[2m]))
```

It checks the error rate every minute, five times, and fails if more than one check is above 1%.

## 158: How do you attach analysis to a canary rollout?

As a step (inline) or in the background:

```yaml
strategy:
  canary:
    analysis:
      templates:
        - templateName: error-rate
      startingStep: 1
      args:
        - name: service
          value: api-canary
    steps:
      - setWeight: 10
      - pause: { duration: 5m }
      - setWeight: 50
      - analysis:
          templates:
            - templateName: load-test
```

Background analysis runs during the whole rollout from `startingStep`; an inline analysis step blocks until it finishes.

## 159: What is an AnalysisRun?

An AnalysisRun is an instance of an AnalysisTemplate that Argo Rollouts creates during a rollout. It records each measurement and the final result: `Successful`, `Failed`, `Error` or `Inconclusive`. You can check it with `kubectl get analysisrun` to see why a rollout aborted.

## 160: What do failureLimit, consecutiveErrorLimit and inconclusiveLimit mean?

- `failureLimit`: how many failed measurements are allowed before the analysis fails.
- `consecutiveErrorLimit`: how many errors in a row (like Prometheus unreachable) before the analysis errors out (default 4).
- `inconclusiveLimit`: how many inconclusive results are allowed before pausing the rollout for a human.

## 161: What is an inconclusive analysis result?

If a measurement matches neither `successCondition` nor `failureCondition`, it's inconclusive. Too many inconclusive results pause the rollout so a person can decide. This is useful for gray areas where you don't want automatic abort or promotion.

## 162: What analysis providers does Argo Rollouts support?

Prometheus, Datadog, New Relic, Wavefront, CloudWatch, Graphite, InfluxDB, Kayenta, Apache SkyWalking, a generic web (HTTP) provider, Kubernetes Jobs, and plugins for others. The Job provider lets you run any test container as an analysis step.

## 163: How do you use a Kubernetes Job as an analysis?

```yaml
metrics:
  - name: smoke-tests
    provider:
      job:
        spec:
          backoffLimit: 0
          template:
            spec:
              restartPolicy: Never
              containers:
                - name: smoke
                  image: ghcr.io/acme/api-smoke-tests:latest
                  env:
                    - name: BASE_URL
                      value: http://api-canary
```

If the Job succeeds, the measurement passes; if it fails, the analysis fails.

## 164: What is a ClusterAnalysisTemplate?

It's a cluster-wide AnalysisTemplate that Rollouts in any namespace can use, with `clusterScope: true` in the template reference. Platform teams use it to share standard checks like "error rate" and "p99 latency" across all teams.

## 165: What is prePromotionAnalysis and postPromotionAnalysis in blue-green?

`prePromotionAnalysis` runs against the preview (green) version before traffic switches; if it fails, the switch doesn't happen. `postPromotionAnalysis` runs after the switch; if it fails, Argo Rollouts switches traffic back to the old version, as long as it hasn't scaled down yet.

## 166: How do you do header-based routing for canary testing in Argo Rollouts?

With a supported router (like Istio or the Gateway API plugin), use `setHeaderRoute`:

```yaml
steps:
  - setHeaderRoute:
      name: canary-testers
      match:
        - headerName: x-canary
          headerValue:
            exact: "true"
  - pause: {}
  - setWeight: 10
```

Requests with `x-canary: true` go to the canary before any real traffic does. You list the route names under `trafficRouting.managedRoutes`.

## 167: How do you do traffic mirroring with Argo Rollouts?

Use the `setMirrorRoute` step with a supported router like Istio:

```yaml
steps:
  - setMirrorRoute:
      name: mirror-all
      percentage: 100
      match:
        - method:
            exact: GET
  - pause: { duration: 30m }
```

The canary receives a copy of matching requests, and its responses are ignored. Mirroring GET requests only is a common safety choice.

## 168: What is setCanaryScale used for?

It controls how many canary Pods exist, separate from the traffic weight. For example, you can scale the canary to full size before sending it traffic, or keep it small while header routing sends only test traffic.

```yaml
- setCanaryScale:
    replicas: 3
```

## 169: What is dynamicStableScale?

With `dynamicStableScale: true`, Argo Rollouts scales down the stable ReplicaSet as traffic moves to the canary, so you don't run two full-size versions. It saves resources but makes rollback slower since stable Pods must scale back up.

## 170: What is abortScaleDownDelaySeconds?

When a rollout is aborted, this setting controls how long the canary Pods stay before scaling down (default 30 seconds). Keeping them a bit longer can help with debugging.

## 171: How do you migrate a Deployment to an Argo Rollout?

Either convert the Deployment YAML into a Rollout (change `kind` and `apiVersion`, add `strategy`), or use `workloadRef` to point a Rollout at the existing Deployment. With `workloadRef` and `scaleDown: progressively`, the Rollout takes over Pods gradually, and the Deployment is scaled down. This lets you migrate without downtime.

## 172: How do Argo CD and Argo Rollouts work together?

Argo CD syncs the Rollout manifest from Git. When the image changes, Argo Rollouts runs the canary steps. Argo CD shows the Rollout's health (Progressing, Paused, Degraded, Healthy) through built-in health checks, and you can promote or abort from the Argo CD UI using resource actions.

## 173: Why should you revert Git instead of using kubectl undo when using GitOps?

If you roll back in the cluster but Git still says the new version, Argo CD (with auto-sync) will apply the new version again. Reverting the commit in Git keeps Git and the cluster in sync. For Argo Rollouts, an abort stops traffic right away, and then you revert Git to make it permanent.

## 174: How do you notify a team about rollout events?

Argo Rollouts has a notifications engine that sends messages to Slack, email, webhooks and more on events like `on-rollout-aborted`, `on-rollout-completed` and `on-analysis-run-failed`. You configure triggers and templates in a ConfigMap and subscribe Rollouts with annotations.

## 175: How do you handle database migrations with blue-green deploys?

Run backward-compatible migrations before deploying green, so blue keeps working with the new schema. Green uses the new schema. After the switch and a safe period, run cleanup migrations in a later release. Never run a migration that breaks blue while blue might still take traffic or be needed for rollback.

## 176: Walk through renaming a database column with zero downtime.

1. Add the new column (`full_name`) alongside the old (`name`).
2. Deploy code that writes to both and reads from the old.
3. Backfill `full_name` from `name` in batches.
4. Deploy code that reads from the new column (still writing both).
5. Deploy code that stops writing the old column.
6. Drop `name` in a later release.

Each step can roll back without breaking the previous version.

## 177: Why shouldn't a migration and a code change that depends on it be in the same deploy?

If the migration and code ship together and you roll back the code, the schema is still new. If the migration is destructive, the old code breaks. Also, during the rollout, old Pods run against the new schema. Splitting them lets each part be safe on its own.

## 178: How do you run migrations in a Kubernetes deploy pipeline?

Options: a pipeline step that runs a migration container before updating the app, an Argo CD `PreSync` hook Job, a Helm `pre-upgrade` hook, or an Argo Rollouts analysis Job. Make sure only one migration runs at a time (most tools take a lock) and the deploy stops if it fails.

## 179: How do you deploy a change to an API that clients depend on?

Make additive changes (new optional fields, new endpoints) that don't break existing clients. For breaking changes, add a new version (`/v2` or a version header), run both for a while, track usage of the old one, and remove it only when clients have moved. Contract tests help catch accidental breaks.

## 180: How do you handle a breaking change in an event or message format?

Make consumers able to read both the old and new formats first, deploy them, then switch producers to the new format, and later remove old format support. Use a schema registry or versioned message types. Never change producers first, or consumers will fail on messages they can't read.

## 181: How do you deploy services in the right order when they depend on each other?

Ideally you don't need an order: every change is backward compatible, so services can deploy in any order. If an order is needed, deploy the provider of a new capability before its consumers, and remove old capabilities after consumers stop using them. Avoid "lockstep" deploys across services.

## 182: What is the parallel change pattern?

Parallel change is another name for expand and contract applied to code interfaces: add the new interface next to the old one, migrate callers, then remove the old one. It lets you make breaking changes in small, safe steps.

## 183: How do feature flags change the risk of a deploy?

The deploy only ships code that's turned off, so it's low risk. The risky moment moves to turning the flag on, which can be done gradually and reversed in seconds. Rollback becomes a flag flip instead of a redeploy.

## 184: How do you implement a percentage rollout yourself in Node.js?

Hash a stable user ID with the flag name so the same user always gets the same answer, then compare to the percentage:

```js
import { createHash } from "node:crypto";

export function isInRollout(flagName, userId, percent) {
  const hash = createHash("sha256").update(`${flagName}:${userId}`).digest();
  const bucket = hash.readUInt32BE(0) % 10000; // 0..9999
  return bucket < percent * 100;
}

isInRollout("new-checkout", "user-42", 5); // true for about 5% of users
```

Including the flag name means different flags pick different users.

## 185: Why is consistent bucketing important for percentage rollouts?

If users get a random result on every request, they bounce between old and new features, which looks broken and makes metrics noisy. Consistent hashing on a stable ID keeps each user in one group and lets you grow the rollout from 5% to 10% without moving users who were already in.

## 186: How do you test code behind feature flags?

Test both the on and off paths in unit tests, use a test or in-memory provider to set flag values, and run e2e tests with the flag combinations you actually plan to use. Don't try to test every combination of all flags; keep flags few and short-lived.

## 187: How do you manage feature flag lifecycles?

Give every flag an owner, a type (release, experiment, ops, permission) and an expected removal date. Track stale flags (100% on or off for weeks) and open tickets to remove them. Some tools show "stale" flags and code references automatically.

## 188: What is the risk of nesting feature flags?

Nested flags create combinations that are hard to reason about and test, like flag B only making sense when flag A is on. A change to one flag can have surprising effects. Keep flags independent and remove them quickly.

## 189: How do flag services keep latency low?

SDKs download the rules and evaluate flags locally in memory, and get updates through streaming or polling. Evaluation then takes microseconds and doesn't need a network call per check. Client-side (browser) SDKs usually get pre-evaluated results for the current user instead of all rules.

## 190: Why should client-side flag SDKs not get all flag rules?

Rules can contain sensitive data (customer lists, internal user emails, unreleased feature names). Browser code is public, so client SDKs should get only the evaluated values for the current user from a server-side endpoint.

## 191: How do you audit feature flag changes?

Flag services keep an audit log of who changed what and when. Send flag change events to your monitoring tool as annotations, and require approvals for changes in production for sensitive flags. During incidents, check recent flag changes, not just deploys.

## 192: What is a dark launch with feature flags in practice?

Deploy the new code path and call it in the background for a share of requests, but return the old result to users. Compare results and performance. For example, call a new search engine with real queries and log differences, while users still see results from the old engine.

## 193: How do you implement shadow traffic at the application level in Node.js?

Call the new implementation without waiting for it and without letting it affect the response:

```js
app.get("/search", async (req, res) => {
  const result = await oldSearch(req.query.q);
  res.json(result);

  if (await flags.isEnabled("shadow-new-search")) {
    newSearch(req.query.q)
      .then((shadow) => compareAndLog(result, shadow))
      .catch((err) => logger.warn({ err }, "shadow search failed"));
  }
});
```

Shadow calls must never throw into the main path or slow down the response.

## 194: What are the risks of shadow deployments?

Duplicate side effects: a shadowed request might send emails, charge cards or write to the database twice. Extra load on shared dependencies. Data privacy concerns if traffic goes to a new system. Shadow is safest for read-only requests or with side effects stubbed out.

## 195: How do you compare responses in a shadow deployment?

Log or store pairs of responses (or hashes and key fields) from both versions, ignore fields that are expected to differ (timestamps, IDs), and count mismatches by type. Tools like Diffy (from Twitter) used a third instance to filter out noise. Review mismatch samples before trusting the new version.

## 196: How do you do canary releases on AWS ECS?

Options: ECS built-in blue/green deployments with canary or linear traffic shifting (added in 2025), CodeDeploy blue/green with canary configs, or two ECS services behind one ALB listener with weighted target groups that you shift yourself. Add CloudWatch alarms for automatic rollback.

## 197: How do ECS built-in blue/green deployments work?

ECS creates a new set of tasks (green) next to the current ones (blue), registers them in a second target group, optionally runs lifecycle hooks (like a Lambda for tests), then shifts production traffic all at once, linearly or as a canary. Blue stays during a bake time for instant rollback. It removes the need for CodeDeploy for ECS blue/green.

## 198: How do you do canary deployments for Lambda?

Publish a new version, then use an alias with weighted routing to send a small share of invocations to it. SAM makes this easy with `DeploymentPreference`:

```yaml
Resources:
  ApiFunction:
    Type: AWS::Serverless::Function
    Properties:
      Runtime: nodejs24.x
      Handler: index.handler
      AutoPublishAlias: live
      DeploymentPreference:
        Type: Canary10Percent5Minutes
        Alarms:
          - !Ref ApiErrorsAlarm
```

CodeDeploy shifts traffic and rolls back if the alarm fires.

## 199: How do you do blue-green on AWS with an ALB?

Create two target groups (blue and green). Deploy green and register it with the green target group. Test it via a test listener or header rule. Then change the production listener's default action to forward to green (or shift weights gradually). Keep blue registered for a while for rollback.

## 200: How do you do a canary at the CDN or edge?

CDNs like Cloudflare, CloudFront and Fastly can route a percentage of requests or certain users (by cookie or header) to a different origin. For front-ends, you can serve a different build to a share of users with an edge function and set a cookie to keep them on it.

## 201: How do you do a canary for a static front-end?

Keep both builds available, and at the edge decide per user which `index.html` to serve, based on a hashed cookie or user ID. Make the choice sticky with a cookie. Track front-end errors and Web Vitals per build version. Vercel and Netlify have built-in features for this, such as skew protection and rolling releases.

## 202: What is skew protection in front-end deploys?

Skew protection makes sure a user's browser keeps talking to the same deployment version (assets and server functions) it loaded, even after a new deploy. Vercel does this by pinning requests to a deployment ID. It avoids errors when old client code calls new server code with different contracts.

## 203: How do you handle long-lived WebSocket connections during a rolling deploy?

Old Pods should send a close message telling clients to reconnect, wait a short time, then exit. Clients reconnect with jitter to new Pods. Increase `terminationGracePeriodSeconds` for these services, and keep connection state in shared storage so reconnecting doesn't lose data.

## 204: How do you avoid dropped requests when Kubernetes removes a Pod?

Add a `preStop` hook that sleeps a few seconds so load balancers and kube-proxy stop routing to the Pod, then handle SIGTERM by closing the server gracefully. Set `terminationGracePeriodSeconds` longer than the sleep plus the longest request. On AWS, match the ALB deregistration delay.

## 205: How do you make a Node.js server shut down gracefully for deploys?

```js
import http from "node:http";

const server = http.createServer(app);
server.listen(3000);

let shuttingDown = false;
app.get("/ready", (req, res) => res.sendStatus(shuttingDown ? 503 : 200));

process.on("SIGTERM", () => {
  shuttingDown = true;
  setTimeout(() => {
    server.close(() => process.exit(0));
    server.closeIdleConnections();
    setTimeout(() => process.exit(1), 20_000).unref();
  }, 5_000);
});
```

It fails readiness first, waits for routing to update, stops accepting connections, and forces exit if requests hang.

## 206: Why should the container run node directly instead of npm start?

`npm start` makes npm the main process, and npm doesn't always pass SIGTERM to Node. The app then doesn't shut down gracefully and gets killed after the grace period, dropping requests during every deploy. Use `CMD ["node", "server.js"]` or an init like `tini`.

## 207: How do readiness probes affect rollout speed and safety?

A rolling update only continues when new Pods are ready. Strict readiness (checking that the app is fully started and warmed) makes rollouts safer but slower. Loose readiness (always 200) makes them fast but risky, since traffic can hit Pods that aren't really ready.

## 208: What is a startup probe and how does it help deploys?

A startup probe gives slow-starting apps time to start before liveness checks begin. Without it, liveness can kill a Pod that's still starting, causing crash loops during deploys. Readiness still controls traffic.

## 209: How do you make sure a deploy actually finished everywhere?

Check that the rollout reports complete, all Pods run the new image digest, and version metrics or a `/version` endpoint show the new version across instances. GitOps tools show sync and health status. In CI, wait with `kubectl rollout status` or `kubectl argo rollouts status`.

## 210: How do you expose the running version from a Node.js app?

```js
app.get("/version", (req, res) => {
  res.json({
    version: process.env.APP_VERSION,
    commit: process.env.GIT_SHA,
    builtAt: process.env.BUILD_TIME,
  });
});
```

Set these env vars at build time in the Dockerfile or deploy manifest. Also add the version as a resource attribute on telemetry.

## 211: How do you roll back a Helm-based deploy safely?

`helm rollback <release> <revision>` re-applies old manifests. Check that the old version works with the current database schema and external state. If you use GitOps, revert the values change in Git instead. Remember Helm hooks may run again during rollback.

## 212: How do you roll back when using Terraform for app deploys?

Revert the change in Git and apply again, or apply with the previous version variable. For things like ECS task definitions, you can also point the service back to the previous task definition revision quickly. Terraform rollbacks can be slow, so for apps a dedicated deploy tool is often better.

## 213: What can't be rolled back by redeploying old code?

Data changes (deleted or transformed data, dropped columns), messages already sent to queues or other services, emails or notifications sent to users, external API calls (payments), cache entries in a new format, and changes to third-party systems. Plan these carefully and make them reversible or additive.

## 214: How do you handle a cache format change during deploys?

Version cache keys (`user:v2:42`) so new code reads and writes new keys while old code keeps using old keys. Both versions can run safely. Old keys expire on their own. Don't change the value format under the same key, or old and new versions will read each other's data and fail.

## 215: How do you choose canary step sizes and durations?

Start small (1-5%) to catch obvious problems with little impact, then grow faster (25%, 50%, 100%) once confidence builds. Durations depend on traffic: each step needs enough requests for meaningful metrics. Low-traffic services need longer steps or synthetic traffic. Add longer bake time before 100% to catch slow issues.

## 216: How do you decide canary analysis thresholds?

Base them on SLOs and normal variation: for example, fail if the canary error rate is above the SLO threshold, or more than X% worse than stable. Look at historical data to see normal noise. Thresholds too strict cause false aborts; too loose miss regressions. Review aborts and misses and tune.

## 217: Why compare canary to stable instead of using fixed thresholds?

Fixed thresholds can fail during an unrelated outage (both versions are bad) or pass a regression that's still under the threshold. Comparing canary to stable during the same window cancels out shared conditions like traffic spikes or dependency issues, and finds real differences between versions.

## 218: How do you write a canary vs stable comparison query in Prometheus?

```promql
(
  sum(rate(http_requests_total{rollouts_pod_template_hash="{{args.canary-hash}}",status=~"5.."}[5m]))
  /
  sum(rate(http_requests_total{rollouts_pod_template_hash="{{args.canary-hash}}"}[5m]))
)
-
(
  sum(rate(http_requests_total{rollouts_pod_template_hash="{{args.stable-hash}}",status=~"5.."}[5m]))
  /
  sum(rate(http_requests_total{rollouts_pod_template_hash="{{args.stable-hash}}"}[5m]))
)
```

Argo Rollouts can pass the canary and stable pod template hashes as args using `valueFrom.podTemplateHashValue: Latest` or `Stable`. The success condition might be `result[0] < 0.005`.

## 219: How do you pass the canary and stable hashes into analysis args?

```yaml
analysis:
  templates:
    - templateName: compare-error-rate
  args:
    - name: canary-hash
      valueFrom:
        podTemplateHashValue: Latest
    - name: stable-hash
      valueFrom:
        podTemplateHashValue: Stable
```

Your metrics need a label with the pod template hash, which you can add from the Pod label via relabeling.

## 220: How do you handle low-traffic services in canary analysis?

Use longer steps, require a minimum request count before judging (`successCondition` that also checks volume), add synthetic traffic during the canary, compare over longer windows, or use blue-green with automated tests instead. Statistical tests on tiny samples give random results.

## 221: What is the risk of a canary being "too small to fail"?

With 1% traffic and a low-traffic service, the canary may get so few requests that a 50% error rate looks like a handful of errors and doesn't trip thresholds based on rates with noisy data, or it trips them randomly. Make sure each step has enough samples for the decision you're making.

## 222: How do you handle canaries for background workers and queue consumers?

There's no request routing for consumers. Options: run a small number of canary consumers on the same queue (they take a share of messages based on count), use a separate canary queue that gets a share of messages, or use feature flags inside the worker. Watch per-version processing errors, duration and dead-letter counts.

## 223: How do you canary a cron job or batch job?

Run the new version on a subset of data or tenants first, or run it in parallel in dry-run mode and compare outputs. Since a batch job runs rarely, a canary may mean "run for one tenant today, all tenants tomorrow". Feature flags by tenant are useful here.

## 224: How do you canary configuration changes?

Treat config like code: version it, validate it, and roll it out to a small share of instances, regions or users first, with health checks before going wider. Systems like AWS AppConfig support deployment strategies (linear, exponential) with automatic rollback on alarms for config.

## 225: What is AWS AppConfig?

AppConfig is an AWS service for managing app configuration and feature flags. It validates config with JSON Schema or a Lambda, deploys it gradually with strategies like `Linear50PercentEvery30Seconds`, and rolls back if CloudWatch alarms fire. Apps fetch config through an agent or SDK with caching.

## 226: How do you roll out a change across multiple regions?

Deploy to one region first (often the smallest or a canary region), bake and check health, then deploy to more regions in waves. Never deploy everywhere at once. Automate the waves and stop automatically on alarms. Keep the ability to roll back each region independently.

## 227: How do you roll out a change to a multi-tenant SaaS?

Use tenant-based rings: internal tenants first, then a few friendly customers, then small tenants, then large ones, often with feature flags by tenant. Big or sensitive customers may get changes last or on a schedule. Watch per-tenant errors.

## 228: How do you decide between feature flags and canary deploys?

Use canary deploys to reduce risk from the whole new build (dependency upgrades, runtime changes, infrastructure). Use feature flags to control specific features, target users, and turn features off without a deploy. Mature teams use both: canary the deploy, then flag the feature.

## 229: Can feature flags replace blue-green or canary deploys?

Not fully. Flags only protect code paths you wrapped. Changes like a new Node.js version, a library upgrade, a memory leak or a startup bug affect everything and can't be flagged. You still need a safe way to roll out the build itself.

## 230: How do you deploy a Node.js runtime upgrade safely?

Update the base image in a branch, run the full test suite, check for deprecations and native module rebuilds, then deploy with a canary and watch memory, CPU, GC, event loop delay and error rates closely for longer than usual. Roll out service by service, not all at once.

## 231: How do you deploy a dependency upgrade with a big change in behavior?

Read the changelog, add tests around the behavior you depend on, deploy with a canary and longer bake time, and keep the previous version easy to restore. For libraries used in a specific feature, you can sometimes run both versions behind a flag.

## 232: How do you handle secrets rotation during deployments?

Support two valid secrets at once: add the new secret, deploy apps that can use it (or that read it dynamically), then remove the old secret. Don't rotate a secret and deploy code that requires it in one step, or a rollback would leave the app with the wrong secret.

## 233: How do you deploy infrastructure changes with less risk?

Use IaC with plans reviewed in pull requests, apply to non-prod first, split big changes into small ones, avoid changes that replace resources unexpectedly, and use blue-green for infrastructure too (create the new resource, switch, remove the old). Have a rollback plan for each step.

## 234: What is a blue-green deployment for infrastructure?

Instead of changing a resource in place (like upgrading a database or cluster), you build a new one next to it, test it, switch traffic or data to it, and keep the old one for rollback. Examples: a new Kubernetes cluster instead of an in-place upgrade, or RDS Blue/Green Deployments for database engine upgrades.

## 235: How do RDS Blue/Green Deployments work?

RDS creates a green copy of the database that stays in sync with the blue one through logical replication. You make changes on green (engine upgrade, parameter changes, schema changes that are replication-compatible), test it, then switch over. RDS renames endpoints so apps connect to green, usually with about a minute of downtime or less.

## 236: How do you upgrade a Kubernetes cluster using blue-green?

Create a new cluster with the new version from IaC, deploy all apps to it through GitOps, test it, then shift traffic gradually with DNS weights or a global load balancer. Keep the old cluster until the new one is stable. This avoids risky in-place upgrades and gives an easy rollback.

## 237: How do you roll back a bad Kubernetes cluster upgrade?

You can't downgrade the control plane in most managed services. That's why upgrades should be tested first and why blue-green clusters are attractive. For node pools, you can roll back by creating new nodes with the old version and draining the new ones, if the control plane supports it.

## 238: What are GitOps promotion strategies across environments?

- Folder per environment in one repo, with a PR that updates the next folder.
- Automated promotion tools (Kargo, Argo CD Image Updater, Flux image automation) with gates.
- Environment branches (generally discouraged because merges get messy).

Promotion should move a tested artifact, not rebuild it.

## 239: What is Kargo?

Kargo is an open-source tool from Akuity (the team behind Argo) for promoting changes through environments with GitOps. It tracks "freight" (image tags, chart versions, Git commits), defines stages (dev, staging, prod), and promotes freight with verification steps, working with Argo CD to apply it.

## 240: How do you verify a deployment in staging before production automatically?

Run automated tests against staging after deploy (smoke, e2e, contract tests), compare key metrics with the previous version, and only allow promotion if they pass. Tools like Kargo, Argo Rollouts analysis and pipeline gates can enforce this.

## 241: How do you handle environment-specific feature flags?

Most flag services have environments, with separate rules for dev, staging and production. Turn features on in lower environments first. Keep flag definitions in sync across environments so a flag isn't missing in production.

## 242: How do you design a rollback runbook?

Include: how to recognize a bad deploy, the exact rollback command or button for each deploy method (Argo abort, Git revert, Helm rollback, flag off), what can't be rolled back, how to verify the rollback worked, who to notify, and when to roll forward instead. Practice it during calm times.

## 243: How do you practice rollbacks?

Do rollback drills in staging regularly, and sometimes in production during low traffic with a harmless change. Make rollback part of the normal deploy tool so it's used often. Measure how long it takes. A rollback you never practice may fail when you need it.

## 244: What is a "known good" version?

It's the last version that ran in production without problems for a reasonable time. Rollbacks go to the known good version, not just the previous build, which may also have problems. Deploy tools should make it easy to find.

## 245: How do you decide whether to roll back or roll forward?

Roll back if users are affected and the old version is known good and compatible with current data. Roll forward if rollback isn't possible (one-way migrations), the fix is tiny and obvious, or the old version has its own serious problems. When in doubt, roll back.

## 246: How do you handle a failed migration during deployment?

Stop the deploy so the new code doesn't go out. Check whether the migration partially applied (many databases support transactional DDL, MySQL mostly doesn't). Fix forward with a new migration or restore manually as needed. Design migrations to be small and safe to retry.

## 247: How do you make migrations safe to retry?

Write idempotent migrations (`CREATE TABLE IF NOT EXISTS`, `ADD COLUMN IF NOT EXISTS` where supported), wrap in transactions where possible, and track applied migrations in a table. For data migrations, process in batches with checkpoints.

## 248: How do you avoid table locks during migrations in Postgres?

Add columns without volatile defaults, create indexes with `CREATE INDEX CONCURRENTLY`, add constraints as `NOT VALID` and validate later, set `lock_timeout` so a migration fails fast instead of blocking traffic, and backfill in batches. Tools like pgroll help with zero-downtime schema changes.

```sql
SET lock_timeout = '5s';
CREATE INDEX CONCURRENTLY idx_orders_user ON orders (user_id);
ALTER TABLE orders ADD CONSTRAINT orders_user_fk
  FOREIGN KEY (user_id) REFERENCES users (id) NOT VALID;
ALTER TABLE orders VALIDATE CONSTRAINT orders_user_fk;
```

## 249: What is pgroll?

pgroll is an open-source tool from Xata for zero-downtime, reversible schema changes in Postgres. It applies expand and contract automatically: it keeps both the old and new schema versions available through views during a migration, so old and new app versions can run at the same time, and you can roll back until you complete the migration.

## 250: How do you handle a deploy that requires downtime?

Avoid it if possible with expand and contract. If not, schedule a maintenance window at low traffic, tell users in advance, show a maintenance page, have a tested plan and rollback, and keep it as short as possible. Use the window for just that change.

## 251: How do you show a maintenance page during a deploy?

At the load balancer, CDN or ingress, route traffic to a static maintenance page (often with HTTP 503 and `Retry-After`). Many CDNs and load balancers can switch this with a rule. Allow internal IPs or a header to bypass it for testing.

## 252: How does Vercel or Netlify handle deploys and rollbacks?

Each deploy is an immutable build with its own URL. Promoting a deploy to production updates which build the production domain points to, which is instant. Rollback means pointing the domain back to an earlier build. Preview deploys exist for every branch or pull request.

## 253: How do you do blue-green for serverless functions?

Publish a new version, test it with a separate alias or URL, then point the production alias to it. Lambda aliases, Cloud Run revisions with traffic splitting, and Azure Functions slots all support this. Rollback is pointing back to the old version.

## 254: How do you do a canary with Google Cloud Run?

Cloud Run keeps revisions and lets you split traffic between them:

```bash
gcloud run deploy api --image=$IMAGE --no-traffic --tag=canary
gcloud run services update-traffic api --to-tags=canary=10
gcloud run services update-traffic api --to-latest
```

`--no-traffic` deploys without sending traffic, and a tag gives the revision its own URL for testing.

## 255: How do you handle sticky routing for users in a canary?

Use a cookie or a hashed user ID to decide which version a user gets, so they stay on one version. Istio, NGINX and many CDNs support cookie-based routing. Argo Rollouts' weight-based routing is per-request, so if stickiness matters, combine it with header or cookie routes or use feature flags.

## 256: What problems happen when users switch between versions mid-session?

The UI may change between clicks, new client code may call endpoints that the old server doesn't support (or the reverse), and session data formats may differ. This shows up as random errors only during rollouts. Stickiness, backward-compatible APIs and skew protection help.

## 257: How do you measure the success of a deployment strategy?

Track change failure rate, failed deployment recovery time, how many bad deploys were caught by canaries vs reached all users, user-facing errors during deploys, deploy duration and deploy frequency. Review incidents caused by deploys to find gaps.

## 258: How do you deploy a monolith with a canary?

Run canary instances of the new monolith version behind the same load balancer with weighted routing. Since a monolith touches everything, watch broad metrics and many endpoints. Make sure database migrations are compatible since both versions share the database. Canaries work fine for monoliths.

## 259: How do you coordinate deploys across many microservices for one feature?

Avoid coordinated deploys. Ship each service's part independently and behind a flag, in a compatible way (provider first, then consumers). When all parts are deployed, turn on the flag. This turns a risky "big bang" release into many small deploys and one flag flip.

## 260: How do you handle a canary that only fails for certain users?

Aggregate metrics may look fine while a segment (one region, browser or plan) is broken. Add key dimensions to canary metrics or analysis (by region or client type), use error tracking split by version, and watch business metrics. Feature flag targeting can help limit exposure to segments you're less sure about.

## 261: What is an experiment in Argo Rollouts?

An `Experiment` runs one or more ReplicaSets (like baseline and canary) for a limited time, with optional analysis, and then cleans them up. Inside a canary rollout, an experiment step can start a baseline and canary at the same size for a fair comparison, similar to Kayenta-style analysis.

## 262: How do you run a baseline vs canary experiment in a Rollout?

```yaml
steps:
  - experiment:
      duration: 15m
      templates:
        - name: baseline
          specRef: stable
        - name: canary
          specRef: canary
      analyses:
        - name: compare
          templateName: baseline-vs-canary
```

Both versions start fresh with the same number of Pods, so differences come from the code, not from uptime or warm caches.

## 263: How do you use the web provider in an AnalysisTemplate?

The web provider calls an HTTP endpoint and checks a JSON field:

```yaml
metrics:
  - name: checkout-health
    successCondition: result.healthy == true
    provider:
      web:
        url: "https://internal.acme.com/checks/checkout?version={{args.version}}"
        jsonPath: "{$}"
        timeoutSeconds: 10
```

It lets you plug in any custom check service.

## 264: How do you protect against false aborts caused by monitoring outages?

Use `consecutiveErrorLimit` so a few failed queries don't abort the rollout, separate "error" (couldn't measure) from "failure" (measured bad), and alert on analysis errors. Some teams set the rollout to pause (inconclusive) rather than abort when data is missing.

## 265: What is the difference between abort and rollback in Argo Rollouts?

Abort stops the current rollout and sends traffic back to the stable version, but the spec still says the new version. `kubectl argo rollouts undo` changes the spec back to a previous revision, which then rolls out (often quickly since it's the stable ReplicaSet). With GitOps, you revert in Git.

## 266: How do you skip analysis or steps in an emergency?

`kubectl argo rollouts promote --full api` skips remaining steps and analysis and goes to 100%. It's for emergencies, like an urgent fix where canary steps would take too long. Use it carefully and log why.

## 267: How do you make a hotfix go out fast but still safely?

Use the same pipeline with a smaller, faster canary profile (shorter bake times) instead of skipping everything. Keep tests and automated analysis. The fix should be small. Fast and safe isn't a contradiction if the pipeline is quick to begin with.

## 268: How do you handle deploys during an ongoing incident?

Generally freeze unrelated deploys so they don't confuse the investigation. Only deploy fixes or rollbacks approved by the incident commander. Deploy locks in tools help enforce this.

## 269: What is a deploy queue and why use one?

A deploy queue makes deploys to a service or environment run one at a time in order. It prevents two deploys overlapping and makes it clear which change caused a problem. Tools like Argo CD sync waves, pipelines with concurrency groups, or merge queues help.

## 270: How do you prevent concurrent deploys in GitHub Actions?

Use `concurrency`:

```yaml
concurrency:
  group: deploy-production
  cancel-in-progress: false
```

Only one job in the group runs at a time; others wait. Set `cancel-in-progress: false` for deploys so a running deploy isn't cancelled halfway.

## 271: How do you design deploy pipelines for many services consistently?

Use reusable workflows or templates with a standard strategy (canary with standard analysis), parameterized per service. Platform teams maintain the template, and services opt into variations. This gives consistent safety and less copy-paste.

## 272: What is a deploy "train" in microservices, and why avoid it?

Some teams batch many services into one coordinated release. This brings back the risks of big releases: many changes at once, hard debugging, and coordination overhead. Independent deploys with compatibility are usually better.

## 273: How do you handle client-side caching (browser, CDN) during deploys?

Use content-hashed filenames for static assets with long cache times, and short cache or `no-cache` for HTML so users get the new HTML quickly. Purge the CDN for HTML on deploy if needed. Keep old hashed assets available for a while.

## 274: How do you deploy a service worker update safely?

New service workers install but wait until old tabs close unless you call `skipWaiting()`. Forcing activation can break pages loaded with old assets. Common approach: show a "new version available, reload" prompt. Keep old cached assets until the new worker takes over.

## 275: How do you deploy GraphQL schema changes safely?

Only add fields and types, mark old ones with `@deprecated`, track field usage, and remove fields only when no clients use them. Schema registries (like Apollo GraphOS or GraphQL Hive) check changes against real client operations and block breaking changes in CI.

## 276: How do you deploy a gRPC or protobuf API change?

Protobuf is designed for compatibility: add new fields with new numbers, never reuse or change field numbers, and don't change field types. Old clients ignore unknown fields. Tools like `buf breaking` check for breaking changes in CI.

## 277: What is a deployment SLO?

Some teams set SLOs for the deploy process itself, like "95% of deploys finish within 30 minutes" or "change failure rate under 10%". It treats the delivery pipeline as a product with reliability targets.

## 278: How do you measure the impact of a deploy on users?

Compare user-facing metrics (error rate, latency, Web Vitals, conversion) for users on the new version vs the old one during the rollout, and before vs after for the full release. Version labels on metrics and RUM data make this possible.

## 279: How do you handle a canary that's healthy technically but hurts business metrics?

Include business metrics (checkout success, signups, revenue per session) in canary analysis or monitor them during rollout. A version can be fast and error-free but have a bug that hides the buy button. These metrics are noisier, so they need longer windows or experiments.

## 280: What is the relationship between progressive delivery and experimentation platforms?

Both expose groups of users to different variants and measure outcomes. Progressive delivery focuses on safety (is it healthy?), with automatic rollback. Experimentation focuses on product impact (is it better?), with statistical analysis. Tools like LaunchDarkly, Statsig and GrowthBook combine flags with experimentation.

## 281: How do you protect the database from a canary with a bad query?

A canary's bad query can slow the shared database and affect everyone. Watch database metrics during canaries, set statement timeouts in the app, use connection limits per version, and keep the canary small at first. Query review and testing with production-like data reduce the risk.

## 282: How do you deploy a change to a shared library used by many services?

Publish a new version, then upgrade services one at a time through their own pipelines and canaries, often with Renovate pull requests. Don't force all services to upgrade at once. For critical security fixes, prioritize but still roll out service by service.

## 283: How do you handle deploys for apps with on-premises customers?

You can't push updates to their servers directly. Offer versioned releases with clear upgrade notes, support several versions at once, provide automated upgrade tools with backups and rollback, and use update channels (stable, beta). Some products use agents that pull updates with customer approval.

## 284: How do you deploy to edge locations or IoT devices?

Use staged rollouts by device group, signed update packages, A/B partitions so a failed update can boot the previous version, health checks after update, and automatic rollback. Bandwidth and offline devices mean rollouts take longer.

## 285: What is an A/B partition update?

The device has two system partitions. The update is written to the inactive one while the device runs from the active one. On reboot it switches; if the new partition fails health checks, it boots back to the old one. Android and many embedded systems use this. It's blue-green for devices.

## 286: How do you deploy Kubernetes operators or CRD changes safely?

CRD changes affect all custom resources in the cluster. Add new fields as optional, use CRD versioning with conversion webhooks for breaking changes, deploy to non-prod clusters first, and roll out operator upgrades cluster by cluster. Never remove a CRD without care: deleting it deletes all its resources.

## 287: How do you use Argo CD sync waves for deployment ordering?

Annotate resources with `argocd.argoproj.io/sync-wave: "-1"` (and other numbers). Argo CD applies lower waves first and waits for them to be healthy. For example, a migration Job in wave -1, then the app in wave 0, then a smoke test hook after. It gives ordering within one app.

## 288: What are Argo CD sync hooks?

Hooks are resources with the annotation `argocd.argoproj.io/hook` set to `PreSync`, `Sync`, `PostSync`, `SyncFail` or `Skip`. They run at those points of a sync, often as Jobs for migrations, tests or notifications. Hook delete policies clean them up.

## 289: How do you run smoke tests after an Argo CD sync?

Add a `PostSync` hook Job that runs smoke tests against the service. If it fails, the sync is marked as failed, and you can notify or trigger a rollback. With Argo Rollouts, analysis steps are usually a better place for this since they can abort the rollout.

## 290: What is the difference between Argo CD auto-sync and manual sync for production?

Auto-sync applies changes as soon as they're in Git, giving true continuous deployment. Manual sync requires someone to click sync, adding a gate. Many teams use auto-sync everywhere and put the gate in the pull request review and in progressive delivery steps.

## 291: How do you handle rollbacks with Argo CD auto-sync enabled?

Revert the commit in Git and let auto-sync apply it. Argo CD's built-in "rollback" to an old revision requires turning off auto-sync first, because otherwise it would sync back to Git's latest. In an emergency, abort the Rollout first for instant traffic recovery, then revert Git.

## 292: How do you structure a deployment config repo for multiple services and environments?

```
apps/
  api/
    base/
    overlays/
      staging/
      production/
  web/
    base/
    overlays/
      staging/
      production/
```

CI updates the image tag in `overlays/staging`; promotion copies it to `overlays/production` through a pull request. ApplicationSets can create Argo CD apps from these folders automatically.

## 293: How do you keep deploys fast while adding more safety steps?

Make each step efficient: fast builds with caching, parallel tests, quick image pulls, automated analysis instead of waiting for humans, and short bake times for low-risk changes. Use risk-based policies: config changes and big upgrades get longer canaries; small changes go faster.

## 294: What is risk-based deployment?

Adjust the rollout strategy to the change's risk. A docs or copy change can deploy quickly; a database driver upgrade gets a long canary with extra analysis. Risk can be judged from files changed, labels on the pull request or past incident data.

## 295: How do you handle deploys for services with very spiky traffic?

Avoid deploying during peaks, make sure new Pods have warm-up time, keep enough capacity during the rollout (`maxUnavailable: 0`, extra surge), and make autoscaling aware of rollouts. Canary analysis during spikes can be noisy, so compare canary and stable rather than fixed thresholds.

## 296: How do you deploy safely on Fridays or before holidays?

The better long-term answer is to make deploys so safe that the day doesn't matter: small changes, canaries, automated rollback and on-call coverage. In practice, many teams avoid risky changes before long weekends when few people can respond.

## 297: How do you handle deploys that change resource requirements?

If the new version needs more memory or CPU, update requests and limits in the same change and make sure the cluster has room. Canaries help catch OOM kills or throttling. Watch for the cluster autoscaler needing time to add nodes during the rollout.

## 298: How do you avoid a rollout getting stuck?

Set readiness and startup probes correctly, use `progressDeadlineSeconds` and alerting on stuck rollouts, make sure new Pods can be scheduled (resources, quotas, PDBs), and handle image pull errors. In Argo Rollouts, set analysis timeouts and watch for paused rollouts nobody promoted.

## 299: How do you handle PodDisruptionBudgets during deploys?

PDBs limit voluntary evictions (like node drains), not rolling updates, which are controlled by `maxUnavailable`. But a strict PDB plus a drain during a rollout can block node maintenance. Set PDBs that allow at least one Pod to be disrupted, and match them with replica counts.

## 300: What is the role of chaos testing in validating deployment strategies?

Chaos tests can check that rollbacks and aborts actually work: deploy a deliberately broken version in staging and verify the canary analysis catches it and rolls back. Inject failures during a rollout to see how the strategy reacts. It proves the safety net works before you need it.

# Advanced Questions (301-450)

## 301: How does Argo Rollouts manage ReplicaSets during a canary?

The controller creates a new ReplicaSet for the canary Pod template and keeps the stable ReplicaSet. At each `setWeight` step it scales the canary ReplicaSet (and with traffic routing, updates the router weights). Services get a `rollouts-pod-template-hash` selector so `stableService` and `canaryService` point to the right ReplicaSet. When all steps pass, the canary becomes stable and the old ReplicaSet is scaled down after a delay.

## 302: Why does Argo Rollouts scale the canary before shifting traffic with traffic routing?

Argo Rollouts makes sure enough canary Pods are ready to handle the target weight before changing the router weights. Otherwise, a weight of 50% could send half of all traffic to one canary Pod. With `setCanaryScale` you can control this further, for example matching canary replicas to the weight or to full size.

## 303: What happens to Argo Rollouts if the controller is down during a rollout?

The current state stays: Pods keep running and router weights stay as last set, so traffic is unaffected. The rollout just doesn't progress or react to analysis until the controller comes back, at which point it reconciles from the stored status. This is why a controller outage is a delivery problem, not a production outage. Run it with leader election and multiple replicas for availability.

## 304: How do you design an automated canary analysis that is statistically sound?

Compare canary and baseline (started at the same time, same size), use enough samples per step, use tests suited to the data (like Mann-Whitney U for latency distributions, as Kayenta does), define acceptable differences based on SLOs, and correct for checking many metrics at once (otherwise one will fail by chance). Combine strict checks for critical metrics with looser checks for secondary ones.

## 305: Why can fixed-duration canary steps be misleading?

Traffic changes during the day, so 10 minutes at 3 AM gives far fewer samples than 10 minutes at noon. A rule like "wait 10 minutes" may judge on almost no data at night. Better: wait until a minimum number of requests or a minimum time, whichever is later, or make analysis queries check request volume.

## 306: How do you handle seasonality and time-of-day effects in canary analysis?

Compare canary and stable over the same window instead of comparing to yesterday or a fixed threshold. Both versions see the same traffic pattern, so time effects cancel out. For longer bakes, check that the canary was exposed to peak traffic and important daily jobs before full rollout.

## 307: What is the multiple comparisons problem in canary analysis?

If you check 20 metrics, each with a 5% chance of a false alarm, there's about a 64% chance at least one fails by random chance. This causes false aborts. Fix it by checking fewer, more meaningful metrics, using stricter per-metric thresholds, or weighting metrics and using an overall score like Kayenta does.

## 308: How do you design progressive delivery for a system with thousands of services?

Standardize: a shared Rollout template or library, cluster-wide AnalysisTemplates for common SLO checks, standard metric labels for version and pod hash, risk-based step profiles, notification defaults, and platform dashboards for rollout health. Let teams add service-specific analysis. Track aborts, false aborts and escaped regressions to tune the defaults.

## 309: How do large cloud providers roll out changes safely?

They use waves: deploy to one box or cell, then one availability zone, then one region, then more regions in growing batches, with bake time and automatic health checks between waves, and never to multiple AZs or regions in the same wave at first. Rollback is automatic on alarms. AWS describes this in its Builders' Library articles on safe deployments.

## 310: What is a one-box deployment?

A one-box deployment sends the new version to a single host (or Pod) in production first, getting a tiny slice of real traffic. It catches problems that only appear in production with almost no impact. It's the first wave in many large-scale deploy pipelines.

## 311: How do you design deploys for a cell-based architecture?

Each cell is an independent copy of the stack serving a subset of customers. Deploy to a canary cell first (often one with internal or low-risk customers), then to a small number of cells, then the rest in waves. Each cell can roll back independently. Problems are contained to one cell, so blast radius is small by design.

## 312: How do you avoid correlated failures across regions during deploys?

Never deploy to all regions at once, separate regions into waves with bake time, make each region's deploy independent (separate pipelines or stages), and be careful with global resources (DNS, global config, IAM) that affect all regions at once. Global config changes should also go through staged rollouts.

## 313: Why are global configuration changes so dangerous?

They take effect everywhere at once and often skip the staged rollout that code gets. Many large outages (CDNs, cloud providers, security vendors) came from one bad config or data file pushed globally. Treat config and data files like code: validation, canary, staged rollout and automatic rollback.

## 314: How would you design a safe global config push system?

Version every config, validate it with schemas and tests, deploy to a canary group first, roll out in waves (by region or cell) with health checks, monitor for errors that correlate with the new config version, and roll back automatically. Clients should keep the last known good config and reject configs that fail validation instead of crashing.

## 315: What lessons do big outages teach about deployment safety?

Common themes: a change (often config or data, not code) was pushed widely too fast, validation didn't catch a malformed input, the system crashed on bad input instead of failing safe, rollback was slow because tools depended on the broken system, and monitoring didn't separate the new version's errors. The fixes are staged rollouts for everything, fail-safe parsing, and independent rollback paths.

## 316: How do you make software fail safe on bad configuration?

Validate config at load time, and if invalid, keep running with the previous valid config and alert, instead of crashing. Use default values for missing fields. Limit the size and number of entries. Test config parsing with fuzzing. Crash loops on bad config across a fleet turn a small mistake into a global outage.

## 317: How do you handle a deploy that is backward compatible but not forward compatible?

Backward compatible means the new version handles old data; forward compatible means the old version handles new data. If the new version writes data the old version can't read, rollback breaks. Fix by making the old version tolerant first (deploy a version that ignores unknown fields), then deploy the new writer. This is a "two-phase" deploy.

## 318: What is a two-phase deploy for data format changes?

Phase 1: deploy a version that can read both the old and new formats but still writes the old one. Phase 2: once phase 1 is everywhere and stable, deploy a version that writes the new format. Rollback from phase 2 to phase 1 is safe because phase 1 reads the new format. Later, remove old format reading.

## 319: How do you roll back a release that already wrote new-format data?

If the previous version can read the new format (because of a two-phase deploy), just roll back. If not, you need to roll forward with a fix, or run a data migration that converts new-format data back, or roll back to a version that was built to read both. This is why two-phase deploys matter.

## 320: How do you design deploys with event sourcing or long-lived messages?

Events live forever, so every version of the code must be able to read every event version that exists. Use event versioning with upcasters that convert old events to the current shape when read. New event types must be understood by consumers before producers emit them. Rollback means older code must tolerate events it doesn't know, at least by ignoring them safely.

## 321: How do you handle queued messages during a rollback?

Messages produced by the new version may sit in queues after rollback. If the old consumer can't handle them, they fail or go to a dead-letter queue. Plan for it: consumers ignore unknown versions safely, or you keep a new-version consumer running for a while to drain new-format messages, or you have a tool to replay DLQ messages after a fix.

## 322: How do you deploy a database engine major version upgrade with minimal risk?

Test the app against the new version in staging with production-like data, check extension and query plan changes, then use a blue-green approach (RDS Blue/Green, logical replication to a new cluster) so you can switch over with short downtime and switch back if needed. Run read traffic against the new version first if possible, and watch query latency after the switch.

## 323: How do you switch back after a database blue-green switchover?

It depends on replication direction. Many tools replicate only blue → green before the switch; after switchover, writes go to green and blue falls behind. To keep rollback possible, set up reverse replication (green → blue) after the switch, or accept that rollback means data loss for writes after the switch. Decide this before you start.

## 324: How do you migrate data between two databases with zero downtime?

1. Set up replication or change data capture (CDC) from the old to the new database.
2. Backfill historical data.
3. Dual-write or keep CDC running and verify data matches (checksums, sampled comparisons).
4. Shift reads to the new database gradually behind a flag.
5. Shift writes, with the old database still receiving changes for rollback.
6. Stop the old database after a safe period.

## 325: What are the risks of dual writes and how do you reduce them?

Writing to two systems from the app can leave them inconsistent if one write fails or the app crashes between them. Use CDC from one source of truth instead, or the outbox pattern, and run reconciliation jobs that detect and fix differences. Dual writes are fine as a temporary migration step only with verification.

## 326: How do you use shadow reads to validate a new database or service?

Read from both old and new systems for a share of requests, return the old result to users, and compare. Log mismatches with enough context to debug. Once the mismatch rate is near zero (and explained), switch reads to the new system. GitHub's Scientist library popularized this "experiment" pattern.

## 327: How would you implement a Scientist-style experiment in Node.js?

```js
export async function experiment({
  name,
  control,
  candidate,
  compare = isDeepStrictEqual,
}) {
  const controlPromise = control();
  const candidatePromise = (async () => candidate())();

  const controlResult = await controlPromise;

  candidatePromise
    .then((candidateResult) => {
      if (!compare(controlResult, candidateResult)) {
        logger.warn({ experiment: name }, "experiment mismatch");
      }
    })
    .catch((err) => logger.warn({ err, experiment: name }, "candidate failed"));

  return controlResult;
}

const user = await experiment({
  name: "users-from-new-db",
  control: () => oldDb.getUser(id),
  candidate: () => newDb.getUser(id),
});
```

Import `isDeepStrictEqual` from `node:util`. The candidate never affects the response, even when it throws.

## 328: How do you do shadow traffic at the infrastructure level with Istio?

```yaml
apiVersion: networking.istio.io/v1
kind: VirtualService
metadata:
  name: api
spec:
  hosts: [api]
  http:
    - route:
        - destination:
            host: api
            subset: v1
      mirror:
        host: api
        subset: v2
      mirrorPercentage:
        value: 20
```

Envoy sends a copy of 20% of requests to v2 and ignores its responses. Mirrored requests get `-shadow` appended to the Host header so v2 can detect them.

## 329: How do you prevent side effects from shadow traffic?

Make the shadow version detect shadow requests (mirror headers or Host suffix) and switch to dry-run mode: no writes, no emails, no payments, no outgoing calls to third parties, or calls to stubs. Mirror only safe methods (GET) at first. Use separate databases or read-only credentials for the shadow.

## 330: What load issues does shadow traffic cause?

Mirroring doubles requests to the shadow version and to any dependencies it calls, which can overload shared databases or third-party APIs (and cost money). Start with a small mirror percentage, isolate dependencies, and watch shared resources.

## 331: How do you test a rewrite of a critical service with real traffic before cutover?

Shadow traffic with response comparison for weeks, fix differences until mismatches are explained, then canary real traffic to the new service with strict analysis, with instant fallback to the old service behind a flag. Keep the old service running for a while after full cutover. The strangler fig pattern can move one endpoint at a time.

## 332: How do you handle canary releases for stateful services like databases or Kafka brokers?

You can't split requests for stateful nodes the same way. Roll out node by node (StatefulSet `partition` in `rollingUpdate` lets you update only Pods with ordinal ≥ N), check replication health and leader balance after each node, and keep data compatibility between versions. Operators for these systems often handle ordered upgrades.

## 333: What is the StatefulSet partition setting used for?

```yaml
updateStrategy:
  type: RollingUpdate
  rollingUpdate:
    partition: 2
```

Only Pods with ordinal ≥ 2 get the new version; lower ones stay on the old version. Lowering the partition step by step gives a manual canary for stateful workloads.

## 334: How do you design a deployment strategy for a payment service?

Strict backward compatibility, idempotency keys on all operations, small canaries with header-based routing for internal test payments first, analysis on payment success rates and provider errors (not just HTTP 5xx), long bake times, feature flags for new providers or flows, and a tested rollback that doesn't double-charge. Coordinate with finance for reconciliation checks.

## 335: How do you include business metrics in automated canary analysis without noise?

Use rate-based metrics (success ratio, not counts), compare canary to stable at the same time, require minimum volumes, use longer windows for low-frequency events, and set wider tolerances than for technical metrics. Treat a business metric failure as "pause for human" (inconclusive) rather than auto-abort if noise is high.

## 336: How do you deal with a canary that passes but problems show up days later?

Some issues need time (memory leaks, cache expiry, weekly jobs, data growth). Keep longer-term monitoring per version after rollout, keep the previous version's artifacts and compatibility for fast rollback, and add postmortem learnings to analysis (for example, a memory growth check). Long bake times for high-risk changes help.

## 337: How do you detect memory leaks during a canary?

Compare memory growth rate (not absolute value) between canary and baseline started at the same time. A leak shows as a steadily rising slope. Use `deriv()` in Prometheus on working set memory over a longer window, and include it in analysis with enough bake time.

```promql
deriv(container_memory_working_set_bytes{pod=~"api-canary.*"}[30m])
```

## 338: How do you manage feature flags at scale without slowing the app?

Local evaluation from cached rules, streaming updates, efficient rule engines, limited flag count per request, and avoiding flag checks in hot loops (evaluate once per request and pass the result). Use relay proxies to reduce connections to the flag service from thousands of instances.

## 339: What is a flag relay proxy?

A relay proxy (like LaunchDarkly Relay Proxy or Unleash Edge) runs in your network, keeps one connection to the flag service, and serves flag rules to your app instances. It cuts outbound connections, speeds up startup, and keeps flags working if the vendor is briefly unreachable.

## 340: What happens to your app if the feature flag service goes down?

With a good setup, nothing visible: SDKs use cached rules or a relay proxy, and fall back to code defaults if nothing is cached (for example on a fresh start). Make sure defaults are safe, startup doesn't block forever waiting for flags, and you monitor flag SDK errors.

## 341: How do you avoid flags becoming a hidden source of outages?

Treat flag changes like deploys: review for risky flags, gradual percentage rollouts, audit logs, change annotations on dashboards, and alerts that correlate errors with flag changes. Limit who can change production flags. Kill switches should be tested regularly.

## 342: How would you build a minimal feature flag system in Node.js?

Store rules in a database or config store, load them into memory with periodic refresh, evaluate locally with consistent hashing, and expose an admin API with audit logging.

```js
let rules = {};
async function refresh() {
  try {
    rules = await loadRulesFromStore();
  } catch (err) {
    logger.warn({ err }, "flag refresh failed, keeping old rules");
  }
}
await refresh();
setInterval(refresh, 15_000).unref();

export function isEnabled(name, ctx, fallback = false) {
  const rule = rules[name];
  if (!rule) return fallback;
  if (rule.allowUsers?.includes(ctx.userId)) return true;
  return isInRollout(name, ctx.userId, rule.percent ?? 0);
}
```

For real use, an open-source tool like Unleash or flagd with OpenFeature is usually better than building your own.

## 343: How do you use OpenFeature with flagd for a self-hosted setup?

flagd is a small flag evaluation daemon that reads flag definitions from files, Kubernetes custom resources or HTTP sources and serves them over gRPC. Apps use the OpenFeature flagd provider, in RPC mode or in-process mode (rules synced into the app). Flags live in Git as JSON and change through pull requests, which fits GitOps.

## 344: How do you define a flagd flag with a percentage rollout?

```json
{
  "flags": {
    "new-checkout": {
      "state": "ENABLED",
      "variants": { "on": true, "off": false },
      "defaultVariant": "off",
      "targeting": {
        "fractional": [
          { "cat": [{ "var": "$flagd.flagKey" }, { "var": "targetingKey" }] },
          ["on", 10],
          ["off", 90]
        ]
      }
    }
  }
}
```

`fractional` buckets users by a hash of the given value, giving 10% `on`.

## 345: How do you run experiments safely alongside progressive delivery?

Keep the deploy rollout and the experiment separate: first roll out the code (with flag off) using a canary, then start the experiment with the flag. Don't run an experiment during a canary, because the canary group adds noise and the rollout may abort. Make sure experiment assignment is sticky and logged.

## 346: How do you roll back a feature that has been fully released for weeks?

If the flag still exists, turn it off. If the flag was removed, you need a code change and deploy. Consider data created by the feature (new records, new formats) and whether the old code handles them. This is a reason to keep flags for risky features until you're truly confident, while still cleaning them up eventually.

## 347: How do you implement automatic rollback based on SLO burn rate?

Connect your rollout tool to SLO burn rate queries: in Argo Rollouts, an AnalysisTemplate that fails if the burn rate for the canary exceeds a threshold; in CodeDeploy or ECS, a CloudWatch alarm on error budget burn. Use short windows during rollouts since you want fast reaction, and per-version metrics so stable traffic doesn't hide the canary's problems.

## 348: How do you handle rollbacks for multi-service releases?

If each service change is backward compatible and deployed independently, you roll back only the service at fault. If changes depend on each other (bad design), you need to roll back in reverse order: consumers first, then providers. Feature flags that tie the feature together let you turn it off without rolling back any service.

## 349: What is the danger of automated rollback loops?

If the old version is also unhealthy (because the real cause is a dependency outage), automation may roll back and forth or roll back good changes. Use comparisons with baseline (canary vs stable) rather than absolute thresholds, stop automation after one rollback, and alert humans. Don't auto-deploy forward again without review.

## 350: How do you decide what is safe to deploy automatically and what needs a human?

Automate routine, reversible changes with good test coverage and analysis. Require human approval for irreversible steps (destructive migrations, data deletes), very high-risk changes (core auth, payments), infrastructure with large blast radius, or during incidents and freezes. Policies can be based on labels, files changed or risk scores.

## 351: How do you deploy infrastructure that has no easy rollback, like a VPC change?

Plan carefully with `terraform plan` reviews, prefer additive changes (new subnet, new route) over modifying existing ones, test in a non-prod account with the same layout, apply during low traffic with people ready, and have scripted "undo" steps. For large changes, build the new network next to the old and migrate workloads gradually.

## 352: How do you handle Terraform changes that would replace a resource?

Check the plan for `-/+` (replace) on stateful or critical resources. Use `lifecycle { prevent_destroy = true }` on critical resources and `create_before_destroy` where replacement is unavoidable and safe. Sometimes you can avoid replacement by changing the code (for example using `moved` blocks or ignoring a changed attribute). Never apply a surprise replacement of a database.

## 353: How do you design a deployment pipeline that is itself highly available?

Avoid single points of failure: CI runners across zones, artifact registry with replication and pull-through caches, GitOps controllers that keep working if CI is down, and an emergency deploy path (break-glass) that uses existing artifacts. Rollback should not depend on CI being up; Argo Rollouts abort and Git reverts work independently.

## 354: How do you make rollback independent from the broken system?

Keep rollback tools and paths separate from the app's dependencies: a deploy system in a different cluster or account, flag services with local caching, DNS changes possible from another provider's console, and documented manual steps. If your rollback needs the API that's down, you can't roll back.

## 355: How do you handle a deploy that breaks authentication for all users, including admins?

Your deploy and flag tools must not depend on the same auth system as the app. Use separate admin auth (SSO to the cloud and Kubernetes) and break-glass accounts. Roll back via GitOps or Argo Rollouts abort from the command line. This is a good scenario for a game day.

## 356: How do you design progressive delivery for mobile backends with old clients?

Mobile clients can't be rolled back and stick around for months. Keep APIs backward compatible for all supported app versions, use server-driven feature flags with app version targeting, and canary backend changes while watching metrics by app version (some old versions may break while new ones don't). Have a minimum supported version and a force-update path for emergencies.

## 357: How do you safely deploy a change to an authentication or session system?

Support both old and new session formats or token signing keys during the change (key rotation with overlap), canary with internal users first via header routing, watch login success and session errors, and avoid logging everyone out. Rollback must keep sessions created by the new version valid, or users get logged out twice.

## 358: How do you rotate JWT signing keys without downtime?

Publish the new public key in your JWKS endpoint first, alongside the old one. Wait for caches to refresh. Then start signing new tokens with the new key (with a new `kid`). Keep the old key in JWKS until all tokens signed with it have expired. Verifiers pick the key by `kid`.

## 359: How do you design blue-green when the app uses a message queue?

Both blue and green may consume from the same queue during the switch. Make consumers compatible with each other's messages, and decide whether green starts consuming before or after the HTTP traffic switch. Some teams pause blue consumers when switching and resume them on rollback. Avoid two versions processing the same message in incompatible ways.

## 360: How do you do blue-green with scheduled jobs?

Only one version should run cron jobs, or jobs will run twice. Use a leader election or lock (like a database advisory lock) so only one instance runs each job, or tie job scheduling to the active environment via a flag that flips with the traffic switch.

## 361: How do you use a distributed lock to stop duplicate jobs in Node.js with Postgres?

```js
async function runExclusive(pool, lockId, fn) {
  const client = await pool.connect();
  try {
    const { rows } = await client.query(
      "SELECT pg_try_advisory_lock($1) AS ok",
      [lockId],
    );
    if (!rows[0].ok) return false;
    try {
      await fn();
    } finally {
      await client.query("SELECT pg_advisory_unlock($1)", [lockId]);
    }
    return true;
  } finally {
    client.release();
  }
}

await runExclusive(pool, 42, () => sendDailyDigest());
```

Advisory locks are tied to the session, so use the same client for lock and unlock.

## 362: How do you design canaries for edge workers or CDN logic?

Edge platforms (Cloudflare Workers, Fastly Compute, CloudFront Functions) deploy globally in seconds, so a bad deploy hits everyone fast. Use their gradual deployment features (Cloudflare Workers gradual deployments split traffic between versions by percentage), test in a staging zone, and keep previous versions ready. Watch edge error rates and origin load.

## 363: How do you roll out a change to a global API gateway configuration?

Version the config in Git, test it in a non-prod gateway, deploy to one region or a small share of traffic if the gateway supports it, and watch 4xx/5xx and latency. Have an instant rollback to the previous config. Gateway configs (routes, auth, rate limits) affect all services behind them, so treat them as high risk.

## 364: How do you think about blast radius when choosing deploy granularity?

Smaller units (one service, one region, one cell, one percentage step) limit damage but increase the number of steps and time. Find the balance by risk: high-risk changes use more, smaller steps; low-risk changes fewer. Never let one deploy action affect the whole system at once.

## 365: What are the trade-offs of very long canary rollouts?

Pros: more confidence, catches slow problems. Cons: slower delivery and fixes, more time with two versions running (compatibility burden), changes pile up behind the rollout, and harder attribution if multiple rollouts overlap. Use long rollouts only for risky changes.

## 366: How do you handle overlapping rollouts of different services?

If two services roll out at the same time and errors rise, it's hard to know which caused it. Canary analysis comparing canary to stable within each service helps, since each compares only its own versions. Org-wide deploy calendars or limits on concurrent risky rollouts reduce confusion.

## 367: How do you deploy safely in a system without good automated tests?

Add a safety net in production: canaries with strict analysis, feature flags, small changes, shadow traffic for big changes, and good monitoring. Meanwhile, add tests around the most critical paths. Progressive delivery can make up for weak tests to a degree, but users still bear the risk.

## 368: How do you run a progressive rollout across Kubernetes clusters with Argo CD?

Use ApplicationSets with a progressive sync strategy (`RollingSync`), which updates applications in steps based on labels, like `env=canary-cluster` first, then 25% of prod clusters, then the rest, waiting for each step to be healthy. Combine with Argo Rollouts inside each cluster for traffic-level canaries.

## 369: What is the ApplicationSet RollingSync strategy?

```yaml
spec:
  strategy:
    type: RollingSync
    rollingSync:
      steps:
        - matchExpressions:
            - key: wave
              operator: In
              values: ["canary"]
        - matchExpressions:
            - key: wave
              operator: In
              values: ["prod-1"]
          maxUpdate: 25%
        - matchExpressions:
            - key: wave
              operator: In
              values: ["prod-2"]
```

Applications are synced step by step, and the next step waits for the previous one to be healthy. It's a progressive rollout across clusters or tenants.

## 370: How do you handle deploys where Argo CD and the HPA fight over replicas?

If the Rollout or Deployment manifest sets `replicas` and the HPA changes it, Argo CD sees drift and may reset it. Remove `replicas` from the manifest when an HPA manages it, or configure Argo CD to ignore differences on `/spec/replicas`. Argo Rollouts works with HPAs targeting the Rollout.

## 371: How does Argo Rollouts work with the HPA?

The HPA targets the Rollout (`scaleTargetRef.kind: Rollout`), and the Rollout spreads the replica count between stable and canary based on the current weight. During a canary at 20%, scaling to 10 replicas gives about 2 canary and 8 stable. The HPA sees combined metrics from all Pods.

## 372: How do you make a canary decision when the canary affects only a small endpoint?

If the change touches only one endpoint that gets little traffic, overall error rates won't move. Scope analysis to the affected endpoints (route-level metrics), add synthetic traffic for them, or use header-based routing with targeted tests. Generic canary analysis can miss focused regressions.

## 373: How do you detect a canary that silently drops requests or returns wrong data?

Errors and latency won't show wrong data. Add correctness checks: response validation in synthetic tests, comparing outputs with stable (shadow-style) for some requests, business metrics like "orders with zero total", and data validation jobs. Silent data corruption is the hardest regression type to catch automatically.

## 374: How do you handle client-visible API changes with progressive delivery?

If a canary changes the response shape, clients hitting the canary and then stable can see inconsistent responses. Make response changes additive and backward compatible, use sticky routing for user sessions, and version breaking changes behind a new endpoint. For public APIs, announce and deprecate rather than canarying breaking changes.

## 375: How do you design deployment for a system with strict compliance (like PCI DSS)?

Enforce separation of duties through pull request approvals by someone other than the author, automated pipelines with audit logs, signed artifacts, change records tied to deploys, restricted production access with break-glass logging, and documented rollback. Progressive delivery is compatible with compliance as long as all actions are recorded.

## 376: How do you track every change that reached production for audits?

Record per deploy: commit SHA, artifact digest, who approved, who triggered, when, which environment and the rollout outcome. GitOps gives this from Git history plus Argo CD events. Store deploy events in a durable log or change management system, linked to tickets if required.

## 377: How do you deploy safely when your app depends on a third-party API version change?

Use the vendor's versioning (most APIs let you pin a version), test the new version in staging, switch with a feature flag so you can switch back fast, and canary the switch to a share of traffic. Watch errors from the vendor specifically. Know the vendor's deadline for the old version.

## 378: How do you implement automatic rollback for a static front-end?

Track front-end errors (Sentry, RUM) by release. If the new release's error rate or Web Vitals cross a threshold, a job calls the host's API to promote the previous deployment (Vercel, Netlify and Cloudflare Pages expose APIs), or switches the CDN origin back. Keep previous builds and assets available for this.

## 379: How do you canary a front-end release without a CDN feature for it?

Serve a small JS loader that decides, using a cookie or hashed user ID, which version's bundle to load, with the mapping from a config file you can update. Or do it in your HTML server (SSR) by choosing which build's assets to reference. Make it sticky and track errors by version.

## 380: How does skew between front-end and back-end versions cause bugs?

A user loads the front-end v1, then the back-end deploys v2 with a changed API. The open tab still runs v1 code and calls v2 APIs. If the API isn't backward compatible, the tab breaks. Mitigations: backward compatible APIs, versioned endpoints, skew protection that pins a session to a deployment, and prompting users to reload after big changes.

## 381: How do you handle server actions or RPC endpoints in frameworks like Next.js during deploys?

Server actions get IDs that can change between builds, so an old client may call an action ID the new server doesn't recognize. Next.js documents this; solutions include skew protection (Vercel), setting a stable encryption key for actions across instances (`NEXT_SERVER_ACTIONS_ENCRYPTION_KEY`), and deploying with all instances on the same build. Self-hosted multi-instance setups need care here.

## 382: How do you deploy Next.js self-hosted across multiple instances safely?

Use the same build on all instances, a shared cache handler (for ISR and data cache) like Redis instead of local disk, consistent `deploymentId` and server actions encryption key, and a rolling or blue-green strategy that drains old instances. Keep old static assets available for open tabs.

## 383: What does "deploy on every commit" require from the system architecture?

Backward-compatible changes by default, feature flags for unfinished work, fast and reliable tests, automated progressive delivery with analysis and rollback, good observability with version labels, and services that can deploy independently. Without these, deploying every commit is reckless; with them, it's safer than batching.

## 384: How do you prevent a bad deploy from corrupting data before the canary catches it?

Keep canaries small and short at first, validate writes (schemas, constraints in the database), use soft deletes and audit logs so changes can be undone, take backups or point-in-time recovery, and gate destructive code paths behind flags. Data validation checks in canary analysis (for example, rows with nulls in new columns) help too.

## 385: How do you recover from a deploy that corrupted data?

Stop the damage first (roll back or turn off the feature), find the affected records using audit logs, timestamps and the version that wrote them, and restore them from backups or point-in-time recovery into a separate database, then copy correct values back carefully. Communicate with affected users. Afterward, add validation and canary checks to catch it earlier.

## 386: Why is point-in-time recovery important for deployments?

PITR lets you restore a database to any second within the retention window, for example just before a bad deploy started writing wrong data. Restoring to a separate instance lets you extract good data without losing correct writes made since. It's the last-resort rollback for data.

## 387: How do you safely deploy a change that deletes data?

Avoid immediate hard deletes: soft delete first (mark as deleted), run the job in batches with dry-run mode and logs, verify counts against expectations, and hard delete later after a waiting period. Take a backup before. Gate the job behind a flag and run it on a small subset first.

## 388: How do you design deploys for a multi-region active-active system?

Deploy region by region; during the rollout, regions run different versions while sharing replicated data, so data formats must be compatible across versions. Global traffic routing can drain a region before deploying it. Make sure conflict resolution logic behaves the same in both versions.

## 389: How do you drain a region before deploying it?

Use your global load balancer or DNS weights (Route 53, Cloudflare Load Balancing, Google Cloud Load Balancing) to shift traffic away from the region, wait for in-flight requests and connections to finish, deploy, verify with synthetic traffic, then shift traffic back gradually. Make sure the remaining regions have capacity for the extra load.

## 390: How do you validate capacity before draining a region for a deploy?

Check that remaining regions can handle peak traffic plus the drained region's share (based on current utilization and autoscaling limits). Pre-scale them if needed. Load testing and regular region evacuation drills build confidence.

## 391: How do you approach deploy safety for ML models?

Treat models as artifacts: version them, deploy with shadow mode (new model predicts but old model's predictions are used), compare offline and online metrics, then canary with business metrics (click rate, conversion, error rate), and keep the old model ready for rollback. Watch for data drift after release.

## 392: How do you canary an LLM prompt or model change?

Version prompts and model configs like code, run evaluation suites offline, then route a small share of traffic to the new prompt or model behind a flag, tracking quality signals (user feedback, eval scores on sampled responses), latency, token cost and error rates. Shadow comparison helps but needs automated or human grading.

## 393: How do you design rollback for infrastructure managed by Crossplane or operators?

The operator reconciles to the spec, so revert the custom resource spec in Git. But the underlying cloud resource may not support going back (for example a database version downgrade). Know which fields are reversible. Test operator upgrades separately from resource changes.

## 394: How do you protect production from a broken CI pipeline deploying something wrong?

Signed artifacts verified at admission, policy checks that only allow images from trusted pipelines, GitOps where changes need pull request approval, progressive delivery with analysis, and alerts on unexpected deploys (deploys not matching a merged commit). Defense in depth stops a single compromised or buggy pipeline from causing harm.

## 395: How do you enforce that only canary-tested images reach full production?

Use admission policies or promotion tools that require an attestation, like "this digest passed canary in staging" (signed by the pipeline with Cosign attestations), before production accepts it. Kargo and similar tools track verification per artifact. This stops someone from bypassing the process with a manual change.

## 396: How do you track which version is running across hundreds of clusters?

Collect deployed image digests and versions from each cluster (Argo CD API, a central inventory agent, or kube-state-metrics labels) into a central dashboard or service catalog. Compare against expected versions. This helps during security incidents ("where is the vulnerable version running?") and drift checks.

## 397: How do you respond to a critical vulnerability that requires deploying to every service quickly?

Find affected services via SBOMs and inventory, prepare patched base images or dependency updates centrally, open automated pull requests (Renovate), prioritize internet-facing services, deploy with a fast-track canary profile, and track progress on a dashboard. Have a pre-approved emergency process so you don't skip safety entirely.

## 398: How do you balance the urgency of a security patch with deploy safety?

Use a faster but still progressive rollout: shorter bake times, but keep canaries and automated analysis. Mitigate at other layers while patching (WAF rules, disabling vulnerable features via flags). Patching fast and badly can cause an outage; a few extra minutes of canary is usually worth it.

## 399: How do you deploy safely with service meshes that need sidecar upgrades?

Upgrading the mesh control plane and sidecars affects all traffic. Use canary control plane revisions (Istio revisions with revision tags), migrate namespaces gradually to the new revision by restarting workloads, and watch error rates. Ambient mode reduces the need for workload restarts during upgrades.

## 400: How do Istio revision-based upgrades work?

You install the new control plane version as a separate revision (like `1-27`) next to the old one. Namespaces are labeled with a revision tag (like `prod-stable`) that points to a revision. To upgrade, you point the tag to the new revision for a canary namespace, restart its Pods to get new sidecars, verify, then move other namespaces. Rollback is pointing the tag back.

## 401: How do you think about the cost of progressive delivery tooling?

Costs: extra infrastructure (canary Pods, analysis queries, mesh or gateway), engineering time to set up and maintain, slower deploys, and false aborts. Benefits: fewer and smaller incidents, faster recovery and more confident deploys. For small apps with low traffic, simple rolling deploys plus feature flags may give most of the value.

## 402: When would you not use canary deployments?

When traffic is too low for meaningful analysis, when versions can't coexist (incompatible protocols or schemas), for internal tools where downtime is fine, for batch jobs that don't serve requests, or when the team lacks the monitoring to judge a canary. Blue-green with tests or simple rolling may fit better.

## 403: How do you design a rollback strategy for a schema migration that must be irreversible?

Make it the last step after everything else is proven: data is copied and verified, all code uses the new structure for weeks, a backup and PITR are confirmed. Run it separately, not with a code deploy. Accept that rollback after it means restoring from backup. Communicate the point of no return clearly.

## 404: How do you handle zero-downtime migrations for very large tables in MySQL?

Use online schema change tools like gh-ost (GitHub) or pt-online-schema-change, which create a shadow table, copy rows in chunks, apply ongoing changes (gh-ost reads the binlog), and swap tables atomically at the end. MySQL 8 also supports `ALGORITHM=INSTANT` for some changes like adding columns. Throttle based on replica lag.

## 405: How does gh-ost avoid triggers and why does that matter?

pt-online-schema-change uses triggers to copy ongoing writes, which adds load and locking on the main table. gh-ost reads the binary log instead and applies changes to the shadow table asynchronously, so it can pause, throttle and be controlled during the migration with less impact on production writes.

## 406: How do you deploy Postgres changes that need table rewrites?

Some changes (like changing a column type) rewrite the whole table and hold heavy locks. Avoid them on big tables: add a new column with the new type, backfill in batches, switch code to the new column, then drop the old one (expand and contract). Check each statement's lock level in the Postgres docs before running it.

## 407: How do you deploy safely with ORMs that auto-sync schemas?

Never use automatic schema sync (like `synchronize: true` in TypeORM or `prisma db push`) in production; it can drop columns or tables. Generate migration files, review them, and run them through the pipeline with the safety steps above. Lint migrations for dangerous operations with tools like Squawk for Postgres.

## 408: What is Squawk?

Squawk is a linter for Postgres migrations. It flags risky statements like adding a column with a volatile default, creating an index without `CONCURRENTLY`, adding a `NOT NULL` constraint that scans the table, or renaming columns. Running it in CI catches dangerous migrations before they reach production.

## 409: How do you handle long-running migrations in a deploy pipeline?

Don't block the deploy pipeline for hours. Run long data migrations as separate background jobs that the app code is compatible with before, during and after. The pipeline deploys schema changes (fast) and code; the backfill runs independently, and the "contract" step waits until it's done.

## 410: How do you deal with caches when rolling back?

If the new version filled caches with data in a new format or with wrong values, the old version may read bad data after rollback. Version cache keys by schema version, set reasonable TTLs, and have a way to flush specific keys or namespaces. Avoid writing changed formats under existing keys.

## 411: How do you handle CDN cache poisoning from a bad deploy?

If a bad version served broken pages and the CDN cached them, rollback alone isn't enough; users still get cached errors. Purge affected paths after rollback, avoid caching error responses (or cache them only briefly), and use versioned asset URLs so bad assets aren't reused.

## 412: How do you design canary analysis for latency-sensitive services?

Use percentile comparisons from histograms (p95, p99) between canary and baseline, with enough samples for tail percentiles (p99 needs many requests), and consider distribution tests rather than single percentiles. Watch GC pauses and CPU per request too. Small latency regressions add up over many releases, so track trends.

## 413: How do you prevent "death by a thousand cuts" performance regressions across releases?

Each release might pass analysis with a small slowdown under the threshold, but together they add up. Track long-term trends of latency and CPU per request per service, set performance budgets, and run performance tests in CI against a fixed baseline. Investigate when the trend drifts even if no single release failed.

## 414: How do you handle a canary that fails only under peak load?

Low traffic at the time of the canary hides the problem. Run canaries during representative traffic, include saturation metrics, load test new versions in staging, and keep a longer bake with full rollout at peak times before calling it done. Some teams prefer deploying in the morning so peak hits while people are watching.

## 415: How do you approach progressive delivery for infrastructure like node images?

Roll out new node images (AMIs, OS updates) to a canary node pool first, move a few workloads, watch node and app health, then expand pool by pool. Karpenter and managed node groups support gradual replacement with disruption budgets. Keep the old image available for quick rollback.

## 416: How do you test the deploy process itself?

Deploy known-bad versions in staging on purpose (one that crashes on start, one that returns errors, one with high latency) and check the pipeline catches each and rolls back correctly. Include these as regular automated "fire drills". This tests probes, analysis thresholds and rollback paths.

## 417: How do you deal with flaky canary analysis?

Find the cause: noisy metrics, low traffic, bad thresholds, or monitoring delays. Use longer windows, require consecutive failures (`failureLimit`), compare to baseline, and drop metrics that don't signal real problems. Track false abort rates; if teams don't trust analysis, they'll bypass it.

## 418: How do you combine Argo Rollouts with feature flags for maximum safety?

Roll out the new build with Argo Rollouts (feature off) and analysis on technical metrics. After it's fully deployed, ramp the feature flag progressively with analysis on feature-specific and business metrics. If the build is bad, Argo aborts; if the feature is bad, the flag goes off. Each mechanism covers a different risk.

## 419: How do you avoid deploying unfinished features accidentally?

Wrap work-in-progress in flags that default to off in production, use short-lived branches, and review flag defaults in pull requests. Some teams require new routes and UI to be behind a flag until a release checklist is done. Tests should cover both flag states.

## 420: How do you handle a situation where rollback is slower than the damage rate?

If a bug causes damage quickly (like corrupting data or sending wrong emails), even a 5-minute rollback is too slow. Have kill switches that stop the specific behavior in seconds, rate limits on dangerous operations (max emails per minute), and circuit breakers. Design so that damage needs explicit enabling and can be stopped instantly.

## 421: How would you design a deployment strategy for a startup with 3 engineers?

Keep it simple: a managed platform (Vercel, Render, Fly.io, Cloud Run, ECS), automated CI with tests, rolling or blue-green deploys built into the platform, a feature flag tool (even a simple one), error tracking with version tags, and one-click rollback. Add canaries when traffic and team size justify the complexity.

## 422: How would you evolve that strategy as the company grows to 200 engineers?

Introduce standardized pipelines, GitOps, progressive delivery with automated analysis, a proper flag platform with governance, environment promotion with verification, per-version observability, risk-based policies, deploy freezes and change records for compliance, and a platform team to maintain it all. Measure DORA metrics to guide changes.

## 423: How do you explain progressive delivery's value to leadership?

Fewer customer-facing incidents, smaller impact when things go wrong (a few percent of users for minutes instead of everyone for an hour), faster delivery because teams deploy with confidence, and less need for slow manual approvals. Use incident data before and after adoption.

## 424: How do you handle stakeholders who want big-bang launches for marketing reasons?

Separate deploy from release: deploy the code gradually ahead of time with flags off, test it in production with internal users, then flip the flag at the launch moment. Marketing gets their launch event, and engineering avoids a risky deploy at the same moment. Pre-scale for launch traffic.

## 425: How do you prepare for a high-traffic launch from a deployment standpoint?

Deploy the code well before with flags off, load test, pre-scale infrastructure, freeze unrelated deploys around the launch, have kill switches for heavy features, prepare rollback and degradation plans, and staff the launch with people watching dashboards. Flip flags gradually if possible even during the launch.

## 426: What is graceful degradation and how does it relate to deployments?

Graceful degradation means the system keeps core functions working when parts fail, like showing cached data when recommendations are down. During a bad deploy or dependency failure, degradation through flags and fallbacks buys time. Design deploy plans with "what can we turn off" in mind.

## 427: How do you decide canary metrics for a brand-new service with no history?

Start with standard RED metrics against SLO-based thresholds, add runtime health (restarts, memory, CPU), and use generous thresholds at first to avoid false aborts. Compare canary to stable as soon as there's a stable version. Tighten and add service-specific metrics as you learn from real traffic and incidents.

## 428: How do you handle canary analysis for services behind a cache or CDN?

If most requests are served from cache, the origin canary sees only cache misses, which can be a skewed sample. Watch both origin metrics by version and edge metrics, and consider bypassing cache for a share of canary traffic. Be careful that the canary's responses aren't cached and served to everyone.

## 429: How do you stop canary responses from being cached by a shared CDN?

If canary and stable responses can differ, a CDN might cache a canary response and serve it to all users. Add the version or canary cookie to the cache key, set `Vary` correctly, or mark canary responses as `private` or with a short TTL. Otherwise a 1% canary can effectively become 100%.

## 430: How do you handle progressive delivery for gRPC services?

gRPC uses long-lived HTTP/2 connections, so connection-level load balancing sends all requests on a connection to one Pod and ignores weights. Use L7 load balancing (Envoy, service mesh, gRPC-aware gateways) that splits per request, or client-side load balancing. Argo Rollouts with Istio handles this well.

## 431: Why do long-lived HTTP/2 or keep-alive connections break traffic splitting?

If splitting happens at connection setup (L4), each connection sticks to the version it first reached, so the real traffic split depends on connection counts, not weights, and new weights only apply to new connections. Use L7 proxies that route each request, and set reasonable max connection ages so clients reconnect.

## 432: How do you deploy safely with client libraries embedded in customers' apps (SDKs)?

You can't roll back code in customers' apps. Keep the server API backward compatible with all supported SDK versions, use server-side flags to control SDK behavior, release SDKs with SemVer and changelogs, and track SDK version usage to plan deprecations. Remote config can disable buggy SDK features.

## 433: How do you design deploys for a system with strict ordering guarantees (like a ledger)?

Avoid running two versions that might process the same stream differently. Use a single-writer model with leader election, upgrade with a controlled handover (stop old consumer at a known offset, start new one from there), and compare outputs in a shadow run first. Canary by partition or account subset if processing is partitioned.

## 434: How do you canary a Kafka consumer change by partition?

Run the new consumer version in a separate consumer group assigned a subset of partitions (with manual assignment), while the old group handles the rest, so each message is processed once. Watch errors and lag for the canary partitions, then expand. This needs careful coordination to avoid double processing.

## 435: How do you roll out a change to rate limits or quotas safely?

Run the new limits in "shadow" mode first: evaluate and log what would be blocked without blocking. Check who would be affected, adjust, then enforce for a small share or a few tenants, and expand. A wrong limit can block real customers instantly.

## 436: How do you deploy WAF or security rule changes safely?

Most WAFs support count or log-only mode: deploy new rules in count mode, review matches for false positives, then switch to block. Roll out to one domain or environment first. Keep a fast way to disable a rule if it blocks legit traffic.

## 437: How do you approach deploy safety for database-heavy batch pipelines (ETL)?

Write outputs to new versioned tables or partitions instead of overwriting, validate row counts and data quality checks before swapping views to the new output, and keep previous outputs for rollback. Run new pipeline versions in parallel on the same input and compare outputs before switching.

## 438: How do you use a "write-audit-publish" pattern for data deploys?

Write new data to a staging location (branch, table or partition), audit it with data quality checks, and only then publish it by atomically swapping it into place. Tools like Apache Iceberg branches, Nessie, lakeFS and dbt tests support this. It's blue-green for data.

## 439: How do you design rollback for a data pipeline?

Keep previous versions of outputs (table snapshots, Iceberg time travel, versioned files), make pipelines idempotent so rerunning a day's job replaces its output cleanly, and version the pipeline code. Rollback is rerunning with the old code or pointing views back to old snapshots.

## 440: How do you avoid configuration drift between canary and stable?

The canary and stable should differ only in the change being tested. Deploy both from the same manifests with only the image or flag changed, avoid manual changes, and check for env var or config differences. Otherwise canary analysis compares two things that differ in more ways than intended.

## 441: How do you know when your deployment strategy is too complex?

Signs: people bypass it, rollouts often get stuck, analysis aborts are mostly false, nobody understands the full pipeline, deploys take hours for small changes, and incidents are caused by the deploy tooling itself. Simplify: fewer steps for low-risk changes, better defaults, and remove unused features.

## 442: How do you handle the human side of rollbacks?

Make rollback blameless and normal: "rolling back is a success of the safety system". Encourage anyone to roll back when in doubt, without needing permission. Teams that feel embarrassed to roll back wait too long and make incidents worse.

## 443: How do you improve deployment safety after a deploy-caused incident?

In the postmortem, ask which stage should have caught it (tests, staging, canary analysis, monitoring) and why it didn't. Add a specific check there: a test, an analysis metric, a validation, a smaller first step or a longer bake. Then test the new safety net by replaying a similar bad change in staging.

## 444: How do DORA metrics relate to deployment strategy choices?

Progressive delivery and feature flags lower change failure rate and recovery time. Small, frequent deploys raise deployment frequency and lower lead time. Strategies that add heavy manual steps hurt lead time. Measuring all four keeps you from optimizing one at the cost of others.

## 445: How do you measure escaped regressions?

Count incidents or bugs caused by a deploy that passed all automated checks and reached full rollout. Track them per service and categorize which stage should have caught them. This shows where your safety net has holes and is a better quality signal than "number of aborts".

## 446: How would you build a deploy safety score for services?

Score things like: uses progressive delivery, has automated analysis with SLO-based metrics, has a rollback runbook and tested rollback, uses feature flags for risky features, deploys small changes often, has migration linting, has version-labeled metrics. Show it in the developer portal and help low-scoring services improve.

## 447: How do you handle deploys in regions with data residency laws?

Make sure deploy tooling, artifacts and logs follow residency rules (for example EU artifacts stored and pulled within the EU if required), canary analysis queries data only within the region, and shadow traffic doesn't copy personal data across borders. Regional deploy pipelines may be needed.

## 448: How would you migrate a company from manual weekly releases to progressive continuous delivery?

1. Automate build and deploy so releases are one click.
2. Add monitoring with version labels and a rollback button.
3. Move to daily, then on-merge deploys with rolling updates.
4. Introduce feature flags and trunk-based development.
5. Add canaries with manual checks, then automated analysis.
6. Add risk-based policies and measure DORA metrics.

Each step builds trust for the next.

## 449: What are common mistakes teams make with blue-green and canary deployments?

- Forgetting database compatibility between versions.
- Not draining connections, causing errors on switch.
- Canary analysis on overall metrics that hides the canary's errors.
- Too little traffic at canary steps for meaningful data.
- Keeping no old environment, so rollback is slow.
- Canary responses cached and served to everyone.
- Rolling back in the cluster but not in Git with GitOps.

## 450: Describe how you would roll out a risky change to a critical service end to end.

Split the change into backward-compatible steps (schema expand first), put new behavior behind a flag, deploy the build with an Argo Rollouts canary (header-routed internal traffic first, then 5%, 25%, 50%, 100%) with analysis comparing canary to baseline on SLO metrics, shadow-compare the new logic where possible, then ramp the flag gradually while watching business metrics. Prepare a rollback plan for each step, check irreversible steps last, and announce the rollout to on-call. Afterward, remove the flag and old code.
