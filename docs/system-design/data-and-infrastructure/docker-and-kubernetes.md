# System Design with Docker and Kubernetes Interview Questions and Answers

_Last updated: December 13, 2026_

This file has 150 questions on designing, scaling and operating containerized systems with Docker and Kubernetes: 50 easy, 50 moderate and 50 advanced. It is a system design view of the technology, so the answers focus on architecture, scaling, failure modes and trade-offs rather than syntax. The answers target Kubernetes 1.35 and later (in-place Pod resize is stable there), Gateway API v1.5, and current Docker Engine with BuildKit. Code examples use YAML, Dockerfiles and JavaScript with Node.js.

## Table of Contents

- [Easy Questions (1-50)](#easy-questions-1-50)
- [Moderate Questions (51-100)](#moderate-questions-51-100)
- [Advanced Questions (101-150)](#advanced-questions-101-150)

### Easy Questions (1-50)

- [1: What is the difference between a Docker image and a container?](#1-what-is-the-difference-between-a-docker-image-and-a-container)
- [2: Why would you containerize a service instead of deploying it straight to a VM?](#2-why-would-you-containerize-a-service-instead-of-deploying-it-straight-to-a-vm)
- [3: What is a Kubernetes Pod, and why is it the smallest deployable unit?](#3-what-is-a-kubernetes-pod-and-why-is-it-the-smallest-deployable-unit)
- [4: What is a container orchestrator, and what problems does Kubernetes solve for a system?](#4-what-is-a-container-orchestrator-and-what-problems-does-kubernetes-solve-for-a-system)
- [5: What is the difference between a stateless and a stateful workload?](#5-what-is-the-difference-between-a-stateless-and-a-stateful-workload)
- [6: Which workloads suit a Deployment, and which do not?](#6-which-workloads-suit-a-deployment-and-which-do-not)
- [7: What does a Deployment give you that a bare Pod does not?](#7-what-does-a-deployment-give-you-that-a-bare-pod-does-not)
- [8: What is a ReplicaSet, and how does a Deployment use it?](#8-what-is-a-replicaset-and-how-does-a-deployment-use-it)
- [9: What is a StatefulSet, and what guarantees does it provide?](#9-what-is-a-statefulset-and-what-guarantees-does-it-provide)
- [10: When would you use a Job or a CronJob instead of a Deployment?](#10-when-would-you-use-a-job-or-a-cronjob-instead-of-a-deployment)
- [11: What is a DaemonSet, and what is a typical use case?](#11-what-is-a-daemonset-and-what-is-a-typical-use-case)
- [12: What is a Kubernetes Service, and why do Pods need one?](#12-what-is-a-kubernetes-service-and-why-do-pods-need-one)
- [13: What are the main Service types, and when do you use each?](#13-what-are-the-main-service-types-and-when-do-you-use-each)
- [14: How does service discovery work inside a cluster?](#14-how-does-service-discovery-work-inside-a-cluster)
- [15: What is the difference between a Service and an Ingress?](#15-what-is-the-difference-between-a-service-and-an-ingress)
- [16: What is the Gateway API, and how does it relate to Ingress?](#16-what-is-the-gateway-api-and-how-does-it-relate-to-ingress)
- [17: What are labels and selectors, and why do they matter?](#17-what-are-labels-and-selectors-and-why-do-they-matter)
- [18: What is a liveness probe, and what happens when it fails?](#18-what-is-a-liveness-probe-and-what-happens-when-it-fails)
- [19: What is a readiness probe, and how is it different from liveness?](#19-what-is-a-readiness-probe-and-how-is-it-different-from-liveness)
- [20: What is a startup probe, and when do you need one?](#20-what-is-a-startup-probe-and-when-do-you-need-one)
- [21: Why should a container image be small, and how do you keep it small?](#21-why-should-a-container-image-be-small-and-how-do-you-keep-it-small)
- [22: What is a multi-stage Docker build, and why use one?](#22-what-is-a-multi-stage-docker-build-and-why-use-one)
- [23: Why should containers avoid running as root, and how do you enforce it?](#23-why-should-containers-avoid-running-as-root-and-how-do-you-enforce-it)
- [24: What are requests and limits in a Pod spec, and how does the scheduler use them?](#24-what-are-requests-and-limits-in-a-pod-spec-and-how-does-the-scheduler-use-them)
- [25: What is the practical difference between CPU limits and memory limits?](#25-what-is-the-practical-difference-between-cpu-limits-and-memory-limits)
- [26: What is a ConfigMap, and how do you pass its values into a container?](#26-what-is-a-configmap-and-how-do-you-pass-its-values-into-a-container)
- [27: What is a Secret, and what should you not assume about its security by default?](#27-what-is-a-secret-and-what-should-you-not-assume-about-its-security-by-default)
- [28: What is a namespace, and what is it used for?](#28-what-is-a-namespace-and-what-is-it-used-for)
- [29: What is the Horizontal Pod Autoscaler, and what does it scale on?](#29-what-is-the-horizontal-pod-autoscaler-and-what-does-it-scale-on)
- [30: What is the Vertical Pod Autoscaler?](#30-what-is-the-vertical-pod-autoscaler)
- [31: What is the difference between horizontal and vertical scaling for containers?](#31-what-is-the-difference-between-horizontal-and-vertical-scaling-for-containers)
- [32: What is a rolling update, and what controls its speed?](#32-what-is-a-rolling-update-and-what-controls-its-speed)
- [33: What is a PodDisruptionBudget?](#33-what-is-a-poddisruptionbudget)
- [34: What is the difference between node affinity and pod anti-affinity?](#34-what-is-the-difference-between-node-affinity-and-pod-anti-affinity)
- [35: What are taints and tolerations?](#35-what-are-taints-and-tolerations)
- [36: What is a PersistentVolume, and how does a PersistentVolumeClaim use it?](#36-what-is-a-persistentvolume-and-how-does-a-persistentvolumeclaim-use-it)
- [37: What is a StorageClass?](#37-what-is-a-storageclass)
- [38: What is the difference between Docker volumes and bind mounts?](#38-what-is-the-difference-between-docker-volumes-and-bind-mounts)
- [39: What is the Dockerfile HEALTHCHECK instruction, and how does it differ from a Kubernetes probe?](#39-what-is-the-dockerfile-healthcheck-instruction-and-how-does-it-differ-from-a-kubernetes-probe)
- [40: What is a Helm chart, and why do teams use it?](#40-what-is-a-helm-chart-and-why-do-teams-use-it)
- [41: What is a container registry, and what should a CI pipeline do with images?](#41-what-is-a-container-registry-and-what-should-a-ci-pipeline-do-with-images)
- [42: What do the control plane components and the kubelet do?](#42-what-do-the-control-plane-components-and-the-kubelet-do)
- [43: What is an Ingress controller?](#43-what-is-an-ingress-controller)
- [44: Why should you tag images with unique values instead of latest?](#44-why-should-you-tag-images-with-unique-values-instead-of-latest)
- [45: What happens to a Pod during a graceful shutdown?](#45-what-happens-to-a-pod-during-a-graceful-shutdown)
- [46: What is terminationGracePeriodSeconds used for?](#46-what-is-terminationgraceperiodseconds-used-for)
- [47: When is Docker Compose a better choice than Kubernetes?](#47-when-is-docker-compose-a-better-choice-than-kubernetes)
- [48: What is a sidecar container?](#48-what-is-a-sidecar-container)
- [49: What is an init container?](#49-what-is-an-init-container)
- [50: What is a service mesh, and when is it not needed?](#50-what-is-a-service-mesh-and-when-is-it-not-needed)

### Moderate Questions (51-100)

- [51: How do you order Dockerfile layers to get good build cache hits?](#51-how-do-you-order-dockerfile-layers-to-get-good-build-cache-hits)
- [52: How do you make a Node.js app shut down cleanly in a container?](#52-how-do-you-make-a-nodejs-app-shut-down-cleanly-in-a-container)
- [53: How do you choose the replica count for a stateless service?](#53-how-do-you-choose-the-replica-count-for-a-stateless-service)
- [54: How do maxSurge and maxUnavailable change a rolling update?](#54-how-do-maxsurge-and-maxunavailable-change-a-rolling-update)
- [55: How do blue-green deployments work on Kubernetes?](#55-how-do-blue-green-deployments-work-on-kubernetes)
- [56: How do you run a canary release with Gateway API or a service mesh?](#56-how-do-you-run-a-canary-release-with-gateway-api-or-a-service-mesh)
- [57: How would you do a canary deployment with only plain Kubernetes objects, and what are the limits?](#57-how-would-you-do-a-canary-deployment-with-only-plain-kubernetes-objects-and-what-are-the-limits)
- [58: How do you roll back a bad Deployment?](#58-how-do-you-roll-back-a-bad-deployment)
- [59: How should you manage configuration that differs between environments?](#59-how-should-you-manage-configuration-that-differs-between-environments)
- [60: How do you get secrets into Pods safely?](#60-how-do-you-get-secrets-into-pods-safely)
- [61: How do you set resource requests and limits for a Node.js service?](#61-how-do-you-set-resource-requests-and-limits-for-a-nodejs-service)
- [62: Why does a Node.js process ignore container memory limits, and how do you fix it?](#62-why-does-a-nodejs-process-ignore-container-memory-limits-and-how-do-you-fix-it)
- [63: How does the HPA compute its target, and why does it need a CPU request?](#63-how-does-the-hpa-compute-its-target-and-why-does-it-need-a-cpu-request)
- [64: How do you scale a Deployment on custom or external metrics?](#64-how-do-you-scale-a-deployment-on-custom-or-external-metrics)
- [65: What is KEDA, and how is it different from the HPA?](#65-what-is-keda-and-how-is-it-different-from-the-hpa)
- [66: How do you scale a queue worker to zero with KEDA?](#66-how-do-you-scale-a-queue-worker-to-zero-with-keda)
- [67: How do you write liveness and readiness probes for a Node.js API that uses a database?](#67-how-do-you-write-liveness-and-readiness-probes-for-a-nodejs-api-that-uses-a-database)
- [68: What mistakes with liveness probes cause restart loops?](#68-what-mistakes-with-liveness-probes-cause-restart-loops)
- [69: How does a readiness probe affect Service endpoints during a rollout?](#69-how-does-a-readiness-probe-affect-service-endpoints-during-a-rollout)
- [70: How do you run database migrations as part of a deployment safely?](#70-how-do-you-run-database-migrations-as-part-of-a-deployment-safely)
- [71: How do you run a CronJob safely?](#71-how-do-you-run-a-cronjob-safely)
- [72: How do you choose between a StatefulSet and a managed database?](#72-how-do-you-choose-between-a-statefulset-and-a-managed-database)
- [73: What are headless Services, and how do StatefulSets use them?](#73-what-are-headless-services-and-how-do-statefulsets-use-them)
- [74: What happens to a Pod's persistent volume when the Pod moves to another node?](#74-what-happens-to-a-pods-persistent-volume-when-the-pod-moves-to-another-node)
- [75: How does Ingress TLS termination work, and where should certificates live?](#75-how-does-ingress-tls-termination-work-and-where-should-certificates-live)
- [76: How do you split traffic between two versions of a service through a route?](#76-how-do-you-split-traffic-between-two-versions-of-a-service-through-a-route)
- [77: How do you expose a service to the internet with rate limiting and authentication at the edge?](#77-how-do-you-expose-a-service-to-the-internet-with-rate-limiting-and-authentication-at-the-edge)
- [78: How do NetworkPolicies work, and how do you apply a default deny?](#78-how-do-networkpolicies-work-and-how-do-you-apply-a-default-deny)
- [79: How do you isolate tenants with namespaces, quotas and policies?](#79-how-do-you-isolate-tenants-with-namespaces-quotas-and-policies)
- [80: How do ResourceQuota and LimitRange differ?](#80-how-do-resourcequota-and-limitrange-differ)
- [81: How do you debug a Pod stuck in Pending, CrashLoopBackOff or ImagePullBackOff?](#81-how-do-you-debug-a-pod-stuck-in-pending-crashloopbackoff-or-imagepullbackoff)
- [82: How do you debug a Service that has no endpoints?](#82-how-do-you-debug-a-service-that-has-no-endpoints)
- [83: How do kubectl logs, describe and events help in troubleshooting?](#83-how-do-kubectl-logs-describe-and-events-help-in-troubleshooting)
- [84: How do you spread Pods across availability zones?](#84-how-do-you-spread-pods-across-availability-zones)
- [85: How do topology spread constraints compare to pod anti-affinity?](#85-how-do-topology-spread-constraints-compare-to-pod-anti-affinity)
- [86: How does a node drain work with PodDisruptionBudgets?](#86-how-does-a-node-drain-work-with-poddisruptionbudgets)
- [87: What does a service mesh provide that a Service does not?](#87-what-does-a-service-mesh-provide-that-a-service-does-not)
- [88: What are the costs and risks of a service mesh such as Istio or Linkerd?](#88-what-are-the-costs-and-risks-of-a-service-mesh-such-as-istio-or-linkerd)
- [89: How do you implement retries and timeouts for service-to-service calls?](#89-how-do-you-implement-retries-and-timeouts-for-service-to-service-calls)
- [90: How do you size a node pool and choose instance types?](#90-how-do-you-size-a-node-pool-and-choose-instance-types)
- [91: What is cluster autoscaling, and how does it interact with the HPA?](#91-what-is-cluster-autoscaling-and-how-does-it-interact-with-the-hpa)
- [92: How do you avoid CPU throttling caused by CPU limits?](#92-how-do-you-avoid-cpu-throttling-caused-by-cpu-limits)
- [93: How do you use BuildKit features such as cache mounts and secrets?](#93-how-do-you-use-buildkit-features-such-as-cache-mounts-and-secrets)
- [94: How do you build multi-architecture images for amd64 and arm64?](#94-how-do-you-build-multi-architecture-images-for-amd64-and-arm64)
- [95: How do you handle image supply chain security?](#95-how-do-you-handle-image-supply-chain-security)
- [96: How do you make a deployment reproducible and GitOps-friendly?](#96-how-do-you-make-a-deployment-reproducible-and-gitops-friendly)
- [97: What is GitOps, and how do Argo CD and Flux reconcile cluster state?](#97-what-is-gitops-and-how-do-argo-cd-and-flux-reconcile-cluster-state)
- [98: How do you separate feature releases from code deployments?](#98-how-do-you-separate-feature-releases-from-code-deployments)
- [99: How do you handle long-running background jobs during a deploy?](#99-how-do-you-handle-long-running-background-jobs-during-a-deploy)
- [100: How do you monitor a Kubernetes service, and which signals matter?](#100-how-do-you-monitor-a-kubernetes-service-and-which-signals-matter)

### Advanced Questions (101-150)

- [101: Design a containerized platform for a multi-tenant SaaS. How do you isolate tenants?](#101-design-a-containerized-platform-for-a-multi-tenant-saas-how-do-you-isolate-tenants)
- [102: Design the scaling architecture for an API that spikes 50x during a sale.](#102-design-the-scaling-architecture-for-an-api-that-spikes-50x-during-a-sale)
- [103: How do you design a stateful database on Kubernetes, and when is that a bad idea?](#103-how-do-you-design-a-stateful-database-on-kubernetes-and-when-is-that-a-bad-idea)
- [104: How do you achieve high availability across zones for workloads and the control plane?](#104-how-do-you-achieve-high-availability-across-zones-for-workloads-and-the-control-plane)
- [105: How do you design multi-region Kubernetes for disaster recovery?](#105-how-do-you-design-multi-region-kubernetes-for-disaster-recovery)
- [106: What are RPO and RTO, and how do you achieve them with Kubernetes backups?](#106-what-are-rpo-and-rto-and-how-do-you-achieve-them-with-kubernetes-backups)
- [107: How do you back up and restore cluster state and persistent volumes?](#107-how-do-you-back-up-and-restore-cluster-state-and-persistent-volumes)
- [108: Why does etcd health determine the health of the whole cluster?](#108-why-does-etcd-health-determine-the-health-of-the-whole-cluster)
- [109: How do scheduler and kubelet decisions affect tail latency?](#109-how-do-scheduler-and-kubelet-decisions-affect-tail-latency)
- [110: What causes OOMKilled, and how do you tell it apart from eviction?](#110-what-causes-oomkilled-and-how-do-you-tell-it-apart-from-eviction)
- [111: How do cgroups relate to container CPU and memory limits?](#111-how-do-cgroups-relate-to-container-cpu-and-memory-limits)
- [112: How do you prevent cascading failures and retry storms in a microservice mesh?](#112-how-do-you-prevent-cascading-failures-and-retry-storms-in-a-microservice-mesh)
- [113: How do kube-proxy and eBPF dataplanes route Service traffic, and where are the limits?](#113-how-do-kube-proxy-and-ebpf-dataplanes-route-service-traffic-and-where-are-the-limits)
- [114: How does DNS scaling affect a large cluster, and how do you fix ndots and conntrack issues?](#114-how-does-dns-scaling-affect-a-large-cluster-and-how-do-you-fix-ndots-and-conntrack-issues)
- [115: How do you secure the path from Pods to the API server?](#115-how-do-you-secure-the-path-from-pods-to-the-api-server)
- [116: What are Pod Security Standards, and how do you enforce them?](#116-what-are-pod-security-standards-and-how-do-you-enforce-them)
- [117: How do admission controllers and policy engines fit in?](#117-how-do-admission-controllers-and-policy-engines-fit-in)
- [118: How do you harden the container runtime?](#118-how-do-you-harden-the-container-runtime)
- [119: How do you design a secrets lifecycle with rotation and short-lived credentials?](#119-how-do-you-design-a-secrets-lifecycle-with-rotation-and-short-lived-credentials)
- [120: What is a supply chain attack on container images, and how do you defend against it?](#120-what-is-a-supply-chain-attack-on-container-images-and-how-do-you-defend-against-it)
- [121: How do you roll out a risky change across a large fleet of clusters?](#121-how-do-you-roll-out-a-risky-change-across-a-large-fleet-of-clusters)
- [122: How do you handle a node failure or zone outage for a stateful system?](#122-how-do-you-handle-a-node-failure-or-zone-outage-for-a-stateful-system)
- [123: How do you use topology and node pools to protect a quorum workload?](#123-how-do-you-use-topology-and-node-pools-to-protect-a-quorum-workload)
- [124: Design a job-processing pipeline on Kubernetes with KEDA, queues and idempotency.](#124-design-a-job-processing-pipeline-on-kubernetes-with-keda-queues-and-idempotency)
- [125: How do you handle poison messages and dead-letter queues in a containerized worker?](#125-how-do-you-handle-poison-messages-and-dead-letter-queues-in-a-containerized-worker)
- [126: How do you scale Kubernetes controllers and operators, and what is the reconcile loop?](#126-how-do-you-scale-kubernetes-controllers-and-operators-and-what-is-the-reconcile-loop)
- [127: How do you write a custom resource and controller, and when is it worth it?](#127-how-do-you-write-a-custom-resource-and-controller-and-when-is-it-worth-it)
- [128: What does multi-tenancy cost with namespaces compared to separate clusters, and when do you pick each?](#128-what-does-multi-tenancy-cost-with-namespaces-compared-to-separate-clusters-and-when-do-you-pick-each)
- [129: How do you run GPU or specialized hardware workloads on Kubernetes?](#129-how-do-you-run-gpu-or-specialized-hardware-workloads-on-kubernetes)
- [130: How do you run service discovery across multiple clusters?](#130-how-do-you-run-service-discovery-across-multiple-clusters)
- [131: How do you reduce cold start time for autoscaled containers?](#131-how-do-you-reduce-cold-start-time-for-autoscaled-containers)
- [132: How do you tune image pull time and node startup for fast scale-out?](#132-how-do-you-tune-image-pull-time-and-node-startup-for-fast-scale-out)
- [133: How do you reason about cluster cost and reduce waste?](#133-how-do-you-reason-about-cluster-cost-and-reduce-waste)
- [134: What causes a rolling update to get stuck, and how do you diagnose it?](#134-what-causes-a-rolling-update-to-get-stuck-and-how-do-you-diagnose-it)
- [135: How do you handle clock skew, timeouts and leader election in controllers?](#135-how-do-you-handle-clock-skew-timeouts-and-leader-election-in-controllers)
- [136: What happens during an in-place Pod resize, and what are its limits?](#136-what-happens-during-an-in-place-pod-resize-and-what-are-its-limits)
- [137: How do you design observability for a containerized system at scale?](#137-how-do-you-design-observability-for-a-containerized-system-at-scale)
- [138: Design a zero-downtime migration of a monolith into containers on Kubernetes.](#138-design-a-zero-downtime-migration-of-a-monolith-into-containers-on-kubernetes)
- [139: Design a blue-green cutover for a stateful service with a database schema change.](#139-design-a-blue-green-cutover-for-a-stateful-service-with-a-database-schema-change)
- [140: How do you handle long-lived WebSocket or gRPC connections during rolling deploys and scale-in?](#140-how-do-you-handle-long-lived-websocket-or-grpc-connections-during-rolling-deploys-and-scale-in)
- [141: What are the failure modes of a readiness probe that depends on a downstream service?](#141-what-are-the-failure-modes-of-a-readiness-probe-that-depends-on-a-downstream-service)
- [142: How do you isolate noisy neighbors and protect latency-sensitive workloads on a shared node?](#142-how-do-you-isolate-noisy-neighbors-and-protect-latency-sensitive-workloads-on-a-shared-node)
- [143: How do you design disaster recovery drills, and what do you test?](#143-how-do-you-design-disaster-recovery-drills-and-what-do-you-test)
- [144: What are the trade-offs of running Kubernetes yourself versus a managed service?](#144-what-are-the-trade-offs-of-running-kubernetes-yourself-versus-a-managed-service)
- [145: How do you handle the Ingress NGINX retirement and move to Gateway API?](#145-how-do-you-handle-the-ingress-nginx-retirement-and-move-to-gateway-api)
- [146: How would you design an autoscaling policy for a bursty queue-based system with a cost limit?](#146-how-would-you-design-an-autoscaling-policy-for-a-bursty-queue-based-system-with-a-cost-limit)
- [147: How do you troubleshoot an intermittent 502 or 504 at the edge?](#147-how-do-you-troubleshoot-an-intermittent-502-or-504-at-the-edge)
- [148: How does PID 1 signal handling affect shutdown and zombie processes?](#148-how-does-pid-1-signal-handling-affect-shutdown-and-zombie-processes)
- [149: How do you design a platform team's guardrails for developers deploying to Kubernetes?](#149-how-do-you-design-a-platform-teams-guardrails-for-developers-deploying-to-kubernetes)
- [150: Scenario: a payment service loses requests during deploys. Walk through your diagnosis and fix.](#150-scenario-a-payment-service-loses-requests-during-deploys-walk-through-your-diagnosis-and-fix)

---

# Easy Questions (1-50)

## 1: What is the difference between a Docker image and a container?

An image is a read-only, layered filesystem plus metadata such as the default command, environment variables and exposed ports. It is the build artifact you store in a registry. A container is a running instance of an image. Docker adds a thin writable layer on top and isolates the process with Linux namespaces and cgroups. Many containers can be started from one image, and the image itself never changes after it is built.

## 2: Why would you containerize a service instead of deploying it straight to a VM?

A container image packages the app with its runtime and dependencies, so the same artifact runs in development, CI and production. That removes most "works on my machine" problems. Containers start in seconds and pack more densely than VMs because they share the host kernel. The cost is an extra build pipeline, a registry, and a platform to run them. For one small app on one server, a plain deployment may still be simpler.

## 3: What is a Kubernetes Pod, and why is it the smallest deployable unit?

A Pod is one or more containers that share a network namespace (one IP address, reachable through localhost), storage volumes and a lifecycle. They are scheduled together onto the same node. Helper containers such as log shippers are added as extra containers in the same Pod. Kubernetes manages Pods, not individual containers, because containers that must run together need to be placed together. Pods are disposable, so the rest of the system should never depend on a Pod's IP address.

## 4: What is a container orchestrator, and what problems does Kubernetes solve for a system?

An orchestrator takes a desired state (for example, "five replicas of this image, each with 500 MB of memory") and keeps the cluster matching it. Kubernetes places Pods on nodes based on resource fit, restarts failed containers, replaces Pods when nodes die, performs rolling updates, scales workloads, and gives Pods stable service names and load balancing. It also injects configuration and secrets. The trade-off is operational complexity: the control plane, etcd and networking all become part of your system to run and monitor.

## 5: What is the difference between a stateless and a stateful workload?

A stateless workload keeps no data on the instance that must survive a restart. Any replica can serve any request, so replicas can be replaced, moved or scaled freely. A stateful workload keeps data or identity that matters: a database node, a message broker, or a service that stores files on local disk. It needs a stable network identity and storage that follows the same identity. The design rule is to push state into managed stores where possible and keep the compute layer stateless.

## 6: Which workloads suit a Deployment, and which do not?

A Deployment suits stateless services such as HTTP APIs, web frontends and queue workers that do not need a fixed identity. It is the default choice for most application code. It is a poor fit for databases and clustered systems that need stable names and per-replica storage (use a StatefulSet), for one-off tasks (use a Job), and for agents that must run on every node (use a DaemonSet).

## 7: What does a Deployment give you that a bare Pod does not?

A bare Pod is not rescheduled if its node fails, and nothing keeps a fixed number of copies running. A Deployment declares a replica count and a Pod template, and its controller keeps that many Pods running on healthy nodes. It also performs rolling updates, keeps a revision history so you can roll back, and supports pausing a rollout. Those features are why you almost never create bare Pods in production.

## 8: What is a ReplicaSet, and how does a Deployment use it?

A ReplicaSet ensures that a given number of Pods matching a label selector exist. A Deployment creates one ReplicaSet for each distinct Pod template it has had. During a rollout, the Deployment scales the new ReplicaSet up and the old one down, according to the update strategy. You rarely manage a ReplicaSet directly. Knowing it exists helps when you read `kubectl get rs` output during a rollout or a rollback.

## 9: What is a StatefulSet, and what guarantees does it provide?

A StatefulSet runs Pods with stable names (`app-0`, `app-1`, and so on), a stable DNS name through a headless Service, and a PersistentVolumeClaim per Pod from `volumeClaimTemplates`. Those claims stay bound to the same ordinal when the Pod is rescheduled. By default, Pods are created and deleted in order. A StatefulSet gives stable identity and storage, but it does not make the application clustered. The application still has to handle replication, leader election and failover itself.

## 10: When would you use a Job or a CronJob instead of a Deployment?

A Job runs a Pod until it completes successfully, for example a data import, a schema migration or a report generation. You set `completions`, `parallelism` and `backoffLimit` to control the work. A CronJob creates Jobs on a schedule. A Deployment is wrong for these tasks because it restarts a container that exits, so a finished task would loop forever.

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: nightly-report
spec:
  schedule: "0 2 * * *"
  concurrencyPolicy: Forbid
  jobTemplate:
    spec:
      backoffLimit: 2
      template:
        spec:
          restartPolicy: Never
          containers:
            - name: report
              image: registry.example.com/reports:1.4.0
```

## 11: What is a DaemonSet, and what is a typical use case?

A DaemonSet runs one Pod on every node, or on every node that matches a selector. Typical uses are log collectors, node metrics exporters and network plugin agents. When a new node joins the cluster, the DaemonSet controller adds its Pod automatically. This suits per-node infrastructure, not application workloads that should scale independently of the node count.

## 12: What is a Kubernetes Service, and why do Pods need one?

A Service gives a set of Pods a stable virtual IP and DNS name. It selects Pods by labels and sends traffic only to Pods that are ready. Pods are replaced often and their IPs change, so clients must not connect to Pod IPs directly. Callers use the Service name, and the cluster's dataplane spreads connections across the healthy endpoints behind it.

## 13: What are the main Service types, and when do you use each?

`ClusterIP` (the default) is reachable only inside the cluster. `NodePort` opens the same port on every node, by default in the 30000 to 32767 range. `LoadBalancer` asks the cloud provider for an external load balancer and builds on the other two. `ExternalName` returns a CNAME record and does no proxying. A headless Service (`clusterIP: None`) returns the Pod IPs directly in DNS, which StatefulSets and client-side load balancing use.

## 14: How does service discovery work inside a cluster?

CoreDNS runs in the cluster and resolves names such as `orders.shop.svc.cluster.local` to the Service's ClusterIP. For a headless Service it returns the individual Pod addresses. Clients use the name and let DNS and the dataplane do the rest. Older clusters also injected environment variables for each Service, but those only exist for Pods started after the Service, so applications should rely on DNS instead.

## 15: What is the difference between a Service and an Ingress?

A Service works at layer 4 (TCP or UDP) and gives Pods a stable address. An Ingress works at layer 7 for HTTP and HTTPS: it routes by host name and path, and it can terminate TLS at the edge. An Ingress does nothing without an Ingress controller that implements it. The Ingress NGINX controller was retired in March 2026, so new designs should use the Gateway API instead.

## 16: What is the Gateway API, and how does it relate to Ingress?

The Gateway API is the successor to Ingress, with resources split by role. A `GatewayClass` is owned by the infrastructure provider. A `Gateway` defines listeners and is typically owned by the platform team. `HTTPRoute`, `GRPCRoute` and `TCPRoute` are owned by application teams and attach to a Gateway. A `ReferenceGrant` allows a route in one namespace to use a resource in another. HTTPRoute has been GA since Gateway API v1.0 (October 2023), and the project's latest release line at the time of writing is v1.5.

## 17: What are labels and selectors, and why do they matter?

Labels are key-value pairs attached to objects. Selectors query them. A Deployment's selector must match the labels on its Pod template, and that selector cannot be changed after creation. A Service routes to Pods whose labels match its selector. If the labels drift, a Service ends up with no endpoints and traffic fails quietly. Keep labels stable and meaningful, and avoid putting high-cardinality values such as user IDs in them, since monitoring systems treat them as metric dimensions.

## 18: What is a liveness probe, and what happens when it fails?

A liveness probe checks whether a container is still working. The kubelet runs it on a schedule. After `failureThreshold` consecutive failures, the kubelet restarts the container, and repeated restarts add back-off, which shows up as `CrashLoopBackOff`. The probe should detect a stuck process, such as a deadlocked event loop, and should not check downstream dependencies. If it does, a database outage restarts every app pod and makes the outage worse.

## 19: What is a readiness probe, and how is it different from liveness?

A readiness probe decides whether a Pod should receive traffic. When it fails, the Pod is removed from the Service's endpoints, but the container is not restarted. Use it to hold traffic back while the app warms up or while it cannot serve requests yet. A readiness probe that depends on a shared database makes every replica unready at once when the database slows down, so design it carefully.

## 20: What is a startup probe, and when do you need one?

A startup probe holds off the liveness and readiness probes until it succeeds once. It suits applications with slow starts, such as JVM services or apps that load large caches at boot. Without it, a liveness probe with a short timeout kills the container before it is ready, which causes a restart loop. Once the startup probe passes, the normal probes take over with their own tighter timings.

## 21: Why should a container image be small, and how do you keep it small?

Smaller images have a smaller attack surface, fewer packages to scan and patch, and faster pulls. Pulls matter during scale-out, when new nodes need the image before a Pod can start. Use a slim or distroless base image, install only production dependencies, add a `.dockerignore` file so the build context stays small, and pin base image versions so updates are deliberate. Alpine is small, but it uses musl libc, which can behave differently for some native Node.js modules.

## 22: What is a multi-stage Docker build, and why use one?

A multi-stage build uses one stage with build tools and dev dependencies, then copies only the output into a clean final stage. The final image does not contain compilers, test tools or source code.

```dockerfile
FROM node:22-slim AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:22-slim
WORKDIR /app
ENV NODE_ENV=production
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
CMD ["node", "dist/server.js"]
```

## 23: Why should containers avoid running as root, and how do you enforce it?

If an attacker escapes the application, a root process has more ways to damage the container and the host. Set a non-root `USER` in the Dockerfile (the official Node.js images include a `node` user), and enforce it in Kubernetes with `runAsNonRoot: true` and `allowPrivilegeEscalation: false` in the security context. Setting `readOnlyRootFilesystem: true` also limits what an attacker can write. The Pod Security Standards "restricted" profile checks for these settings at admission time.

## 24: What are requests and limits in a Pod spec, and how does the scheduler use them?

A request is the amount of CPU and memory the scheduler reserves for the container when it picks a node. A Pod is placed only on a node with enough unreserved capacity for its requests. A limit is the maximum the container may use at runtime. The scheduler ignores limits when it places a Pod. Requests also set the baseline for the HPA's CPU utilization percentage, so a missing CPU request makes autoscaling behave unpredictably.

## 25: What is the practical difference between CPU limits and memory limits?

CPU is compressible. When a container reaches its CPU limit, the kernel throttles it within each CFS period (100 ms by default), so requests slow down and latency rises without any error. Memory is not compressible. A container that exceeds its memory limit is killed with an OOM kill and restarted. In practice, always set memory requests and limits, and decide deliberately about CPU limits, since tight CPU limits often cause throttling that looks like slow code.

## 26: What is a ConfigMap, and how do you pass its values into a container?

A ConfigMap stores non-secret configuration as key-value pairs or whole files. A container can read them as environment variables with `envFrom` or `env[].valueFrom`, or mount them as files in a volume. Mounted files update in place when the ConfigMap changes, but environment variables do not, so a Pod must restart to see new environment values. Many teams add a hash of the ConfigMap to the Pod template so that a change triggers a rolling update.

## 27: What is a Secret, and what should you not assume about its security by default?

A Secret holds sensitive values such as passwords, tokens and certificates, and it can be mounted or exposed as environment variables like a ConfigMap. By default, Secret values are base64 encoded, not encrypted, in etcd. Access is controlled only by RBAC. Anyone who can read Secrets in a namespace can read every value in it. To protect them, turn on encryption at rest for etcd (or use a KMS provider), restrict RBAC, and avoid printing Secrets in logs or CI output.

## 28: What is a namespace, and what is it used for?

A namespace is a logical partition inside a cluster. Names must be unique only within a namespace. Namespaces are the unit for RBAC, ResourceQuotas, LimitRanges, NetworkPolicies and Pod Security labels. Teams commonly use one namespace per service, per environment, or per tenant. A namespace is not a hard security boundary by itself, because Pods in different namespaces still share nodes and the kernel unless you add more isolation.

## 29: What is the Horizontal Pod Autoscaler, and what does it scale on?

The Horizontal Pod Autoscaler (HPA) changes the replica count of a Deployment, StatefulSet or ReplicaSet. It works from metrics. By default, it uses CPU and memory utilization as a percentage of the Pod's request. It can also use custom metrics and external metrics from an adapter. It computes `desiredReplicas = ceil(currentReplicas * currentMetric / targetMetric)` and applies stabilization windows so the count does not flap. The HPA needs requests set on the containers, or utilization has no meaning.

## 30: What is the Vertical Pod Autoscaler?

The Vertical Pod Autoscaler (VPA) changes the CPU and memory requests of Pods rather than their count. It learns from usage history and can recommend values only, or apply them by evicting Pods so they are recreated with new requests. With in-place Pod resize, which is stable in Kubernetes 1.35, the VPA can sometimes apply changes without a restart. Do not run the VPA and the HPA on the same CPU or memory metric for the same workload, because they fight each other.

## 31: What is the difference between horizontal and vertical scaling for containers?

Horizontal scaling adds or removes replicas. It suits stateless services because load spreads across more copies, and it has no hard ceiling beyond the cluster's capacity. Vertical scaling gives one replica more CPU or memory. It suits workloads that cannot be split easily, such as a single-writer process or a cache with one large working set. Vertical scaling has a ceiling set by the biggest node you can run, and it usually needs a restart unless in-place resize is available.

## 32: What is a rolling update, and what controls its speed?

A rolling update replaces old Pods with new ones in steps, so the service stays available. The Deployment's `strategy.rollingUpdate` fields control the pace. `maxSurge` sets how many extra Pods may exist above the desired count during the rollout. `maxUnavailable` sets how many Pods may be missing. A new Pod counts as available only after its readiness probe passes and `minReadySeconds` has elapsed. Setting `maxUnavailable: 0` with `maxSurge: 1` keeps full capacity but needs spare room in the cluster.

## 33: What is a PodDisruptionBudget?

A PodDisruptionBudget (PDB) limits how many Pods of a workload can be voluntarily disrupted at once. Node drains, cluster upgrades and autoscaler scale-downs respect it. You set `minAvailable` or `maxUnavailable`. A PDB does not protect against involuntary failures such as a node crash, and it can block a drain forever if it is set too strictly, such as `minAvailable` equal to the replica count.

## 34: What is the difference between node affinity and pod anti-affinity?

Node affinity lets a Pod prefer or require nodes with certain labels, such as a GPU type or an availability zone. Pod anti-affinity lets a Pod avoid nodes or zones where Pods with matching labels already run, so replicas spread out. Use `requiredDuringScheduling` for hard rules and `preferredDuringScheduling` for soft ones. Hard anti-affinity with more replicas than nodes leaves Pods Pending, so prefer soft rules or topology spread constraints for most cases.

## 35: What are taints and tolerations?

A taint on a node repels Pods unless they carry a matching toleration. Teams use taints to dedicate nodes to a workload, such as GPU or high-memory pools, or to keep general workloads off control plane nodes. A `NoExecute` taint also evicts running Pods that do not tolerate it. Taints push Pods away, while affinity pulls them toward nodes, so the two are often used together to reserve a pool for one team.

## 36: What is a PersistentVolume, and how does a PersistentVolumeClaim use it?

A PersistentVolume (PV) is a piece of storage in the cluster, either provisioned by an admin or created dynamically. A PersistentVolumeClaim (PVC) is a request from a Pod for storage with a size and access mode. Kubernetes binds the claim to a matching volume. The Pod refers only to the claim, so the storage backend can change without editing the app. The reclaim policy decides whether the data is kept, recycled or deleted when the claim is removed.

## 37: What is a StorageClass?

A StorageClass describes a kind of storage the cluster can provision, such as SSD-backed block storage with a given IOPS profile. It names a CSI driver and parameters, and sets options such as `volumeBindingMode` and `allowVolumeExpansion`. When a PVC references a StorageClass, the CSI driver creates a volume on demand. `WaitForFirstConsumer` binding delays provisioning until the Pod is scheduled, so the volume is created in the same zone as the Pod.

## 38: What is the difference between Docker volumes and bind mounts?

A named volume is managed by Docker and stored under Docker's data directory. It is the preferred way to persist data that a container writes. A bind mount maps a specific host path into the container, which ties the container to that machine's layout. Bind mounts suit local development, where you want live code reload, but they are a poor choice for production. In Kubernetes, the equivalent split is between PVCs and `hostPath` volumes, and `hostPath` should be avoided for app data.

## 39: What is the Dockerfile HEALTHCHECK instruction, and how does it differ from a Kubernetes probe?

HEALTHCHECK tells the Docker engine how to test a container, and it sets the health status shown by `docker ps`. Docker Compose can use that status for startup ordering. Kubernetes ignores the Dockerfile HEALTHCHECK. It uses its own liveness, readiness and startup probes, which drive restarts and traffic routing. In Kubernetes, define probes in the Pod spec and leave HEALTHCHECK out, so there is one source of truth.

## 40: What is a Helm chart, and why do teams use it?

A Helm chart is a package of Kubernetes manifest templates with a `values.yaml` file. Helm renders the templates with values for each environment and installs them as a versioned release, which can be upgraded or rolled back. Charts reduce copy-paste between environments and let teams share common setups. The trade-off is that templating can hide what gets applied, so review rendered output with `helm template` before a release goes out.

## 41: What is a container registry, and what should a CI pipeline do with images?

A container registry stores and serves images, such as Amazon ECR, Google Artifact Registry, GitHub Container Registry or Docker Hub. A CI pipeline builds an image once, tags it with a unique value such as the Git commit SHA, scans it, pushes it, and promotes that same image through staging and production. Rebuilding for each environment breaks the promise that the tested artifact is the deployed artifact.

## 42: What do the control plane components and the kubelet do?

The API server is the front door, and every component talks to it. etcd stores cluster state. The scheduler picks a node for each unscheduled Pod. Controller manager runs control loops that move actual state toward desired state, such as the Deployment and ReplicaSet controllers. The kubelet runs on each node, asks the container runtime to start containers, runs probes and reports status. The kube-proxy or a CNI dataplane handles Service routing on each node.

## 43: What is an Ingress controller?

An Ingress controller is the component that reads Ingress objects and configures a real reverse proxy or load balancer to match them. Without a controller, an Ingress has no effect. Controllers differ in features, performance and the annotations they accept, which makes Ingress manifests less portable than the spec suggests. The Gateway API standardizes this split between the platform's gateway implementation and the routes that app teams write.

## 44: Why should you tag images with unique values instead of latest?

The `latest` tag moves whenever someone pushes a new build, so you cannot know which code a running Pod uses, and a rollback may pull a different image than expected. Use an immutable tag such as the Git SHA or a version number, or pin the image by digest (`image@sha256:...`). Digests guarantee the exact bytes. Also set `imagePullPolicy` deliberately, because `IfNotPresent` keeps a node from re-pulling a tag it already has.

## 45: What happens to a Pod during a graceful shutdown?

When a Pod is deleted, the kubelet marks it as Terminating and removes it from Service endpoints. Kubernetes then sends SIGTERM to each container, and it waits up to `terminationGracePeriodSeconds` (30 seconds by default) before it sends SIGKILL. The app should stop accepting new work, finish in-flight requests, close connections and exit. Endpoint removal is not instant on every proxy, so a short `preStop` sleep or a small delay before closing the listener avoids dropped requests.

## 46: What is terminationGracePeriodSeconds used for?

It sets how long a Pod has to shut down cleanly after SIGTERM before the kubelet forcibly kills it with SIGKILL. Set it higher than the time your app needs to drain requests or flush a queue. A value that is too short turns deploys into dropped work, while a very long value makes node drains and rollouts slow. It also covers any `preStop` hook, so its time counts toward the same budget.

## 47: When is Docker Compose a better choice than Kubernetes?

Docker Compose describes a small set of containers and their networks in one file, and runs them on one host. It is ideal for local development, integration tests and a single small production host where high availability is not needed. Kubernetes adds scheduling across nodes, self-healing, rolling updates and autoscaling, but it also adds cluster operations. A common path is Compose for development and Kubernetes once you need multi-node resilience or autoscaling.

## 48: What is a sidecar container?

A sidecar is an extra container in the same Pod that supports the main container. Common examples are a log shipper, a proxy that handles mTLS for a service mesh, or a local cache agent. Because the containers share a network namespace and volumes, the sidecar can work through localhost or a shared directory. Since Kubernetes 1.29, a native sidecar is an init container with `restartPolicy: Always`, which starts before the app and stops after it.

## 49: What is an init container?

An init container runs to completion before the app containers start, and each one runs in order. It suits setup tasks such as waiting for a dependency, fetching a file into a shared volume, or running a schema check. If an init container fails, the kubelet retries it and the app containers do not start. Init containers do not run probes, so a slow init step does not trigger liveness restarts.

## 50: What is a service mesh, and when is it not needed?

A service mesh adds a proxy next to each workload, either as a sidecar or as a node-level component, and manages traffic between services. It can provide mutual TLS, retries, timeouts, traffic splitting and telemetry without changing app code. It is not needed when you have a few services, when the platform already provides encryption and observability, or when your team cannot run the extra control plane and debug proxies. Adding a mesh to a small system usually adds latency and failure modes without enough benefit.

# Moderate Questions (51-100)

## 51: How do you order Dockerfile layers to get good build cache hits?

Docker caches each instruction, and a change invalidates every layer after it. Put instructions that change rarely at the top and those that change often at the bottom. For a Node.js app, copy only `package.json` and the lockfile first, run `npm ci`, and then copy the source. Source edits then reuse the cached dependency layer. Pair this with BuildKit cache mounts so package downloads survive between builds even when the layer is rebuilt.

## 52: How do you make a Node.js app shut down cleanly in a container?

Node.js does not exit on SIGTERM by default if it has an open server or handler, and it does not forward signals to children. Listen for SIGTERM, stop the HTTP server from accepting new connections, wait for in-flight requests, close database pools, then exit.

```javascript
const server = app.listen(3000);

process.on("SIGTERM", () => {
  server.close(async () => {
    await db.end();
    process.exit(0);
  });
  setTimeout(() => process.exit(1), 25000).unref();
});
```

Start the process with `node` as PID 1 (exec form in the Dockerfile `CMD`), or use an init process such as `tini` through `--init`, so signals reach it.

## 53: How do you choose the replica count for a stateless service?

Start from the load you must survive, not from a fixed number. Measure the per-replica throughput at the target latency, divide peak load by that number, and add headroom for losing a zone or a node. Keep at least two replicas for availability and spread them across zones. Then let the HPA handle variation above the baseline. Replicas that run at 10% CPU all day often mean the service is oversized and the cost is avoidable.

## 54: How do maxSurge and maxUnavailable change a rolling update?

`maxSurge` allows extra capacity during a rollout, so the new version comes up before the old one is removed. `maxUnavailable` allows capacity loss, so old Pods are removed faster. Setting `maxSurge: 25%` and `maxUnavailable: 0` keeps full capacity and is safe for most APIs, but it needs spare room in the cluster. Setting `maxUnavailable` high speeds rollouts and reduces spare-capacity needs, but it can overload the remaining Pods during the update.

## 55: How do blue-green deployments work on Kubernetes?

Run two complete Deployments, one labeled `blue` for the current version and one `green` for the new version. A Service selects one set by a label. Deploy green alongside blue, test it through a separate internal Service, then switch the Service selector to green. Rollback is switching the selector back. Keep blue running for a while so it can absorb a fast rollback. The cost is double capacity during the switch, and any schema change must be compatible with both versions.

## 56: How do you run a canary release with Gateway API or a service mesh?

Create the new version as its own Deployment and Service, then split traffic between the two backends in the route. In Gateway API, an `HTTPRoute` rule can list two `backendRefs` with `weight` values such as 95 and 5. A service mesh does the same with weighted routing in its traffic policy. Watch error rate and latency per version, then raise the weight in steps. Automated analysis tools such as Argo Rollouts or Flagger can promote or roll back based on those metrics.

## 57: How would you do a canary deployment with only plain Kubernetes objects, and what are the limits?

A common trick is two Deployments that share a Service selector, such as `app: checkout`, with a `track` label that differs. If the stable Deployment has 9 replicas and the canary has 1, about 10% of requests reach the canary. The split follows replica counts, not request weights, so it is coarse and depends on the load balancer distributing evenly. Only plain Pods can be selected, so header-based routing and exact percentages need a Gateway or a mesh.

## 58: How do you roll back a bad Deployment?

Use `kubectl rollout undo deployment/checkout` to return to the previous revision, or `--to-revision=N` to pick a specific one. Rollback only changes the Pod template, so it does not undo database migrations, config changes outside the template, or external side effects. Keep `revisionHistoryLimit` high enough to hold the revisions you may need. In a GitOps setup, roll back by reverting the commit so the desired state in Git matches the cluster.

## 59: How should you manage configuration that differs between environments?

Keep one image and change only the configuration. Store environment-specific values in ConfigMaps or as Helm values or Kustomize overlays, and inject them at deploy time. Do not bake environment names or URLs into the image, because then you must build per environment and lose the promise that the tested artifact is the deployed one. Validate required configuration at startup so a missing value fails fast instead of at the first request.

## 60: How do you get secrets into Pods safely?

Avoid committing Secret manifests to Git in plain form. Use a secrets store as the source of truth, such as a cloud secrets manager, and sync it into the cluster with the External Secrets Operator. Sealed Secrets lets you commit encrypted values that only the cluster can decrypt. The Secrets Store CSI driver mounts values from a cloud vault directly into the Pod as files, so they are not stored as Kubernetes Secrets at all. Combine any of these with RBAC and etcd encryption.

## 61: How do you set resource requests and limits for a Node.js service?

Measure first. Run a realistic load test and record the p95 memory and CPU usage. Set the memory request near typical usage and the memory limit with headroom above the peak, since a Node.js heap can grow past what you expect. Set the CPU request to the steady-state need, because the HPA and scheduler use it. Node.js runs one main thread, so CPU beyond one core helps little unless you use worker threads or cluster-style processes, and the CPU limit should match that reality.

## 62: Why does a Node.js process ignore container memory limits, and how do you fix it?

Older Node.js versions set the V8 heap limit from the host's total memory, not the container's cgroup limit, so the process grows until the kernel kills it. Current Node.js releases read the cgroup limit and size the heap from it, so check the version you run. You can still control it explicitly with `--max-old-space-size` set to roughly 75% of the memory limit, which leaves room for buffers and native memory. Monitor RSS as well as the heap, since native allocations do not appear in heap stats.

## 63: How does the HPA compute its target, and why does it need a CPU request?

For CPU, the HPA computes utilization as actual usage divided by the container's CPU request, averaged across Pods. If the target is 60% and average utilization is 90%, the HPA scales out in proportion. Without a CPU request, there is no denominator, so the HPA cannot compute utilization and does nothing useful. Setting requests correctly is therefore part of autoscaling, not an optional tidy-up.

## 64: How do you scale a Deployment on custom or external metrics?

Expose the metric through an adapter. The Prometheus Adapter maps Prometheus series to custom metrics, and cloud adapters do the same for queue depths or load balancer request counts. Then reference the metric in the HPA's `metrics` list with `type: Pods`, `type: Object` or `type: External`. Pick metrics that move with load, such as requests per second per Pod or queue backlog per worker, not raw counts that rise with the number of replicas.

## 65: What is KEDA, and how is it different from the HPA?

KEDA (Kubernetes Event-driven Autoscaling) is an operator that scales workloads on event sources such as Kafka lag, RabbitMQ queue length, SQS depth, Prometheus queries and cron schedules. It creates and manages an HPA for you, and it can scale a workload from zero replicas to one and back. The HPA alone works from resource metrics, and it cannot go below one replica by default. KEDA suits queue-driven workers, and it adds another component to run.

## 66: How do you scale a queue worker to zero with KEDA?

Create a `ScaledObject` that points at the Deployment and lists a trigger, such as the length of an SQS queue. Set `minReplicaCount: 0` and a `cooldownPeriod`. When the queue is empty, KEDA scales the Deployment to zero, and it wakes the worker up when a message arrives. Make the worker idempotent, because scale-in and scale-out can happen while messages are being processed.

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata:
  name: orders-worker
spec:
  scaleTargetRef:
    name: orders-worker
  minReplicaCount: 0
  maxReplicaCount: 20
  cooldownPeriod: 120
  triggers:
    - type: aws-sqs-queue
      metadata:
        queueURL: https://sqs.eu-west-1.amazonaws.com/123456789012/orders
        queueLength: "50"
        awsRegion: eu-west-1
```

## 67: How do you write liveness and readiness probes for a Node.js API that uses a database?

Make the liveness probe check only the process, for example a `/healthz` route that returns 200 if the event loop responds. Make the readiness probe check that the app can serve, for example a `/readyz` route that confirms the app has loaded its configuration and the connection pool can run a cheap query. Keep the timeouts short, and do not let readiness fail on every replica when one dependency slows down, because that removes all capacity at once.

```javascript
app.get("/healthz", (req, res) => res.sendStatus(200));

app.get("/readyz", async (req, res) => {
  try {
    await db.query("SELECT 1");
    res.sendStatus(200);
  } catch {
    res.sendStatus(503);
  }
});
```

## 68: What mistakes with liveness probes cause restart loops?

The most common mistake is a liveness probe that calls a dependency such as the database or an external API. When that dependency slows down, every Pod fails liveness and restarts, which adds cold-start load and makes the outage worse. Other mistakes are timeouts shorter than the normal response time under load, periods too short for a garbage collection pause, and a missing startup probe for slow boots. A liveness failure should mean the process must be restarted, and nothing less.

## 69: How does a readiness probe affect Service endpoints during a rollout?

A new Pod receives no traffic until its readiness probe passes. The Deployment controller counts it as available only after that point, so `maxUnavailable` and `minReadySeconds` depend on readiness being accurate. An old Pod is removed from endpoints when it starts terminating, and the new Pod joins once ready. If readiness passes too early, requests hit a cold process. If it passes too late, the rollout stalls and eventually times out.

## 70: How do you run database migrations as part of a deployment safely?

Run migrations as a separate Job that the pipeline waits for before the rollout starts, not in the app's startup code, where every replica would race to run them. Make each migration backward compatible with the currently running version, using an expand, migrate, contract sequence. Add a column first, deploy code that writes both, backfill, then drop the old column in a later release. Use a lock or a migration tool's lock so two Jobs cannot run at once.

## 71: How do you run a CronJob safely?

Set `concurrencyPolicy: Forbid` so a slow run does not overlap with the next one. Set `startingDeadlineSeconds` so missed runs after an outage are skipped rather than all launched at once. Set `activeDeadlineSeconds` and `backoffLimit` to bound a stuck or failing run. Keep `successfulJobsHistoryLimit` and `failedJobsHistoryLimit` small, and make the job idempotent, because CronJobs can run a task more than once in rare cases.

## 72: How do you choose between a StatefulSet and a managed database?

Prefer a managed database service for most production data. The provider handles backups, failover, patching and storage, and your team runs only the application. Run a database on a StatefulSet when you need a specific engine or extension the managed service lacks, when you run in an environment with no managed option, or when you need fine control over placement. Weigh that against the operational work of backups, failover tests, storage expansion and upgrades, which you then own.

## 73: What are headless Services, and how do StatefulSets use them?

A headless Service has `clusterIP: None`, so DNS returns the IPs of the Pods directly rather than one virtual IP. A StatefulSet names its Service in `serviceName`, which gives each Pod a stable DNS name such as `db-0.db.data.svc.cluster.local`. Clustered systems use these names for peer discovery, replication and bootstrapping. The name survives rescheduling, but the IP can change, so clients should use the name and reconnect when needed.

## 74: What happens to a Pod's persistent volume when the Pod moves to another node?

It depends on the storage. Network block volumes such as EBS or Persistent Disk can be detached from one node and attached to another, but only within the same zone and only after the old node releases them, which can take minutes after a node failure. Local volumes are tied to one node and cannot move at all. A StatefulSet Pod with a local volume stays Pending if its node is gone. Choose storage with the failover behavior you need, and plan for the attach delay.

## 75: How does Ingress TLS termination work, and where should certificates live?

The Ingress references a TLS Secret that contains the certificate and private key for the host names listed. The controller terminates TLS at the edge, then sends plain HTTP to the backend inside the cluster, or re-encrypts with a service mesh. Automate issuance and renewal with cert-manager, which creates the Secret for you. Keep private keys out of Git, and keep the Secret in the namespace of the gateway or controller that uses it.

## 76: How do you split traffic between two versions of a service through a route?

Point the route at two backends, each one a Service for one version, and give them weights. In Gateway API, one `HTTPRoute` with two `backendRefs` and weights of 90 and 10 sends roughly 10% of requests to the new version. The same route can match a header, so internal testers always reach the new version. Keep the weights in Git, because the route is then the single source of truth for the split and the change is reviewable.

## 77: How do you expose a service to the internet with rate limiting and authentication at the edge?

Put the public entry point at the gateway layer, not inside each app. Terminate TLS there, apply rate limits per client or per route, and validate JWTs or API keys before traffic reaches the cluster. Use a WAF for common attack patterns. Keep the apps behind it on private addresses with NetworkPolicies that accept traffic only from the gateway. Authorization that depends on business data still belongs in the service, since the edge cannot know it.

## 78: How do NetworkPolicies work, and how do you apply a default deny?

A NetworkPolicy selects Pods and lists the allowed ingress and egress rules. Pods with no policy accept all traffic. Once a policy selects a Pod, only the listed traffic is allowed. A common baseline is a namespace-wide policy with empty `podSelector` and no rules, which blocks everything, followed by explicit allow rules for each flow. The CNI plugin must enforce NetworkPolicies; some basic network setups silently ignore them.

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
  namespace: shop
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
```

## 79: How do you isolate tenants with namespaces, quotas and policies?

Give each tenant its own namespace, and apply a ResourceQuota so one tenant cannot consume the cluster. Add a default-deny NetworkPolicy and allow only the traffic each tenant needs. Use RBAC so tenant users see only their namespace, and apply Pod Security labels to block privileged containers. For stronger isolation, put tenants on dedicated node pools with taints, and remember that a shared kernel is still a shared attack surface.

## 80: How do ResourceQuota and LimitRange differ?

A ResourceQuota caps the total resources a namespace may request or use, such as total CPU, memory, number of Pods, or count of PersistentVolumeClaims. A LimitRange sets defaults and bounds for each container or Pod in a namespace, such as a default request when none is set and a maximum per container. Use the LimitRange to make sure every Pod has requests, which the quota needs to count, and the ResourceQuota to cap the namespace total.

## 81: How do you debug a Pod stuck in Pending, CrashLoopBackOff or ImagePullBackOff?

Start with `kubectl describe pod`, which shows the events. `Pending` usually means the scheduler found no node with enough requested resources, a taint or an affinity rule blocked placement, or a PVC cannot bind. `CrashLoopBackOff` means the container starts and exits, so check `kubectl logs --previous` for the last run. `ImagePullBackOff` means the image name, tag or registry credentials are wrong. Check the events and the node's capacity before changing manifests.

## 82: How do you debug a Service that has no endpoints?

Run `kubectl get endpoints` (or `kubectl get endpointslices`) for the Service. If it is empty, compare the Service's selector with the Pods' labels using `kubectl get pods --show-labels`. If labels match but no endpoints exist, the Pods are probably not ready, so check their readiness probe and events. Also check that the targetPort matches the port the container listens on. A port mismatch is a common cause of connection refused errors.

## 83: How do kubectl logs, describe and events help in troubleshooting?

`kubectl logs` shows what the container wrote to stdout and stderr, and `--previous` shows the last crashed instance. `kubectl describe` shows the spec, the current state, the last termination reason and the recent events, such as failed probes, OOM kills and scheduling failures. Events expire after about an hour by default, so capture them early in an incident. Together, they tell you whether the problem is in the app, the probe, the scheduler or the image.

## 84: How do you spread Pods across availability zones?

Set topology spread constraints with `topologyKey: topology.kubernetes.io/zone` and `whenUnsatisfiable` set to `ScheduleAnyway` or `DoNotSchedule`, depending on how strict you want to be. The scheduler then keeps the replica counts within a `maxSkew` of each other across zones. Pair this with a node pool in each zone, and make sure the storage used by the workload exists in every zone, or the spread is pointless for stateful workloads.

## 85: How do topology spread constraints compare to pod anti-affinity?

Pod anti-affinity says a Pod should not share a node or zone with matching Pods, which works as a yes or no rule per node or zone. Topology spread constraints express an even distribution with a `maxSkew`, so they handle many zones and uneven counts more naturally. Spread constraints are usually the better tool for multi-zone spread, and anti-affinity still fits cases like keeping two specific Pods apart. Avoid stacking both on the same workload, since they interact in hard-to-predict ways.

## 86: How does a node drain work with PodDisruptionBudgets?

`kubectl drain` cordons the node, so no new Pods land there, and then evicts Pods through the Eviction API. The API respects PodDisruptionBudgets, so an eviction that would drop a workload below its budget is refused and the drain waits. DaemonSet Pods need `--ignore-daemonsets`, and Pods with local data need an explicit flag. Drain one node at a time, and keep budgets realistic so that the drain can finish.

## 87: What does a service mesh provide that a Service does not?

A Service gives you a name and load balancing at the connection level. A mesh adds per-request behavior: mutual TLS between services with workload identities, retries and timeouts per route, circuit breaking, traffic shifting, and uniform metrics and traces without changing code. The mesh proxy sees HTTP and gRPC requests, while a Service sees only connections. Choose a mesh when you need these features across many services and cannot add them to each app cleanly.

## 88: What are the costs and risks of a service mesh such as Istio or Linkerd?

Every workload gets a proxy, which adds memory, CPU and a small latency cost per hop. The control plane is another system to upgrade and monitor. Upgrades can break proxies in subtle ways, and misconfigured routes or mTLS policies can cut off traffic across the cluster. Sidecar injection also changes Pod startup and shutdown ordering. Start with one namespace, measure latency and resource use, and use the ambient or per-node data plane models where they fit your needs.

## 89: How do you implement retries and timeouts for service-to-service calls?

Set timeouts on every outbound call in the client, including connect and total time, so a slow dependency cannot hold threads forever. Retry only idempotent operations, and cap retries at one or two with exponential backoff and jitter. Use a retry budget so retries do not multiply load during an outage. If a mesh handles retries, avoid also retrying in the app, or a single failed request can fan out into many attempts.

## 90: How do you size a node pool and choose instance types?

Start from the requests of the workloads you plan to run, add the overhead of system Pods, the kubelet and the DaemonSets, and leave headroom for scheduling and for losing a node. Choose instance shapes whose memory-to-CPU ratio matches your workloads, so you do not strand one resource. Run several smaller pools when workloads differ, such as general, memory-heavy and GPU. Revisit the sizes with real utilization data, since requests often differ from actual use.

## 91: What is cluster autoscaling, and how does it interact with the HPA?

The cluster autoscaler adds nodes when Pods are Pending because no node has room for their requests, and removes nodes that have been under-used for a while. The HPA adds Pods when load rises. The two work together: the HPA creates Pods, and if they cannot be scheduled, the cluster autoscaler adds nodes. Scale-up takes minutes when nodes must boot and pull images, so keep some buffer capacity or use over-provisioning Pods for bursty traffic.

## 92: How do you avoid CPU throttling caused by CPU limits?

Throttling happens when a container uses its CPU quota within one CFS period and then waits for the next, which adds latency even when the node is idle. Check the `container_cpu_cfs_throttled_periods_total` metric to confirm it. Options include raising or removing the CPU limit while keeping the request for scheduling, and reducing the number of threads that compete for CPU. Many teams set CPU requests but leave CPU limits unset for latency-sensitive services, and cap them with a LimitRange and fair-share policies instead.

## 93: How do you use BuildKit features such as cache mounts and secrets?

BuildKit is the default builder in current Docker. A cache mount keeps a package manager cache between builds, such as `RUN --mount=type=cache,target=/root/.npm npm ci`. A secret mount passes a credential into one step without leaving it in a layer, such as `RUN --mount=type=secret,id=npmrc,target=/root/.npmrc npm ci`. Pass the secret with `docker build --secret id=npmrc,src=$HOME/.npmrc`. Never copy secrets with `COPY` or `ARG`, because they stay in the image history.

## 94: How do you build multi-architecture images for amd64 and arm64?

Use `docker buildx` with a builder that supports multiple platforms, and build with `--platform linux/amd64,linux/arm64 --push`. Buildx creates a manifest list, so `docker pull` or the kubelet picks the right image for each node. Use QEMU emulation for the non-native architecture, or build on native runners for speed. Test on both architectures, since native modules and base image differences are the usual failures.

## 95: How do you handle image supply chain security?

Scan images for known vulnerabilities in CI and block releases above an agreed severity. Sign images with a tool such as Cosign, and verify signatures at admission time with a policy engine. Generate and store an SBOM with each build so you can answer "are we affected" when a new CVE appears. Pin base images by digest and rebuild them on a schedule to pick up patches. Restrict which registries the cluster may pull from.

## 96: How do you make a deployment reproducible and GitOps-friendly?

Keep every manifest, Helm values file and Kustomize overlay in Git, and pin image digests or immutable tags in those files. Build the image once in CI and let the deployment repository record the exact version. Avoid imperative changes with `kubectl edit` in production, because they drift from Git. Use the same tooling in each environment, and promote changes through pull requests so that each cluster's state can be rebuilt from the repository.

## 97: What is GitOps, and how do Argo CD and Flux reconcile cluster state?

GitOps treats a Git repository as the desired state of the cluster. An agent inside the cluster, such as Argo CD or Flux, watches the repository and applies changes. It also compares the live state with Git and reports or corrects drift. Rollback is a Git revert, and the audit trail is the commit history. The cluster pulls its configuration, so you do not need to give CI cluster-admin credentials, which is a security benefit.

## 98: How do you separate feature releases from code deployments?

Deploy the code behind a feature flag that is off by default, so the release is a separate action. Turn the flag on for internal users, then a small percentage, then everyone, and turn it off instantly if metrics degrade. The flag service becomes a critical dependency, so the app must have a safe default when it cannot reach it. Remove stale flags after rollout, because old flags add branches that nobody tests.

## 99: How do you handle long-running background jobs during a deploy?

Do not let a rolling update kill jobs mid-run. Give workers a grace period long enough to finish the current unit of work, and handle SIGTERM by stopping the intake of new jobs. Use a queue with acknowledgements, so unfinished messages are redelivered to another worker. Make each job idempotent and checkpoint long tasks, so a restart resumes instead of starting over. For very long jobs, run them as Jobs rather than inside a Deployment.

## 100: How do you monitor a Kubernetes service, and which signals matter?

Track the four golden signals per service: request rate, error rate, latency percentiles and saturation. Add Kubernetes signals such as restart counts, OOM kills, CPU throttling, Pods not ready and HPA desired versus current replicas. Collect metrics with Prometheus, logs with a shipper that adds Pod and namespace labels, and traces with OpenTelemetry. Alert on symptoms users feel, such as error rate and latency, and use the resource signals to explain them rather than to page people.

# Advanced Questions (101-150)

## 101: Design a containerized platform for a multi-tenant SaaS. How do you isolate tenants?

Start by choosing the isolation level per customer tier. Standard tenants share a cluster, with one namespace per tenant, ResourceQuotas, LimitRanges, default-deny NetworkPolicies, Pod Security "restricted", and per-tenant RBAC. Large or regulated tenants get dedicated node pools, using taints and tolerations, or a dedicated cluster. Tenant identity flows through the request, so every data access checks the tenant ID. Meter usage per namespace with labels so cost reports and throttling are per tenant. The main risk is noisy neighbors and a shared control plane, so rate limit the API server per tenant and cap CRD and object counts.

## 102: Design the scaling architecture for an API that spikes 50x during a sale.

Separate the scaling problems. Put a CDN in front of cacheable pages and product data, so most of the spike never reaches the cluster. Keep the API stateless and run it with an HPA on requests per second per Pod, with a high minimum replica count set ahead of the sale using a scheduled KEDA cron trigger. Keep enough spare node capacity, or pre-warm nodes, because a node scale-up takes minutes. Protect the database with connection pooling, read replicas, caching and a queue for writes such as order creation. Add admission control at the edge that sheds low-priority traffic first, and load test the whole path before the event.

## 103: How do you design a stateful database on Kubernetes, and when is that a bad idea?

Use a mature operator, such as CloudNativePG for PostgreSQL, which handles replication, failover, backups and upgrades. Use local SSD storage only with a replication layer that tolerates losing a node, and use network block storage when you need detach and reattach. Spread replicas across zones with anti-affinity, and set PodDisruptionBudgets so a drain never removes quorum. It is a bad idea for a small team without database expertise, for workloads that need strict latency from local disks, or where a managed service meets the need. In those cases, the Kubernetes layer adds failure modes without adding value.

## 104: How do you achieve high availability across zones for workloads and the control plane?

For the control plane, use a managed service, or run three or five control plane nodes spread across zones, with etcd members in each zone, because etcd needs a majority and an odd member count. For workloads, run at least three replicas with topology spread across zones, a PodDisruptionBudget, and enough spare capacity that losing one zone leaves the rest able to serve peak load. Test a zone failure in a non-production environment. Check that storage and load balancers are also zonal or regional, since a zonal dependency undoes the spread.

## 105: How do you design multi-region Kubernetes for disaster recovery?

Choose between active-passive and active-active. Active-passive runs the full stack in a standby region, with data replicated asynchronously and DNS or a global load balancer switched during failover. It is cheaper, but it has a failover window and some data loss. Active-active serves traffic from both regions, which needs data that can be written in both places, such as multi-leader replication or regional partitioning of tenants. Keep configuration in Git so both regions can be built the same way, and make failover a tested, scripted procedure.

## 106: What are RPO and RTO, and how do you achieve them with Kubernetes backups?

RPO (recovery point objective) is how much data you can afford to lose, measured as time. RTO (recovery time objective) is how long recovery may take. A tighter RPO needs continuous replication or frequent snapshots, and a tighter RTO needs warm standby capacity and automated restore. Kubernetes manifests in Git give a near-zero RPO for configuration, so the hard part is data. Set the targets per service, then choose backup frequency, replication mode and standby level to meet them, and verify by timing an actual restore.

## 107: How do you back up and restore cluster state and persistent volumes?

Back up the desired state in Git, and back up cluster-only objects, such as Secrets created outside Git, CRD instances and etcd snapshots when you run your own control plane. Velero backs up Kubernetes objects and volume data, using CSI volume snapshots or file-level copies to object storage. Schedule backups, copy them to another region, and encrypt them. A backup is only real after a restore test in a clean cluster, so run restores regularly and record how long they take.

## 108: Why does etcd health determine the health of the whole cluster?

Every object the control plane reads or writes goes through etcd, and etcd needs a quorum of members to commit writes. Slow disks, large object counts or a network partition raise write latency for the whole API server, which slows controllers, scheduling and rollouts. etcd also has a default database size limit (about 2 GB, configurable), and hitting it puts the cluster into a read-only alarm state. Watch fsync latency, leader changes, database size and compaction, and keep etcd on fast dedicated disks.

## 109: How do scheduler and kubelet decisions affect tail latency?

Tail latency is hurt by shared resources. A Pod on a node with heavy neighbors gets less CPU time or memory bandwidth, and CPU throttling adds stalls even when the node is idle. The scheduler's packing decisions put many Pods on the same nodes, which raises contention. Guaranteed QoS (requests equal to limits) plus the CPU manager's static policy pins whole cores for latency-sensitive Pods. Spread critical Pods across nodes, and reserve capacity so bursts do not push neighbors into contention.

## 110: What causes OOMKilled, and how do you tell it apart from eviction?

OOMKilled means the container exceeded its memory limit, and the kernel's OOM killer stopped it. The container status shows the reason `OOMKilled` and exit code 137. Eviction is different: the kubelet removes a Pod from a node under memory or disk pressure, and the Pod status shows the reason `Evicted`. Eviction chooses by QoS class and by how far a Pod is above its request. Check `kubectl describe` for the reason, and check node conditions for memory pressure.

## 111: How do cgroups relate to container CPU and memory limits?

Each container runs in a cgroup, and the kubelet writes its limits into that cgroup. CPU requests map to cgroup shares, which set the relative weight, and CPU limits map to a CFS quota per period, which sets the hard ceiling. Memory limits map to the memory cgroup's maximum, and the kernel reclaims memory first, then kills the container when it cannot. On cgroup v2 hosts, the kubelet's cgroup driver should match the container runtime's, usually systemd, or nodes become unstable.

## 112: How do you prevent cascading failures and retry storms in a microservice mesh?

Use timeouts that shrink as the request travels down the call chain, so deep calls do not outlive their caller. Limit retries and put them behind a retry budget, so a dependency that is already overloaded does not receive several times its normal load. Use circuit breakers to fail fast, and bulkheads, such as separate connection pools per dependency, so one slow dependency cannot exhaust shared resources. Load shedding at the edge and queue-based back pressure protect the core. Test with fault injection and watch retry rates as a first-class metric.

## 113: How do kube-proxy and eBPF dataplanes route Service traffic, and where are the limits?

kube-proxy programs rules, using iptables or IPVS, that map each Service IP to a set of endpoints. In iptables mode, the rules are evaluated linearly, so latency and CPU grow with the number of Services and endpoints. IPVS uses hash tables and scales better. An eBPF-based dataplane, such as Cilium, replaces kube-proxy and resolves service addresses with eBPF maps, which scales further and gives better observability. The limits are the update cost of large rule sets and the number of endpoints each node must track, so reduce churn in large clusters.

## 114: How does DNS scaling affect a large cluster, and how do you fix ndots and conntrack issues?

Every Pod's resolver uses `ndots:5` by default, so a name with fewer than five dots, such as `api.example.com`, is first tried against each search domain, which multiplies DNS queries. The result is high load on CoreDNS and many NXDOMAIN answers. Fix this with a lower `ndots` in the Pod's `dnsConfig` or by using fully qualified names with a trailing dot. Scale CoreDNS with the DNS autoscaler or a NodeLocal DNSCache, which avoids conntrack races on UDP lookups, a known source of intermittent DNS timeouts of about five seconds.

## 115: How do you secure the path from Pods to the API server?

Give each workload its own ServiceAccount, and turn off automatic token mounting for Pods that do not call the API (`automountServiceAccountToken: false`). Use projected, short-lived, audience-bound tokens instead of long-lived secret tokens, which current Kubernetes versions issue by default. Grant RBAC with the minimum verbs and namespaces, and avoid wildcard rules and cluster-admin bindings for workloads. Audit API calls and alert on unusual ServiceAccount activity.

## 116: What are Pod Security Standards, and how do you enforce them?

Pod Security Standards define three profiles: privileged, baseline and restricted. The restricted profile requires non-root users, no privilege escalation, dropped capabilities, a seccomp profile and read-only system paths where possible. Pod Security Admission applies a profile to a namespace through labels such as `pod-security.kubernetes.io/enforce: restricted`. Start with `warn` and `audit` modes to find violations, then switch to `enforce`. Workloads that need extra privileges get their own namespace with a looser profile and a clear reason.

## 117: How do admission controllers and policy engines fit in?

Admission controllers run during API requests, after authentication and authorization, and can mutate or validate objects. Built-in controllers handle defaults and quotas. Policy engines such as OPA Gatekeeper and Kyverno add custom rules, such as requiring image signatures, resource limits or approved registries. ValidatingAdmissionPolicy runs Common Expression Language rules inside the API server without a webhook, which lowers latency and removes a dependency. Webhooks that fail closed can block the whole cluster, so set timeouts and failure policies carefully.

## 118: How do you harden the container runtime?

Run as non-root with `runAsNonRoot`, and drop all Linux capabilities, adding back only those the app needs. Set `allowPrivilegeEscalation: false` and `readOnlyRootFilesystem: true`, and mount writable directories as `emptyDir` volumes. Apply the RuntimeDefault seccomp profile, and use AppArmor or SELinux where the node supports it. Avoid `privileged: true` and host namespaces such as `hostNetwork` and `hostPID`. Use a sandboxed runtime, such as gVisor or Kata Containers, for untrusted code.

```yaml
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
  seccompProfile:
    type: RuntimeDefault
```

## 119: How do you design a secrets lifecycle with rotation and short-lived credentials?

Prefer workload identity over stored secrets. In a cloud, bind the ServiceAccount to an IAM role through OIDC federation, so the app gets short-lived credentials with no static key. For databases, use dynamic credentials issued per Pod with a lease, such as Vault's database secrets engine. Where a static secret is unavoidable, store it in a vault, sync it into the cluster, and rotate it on a schedule. Make the app reload credentials without a restart, and test rotation in staging, since a rotation that needs a restart is a planned outage.

## 120: What is a supply chain attack on container images, and how do you defend against it?

An attacker compromises a dependency, a build step, a base image or a registry, so the image carries malicious code that looks legitimate. Defenses include pinning base images by digest, locking dependencies with checksums, building in isolated CI runners, signing images and provenance attestations, and verifying signatures at admission. Use SLSA-level build provenance to show where an artifact came from, and restrict who can push to production registries. Monitor for drift between the built digest and the running digest.

## 121: How do you roll out a risky change across a large fleet of clusters?

Treat the fleet like a sequence of rings. Start with an internal canary cluster, then one low-traffic production cluster, then regions in increasing order of traffic, with a bake time and automated health gates at each step. Use GitOps so each cluster pulls the same version from Git, and control promotion with pull requests. Define stop conditions in advance, such as error rate and latency thresholds, and make rollback a single revert. Stagger node-level changes, such as kubelet upgrades, so capacity stays available.

## 122: How do you handle a node failure or zone outage for a stateful system?

Detect the failure through node conditions and monitoring, and confirm the node is really gone before acting. Kubernetes marks Pods on a NotReady node as unknown and, after the eviction timeout (5 minutes by default), reschedules them. A StatefulSet Pod is not recreated on another node while the old one might still be running, so you may need to force delete it after fencing the node. Replication should promote a new primary automatically, with a fencing mechanism so the old primary cannot accept writes. Practice this failover, since fencing mistakes cause split-brain.

## 123: How do you use topology and node pools to protect a quorum workload?

A quorum workload, such as a consensus cluster, needs its members spread across failure domains so that losing one domain keeps a majority. Use pod anti-affinity or topology spread on zone, and place each member on a separate node. Use a PodDisruptionBudget with `maxUnavailable: 1` so drains and upgrades take one member at a time. Give members dedicated node pools with stable storage, and avoid autoscaling them down through the HPA. Check quorum after every change.

## 124: Design a job-processing pipeline on Kubernetes with KEDA, queues and idempotency.

Accept jobs through an API that writes to a durable queue such as SQS, Kafka or RabbitMQ, and returns an ID to the caller. Run workers as a Deployment scaled by KEDA on queue depth, with a `minReplicaCount` of zero or one and a `maxReplicaCount` set by the downstream capacity. Each job carries a unique idempotency key, and the worker records completion in a store, so a redelivered message does nothing new. Acknowledge only after the work is durable. Use a dead-letter queue for jobs that keep failing, and track age-of-oldest-message as the key SLO metric.

## 125: How do you handle poison messages and dead-letter queues in a containerized worker?

A poison message is one that always fails, such as malformed input or a bug triggered by one record. Without a limit, the worker retries it forever and blocks progress for some queue types. Set a maximum delivery count, and move the message to a dead-letter queue after that count. Log enough context to reproduce it, alert on DLQ growth, and provide a tool to inspect and replay messages after a fix. Keep the worker's retry behavior separate from the DLQ policy, so each has one owner.

## 126: How do you scale Kubernetes controllers and operators, and what is the reconcile loop?

A controller watches objects through the API server's watch and list calls, keeps a local cache (an informer), and runs a reconcile function for each changed key. The reconcile function reads desired state, compares it with actual state, and makes a change. It must be level-triggered, so it works from the current state rather than from the event that woke it. To scale, shard keys across replicas, use work queues with rate limits, and run leader election so only one replica acts at a time. Keep reconciles idempotent and cheap, because they run often.

## 127: How do you write a custom resource and controller, and when is it worth it?

A CustomResourceDefinition adds a new object type with an OpenAPI schema and validation rules. A controller, usually written with a framework such as Kubebuilder or Operator SDK, watches those objects and manages real resources to match. It is worth building when a domain has a repeated, stateful lifecycle, such as provisioning databases or tenants, and when manual steps keep causing mistakes. It is not worth it for a one-off configuration that a Helm chart or Kustomize overlay handles. A controller is also a long-running system that needs its own tests, upgrades and failure handling.

## 128: What does multi-tenancy cost with namespaces compared to separate clusters, and when do you pick each?

Namespaces are cheap and fast to create, and they share the control plane, nodes and kernel. They suit internal teams and tenants with similar trust levels. The cost is noisy neighbors, a shared API server with a shared rate limit, and CRDs and cluster-scoped objects that every tenant shares. Separate clusters give stronger isolation, separate upgrade cycles and blast-radius control. Their cost is the operational overhead of many clusters, which needs fleet tooling, GitOps and cost management. Many platforms use a hybrid: a cluster per region, with namespaces per team inside it.

## 129: How do you run GPU or specialized hardware workloads on Kubernetes?

Install the vendor's device plugin, such as the NVIDIA device plugin or the GPU operator, which advertises GPUs as an extended resource like `nvidia.com/gpu`. Pods request whole devices in `resources.limits`, since extended resources cannot be overcommitted. Use node pools with taints so only GPU workloads land on expensive nodes, and tolerations to match. Share GPUs with time-slicing or MIG on supported hardware when a workload uses only part of a device. Watch utilization, since an idle GPU costs the same as a busy one.

## 130: How do you run service discovery across multiple clusters?

Options include multi-cluster service meshes that federate identity and endpoints, such as Istio multi-primary or Linkerd multicluster with gateways, and the Multi-Cluster Services API, which exports Services between clusters. Clusters need non-overlapping Pod and Service CIDRs, and mutual trust between their identity systems. Cross-cluster calls add latency and a failure domain, so keep traffic local by default and route across clusters only on failure or by policy. Treat the cross-cluster control plane as a critical dependency with its own monitoring.

## 131: How do you reduce cold start time for autoscaled containers?

Measure the components first: scheduling, image pull, container start, and application boot. Keep images small and warm nodes with the image already pulled, using a DaemonSet or pre-pull job for the most common images. Keep spare capacity so Pods do not wait for a node to boot. Make the application start fast by lazy-loading large data and avoiding heavy work at import time. For Node.js, avoid synchronous startup work and build the cache in the background. For serverless-style bursts, keep a small pool of warm Pods with KEDA's minimum replica setting.

## 132: How do you tune image pull time and node startup for fast scale-out?

Use smaller images with fewer layers, and keep the base image shared across services so nodes cache it. Enable parallel image pulls in the kubelet if the runtime supports it, and use a regional registry mirror near the cluster. Use image streaming, where the platform offers it, to start the container before the full image arrives. Keep node images prebuilt with common layers baked in, which reduces the boot work for new nodes. Measure pull time per image in node metrics and fix the slowest ones first.

## 133: How do you reason about cluster cost and reduce waste?

Cost follows requested capacity, not used capacity, so the first lever is right-sizing requests from real usage data. The VPA in recommendation mode gives baseline numbers. Bin packing improves when requests are close to actual use and Pods are small enough to fit gaps. Spot or preemptible nodes suit stateless and batch work with a graceful shutdown. Scale down aggressively with the cluster autoscaler, and set per-namespace cost reports so teams see what they consume. Cut idle environments outside working hours.

## 134: What causes a rolling update to get stuck, and how do you diagnose it?

Common causes are new Pods that never pass readiness, a quota that blocks the surge Pods, a PodDisruptionBudget that blocks old Pods from leaving, Pods that cannot be scheduled because the nodes are full, and image pull errors. The Deployment's `Progressing` condition shows `ProgressDeadlineExceeded` once the deadline passes. Use `kubectl rollout status`, then check the new ReplicaSet's Pods and their events. Fix the root cause, then either let the rollout resume or roll back. Set `progressDeadlineSeconds` so stuck rollouts surface as alerts.

## 135: How do you handle clock skew, timeouts and leader election in controllers?

Leader election uses a lease with a duration and a renew deadline. If a leader cannot renew in time, another replica takes over, so the lease timing must exceed normal API latency, including during API server slowdowns. Clock skew matters when code compares timestamps from different machines, so compare with the server's clock or use lease-based logic, not local wall time. Make reconciles idempotent, so a replica that loses leadership mid-operation does not corrupt state. Set client-side timeouts, because a hung API call blocks the reconcile loop.

## 136: What happens during an in-place Pod resize, and what are its limits?

Since Kubernetes 1.35, CPU and memory requests and limits on a running Pod can be changed through the resize subresource, often without restarting the container. The kubelet updates the cgroup limits and reports the resize status in the Pod conditions. Some changes still need a restart, depending on the container's `resizePolicy`. Memory can be increased but decreasing it can fail if the container already uses more. The scheduler must still fit the new requests on the node, so a resize can stay Pending. Use it for vertical autoscaling, but test each resize path in staging.

## 137: How do you design observability for a containerized system at scale?

Control metric cardinality first. Do not put user IDs, request IDs or full URLs in metric labels, and cap labels on every service. Collect metrics with Prometheus or a compatible agent, and use recording rules for expensive queries. Sample traces, using tail-based sampling to keep errors and slow requests, and keep logs structured with a trace ID so the three signals join. Set retention by signal and by value, and store long-term data in cheap object storage. Review the bill every quarter, since telemetry cost grows with the fleet.

## 138: Design a zero-downtime migration of a monolith into containers on Kubernetes.

Start by putting the monolith in a container unchanged, behind the same load balancer, so the deploy path changes but the behavior does not. Then add the Kubernetes features it needs: health probes, configuration from environment and Secrets, and graceful shutdown. Move traffic gradually with the gateway, starting with read-only or low-risk routes. Extract services one at a time along seams in the code, each with its own data ownership plan. Keep the old path available until metrics confirm parity. Each step must be reversible by a route change, not a deploy.

## 139: Design a blue-green cutover for a stateful service with a database schema change.

Make the schema change backward and forward compatible first, using expand and contract. Deploy the new schema while the old version still runs, then deploy the green version that reads and writes the new shape, while keeping data written in both forms. Run green against a replica or a shadow copy to verify behavior before the cutover. Switch the Service or route to green, and keep blue ready, with writes still compatible for a rollback window. Only remove the old schema after blue is retired. The rollback path must include a data check, not only a traffic switch.

## 140: How do you handle long-lived WebSocket or gRPC connections during rolling deploys and scale-in?

Long connections keep old Pods alive and resist load balancing, since a new replica gets only new connections. On shutdown, send a GOAWAY for gRPC or a close frame for WebSocket, stop accepting new connections, and wait for the in-flight streams to end up to the grace period. Set `terminationGracePeriodSeconds` longer than the typical connection lifetime or let clients reconnect with jitter. Use connection draining at the gateway or load balancer. Scale-in should prefer Pods with fewer connections, which some meshes and gateways support.

## 141: What are the failure modes of a readiness probe that depends on a downstream service?

If every replica checks the same downstream dependency and it slows or fails, every replica becomes unready at once. The Service then has no endpoints, and the app returns 503 even though many of its paths would still work. A flapping dependency also causes endpoint churn across the cluster. Better designs keep readiness local, use a degraded mode that serves what it can, and put dependency health in metrics and alerts. If a readiness check must include a dependency, use a cached result with a short time to live and a minimum number of unready Pods, which the Deployment's rollout settings help control.

## 142: How do you isolate noisy neighbors and protect latency-sensitive workloads on a shared node?

Set requests and limits for every workload, and use the Guaranteed QoS class for latency-sensitive Pods, with equal requests and limits. Use the static CPU manager policy to pin whole cores for them, and reserve system CPU and memory through kubelet reservations. Put batch workloads on separate node pools with taints, and use priority classes so critical Pods preempt lower ones. Limit disk and network bandwidth with the tools your CNI and storage provide. Verify isolation with latency tests while batch jobs run.

## 143: How do you design disaster recovery drills, and what do you test?

Define the scenarios first: zone loss, region loss, data corruption, a bad deploy, and credential compromise. For each, write the procedure with the person who runs it, the expected RTO and RPO, and the success criteria. Run game days in a staging environment, and run limited drills in production during low traffic. Test restores from backup into a clean cluster, not just that backup jobs succeed. Record the actual times and the gaps, then fix the top gaps and repeat on a schedule.

## 144: What are the trade-offs of running Kubernetes yourself versus a managed service?

A managed service such as EKS, GKE or AKS runs the control plane, handles its upgrades and availability, and integrates with cloud IAM and load balancers. Running your own cluster gives control over versions, components and networking, and avoids some provider limits and fees. The cost is the control plane's operational work: etcd, certificates, upgrades, security patching and the add-ons. For most teams, a managed control plane is the better default, and self-management is justified only by specific requirements, such as on-premises hardware or unusual networking.

## 145: How do you handle the Ingress NGINX retirement and move to Gateway API?

Ingress NGINX was retired in March 2026, so it receives no more fixes, which is a security risk. Inventory every Ingress, annotation and custom snippet, since annotations often carry behavior that Gateway API does not map one to one. Use the Ingress2Gateway tool as a starting point, then review each generated route by hand. Choose a Gateway API implementation, run it alongside the old controller, and move hosts over one at a time with DNS or load balancer changes. Keep the old controller available for rollback until the last host has moved and traffic has been stable for a while.

## 146: How would you design an autoscaling policy for a bursty queue-based system with a cost limit?

Scale workers on queue depth or age of the oldest message, not on CPU, since workers may be idle on I/O while the queue grows. Use KEDA with a target per worker that matches the processing time, so the number of workers tracks the backlog. Set a `maxReplicaCount` that reflects the downstream capacity and the cost budget, and make the queue absorb the rest. Accept that backlog will grow during extreme bursts, and define the latency SLO accordingly. Alert when the cap is hit for a long time, because that means the budget or the capacity plan needs a decision.

## 147: How do you troubleshoot an intermittent 502 or 504 at the edge?

A 502 usually means the proxy got a bad response or connection from the backend, such as a closed keep-alive connection. A 504 means the backend did not answer within the proxy timeout. Compare the proxy's keep-alive timeout with the app's: the app's keep-alive timeout must be longer than the proxy's, or the app closes connections the proxy is still using. Check the Pods that were terminating or scaling at the time, since requests sent during shutdown produce these errors. Look at the timeout settings, the readiness timing and the connection reuse pattern before changing the app.

## 148: How does PID 1 signal handling affect shutdown and zombie processes?

In a container, the process started by the entry point is PID 1, and the Linux kernel treats it specially: it does not run default signal handlers, so SIGTERM is ignored unless the process installs a handler. PID 1 is also responsible for reaping orphaned child processes, so a shell or app that spawns children without reaping leaves zombies. Use exec form in the Dockerfile so the app is PID 1 and receives signals, or run a minimal init such as `tini` (`docker run --init` or `shareProcessNamespace` in Kubernetes). Without this, shutdown waits for the full grace period and then gets SIGKILL.

## 149: How do you design a platform team's guardrails for developers deploying to Kubernetes?

Make the safe path the easy path. Provide golden templates or a Helm library chart with probes, resource requests, security context, PodDisruptionBudget and topology spread already set. Enforce the non-negotiables with admission policies, such as no privileged containers, required requests, approved registries and signed images. Give every team a namespace with quotas and a GitOps pipeline, and offer self-service for common tasks. Publish SLOs and runbooks, and measure the platform with lead time, change failure rate and time to restore. Keep the guardrails few, explained, and reviewed when they block legitimate work.

## 150: Scenario: a payment service loses requests during deploys. Walk through your diagnosis and fix.

First, reproduce it and measure: when do errors start, which Pods are involved, and do they match the rollout timing? Check the shutdown path. Look for missing SIGTERM handling, PID 1 issues, or a grace period shorter than the in-flight payment time. Check whether the Pod leaves endpoints before it stops accepting connections, and add a `preStop` delay so proxies catch up. Check readiness: a new Pod that receives traffic before its database pool and certificates are ready causes failed payments. Check the keep-alive timeouts between the gateway and the app, since mismatched timeouts produce 502s. For a payment flow, also check idempotency keys, because retries on a timeout can double-charge. The fix is usually a combination of graceful shutdown, accurate readiness, a `maxUnavailable: 0` rollout, and idempotent retries. Confirm with a deploy under load in staging and watch the error rate during the rollout.
