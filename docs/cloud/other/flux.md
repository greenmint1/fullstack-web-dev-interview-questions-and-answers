# Flux Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 Flux interview questions with answers, split into three levels: 50 easy, 50 moderate and 50 advanced. The answers target Flux 2.10 (the 2.10.x releases, the current line as of this writing) and the v1 and v2 APIs of its controllers. Examples use YAML and shell, and the sample app is a Node.js API called `orders-api`. Argo CD comparisons appear only in a few questions, and the [Argo CD and GitOps](argo-cd-and-gitops.md) file covers that tool in depth.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Flux?](#1-what-is-flux)
- [2: What is GitOps?](#2-what-is-gitops)
- [3: Which controllers make up Flux 2?](#3-which-controllers-make-up-flux-2)
- [4: What does the source controller do?](#4-what-does-the-source-controller-do)
- [5: What does the kustomize controller do?](#5-what-does-the-kustomize-controller-do)
- [6: What does the helm controller do?](#6-what-does-the-helm-controller-do)
- [7: What does the notification controller do?](#7-what-does-the-notification-controller-do)
- [8: What do the image reflector and image automation controllers do?](#8-what-do-the-image-reflector-and-image-automation-controllers-do)
- [9: What is a GitRepository resource?](#9-what-is-a-gitrepository-resource)
- [10: What is a Kustomization resource in Flux?](#10-what-is-a-kustomization-resource-in-flux)
- [11: What is a HelmRelease resource?](#11-what-is-a-helmrelease-resource)
- [12: What is the flux CLI used for?](#12-what-is-the-flux-cli-used-for)
- [13: How do you check that Flux is healthy?](#13-how-do-you-check-that-flux-is-healthy)
- [14: What does flux bootstrap do?](#14-what-does-flux-bootstrap-do)
- [15: How do you bootstrap Flux with GitHub?](#15-how-do-you-bootstrap-flux-with-github)
- [16: What is the flux-system namespace?](#16-what-is-the-flux-system-namespace)
- [17: What does the interval field mean?](#17-what-does-the-interval-field-mean)
- [18: What does prune: true do on a Kustomization?](#18-what-does-prune-true-do-on-a-kustomization)
- [19: What is the path field on a Kustomization?](#19-what-is-the-path-field-on-a-kustomization)
- [20: How do you force a reconcile right away?](#20-how-do-you-force-a-reconcile-right-away)
- [21: How do you suspend and resume reconciliation?](#21-how-do-you-suspend-and-resume-reconciliation)
- [22: How is flux get different from kubectl get for Flux objects?](#22-how-is-flux-get-different-from-kubectl-get-for-flux-objects)
- [23: What is an OCIRepository?](#23-what-is-an-ocirepository)
- [24: What is a HelmRepository?](#24-what-is-a-helmrepository)
- [25: What is a Bucket source?](#25-what-is-a-bucket-source)
- [26: What is a Receiver?](#26-what-is-a-receiver)
- [27: What is a Provider in the notification controller?](#27-what-is-a-provider-in-the-notification-controller)
- [28: What is an Alert?](#28-what-is-an-alert)
- [29: What is the targetNamespace field?](#29-what-is-the-targetnamespace-field)
- [30: How do you create a GitRepository from the CLI?](#30-how-do-you-create-a-gitrepository-from-the-cli)
- [31: What is a deploy key and when does Flux use one?](#31-what-is-a-deploy-key-and-when-does-flux-use-one)
- [32: What does the ref field on a GitRepository do?](#32-what-does-the-ref-field-on-a-gitrepository-do)
- [33: What do flux logs show?](#33-what-do-flux-logs-show)
- [34: What is the difference between reconciling and applying?](#34-what-is-the-difference-between-reconciling-and-applying)
- [35: What is drift detection?](#35-what-is-drift-detection)
- [36: What does flux diff kustomization do?](#36-what-does-flux-diff-kustomization-do)
- [37: What does flux build kustomization do?](#37-what-does-flux-build-kustomization-do)
- [38: What does flux events show?](#38-what-does-flux-events-show)
- [39: What is dependsOn on a Kustomization?](#39-what-is-dependson-on-a-kustomization)
- [40: What does the Ready condition mean in Flux?](#40-what-does-the-ready-condition-mean-in-flux)
- [41: What is status.lastAppliedRevision?](#41-what-is-statuslastappliedrevision)
- [42: What does flux export do?](#42-what-does-flux-export-do)
- [43: How do you uninstall Flux?](#43-how-do-you-uninstall-flux)
- [44: Which API version should a Kustomization use?](#44-which-api-version-should-a-kustomization-use)
- [45: What is a HelmChart resource?](#45-what-is-a-helmchart-resource)
- [46: How does a HelmRelease get its chart?](#46-how-does-a-helmrelease-get-its-chart)
- [47: What is an OCI artifact in Flux?](#47-what-is-an-oci-artifact-in-flux)
- [48: How do you push manifests as an OCI artifact?](#48-how-do-you-push-manifests-as-an-oci-artifact)
- [49: What apiVersion does a GitRepository use?](#49-what-apiversion-does-a-gitrepository-use)
- [50: How is Flux different from Argo CD at a high level?](#50-how-is-flux-different-from-argo-cd-at-a-high-level)

### Moderate Questions (51-100)

- [51: How do you structure a fleet repo for several clusters?](#51-how-do-you-structure-a-fleet-repo-for-several-clusters)
- [52: What is the usual order of folders in a Flux repo?](#52-what-is-the-usual-order-of-folders-in-a-flux-repo)
- [53: How do you make one Kustomization wait for another?](#53-how-do-you-make-one-kustomization-wait-for-another)
- [54: How do health checks work on a Kustomization?](#54-how-do-health-checks-work-on-a-kustomization)
- [55: How do you pass a variable into manifests with postBuild?](#55-how-do-you-pass-a-variable-into-manifests-with-postbuild)
- [56: How do you keep a secret value out of Git with Flux?](#56-how-do-you-keep-a-secret-value-out-of-git-with-flux)
- [57: What does the serviceAccountName field do on a Kustomization?](#57-what-does-the-serviceaccountname-field-do-on-a-kustomization)
- [58: How do multi-tenancy and impersonation work in Flux?](#58-how-do-multi-tenancy-and-impersonation-work-in-flux)
- [59: What is the default behavior when a Kustomization build fails?](#59-what-is-the-default-behavior-when-a-kustomization-build-fails)
- [60: What do retryInterval and timeout control?](#60-what-do-retryinterval-and-timeout-control)
- [61: How do you pin a GitRepository to a semver range?](#61-how-do-you-pin-a-gitrepository-to-a-semver-range)
- [62: What is the difference between a GitRepository tag and a branch ref?](#62-what-is-the-difference-between-a-gitrepository-tag-and-a-branch-ref)
- [63: How do you use ImageRepository and ImagePolicy?](#63-how-do-you-use-imagerepository-and-imagepolicy)
- [64: How does ImageUpdateAutomation find the line to change?](#64-how-does-imageupdateautomation-find-the-line-to-change)
- [65: What does an ImageUpdateAutomation resource need?](#65-what-does-an-imageupdateautomation-resource-need)
- [66: How do you give Flux write access to a Git repo for image automation?](#66-how-do-you-give-flux-write-access-to-a-git-repo-for-image-automation)
- [67: What is a Provider with a secret in the notification controller?](#67-what-is-a-provider-with-a-secret-in-the-notification-controller)
- [68: How do you send Flux events to Slack?](#68-how-do-you-send-flux-events-to-slack)
- [69: How do you set up a GitHub webhook receiver?](#69-how-do-you-set-up-a-github-webhook-receiver)
- [70: How does the Receiver know which objects to reconcile?](#70-how-does-the-receiver-know-which-objects-to-reconcile)
- [71: How do you use a GitRepository with a private repo over HTTPS?](#71-how-do-you-use-a-gitrepository-with-a-private-repo-over-https)
- [72: How do you use HelmRelease values from another source?](#72-how-do-you-use-helmrelease-values-from-another-source)
- [73: What are install and upgrade remediation in HelmRelease?](#73-what-are-install-and-upgrade-remediation-in-helmrelease)
- [74: How does HelmRelease rollback work?](#74-how-does-helmrelease-rollback-work)
- [75: How do you run Helm tests from a HelmRelease?](#75-how-do-you-run-helm-tests-from-a-helmrelease)
- [76: What is the chart reconcileStrategy in HelmRelease?](#76-what-is-the-chart-reconcilestrategy-in-helmrelease)
- [77: How do you update a chart version through Git?](#77-how-do-you-update-a-chart-version-through-git)
- [78: How does HelmRelease drift detection work?](#78-how-does-helmrelease-drift-detection-work)
- [79: Why does a HelmRelease install fail with a CRD error?](#79-why-does-a-helmrelease-install-fail-with-a-crd-error)
- [80: What is a HelmRelease targetNamespace and releaseName?](#80-what-is-a-helmrelease-targetnamespace-and-releasename)
- [81: How does a HelmRelease handle a kubeconfig for another cluster?](#81-how-does-a-helmrelease-handle-a-kubeconfig-for-another-cluster)
- [82: How does Flux handle an OCIRepository with a semver ref?](#82-how-does-flux-handle-an-ocirepository-with-a-semver-ref)
- [83: How do you authenticate an OCIRepository to a cloud registry?](#83-how-do-you-authenticate-an-ocirepository-to-a-cloud-registry)
- [84: How do you verify an OCI artifact signature?](#84-how-do-you-verify-an-oci-artifact-signature)
- [85: What is ExternalArtifact used for?](#85-what-is-externalartifact-used-for)
- [86: How do you split a monorepo into separate Flux Kustomizations?](#86-how-do-you-split-a-monorepo-into-separate-flux-kustomizations)
- [87: How does Flux know which objects it owns?](#87-how-does-flux-know-which-objects-it-owns)
- [88: What is a common reason a Kustomization never becomes Ready?](#88-what-is-a-common-reason-a-kustomization-never-becomes-ready)
- [89: How do you debug a HelmRelease that shows Failed?](#89-how-do-you-debug-a-helmrelease-that-shows-failed)
- [90: Why does a Flux resource show a stale revision?](#90-why-does-a-flux-resource-show-a-stale-revision)
- [91: What does flux reconcile with-source do on a HelmRelease?](#91-what-does-flux-reconcile-with-source-do-on-a-helmrelease)
- [92: How do you pause one app during a freeze without touching others?](#92-how-do-you-pause-one-app-during-a-freeze-without-touching-others)
- [93: What is the difference between suspend and deleting a Kustomization with prune off?](#93-what-is-the-difference-between-suspend-and-deleting-a-kustomization-with-prune-off)
- [94: How do you handle a bad commit that breaks production?](#94-how-do-you-handle-a-bad-commit-that-breaks-production)
- [95: Can Flux roll back a Kustomization automatically?](#95-can-flux-roll-back-a-kustomization-automatically)
- [96: How do you use a Flux Kustomization with plain YAML and no kustomization file?](#96-how-do-you-use-a-flux-kustomization-with-plain-yaml-and-no-kustomization-file)
- [97: What is a common pitfall with the interval on a Kustomization and a GitRepository?](#97-what-is-a-common-pitfall-with-the-interval-on-a-kustomization-and-a-gitrepository)
- [98: How do you limit reconcile load in a big cluster?](#98-how-do-you-limit-reconcile-load-in-a-big-cluster)
- [99: How does Flux interact with Kubernetes Server-Side Apply?](#99-how-does-flux-interact-with-kubernetes-server-side-apply)
- [100: How does Flux compare to Argo CD for multi-cluster setups?](#100-how-does-flux-compare-to-argo-cd-for-multi-cluster-setups)

### Advanced Questions (101-150)

- [101: How do the Flux controllers talk to each other?](#101-how-do-the-flux-controllers-talk-to-each-other)
- [102: How does the source controller store artifacts?](#102-how-does-the-source-controller-store-artifacts)
- [103: What happens when the source controller pod restarts?](#103-what-happens-when-the-source-controller-pod-restarts)
- [104: How does Flux cache Helm charts?](#104-how-does-flux-cache-helm-charts)
- [105: Why does Flux prefer digests over tags for OCI sources?](#105-why-does-flux-prefer-digests-over-tags-for-oci-sources)
- [106: How does the kustomize controller build manifests?](#106-how-does-the-kustomize-controller-build-manifests)
- [107: Why does the kustomize controller use server-side apply?](#107-why-does-the-kustomize-controller-use-server-side-apply)
- [108: How does Flux detect that a live object has changed?](#108-how-does-flux-detect-that-a-live-object-has-changed)
- [109: What does the helm controller use to run Helm actions?](#109-what-does-the-helm-controller-use-to-run-helm-actions)
- [110: What is a storageNamespace in HelmRelease?](#110-what-is-a-storagenamespace-in-helmrelease)
- [111: How does Flux handle CRDs that a HelmRelease installs and a Kustomization also applies?](#111-how-does-flux-handle-crds-that-a-helmrelease-installs-and-a-kustomization-also-applies)
- [112: How does the notification controller decide which events to send?](#112-how-does-the-notification-controller-decide-which-events-to-send)
- [113: How does a Receiver authenticate a webhook?](#113-how-does-a-receiver-authenticate-a-webhook)
- [114: How would you design a secure webhook path for Flux?](#114-how-would-you-design-a-secure-webhook-path-for-flux)
- [115: What is the difference between a shared and a dedicated source for many apps?](#115-what-is-the-difference-between-a-shared-and-a-dedicated-source-for-many-apps)
- [116: How do you prevent cross-namespace references from breaking tenant isolation?](#116-how-do-you-prevent-cross-namespace-references-from-breaking-tenant-isolation)
- [117: How do Flux controllers authenticate to the Kubernetes API?](#117-how-do-flux-controllers-authenticate-to-the-kubernetes-api)
- [118: What is SPIFFE and why does Flux use it?](#118-what-is-spiffe-and-why-does-flux-use-it)
- [119: What changed in Flux 2.9 for extensibility?](#119-what-changed-in-flux-29-for-extensibility)
- [120: How do you size Flux controllers for a large fleet?](#120-how-do-you-size-flux-controllers-for-a-large-fleet)
- [121: What does controller sharding do?](#121-what-does-controller-sharding-do)
- [122: How do you monitor Flux?](#122-how-do-you-monitor-flux)
- [123: What are the most useful Flux metrics for alerts?](#123-what-are-the-most-useful-flux-metrics-for-alerts)
- [124: How do you test a Flux repo before it reaches a cluster?](#124-how-do-you-test-a-flux-repo-before-it-reaches-a-cluster)
- [125: How do you promote a change from staging to production with Flux?](#125-how-do-you-promote-a-change-from-staging-to-production-with-flux)
- [126: What is a good way to handle secrets rotation in Flux?](#126-what-is-a-good-way-to-handle-secrets-rotation-in-flux)
- [127: How does Flux handle an immutable field change that fails apply?](#127-how-does-flux-handle-an-immutable-field-change-that-fails-apply)
- [128: What does spec.retryInterval interact with in an incident?](#128-what-does-specretryinterval-interact-with-in-an-incident)
- [129: How does Flux react to a deleted namespace?](#129-how-does-flux-react-to-a-deleted-namespace)
- [130: What is the kustomize.toolkit.fluxcd.io/prune annotation for?](#130-what-is-the-kustomizetoolkitfluxcdioprune-annotation-for)
- [131: How do you handle drift caused by an operator that owns fields?](#131-how-do-you-handle-drift-caused-by-an-operator-that-owns-fields)
- [132: How would you design a rollout for orders-api with Flagger and Flux?](#132-how-would-you-design-a-rollout-for-orders-api-with-flagger-and-flux)
- [133: What does a Flagger Canary need from the Deployment?](#133-what-does-a-flagger-canary-need-from-the-deployment)
- [134: How does Flagger get the metrics it uses for analysis?](#134-how-does-flagger-get-the-metrics-it-uses-for-analysis)
- [135: What is a readiness endpoint for orders-api and why does it matter?](#135-what-is-a-readiness-endpoint-for-orders-api-and-why-does-it-matter)
- [136: How do you handle a database migration in a Flux-managed rollout?](#136-how-do-you-handle-a-database-migration-in-a-flux-managed-rollout)
- [137: How do you keep Flux itself upgradeable?](#137-how-do-you-keep-flux-itself-upgradeable)
- [138: What happens to Flux when the Git host is down?](#138-what-happens-to-flux-when-the-git-host-is-down)
- [139: What is the risk of a Flux Kustomization pointing at the wrong branch?](#139-what-is-the-risk-of-a-flux-kustomization-pointing-at-the-wrong-branch)
- [140: How do you verify that a commit came from an authorized author?](#140-how-do-you-verify-that-a-commit-came-from-an-authorized-author)
- [141: How does OCI artifact signing fit into a Flux supply chain?](#141-how-does-oci-artifact-signing-fit-into-a-flux-supply-chain)
- [142: How do you scope Flux's access in a locked-down cluster?](#142-how-do-you-scope-fluxs-access-in-a-locked-down-cluster)
- [143: What is a good multi-cluster pattern with Flux?](#143-what-is-a-good-multi-cluster-pattern-with-flux)
- [144: How would you migrate from Helm CLI releases to Flux HelmRelease?](#144-how-would-you-migrate-from-helm-cli-releases-to-flux-helmrelease)
- [145: How do you move a cluster's Flux setup to a new Git repository?](#145-how-do-you-move-a-clusters-flux-setup-to-a-new-git-repository)
- [146: What is a known pitfall with GitRepository include and ignore rules?](#146-what-is-a-known-pitfall-with-gitrepository-include-and-ignore-rules)
- [147: How do you handle an incident where Flux is applying a bad change repeatedly?](#147-how-do-you-handle-an-incident-where-flux-is-applying-a-bad-change-repeatedly)
- [148: What is the trade-off between a Git source and an OCI source for production?](#148-what-is-the-trade-off-between-a-git-source-and-an-oci-source-for-production)
- [149: When would you choose Argo CD over Flux?](#149-when-would-you-choose-argo-cd-over-flux)
- [150: How would you explain your Flux design to a new team?](#150-how-would-you-explain-your-flux-design-to-a-new-team)

---

# Easy Questions (1-50)

## 1: What is Flux?

Flux is an open source GitOps toolkit for Kubernetes. It is a CNCF graduated project. You keep your desired cluster state in Git (or an OCI registry), and Flux controllers running inside the cluster pull that state and apply it. Flux 2 is a set of separate controllers, each with its own custom resources, so you install only the parts you need.

## 2: What is GitOps?

GitOps is a way of running infrastructure where Git is the single source of truth. Changes go through pull requests, and an agent in the cluster makes the live state match what is in the repository. If someone changes something by hand, the agent reverts it on the next sync. Flux is one of the main tools that implements this model.

## 3: Which controllers make up Flux 2?

The main controllers are the source controller, the kustomize controller, the helm controller, the notification controller, and the image reflector and image automation controllers. Each one owns a set of custom resources. The source controller fetches artifacts, the kustomize and helm controllers apply them, the notification controller sends events out and receives webhooks, and the image controllers watch registries and commit new image tags to Git.

## 4: What does the source controller do?

The source controller fetches content from external places and packages it as an artifact (a tarball) that other controllers can use. It handles GitRepository, OCIRepository, HelmRepository, HelmChart, Bucket and ExternalArtifact resources. It also stores each artifact on an in-cluster HTTP server, so other controllers download from the cluster and not from the origin again.

## 5: What does the kustomize controller do?

The kustomize controller reconciles Kustomization resources. It takes the artifact from a source, builds it with Kustomize (or reads plain YAML if there is no kustomization file), and applies the result to the cluster. It also prunes objects that were removed from Git, waits for health checks when asked, and reports status conditions on the Kustomization.

## 6: What does the helm controller do?

The helm controller reconciles HelmRelease resources. It gets a chart from a HelmRepository, OCIRepository or GitRepository, renders it with the values you give, and runs Helm install and upgrade actions. Its API version is helm.toolkit.fluxcd.io/v2, which is different from the v1 version of the other toolkit APIs.

## 7: What does the notification controller do?

The notification controller sends events from Flux controllers to outside systems such as Slack, Microsoft Teams or GitHub commit statuses. It uses Provider resources to describe where to send messages and Alert resources to say which events to send. It also accepts incoming webhooks through Receiver resources and then triggers a reconciliation.

## 8: What do the image reflector and image automation controllers do?

The image reflector controller scans a container registry for tags and keeps the results in ImageRepository and ImagePolicy resources. The image automation controller then edits YAML files in Git with the new tag and commits the change. Together they let Flux move an app to a newer image without a person editing the manifest by hand.

## 9: What is a GitRepository resource?

A GitRepository tells the source controller which Git repository to watch and which branch, tag or commit to use. Here is a minimal example that watches the main branch of the orders-api repository every minute.

```yaml
apiVersion: source.toolkit.fluxcd.io/v1
kind: GitRepository
metadata:
  name: orders-api
  namespace: flux-system
spec:
  interval: 1m
  url: https://github.com/example-org/orders-api
  ref:
    branch: main
```

## 10: What is a Kustomization resource in Flux?

A Kustomization (kustomize.toolkit.fluxcd.io/v1) points to a source and a path inside it, then tells the kustomize controller how often to apply that path. It is not the same as the kustomization.yaml file used by the Kustomize tool, although the two work together. The Flux object is the thing that runs the reconcile loop.

## 11: What is a HelmRelease resource?

A HelmRelease (helm.toolkit.fluxcd.io/v2) describes one Helm release that Flux should keep installed. It names the chart, the source for the chart, the values, and the install and upgrade rules. Flux runs Helm for you, so you do not run `helm install` by hand.

## 12: What is the flux CLI used for?

The flux CLI is the command line tool for Flux. You use it to bootstrap Flux into a cluster, create and inspect Flux resources, force a reconcile, suspend or resume a resource, view events and logs, and export resources as YAML. It is a convenience layer over the same custom resources you can also write by hand or apply with kubectl.

## 13: How do you check that Flux is healthy?

Run `flux check`. It verifies that the cluster meets the prerequisites and that the Flux controllers are installed and running. To see the state of every Flux object, run `flux get all -A`. Each object shows a READY column and a message that you can read when something fails.

```sh
flux check
flux get all -A
```

## 14: What does flux bootstrap do?

`flux bootstrap` installs the Flux controllers into a cluster and then commits the Flux component manifests to a Git repository. It also creates a GitRepository and a Kustomization that point back at that repo, so Flux manages itself from Git. This is the usual way to start a new cluster.

## 15: How do you bootstrap Flux with GitHub?

Export a personal access token, then run `flux bootstrap github` with the owner, repository, branch and path. The path is the folder in the repo where Flux writes its own manifests. The example below is for a personal account.

```sh
export GITHUB_TOKEN=<your-token>

flux bootstrap github \
  --token-auth \
  --owner=my-github-username \
  --repository=fleet-infra \
  --branch=main \
  --path=clusters/prod \
  --personal
```

## 16: What is the flux-system namespace?

The flux-system namespace is where the default Flux controllers and their resources live. The bootstrap command uses it by default. Most examples in the Flux docs create a GitRepository and a Kustomization named flux-system inside it. You can change the namespace, but the default is what most tooling expects.

## 17: What does the interval field mean?

The interval field sets how often a controller checks for changes. On a GitRepository, Flux checks the remote branch at that interval and fetches new commits. On a Kustomization, it re-applies the path at that interval, which also corrects drift. The interval is not a timeout. Flux also reacts sooner to a webhook if you set up a Receiver.

## 18: What does prune: true do on a Kustomization?

When `prune` is true, Flux deletes cluster objects that it previously applied but that are no longer in the source. Flux tracks what it owns with labels, so it only removes objects from its own inventory. Without prune, a file removed from Git leaves its objects running in the cluster.

## 19: What is the path field on a Kustomization?

The path field selects a folder inside the artifact from the source. For example, `path: ./apps/orders-api` tells the kustomize controller to build only that folder. Paths must start with `./`. You can point several Kustomizations at different folders of the same GitRepository to split a repo into parts.

## 20: How do you force a reconcile right away?

Use `flux reconcile`. To fetch the latest Git commit and then apply it, run the source reconcile first, then the Kustomization reconcile. The `--with-source` flag does both steps in one command.

```sh
flux reconcile source git flux-system
flux reconcile kustomization flux-system --with-source
```

## 21: How do you suspend and resume reconciliation?

Use `flux suspend` and `flux resume`. Suspending sets `spec.suspend` to true on the resource, so Flux stops applying changes to it. This is useful during an incident when you need to change the cluster by hand without Flux reverting you.

```sh
flux suspend kustomization orders-api
flux resume kustomization orders-api
```

## 22: How is flux get different from kubectl get for Flux objects?

`kubectl get` shows the raw object, including its spec and status conditions. `flux get` shows a short summary with the revision, the READY state and the last message, and it works across resource types with one command. Both read the same data. Use kubectl when you need the full YAML, and flux when you want a quick status view.

## 23: What is an OCIRepository?

An OCIRepository (source.toolkit.fluxcd.io/v1) makes the source controller pull an artifact from an OCI registry, such as GHCR or ECR, instead of Git. This is useful when your manifests are packaged and published like container images. It can track a tag, a semver range or a digest.

## 24: What is a HelmRepository?

A HelmRepository is a source for Helm charts. It points to a classic Helm repo over HTTP or an OCI registry that hosts charts. HelmRelease resources reference it through a chart spec, and the source controller keeps the chart index up to date at the interval you set.

## 25: What is a Bucket source?

A Bucket source (source.toolkit.fluxcd.io/v1) fetches files from an S3-compatible object store, such as AWS S3, Google Cloud Storage or Azure Blob Storage. It works like a GitRepository, but the content comes from a bucket instead of a Git repo. It is less common than Git or OCI, but it fits teams that already publish manifests to storage.

## 26: What is a Receiver?

A Receiver is a notification controller resource that exposes a webhook endpoint. When a provider such as GitHub or Docker Hub sends a request to that endpoint, Flux runs a reconcile on the resources you listed. This removes the wait for the next interval, so changes deploy within seconds of a push.

## 27: What is a Provider in the notification controller?

A Provider describes an outbound destination, such as Slack, Microsoft Teams, a generic webhook or GitHub. It holds the type, the channel or address, and a reference to a Secret with any token or webhook URL. Alerts then point at a Provider by name.

## 28: What is an Alert?

An Alert selects which events to send and where to send them. It has a providerRef that names a Provider, an eventSeverity (info or error) and a list of eventSources, such as all Kustomizations in flux-system. Without an Alert, a Provider does nothing.

## 29: What is the targetNamespace field?

The targetNamespace field on a Kustomization or HelmRelease puts every object it applies into that namespace. It overrides the namespace set in the manifests. It is a simple way to deploy one app folder into several namespaces by creating one Kustomization for each.

## 30: How do you create a GitRepository from the CLI?

Run `flux create source git` with a name, the URL, the branch and the interval. The command writes the resource to the cluster, and you can add `--export` to print the YAML instead so you can commit it to Git.

```sh
flux create source git orders-api \
  --url=https://github.com/example-org/orders-api \
  --branch=main \
  --interval=1m
```

## 31: What is a deploy key and when does Flux use one?

A deploy key is an SSH key that has read access to a single Git repository. When you bootstrap with SSH, Flux generates a deploy key and stores its private half in a Secret named flux-system. Flux uses it to clone private repositories. You add the public half to the repository settings.

## 32: What does the ref field on a GitRepository do?

The ref field picks what to check out. You can set `branch`, `tag`, `semver` (a version range over tags), `commit` (a full SHA) or `name` (a Git ref name). If you set nothing, Flux uses the default branch. Only one of the selectors is used at a time.

## 33: What do flux logs show?

`flux logs` prints the logs from the Flux controller pods. Use `--level` to filter by severity and `--kind` or `--name` to show only messages about one resource. It is a quick way to see errors without running kubectl against each controller pod.

```sh
flux logs --level=error --all-namespaces
```

## 34: What is the difference between reconciling and applying?

Reconciling is the whole loop: Flux compares the desired state from the source with the live state, then fixes any difference. Applying is one step inside that loop, where the controller sends the manifests to the Kubernetes API server. A reconcile can finish with no apply when nothing has changed.

## 35: What is drift detection?

Drift is a change to a live object that does not match what Git says. On a Kustomization, the next reconcile re-applies the manifests and reverts the drift. HelmRelease has a separate driftDetection setting that compares the live Helm objects with the release manifest, and it can warn or correct the drift depending on its mode.

## 36: What does flux diff kustomization do?

`flux diff kustomization` shows what would change in the cluster if you applied the local path now. It is a dry run that prints a diff between the live objects and the objects the build would produce. Use it in pull requests or before you suspend and edit something by hand.

```sh
flux diff kustomization orders-api --path ./apps/orders-api
```

## 37: What does flux build kustomization do?

`flux build kustomization` runs the same build step that the kustomize controller runs and prints the final YAML. It lets you check a local folder without a cluster. This helps you spot a broken patch or a missing variable before you push to Git.

## 38: What does flux events show?

`flux events` lists Kubernetes events for Flux objects, sorted by time. Use `--for` to filter to one object, for example `--for Kustomization/orders-api`. It shows reconcile successes and failures, which is often the fastest way to see why an object is stuck.

## 39: What is dependsOn on a Kustomization?

dependsOn lists other Kustomizations or HelmReleases that must be Ready before this one reconciles. This orders the rollout, for example applying CRDs before the apps that use them. Flux waits for each dependency to report Ready, so the dependency needs health checks or wait to be useful.

## 40: What does the Ready condition mean in Flux?

Each Flux object reports a Ready condition in its status. When it is True, the last reconcile succeeded and the object matches its desired state. When it is False, the message usually names the step that failed, such as a fetch error or a failed apply. Tools like `flux get` read this condition.

## 41: What is status.lastAppliedRevision?

It is a field in a Kustomization's status that records the Git commit or artifact revision that was last applied successfully. Compare it with `status.lastAttemptedRevision` to see whether a newer revision failed. It helps you confirm which commit is live.

## 42: What does flux export do?

`flux export` prints Flux resources as YAML. You can export one object or everything in a namespace. It is useful for moving resources between clusters or for capturing the current state before a migration. The output has no status, so it can be applied as desired state.

```sh
flux export source git --all > sources.yaml
```

## 43: How do you uninstall Flux?

Run `flux uninstall`. It removes the Flux controllers and CRDs from the cluster. By default it also removes the flux-system namespace. Pass `--keep-namespace` to keep it. Your app objects stay in the cluster after Flux stops managing them, so decide first whether you want to delete them. Check the command help for the exact behavior of your Flux version.

## 44: Which API version should a Kustomization use?

Use `kustomize.toolkit.fluxcd.io/v1`. The Flux 2.x line uses v1 for this API. The apiVersion goes at the top of the YAML, and the kind is `Kustomization`. Do not confuse it with the kustomization.yaml file used by the Kustomize tool, which has a different apiVersion.

## 45: What is a HelmChart resource?

A HelmChart is an object the source controller creates when a HelmRelease points at a chart in a Git repository or at a HelmRepository. It holds the packaged chart version that the helm controller uses. You do not usually write one yourself, but you can see it with `flux get sources chart`.

## 46: How does a HelmRelease get its chart?

A HelmRelease uses a chart spec with a chart name, a version and a sourceRef. The sourceRef names a HelmRepository, GitRepository or OCIRepository. The source controller fetches the chart, and the helm controller installs it. You can also pin an exact version to avoid surprise upgrades.

## 47: What is an OCI artifact in Flux?

An OCI artifact is a folder of files stored in a container registry as an OCI image. Flux can push one with `flux push artifact` and pull it with an OCIRepository. Teams use this to publish manifests once and let many clusters consume them by tag or digest.

## 48: How do you push manifests as an OCI artifact?

Run `flux push artifact` with a registry URL, the folder to push and the source and revision metadata. Then run `flux tag artifact` to add a tag such as `stable`. The example below pushes the local manifests with the current Git branch and commit as metadata.

```sh
flux push artifact oci://ghcr.io/example-org/orders-api-manifests:1.4.0 \
  --path=./manifests \
  --source="$(git config --get remote.origin.url)" \
  --revision="$(git branch --show-current)@sha1:$(git rev-parse HEAD)"
```

## 49: What apiVersion does a GitRepository use?

It uses `source.toolkit.fluxcd.io/v1`. The other source kinds, OCIRepository, HelmRepository, HelmChart and Bucket, use the same group and version. Using the wrong apiVersion is a common cause of "no matches for kind" errors after an upgrade.

## 50: How is Flux different from Argo CD at a high level?

Both are GitOps tools that sync Git to a cluster. Flux is a set of controllers managed with custom resources and the flux CLI, and it has no web UI in the core install. Argo CD is one app with a web UI and an application model. Pick either based on how your team likes to work. The Argo CD and GitOps file has the longer comparison.

# Moderate Questions (51-100)

## 51: How do you structure a fleet repo for several clusters?

A common layout keeps a `clusters/<name>` folder per cluster, where each folder holds the Flux Kustomizations that point at shared folders such as `apps/` and `infrastructure/`. Shared bases are written once, and each cluster adds only the overlays it needs. The bootstrap path decides where Flux looks first, so each cluster gets its own entry point.

## 52: What is the usual order of folders in a Flux repo?

Teams often split infrastructure from apps. The infrastructure Kustomization (CRDs, ingress, cert-manager) runs first, and the apps Kustomization depends on it through dependsOn. This keeps a controller's CRDs from being missing when an app that uses them is applied.

## 53: How do you make one Kustomization wait for another?

Add `dependsOn` to the dependent Kustomization and list the other Kustomization by name, plus its namespace if it differs. Flux waits until the dependency reports Ready before it applies. Set `wait: true` or health checks on the dependency so that Ready means the workloads are up, not just applied.

```yaml
apiVersion: kustomize.toolkit.fluxcd.io/v1
kind: Kustomization
metadata:
  name: orders-api
  namespace: flux-system
spec:
  interval: 10m
  path: ./apps/orders-api
  prune: true
  sourceRef:
    kind: GitRepository
    name: orders-api
  dependsOn:
    - name: infrastructure
```

## 54: How do health checks work on a Kustomization?

The `healthChecks` field lists objects, such as a Deployment, that Flux should watch after applying. The Kustomization stays not Ready until those objects are Ready. The `timeout` field sets how long to wait. With `wait: true`, Flux waits for every object it applied, not only the listed ones.

```yaml
spec:
  timeout: 3m
  healthChecks:
    - apiVersion: apps/v1
      kind: Deployment
      name: orders-api
      namespace: orders
```

## 55: How do you pass a variable into manifests with postBuild?

Use `postBuild.substitute` for inline values or `postBuild.substituteFrom` to read from a ConfigMap or Secret. The manifests use `${VAR_NAME}` placeholders. Flux replaces them after the Kustomize build. Only use this for simple values, because it works on raw text and can break YAML if the value contains special characters.

```yaml
spec:
  postBuild:
    substitute:
      CLUSTER_NAME: prod-eu
    substituteFrom:
      - kind: ConfigMap
        name: cluster-vars
```

## 56: How do you keep a secret value out of Git with Flux?

Use SOPS or Sealed Secrets, and give the kustomize controller the decryption key through `decryption` on the Kustomization. For SOPS, set `decryption.provider: sops` and a `secretRef` that holds the age or KMS key. Flux decrypts the file at apply time, so only the encrypted file is in Git.

```yaml
spec:
  decryption:
    provider: sops
    secretRef:
      name: sops-age
```

## 57: What does the serviceAccountName field do on a Kustomization?

It makes the kustomize controller impersonate a ServiceAccount in the cluster when it applies objects. This limits what the reconcile can change. Without it, the controller uses its own cluster-wide permissions. Teams use it in multi-tenant clusters so one team's Kustomization cannot change another team's namespace.

## 58: How do multi-tenancy and impersonation work in Flux?

Each tenant gets a namespace, a ServiceAccount with a Role, and their own GitRepository and Kustomization in that namespace. Flux runs the reconcile as the ServiceAccount, so Kubernetes RBAC limits the tenant. Cross-namespace references are the main thing to lock down, because a tenant can point at a source it should not use.

## 59: What is the default behavior when a Kustomization build fails?

The Kustomization shows Ready False with the build error in its message. Flux keeps the last applied state in the cluster, so a broken commit does not delete running workloads. The controller retries at `retryInterval` and then at `interval`. Fix the commit, push, and the next reconcile applies it.

## 60: What do retryInterval and timeout control?

`retryInterval` is the wait between reconciles after a failure. It is shorter than `interval` so Flux recovers faster. `timeout` limits how long one reconcile can run, including waiting for health checks. If the timeout is reached, the reconcile is marked as failed.

## 61: How do you pin a GitRepository to a semver range?

Set `ref.semver` to a range such as `>=1.2.0 <2.0.0`. Flux checks the tags in the repo and picks the highest tag that matches. This is useful for release-based deployments where the tag is the version. Use `ref.semver` with tags that follow semver, or the range matches nothing.

```yaml
spec:
  ref:
    semver: ">=1.2.0 <2.0.0"
```

## 62: What is the difference between a GitRepository tag and a branch ref?

A branch ref tracks the newest commit on that branch, so every push deploys. A tag ref tracks a fixed label, and Flux only changes when someone moves or adds a tag. Tags suit production because the deploy is an explicit act. Branches suit development clusters where a fast feedback loop matters more.

## 63: How do you use ImageRepository and ImagePolicy?

An ImageRepository points at the image name in a registry and sets how often to scan it. An ImagePolicy takes the tags from that repository and picks one, for example the highest semver in a range. The policy reports the latest selected tag in its status, and automation reads it from there.

```yaml
apiVersion: image.toolkit.fluxcd.io/v1
kind: ImageRepository
metadata:
  name: orders-api
  namespace: flux-system
spec:
  image: ghcr.io/example-org/orders-api
  interval: 5m
---
apiVersion: image.toolkit.fluxcd.io/v1
kind: ImagePolicy
metadata:
  name: orders-api
  namespace: flux-system
spec:
  imageRepositoryRef:
    name: orders-api
  policy:
    semver:
      range: ">=1.0.0"
```

## 64: How does ImageUpdateAutomation find the line to change?

It uses setter markers. You add a comment with a JSON value that names the ImagePolicy, such as `# {"$imagepolicy": "flux-system:orders-api"}`, on the line that holds the image tag. The automation edits that line and commits the change to Git. The marker must sit on the same line as the value it changes.

```yaml
spec:
  containers:
    - name: orders-api
      image: ghcr.io/example-org/orders-api:1.4.0 # {"$imagepolicy": "flux-system:orders-api"}
```

## 65: What does an ImageUpdateAutomation resource need?

It needs a sourceRef to a GitRepository it can write to, a git section with the checkout ref and the commit author, a push target, and an update section with the path to scan and the strategy. The strategy `Setters` is the only one used for this. Flux then commits as the author you named.

## 66: How do you give Flux write access to a Git repo for image automation?

Create a Git credential with write rights, usually a deploy key with write access or a token, and reference it from the GitRepository through `secretRef`. Without write access, the automation fails on push. Many teams use a separate bot account, so the commits are easy to find in the history.

## 67: What is a Provider with a secret in the notification controller?

A Provider that needs a token or webhook URL reads it from a Secret through `secretRef`. The Secret must be in the same namespace as the Provider and must have the key the type expects, such as `address` for a webhook. Keeping the URL in a Secret avoids putting it in Git.

## 68: How do you send Flux events to Slack?

Create a Provider with `type: slack`, the `channel` and a `secretRef` that holds the token. Then create an Alert that names the Provider in `providerRef` and lists the Kustomizations or HelmReleases in `eventSources`. Set `eventSeverity: error` to get only failures.

```yaml
apiVersion: notification.toolkit.fluxcd.io/v1
kind: Provider
metadata:
  name: slack
  namespace: flux-system
spec:
  type: slack
  channel: deployments
  secretRef:
    name: slack-token
---
apiVersion: notification.toolkit.fluxcd.io/v1
kind: Alert
metadata:
  name: orders-api-errors
  namespace: flux-system
spec:
  providerRef:
    name: slack
  eventSeverity: error
  eventSources:
    - kind: Kustomization
      name: orders-api
```

## 69: How do you set up a GitHub webhook receiver?

Create a Receiver with `type: github`, the `events` to accept, a `secretRef` holding the shared token, and `resources` that name the objects to reconcile. Flux gives the receiver a generated URL in its status. You add that URL and the token to the GitHub webhook settings, so a push triggers an immediate sync.

## 70: How does the Receiver know which objects to reconcile?

Its `resources` list names the GitRepository, OCIRepository or Kustomization objects to reconcile when the webhook fires. The receiver checks the payload and the shared token first. If the token does not match, it refuses the request, so a random caller cannot trigger syncs.

## 71: How do you use a GitRepository with a private repo over HTTPS?

Create a Secret with `username` and `password` (a token) and reference it from the GitRepository's `secretRef`. For GitHub Apps, Flux also supports app credentials in the Secret. Use a fine-grained token with read access to the repo only, and rotate it on a schedule.

## 72: How do you use HelmRelease values from another source?

Use `valuesFrom` to read values from a ConfigMap or Secret. Each entry names the kind, the name and the key. The values are merged in order, and later entries win. Use `optional: true` for a source that may not exist.

```yaml
spec:
  valuesFrom:
    - kind: ConfigMap
      name: orders-api-defaults
      valuesKey: values.yaml
    - kind: Secret
      name: orders-api-secrets
      valuesKey: values.yaml
      optional: true
```

## 73: What are install and upgrade remediation in HelmRelease?

Remediation tells the helm controller what to do when an install or upgrade fails. `install.remediation.retries` sets how many times it retries the install. `upgrade.remediation.retries` sets the upgrade retry count, and `upgrade.remediation.strategy` can be `rollback` or `uninstall`. Flux records the remediation count in the status, so you can see how many retries happened.

## 74: How does HelmRelease rollback work?

With `upgrade.remediation.strategy: rollback`, a failed upgrade rolls back to the last good Helm release. `rollback.cleanupOnFail` and `rollback.recreate` set extra behavior. The helm controller tracks the last successful release revision, so the rollback target is always a known good version.

## 75: How do you run Helm tests from a HelmRelease?

Set `test.enable: true` in the HelmRelease. After install or upgrade, the helm controller runs the chart's test hooks. If a test fails, the release is marked as failed and remediation rules apply. This is a way to catch a broken chart before traffic reaches it.

## 76: What is the chart reconcileStrategy in HelmRelease?

It controls when the helm controller considers a new chart. `ChartVersion` (the default) reacts when the chart version changes. `Revision` reacts when the source revision changes, which suits charts stored in a Git repo where the version number may stay the same.

## 77: How do you update a chart version through Git?

Change the `version` field in the chart spec, commit, and push. Flux reads the new version and runs a Helm upgrade. If you use a version range, the helm controller picks the newest matching chart. Pinning a version gives you a reviewed, exact upgrade.

## 78: How does HelmRelease drift detection work?

With `driftDetection.mode` set to `enabled`, the helm controller compares the live objects with the rendered release and corrects differences. With `warn`, it reports drift in the status and events but does not change anything. `disabled` turns it off. You can ignore specific fields with `driftDetection.ignore`.

## 79: Why does a HelmRelease install fail with a CRD error?

Helm installs CRDs from a chart's `crds` folder, but Helm does not upgrade or delete them by default. If a chart needs CRDs from a separate chart, install that chart first with `dependsOn` on the HelmRelease. Check the chart's `install.crds` and `upgrade.crds` settings to match how the chart handles CRDs.

## 80: What is a HelmRelease targetNamespace and releaseName?

`targetNamespace` sets the namespace where the chart's objects go. `releaseName` sets the Helm release name, which defaults to the HelmRelease name. Changing the release name on an existing release creates a new release, so set it once and keep it.

## 81: How does a HelmRelease handle a kubeconfig for another cluster?

Set `kubeConfig.secretRef` to a Secret that holds a kubeconfig for the remote cluster. The helm controller then installs the release on that cluster. This is one way to manage several clusters from one management cluster, but the cluster credential must be kept in a Secret and rotated.

## 82: How does Flux handle an OCIRepository with a semver ref?

Set `ref.semver` on the OCIRepository. Flux lists the tags in the registry, picks the highest tag in the range, and fetches that artifact. You can also set `ref.tag` for a fixed tag or `ref.digest` for an immutable image digest. The digest is the safest option for production.

## 83: How do you authenticate an OCIRepository to a cloud registry?

Set `provider` to `aws`, `azure` or `gcp` to use the workload identity of the cluster, or use `generic` with a Secret that holds the registry credentials. Using the provider option avoids storing long-lived keys. Check the source docs for the exact setup of your cloud, since it depends on IAM or workload identity.

## 84: How do you verify an OCI artifact signature?

Set `verify.provider: cosign` on the OCIRepository. Add a `secretRef` that holds the public key, or use keyless verification with the matching identity settings. Flux refuses to apply an artifact that fails verification, so unsigned or tampered artifacts stop at the source step.

## 85: What is ExternalArtifact used for?

An ExternalArtifact lets another tool, not Flux's built-in sources, produce an artifact that Flux can consume. A Kustomization or HelmRelease can point at it with a sourceRef. This lets Flux integrate with custom producers while keeping one reconcile model.

## 86: How do you split a monorepo into separate Flux Kustomizations?

Create one Kustomization for each app folder, all pointing at the same GitRepository. Each one sets its own `path`, `interval` and `dependsOn`. A change to one folder still re-applies only that Kustomization's objects. This keeps the blast radius of a bad commit small.

## 87: How does Flux know which objects it owns?

The kustomize controller adds labels and annotations to each object it applies, including `kustomize.toolkit.fluxcd.io/name` and `kustomize.toolkit.fluxcd.io/namespace`. The controller uses them to find objects to prune. If you move an object to another Kustomization, the labels must change too, or prune will delete it.

## 88: What is a common reason a Kustomization never becomes Ready?

It usually waits on a dependency or on a health check that never becomes Ready. Run `flux get kustomizations` to see the chain, then `kubectl describe` on the failing workload. A missing image pull secret or a crash loop often keeps the health check from passing.

## 89: How do you debug a HelmRelease that shows Failed?

Run `flux get helmreleases -A` to read the message, then `flux events --for HelmRelease/<name>`. If Helm itself failed, check the release history with `helm history` against the same namespace. Remediation settings can hide the first failure, so read the events from the start.

## 90: Why does a Flux resource show a stale revision?

The source controller may not have fetched the latest commit yet, or the Git host may be blocking the fetch. Check the source status and the interval, then run `flux reconcile source git <name>` to fetch right away. A webhook that does not fire is another common cause.

## 91: What does flux reconcile with-source do on a HelmRelease?

It fetches the chart source and then reconciles the HelmRelease. This is useful after a new chart version is pushed to a HelmRepository, because it skips waiting for the source interval. It does not force an upgrade if the chart version is unchanged.

## 92: How do you pause one app during a freeze without touching others?

Suspend only that object with `flux suspend kustomization` or `flux suspend helmrelease`. Other Kustomizations keep reconciling. A suspended object keeps its last applied state and stops reacting to new commits. Resume it when the freeze ends.

## 93: What is the difference between suspend and deleting a Kustomization with prune off?

Suspend keeps the Kustomization object and stops reconciling. Deleting it with prune off removes Flux's tracking but leaves the objects it applied running. Suspend is the safer choice for a pause, because the Kustomization still records what it manages.

## 94: How do you handle a bad commit that breaks production?

Revert the commit in Git and push. Flux applies the revert on the next reconcile, or you can run `flux reconcile` to speed it up. For an urgent fix, suspend the Kustomization first so Flux does not keep reverting your manual change while you work on it.

## 95: Can Flux roll back a Kustomization automatically?

The kustomize controller does not roll back on its own. It applies the newest revision and reports failures. For automatic rollback, use a HelmRelease with the rollback strategy, or use Flagger for progressive delivery that shifts traffic back when metrics fail.

## 96: How do you use a Flux Kustomization with plain YAML and no kustomization file?

If the path has no kustomization.yaml, the kustomize controller applies every YAML file in that folder. This works for small apps. For anything with overlays, patches or generated objects, add a kustomization.yaml so the build is explicit and testable with `flux build kustomization`.

## 97: What is a common pitfall with the interval on a Kustomization and a GitRepository?

Setting the Kustomization interval shorter than the GitRepository interval does not speed up delivery, because the Kustomization only sees the artifact the source has already fetched. Set both to values that match how fast you want changes to land, or use a Receiver.

## 98: How do you limit reconcile load in a big cluster?

Use longer intervals for stable parts of the repo, use webhooks instead of short polling, and split the repo into many Kustomizations so each one is small. Also watch the controller resource limits and the controller concurrency settings, which you set as arguments on the controller deployment.

## 99: How does Flux interact with Kubernetes Server-Side Apply?

Flux uses server-side apply to apply objects, which gives each field a clear owner and handles merges well. Fields owned by another manager, such as an HPA that sets replicas, stay with that manager. The `force` field on a Kustomization is different: it makes Flux recreate objects when an immutable field changes, such as a Job's template. Use it with care, because recreating an object causes downtime.

## 100: How does Flux compare to Argo CD for multi-cluster setups?

Flux usually runs an agent in each cluster, and each agent reads its own folder of the fleet repo. Argo CD often runs in one hub cluster and pushes to many clusters from a single UI. Both work. Flux suits teams who want each cluster to manage itself, and Argo CD suits teams who want one central view.

# Advanced Questions (101-150)

## 101: How do the Flux controllers talk to each other?

Each controller watches its own custom resources through the Kubernetes API. The source controller publishes artifacts to an in-cluster HTTP server, and the kustomize and helm controllers download from that server by URL. They do not call each other directly. This keeps each controller small and lets you scale or restart one without touching the others.

## 102: How does the source controller store artifacts?

It writes each fetched revision as a tarball to its local storage, usually a persistent volume or an emptyDir. The status of the source object records the artifact URL, its digest and its revision. Because artifacts are content-addressed by digest, a consumer can tell whether it already has the bytes it needs.

## 103: What happens when the source controller pod restarts?

Its artifact storage may be lost if it used an emptyDir. The controller then refetches the latest revision from the origin on the next reconcile. Consumers that already applied the old revision keep running, so workloads are not affected. A persistent volume avoids the extra fetch.

## 104: How does Flux cache Helm charts?

The source controller keeps the chart index and downloaded charts as artifacts. The helm controller uses those artifacts instead of calling the chart repository on every reconcile. A HelmChart object only changes when the chart version or the source revision changes, so repeated reconciles do not download the chart again.

## 105: Why does Flux prefer digests over tags for OCI sources?

A tag can be moved to a different image or artifact after you approved it. A digest is the hash of the content, so it cannot change under you. For production, pin `ref.digest`, and use a tag only where you accept that the target can change. Automation that updates the digest should go through a reviewed commit.

## 106: How does the kustomize controller build manifests?

It runs the Kustomize build library on the artifact path. It supports generators, patches, components and the image transformer. After the build it applies the output with server-side apply. The build runs in the controller, so you can reproduce it locally with `flux build kustomization`.

## 107: Why does the kustomize controller use server-side apply?

Server-side apply records a field manager for each field. Two tools that set different fields can coexist, and conflicts are reported rather than silently overwritten. It also lets Kubernetes merge lists by key, so patches behave predictably. Flux uses the field manager name `kustomize-controller`.

## 108: How does Flux detect that a live object has changed?

On each reconcile, the controller reads the live object and compares it with the rendered desired state. It applies only when the desired state differs from the live state. Flux uses server-side apply dry runs to compute the diff, which hides differences that Kubernetes defaults would fill anyway.

## 109: What does the helm controller use to run Helm actions?

It links the Helm SDK into the controller and runs install, upgrade, test and rollback actions in process. There is no Helm binary call. Release state is stored as Secrets in the target namespace, the same as the Helm CLI does, so `helm list` can still see the releases.

## 110: What is a storageNamespace in HelmRelease?

It sets the namespace where Helm stores its release Secrets. It defaults to the target namespace. Changing it on an existing release makes Helm look in a different place for history, so treat it as a setup decision and keep it stable for the life of the release.

## 111: How does Flux handle CRDs that a HelmRelease installs and a Kustomization also applies?

Two owners on one CRD cause churn. The usual fix is to move the CRDs into one Kustomization that runs first, then use dependsOn from the apps. Flux does not merge owners of the same object, so the last applier wins on each reconcile. Keep one owner per object.

## 112: How does the notification controller decide which events to send?

Each Alert selects events by the involved object's kind and name and by severity. The controller watches the events that Flux controllers emit and matches them against each Alert. Only matched events are sent to the Provider.

## 113: How does a Receiver authenticate a webhook?

The receiver checks a token in the request, usually an HMAC signature for GitHub or a token header for generic webhooks. The token lives in the Secret named by `secretRef`. A request with a missing or wrong signature is rejected before any reconcile runs, so the endpoint is safe to expose on the internet.

## 114: How would you design a secure webhook path for Flux?

Expose only the receiver service, through an ingress with TLS, and not the controller. Use a long random token in a Secret, rotate it, and restrict the resources list to the objects that really need fast sync. Add network policies so only the ingress can reach the receiver pod.

## 115: What is the difference between a shared and a dedicated source for many apps?

A shared GitRepository is fetched once and many Kustomizations read it, which saves API calls to the Git host. A dedicated source gives an app its own credentials and interval. Use shared sources for trusted apps in one team. Use dedicated sources when apps need separate access rights.

## 116: How do you prevent cross-namespace references from breaking tenant isolation?

Flux lets a Kustomization reference a source in another namespace unless you turn that off. The kustomize and helm controllers accept a `--no-cross-namespace-refs` flag that blocks these references, so each tenant can only use sources in its own namespace. Enable that flag in multi-tenant clusters, and test it with a tenant that tries a foreign source.

## 117: How do Flux controllers authenticate to the Kubernetes API?

They run as their own ServiceAccounts in flux-system, bound to cluster roles that the bootstrap installs. For tenants, a Kustomization or HelmRelease with serviceAccountName makes the controller impersonate that account. The Kubernetes API then checks RBAC for that account, so the controller cannot grant itself more rights than the tenant has.

## 118: What is SPIFFE and why does Flux use it?

SPIFFE gives each workload a verifiable identity in the form of a certificate. Flux 2.10 added SPIFFE-based mutual TLS between its controllers, so one controller can check that another is the real Flux component. This protects the internal artifact and API paths on clusters where pods share a network.

## 119: What changed in Flux 2.9 for extensibility?

Flux 2.9 added a plugin system for the flux CLI, so teams can add commands through plugins. `flux plugin install` pulls the latest version of a plugin by default, and you can pin a version. It also improved server-side apply and secret decryption. Pin plugin versions in CI so a new release does not change your pipeline.

## 120: How do you size Flux controllers for a large fleet?

Watch the reconcile duration and queue metrics from each controller, then raise CPU and memory limits based on what you see. Use longer intervals for stable parts of the repo, and split big Kustomizations. Shard the work across several controller instances if one cannot keep up. Measure before you change anything.

## 121: What does controller sharding do?

Sharding runs more than one instance of a controller, and each instance handles the objects that carry its shard key label. This spreads reconcile work across replicas. Use it only when a single controller is the bottleneck, because it adds operational overhead and more places to look when something stops.

## 122: How do you monitor Flux?

Flux exposes Prometheus metrics on each controller, including reconcile duration, reconcile counts and object readiness. Build alerts on objects that stay not Ready for a long time, and on the duration of reconciles. The Flux Grafana dashboards and the object status conditions together show whether the loop is healthy.

## 123: What are the most useful Flux metrics for alerts?

Alert on `gotk_reconcile_condition` with Ready set to false for longer than your normal reconcile window, and on rising reconcile durations. Source fetch failures also deserve an alert, because a broken Git credential stops every downstream Kustomization. Keep the alert list short so each one means something.

## 124: How do you test a Flux repo before it reaches a cluster?

Run `flux build kustomization` for each path in CI, then validate the output with kubeconform or a policy engine. Use `flux diff kustomization` against a staging cluster for a real comparison. Keep one pull request per change, so a failing check points at one commit.

## 125: How do you promote a change from staging to production with Flux?

Use one folder per environment or a tag per release. Promotion means a pull request that changes the production path or pins the production tag. Some teams use image automation for staging and manual review for production, so staging moves on its own and production moves only on a merged change.

## 126: What is a good way to handle secrets rotation in Flux?

Rotate the secret in the cloud or the secret store, then update the SOPS or Sealed Secrets file in Git. For tokens used by sources, update the Secret and let the next reconcile pick it up. Flux caches credentials, so a rotation can take one reconcile to apply. Check the source status after each change.

## 127: How does Flux handle an immutable field change that fails apply?

Kubernetes rejects the update when an immutable field changes, and the Kustomization reports the error. You can set `force: true` on the Kustomization so Flux recreates the object. Because this deletes and creates the object, it causes downtime for that resource, so plan the change and use a maintenance window.

## 128: What does spec.retryInterval interact with in an incident?

During an outage, a short retryInterval means Flux retries often and may load the Git host or the API server. A longer retry gives systems time to recover. Pick a value that is short enough to catch a fix quickly but long enough not to hammer a failing upstream.

## 129: How does Flux react to a deleted namespace?

If Flux manages the namespace in a Kustomization, deleting it causes the next reconcile to recreate it and its objects, if the manifests still exist in Git. If the namespace is removed from Git with prune on, Flux deletes it, which deletes everything inside. To guard a critical namespace, add the `kustomize.toolkit.fluxcd.io/prune: disabled` annotation to it (see the next question).

## 130: What is the kustomize.toolkit.fluxcd.io/prune annotation for?

Setting the annotation `kustomize.toolkit.fluxcd.io/prune: disabled` on an object keeps it from being pruned, even when the Kustomization has prune enabled. This protects objects like persistent volume claims or namespaces that hold data. Use it on the object itself, not on the Kustomization.

## 131: How do you handle drift caused by an operator that owns fields?

Some operators change fields on resources they own, such as an HPA changing replicas or a cloud controller adding annotations. Flux may fight with them on each reconcile. The fix is to remove that field from the Git manifest, let the operator own it, or ignore the field with the drift settings where the tool supports it.

## 132: How would you design a rollout for orders-api with Flagger and Flux?

Keep the Deployment in Git and let Flux apply it. Create a Flagger Canary (flagger.app/v1beta1) that targets the Deployment and defines analysis steps, metric thresholds and a step weight. Flagger shifts traffic in steps and rolls back when metrics fail. Flux handles the desired state, and Flagger handles the progressive part.

## 133: What does a Flagger Canary need from the Deployment?

It needs a targetRef to the Deployment and a service port. Flagger creates primary and canary Deployments and Services, and a traffic router such as Istio, Linkerd or Gateway API routes the requests. The app's readiness probe matters, because Flagger uses it to decide whether a new version is healthy.

## 134: How does Flagger get the metrics it uses for analysis?

Flagger reads built-in metrics such as request success rate and request duration from the mesh or ingress telemetry, usually Prometheus. You can also define a MetricTemplate that runs a custom query. Each metric has a threshold, and a failure counts against the analysis threshold before Flagger rolls back.

## 135: What is a readiness endpoint for orders-api and why does it matter?

A Node.js service should expose a `/healthz` or `/readyz` route that returns 200 only when the app can serve traffic, for example after the database connection is ready. Flux health checks and Flagger both depend on the readiness probe, so a route that always returns 200 makes a broken release look healthy.

```js
const express = require("express");

const app = express();
let dbReady = false;

app.get("/readyz", (req, res) => {
  if (!dbReady) return res.status(503).json({ status: "starting" });
  res.json({ status: "ready" });
});

module.exports = {
  app,
  setDbReady: (value) => {
    dbReady = value;
  },
};
```

## 136: How do you handle a database migration in a Flux-managed rollout?

Run migrations as a Job that is part of the Kustomization, and order the app after it with dependsOn or with a Helm hook for HelmReleases. Keep migrations backward compatible so the old and new versions both work during the rollout. Flux will not roll back a schema change, so plan the rollback path before the migration runs.

## 137: How do you keep Flux itself upgradeable?

Flux upgrades in place: you update the flux-system manifests in Git, and the bootstrap components reconcile themselves. Pin the Flux version in the repo, read the release notes for breaking changes, and test the upgrade on a non-production cluster first. Some releases change CRD versions, so check the migration notes each time.

## 138: What happens to Flux when the Git host is down?

Sources keep their last artifact, so Kustomizations keep applying the last fetched revision. New commits wait until the Git host returns. This is a good property, because a Git outage does not remove workloads. It does mean changes stall, so alert on source failures.

## 139: What is the risk of a Flux Kustomization pointing at the wrong branch?

Flux will apply whatever that branch contains. A typo that points production at a development branch deploys unreviewed code. Protect the production branch, restrict who can change the GitRepository, and use a dedicated tag or a signed artifact for production so a typo cannot select an unreviewed commit.

## 140: How do you verify that a commit came from an authorized author?

Enable Git commit signature verification on the GitRepository with `verify` and the public key in a Secret. Flux checks the signature before it applies the revision and refuses unsigned or unknown commits. This is a strong control for production, and it works best together with protected branches.

## 141: How does OCI artifact signing fit into a Flux supply chain?

Sign the artifact with Cosign when you push it, then set `verify.provider: cosign` on the OCIRepository. Flux checks the signature before it applies the content. Combine this with a pinned digest, so the verified bytes are the bytes that run, and you get a clear audit trail.

## 142: How do you scope Flux's access in a locked-down cluster?

Limit the controller ServiceAccounts with narrower RBAC if your bootstrap settings allow it, and use impersonation for tenant Kustomizations. Add network policies so controllers only reach the Git host, the registries and the Kubernetes API. Audit Flux events and the controller logs for unexpected writes.

## 143: What is a good multi-cluster pattern with Flux?

Give each cluster its own bootstrap and its own folder in the fleet repo. Share base folders for common apps, and use overlays for per-cluster differences. Use OCI artifacts when many clusters should run the same release. This keeps each cluster independent, so one cluster's failure does not block the others.

## 144: How would you migrate from Helm CLI releases to Flux HelmRelease?

Use the same release name, namespace and chart version so the helm controller takes over the existing release history. Write the HelmRelease, let Flux reconcile without changing values, then remove the manual process. Test the migration with `flux diff` first, because a mismatch in values triggers an upgrade you did not plan.

## 145: How do you move a cluster's Flux setup to a new Git repository?

Export the source and Kustomization objects with `flux export`, update the URL and credentials, then commit the result to the new repo. Apply the change with a suspend and resume cycle so the switch is controlled. Keep the old repo until the new one reconciles cleanly, then retire it.

## 146: What is a known pitfall with GitRepository include and ignore rules?

The `ignore` field uses gitignore-style patterns and runs on the source artifact. A pattern that is too broad can exclude a folder that a Kustomization needs, and the build then fails with a missing path error. Test patterns with `flux build` before merging, and keep them narrow.

## 147: How do you handle an incident where Flux is applying a bad change repeatedly?

Suspend the affected Kustomization or HelmRelease first, so the loop stops. Then fix the commit or revert it, check the live state with `flux diff`, and resume. If Flux keeps applying the bad change, the cause is usually the revision that is still at the head of the branch.

## 148: What is the trade-off between a Git source and an OCI source for production?

Git gives a clear history and simple review, but the branch can move without a release step. OCI gives immutable, versioned artifacts that many clusters can share, and you can sign them. Many teams use Git for the source of truth and publish an OCI artifact from each release for production clusters.

## 149: When would you choose Argo CD over Flux?

Choose Argo CD when your team wants one web UI for many applications, a strong app-of-apps model, and a visual diff for reviewers. Choose Flux when you want small controllers, a CLI-first workflow, and a design where each cluster manages itself from Git. The Argo CD and GitOps file covers the trade-offs in more depth.

## 150: How would you explain your Flux design to a new team?

Start with the repo layout: one folder per cluster, shared bases, and one Kustomization per app. Explain the flow from commit to source to apply, then show how to read `flux get all -A` and `flux events`. Finish with the release path, the rollback steps, and who can change the production branch.
