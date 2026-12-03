# DevOps Interview Questions and Answers

_Last updated: December 3, 2026_

This file has 450 DevOps interview questions and answers: 150 easy, 150 moderate and 150 advanced. It covers culture, CI/CD, infrastructure as code, containers, Kubernetes, cloud, security, reliability and incident response, as these are practiced at the end of 2026. Code examples use JavaScript and Node.js where a language has to be picked.

## Table of Contents

- [Easy Questions (1-150)](#easy-questions-1-150)
- [Moderate Questions (151-300)](#moderate-questions-151-300)
- [Advanced Questions (301-450)](#advanced-questions-301-450)

### Easy Questions (1-150)

- [1: What is DevOps?](#1-what-is-devops)
- [2: What problem did DevOps try to solve?](#2-what-problem-did-devops-try-to-solve)
- [3: Is DevOps a job title, a tool or a culture?](#3-is-devops-a-job-title-a-tool-or-a-culture)
- [4: What does CALMS stand for?](#4-what-does-calms-stand-for)
- [5: What are the "three ways" of DevOps?](#5-what-are-the-three-ways-of-devops)
- [6: What is continuous integration (CI)?](#6-what-is-continuous-integration-ci)
- [7: What is continuous delivery?](#7-what-is-continuous-delivery)
- [8: What is the difference between continuous delivery and continuous deployment?](#8-what-is-the-difference-between-continuous-delivery-and-continuous-deployment)
- [9: What is a CI/CD pipeline?](#9-what-is-a-cicd-pipeline)
- [10: What does a simple GitHub Actions workflow for a Node.js app look like?](#10-what-does-a-simple-github-actions-workflow-for-a-nodejs-app-look-like)
- [11: Why use npm ci instead of npm install in a pipeline?](#11-why-use-npm-ci-instead-of-npm-install-in-a-pipeline)
- [12: What is a build artifact?](#12-what-is-a-build-artifact)
- [13: What is version control and why is it the base of DevOps?](#13-what-is-version-control-and-why-is-it-the-base-of-devops)
- [14: What is trunk-based development?](#14-what-is-trunk-based-development)
- [15: What is Git Flow and why is it less popular today?](#15-what-is-git-flow-and-why-is-it-less-popular-today)
- [16: What is infrastructure as code (IaC)?](#16-what-is-infrastructure-as-code-iac)
- [17: What are the benefits of infrastructure as code?](#17-what-are-the-benefits-of-infrastructure-as-code)
- [18: What is the difference between declarative and imperative IaC?](#18-what-is-the-difference-between-declarative-and-imperative-iac)
- [19: What is Terraform?](#19-what-is-terraform)
- [20: What is OpenTofu?](#20-what-is-opentofu)
- [21: What is a Terraform state file?](#21-what-is-a-terraform-state-file)
- [22: What is configuration management?](#22-what-is-configuration-management)
- [23: What is Ansible?](#23-what-is-ansible)
- [24: What is a container?](#24-what-is-a-container)
- [25: What is the difference between a container and a virtual machine?](#25-what-is-the-difference-between-a-container-and-a-virtual-machine)
- [26: What is Docker?](#26-what-is-docker)
- [27: What is a Docker image and what is a container?](#27-what-is-a-docker-image-and-what-is-a-container)
- [28: What does a basic Dockerfile for a Node.js app look like?](#28-what-does-a-basic-dockerfile-for-a-nodejs-app-look-like)
- [29: What is a container registry?](#29-what-is-a-container-registry)
- [30: What is Docker Compose?](#30-what-is-docker-compose)
- [31: What is Kubernetes?](#31-what-is-kubernetes)
- [32: What is a Pod in Kubernetes?](#32-what-is-a-pod-in-kubernetes)
- [33: What is a Kubernetes Deployment?](#33-what-is-a-kubernetes-deployment)
- [34: What is a Kubernetes Service?](#34-what-is-a-kubernetes-service)
- [35: What is kubectl?](#35-what-is-kubectl)
- [36: What is a Kubernetes namespace?](#36-what-is-a-kubernetes-namespace)
- [37: What is a ConfigMap and what is a Secret in Kubernetes?](#37-what-is-a-configmap-and-what-is-a-secret-in-kubernetes)
- [38: What is Helm?](#38-what-is-helm)
- [39: What is the cloud?](#39-what-is-the-cloud)
- [40: What are IaaS, PaaS and SaaS?](#40-what-are-iaas-paas-and-saas)
- [41: What is serverless?](#41-what-is-serverless)
- [42: What is an environment in software delivery?](#42-what-is-an-environment-in-software-delivery)
- [43: What is a staging environment?](#43-what-is-a-staging-environment)
- [44: What is monitoring?](#44-what-is-monitoring)
- [45: What is the difference between monitoring and observability?](#45-what-is-the-difference-between-monitoring-and-observability)
- [46: What are logs, metrics and traces?](#46-what-are-logs-metrics-and-traces)
- [47: What is an alert?](#47-what-is-an-alert)
- [48: What is on-call?](#48-what-is-on-call)
- [49: What is an incident?](#49-what-is-an-incident)
- [50: What is a postmortem?](#50-what-is-a-postmortem)
- [51: What does "blameless" mean in a blameless postmortem?](#51-what-does-blameless-mean-in-a-blameless-postmortem)
- [52: What is an SLA?](#52-what-is-an-sla)
- [53: What is an SLO?](#53-what-is-an-slo)
- [54: What is an SLI?](#54-what-is-an-sli)
- [55: What is an error budget?](#55-what-is-an-error-budget)
- [56: What is uptime and how do "nines" work?](#56-what-is-uptime-and-how-do-nines-work)
- [57: What is SRE?](#57-what-is-sre)
- [58: What is toil?](#58-what-is-toil)
- [59: What is a deployment?](#59-what-is-a-deployment)
- [60: What is a rollback?](#60-what-is-a-rollback)
- [61: What is a hotfix?](#61-what-is-a-hotfix)
- [62: What is a feature flag?](#62-what-is-a-feature-flag)
- [63: What is blue-green deployment?](#63-what-is-blue-green-deployment)
- [64: What is a canary deployment?](#64-what-is-a-canary-deployment)
- [65: What is a rolling deployment?](#65-what-is-a-rolling-deployment)
- [66: What is a load balancer?](#66-what-is-a-load-balancer)
- [67: What is horizontal and vertical scaling?](#67-what-is-horizontal-and-vertical-scaling)
- [68: What is auto scaling?](#68-what-is-auto-scaling)
- [69: What is a reverse proxy?](#69-what-is-a-reverse-proxy)
- [70: What is DNS and why does a DevOps engineer care?](#70-what-is-dns-and-why-does-a-devops-engineer-care)
- [71: What is a CDN?](#71-what-is-a-cdn)
- [72: What is TLS and how do you get certificates?](#72-what-is-tls-and-how-do-you-get-certificates)
- [73: What is a secret in DevOps?](#73-what-is-a-secret-in-devops)
- [74: Why should you never put secrets in Git?](#74-why-should-you-never-put-secrets-in-git)
- [75: What is the twelve-factor app?](#75-what-is-the-twelve-factor-app)
- [76: Why keep configuration in environment variables?](#76-why-keep-configuration-in-environment-variables)
- [77: What does "stateless" mean for an app server?](#77-what-does-stateless-mean-for-an-app-server)
- [78: What is a health check?](#78-what-is-a-health-check)
- [79: What is the difference between a liveness and a readiness probe in Kubernetes?](#79-what-is-the-difference-between-a-liveness-and-a-readiness-probe-in-kubernetes)
- [80: What is a smoke test?](#80-what-is-a-smoke-test)
- [81: What types of tests usually run in a CI pipeline?](#81-what-types-of-tests-usually-run-in-a-ci-pipeline)
- [82: What is the test pyramid?](#82-what-is-the-test-pyramid)
- [83: What is a flaky test?](#83-what-is-a-flaky-test)
- [84: What is shift left?](#84-what-is-shift-left)
- [85: What is DevSecOps?](#85-what-is-devsecops)
- [86: What is a dependency vulnerability scan?](#86-what-is-a-dependency-vulnerability-scan)
- [87: What is Dependabot or Renovate?](#87-what-is-dependabot-or-renovate)
- [88: What is the principle of least privilege?](#88-what-is-the-principle-of-least-privilege)
- [89: What is IAM?](#89-what-is-iam)
- [90: What is a bastion host?](#90-what-is-a-bastion-host)
- [91: What is a VPC?](#91-what-is-a-vpc)
- [92: What is the difference between a public and a private subnet?](#92-what-is-the-difference-between-a-public-and-a-private-subnet)
- [93: What is a security group?](#93-what-is-a-security-group)
- [94: What is SSH?](#94-what-is-ssh)
- [95: Which Linux skills does a DevOps engineer need?](#95-which-linux-skills-does-a-devops-engineer-need)
- [96: What is a cron job?](#96-what-is-a-cron-job)
- [97: What is a message queue and why is it used?](#97-what-is-a-message-queue-and-why-is-it-used)
- [98: What are DORA metrics?](#98-what-are-dora-metrics)
- [99: What is lead time for changes?](#99-what-is-lead-time-for-changes)
- [100: What is MTTR?](#100-what-is-mttr)
- [101: What is a runbook?](#101-what-is-a-runbook)
- [102: What is GitOps?](#102-what-is-gitops)
- [103: What is Argo CD?](#103-what-is-argo-cd)
- [104: What is a monorepo and a polyrepo?](#104-what-is-a-monorepo-and-a-polyrepo)
- [105: What is semantic versioning?](#105-what-is-semantic-versioning)
- [106: What are Conventional Commits?](#106-what-are-conventional-commits)
- [107: What is a Git tag used for in releases?](#107-what-is-a-git-tag-used-for-in-releases)
- [108: What is a pull request?](#108-what-is-a-pull-request)
- [109: What are branch protection rules?](#109-what-are-branch-protection-rules)
- [110: What is a self-hosted runner?](#110-what-is-a-self-hosted-runner)
- [111: What is caching in CI pipelines?](#111-what-is-caching-in-ci-pipelines)
- [112: What is a matrix build?](#112-what-is-a-matrix-build)
- [113: What is Jenkins?](#113-what-is-jenkins)
- [114: What is GitLab CI?](#114-what-is-gitlab-ci)
- [115: What is a preview environment?](#115-what-is-a-preview-environment)
- [116: What is immutable infrastructure?](#116-what-is-immutable-infrastructure)
- [117: What is configuration drift?](#117-what-is-configuration-drift)
- [118: What are pets vs cattle?](#118-what-are-pets-vs-cattle)
- [119: What is high availability?](#119-what-is-high-availability)
- [120: What is an availability zone?](#120-what-is-an-availability-zone)
- [121: What is disaster recovery?](#121-what-is-disaster-recovery)
- [122: What are RPO and RTO?](#122-what-are-rpo-and-rto)
- [123: Why should you test backups?](#123-why-should-you-test-backups)
- [124: What is a single point of failure?](#124-what-is-a-single-point-of-failure)
- [125: What is a sidecar container?](#125-what-is-a-sidecar-container)
- [126: What is a service mesh?](#126-what-is-a-service-mesh)
- [127: What is an ingress in Kubernetes?](#127-what-is-an-ingress-in-kubernetes)
- [128: What is the Kubernetes Gateway API?](#128-what-is-the-kubernetes-gateway-api)
- [129: What is a container orchestrator?](#129-what-is-a-container-orchestrator)
- [130: What is Amazon ECS?](#130-what-is-amazon-ecs)
- [131: What is a PaaS like Heroku, Render or Fly.io good for?](#131-what-is-a-paas-like-heroku-render-or-flyio-good-for)
- [132: What is a static site and how is it deployed?](#132-what-is-a-static-site-and-how-is-it-deployed)
- [133: What is a Makefile used for in DevOps?](#133-what-is-a-makefile-used-for-in-devops)
- [134: What is shell scripting used for in DevOps?](#134-what-is-shell-scripting-used-for-in-devops)
- [135: What is YAML and why is it everywhere in DevOps?](#135-what-is-yaml-and-why-is-it-everywhere-in-devops)
- [136: What is observability's role in DevOps?](#136-what-is-observabilitys-role-in-devops)
- [137: What is Prometheus?](#137-what-is-prometheus)
- [138: What is Grafana?](#138-what-is-grafana)
- [139: What is a dashboard and what makes a good one?](#139-what-is-a-dashboard-and-what-makes-a-good-one)
- [140: What is chaos engineering?](#140-what-is-chaos-engineering)
- [141: What is a "you build it, you run it" model?](#141-what-is-a-you-build-it-you-run-it-model)
- [142: What is platform engineering?](#142-what-is-platform-engineering)
- [143: What is an internal developer portal?](#143-what-is-an-internal-developer-portal)
- [144: What is the CNCF?](#144-what-is-the-cncf)
- [145: What does "cloud native" mean?](#145-what-does-cloud-native-mean)
- [146: What is a microservice?](#146-what-is-a-microservice)
- [147: What is a monolith and is it bad?](#147-what-is-a-monolith-and-is-it-bad)
- [148: What is cost awareness in DevOps (FinOps)?](#148-what-is-cost-awareness-in-devops-finops)
- [149: What are tags or labels on cloud resources used for?](#149-what-are-tags-or-labels-on-cloud-resources-used-for)
- [150: What skills make a good DevOps engineer?](#150-what-skills-make-a-good-devops-engineer)

### Moderate Questions (151-300)

- [151: How would you design a CI/CD pipeline for a Node.js API that runs on Kubernetes?](#151-how-would-you-design-a-cicd-pipeline-for-a-nodejs-api-that-runs-on-kubernetes)
- [152: Why tag Docker images with the Git commit SHA instead of latest?](#152-why-tag-docker-images-with-the-git-commit-sha-instead-of-latest)
- [153: How do you speed up a slow CI pipeline?](#153-how-do-you-speed-up-a-slow-ci-pipeline)
- [154: How do you pass data between jobs in GitHub Actions?](#154-how-do-you-pass-data-between-jobs-in-github-actions)
- [155: What are reusable workflows and composite actions in GitHub Actions?](#155-what-are-reusable-workflows-and-composite-actions-in-github-actions)
- [156: How do you deploy from GitHub Actions to AWS without long-lived keys?](#156-how-do-you-deploy-from-github-actions-to-aws-without-long-lived-keys)
- [157: What are GitHub Actions environments used for?](#157-what-are-github-actions-environments-used-for)
- [158: How do you handle database migrations in a CI/CD pipeline?](#158-how-do-you-handle-database-migrations-in-a-cicd-pipeline)
- [159: What is the expand and contract pattern for schema changes?](#159-what-is-the-expand-and-contract-pattern-for-schema-changes)
- [160: How do you manage multiple environments with Terraform?](#160-how-do-you-manage-multiple-environments-with-terraform)
- [161: What is a Terraform module?](#161-what-is-a-terraform-module)
- [162: How do you store Terraform state safely for a team?](#162-how-do-you-store-terraform-state-safely-for-a-team)
- [163: What does terraform plan show and why run it in pull requests?](#163-what-does-terraform-plan-show-and-why-run-it-in-pull-requests)
- [164: What happens when a resource is changed outside Terraform?](#164-what-happens-when-a-resource-is-changed-outside-terraform)
- [165: How do you bring an existing resource under Terraform?](#165-how-do-you-bring-an-existing-resource-under-terraform)
- [166: What is the difference between Terraform and AWS CDK?](#166-what-is-the-difference-between-terraform-and-aws-cdk)
- [167: What does a small AWS CDK stack look like in TypeScript?](#167-what-does-a-small-aws-cdk-stack-look-like-in-typescript)
- [168: What is Pulumi?](#168-what-is-pulumi)
- [169: How do you keep a Docker image small?](#169-how-do-you-keep-a-docker-image-small)
- [170: What is a multi-stage Docker build?](#170-what-is-a-multi-stage-docker-build)
- [171: Why does the order of instructions in a Dockerfile matter?](#171-why-does-the-order-of-instructions-in-a-dockerfile-matter)
- [172: What is a .dockerignore file and what goes in it?](#172-what-is-a-dockerignore-file-and-what-goes-in-it)
- [173: Why should a container not run as root?](#173-why-should-a-container-not-run-as-root)
- [174: How should a Node.js app handle SIGTERM in a container?](#174-how-should-a-nodejs-app-handle-sigterm-in-a-container)
- [175: Why is running npm start as the container command a problem?](#175-why-is-running-npm-start-as-the-container-command-a-problem)
- [176: How do you set resource requests and limits in Kubernetes?](#176-how-do-you-set-resource-requests-and-limits-in-kubernetes)
- [177: How do you size Node.js heap in a container with memory limits?](#177-how-do-you-size-nodejs-heap-in-a-container-with-memory-limits)
- [178: What is the Horizontal Pod Autoscaler?](#178-what-is-the-horizontal-pod-autoscaler)
- [179: What is KEDA?](#179-what-is-keda)
- [180: What is the Cluster Autoscaler or Karpenter?](#180-what-is-the-cluster-autoscaler-or-karpenter)
- [181: What is a PodDisruptionBudget?](#181-what-is-a-poddisruptionbudget)
- [182: How do you configure a rolling update in a Kubernetes Deployment?](#182-how-do-you-configure-a-rolling-update-in-a-kubernetes-deployment)
- [183: How do you debug a Pod in CrashLoopBackOff?](#183-how-do-you-debug-a-pod-in-crashloopbackoff)
- [184: What does exit code 137 mean for a container?](#184-what-does-exit-code-137-mean-for-a-container)
- [185: What is the difference between a Deployment, a StatefulSet and a DaemonSet?](#185-what-is-the-difference-between-a-deployment-a-statefulset-and-a-daemonset)
- [186: What is a Kubernetes Job?](#186-what-is-a-kubernetes-job)
- [187: What is Kustomize?](#187-what-is-kustomize)
- [188: How do Helm values work across environments?](#188-how-do-helm-values-work-across-environments)
- [189: How does Argo CD know when to sync and what is self-heal?](#189-how-does-argo-cd-know-when-to-sync-and-what-is-self-heal)
- [190: What is the difference between push-based and pull-based deployment?](#190-what-is-the-difference-between-push-based-and-pull-based-deployment)
- [191: How do you promote a release from staging to production with GitOps?](#191-how-do-you-promote-a-release-from-staging-to-production-with-gitops)
- [192: How do you manage secrets with GitOps if everything is in Git?](#192-how-do-you-manage-secrets-with-gitops-if-everything-is-in-git)
- [193: How does HashiCorp Vault work at a high level?](#193-how-does-hashicorp-vault-work-at-a-high-level)
- [194: How do you load a secret from AWS Secrets Manager in Node.js?](#194-how-do-you-load-a-secret-from-aws-secrets-manager-in-nodejs)
- [195: What is secret rotation and how do you make it safe?](#195-what-is-secret-rotation-and-how-do-you-make-it-safe)
- [196: How do you scan a container image for vulnerabilities?](#196-how-do-you-scan-a-container-image-for-vulnerabilities)
- [197: How do you stop secrets from being committed to Git?](#197-how-do-you-stop-secrets-from-being-committed-to-git)
- [198: What is SAST, DAST and SCA?](#198-what-is-sast-dast-and-sca)
- [199: What is an SBOM?](#199-what-is-an-sbom)
- [200: How do you handle zero-downtime deploys for a Node.js app behind a load balancer?](#200-how-do-you-handle-zero-downtime-deploys-for-a-nodejs-app-behind-a-load-balancer)
- [201: Why can a Pod get traffic after it receives SIGTERM, and how do you fix it?](#201-why-can-a-pod-get-traffic-after-it-receives-sigterm-and-how-do-you-fix-it)
- [202: How do you set up alerting that doesn't wake people up for nothing?](#202-how-do-you-set-up-alerting-that-doesnt-wake-people-up-for-nothing)
- [203: What is an SLO burn rate alert?](#203-what-is-an-slo-burn-rate-alert)
- [204: What does a basic Prometheus alert rule look like?](#204-what-does-a-basic-prometheus-alert-rule-look-like)
- [205: What is Alertmanager?](#205-what-is-alertmanager)
- [206: How do you collect logs from containers in Kubernetes?](#206-how-do-you-collect-logs-from-containers-in-kubernetes)
- [207: Why should apps log in JSON?](#207-why-should-apps-log-in-json)
- [208: What is a correlation ID or request ID?](#208-what-is-a-correlation-id-or-request-id)
- [209: What is distributed tracing used for in DevOps?](#209-what-is-distributed-tracing-used-for-in-devops)
- [210: What are the golden signals?](#210-what-are-the-golden-signals)
- [211: How do you write a good incident response process?](#211-how-do-you-write-a-good-incident-response-process)
- [212: What does an incident commander do?](#212-what-does-an-incident-commander-do)
- [213: Why mitigate first and find the root cause later?](#213-why-mitigate-first-and-find-the-root-cause-later)
- [214: What is a status page?](#214-what-is-a-status-page)
- [215: How do you measure DORA metrics in practice?](#215-how-do-you-measure-dora-metrics-in-practice)
- [216: What can go wrong when teams chase DORA metrics as targets?](#216-what-can-go-wrong-when-teams-chase-dora-metrics-as-targets)
- [217: How do feature flags help decouple deploy from release?](#217-how-do-feature-flags-help-decouple-deploy-from-release)
- [218: What are the risks of feature flags?](#218-what-are-the-risks-of-feature-flags)
- [219: What is OpenFeature?](#219-what-is-openfeature)
- [220: How would you set up a blue-green deploy on AWS?](#220-how-would-you-set-up-a-blue-green-deploy-on-aws)
- [221: What is Argo Rollouts?](#221-what-is-argo-rollouts)
- [222: What is progressive delivery?](#222-what-is-progressive-delivery)
- [223: How do you choose between Docker Compose, ECS and Kubernetes?](#223-how-do-you-choose-between-docker-compose-ecs-and-kubernetes)
- [224: What is Google Cloud Run?](#224-what-is-google-cloud-run)
- [225: How do you handle config differences between environments without drift?](#225-how-do-you-handle-config-differences-between-environments-without-drift)
- [226: How do you make a deployment pipeline auditable?](#226-how-do-you-make-a-deployment-pipeline-auditable)
- [227: What is artifact signing and why use Sigstore Cosign?](#227-what-is-artifact-signing-and-why-use-sigstore-cosign)
- [228: What is SLSA?](#228-what-is-slsa)
- [229: How do you enforce policies in Kubernetes?](#229-how-do-you-enforce-policies-in-kubernetes)
- [230: What are Pod Security Standards?](#230-what-are-pod-security-standards)
- [231: What is RBAC in Kubernetes?](#231-what-is-rbac-in-kubernetes)
- [232: How do Pods get AWS permissions safely on EKS?](#232-how-do-pods-get-aws-permissions-safely-on-eks)
- [233: What is a NetworkPolicy?](#233-what-is-a-networkpolicy)
- [234: How do you upgrade a Kubernetes cluster safely?](#234-how-do-you-upgrade-a-kubernetes-cluster-safely)
- [235: What is cordon and drain?](#235-what-is-cordon-and-drain)
- [236: What are taints and tolerations?](#236-what-are-taints-and-tolerations)
- [237: What is pod anti-affinity or topology spread used for?](#237-what-is-pod-anti-affinity-or-topology-spread-used-for)
- [238: How do persistent volumes work in Kubernetes?](#238-how-do-persistent-volumes-work-in-kubernetes)
- [239: When should you run a database in Kubernetes vs use a managed service?](#239-when-should-you-run-a-database-in-kubernetes-vs-use-a-managed-service)
- [240: What is blue-green for databases and why is it hard?](#240-what-is-blue-green-for-databases-and-why-is-it-hard)
- [241: How do you handle long-running background jobs during deploys?](#241-how-do-you-handle-long-running-background-jobs-during-deploys)
- [242: What does idempotent mean and why does it matter in DevOps?](#242-what-does-idempotent-mean-and-why-does-it-matter-in-devops)
- [243: How do you structure Git repos for apps and their deployment config?](#243-how-do-you-structure-git-repos-for-apps-and-their-deployment-config)
- [244: What is the strangler fig pattern?](#244-what-is-the-strangler-fig-pattern)
- [245: How do you handle logs that contain personal data?](#245-how-do-you-handle-logs-that-contain-personal-data)
- [246: What is the difference between a rollback and a roll forward?](#246-what-is-the-difference-between-a-rollback-and-a-roll-forward)
- [247: When is rolling back not safe?](#247-when-is-rolling-back-not-safe)
- [248: What is a canary analysis?](#248-what-is-a-canary-analysis)
- [249: What is a deployment freeze and when is it used?](#249-what-is-a-deployment-freeze-and-when-is-it-used)
- [250: How do you manage cloud accounts for many teams?](#250-how-do-you-manage-cloud-accounts-for-many-teams)
- [251: What is a landing zone?](#251-what-is-a-landing-zone)
- [252: How do you reduce cloud costs without hurting reliability?](#252-how-do-you-reduce-cloud-costs-without-hurting-reliability)
- [253: What are spot instances and when are they safe to use?](#253-what-are-spot-instances-and-when-are-they-safe-to-use)
- [254: How do you write a good runbook?](#254-how-do-you-write-a-good-runbook)
- [255: What is a game day?](#255-what-is-a-game-day)
- [256: How do you handle on-call fairly and sustainably?](#256-how-do-you-handle-on-call-fairly-and-sustainably)
- [257: How do you set an SLO for a new service?](#257-how-do-you-set-an-slo-for-a-new-service)
- [258: How do you calculate an availability SLI from Prometheus metrics?](#258-how-do-you-calculate-an-availability-sli-from-prometheus-metrics)
- [259: What is a synthetic check?](#259-what-is-a-synthetic-check)
- [260: What is real user monitoring (RUM)?](#260-what-is-real-user-monitoring-rum)
- [261: How do you choose between a hosted observability tool and self-hosting?](#261-how-do-you-choose-between-a-hosted-observability-tool-and-self-hosting)
- [262: How do you build a Node.js app once and run it on different architectures?](#262-how-do-you-build-a-nodejs-app-once-and-run-it-on-different-architectures)
- [263: How do you test infrastructure code?](#263-how-do-you-test-infrastructure-code)
- [264: What are the common causes of failed deployments?](#264-what-are-the-common-causes-of-failed-deployments)
- [265: How do you handle a "works on my machine" problem?](#265-how-do-you-handle-a-works-on-my-machine-problem)
- [266: What is a dev container?](#266-what-is-a-dev-container)
- [267: How do you version and release a Node.js library in CI?](#267-how-do-you-version-and-release-a-nodejs-library-in-ci)
- [268: What is npm provenance or trusted publishing?](#268-what-is-npm-provenance-or-trusted-publishing)
- [269: How do you protect a CI/CD system from supply chain attacks?](#269-how-do-you-protect-a-cicd-system-from-supply-chain-attacks)
- [270: Why is pull_request_target dangerous in GitHub Actions?](#270-why-is-pull_request_target-dangerous-in-github-actions)
- [271: How do you handle shared libraries across many services' pipelines?](#271-how-do-you-handle-shared-libraries-across-many-services-pipelines)
- [272: What is the difference between ClusterIP, NodePort and LoadBalancer services?](#272-what-is-the-difference-between-clusterip-nodeport-and-loadbalancer-services)
- [273: How do you expose a Node.js app on Kubernetes with HTTPS?](#273-how-do-you-expose-a-nodejs-app-on-kubernetes-with-https)
- [274: What is ExternalDNS?](#274-what-is-externaldns)
- [275: How do you troubleshoot high latency in production?](#275-how-do-you-troubleshoot-high-latency-in-production)
- [276: What is event loop lag in Node.js and why monitor it?](#276-what-is-event-loop-lag-in-nodejs-and-why-monitor-it)
- [277: How do you expose Prometheus metrics from a Node.js app?](#277-how-do-you-expose-prometheus-metrics-from-a-nodejs-app)
- [278: Why should you avoid high-cardinality labels in metrics?](#278-why-should-you-avoid-high-cardinality-labels-in-metrics)
- [279: How do you manage log volume and cost?](#279-how-do-you-manage-log-volume-and-cost)
- [280: How do you handle configuration for feature rollouts per region?](#280-how-do-you-handle-configuration-for-feature-rollouts-per-region)
- [281: What is blast radius and how do you reduce it?](#281-what-is-blast-radius-and-how-do-you-reduce-it)
- [282: What are timeouts, retries and circuit breakers?](#282-what-are-timeouts-retries-and-circuit-breakers)
- [283: How do you add a timeout and retries to a fetch call in Node.js?](#283-how-do-you-add-a-timeout-and-retries-to-a-fetch-call-in-nodejs)
- [284: What is a "thundering herd" and how do you avoid it?](#284-what-is-a-thundering-herd-and-how-do-you-avoid-it)
- [285: What is rate limiting and where do you put it?](#285-what-is-rate-limiting-and-where-do-you-put-it)
- [286: What is a WAF?](#286-what-is-a-waf)
- [287: How do you handle DNS changes safely during migrations?](#287-how-do-you-handle-dns-changes-safely-during-migrations)
- [288: What is the difference between L4 and L7 load balancing?](#288-what-is-the-difference-between-l4-and-l7-load-balancing)
- [289: What is connection draining?](#289-what-is-connection-draining)
- [290: How do you manage SSH access to many servers?](#290-how-do-you-manage-ssh-access-to-many-servers)
- [291: What is observability-driven development?](#291-what-is-observability-driven-development)
- [292: How do you handle a failing deploy at 5 PM on Friday?](#292-how-do-you-handle-a-failing-deploy-at-5-pm-on-friday)
- [293: What is configuration as code beyond infrastructure?](#293-what-is-configuration-as-code-beyond-infrastructure)
- [294: How do you migrate an app from VMs to containers?](#294-how-do-you-migrate-an-app-from-vms-to-containers)
- [295: What is a sidecar-less approach to observability in Kubernetes?](#295-what-is-a-sidecar-less-approach-to-observability-in-kubernetes)
- [296: What is eBPF and why do DevOps tools use it?](#296-what-is-ebpf-and-why-do-devops-tools-use-it)
- [297: How do you keep base images patched?](#297-how-do-you-keep-base-images-patched)
- [298: What are distroless images?](#298-what-are-distroless-images)
- [299: How do you document infrastructure for a team?](#299-how-do-you-document-infrastructure-for-a-team)
- [300: What is an architecture decision record (ADR)?](#300-what-is-an-architecture-decision-record-adr)

### Advanced Questions (301-450)

- [301: How would you design a deployment platform for 50 microservice teams?](#301-how-would-you-design-a-deployment-platform-for-50-microservice-teams)
- [302: How does the Kubernetes control plane work?](#302-how-does-the-kubernetes-control-plane-work)
- [303: What is the reconciliation loop and why is it central to Kubernetes and GitOps?](#303-what-is-the-reconciliation-loop-and-why-is-it-central-to-kubernetes-and-gitops)
- [304: What happens step by step when you run kubectl apply on a Deployment?](#304-what-happens-step-by-step-when-you-run-kubectl-apply-on-a-deployment)
- [305: What is server-side apply and why does it matter?](#305-what-is-server-side-apply-and-why-does-it-matter)
- [306: How do you write a Kubernetes operator and when is it worth it?](#306-how-do-you-write-a-kubernetes-operator-and-when-is-it-worth-it)
- [307: What is etcd's role and how do you protect it?](#307-what-is-etcds-role-and-how-do-you-protect-it)
- [308: How does Kubernetes Service networking work under the hood?](#308-how-does-kubernetes-service-networking-work-under-the-hood)
- [309: How do you debug intermittent DNS failures in Kubernetes?](#309-how-do-you-debug-intermittent-dns-failures-in-kubernetes)
- [310: What is CPU throttling in containers and how do you spot it?](#310-what-is-cpu-throttling-in-containers-and-how-do-you-spot-it)
- [311: Why do many teams not set CPU limits but always set memory limits?](#311-why-do-many-teams-not-set-cpu-limits-but-always-set-memory-limits)
- [312: What are Kubernetes QoS classes?](#312-what-are-kubernetes-qos-classes)
- [313: How would you run a multi-tenant Kubernetes cluster safely?](#313-how-would-you-run-a-multi-tenant-kubernetes-cluster-safely)
- [314: How do you handle a multi-cluster setup?](#314-how-do-you-handle-a-multi-cluster-setup)
- [315: What are Argo CD ApplicationSets?](#315-what-are-argo-cd-applicationsets)
- [316: How do you design a Git repository layout for GitOps at scale?](#316-how-do-you-design-a-git-repository-layout-for-gitops-at-scale)
- [317: How do you handle Helm chart drift and secrets in Argo CD?](#317-how-do-you-handle-helm-chart-drift-and-secrets-in-argo-cd)
- [318: What is the difference between Argo CD and Flux?](#318-what-is-the-difference-between-argo-cd-and-flux)
- [319: How do you do safe Terraform applies at scale?](#319-how-do-you-do-safe-terraform-applies-at-scale)
- [320: How do you refactor Terraform code without destroying resources?](#320-how-do-you-refactor-terraform-code-without-destroying-resources)
- [321: What is a Terraform provider version lock and why commit it?](#321-what-is-a-terraform-provider-version-lock-and-why-commit-it)
- [322: How do you handle secrets in Terraform state?](#322-how-do-you-handle-secrets-in-terraform-state)
- [323: How do you design CI/CD for a monorepo with dozens of services?](#323-how-do-you-design-cicd-for-a-monorepo-with-dozens-of-services)
- [324: How do you make builds reproducible?](#324-how-do-you-make-builds-reproducible)
- [325: What are the risks of long-lived CI credentials and how do you remove them?](#325-what-are-the-risks-of-long-lived-ci-credentials-and-how-do-you-remove-them)
- [326: How do you secure self-hosted runners?](#326-how-do-you-secure-self-hosted-runners)
- [327: How do you verify an image is signed before it runs in Kubernetes?](#327-how-do-you-verify-an-image-is-signed-before-it-runs-in-kubernetes)
- [328: How would you respond to a compromised npm dependency in your supply chain?](#328-how-would-you-respond-to-a-compromised-npm-dependency-in-your-supply-chain)
- [329: What is a software supply chain attack, and name a few real types?](#329-what-is-a-software-supply-chain-attack-and-name-a-few-real-types)
- [330: How does dependency confusion work and how do you prevent it?](#330-how-does-dependency-confusion-work-and-how-do-you-prevent-it)
- [331: How do you design a zero-trust network for internal services?](#331-how-do-you-design-a-zero-trust-network-for-internal-services)
- [332: What is SPIFFE?](#332-what-is-spiffe)
- [333: How would you design a disaster recovery plan for a web app in one AWS region?](#333-how-would-you-design-a-disaster-recovery-plan-for-a-web-app-in-one-aws-region)
- [334: What makes active-active multi-region hard?](#334-what-makes-active-active-multi-region-hard)
- [335: What is cell-based architecture?](#335-what-is-cell-based-architecture)
- [336: How do you deploy safely to a cell-based or multi-region system?](#336-how-do-you-deploy-safely-to-a-cell-based-or-multi-region-system)
- [337: What is static stability?](#337-what-is-static-stability)
- [338: What are the main failure modes of retries in distributed systems?](#338-what-are-the-main-failure-modes-of-retries-in-distributed-systems)
- [339: How do you design idempotent APIs for safe retries?](#339-how-do-you-design-idempotent-apis-for-safe-retries)
- [340: What is load shedding?](#340-what-is-load-shedding)
- [341: How do you prevent a cascading failure?](#341-how-do-you-prevent-a-cascading-failure)
- [342: How do you handle a slow memory leak in a Node.js service in production?](#342-how-do-you-handle-a-slow-memory-leak-in-a-nodejs-service-in-production)
- [343: How do you do capacity planning for a service?](#343-how-do-you-do-capacity-planning-for-a-service)
- [344: How would you load test before a major launch?](#344-how-would-you-load-test-before-a-major-launch)
- [345: How do you run chaos experiments safely?](#345-how-do-you-run-chaos-experiments-safely)
- [346: How do you choose SLO windows and alerting thresholds together?](#346-how-do-you-choose-slo-windows-and-alerting-thresholds-together)
- [347: What does a multi-window burn rate alert look like in PromQL?](#347-what-does-a-multi-window-burn-rate-alert-look-like-in-promql)
- [348: How do you set SLOs for a service with dependencies that have lower SLOs?](#348-how-do-you-set-slos-for-a-service-with-dependencies-that-have-lower-slos)
- [349: What are SLO-based release policies?](#349-what-are-slo-based-release-policies)
- [350: How do you reduce alert fatigue in a large organization?](#350-how-do-you-reduce-alert-fatigue-in-a-large-organization)
- [351: How do you run an effective postmortem process across teams?](#351-how-do-you-run-an-effective-postmortem-process-across-teams)
- [352: Why is "root cause" a misleading term?](#352-why-is-root-cause-a-misleading-term)
- [353: How do you measure developer experience on a platform?](#353-how-do-you-measure-developer-experience-on-a-platform)
- [354: How do you handle a platform migration (for example Jenkins to GitHub Actions) for 200 repos?](#354-how-do-you-handle-a-platform-migration-for-example-jenkins-to-github-actions-for-200-repos)
- [355: How do you design environments for fast feedback without huge cost?](#355-how-do-you-design-environments-for-fast-feedback-without-huge-cost)
- [356: How do you test a change that depends on production data shape?](#356-how-do-you-test-a-change-that-depends-on-production-data-shape)
- [357: How do you safely run a large data backfill in production?](#357-how-do-you-safely-run-a-large-data-backfill-in-production)
- [358: How do you handle zero-downtime migrations for a big table?](#358-how-do-you-handle-zero-downtime-migrations-for-a-big-table)
- [359: What is the outbox pattern and why does it matter for deployments?](#359-what-is-the-outbox-pattern-and-why-does-it-matter-for-deployments)
- [360: How do you version message formats between services that deploy independently?](#360-how-do-you-version-message-formats-between-services-that-deploy-independently)
- [361: How do you design a rollback strategy for a release that includes infrastructure, app and data changes?](#361-how-do-you-design-a-rollback-strategy-for-a-release-that-includes-infrastructure-app-and-data-changes)
- [362: How do you investigate "it got slow after the last deploy" when nothing obvious changed?](#362-how-do-you-investigate-it-got-slow-after-the-last-deploy-when-nothing-obvious-changed)
- [363: How do you profile a Node.js service in production safely?](#363-how-do-you-profile-a-nodejs-service-in-production-safely)
- [364: What is continuous profiling?](#364-what-is-continuous-profiling)
- [365: How do you scale Prometheus for a large organization?](#365-how-do-you-scale-prometheus-for-a-large-organization)
- [366: How do you design log storage that is affordable at terabytes per day?](#366-how-do-you-design-log-storage-that-is-affordable-at-terabytes-per-day)
- [367: How do you correlate logs, metrics and traces?](#367-how-do-you-correlate-logs-metrics-and-traces)
- [368: How does the OpenTelemetry Collector fit into a DevOps architecture?](#368-how-does-the-opentelemetry-collector-fit-into-a-devops-architecture)
- [369: What is tail-based sampling and what does it cost operationally?](#369-what-is-tail-based-sampling-and-what-does-it-cost-operationally)
- [370: How do you keep observability costs under control?](#370-how-do-you-keep-observability-costs-under-control)
- [371: How do you design on-call for a global team?](#371-how-do-you-design-on-call-for-a-global-team)
- [372: What is a "sev" level system and how do you define it?](#372-what-is-a-sev-level-system-and-how-do-you-define-it)
- [373: How do you handle security incidents differently from normal outages?](#373-how-do-you-handle-security-incidents-differently-from-normal-outages)
- [374: How would you respond if AWS keys were leaked in a public repo?](#374-how-would-you-respond-if-aws-keys-were-leaked-in-a-public-repo)
- [375: How do you design IAM for a large AWS organization?](#375-how-do-you-design-iam-for-a-large-aws-organization)
- [376: What are service control policies?](#376-what-are-service-control-policies)
- [377: How do you audit infrastructure for compliance continuously?](#377-how-do-you-audit-infrastructure-for-compliance-continuously)
- [378: How do you handle secrets for workloads across multiple clouds?](#378-how-do-you-handle-secrets-for-workloads-across-multiple-clouds)
- [379: How do you manage TLS certificates at scale?](#379-how-do-you-manage-tls-certificates-at-scale)
- [380: How do you design a CI system that handles thousands of jobs per hour?](#380-how-do-you-design-a-ci-system-that-handles-thousands-of-jobs-per-hour)
- [381: What is a merge queue and why use it?](#381-what-is-a-merge-queue-and-why-use-it)
- [382: How do you keep main always green in a busy repo?](#382-how-do-you-keep-main-always-green-in-a-busy-repo)
- [383: How do you handle flaky tests at scale?](#383-how-do-you-handle-flaky-tests-at-scale)
- [384: How do you decide between a service mesh and a library-based approach for resilience?](#384-how-do-you-decide-between-a-service-mesh-and-a-library-based-approach-for-resilience)
- [385: What changed with Istio ambient mode?](#385-what-changed-with-istio-ambient-mode)
- [386: How do you approach Kubernetes cost optimization?](#386-how-do-you-approach-kubernetes-cost-optimization)
- [387: What is the Vertical Pod Autoscaler and its trade-offs?](#387-what-is-the-vertical-pod-autoscaler-and-its-trade-offs)
- [388: What is in-place Pod resize?](#388-what-is-in-place-pod-resize)
- [389: How do you handle large Node.js app startup time in Kubernetes?](#389-how-do-you-handle-large-nodejs-app-startup-time-in-kubernetes)
- [390: What is a startup probe?](#390-what-is-a-startup-probe)
- [391: Why should liveness probes not check dependencies?](#391-why-should-liveness-probes-not-check-dependencies)
- [392: How do you design health check endpoints correctly?](#392-how-do-you-design-health-check-endpoints-correctly)
- [393: How do you run database migrations safely in Kubernetes?](#393-how-do-you-run-database-migrations-safely-in-kubernetes)
- [394: How do you handle stateful WebSocket connections during deploys?](#394-how-do-you-handle-stateful-websocket-connections-during-deploys)
- [395: How do you safely change a load balancer or ingress controller in production?](#395-how-do-you-safely-change-a-load-balancer-or-ingress-controller-in-production)
- [396: What is the impact of NAT gateways on cost and reliability, and how do you reduce it?](#396-what-is-the-impact-of-nat-gateways-on-cost-and-reliability-and-how-do-you-reduce-it)
- [397: How do you design network connectivity between many VPCs and on-prem?](#397-how-do-you-design-network-connectivity-between-many-vpcs-and-on-prem)
- [398: How do you avoid IP address exhaustion in Kubernetes on AWS?](#398-how-do-you-avoid-ip-address-exhaustion-in-kubernetes-on-aws)
- [399: How do you make IaC changes safe for networks and DNS, which can cause big outages?](#399-how-do-you-make-iac-changes-safe-for-networks-and-dns-which-can-cause-big-outages)
- [400: How do you test disaster recovery realistically?](#400-how-do-you-test-disaster-recovery-realistically)
- [401: How would you migrate a monolith deployment from manual releases to continuous delivery?](#401-how-would-you-migrate-a-monolith-deployment-from-manual-releases-to-continuous-delivery)
- [402: How do you handle compliance requirements like separation of duties in CD?](#402-how-do-you-handle-compliance-requirements-like-separation-of-duties-in-cd)
- [403: How do you design pipelines for regulated environments (finance, health)?](#403-how-do-you-design-pipelines-for-regulated-environments-finance-health)
- [404: What is break-glass access?](#404-what-is-break-glass-access)
- [405: How would you introduce DevOps practices in a company with separate dev and ops teams?](#405-how-would-you-introduce-devops-practices-in-a-company-with-separate-dev-and-ops-teams)
- [406: What are team topologies and how do they relate to DevOps?](#406-what-are-team-topologies-and-how-do-they-relate-to-devops)
- [407: How do you measure the success of a platform team?](#407-how-do-you-measure-the-success-of-a-platform-team)
- [408: What is a golden path?](#408-what-is-a-golden-path)
- [409: How do you design a self-service environment provisioning system?](#409-how-do-you-design-a-self-service-environment-provisioning-system)
- [410: What is Crossplane?](#410-what-is-crossplane)
- [411: How do you handle the bus factor for infrastructure knowledge?](#411-how-do-you-handle-the-bus-factor-for-infrastructure-knowledge)
- [412: How do you design for cloud provider outages?](#412-how-do-you-design-for-cloud-provider-outages)
- [413: What is a control plane vs data plane dependency in cloud services?](#413-what-is-a-control-plane-vs-data-plane-dependency-in-cloud-services)
- [414: How would you handle a full outage of your CI/CD system?](#414-how-would-you-handle-a-full-outage-of-your-cicd-system)
- [415: How do you keep build artifacts and dependencies available if public registries go down?](#415-how-do-you-keep-build-artifacts-and-dependencies-available-if-public-registries-go-down)
- [416: How do you handle Docker Hub rate limits?](#416-how-do-you-handle-docker-hub-rate-limits)
- [417: How does a container runtime isolate processes?](#417-how-does-a-container-runtime-isolate-processes)
- [418: How do you harden containers in Kubernetes?](#418-how-do-you-harden-containers-in-kubernetes)
- [419: What is runtime security monitoring?](#419-what-is-runtime-security-monitoring)
- [420: How do you design a secrets architecture that survives a compromise of one service?](#420-how-do-you-design-a-secrets-architecture-that-survives-a-compromise-of-one-service)
- [421: What is envelope encryption?](#421-what-is-envelope-encryption)
- [422: How do you approach backups for Kubernetes clusters?](#422-how-do-you-approach-backups-for-kubernetes-clusters)
- [423: How do you design logging for audit purposes?](#423-how-do-you-design-logging-for-audit-purposes)
- [424: How do you enforce that all infrastructure changes go through IaC?](#424-how-do-you-enforce-that-all-infrastructure-changes-go-through-iac)
- [425: How would you design a rollout of a new Node.js major version across 100 services?](#425-how-would-you-design-a-rollout-of-a-new-nodejs-major-version-across-100-services)
- [426: How do you decide what to automate first?](#426-how-do-you-decide-what-to-automate-first)
- [427: When is automation dangerous?](#427-when-is-automation-dangerous)
- [428: How do you handle a very large Terraform plan that takes 30 minutes?](#428-how-do-you-handle-a-very-large-terraform-plan-that-takes-30-minutes)
- [429: How do you handle dependencies between Terraform stacks?](#429-how-do-you-handle-dependencies-between-terraform-stacks)
- [430: What is the difference between Terraform, Crossplane and Pulumi for platform teams?](#430-what-is-the-difference-between-terraform-crossplane-and-pulumi-for-platform-teams)
- [431: How would you build an internal tool in Node.js to check deploy health automatically?](#431-how-would-you-build-an-internal-tool-in-nodejs-to-check-deploy-health-automatically)
- [432: How do you choose between building and buying DevOps tooling?](#432-how-do-you-choose-between-building-and-buying-devops-tooling)
- [433: How do you avoid vendor lock-in with cloud services?](#433-how-do-you-avoid-vendor-lock-in-with-cloud-services)
- [434: How do you evaluate the reliability impact of a new architecture proposal?](#434-how-do-you-evaluate-the-reliability-impact-of-a-new-architecture-proposal)
- [435: What is a pre-mortem?](#435-what-is-a-pre-mortem)
- [436: How would you design observability for a new microservices system from scratch?](#436-how-would-you-design-observability-for-a-new-microservices-system-from-scratch)
- [437: How do you trace a request across async boundaries like queues?](#437-how-do-you-trace-a-request-across-async-boundaries-like-queues)
- [438: How do you handle time-sensitive operational data like clock drift?](#438-how-do-you-handle-time-sensitive-operational-data-like-clock-drift)
- [439: How do you approach performance regressions in CI?](#439-how-do-you-approach-performance-regressions-in-ci)
- [440: How do you handle configuration changes as carefully as code changes?](#440-how-do-you-handle-configuration-changes-as-carefully-as-code-changes)
- [441: How do you prevent a bad config from being pushed globally at once?](#441-how-do-you-prevent-a-bad-config-from-being-pushed-globally-at-once)
- [442: How do you design a feature flag system for high reliability?](#442-how-do-you-design-a-feature-flag-system-for-high-reliability)
- [443: How do you safely retire an old service?](#443-how-do-you-safely-retire-an-old-service)
- [444: What is a brownout in the context of deprecation?](#444-what-is-a-brownout-in-the-context-of-deprecation)
- [445: How do you handle observability for third-party dependencies you don't control?](#445-how-do-you-handle-observability-for-third-party-dependencies-you-dont-control)
- [446: How do you design a system to be easy to operate?](#446-how-do-you-design-a-system-to-be-easy-to-operate)
- [447: What is the difference between reliability and resilience?](#447-what-is-the-difference-between-reliability-and-resilience)
- [448: How do you balance speed of delivery and stability?](#448-how-do-you-balance-speed-of-delivery-and-stability)
- [449: What are common anti-patterns when companies "adopt DevOps"?](#449-what-are-common-anti-patterns-when-companies-adopt-devops)
- [450: Describe a production incident you handled and what you learned.](#450-describe-a-production-incident-you-handled-and-what-you-learned)

---

# Easy Questions (1-150)

## 1: What is DevOps?

DevOps is a way of working where the people who build software and the people who run it work as one team. The goal is to ship changes often, safely and with less manual work. It mixes culture (shared ownership), practices (CI/CD, infrastructure as code, monitoring) and tools (Git, pipelines, containers, cloud).

## 2: What problem did DevOps try to solve?

Before DevOps, developers wrote code and "threw it over the wall" to an operations team that deployed and ran it. Releases were rare, big and risky, and when something broke each side blamed the other. DevOps removes that wall so the same team owns a change from commit to production.

## 3: Is DevOps a job title, a tool or a culture?

It started as a culture and a set of practices, not a tool. In real life many companies also use "DevOps engineer" as a job title for people who build pipelines, infrastructure and tooling. A good answer in an interview is: DevOps is mainly culture and practices, and tools support them.

## 4: What does CALMS stand for?

CALMS is a simple model to describe DevOps:

- **Culture**: shared ownership and trust between teams
- **Automation**: automate builds, tests, deploys and infrastructure
- **Lean**: small batches, remove waste, fast feedback
- **Measurement**: measure delivery and system health
- **Sharing**: share knowledge, tools and lessons from incidents

## 5: What are the "three ways" of DevOps?

They come from the book "The Phoenix Project" and "The DevOps Handbook":

1. **Flow**: make work move fast from dev to production (small batches, CI/CD).
2. **Feedback**: get fast feedback from production back to dev (monitoring, alerts, tests).
3. **Continuous learning**: experiment, learn from failures and improve all the time.

## 6: What is continuous integration (CI)?

CI means every developer merges small changes into the main branch often, at least daily. Each merge triggers an automatic build and test run. If something breaks, the team finds out within minutes instead of weeks later during a big merge.

## 7: What is continuous delivery?

Continuous delivery means every change that passes the pipeline is ready to be released to production at any time. The final push to production may still be a manual button click. The main branch is always in a deployable state.

## 8: What is the difference between continuous delivery and continuous deployment?

In continuous delivery, a change is ready to release but a human decides when to deploy it. In continuous deployment, every change that passes all checks goes to production automatically with no manual step. Continuous deployment needs very good tests and monitoring.

## 9: What is a CI/CD pipeline?

A pipeline is an automated list of steps that runs when code changes. A typical one is: install dependencies, lint, run tests, build an artifact (for example a Docker image), push it to a registry, then deploy to staging and production. Tools include GitHub Actions, GitLab CI, Jenkins, CircleCI and Azure Pipelines.

## 10: What does a simple GitHub Actions workflow for a Node.js app look like?

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npm run lint
      - run: npm test
```

It runs on every push to `main` and on every pull request.

## 11: Why use npm ci instead of npm install in a pipeline?

`npm ci` installs exactly what is in `package-lock.json` and fails if the lockfile and `package.json` don't match. It also deletes `node_modules` first, so every build starts clean. That makes builds repeatable, which is what you want in CI.

## 12: What is a build artifact?

An artifact is the output of a build that you deploy, for example a Docker image, a zip file for a Lambda function, a JAR file or a folder of static files. The rule is "build once, deploy many": you build the artifact once and promote the same one through staging and production.

## 13: What is version control and why is it the base of DevOps?

Version control (almost always Git today) keeps the full history of every change to code and config. It lets teams work in parallel, review changes, and roll back. In DevOps, not only code but also infrastructure, pipelines and config live in Git, so everything is traceable.

## 14: What is trunk-based development?

Developers work on short-lived branches (hours or a day or two) and merge into one main branch ("trunk") often. Unfinished features hide behind feature flags. It avoids long-lived branches and painful merges, and it fits CI/CD well.

## 15: What is Git Flow and why is it less popular today?

Git Flow uses long-lived `develop` and `main` branches plus feature, release and hotfix branches. It made sense for software released every few months. For web apps that deploy many times a day it adds too many branches and merges, so most teams now use trunk-based development or GitHub Flow.

## 16: What is infrastructure as code (IaC)?

IaC means you describe servers, networks, databases and other infrastructure in code files instead of clicking in a web console. The files live in Git, get reviewed, and a tool creates or updates the real resources. Examples are Terraform, OpenTofu, AWS CloudFormation, AWS CDK and Pulumi.

## 17: What are the benefits of infrastructure as code?

- You can recreate an environment from scratch the same way every time.
- Changes are reviewed in pull requests like code.
- You have history and can roll back.
- Staging and production can be built from the same code, so they don't drift apart.
- It is faster than manual setup.

## 18: What is the difference between declarative and imperative IaC?

Declarative tools (Terraform, CloudFormation, Kubernetes YAML) let you describe the end state you want, and the tool figures out the steps. Imperative tools or scripts describe the steps one by one ("create this, then that"). Declarative is more common because the tool can compare current and desired state and only change what differs.

## 19: What is Terraform?

Terraform is an IaC tool from HashiCorp. You write `.tf` files in HCL to describe resources across many providers (AWS, GCP, Azure, Cloudflare, GitHub and more). `terraform plan` shows what will change, and `terraform apply` makes the changes. Since 2023 it uses the Business Source License, so the open-source fork OpenTofu exists too.

## 20: What is OpenTofu?

OpenTofu is an open-source fork of Terraform, managed by the Linux Foundation. It was created after HashiCorp changed Terraform's license in 2023. It uses the same HCL language and is mostly compatible, and it has added its own features like state encryption.

## 21: What is a Terraform state file?

The state file (`terraform.tfstate`) maps the resources in your code to real resources in the cloud. Terraform uses it to know what already exists and what needs to change. In teams it is stored remotely (for example in S3 or Terraform Cloud) with locking, so two people can't apply at the same time.

## 22: What is configuration management?

Configuration management tools set up software and settings on existing servers: install packages, write config files, start services. Ansible, Chef, Puppet and Salt are examples. With containers and immutable images it is used less than before, but Ansible is still common for VMs and network devices.

## 23: What is Ansible?

Ansible is an agentless configuration management tool. It connects to servers over SSH and runs tasks written in YAML playbooks. Because it needs no agent on the servers, it is easy to start with.

```yaml
- hosts: web
  become: true
  tasks:
    - name: Install nginx
      ansible.builtin.apt:
        name: nginx
        state: present
```

## 24: What is a container?

A container is a running process that is isolated from other processes and has its own filesystem, network and limits. It packages an app with everything it needs to run, so it behaves the same on a laptop, in CI and in production. Containers share the host's kernel, so they are much lighter than virtual machines.

## 25: What is the difference between a container and a virtual machine?

A VM runs a full guest operating system on top of a hypervisor, so it is heavy and slow to start. A container shares the host kernel and only packages the app and its libraries, so it starts in milliseconds to seconds and uses less memory. VMs give stronger isolation; containers give more density and speed.

## 26: What is Docker?

Docker is the most popular tool for building and running containers. You describe an image in a `Dockerfile`, build it with `docker build`, and run it with `docker run`. Docker images follow the OCI standard, so they also run on other runtimes like containerd and Podman.

## 27: What is a Docker image and what is a container?

An image is a read-only template made of layers: the base OS files, your dependencies and your code. A container is a running instance of an image with a thin writable layer on top. You can start many containers from one image.

## 28: What does a basic Dockerfile for a Node.js app look like?

```dockerfile
FROM node:24-slim
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
ENV NODE_ENV=production
USER node
EXPOSE 3000
CMD ["node", "server.js"]
```

Copying `package*.json` before the rest of the code lets Docker cache the `npm ci` layer when only the code changes.

## 29: What is a container registry?

A registry stores and serves container images. Examples are Docker Hub, GitHub Container Registry (ghcr.io), Amazon ECR, Google Artifact Registry and Azure Container Registry. Your pipeline pushes images to the registry and your servers or Kubernetes pull them from it.

## 30: What is Docker Compose?

Docker Compose runs multi-container apps from one `compose.yaml` file. It is mostly used for local development and simple setups, for example an API, a Postgres database and Redis together.

```yaml
services:
  api:
    build: .
    ports: ["3000:3000"]
    environment:
      DATABASE_URL: postgres://postgres:secret@db:5432/app
    depends_on: [db]
  db:
    image: postgres:17
    environment:
      POSTGRES_PASSWORD: secret
```

## 31: What is Kubernetes?

Kubernetes (K8s) is an open-source system that runs containers across a cluster of machines. You tell it what you want (for example "3 copies of this image, reachable on port 80") and it keeps that state: it schedules containers, restarts failed ones, scales them and routes traffic. Managed versions include EKS, GKE and AKS.

## 32: What is a Pod in Kubernetes?

A Pod is the smallest unit Kubernetes runs. It holds one or more containers that share the same network IP and can share volumes. Usually a Pod has one main container, and sometimes small helper containers (sidecars). You rarely create Pods directly; a Deployment creates them for you.

## 33: What is a Kubernetes Deployment?

A Deployment manages a set of identical Pods. You set the image and the number of replicas, and it creates a ReplicaSet that keeps that many Pods running. When you change the image, the Deployment does a rolling update and can roll back.

## 34: What is a Kubernetes Service?

Pods come and go and their IPs change. A Service gives a stable name and IP for a group of Pods selected by labels and load balances traffic between them. Types include `ClusterIP` (inside the cluster), `NodePort` and `LoadBalancer` (exposed outside).

## 35: What is kubectl?

`kubectl` is the command-line tool to talk to a Kubernetes cluster. Common commands:

```bash
kubectl get pods
kubectl describe pod api-7d9f8
kubectl logs api-7d9f8 -f
kubectl apply -f deployment.yaml
kubectl rollout undo deployment/api
```

## 36: What is a Kubernetes namespace?

A namespace is a way to split one cluster into separate groups of resources, for example `dev`, `staging` and `team-payments`. Names only have to be unique inside a namespace. You can also set resource quotas and access rules per namespace.

## 37: What is a ConfigMap and what is a Secret in Kubernetes?

A ConfigMap stores non-secret config like feature settings or URLs. A Secret stores sensitive values like passwords and API keys. Both can be passed to Pods as environment variables or mounted as files. Secrets are only base64-encoded by default, so you should turn on encryption at rest and limit who can read them.

## 38: What is Helm?

Helm is a package manager for Kubernetes. A Helm chart is a set of templated YAML files plus a `values.yaml` file with defaults. You install a chart with different values per environment, and Helm tracks releases so you can upgrade and roll back.

## 39: What is the cloud?

The cloud means renting computing resources (servers, storage, databases, networking) from a provider over the internet and paying for what you use. The big providers are AWS, Microsoft Azure and Google Cloud. It lets teams create infrastructure in minutes instead of buying hardware.

## 40: What are IaaS, PaaS and SaaS?

- **IaaS** (infrastructure as a service): you rent VMs, networks and disks and manage the OS yourself. Example: AWS EC2.
- **PaaS** (platform as a service): you give your code and the platform runs it. Examples: Heroku, Google App Engine, AWS Elastic Beanstalk.
- **SaaS** (software as a service): a finished app you just use. Examples: Gmail, Slack.

## 41: What is serverless?

Serverless means you run code or use services without managing servers. The provider handles scaling, patching and availability, and you usually pay per request or per use. AWS Lambda, Google Cloud Run functions and Azure Functions are serverless compute services.

## 42: What is an environment in software delivery?

An environment is a full copy of the app and its dependencies used for a purpose. Common ones are development, test, staging and production. Changes move through them, and each one should be as similar to production as possible so problems show up early.

## 43: What is a staging environment?

Staging is a copy of production used for the final checks before release. It should use the same kind of infrastructure, config and data shape as production. Teams run smoke tests, end-to-end tests and manual checks there.

## 44: What is monitoring?

Monitoring means collecting data about your systems (CPU, memory, error rate, response time, uptime) and alerting when something looks wrong. It tells you whether the system is healthy right now. Popular tools are Prometheus, Grafana, Datadog, New Relic and CloudWatch.

## 45: What is the difference between monitoring and observability?

Monitoring checks known problems with predefined dashboards and alerts. Observability is how well you can understand what is happening inside a system from its outputs (logs, metrics and traces), including problems you didn't predict. Good observability lets you ask new questions without shipping new code.

## 46: What are logs, metrics and traces?

- **Logs**: timestamped records of events, like "user 42 logged in" or an error stack trace.
- **Metrics**: numbers measured over time, like requests per second or memory used.
- **Traces**: the path of one request through many services, with timing for each step.

Together they are called the three pillars of observability.

## 47: What is an alert?

An alert is a notification sent when a rule is broken, for example "error rate above 5% for 5 minutes". It goes to a person or team through PagerDuty, Opsgenie, Slack or email. Good alerts are actionable: if it fires, someone needs to do something.

## 48: What is on-call?

On-call means a team member is responsible for responding to production alerts during a set period, often a week, including nights and weekends. In DevOps teams, developers often share on-call for the services they build. This gives them a strong reason to build reliable software.

## 49: What is an incident?

An incident is an unplanned event that hurts users or puts the service at risk, like an outage, very slow pages or data loss. Teams have an incident process: detect, respond, fix or mitigate, communicate, and then learn from it in a postmortem.

## 50: What is a postmortem?

A postmortem is a written review after an incident. It describes what happened, the timeline, the impact, the root causes and the actions to stop it from happening again. Good postmortems are blameless: they focus on systems and processes, not on who made a mistake.

## 51: What does "blameless" mean in a blameless postmortem?

It means the review assumes people acted in good faith with the information they had. Instead of asking "who broke it?", you ask "why did the system allow this to happen?". People share details honestly when they are not afraid of punishment, which leads to better fixes.

## 52: What is an SLA?

A service level agreement is a promise to customers about service quality, often in a contract, for example "99.9% uptime per month". If you miss it, there are penalties like refunds or credits. SLAs are usually looser than the internal targets the team aims for.

## 53: What is an SLO?

A service level objective is an internal target for a service, for example "99.9% of requests succeed in a 30-day window" or "95% of requests finish under 300 ms". Teams use SLOs to decide when reliability is good enough and when to slow down feature work.

## 54: What is an SLI?

A service level indicator is the actual measurement behind an SLO, for example "the percentage of HTTP requests that returned a non-5xx status" or "the percentage of requests faster than 300 ms". SLI is what you measure, SLO is the target, SLA is the promise to customers.

## 55: What is an error budget?

An error budget is how much unreliability your SLO allows. With a 99.9% monthly SLO, you can fail 0.1% of requests, which is about 43 minutes of full downtime per month. If you have budget left, you can ship faster and take risks; if you used it up, you focus on reliability.

## 56: What is uptime and how do "nines" work?

Uptime is the percentage of time a service is available. Each extra nine cuts allowed downtime by ten:

| Availability | Downtime per year | Downtime per month |
| ------------ | ----------------- | ------------------ |
| 99%          | ~3.65 days        | ~7.3 hours         |
| 99.9%        | ~8.8 hours        | ~43.8 minutes      |
| 99.99%       | ~52.6 minutes     | ~4.4 minutes       |
| 99.999%      | ~5.3 minutes      | ~26 seconds        |

## 57: What is SRE?

Site reliability engineering is Google's way of running production systems using software engineering. SREs set SLOs, manage error budgets, automate operations work and lead incident response. People often say "SRE is one way to implement DevOps".

## 58: What is toil?

Toil is manual, repetitive operations work that doesn't add lasting value, like restarting a stuck service by hand every week or creating user accounts manually. It grows with the size of the system. SRE teams try to keep toil low (Google suggests under 50% of time) by automating it.

## 59: What is a deployment?

A deployment is the act of putting a new version of software into an environment, for example copying a new Docker image to servers and switching traffic to it. Deploying and releasing are not the same: you can deploy code without releasing a feature to users if it is hidden behind a flag.

## 60: What is a rollback?

A rollback means going back to the previous working version after a bad deploy. In Kubernetes it can be `kubectl rollout undo`, on a platform it may be one click. Fast, tested rollbacks make deploys less scary.

## 61: What is a hotfix?

A hotfix is an urgent fix for a production bug that can't wait for the normal release cycle. In trunk-based teams it goes through the same pipeline, just with high priority. Skipping tests for hotfixes is a common way to cause a second incident.

## 62: What is a feature flag?

A feature flag (or feature toggle) is a switch in code that turns a feature on or off without a deploy. You can use it to hide unfinished work, release to a small group of users first, or turn off a broken feature fast. Tools include LaunchDarkly, Unleash, Flagsmith and OpenFeature-based SDKs.

## 63: What is blue-green deployment?

You run two identical environments: blue (current live version) and green (new version). You deploy to green, test it, then switch traffic from blue to green. If something goes wrong, you switch back to blue right away.

## 64: What is a canary deployment?

A canary deployment sends a small part of traffic (for example 5%) to the new version first. If its errors and latency look fine, you increase the share step by step until it gets 100%. If something breaks, only a few users are affected and you roll back.

## 65: What is a rolling deployment?

A rolling deployment replaces old instances with new ones a few at a time. At any moment both versions are running, and capacity stays mostly the same. It is the default update strategy for Kubernetes Deployments.

## 66: What is a load balancer?

A load balancer spreads incoming traffic over several servers or containers. It improves availability (if one server dies, traffic goes to others) and lets you scale out. Examples are AWS ALB and NLB, Google Cloud Load Balancing, NGINX and HAProxy.

## 67: What is horizontal and vertical scaling?

Vertical scaling (scale up) means giving one machine more CPU or memory. Horizontal scaling (scale out) means adding more machines or containers. Horizontal scaling has no hard upper limit and gives redundancy, but the app must be stateless or share state through a database or cache.

## 68: What is auto scaling?

Auto scaling adds or removes instances based on load, like CPU use or requests per second. AWS Auto Scaling groups, the Kubernetes Horizontal Pod Autoscaler and serverless platforms do this. It saves money at quiet times and keeps the app responsive at busy times.

## 69: What is a reverse proxy?

A reverse proxy sits in front of your app servers and forwards client requests to them. It can do TLS termination, caching, compression, rate limiting and load balancing. NGINX, Caddy, HAProxy, Traefik and Envoy are common.

## 70: What is DNS and why does a DevOps engineer care?

DNS turns names like `api.example.com` into IP addresses. DevOps engineers manage DNS records for services, use them for failover and blue-green switches, and debug problems caused by caching (TTL). Route 53, Cloudflare DNS and Google Cloud DNS are common providers.

## 71: What is a CDN?

A content delivery network caches content (images, JS, CSS, sometimes API responses) on servers close to users around the world. It makes pages load faster and takes load off your origin servers. Examples: Cloudflare, Amazon CloudFront, Fastly, Akamai.

## 72: What is TLS and how do you get certificates?

TLS encrypts traffic between clients and servers (HTTPS). You need a certificate from a certificate authority. Let's Encrypt gives free certificates, often automated with tools like cert-manager in Kubernetes or Caddy. Cloud providers also offer managed certificates, like AWS Certificate Manager.

## 73: What is a secret in DevOps?

A secret is any sensitive value like a password, API key, private key or token. Secrets should never be committed to Git or baked into images. They should be stored in a secret manager (AWS Secrets Manager, HashiCorp Vault, GCP Secret Manager) and given to apps at runtime.

## 74: Why should you never put secrets in Git?

Git keeps all history, so even if you delete a secret in a later commit, it is still in the history and in every clone. Bots scan public repos for keys within minutes. If a secret is committed, rotate it right away; deleting the commit is not enough.

## 75: What is the twelve-factor app?

The twelve-factor app is a list of best practices for building cloud apps. Some of the key ones: keep config in environment variables, treat backing services (databases, queues) as attached resources, keep processes stateless, write logs to stdout, and keep dev and prod as similar as possible. It still guides how apps are built for containers and PaaS.

## 76: Why keep configuration in environment variables?

The same build artifact can then run in every environment with different settings, and you don't need to rebuild to change config. It also keeps secrets out of the code. In Node.js you read them from `process.env`.

```js
const port = Number(process.env.PORT ?? 3000);
const dbUrl = process.env.DATABASE_URL;
if (!dbUrl) throw new Error("DATABASE_URL is required");
```

## 77: What does "stateless" mean for an app server?

A stateless server doesn't keep user data in its own memory or disk between requests. Sessions, files and caches live in shared services like Redis, a database or S3. This lets you add, remove or restart servers freely, which is needed for scaling and rolling deploys.

## 78: What is a health check?

A health check is an endpoint or command that tells the platform whether an instance is OK. Load balancers and Kubernetes call it and stop sending traffic to, or restart, instances that fail.

```js
app.get("/healthz", (req, res) => res.status(200).send("ok"));
```

## 79: What is the difference between a liveness and a readiness probe in Kubernetes?

A liveness probe checks if the container is still alive; if it fails, Kubernetes restarts the container. A readiness probe checks if the container can take traffic right now; if it fails, the Pod is removed from the Service endpoints but not restarted. For example, an app that is still warming up its cache should fail readiness, not liveness.

## 80: What is a smoke test?

A smoke test is a quick, basic check that the most important parts of an app work after a deploy, for example "home page returns 200" and "login works". It is not a full test suite. If smoke tests fail, the pipeline can stop or roll back right away.

## 81: What types of tests usually run in a CI pipeline?

- Linting and formatting checks
- Unit tests
- Integration tests (with a real database in a container, for example)
- Security scans (dependencies, secrets, containers)
- End-to-end tests, often against a preview or staging environment

Fast tests run first so the pipeline fails early.

## 82: What is the test pyramid?

The test pyramid says you should have many fast unit tests at the bottom, fewer integration tests in the middle, and only a few slow end-to-end tests at the top. This keeps the pipeline fast and reliable while still testing the full system.

## 83: What is a flaky test?

A flaky test sometimes passes and sometimes fails without any code change, often because of timing, shared state or network calls. Flaky tests make people ignore red pipelines. They should be fixed or quarantined quickly, not just retried forever.

## 84: What is shift left?

Shift left means doing testing, security and quality checks earlier in the development process, closer to when code is written. For example, running security scans in pull requests instead of only before release. Problems found early are cheaper and faster to fix.

## 85: What is DevSecOps?

DevSecOps adds security into every step of DevOps instead of treating it as a final gate. Pipelines run dependency scans, secret scans, static analysis and container scans automatically. Security becomes a shared responsibility of the whole team.

## 86: What is a dependency vulnerability scan?

It checks your project's libraries against databases of known vulnerabilities (CVEs). For Node.js, `npm audit`, GitHub Dependabot, Snyk and OSV-Scanner are common. They can fail the build or open pull requests that upgrade the vulnerable package.

## 87: What is Dependabot or Renovate?

They are bots that watch your dependencies and open pull requests when new versions or security fixes come out. Dependabot is built into GitHub; Renovate is open source and works with many platforms and has more config options. They keep dependencies up to date in small steps.

## 88: What is the principle of least privilege?

Give every user, service and pipeline only the permissions it really needs, and nothing more. For example, a deploy job should be able to update one service, not delete the whole cloud account. It limits the damage if a credential leaks.

## 89: What is IAM?

Identity and access management controls who (users, groups, roles, services) can do what on which resources. In AWS, IAM policies are JSON documents that allow or deny actions. Good IAM is one of the most important parts of cloud security.

## 90: What is a bastion host?

A bastion (or jump box) is a hardened server in a public subnet that admins SSH into to reach private servers. Today many teams replace bastions with tools like AWS Systems Manager Session Manager or Teleport, which don't need open SSH ports and log every session.

## 91: What is a VPC?

A virtual private cloud is your own isolated network inside a cloud provider. You split it into subnets, control traffic with route tables and security groups, and connect it to other networks with VPNs or peering. Databases usually live in private subnets with no direct internet access.

## 92: What is the difference between a public and a private subnet?

A public subnet has a route to an internet gateway, so resources in it can have public IPs and be reached from the internet. A private subnet has no direct route in from the internet; resources reach the internet (for updates) through a NAT gateway. Load balancers go in public subnets, apps and databases in private ones.

## 93: What is a security group?

A security group is a virtual firewall in AWS attached to resources like EC2 instances or load balancers. You add rules that allow inbound and outbound traffic by port, protocol and source. They are stateful, so replies to allowed traffic are allowed automatically.

## 94: What is SSH?

SSH (Secure Shell) is a protocol to log into and run commands on remote machines securely. It uses key pairs: you keep the private key, and the server has your public key. In DevOps it is used for server admin, Git access and tools like Ansible.

## 95: Which Linux skills does a DevOps engineer need?

You should be comfortable with the shell, file permissions, processes (`ps`, `top`, `kill`), services (`systemctl`), logs (`journalctl`), networking (`ss`, `curl`, `dig`), package managers and basic shell scripting. Most servers and containers run Linux, so this is daily work.

## 96: What is a cron job?

A cron job is a command that runs on a schedule, defined with cron syntax like `0 3 * * *` (every day at 03:00). In Kubernetes, the `CronJob` resource does the same for containers, and clouds have their own schedulers like Amazon EventBridge Scheduler.

## 97: What is a message queue and why is it used?

A message queue (like Amazon SQS, RabbitMQ or Kafka) lets one service send messages that another service processes later. It decouples services, smooths out traffic spikes and lets work be retried if a consumer fails. It is common for background jobs like sending emails.

## 98: What are DORA metrics?

DORA metrics measure software delivery performance:

- **Deployment frequency**: how often you deploy to production
- **Lead time for changes**: time from commit to running in production
- **Change failure rate**: percent of deploys that cause a failure
- **Failed deployment recovery time**: how long it takes to recover from a failed deploy

DORA's newer reports also track rework rate, the share of unplanned deploys made to fix user-facing problems.

## 99: What is lead time for changes?

It is the time from a commit being made to that commit running in production. Short lead time means small changes move quickly through review, tests and deploy. Elite teams in DORA research have lead times of less than a day.

## 100: What is MTTR?

MTTR usually means mean time to recovery (or restore): the average time from when a failure starts to when service is back. Lower is better. Fast detection, good runbooks and easy rollbacks reduce it. DORA now calls the related metric "failed deployment recovery time".

## 101: What is a runbook?

A runbook is a written step-by-step guide for a known task or problem, like "what to do when the database disk is full". It helps on-call engineers act fast and the same way every time. Over time, runbook steps are often turned into scripts or automation.

## 102: What is GitOps?

GitOps means Git is the single source of truth for what should run in your environments. You change infrastructure or app versions by merging a pull request, and an agent in the cluster (like Argo CD or Flux) pulls the new state from Git and applies it. Every change is reviewed, logged and easy to revert.

## 103: What is Argo CD?

Argo CD is a GitOps tool for Kubernetes. It watches Git repos with Kubernetes manifests, Helm charts or Kustomize files and keeps the cluster in sync with them. It shows a web UI with the sync status of every app and can roll back by syncing to an older commit.

## 104: What is a monorepo and a polyrepo?

A monorepo keeps many projects or services in one Git repository. A polyrepo setup gives each service its own repo. Monorepos make shared code and big changes easier but need smart CI that only builds what changed; polyrepos give clear ownership but make cross-repo changes harder.

## 105: What is semantic versioning?

Semantic versioning (SemVer) uses `MAJOR.MINOR.PATCH`, for example `2.4.1`. You bump MAJOR for breaking changes, MINOR for new features that are backward compatible, and PATCH for bug fixes. It tells users how risky an upgrade is.

## 106: What are Conventional Commits?

Conventional Commits is a format for commit messages like `feat: add login page` or `fix(api): handle empty body`. Tools can read these messages to generate changelogs and decide the next SemVer version automatically. Examples are semantic-release and release-please.

## 107: What is a Git tag used for in releases?

A tag marks a specific commit, usually a release version like `v1.4.0`. Pipelines often trigger a production build or publish step when a new tag is pushed. Tags make it easy to see exactly what code is in each release.

## 108: What is a pull request?

A pull request (merge request in GitLab) asks to merge changes from one branch into another. Team members review the code, CI runs checks, and the change is merged when it is approved and green. It is the main place for code review and discussion.

## 109: What are branch protection rules?

Branch protection rules stop direct pushes to important branches like `main`. They can require pull requests, passing CI checks, a number of approvals, signed commits and an up-to-date branch. They make sure nothing reaches `main` without review and tests.

## 110: What is a self-hosted runner?

A runner is the machine that runs pipeline jobs. Hosted runners are provided by the CI service (like GitHub-hosted runners). Self-hosted runners are your own machines, used when you need special hardware, private network access or lower cost at scale. They need to be secured carefully, especially for public repos.

## 111: What is caching in CI pipelines?

CI caching saves files between runs, such as the npm cache or Docker layers, so later builds don't download or rebuild everything. In GitHub Actions, `actions/setup-node` with `cache: npm` caches the npm cache directory based on the lockfile. Good caching can cut build time a lot.

## 112: What is a matrix build?

A matrix build runs the same job with different settings, like several Node.js versions or operating systems, in parallel.

```yaml
strategy:
  matrix:
    node: [20, 22, 24]
steps:
  - uses: actions/setup-node@v4
    with:
      node-version: ${{ matrix.node }}
```

## 113: What is Jenkins?

Jenkins is an old and popular open-source automation server for CI/CD. Pipelines are written in a `Jenkinsfile` (Groovy). It has thousands of plugins and runs anywhere, but it needs you to maintain the server, plugins and agents. Many teams have moved to GitHub Actions or GitLab CI.

## 114: What is GitLab CI?

GitLab CI is the CI/CD system built into GitLab. Pipelines are defined in a `.gitlab-ci.yml` file with stages and jobs, and they run on GitLab runners. It also includes a container registry, environments and security scanning.

## 115: What is a preview environment?

A preview (or ephemeral) environment is a temporary copy of the app created for each pull request, with its own URL. Reviewers and testers can try the change before merging. It is deleted when the pull request closes. Vercel, Netlify and many Kubernetes setups support this.

## 116: What is immutable infrastructure?

With immutable infrastructure, you never change a running server. To update, you build a new image (VM or container) and replace the old servers with new ones. This avoids "configuration drift" and makes rollbacks simple: just go back to the old image.

## 117: What is configuration drift?

Drift happens when the real state of servers or cloud resources slowly differs from what is in code or documentation, usually because of manual changes. It causes "works in staging, fails in prod" problems. IaC, immutable infrastructure and drift detection tools (like `terraform plan` on a schedule) help catch it.

## 118: What are pets vs cattle?

"Pets" are servers you name, care for and fix by hand when they get sick. "Cattle" are identical servers you replace instead of fixing. Cloud and container setups treat servers as cattle, so losing one is not a big deal.

## 119: What is high availability?

High availability means a system keeps working even when some parts fail. You get it by removing single points of failure: running several instances across availability zones, using load balancers, replicated databases and automatic failover.

## 120: What is an availability zone?

An availability zone (AZ) is one or more separate data centers inside a cloud region, with its own power and network. Zones in a region are connected with fast links. Spreading your app across at least two or three AZs protects you from a single data center failure.

## 121: What is disaster recovery?

Disaster recovery (DR) is the plan and tooling to restore service after a big failure, like losing a whole region or a database being deleted. It includes backups, replicas in another region and tested restore steps. A DR plan you never tested is just a guess.

## 122: What are RPO and RTO?

- **RPO** (recovery point objective): how much data you can afford to lose, measured in time. RPO of 15 minutes means backups or replication must be at most 15 minutes behind.
- **RTO** (recovery time objective): how long you can be down before service must be back.

Lower RPO and RTO cost more.

## 123: Why should you test backups?

A backup is only useful if you can restore it. Backups can be corrupt, incomplete or missing permissions, and nobody notices until they need them. Teams schedule regular restore tests into a separate environment and check the data.

## 124: What is a single point of failure?

It is any part of a system that, if it fails, takes the whole system down. Examples are one database server without a replica, one load balancer, or one person who knows how to deploy. DevOps tries to find and remove them.

## 125: What is a sidecar container?

A sidecar is a helper container that runs in the same Pod as the main app container. It adds features without changing the app, like a log shipper, a proxy for a service mesh, or a tool that refreshes secrets. Since Kubernetes 1.29, native sidecars are init containers with `restartPolicy: Always`, which start before and stop after the main container.

## 126: What is a service mesh?

A service mesh handles service-to-service traffic with proxies, giving you mutual TLS, retries, timeouts, traffic splitting and metrics without changing app code. Istio and Linkerd are popular. Istio's ambient mode can run without a sidecar in every Pod.

## 127: What is an ingress in Kubernetes?

An Ingress is a resource that defines HTTP routing rules from outside the cluster to Services, for example by host name or path. An ingress controller (like ingress-nginx or Traefik) makes the rules work. The newer Gateway API is the recommended replacement for new setups, and the ingress-nginx project is being retired.

## 128: What is the Kubernetes Gateway API?

The Gateway API is the newer, more expressive way to manage traffic into and inside a Kubernetes cluster. It splits responsibilities into resources like `GatewayClass`, `Gateway` and `HTTPRoute`, and supports features like traffic splitting and header matching in a standard way. Most ingress controllers and meshes now support it.

## 129: What is a container orchestrator?

An orchestrator runs and manages containers across many machines: scheduling, restarting, scaling, networking and rolling updates. Kubernetes is the main one. Others include Amazon ECS, HashiCorp Nomad and Docker Swarm (now rarely used).

## 130: What is Amazon ECS?

Amazon Elastic Container Service is AWS's own container orchestrator. You define tasks (containers) and services, and run them on EC2 instances or on Fargate, which is serverless so you don't manage servers. It is simpler than Kubernetes but only works on AWS.

## 131: What is a PaaS like Heroku, Render or Fly.io good for?

These platforms let you deploy from Git or a Docker image with very little setup. They handle servers, TLS, scaling and logs. They are great for small teams and side projects, but you have less control and costs can grow fast at scale.

## 132: What is a static site and how is it deployed?

A static site is a set of HTML, CSS and JS files with no server-side code per request. You build it (for example with Vite or Astro) and upload the output to a host like Netlify, Vercel, Cloudflare Pages or S3 plus CloudFront. Deploys are fast and the site scales easily.

## 133: What is a Makefile used for in DevOps?

A Makefile gives short names to common commands, like `make test`, `make build` and `make deploy`. It documents how to work with a project and gives the same entry points locally and in CI. Some JS projects use `package.json` scripts for the same purpose.

## 134: What is shell scripting used for in DevOps?

Bash scripts automate small tasks: setting up machines, running deploy steps, rotating logs, or gluing tools together in CI. Good scripts start with `set -euo pipefail` so they stop on errors and unset variables. Bigger logic is often better in a real language like Node.js, Python or Go.

## 135: What is YAML and why is it everywhere in DevOps?

YAML is a human-friendly data format used for CI pipelines, Kubernetes manifests, Docker Compose, Ansible and more. It uses indentation for structure, which makes small mistakes like wrong spaces a common source of bugs. Linters like `yamllint` and schema validation help.

## 136: What is observability's role in DevOps?

Fast delivery only works if you can see what each change does in production. Observability gives the feedback loop: deploy, watch metrics and errors, and roll back or fix quickly. Without it, teams deploy blind and slow down out of fear.

## 137: What is Prometheus?

Prometheus is an open-source monitoring system that collects (scrapes) metrics from your services over HTTP and stores them as time series. You query them with PromQL and define alert rules. It is the standard for metrics in Kubernetes setups.

## 138: What is Grafana?

Grafana is an open-source tool for dashboards and visualization. It connects to many data sources like Prometheus, Loki, Tempo, Elasticsearch and CloudWatch. Teams use it to build dashboards and alerts for their services.

## 139: What is a dashboard and what makes a good one?

A dashboard shows key charts about a system in one place. A good one answers a clear question, like "is the checkout service healthy?", with a few charts: traffic, errors, latency and saturation. Too many charts make it hard to spot what matters.

## 140: What is chaos engineering?

Chaos engineering means breaking things on purpose in a controlled way, like killing servers or adding network delay, to see if the system handles it. It finds weak points before real outages do. Netflix's Chaos Monkey made it famous; tools now include AWS Fault Injection Service, Chaos Mesh and LitmusChaos.

## 141: What is a "you build it, you run it" model?

It means the team that builds a service also deploys, monitors and supports it in production, including on-call. It gives developers direct feedback about how their code behaves and pushes them to build reliable, observable software. Amazon made this phrase popular.

## 142: What is platform engineering?

Platform engineering is building an internal platform that gives product teams self-service tools: templates for new services, pipelines, environments, observability and docs. The goal is to reduce how much infrastructure each team needs to know. It grew because "everyone does everything" DevOps can overload developers.

## 143: What is an internal developer portal?

An internal developer portal is a website where developers find services, owners, docs, APIs and templates to create new projects. Backstage, created by Spotify and now a CNCF project, is the most well-known. It is often the front door of an internal platform.

## 144: What is the CNCF?

The Cloud Native Computing Foundation is part of the Linux Foundation and hosts many open-source cloud projects, including Kubernetes, Prometheus, OpenTelemetry, Argo, Flux, Helm and Envoy. Projects there move through sandbox, incubating and graduated levels.

## 145: What does "cloud native" mean?

Cloud native apps are built to run well in the cloud: they are packaged in containers, split into services, managed by orchestrators like Kubernetes, scale automatically and are deployed often through automation. The term is used a lot by the CNCF.

## 146: What is a microservice?

A microservice is a small service that does one business job (for example payments or search), has its own data and can be deployed on its own. Microservices let teams work and deploy independently, but they add network calls, distributed debugging and more operations work.

## 147: What is a monolith and is it bad?

A monolith is an app built and deployed as one unit. It is not bad: it is simpler to develop, test and deploy, and it is often the right choice for small teams. Problems start when it gets very big and many teams step on each other. A well-structured "modular monolith" is a common middle ground.

## 148: What is cost awareness in DevOps (FinOps)?

FinOps is the practice of tracking and managing cloud spend as a team. Engineers see what their services cost, tag resources by owner, remove unused resources, right-size instances and use savings plans or spot instances. Cloud bills can grow quickly without this.

## 149: What are tags or labels on cloud resources used for?

Tags are key-value pairs like `team=payments` or `env=prod` attached to resources. They help with cost reports, finding owners, automation (for example "stop all `env=dev` instances at night") and access rules. Teams usually enforce required tags with policies.

## 150: What skills make a good DevOps engineer?

A mix of coding and scripting, Linux and networking, cloud services, CI/CD, containers and Kubernetes, IaC, and monitoring. Just as important are soft skills: working across teams, writing clear docs, staying calm in incidents and always looking for things to automate.

# Moderate Questions (151-300)

## 151: How would you design a CI/CD pipeline for a Node.js API that runs on Kubernetes?

A common flow:

1. On pull request: install with `npm ci`, lint, type check, unit and integration tests, dependency and secret scans.
2. On merge to `main`: build a Docker image tagged with the commit SHA, scan it, push it to a registry.
3. Update the image tag in a GitOps repo (or run `helm upgrade`) for staging and run smoke tests.
4. Promote the same image to production, ideally with a canary, and watch metrics.

The key ideas are: build once, fail fast, and keep deploys small and reversible.

## 152: Why tag Docker images with the Git commit SHA instead of latest?

`latest` is just a moving pointer, so you can't tell which code is running and rollbacks are unclear. A SHA tag (or a SemVer tag plus SHA) points to one exact build. Kubernetes also won't pull a new image if the tag in the manifest didn't change, so `latest` can leave old code running. For full safety, you can deploy by digest (`image@sha256:...`).

## 153: How do you speed up a slow CI pipeline?

- Cache dependencies and Docker layers.
- Run independent jobs in parallel and split tests across runners.
- Only run jobs affected by the change (path filters, monorepo tools like Nx or Turborepo).
- Fail fast: run lint and unit tests before slow e2e tests.
- Use bigger runners for heavy jobs.
- Remove or fix slow and flaky tests.

Measure first so you know which step is slow.

## 154: How do you pass data between jobs in GitHub Actions?

Jobs run on different machines, so you use outputs for small values and artifacts for files.

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    outputs:
      tag: ${{ steps.meta.outputs.tag }}
    steps:
      - id: meta
        run: echo "tag=${GITHUB_SHA::7}" >> "$GITHUB_OUTPUT"
  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - run: echo "Deploying ${{ needs.build.outputs.tag }}"
```

For files, use `actions/upload-artifact` and `actions/download-artifact`.

## 155: What are reusable workflows and composite actions in GitHub Actions?

A reusable workflow is a whole workflow file that other workflows call with `uses: org/repo/.github/workflows/build.yml@v1`. A composite action bundles several steps into one action you call as a step. Both remove copy-paste across repos; reusable workflows can contain multiple jobs, composite actions can't.

## 156: How do you deploy from GitHub Actions to AWS without long-lived keys?

Use OpenID Connect (OIDC). GitHub gives the job a short-lived token, and AWS trusts it through an IAM role with a trust policy that checks the repo and branch.

```yaml
permissions:
  id-token: write
  contents: read
steps:
  - uses: aws-actions/configure-aws-credentials@v4
    with:
      role-to-assume: arn:aws:iam::123456789012:role/gh-deploy
      aws-region: eu-west-1
```

No access keys are stored in secrets, and credentials expire after the job.

## 157: What are GitHub Actions environments used for?

Environments (like `staging` and `production`) group secrets and variables and add protection rules: required reviewers, wait timers and which branches can deploy. A job that uses `environment: production` pauses until an approver allows it. They also show deploy history per environment.

## 158: How do you handle database migrations in a CI/CD pipeline?

Run migrations as a separate step or job before (or during) the deploy, using a tool like Prisma Migrate, Knex, Flyway or Liquibase. Make migrations backward compatible so the old and new app versions both work during the rollout. Never edit a migration that already ran in production; add a new one instead.

## 159: What is the expand and contract pattern for schema changes?

It splits a breaking schema change into safe steps:

1. **Expand**: add the new column or table; keep the old one.
2. Deploy code that writes to both and reads from the new one; backfill old data.
3. **Contract**: once nothing uses the old column, remove it in a later release.

Each step can be rolled back on its own, so you get zero-downtime changes.

## 160: How do you manage multiple environments with Terraform?

Common options are separate folders per environment that call shared modules, separate state per environment (different backend keys), or Terragrunt to reduce repetition. Terraform workspaces work for simple cases, but many teams avoid them for prod vs non-prod because it is easy to apply to the wrong one. Each environment should have its own state and often its own cloud account.

## 161: What is a Terraform module?

A module is a reusable group of resources with input variables and outputs, like a "service" module that creates an ECS service, load balancer target group and alarms. You call it many times with different inputs.

```hcl
module "api" {
  source        = "./modules/service"
  name          = "api"
  image         = var.api_image
  desired_count = 3
}
```

## 162: How do you store Terraform state safely for a team?

Use a remote backend with locking and encryption, for example S3 with versioning and encryption. Since Terraform 1.10 the S3 backend can lock with `use_lockfile = true`, so you no longer need a DynamoDB table.

```hcl
terraform {
  backend "s3" {
    bucket       = "acme-tf-state"
    key          = "prod/network.tfstate"
    region       = "eu-west-1"
    encrypt      = true
    use_lockfile = true
  }
}
```

Limit who can read the bucket, because state can contain secrets.

## 163: What does terraform plan show and why run it in pull requests?

`terraform plan` compares the code, the state and the real resources and prints what it will create, change or destroy. Running it in pull requests and posting the result as a comment lets reviewers catch dangerous changes, like a database being replaced, before they happen. Tools like Atlantis or HCP Terraform automate this.

## 164: What happens when a resource is changed outside Terraform?

Terraform will see drift at the next plan and try to change the resource back to match the code. If the manual change was intended, you update the code to match. You can also run `terraform plan -refresh-only` to see drift without proposing other changes.

## 165: How do you bring an existing resource under Terraform?

Use an `import` block (Terraform 1.5+), then run plan. With `-generate-config-out` Terraform can even write the starting config for you.

```hcl
import {
  to = aws_s3_bucket.assets
  id = "acme-assets"
}
```

```bash
terraform plan -generate-config-out=generated.tf
```

## 166: What is the difference between Terraform and AWS CDK?

Terraform uses HCL and works with many providers through its own state file. AWS CDK lets you write infrastructure in TypeScript, Python and other languages, then synthesizes CloudFormation templates, and AWS manages the state. CDK is nice for teams who want real code and are AWS-only; Terraform is better for multi-cloud and non-AWS services.

## 167: What does a small AWS CDK stack look like in TypeScript?

```ts
import { App, Stack } from "aws-cdk-lib";
import * as s3 from "aws-cdk-lib/aws-s3";

const app = new App();
const stack = new Stack(app, "AssetsStack");

new s3.Bucket(stack, "Assets", {
  versioned: true,
  encryption: s3.BucketEncryption.S3_MANAGED,
  blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
});
```

You deploy it with `npx cdk deploy`.

## 168: What is Pulumi?

Pulumi is an IaC tool where you write infrastructure in general-purpose languages like TypeScript, Python, Go or C#. It supports many clouds like Terraform does and keeps its own state (in Pulumi Cloud or a backend like S3). It is a good fit for teams who want loops, functions and tests in real code.

## 169: How do you keep a Docker image small?

- Use small base images (`node:24-slim`, Alpine or distroless).
- Use multi-stage builds so build tools stay out of the final image.
- Install only production dependencies.
- Use a `.dockerignore` to skip `node_modules`, `.git`, tests and local files.
- Combine related `RUN` steps and clean package caches.

Smaller images pull faster and have fewer vulnerabilities.

## 170: What is a multi-stage Docker build?

It uses several `FROM` stages. Early stages install tools and build the app; the final stage copies only what is needed to run.

```dockerfile
FROM node:24-slim AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build && npm prune --omit=dev

FROM node:24-slim
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
USER node
CMD ["node", "dist/server.js"]
```

## 171: Why does the order of instructions in a Dockerfile matter?

Docker caches each layer, and a change in one layer invalidates the cache for all layers after it. Put rarely changing steps (base image, system packages, dependency install) first and often changing steps (copying source code) last. Otherwise every code change reinstalls all dependencies.

## 172: What is a .dockerignore file and what goes in it?

It lists files Docker should not send to the build context, like `.gitignore` does for Git. For Node.js it usually has `node_modules`, `.git`, `dist`, `coverage`, `.env` and logs. It makes builds faster and avoids leaking local secrets into the image.

## 173: Why should a container not run as root?

If an attacker breaks into a process running as root, they get root inside the container, and with some misconfigurations or kernel bugs that can lead to the host. Running as a normal user (like the `node` user in official Node images) limits the damage. Kubernetes can enforce it with `runAsNonRoot: true`.

## 174: How should a Node.js app handle SIGTERM in a container?

When a container is stopped, the runtime sends SIGTERM and waits a grace period (30 seconds by default in Kubernetes) before SIGKILL. The app should stop accepting new requests, finish current ones and close connections.

```js
const server = app.listen(3000);
process.on("SIGTERM", () => {
  server.close(async () => {
    await db.end();
    process.exit(0);
  });
});
```

Use `CMD ["node", "server.js"]` (exec form), not `npm start`, so Node gets the signal directly.

## 175: Why is running npm start as the container command a problem?

npm becomes PID 1 and Node runs as its child. npm may not forward SIGTERM correctly, so the app never shuts down gracefully and gets killed after the grace period. Run `node` directly in exec form, or use a small init like `tini` (`docker run --init`) to forward signals and reap zombie processes.

## 176: How do you set resource requests and limits in Kubernetes?

Requests are what the scheduler reserves for the container; limits are the maximum it can use.

```yaml
resources:
  requests:
    cpu: 250m
    memory: 256Mi
  limits:
    memory: 512Mi
```

If a container goes over its memory limit, it is OOM-killed. Going over a CPU limit causes throttling, so many teams set CPU requests but no CPU limit.

## 177: How do you size Node.js heap in a container with memory limits?

Modern Node.js reads the container memory limit (cgroups) when picking a default heap size, but the default may still not match your needs. You can set it yourself, leaving room for buffers and native memory.

```dockerfile
ENV NODE_OPTIONS="--max-old-space-size=384"
```

With a 512 MiB limit, a heap of about 75% of the limit is a common starting point.

## 178: What is the Horizontal Pod Autoscaler?

The HPA changes the number of Pod replicas based on metrics like CPU, memory or custom metrics (for example requests per second from Prometheus).

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: api
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: api
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

CPU utilization is measured against the Pod's CPU requests, so requests must be set.

## 179: What is KEDA?

KEDA (Kubernetes Event-Driven Autoscaling) scales workloads based on event sources like queue length in SQS, Kafka lag or Prometheus queries. It can scale to zero when there is no work. It is great for workers that process background jobs.

## 180: What is the Cluster Autoscaler or Karpenter?

They add and remove worker nodes when Pods can't be scheduled or nodes are underused. The Cluster Autoscaler works with node groups. Karpenter (popular on EKS) picks instance types on the fly for pending Pods and is usually faster and cheaper. HPA scales Pods; these scale nodes.

## 181: What is a PodDisruptionBudget?

A PDB limits how many Pods of an app can be down at once during voluntary disruptions like node drains or cluster upgrades.

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: api
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: api
```

It keeps the app available during maintenance.

## 182: How do you configure a rolling update in a Kubernetes Deployment?

```yaml
spec:
  replicas: 6
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 0
```

`maxSurge` is how many extra Pods can be created above the desired count; `maxUnavailable` is how many can be missing. `maxUnavailable: 0` keeps full capacity during the rollout. Readiness probes decide when a new Pod counts as ready.

## 183: How do you debug a Pod in CrashLoopBackOff?

1. `kubectl describe pod <name>` for events, exit codes and probe failures.
2. `kubectl logs <name> --previous` to see logs from the crashed run.
3. Check the exit code: 137 often means OOM-killed, 1 is an app error.
4. Check config, secrets and env vars it depends on.
5. If needed, `kubectl debug` to start a debug container next to it.

## 184: What does exit code 137 mean for a container?

137 means the process got SIGKILL (128 + 9). In Kubernetes the most common reason is the container went over its memory limit and was OOM-killed; `kubectl describe` shows `OOMKilled`. It can also happen when the grace period ran out after SIGTERM.

## 185: What is the difference between a Deployment, a StatefulSet and a DaemonSet?

- **Deployment**: identical, stateless Pods that can be replaced in any order.
- **StatefulSet**: Pods with stable names (`db-0`, `db-1`), stable storage and ordered start and stop; used for databases and clustered systems.
- **DaemonSet**: one Pod per node; used for log collectors, node monitoring and network plugins.

## 186: What is a Kubernetes Job?

A Job runs Pods until a task finishes successfully, like a database migration or a batch import. It retries failed Pods up to `backoffLimit`. A CronJob creates Jobs on a schedule.

## 187: What is Kustomize?

Kustomize customizes plain Kubernetes YAML without templates. You have a `base` and `overlays` per environment that patch it (change replicas, images, labels). It is built into `kubectl apply -k`. Teams pick Kustomize for simple patching and Helm for packaging and templating.

## 188: How do Helm values work across environments?

The chart has a default `values.yaml`, and you pass extra files or flags per environment:

```bash
helm upgrade --install api ./chart \
  -f values.yaml -f values-prod.yaml \
  --set image.tag=3f9c2a1
```

Later files override earlier ones. Keep environment differences small so staging tests what prod will run.

## 189: How does Argo CD know when to sync and what is self-heal?

Argo CD polls Git (or gets a webhook) and compares Git with the live cluster. With automated sync it applies changes when Git changes. With `selfHeal: true` it also reverts manual changes made directly in the cluster, so Git stays the source of truth. `prune: true` deletes resources removed from Git.

## 190: What is the difference between push-based and pull-based deployment?

In push-based deploys, the CI pipeline has credentials and runs `kubectl` or `helm` against the cluster. In pull-based (GitOps), an agent inside the cluster pulls changes from Git. Pull-based keeps cluster credentials out of CI, detects drift, and works for clusters behind firewalls.

## 191: How do you promote a release from staging to production with GitOps?

Usually by changing the image tag or chart version in the production folder or branch of the config repo through a pull request. Some teams automate it with tools like Kargo or Argo CD Image Updater, with gates such as passing tests in staging. The pull request gives review and an audit trail.

## 192: How do you manage secrets with GitOps if everything is in Git?

You don't store plain secrets in Git. Options:

- **External Secrets Operator**: syncs secrets from AWS Secrets Manager, Vault or GCP into Kubernetes Secrets.
- **Sealed Secrets**: encrypt secrets so only the cluster controller can decrypt them.
- **SOPS**: encrypt values in files with KMS or age keys.

External Secrets is common because secrets stay in a real secret manager.

## 193: How does HashiCorp Vault work at a high level?

Vault stores secrets and controls access with policies. Apps log in with an auth method (Kubernetes service account, cloud IAM, OIDC) and get a token. Vault can also create dynamic secrets, like a database user that exists only for an hour, and can encrypt data for apps. OpenBao is the open-source fork after Vault's license change.

## 194: How do you load a secret from AWS Secrets Manager in Node.js?

```js
import {
  SecretsManagerClient,
  GetSecretValueCommand,
} from "@aws-sdk/client-secrets-manager";

const client = new SecretsManagerClient({});

export async function getDbConfig() {
  const res = await client.send(
    new GetSecretValueCommand({ SecretId: "prod/api/db" }),
  );
  return JSON.parse(res.SecretString);
}
```

Load it once at startup and cache it, and refresh it on rotation instead of calling the API on every request.

## 195: What is secret rotation and how do you make it safe?

Rotation means changing secrets regularly or after a leak. To avoid downtime, support two valid credentials at once: create the new one, update apps to use it, then remove the old one. Managed services like AWS Secrets Manager can rotate database passwords automatically with a Lambda function.

## 196: How do you scan a container image for vulnerabilities?

Use scanners like Trivy, Grype, Docker Scout or the registry's own scanning (ECR, Artifact Registry). Run it in CI and fail the build on high or critical issues that have a fix.

```bash
trivy image --severity HIGH,CRITICAL --exit-code 1 ghcr.io/acme/api:3f9c2a1
```

Also rescan images regularly, because new CVEs show up after you build.

## 197: How do you stop secrets from being committed to Git?

- Pre-commit hooks with tools like gitleaks or detect-secrets.
- GitHub secret scanning and push protection, which blocks pushes with known key formats.
- CI scans on every pull request.
- `.gitignore` for `.env` files.

If one gets through, rotate it right away.

## 198: What is SAST, DAST and SCA?

- **SAST** (static application security testing): scans source code for bugs like SQL injection. Examples: CodeQL, Semgrep.
- **DAST** (dynamic): attacks a running app from outside. Example: OWASP ZAP.
- **SCA** (software composition analysis): checks third-party dependencies for known vulnerabilities and licenses. Examples: Dependabot, Snyk.

## 199: What is an SBOM?

A software bill of materials is a list of every component and version inside your software or image. Formats are SPDX and CycloneDX. Tools like Syft or `docker buildx` with SBOM attestations create them. When a new vulnerability is announced, you can quickly find which images contain the affected library.

## 200: How do you handle zero-downtime deploys for a Node.js app behind a load balancer?

- Run at least two instances.
- Use readiness checks so new instances get traffic only when ready.
- Do rolling, blue-green or canary deploys.
- Handle SIGTERM: stop accepting new requests and finish in-flight ones.
- Set load balancer deregistration delay so connections drain.
- Keep database changes backward compatible.

## 201: Why can a Pod get traffic after it receives SIGTERM, and how do you fix it?

When a Pod is deleted, Kubernetes sends SIGTERM and removes it from endpoints at the same time, but load balancers and kube-proxy take a moment to update. If the app stops right away, some requests fail. A common fix is a short `preStop` sleep so routing updates before shutdown starts.

```yaml
lifecycle:
  preStop:
    sleep:
      seconds: 10
```

The `sleep` action is built into recent Kubernetes versions; older ones use `exec` with `sleep`.

## 202: How do you set up alerting that doesn't wake people up for nothing?

- Alert on symptoms users feel (error rate, latency, SLO burn), not on every cause (high CPU).
- Page only for urgent problems; send the rest to a ticket or chat.
- Add a `for` duration so short spikes don't fire.
- Every alert links to a runbook.
- Review noisy alerts regularly and delete or tune them.

## 203: What is an SLO burn rate alert?

Burn rate is how fast you use your error budget compared to the normal rate. A burn rate of 1 uses the whole budget in exactly the SLO window; 14.4 uses 2% of a 30-day budget in one hour. Teams alert on a fast burn (page) and a slow burn (ticket), often checking a long and a short window together to cut false alarms.

## 204: What does a basic Prometheus alert rule look like?

```yaml
groups:
  - name: api
    rules:
      - alert: HighErrorRate
        expr: |
          sum(rate(http_requests_total{job="api",status=~"5.."}[5m]))
            /
          sum(rate(http_requests_total{job="api"}[5m])) > 0.05
        for: 10m
        labels:
          severity: page
        annotations:
          summary: "API error rate above 5%"
          runbook_url: https://runbooks.example.com/api-errors
```

Alertmanager then routes it to the right channel.

## 205: What is Alertmanager?

Alertmanager receives alerts from Prometheus and handles grouping, de-duplication, silencing, inhibition and routing to receivers like PagerDuty, Slack or email. For example, it can group 50 Pod alerts into one notification, or mute all alerts from a cluster during maintenance.

## 206: How do you collect logs from containers in Kubernetes?

Apps write logs to stdout and stderr. The container runtime saves them on the node, and a DaemonSet agent (Fluent Bit, Vector, the OpenTelemetry Collector, Promtail's successor Grafana Alloy) reads them, adds Kubernetes metadata and ships them to a backend like Loki, Elasticsearch, CloudWatch or Datadog.

## 207: Why should apps log in JSON?

JSON logs are easy for machines to parse, filter and search by field, like `level`, `userId` or `requestId`. Plain text logs need fragile regex parsing. In Node.js, Pino is a fast JSON logger.

```js
import pino from "pino";
const logger = pino();
logger.info({ orderId: 42, amountCents: 1999 }, "order created");
```

## 208: What is a correlation ID or request ID?

It is a unique ID given to each incoming request and passed along to every service and log line for that request, usually through a header like `traceparent` or `x-request-id`. You can then search all logs of one request across services. With OpenTelemetry, the trace ID plays this role.

## 209: What is distributed tracing used for in DevOps?

It shows how one request moves through many services, with the time spent in each. It helps find which service or database call is slow, and where errors start. OpenTelemetry is the standard for collecting traces, and Jaeger, Grafana Tempo, Datadog and Honeycomb store and show them.

## 210: What are the golden signals?

From the Google SRE book, the four golden signals for a service are:

- **Latency**: how long requests take
- **Traffic**: how many requests
- **Errors**: how many fail
- **Saturation**: how full the system is (CPU, memory, queue depth)

They are a good default set of dashboards and alerts.

## 211: How do you write a good incident response process?

Define severity levels, an on-call rotation, and roles (incident commander, communications lead, people fixing). Open a dedicated chat channel per incident, keep a timeline, update a status page, focus on mitigation first (roll back, fail over), and hold a blameless postmortem afterwards with owned action items.

## 212: What does an incident commander do?

The incident commander leads the response but usually doesn't fix things themselves. They set priorities, assign tasks, make decisions (for example "roll back now"), make sure updates go out, and decide when the incident is over. This keeps the people fixing focused.

## 213: Why mitigate first and find the root cause later?

Users care that the service works again. Rolling back, failing over or turning off a feature flag often fixes the impact in minutes, while finding the real cause can take hours. You keep logs and data for the postmortem and dig into the cause once users are safe.

## 214: What is a status page?

A public or internal page that shows the current health of your services and updates during incidents. Tools include Atlassian Statuspage, Instatus and incident.io. Clear, regular updates reduce support tickets and build trust.

## 215: How do you measure DORA metrics in practice?

- Deployment frequency: count deploy events from CI/CD or GitOps tools.
- Lead time: time between commit (or PR merge) and the deploy that contains it.
- Change failure rate: deploys linked to incidents, rollbacks or hotfixes divided by total deploys.
- Recovery time: time from incident start to resolution.

Tools like DORA dashboards in GitLab, Sleuth, LinearB or a custom script over CI and incident data can compute them.

## 216: What can go wrong when teams chase DORA metrics as targets?

People start gaming them: splitting deploys to raise frequency, not counting failures, or closing incidents early. Metrics are for learning, not for ranking teams. They should be looked at together, since high deploy frequency with a high failure rate is not a win.

## 217: How do feature flags help decouple deploy from release?

You deploy code with the new feature turned off, then turn it on for internal users, then a percentage of users, then everyone. If something goes wrong, you turn it off without a deploy. Deploys become routine and releases become a business decision.

## 218: What are the risks of feature flags?

Old flags pile up and make code hard to read and test, since every flag doubles the paths. Flag changes can cause incidents too, so they need audit logs and sometimes review. Teams set expiry dates, track flag owners and remove flags once a feature is fully on.

## 219: What is OpenFeature?

OpenFeature is a CNCF standard API for feature flags. Your code calls one SDK, and a "provider" connects it to the real flag service (LaunchDarkly, Flagsmith, Unleash, flagd and others). You can switch vendors without changing app code.

```js
import { OpenFeature } from "@openfeature/server-sdk";
const client = OpenFeature.getClient();
const enabled = await client.getBooleanValue("new-checkout", false, {
  targetingKey: user.id,
});
```

## 220: How would you set up a blue-green deploy on AWS?

Options:

- **ALB**: two target groups; switch the listener rule (or use weighted rules) from blue to green.
- **ECS with CodeDeploy** or ECS's built-in blue/green deployments: deploy to a new task set, test on a test listener, then shift traffic.
- **DNS**: Route 53 weighted records, but DNS caching makes the switch slower.

Keep blue running for a while so you can switch back fast.

## 221: What is Argo Rollouts?

Argo Rollouts is a Kubernetes controller that adds canary and blue-green strategies through a `Rollout` resource that replaces a Deployment. It can shift traffic with a service mesh or ingress, pause between steps, and run analysis against Prometheus or other metrics to promote or abort automatically.

## 222: What is progressive delivery?

Progressive delivery means releasing changes to users step by step with automatic checks between steps, using canaries, feature flags and metric analysis. If metrics get worse, the rollout stops and rolls back by itself. Argo Rollouts and Flagger are common tools on Kubernetes.

## 223: How do you choose between Docker Compose, ECS and Kubernetes?

- **Compose**: local dev or a single small server.
- **ECS/Fargate** (or Cloud Run): you want managed containers on one cloud with little ops work.
- **Kubernetes**: you need portability, a big ecosystem, many teams and services, or features like custom controllers.

Kubernetes is powerful but has real operational cost, so don't pick it just because it is popular.

## 224: What is Google Cloud Run?

Cloud Run runs containers serverlessly: you give it an image, it gives you an HTTPS URL, scales from zero to many instances and you pay per use. It supports services, jobs and functions (Cloud Functions are now part of it as "Cloud Run functions"). It's a simple way to run a Node.js API in a container.

## 225: How do you handle config differences between environments without drift?

Keep one set of templates or modules and pass small, explicit per-environment values (sizes, replica counts, domains). Use the same artifact everywhere. Avoid "if prod" logic spread across code. Review per-environment values in pull requests and use tools that show diffs between environments.

## 226: How do you make a deployment pipeline auditable?

- All changes go through pull requests with reviews.
- The pipeline records who triggered what, which commit and which artifact.
- Production approvals are logged (for example GitHub environments).
- Artifacts are signed and have provenance.
- Infrastructure changes come from IaC, not consoles.

This also helps with compliance like SOC 2.

## 227: What is artifact signing and why use Sigstore Cosign?

Signing proves an artifact was built by your pipeline and not changed. Cosign (part of Sigstore) signs container images, often "keyless" using the CI's OIDC identity, and stores signatures in the registry. A Kubernetes admission policy can then allow only signed images.

```bash
cosign sign ghcr.io/acme/api@sha256:abc123...
cosign verify ghcr.io/acme/api@sha256:abc123... \
  --certificate-identity-regexp 'https://github.com/acme/api/.*' \
  --certificate-oidc-issuer https://token.actions.githubusercontent.com
```

## 228: What is SLSA?

SLSA (Supply-chain Levels for Software Artifacts) is a framework of levels for build integrity. Higher levels need things like a hosted build platform, signed provenance that says how and from what source an artifact was built, and isolated builds. GitHub's artifact attestations help reach SLSA build level 2 or 3.

## 229: How do you enforce policies in Kubernetes?

Use an admission controller that checks resources before they are created. Options are Kyverno (policies in YAML), OPA Gatekeeper (policies in Rego) and the built-in ValidatingAdmissionPolicy with CEL expressions. Typical rules: no `latest` tags, required resource limits, no privileged containers, images only from trusted registries.

## 230: What are Pod Security Standards?

They are three built-in levels of Pod security: `privileged`, `baseline` and `restricted`. You turn them on per namespace with labels, and the Pod Security Admission controller enforces them.

```yaml
metadata:
  labels:
    pod-security.kubernetes.io/enforce: restricted
```

They replaced the removed PodSecurityPolicy.

## 231: What is RBAC in Kubernetes?

Role-based access control decides who can do what in the cluster. A `Role` (namespace) or `ClusterRole` (cluster-wide) lists allowed verbs on resources, and a `RoleBinding` gives it to users, groups or service accounts. Give CI and apps narrow roles, not `cluster-admin`.

## 232: How do Pods get AWS permissions safely on EKS?

Use EKS Pod Identity or IAM Roles for Service Accounts (IRSA). A Kubernetes service account is linked to an IAM role, and the AWS SDK in the Pod picks up temporary credentials automatically. No access keys in env vars, and each app gets only its own permissions.

## 233: What is a NetworkPolicy?

A NetworkPolicy controls which Pods can talk to which Pods and on which ports. By default all Pods can reach each other. A common pattern is "deny all ingress by default, then allow only what is needed", for example only the API can reach the database. Your network plugin (Calico, Cilium) must support it.

## 234: How do you upgrade a Kubernetes cluster safely?

Read the release notes for removed APIs, check with tools like `pluto` or `kubent`, upgrade the control plane one minor version at a time, then node pools (often by creating new nodes and draining old ones). Use PDBs so apps stay up, and try it in a non-prod cluster first. Keep add-ons like CNI and ingress compatible.

## 235: What is cordon and drain?

`kubectl cordon node-1` marks a node unschedulable so no new Pods go there. `kubectl drain node-1 --ignore-daemonsets` evicts the existing Pods (respecting PDBs) so they move to other nodes. You do this before maintenance or removing a node.

## 236: What are taints and tolerations?

A taint on a node repels Pods unless they have a matching toleration. For example, GPU nodes get a taint so only GPU workloads with the toleration land there. Node affinity is the opposite: it attracts Pods to certain nodes.

## 237: What is pod anti-affinity or topology spread used for?

They spread replicas across nodes and zones so one failure doesn't take all of them down.

```yaml
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: topology.kubernetes.io/zone
    whenUnsatisfiable: ScheduleAnyway
    labelSelector:
      matchLabels:
        app: api
```

## 238: How do persistent volumes work in Kubernetes?

A PersistentVolumeClaim (PVC) asks for storage of a size and class. A StorageClass with a CSI driver (like EBS or GCE PD) creates the disk dynamically and binds it as a PersistentVolume. The Pod mounts the PVC. For databases, many teams prefer managed services like RDS instead of running them in the cluster.

## 239: When should you run a database in Kubernetes vs use a managed service?

Managed services (RDS, Cloud SQL, Atlas) handle backups, patching, failover and scaling, which is a lot of hard work. Running databases in Kubernetes with operators (like CloudNativePG) gives more control and can save cost, but you own the operations. For most product teams, managed is the safer default.

## 240: What is blue-green for databases and why is it hard?

Apps can switch easily, but databases hold state that can't just be copied at the moment of switch. Options are making schema changes backward compatible so both app versions share one database, or using replication to a new database and switching (AWS RDS Blue/Green Deployments do this for engine upgrades). Writes during the switch need care.

## 241: How do you handle long-running background jobs during deploys?

Workers should handle SIGTERM by stopping new jobs and either finishing or checkpointing the current one. Jobs should be idempotent so they can be retried safely. Set a long enough termination grace period for workers, and use a queue that returns unacknowledged messages, like SQS visibility timeouts.

## 242: What does idempotent mean and why does it matter in DevOps?

An idempotent operation gives the same result no matter how many times you run it. Deploy scripts, IaC applies, migrations and message handlers should be idempotent, so retries after failures don't create duplicates or break things. Declarative tools are idempotent by design.

## 243: How do you structure Git repos for apps and their deployment config?

A common GitOps pattern is one repo for app code (which builds images) and a separate config repo with environment manifests. CI updates the config repo with the new image tag. This keeps deploy history clean and lets you control access to production config separately. Small teams may keep both in one repo.

## 244: What is the strangler fig pattern?

It's a way to replace an old system step by step. You put a proxy in front, move one feature at a time to a new service, and route those paths to the new code. Over time the old system "dies" without a risky big-bang rewrite.

## 245: How do you handle logs that contain personal data?

Avoid logging personal data in the first place: log IDs, not emails or card numbers. Use logger redaction (for example Pino's `redact` option), set short retention for detailed logs, and restrict access. Laws like GDPR mean you may need to delete data on request, which is hard if it is scattered in logs.

## 246: What is the difference between a rollback and a roll forward?

A rollback deploys the previous version. A roll forward deploys a new fix on top. Rollback is usually faster and safer when you aren't sure of the cause. Roll forward is needed when rollback isn't possible, for example after a non-reversible database migration.

## 247: When is rolling back not safe?

When the new version made changes the old version can't handle: a destructive migration, a new data format written to a queue or cache, or a changed API contract that clients already use. That's why migrations should be backward compatible and data formats versioned.

## 248: What is a canary analysis?

Canary analysis compares metrics of the canary version with the stable version (or a baseline) during a rollout: error rate, latency, CPU, business metrics. If the canary is worse beyond a threshold, it fails and the rollout aborts. Argo Rollouts AnalysisTemplates, Flagger and Kayenta do this.

## 249: What is a deployment freeze and when is it used?

A freeze is a period when non-urgent production changes are stopped, for example during Black Friday or year-end holidays. It lowers risk when traffic is high or staff are away. Mature teams try to make deploys so safe that freezes are short or not needed.

## 250: How do you manage cloud accounts for many teams?

Use multiple accounts (or projects) per environment and team under an organization (AWS Organizations, GCP folders). Use central SSO, guardrails with service control policies, central logging and billing. Tools like AWS Control Tower help set this up. Separate accounts limit blast radius and make costs clear.

## 251: What is a landing zone?

A landing zone is a ready-made, secure, multi-account cloud setup with networking, identity, logging and security guardrails in place. New teams get accounts that already follow company rules. AWS Control Tower and Azure Landing Zones are examples.

## 252: How do you reduce cloud costs without hurting reliability?

- Right-size instances using real usage data.
- Use autoscaling and scale non-prod down at night.
- Buy savings plans or reserved capacity for steady load.
- Use spot instances for fault-tolerant workloads.
- Delete unused volumes, snapshots, IPs and old environments.
- Set storage lifecycle rules.
- Watch data transfer costs, like cross-AZ and NAT gateway traffic.

## 253: What are spot instances and when are they safe to use?

Spot instances are spare cloud capacity at a big discount, but the provider can take them back with short notice (2 minutes on AWS). They suit stateless, fault-tolerant work: CI runners, batch jobs, and Kubernetes nodes running replicated stateless apps. They are not a good fit for single databases.

## 254: How do you write a good runbook?

Give it a clear title matching the alert, what the alert means, how users are affected, quick checks with exact commands and dashboard links, mitigation steps, and when and how to escalate. Keep it short and test it during on-call handovers or game days. Update it after every incident where it was missing or wrong.

## 255: What is a game day?

A game day is a planned exercise where the team simulates a failure (like a database failover or a region outage) and practices responding. It tests runbooks, alerts and people, and finds gaps in a safe setting. It is a gentle way to start chaos engineering.

## 256: How do you handle on-call fairly and sustainably?

Share the rotation across enough people, give time off after rough nights, track pages per shift, and fix the top noisy alerts every week. Have a clear escalation path and a secondary on-call. If one service pages a lot, the team pauses features to fix it.

## 257: How do you set an SLO for a new service?

Start from what users need, not from what the system does today. Pick a few SLIs (availability and latency of key endpoints), measure them for a few weeks, then set a target a bit below current performance so you have room. Review it every quarter with product owners.

## 258: How do you calculate an availability SLI from Prometheus metrics?

```promql
sum(rate(http_requests_total{job="api",status!~"5.."}[30d]))
/
sum(rate(http_requests_total{job="api"}[30d]))
```

This is the share of non-5xx requests over 30 days. In practice, you use recording rules for shorter windows so long queries stay fast.

## 259: What is a synthetic check?

A synthetic check is a script that pretends to be a user and calls your app from outside on a schedule, like "open the login page and sign in every minute from three regions". It catches outages even when there's no real traffic. Tools include Checkly, Grafana Synthetic Monitoring, Datadog Synthetics and CloudWatch Synthetics.

## 260: What is real user monitoring (RUM)?

RUM collects performance and errors from real users' browsers, like page load times, Core Web Vitals and JS errors. It shows what users actually feel across devices and networks. Sentry, Datadog RUM and Grafana Faro are examples.

## 261: How do you choose between a hosted observability tool and self-hosting?

Hosted tools (Datadog, New Relic, Honeycomb, Grafana Cloud) are fast to start and need no maintenance, but cost grows with data volume. Self-hosting (Prometheus, Loki, Tempo, Jaeger) is cheaper in license but costs engineer time. Using OpenTelemetry for instrumentation keeps you free to switch.

## 262: How do you build a Node.js app once and run it on different architectures?

Use Docker Buildx to build multi-platform images for `linux/amd64` and `linux/arm64` and push them under one tag.

```bash
docker buildx build --platform linux/amd64,linux/arm64 \
  -t ghcr.io/acme/api:3f9c2a1 --push .
```

ARM instances (AWS Graviton, for example) are often cheaper for the same performance.

## 263: How do you test infrastructure code?

- `terraform fmt` and `terraform validate` in CI.
- Linters and security scanners like TFLint, Checkov or Trivy config.
- `terraform test` (built-in since 1.6) for module tests.
- Policy checks on the plan (OPA, Sentinel).
- Apply to a short-lived test account for bigger modules.

## 264: What are the common causes of failed deployments?

Config or secret mistakes, missing environment variables, schema changes that break the old version, dependency changes, resource limits too low, health checks that fail, and differences between staging and production. Many of these are caught by smoke tests, canaries and keeping environments similar.

## 265: How do you handle a "works on my machine" problem?

Make local, CI and production use the same runtime: containers with pinned versions, lockfiles, `.nvmrc` or `engines` in `package.json`, and dev containers. Run the same commands locally and in CI (Makefile or npm scripts). Compare environment variables and config between the environments.

## 266: What is a dev container?

A dev container defines a full development environment in a `.devcontainer/devcontainer.json` file: base image, tools, VS Code extensions and setup commands. VS Code, JetBrains IDEs and GitHub Codespaces can open the project inside it. Everyone gets the same setup in minutes.

## 267: How do you version and release a Node.js library in CI?

Use Conventional Commits and a tool like semantic-release or Changesets to decide the next version, generate the changelog and publish to npm. Use npm trusted publishing (OIDC from GitHub Actions) so no npm token is stored, and publish with provenance so users can verify where the package came from.

## 268: What is npm provenance or trusted publishing?

npm trusted publishing lets GitHub Actions or GitLab CI publish to npm using short-lived OIDC credentials instead of a long-lived token. Packages also get a provenance statement linking them to the exact repo, commit and workflow. This protects against stolen tokens, which have been used in several npm supply chain attacks.

## 269: How do you protect a CI/CD system from supply chain attacks?

- Pin third-party actions to a full commit SHA, not a tag.
- Set `permissions:` to the minimum for each workflow.
- Don't run untrusted pull request code with secrets (`pull_request_target` is risky).
- Use OIDC instead of long-lived secrets.
- Lock dependencies and review updates.
- Sign artifacts and verify them before deploy.

## 270: Why is pull_request_target dangerous in GitHub Actions?

It runs in the context of the base repository with access to secrets and a write token, even for pull requests from forks. If the workflow checks out and runs the pull request's code, an attacker can steal secrets. Use plain `pull_request` for running untrusted code, and only use `pull_request_target` for safe tasks like labeling.

## 271: How do you handle shared libraries across many services' pipelines?

Put shared CI logic in reusable workflows or templates, versioned with tags so teams can upgrade on their own schedule. Publish shared code as versioned packages. Use bots like Renovate to roll out updates. Avoid one giant shared script that every team must change at once.

## 272: What is the difference between ClusterIP, NodePort and LoadBalancer services?

- **ClusterIP**: a virtual IP reachable only inside the cluster (default).
- **NodePort**: opens a port (30000-32767) on every node that forwards to the Service.
- **LoadBalancer**: asks the cloud to create an external load balancer pointing to the Service.

For HTTP, most teams use one ingress or gateway load balancer instead of one LoadBalancer per service.

## 273: How do you expose a Node.js app on Kubernetes with HTTPS?

Create a Deployment and a ClusterIP Service, then a Gateway API `HTTPRoute` (or an Ingress) for your domain. Use cert-manager to get and renew Let's Encrypt certificates automatically, or use a cloud-managed certificate on the load balancer. Point DNS to the gateway's address, which tools like ExternalDNS can automate.

## 274: What is ExternalDNS?

ExternalDNS is a Kubernetes controller that creates DNS records in providers like Route 53 or Cloudflare based on Services, Ingresses or Gateway routes. When you add a hostname to a route, the DNS record shows up automatically. It removes manual DNS steps.

## 275: How do you troubleshoot high latency in production?

1. Check dashboards: is it all endpoints or one? All instances or one?
2. Look at traces to find which call is slow (database, external API, CPU).
3. Check saturation: CPU throttling, memory, connection pools, event loop lag in Node.js.
4. Check recent deploys and config changes.
5. Check dependencies like the database's slow query log.

Roll back first if a recent deploy is the likely cause.

## 276: What is event loop lag in Node.js and why monitor it?

Event loop lag is the delay between when a callback should run and when it actually runs. High lag means CPU-heavy work is blocking the loop, so all requests slow down. You can measure it with `perf_hooks.monitorEventLoopDelay()` or get it from `prom-client` default metrics or OpenTelemetry runtime metrics.

## 277: How do you expose Prometheus metrics from a Node.js app?

```js
import express from "express";
import client from "prom-client";

client.collectDefaultMetrics();
const httpRequests = new client.Counter({
  name: "http_requests_total",
  help: "HTTP requests",
  labelNames: ["method", "route", "status"],
});

const app = express();
app.use((req, res, next) => {
  res.on("finish", () =>
    httpRequests.inc({
      method: req.method,
      route: req.route?.path ?? "unknown",
      status: res.statusCode,
    }),
  );
  next();
});
app.get("/metrics", async (req, res) => {
  res.set("Content-Type", client.register.contentType);
  res.send(await client.register.metrics());
});
```

## 278: Why should you avoid high-cardinality labels in metrics?

Every unique combination of label values creates a new time series. Labels like `userId`, full URLs with IDs or request IDs can create millions of series, which uses a lot of memory and can crash Prometheus or raise SaaS bills a lot. Use route templates (`/users/:id`) and put high-cardinality details in logs or traces instead.

## 279: How do you manage log volume and cost?

Drop debug logs in production by default, sample noisy success logs, set retention per log type, and move old logs to cheaper storage. Turn repeated errors into metrics. Track log volume per service so teams see their cost.

## 280: How do you handle configuration for feature rollouts per region?

Use feature flags with targeting rules by region, or per-region config values in your deploy tool. Roll out region by region, starting with the smallest or least critical one, and watch metrics after each step. This limits the blast radius of bad changes.

## 281: What is blast radius and how do you reduce it?

Blast radius is how much of the system or user base a failure can affect. You reduce it with canaries, region-by-region rollouts, separate cells or shards, separate accounts, feature flags, timeouts and circuit breakers. Smaller blast radius means smaller incidents.

## 282: What are timeouts, retries and circuit breakers?

- **Timeouts**: stop waiting for a slow dependency after a set time.
- **Retries**: try again on temporary errors, with exponential backoff and jitter, and only for idempotent operations.
- **Circuit breakers**: after many failures, stop calling a dependency for a while and fail fast.

Together they stop one slow service from taking the whole system down.

## 283: How do you add a timeout and retries to a fetch call in Node.js?

```js
async function fetchWithRetry(url, { retries = 3, timeoutMs = 2000 } = {}) {
  for (let attempt = 0; ; attempt++) {
    try {
      const res = await fetch(url, { signal: AbortSignal.timeout(timeoutMs) });
      if (res.status >= 500) throw new Error(`HTTP ${res.status}`);
      return res;
    } catch (err) {
      if (attempt >= retries) throw err;
      const delay = 2 ** attempt * 100 + Math.random() * 100;
      await new Promise((r) => setTimeout(r, delay));
    }
  }
}
```

## 284: What is a "thundering herd" and how do you avoid it?

It happens when many clients retry or reconnect at the same moment, for example after an outage or cache expiry, and overload the system again. Fix it with jittered backoff, request coalescing, staggered cache expiry and rate limiting.

## 285: What is rate limiting and where do you put it?

Rate limiting caps how many requests a client can make in a time window. It protects services from abuse and overload. You can put it at the edge (CDN, API gateway, WAF), in a reverse proxy, or in the app with a shared store like Redis.

## 286: What is a WAF?

A web application firewall filters HTTP traffic for common attacks like SQL injection, XSS and bad bots, and can rate limit. Examples are AWS WAF, Cloudflare WAF and Google Cloud Armor. It is an extra layer, not a replacement for secure code.

## 287: How do you handle DNS changes safely during migrations?

Lower the record's TTL well before the change (for example to 60 seconds a day ahead), make the change, verify, and raise the TTL again later. Keep the old target running until traffic to it drops to zero, since some clients ignore TTLs.

## 288: What is the difference between L4 and L7 load balancing?

L4 (transport layer) load balancers route by IP and port without looking inside the traffic; they are fast and work for any TCP/UDP protocol (AWS NLB). L7 (application layer) load balancers understand HTTP and can route by path, host or header, terminate TLS and do redirects (AWS ALB, NGINX, Envoy).

## 289: What is connection draining?

When an instance is removed from a load balancer, connection draining (deregistration delay) stops new requests to it but lets existing ones finish for a set time. It prevents dropped requests during deploys and scale-in.

## 290: How do you manage SSH access to many servers?

Avoid shared keys. Use SSO-backed tools like AWS Systems Manager Session Manager, Teleport or short-lived SSH certificates from a CA (Vault can sign them). Every session is logged and access ends when someone leaves the team. Better still, make servers immutable so people rarely need to log in.

## 291: What is observability-driven development?

It means thinking about how you'll see a feature in production while you build it: adding logs, metrics and traces as part of the change, and checking them right after deploy. Developers own not just "it passes tests" but "I can see it working for users".

## 292: How do you handle a failing deploy at 5 PM on Friday?

Roll back first if users are affected, communicate in the team channel, and keep notes. Don't push risky fixes under pressure. Many teams avoid big risky deploys late on Fridays, but the better long-term goal is making deploys small and safe enough that timing doesn't matter much.

## 293: What is configuration as code beyond infrastructure?

It means keeping things like CI pipelines, dashboards, alert rules, feature flag defaults, DNS and even GitHub repo settings in code. Tools like Terraform providers for Grafana, PagerDuty and GitHub make this possible. It brings review, history and repeatability to everything.

## 294: How do you migrate an app from VMs to containers?

1. Containerize the app with a Dockerfile; move config to env vars and logs to stdout.
2. Make it stateless (move sessions and files out).
3. Add health checks and graceful shutdown.
4. Run it in staging on the target platform with real traffic tests.
5. Move traffic gradually (weighted DNS or load balancer) and keep the VMs ready for rollback.

## 295: What is a sidecar-less approach to observability in Kubernetes?

Instead of a log or proxy sidecar in every Pod, you run node-level agents (DaemonSets) that read logs from the node, and use eBPF-based tools that see network and system calls from the kernel. Examples are Cilium, Grafana Beyla and OpenTelemetry eBPF instrumentation. It cuts resource use and setup per Pod.

## 296: What is eBPF and why do DevOps tools use it?

eBPF lets small, safe programs run inside the Linux kernel. Tools use it for networking (Cilium), security monitoring (Falco, Tetragon) and observability (automatic HTTP metrics and traces) without changing app code. It has low overhead and sees everything happening on the node.

## 297: How do you keep base images patched?

Use a small, maintained base image, rebuild images regularly (for example weekly) even without code changes, and let Renovate or Dependabot bump base image digests. Scan running images and alert on new critical CVEs. Distroless or Chainguard-style minimal images reduce how much needs patching.

## 298: What are distroless images?

Distroless images contain only the app runtime and its libraries, with no shell or package manager. They are smaller and have fewer vulnerabilities, and attackers can't easily run shell commands inside. The tradeoff is harder debugging; you use `kubectl debug` with an ephemeral container instead.

## 299: How do you document infrastructure for a team?

Keep docs next to the code: a README per repo and module, architecture diagrams as code (Mermaid, Structurizr), runbooks linked from alerts, and decision records (ADRs) for big choices. A developer portal like Backstage can collect them. Old docs are worse than none, so update them as part of changes.

## 300: What is an architecture decision record (ADR)?

An ADR is a short document that records one important decision: the context, the options, the decision and its consequences. ADRs are stored in the repo and numbered. Later, people can see why things are the way they are, like "why we chose ECS over Kubernetes".

# Advanced Questions (301-450)

## 301: How would you design a deployment platform for 50 microservice teams?

Give teams a paved road: service templates (repo, Dockerfile, pipeline, Helm chart or similar), a shared CI/CD system with reusable workflows, GitOps with Argo CD per cluster, standard observability via OpenTelemetry, and self-service environments. Add guardrails with admission policies, OIDC-based cloud access and cost tags. Measure adoption and DORA metrics, and treat the platform as a product with its own roadmap and user feedback.

## 302: How does the Kubernetes control plane work?

- **kube-apiserver**: the front door; validates and stores objects.
- **etcd**: a consistent key-value store holding all cluster state.
- **kube-scheduler**: picks a node for each new Pod.
- **kube-controller-manager**: runs controllers (Deployment, ReplicaSet, Node, Job) that loop and move actual state toward desired state.
- **cloud-controller-manager**: talks to the cloud for load balancers, routes and nodes.

On nodes, the kubelet runs Pods through the container runtime, and kube-proxy (or an eBPF CNI) handles Service routing.

## 303: What is the reconciliation loop and why is it central to Kubernetes and GitOps?

A controller watches desired state and actual state and keeps acting to make them match: create a missing Pod, delete an extra one, update an old one. It is level-based, not event-based, so missed events don't matter; the next loop fixes things. GitOps tools apply the same idea with Git as desired state.

## 304: What happens step by step when you run kubectl apply on a Deployment?

1. kubectl sends the object to the API server (server-side apply or a patch).
2. The API server authenticates, authorizes (RBAC), runs admission controllers and webhooks, validates and stores it in etcd.
3. The Deployment controller sees the change and creates or updates a ReplicaSet.
4. The ReplicaSet controller creates Pods.
5. The scheduler assigns Pods to nodes.
6. The kubelet on each node pulls images and starts containers, then reports status.

## 305: What is server-side apply and why does it matter?

With server-side apply, the API server tracks which "field manager" owns each field and merges changes. It handles conflicts when several tools (Helm, Argo CD, an HPA) manage parts of one object, instead of overwriting each other. It replaces the big `last-applied-configuration` annotation used by client-side apply.

## 306: How do you write a Kubernetes operator and when is it worth it?

An operator is a custom controller plus Custom Resource Definitions that encode how to run a specific system, like a database: provision, back up, upgrade, fail over. You build it with frameworks like Kubebuilder or Operator SDK (Go), or with JS libraries using the Kubernetes client. It is worth it when operations are complex and repeated; for simple cases Helm or plain manifests are enough.

## 307: What is etcd's role and how do you protect it?

etcd stores all cluster state using the Raft consensus algorithm, so it needs an odd number of members (3 or 5) to keep a majority. Protect it with TLS, encryption at rest for Secrets, regular snapshots, fast disks and isolation from workloads. If etcd is lost without a backup, the cluster's state is gone. Managed Kubernetes handles this for you.

## 308: How does Kubernetes Service networking work under the hood?

Each Service gets a virtual ClusterIP. kube-proxy watches EndpointSlices and programs iptables or IPVS rules (or nftables in newer versions) on each node so traffic to the ClusterIP is sent to a ready Pod IP. eBPF-based CNIs like Cilium can replace kube-proxy and do this in the kernel more efficiently. CoreDNS gives Services DNS names.

## 309: How do you debug intermittent DNS failures in Kubernetes?

Check CoreDNS logs and metrics for errors and latency, and whether CoreDNS has enough replicas. Look at `ndots:5` in Pod `resolv.conf`, which causes several extra lookups for external names; use fully qualified names with a trailing dot or lower `ndots`. Check conntrack races on UDP and consider NodeLocal DNSCache. Test with a debug Pod running `dig`.

## 310: What is CPU throttling in containers and how do you spot it?

When a container hits its CPU limit, the Linux CFS quota pauses it until the next period (100 ms by default), which adds latency spikes even when average CPU looks low. Check `container_cpu_cfs_throttled_periods_total` vs `container_cpu_cfs_periods_total`. Fixes: raise or remove the CPU limit, keep requests accurate, or reduce bursty CPU work.

## 311: Why do many teams not set CPU limits but always set memory limits?

CPU is compressible: going over just slows you down, and without limits a Pod can use idle CPU on the node. Limits cause throttling even when the node has spare CPU. Memory is not compressible: if a Pod uses too much it can hurt others, so a limit (often equal to the request) protects the node. Requests still matter for scheduling and fairness.

## 312: What are Kubernetes QoS classes?

- **Guaranteed**: every container has requests equal to limits for CPU and memory. Last to be evicted.
- **Burstable**: some requests are set but not equal to limits.
- **BestEffort**: no requests or limits. First to be evicted under memory pressure.

Critical services should be Guaranteed or at least Burstable with good requests.

## 313: How would you run a multi-tenant Kubernetes cluster safely?

Use namespaces per tenant with RBAC, ResourceQuotas and LimitRanges, NetworkPolicies with default deny, Pod Security Admission at `restricted`, separate node pools for sensitive tenants, and policy engines for extra rules. For hostile tenants, namespaces aren't enough; use separate clusters, virtual clusters (vCluster) or sandboxed runtimes like gVisor or Kata Containers.

## 314: How do you handle a multi-cluster setup?

Reasons include regions, isolation and limiting blast radius. You need a way to deploy to many clusters (Argo CD ApplicationSets, Flux), shared identity and policy, multi-cluster service discovery or a global load balancer, and central observability. Treat clusters as cattle: create them from code so you can replace one instead of upgrading in place.

## 315: What are Argo CD ApplicationSets?

An ApplicationSet generates many Argo CD Applications from a template and generators: a list of clusters, folders in a Git repo, pull requests or cluster labels. For example, it can deploy a monitoring stack to every cluster labeled `env=prod`, or create a preview environment per open pull request.

## 316: How do you design a Git repository layout for GitOps at scale?

Common pattern: an "apps" repo or folder per service with a base and per-environment overlays, plus a "platform" folder for cluster add-ons. Use ApplicationSets to map folders to clusters. Avoid branches per environment because merges between them get messy; use folders instead. Separate access so only some people can merge to production folders.

## 317: How do you handle Helm chart drift and secrets in Argo CD?

Argo CD renders Helm charts itself (helm template) and compares the output to the cluster, so it doesn't use Helm's release state. Keep values in Git, pin chart versions, and avoid charts that generate random values on every render, which cause endless diffs. Secrets come from External Secrets or a secrets plugin, not from values files in Git.

## 318: What is the difference between Argo CD and Flux?

Both are CNCF graduated GitOps tools. Argo CD has a strong web UI, an Application resource model and multi-cluster management from one place. Flux is a set of controllers (source, kustomize, helm, image automation) with no built-in UI, configured fully through CRDs, and it is popular for a lightweight, per-cluster setup. The choice often comes down to UI needs and team preference.

## 319: How do you do safe Terraform applies at scale?

- Small state files split by domain and environment to limit blast radius.
- Plans in pull requests, applies only from CI after approval.
- Policy checks on plans (OPA/Conftest, Sentinel).
- `prevent_destroy` on critical resources.
- Drift detection jobs.
- Locks and separate credentials per environment.
- Avoid huge `-target` workflows except in emergencies.

## 320: How do you refactor Terraform code without destroying resources?

Use `moved` blocks to tell Terraform a resource changed its address, and `removed` blocks to stop managing something without destroying it.

```hcl
moved {
  from = aws_s3_bucket.assets
  to   = module.storage.aws_s3_bucket.assets
}

removed {
  from = aws_instance.legacy
  lifecycle {
    destroy = false
  }
}
```

Always check the plan shows no destroy for those resources.

## 321: What is a Terraform provider version lock and why commit it?

`.terraform.lock.hcl` records exact provider versions and checksums. Committing it means everyone and CI use the same provider build, just like `package-lock.json`. Upgrade providers on purpose with `terraform init -upgrade` and review the plan.

## 322: How do you handle secrets in Terraform state?

Terraform stores attribute values in state, including passwords for resources like databases. Use encrypted, access-limited backends; prefer letting the cloud manage the secret (for example RDS `manage_master_user_password` with Secrets Manager); use ephemeral resources and write-only arguments (Terraform 1.10/1.11+) where providers support them so values never land in state. OpenTofu also offers client-side state encryption.

## 323: How do you design CI/CD for a monorepo with dozens of services?

Use a build tool that understands the dependency graph (Nx, Turborepo, Bazel, Pants) to run only affected builds and tests, with remote caching. Give each service its own deploy pipeline triggered by changes in its folder or its dependencies. Keep shared CI config in one place. Watch out for one giant pipeline that blocks everyone when it is red.

## 324: How do you make builds reproducible?

Pin everything: base image digests, tool versions, lockfiles, provider versions. Avoid fetching "latest" anything at build time. Use deterministic build tools and hermetic builds (Bazel, Nix) for strong guarantees. Record provenance so you can rebuild the same artifact from the same inputs. Reproducible builds help with debugging and supply chain security.

## 325: What are the risks of long-lived CI credentials and how do you remove them?

They leak through logs, forks, compromised actions or ex-employees, and they often have broad rights. Replace them with OIDC federation to clouds, npm trusted publishing, short-lived tokens from a secret manager, and per-environment roles scoped to specific repos and branches. Audit what credentials still exist and rotate any that must remain.

## 326: How do you secure self-hosted runners?

Run them as ephemeral, single-use machines or Pods (Actions Runner Controller), so each job starts clean. Never use them for public repos with untrusted pull requests. Put them in isolated networks with only needed access, give them minimal cloud rights, and keep images patched. A persistent runner that runs untrusted code is an easy way into your network.

## 327: How do you verify an image is signed before it runs in Kubernetes?

Use an admission policy that checks signatures and attestations at deploy time: Kyverno `verifyImages`, Sigstore policy-controller, or Connaisseur. The policy names trusted identities (for example the GitHub workflow that builds images) and rejects unsigned images. Combine with digest pinning so a tag can't be swapped after signing.

## 328: How would you respond to a compromised npm dependency in your supply chain?

1. Find affected services using SBOMs or lockfile searches.
2. Pin or remove the bad version, rebuild and redeploy.
3. Check whether the malicious code ran in CI or production (install scripts can steal tokens).
4. Rotate any secrets those environments could reach.
5. Review logs for unusual outbound connections.
6. Add defenses: `npm ci --ignore-scripts` where possible, minimum release age rules in Renovate, trusted publishing, and allowlisted registries.

## 329: What is a software supply chain attack, and name a few real types?

It attacks something you depend on instead of your code directly. Types include typosquatting packages, hijacked maintainer accounts publishing malicious versions, compromised build systems (like SolarWinds), compromised CI actions (like the tj-actions/changed-files incident in 2025), and dependency confusion between private and public package names.

## 330: How does dependency confusion work and how do you prevent it?

If your private package `@acme-internal/utils` or `acme-utils` isn't scoped correctly, a package manager might pull a public package with the same name and a higher version that an attacker published. Prevent it with scoped packages tied to your private registry in `.npmrc`, registry proxies that block public lookups for internal names, and claiming your scope on the public registry.

## 331: How do you design a zero-trust network for internal services?

Don't trust traffic just because it is inside the network. Every service call is authenticated and authorized: mutual TLS with workload identities (SPIFFE/SPIRE, service mesh), fine-grained policies (which service can call which endpoint), short-lived credentials, and identity-aware proxies for human access. Network segmentation still helps, but identity is the main control.

## 332: What is SPIFFE?

SPIFFE is a standard for workload identity: each workload gets an ID like `spiffe://acme.com/ns/prod/sa/api` and short-lived certificates (SVIDs) to prove it. SPIRE is its reference implementation. Service meshes like Istio use SPIFFE IDs for mTLS. It lets services authenticate each other without shared secrets.

## 333: How would you design a disaster recovery plan for a web app in one AWS region?

Decide RPO and RTO per component with the business. Options from cheap to expensive: backups copied to another region (backup and restore), pilot light (data replicated, minimal infra ready), warm standby (scaled-down full stack), and multi-region active-active. Automate infrastructure with IaC so you can recreate it, replicate data (cross-region RDS replicas, S3 replication), and run regular DR drills.

## 334: What makes active-active multi-region hard?

Data. Two regions accepting writes need conflict handling or a database built for it (DynamoDB global tables, Spanner, CockroachDB), and you face latency between regions. You also need global routing with health checks, region-aware caches, idempotent processing, and testing for partial failures. Many teams pick active-passive because it is simpler.

## 335: What is cell-based architecture?

You split the system into many independent copies called cells, each serving a subset of customers with its own compute and data. A thin routing layer sends each customer to their cell. A bad deploy or failure only affects one cell, and you scale by adding cells. AWS uses it widely to limit blast radius.

## 336: How do you deploy safely to a cell-based or multi-region system?

Deploy in waves: one canary cell first, then a small percentage of cells, then larger batches, with bake time and automatic health checks between waves. Never deploy to all regions at once. Make each wave easy to roll back. This is how large cloud providers roll out changes.

## 337: What is static stability?

A statically stable system keeps working during a failure without needing to make changes, like launching new instances. For example, you run enough capacity in each AZ to handle the loss of another AZ, instead of relying on autoscaling during the outage when the control plane might be slow. It trades cost for resilience.

## 338: What are the main failure modes of retries in distributed systems?

Retries multiply load: if each of three layers retries three times, one user request can turn into 27 calls during an outage (retry storm). Retries of non-idempotent operations cause duplicates. Mitigations: retry at one layer only, use budgets (for example retries limited to 10% of requests), backoff with jitter, idempotency keys and circuit breakers.

## 339: How do you design idempotent APIs for safe retries?

Clients send an idempotency key with each write request. The server stores the key with the result; if the same key comes again, it returns the stored result instead of doing the work twice. Store keys in a database with a unique constraint and a TTL. Stripe's API is the classic example.

## 340: What is load shedding?

When a service is overloaded, it deliberately rejects some requests (fast 503s) to keep serving the rest well, instead of slowing down for everyone and collapsing. You can shed low-priority traffic first, use concurrency limits, and check queue time. Adaptive concurrency limits adjust automatically based on latency.

## 341: How do you prevent a cascading failure?

Use timeouts everywhere, bounded queues and connection pools, circuit breakers, load shedding, bulkheads (separate pools for different dependencies), and backpressure. Make clients back off. Test with chaos experiments that slow dependencies down, not just kill them, because slowness causes most cascades.

## 342: How do you handle a slow memory leak in a Node.js service in production?

Confirm with memory metrics (RSS and heap used growing over days). Take heap snapshots from one instance (`node --heapsnapshot-signal=SIGUSR2` or the inspector) at two points and compare them in Chrome DevTools to see which objects grow. Common causes are unbounded caches, listeners never removed and closures holding big objects. As a short-term guard, restarts keep users safe, but fix the root cause.

## 343: How do you do capacity planning for a service?

Measure how much load one instance handles at your latency target (load test to find the knee), know current peak traffic and growth trends, and plan headroom for spikes, failures (N+1 or zone loss) and deploys. Track saturation signals. Revisit after big feature launches or architecture changes.

## 344: How would you load test before a major launch?

Build realistic scenarios from production traffic patterns (mix of endpoints, think time, data sizes). Use k6, Artillery or Gatling against a production-like environment with production-like data. Ramp up past expected peak to find limits, watch all dependencies (databases, caches, third parties), and fix bottlenecks. Coordinate with third parties and test autoscaling and rate limits too.

## 345: How do you run chaos experiments safely?

Start with a clear hypothesis ("if one AZ's Pods die, error rate stays under 1%"). Begin in staging, then small production experiments with a limited blast radius, abort conditions tied to SLOs, and people watching. Expand slowly. Record results and fix what fails. Always have a fast way to stop the experiment.

## 346: How do you choose SLO windows and alerting thresholds together?

A 30-day rolling window is common. Use multi-window, multi-burn-rate alerts: for example page when 2% of the budget burns in 1 hour (burn rate 14.4) and also 5% in 6 hours (burn rate 6), with a short window (5 minutes, 30 minutes) to make sure it is still happening; open a ticket for 10% in 3 days. This catches fast outages quickly and slow burns without noise.

## 347: What does a multi-window burn rate alert look like in PromQL?

```promql
(
  job:slo_errors_per_request:ratio_rate1h{job="api"} > (14.4 * 0.001)
and
  job:slo_errors_per_request:ratio_rate5m{job="api"} > (14.4 * 0.001)
)
```

Here `0.001` is the error budget for a 99.9% SLO, and the two series are recording rules computing the error ratio over 1 hour and 5 minutes. Tools like Sloth or Pyrra generate these rules from an SLO spec.

## 348: How do you set SLOs for a service with dependencies that have lower SLOs?

Your availability can't beat your critical dependencies multiplied together unless you design around them. If you depend serially on three services at 99.9%, your best case is about 99.7%. Add caching, fallbacks, async processing or redundancy, or make the dependency non-critical. Talk with dependency owners about raising their targets if needed.

## 349: What are SLO-based release policies?

The team agrees in advance what happens when the error budget runs out: for example, freeze feature releases for that service except reliability fixes until the budget recovers, and spend sprint time on reliability work. When budget is healthy, the team can take more risk. This turns reliability vs speed into a data-driven decision.

## 350: How do you reduce alert fatigue in a large organization?

Measure pages per on-call shift and per service, find the top noisy alerts and delete or fix them, move from cause-based to SLO-based alerting, route alerts to owning teams (not a central ops team), require runbooks, and review alerts after every incident. Set a target, like fewer than two pages per shift.

## 351: How do you run an effective postmortem process across teams?

Use a template (summary, impact, timeline, root causes and contributing factors, what went well, action items with owners and dates). Hold a meeting with the people involved, focused on learning. Track action items to completion in the normal backlog. Share postmortems widely and look across them for patterns, like repeated config errors.

## 352: Why is "root cause" a misleading term?

Complex system failures usually come from several contributing factors at once: a bad config, a missing alert, a confusing UI, a retry storm. Picking one "root cause" (often "human error") hides the others. Modern practice talks about contributing factors and asks how the system made the mistake easy and the detection slow.

## 353: How do you measure developer experience on a platform?

Combine system data (build times, deploy frequency, time to first deploy for new services, pipeline failure rate) with surveys (satisfaction, perceived friction) and frameworks like SPACE or DX Core 4. Watch where developers wait or file tickets. Fix the biggest pain points first and track whether they improve.

## 354: How do you handle a platform migration (for example Jenkins to GitHub Actions) for 200 repos?

Inventory pipelines and group them by pattern. Build reusable workflows covering the common patterns, migrate a few pilot repos, then use automation (scripts or GitHub Actions Importer) to convert the rest in batches. Run old and new side by side for a while, set a deadline, offer office hours, and track progress on a dashboard.

## 355: How do you design environments for fast feedback without huge cost?

Use ephemeral preview environments per pull request with scaled-down resources and shared backing services where safe (one shared database server with a database per preview). Auto-delete on merge or after a time limit. Use contract tests and service virtualization for heavy dependencies. Keep one long-lived staging that mirrors production for final checks.

## 356: How do you test a change that depends on production data shape?

Use anonymized or synthetic copies of production data in staging, shadow traffic (send a copy of real requests to the new version and compare without returning its responses), dark launches behind flags, and canaries. Never copy raw personal data into lower environments without masking.

## 357: How do you safely run a large data backfill in production?

Run it as a separate, idempotent, resumable job that processes in small batches with checkpoints. Throttle it to avoid overloading the database (watch replica lag and CPU), run during low traffic if possible, and make it easy to pause. Test on a copy first. Monitor progress and errors and have a plan to undo it.

## 358: How do you handle zero-downtime migrations for a big table?

Avoid long locks: add columns as nullable without defaults (or with cheap defaults, depending on the database version), create indexes concurrently (`CREATE INDEX CONCURRENTLY` in Postgres), backfill in batches, and use expand and contract. For bigger changes, use online schema change tools like gh-ost or pt-online-schema-change for MySQL, or pgroll for Postgres. Always check lock behavior for your database version.

## 359: What is the outbox pattern and why does it matter for deployments?

When a service must update its database and publish an event, doing both separately can lose one if it crashes in between. With the outbox pattern, it writes the event to an outbox table in the same transaction, and a separate process publishes events from the table. This keeps data and events consistent through restarts and deploys.

## 360: How do you version message formats between services that deploy independently?

Make changes backward and forward compatible: only add optional fields, never remove or change meaning of fields without a new version, and have consumers ignore unknown fields. Use a schema registry with compatibility checks (Avro, Protobuf, JSON Schema). Deploy consumers that understand the new format before producers start sending it.

## 361: How do you design a rollback strategy for a release that includes infrastructure, app and data changes?

Split the release into independently reversible steps: infrastructure first (additive), then backward-compatible schema changes, then app code behind a flag, then flip the flag, and only later remove old paths. Each step has its own rollback. Avoid bundling irreversible steps with risky code changes.

## 362: How do you investigate "it got slow after the last deploy" when nothing obvious changed?

Compare the deploy diff including dependency upgrades (lockfile changes), base image and runtime version changes, and config changes. Compare canary and stable metrics, flame graphs or CPU profiles before and after, and traces of slow requests. Check if the deploy restarted caches or connection pools (cold caches) and whether traffic patterns changed at the same time.

## 363: How do you profile a Node.js service in production safely?

Use low-overhead continuous profiling (for example Pyroscope via Grafana, Datadog Profiler or the OpenTelemetry profiling signal as it matures) or capture a short CPU profile from one instance with `--cpu-prof` or the inspector, taken out of rotation if needed. Look at flame graphs for hot functions. Avoid attaching heavy debuggers to busy production instances.

## 364: What is continuous profiling?

Continuous profiling samples CPU, memory allocation and other resources from production services all the time with low overhead, and stores profiles you can query by time, service and version. You can compare a profile before and after a deploy to see which functions got slower. OpenTelemetry added profiles as a new signal.

## 365: How do you scale Prometheus for a large organization?

A single Prometheus works up to millions of series, but for global views and long retention you use a horizontally scalable system: Thanos, Grafana Mimir, Cortex or VictoriaMetrics, with Prometheus or the OpenTelemetry Collector remote-writing to it. Shard scraping, use recording rules for expensive queries, enforce cardinality limits per tenant, and keep local retention short.

## 366: How do you design log storage that is affordable at terabytes per day?

Index less: tools like Grafana Loki index only labels and store compressed chunks in object storage. Sample or drop low-value logs at the collector, keep hot storage short and archive to cheap object storage, route audit logs separately, and convert high-volume patterns into metrics. Set quotas per team.

## 367: How do you correlate logs, metrics and traces?

Use the same resource attributes (service name, version, environment) on all signals, inject trace and span IDs into log lines, and attach exemplars (trace IDs) to histogram metrics. Then a dashboard spike links to example traces, and a trace links to its logs. OpenTelemetry SDKs and log bridges do the ID injection.

## 368: How does the OpenTelemetry Collector fit into a DevOps architecture?

The Collector receives telemetry (OTLP, Prometheus, logs from files), processes it (batching, filtering, adding Kubernetes metadata, tail sampling, redaction) and exports to one or more backends. You often run it as an agent DaemonSet on nodes plus a gateway deployment. It decouples apps from vendors and gives one place to control cost and data quality.

## 369: What is tail-based sampling and what does it cost operationally?

Tail sampling decides whether to keep a trace after it finishes, so you can keep all slow or failed traces and only a small share of normal ones. The cost is that all spans of a trace must reach the same Collector instance, which needs a load-balancing exporter by trace ID, and it uses memory to buffer traces. Head sampling is cheaper but can miss rare errors.

## 370: How do you keep observability costs under control?

Set budgets per team, drop unused metrics (find series no dashboard or alert uses), limit cardinality, sample traces, filter debug logs at the collector, shorten retention, and move to cheaper storage tiers. Show each team its telemetry bill. Review the top 10 most expensive metrics and log sources every month.

## 371: How do you design on-call for a global team?

Use follow-the-sun rotations so people are on-call during their daytime when possible, with clean handoffs (notes on ongoing issues). Have regional primaries and a global escalation path. Keep alert routing and runbooks the same everywhere. Compensate fairly and track load per region.

## 372: What is a "sev" level system and how do you define it?

Severity levels classify incidents by impact, for example: SEV1 full outage or data loss for many users, SEV2 major feature broken or big performance drop, SEV3 minor issue with a workaround. Each level defines who gets paged, update frequency, and whether executives and customers are informed. Clear definitions avoid debates during incidents.

## 373: How do you handle security incidents differently from normal outages?

Security incidents need evidence preservation (don't just rebuild instances before taking snapshots and logs), tight communication on a need-to-know basis, legal and compliance involvement, and possibly customer or regulator notification within deadlines. Containment (revoke credentials, isolate systems) comes first. Have a separate security incident runbook and practice it.

## 374: How would you respond if AWS keys were leaked in a public repo?

1. Deactivate and delete the keys right away and create new ones if needed.
2. Check CloudTrail for what the keys did since the leak (new users, instances, data access).
3. Remove anything an attacker created and look for persistence (new IAM users, roles, access keys).
4. Rotate other secrets that might be exposed.
5. Remove the key from Git history and find how it got committed.
6. Replace long-lived keys with roles and OIDC.

## 375: How do you design IAM for a large AWS organization?

Central identity through IAM Identity Center (SSO) with permission sets per role, no IAM users for humans, roles for workloads, service control policies as guardrails (deny disabling CloudTrail, deny unused regions), permission boundaries for delegated role creation, and regular access reviews with IAM Access Analyzer. Use tags and attribute-based access control to scale.

## 376: What are service control policies?

SCPs are AWS Organizations policies that set the maximum permissions for accounts. They don't grant anything; they only limit. For example, an SCP can deny all actions outside approved regions, or deny deleting the central CloudTrail. Even an account's admin can't get around them.

## 377: How do you audit infrastructure for compliance continuously?

Use cloud-native tools (AWS Config rules, Security Hub, Azure Policy, GCP Security Command Center) and policy-as-code scanners on IaC (Checkov, Trivy). Feed findings into tickets with owners. Keep evidence automatically for frameworks like SOC 2 and ISO 27001 through tools like Vanta or Drata. The goal is compliance checked every day, not once a year.

## 378: How do you handle secrets for workloads across multiple clouds?

Prefer workload identity federation so each cloud trusts the other's identity tokens without static keys (for example GCP workload identity federation trusting AWS roles or Kubernetes service accounts). Use one central secret manager like Vault for shared secrets, or sync between cloud managers with External Secrets. Keep secret access logged everywhere.

## 379: How do you manage TLS certificates at scale?

Automate issue and renewal with ACME (Let's Encrypt, cert-manager, cloud certificate managers), alert on expiry well in advance, keep an inventory of all certificates, and plan for shorter lifetimes (the CA/Browser Forum approved reducing public certificate lifetimes step by step to 47 days by 2029). Use mTLS with short-lived certs inside the mesh. Manual certificate handling causes many outages.

## 380: How do you design a CI system that handles thousands of jobs per hour?

Autoscaling ephemeral runners on Kubernetes or VMs (Actions Runner Controller, GitLab runner autoscaling), with warm pools to cut start time, remote build caches (Bazel, Nx, Turborepo), registry mirrors close to runners, separate queues for priority work (main branch, hotfixes), and metrics on queue time and failure rates. Spot instances cut cost for retryable jobs.

## 381: What is a merge queue and why use it?

A merge queue tests pull requests in order against the latest `main` plus the changes ahead of them before merging. It stops "semantic merge conflicts" where two pull requests pass separately but break `main` together. GitHub, GitLab (merge trains) and tools like Mergify support it. It matters for busy repos with many merges per hour.

## 382: How do you keep main always green in a busy repo?

Use a merge queue, require passing checks and up-to-date branches, quarantine flaky tests quickly with owners and deadlines, run fast pre-merge checks and slower checks post-merge with automatic revert or alert, and have a "build cop" rotation. If main breaks, fixing it beats all other work.

## 383: How do you handle flaky tests at scale?

Track flakiness per test automatically (rerun failed tests and record pass-on-retry), quarantine flaky ones so they don't block merges but still run, assign owners, and fix common causes like shared state, time and ordering dependencies, and real network calls. Report flaky test counts per team. Never let "just rerun" become normal.

## 384: How do you decide between a service mesh and a library-based approach for resilience?

A mesh gives uniform mTLS, retries, timeouts and telemetry for all languages without code changes, but adds operational complexity and some latency. Libraries (or framework middleware) are simpler and give more app context but must be implemented per language. Small Node.js-only setups often use libraries; large polyglot setups with strict security needs often adopt a mesh, possibly in ambient or sidecar-less mode.

## 385: What changed with Istio ambient mode?

Ambient mode removes per-Pod sidecars. A per-node "ztunnel" handles L4 mTLS and basic policy, and optional "waypoint" proxies per namespace or service handle L7 features. This lowers resource use and makes upgrades easier since apps don't need restarts to update proxies. It became generally available in Istio 1.24.

## 386: How do you approach Kubernetes cost optimization?

Right-size requests using actual usage (VPA recommendations, Goldilocks), use Karpenter or cluster autoscaler with bin packing and spot for stateless workloads, scale non-prod to zero at night, delete idle namespaces and PVCs, and use tools like OpenCost or Kubecost to show cost per namespace and team. Over-requesting is usually the biggest waste.

## 387: What is the Vertical Pod Autoscaler and its trade-offs?

VPA recommends or sets CPU and memory requests based on usage. In "recommend" mode it is safe and useful for right-sizing. In auto mode it used to restart Pods to apply new values; newer Kubernetes versions support in-place Pod resize, which lowers that cost. Don't combine VPA and HPA on the same CPU or memory metric, since they fight each other.

## 388: What is in-place Pod resize?

It lets you change a running container's CPU and memory requests and limits without recreating the Pod. It went beta in Kubernetes 1.33 and GA in 1.35. It helps with workloads that need more resources at startup, like JVM or heavy Node.js apps, and with VPA.

## 389: How do you handle large Node.js app startup time in Kubernetes?

Use a startup probe so liveness doesn't kill slow-starting Pods, keep images small and pulled ahead (image pre-pulling or a local cache), lazy-load heavy modules, warm caches in the background, and avoid doing migrations at app startup. For autoscaling, keep enough warm replicas so new Pods aren't needed in the first seconds of a spike.

## 390: What is a startup probe?

A startup probe tells Kubernetes the app is still starting. Liveness and readiness probes are paused until it succeeds, so slow starters aren't killed early.

```yaml
startupProbe:
  httpGet:
    path: /healthz
    port: 3000
  failureThreshold: 30
  periodSeconds: 2
```

This gives the app up to 60 seconds to start.

## 391: Why should liveness probes not check dependencies?

If liveness checks the database and the database goes down, Kubernetes restarts every Pod at once. That doesn't fix the database and adds a restart storm and cold caches. Liveness should only check if the process itself is stuck. Readiness can consider dependencies carefully, but even then, failing all Pods' readiness at once removes all capacity.

## 392: How do you design health check endpoints correctly?

Keep liveness cheap and local (is the event loop responsive?). Make readiness reflect whether this instance can serve traffic (warmed up, not shutting down, has its own required resources). During shutdown, fail readiness first so traffic drains. Keep a separate deep health endpoint for dashboards and synthetic checks, not for probes.

## 393: How do you run database migrations safely in Kubernetes?

Run them as a Kubernetes Job (or Argo CD PreSync hook, Helm pre-upgrade hook) before the new app version rolls out, not inside each app Pod at startup (many Pods would race). Use migration locks in the tool, make migrations backward compatible, set timeouts, and make the deploy stop if the migration fails.

## 394: How do you handle stateful WebSocket connections during deploys?

Long-lived connections don't drain quickly. On SIGTERM, tell clients to reconnect (send a close frame with a reason), then wait a bit before exiting. Clients reconnect with jitter to other instances. Keep connection state in a shared store (Redis pub/sub) so any instance can serve any client, and increase the termination grace period for these Pods.

## 395: How do you safely change a load balancer or ingress controller in production?

Run the new one alongside the old one with its own address. Test it with internal traffic or a test hostname, then shift real traffic gradually with weighted DNS or a front-door load balancer. Compare error rates and latency. Keep the old one ready for rollback until traffic has fully moved and stayed stable.

## 396: What is the impact of NAT gateways on cost and reliability, and how do you reduce it?

NAT gateways charge per GB processed, which can be huge for traffic to S3, ECR or other AWS services. They are also per-AZ, so one per AZ is needed for resilience. Reduce cost with VPC endpoints (gateway endpoints for S3 and DynamoDB are free), pulling images through endpoints, and avoiding cross-AZ traffic through one NAT.

## 397: How do you design network connectivity between many VPCs and on-prem?

Use a hub-and-spoke model with AWS Transit Gateway (or Azure Virtual WAN, GCP Network Connectivity Center) instead of a mesh of peerings. Plan non-overlapping IP ranges from the start with an IPAM tool. Connect on-prem with Direct Connect or VPN to the hub. Centralize egress and inspection if needed, and use PrivateLink for service-to-service access across accounts.

## 398: How do you avoid IP address exhaustion in Kubernetes on AWS?

The VPC CNI gives each Pod a real VPC IP, so subnets can run out. Use bigger subnets, secondary CIDR ranges (like 100.64.0.0/10) for Pods, prefix delegation to assign /28 blocks per node, or IPv6 clusters. Plan subnet sizes for peak Pod count, not node count.

## 399: How do you make IaC changes safe for networks and DNS, which can cause big outages?

Small, separate state for networking, required reviews from network owners, plans posted on pull requests with highlighted destroys and replaces, `prevent_destroy` on core resources, staged rollout across environments, and change windows for risky changes. Have a tested way to roll back (keep old configs) and monitor reachability with synthetic checks during the change.

## 400: How do you test disaster recovery realistically?

Run scheduled DR drills: restore databases from backups into a clean account, recreate the stack from IaC in another region, and run real traffic or synthetic checks against it. Measure the actual RTO and RPO and compare to targets. Include people steps: who decides to fail over, how DNS changes, how customers are told. Fix gaps and repeat.

## 401: How would you migrate a monolith deployment from manual releases to continuous delivery?

1. Put everything in version control, including config and infra.
2. Automate the build and add a fast test suite.
3. Make one automated deploy to staging, then production, still manually triggered.
4. Add monitoring and quick rollback.
5. Shrink release size: release weekly, then daily.
6. Add feature flags and trunk-based development.

Measure DORA metrics before and after to show progress.

## 402: How do you handle compliance requirements like separation of duties in CD?

Instead of a separate team deploying, use pull request reviews by someone other than the author, protected branches, automated checks, and pipeline-enforced approvals with logs. Auditors accept automated controls when they are enforced and recorded. Keep evidence: who approved, what was deployed, from which commit, signed artifacts.

## 403: How do you design pipelines for regulated environments (finance, health)?

Same practices plus stronger controls: immutable audit logs, signed and attested artifacts, policy gates (vulnerability thresholds, approvals), change records automatically created from pipeline data, strict access to production with break-glass procedures, encrypted data everywhere and data residency controls. Automation usually makes compliance easier, not harder.

## 404: What is break-glass access?

Break-glass is an emergency way to get elevated production access when normal paths fail or during a severe incident. It is tightly controlled: rarely used, requires justification, alerts the security team, is time-limited and fully logged, and is reviewed afterward. Without it, people create unofficial backdoors.

## 405: How would you introduce DevOps practices in a company with separate dev and ops teams?

Start small with one product team and one ops engineer working together. Agree on shared goals (SLOs, lead time). Automate the most painful manual step first, often deploys. Share on-call gradually with good runbooks. Show results with metrics and spread the practices. Don't just rename ops to "DevOps team"; that creates a new silo.

## 406: What are team topologies and how do they relate to DevOps?

Team Topologies describes four team types: stream-aligned (deliver features end to end), platform (provide self-service internal services), enabling (help other teams learn new skills) and complicated-subsystem (own hard specialized parts). It also defines interaction modes. It helps structure DevOps at scale so product teams own their services while platforms reduce cognitive load.

## 407: How do you measure the success of a platform team?

Adoption by product teams (voluntary is best), time to create and deploy a new service, DORA metrics for teams on the platform, developer satisfaction surveys, number of support tickets, and incident rates tied to platform components. A platform nobody uses unless forced is not succeeding.

## 408: What is a golden path?

A golden path (or paved road) is the recommended, supported way to build and run a type of service: a template with the right framework, pipeline, observability, security and deploy setup already wired. Teams can leave it, but then they own more themselves. It makes the right thing the easy thing.

## 409: How do you design a self-service environment provisioning system?

Give developers a portal or CLI that creates environments from templates (Backstage scaffolder, Crossplane compositions, Terraform modules behind a pipeline). Apply guardrails automatically: naming, tags, quotas, network rules, expiry dates. Track ownership and cost. Approvals only for unusual or expensive requests.

## 410: What is Crossplane?

Crossplane is a Kubernetes add-on that manages cloud resources (databases, buckets, queues) as Kubernetes custom resources. Platform teams define "compositions", like a `PostgresInstance` resource that creates an RDS instance with backups, subnet group and secrets. Developers request it with a small YAML file, and Crossplane keeps reconciling it like any controller.

## 411: How do you handle the bus factor for infrastructure knowledge?

Everything in code, docs next to code, runbooks tested by different people, pairing on infrastructure changes, rotating on-call and ownership, recorded architecture decisions, and onboarding exercises like "recreate the staging environment from scratch". If only one person can do something, that's a single point of failure.

## 412: How do you design for cloud provider outages?

Know which services you depend on and their regional or global scope. Spread across AZs at minimum, use multi-region for critical paths if the business needs it, avoid hidden dependencies on a single region's control plane (for example for IAM or DNS changes during failover), and keep failover steps pre-provisioned and static. Some teams also keep a minimal status page or read-only mode on another provider.

## 413: What is a control plane vs data plane dependency in cloud services?

The data plane does the actual work (serving requests to an existing load balancer). The control plane creates or changes resources (launching instances, updating routes). Control planes are often less available than data planes. A good failover plan relies on data planes that are already running, not on calling control plane APIs during the outage.

## 414: How would you handle a full outage of your CI/CD system?

Have a documented, tested emergency deploy path that doesn't depend on the CI system, using artifacts already in the registry and limited credentials held by a few people with break-glass logging. Keep rollback possible through GitOps or the orchestrator directly. Don't let the CI system itself be a single point of failure for production fixes.

## 415: How do you keep build artifacts and dependencies available if public registries go down?

Use a pull-through cache or artifact repository (Artifactory, Nexus, ECR pull-through cache, Verdaccio for npm) and point builds at it. Mirror base images into your own registry. This also speeds up builds, protects against deleted packages, and lets you block known malicious versions.

## 416: How do you handle Docker Hub rate limits?

Authenticate pulls, mirror frequently used images into your own registry (ECR, GHCR, Artifact Registry), use pull-through caches, and use official images from other public registries like `public.ecr.aws`. Unauthenticated pulls are limited per IP, which shared CI and NAT IPs hit quickly.

## 417: How does a container runtime isolate processes?

Linux namespaces give each container its own view of process IDs, network, mounts, hostnames, users and IPC. Cgroups limit CPU, memory and I/O. Seccomp filters system calls, capabilities drop root powers, and LSMs like AppArmor or SELinux add access rules. The kernel is still shared, which is why kernel bugs can lead to escapes.

## 418: How do you harden containers in Kubernetes?

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
  seccompProfile:
    type: RuntimeDefault
```

Plus: minimal images, no host mounts or host network, `automountServiceAccountToken: false` if the app doesn't call the API, NetworkPolicies and image signing.

## 419: What is runtime security monitoring?

It watches what containers actually do while running: unexpected shells, writes to sensitive files, unusual network connections or privilege escalations. Falco and Tetragon use eBPF to detect these and alert or block. It catches attacks that got past build-time scanning.

## 420: How do you design a secrets architecture that survives a compromise of one service?

Each service has its own identity and can read only its own secrets. Secrets are short-lived or dynamic (database credentials per Pod with expiry). Access is logged and alerted on anomalies. Encryption keys are separated per domain with KMS. Rotation is automated so a leak can be fixed in minutes. Blast radius is one service, not the whole system.

## 421: What is envelope encryption?

Data is encrypted with a data key, and the data key is encrypted with a master key stored in a KMS. You store the encrypted data key next to the data. To decrypt, you ask KMS to decrypt the data key. Master keys never leave the KMS, rotation is easier, and KMS calls are few. Kubernetes Secret encryption with KMS v2 uses this approach.

## 422: How do you approach backups for Kubernetes clusters?

If clusters are built from GitOps and IaC, you mainly need to back up persistent data (volumes, managed databases) and anything not in Git. Velero backs up Kubernetes resources and volume snapshots. Regularly test restoring to a new cluster. Don't rely on etcd snapshots alone for application data.

## 423: How do you design logging for audit purposes?

Audit logs record who did what, when, from where, and the result, for security-sensitive actions (logins, permission changes, data exports, deploys). Store them separately from app logs, append-only (S3 Object Lock, write-once storage) and in a separate account with limited access, with long retention as required by compliance. Alert on suspicious patterns.

## 424: How do you enforce that all infrastructure changes go through IaC?

Remove write access to production consoles for most people (read-only roles), give CI the deploy roles, detect drift on a schedule and alert, use SCPs or policies to deny certain manual actions, and tag IaC-managed resources so manual ones stand out. Keep a break-glass path for emergencies with follow-up to codify changes.

## 425: How would you design a rollout of a new Node.js major version across 100 services?

Track runtime versions in a service catalog. Update the base image and CI matrix centrally, run test suites on the new version in CI for all services, and let Renovate open pull requests. Roll out with canaries per service and watch error rates, memory and latency. Set a deadline before the old version's end of life and help teams that are stuck on incompatible dependencies.

## 426: How do you decide what to automate first?

Pick tasks that are frequent, error-prone, slow, or that block others (like deploys, environment setup, certificate renewal). Estimate time saved vs effort. Automate what causes incidents or pages first. Don't automate a process you don't understand yet; do it manually a few times and write it down first.

## 427: When is automation dangerous?

When it acts on wrong data fast and at scale, like a script that deletes "unused" resources and deletes production, or an autoscaler that scales to zero because of a broken metric. Add safety limits (max changes per run), dry runs, rate limits, approvals for destructive actions, and clear logs. Automation should fail safe.

## 428: How do you handle a very large Terraform plan that takes 30 minutes?

Split the state into smaller root modules by domain and lifecycle (network, data, apps). Reduce data sources and API calls, avoid huge `for_each` over many items in one state, raise parallelism carefully, and use tools like Terragrunt to orchestrate many small stacks. Smaller states are faster and also reduce blast radius.

## 429: How do you handle dependencies between Terraform stacks?

Use outputs from one stack as inputs to another through remote state data sources, a parameter store (SSM, Consul), or a stack orchestration tool (Terragrunt dependencies, HCP Terraform Stacks). Prefer publishing a few stable values (VPC ID, subnet IDs) over reading the full state of another stack. Apply in dependency order.

## 430: What is the difference between Terraform, Crossplane and Pulumi for platform teams?

Terraform/OpenTofu: plan-and-apply runs from CI, huge provider ecosystem, HCL. Pulumi: same model with general-purpose languages and good testing. Crossplane: continuous reconciliation inside Kubernetes with custom APIs for developers. Many platforms combine them, for example Terraform for foundations (accounts, networks) and Crossplane or templates for app-level resources.

## 431: How would you build an internal tool in Node.js to check deploy health automatically?

Write a small service or CLI that queries Prometheus after a deploy and fails if errors went up.

```js
const PROM = process.env.PROM_URL;

async function errorRate(version) {
  const q = `sum(rate(http_requests_total{version="${version}",status=~"5.."}[5m]))
    / sum(rate(http_requests_total{version="${version}"}[5m]))`;
  const res = await fetch(
    `${PROM}/api/v1/query?query=${encodeURIComponent(q)}`,
  );
  const body = await res.json();
  return Number(body.data.result[0]?.value[1] ?? 0);
}

const rate = await errorRate(process.argv[2]);
if (rate > 0.01) {
  console.error(`Error rate ${rate} too high`);
  process.exit(1);
}
```

In practice, tools like Argo Rollouts analysis do this for you.

## 432: How do you choose between building and buying DevOps tooling?

Buy (or use open source) when the problem is common and not your core business: CI, monitoring, incident management, feature flags. Build when your needs are unique and the tool gives you a real advantage, or when vendor cost at your scale is much higher than engineering cost. Include maintenance, on-call and upgrades in the build estimate.

## 433: How do you avoid vendor lock-in with cloud services?

Use open standards where they matter (containers, OpenTelemetry, SQL, S3-compatible APIs), keep IaC so you understand what you use, and isolate provider-specific code behind small adapters. But accept some lock-in: managed services save a lot of work, and full portability is expensive. Decide per component based on the real chance of moving.

## 434: How do you evaluate the reliability impact of a new architecture proposal?

Ask: what are the failure modes of each component, what happens when each dependency is slow or down, what is the blast radius, how do we deploy and roll back, how do we observe it, what's the new on-call burden, and how does it scale. Run a design review or pre-mortem ("imagine this caused an outage next year; why?").

## 435: What is a pre-mortem?

Before launching something, the team imagines it has already failed badly and lists all the reasons why. This makes it safe to raise worries and finds risks early. Each risk gets a mitigation, an owner or an explicit acceptance.

## 436: How would you design observability for a new microservices system from scratch?

Instrument every service with OpenTelemetry SDKs (traces, metrics, logs with trace IDs), send through Collectors, and store in backends with good correlation. Define standard resource attributes and naming conventions. Create SLOs for user journeys, RED dashboards per service, and USE dashboards for infrastructure. Alert on SLO burn, link alerts to runbooks, and budget for data volume.

## 437: How do you trace a request across async boundaries like queues?

Inject the trace context (W3C `traceparent`) into message headers or attributes when publishing, and extract it when consuming. The consumer span links to (or is a child of) the producer span. OpenTelemetry instrumentations for SQS, Kafka and RabbitMQ do this; for custom queues you use the propagation API manually.

## 438: How do you handle time-sensitive operational data like clock drift?

Run NTP (or the cloud's time sync service, like Amazon Time Sync) on all hosts, monitor clock offset, and avoid logic that depends on exact clocks across machines. Use monotonic clocks for durations inside a process. Clock drift breaks TLS, token expiry checks, distributed locks and log ordering.

## 439: How do you approach performance regressions in CI?

Run benchmarks or load tests on stable, dedicated runners with fixed resources, compare against a baseline from `main`, and fail or warn when results get worse beyond a threshold. Track trends over time, since one-off results are noisy. Tools like k6 thresholds, Lighthouse CI and benchmark actions help.

## 440: How do you handle configuration changes as carefully as code changes?

Config causes many big outages. Treat it like code: version control, review, validation (schemas, dry runs), staged rollout with canaries, and fast rollback. Dynamic config systems should support gradual rollout and automatic revert on errors. Many large cloud outages were caused by one bad config pushed everywhere at once.

## 441: How do you prevent a bad config from being pushed globally at once?

Validate configs before rollout (schema, lint, test in a canary environment), roll out in waves per region or cell with bake time, monitor health between waves with automatic halt, and keep the previous version ready to restore. Make the system fail safe on invalid config: keep using the last known good config instead of crashing.

## 442: How do you design a feature flag system for high reliability?

Evaluate flags locally in the app from a cached ruleset (SDK downloads rules and gets updates by streaming or polling), so a flag service outage doesn't break the app. Have safe defaults in code, audit logs for changes, gradual rollout percentages with consistent hashing per user, and kill switches for risky features. Monitor flag changes on dashboards next to deploys.

## 443: How do you safely retire an old service?

Find all callers through traces, logs and network data. Announce the date, help callers move, then reduce traffic gradually (return warnings, then brownouts with short planned failures to find hidden callers). Turn it off but keep it ready to restart for a while. Then delete infrastructure with IaC, archive data according to retention rules, and remove dashboards and alerts.

## 444: What is a brownout in the context of deprecation?

A brownout is a short, planned period where a deprecated API or service returns errors on purpose, before it is fully removed. It finds clients that ignored deprecation notices while the impact is still small and temporary. GitHub and others use brownouts before removing old APIs.

## 445: How do you handle observability for third-party dependencies you don't control?

Wrap calls with metrics (latency, errors per endpoint and status code), tracing spans and timeouts. Use synthetic checks against their APIs and follow their status pages. Set alerts on your own view of their health. Design fallbacks or queues so their outage degrades your service gracefully instead of breaking it.

## 446: How do you design a system to be easy to operate?

Clear ownership and docs, good defaults, structured logs and standard metrics, health endpoints, graceful shutdown, config validation at startup, feature flags for risky paths, safe retries, admin tools for common fixes, and runbooks. Make the common operational tasks boring and automated. Think about day 2 operations during design, not after launch.

## 447: What is the difference between reliability and resilience?

Reliability is how often the system works correctly as expected (measured with SLOs). Resilience is its ability to absorb failures and recover, like surviving an AZ outage or a dependency failing. Resilience features (redundancy, retries, fallbacks) are a major way to achieve reliability, but they also add complexity that can cause new failures.

## 448: How do you balance speed of delivery and stability?

DORA research shows they are not a tradeoff: top teams have both. You get both with small batches, automation, fast feedback, good observability and fast recovery. Error budgets help when they do conflict: spend budget on speed when reliable, and invest in stability when the budget is spent.

## 449: What are common anti-patterns when companies "adopt DevOps"?

- Renaming the ops team "DevOps team" without changing how work flows.
- Buying tools and expecting culture to follow.
- Giving developers on-call without good tooling or time to fix problems.
- Building a huge platform before talking to its users.
- Measuring only deploy frequency.
- Automating a broken process instead of fixing it first.

## 450: Describe a production incident you handled and what you learned.

Interviewers want a clear story: the situation, how you detected it, how you mitigated (for example rolling back a bad config within 10 minutes), how you communicated, the contributing factors found in the postmortem, and the lasting fixes (a validation check, a canary step, a better alert). Show calm thinking, teamwork and that you improved the system, not just that you fixed the symptom.
