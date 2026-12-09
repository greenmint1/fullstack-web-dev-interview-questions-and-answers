# Argo CD and GitOps Interview Questions and Answers

_Last updated: December 9, 2026_

150 Argo CD and GitOps interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target Argo CD 3.x, and they mention Argo Rollouts, the Argo CD Image Updater and Flux where a comparison helps. Examples use YAML and shell, and the sample workload is a Node.js API called `orders-api`.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is GitOps?](#1-what-is-gitops)
- [2: What is Argo CD?](#2-what-is-argo-cd)
- [3: What problem does Argo CD solve compared to running kubectl apply from a CI pipeline?](#3-what-problem-does-argo-cd-solve-compared-to-running-kubectl-apply-from-a-ci-pipeline)
- [4: What is the desired state and the live state in Argo CD?](#4-what-is-the-desired-state-and-the-live-state-in-argo-cd)
- [5: What is an Application resource in Argo CD?](#5-what-is-an-application-resource-in-argo-cd)
- [6: What does the sync status OutOfSync mean?](#6-what-does-the-sync-status-outofsync-mean)
- [7: What are the main health statuses an Application can have?](#7-what-are-the-main-health-statuses-an-application-can-have)
- [8: What is the difference between Synced and Healthy?](#8-what-is-the-difference-between-synced-and-healthy)
- [9: How do you install Argo CD into a cluster?](#9-how-do-you-install-argo-cd-into-a-cluster)
- [10: How do you get the initial admin password?](#10-how-do-you-get-the-initial-admin-password)
- [11: How do you log in to the Argo CD server with the CLI?](#11-how-do-you-log-in-to-the-argo-cd-server-with-the-cli)
- [12: What is an AppProject and why use one?](#12-what-is-an-appproject-and-why-use-one)
- [13: What is the difference between automated and manual sync?](#13-what-is-the-difference-between-automated-and-manual-sync)
- [14: What do prune and self-heal do under automated sync?](#14-what-do-prune-and-self-heal-do-under-automated-sync)
- [15: How do you manually sync an application?](#15-how-do-you-manually-sync-an-application)
- [16: How does Argo CD find out that Git has changed?](#16-how-does-argo-cd-find-out-that-git-has-changed)
- [17: What is a hard refresh?](#17-what-is-a-hard-refresh)
- [18: How do you connect a private Git repository to Argo CD?](#18-how-do-you-connect-a-private-git-repository-to-argo-cd)
- [19: What are the main components of Argo CD?](#19-what-are-the-main-components-of-argo-cd)
- [20: What does the repo server do?](#20-what-does-the-repo-server-do)
- [21: What does the application controller do?](#21-what-does-the-application-controller-do)
- [22: What is a config management plugin in Argo CD?](#22-what-is-a-config-management-plugin-in-argo-cd)
- [23: What is the difference between a Helm chart in Argo CD and a Helm release?](#23-what-is-the-difference-between-a-helm-chart-in-argo-cd-and-a-helm-release)
- [24: What is the Argo CD web UI used for?](#24-what-is-the-argo-cd-web-ui-used-for)
- [25: What is the destination of an Application?](#25-what-is-the-destination-of-an-application)
- [26: What is a Kubernetes manifest and what does a simple Deployment for orders-api look like?](#26-what-is-a-kubernetes-manifest-and-what-does-a-simple-deployment-for-orders-api-look-like)
- [27: What is Kustomize and how does Argo CD use it?](#27-what-is-kustomize-and-how-does-argo-cd-use-it)
- [28: What is Helm and how does Argo CD use it?](#28-what-is-helm-and-how-does-argo-cd-use-it)
- [29: How do you deploy a Helm chart from a Helm repository instead of Git?](#29-how-do-you-deploy-a-helm-chart-from-a-helm-repository-instead-of-git)
- [30: What is the targetRevision field?](#30-what-is-the-targetrevision-field)
- [31: What is a namespace in the context of Argo CD?](#31-what-is-a-namespace-in-the-context-of-argo-cd)
- [32: How do you make Argo CD create a namespace that does not exist yet?](#32-how-do-you-make-argo-cd-create-a-namespace-that-does-not-exist-yet)
- [33: What is an Argo CD sync wave?](#33-what-is-an-argo-cd-sync-wave)
- [34: How do you set a sync wave on a resource?](#34-how-do-you-set-a-sync-wave-on-a-resource)
- [35: What is an Argo CD resource hook?](#35-what-is-an-argo-cd-resource-hook)
- [36: How do you run a database migration before a new version starts?](#36-how-do-you-run-a-database-migration-before-a-new-version-starts)
- [37: What does the hook-delete-policy annotation do?](#37-what-does-the-hook-delete-policy-annotation-do)
- [38: What are sync options?](#38-what-are-sync-options)
- [39: What does the Prune=false annotation do?](#39-what-does-the-prunefalse-annotation-do)
- [40: How do you stop Argo CD from managing one resource?](#40-how-do-you-stop-argo-cd-from-managing-one-resource)
- [41: What is an AppProject source repository list?](#41-what-is-an-appproject-source-repository-list)
- [42: What does clusterResourceWhitelist do?](#42-what-does-clusterresourcewhitelist-do)
- [43: How do you add a cluster to Argo CD?](#43-how-do-you-add-a-cluster-to-argo-cd)
- [44: How does Argo CD store cluster credentials?](#44-how-does-argo-cd-store-cluster-credentials)
- [45: Which Argo CD CLI commands do you use most day to day?](#45-which-argo-cd-cli-commands-do-you-use-most-day-to-day)
- [46: What happens when you delete an Application?](#46-what-happens-when-you-delete-an-application)
- [47: What is the Argo CD CLI command to roll back an application?](#47-what-is-the-argo-cd-cli-command-to-roll-back-an-application)
- [48: How do you check the diff for an app before a sync?](#48-how-do-you-check-the-diff-for-an-app-before-a-sync)
- [49: Why should secrets not be stored as plain Kubernetes Secret manifests in Git?](#49-why-should-secrets-not-be-stored-as-plain-kubernetes-secret-manifests-in-git)
- [50: What is Sealed Secrets?](#50-what-is-sealed-secrets)

### Moderate Questions (51-100)

- [51: What is the App of Apps pattern?](#51-what-is-the-app-of-apps-pattern)
- [52: What is an ApplicationSet and why use one instead of many Applications?](#52-what-is-an-applicationset-and-why-use-one-instead-of-many-applications)
- [53: Which generators does an ApplicationSet support?](#53-which-generators-does-an-applicationset-support)
- [54: Show an ApplicationSet that deploys orders-api to every prod cluster.](#54-show-an-applicationset-that-deploys-orders-api-to-every-prod-cluster)
- [55: How does the git directory generator work?](#55-how-does-the-git-directory-generator-work)
- [56: What does the matrix generator do?](#56-what-does-the-matrix-generator-do)
- [57: Why should you set goTemplate and missingkey=error in an ApplicationSet?](#57-why-should-you-set-gotemplate-and-missingkeyerror-in-an-applicationset)
- [58: What does the preserveResourcesOnDeletion option do in an ApplicationSet?](#58-what-does-the-preserveresourcesondeletion-option-do-in-an-applicationset)
- [59: What is a multi-source Application?](#59-what-is-a-multi-source-application)
- [60: How do you use a public Helm chart with values stored in your own Git repo?](#60-how-do-you-use-a-public-helm-chart-with-values-stored-in-your-own-git-repo)
- [61: How do you set up SSO for Argo CD?](#61-how-do-you-set-up-sso-for-argo-cd)
- [62: How does RBAC work in Argo CD?](#62-how-does-rbac-work-in-argo-cd)
- [63: What is the policy.default setting?](#63-what-is-the-policydefault-setting)
- [64: How do you stop syncs at certain times using sync windows?](#64-how-do-you-stop-syncs-at-certain-times-using-sync-windows)
- [65: How do you send a Slack message when a sync fails?](#65-how-do-you-send-a-slack-message-when-a-sync-fails)
- [66: What is the Argo CD Image Updater?](#66-what-is-the-argo-cd-image-updater)
- [67: How do you configure the Image Updater for orders-api?](#67-how-do-you-configure-the-image-updater-for-orders-api)
- [68: What are the two write-back methods in the Image Updater?](#68-what-are-the-two-write-back-methods-in-the-image-updater)
- [69: What is Argo Rollouts?](#69-what-is-argo-rollouts)
- [70: How is a Rollout different from a Deployment?](#70-how-is-a-rollout-different-from-a-deployment)
- [71: How do you write a canary strategy with Argo Rollouts?](#71-how-do-you-write-a-canary-strategy-with-argo-rollouts)
- [72: What is an AnalysisTemplate in Argo Rollouts?](#72-what-is-an-analysistemplate-in-argo-rollouts)
- [73: How do you change the image tag as part of a CI pipeline in a GitOps setup?](#73-how-do-you-change-the-image-tag-as-part-of-a-ci-pipeline-in-a-gitops-setup)
- [74: Should the app code and the Kubernetes manifests live in the same repository?](#74-should-the-app-code-and-the-kubernetes-manifests-live-in-the-same-repository)
- [75: How do you promote a release from staging to production in GitOps?](#75-how-do-you-promote-a-release-from-staging-to-production-in-gitops)
- [76: What is a health check in Argo CD?](#76-what-is-a-health-check-in-argo-cd)
- [77: How do you write a custom health check for a custom resource?](#77-how-do-you-write-a-custom-health-check-for-a-custom-resource)
- [78: What is resource.exclusions and when do you use it?](#78-what-is-resourceexclusions-and-when-do-you-use-it)
- [79: How do you lay out Kustomize base and overlays for orders-api?](#79-how-do-you-lay-out-kustomize-base-and-overlays-for-orders-api)
- [80: How do you override Helm values for one environment in Argo CD?](#80-how-do-you-override-helm-values-for-one-environment-in-argo-cd)
- [81: What is the difference between helm.values and helm.parameters?](#81-what-is-the-difference-between-helmvalues-and-helmparameters)
- [82: How do you define a config management plugin?](#82-how-do-you-define-a-config-management-plugin)
- [83: Why is an app stuck in Progressing?](#83-why-is-an-app-stuck-in-progressing)
- [84: What does a ComparisonError mean and how do you fix it?](#84-what-does-a-comparisonerror-mean-and-how-do-you-fix-it)
- [85: What does "one or more objects failed to apply" mean?](#85-what-does-one-or-more-objects-failed-to-apply-mean)
- [86: What is the ServerSideApply sync option?](#86-what-is-the-serversideapply-sync-option)
- [87: What does the Replace=true sync option do?](#87-what-does-the-replacetrue-sync-option-do)
- [88: What is the difference between label-based and annotation-based resource tracking?](#88-what-is-the-difference-between-label-based-and-annotation-based-resource-tracking)
- [89: How do you give Argo CD access to many repos under one org?](#89-how-do-you-give-argo-cd-access-to-many-repos-under-one-org)
- [90: How do you limit where a team can deploy in a shared cluster?](#90-how-do-you-limit-where-a-team-can-deploy-in-a-shared-cluster)
- [91: What is the difference between a cluster-wide and a namespace-scoped Argo CD install?](#91-what-is-the-difference-between-a-cluster-wide-and-a-namespace-scoped-argo-cd-install)
- [92: How do PostSync hooks differ from sync waves?](#92-how-do-postsync-hooks-differ-from-sync-waves)
- [93: How do you run a smoke test after each deploy?](#93-how-do-you-run-a-smoke-test-after-each-deploy)
- [94: How do you pause automatic sync for one app during an incident?](#94-how-do-you-pause-automatic-sync-for-one-app-during-an-incident)
- [95: What is the argocd app set command for?](#95-what-is-the-argocd-app-set-command-for)
- [96: What does a self-managing Argo CD setup mean?](#96-what-does-a-self-managing-argo-cd-setup-mean)
- [97: How do you bootstrap Argo CD on a new cluster?](#97-how-do-you-bootstrap-argo-cd-on-a-new-cluster)
- [98: How does an orders-api Node.js container get its config from Kubernetes?](#98-how-does-an-orders-api-nodejs-container-get-its-config-from-kubernetes)
- [99: How do you watch a rollout in progress from the terminal?](#99-how-do-you-watch-a-rollout-in-progress-from-the-terminal)
- [100: What permissions does the application controller need?](#100-what-permissions-does-the-application-controller-need)

### Advanced Questions (101-150)

- [101: Walk through the reconciliation loop of the Argo CD application controller.](#101-walk-through-the-reconciliation-loop-of-the-argo-cd-application-controller)
- [102: Why does the repo server cache matter?](#102-why-does-the-repo-server-cache-matter)
- [103: What is controller sharding and when do you need it?](#103-what-is-controller-sharding-and-when-do-you-need-it)
- [104: How would you tune Argo CD for thousands of Applications?](#104-how-would-you-tune-argo-cd-for-thousands-of-applications)
- [105: What is Redis used for in Argo CD, and what happens when it fails?](#105-what-is-redis-used-for-in-argo-cd-and-what-happens-when-it-fails)
- [106: How does Argo CD run in a highly available setup?](#106-how-does-argo-cd-run-in-a-highly-available-setup)
- [107: How does Argo CD decide whether a resource is out of sync?](#107-how-does-argo-cd-decide-whether-a-resource-is-out-of-sync)
- [108: Why do mutating admission webhooks cause permanent OutOfSync?](#108-why-do-mutating-admission-webhooks-cause-permanent-outofsync)
- [109: What is server-side diff and why is it more accurate?](#109-what-is-server-side-diff-and-why-is-it-more-accurate)
- [110: What are the phases of a sync operation, and in what order do they run?](#110-what-are-the-phases-of-a-sync-operation-and-in-what-order-do-they-run)
- [111: How does Argo CD know that a sync is finished?](#111-how-does-argo-cd-know-that-a-sync-is-finished)
- [112: What does PruneLast do, and when should you use it?](#112-what-does-prunelast-do-and-when-should-you-use-it)
- [113: How do you isolate teams in a multi-tenant Argo CD install?](#113-how-do-you-isolate-teams-in-a-multi-tenant-argo-cd-install)
- [114: What is destinationServiceAccounts in an AppProject?](#114-what-is-destinationserviceaccounts-in-an-appproject)
- [115: How do you protect the Argo CD API token and admin access?](#115-how-do-you-protect-the-argo-cd-api-token-and-admin-access)
- [116: How do you require signed commits for an app?](#116-how-do-you-require-signed-commits-for-an-app)
- [117: How do you manage secrets in a GitOps setup with the External Secrets Operator?](#117-how-do-you-manage-secrets-in-a-gitops-setup-with-the-external-secrets-operator)
- [118: How do you back up and restore Argo CD?](#118-how-do-you-back-up-and-restore-argo-cd)
- [119: What are the security risks in the repo server?](#119-what-are-the-security-risks-in-the-repo-server)
- [120: What happens during a Git outage?](#120-what-happens-during-a-git-outage)
- [121: How does progressive sync work in an ApplicationSet?](#121-how-does-progressive-sync-work-in-an-applicationset)
- [122: How do the ApplicationSet controller and Application controller fight each other?](#122-how-do-the-applicationset-controller-and-application-controller-fight-each-other)
- [123: How does Argo CD compare with Flux?](#123-how-does-argo-cd-compare-with-flux)
- [124: How do you choose between Argo CD and Flux for a team?](#124-how-do-you-choose-between-argo-cd-and-flux-for-a-team)
- [125: How do Argo Rollouts traffic routers work, and what are the trade-offs?](#125-how-do-argo-rollouts-traffic-routers-work-and-what-are-the-trade-offs)
- [126: How does a blue-green rollout work in Argo Rollouts?](#126-how-does-a-blue-green-rollout-work-in-argo-rollouts)
- [127: How does Argo Rollouts manage ReplicaSets compared with a Deployment?](#127-how-does-argo-rollouts-manage-replicasets-compared-with-a-deployment)
- [128: What is the difference between inline and background analysis in Argo Rollouts?](#128-what-is-the-difference-between-inline-and-background-analysis-in-argo-rollouts)
- [129: What happens when an analysis fails during a canary rollout?](#129-what-happens-when-an-analysis-fails-during-a-canary-rollout)
- [130: How do you ship a database schema change safely in a GitOps setup?](#130-how-do-you-ship-a-database-schema-change-safely-in-a-gitops-setup)
- [131: How do you deploy a CRD and a custom resource that uses it in the same app?](#131-how-do-you-deploy-a-crd-and-a-custom-resource-that-uses-it-in-the-same-app)
- [132: How do you handle drift caused by an operator that writes to a resource?](#132-how-do-you-handle-drift-caused-by-an-operator-that-writes-to-a-resource)
- [133: What is the threat model for a GitOps setup with Argo CD?](#133-what-is-the-threat-model-for-a-gitops-setup-with-argo-cd)
- [134: How do you give Argo CD the least privilege it needs in each cluster?](#134-how-do-you-give-argo-cd-the-least-privilege-it-needs-in-each-cluster)
- [135: What is the hub and spoke model for Argo CD?](#135-what-is-the-hub-and-spoke-model-for-argo-cd)
- [136: How do you monitor Argo CD itself?](#136-how-do-you-monitor-argo-cd-itself)
- [137: How do you stop a sync that is stuck?](#137-how-do-you-stop-a-sync-that-is-stuck)
- [138: How do you upgrade Argo CD from 2.x to 3.x safely?](#138-how-do-you-upgrade-argo-cd-from-2x-to-3x-safely)
- [139: What are the trade-offs between the git directories and git files generators?](#139-what-are-the-trade-offs-between-the-git-directories-and-git-files-generators)
- [140: How would you use ApplicationSets across regions and clusters?](#140-how-would-you-use-applicationsets-across-regions-and-clusters)
- [141: How do you enforce image policy at admission alongside GitOps?](#141-how-do-you-enforce-image-policy-at-admission-alongside-gitops)
- [142: How does Argo CD put load on the Kubernetes API server?](#142-how-does-argo-cd-put-load-on-the-kubernetes-api-server)
- [143: What is the difference between a sync and an apply in Argo CD?](#143-what-is-the-difference-between-a-sync-and-an-apply-in-argo-cd)
- [144: A Node.js service deployed with Argo CD has a memory leak after a release. What do you do?](#144-a-nodejs-service-deployed-with-argo-cd-has-a-memory-leak-after-a-release-what-do-you-do)
- [145: Production is OutOfSync after someone edited a Deployment with kubectl during an incident. What do you do?](#145-production-is-outofsync-after-someone-edited-a-deployment-with-kubectl-during-an-incident-what-do-you-do)
- [146: An ApplicationSet generated 200 Applications because of a typo. How do you recover?](#146-an-applicationset-generated-200-applications-because-of-a-typo-how-do-you-recover)
- [147: Argo CD cannot reach a remote cluster. What does the UI show and how do you investigate?](#147-argo-cd-cannot-reach-a-remote-cluster-what-does-the-ui-show-and-how-do-you-investigate)
- [148: How do you create per-pull-request preview environments with Argo CD?](#148-how-do-you-create-per-pull-request-preview-environments-with-argo-cd)
- [149: What are the common anti-patterns when using Argo CD?](#149-what-are-the-common-anti-patterns-when-using-argo-cd)
- [150: How would you design a GitOps platform for 50 teams and about 300 services?](#150-how-would-you-design-a-gitops-platform-for-50-teams-and-about-300-services)

---

# Easy Questions (1-50)

## 1: What is GitOps?

GitOps is a way to run infrastructure and applications where a Git repository holds the full description of the desired state. A controller running in the target environment watches that repository and makes the live system match it. Changes go through pull requests, so every change is reviewed, versioned and easy to roll back.

## 2: What is Argo CD?

Argo CD is an open source GitOps controller for Kubernetes. It reads manifests from one or more Git repositories, compares them with what is running in the cluster, and syncs the cluster to match. It is a project under the CNCF and was graduated in 2022.

## 3: What problem does Argo CD solve compared to running kubectl apply from a CI pipeline?

A CI pipeline that runs `kubectl apply` pushes changes into the cluster and forgets about them. If someone changes a Deployment by hand, the pipeline does not notice. Argo CD runs inside the cluster and keeps checking the live state, so it can report drift and fix it. It also gives a web UI and an audit trail of what was synced and when.

## 4: What is the desired state and the live state in Argo CD?

The desired state is the set of manifests stored in Git at a given revision. The live state is what the cluster actually has right now. Argo CD compares the two and shows the result as a sync status. When they differ, the application is OutOfSync.

## 5: What is an Application resource in Argo CD?

An Application is a custom resource (`argoproj.io/v1alpha1`, kind `Application`) that tells Argo CD where to find manifests and where to deploy them. It has a `source` (repository, revision and path), a `destination` (cluster and namespace) and an optional `syncPolicy`. Here is a minimal example for the `orders-api` service:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: orders-api
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/acme/gitops-config.git
    targetRevision: main
    path: apps/orders-api
  destination:
    server: https://kubernetes.default.svc
    namespace: orders
```

## 6: What does the sync status OutOfSync mean?

OutOfSync means the live objects in the cluster do not match the manifests Argo CD rendered from Git. The difference can come from a new commit that nobody has synced yet, or from a change made directly in the cluster. You can see the exact differences with `argocd app diff orders-api` or in the UI.

## 7: What are the main health statuses an Application can have?

Argo CD reports health for each resource and rolls them up into one application status. The common values are Healthy, Progressing, Degraded, Missing, Suspended and Unknown. A Deployment is Healthy when its replicas are available, Progressing while a rollout is still running, and Degraded when pods fail.

## 8: What is the difference between Synced and Healthy?

Synced means the cluster matches Git. Healthy means the resources in the cluster are working as expected. An application can be Synced but Degraded, for example when Git has a valid Deployment with an image tag that crashes on start. An application can also be OutOfSync but Healthy, for example when someone scales a Deployment by hand.

## 9: How do you install Argo CD into a cluster?

Create a namespace and apply the official install manifest. The server-side apply flag avoids problems with large CRDs.

```bash
kubectl create namespace argocd
kubectl apply -n argocd --server-side --force-conflicts \
  -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd rollout status deployment/argocd-server
```

For production, use the HA manifests (`manifests/ha/install.yaml`) or install with the Helm chart from the `argo-helm` repository.

## 10: How do you get the initial admin password?

The install creates a secret called `argocd-initial-admin-secret` in the `argocd` namespace. Read it with kubectl and decode it.

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d
```

Log in as the `admin` user, change the password, and then delete the secret. Many teams disable the built-in admin account once SSO is set up.

## 11: How do you log in to the Argo CD server with the CLI?

Use `argocd login` with the server address. If the server sits behind an ingress or a load balancer that does not support gRPC, add `--grpc-web`.

```bash
argocd login argocd.example.com --username admin --grpc-web
argocd account update-password
```

## 12: What is an AppProject and why use one?

An AppProject groups Applications and sets limits on them. It can restrict which Git repositories are allowed, which clusters and namespaces an app can deploy to, and which cluster-scoped resource kinds can be created. Teams use projects to keep one team's apps away from another team's namespaces. The built-in `default` project allows everything, so most real setups create their own projects.

## 13: What is the difference between automated and manual sync?

With manual sync, Argo CD shows the drift, but a person has to press Sync or run `argocd app sync`. With automated sync, Argo CD applies changes as soon as Git changes or drift appears. Automated sync is turned on with `syncPolicy.automated` in the Application spec.

## 14: What do prune and self-heal do under automated sync?

Prune deletes resources that are still in the cluster but no longer exist in Git. Self-heal reverts changes made directly in the cluster so the live state goes back to what Git says. Both are off by default, and both are set under `syncPolicy.automated`.

```yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
```

## 15: How do you manually sync an application?

Use the CLI or the UI. The CLI command is shown below.

```bash
argocd app sync orders-api
argocd app wait orders-api --health --timeout 300
```

The `wait` command blocks until the app is Synced and Healthy, or until the timeout runs out. CI pipelines often use it as a final check after a deploy.

## 16: How does Argo CD find out that Git has changed?

By default, the application controller polls the repository about every three minutes. You can make this faster by using a webhook from GitHub, GitLab or Bitbucket that calls the Argo CD API server. The webhook tells Argo CD to refresh the app right away, so you do not have to wait for the next poll.

## 17: What is a hard refresh?

A normal refresh asks Argo CD to compare the live state with the latest manifests it has cached. A hard refresh also clears the cached manifest rendering and fetches the source again. Use a hard refresh when you change a Helm chart or Kustomize setting in ways the cache may not notice.

```bash
argocd app get orders-api --hard-refresh
```

## 18: How do you connect a private Git repository to Argo CD?

Store the credentials in a Kubernetes secret that has the label `argocd.argoproj.io/secret-type: repository`. Argo CD reads these secrets as repository credentials. Use an SSH key, a GitHub App or a token, and avoid putting plain passwords in the Application itself.

```bash
argocd repo add git@github.com:acme/gitops-config.git --ssh-private-key-path ~/.ssh/argocd_ed25519
```

## 19: What are the main components of Argo CD?

The API server serves the UI, the CLI and the gRPC and REST APIs, and it handles login and RBAC. The repo server clones Git repositories and renders manifests from Helm, Kustomize, plain YAML or plugins. The application controller compares live and desired state and runs syncs. Redis caches data, and the ApplicationSet controller creates Applications from templates.

## 20: What does the repo server do?

The repo server clones repositories, caches them, and runs the tools that turn source files into Kubernetes manifests. That includes `helm template`, `kustomize build` and any config management plugin. The application controller and the API server call it over gRPC when they need manifests.

## 21: What does the application controller do?

The application controller is the part that does the real work. It loads each Application, asks the repo server for the desired manifests, reads the live objects from the cluster, and computes the diff. When auto sync is on, it applies the changes. It also runs health checks and writes the status back to the Application resource.

## 22: What is a config management plugin in Argo CD?

A config management plugin lets you run a custom tool to turn files into manifests. Argo CD supports Helm, Kustomize, Jsonnet and plain directories out of the box. For anything else, such as a home-grown templating tool, you add a plugin sidecar to the repo server and describe how to run it.

## 23: What is the difference between a Helm chart in Argo CD and a Helm release?

Argo CD runs `helm template` on the chart and applies the output with its own sync logic. It does not create a Helm release, so `helm list` will not show the app and `helm history` will not show the revisions. Argo CD keeps its own history of syncs instead. This is why Helm hooks are mapped to Argo CD hooks.

## 24: What is the Argo CD web UI used for?

The UI shows the list of applications, a resource tree for each app, the diff between live and desired state, the sync history and the logs of pods. Operators use it to sync, roll back, and check health. Teams usually rely on Git for changes and the UI for visibility.

## 25: What is the destination of an Application?

The destination says where the manifests get applied. It has a cluster (`server` as the API URL, or `name` as the registered cluster name) and a `namespace`. Argo CD can deploy to the cluster it runs in, which uses `https://kubernetes.default.svc`, or to any remote cluster that has been registered with it.

## 26: What is a Kubernetes manifest and what does a simple Deployment for orders-api look like?

A manifest is a YAML file that describes one or more Kubernetes objects. Argo CD reads these files from Git and applies them to the cluster. Here is a basic Deployment for a Node.js service.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: orders-api
  namespace: orders
spec:
  replicas: 2
  selector:
    matchLabels:
      app: orders-api
  template:
    metadata:
      labels:
        app: orders-api
    spec:
      containers:
        - name: orders-api
          image: registry.example.com/orders-api:1.4.2
          ports:
            - containerPort: 3000
```

## 27: What is Kustomize and how does Argo CD use it?

Kustomize builds final manifests from a base and overlays, without templates. Argo CD detects a `kustomization.yaml` in the source path and runs `kustomize build` for you. A typical layout keeps a base folder and one overlay per environment, such as `overlays/staging` and `overlays/prod`.

## 28: What is Helm and how does Argo CD use it?

Helm is a package manager for Kubernetes that renders charts with Go templates and a `values.yaml` file. Argo CD detects a chart in the source path and renders it with `helm template`. You can set values in the Application with `source.helm.valueFiles` or `source.helm.parameters`.

```yaml
source:
  repoURL: https://github.com/acme/gitops-config.git
  targetRevision: main
  path: charts/orders-api
  helm:
    valueFiles:
      - values-prod.yaml
```

## 29: How do you deploy a Helm chart from a Helm repository instead of Git?

Set the source `chart` field and the `repoURL` of the Helm repository, then set `targetRevision` to the chart version. Argo CD downloads the chart from that repository. This works well for third-party charts such as the ingress controller or cert-manager.

```yaml
source:
  repoURL: https://charts.example.com
  chart: orders-api
  targetRevision: 2.3.0
  helm:
    values: |
      replicaCount: 3
```

## 30: What is the targetRevision field?

The `targetRevision` is the Git branch, tag or commit SHA to track. A branch such as `main` moves over time, so the app follows new commits. A tag or commit SHA pins the app to one version. For production, many teams track a release tag so that changes are deliberate.

## 31: What is a namespace in the context of Argo CD?

The namespace in the Application's `destination` is the namespace where the workload resources get created. The Application object itself lives in the namespace where Argo CD is installed, which is usually `argocd`. Keep the two ideas apart, because the Application resource and the workload it deploys sit in different namespaces.

## 32: How do you make Argo CD create a namespace that does not exist yet?

Add the sync option `CreateNamespace=true`. Argo CD creates the destination namespace before it applies the rest of the resources. You can also manage the namespace as a manifest in Git, which keeps labels and quotas under review.

```yaml
syncPolicy:
  syncOptions:
    - CreateNamespace=true
```

## 33: What is an Argo CD sync wave?

A sync wave is a number you put on a resource with the annotation `argocd.argoproj.io/sync-wave`. Argo CD applies resources in order from the lowest wave to the highest, and waits for each wave to be healthy before it moves on. Resources without the annotation go in wave 0. This lets you create a database before the app that needs it.

## 34: How do you set a sync wave on a resource?

Add the annotation to the metadata of the resource. Negative numbers work too, and the lowest number runs first.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: orders-api-config
  namespace: orders
  annotations:
    argocd.argoproj.io/sync-wave: "-1"
```

## 35: What is an Argo CD resource hook?

A hook is a resource that runs at a specific point in the sync. The main phases are `PreSync`, `Sync`, `PostSync`, `SyncFail` and `PostDelete`. You set the phase with the annotation `argocd.argoproj.io/hook`. A common use is a Job that runs database migrations in `PreSync`.

## 36: How do you run a database migration before a new version starts?

Create a Job with the hook annotation set to `PreSync`. Argo CD runs the Job before it applies the Deployment, and it waits for the Job to finish. If the Job fails, the sync stops and the old pods keep running.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: orders-api-migrate
  namespace: orders
  annotations:
    argocd.argoproj.io/hook: PreSync
    argocd.argoproj.io/hook-delete-policy: BeforeHookCreation
spec:
  backoffLimit: 1
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: registry.example.com/orders-api:1.4.2
          command: ["node", "scripts/migrate.js"]
```

## 37: What does the hook-delete-policy annotation do?

It tells Argo CD when to delete a hook resource. `HookSucceeded` deletes the hook after it succeeds, `HookFailed` deletes it after it fails, and `BeforeHookCreation` deletes the old hook before a new one starts. Without a policy, old Jobs pile up in the cluster and the next sync can fail because the Job name already exists.

## 38: What are sync options?

Sync options change how a sync runs. You put them in `syncPolicy.syncOptions` for the whole app, or as an annotation on one resource. Common options include `CreateNamespace=true`, `PruneLast=true`, `ServerSideApply=true`, `Replace=true` and `ApplyOutOfSyncOnly=true`.

## 39: What does the Prune=false annotation do?

Setting `argocd.argoproj.io/sync-options: Prune=false` on a resource stops Argo CD from deleting it, even when auto prune is on and the resource was removed from Git. This is useful for PersistentVolumeClaims or other objects that hold data you do not want deleted by accident.

## 40: How do you stop Argo CD from managing one resource?

Use the annotation `argocd.argoproj.io/compare-options: IgnoreExtraneous` to exclude a resource from the diff, or use `ignoreDifferences` to ignore certain fields. A common case is a replica count set by a Horizontal Pod Autoscaler, where Git and the cluster will always differ on `spec.replicas`.

```yaml
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas
```

## 41: What is an AppProject source repository list?

The `sourceRepos` field in an AppProject lists the repositories Applications in that project may use. Any Application that points to another repository fails to sync. This stops a team from deploying code from an unreviewed repo into a shared cluster.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: orders
  namespace: argocd
spec:
  description: Orders team
  sourceRepos:
    - https://github.com/acme/gitops-config.git
  destinations:
    - server: https://kubernetes.default.svc
      namespace: orders
  clusterResourceWhitelist: []
```

## 42: What does clusterResourceWhitelist do?

It lists the cluster-scoped kinds, such as Namespace, ClusterRole or CustomResourceDefinition, that the project is allowed to create. An empty list blocks all cluster-scoped resources. Platform teams use this to keep app teams from making changes that affect the whole cluster.

## 43: How do you add a cluster to Argo CD?

Use the CLI with a kubeconfig context. The command installs a service account on the target cluster and stores the cluster credentials as a secret in the Argo CD namespace.

```bash
kubectl config use-context staging-eu
argocd cluster add staging-eu --name staging-eu
argocd cluster list
```

## 44: How does Argo CD store cluster credentials?

Each registered cluster is a Kubernetes secret in the `argocd` namespace with the label `argocd.argoproj.io/secret-type: cluster`. The secret holds the API server address and a bearer token or a client certificate. Anyone who can read these secrets can act on that cluster, so restrict access to the `argocd` namespace.

## 45: Which Argo CD CLI commands do you use most day to day?

The main commands are `argocd app list`, `argocd app get` and `argocd app history`. Use `argocd app get orders-api --show-operation` to see the last sync operation with its messages. Use `argocd app delete` to remove an app, and add `--cascade` if you want the deployed resources deleted too.

## 46: What happens when you delete an Application?

By default, Argo CD deletes only the Application resource and leaves the deployed resources in the cluster. With the finalizer `resources-finalizer.argocd.argoproj.io` on the Application, deleting the Application also deletes everything it deployed. Use the finalizer for short-lived environments and leave it off for production apps that must keep running.

## 47: What is the Argo CD CLI command to roll back an application?

Use `argocd app history` to find the revision ID, then run `argocd app rollback` with that ID. Rollback reapplies the manifests from an older Git revision. If auto sync is on, Argo CD may sync back to the newest commit, so for a lasting rollback you should revert the commit in Git too.

```bash
argocd app history orders-api
argocd app rollback orders-api 12
```

## 48: How do you check the diff for an app before a sync?

Run `argocd app diff`. It shows the changes between the live state and the manifests Argo CD would apply right now. Pipelines often run this command on a pull request to show reviewers what the merge will change in the cluster.

```bash
argocd app diff orders-api --revision feature/add-cache
```

## 49: Why should secrets not be stored as plain Kubernetes Secret manifests in Git?

A Kubernetes Secret only base64 encodes its values, which is not encryption. If you commit it to Git, anyone with read access to the repository can decode it. Keep secrets out of Git, or encrypt them with a tool such as Sealed Secrets or SOPS, or sync them from a vault with the External Secrets Operator.

## 50: What is Sealed Secrets?

Sealed Secrets is a controller that encrypts a Kubernetes Secret with the cluster's public key. The output is a `SealedSecret` resource that is safe to commit to Git. The controller in the cluster decrypts it and creates a normal Secret. Only that cluster can decrypt it, which makes it a good fit for GitOps.

# Moderate Questions (51-100)

## 51: What is the App of Apps pattern?

App of Apps is a setup where one root Application points to a folder in Git, and that folder contains other Application manifests. Argo CD syncs the root, which creates the child apps, and each child then syncs its own workload. You bootstrap a whole cluster with one `kubectl apply` of the root app. The root Application looks like this:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: root
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/acme/gitops-config.git
    targetRevision: main
    path: argocd/apps
    directory:
      recurse: true
  destination:
    server: https://kubernetes.default.svc
    namespace: argocd
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

## 52: What is an ApplicationSet and why use one instead of many Applications?

An ApplicationSet is a custom resource that generates Application objects from a template and a list of inputs. Writing one Application per cluster or per folder is repetitive and easy to get wrong. An ApplicationSet keeps one template, and it creates, updates or deletes the Applications as the inputs change. The ApplicationSet controller runs inside Argo CD and handles this.

## 53: Which generators does an ApplicationSet support?

The main generators are `list`, `clusters`, `git` (with `directories` or `files` modes), `matrix`, `merge`, `pullRequest`, `scmProvider`, `clusterDecisionResource` and `plugin`. The `clusters` generator reads registered clusters, and the `git` generator reads folders or JSON and YAML files in a repository. The `pullRequest` generator creates preview environments for open pull requests.

## 54: Show an ApplicationSet that deploys orders-api to every prod cluster.

This example uses the clusters generator with a label selector. Each cluster with the label `env: prod` gets its own Application.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: orders-api
  namespace: argocd
spec:
  goTemplate: true
  goTemplateOptions: ["missingkey=error"]
  generators:
    - clusters:
        selector:
          matchLabels:
            env: prod
  template:
    metadata:
      name: "orders-api-{{ .name }}"
    spec:
      project: orders
      source:
        repoURL: https://github.com/acme/gitops-config.git
        targetRevision: main
        path: apps/orders-api/overlays/prod
      destination:
        server: "{{ .server }}"
        namespace: orders
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

## 55: How does the git directory generator work?

The git generator looks at folders that match a pattern, and it creates one Application for each folder. The folder name and path are available in the template as `.path.basename` and `.path.path`. This is handy for a monorepo where each folder under `apps/` is one service.

```yaml
generators:
  - git:
      repoURL: https://github.com/acme/gitops-config.git
      revision: main
      directories:
        - path: apps/*
template:
  metadata:
    name: "{{ .path.basename }}"
  spec:
    project: default
    source:
      repoURL: https://github.com/acme/gitops-config.git
      targetRevision: main
      path: "{{ .path.path }}"
    destination:
      server: https://kubernetes.default.svc
      namespace: "{{ .path.basename }}"
```

## 56: What does the matrix generator do?

The matrix generator takes two generators and produces every combination of their outputs. For example, combining a clusters generator with a git directories generator gives one Application for each service on each cluster. It is powerful, but the number of Applications grows fast, so check the count before you apply it to a large fleet.

## 57: Why should you set goTemplate and missingkey=error in an ApplicationSet?

The `goTemplate: true` field turns on Go template syntax with its full set of functions, which is the recommended mode in current Argo CD. Setting `missingkey=error` makes the controller fail on a template field that does not exist in the data, instead of quietly producing an empty string. Without it, a typo in a field name can create Applications with empty names or destinations.

## 58: What does the preserveResourcesOnDeletion option do in an ApplicationSet?

When an ApplicationSet deletes an Application, the default behavior deletes the Application and its resources. Setting `syncPolicy.preserveResourcesOnDeletion: true` keeps the deployed resources in the cluster and only removes the Application object. Use it when you want to remove a cluster from the set without taking the workloads down.

```yaml
spec:
  syncPolicy:
    preserveResourcesOnDeletion: true
```

## 59: What is a multi-source Application?

A multi-source Application has a `sources` list instead of one `source`. Each source can come from a different repository or a Helm repository. Argo CD renders all sources and applies the result as one app. It was added to Argo CD as a stable feature in version 2.6, and it removed the need for workarounds that copied values files into the chart repo.

## 60: How do you use a public Helm chart with values stored in your own Git repo?

Use two sources. The first is the chart. The second is your Git repository, which has `ref: values`. The chart source refers to a values file with the `$values` prefix, which points at the root of the second source.

```yaml
spec:
  sources:
    - repoURL: https://charts.example.com
      chart: orders-api
      targetRevision: 2.3.0
      helm:
        valueFiles:
          - $values/apps/orders-api/values-prod.yaml
    - repoURL: https://github.com/acme/gitops-config.git
      targetRevision: main
      ref: values
```

## 61: How do you set up SSO for Argo CD?

Argo CD supports OIDC directly and also ships Dex for connectors such as GitHub, LDAP and SAML. For OIDC, put the issuer, client ID and a reference to the client secret in the `oidc.config` key of `argocd-cm`. Store the secret in `argocd-secret` and refer to it as `$oidc.<name>.clientSecret`, so the secret does not sit in the config map. The redirect URI in the identity provider must point to `https://<argocd-host>/auth/callback`.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
  labels:
    app.kubernetes.io/part-of: argocd
data:
  url: https://argocd.example.com
  oidc.config: |
    name: Okta
    issuer: https://acme.okta.com
    clientID: argocd-prod
    clientSecret: $oidc.okta.clientSecret
    requestedScopes: ["openid", "profile", "email", "groups"]
```

## 62: How does RBAC work in Argo CD?

Argo CD RBAC is set in the `argocd-rbac-cm` config map. Each line in `policy.csv` is either a permission (`p`) or a group mapping (`g`). A permission has a subject (role), a resource such as `applications`, an action such as `sync`, an object such as `orders/*` (project and app name), and an effect of `allow` or `deny`. Groups from SSO map to roles with a `g` line.

```csv
p, role:orders-dev, applications, get, orders/*, allow
p, role:orders-dev, applications, sync, orders/*, allow
g, acme:orders-team, role:orders-dev
```

## 63: What is the policy.default setting?

The `policy.default` key in `argocd-rbac-cm` names a role that every logged-in user gets, even without a group mapping. Teams often set it to `role:readonly` so that everyone can see the apps, and then they grant write access by group. Leave it empty if you want users to see nothing until they are mapped.

## 64: How do you stop syncs at certain times using sync windows?

Add `syncWindows` to the AppProject. A `deny` window blocks syncs during the schedule. An `allow` window opens a time slot, and if any allow window exists, syncs outside those windows are blocked. You can set `manualSync: true` to block manual syncs too, which keeps people from sneaking a change in during a freeze.

```yaml
spec:
  syncWindows:
    - kind: deny
      schedule: "0 22 * * 5"
      duration: 60h
      applications:
        - "*-prod"
      manualSync: true
```

## 65: How do you send a Slack message when a sync fails?

Use Argo CD Notifications. Define a Slack service and a trigger in `argocd-notifications-cm`, then subscribe an Application to the trigger with an annotation. The token for Slack lives in `argocd-notifications-secret`.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-notifications-cm
  namespace: argocd
data:
  service.slack: |
    token: $slack-token
  trigger.on-sync-failed: |
    - when: app.status.operationState != nil and app.status.operationState.phase in ['Error', 'Failed']
      send: [app-sync-failed]
  template.app-sync-failed: |
    message: "Sync of {{.app.metadata.name}} failed."
```

The Application then needs `notifications.argoproj.io/subscribe.on-sync-failed.slack: deployments` in its annotations, where `deployments` is the Slack channel.

## 66: What is the Argo CD Image Updater?

The Argo CD Image Updater is a separate project that watches container registries for new image tags. When it finds a tag that matches your rules, it updates the Application so the new image gets deployed. It is configured with annotations on the Application, and it is not part of the core Argo CD install.

## 67: How do you configure the Image Updater for orders-api?

Add annotations to the Application. The `image-list` names an alias and an image. Each alias gets its own update strategy and tag filter. The `write-back-method` decides whether the change is saved in Git or only in Argo CD parameters.

```yaml
metadata:
  annotations:
    argocd-image-updater.argoproj.io/image-list: api=registry.example.com/orders-api
    argocd-image-updater.argoproj.io/api.update-strategy: semver
    argocd-image-updater.argoproj.io/api.allow-tags: "regexp:^1\\.[0-9]+\\.[0-9]+$"
    argocd-image-updater.argoproj.io/write-back-method: git
```

## 68: What are the two write-back methods in the Image Updater?

The `argocd` method changes the image parameter in the Application object. That change lives only in the cluster, so Git no longer shows what is deployed. The `git` method commits the new tag to the Git repository, which keeps Git as the source of truth. Most GitOps teams choose `git` for that reason.

## 69: What is Argo Rollouts?

Argo Rollouts is a separate controller that adds progressive delivery to Kubernetes. It provides a `Rollout` resource that replaces a Deployment and supports canary and blue-green strategies. It can also run analysis during a rollout and stop or roll back when metrics look bad. It comes with a kubectl plugin for watching rollouts.

## 70: How is a Rollout different from a Deployment?

A Rollout has the same pod template and selector as a Deployment, but its `strategy` field has `canary` or `blueGreen` options. A Deployment only has rolling updates. With a Rollout, you can pause between steps, send a share of traffic to the new version, and run an analysis. Argo CD understands Rollouts for health, so the app shows as Progressing while the rollout is in flight.

## 71: How do you write a canary strategy with Argo Rollouts?

The example below sends 25 percent of traffic to the new version, pauses for five minutes, then moves to 50 percent and pauses again. The steps are listed in order.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: orders-api
  namespace: orders
spec:
  replicas: 4
  selector:
    matchLabels:
      app: orders-api
  template:
    metadata:
      labels:
        app: orders-api
    spec:
      containers:
        - name: orders-api
          image: registry.example.com/orders-api:1.4.2
          ports:
            - containerPort: 3000
  strategy:
    canary:
      steps:
        - setWeight: 25
        - pause: { duration: 5m }
        - setWeight: 50
        - pause: { duration: 5m }
```

Without a traffic router, the weight is approximated by the number of replica pods, so 25 percent means one of four pods.

## 72: What is an AnalysisTemplate in Argo Rollouts?

An AnalysisTemplate defines metrics that Argo Rollouts checks during a rollout. Each metric has a provider, such as Prometheus, Datadog or a web endpoint, and a success condition. If the metric fails more times than `failureLimit` allows, the rollout is aborted and goes back to the stable version.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: error-rate
  namespace: orders
spec:
  metrics:
    - name: error-rate
      interval: 1m
      count: 5
      failureLimit: 1
      successCondition: result[0] < 0.02
      provider:
        prometheus:
          address: http://prometheus.monitoring:9090
          query: 'sum(rate(http_requests_total{app="orders-api",code=~"5.."}[2m])) / sum(rate(http_requests_total{app="orders-api"}[2m]))'
```

## 73: How do you change the image tag as part of a CI pipeline in a GitOps setup?

The common pattern is that CI builds the image, pushes it to the registry, and then opens a pull request on the GitOps repo that changes the image tag in the overlay. A reviewer merges the PR, and Argo CD syncs the change. Some teams let CI commit straight to the branch for non-production environments. In both cases, CI does not run `kubectl` against the cluster.

```bash
cd gitops-config
yq -i '.images[0].newTag = "1.4.3"' apps/orders-api/overlays/staging/kustomization.yaml
git checkout -b bump/orders-api-1.4.3
git commit -am "chore(orders-api): bump staging image to 1.4.3"
git push -u origin bump/orders-api-1.4.3
```

## 74: Should the app code and the Kubernetes manifests live in the same repository?

It depends on the team. A single repo keeps code and config in step, so one PR can change both, but it gives the app team and the platform team the same access. A separate config repo gives a clean audit trail for deployments and lets you restrict who can change production. Many teams keep app code in one repo and a GitOps config repo for each environment or group of services.

## 75: How do you promote a release from staging to production in GitOps?

Promotion is a Git change. The staging overlay has the tested image tag, and a pull request copies that tag to the production overlay. Teams often add a check that staging has been Healthy for a set time before the PR can be opened. Argo CD syncs production after the merge, and a sync window can block changes during risky periods.

## 76: What is a health check in Argo CD?

A health check is the logic Argo CD uses to decide whether a resource is Healthy, Progressing or Degraded. Argo CD has built-in checks for common kinds such as Deployment, StatefulSet, Ingress and Job. For a custom resource that has no built-in check, Argo CD reports it as Healthy by default, which can hide real problems. You fix that by adding a custom health check.

## 77: How do you write a custom health check for a custom resource?

Add a Lua script under `resource.customizations.health.<group_kind>` in `argocd-cm`. The script reads the object and returns a table with `status` and `message`. This example reads a made-up `OrdersQueue` resource from the `acme.example.com` group.

```yaml
data:
  resource.customizations.health.acme.example.com_OrdersQueue: |
    hs = {}
    if obj.status ~= nil and obj.status.ready == true then
      hs.status = "Healthy"
      hs.message = "Queue is ready"
      return hs
    end
    hs.status = "Progressing"
    hs.message = "Waiting for the queue to be ready"
    return hs
```

## 78: What is resource.exclusions and when do you use it?

`resource.exclusions` in `argocd-cm` tells Argo CD to ignore certain kinds or objects in certain clusters. It stops Argo CD from tracking resources that are created by other controllers, such as Events, or by a cluster autoscaler. This keeps the resource tree clean and cuts down on API load on large clusters.

```yaml
data:
  resource.exclusions: |
    - apiGroups:
        - "*"
      kinds:
        - Event
      clusters:
        - "*"
```

## 79: How do you lay out Kustomize base and overlays for orders-api?

Keep the shared manifests in `base` and the per-environment changes in `overlays`. Each overlay has its own `kustomization.yaml` that points to the base and sets things like the image tag, replica count and config values. Argo CD runs `kustomize build` on the overlay path it is given.

```text
apps/orders-api/
  base/
    deployment.yaml
    service.yaml
    kustomization.yaml
  overlays/
    staging/
      kustomization.yaml
    prod/
      kustomization.yaml
```

```yaml
# apps/orders-api/overlays/prod/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - ../../base
replicas:
  - name: orders-api
    count: 6
images:
  - name: registry.example.com/orders-api
    newTag: 1.4.2
```

## 80: How do you override Helm values for one environment in Argo CD?

You can use a values file for each environment, set in `source.helm.valueFiles`, or set single values with `source.helm.parameters`. Values files are easier to review in a pull request, while parameters suit a small one-off change. Argo CD applies them in order, so a later file or parameter wins over an earlier one.

```yaml
source:
  path: charts/orders-api
  helm:
    valueFiles:
      - values.yaml
      - values-prod.yaml
    parameters:
      - name: image.tag
        value: 1.4.2
```

## 81: What is the difference between helm.values and helm.parameters?

`helm.values` is an inline block of YAML that is added to the values, and it is kept in the Application spec. `helm.parameters` sets one key at a time with a string value, using the Helm `--set` style. Parameters are handy for an image tag set by the Image Updater, but they do not handle lists or nested maps well, so use values files for those.

## 82: How do you define a config management plugin?

A plugin runs as a sidecar container next to the repo server. The sidecar has a config file that gives the plugin a name and the commands that generate manifests, and an Application selects the plugin by that name. The command reads files from the working directory and prints manifests to stdout. Argo CD then applies that output like any other manifest. Check the plugin docs for your exact version, because the way plugins are configured has changed across releases.

## 83: Why is an app stuck in Progressing?

A Deployment stays Progressing when its pods do not become ready. The usual causes are an image that cannot be pulled, a readiness probe that fails, or a pod that is stuck in Pending because of resource limits. Check the operation and the pods to see which one it is.

```bash
argocd app get orders-api --show-operation
kubectl -n orders get pods -l app=orders-api
kubectl -n orders describe pod <pod-name>
kubectl -n orders get events --sort-by=.lastTimestamp
```

## 84: What does a ComparisonError mean and how do you fix it?

A ComparisonError means Argo CD could not render the manifests or could not compare them with the cluster. The message in the app details has the cause. Common causes are a bad Helm value, a Kustomize build error, a missing CRD for a kind in Git, or a repository that Argo CD cannot reach. Run `argocd app manifests orders-api` or the render command locally to find the error.

## 85: What does "one or more objects failed to apply" mean?

It means the sync ran, but Kubernetes rejected at least one object. The error text in the sync result gives the kind and the reason, such as a field that is not valid, a missing namespace or a forbidden action from RBAC. Fix the manifest in Git and sync again, because a retry with the same manifest will fail the same way.

## 86: What is the ServerSideApply sync option?

With `ServerSideApply=true`, Argo CD sends the manifests to the Kubernetes API with server-side apply instead of client-side apply. This makes field ownership clear between controllers, and it handles large objects better. It is the recommended choice for CRDs that are too big for the last-applied annotation. Be careful with fields that other tools also manage, because server-side apply can take ownership and cause conflicts.

## 87: What does the Replace=true sync option do?

`Replace=true` makes Argo CD use `kubectl replace` or `kubectl create` instead of a patch. The object is replaced in full. This fixes some cases where a patch cannot apply, such as changing an immutable field. The risk is that the object is recreated, which can cause downtime for a Service or a PersistentVolume if you are not careful, so use it only when you need it.

## 88: What is the difference between label-based and annotation-based resource tracking?

Argo CD tracks which resources belong to an app so it can prune them and show them in the tree. Older versions used the `app.kubernetes.io/instance` label. That label collides with Helm and other tools, which can make Argo CD think a resource belongs to it. Annotation-based tracking uses `argocd.argoproj.io/tracking-id` instead, and Argo CD 3.0 made it the default.

## 89: How do you give Argo CD access to many repos under one org?

Use repository credential templates. A secret with the label `argocd.argoproj.io/secret-type: repo-creds` and a URL prefix applies its credentials to every repo under that prefix. This saves you from adding each repo by hand, and new repos under the org work right away.

```bash
kubectl -n argocd create secret generic github-org-creds \
  --from-literal=type=git \
  --from-literal=url=https://github.com/acme \
  --from-literal=password="$GITHUB_TOKEN" \
  --from-literal=username=argocd-bot
kubectl -n argocd label secret github-org-creds argocd.argoproj.io/secret-type=repo-creds
```

## 90: How do you limit where a team can deploy in a shared cluster?

Use an AppProject with a `destinations` list. Each entry names a cluster and a namespace pattern, such as `orders` or `orders-*`. An Application that deploys outside those destinations is rejected. Pair this with a restricted RBAC policy for the project, so the team can only manage its own Applications.

## 91: What is the difference between a cluster-wide and a namespace-scoped Argo CD install?

A cluster-wide install runs Argo CD in one namespace with access to every namespace, and it can manage many clusters. A namespace-scoped install only manages the namespace it runs in, and it is used when a team does not have rights to install cluster-wide things. Namespace-scoped mode is less common, and it limits what Argo CD can do, so check the feature support before choosing it.

## 92: How do PostSync hooks differ from sync waves?

Sync waves order the resources of one sync, and they apply to the normal resources. A PostSync hook runs after all the normal resources are applied and healthy. Use a PostSync Job for a smoke test or a notification step. Use sync waves when one resource must exist before another can be created.

## 93: How do you run a smoke test after each deploy?

Create a PostSync Job that calls the health endpoint of the new version. If the Job fails, the sync is marked as failed, and the rollout is visible in the Argo CD UI. Keep the check small, because a slow check can hold up the next sync.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: orders-api-smoke
  namespace: orders
  annotations:
    argocd.argoproj.io/hook: PostSync
    argocd.argoproj.io/hook-delete-policy: HookSucceeded
spec:
  backoffLimit: 2
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: smoke
          image: curlimages/curl:8.10.1
          command:
            [
              "sh",
              "-c",
              "curl -fsS http://orders-api.orders.svc.cluster.local:3000/healthz",
            ]
```

## 94: How do you pause automatic sync for one app during an incident?

Turn off the automated sync policy on that app. The app stays OutOfSync when Git changes, and nothing is applied until someone syncs it. This is a temporary step, so write it down and turn auto sync back on when the incident is over.

```bash
argocd app set orders-api --sync-policy none
argocd app set orders-api --sync-policy automated --auto-prune --self-heal
```

## 95: What is the argocd app set command for?

It changes fields of an existing Application from the CLI, without editing the YAML. You can change the target revision, the Helm values, the sync policy and the destination. The change is made in the cluster, so if the app is managed by Git, the next sync of the parent app can overwrite it. For a lasting change, edit the manifest in Git.

```bash
argocd app set orders-api --revision v1.4.3
argocd app set orders-api --helm-set image.tag=1.4.3
```

## 96: What does a self-managing Argo CD setup mean?

A self-managing setup keeps the Argo CD install in Git, and an Application syncs Argo CD itself. You can upgrade Argo CD by changing a version in Git. The risk is that a bad change can break the controller that would fix it, so keep a way to reach the cluster outside of Argo CD, such as a break-glass kubeconfig.

## 97: How do you bootstrap Argo CD on a new cluster?

Install Argo CD with kubectl or Helm, register the cluster if needed, then apply one root Application that points to the GitOps repo. The root app creates the rest of the platform and app Applications. Store the root manifest in the repo as well, so the setup can be recreated.

```bash
kubectl apply -n argocd -f bootstrap/root-app.yaml
argocd app wait root --sync --health --timeout 600
```

## 98: How does an orders-api Node.js container get its config from Kubernetes?

Argo CD syncs ConfigMap and Secret objects along with the Deployment. The Deployment injects them as environment variables or mounted files, and the Node.js app reads them with `process.env`. A change to a ConfigMap does not restart the pods on its own, so either add a checksum annotation that changes with the config or use a tool such as Reloader.

```js
const port = Number(process.env.PORT || 3000);
const dbUrl = process.env.DATABASE_URL;

if (!dbUrl) {
  throw new Error("DATABASE_URL is not set");
}
```

## 99: How do you watch a rollout in progress from the terminal?

Use the Argo Rollouts kubectl plugin. The `get rollout` command with `-w` watches the steps, the weights and the analysis runs. You can also promote a paused rollout or abort it from the same tool.

```bash
kubectl argo rollouts get rollout orders-api -n orders -w
kubectl argo rollouts promote orders-api -n orders
kubectl argo rollouts abort orders-api -n orders
```

## 100: What permissions does the application controller need?

The application controller needs to read and write the resources of every cluster it manages. By default, the install gives it cluster-admin rights on the cluster it runs in. That is convenient for a platform team, but it means anyone who can change an Application in that cluster can reach everything. Many teams limit the controller's service account, or run one controller per environment, to reduce that risk.

# Advanced Questions (101-150)

## 101: Walk through the reconciliation loop of the Argo CD application controller.

The controller keeps an in-memory view of every Application and of the live objects in each managed cluster. On each refresh, it asks the repo server to render the desired manifests for the Application's source at the target revision. It then compares those manifests with the live objects after normalizing both sides, using the configured ignore rules. The result is stored as the sync and health status on the Application. If auto sync is on and the app is OutOfSync, the controller starts a sync operation, which applies the changes and records the outcome in the status history.

## 102: Why does the repo server cache matter?

Rendering manifests can be slow, especially for Helm charts with many dependencies or Kustomize builds on large trees. The repo server caches rendered output keyed by the repo revision and the app's source settings. If the cache is warm, a refresh does not need to clone or render again. This is why a hard refresh is more expensive than a normal one, and why many repo server replicas matter for large installs.

## 103: What is controller sharding and when do you need it?

Sharding splits the Applications across several application controller replicas. Each replica handles a subset of the clusters or apps, so the work scales out. You need it when one controller runs out of CPU or memory, or when API calls from one controller become a bottleneck. Sharding is set up by running the controller as a StatefulSet with more than one replica, and the sharding algorithm decides how clusters are assigned. Check the docs for your version, because the setting names have changed over time.

## 104: How would you tune Argo CD for thousands of Applications?

Start with the controller work queues, the number of status and operation processors, and the reconciliation timeout. Raising the processor counts speeds up refreshes but uses more CPU and more Kubernetes API calls. Scale the repo server horizontally, since rendering is CPU heavy. Use webhooks instead of short polling intervals so you do not refresh everything every few minutes. Exclude noisy kinds with `resource.exclusions`, and watch the Argo CD metrics to find the real bottleneck before changing settings.

## 105: What is Redis used for in Argo CD, and what happens when it fails?

Redis holds a cache of Application and resource data, so the API server and the controller do not repeat expensive work. It is not the source of truth. When Redis is down, Argo CD still works, but it is slower and may recompute data on the next refresh. The HA install runs Redis with Sentinel or a Redis HA chart for this reason, and you should monitor it like any other stateful dependency.

## 106: How does Argo CD run in a highly available setup?

The API server and the repo server can run with several replicas behind a Service, and the controller can run with sharding. Redis runs in an HA mode, and the Application state lives in the Kubernetes API as custom resources, which is itself highly available. The UI and the API can be served by any replica. The application controller uses leader election for some work, so only one replica acts on a given piece of state at a time.

## 107: How does Argo CD decide whether a resource is out of sync?

Argo CD compares the desired manifest with the live object after normalizing both. It removes fields that the cluster fills in, such as `status`, `metadata.uid` and `metadata.resourceVersion`. It also applies ignore rules, such as `ignoreDifferences`, and known normalizers for kinds with defaults. The comparison is done on the fields in the manifest, so a field that is absent from Git but set by a controller is usually not a diff. Problems show up when a default or a mutation adds a field that Git does not have.

## 108: Why do mutating admission webhooks cause permanent OutOfSync?

A mutating webhook can add a label, an annotation or a sidecar to an object when it is created. Argo CD sees the object in the cluster with an extra field that is not in Git, so the app stays OutOfSync even after a sync. The usual fixes are to ignore the injected fields with `ignoreDifferences`, or to exclude the webhook's fields from the comparison. Another option is to make the webhook skip objects that carry a specific label, if the webhook owner allows it.

## 109: What is server-side diff and why is it more accurate?

Server-side diff asks the Kubernetes API server to compute what an apply would change, using a dry run with server-side apply. The API server knows about defaulting, mutating webhooks and schema defaults, so the diff reflects what would really happen. Client-side comparison has to guess these details. Enable it with the `ServerSideDiff=true` option where your version supports it, and test the result on a staging app first.

## 110: What are the phases of a sync operation, and in what order do they run?

A sync runs PreSync hooks first, then the normal resources grouped by sync wave, then PostSync hooks. If any step fails, the operation moves to a failed state, and SyncFail hooks run to clean up or notify. Within the Sync phase, Argo CD applies each wave in order and waits for the resources in that wave to become healthy before it starts the next wave. Pruning happens during the sync, and `PruneLast=true` moves it to the end.

## 111: How does Argo CD know that a sync is finished?

The controller waits for each applied resource to report a health status. For a Deployment, that means the rollout has finished and the pods are ready. Resources without a health check are treated as done once they are applied. Hooks finish when their Job completes or fails. The operation is marked as successful only when every resource in the sync is Healthy, or when the sync hits a failure that stops it.

## 112: What does PruneLast do, and when should you use it?

By default, pruning deletes resources that are no longer in Git during the sync, which can happen before the new resources are healthy. `PruneLast=true` makes Argo CD apply the new resources first, wait for them, and then delete the old ones. This reduces downtime when a resource is renamed, such as a Service that changes its name. It is a good default for production apps where you want the new version to be up before the old one goes away.

## 113: How do you isolate teams in a multi-tenant Argo CD install?

Use AppProjects to limit the repos, destinations, cluster-scoped kinds and sync windows for each team. Restrict RBAC so each team can only act on Applications in its own project. For strong isolation, give each team its own Applications namespace by setting `application.namespaces` in `argocd-cmd-params-cm`, and combine it with a destination service account so Argo CD impersonates a limited account when it applies manifests. Be aware that the Argo CD controller still has broad rights, so the boundary is only as strong as the project and impersonation rules.

## 114: What is destinationServiceAccounts in an AppProject?

It is a list that maps a destination cluster and namespace to a Kubernetes service account. When an Application in the project syncs to that destination, Argo CD applies the manifests as that service account, not as its own controller account. The service account's RBAC then decides what the app can change. This is how you keep a team's Application from creating a ClusterRole, even if the project allows the kind.

## 115: How do you protect the Argo CD API token and admin access?

Use SSO for all human users, and disable the local admin account once SSO works. For automation, create a local account with the `apiKey` capability, give it the smallest RBAC role, and generate a token with `argocd account generate-token`. Rotate the token on a schedule and store it in your CI secret store. Restrict who can read the `argocd-secret` and the cluster secrets, because those hold the signing key and the credentials.

## 116: How do you require signed commits for an app?

An AppProject can list GPG keys in `signatureKeys`. When the project has keys set, Argo CD checks that the revision it syncs is signed by one of them, and it refuses the sync if the signature is missing or does not match. This protects against an unreviewed commit being pushed to a branch that the app tracks. Combine it with branch protection and required reviews in the Git host.

## 117: How do you manage secrets in a GitOps setup with the External Secrets Operator?

Git holds an `ExternalSecret` resource that names the secret in a vault, such as AWS Secrets Manager or HashiCorp Vault, and the key to read. The operator reads the vault with its own identity and creates a normal Kubernetes Secret in the cluster. Argo CD only syncs the `ExternalSecret`, so no secret value is in Git. Rotation happens in the vault, and the operator refreshes the Secret on its interval.

```yaml
apiVersion: external-secrets.io/v1beta1
kind: ExternalSecret
metadata:
  name: orders-api-db
  namespace: orders
spec:
  refreshInterval: 1h
  secretStoreRef:
    kind: ClusterSecretStore
    name: aws-secrets
  target:
    name: orders-api-db
  data:
    - secretKey: DATABASE_URL
      remoteRef:
        key: prod/orders-api
        property: database_url
```

## 118: How do you back up and restore Argo CD?

If all the Application and AppProject resources live in Git, the Git repo is the backup, and you can reinstall Argo CD and apply the root app. The `argocd admin export` command writes the Argo CD objects in the namespace to a file, and `argocd admin import` reads them back. Export does not replace the Git source of truth, and it does not capture the state of the deployed workloads, so back up the workloads with their own tools.

## 119: What are the security risks in the repo server?

The repo server runs Helm, Kustomize and plugin commands on content from Git. A malicious chart or plugin can run arbitrary code inside the repo server, and it can read the repository credentials that the server uses. Limit who can add repositories and plugins, run the repo server with minimal privileges, and keep the credentials scoped to read-only where possible. Treat any repo the cluster can reach as code that runs with the rights of the repo server.

## 120: What happens during a Git outage?

Argo CD keeps the last known desired state for each app, so existing workloads keep running. Syncs that need a new revision fail with a repository error, and the app shows an error message in the UI. You can reduce the impact by using a Git mirror or a cache, and by pinning apps to tags or commit SHAs that are already cached. Alert on repository errors so the team knows when refreshes stop working.

## 121: How does progressive sync work in an ApplicationSet?

Progressive sync, also called RollingSync, lets an ApplicationSet update the generated Applications in steps. You define groups of Applications with label selectors and a `maxUpdate` count. The controller syncs one group, waits for its apps to become Healthy, and then moves on to the next group. This limits the blast radius when a change goes to a fleet of clusters. Because this is a newer feature, check the docs for your version and whether it needs to be turned on.

## 122: How do the ApplicationSet controller and Application controller fight each other?

If an Application is generated by an ApplicationSet and someone also edits the Application by hand, the ApplicationSet controller resets the manual change on its next reconcile. The reverse can also happen when automated sync on the Application changes fields that the template sets. Set the ApplicationSet `syncPolicy` to decide who owns the Applications: `create-only` stops the set from updating or deleting them, and `create-update` keeps updates but stops deletes. Keep the template as the only place where these fields change.

## 123: How does Argo CD compare with Flux?

Both are CNCF GitOps tools that watch Git and reconcile the cluster. Argo CD is built around an Application model, a web UI, a central control plane and strong multi-cluster support through ApplicationSets. Flux is built from separate controllers (source, kustomize, helm, notification and image controllers) that each manage one CRD, and it has no built-in UI. Flux has image automation in the core project, while Argo CD needs the separate Image Updater. The right choice depends on whether the team wants a UI and central view, or a set of small controllers that fit into the Kubernetes API model.

## 124: How do you choose between Argo CD and Flux for a team?

Look at the people and the workflow first. Choose Argo CD when the team wants a UI, a clear view of apps across clusters, and built-in RBAC for teams to self-serve. Choose Flux when the team prefers a CLI and CRDs, wants to keep the stack small, or depends on Kustomize-heavy repos with built-in image automation. Run a small pilot on a non-production cluster before you decide, and measure how often engineers need the UI to debug.

## 125: How do Argo Rollouts traffic routers work, and what are the trade-offs?

Without a traffic router, Argo Rollouts shifts load by changing the number of pods, which is an approximation. With a router such as Istio, NGINX ingress, the Gateway API or AWS ALB, the controller changes the traffic weights directly, so 5 percent of requests can go to the canary even with 20 pods. The trade-off is more setup and another system to run. Routers also let you match on headers for a canary by user group, which the pod-count approach cannot do.

## 126: How does a blue-green rollout work in Argo Rollouts?

A blue-green Rollout runs the new version next to the old one. Argo Rollouts creates a preview Service that points at the new ReplicaSet, so you can test it before any real traffic moves. When you promote, the active Service switches to the new ReplicaSet all at once. The old ReplicaSet stays around for a scale-down delay so a fast rollback is possible.

```yaml
strategy:
  blueGreen:
    activeService: orders-api
    previewService: orders-api-preview
    autoPromotionEnabled: false
    scaleDownDelaySeconds: 300
```

## 127: How does Argo Rollouts manage ReplicaSets compared with a Deployment?

A Deployment controller creates ReplicaSets for each template revision and scales them during a rolling update. The Rollout controller does the same job, but it also knows the step state, the traffic weights and the analysis runs. It keeps the stable and canary ReplicaSets separately, so it can scale the canary up or down and point the Service at the right one. Both controllers create pods with the same labels, which is why a Rollout can take over a Deployment's selector and pod template.

## 128: What is the difference between inline and background analysis in Argo Rollouts?

Inline analysis runs as a step in the rollout. The rollout waits for the analysis to pass before it moves on to the next step. Background analysis runs for the whole time the canary is active, and it can abort the rollout at any point if a metric fails. Background analysis catches problems that show up late, such as a memory leak that builds up over time, while inline analysis gates a specific step.

## 129: What happens when an analysis fails during a canary rollout?

The rollout is marked as Degraded and aborted. Argo Rollouts shifts traffic back to the stable ReplicaSet and scales the canary down. The Rollout object keeps the failed revision in its status, so the next sync from Git with the same image will fail the same way until someone changes the image or the analysis. That is the signal to fix the bad version in Git and not just retry.

## 130: How do you ship a database schema change safely in a GitOps setup?

Use the expand and contract pattern. First ship a migration that adds new columns or tables in a backward-compatible way, and make the code work with both the old and new schema. Run that migration in a PreSync Job. Later, deploy the code that uses the new schema, and then remove the old columns in a separate release. This way, a rollback of the app never meets a schema that the old code cannot read.

## 131: How do you deploy a CRD and a custom resource that uses it in the same app?

The CRD has to exist before Argo CD can dry run the custom resource, or the sync fails with an unknown kind error. Put the CRD in an earlier sync wave, such as `-1`, and the custom resource in wave `0`. You can also use `SkipDryRunOnMissingResource=true` for that resource, which skips the dry run when the kind is missing. Splitting CRDs into their own Application is often cleaner, because CRD upgrades have their own risks.

## 132: How do you handle drift caused by an operator that writes to a resource?

An operator may set fields like `status`, annotations or replica counts on a resource that Git owns. Argo CD sees these as drift, which can cause constant OutOfSync or fights between the two. Use `ignoreDifferences` with the fields the operator owns, or use server-side apply field ownership so that Argo CD only manages the fields it sets. Document which fields are owned by the operator, so future changes do not reintroduce the fight.

## 133: What is the threat model for a GitOps setup with Argo CD?

There are three main risks. The first is a compromised Git account or branch that pushes a harmful change, which GitOps can only limit with branch protection, signed commits and reviews. The second is a compromised Argo CD, which holds credentials for every cluster it manages. The third is a compromised workload, which can talk to the Argo CD API if the network allows it. Limit the Argo CD network access, protect the admin paths with SSO, and keep the controller's cluster rights narrow.

## 134: How do you give Argo CD the least privilege it needs in each cluster?

Create a service account in each target cluster with RBAC that covers only the kinds and namespaces the apps need. Register the cluster with that account rather than with a cluster-admin token. Use destination service accounts in AppProjects so that the app's manifests are applied with the team's own limits. Review the RBAC when a new kind is added, because a missing permission shows up as a sync error and a broad permission shows up as nothing at all.

## 135: What is the hub and spoke model for Argo CD?

In the hub and spoke model, one Argo CD instance runs in a central management cluster and manages many workload clusters over the network. It is simple to operate and gives one place to see everything. The downside is that the hub needs network access to every cluster and holds credentials for all of them. Some teams prefer one Argo CD per cluster, or a newer agent model where a small agent in each cluster pulls its config, to avoid that central risk.

## 136: How do you monitor Argo CD itself?

Argo CD exposes Prometheus metrics from the API server, the application controller and the repo server. Useful ones include the app info and sync counters, plus the repository and Git request durations. Alert on apps that stay OutOfSync or Degraded for longer than a set time, on repo server errors, and on controller queue depth. Scrape the metrics with a ServiceMonitor if you run the Prometheus Operator.

## 137: How do you stop a sync that is stuck?

If a sync operation hangs, for example on a hook Job that never finishes, you can terminate the operation from the CLI. The app goes back to a state where you can sync again. Fix the cause first, because a retry will get stuck in the same place. For a hook, check the Job logs and its retry settings.

```bash
argocd app terminate-op orders-api
kubectl -n orders logs job/orders-api-migrate
```

## 138: How do you upgrade Argo CD from 2.x to 3.x safely?

Read the upgrade notes for each minor version between your current release and the target, because some settings are removed or changed. Back up the Argo CD namespace with `argocd admin export`, and test the upgrade on a staging cluster first. Check the ApplicationSet nested selector behavior, the repository settings in `argocd-cm` that were deprecated, and the resource tracking default, since annotation tracking became the default in 3.0. Upgrade one minor version at a time when the notes say so, and watch the sync status after the upgrade.

## 139: What are the trade-offs between the git directories and git files generators?

The directories generator creates one Application per folder, which is simple when each folder is one app. The files generator reads JSON or YAML files in a path and passes their fields to the template, so one file can describe one app with its own settings, such as the cluster, the replica count and the image tag. Files give more control and let you add metadata. Directories need less upkeep. Files are the better fit when the apps differ in more than their folder name.

## 140: How would you use ApplicationSets across regions and clusters?

Label each cluster with its region, environment and tier. Use a matrix generator that combines a clusters generator with a list of regions or a git files generator for the services. Each generated Application gets its own name and destination from the labels. Use progressive sync to roll out region by region, so a bad change stops in the first region. Keep the cluster labels in Git, so the cluster list is reviewed like any other change.

## 141: How do you enforce image policy at admission alongside GitOps?

Argo CD applies what Git says, but it does not check that an image is signed or came from a trusted registry. An admission controller such as Kyverno or Gatekeeper can check each object at admission time. A policy can require a signature from cosign or an approved registry prefix, and it can reject a pod that does not meet the rule. The Argo CD sync then shows the admission error, and the team fixes the image in Git.

## 142: How does Argo CD put load on the Kubernetes API server?

Argo CD watches the resources it manages in each cluster, so it keeps watch connections open and caches the objects. Large clusters with many CRDs or many namespaces create a lot of watch traffic and memory use in the controller. You can reduce this with resource exclusions, by limiting which namespaces each controller shard handles, and by avoiding the cluster-wide watch when the apps are only in a few namespaces.

## 143: What is the difference between a sync and an apply in Argo CD?

An apply is a single write to the Kubernetes API for one object. A sync is an Argo CD operation that includes the hooks, the wave order, the prune step, the health wait and the record of what happened. A sync stores its result in the Application status history, so you can see what changed and roll back to an older revision. Running kubectl apply by hand skips all of that.

## 144: A Node.js service deployed with Argo CD has a memory leak after a release. What do you do?

Stop the spread first. If the release uses a Rollout with analysis, the rollout aborts and goes back to the stable version. If it is a plain Deployment, revert the image tag in Git with a commit, and let Argo CD sync the revert. Then fix the leak in the code, add a memory alert, and set a memory limit so the pod restarts instead of starving the node. Keep the revert in Git so the cluster and the repo match.

## 145: Production is OutOfSync after someone edited a Deployment with kubectl during an incident. What do you do?

Do not sync right away, because the sync would undo the emergency change. First, capture the live state with `argocd app diff` or kubectl, and check whether the change fixed the problem. Then move the same change into Git with a pull request, and merge it. Once the repo matches the cluster, the app returns to Synced. Enable self-heal after the incident, so the next manual change is reverted.

## 146: An ApplicationSet generated 200 Applications because of a typo. How do you recover?

Stop the damage first. Pause the ApplicationSet by changing its sync policy, or remove the bad generator input in Git and wait for the controller to reconcile. Check `preserveResourcesOnDeletion`, because without it, deleting the generated Applications deletes their workloads. Fix the template or the input, then let the set create the Applications again. Going forward, use `missingkey=error`, a create-only policy during rollout and a review on any change to the generator.

## 147: Argo CD cannot reach a remote cluster. What does the UI show and how do you investigate?

The Application shows an Unknown status, and the cluster shows a connection error. Check the cluster secret, which has the server address and the credentials, and confirm that the token has not expired. Test the connection from the Argo CD pod with a kubectl call using the same secret. Look at network paths, such as a firewall, a private endpoint or a changed API server address, and fix the root cause before retrying the sync.

## 148: How do you create per-pull-request preview environments with Argo CD?

Use an ApplicationSet with the `pullRequest` generator for your Git host. The generator finds open pull requests and creates one Application for each, with the PR number as part of the name and namespace. The template sets the image tag to the PR build and the ingress host to a unique name. When the PR is closed, the generator removes the Application, and the cleanup depends on the deletion policy you set.

## 149: What are the common anti-patterns when using Argo CD?

Common ones include editing live objects by hand and expecting them to stick, storing plain secrets in Git, using the `default` project for everything, syncing with `latest` image tags, and putting huge numbers of apps in one Argo CD instance without limits. Another is turning on auto prune without `PruneLast` and without checking what is about to be deleted. Many teams also skip the health checks for custom resources, which makes green syncs hide real failures.

## 150: How would you design a GitOps platform for 50 teams and about 300 services?

Use one Argo CD per environment group, such as one for non-production and one for production, and split the load with controller sharding if it grows. Give each team an AppProject with limited repos, destinations and sync windows, and use SSO groups for RBAC. Use ApplicationSets to generate apps from a folder or file convention, and keep the platform's shared charts and base configs in their own repo. Put secrets in a vault with the External Secrets Operator, use Argo Rollouts for risky services, and add Kyverno policies for images and resource limits. Track the platform with metrics, and run a regular review of the repos and RBAC.
