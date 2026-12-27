# Helm Interview Questions and Answers

_Last updated: December 9, 2026_

This file has 150 questions: 50 easy, 50 moderate and 50 advanced. The answers target Helm 4, which was released in November 2025, and they point out where Helm 3 behaves differently. Examples use YAML, Go templates and shell, with a Node.js service as the sample workload.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is Helm?](#1-what-is-helm)
- [2: What is a chart?](#2-what-is-a-chart)
- [3: What is a release?](#3-what-is-a-release)
- [4: What is a chart repository?](#4-what-is-a-chart-repository)
- [5: What files and folders make up a chart?](#5-what-files-and-folders-make-up-a-chart)
- [6: What does Chart.yaml contain?](#6-what-does-chartyaml-contain)
- [7: What is the difference between version and appVersion in Chart.yaml?](#7-what-is-the-difference-between-version-and-appversion-in-chartyaml)
- [8: What is values.yaml?](#8-what-is-valuesyaml)
- [9: How do you install a chart?](#9-how-do-you-install-a-chart)
- [10: How do you upgrade a release?](#10-how-do-you-upgrade-a-release)
- [11: How do you roll back a release?](#11-how-do-you-roll-back-a-release)
- [12: How do you remove a release?](#12-how-do-you-remove-a-release)
- [13: What does helm create do?](#13-what-does-helm-create-do)
- [14: What does helm lint do?](#14-what-does-helm-lint-do)
- [15: What does helm template do?](#15-what-does-helm-template-do)
- [16: What is the difference between helm template and helm install --dry-run?](#16-what-is-the-difference-between-helm-template-and-helm-install---dry-run)
- [17: How do you override default values?](#17-how-do-you-override-default-values)
- [18: What is the difference between --set and -f?](#18-what-is-the-difference-between---set-and--f)
- [19: What does helm list do?](#19-what-does-helm-list-do)
- [20: What does helm status do?](#20-what-does-helm-status-do)
- [21: What does helm history show?](#21-what-does-helm-history-show)
- [22: What is the templates folder for?](#22-what-is-the-templates-folder-for)
- [23: What is the charts folder for?](#23-what-is-the-charts-folder-for)
- [24: What is _helpers.tpl used for?](#24-what-is-_helperstpl-used-for)
- [25: What does the .Values object hold?](#25-what-does-the-values-object-hold)
- [26: What does the .Release object hold?](#26-what-does-the-release-object-hold)
- [27: What does the .Chart object give you?](#27-what-does-the-chart-object-give-you)
- [28: What is the .Capabilities object?](#28-what-is-the-capabilities-object)
- [29: How do template actions look in a manifest?](#29-how-do-template-actions-look-in-a-manifest)
- [30: What does the default function do?](#30-what-does-the-default-function-do)
- [31: What does toYaml do?](#31-what-does-toyaml-do)
- [32: What does nindent do?](#32-what-does-nindent-do)
- [33: What is the difference between include and template?](#33-what-is-the-difference-between-include-and-template)
- [34: What is NOTES.txt?](#34-what-is-notestxt)
- [35: What does .helmignore do?](#35-what-does-helmignore-do)
- [36: What is a chart dependency?](#36-what-is-a-chart-dependency)
- [37: How do you add a chart repository?](#37-how-do-you-add-a-chart-repository)
- [38: How do you search for charts?](#38-how-do-you-search-for-charts)
- [39: What does helm show values do?](#39-what-does-helm-show-values-do)
- [40: How do you see the values a release is using?](#40-how-do-you-see-the-values-a-release-is-using)
- [41: What does --create-namespace do?](#41-what-does---create-namespace-do)
- [42: Why do people use helm upgrade --install?](#42-why-do-people-use-helm-upgrade---install)
- [43: What does the --namespace flag do?](#43-what-does-the---namespace-flag-do)
- [44: Where does Helm keep release information?](#44-where-does-helm-keep-release-information)
- [45: What is a release revision?](#45-what-is-a-release-revision)
- [46: What does helm package do?](#46-what-does-helm-package-do)
- [47: What is the difference between application and library chart types?](#47-what-is-the-difference-between-application-and-library-chart-types)
- [48: What does apiVersion mean in Chart.yaml?](#48-what-does-apiversion-mean-in-chartyaml)
- [49: How do you check which Helm version you have installed?](#49-how-do-you-check-which-helm-version-you-have-installed)
- [50: How is Helm different from applying plain manifests with kubectl?](#50-how-is-helm-different-from-applying-plain-manifests-with-kubectl)

### Moderate Questions (51-100)

- [51: How do you pass secrets to a chart without putting them in values.yaml?](#51-how-do-you-pass-secrets-to-a-chart-without-putting-them-in-valuesyaml)
- [52: What does --wait do?](#52-what-does---wait-do)
- [53: What does --atomic do?](#53-what-does---atomic-do)
- [54: What is the default timeout for Helm operations?](#54-what-is-the-default-timeout-for-helm-operations)
- [55: What are hooks in Helm?](#55-what-are-hooks-in-helm)
- [56: How would you use a hook to run database migrations for a Node.js app?](#56-how-would-you-use-a-hook-to-run-database-migrations-for-a-nodejs-app)
- [57: What are hook weights and why do they matter?](#57-what-are-hook-weights-and-why-do-they-matter)
- [58: What do hook delete policies do?](#58-what-do-hook-delete-policies-do)
- [59: What is helm test?](#59-what-is-helm-test)
- [60: How do you make a value required?](#60-how-do-you-make-a-value-required)
- [61: What is values.schema.json?](#61-what-is-valuesschemajson)
- [62: How do you loop over a list in a template?](#62-how-do-you-loop-over-a-list-in-a-template)
- [63: How do you loop over a map?](#63-how-do-you-loop-over-a-map)
- [64: What is the tpl function for?](#64-what-is-the-tpl-function-for)
- [65: How do you add a resource only when a feature is enabled?](#65-how-do-you-add-a-resource-only-when-a-feature-is-enabled)
- [66: How do subcharts get their values?](#66-how-do-subcharts-get-their-values)
- [67: What is the global key in values?](#67-what-is-the-global-key-in-values)
- [68: How do you turn a dependency on or off?](#68-how-do-you-turn-a-dependency-on-or-off)
- [69: What is Chart.lock and when is it created?](#69-what-is-chartlock-and-when-is-it-created)
- [70: How do you push a chart to an OCI registry?](#70-how-do-you-push-a-chart-to-an-oci-registry)
- [71: How do you install a chart from an OCI registry?](#71-how-do-you-install-a-chart-from-an-oci-registry)
- [72: How do OCI charts differ from classic chart repositories?](#72-how-do-oci-charts-differ-from-classic-chart-repositories)
- [73: How do you use helm registry login in CI?](#73-how-do-you-use-helm-registry-login-in-ci)
- [74: What does the lookup function do?](#74-what-does-the-lookup-function-do)
- [75: Why do teams add a checksum annotation to Deployments?](#75-why-do-teams-add-a-checksum-annotation-to-deployments)
- [76: How do you set resource requests and limits from values?](#76-how-do-you-set-resource-requests-and-limits-from-values)
- [77: How do you add probes to a Node.js Deployment in a chart?](#77-how-do-you-add-probes-to-a-nodejs-deployment-in-a-chart)
- [78: How does Helm handle CRDs in a chart?](#78-how-does-helm-handle-crds-in-a-chart)
- [79: What does --skip-crds do?](#79-what-does---skip-crds-do)
- [80: What is the difference between --reuse-values and --reset-values?](#80-what-is-the-difference-between---reuse-values-and---reset-values)
- [81: What does --history-max do?](#81-what-does---history-max-do)
- [82: How do you debug a template that does not render?](#82-how-do-you-debug-a-template-that-does-not-render)
- [83: What does --show-only do?](#83-what-does---show-only-do)
- [84: What is the difference between helm get manifest and helm get all?](#84-what-is-the-difference-between-helm-get-manifest-and-helm-get-all)
- [85: How do you compare a pending upgrade with the current release?](#85-how-do-you-compare-a-pending-upgrade-with-the-current-release)
- [86: What should a CI pipeline do to deploy with Helm safely?](#86-what-should-a-ci-pipeline-do-to-deploy-with-helm-safely)
- [87: Which environment variables does Helm read?](#87-which-environment-variables-does-helm-read)
- [88: What storage drivers can Helm use for release records?](#88-what-storage-drivers-can-helm-use-for-release-records)
- [89: What is a post-renderer?](#89-what-is-a-post-renderer)
- [90: What is server-side apply in Helm 4?](#90-what-is-server-side-apply-in-helm-4)
- [91: How does Helm 4 choose the apply method during an upgrade?](#91-how-does-helm-4-choose-the-apply-method-during-an-upgrade)
- [92: What changed in how Helm 4 waits for resources?](#92-what-changed-in-how-helm-4-waits-for-resources)
- [93: How are plugins written in Helm 4?](#93-how-are-plugins-written-in-helm-4)
- [94: Which labels should a chart add to its resources?](#94-which-labels-should-a-chart-add-to-its-resources)
- [95: How do you add an autoscaler without fighting replicaCount?](#95-how-do-you-add-an-autoscaler-without-fighting-replicacount)
- [96: How do you unit test a chart?](#96-how-do-you-unit-test-a-chart)
- [97: How does chart-testing (ct) fit into CI?](#97-how-does-chart-testing-ct-fit-into-ci)
- [98: What is the difference between helm dependency update and helm dependency build?](#98-what-is-the-difference-between-helm-dependency-update-and-helm-dependency-build)
- [99: What can go wrong when you roll back a release that has a database migration?](#99-what-can-go-wrong-when-you-roll-back-a-release-that-has-a-database-migration)
- [100: How do Argo CD and Flux work with Helm charts?](#100-how-do-argo-cd-and-flux-work-with-helm-charts)

### Advanced Questions (101-150)

- [101: How does Helm build the final values before rendering?](#101-how-does-helm-build-the-final-values-before-rendering)
- [102: How did Helm 3 decide what to change on an upgrade?](#102-how-did-helm-3-decide-what-to-change-on-an-upgrade)
- [103: How does Helm 4 server-side apply handle field ownership?](#103-how-does-helm-4-server-side-apply-handle-field-ownership)
- [104: What does a Helm release record contain?](#104-what-does-a-helm-release-record-contain)
- [105: How does Helm delete resources that are no longer in the chart?](#105-how-does-helm-delete-resources-that-are-no-longer-in-the-chart)
- [106: What does the helm.sh/resource-policy keep annotation do?](#106-what-does-the-helmshresource-policy-keep-annotation-do)
- [107: What error do you get when a resource already exists and belongs to another release?](#107-what-error-do-you-get-when-a-resource-already-exists-and-belongs-to-another-release)
- [108: How do you adopt an existing resource into a Helm release?](#108-how-do-you-adopt-an-existing-resource-into-a-helm-release)
- [109: How does --wait decide that a custom resource is ready?](#109-how-does---wait-decide-that-a-custom-resource-is-ready)
- [110: What limits does a large chart or release run into?](#110-what-limits-does-a-large-chart-or-release-run-into)
- [111: What does pending-install or pending-upgrade mean on a release?](#111-what-does-pending-install-or-pending-upgrade-mean-on-a-release)
- [112: What happens when two upgrades of the same release run at the same time?](#112-what-happens-when-two-upgrades-of-the-same-release-run-at-the-same-time)
- [113: How do you design a chart for a multi-tenant cluster?](#113-how-do-you-design-a-chart-for-a-multi-tenant-cluster)
- [114: In what order does Helm install resources?](#114-in-what-order-does-helm-install-resources)
- [115: How do hooks interact with --wait?](#115-how-do-hooks-interact-with---wait)
- [116: What should you check before moving a team from Helm 3 to Helm 4?](#116-what-should-you-check-before-moving-a-team-from-helm-3-to-helm-4)
- [117: How does the Go SDK import path change in Helm 4?](#117-how-does-the-go-sdk-import-path-change-in-helm-4)
- [118: How can a Node.js service use Helm?](#118-how-can-a-nodejs-service-use-helm)
- [119: What is the common mistake when logging in to an OCI registry for Helm?](#119-what-is-the-common-mistake-when-logging-in-to-an-oci-registry-for-helm)
- [120: How do you sign and verify a chart?](#120-how-do-you-sign-and-verify-a-chart)
- [121: Why is the tpl function a security risk?](#121-why-is-the-tpl-function-a-security-risk)
- [122: How do you limit what a Helm deploy can do in a cluster?](#122-how-do-you-limit-what-a-helm-deploy-can-do-in-a-cluster)
- [123: How do Pod Security Standards affect a chart?](#123-how-do-pod-security-standards-affect-a-chart)
- [124: How do you upgrade CRDs that a chart ships?](#124-how-do-you-upgrade-crds-that-a-chart-ships)
- [125: How do you handle a field that is immutable, like a Deployment selector?](#125-how-do-you-handle-a-field-that-is-immutable-like-a-deployment-selector)
- [126: What does --force do in an upgrade?](#126-what-does---force-do-in-an-upgrade)
- [127: How do you use null in values to remove a default?](#127-how-do-you-use-null-in-values-to-remove-a-default)
- [128: What is the problem with functions like randAlphaNum in templates?](#128-what-is-the-problem-with-functions-like-randalphanum-in-templates)
- [129: How does kubeVersion in Chart.yaml work?](#129-how-does-kubeversion-in-chartyaml-work)
- [130: How do you keep one chart working across Kubernetes versions?](#130-how-do-you-keep-one-chart-working-across-kubernetes-versions)
- [131: How do you handle a chart that supports many environments?](#131-how-do-you-handle-a-chart-that-supports-many-environments)
- [132: How does Helm compare with Kustomize?](#132-how-does-helm-compare-with-kustomize)
- [133: How do you check a chart for policy problems before installing it?](#133-how-do-you-check-a-chart-for-policy-problems-before-installing-it)
- [134: How do you test a chart end to end in CI?](#134-how-do-you-test-a-chart-end-to-end-in-ci)
- [135: What happens if a resource has a finalizer when you uninstall?](#135-what-happens-if-a-resource-has-a-finalizer-when-you-uninstall)
- [136: How do you deal with a release stuck in uninstalling?](#136-how-do-you-deal-with-a-release-stuck-in-uninstalling)
- [137: What does the --no-hooks flag do?](#137-what-does-the---no-hooks-flag-do)
- [138: What is the risk of using randomly generated values with GitOps?](#138-what-is-the-risk-of-using-randomly-generated-values-with-gitops)
- [139: How do you structure a library chart shared by many teams?](#139-how-do-you-structure-a-library-chart-shared-by-many-teams)
- [140: How do you keep a chart release process reliable across 40 teams?](#140-how-do-you-keep-a-chart-release-process-reliable-across-40-teams)
- [141: Scenario: a production upgrade failed halfway and half the pods run the new version. What do you do?](#141-scenario-a-production-upgrade-failed-halfway-and-half-the-pods-run-the-new-version-what-do-you-do)
- [142: Scenario: someone changed a Deployment with kubectl and the next Helm upgrade shows no change. Why?](#142-scenario-someone-changed-a-deployment-with-kubectl-and-the-next-helm-upgrade-shows-no-change-why)
- [143: Scenario: a team republished a chart with the same version but different content. What is the problem?](#143-scenario-a-team-republished-a-chart-with-the-same-version-but-different-content-what-is-the-problem)
- [144: Scenario: you need a one-off migration before every rollout across three environments. What do you choose?](#144-scenario-you-need-a-one-off-migration-before-every-rollout-across-three-environments-what-do-you-choose)
- [145: What is the trade-off between hooks and init containers for migrations?](#145-what-is-the-trade-off-between-hooks-and-init-containers-for-migrations)
- [146: How do you test a rollback before you need it?](#146-how-do-you-test-a-rollback-before-you-need-it)
- [147: How do you use Helm with canary releases?](#147-how-do-you-use-helm-with-canary-releases)
- [148: How does a Helm chart repository become a security risk?](#148-how-does-a-helm-chart-repository-become-a-security-risk)
- [149: How do you find out what a chart will change before a live upgrade?](#149-how-do-you-find-out-what-a-chart-will-change-before-a-live-upgrade)
- [150: What makes a Helm chart easy to operate over time?](#150-what-makes-a-helm-chart-easy-to-operate-over-time)

---

# Easy Questions (1-50)

## 1: What is Helm?

Helm is the package manager for Kubernetes. It lets you describe an application as a set of Kubernetes manifests, fill in the parts that change between environments with values, and install, upgrade or remove the whole thing with one command. Helm is a CLI that talks to your cluster through the same API that kubectl uses.

## 2: What is a chart?

A chart is a Helm package. It is a folder (or a packed `.tgz` file) that holds the templates for Kubernetes manifests, a default set of values, and metadata about the package. A chart for a Node.js app might contain a Deployment, a Service and an Ingress, all written as templates.

## 3: What is a release?

A release is one installed instance of a chart in a cluster. You give each release a name, and you can install the same chart several times under different names, for example `orders-api-staging` and `orders-api-prod`. Helm tracks each release's history, so you can upgrade or roll it back later.

## 4: What is a chart repository?

A chart repository is a place where charts are stored and shared. Classic repositories are plain HTTP servers with an `index.yaml` file that lists the available charts and versions. Many projects now publish charts to OCI registries instead, the same kind of registry that stores container images.

## 5: What files and folders make up a chart?

The standard layout looks like this:

```text
orders-api/
  Chart.yaml        # metadata: name, version, appVersion
  values.yaml       # default values
  charts/           # packaged dependency charts
  templates/        # Kubernetes manifests written as templates
    _helpers.tpl    # named templates shared by other files
    NOTES.txt       # text printed after install
  crds/             # optional CRD manifests
  .helmignore       # files to leave out when packaging
```

## 6: What does Chart.yaml contain?

`Chart.yaml` holds the chart metadata. The required fields are `apiVersion`, `name` and `version`. Other common fields are `appVersion`, `description`, `type`, `kubeVersion`, `dependencies` and `keywords`.

```yaml
apiVersion: v2
name: orders-api
description: Helm chart for the orders Node.js service
type: application
version: 0.4.0
appVersion: "1.12.3"
```

## 7: What is the difference between version and appVersion in Chart.yaml?

`version` is the version of the chart itself. You bump it when the templates or default values change. `appVersion` is the version of the application the chart deploys, such as the Node.js service image tag. The two numbers move independently. Helm does not read `appVersion` to decide anything, but it is shown in `helm list` and is often used in templates as a default image tag.

## 8: What is values.yaml?

`values.yaml` holds the default configuration for the chart. Templates read these values through `.Values`. Users change them by passing their own values file with `-f` or by setting single keys with `--set`. The values in `values.yaml` are the fallback when nothing else is set.

```yaml
replicaCount: 2
image:
  repository: registry.example.com/orders-api
  tag: "1.12.3"
service:
  port: 3000
```

## 9: How do you install a chart?

You run `helm install` with a release name and the chart location. The location can be a local folder, a packaged `.tgz`, a repository chart like `bitnami/redis`, or an OCI reference.

```bash
helm install orders-api ./orders-api --namespace shop --create-namespace
```

## 10: How do you upgrade a release?

Use `helm upgrade` with the release name and the chart. Helm compares the new rendered manifests with the current ones and applies only what changed. Each upgrade creates a new revision in the release history.

```bash
helm upgrade orders-api ./orders-api --namespace shop -f values-prod.yaml
```

## 11: How do you roll back a release?

Run `helm rollback` with the release name and the revision number you want to go back to. If you skip the revision, Helm goes to the previous one. A rollback creates a new revision that matches the old one, so the history keeps growing.

```bash
helm history orders-api -n shop
helm rollback orders-api 3 -n shop
```

## 12: How do you remove a release?

Run `helm uninstall` with the release name. Helm deletes the resources it created and removes the release record. By default the history is deleted too. The `--keep-history` flag keeps the records so the release shows up as uninstalled in `helm list --uninstalled`.

## 13: What does helm create do?

`helm create` makes a new chart skeleton with a working Deployment, Service, Ingress, ServiceAccount, HPA and a set of helper templates. It is a good starting point, but most teams trim it down to what the app needs.

```bash
helm create orders-api
```

## 14: What does helm lint do?

`helm lint` checks a chart for common mistakes such as a missing `name` in `Chart.yaml`, bad YAML, or template errors. It does not talk to the cluster. Run it in CI before you package or publish a chart.

```bash
helm lint ./orders-api
```

## 15: What does helm template do?

`helm template` renders the chart locally and prints the final Kubernetes YAML to standard output. It does not install anything. This is useful for reviewing the output, piping it into other tools, or checking what will be applied.

```bash
helm template orders-api ./orders-api -f values-prod.yaml > rendered.yaml
```

## 16: What is the difference between helm template and helm install --dry-run?

`helm template` renders everything on your machine and does not contact the cluster. `helm install --dry-run` also renders the chart, but it goes through the install flow. With `--dry-run=server` (Helm 3.13 and later, and Helm 4) it sends the manifests to the API server for validation, so the server can catch errors that a local render cannot, such as an unknown API version or a bad admission rule. Note that `--dry-run=server` does not create anything.

## 17: How do you override default values?

You can pass a values file with `-f` (or `--values`) and set single keys with `--set`. You can repeat both flags. When there are several sources, the last one wins.

```bash
helm install orders-api ./orders-api \
  -f values-prod.yaml \
  --set image.tag=1.12.4
```

## 18: What is the difference between --set and -f?

`-f` reads a whole YAML file, so it suits full environment configs that live in Git. `--set` changes one key at a time from the command line, which suits quick overrides or values that come from CI. For complex values, `--set` gets messy because of escaping and types, so most teams prefer files. `--set-string` forces a value to be a string, and `--set-file` reads a value from a file.

## 19: What does helm list do?

`helm list` shows the releases in the current namespace. Use `-A` (or `--all-namespaces`) to show releases in every namespace, and `-a` (or `--all`) to include releases in failed or pending states. The output includes the chart name, the app version, the revision and the status.

## 20: What does helm status do?

`helm status` shows the current state of one release, including its status, last deployed time, the notes from `NOTES.txt` and the resources it manages. It is the first command to run when you want to know if a release is healthy.

```bash
helm status orders-api -n shop
```

## 21: What does helm history show?

`helm history` lists every revision of a release. Each line shows the revision number, the chart version, the app version, the status (for example `superseded`, `deployed` or `failed`) and a description. You use these revision numbers with `helm rollback`.

## 22: What is the templates folder for?

The `templates` folder holds the Kubernetes manifests written as Go templates. Every file in this folder is rendered and sent to the cluster, except files whose names start with an underscore. Files that start with an underscore are only read for their named templates.

## 23: What is the charts folder for?

The `charts` folder holds the packaged subcharts that this chart depends on. Running `helm dependency update` downloads the dependencies from their repositories and stores them here as `.tgz` files. You can also keep a subchart unpacked in this folder.

## 24: What is _helpers.tpl used for?

`_helpers.tpl` holds named templates, which are reusable snippets defined with `define`. It is the usual place for naming rules and common labels. The file name starts with an underscore, so Helm does not render it as a manifest.

```yaml
{{- define "orders-api.labels" -}}
app.kubernetes.io/name: {{ .Chart.Name }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
```

## 25: What does the .Values object hold?

`.Values` holds the values merged from `values.yaml`, any `-f` files and any `--set` flags. The merged result is what your templates read. For example, `{{ .Values.replicaCount }}` reads the `replicaCount` key.

## 26: What does the .Release object hold?

`.Release` holds information about the release being rendered. The most used fields are `.Release.Name`, `.Release.Namespace`, `.Release.Revision` and `.Release.IsInstall` and `.Release.IsUpgrade`, which are booleans for the current operation.

## 27: What does the .Chart object give you?

`.Chart` gives access to the fields from `Chart.yaml`, such as `.Chart.Name`, `.Chart.Version` and `.Chart.AppVersion`. A common use is to set a label or image tag from the chart metadata.

```yaml
labels:
  app.kubernetes.io/version: { { .Chart.AppVersion | quote } }
```

## 28: What is the .Capabilities object?

`.Capabilities` describes the cluster that Helm is installing into. It has the Kubernetes version (`.Capabilities.KubeVersion`) and the list of API versions the cluster serves (`.Capabilities.APIVersions.Has`). Templates use it to pick the right API version for a resource.

```yaml
{{- if .Capabilities.APIVersions.Has "autoscaling/v2" }}
apiVersion: autoscaling/v2
{{- else }}
apiVersion: autoscaling/v1
{{- end }}
```

## 29: How do template actions look in a manifest?

Template actions are written inside double curly braces, like `{{ .Values.image.tag }}`. A dash inside the braces (`{{-` or `-}}`) trims the whitespace on that side. Helm uses Go's `text/template` package, with the Sprig function library added on top.

## 30: What does the default function do?

`default` returns a fallback value when the given value is empty. Empty means `""`, `0`, `false`, `nil`, or an empty list or map. It is handy for values that are optional.

```yaml
image: "{{ .Values.image.repository }}:{{ .Values.image.tag | default .Chart.AppVersion }}"
```

## 31: What does toYaml do?

`toYaml` turns a value into YAML text. It is used to copy a whole block from values into a manifest, such as resource limits or node selectors, without writing each key by hand.

```yaml
resources:
  {{- toYaml .Values.resources | nindent 2 }}
```

## 32: What does nindent do?

`nindent` adds a newline and then indents every line of the text by the number you pass. It is used together with `toYaml` or `include` so the output lines up with the surrounding YAML. The `indent` function does the same thing without the leading newline.

## 33: What is the difference between include and template?

Both call a named template. `template` is an action, so its output goes straight into the document and you cannot pipe it to other functions. `include` returns the output as a string, so you can pipe it into `nindent`, `quote` or other functions. Use `include` in almost all cases.

```yaml
labels:
  {{- include "orders-api.labels" . | nindent 4 }}
```

## 34: What is NOTES.txt?

`NOTES.txt` is a template that Helm renders after install and upgrade. Its text is printed in the terminal, and you can read it again with `helm status` or `helm get notes`. Teams use it to show the URL of the service or the command to port forward to it.

```text
Orders API is deployed.
Port forward with:
  kubectl port-forward svc/{{ .Release.Name }} 3000:3000 -n {{ .Release.Namespace }}
```

## 35: What does .helmignore do?

`.helmignore` lists files and folders that Helm should leave out when it packages a chart. It works like `.gitignore`. Use it to keep test files, CI config, local env files and `node_modules` out of the chart package.

```text
.git/
node_modules/
*.test.js
.env
```

## 36: What is a chart dependency?

A chart dependency is another chart that your chart needs, such as a Redis or PostgreSQL chart. You list it under `dependencies` in `Chart.yaml`, with a name, version and repository. Helm then installs it along with your chart, and its values can be set from your own `values.yaml` under a key with the same name.

```yaml
dependencies:
  - name: redis
    version: 20.x.x
    repository: https://charts.bitnami.com/bitnami
    condition: redis.enabled
```

## 37: How do you add a chart repository?

Use `helm repo add` with a name and a URL, then run `helm repo update` to fetch the latest index. Repositories are stored in your local Helm config, so you add them once per machine.

```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
```

## 38: How do you search for charts?

`helm search repo` looks for charts in the repositories you added locally. `helm search hub` queries Artifact Hub, a public index of charts. Both accept a keyword, and `--versions` shows every version instead of only the latest.

```bash
helm search repo redis --versions
helm search hub nginx
```

## 39: What does helm show values do?

`helm show values` prints the default values of a chart without installing it. It is the quickest way to find out which keys you can override. It works on a local folder, a repository chart or an OCI chart.

```bash
helm show values bitnami/redis > redis-values.yaml
```

## 40: How do you see the values a release is using?

Use `helm get values` with the release name. By default it prints only the values you overrode. Add `--all` to print the full merged set, including the defaults from `values.yaml`.

```bash
helm get values orders-api -n shop --all
```

## 41: What does --create-namespace do?

`--create-namespace` tells Helm to create the target namespace if it does not exist yet. Without the flag, the install fails when the namespace is missing. The namespace is created with the labels you set, if you pass them.

## 42: Why do people use helm upgrade --install?

`helm upgrade --install` installs the release when it does not exist, and upgrades it when it does. This makes one command safe to run again and again in a CI pipeline, which is why it is the common pattern for deployments.

```bash
helm upgrade --install orders-api ./orders-api -n shop --create-namespace -f values-prod.yaml
```

## 43: What does the --namespace flag do?

`--namespace` (or `-n`) sets the namespace that the release is installed into. Helm stores the release record in that namespace too. If you leave it out, Helm uses the namespace from your kubeconfig context, which is usually `default`.

## 44: Where does Helm keep release information?

Helm 3 and Helm 4 store each release revision as a Secret in the release namespace by default. The Secret name starts with `sh.helm.release.v1.` followed by the release name and the revision. You can change the storage backend to a ConfigMap or an SQL database, but Secrets are the default.

```bash
kubectl get secrets -n shop -l owner=helm
```

## 45: What is a release revision?

A revision is one numbered version of a release. Every install, upgrade, rollback or failed attempt creates a new revision with its own chart version, values and manifests. Revisions are what make rollbacks possible.

## 46: What does helm package do?

`helm package` turns a chart folder into a versioned `.tgz` archive. It reads the version from `Chart.yaml` and applies `.helmignore`. The archive is what you push to a registry or upload to a classic repository.

```bash
helm package ./orders-api --version 0.4.0 --app-version 1.12.3
```

## 47: What is the difference between application and library chart types?

An application chart (`type: application`) is installable and deploys resources. A library chart (`type: library`) only holds named templates and helpers, and it cannot be installed on its own. Other charts depend on it to reuse the helpers. The default type is `application`.

## 48: What does apiVersion mean in Chart.yaml?

`apiVersion: v2` is the chart format that Helm 3 introduced, and Helm 4 still uses it. `apiVersion: v1` is the old format from Helm 2, and Helm 3 and Helm 4 can still install v1 charts, but the `dependencies` list and the `type` field only exist in the v2 format.

## 49: How do you check which Helm version you have installed?

Run `helm version`. It prints the client version. Check the Helm docs or your package manager when you upgrade, since Helm 4 changed some default behavior compared with Helm 3.

```bash
helm version --short
```

## 50: How is Helm different from applying plain manifests with kubectl?

With `kubectl apply` you manage each file by hand, and every environment needs its own copy of the YAML. Helm adds templating, so one chart serves many environments through values. It also tracks releases, keeps revision history and gives you rollback and uninstall as single commands. Plain manifests are still fine for a single small app, but Helm pays off as the number of apps and environments grows.

# Moderate Questions (51-100)

## 51: How do you pass secrets to a chart without putting them in values.yaml?

Keep secrets out of `values.yaml` and out of the Git repo. The usual options are to let the chart reference a Secret that already exists (an `existingSecret` value), to generate the Secret with an external tool such as External Secrets Operator or Sealed Secrets, or to encrypt the values file with a plugin such as helm-secrets (a third-party plugin). Values passed with `--set` still end up in the release record, so avoid them for real passwords.

## 52: What does --wait do?

`--wait` tells Helm to hold until the resources are ready before it reports success. For Deployments, that means the pods are running and the readiness probes pass. Without `--wait`, Helm returns as soon as the API server accepts the manifests, even if the pods then crash.

```bash
helm upgrade --install orders-api ./orders-api -n shop --wait --timeout 5m
```

## 53: What does --atomic do?

`--atomic` turns on `--wait` and rolls the release back to the previous revision if the install or upgrade fails. It is a safety net for CI pipelines. Note that a rollback is only possible when there is an earlier revision, so the first install of a release that fails is removed instead.

## 54: What is the default timeout for Helm operations?

The default timeout is 5 minutes (`5m0s`). You change it with `--timeout`, using Go duration strings like `90s` or `10m`. The timeout applies to waiting for resources, so a slow image pull or a long migration can hit it.

## 55: What are hooks in Helm?

Hooks are resources that Helm runs at a certain point in the release lifecycle. You mark a resource as a hook with the `helm.sh/hook` annotation, and the value tells Helm when to run it. Common values are `pre-install`, `post-install`, `pre-upgrade`, `post-upgrade`, `pre-delete`, `post-delete`, `pre-rollback` and `test`. Hooks are not part of the release manifest, so Helm does not track them the same way.

## 56: How would you use a hook to run database migrations for a Node.js app?

Create a Job with the `pre-upgrade` and `pre-install` hook annotations. The Job runs the migration command, such as `npx knex migrate:latest`, before the new Deployment is rolled out. If the Job fails, the upgrade stops.

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: {{ .Release.Name }}-migrate
  annotations:
    "helm.sh/hook": pre-install,pre-upgrade
    "helm.sh/hook-weight": "0"
    "helm.sh/hook-delete-policy": before-hook-creation,hook-succeeded
spec:
  backoffLimit: 1
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: migrate
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          command: ["npx", "knex", "migrate:latest"]
```

## 57: What are hook weights and why do they matter?

Hooks with the same event run in order of their `helm.sh/hook-weight` annotation, from the lowest number to the highest. Weights are strings, and negative numbers are allowed. Use weights when one hook must finish before another starts, for example a Secret that a migration Job reads.

## 58: What do hook delete policies do?

The `helm.sh/hook-delete-policy` annotation controls when Helm removes a hook resource. `hook-succeeded` deletes it after it succeeds, `hook-failed` deletes it after it fails, and `before-hook-creation` deletes the old copy before a new one is created. Without a policy, hook Jobs stay in the cluster and the next run can fail because the name is already taken.

## 59: What is helm test?

`helm test` runs the resources marked with the `test` hook. Each test is usually a Pod that calls the service and exits with code 0 on success. Use it to check that a release works after it is installed, for example by calling a health endpoint of the Node.js app.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: "{{ .Release.Name }}-test-health"
  annotations:
    "helm.sh/hook": test
spec:
  restartPolicy: Never
  containers:
    - name: curl
      image: curlimages/curl:8.5.0
      command: ["curl", "-f", "http://{{ .Release.Name }}:3000/healthz"]
```

## 60: How do you make a value required?

Use the `required` function. It stops the render with your message when the value is missing or empty. This is better than letting a bad value reach the cluster.

```yaml
image: { { required "image.repository must be set" .Values.image.repository } }
```

## 61: What is values.schema.json?

`values.schema.json` is a JSON Schema file that Helm checks the merged values against. Helm validates on install, upgrade, lint and template. If a value has the wrong type or is out of range, Helm stops with a clear error. It is a good way to document the values for users of the chart.

```json
{
  "$schema": "https://json-schema.org/draft-07/schema#",
  "type": "object",
  "required": ["image"],
  "properties": {
    "replicaCount": { "type": "integer", "minimum": 1 }
  }
}
```

## 62: How do you loop over a list in a template?

Use `range`. Inside the loop, the dot changes to the current item, so use `$` to reach the root context. The example below turns a list of environment variables into container env entries for a Node.js app.

```yaml
env:
  {{- range .Values.extraEnv }}
  - name: {{ .name | quote }}
    value: {{ .value | quote }}
  {{- end }}
```

## 63: How do you loop over a map?

Use `range $key, $value := .Map`. Maps are iterated in sorted key order, so the output is stable between renders. This is common for `nodeSelector`, `annotations` and `labels`.

```yaml
{{- range $key, $value := .Values.podAnnotations }}
{{ $key }}: {{ $value | quote }}
{{- end }}
```

## 64: What is the tpl function for?

`tpl` renders a string as a template. It helps when a value in `values.yaml` contains template syntax that should be filled in later, such as a hostname that uses the release name. Be careful with user input, because it runs as a template.

```yaml
host: { { tpl .Values.ingress.host . } }
```

## 65: How do you add a resource only when a feature is enabled?

Wrap the whole manifest in an `if` block that reads a boolean value. Teams often do this for Ingress, HPA and ServiceMonitor resources.

```yaml
{{- if .Values.ingress.enabled }}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: {{ .Release.Name }}
spec:
  rules:
    - host: {{ .Values.ingress.host | quote }}
{{- end }}
```

## 66: How do subcharts get their values?

Values for a subchart go under a key that matches the dependency name in the parent's `values.yaml`. For example, values under `redis:` are passed to the `redis` subchart. The subchart reads them as its own `.Values`, so its defaults still apply for keys you leave out.

```yaml
redis:
  architecture: standalone
  auth:
    existingSecret: orders-redis
```

## 67: What is the global key in values?

The `global` key is a special map that Helm passes down to every subchart. A subchart reads it as `.Values.global`. Use it for settings that all parts of the chart share, such as an image registry or a storage class.

```yaml
global:
  imageRegistry: registry.example.com
```

## 68: How do you turn a dependency on or off?

Add a `condition` field to the dependency in `Chart.yaml`. Helm looks at the named value and skips the subchart when it is false. You can also group dependencies with `tags` and switch the whole group on or off at once.

```yaml
dependencies:
  - name: redis
    version: 20.x.x
    repository: https://charts.bitnami.com/bitnami
    condition: redis.enabled
    tags:
      - cache
```

## 69: What is Chart.lock and when is it created?

`Chart.lock` records the exact versions of the dependencies that `helm dependency update` downloaded. It is similar to a lock file in npm. Commit it to Git so every build pulls the same dependency versions. `helm dependency build` rebuilds the `charts` folder from `Chart.lock` without checking for newer versions.

## 70: How do you push a chart to an OCI registry?

Log in to the registry with `helm registry login`, package the chart, then run `helm push`. The OCI reference uses the `oci://` scheme and the chart name is taken from the package. The version comes from the `.tgz` file name, so package the chart first.

```bash
echo "$REGISTRY_TOKEN" | helm registry login registry.example.com -u ci-bot --password-stdin
helm package ./orders-api
helm push orders-api-0.4.0.tgz oci://registry.example.com/charts
```

## 71: How do you install a chart from an OCI registry?

Pass the full `oci://` reference to `helm install` or `helm pull` and add `--version`. You do not run `helm repo add` for OCI charts, because there is no `index.yaml` to fetch.

```bash
helm install orders-api oci://registry.example.com/charts/orders-api --version 0.4.0 -n shop
```

## 72: How do OCI charts differ from classic chart repositories?

Classic repositories need an `index.yaml` file, and `helm repo update` downloads it. OCI registries store each chart version as an artifact with a tag, and Helm pulls it straight from the registry. OCI charts use the same registry authentication as container images, and you do not need a separate chart server.

## 73: How do you use helm registry login in CI?

Store the token as a CI secret and pipe it in with `--password-stdin`, so it does not show up in the process list or the shell history. Use a token with read and write access only to the chart repository. Log out at the end of the job with `helm registry logout`.

## 74: What does the lookup function do?

`lookup` reads a live object from the cluster during rendering, for example to see if a Secret already exists so the chart can keep its generated password. It returns an empty map when the object is missing. Note that `lookup` returns nothing during `helm template` and `helm install --dry-run=client`, because those do not contact the cluster.

```yaml
{{- $existing := lookup "v1" "Secret" .Release.Namespace (printf "%s-db" .Release.Name) }}
```

## 75: Why do teams add a checksum annotation to Deployments?

Kubernetes does not restart pods when a ConfigMap or Secret changes. Adding a checksum of the config to the pod template makes the template change when the config changes, so Kubernetes rolls out new pods. This pattern uses `sha256sum` on the rendered config.

```yaml
template:
  metadata:
    annotations:
      checksum/config:
        {
          {
            include (print $.Template.BasePath "/configmap.yaml") . | sha256sum,
          },
        }
```

## 76: How do you set resource requests and limits from values?

Keep a `resources` block in `values.yaml` and paste it into the container with `toYaml`. Users can then change the numbers for each environment. Set defaults that work for a small Node.js service, and leave the block empty when the user does not need limits.

```yaml
resources:
  requests:
    cpu: 100m
    memory: 128Mi
  limits:
    memory: 256Mi
```

## 77: How do you add probes to a Node.js Deployment in a chart?

Add `livenessProbe` and `readinessProbe` blocks that point at a health route, and make their settings values. Readiness keeps traffic away from a pod until it can serve requests. Liveness restarts a pod that is stuck. Use the same port as the app's `PORT` setting.

```yaml
readinessProbe:
  httpGet:
    path: /healthz
    port: http
  initialDelaySeconds: 5
  periodSeconds: 10
```

## 78: How does Helm handle CRDs in a chart?

Files in the `crds` folder are installed before the rest of the chart. Helm installs them only once, does not upgrade them, and does not delete them on uninstall. This protects users from losing data when they remove a release. Teams that need to upgrade CRDs often ship them as a separate chart or apply them with kubectl.

## 79: What does --skip-crds do?

`--skip-crds` tells Helm not to install the CRDs in the `crds` folder. Use it when the CRDs are already in the cluster, managed by another tool or installed by a different chart.

## 80: What is the difference between --reuse-values and --reset-values?

`--reuse-values` takes the values from the last release and merges in any new flags, so older overrides stay in place. `--reset-values` ignores the old values and uses only the chart defaults plus the flags you pass. `--reset-then-reuse-values` resets to the chart defaults and then applies the last release values. The reuse flags can hide changes in `values.yaml`, so many teams pass a values file on every upgrade.

## 81: What does --history-max do?

`--history-max` limits how many revisions Helm keeps for a release. The default is 10. Older revisions are deleted when the limit is reached. Without a limit, the Secrets that store the history keep growing in busy namespaces.

```bash
helm upgrade orders-api ./orders-api -n shop --history-max 5
```

## 82: How do you debug a template that does not render?

Run `helm template` with `--debug` to see the values and the error with a line number. Add `--show-only` to render just one file, which makes the output shorter. `helm lint --strict` also finds issues like missing values.

```bash
helm template orders-api ./orders-api --debug --show-only templates/deployment.yaml
```

## 83: What does --show-only do?

`--show-only` limits the output of `helm template` to one template file, given as a path inside the chart. It is useful when a chart has many files and you only want to check the Deployment.

## 84: What is the difference between helm get manifest and helm get all?

`helm get manifest` prints the rendered Kubernetes manifests that the release last applied. `helm get all` prints everything Helm stores for the release: the values, the manifest, the hooks, the notes and the metadata. Use `helm get manifest` when you want to compare what is running with what you expect.

## 85: How do you compare a pending upgrade with the current release?

The helm-diff plugin (a third-party plugin) shows a diff between the current release and the result of a new upgrade. You can run it before a deploy to see exactly which resources would change.

```bash
helm plugin install https://github.com/databus23/helm-diff
helm diff upgrade orders-api ./orders-api -n shop -f values-prod.yaml
```

## 86: What should a CI pipeline do to deploy with Helm safely?

Pin the chart version, lint and template the chart in an earlier step, and run `helm upgrade --install` with `--atomic`, a `--timeout` and the namespace set. Pass values from files in Git and keep secrets in the cluster or a secrets manager. Store the kubeconfig or cluster credentials as CI secrets, and use a separate service account with rights only to the target namespace.

## 87: Which environment variables does Helm read?

Helm reads `KUBECONFIG` to find the cluster, `HELM_NAMESPACE` for the default namespace, and `HELM_DRIVER` to pick the storage backend. Run `helm env` to see the values Helm is using. Environment variables are handy in CI, where you can set them once for the whole job.

## 88: What storage drivers can Helm use for release records?

The `HELM_DRIVER` setting chooses where release records go. `secret` is the default, `configmap` stores them in ConfigMaps, `sql` stores them in a PostgreSQL database, and `memory` keeps them in memory for testing. Secrets are the usual choice because they can be encrypted at rest.

## 89: What is a post-renderer?

A post-renderer changes the rendered manifests before Helm applies them. It takes the YAML on standard input and writes the changed YAML to standard output. Teams use it to inject sidecars or labels without editing the chart. In Helm 4, post-renderers are implemented as plugins, so you reference a plugin instead of a plain command.

## 90: What is server-side apply in Helm 4?

Server-side apply lets the Kubernetes API server track which manager owns each field, instead of Helm computing a three-way merge on the client. Helm 4 uses server-side apply for new installs by default. You can force it with `--server-side=true` or turn it off with `--server-side=false`.

## 91: How does Helm 4 choose the apply method during an upgrade?

For an upgrade or rollback, Helm 4 keeps the apply method the release was created with. A release installed under Helm 3 stays on client-side apply unless you pass `--server-side` explicitly. This keeps existing releases from changing behavior without notice.

## 92: What changed in how Helm 4 waits for resources?

Helm 4 uses kstatus to decide when resources are ready, which makes `--wait` more accurate for resources that report status. Community write-ups say the deploy service account needs the `watch` verb on the resource types in the chart for this to work, so check your Role rules when upgrading.

## 93: How are plugins written in Helm 4?

Helm 4 keeps the plugin folder layout but changes the plugin manifest. A `plugin.yaml` file now has a `type` (such as CLI, getter or post-renderer) and a `runtime` that defines how the plugin runs, such as a subprocess or a WebAssembly module. Plugins written for Helm 3 usually still work, but some need small changes, so test them after you upgrade.

## 94: Which labels should a chart add to its resources?

Use the Kubernetes recommended labels under `app.kubernetes.io/`, such as `name`, `instance`, `version`, `component` and `managed-by`. Put the common set in a named template in `_helpers.tpl` so every resource gets the same labels. Selectors on Deployments and Services should use only the stable labels, `name` and `instance`, because changing a selector on an existing Deployment fails.

```yaml
{{- define "orders-api.selectorLabels" -}}
app.kubernetes.io/name: {{ include "orders-api.name" . }}
app.kubernetes.io/instance: {{ .Release.Name }}
{{- end }}
```

## 95: How do you add an autoscaler without fighting replicaCount?

When an HPA controls the replica count, the Deployment should leave `spec.replicas` out. Wrap the `replicas` field in an `if` that checks whether autoscaling is enabled. Otherwise each upgrade resets the replica count that the HPA set.

```yaml
spec:
  {{- if not .Values.autoscaling.enabled }}
  replicas: {{ .Values.replicaCount }}
  {{- end }}
```

## 96: How do you unit test a chart?

The helm-unittest plugin (a third-party plugin) runs tests written in YAML against the rendered templates, without a cluster. Each test sets values and asserts on fields of a template. This catches template mistakes before they reach CI.

```yaml
suite: deployment tests
templates:
  - deployment.yaml
tests:
  - it: sets the image tag
    set:
      image.tag: 1.12.4
    asserts:
      - equal:
          path: spec.template.spec.containers[0].image
          value: registry.example.com/orders-api:1.12.4
```

## 97: How does chart-testing (ct) fit into CI?

Chart Testing is a CLI from the Helm project that lints the charts changed in a pull request, checks the version bump and installs them into a kind cluster. It works well for repositories that hold many charts. It replaces a set of hand-written lint steps.

## 98: What is the difference between helm dependency update and helm dependency build?

`helm dependency update` reads `Chart.yaml`, resolves the newest versions that match the ranges, downloads them and writes a new `Chart.lock`. `helm dependency build` downloads exactly the versions listed in `Chart.lock`. CI should use `build` so the build is reproducible.

## 99: What can go wrong when you roll back a release that has a database migration?

A rollback restores the old manifests, but it does not undo changes to the database. If the new version ran a migration that dropped a column, the old app version may fail after the rollback. Write migrations that are backward compatible, such as adding columns and not removing them in the same release, and treat the rollback plan as part of the migration design.

## 100: How do Argo CD and Flux work with Helm charts?

Argo CD renders the chart with Helm templating and applies the output, so it does not create Helm release records, and rollbacks happen through Git. Flux has a `HelmRelease` resource that uses the Helm SDK to install and upgrade the chart in the cluster, so Helm release records do exist. Both let teams keep chart values in Git and deploy from there, which means the cluster state follows the repository.

# Advanced Questions (101-150)

## 101: How does Helm build the final values before rendering?

Helm merges values in a fixed order. It starts with the chart's `values.yaml`, then applies each `-f` file in the order given, then the `--set` flags. For subcharts, the parent's values for that subchart are merged on top of the subchart defaults, and `global` values are copied down. The merged map becomes `.Values` for every template in the chart and its subcharts.

## 102: How did Helm 3 decide what to change on an upgrade?

Helm 3 used a three-way strategic merge. It compared the manifest from the last release, the new manifest, and the live object in the cluster. Fields that Helm had set and removed from the new manifest were deleted. Fields that Helm never set, such as ones added by kubectl or an admission webhook, were left alone. This is why manual edits to fields the chart controls get reverted on the next upgrade.

## 103: How does Helm 4 server-side apply handle field ownership?

With server-side apply, each field is owned by a field manager, and the API server rejects changes that would overwrite a field owned by another manager unless the change is forced. Helm sets its own field manager name, so a value set by kubectl or a GitOps tool shows as a conflict rather than being silently overwritten. Helm 4 exposes flags to force ownership when that is the intent. Check the conflict messages carefully, because a forced apply can take over fields that another controller depends on.

## 104: What does a Helm release record contain?

Each revision stores the release object: the chart metadata, the user values, the rendered manifest, the hooks, the notes, the status and the revision number. The object is serialized as JSON, compressed and encoded before it is written to the storage backend. Because it holds the whole rendered manifest, a release record can be large, and the full chart is also stored in it.

## 105: How does Helm delete resources that are no longer in the chart?

On upgrade, Helm compares the old manifest with the new one. Any resource in the old manifest that is missing from the new manifest is deleted from the cluster. This is how removing a feature from a chart cleans up its Service or ConfigMap. Resources with the `helm.sh/resource-policy: keep` annotation are skipped by this cleanup.

## 106: What does the helm.sh/resource-policy keep annotation do?

When a resource has `helm.sh/resource-policy: keep`, Helm does not delete it on `helm uninstall`, and it does not delete it when it leaves the manifest on upgrade. Teams use it for PersistentVolumeClaims and anything that holds data they cannot afford to lose. The trade-off is that the resource stays behind and Helm no longer manages it, so someone has to clean it up by hand.

## 107: What error do you get when a resource already exists and belongs to another release?

Helm checks ownership annotations on each resource before it changes it. If the object has `meta.helm.sh/release-name` and `meta.helm.sh/release-namespace` labels for a different release, the install fails with an error about invalid ownership metadata. The fix is to remove the object and let Helm create it, or to adopt it by setting the annotations and labels to the new release.

## 108: How do you adopt an existing resource into a Helm release?

Add the Helm ownership labels and annotations to the object: `app.kubernetes.io/managed-by: Helm`, `meta.helm.sh/release-name` and `meta.helm.sh/release-namespace`. Then include the matching manifest in the chart, and run an upgrade or install. Helm then treats the object as part of the release. Check the diff first, because a wrong manifest can change a live resource.

```bash
kubectl label svc orders-api app.kubernetes.io/managed-by=Helm -n shop
kubectl annotate svc orders-api meta.helm.sh/release-name=orders-api meta.helm.sh/release-namespace=shop -n shop
```

## 109: How does --wait decide that a custom resource is ready?

Helm uses kstatus, which reads the `status` field of a resource and maps it to a generic state such as in progress, current, or failed. Built-in types like Deployments have known rules. For custom resources, kstatus falls back to conditions such as `Ready` or `Available` when they exist. If a CRD does not report status in a standard way, `--wait` can wait until the timeout, so it is worth checking the operator's status fields.

## 110: What limits does a large chart or release run into?

Each release record is saved as one Kubernetes object, and Kubernetes objects have a size limit of about 1 MiB. A large chart, many hooks or a very long history can push a Secret over that limit. The SQL storage driver avoids the limit by storing records in a database. Keeping `--history-max` low and splitting huge charts into smaller ones also helps.

## 111: What does pending-install or pending-upgrade mean on a release?

It means an operation started but did not finish, usually because the CLI was killed, the network dropped or a CI job was cancelled. Helm will refuse new operations on that release until the state is fixed. Check the last revision with `helm history`, make sure nothing is still running, then roll back to a good revision or uninstall and install again.

## 112: What happens when two upgrades of the same release run at the same time?

Helm does not hold a cluster-wide lock on a release. Two operations can read the same revision, and the second write can fail or create a confusing history. The fix is to serialize deploys in the pipeline, for example with a CI concurrency group keyed on the release name and namespace.

## 113: How do you design a chart for a multi-tenant cluster?

Install each tenant into its own namespace, with a ServiceAccount that has rights only in that namespace. Set ResourceQuota and LimitRange templates in the chart, and let the chart create the NetworkPolicy. Avoid cluster-scoped resources in tenant charts, since they need broader rights and make releases interfere with each other.

## 114: In what order does Helm install resources?

Helm sorts the rendered manifests by kind before applying them. Namespaces, ServiceAccounts, RBAC rules, ConfigMaps and Secrets come before workloads, and Services come before Deployments. Hooks run at their own points around that. Sorting prevents a Deployment from starting before the ConfigMap it mounts exists, but it does not understand your custom dependencies between resources.

## 115: How do hooks interact with --wait?

Helm waits for the resources of a hook to finish when the hook's event needs it. A pre-install Job must complete before the main resources are created, and a post-install hook is waited on before the release is marked as deployed. If a hook has no delete policy, it stays in the cluster, which can confuse later waits and make the next run fail on a name clash.

## 116: What should you check before moving a team from Helm 3 to Helm 4?

Helm 4 can manage releases that Helm 3 installed, so there is no forced data migration. The things to check are custom plugins (the plugin manifest changed), post-renderers (now plugins), CI scripts that depend on flags or output, RBAC rules that need the watch verb for kstatus, and any Go code that imports the Helm SDK. Test in a non-production cluster first, and pin the Helm version in CI so the change is deliberate.

## 117: How does the Go SDK import path change in Helm 4?

Helm 4 moved the Go module to `helm.sh/helm/v4`, so code that imports `helm.sh/helm/v3/...` has to change its import paths. The SDK was also marked as stable in Helm 4. Check the import paths and any functions whose signatures changed, since the compiler will report the mismatches.

## 118: How can a Node.js service use Helm?

There is no official Node.js SDK for Helm, so a service usually shells out to the `helm` CLI with `child_process` and parses JSON output. Many CLI commands support `--output json`, such as `helm list` and `helm status`. Run the CLI with a dedicated kubeconfig and a limited service account, and never pass user input straight into the command line.

```javascript
const { execFile } = require("node:child_process");
const { promisify } = require("node:util");
const run = promisify(execFile);

async function listReleases(namespace) {
  const { stdout } = await run("helm", ["list", "-n", namespace, "-o", "json"]);
  return JSON.parse(stdout);
}
```

## 119: What is the common mistake when logging in to an OCI registry for Helm?

Helm needs the same host name in the `oci://` reference and in the login command. If you log in to one host and pull from another, or log in with an IP address and pull with a DNS name, the pull fails with an authorization error. Use the registry hostname everywhere, and check the registry's docs for the token format it expects.

## 120: How do you sign and verify a chart?

Helm supports provenance files. `helm package --sign` creates a `.prov` file next to the archive using a GPG key, and `helm verify` checks it against a keyring. Many teams now sign OCI artifacts with Cosign or use registry digests instead, since those tools work with any artifact type. Whichever you choose, verify the signature in the deploy job before installing.

```bash
helm package ./orders-api --sign --key "release-bot" --keyring ~/.gnupg/secring.gpg
helm verify orders-api-0.4.0.tgz
```

## 121: Why is the tpl function a security risk?

`tpl` evaluates a string as a template, so any value that comes from users or from another system can run template actions. A value that includes a function call could read values the user should not see. Only pass trusted strings to `tpl`, and keep the chart's own values separate from anything that a user types in a UI.

## 122: How do you limit what a Helm deploy can do in a cluster?

Give the deploy job a ServiceAccount that has Role rights only in the target namespace. Avoid cluster-admin, since charts can create any resource type. Review the RBAC the chart needs, add a policy engine such as Kyverno or Gatekeeper to block risky manifests, and run `helm template` in CI so reviewers see the output.

## 123: How do Pod Security Standards affect a chart?

Namespaces with the `restricted` Pod Security label reject pods that run as root, allow privilege escalation or lack a seccomp profile. The chart should set a secure default `securityContext` that runs the Node.js app as a non-root user with a read-only root filesystem where possible. Users can then override it, but the safe default protects the common case.

```yaml
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
```

## 124: How do you upgrade CRDs that a chart ships?

Helm does not upgrade files in the `crds` folder, so a new CRD version never reaches the cluster through `helm upgrade`. Teams either apply the CRDs in a separate step with `kubectl apply --server-side`, or put them in a small chart of their own that is upgraded first. Check the CRD's conversion and storage versions before you change them, because existing objects must still be readable.

## 125: How do you handle a field that is immutable, like a Deployment selector?

The API server rejects changes to immutable fields, and a Helm upgrade fails with an error that says the field is immutable. The chart should avoid changing selectors, which means picking stable labels from the start. If you must change one, delete the old resource and recreate it, which causes downtime. `--force` does a delete and recreate for every resource that fails to patch, so use it only when you accept the downtime.

## 126: What does --force do in an upgrade?

When a patch fails, `--force` makes Helm delete the resource and create it again instead of updating it. This handles immutable fields but causes a short outage for workloads, and it also removes status, endpoints and other state held in the resource. Use it deliberately, not as a default fix.

## 127: How do you use null in values to remove a default?

Setting a key to `null` in an override file removes that key from the merged values, including keys from the chart defaults. This is how you turn off a default block like `ingress.annotations` without copying the whole parent map. Without `null`, a map from the override is merged with the defaults, so old keys still show up.

```yaml
ingress:
  annotations: null
```

## 128: What is the problem with functions like randAlphaNum in templates?

Functions like `randAlphaNum` or `genCA` return a new random value on every render. On an upgrade, the Secret then looks different, so Helm updates it and the app restarts or loses its credentials. Use `lookup` to reuse an existing value, or generate the secret outside the chart. Random values also make `helm template` output change on every run, which breaks GitOps diffs.

## 129: How does kubeVersion in Chart.yaml work?

`kubeVersion` holds a semantic version constraint, such as `>=1.27.0-0`. Helm checks it against the cluster version during install and upgrade, and fails early if the cluster is too old or too new. Use a constraint that matches the Kubernetes features the chart needs, and keep the `-0` suffix so pre-release clusters are accepted.

## 130: How do you keep one chart working across Kubernetes versions?

Use `.Capabilities.APIVersions.Has` to pick the right API version for a resource, and check the Kubernetes deprecation guide for removed versions. For example, `policy/v1beta1` PodDisruptionBudget was removed in Kubernetes 1.25, so a chart that hard-codes it fails on newer clusters. Test the chart against each Kubernetes version you support with kind in CI.

## 131: How do you handle a chart that supports many environments?

Keep one `values.yaml` with safe defaults, and one small override file per environment, such as `values-staging.yaml` and `values-prod.yaml`. Keep the overrides small, so the difference between environments is easy to read in a review. Avoid copying the whole values file for each environment, because drift between copies causes surprises.

## 132: How does Helm compare with Kustomize?

Helm uses Go templates and packages a versioned release, with install, upgrade and rollback commands and a release history. Kustomize patches plain YAML and has no release concept, so it is simple and easy to read but gives you no rollback. Many teams render a Helm chart with `helm template` and then apply Kustomize overlays on top of the output. Choose based on whether you need packaging and release tracking.

## 133: How do you check a chart for policy problems before installing it?

Render the chart with `helm template`, then pass the output to a validator such as kubeconform for schema checks and Kyverno or Conftest for policy rules. This runs in CI without a cluster. A second check with `helm install --dry-run=server` catches problems that only the live API server can see.

```bash
helm template orders-api ./orders-api -f values-prod.yaml | kubeconform -strict -summary -
```

## 134: How do you test a chart end to end in CI?

Create a kind cluster in the job, install the chart with `--wait --atomic`, run `helm test`, and check the logs of the failing pods if the install does not finish. Use `ct install` from chart-testing if the repository has many charts. Keep the test values small so the job stays fast.

## 135: What happens if a resource has a finalizer when you uninstall?

Helm deletes the object, but the object stays until its finalizer is removed by the controller that owns it. The uninstall can then hang or time out. Check the object with `kubectl get` to see its finalizers, and fix the controller before removing the finalizer by hand. Removing finalizers without understanding them can leave external resources such as cloud disks behind.

## 136: How do you deal with a release stuck in uninstalling?

First check whether a resource is stuck because of a finalizer or a hook that never finishes. Look at `helm status` and `kubectl get` on the resources, and fix the blocker if you can. If the blocker is a missing controller, install it again and retry the uninstall. Only use `--no-hooks` or delete the release record as a last step, since it leaves resources behind.

## 137: What does the --no-hooks flag do?

`--no-hooks` skips hook resources during install, upgrade or uninstall. Use it to recover from a hook that cannot run, for example a migration Job that points at a database that no longer exists. Skipping hooks can leave the database in the wrong state, so run the migration by hand afterward.

## 138: What is the risk of using randomly generated values with GitOps?

GitOps tools compare the rendered output with the live state. If the rendered output changes on every run, the tool sees drift all the time and keeps re-applying the same object. Stable values from `lookup` or from an external secret manager avoid this loop.

## 139: How do you structure a library chart shared by many teams?

Put the named templates for labels, names, probes and security defaults into a library chart with `type: library`. Application charts add it under `dependencies` and call its templates with `include`. Version the library carefully, because each change to a named template can change the output of every chart that uses it.

## 140: How do you keep a chart release process reliable across 40 teams?

Use semantic versioning for the chart, bump the chart version on every change, and publish a changelog. Keep `values.schema.json` strict, and mark breaking value changes in the changelog with a migration note. Run lint and unit tests in CI, and publish to an OCI registry with a signature. Deprecate old values for at least one release before you remove them.

## 141: Scenario: a production upgrade failed halfway and half the pods run the new version. What do you do?

First check `helm status` and `kubectl rollout status` to see what is running. If the new version is broken, roll back with `helm rollback` to the last good revision, which restores the old manifests. If the old version can no longer run with the database schema, the rollback alone is not enough, so decide on a fix forward. Collect the pod logs and events before you change anything else, so the cause is recorded before the next deploy.

## 142: Scenario: someone changed a Deployment with kubectl and the next Helm upgrade shows no change. Why?

Helm 3 compares the old manifest, the new manifest and the live object. If the chart's version of the field is the same as the old manifest and the live value was changed by kubectl, Helm sees a difference and reverts it. If the change was to a field the chart never set, Helm leaves it alone. Helm 4 with server-side apply shows a conflict instead of reverting silently. Either way, make the change in the chart or in values, not in the cluster.

## 143: Scenario: a team republished a chart with the same version but different content. What is the problem?

Helm and OCI registries identify charts by version, and the content behind a version tag can change. Two clusters can end up with different manifests for the same version, and rollbacks restore the wrong content. The fix is to never reuse a version, bump the chart version on every change, and pin by digest in production when possible.

## 144: Scenario: you need a one-off migration before every rollout across three environments. What do you choose?

A pre-upgrade hook Job is the simplest choice. It runs once per upgrade before new pods start, and it fails the upgrade if the migration fails. An init container runs once per pod, so it would run the migration three times for three replicas unless you add a lock. A separate release for migrations gives you more control but more moving parts. Pick the hook for most Node.js apps, and make the migration backward compatible.

## 145: What is the trade-off between hooks and init containers for migrations?

Hooks run once per release and they are not tied to the pods, so they suit schema changes. Init containers run inside every pod and need a lock or an idempotent migration to be safe with many replicas. Hooks are harder to see in `kubectl get pods`, and they can run even when the new pods never start. Pick the one that matches how often the migration should run.

## 146: How do you test a rollback before you need it?

Install the previous chart version and the current version into a staging namespace, then run `helm rollback` between them. Check that the app still works and that the database is compatible in both directions. Add the rollback test to the release checklist, since a rollback that has never run often fails when it matters.

## 147: How do you use Helm with canary releases?

Helm does not split traffic, so canaries need a tool on top. Teams use Argo Rollouts or Flagger, which read the Deployment and manage the traffic shift, or they run a second release with a small replica count behind a shared Service. Keep the canary logic out of the chart templates where it is hard to test, and document how the traffic is split.

## 148: How does a Helm chart repository become a security risk?

Charts can run any resource, including privileged Pods and cluster-wide RBAC, so a bad chart is as risky as a bad container image. Check the source before you add a repository, pin versions, use OCI digests in production, and review the rendered manifests. Mirror approved charts into an internal registry so the cluster does not pull from the internet directly.

## 149: How do you find out what a chart will change before a live upgrade?

Render the new chart with the production values, then diff the output against the current manifest with `helm get manifest`. The helm-diff plugin does this in one step. Combine that with `helm upgrade --dry-run=server` for admission checks that only the live cluster can do. Review the diff with the team, especially for deleted resources and selector changes.

## 150: What makes a Helm chart easy to operate over time?

A good chart has clear defaults, a strict values schema, and labels that follow the recommended standard. It supports the common overrides, like image tags, resources and ingress, and keeps the rest of the Kubernetes spec reachable with a simple escape hatch such as extra env or annotations. It has tests in CI, a changelog, and a documented upgrade path. Operators can then upgrade it without reading the templates.
